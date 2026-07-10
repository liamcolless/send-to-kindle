# send-to-kindle

CLI that turns any web article into a clean epub and emails it to your Kindle. Same reader experience as Firefox Reader View or Kindle's browser extension, but as a command you can pipe URLs into.

## Usage

```
kindle https://example.com/some-article
```

Fetches the page, extracts the article content and inline images with Mozilla Readability, builds an epub with a generated cover, emails it to your Kindle address via Gmail SMTP, and auto-clicks the Amazon verification link so the file lands on your device without a manual tap.

Takes about 20 seconds end-to-end.

## What it does

1. Fetches the page HTML
2. Runs it through Mozilla Readability (`readability-lxml`) to extract the article body with images preserved inline
3. Downloads inline images, skips logos / icons / trackers / SVGs / anything under 100px
4. Extracts title, author, and site name from meta tags
5. Generates a cover image from the first inline image with a title + author overlay
6. Builds the epub with `ebooklib`
7. Sends it as an attachment to your `@kindle.com` address via Gmail SMTP
8. Watches your Gmail inbox for Amazon's "Verify your Send to Kindle Request" email and follows the verify link automatically
9. Deletes the verification email so it doesn't clutter your inbox

## Setup

### 1. Amazon Kindle side

- Find your Kindle email address at [Amazon > Manage Your Content and Devices > Preferences > Personal Document Settings](https://www.amazon.com/hz/mycd/myx#/home/settings/pdoc). It looks like `yourname@kindle.com`.
- Whitelist your Gmail address in the same page under "Approved Personal Document E-mail List". Amazon will bounce anything from an unapproved address.

### 2. Gmail app password

- Enable 2-Step Verification on your Google account if you haven't already
- Generate an app password at [myaccount.google.com/apppasswords](https://myaccount.google.com/apppasswords)
- Copy the 16-character password (spaces are fine)

### 3. Config file

Create `~/.kindle.env`:

```
GMAIL_APP_PASSWORD=xxxx xxxx xxxx xxxx
GMAIL_ADDRESS=you@gmail.com
KINDLE_EMAIL=you@kindle.com
```

Or set them as environment variables. See `.kindle.env.example`.

### 4. Install

The script uses [uv](https://github.com/astral-sh/uv) with PEP 723 inline metadata, so dependencies install automatically on first run. Just make it executable and put it on your PATH:

```bash
chmod +x kindle
ln -s "$PWD/kindle" ~/.local/bin/kindle
```

Or drop it in `~/scripts/` and add that to your `PATH` in your shell rc.

If you don't have `uv`:

```bash
brew install uv     # macOS
# or
pipx install uv     # elsewhere
```

## Dependencies

Handled automatically by `uv run --script`:

- `readability-lxml` — article extraction with inline images (Mozilla Readability, same engine as Firefox Reader View)
- `lxml` — HTML parsing
- `ebooklib` — epub creation
- `beautifulsoup4` — image processing
- `requests` — page and image fetching
- `Pillow` — cover image generation

## Behaviours worth knowing

- Filenames are ASCII-sanitised so Kindle doesn't show "noname"
- Images are deduped by URL and filtered by size
- SVGs are skipped (Kindle can't render them)
- The email subject is `Convert`, which tells Amazon to convert the file format if needed
- Auto-verify may fail from datacenter IPs (Amazon returns 503). Fine from a home connection

## Troubleshooting

- **"noname" on Kindle** — special characters in the article title. `sanitize_filename()` should catch this; open an issue if you see it
- **No images in the epub** — the extractor stripped them. Rare, usually happens on JS-heavy sites where the actual `<img>` isn't in the initial HTML
- **`GMAIL_APP_PASSWORD not set`** — create `~/.kindle.env` or export the env vars
- **Amazon bounces the email** — check that your Gmail address is on the Kindle approved sender list

## License

MIT
