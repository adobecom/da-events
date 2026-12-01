# Blocks

Pages load blocks from Milo and event-libs at runtime. Use their names and authoring structures; read the block's JS to see which rows, cells, and variants it expects.

| Library | Blocks | Docs |
|---|---|---|
| [adobecom/milo](https://github.com/adobecom/milo) (`stage`) | `libs/blocks/` | Each block folder; Milo docs at milo.adobe.com |
| [adobecom/event-libs](https://github.com/adobecom/event-libs) (`dev`) | `event-libs/v1/blocks/` (C1), `event-libs/v1/c2/blocks/` (C2) | `AGENTS.md`, `docs/architecture/blocks.md` |

## Mapping from Summit page patterns

| Summit pattern | Block | Library |
|---|---|---|
| Hero with video background and register CTA | `marquee` | milo |
| Text + image side by side | `media`, `z-pattern` | milo |
| Card grids (topics, persona tiles) | `card`, `editorial-card`, `bento-cards` | milo / event-libs |
| Speaker grid with detail panel | `profile-cards` | event-libs |
| Agenda / session list | `event-agenda`, `sessions-hub` | event-libs |
| Sponsor logo grid | `event-partners` | event-libs |
| Venue, hotels, maps | `venue-map`, `venue-additional-info`, `event-map` | event-libs |
| FAQ | `accordion` | milo |
| Pricing / pass comparison | `table`, `comparison-table` | milo |
| Tabs (in person vs. online) | `tabs` | milo |
| Promotional banners | `promotional-content`, `notification` | event-libs / milo |
| Modal / side panel | `modal` | milo |
| Icons with text | `icon-block` | milo |
| Section layout and backgrounds | `section-metadata` | milo |

## Gaps

When no Milo or event-libs block fits, add a row below with the source URL, what's missing, and the closest block used (or the new `summit-*` block created in event-libs `ema-poc`).

| Source page | Missing capability | Closest block used |
|---|---|---|
| `https://summit.adobe.com/na/hotels/` | Author-typed list of several hotels (image, name, address, nightly rate, optional link). event-libs `venue-additional-info` and `event-map` render one venue from event metadata/API data; `venue-map` only lays out image columns. | Milo `card` (one per hotel) in a `two-up` section |
| `https://summit.adobe.com/na/hotels/` | Room booking happens in registration (out of scope); no booking widget on the page. | Plain "Register" link to `/drafts/ema-poc/na/pricing` |
| `https://summit.adobe.com/na/sponsors/` | Author-typed sponsor logo grid by tier. event-libs `event-partners` renders only from the event's `sponsors` metadata (API), so authored logos can't use it; the sponsor detail side panel (description, socials) has no block. | event-libs `image-links` **C2** (added on event-libs `ema-poc`): one block per tier, `Image Links (large|medium|small)`, uncropped linked logos; each tier in its own section for spacing |
| `https://summit.adobe.com/na/agenda/`, `/na/summit-online/` | "View in-person / online agenda" toggle (JS, `href="#"`) switching two agenda views. | Two buttons kept as-is; Milo `tabs` could replace them in a later pass |
| `https://summit.adobe.com/na/agenda/` | Agenda day cards with expand/hover reveal of the schedule. | Milo `editorial-card` (one per day), schedule always visible |
| `https://summit.adobe.com/na/agenda/`, `/na/summit-online/` | Animated quote + photo mosaic. | Milo `columns` (quote \| unique photos), no animation |
| `https://summit.adobe.com/na/pricing/` | Quote carousel (slick) with autoplay/paging; "Terms" side panels on passes; intro text personalised by query string (`-tapa`, `-mailing`). | Milo `marquee (large)` for the one real slide; Milo `table` without the Terms panels; only the default intro kept |
| `https://summit.adobe.com/na/summit-online/` | Two-column benefit list inside the dark promo band. | Milo `marquee (dark)` with one merged list |
| `https://summit.adobe.com/na/` | Background video hero with tablet/mobile video sources and pause control; personalised offer text (`-tapa`, `-mailing`). | C2: Rich Content + `section-metadata` `background` = desktop mp4 link (`…aem.page/drafts/ema-poc/media/media_<hash>.mp4#_autoplay`, see `project/content.md` Videos); also `/na/speakers/online/`, `/na/faq/online/`, `/na/sponsors/online/`; tablet/mobile sources, poster and personalised offer dropped |
| `https://summit.adobe.com/na/` | Experience pods: photo above text. | event-libs C2 `event-card` with new opt-in options (event-libs `ema-poc`): `Event Card (media-auto, card-fluid, card-tile, card-rich)`, wide pod adds `list-columns`; rows in `two-up, product-grid` sections 8px apart |
| `https://summit.adobe.com/na/` | Auto-scrolling sponsor logo ribbon with pause button. | event-libs `image-links` C2 `ticker` variant (event-libs `ema-poc`): auto-scrolling row, Pause/Play, static under reduced motion |
| `https://summit.adobe.com/na/speakers/online/` | Searchable, filterable speaker lineup with bio panel. event-libs `profile-cards` renders only from the event's `speakers` metadata (API). | Milo `card` per speaker: 36 headliners on the page, 569 speakers in 3 fragments (`/drafts/ema-poc/fragments/speakers-online-1..3`, max 200 images per document); filters and bios dropped |
| `https://summit.adobe.com/na/certifications/` | Nested exam accordions inside each category. | Milo `accordion`, nested items flattened into each panel |
| `https://summit.adobe.com/na/become-a-sponsor/` | Sponsorship interest form (Salesforce web-to-lead). event-libs `events-form` is the event RSVP form; Milo `marketo`/`faas` need a configured form. | Default content (form heading and intro); fields dropped |
| `https://summit.adobe.com/na/become-a-sponsor/` | Adobe TV video beside text. | Milo `media` with a `video.tv.adobe.com` link (Milo adobetv embed) |
| `https://summit.adobe.com/na/sponsors/online/` | 2026 sponsor tiers with detail side panel. | event-libs `image-links` C2 per tier (event-libs `ema-poc`); logos link to the sponsor site. 11 SVG logos over Edge Delivery's SVG limit were rendered to PNG and stored at `/drafts/ema-poc/media/sponsors-online/` |

## New blocks in event-libs

Blocks created for this POC in `adobecom/event-libs`, branch `ema-poc`, under `event-libs/v1/blocks/` and registered in `EVENT_BLOCKS` (`event-libs/v1/libs.js`). Test with `?eventlibs=ema-poc`. Keep each entry short: name, purpose, authoring structure, pages that use it.

C2 pages (`foundation: c2`) load only `EVENT_BLOCKS_C2` from `event-libs/v1/c2/blocks/`, so the POC's C2 work went there (approved 2026-11-30): a C2 version of the existing `image-links`, and opt-in options on the existing C2 `event-card`. No new block names.

| Block | Purpose | Authoring | Used on |
|---|---|---|---|
| `image-links` (C2, new implementation of an existing block) | Uncropped, linked logo grid for sponsor tiers and the scrolling ribbon. Commit `90347e5f`. | Same as C1: row 1 title (heading, may be empty), then cells with one linked logo each (alt = sponsor name). Variants `large`, `medium` (default), `small`; `ticker` = auto-scrolling row with Pause/Play. No vertical spacing outside the block: use section metadata. | `/drafts/ema-poc/na/sponsors`, `/drafts/ema-poc/na/sponsors/online`, `/drafts/ema-poc/na` (ticker) |
| `event-card` (C2, opt-in options on an existing block) | Feature tiles with uncropped photos and rich text (Summit experience pods). Commit `af16d758`; session cards unchanged. | Rows: [picture] then [heading, paragraphs, optional list, link-only paragraph = CTA]. Options: `media-auto`, `card-fluid`, `card-tile`, `card-rich`, `list-columns`; put cards in `two-up, product-grid` sections. | `/drafts/ema-poc/na` |
| `event-carousel` (C2, base-card support on an existing block) | /na featured speakers: one swipeable row with prev/next arrows at the top right, like the source slick carousel. Commit `5cfc0a5e`; event-card carousels unchanged. | An empty `Event Carousel` block directly before the Base Cards, in a section without an `-up` style or `container` (the row runs to the edge); 1.5 / 2.5 / 4.5 / 5.5 / 6.5 cards per view. | `/drafts/ema-poc/na` |
| `media-portrait` section style (C2, opt-in style in `c2/styles/c2-global.css`) | Portrait speaker photos (309:377) like the source featured speakers, instead of Milo's 4:3; carousel cards also stretch to equal height. Commit `22607c11`. | Section metadata `style: …, media-portrait` on a section of Base Cards. | `/drafts/ema-poc/na` (featured speakers). `/na/speakers/online` keeps 4:3 (source uses square photos there). |
| `inline-list` rich-content option (C2, opt-in style in `c2/styles/c2-global.css`) | Hero dates side by side like the source (`.max-marquee-dates`): no bullets, 36px apart from 768px, stacked below. Commit `165f4976`. | `Rich Content (heading-1, inline-list)` with the dates as a list, one item per date (`March 22<br>Preconference in Las Vegas`). | `/drafts/ema-poc/na` hero |
| `small-title` rich-content option (C2, opt-in style in `c2/styles/c2-global.css`) | /na hero text sizes like the source: the h1 "Adobe Summit — The Customer Experience Conference" as a 16px/800 title line, the next paragraph "Join leaders…" as the headline (display font, 40px below 768px, 48px from 768px, 435px wide from 1024px). Commit `047dec93`. | `Rich Content (heading-1, …, small-title)`: h1 first, then the headline paragraph. The h1 stays the page heading. | `/drafts/ema-poc/na` hero |
| `rounded-overlap` section style (C2, opt-in style in `c2/styles/c2-global.css`) | The white area's 32px rounded bottom corners over the dark promo band (source `.max-rounded-bottom-wrapper`). Commit `1fd00745`. | Section metadata `style: dark, …, rounded-overlap` on the dark band; the section before it gets the corners. | `/drafts/ema-poc/na/agenda`, `/drafts/ema-poc/na/summit-online` |
| `max-width-10` section style (C2, opt-in style in `c2/styles/c2-global.css`) | Section content in 10 of 12 columns, centred (summit-online day cards). Commit `1fd00745`. | Section metadata `style: container, …, max-width-10`. | `/drafts/ema-poc/na/summit-online` |
| `list-columns` rich-content option (C2, opt-in style in `c2/styles/c2-global.css`) | A list in two 375px columns from 768px (upgrade band benefits). Commit `1fd00745`. | `Rich Content (list-columns)` with one list. The band background (3 images: mobile / tablet / desktop) is a section-metadata `background` row. | `/drafts/ema-poc/na/summit-online` |
| `summit-intro` rich-content option (C2, opt-in style in `c2/styles/c2-global.css`) | Info-page intro text like the source `.max-marquee`: eyebrow 16px/800 grey, heading wrapped normally (80px from 768px), description 16/18/20px as wide as the intro; `w-800` / `w-900` / `w-1000` / `w-1100` = the source intro width from 1024px. Commit `2987d878`. | `Rich Content (heading-1, center, summit-intro, w-<px>)`. | `/drafts/ema-poc/na/agenda` (w-800), `/na/pricing` (w-900), `/na/sponsors` (w-1000), `/na/summit-online` (w-1100) |
| `summit-count-up` (C2, new block) | Attend stats count up from 0 when scrolled into view, like the source (no Milo / event-libs block animates numbers). Commit `061bc84e`. | An empty `Summit Count Up` block after the `Base Card (heading-super)` stat cards, in the same section (hidden, no grid cell). | `/drafts/ema-poc/na/attend` |
| `media-natural` section style (C2, opt-in style in `c2/styles/c2-global.css`) | Base-card photos keep their own shape (no 4:3 crop), so the full-row banner card isn't cropped tall. Commit `061bc84e`. | Section metadata `style: container, two-up, fill-last-row, media-natural, …` (Milo `fill-last-row` makes the last odd card span both columns). | `/drafts/ema-poc/na/attend`, `/na/certifications`, `/na/preconference` |
| `photo-quote` section style (C2, opt-in style in `c2/styles/c2-global.css`) | Quote banner like the source `.max-quote-carousel`: banner height per breakpoint, quote kept left of the photo's subject at the source width/size, hanging opening quote. Commit `5c801c58`. | Section metadata `style: dark, scrim, container, spacing-2xl, photo-quote` and `background` with 3 photos (mobile / tablet / desktop); one `Rich Content` with the quote as h2 (starting with “) and the attribution. | `/drafts/ema-poc/na/attend`, `/drafts/ema-poc/na/pricing` |
| `summit-quote-mosaic` (C2, new block) | Quote beside the scrolling photo mosaic (source `.max-quote-animation`): 3 photo columns drifting past each other on scroll from 1024px, static staggered layout below and under reduced motion; replaces Milo `social-proof` with one photo (no Milo / event-libs block lays out a moving mosaic). Commit `326ef3e0`. | `Summit Quote Mosaic`: row 1 = quote h2 (starts with “) + attribution; row 2 = three cells, each with that column's photos (3 each, alt empty). Section metadata `style: dark`. | `/drafts/ema-poc/na/summit-online`, `/drafts/ema-poc/na/agenda` |
| `summit-price-table` (C2, new block) | Pricing panels ("Full conference passes", "Preconference and add-ons") like the source `.pricing-table-module`; replaces base-cards with bullet lists (no Milo / event-libs price table). Commit `7cf10b9d`. | `Summit Price Table`: row 1 = h2 + note; then one row per pass: cell 1 = name paragraph + note paragraph, then one cell per price (amount paragraph + label paragraph, e.g. `<strong>Early Bird</strong> thru Dec 31`). Own section, `container`. The group-pass "Terms" side panel is not migrated. | `/drafts/ema-poc/na/pricing` |
| `summit-grid` section style (C2, opt-in style in `c2/styles/c2-global.css`) | Card grids spaced like the source `.information-grid`: 56px between rows from 768px, `three-up` = 2 columns from 768px and 3 from 1024px, photos in the source's fixed 768:610 shape. Commits `8a47653a`, `3aa2dac1`. | Section metadata `style: container, three-up, summit-grid, …`. | `/drafts/ema-poc/na/agenda` (9 cards), `/drafts/ema-poc/na/summit-online` (3 cards) |
| Milo C2 `tabs` (agenda in-person / online toggle) | The source's "View in-person agenda" / "View online agenda" toggle shows one set of day cards at a time (4 in-person, 2 online). | `Tabs (center)` after the heading: row 1 = list of the two labels, then `id | agenda`; the in-person and online day-card sections carry section metadata `tab | agenda, 1` / `agenda, 2`. No new code. summit-online keeps its two buttons (real links). | `/drafts/ema-poc/na/agenda` |
| `photo-tile` section style (C2, opt-in style in `c2/styles/c2-global.css`) | Agenda day cards like the source grid: photo tile (400:582), type as a translucent badge, day in white on the photo, schedule revealed on hover/focus over a dark overlay (always visible without hover). Commits `8714ee57`, `3aa2dac1` (two tiles in a four-up grid are centred). | Section metadata `style: container, four-up, photo-tile, …`; `Base Card` with eyebrow paragraph (type), h3 (day), list (schedule), photo; `Base Card (badge-light)` for the white Preconference badge. | `/drafts/ema-poc/na/agenda` (in-person and online days) |
| `drawer` modal style (C2, opt-in style in `c2/styles/c2-global.css`) | Speaker bio opens as a full-height right-hand panel like the source off-canvas (375px below 1024px, 537px from 1024px; slides in; black 50% curtain). Commit `1166afe8`. | In the modal's fragment, a `Modal Metadata` block with `style | drawer` (Milo `modal-metadata`). | 537 speaker fragments `/drafts/ema-poc/fragments/speakers/<slug>` (opened from `/drafts/ema-poc/na` and `/drafts/ema-poc/na/speakers/online`) |
| `card-hover` section style (C2, opt-in style in `c2/styles/c2-global.css`) | Speaker card hover: black card, white text, "+" icon, whole card clickable. Commit `e3476c61`. | Section metadata `style: …, card-hover` on sections of Base Cards. | `/drafts/ema-poc/na`, `/drafts/ema-poc/na/speakers/online` and its 3 fragments |

The interim da-events blocks `summit-sponsor-logos` and `summit-feature-grid` were removed from `events/blocks/` on 2026-11-30, once the event-libs `ema-poc` branch was live on Edge Delivery and `/na`, `/na/sponsors` and `/na/sponsors/online` were re-uploaded with `Image Links` / `Event Card`. Until PR adobecom/event-libs#622 reaches event-libs `main`, preview those pages with `?eventlibs=ema-poc`.
