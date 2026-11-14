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
anyone can register it. The name is only reserved by the first upload (a "pending trusted publisher" does not
reserve it). The website and the READMEs already say `pip install toneperfect`, so whoever uploads first owns
what those instructions install.

## The two commands

```sh
# PyPI (from this worktree)
cd /Users/ulysse/Projects/toneperfect/wt-sdk-unified-1110/python && rm -rf dist && python3 -m venv /tmp/tp-release && /tmp/tp-release/bin/pip install -q build twine && /tmp/tp-release/bin/python -m build && /tmp/tp-release/bin/twine check --strict dist/* && /tmp/tp-release/bin/twine upload -u __token__ dist/*

# npm (the toneperfect package is already ours: maintainer niktoneperfect)
cd /Users/ulysse/Projects/toneperfect/wt-sdk-unified-1110/node && npm login && npm publish --access public
```

`twine upload` asks for the password: paste the `pypi-…` token. `npm publish` asks for the 2FA code if the
account has one (or add `--otp=123456`). Details and checks follow.

## 1. PyPI

1. Create an account at https://pypi.org/account/register/ (or sign in). PyPI requires two-factor
   authentication before it allows uploads: add an authenticator app or a security key under
   https://pypi.org/manage/account/.
2. Create an API token at https://pypi.org/manage/account/token/: name `toneperfect-upload`, scope
   **Entire account** (a project-scoped token cannot exist before the project does). Copy the `pypi-…` value.
3. Run the PyPI command above. Expected output ends with `View at: https://pypi.org/project/toneperfect/0.3.0/`.
4. Check:

   ```sh
   python3 -m venv /tmp/tp-check && /tmp/tp-check/bin/pip install toneperfect==0.3.0 \
     && /tmp/tp-check/bin/python -c "import toneperfect; print(toneperfect.__version__)"   # 0.3.0
   ```

5. Tighten the token: delete the account-wide token, create one scoped to the project `toneperfect`, and
   keep it with the other secrets. Optional, for later releases without tokens: on
   https://pypi.org/manage/project/toneperfect/settings/publishing/ add a GitHub trusted publisher
   (owner `toneperfect`, repository `toneperfect-sdk`, a release workflow you add then).

## 2. npm

1. `npm login` opens the browser for the account that owns `toneperfect` (`npm view toneperfect maintainers`
   shows `niktoneperfect`). `npm whoami` must print that name.
2. Run the npm command above from `node/`. `npm pack --dry-run` first if you want to see the 11 files.
3. Check: `npm view toneperfect version` prints `0.3.0`. The 0.1.0 page is replaced as the default.

## 3. Tag and push the source

The package pages link to `https://github.com/toneperfect/toneperfect-sdk` and its `CHANGELOG.md`, whose `main`
is still the 0.1.0 commit. Push the release so those links show 0.3.0:

```sh
cd /Users/ulysse/Projects/toneperfect/toneperfect-sdk
git fetch origin && git checkout main
git merge --ff-only release/0.3.0      # the worktree's branch; README.md has an uncommitted edit here, stash it first if git refuses
git tag -a v0.3.0 -m "TonePerfect SDKs 0.3.0"
git tag -a go/v0.3.0 -m "TonePerfect Go module 0.3.0"
git push origin main v0.3.0 go/v0.3.0
```

This also releases the Go module at its new path `github.com/toneperfect/toneperfect-sdk/go`
(`RELEASE.md` §6) and is the precondition for Packagist (§4).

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
