---
version: alpha
name: Thabang Lehau — Operator Ledger
description: A monochrome, editorial portfolio for a local-first AI systems engineer. Warm off-white ink on near-black, one signal-orange accent, hairline rules, and technical mono labels. No cards, no gradients, no decorative blur.
colors:
  primary: "#FF5A1F"
  primary-hover: "#F4F3EE"
  bg: "#0B0B0D"
  surface: "#141419"
  surface-raised: "#101014"
  border: "#26262D"
  border-strong: "#38383F"
  text: "#F4F3EE"
  text-muted: "#A3A29B"
  light-bg: "#F7F6F2"
  light-surface: "#FFFFFF"
  light-text: "#141414"
  light-muted: "#5C5B56"
  light-border: "#DCDAD2"
  light-primary: "#C03A00"
typography:
  font-sans: "Instrument Sans, Helvetica Neue, Helvetica, Arial, sans-serif"
  font-mono: "IBM Plex Mono, ui-monospace, SFMono-Regular, Menlo, monospace"
  hero:
    fontFamily: "{typography.font-sans}"
    fontSize: "clamp(3.6rem, 13vw, 9.5rem)"
    fontWeight: 700
    lineHeight: 0.9
    letterSpacing: "-0.045em"
  h2:
    fontFamily: "{typography.font-sans}"
    fontSize: "clamp(1.9rem, 4.5vw, 3.1rem)"
    fontWeight: 600
    lineHeight: 1.05
    letterSpacing: "-0.03em"
  body:
    fontFamily: "{typography.font-sans}"
    fontSize: "1rem"
    fontWeight: 400
    lineHeight: 1.6
  lead:
    fontFamily: "{typography.font-sans}"
    fontSize: "clamp(1.05rem, 2.2vw, 1.3rem)"
    fontWeight: 400
    lineHeight: 1.5
  label:
    fontFamily: "{typography.font-mono}"
    fontSize: "0.72rem"
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: "0.09em"
    textTransform: "uppercase"
  meta:
    fontFamily: "{typography.font-mono}"
    fontSize: "0.74rem"
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: "0.06em"
rounded:
  sm: 2px
  md: 6px
  pill: 999px
spacing:
  section: "clamp(72px, 9vw, 120px)"
  gutter: "clamp(20px, 4vw, 40px)"
  block: "24px"
  stack: "12px"
components:
  btn-primary:
    backgroundColor: "{colors.primary}"
    textColor: "#0B0B0D"
    rounded: "{rounded.md}"
    padding: "0 22px"
    height: 46px
  btn-primary-hover:
    backgroundColor: "{colors.text}"
    textColor: "#0B0B0D"
  btn-ghost:
    backgroundColor: "{colors.bg}"
    textColor: "{colors.text}"
    rounded: "{rounded.md}"
    padding: "0 22px"
    height: 46px
  btn-ghost-hover:
    borderColor: "{colors.border-strong}"
  badge-live:
    backgroundColor: "{colors.bg}"
    textColor: "{colors.primary}"
    rounded: "{rounded.pill}"
    padding: "3px 8px"
    border: "1px solid {colors.primary}"
  nav-link:
    textColor: "{colors.text-muted}"
    textColor-hover: "{colors.text}"
  work-row:
    backgroundColor: "{colors.bg}"
    borderTop: "1px solid {colors.border}"
    padding: "32px 0"
layout:
  container: "{colors.bg}"
  maxWidth: 1120px
  sectionPadding: "{spacing.section}"
  gridGutter: "clamp(32px, 6vw, 80px)"
elevation:
  shadow: "none"
  borderHairline: "1px solid {colors.border}"
shapes:
  radius-sm: "{rounded.sm}"
  radius-md: "{rounded.md}"
  radius-pill: "{rounded.pill}"
---

## Overview

A portfolio that reads like an engineering ledger: strict typography, hairline rules, and a single
signal-orange accent. The composition is editorial rather than SaaS — no card grids, no feature
tiles, no gradient hero. Content is organized as numbered sections, with work items as ruled rows
and contact details as a linked list. The dark default is a near-black canvas with warm off-white
ink; light mode inverts to a warm paper tone with a deeper orange for contrast.

## Colors

- **Primary #FF5A1F** — the only accent. Used for the status dot, section indexes, the hero period,
  live badges, and focus rings. Never a background for large surfaces.
- **Text #F4F3EE** — warm off-white, not pure white. Keeps long text comfortable on near-black.
- **Text muted #A3A29B** — secondary copy and metadata. Must stay legible on the canvas.
- **Surface #141419 / Canvas #0B0B0D** — two-step neutral; surfaces sit only on outlined groups
  (currently unused for large cards by design).
- **Border #26262D** — hairlines that separate sections and list rows.
- **Light mode** — paper #F7F6F2, ink #141414, muted #5C5B56, border #DCDAD2, accent deepened to
  #C03A00 for contrast.

## Typography

Instrument Sans carries display and body text: tight negative tracking at large sizes, normal
tracking at text sizes. IBM Plex Mono handles labels, metadata, tags, and index numbers — always
uppercase at 0.7–0.76rem with wide tracking. Two families, no more. The hero is the one place
where size does the work: 9.5rem maximum, line-height 0.9, letter-spacing -0.045em.

## Layout

Single 1120px column with a fluid gutter (20–40px). Sections are stacked and separated by a single
top rule, with generous vertical rhythm (72–120px). About and contact use a two-column split
(narrative / aside or intro / list) that collapses to one column at 900px. Work items are three
columns: index, content, tags — collapsing to two at 64px with tags moved beneath.

## Elevation & Depth

No shadows, no blur, no glass. Depth comes from hairlines and background steps only. The hero
carries a faint dotted grid, masked to fade at the edges, as the only texture.

## Shapes

Sharp but not sharp: 6px radii on buttons and buttons only, 999px for status badges, square
corners on everything else. Nothing rounded by default.

## Components

- **Primary button** — orange fill, near-black label, 46px tall, 6px radius. Hover inverts to
  off-white fill. Never an outline variant.
- **Ghost button** — transparent with a 1px strong border. Hover darkens the border.
- **Live badge** — pill, 1px orange border, orange mono label. Build badge uses the neutral
  strong border and muted text.
- **Work row** — top border, 32px vertical padding, 56px index column. Hover shifts the index
  and badge to full-contrast text; no background slide or lift.
- **Work link** — mono uppercase label with a 1px strong underline, accent on hover, arrow
  nudges up-right. Only present where a real destination exists.
- **Skill group** — top rule, mono label, list with hairline dividers between items. No cards.
- **Contact row** — 120px type column, value, and right-aligned arrow. Hover nudges the row
  left 12px and the arrow up-right in orange.
- **Theme toggle** — 40px square, 1px border, sun/moon icon swapped by `data-theme`.

## Do's and Don'ts

Do: keep one accent color; use hairlines for structure; let type size create hierarchy; keep
copy factual and specific.

Don't: add gradient fills, glassmorphism, drop shadows, icon tiles, or a fourth font; don't
reintroduce the old stat percentages or the SiteCraft promo block; don't center the hero — it
starts left and rags naturally.
