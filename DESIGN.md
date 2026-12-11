# Kopi 101 — DESIGN.md

> **Theme:** a barista's field notebook on warm paper. Cream pages, espresso ink, one ripe-cherry accent, and chapter colours that roast from green leaf to espresso as the reader moves from farm to cup.
>
> **Based on:** Refero Styles "Superr" (warm schoolyard notebook: cream canvas, one marker accent, chunky lowercase display, handwritten captions, stickers), with the editorial serif display cue from Refero "Steep". Rebuilt for Kopi 101: own palette, own fonts (all free on Google Fonts), and extra components for learning content. No source brand names, logos or imagery are used.
>
> **Language:** this file is in English for the coding agent. All UI copy on the site stays in Indonesian, casual and friendly ("lu/gw" is fine in barista notes, neutral Indonesian everywhere else).

## Overview

Kopi 101 is a one-page interactive guide, "Dari kebun ke cangkir", split into six chapters (babak): Kenalan, Dari kebun, Industri, Sangrai & seduh, Di cangkir, Buka usaha. It has timelines, flip cards, swipe games, quizzes, sliders, calculators, tables, a glossary and a progress counter ("paham").

The look must feel hand-made and tactile, like a notebook a barista keeps on the counter: paper, ink, stamps, marker highlights and margin notes. It must never look like a SaaS landing page or a generic Tailwind template.

Three ideas carry the whole design:

1. **Paper and ink.** Cream canvas, espresso-dark ink for text and every border. Structure comes from 1.5px ink lines and hard offset shadows, not from soft grey shadows.
2. **One accent.** Ceri (ripe coffee cherry red) is the only functional accent colour: links, focus, active states, the one key action. Everything else is ink on paper.
3. **The roast ramp.** Each babak owns one colour from the bean's journey (leaf → green bean → light → medium → dark → espresso). Chapter colours mark where you are: the chapter opener band, chapter number, progress bar segment and small chapter tags. They never replace the ceri accent for actions.

---

## Tokens: Colors

### Paper (surfaces)

| Name | Value | Token | Role |
|---|---|---|---|
| Kertas | `#FBF7F1` | `--color-kertas` | Page canvas. Never use pure white as the page background. |
| Busa | `#F3EADF` | `--color-busa` | Alternate section band, table header, input fill, hover tint. |
| Krema | `#FFFDF9` | `--color-krema` | Raised cards, quiz cards, popovers, calculator "struk". |
| Garis | `#D9CAB8` | `--color-garis` | Soft hairline dividers inside cards and tables (decorative only, never the only boundary of an interactive element). |

### Ink (text and structure)

| Name | Value | Token | Role | Contrast on Kertas |
|---|---|---|---|---|
| Ampas | `#231912` | `--color-ampas` | Body text, all structural borders, icons, hard shadows. | 16.1:1 |
| Tubruk | `#2B1A0E` | `--color-tubruk` | Display and headings. | 15.7:1 |
| Seduh | `#6B5747` | `--color-seduh` | Secondary text, captions, helper text, meta. | 6.4:1 |

### Accent (functional, the only one)

| Name | Value | Token | Role | Contrast on Kertas |
|---|---|---|---|---|
| Ceri | `#B8321D` | `--color-ceri` | Links, focus ring, active tab, selected state, the single key CTA per view, "salah" (wrong) state. | 5.6:1 |
| Ceri Tua | `#93260F` | `--color-ceri-tua` | Hover/pressed for anything Ceri. | 7.8:1 |

### Highlight and decoration

| Name | Value | Token | Role |
|---|---|---|---|
| Stabilo Madu | `#F5CF6B` | `--color-stabilo` | Marker highlight behind key words and glossary terms (honey-process yellow). Text on it stays Ampas (11.5:1). Background only, never text. |
| Stiker Biru | `#3E6FA8` | `--color-stiker-biru` | Decorative stickers and illustrations only. |
| Stiker Daun | `#7FA05A` | `--color-stiker-daun` | Decorative stickers and illustrations only. |

Sticker colours never appear on buttons, links, states or data.

### Roast ramp (one colour per babak)

| Babak | Name | Value | Token | Contrast on Kertas |
|---|---|---|---|---|
| 1 Kenalan | Daun | `#1F4A32` | `--babak-1` | 9.4:1 |
| 2 Dari kebun | Green Bean | `#56652E` | `--babak-2` | 6.0:1 |
| 3 Industri | Light Roast | `#8E5424` | `--babak-3` | 5.7:1 |
| 4 Sangrai & seduh | Medium Roast | `#74401F` | `--babak-4` | 7.9:1 |
| 5 Di cangkir | Dark Roast | `#4D2B17` | `--babak-5` | 11.8:1 |
| 6 Buka usaha | Espresso | `#2A1A10` | `--babak-6` | 15.7:1 |

