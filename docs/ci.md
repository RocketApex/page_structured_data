# Container checks

Use a clean checkout with Git, Docker and Python 3.10 or later. Run from the
repository root with Linux AMD64 support. Keep any previous `tmp/ci` results
elsewhere. The runner refuses to replace them.

```bash
set -euo pipefail
commit=$(git rev-parse HEAD)
lock=$(git show "$commit:gemfiles/Gemfile.lock" | shasum -a 256 | cut -d ' ' -f 1)
image=$(git archive "$commit" | docker build --quiet --platform linux/amd64 \
  --file Dockerfile.ci --target ci --provenance=false \
  --label "org.opencontainers.image.revision=$commit" \
  --label "ci.dependency-lock-sha256=$lock" -)
CI_IMAGE_ID="$image" bin/ci
```

The image holds the frozen test bundle. The runner verifies its local ID,
platform, commit and lock digest. A fresh container downloads the current
advisory database. A separate offline container runs the Rails tests from
the committed archive, loads the library, builds the gem and loads the
unpacked copy. Neither container mounts the checkout. The gem stays in
temporary storage and is never published.

Find the audit in `tmp/ci/dependency-audit.txt` and the test XML in
`tmp/ci/junit/`. An unavailable audit, missing required suite, duplicate
test, skip or failure stops the run. When renaming a suite, update the
expected names in `bin/ci` and run `python3 -I ci/test_reports.py`.
The existing GitHub Actions workflows continue to run, including CodeQL
and scheduled dependency checks.
