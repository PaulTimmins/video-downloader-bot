# telegram-reel-bot

Telegram bot that watches for supported links in a chat, downloads the
media, and replies in the same chat with it attached:

- Instagram reels, photo posts, and carousels ("sets" — sent as multiple
  replies, one per item, each with its own filesize check)
- Facebook reels/videos
- YouTube videos and Shorts
- TikTok videos (anonymous, no login needed)
- Twitter/X photos and videos (including multi-photo tweets)
- Bluesky photos and videos (anonymous, no login needed)
- Threads photos and videos (anonymous, no login needed)

For Twitter/X, Bluesky, Instagram, and Threads posts, the full post text is
attached as the media caption (and sent as a follow-up message if it's too
long for a caption), since link previews often show only a truncated
portion.

Threads has no yt-dlp extractor, so it's handled by a small purpose-built
scraper that reads the media data the post page server-side renders. That's
inherently more fragile than the yt-dlp-backed platforms — if Meta changes
their page format it may need updating.

Download failures aren't posted to the chat — they're logged server-side
only, so a bad or unreachable link doesn't clutter the conversation.

Each message is handled at most once. Telegram re-delivers a message as an
`edited_message` update whenever it changes — including the edit Telegram
itself makes to attach a link preview, and reaction/edit activity — so
without this the bot would re-download and re-post the same link. Handled
message ids are tracked in `processed_messages.json` (bounded, and kept
across restarts). Deduplication is keyed on the *message*, not the URL, so
reposting the same link in a **new** message is still a valid way to retry.

Transient failures are retried automatically (3 attempts, short backoff).
X/Twitter and Facebook in particular often fail a first attempt — expired
guest/session token, rate limiting, network blip — and succeed moments
later. Errors that can't be fixed by retrying (unsupported URL, no media,
suspended/private account) fail immediately without wasting attempts.

Video dimensions are read from the downloaded file with `ffprobe` (part of
ffmpeg) so vertical/phone videos keep their correct aspect ratio in
Telegram rather than showing up near-square. If `ffprobe` isn't installed
it falls back to yt-dlp's (sometimes missing) metadata — install ffmpeg
for best results.

## Setup

Requires **Python 3.11 or newer** (yt-dlp dropped support for older ones).

1. Create a bot with [@BotFather](https://t.me/BotFather) on Telegram
   (`/newbot`), copy the token it gives you.
2. `python3 -m venv venv && source venv/bin/activate`
3. `pip install -r requirements.txt`
4. `cp config.yaml.example config.yaml` and fill in `bot_token` (and
   optionally `temp_dir` / `cookies_file`).
5. `python bot.py`

Leave it running (e.g. as a systemd service, or in `tmux`/`screen`) — it
uses long polling, so no public URL or port forwarding is needed.

By default it looks for `config.yaml` next to `bot.py`. To point it at a
different path (e.g. `/etc/telegram-reel-bot/config.yaml`), set the
`CONFIG_PATH` environment variable.

### Example systemd unit

See [telegram-reel-bot.service.example](telegram-reel-bot.service.example).
Copy it to `/etc/systemd/system/telegram-reel-bot.service`, adjust the
paths/user, then:

```
sudo systemctl daemon-reload
sudo systemctl enable --now telegram-reel-bot
```

## Login cookies (optional, for gated content)

Many platforms rate-limit or hide content from logged-out requests. Export
cookies from a logged-in browser session (e.g. with the "Get cookies.txt"
browser extension) into a `cookies.txt` file (Netscape format) and set
`cookies_file` in `config.yaml` to its path.

A single `cookies.txt` can hold cookies for several domains at once — export
from a browser where you're logged into each platform you care about. The
same file is used everywhere: for the yt-dlp-backed platforms
(Twitter/X, Facebook, YouTube, TikTok, Bluesky) and for the Threads
scraper. Cookies for a domain are only ever sent to that domain.

Which platforms actually benefit from login:

- **Twitter/X** — now requires login to view most content; strongly
  recommended.
- **Facebook** — private/group videos need an account.
- **Instagram / Threads** — frequently gated or rate-limited logged-out
  (Threads auth comes from your Instagram login).
- **YouTube** — only for age-restricted / private / members-only videos.
- **TikTok** — only for region- or age-locked videos.
- **Bluesky** — not needed; public posts work without login.

Whatever account's cookies you provide is the identity all fetches happen
as, so the platforms will see that account accessing everything — use a
dedicated account, not a personal one.

Treat `cookies.txt` like a password — it grants access to those accounts.
Don't commit it or share it.

## Keeping yt-dlp current

Platforms change how they serve media constantly, so an out-of-date yt-dlp
is the single most common cause of "it suddenly stopped working". Run
`pip install -U yt-dlp` regularly (a weekly cron is ideal).

**Watch out for the silent-failure mode:** yt-dlp now requires Python 3.11+.
On an older Python, `pip install -U yt-dlp` does **not** error — pip simply
filters out every release that doesn't support your interpreter and reports
that you're already up to date, leaving you pinned to the last compatible
version while platforms drift away from it. Symptoms are platform-specific
extraction errors (e.g. Facebook `Cannot parse data`) that no amount of
re-running the upgrade fixes.

To check what you're actually on, and what pip can see:

```
python -c "import yt_dlp, sys; print(yt_dlp.version.__version__, sys.version)"
pip index versions yt-dlp
```

If the newest version pip lists is well behind
[the current release](https://github.com/yt-dlp/yt-dlp/releases), your
Python is too old — rebuild the venv on 3.11+ and reinstall:

```
python3.12 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
```

## Limits

- Telegram's Bot API caps file uploads from bots at 50MB (10MB for
  `sendPhoto`, though oversized images still go through as documents).
  A video over that cap is automatically cut into sequential parts that
  each fit, posted together as one album. The parts are stream-copied
  rather than re-encoded, so they keep the original quality and cost
  almost no CPU (a 98MB/24-min video splits in about a second), and the
  caption notes how many parts there are. To avoid splitting entirely
  you'd need to run your own [local Bot API
  server](https://github.com/tdlib/telegram-bot-api) (up to 2000MB) and
  point `python-telegram-bot` at it — not set up here.
- Works in group chats too — the bot only replies to messages containing a
  supported link, and ignores everything else.
- YouTube regularly changes how it blocks anonymous/automated downloads,
  which breaks extraction until yt-dlp ships a fix. Run
  `pip install -U yt-dlp` periodically (e.g. a weekly cron) to stay current.
  See "Keeping yt-dlp current" below — the upgrade can fail *silently*.
- Instagram `/share/` links are resolved to their canonical `/p/` URL
  before extraction. yt-dlp's Instagram extractor doesn't match the
  `/share/` form, so without this the link falls through to the generic
  extractor and a carousel collapses into a single item instead of its
  individual photos. Facebook `/share/` links are deliberately left alone —
  they already work via yt-dlp's own redirect handling, and their canonical
  `story.php` form makes the Facebook extractor fail to parse.
- TikTok "photo mode" posts (multi-image slideshows with music, as opposed
  to a normal video) aren't fully supported yet — yt-dlp doesn't expose the
  actual slide images for these, only the background audio or a single
  cover thumbnail. Regular TikTok videos are unaffected.
