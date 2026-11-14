# Publish `toneperfect` 0.3.0 to PyPI and npm

The short path for the two registries developers and AI assistants check first. `RELEASE.md` has the full
six-registry release (RubyGems, Packagist, pub.dev, Go); this file covers PyPI and npm only.

Nothing below has been run. Prepared and checked on 2026-11-14 on branch `release/0.3.0`:

- Python: `python -m build` gives `toneperfect-0.3.0.tar.gz` and `toneperfect-0.3.0-py3-none-any.whl`;
  `twine check --strict` passes. The wheel was installed in fresh Python 3.13 and 3.15 venvs: 27/27 tests pass
  against the shared mock API (`testing/mock_api.py`), `mypy --strict` is clean, a consumer type-checks against
  the installed package (`py.typed`), and `capabilities()`, `lint()`, `status()` and `toneperfect-lint` work
  against the live API (no key needed for those; `/v1/assess` was not called).
- Node.js: `npm pack` gives `toneperfect-0.3.0.tgz` (11 files, 15.6 kB). The packed files pass 23/23 tests
  (1 skipped: a fixture not in this checkout); the tarball installed in a fresh project works from ESM, CommonJS
  and the `toneperfect-lint` bin, and `tsc --strict` type-checks a consumer.
- Every README code block runs against the mock (`python3 testing/run_readme_examples.py python node`).

## Why PyPI first, and soon

On 2026-11-14 `https://pypi.org/pypi/toneperfect/json` returns 404: the name `toneperfect` is unclaimed and
anyone can register it. Only the first successful upload reserves it. A "pending trusted publisher" on pypi.org
does **not** reserve it: if someone else uploads `toneperfect` first, the pending publisher is void. The website
and the READMEs already say `pip install toneperfect`, so whoever uploads first owns what those instructions
install.

## The two commands

PyPI is published by GitHub Actions with trusted publishing (no token); npm from this Mac.

```sh
# PyPI: after the one-time pypi.org step in §1, push the release tag; .github/workflows/publish-pypi.yml uploads
cd /Users/ulysse/Projects/toneperfect/toneperfect-sdk && git checkout main && git merge --ff-only release/0.3.0 && git tag -a v0.3.0 -m "TonePerfect SDKs 0.3.0" && git push origin main v0.3.0

# npm (the toneperfect package is already ours: maintainer niktoneperfect)
cd /Users/ulysse/Projects/toneperfect/toneperfect-sdk/node && npm login && npm publish --access public
```

`toneperfect-sdk/` has an uncommitted `README.md` edit on `main` (a 0.1.0-era "install after publication" note that
the 0.3.0 README replaces). The merge refuses while it is there: drop it first with
`git -C /Users/ulysse/Projects/toneperfect/toneperfect-sdk checkout -- README.md`.
`npm publish` asks for the 2FA code if the account has one (or add `--otp=123456`). Details and checks follow.

## 1. PyPI

### The publisher, once (pypi.org, by hand)

History: the first public commit (2026-10-07, `ef18ea4`) had `.github/workflows/publish-pypi.yml`, and the
handover notes say a trusted publisher was registered for `vm542/toneperfect-sdk` (pending publishers are not
public, so this could not be checked from here). A later commit deleted that workflow, the
workflow never ran, the repository has since moved to `toneperfect/toneperfect-sdk`, and no GitHub environment
`pypi` exists yet. `release/0.3.0` restores the workflow (build, tests, `twine check`, then upload). A publisher
registered for `vm542/...` no longer matches: GitHub now signs the job as `toneperfect/toneperfect-sdk`.

1. Sign in at https://pypi.org (two-factor authentication is required) and open
   https://pypi.org/manage/account/publishing/.
2. Under "Pending publishers", delete any entry for `vm542` / `toneperfect-sdk`.
3. Add a new pending publisher, GitHub tab, exactly:

   | Field | Value |
   | --- | --- |
   | PyPI Project Name | `toneperfect` |
   | Owner | `toneperfect` |
   | Repository name | `toneperfect-sdk` |
   | Workflow name | `publish-pypi.yml` |
   | Environment name | `pypi` |

4. Optional: on GitHub, Settings → Environments → `pypi` → "Required reviewers" = you, so a tag cannot publish
   without a click. (The first run creates the environment if it does not exist.)

### Release

