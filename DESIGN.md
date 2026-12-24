---
name: vhonta.dev
description: Independent software lab visual system anchored on the VH cobalt-and-yellow emblem with rounded, tinted slate-stone surfaces.
colors:
  cobalt: "#0149ac"
  cobalt-strong: "#013784"
  cobalt-tint: "#d8e5fa"
  butter-yellow: "#fcf6ae"
  butter-yellow-soft: "#faf3a2"
  butter-yellow-ink: "#3d3400"
  paper: "#e7edf5"
  paper-subtle: "#dce5f2"
  plate: "#f4f7fb"
  plate-inset: "#ebf0f8"
  ink: "#111c2e"
  muted: "#3f4f68"
  subtle: "#556680"
  rule: "#c9d4e4"
  rule-strong: "#b2c2da"
typography:
  display:
    fontFamily: "\"Schibsted Grotesk\", -apple-system, BlinkMacSystemFont, \"Segoe UI\", sans-serif"
    fontSize: "clamp(2.55rem, 4.8vw, 3.75rem)"
    fontWeight: 600
    lineHeight: 1.07
    letterSpacing: "-0.036em"
  headline:
    fontFamily: "\"Schibsted Grotesk\", -apple-system, BlinkMacSystemFont, \"Segoe UI\", sans-serif"
    fontSize: "clamp(1.4rem, 2.5vw, 1.85rem)"
    fontWeight: 600
    lineHeight: 1.12
    letterSpacing: "-0.028em"
  title:
    fontFamily: "\"Schibsted Grotesk\", -apple-system, BlinkMacSystemFont, \"Segoe UI\", sans-serif"
    fontSize: "1.12rem"
    fontWeight: 600
    lineHeight: 1.28
    letterSpacing: "-0.015em"
  body:
    fontFamily: "\"Schibsted Grotesk\", -apple-system, BlinkMacSystemFont, \"Segoe UI\", sans-serif"
    fontSize: "1rem"
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: "0em"
  label-mono:
    fontFamily: "\"JetBrains Mono\", ui-monospace, SFMono-Regular, Menlo, Monaco, monospace"
    fontSize: "0.78rem"
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: "0.02em"
rounded:
  small: "6px"
  mark: "10px"
  inner: "14px"
  portrait: "18px"
  plate: "20px"
  control: "999px"
spacing:
  shell-max: "72rem"
  band-y: "clamp(2.25rem, 4.5vw, 3.15rem)"
  grid-gap: "1.25rem"
  card-pad: "1.5rem 1.75rem"
components:
  button-primary:
    backgroundColor: "{colors.cobalt}"
    textColor: "{colors.plate}"
    rounded: "{rounded.control}"
    padding: "0.68rem 1.35rem"
  button-primary-hover:
    backgroundColor: "{colors.cobalt-strong}"
    textColor: "{colors.butter-yellow}"
  button-secondary:
    backgroundColor: "{colors.plate}"
    textColor: "{colors.ink}"
    rounded: "{rounded.control}"
    padding: "0.68rem 1.35rem"
  button-secondary-hover:
    backgroundColor: "{colors.cobalt-tint}"
    textColor: "{colors.cobalt}"
  header-nav-pill:
    backgroundColor: "{colors.plate}"
    textColor: "{colors.ink}"
    rounded: "{rounded.control}"
    padding: "0.65rem 0.95rem"
  status-chip-active:
    backgroundColor: "{colors.butter-yellow}"
    textColor: "{colors.cobalt}"
    rounded: "{rounded.control}"
    padding: "0.14rem 0.62rem"
  mounted-plate:
    backgroundColor: "{colors.plate}"
    textColor: "{colors.ink}"
    rounded: "{rounded.plate}"
    padding: "0.8rem"
---

# Design System: vhonta.dev

## Overview

**Creative North Star: "Soft Monograph"**

`vhonta.dev` presents an independent software lab through calm, rounded, cool-tinted editorial surfaces anchored directly to the VH emblem's deep cobalt (`#0149ac`) and pale butter-yellow (`#fcf6ae`). Rather than floating stark `#ffffff` boxes on beige or dark-mode neon cards, the page rests on soft slate-stone paper (`#e7edf5`) with subtly lifted alabaster-blue plates (`#f4f7fb`), pill-shaped navigation and controls, generously rounded photography and product captures, and cobalt technical schematics.

Visual richness comes from real artifacts: a composed physical iPhone + Apple Watch frame displaying authentic Uchiva iOS/watchOS screenshots taken directly from the Uchiva repository, real portraits of the people behind the lab, and clean vector architecture schematics for the shared open-source infrastructure (`vhonta-dev/infra`) and archived Scala libraries (`ZIO Temporal`, `ScalaQL`, `Cakeless`, `Trembita`).

