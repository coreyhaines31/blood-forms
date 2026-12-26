# blood-forms

A single-binary form endpoint, like a tiny [Endpoint Forms](https://endpointforms.com). Point an HTML form or a `fetch` call at it, and it stores each submission on your own disk with a timestamp. You read them back as JSON with a token only you know.

It's written in [Blood](https://github.com/anomalyco/blood), Anomaly's systems language, and builds to one native binary of about 2.6 MB.

> [!WARNING]
> **Blood is early pre-alpha.** It will change a lot, with no backward compatibility before 1.0. This project was built and tested with **Blood 0.0.23** (pinned in `package.blood`). Treat blood-forms as an experiment, not production infrastructure.

## What it does

- `POST /submit` accepts `application/x-www-form-urlencoded` (a plain HTML form) or `application/json` (a JSON object).
- Each submission is appended as one line of JSON to a local file, with the time it arrived. A submission that fills the hidden `_honeypot` field gets the normal answer but is not stored (see [Spam trap](#spam-trap)).
- It answers `201` with `{"ok":true,"received_at":"..."}`. If you set a thank-you URL, browser form posts get a `303` redirect to it instead. JSON posts always get JSON.
- `GET /submissions` returns every stored submission as a JSON array, but only with `Authorization: Bearer <FORMS_TOKEN>`.
- `GET /submissions.json` and `GET /submissions.csv` download them as a JSON or CSV file, with the same token.
- If you turn it on, each stored submission also sends you an email through [PostShiba](https://postshiba.com). It's off by default.
- `GET /` answers `blood-forms ok` for health checks.

What it does not do: no accounts, no hosted service, no analytics, and no tracking pixels. It contacts no other server unless you turn on the email notice, and then only PostShiba's API.

## Safety

- Bodies larger than `FORMS_MAX_BODY` (64 KiB by default) are refused with `413` before they reach the app.
- Submitted content is only ever parsed as data and written back out as escaped JSON strings. It is never run, never rendered as HTML, and never used as a file path. JSON bodies are re-encoded from their parsed form, so the raw text you were sent is not passed through.
- Every response carries `X-Content-Type-Options: nosniff`. Listings are served as `application/json`, and CSV exports as `text/csv` with spreadsheet formulas neutralized.
- The listing token is compared in constant time. With no token set, listing is off (`403`).
- The redirect target comes only from your configuration, never from the submission, so the endpoint can't be used as an open redirect.
- By default it listens on `127.0.0.1` only.

Bad requests get a JSON error: `400` for malformed JSON, a non-object JSON body, an empty submission or a body that isn't UTF-8; `415` for other content types; `405` for the wrong method; `401` for a missing or wrong token.

## Build

You need Linux x86-64 (Haswell/Zen or newer), Linux arm64, or macOS 15+ on Apple Silicon, plus Clang 16 or newer.

```sh
curl -fsSLO https://github.com/anomalyco/blood/raw/HEAD/tools/install/install.sh && sh install.sh
export PATH="$HOME/.blood/bin:$PATH"

git clone https://github.com/coreyhaines31/blood-forms && cd blood-forms
blood test                      # run the tests
blood build -o ./blood-forms    # build the binary
```

`blood` reads the `toolchain: "0.0.23"` pin and asks before downloading that version if you have a different one.

## Run

```sh
FORMS_TOKEN="$(openssl rand -hex 24)" \
FORMS_REDIRECT_URL="https://example.com/thanks" \
./blood-forms
```

| Variable | Default | Meaning |
|---|---|---|
| `FORMS_TOKEN` | unset (listing off) | Bearer token for `GET /submissions` and the exports |
| `FORMS_DATA` | `submissions.jsonl` | File that stores submissions, one JSON object per line |
| `FORMS_REDIRECT_URL` | unset (answer JSON) | Where form posts go after they're stored; must start with `https://`, `http://` or `/` |
| `FORMS_MAX_BODY` | `65536` | Largest accepted body, in bytes |
| `FORMS_PORT` | `8080` | Port to listen on |
| `FORMS_HOST` | `127.0.0.1` | `127.0.0.1`, or `0.0.0.0` to listen on every interface (for a container or behind a proxy) |
| `FORMS_POSTSHIBA_KEY` | unset (email off) | PostShiba API key for the email notice; needs `FORMS_NOTIFY_TO` |
| `FORMS_NOTIFY_TO` | unset (email off) | Who gets the email notice; one address or several separated by commas |
| `FORMS_NOTIFY_FROM` | unset (PostShiba picks `hello@` your domain) | Sender of the email notice, on a domain verified in PostShiba |

It stops cleanly on Ctrl-C or `SIGTERM`. It speaks plain HTTP, so put it behind a proxy that terminates TLS if it's reachable from the internet.

### Send it a form

```html
<form action="http://127.0.0.1:8080/submit" method="post">
  <input name="email" type="email" required>
  <textarea name="message"></textarea>
  <button>Send</button>
</form>
```

Or from a script:

```sh
curl -X POST http://127.0.0.1:8080/submit -d 'email=ada@example.com' -d 'message=hello'
curl -X POST http://127.0.0.1:8080/submit -H 'Content-Type: application/json' \
  -d '{"email":"bob@example.com","plan":"pro"}'
```

### Read your submissions

```sh
curl -H "Authorization: Bearer $FORMS_TOKEN" http://127.0.0.1:8080/submissions
```

```json
[
  {"received_at":"2026-12-26T18:31:55.275465427Z","kind":"form","fields":{"email":"ada@example.com","message":"hello"}},
  {"received_at":"2026-12-26T18:31:55.282397871Z","kind":"json","fields":{"email":"bob@example.com","plan":"pro"}}
]
```

Form fields are always strings. A repeated form field appears as a repeated key, in the order it was sent. JSON values keep their types.

### Export them

Two more routes download the same submissions as a file, with the same token:

```sh
curl -OJ -H "Authorization: Bearer $FORMS_TOKEN" http://127.0.0.1:8080/submissions.json
curl -OJ -H "Authorization: Bearer $FORMS_TOKEN" http://127.0.0.1:8080/submissions.csv
```

`submissions.json` is the JSON array above. `submissions.csv` has the columns `received_at`, `kind`, then one per field name in the order it first appears:

```csv
"received_at","kind","email","message","plan"
"2026-12-26T18:31:55.275465427Z","form","ada@example.com","hello",""
"2026-12-26T18:31:55.282397871Z","json","bob@example.com","","pro"
```

Every cell is quoted, and lines end in CRLF. A repeated form field's values share one cell, one per line. Non-string JSON values are written as JSON text. A field name or string value that starts with `=`, `+`, `-`, `@`, a tab or a carriage return gets a leading `'`, so a spreadsheet shows it as text instead of running it as a formula.

### Spam trap

Add a hidden field named `_honeypot` to your form. People don't see it, so they leave it empty, but many bots fill in every field:

```html
<input name="_honeypot" type="text" tabindex="-1" autocomplete="off"
       style="position:absolute;left:-9999px" aria-hidden="true">
```

If `_honeypot` has a value (anything other than blanks, or `null` in JSON), blood-forms answers with the usual success (`201`, or the `303` redirect) but stores nothing, so a bot can't tell it was caught. The `_honeypot` field itself is never stored, even when empty. Only a top-level field counts.

### Email notice

blood-forms can email you each stored submission through [PostShiba's HTTP API](https://postshiba.com/docs/send-with-http). It is off unless you set both `FORMS_POSTSHIBA_KEY` and `FORMS_NOTIFY_TO`; setting only one of them stops it at startup. You need a PostShiba account with a verified sending domain. A **Send only** API key is enough.

```sh
FORMS_TOKEN="$(openssl rand -hex 24)" \
FORMS_POSTSHIBA_KEY="your Send only key" \
FORMS_NOTIFY_TO="you@example.com" \
FORMS_NOTIFY_FROM="forms@mail.example.com" \
./blood-forms
```

The email is plain text with the subject "New form submission", the time it arrived, and one `name: value` line per field. It is sent after the submission is stored, and never for a submission caught by the spam trap. The sender's answer waits for PostShiba, for up to 10 seconds. If the send fails, the submission is still stored and answered as usual, and blood-forms prints one line to stderr (without the key or the submission). It doesn't retry.

The key travels to PostShiba over Blood's own TLS 1.3, which is pre-alpha and unaudited, like the rest of Blood.

## Code

- `forms.blood` turns a request body into the stored JSON line.
- `app.blood` holds the routes, as an `http.App` layer over a file system, a clock and an HTTP client.
- `notify.blood` builds and sends the optional PostShiba email notice.
- `main.blood` reads the settings and runs the server.
- The `*_tests.blood` files run every route in memory, with an in-memory file system, a fixed clock and a stub HTTP client in place of PostShiba, so `blood test` needs no network, disk or API key.

## License

MIT. See [LICENSE](LICENSE).

## See also

This is a tiny self-hosted form endpoint, like [Endpoint Forms](https://endpointforms.com). It is not the hosted Endpoint Forms service.

## Other Blood primitives

Other small open-source tools in the same set of Blood primitives:

- [blood-analytics](https://github.com/coreyhaines31/blood-analytics): a small self-hosted collector for pageviews and custom events
- [blood-seo-crawler](https://github.com/coreyhaines31/blood-seo-crawler): crawls a site and reports SEO problems
- [blood-links](https://github.com/coreyhaines31/blood-links): a short-link and UTM redirector with click reports
- [blood-email-verifier](https://github.com/coreyhaines31/blood-email-verifier): checks whether an email address can receive mail
- [blood-sitemap](https://github.com/coreyhaines31/blood-sitemap): checks sitemaps and robots.txt, and generates sitemaps
- [blood-structured-data](https://github.com/coreyhaines31/blood-structured-data): checks a page's JSON-LD structured data
- [blood-og-image](https://github.com/coreyhaines31/blood-og-image): writes 1200x630 Open Graph PNG images
- [blood-link-preview](https://github.com/coreyhaines31/blood-link-preview): reads a page's title, description, and Open Graph and Twitter tags
- [blood-uptime](https://github.com/coreyhaines31/blood-uptime): checks a site's status, response time, and TLS certificate expiry
- [blood-webhooks](https://github.com/coreyhaines31/blood-webhooks): stores incoming webhooks and forwards them with retries
- [blood-invoice](https://github.com/coreyhaines31/blood-invoice): renders an invoice PDF from JSON
- [blood-email-auth](https://github.com/coreyhaines31/blood-email-auth): checks a domain's SPF, DMARC, and DKIM records
- [blood-llms-txt](https://github.com/coreyhaines31/blood-llms-txt): checks that a site's llms.txt exists and has the usual shape
