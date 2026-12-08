---
"strutvane": patch
---

`npx strutvane` now always suggests `npm create strutvane@latest` (#7). The pre-release `0.2.0-next.0` suggested `npm create strutvane@next`, but create-strutvane has had no `next` tag since every pre-1.0 release moved to `latest`, so the suggested command failed. This release is also the launcher's first plain 0.x version.