**Key Characteristics:**
- No pure `#ffffff` glare anywhere; surfaces step gently from `#e7edf5` (paper) to `#f4f7fb` (plate) to `#ebf0f8` (inset).
- Generous rounding across navigation pills (`999px`), mounted plates (`20px`), portraits (`18px`), inner frames (`14px`), the `34px` VH emblem (`10px`), and inline chips (`6px`).
- Simplified 3-item top navigation (`Projects`, `Knowledge`, `People`) inside a rounded pill bar; `Contact` lives in the page close and rounded footer colophon.
- Self-hosted variable `Schibsted Grotesk` and `JetBrains Mono` typography with tabular numerals (`font-variant-numeric: tabular-nums`) on dates and timelines.

## Colors

The palette is derived strictly from the VH emblem (`#0149ac` cobalt and `#fcf6ae` pale butter-yellow), supported by cool blue-slate neutrals so every surface feels cohesive and un-glaring.

### Primary
- **VH Cobalt** (`#0149ac`): Primary button fills, active navigation pill, inline links, focus rings, and SVG architectural linework.
- **Deep Cobalt** (`#013784`): Hover state for primary buttons and links.
- **Cobalt Tint** (`#d8e5fa`): Secondary button hover surface.

### Secondary
- **VH Butter Yellow** (`#fcf6ae`): Text selection highlight, active status pills (`Active` / `Open source`), primary CTA hover text, timeline current-role ring, and subtle accent fills inside architectural diagrams.
- **Butter Yellow Soft** (`#faf3a2`) / **Butter Yellow Ink** (`#3d3400`): Secondary yellow tint and high-contrast ink for experimental status labels.

### Neutral
- **Slate Paper** (`#e7edf5`): Root page canvas background (`--paper`).
- **Recessed Slate** (`#dce5f2`): Navigation track background, prose blockquotes, and portrait frame backdrops (`--paper-subtle`).
- **Tinted Plate** (`#f4f7fb`): Elevated card, plate, header, and footer surfaces (`--plate`) — visibly softer than `#ffffff`.
- **Plate Inset** (`#ebf0f8`): Nested figure trays, schematic frames, and review quote wells (`--plate-inset`).
- **Graphite Navy** (`#111c2e`): Primary display and body ink (`--ink`).
- **Muted Slate** (`#3f4f68`) & **Subtle Slate** (`#556680`): Secondary prose and monospace metadata (`--muted`, `--subtle`).
- **Cool Hairline** (`#c9d4e4`) & **Section Rule** (`#b2c2da`): Container borders and horizontal band dividers (`--rule`, `--rule-strong`).

### Named Rules
- **The No-Stark-White Rule.** Never use `#ffffff` as a page or card fill; pair `#e7edf5` paper with `#f4f7fb` plates and `#ebf0f8` inset trays so the page stays calm on bright displays.
- **The Logo-Earned Accent Rule.** Reserve `#0149ac` for interactive affordances and schematic ink, and `#fcf6ae` for small status signals, selection highlights, and diagram accents—never large background washes.

## Typography

**Display & Body Font:** Self-hosted variable `Schibsted Grotesk` (weights `400–700`, `latin` and `latin-ext`) with system sans fallback. Clean geometric-humanist proportions keep short lab headlines compact without decorative flourishes.

**Monospace Font:** Self-hosted variable `JetBrains Mono` (weights `400–500`) for dates, timeline years, inline infrastructure identifiers (`europe-central2`), figure captions, and code blocks.

### Hierarchy
- **Display** (`600`, `clamp(2.55rem, 4.8vw, 3.75rem)`, `1.07`, `-0.036em`, `12ch` max-width): Homepage hero headline (`Curiosity turned into software` — no trailing period).
- **Headline** (`600`, `clamp(1.4rem, 2.5vw, 1.85rem)`, `1.12`, `-0.028em`): Section titles across all routes.
- **Title** (`600`, `1.12rem`, `1.28`, `-0.015em`): Project, person, and writing entry headings.
- **Body** (`400`, `1rem`, `1.6`, `44ch–68ch` measure): Descriptions, bios, and long-form prose.
- **Label Mono** (`500`, `0.78rem–0.84rem`, tabular numerals): Project status/attribution lines, figure captions, and article/timeline dates.

## Layout

Content sits inside a centered `.shell` container capped at `72rem` (`1152px`) with `1.5rem` side gutters (`1rem` below `38rem`). Sections stack vertically as full-width horizontal bands with `clamp(2.25rem, 4.5vw, 3.15rem)` padding separated by `1px solid #b2c2da` rules.

- **Homepage Opening Spread:** Asymmetric `0.88fr / 1.12fr` two-column grid placing the thesis and CTAs beside the composed Uchiva iPhone + Apple Watch plate.
- **Shared Infrastructure Band:** Full-width horizontal band with a `1fr / 1.08fr` rounded plate pairing the `vhonta-dev/infra` summary (private cluster for vhonta.dev apps, open-source Terraform/runbooks/specs on GitHub) with its architecture diagram.
- **Open Source Band:** Full-width horizontal 2-column (2×2) card grid showcasing archived Scala libraries (`ZIO Temporal`, `ScalaQL`, `Cakeless`, `Trembita`) with uniform schematic trays.
- **People Band:** Full-width horizontal 3-column card strip displaying Vitalii, Zoriana, and Illia with rounded portraits and roles.
- **Responsive Breakpoints:** `62rem` (`992px`) collapses multi-column spreads to single-column and 3-column grids to 2-column; `48rem` (`768px`) collapses contact cards; `38rem` (`608px`) stacks timelines, entry dates, project grids, and people strips cleanly at mobile widths.