Each babak also gets a tint for its opener band background: `--babak-N-tint` = the babak colour mixed 10% into Kertas, e.g. `color-mix(in oklab, var(--babak-1) 10%, var(--color-kertas))`.

Every ramp colour passes 4.5:1 as text on Kertas, and Kertas text on every ramp colour passes too, so they can be used as filled bands with cream text.

Set the current chapter with one variable on the section, e.g. `<section data-babak="3">` → `--babak: var(--babak-3)`. Components read `var(--babak)` so they pick up the right chapter colour automatically. If the current code already has per-chapter colours, replace them with these tokens.

### States

| State | Colour | Must also show |
|---|---|---|
| Benar (correct) | `--babak-1` Daun text/border, Daun tint fill | ✓ icon + the word "Benar" |
| Salah (wrong) | `--color-ceri` text/border, Ceri 8% tint fill | ✕ icon + the word "Belum tepat" |
| Info / catatan | Ampas on Busa | ⓘ icon |
| Peringatan (data estimasi, disclaimer) | Ampas on Stabilo 35% tint | ! icon |

Never signal state by colour alone.

---

## Tokens: Typography

All fonts are free on Google Fonts.

### Families

| Token | Family | Weights | Role |
|---|---|---|---|
| `--font-display` | **Fraunces** (variable; set `font-variation-settings: "SOFT" 100, "WONK" 1`) | 600, 700 | Hero, chapter titles, section headings. Always lowercase. Soft, chunky, a little wonky: it should feel like a café chalkboard printed in ink. Fallback: Georgia, serif. |
| `--font-body` | **Geist** | 400, 500, 600 | Body text, UI, buttons, tables, quiz options. Fallback: system-ui, sans-serif. |
| `--font-tangan` | **Caveat** | 500, 600 | Handwritten barista notes, margin captions, sticker labels, arrow captions. Max 2 lines, never body text. Fallback: cursive. |
| `--font-angka` | **Geist Mono** | 400, 500 | Numbers that matter: stats, temperatures, ratios, prices, years on the timeline, calculator results, chapter numbers, small uppercase labels. Use `font-variant-numeric: tabular-nums`. |

### Type scale

Desktop sizes; on mobile use the `clamp()` values in Quick Start.

| Role | Family | Weight | Size | Line height | Letter spacing | Token |
|---|---|---|---|---|---|---|
| Display (hero) | Fraunces | 700 | 96px | 1.0 | -0.02em | `--text-display` |
| H1 (babak title) | Fraunces | 700 | 64px | 1.05 | -0.015em | `--text-h1` |
| H2 (section) | Fraunces | 600 | 44px | 1.1 | -0.01em | `--text-h2` |
| H3 (sub-section, card title) | Fraunces | 600 | 28px | 1.2 | 0 | `--text-h3` |
| H4 (small heading) | Geist | 600 | 20px | 1.3 | 0 | `--text-h4` |
| Lead | Geist | 400 | 20px | 1.55 | 0 | `--text-lead` |
| Body | Geist | 400 | 17px | 1.65 | 0 | `--text-body` |
| Small | Geist | 400 | 15px | 1.5 | 0 | `--text-small` |
| Caption | Geist | 500 | 13px | 1.4 | 0.01em | `--text-caption` |
| Label (uppercase) | Geist Mono | 500 | 12px | 1.2 | 0.08em | `--text-label` |
| Angka besar (stat) | Geist Mono | 500 | 48px | 1.0 | -0.02em | `--text-stat` |
| Tangan (note) | Caveat | 600 | 24px | 1.2 | 0 | `--text-tangan` |

Rules:
- Headings are lowercase in the markup text itself ("dari kebun ke cangkir."), not via `text-transform`, so screen readers and copy-paste stay natural. Proper nouns keep their capital (Gayo, Toraja, Pakis 1919).
- Headings end with a full stop when they are a sentence, like the hero.
- Reading measure: body paragraphs max `68ch`.
- Never use more than 3 families on one card.

---

## Tokens: Spacing & Shapes

### Spacing scale (4px base)

`--space-1` 4px · `--space-2` 8px · `--space-3` 12px · `--space-4` 16px · `--space-5` 20px · `--space-6` 24px · `--space-8` 32px · `--space-10` 40px · `--space-12` 48px · `--space-16` 64px · `--space-24` 96px · `--space-32` 128px

