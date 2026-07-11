---
name: healio-design
description: Use this skill to generate well-branded interfaces and assets for Healio — an AI health-steward app for middle-aged & older adults (中老年), Apple Health–flavoured with a warm, calm, AI-forward tone and a TCM (中医) layer. Contains the foundational design tokens, colour/type systems, elevation ("glass") recipe, and component patterns for prototyping or production.
user-invocable: true
---

Read `README.md` first for the full visual + content foundations, then `tokens.css` for the
exact token values. Browse `preview/` to see each token/component rendered.

Core rules to internalise:
- **Three elevation tiers** (flat / soft / **glass**). The glass recipe — gradient + inner
  highlight + warm long shadow + 0.7 white border + corner colour glows — is the signature;
  use it for primary surfaces, never leave hero cards flat.
- **One brand colour** (switchable) for actions/active/links/glows; **semantic colours fixed**
  (success/caution/**alert red**/AI indigo) and kept distinct from the brand.
- **One hue per metric**; tint cards/icon-tiles with that hue's `soft`.
- **Numbers + plain meaning**, 「您」address, calm reassuring copy, no emoji, AI marked with ✦.
- Inter + Noto Sans SC; radii 11/22/999; 4-grid spacing.

If creating visual artifacts (mocks, slides, throwaway prototypes), copy assets out and produce
static HTML that links `tokens.css`. For production, copy the tokens and follow the rules to
design as an expert in this brand. The live React source of truth is `healio-v2/` (tokens.jsx,
components.jsx); the current visual spec is `DESIGN.md` (v4 · 青玉玻璃).

If invoked with no other guidance, ask what the user wants to build, ask a few focused
questions, then act as the Healio brand designer and output HTML artifacts or production code.
