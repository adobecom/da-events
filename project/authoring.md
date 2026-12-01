# Authoring guide: migrated Adobe Summit pages (EMA POC)

How the summit.adobe.com migration was done, and how to author the migrated pages in DA.
Block details and commits: `project/blocks.md`. Paths and pages: `project/source-site.md`.

## How the migration was done

1. **Setup (2026-11-24/25).** Goal: prove summit.adobe.com (AEM Sites) can move into Document Authoring (DA) on Edge Delivery through the Experience Modernization Agent, without hand-authoring. Rules (`AGENTS.md`, `project/*.md`): content only under `/drafts/ema-poc/` (destination = `/drafts/ema-poc` + source path); reuse Milo, then event-libs; new block code only in `adobecom/event-libs` branch `ema-poc`, named `summit-*`; upload and preview only on explicit request; nothing published live.
2. **Scoping.** `sitemap.xml` has 30 URLs: 15 pages and 15 redirects (redirects not migrated). Pages grouped into 5 templates: info page, landing page, logo directory, form page, FAQ page.
3. **First pass.** Per template: sample page analysed, page parts mapped to Milo / event-libs blocks, import scripts written and run on all 15 pages, each compared with the source and the scripts corrected. Also built: gnav and footer, 3 speaker-grid fragments and 537 speaker-bio fragments, 4 hero videos and 11 sponsor logos. All uploaded to DA and previewed.
4. **Milo C2 and page-by-page fixes (2026-11-26 to 12-01).** All pages moved to Milo C2 (`foundation: c2`). Each difference found when comparing with the original was measured on the source, fixed in the import scripts or in event-libs, re-imported, checked in the preview, then uploaded on request.
5. **event-libs (`ema-poc`, draft PR #622 into `dev`).**
   - New C2 blocks: `summit-faq`, `summit-price-table`, `summit-quote-mosaic`, `summit-split-hero`, `summit-count-up`.
   - C2 support on existing blocks: `image-links`, `event-card` options, `event-carousel` with base-cards.
   - About 20 opt-in section and text styles in `c2/styles/c2-global.css`; none applies unless authored.

**Status.** 15 pages in DA and previewed on EDS, none published. View them with `?eventlibs=ema-poc` until PR #622 is merged. Known gaps:
- registration, sign-in and live session data (out of scope)
- pricing "Terms" and sponsor detail side panels
- the sponsor form (links to the source site)
- per-viewport hero videos
- minor spacing and line-break differences

## Authoring kitchen sink

### Before you edit
- Edit at https://da.live/#/adobecom/da-events/drafts/ema-poc, then **Preview** from DA.
- Check the preview URL with `?eventlibs=ema-poc`, and hard refresh (Cmd+Shift+R): styles can be cached for up to 2 hours.
- Every page needs a `Metadata` block with Title, Description, Image and **`foundation | c2`**. Without it, none of the styles below apply.
- Prefer default content (headings, paragraphs, images, links). Use blocks only for layout.

### Buttons and links
| You type | You get |
|---|---|
| Link alone in a paragraph, **bold** | Filled button (blue; white on dark sections) |
| Link alone in a paragraph, *italic* | Outline button |
| `#_button-fill` at the end of the link URL | Black pill on light sections, white pill on dark ones |
| Plain link | Text link |

### Sections (`Section Metadata` → `style`)
- **Layout:** `container` (page width); `two-up` / `three-up` / `four-up` card grids; `fill-last-row` stretches an odd last card.
- **Spacing:** `spacing-xs | sm | md | lg | xl | 2xl | 5xl`, optionally `-top` / `-bottom`. At 1440px: 32, 40, 48, 64, 124, 124, 240px.
- **Look:** `dark`, `scrim` (dark text background over a photo), a `background` row (image, or video link with `#_autoplay`).
- **Summit styles:**

| Style | Use for |
|---|---|
| `rounded-below` | On a photo opener: the next section overlaps it with rounded top corners |
| `rounded-overlap` | On a dark band: the section above gets rounded bottom corners |
| `summit-grid` | Card grid with 56px between rows |
| `media-natural` | Card photos keep their own shape (wide banners) |
| `media-portrait` | Portrait speaker photos |
| `photo-tile` | Agenda day tiles, schedule shown on hover |
| `summit-pair` | Hotel-style pair of narrow cards with outline buttons |
| `photo-quote` | Quote over a photo (photo in `background`) |
| `card-hover` | Speaker cards turn black on hover |
| `max-width-10` | Narrower centred content |
| `tab` row (e.g. `agenda, 1`) | Section is panel 1 of the `Tabs` block with that id |

### Text: `Rich Content (options)`
One cell holding eyebrow, heading, text and buttons. Options:

| Option | Effect |
|---|---|
| `heading-1`, `heading-3`, `heading-4` | Heading size |
| `center` | Centred text |
| `summit-intro` + `w-800`, `w-900`, `w-1000` or `w-1100` | Page intro sizes and width |
| `small-title` | Small title line above a large headline (home hero) |
| `inline-list` | Short list of facts side by side (event dates) |
| `list-columns` | List in two columns |
| `narrow-text` | Paragraphs at most 500px wide |

### Blocks
| Block | Structure |
|---|---|
| `Base Card` (`heading-super` stats, `badge-light`) | Cell 1: heading, text, link. Cell 2: image |
| `Event Carousel` | Before the cards in a section; the cards become one swipeable row |
| `Image Links` (`large` / `medium` / `small`, `ticker`) | Row 1: title. Then one linked logo per cell. `ticker` scrolls |
| `Tabs (center)` | Row 1: a list of tab labels. Row 2: `id` and the tab name. Sections join a tab via their `tab` metadata row |
| `Summit FAQ` | Optional h2 title row. Then one row per category: h3, then h4 questions with answers |
| `Summit FAQ (plain)` | No panel; grey rows with a +/x icon |
| `Summit FAQ (nested)` | Each h4 is itself a closed row (certification exams) |
| `Summit FAQ (courses)` | One row per course: h3, then description, product, *italic* Register link. An h3-only row is a group heading ("Morning sessions") |
| `Summit Price Table` | Row 1: h2 and note. One row per pass: name and note, then one cell per price (amount, **label** with date) |
| `Summit Quote Mosaic` | Row 1: quote (h2 starting with “) and attribution. Row 2: three cells of photos |
| `Summit Split Hero` (`media-end`) | One cell with the video link, one with text and buttons |
| `Summit Count Up` | Empty block after the stat cards; numbers count up whenever they come into view |
| `Modal Metadata`, `style` → `drawer` | In a speaker fragment: the bio opens as a right-hand panel |

### Media and fragments
- **Videos:**
  1. Upload the mp4 to `/drafts/ema-poc/media/` and preview it.
  2. Author the `…aem.page/…/media_<hash>.mp4` link it redirects to, with the URL as the link text.
  3. `content.da.live` links do not play.
- **Images:** paste them into the page and keep meaningful alt text.
- **Fragments:** reusable content goes in `/drafts/ema-poc/fragments/`; speaker bios are `fragments/speakers/<name>`.

### Cautions
- Stay inside `/drafts/ema-poc/`.
- Re-importing and uploading a page from the agent replaces direct DA edits to that page. Agree who owns a page before re-running an import.
- Registration, sign-in and live sessions still link to summit.adobe.com.