| Use | Value |
|---|---|
| Section gap (desktop / mobile) | 96px / 64px |
| Babak opener padding | 64px / 40px |
| Card padding | 28px / 20px |
| Gap between cards | 20px |
| Element gap inside a card | 12px |
| Max content width | 1200px |
| Reading column | 68ch, left-aligned |
| Gutter | 24px / 16px |

### Border radius

| Element | Radius | Token |
|---|---|---|
| Inputs, slider thumb box, table | 10px | `--radius-input` |
| Cards (content, quiz, glossary, calculator) | 16px | `--radius-card` |
| Babak opener band | 32px | `--radius-band` |
| Footer band | 48px top corners | `--radius-footer` |
| Buttons, chips, tags, stickers | 999px | `--radius-pill` |
| Images | 12px | `--radius-image` |

### Borders

- Structural border: `1.5px solid var(--color-ampas)` on cards, buttons, inputs, chips. This is the main way things are separated.
- Soft divider inside a card: `1px solid var(--color-garis)`.
- Struk (receipt) divider in calculators: `1.5px dashed var(--color-ampas)`.

### Shadows (hard ink, notebook-style)

| Token | Value | Use |
|---|---|---|
| `--shadow-none` | none | Default for static content cards. |
| `--shadow-ink` | `3px 3px 0 var(--color-ampas)` | Interactive cards and buttons at rest. |
| `--shadow-ink-hover` | `5px 5px 0 var(--color-ampas)` | Hover (with `translate(-2px,-2px)`). |
| `--shadow-ink-press` | `0 0 0 var(--color-ampas)` | Active/pressed (with `translate(3px,3px)`). |
| `--shadow-float` | `0 10px 24px -12px rgb(35 25 18 / 0.35)` | Popovers and the glossary tooltip only. |

No blurry grey drop shadows on cards. If something is clickable, it has the ink border and ink shadow; if it isn't, it has neither shadow nor hover.

---

## Components

### Top bar + progress ("paham")
**Role:** site name, chapter jump links, progress counter.
Sticky, Kertas at 92% opacity with `backdrop-filter: blur(6px)`, bottom border 1.5px Ampas. Left: "kopi 101" in Fraunces 600 22px. Center (desktop): six chapter links as small mono labels "01 kenalan … 06 buka usaha"; the current one shows a 3px underline in `var(--babak)`. Right: the paham counter as a round stamp (pill, 1.5px Ampas border, Geist Mono "12 paham"). Under the bar, a 4px progress track split into six segments, each filled in its babak colour as the reader completes items.

### Hero
**Role:** first screen.
Kertas background, left-aligned. Label "kopi 101 · dari pakis 1919" in mono uppercase. Display headline "dari kebun ke cangkir." in Fraunces 700 96px, with one word on Stabilo marker highlight. Lead paragraph max 52ch. Primary button "mulai belajar" + text link "lihat peta belajar →". On the right, a photo or illustration of a coffee cherry branch with 2–3 rotated stickers and one Caveat note with a hand-drawn arrow ("ini ceri kopi, bukan biji!").

### Babak opener
**Role:** marks the start of each chapter.
Full-width band, `--radius-band`, background `var(--babak)`, text Kertas. Top-left: "babak 03" in Geist Mono 14px uppercase. Title in Fraunces 700 64px lowercase. One-line summary in Geist 20px. Right side: a large outlined chapter numeral ("03") in Fraunces 200px with only a 1.5px Kertas stroke and transparent fill, or a single bean illustration whose colour matches the roast stage. Below the band, the chapter's section chips.

### Button
**Role:** actions.
- **Primary:** Krema fill, 1.5px Ampas border, Ampas text, Geist 600 16px, padding 12px 22px, pill radius, `--shadow-ink`. Hover lifts, press sinks (see Shadows).
- **Key action (max one per view):** Ceri fill, Kertas text, Ampas border, `--shadow-ink`. For "cek jawaban", "hitung", "mulai kuis".
- **Ghost:** transparent, no border, Ampas text, underline on hover only.
- **Text link:** Ceri text, no underline at rest inside navigation, underlined (2px, offset 3px) inside body text; arrow "→" for forward links.
- Disabled: Busa fill, Seduh text, dashed Garis border, no shadow.

### Chip / tag
**Role:** section jump links, filters (country passport, brewing methods), category labels.
Pill, 1.5px Ampas border, Geist 500 14px, padding 6px 14px. Selected: `var(--babak)` fill with Kertas text. Filter chips scroll horizontally on mobile.

### Content card
**Role:** default container for explanations.
Krema fill, 1.5px Ampas border, `--radius-card`, padding 28px, no shadow (static). Optional mono label on top ("HULU", "PASCAPANEN").

