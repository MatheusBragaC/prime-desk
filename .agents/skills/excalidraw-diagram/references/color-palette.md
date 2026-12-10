# Color Palette & Brand Style — GNexum / Globalsys

**This is the single source of truth for all colors and brand-specific styles.**

Brand tokens: navy `#000A1E` · royal `#1D1DDB` · cyan `#00F3FF` · orange `#F77308`.
Fonts in brand docs are Poppins / Montserrat / Space Grotesk — Excalidraw uses
`fontFamily: 3` (code/mono), which reads closest to Space Grotesk.

**Rule inherited from the brand:** orange is reserved for *call to action* only. In
diagrams that means the entry point / trigger — never decoration, never a generic box.

---

## Shape Colors (Semantic)

Colors encode meaning, not decoration. Each semantic purpose has a fill/stroke pair.
Fills are light so dark text stays legible; strokes are the saturated brand step.

| Semantic Purpose | Fill | Stroke |
|------------------|------|--------|
| Primary/Neutral | `#d6d6fa` | `#1D1DDB` |
| Secondary | `#e6e6fc` | `#3d3de2` |
| Tertiary | `#f0f0fd` | `#6b6bea` |
| Start/Trigger | `#ffe4cc` | `#F77308` |
| End/Success | `#c9f5e6` | `#0d8f6a` |
| Warning/Reset | `#ffe8cf` | `#c25a06` |
| Decision | `#fff4d6` | `#b07d0a` |
| AI/LLM | `#cdf7ff` | `#0090a8` |
| Inactive/Disabled | `#e8eaf2` | `#7b849c` (use dashed stroke) |
| Error | `#ffd9d9` | `#c22c2c` |
| Instance/Client | `#dbe3f5` | `#2a4a8f` |

**Rule**: Always pair a darker stroke with a lighter fill for contrast.

**Note on AI/LLM**: cyan is the brand's highlight color, so agent/AI elements read as
the "active intelligence" of the diagram — which is usually what deserves attention.

---

## Text Colors (Hierarchy)

Use color on free-floating text to create visual hierarchy without containers.

| Level | Color | Use For |
|-------|-------|---------|
| Title | `#000A1E` | Section headings, major labels (brand navy) |
| Subtitle | `#1D1DDB` | Subheadings, secondary labels (brand royal) |
| Body/Detail | `#5a6480` | Descriptions, annotations, metadata |
| Muted / aside | `#8a93a8` | Counts, notes, "×160", footnotes |
| On light fills | `#16203a` | Text inside light-colored shapes |
| On dark fills | `#ffffff` | Text inside dark-colored shapes |
| Emphasis / CTA | `#F77308` | The one thing the reader must not miss |

---

## Evidence Artifact Colors

Used for code snippets, data examples, and other concrete evidence inside technical
diagrams. The dark panel is the brand navy, so evidence blocks read as "terminal".

| Artifact | Background | Text Color |
|----------|-----------|------------|
| Code snippet | `#000A1E` | `#00F3FF` (keywords) / `#e7ecf7` (body) |
| JSON/data example | `#000A1E` | `#9be6a0` (green) |
| Log / error sample | `#000A1E` | `#ff9d9d` (red) |
| Placeholder / redacted | `#000A1E` | `#6f7fa6` (muted) |

---

## Default Stroke & Line Colors

| Element | Color |
|---------|-------|
| Arrows | Use the stroke color of the source element's semantic purpose |
| Structural lines (dividers, trees, timelines) | `#1D1DDB` or slate `#5a6480` |
| Autonomy / phase boundary | `#F77308`, dashed — marks where automation stops |
| Marker dots (fill + stroke) | `#1D1DDB` |
| Feedback / loop-closing arrow | `#0090a8` (cyan-dark), dashed |

---

## Background

| Property | Value |
|----------|-------|
| Canvas background | `#ffffff` |
