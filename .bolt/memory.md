# Project memory

## Product intent & audience

- Static web page/site; no backend or API server is currently needed.
- A monorepo-style workspace existed that included an API server package; the user has deprioritized/removed it from the build pipeline (files retained for possible future use).
- Build pipeline centers on Vite with esbuild.

## Brand personality & voice

- No brand/voice signals provided yet.

## Visual design & UX direction

- No explicit design direction yet; no constraints or preferences inferred from this turn.
- Bundle-size note: a ~14 MB image is included in the site, causing build warnings — image optimization/compression may be worth recommending for performance and UX.

## Decisions, constraints & rationale

- Excluded the API server from the workspace package list so dependency installation skips it (its dependencies previously failed to resolve and broke installs). Files remain untouched for easy reinstatement later.
- Approved esbuild's postinstall/build script since the Vite-based site build depends on its binary.
- Verified end-to-end: installation succeeds and the static site builds successfully.

## Open questions & assumptions

- Assumption: the API server can be permanently dropped; confirm whether it should be deleted or kept dormant (currently kept).
- Assumption: static hosting/deployment target is fine with a large single-bundle; confirm if code-splitting or image optimization is desired given the 14 MB asset warning.
- No styling framework, design system, or content details known yet.