### Marker highlight
**Role:** emphasise 1–4 key words in a paragraph or heading.
`background: linear-gradient(transparent 55%, var(--color-stabilo) 55%)` with 2px horizontal padding and `box-decoration-break: clone`. Max one per paragraph, one per heading.

### Catatan barista (handwritten note)
**Role:** friendly tip, margin note, "fun fact" voice.
Caveat 600 24px in Ampas, max 2 lines, optional hand-drawn SVG arrow (1.5px Ampas stroke, round caps) pointing at the thing it explains. Rotated -2deg. Placed in margins on desktop; inline under the element on mobile. Never carry essential information only here.

### Sticker
**Role:** decoration and achievement badges.
Pill or circle shapes, 1.5px Ampas border, fill from Stiker Biru, Stiker Daun, Stabilo or Krema, label in Caveat or Geist Mono. Random rotation between -6deg and 6deg (static, set per sticker). Max 3 stickers per viewport. Achievement stickers ("lulus babak 2") appear when a chapter quiz is completed.

### Istilah (glossary term, inline)
**Role:** inline coffee jargon in body text (e.g. "natural process", "cupping", "SCA").
Text gets a 1.5px dotted Ampas underline. On hover/focus/tap it opens a popover: Krema card, 1.5px Ampas border, `--radius-card`, `--shadow-float`, max 280px wide, term in Fraunces 600 20px, definition in Geist 15px, "lihat di kamus →" link. Must be keyboard-focusable (button element) and close on Esc.

### Kartu kamus (glossary card)
**Role:** the Kamus / glossary of tasting terms and barista terms.
Grid of cards (3 cols desktop, 1 col mobile). Each: term in Fraunces 600 24px lowercase, a mono label with category ("RASA", "ALAT", "PROSES"), definition 2–4 lines, optional example sentence in Caveat. A-Z filter chips above, plus a search input.

### Timeline (sejarah, gelombang kopi)
**Role:** dated events.
Vertical rail: 1.5px Ampas line on the left, years in Geist Mono 500 18px inside small pill stamps on the rail, event title in Fraunces 600 22px, body in Geist. Tapping a year expands its detail (accordion, `aria-expanded`). Current/selected year stamp filled with `var(--babak)`. On wide screens the rail can run horizontally with scroll-snap.

### Alur kebun ke cangkir (process stepper)
**Role:** step-by-step processes: panen → pascapanen → sangrai → giling → seduh, or latte art steps.
Horizontal row of numbered nodes on desktop, vertical on mobile. Each node is a bean-shaped icon whose fill follows the roast ramp for that step, connected by a 1.5px dashed Ampas line. Active step: node scaled 1.1, label underlined in `var(--babak)`; its detail card appears below. Prev/next buttons plus arrow-key support.

### Kartu bolak-balik (flip card)
**Role:** origin of drink names, before/after facts.
Front: Krema, term in Fraunces 600 28px, small "ketuk buat balik ↻" caption. Back: `var(--babak)` fill with Kertas text. 3D flip 400ms; with `prefers-reduced-motion`, crossfade instead. It's a `button` with `aria-pressed`.

### Mitos atau fakta (swipe card)
**Role:** myth-or-fact game.
Stacked Krema cards, statement in Fraunces 600 28px. Two big buttons under the stack: "MITOS" and "FAKTA" (also swipe left/right). After answering, a rubber stamp appears rotated -8deg over the card: "FAKTA" in Daun or "MITOS" in Ceri, Geist Mono 700, 3px border, 85% opacity, plus a 1–2 line explanation. Buttons always available, swipe is only a bonus.

### Kuis (quiz card)
**Role:** "Kopi lu yang mana", "Ujian" and chapter checks.
Krema card, `--shadow-ink`. Top: mono label "PERTANYAAN 2/5" and a segmented progress row. Question in Fraunces 600 26px. Options are full-width pill rows (1.5px Ampas border, Geist 500 17px, left letter badge A/B/C/D in a small circle). Selected: Ampas fill, Kertas text. After "cek jawaban": correct option gets Daun border + tint + ✓ "Benar"; a wrong pick gets Ceri border + tint + ✕ "Belum tepat", then a short explanation box (Busa, `--radius-input`). Result screen shows the score in Geist Mono 64px and an achievement sticker.

### Slider (roast, freshness, ratio)
**Role:** explore a value and see the result change.
Track 8px tall, Busa fill, 1.5px Ampas border, pill radius. Thumb 28px circle, Krema fill, 2px Ampas border, `--shadow-ink`. Current value shown above the thumb in a mono pill. **Roast slider exception:** the track is drawn as discrete colour swatches of real bean colours (green → cinnamon → city → full city → vienna → french), not a smooth gradient, because the colour is the data. Ticks with mono labels below. Native `<input type="range">` underneath for keyboard and screen readers; announce the value text ("medium roast, 210°C").

