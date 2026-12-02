# Decisions

| Date | Decision | Reason |
|---|---|---|
| 2026-11-24 | POC runs on branch `ema-poc` of `adobecom/da-events`; content only under `/drafts/ema-poc/`. | `drafts` is the team's play area; nothing reaches `stage`/`main` unless merged. |
| 2026-11-24 | Destination paths = `/drafts/ema-poc` + source path. | Keeps the source URL structure and isolates POC content. |
| 2026-11-24 | Reuse Milo, then event-libs blocks. | Matches how `da-events` loads blocks; gaps become event-libs work items. |
| 2026-11-25 | ~~New blocks in `da-events/events/blocks/`.~~ Superseded 2026-11-30. | |
| 2026-11-30 | New blocks go in `adobecom/event-libs`, branch `ema-poc`, named `summit-*`; tested on da-events pages with `?eventlibs=ema-poc`. | event-libs is the team's home for event blocks; da-events already supports loading any event-libs branch. |
| 2026-11-24 | Registration, sign-in, and live session data are out of scope. | They depend on ESP/ESL APIs and auth not needed to prove migration. |
| 2026-12-02 | Copied all `/drafts/ema-poc/` content to `adobecom/da-bacom` under `/drafts/summit-na/` (user request; exception to the `/drafts/ema-poc/`-only rule), and previewed it on bacom EDS. Layout: `/na` → `/drafts/summit-na/` (`index`), `/na/<page>` → `/drafts/summit-na/<page>`; fragments, media, gnav and footer under `/drafts/summit-na/`; internal links rewritten to the new paths. | Move the Summit pages into the bacom project structure. bacom loads Milo (C2) but not event-libs, so the `summit-*` blocks, C2 `image-links` / `event-card` / `event-carousel` and the c2-global styles don't render there yet. |
| 2026-12-02 | bacom needs a code change for the `/drafts/summit-na/` copies: da-bacom `main` loads event-libs only on `event-id` pages and only `EVENT_BLOCKS` (C1). Prepared change (branch `summit-na-eventlibs`, not pushed: no write access to adobecom/da-bacom): pages with `load-event-libs \| on` load event-libs, and on C2 pages use `EVENT_BLOCKS_C2` from `event-libs/v1/c2` plus `c2/styles/c2-global.css`; event pages unchanged. | The Summit blocks are C2-only; adding an `event-id` would load the C1 list and fetch event data for a non-existent event. |
