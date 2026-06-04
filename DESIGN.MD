---
version: alpha
name: Ubundi Agent Mode
description: Repo-local visual design contract for the Agent Mode web surfaces. Near-monochrome editorial system — serif italic display, condensed uppercase labels, hairline borders, no shadows, one scarce red accent.
colors:
  primary: "#1a211e"
  on-primary: "#ffffff"
  surface: "#ffffff"
  on-surface: "#1a211e"
  surface-muted: "#eef1f0"
  surface-deep: "#0c0c0c"
  on-surface-deep: "#ffffff"
  muted: "#606562"
  slate: "#363537"
  border: "#e0e0e0"
  border-input: "#cccfcd"
  true-black: "#000000"
  accent: "#cc2e39"
typography:
  display:
    fontFamily: "'Playfair Display', ui-serif, Georgia, 'Times New Roman', serif"
    fontSize: "76px"
    fontWeight: 400
    lineHeight: "82px"
    fontStyle: italic
    letterSpacing: "-1.5px"
  heading:
    fontFamily: "'Playfair Display', ui-serif, Georgia, serif"
    fontSize: "48px"
    fontWeight: 400
    lineHeight: "53px"
    fontStyle: italic
    letterSpacing: "-0.6px"
  body:
    fontFamily: "'Geist', ui-sans-serif, system-ui, -apple-system, 'Segoe UI', Roboto, sans-serif"
    fontSize: "16px"
    fontWeight: 400
    lineHeight: "24px"
  body-lg:
    fontFamily: "'Geist', ui-sans-serif, system-ui, sans-serif"
    fontSize: "18px"
    fontWeight: 400
    lineHeight: "28px"
  label:
    fontFamily: "'Geist', ui-sans-serif, system-ui, sans-serif"
    fontSize: "13px"
    fontWeight: 700
    lineHeight: "14px"
    letterSpacing: "1.2px"
    textTransform: uppercase
  eyebrow:
    fontFamily: "'Geist', ui-sans-serif, system-ui, sans-serif"
    fontSize: "12px"
    fontWeight: 700
    lineHeight: "14px"
    letterSpacing: "1.7px"
    textTransform: uppercase
  mono:
    fontFamily: "'Geist Mono', ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace"
    fontSize: "13px"
    fontWeight: 400
    lineHeight: "21px"
rounded:
  sm: "4px"
  md: "8px"
  full: "9999px"
spacing:
  xs: "8px"
  sm: "16px"
  md: "24px"
  lg: "40px"
  xl: "64px"
  section: "96px"
components:
  button-on-dark-filled:
    backgroundColor: "{colors.on-primary}"
    textColor: "{colors.primary}"
    typography: "{typography.label}"
    rounded: "{rounded.sm}"
    padding: "13px 22px"
  button-on-dark-outline:
    backgroundColor: "transparent"
    textColor: "{colors.on-primary}"
    typography: "{typography.label}"
    rounded: "{rounded.sm}"
    padding: "13px 22px"
  button-on-light-solid:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label}"
    rounded: "{rounded.sm}"
    padding: "13px 22px"
  button-ghost:
    backgroundColor: "transparent"
    textColor: "{colors.primary}"
    typography: "{typography.label}"
    rounded: "{rounded.sm}"
    padding: "13px 0"
  copy-prompt-button:
    backgroundColor: "transparent"
    textColor: "{colors.on-primary}"
    typography: "{typography.label}"
    rounded: "{rounded.sm}"
    padding: "10px 16px"
  card-flat:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    rounded: "{rounded.md}"
    padding: "{spacing.lg}"
  prompt-block:
    backgroundColor: "{colors.surface-muted}"
    textColor: "{colors.slate}"
    typography: "{typography.mono}"
    rounded: "{rounded.md}"
    padding: "22px"
  agent-affordance:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label}"
    rounded: "{rounded.full}"
    padding: "12px 18px"
  announcement-bar:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label}"
    padding: "9px 16px"