### Kalkulator (struk style)
**Role:** water ratio, HPP per cup, suggested selling price.
Two parts: inputs on the left (labels in Geist 500 15px, inputs Busa fill, 1.5px Ampas border, `--radius-input`, numbers in Geist Mono), result on the right as a "struk" receipt: Krema card with a zig-zag or scalloped bottom edge (CSS mask), dashed dividers, line items in Geist Mono with leaders, total in Geist Mono 500 36px. On mobile the struk stacks below the inputs and stays sticky at the bottom while editing. All money in "Rp 12.500" format with dot separators.

### Kartu statistik (stat card)
**Role:** "Kopi kita" numbers, province data.
Big number in Geist Mono 500 48px, unit in Geist 15px Seduh, one-line label, source line in Caption Seduh ("Sumber: BPS 2024"). Optional mini bar in `var(--babak)`. No chart axes or gridlines on small cards.

### Tabel perbandingan
**Role:** species comparison, brewing methods.
1.5px Ampas outer border, `--radius-input`, header row Busa with mono uppercase labels, body rows separated by Garis hairlines, first column in Geist 600. On mobile, first column sticky and the table scrolls horizontally inside its card with a fade hint.

### Peta & daftar asal kopi
**Role:** world growing regions, Indonesian origins, "paspor" country cards.
Map drawn in Busa land with 1px Garis coastline; growing belt shaded in `--babak-2` at 25%; selected country in `--babak-2` full. Always pair with the text list fallback. Passport cards: Krema, a country "visa stamp" (rotated mono label in a 2px border) and origin flavor notes as chips.

### Catatan kritis / disclaimer
**Role:** critical perspective, illustrative data warnings.
Left border 4px `var(--babak)`, Busa background, `--radius-input`, mono label "CATATAN" or "DATA ILUSTRASI", Geist 15px text.

### Footer brand band
**Role:** close the page.
Espresso (`--babak-6`) fill, Kertas text, top corners `--radius-footer`. Large "kopi 101" in Fraunces 700 64px, line "Dibuat oleh Pakis 1919", "Kopi 101 · Dari kebun ke cangkir · 2026" in mono caption, link to "Sumber & catatan". One Caveat note ("makasih udah mampir, ngopi dulu.").

### Komponen turunan (dipakai di situs, diturunkan dari token di atas)

#### Kartu babak (peta belajar)
**Role:** overview of the six babak in "Mulai di sini".
Krema card, 1.5px Ampas border, `--radius-card`, padding 28px 24px 20px, an 8px top stripe in `var(--babak)` (set `data-babak` on the card). Mono label "BABAK 01" in `var(--babak)`, title Fraunces 600 26px, one-line summary Geist 15px Seduh, then a `.bar` progress ("0/3 bab") and the chapter links as rows separated by Garis hairlines. 3 columns desktop, 1 column mobile.

#### Jalur cepat
**Role:** suggested reading routes ("Baru banget", "Mau buka kedai").
Kertas card on the Busa band, 1.5px Ampas border, `--radius-card`, padding 28px. Route choices are chips; the chosen route renders as text links joined by "→" in Seduh.

#### Akhir bab
**Role:** the row at the end of every chapter.
Top border 1.5px dashed Ampas, 56px above. Left: primary button "Tandai udah paham" (becomes `var(--babak)` fill with Kertas text once done) and a ghost-style "Salin link bab". Right: text link "Lanjut: {bab berikutnya} →" in Ceri.

#### Daftar isi (drawer)
**Role:** full chapter list and site search from the top bar.
Kertas panel from the left, max 440px, 1.5px Ampas right border, over an Ampas scrim at 50%. Search input on top (input spec) with a "Tutup" button. Group headings are mono uppercase "BABAK 1 · KENALAN" in Seduh; links are Geist 500 16px rows, current one underlined in `var(--babak)`. Closes on Esc and scrim click.

#### Bar statistik bertumpuk
**Role:** "Ke mana uangnya?" price breakdown and similar parts-of-a-whole bars.
56px tall, 1.5px Ampas border, `--radius-input`, segments in roast ramp colours (data colours, not decoration), 1.5px Kertas gaps between segments. Legend below with square swatches and Geist Mono amounts.