## Elevation & Depth

Depth is communicated through gentle tonal stepping (`#e7edf5` -> `#f4f7fb` -> `#ebf0f8`) combined with `1px solid #c9d4e4` borders and soft diffused shadows. No hard offset shadows or glassmorphism.

**Shadow Vocabulary:**
- **Plate Shadow** (`0 2px 6px rgba(17, 28, 46, 0.04), 0 16px 34px -14px rgba(17, 28, 46, 0.1)`): Primary focal plates (hero Uchiva plate, `/vitalii/` intro card).
- **Soft Shadow** (`0 1px 3px rgba(17, 28, 46, 0.04), 0 10px 22px -12px rgba(17, 28, 46, 0.08)`): Header bar, project cards, infra plate, writing list, people strip cards, and callout close.

## Shapes

Every major element uses generous, consistent corner rounding:
- **Pill Controls (`999px`):** Header shell, navigation segment track and links, primary/secondary buttons, status tags, and footer hover pills.
- **Outer Plates & Cards (`20px`):** Mounted screenshots, infrastructure plate, project cards, people cards, callouts, and footer colophon.
- **Portraits (`18px`):** Medium contributor portraits and monogram avatars.
- **Inner Frames (`14px`):** Nested screenshots, diagram trays, schematic thumbnails, compact strip portraits, review quotes, and code blocks.
- **Marks & Small Chips (`10px` / `6px`):** `34px` VH emblem (`10px`) and inline code/company icons (`6px`).

## Components

- **Masthead Navigation:** Full-width rounded pill container (`#f4f7fb`, `999px` radius) housing the `34px` rounded VH mark (`10px` radius) on the left and a recessed `#dce5f2` 3-link track (`Projects`, `Knowledge`, `People`) on the right. Active route uses a solid `#0149ac` pill with `#f4f7fb` text; hover lifts to `#f4f7fb` with `#0149ac` ink.
- **Primary & Secondary Buttons:** Pill-shaped (`999px`, `0.68rem 1.35rem` padding). Primary fills `#0149ac` with `#f4f7fb` text and shifts to `#013784` with `#fcf6ae` text on hover. Secondary uses `#f4f7fb` with a `#b2c2da` border, shifting to `#d8e5fa` and `#0149ac` on hover. All controls show a `2px solid #0149ac` (`3px` offset) `:focus-visible` ring.
- **Real Product Media Plate (`.monograph-plate`):** Rounded `20px` `#f4f7fb` mount (`0.8rem` padding) holding the composed physical iPhone + Apple Watch image (`assets/images/uchiva/uchiva-apple-devices.png`) built from authentic Uchiva screenshots, clipped to `14px` inside a `1px solid #c9d4e4` border, paired with a monospace caption below.
- **Shared Infrastructure Plate (`.infra-plate`):** Rounded `20px` `#f4f7fb` horizontal spread combining an `Open source` butter-yellow pill, concise technical summary, GitHub/specs actions, and a `#ebf0f8` inset tray (`14px` radius) displaying the `infra-schematic.svg` diagram.
- **Project Cards (`.project-card`):** Rounded `20px` `#f4f7fb` cards with a uniform `10.5rem` top visual well (`14px` radius, `#ebf0f8`) displaying either the composed Uchiva devices image or cobalt vector schematics, followed by a plain monospace metadata line, title, short summary, and clean link list.

## Do's and Don'ts

### Do:
- **Do** compose Uchiva visuals using the real iPhone and Apple Watch screenshots from `../uchiva` inside accurate physical hardware frames (`assets/images/uchiva/uchiva-apple-devices.png`).
- **Do** keep all new surfaces within the cool slate tonal ramp (`#e7edf5` paper, `#f4f7fb` plate, `#ebf0f8` inset) and apply documented radii (`6px`, `10px`, `14px`, `18px`, `20px`, `999px`) consistently.
- **Do** clarify that the shared infrastructure cluster runs vhonta.dev apps only while its Terraform configuration, runbooks, and specs are open source on GitHub (`vhonta-dev/infra`, `vhonta-dev/specs`).
- **Do** keep navigation at 3 top-level links (`Projects`, `Knowledge`, `People`) with `Contact` in the page close and footer.

### Don't:
- **Don't** use stark `#ffffff` backgrounds, sharp 0–4px corners on cards/portraits, or thick accent borders on rounded containers.
- **Don't** describe `vhonta.dev` as a Prague-based lab; only Vitalii and Zoriana live in Prague.
- **Don't** describe the shared infrastructure cluster as "publicly available"—it is open source, not a public hosting service.
- **Don't** put trailing periods on display headlines or use generic AI copy patterns (em-dash cadence, rule-of-three rhetorical questions, "not just X, while Y" contrast formulas, or buzzwords like "curious minds" / "resilient").