Push the tag (command above). Actions → `publish-pypi` must go green; it ends with the upload to
https://pypi.org/project/toneperfect/0.3.0/. The upload makes `toneperfect` a real project owned by your
account, and the pending publisher becomes its permanent trusted publisher. A later Python-only release can use
a `python-vX.Y.Z` tag or "Run workflow" by hand.

Check:

```sh
python3 -m venv /tmp/tp-check && /tmp/tp-check/bin/pip install toneperfect==0.3.0 \
  && /tmp/tp-check/bin/python -c "import toneperfect; print(toneperfect.__version__)"   # 0.3.0
```

### Fallback: upload from this Mac with a token

If the workflow fails, or you need the name claimed before pushing anything, upload the same files by hand.
Create a token at https://pypi.org/manage/account/token/ (scope "Entire account": a project-scoped token cannot
exist before the project does), then:

```sh
cd /Users/ulysse/Projects/toneperfect/wt-sdk-unified-1110/python && rm -rf dist && python3 -m venv /tmp/tp-release && /tmp/tp-release/bin/pip install -q build twine && /tmp/tp-release/bin/python -m build && /tmp/tp-release/bin/twine check --strict dist/* && /tmp/tp-release/bin/twine upload -u __token__ dist/*
```

`twine` asks for the password: paste the `pypi-…` token. Delete the token afterwards. If you upload by hand
first, add the trusted publisher under the project instead (https://pypi.org/manage/project/toneperfect/settings/publishing/,
same five values) and the tag's workflow run will fail with "file already exists" for 0.3.0, which is harmless.

## 2. npm

1. `npm login` opens the browser for the account that owns `toneperfect` (`npm view toneperfect maintainers`
   shows `niktoneperfect`). `npm whoami` must print that name.
2. Run the npm command above (after the merge, so it publishes the 0.3.0 files). `npm pack --dry-run` first if you want to see the 11 files.
3. Check: `npm view toneperfect version` prints `0.3.0`. The 0.1.0 page is replaced as the default.

## 3. Go tag and the rest

The PyPI command pushed `main` and `v0.3.0`, so the package pages' links to
`https://github.com/toneperfect/toneperfect-sdk` and its `CHANGELOG.md` show 0.3.0. The Go module (new path
`github.com/toneperfect/toneperfect-sdk/go`) needs its own tag, and Packagist reads `v0.3.0`:

```sh
cd /Users/ulysse/Projects/toneperfect/toneperfect-sdk
git tag -a go/v0.3.0 -m "TonePerfect Go module 0.3.0" && git push origin go/v0.3.0
```

Then `RELEASE.md` §3–6 (RubyGems, Packagist, pub.dev, Go proxy).

## 4. Then the website

Once `pip index versions toneperfect` and `npm view toneperfect version` both show 0.3.0, the site's
https://api.toneperfect.app/sdk/ page must stop saying "PyPI has no TonePerfect package yet … npm still has the
older 0.1.0". That change is prepared in the `toneperfectapi` repository on branch
`fix/api-perfect-1110-site-sdk-release` (commit 3703a3f: `pip install toneperfect`, `npm install toneperfect`,
READMEs served, llms.txt names the SDKs). Two edits it needs first, because this release moved files:

```sh
cd /Users/ulysse/Projects/toneperfect/toneperfectapi
git checkout fix/api-perfect-1110-site-sdk-release && git rebase origin/main
# the Python client is now a package (typed): sync from its new path
sed -i '' "s#'python/src/toneperfect.py', 'python/toneperfect.py'#'python/src/toneperfect/__init__.py', 'python/toneperfect.py'#" scripts/sync-sdk.mjs
# the SDK repository and the Go module moved to the toneperfect organisation
sed -i '' 's#vm542/toneperfect-sdk#toneperfect/toneperfect-sdk#g' site/content/pages.mjs site/content/llms.mjs scripts/sync-sdk.mjs
node scripts/sync-sdk.mjs --from ../toneperfect-sdk          # copies the 0.3.0 files into sdk/
node scripts/build.mjs && TONEPERFECT_API_KEY=tp_test_... node scripts/quickstart-check.mjs sdk   # first block installs from PyPI
git commit -am "/sdk/: 0.3.0 on PyPI and npm; toneperfect org paths"
git checkout main && git merge --ff-only fix/api-perfect-1110-site-sdk-release && git push origin main
```

`/sdk/python/toneperfect.py` stays a single downloadable file (the package's `__init__.py` runs on its own).

## Next release

`RELEASE.md` → "Next release" lists the version strings; `python3 testing/check_versions.py` must pass.
