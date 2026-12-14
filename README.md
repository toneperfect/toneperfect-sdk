# TonePerfect SDKs

Open-source clients for the [TonePerfect pronunciation assessment API](https://api.toneperfect.app/?utm_source=sdk_readme&utm_medium=referral&utm_campaign=repo_readme_home),
10 languages: `zh-CN`, `en-US`, `fr-FR`, `es-419`, `de-DE`, `it-IT`, `pt-BR`, `ru-RU`, `ko-KR`, `ja-JP`.
Send a recording and the text the learner read to get sentence and word scores. Sound detail varies by language.
Mandarin syllables also get separate initial, final and tone scores.

The repository contains all six clients at **0.3.0**. Install Python and Node.js from their registries.
For the other four, use the source instructions below. CI runs the code examples in each client guide.

| Language | Install 0.3.0 | Guide |
| --- | --- | --- |
| Python 3.9+ (stdlib only) | `pip install toneperfect==0.3.0` | [Python](python/) |
| Node.js 18+ (ESM + CJS, types, no deps) | `npm install toneperfect@0.3.0` | [Node.js](node/) |
| Dart 3 / Flutter | [Use the Git dependency in `pubspec.yaml`](dart/#install-from-git) | [Dart](dart/) |
| Ruby 3.0+ (stdlib only) | [Build the gem from the release tag](ruby/#install-from-source) | [Ruby](ruby/) |
| PHP 8.0+ (ext-curl, no deps) | [Add the Git repository to Composer](php/#install-with-composer) | [PHP](php/) |
| Go 1.21+ (stdlib only) | `go get github.com/toneperfect/toneperfect-sdk/go@f95b2b0bf570` | [Go](go/) |

## Score a recording

**New accounts get 50 free credits, no card needed**. To get started, [sign up](https://api.toneperfect.app/signup?utm_source=sdk_readme&utm_medium=referral&utm_campaign=repo_readme_signup), then create
a key (or a free test key) in the dashboard. Plans from $10/month ([pricing](https://api.toneperfect.app/pricing/?utm_source=sdk_readme&utm_medium=referral&utm_campaign=repo_readme_pricing)).
For a multipart HTTP request without an SDK, see the [quickstart](https://api.toneperfect.app/quickstart/?utm_source=sdk_readme&utm_medium=referral&utm_campaign=repo_readme_quickstart).

For this Python example, install the package, set `TONEPERFECT_API_KEY` on your server and save the
[sample pronunciation of 你好](https://api.toneperfect.app/capsule/speech-zh-nihao.ogg) as `hello.ogg`. A test key returns a fixed response.

```python
from toneperfect import TonePerfect
client = TonePerfect()  # reads TONEPERFECT_API_KEY; a tp_test_ key returns fixed example results for free
result = client.assess("hello.ogg", text="你好", language="zh-CN")
print(result.assessable, result.overall, result.billing.credits)
```

[See how a Mandarin tone changes “sell” to “buy”](https://api.toneperfect.app/mandarin-tone-scoring-api/?utm_source=sdk_readme&utm_medium=referral&utm_campaign=repo_readme_mandarin_tone_scoring_api).
The example pairs a recording with the expected and heard tones and shows how to read the response.

## What every client does

- `capabilities()`, `assess()`, `lint()` and `status()`: `GET /v1/capabilities`, `POST /v1/assess`,
  `POST /v1/lint` and `GET /v1/status`. Accounts, keys and billing stay in the dashboard.
- `assess` requires `language`, sends `Authorization: Bearer <key>` and an `Idempotency-Key` (a UUID per call),
  sets the audio type from the file name, and accepts `pinyin`, `task`, `compact` and `test_outcome`.
- Typed results: the assessment, its words (`word`, `score`, timings, `decision`, `pinyin`) and their sounds
  (`dimension`, `expected`, `heard`, `score`, `decision`), and `billing` (`credits`, balances, `source`). Full and
  compact responses read the same way; the raw JSON stays available.
- Errors: `TonePerfectError` and its subclasses `AuthenticationError` (401), `PaymentRequiredError` (402, with a
  billing link and, when the API sends them, the plans page and cheapest plan), `RateLimitError` (429),
  `ValidationError` (other 4xx), `ServerError` (5xx) and `APIConnectionError` (timeouts, network). Each says
  whether to retry with the same key (`retryable`) or start again with a new one (`needs new key`).
- Retries: failures that stored nothing (busy, rate limit, upload timeout, engine unavailable, proxy 502/504,
  timeouts) are retried with the same key, up to `max retries` (default 2), honouring `Retry-After`. A result that
  finished after a timeout comes back on the retry and is charged once.
- Configuration: API key from `TONEPERFECT_API_KEY`, origin from `TONEPERFECT_BASE_URL`, timeout (default 60 s),
  extra headers (for example `TonePerfect-Fallback: off`).

Grades are display scores calibrated per language against native references, not accuracy percentages and not
comparable across vendors. Every language pack is labelled `experimental` in `/v1/capabilities`.

## Development

```sh
python3 testing/run_readme_examples.py                 # every README block, against testing/mock_api.py
python3 testing/run_readme_examples.py --gateway 1110  # the same against the 2026-11-10 gateway behaviour
TONEPERFECT_API_KEY=tp_test_... python3 testing/run_readme_examples.py --live   # live API, test key, 1 request / 4 s
cd python && PYTHONPATH=src python3 -m unittest discover -s tests -v
cd node && npm test
cd dart && dart pub get && dart analyze && dart test
cd ruby && ruby -Ilib -Itest test/test_client.rb
cd go && go vet ./... && go test ./...
composer validate --strict && php php/tests/run.php
```

The tests start `testing/mock_api.py` (Python 3, standard library). Releasing: [RELEASE.md](RELEASE.md).
MIT licensed. Questions: nik@toneperfect.app
