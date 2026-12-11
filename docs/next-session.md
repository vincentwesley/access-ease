# Next session: AccessEase

## Status
- Status: Paused
- Updated: 2026-12-11
- This session: found why tests fail on main and fixed the last 3 end-to-end tests (stale heading list; a border check that only passed on a 125%-scaled display). Test-only change, no extension behaviour change. PR is built on top of PR #5.
- Next step: merge PR #5 (identity-check skip and Node 24 in CI), then the e2e test fix PR, then resume with the Chrome Web Store listing.
- Waiting on Vin: review and merge PR #5 and the e2e test fix PR; the decision to resume; a Chrome Web Store developer account (US$5).

## Current state
- Chrome side panel that makes any page easier to read: text size, contrast, a dyslexia-friendly font and calmer motion.
- v1.0.0 is built but has no Chrome Web Store listing yet. Last code change 2026-11-16 (test glob fix for Node 22+).
- 4 open Dependabot pull requests.
- Why main was red: commit 799b3b1 was saved under the name Claude, which the CI identity check rejects, and CI ran Node 20, which cannot expand the test globs. PR #5 fixes both.
- Another small add-on uses the name AccessEase; pick a more distinctive name before listing it.

## Ideas
- Plain-language mode using Chrome's on-device Rewriter API.
- Alt-text filler for images that lack alt text.
- Read-aloud with a small on-device text-to-speech model, highlighting each sentence.