---

# DESIGN.md

## Overview

Ubundi Agent Mode's web surfaces use a near-monochrome editorial system. The page is a quiet, gallery-grade canvas where typography and structure do the work: a serif italic display face for headlines, a neutral grotesque for everything functional, and a condensed uppercase label voice for navigation, eyebrows, and buttons. The interface is deliberately flat — no shadows, no gradients, no chromatic UI. Separation comes from hairline borders, generous whitespace, and alternating white/near-black full-bleed bands. A single red (`{colors.accent}`) is reserved for rare, transient emphasis.

This system was adapted from a "Peak Design" reference aesthetic. Only the *visual language* was kept — the reference's e-commerce components (product cards, price tags, category filters, carousels) do not apply to this repo and were dropped.

### Evidence Sources

- `index.html` — the live Agent Mode landing site. Primary source of truth for tokens and components; all token values below are extracted from its `:root` and component CSS.
- `templates/implementation-repo/web/agent-mode.html` — the minimal, plain utility template implementers drop into their own repos. Intentionally NOT styled to this contract (see Surface Map).
- Original `DESIGN.MD` reference draft (Peak Design style export) — source of the aesthetic direction only; its commerce components were not adopted.
- Headless Chrome screenshots taken during build (desktop 1440px, mobile 390/520px, forced-hover) used to verify layout, contrast, and the nav hover fix.

### Surface Map

| Surface | Treatment |
|---|---|
| Agent Mode landing site (`index.html`) | Full editorial system: split hero, alternating white/dark bands, serif display, sticky `Agent` affordance, copyable prompts. The expressive surface. |
| Implementation-repo template page (`templates/implementation-repo/web/agent-mode.html`) | Minimal utility page — system fonts, no editorial scale, no decorative treatment. Kept plain so any implementer can drop it in without the brand fonts. Only shared rule it must honor: shown prompts are one-click copyable. |
| Markdown docs on GitHub | Rendered by GitHub's own styling. This contract governs the HTML surfaces only, not `.md` rendering. |

## Colors

Monochrome by intent: black / white / warm-grays, with one red accent.

- `{colors.primary}` (Carbon Ink `#1a211e`) — primary text, dark hero/manifesto panels, the solid action on light surfaces, the announcement bar, borders-as-ink. The near-black that anchors everything.
- `{colors.surface}` / `{colors.on-surface}` — the white canvas and its ink text (the dominant pairing).
- `{colors.surface-deep}` (Obsidian `#0c0c0c`) / `{colors.on-surface-deep}` — full-bleed dark bands (hero left, prompt routes, manifesto, footer uses `{colors.primary}`). Text on dark is white, with subtext at 60–72% opacity.
- `{colors.surface-muted}` (Fog `#eef1f0`) — the setup-prompt block fill and other subtle insets. Never a CTA color.
- `{colors.muted}` (Graphite `#606562`) — secondary/metadata text on light. Passes WCAG AA for normal text on white.
- `{colors.slate}` — mono/body text inside muted blocks.
- `{colors.border}` (Mist `#e0e0e0`) — hairline dividers and the 1px grid gaps between cards.
- `{colors.border-input}` (Ash `#cccfcd`) — borders on filled blocks (the prompt block).
- `{colors.accent}` (Ember Red `#cc2e39`) — rare emphasis only. In this product it appears exclusively as a transient state: the "Copied ✓" confirmation on copy buttons and the `:focus-visible` outline. Never as a persistent decorative or CTA color.

## Typography

Three voices, no more:

- **Display / heading — `{typography.display}`, `{typography.heading}`.** Playfair Display italic 400 (substitute for the reference's Exposure-style serif). Used only for hero and section headlines, ≥34px. Hero scales responsively `clamp(40px, 5.4vw, 76px)`; section headings `clamp(34px, 4.4vw, 56px)`. Never for body or UI.
- **Body — `{typography.body}`, `{typography.body-lg}`.** Geist 400 at 16px/1.5 (substitute for the reference's Geist/grotesque). `body-lg` (18px) for section intros. Weight 600 for inline emphasis only.
- **Label / eyebrow — `{typography.label}`, `{typography.eyebrow}`.** Geist 700, uppercase, positive letter-spacing (substitute for the reference's bryant condensed sans). Used for nav links, the brand wordmark, eyebrows, section tags, and every button. Never set in mixed case.
- **Mono — `{typography.mono}`.** Geist Mono 400 for the setup prompt, copyable prompt text, file paths, and route numbers — anywhere monospace signals "this is exact text / a path."

Fonts load from Google Fonts (Geist, Geist Mono, Playfair Display) with system fallbacks. See Open Questions on the licensed faces named in the original reference.

## Layout

- Page content max-width ~1280px, centered, 32px side gutters (20px on mobile).
- Full-bleed sections alternate polarity — white → dark → white — for an editorial magazine cadence. Vertical rhythm: `{spacing.section}` (96px) between sections, 64px on mobile.
- The hero is a 50/50 split: dark text panel on the left, a white setup-prompt card on the right (stacks vertically below 900px).
- Multi-item groups (the distinction pair, the four prompt routes, weight rows, setup steps) use a 1px-gap grid over a `{colors.border}` background so the gaps read as hairlines. Grids collapse to one column below 760px.
- Body and content are left-aligned. Centered alignment is reserved for the manifesto band only.

## Elevation & Depth

There is no z-axis. The system uses **zero shadows and zero blur for depth**. Separation is achieved by:

- flat tone contrast (white canvas vs near-black bands),
- 1px hairline borders (`{colors.border}`, `{colors.border-input}`),
- whitespace.

The only intentionally floating element is the sticky `Agent` affordance (`position: fixed`, bottom-right) and the sticky nav — both sit above content by `z-index` alone, with no shadow. Backdrop blur is acceptable only on a translucent floating affordance if needed; the current build uses a solid fill.

## Shapes

Two corner radii plus pills:

- `{rounded.sm}` (4px) — buttons, inputs, nav elements.
- `{rounded.md}` (8px) — cards, the prompt block, image containers.
- `{rounded.full}` — the `Agent` affordance pill and any badge.

Dividers are 1px solid hairlines. The brand mark is a small filled square rotated 45° (a diamond), in `{colors.primary}`. No illustrations or decorative graphics; icons only where functional, drawn as simple glyphs.

## Components

- **Announcement bar** (`announcement-bar`) — full-width `{colors.primary}` strip, centered uppercase label text, one inline underlined link.
- **Nav** — sticky white bar, hairline bottom border, diamond mark + uppercase wordmark left, label links + one outlined CTA right. Plain links collapse below 760px; the wordmark suffix drops below 600px.
- **Hero split panel** — left `{colors.surface-deep}` text panel (eyebrow → serif italic headline → subtext → buttons), right white panel holding the setup-prompt card.
- **Buttons** — `button-on-dark-filled` (white on dark, primary), `button-on-dark-outline` (hairline-bordered, secondary on dark), `button-on-light-solid` (carbon on white), `button-ghost` (borderless uppercase link with an animated arrow).
- **Prompt block + copy** (`prompt-block`, `copy-prompt-button`) — monospace prompt text in a `{colors.surface-muted}` block with an `{colors.border-input}` border, paired with a copy button. **Every displayed setup/starter prompt must have its own copy button** that copies the exact text from a single in-page source (so shown ≠ copied can't happen). This is a hard rule (see the standard's frontend section), not a nicety.
- **Card-flat** (`card-flat`) — borderless/hairline-separated content cell, no shadow; used for the distinction pair, prompt routes (on dark), and setup steps.
- **Weight rows** — stepped list with a large serif level numeral, name + description, and a mono surface hint, separated by hairlines.
- **Manifesto band** — centered dark band with the serif "spine" line; separators are dim white, not red.
- **Agent affordance** (`agent-affordance`) — small fixed pill, bottom-right, on every reading page, linking to / triggering Agent Mode. Quiet, never a marketing CTA.
- **Footer** — `{colors.primary}` band with a column grid of file links and an attribution line.

### Accessibility & States

- **Focus:** `:focus-visible` shows a 2px `{colors.accent}` outline, 2px offset — the one always-on use of red, justified as a functional state (one element focused at a time).
- **Hover:** expressed only via opacity shift, border-color change, or background flip — never elevation. The nav CTA flips to a `{colors.primary}` fill with white text; scope the generic link-darken rule to plain links only so it cannot override the CTA's hover (a real bug that was fixed).
- **Copy buttons:** on success, swap label to "Copied" and apply `{colors.accent}` border/text briefly (~1.6s), then revert. Transient and single — does not violate red scarcity.
- **Contrast:** carbon-on-white and white-on-obsidian are high-contrast. `{colors.muted}` on white passes AA for normal text. White subtext at 60% opacity on dark is borderline for very small text — see Open Questions.
- **Keyboard/semantics:** buttons are `<button>`, nav is a `<nav>` with `aria-label`, the affordance has an `aria-label`, the wordmark links to top.

### Motion & Interaction

- **Load reveal:** hero elements rise+fade (`translateY(14px)` → 0, opacity 0 → 1) over 0.7s `cubic-bezier(.2,.6,.2,1)`, staggered at 50/150/250/350ms.
- **Micro-interactions:** 0.15s ease transitions on hover (color/border/background/opacity) and the ghost-button arrow nudge.
- **Smooth scroll** for in-page anchors.
- **`prefers-reduced-motion: reduce`** disables the reveal, smooth scroll, and transitions. All motion is decorative and safe to remove.

## Do's and Don'ts

### Do
- Keep the palette monochrome: white, near-black (`{colors.primary}`/`{colors.surface-deep}`), and warm grays only.
- Use the serif italic display for headlines ≥34px; everything else is Geist.
- Set every label, eyebrow, nav item, and button in `{typography.label}`/`{typography.eyebrow}` — uppercase with positive tracking, never mixed case.
- Separate elements with hairline borders and whitespace, never shadows.
- Alternate white and dark full-bleed bands for editorial rhythm.
- Make every shown setup/starter prompt one-click copyable from a single in-page source.
- Reserve `{colors.accent}` for one transient/functional moment per viewport (copy confirm, focus).

### Don't
- Don't add box-shadows, drop-shadows, gradients, or colored panels.
- Don't use the serif for body or anything below ~32px.
- Don't set the label font in lowercase/mixed case.
- Don't place `{colors.accent}` on more than one element per viewport, and never as a persistent CTA, link, or decoration.
- Don't center body copy — only hero/manifesto headlines.
- Don't use radii other than 4px (controls), 8px (cards), and full (pills/badges).
- Don't apply the landing-page editorial scale to the plain implementation-repo template page.
- Don't show a prompt the reader has to hand-select instead of copy.

## Open Questions

- **Licensed faces.** The original reference named an Exposure-style serif and a "bryant" condensed sans. The build substitutes Playfair Display + Geist (Google Fonts). Confirm whether to license/self-host the named faces or keep the substitutes as canonical.
- **Subtext contrast on dark.** White at 60% opacity on `{colors.surface-deep}` is borderline AA for small text. Confirm a minimum opacity (e.g. 70%) or minimum size for dark-panel subtext.
- **Token delivery.** Tokens are currently inlined per HTML file. Decide whether to emit a shared stylesheet / exported token file (Tailwind/DTCG) once there is more than one page.
- **Unused reference radius.** The reference defined a 32px "buttonsRounded" radius; it is not used here. Drop permanently or reserve for a future component.
- **Persistent brand red.** Confirm the product intends red to remain transient-only (no persistent red brand element anywhere).
