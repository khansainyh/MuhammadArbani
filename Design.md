# DESIGN SYSTEM — Muhammad Arbani
## Multidisciplinary Professional Personal Website (v2.0)

**Status:** Active pitch-prototype design system (refined from v1.0 example)  
**Primary Direction:** Editorial Research Monograph · Authoritative Institutional Clarity · Quiet Restraint  
**References Adapted:**
- *Anthropic Analysis* (`VoltAgent/awesome-design-md`) — warm ivory paper canvas, editorial serif + sans harmony, hairline rules, near-black/deep-navy contrast closing bands.
- *McKinsey Analysis* (`VoltAgent/awesome-design-md`) — sharp institutional hierarchy, structured consulting pathways, disciplined whitespace, restrained action color.
- *unslop* by Damir Sokolovsky (`@heydamir`, CC BY 4.0) — 9-pass craft discipline: 4px spacing scale, single tinted neutral ramp, sentence case everywhere, weights 400–600, tabular figures, authentic content only, one signature detail, calm purposeful motion.

---

## 1. Unslop Direction

- **Product:** Website personal profesional multidisiplin untuk Muhammad Arbani, S.H., M.Kn., LL.M. yang menyatukan keahlian hukum, riset akademik, penguatan UMKM/ekonomi digital, dan kajian strategis, serta mengarahkan institusi pemerintah, korporasi, dan UMKM ke layanan AHFP Lawfirm atau kolaborasi riset.
- **Character:** Berwibawa, terukur, intelektual, tenang, tetap manusiawi.
- **World:** Ruang baca jurnal hukum dan arsip institusi modern — kertas gading hangat, tinta biru dongker pekat, aksen kuningan/emas redup.
- **Moments:** (1) Potret studio Muhammad Arbani hasil *cutout* bersih di hero dengan elemen arsitektural garis *hairline* emas dan bidang geometris halus; (2) Marquee logo afiliasi aktif bergerak mulus (Universitas Adhyaksa, AHFP Lawfirm, ADEK, KAMI UMKM, BantuCari); (3) Etalase buku unggulan (*featured hardcover jacket*) dan esai utama.
- **Signature:** Penomoran indeks arsip editorial (`01`–`06` dalam `IBM Plex Mono` `tabular-nums`) yang disandingkan dengan garis *hairline* tipis dan aksen emas redup pada setiap transisi bab dan pilar keahlian.

---

## 2. Color Tokens (Warm Ivory + Deep Navy + Restrained Gold)

One warm-tinted neutral ramp paired with deep navy ink/brand and one muted brass/gold accent used sparingly (<5% of visual area).

| Role | Token | Hex | Usage |
|---|---|---|---|
| Page canvas | `--bg-canvas` | `#FAF9F5` | Main warm ivory background (Anthropic-inspired) |
| Subtle band | `--bg-subtle` | `#F3F0E8` | Alternating editorial band |
| Elevated surface | `--bg-surface` | `#FFFFFF` | Cards, monograph plates, inputs, drawers |
| Raised control | `--bg-raised` | `#EFECE4` | Language switcher track, active rows, subtle tags |
| Hairline default | `--border-subtle` | `rgba(16, 29, 43, 0.10)` | Structural dividers, list separators |
| Hairline strong | `--border-strong` | `rgba(16, 29, 43, 0.18)` | Secondary buttons, form inputs, focused frames |
| Brand / primary ink | `--navy-950` | `#101D2B` | Display headings, dark closing band, footer |
| Brand primary | `--navy-900` | `#17283A` | Primary CTA fill, featured hardcover surface |
| Brand secondary | `--navy-800` | `#243B50` | Hover states, secondary dark surface |
| Secondary text | `--text-secondary` | `#4A525C` | Body paragraphs, descriptions |
| Muted text | `--text-muted` | `#666E78` | Metadata, dates, captions (≥4.5:1 on ivory) |
| Gold accent | `--gold-accent` | `#A88752` | Hairline accents, spine rules, markers (non-text) |
| Gold ink (accessible) | `--gold-ink` | `#7A5E31` | Small accent index numbers/links on ivory (≥5.1:1) |
| Gold on dark | `--gold-on-dark` | `#D2B783` | Subtle accent ink/rules on `#101D2B` dark band |

**Color guardrails**
- No hue-to-hue gradients, radial washes, blurred blobs, or colored drop shadows.
- No electric blue template banners or bright yellow sticker circles.
- No gold for body paragraphs or unverified light-on-light contrast.

---

## 3. Typography Tokens

