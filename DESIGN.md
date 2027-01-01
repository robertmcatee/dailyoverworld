# Daily Overworld — Design

Register: **Games** — its own colours, no estate ribbon, by rule.
One file: `index.html` (page, style, and data in a single document),
live at robertmcatee.net/dailyoverworld/. This file describes the code
as read on 2027-01-01.

## Palette (CSS variables, `:root`)

- `--bg:#e9ede0; --paper:#fbfaf3; --paper2:#f1ecd9; --ink:#1c2416;
  --muted:#5b6650; --line:#1c2416` (`--line` always equals `--ink`)
- Accents: `--grass:#5da233; --grass-d:#3e7a1f; --dirt:#8a5a33;
  --stone:#6b7280; --gold:#e8a91c; --red:#c73e2e; --blue:#2f7fc1;
  --purple:#6d4fc2; --pink:#e88bb0`
- `--card:#ffffff; --shadow:5px 5px 0 var(--ink)`
- X-card colours: `--x-bg:#ffffff; --x-ink:#0f1419`
- Each Compendium entry also carries its own `color` hex in the data,
  used at 13% (`color+'22'`) as its tile ground.

## Dark mode

Automatic only — there is no toggle and nothing is saved
(no `localStorage` anywhere in the file). `<meta name="color-scheme"
content="light dark">` plus `@media (prefers-color-scheme: dark)`
remaps: `--bg:#131711; --paper:#1d241a; --paper2:#252e20;
--ink:#eef2e4; --muted:#a8b39a; --line:#eef2e4; --card:#1e261b;
--shadow:5px 5px 0 #000; --x-bg:#15202b; --x-ink:#e7e9ea`. The accent
variables do not change. Two spot overrides ride along: the hero
headline highlight goes from `#cfe8a8` to `#2e4a1e`, and the Bedrock
blue in the editions grid goes from `--blue` to `#7db8e8`. Fixed dark
panels (`#20291a`, `#1f2b18` grounds) stay dark in both schemes.

## Type

Loaded from Google Fonts: **Bitter** (600, 800, 900; italic 600) for
headings, **Inter** (400–700) for body, **IBM Plex Mono** (500, 700)
for labels, data, and the dateline. Body: Inter/system-ui, line-height
1.55. Headings: Bitter, line-height .95. Hero h1 is
`clamp(44px,6vw,76px)` at weight 900; section h2 32px/900; today's-card
h3 38px. Dateline, kickers, tags, and field labels are IBM Plex Mono,
uppercase, letter-spaced (.06–.14em), 11–12.5px.

## Layout rules in the code

- `.wrap{max-width:1180px;padding:0 18px 56px}`. The visual language is
  hard borders and offset shadows throughout: 2–2.5px solid `--line`
  borders, `box-shadow:var(--shadow)` (5px 5px 0), no border-radius on
  cards and panels (the X-style card image and profile avatar are the
  exceptions: 14px and 50%).
- Dateline: flex row under a 3px `--ink` rule; the date sits in an
  inverted `--ink` block.
- Hero: two-column grid (1.05fr / .95fr) in one bordered panel; copy
  left, full-bleed art right (min-height 320px) with a bordered
  caption chip.
- Rhythm strip: 7 columns, one cell per weekday; today's cell is
  `--gold` with `#1c2416` text.
- Today section: `.two` grid, 1.25fr / .85fr — today's card beside the
  beacon reckoner (calculator); the editions panel (Java / Bedrock)
  follows full width.
- Compendium: search input plus filter buttons (All, Mobs, Biomes,
  Workbench, Structures, Farms, Gear, Enchantments — `data-f` values
  `all, mob, biome, block, structure, farm, gear, enchant`). Grid is
  `repeat(3,1fr)`, gap 14px. Each entry card: 2px border, 4px 4px 0
  shadow, 52px tile, type tag, stat chips (HP / danger / where),
  drops line, tip, and a Bedrock note where the editions differ.
- Data drives everything: `var ENTRIES` (61 entries in the code as
  read) and `var CARDS` (dated cards; as read, 15 cards from
  2026-12-26 to 2027-01-10, with no card dated 2026-12-27). Today's
  card is selected by exact date; past cards go to the archive list.
- Breakpoints: at 900px the hero, `.two`, and editions grids stack
  and the Compendium drops to 2 columns (rhythm to 2, last cell full
  width); at 560px the Compendium and fact grid drop to 1 column.
  `@media (prefers-reduced-motion: reduce)` kills all transitions.
  Touch targets: controls at least 36px, buttons 44px.

## Estate kit status

**Not on the kit, by rule.** No `assets/estate` reference, no ribbon
placeholder, no estate footer in the code, and none in the live page
HTML (grep for `estate` on both, 2027-01-01: zero hits). Games carry
no ribbon. Its footer is its own two-span footer (almanac line +
@DailyOverworld), not the grouped footer.

## Contradictions on record

- None against the register story: own palette, no ribbon, no kit.
- One data note, recorded as found: the `CARDS` array as read has no
  card for 2026-12-27, so that date has no card of its own in the code.

Design changes are made in this file first, then in code.
