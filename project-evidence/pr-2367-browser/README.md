# PR #2367 browser evidence

Source PR: https://github.com/zts212653/clowder-ai/pull/2367
Tested code HEAD: `6375db50380845edeb6f95005c7c5ca576945386`

These unmodified screenshots were retained from the independent reviewer’s Chromium run against the real Next page, using controlled authenticated HTTP fixtures and synthetic data. Viewport: 1440 × 1000. Both proposals were open and created eight days earlier; their reminder threshold had elapsed.

- `01-before-approval.png`: F221 taste and F231 profile original cards offer their decision controls.
- `02-after-approval.png`: after one approve click per card, both original cards display 已批准. The run asserted two successful HTTP 200 approval responses, the exact F221 decisionDigest, and the F231 native approval path.
- `receipt.json`: original successful run receipt with the two POST payloads and no page errors.

This proves the frontend path under controlled HTTP fixtures, not a production data-store acceptance test. The visible Yuki’s Nest bottom reminder remains a known limitation tracked separately under #2128; these screenshots do not establish that reminder dismissal works.

Images are kept on this separate evidence branch; the PR’s code HEAD is unchanged.

## Integrity

- `01-before-approval.png`: SHA256 `ae6e467a438d60a72f8a68bf35fa5b3925713b31f296dce2257555f7d610f2e9`
- `02-after-approval.png`: SHA256 `0782bc70b3483998572e9225763e0c181727ca18e3583d5ee8767acf9293891a`
- `receipt.json`: SHA256 `661e0e28ebfdc3f8835876737d684d2ac11ec1dce4985f70463be4c1381a222f`
