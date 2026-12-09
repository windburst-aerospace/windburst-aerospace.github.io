# Project memory

## Product intent & audience

- Static website for **Windburst Aerospace** — a UK rocketry team. No backend/API server needed at runtime.
- Multi-page: homepage (hero, mission/projects sections), plus **Projects**, **Sponsors**, and a Members area.
- Build pipeline centers on Vite with esbuild; dev server runs on port 8080.

## Brand personality & voice

- Aerospace/rocketry tone implied by structure: mission-driven, team-focused landing content; no explicit copy/voice guidance yet.

## Visual design & UX direction

- Dark-themed landing page with multi-section layout (hero, mission/projects, links).
- Typography: **Inter**, bold tight-tracked headings.
- Heavy image asset (~14 MB) in the bundle; recommend compression for performance/first-load UX — user hasn't confirmed action yet.

## Decisions, constraints & rationale

- API server excluded from workspace packages so dependency installs skip it (its deps failed to resolve); files kept dormant for possible future use.
- Monorepo shared-catalog dependency references were unreliable — site dependencies were pinned directly to fix resolution failures.
- Approved esbuild's postinstall/build script; one package required its install step re-run manually to complete setup.
- Verified: installs succeed, dev server serves on 8080, build and type checks pass end to end.
- Note: no browser/screenshot capability — verification is via server responses and build output, not rendered pixels.

## Open questions & assumptions

- Confirm whether the dormant API server should be deleted outright or kept as-is.
- Confirm if the user wants the ~14 MB image compressed (offered; no answer yet), and whether code-splitting matters for the deployment target.
- No styling framework/design system details known beyond Inter + dark theme; Members area auth/content model unknown.