| Role | Family | Desktop | Mobile | Weight | Line Height | Tracking |
|---|---|---:|---:|---:|---:|---:|
| Display Hero | `Newsreader` | `60px` | `38px` | `500` | `1.04` | `-0.025em` |
| Section Title (H2) | `Newsreader` | `40px` | `30px` | `500` | `1.12` | `-0.02em` |
| Editorial Title (H3) | `Newsreader` | `26px` | `22px` | `500` | `1.22` | `-0.015em` |
| Card / List Title (H4) | `DM Sans` | `18px` | `17px` | `500` | `1.35` | `-0.005em` |
| Lead Paragraph | `DM Sans` | `18px` | `16px` | `400` | `1.65` | `0` |
| Body | `DM Sans` | `15px` | `15px` | `400` | `1.65` | `0` |
| Small / Nav / Button | `DM Sans` | `14px` | `14px` | `500` | `1.2` | `0` |
| Meta / Index / Years | `IBM Plex Mono` | `12px` | `12px` | `400` | `1.4` | `0.01em` |

**Typography guardrails**
- Sentence case everywhere — no wide-tracked uppercase labels.
- Weights restricted to `400`–`500` (`600` rare emphasis only). No `700`–`900` headings.
- `font-variant-numeric: tabular-nums` on all index numbers, years, and phone numbers.
- No italic spam for emphasis inside headlines or UI copy.
- Reading measure capped around `62ch`–`68ch` (`720px`).

---

## 4. Spacing, Container & Grid

- Base unit: **`4px`** (`4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 80, 96, 128`).
- Max container: `1200px` centered, horizontal gutter `48px` desktop / `32px` tablet / `20px` mobile.
- Section vertical padding: `96px` desktop / `72px` tablet / `56px` mobile.
- Strict asymmetric variety across sections (no repetitive equal 3-column card walls):
  1. **Hero:** 7 / 5 asymmetric split (editorial text + full name with degrees left, clean cutout portrait with architectural elements right).
  2. **Affiliations:** infinite auto-scrolling marquee of authentic affiliation logos (`Universitas Adhyaksa`, `ADEK`, `KAMI UMKM`, `BantuCari`, plus `AHFP Lawfirm` wordmark).
  3. **About / Overview:** 6 / 6 editorial split (lead statement & bio left + refined Current Roles ledger right — no rigid "Aktif" badges).
  4. **Expertise (`01`–`04`):** full-width hairline-ruled index rows, never boxy outlined cards.
  5. **Services:** featured deep-navy AHFP track alongside two quiet editorial research tracks.
  6. **Academic & Experience Timeline:** 2-column hairline-ruled structured chronology with mono years.
  7. **Selected Publications:** 5 / 7 split (1 featured hardcover jacket left + 5 indexed rows right).
  8. **Latest Insights:** 6 / 6 editorial magazine split (1 lead essay left + 5 reading-list items right).
  9. **Collaboration Band & Footer:** deep navy `#101D2B` closing anchor with 3 distinct routed CTAs.

---

## 5. Radius, Elevation & Motion

- **Radius:** Buttons & inputs `6px`, nested tags/chips `4px`, monograph panels/cards `8px`–`12px` (nested inner = outer − padding). Inspired by McKinsey's architectural restraint while staying warm.
- **Depth:** Purely hairline borders and subtle surface steps. Floating drawers use soft neutral shadow `0 16px 40px rgba(16, 29, 43, 0.14)`. Zero colored glows.
- **Icons:** Inline Lucide SVG, `16px`–`18px`, `stroke-width: 1.5`, aligned in consistent icon boxes, colored by text role. Zero emojis.
- **Wordmark:** Tipografi murni `Muhammad Arbani` (`Newsreader` 500, tanpa kotak monogram `MA`).
- **Motion:** Single curve `cubic-bezier(0.22, 1, 0.36, 1)`. Termasuk *masked text reveal* untuk *headline*, animasi masuk bertahap satu per satu (*staggered reveal* `60–80ms`), marquee logo afiliasi otomatis (pause on hover), garis progres baca halus di header, *smooth scroll*, serta *hover* terukur (geser panah, garis aksen, dan *lift* halus). Respects `prefers-reduced-motion: reduce`.

---

## 6. Bilingual Support (ID / EN)

- Default language: **Bahasa Indonesia (`id`)**, switchable live to **English (`en`)** from the top navigation (`ID / EN` segmented control).
- Proper noun titles (e.g., book titles, institution names like `Universitas Indonesia`, `Universitas Adhyaksa`, `LEMHANNAS`, `AHFP Lawfirm`, `KAMI UMKM`, `BantuCari`) remain authentic in both languages, while descriptors, labels, CTAs, and summaries translate idiomatically.
- `<html lang>` and `<title>` update dynamically when switching languages.