#### Meter (skala 1–5)
**Role:** acidity/body/bitterness ratings and similar.
Grid row: label Geist 14px, a 10px pill `.bar` (Busa track, 1px Ampas border, fill `var(--babak)`), value in Geist Mono 13px right-aligned ("4.5/5").

#### Label kemasan (bedah label)
**Role:** an annotated coffee bag label.
Krema card, 1.5px Ampas border, `--radius-input`, hard shadow 6px 6px 0 Ampas (like a sticker on the page). Tappable parts get a dotted underline; the explanation panel beside it is `var(--babak)` fill with Kertas text, `--radius-card`.

#### Kartu varietas + detail
**Role:** variety grid and its detail popup.
Krema card, 1.5px Ampas border, `--radius-card`, padding 20px, content top-aligned. Group as a small pill tag, name Fraunces 600 20px, origin Geist 14px Seduh, altitude and flavour in Geist 14px. Detail opens as a Krema dialog (`--radius-card`, `--shadow-float`) over an Ampas scrim at 55%, closes on Esc.

#### Gelas (isi minuman)
**Role:** drink build-up in "Menu espresso".
Glass outline 3px Ampas, open top, bottom radius 34px. Layers stack from the bottom in real drink colours (espresso, milk, foam) with labels in Geist 600 13px; text is Ampas on light layers and Kertas on dark ones.

#### Toast
**Role:** short confirmation ("Link bab disalin").
Ampas pill, Kertas text Geist 600, bottom centre, `--shadow-float`, slides up 300ms and hides after ~2.6s.

#### Tabel di HP (stack)
On screens ≤600px, comparison tables may stack: each row becomes a block, each cell shows its column name as a mono uppercase label on the left (Seduh 11px). Use this when cells hold sentences; use the sticky-first-column scroll version when cells are short numbers.

---

## Surfaces

| Level | Name | Value | Purpose |
|---|---|---|---|
| 0 | Kertas | `#FBF7F1` | Page |
| 1 | Busa | `#F3EADF` | Alternate bands, inputs, table headers |
| 2 | Krema | `#FFFDF9` | Cards, quiz, popovers, struk |
| Band | `var(--babak)` | ramp | Chapter openers, selected chips, flip-card backs |
| Base | Espresso | `#2A1A10` | Footer |

Sections inside a babak alternate Kertas and Busa. Never stack Krema cards on Krema.

## Elevation

Depth comes from ink: 1.5px borders and hard offset shadows on interactive things, flat on static things. The only soft shadow is `--shadow-float` for popovers. No glass, no glow, no blur except the sticky top bar.

## Imagery

- Real, warm, daylight photography: coffee cherries on the branch, hands sorting beans, drying beds, roasting, pour-over in a home kitchen. Indonesian origins first (Gayo, Kintamani, Toraja, Flores, Java, Malabar).
- Photos sit in 12px-radius frames with a 1.5px Ampas border, optionally "taped" to the page (two small Stabilo rectangles at the corners, rotated).
- Illustrations: single-weight ink line drawings, 1.5px Ampas stroke, round caps, occasional flat fill from the roast ramp or stickers. One illustration style across the whole site.
- Icons: outline set (Lucide or Phosphor "regular") at 1.5px stroke, Ampas. No filled multi-colour icon packs, no emoji as icons.
- Avoid: stock latte-art-on-wood clichés, coffee bean "explosions", glossy 3D renders, AI-looking images.

## Layout

- 12-column grid, 1200px max, 24px gutters; content mostly in a left-aligned 68ch column with margin notes and stickers in the free columns on desktop.
- Asymmetric, notebook-like: headings left-aligned, media offset to one side, occasional element breaking the grid (a sticker overlapping a card edge, a note in the margin). Avoid perfectly centred symmetric "three feature cards" rows.
- Each babak: opener band → section chips → sections alternating Kertas/Busa → a short chapter quiz → "lanjut ke babak berikutnya →" card in the next babak's colour.
- Mobile first: single column, 16px gutters, interactive components full-width, touch targets at least 44px.

## Motion

- 150–250ms, `cubic-bezier(.2,.7,.3,1)`; flip cards 400ms.
- Buttons and interactive cards: lift on hover, sink on press (shadow + translate).
- Stamps (mitos/fakta, achievement stickers) pop in with a short scale 1.15 → 1 and a 2deg settle.
- Respect `prefers-reduced-motion`: no flips, no pops, only opacity fades.
- No parallax, no scroll-jacking, no autoplay carousels.

## Accessibility

- Text contrast at least 4.5:1 (all tokens above already pass on Kertas, Busa and Krema).
- Focus ring: `outline: 3px solid var(--color-ceri); outline-offset: 3px;` on every interactive element, visible on keyboard focus.
- Every interactive widget works with keyboard and has the right role: flip card = button with `aria-pressed`, accordion = `aria-expanded`, slider = native range input, quiz options = radio group.
- Swipe gestures always have button equivalents.
- Maps and charts always have a text list/table fallback.
- `lang="id"` on the html element.

---

## Do's and Don'ts

### Do
- Keep the canvas cream (Kertas). Use Krema for cards and Busa for alternate bands.
- Use Ampas for text, borders, icons and hard shadows: ink on paper.
- Write headings in lowercase Fraunces 600/700 with SOFT and WONK on.
- Use Ceri for links, focus, selected states and at most one key action per view.
- Let each babak's roast colour mark the chapter: opener band, number, progress segment, selected chips.
- Use Geist Mono for every number the reader should notice or compare.
- Add personality with Caveat notes, hand-drawn arrows, marker highlights and a few rotated stickers.
- Show state with icon + word + colour together.
- Keep paragraphs short and left-aligned within 68ch.

### Don't
- Don't use pure white `#FFFFFF` or pure black `#000000` anywhere.
- Don't use gradients, glassmorphism, neon, glow or blurry grey card shadows (the stepped roast swatches are the only multi-colour track).
- Don't use blue, purple or teal for UI; sticker colours are decoration only.
- Don't use babak colours for buttons or links, and don't use Ceri for chapter decoration.
- Don't use Inter, Roboto, Poppins, Montserrat or system-font headings. Don't Title Case or ALL CAPS headings (mono labels are the only uppercase).
- Don't center long text or headings after the hero; don't build symmetric three-icon feature rows.
- Don't put more than 3 stickers or 1 marker highlight per paragraph in view.
- Don't use emoji as icons or decoration in UI.
- Don't rely on hover alone: everything must work by tap and keyboard.

---

## Agent Prompt Guide

### Quick color reference
- Page: `--color-kertas #FBF7F1` · Band: `--color-busa #F3EADF` · Card: `--color-krema #FFFDF9`
- Text/borders: `--color-ampas #231912` · Headings: `--color-tubruk #2B1A0E` · Muted: `--color-seduh #6B5747`
- Accent: `--color-ceri #B8321D` (hover `#93260F`) · Marker: `--color-stabilo #F5CF6B`
- Babak 1–6: `#1F4A32` `#56652E` `#8E5424` `#74401F` `#4D2B17` `#2A1A10`

### Example component prompts
- "Build the babak 4 opener for 'sangrai & seduh': full-width band in `--babak-4`, Kertas text, 'babak 04' mono label, lowercase Fraunces 700 title, one-line summary, outlined numeral 04 on the right, section chips underneath. Follow DESIGN.md."
- "Rebuild the roast slider using the Slider spec in DESIGN.md: stepped bean-colour swatches, Krema thumb with ink shadow, mono value pill, native range input for accessibility, roast name and temperature announced."
- "Restyle the 'Kopi lu yang mana' quiz as the Kuis component: Krema card with ink shadow, mono 'PERTANYAAN 1/5', pill options with letter badges, Ceri 'cek jawaban' key action, result screen with mono score and an achievement sticker."
- "Turn the HPP calculator into the Kalkulator struk: inputs on the left, receipt with scalloped edge on the right, Geist Mono line items, Rp formatting with dots."
- "Make the Kamus a grid of glossary cards with A–Z chips and a search input; also convert jargon in body text to Istilah inline popovers linking to the Kamus."

## Similar references (for mood only, don't copy)
Refero Styles: "Superr" (warm schoolyard notebook) as the base, "Steep" (serif on warm paper) for the editorial display cue, "Intercom" (warm cream editorial) for section rhythm. Real-world mood: specialty roaster packaging, field notebooks, café chalkboards, cupping forms.

---

## Quick Start

### Fonts

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Caveat:wght@500;600&family=Fraunces:opsz,wght,SOFT,WONK@9..144,600..700,0..100,0..1&family=Geist+Mono:wght@400;500;700&family=Geist:wght@400;500;600&display=swap" rel="stylesheet">
```

### CSS custom properties

```css
:root {
  /* paper */
  --color-kertas: #FBF7F1;
  --color-busa: #F3EADF;
  --color-krema: #FFFDF9;
  --color-garis: #D9CAB8;
  /* ink */
  --color-ampas: #231912;
  --color-tubruk: #2B1A0E;
  --color-seduh: #6B5747;
  /* accent */
  --color-ceri: #B8321D;
  --color-ceri-tua: #93260F;
  /* decoration */
  --color-stabilo: #F5CF6B;
  --color-stiker-biru: #3E6FA8;
  --color-stiker-daun: #7FA05A;
  /* roast ramp */
  --babak-1: #1F4A32;
  --babak-2: #56652E;
  --babak-3: #8E5424;
  --babak-4: #74401F;
  --babak-5: #4D2B17;
  --babak-6: #2A1A10;
  --babak: var(--babak-1);

  /* type */
  --font-display: "Fraunces", Georgia, serif;
  --font-body: "Geist", system-ui, sans-serif;
  --font-tangan: "Caveat", cursive;
  --font-angka: "Geist Mono", ui-monospace, monospace;

  --text-display: clamp(3rem, 2rem + 5vw, 6rem);
  --text-h1: clamp(2.5rem, 1.8rem + 3.4vw, 4rem);
  --text-h2: clamp(2rem, 1.5rem + 2vw, 2.75rem);
  --text-h3: clamp(1.4rem, 1.2rem + 0.8vw, 1.75rem);
  --text-h4: 1.25rem;
  --text-lead: clamp(1.125rem, 1rem + 0.4vw, 1.25rem);
  --text-body: 1.0625rem;
  --text-small: 0.9375rem;
  --text-caption: 0.8125rem;
  --text-label: 0.75rem;
  --text-stat: clamp(2.25rem, 1.8rem + 1.6vw, 3rem);
  --text-tangan: 1.5rem;

  /* space */
  --space-1: 4px;  --space-2: 8px;  --space-3: 12px; --space-4: 16px;
  --space-5: 20px; --space-6: 24px; --space-8: 32px; --space-10: 40px;
  --space-12: 48px; --space-16: 64px; --space-24: 96px; --space-32: 128px;

  /* shape */
  --radius-input: 10px;
  --radius-card: 16px;
  --radius-band: 32px;
  --radius-footer: 48px;
  --radius-image: 12px;
  --radius-pill: 999px;
  --border-ink: 1.5px solid var(--color-ampas);

  /* elevation */
  --shadow-ink: 3px 3px 0 var(--color-ampas);
  --shadow-ink-hover: 5px 5px 0 var(--color-ampas);
  --shadow-ink-press: 0 0 0 var(--color-ampas);
  --shadow-float: 0 10px 24px -12px rgb(35 25 18 / 0.35);

  --ease: cubic-bezier(.2, .7, .3, 1);
}

[data-babak="1"] { --babak: var(--babak-1); }
[data-babak="2"] { --babak: var(--babak-2); }
[data-babak="3"] { --babak: var(--babak-3); }
[data-babak="4"] { --babak: var(--babak-4); }
[data-babak="5"] { --babak: var(--babak-5); }
[data-babak="6"] { --babak: var(--babak-6); }

html { background: var(--color-kertas); color: var(--color-ampas); font: 400 var(--text-body)/1.65 var(--font-body); }
h1, h2, h3 { font-family: var(--font-display); font-variation-settings: "SOFT" 100, "WONK" 1; color: var(--color-tubruk); }
:focus-visible { outline: 3px solid var(--color-ceri); outline-offset: 3px; }
@media (prefers-reduced-motion: reduce) { *, *::before, *::after { animation-duration: .01ms !important; transition-duration: .01ms !important; } }
```

### Tailwind v4

```css
@import "tailwindcss";

@theme {
  --color-kertas: #FBF7F1;
  --color-busa: #F3EADF;
  --color-krema: #FFFDF9;
  --color-garis: #D9CAB8;
  --color-ampas: #231912;
  --color-tubruk: #2B1A0E;
  --color-seduh: #6B5747;
  --color-ceri: #B8321D;
  --color-ceri-tua: #93260F;
  --color-stabilo: #F5CF6B;
  --color-stiker-biru: #3E6FA8;
  --color-stiker-daun: #7FA05A;
  --color-babak-1: #1F4A32;
  --color-babak-2: #56652E;
  --color-babak-3: #8E5424;
  --color-babak-4: #74401F;
  --color-babak-5: #4D2B17;
  --color-babak-6: #2A1A10;

  --font-display: "Fraunces", Georgia, serif;
  --font-body: "Geist", system-ui, sans-serif;
  --font-tangan: "Caveat", cursive;
  --font-angka: "Geist Mono", ui-monospace, monospace;

  --radius-input: 10px;
  --radius-card: 16px;
  --radius-band: 32px;
  --radius-footer: 48px;

  --shadow-ink: 3px 3px 0 #231912;
  --shadow-ink-hover: 5px 5px 0 #231912;
  --shadow-float: 0 10px 24px -12px rgb(35 25 18 / 0.35);

  --spacing: 4px;
}
```
