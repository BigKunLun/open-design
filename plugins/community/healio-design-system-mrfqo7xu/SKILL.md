# Healio — Design System

Healio is an **AI health-steward app for middle-aged & older adults (中老年)**. The in-app agent
**「共比邻」**（健康管家人格，当前锁定；家人小安 / 健康教练作为备用人格保留）watches a
wearable's signals and explains them in plain, calm language — patient, never nagging. The visual language is **Apple Health–flavoured**: clean grouped
backgrounds, big legible numbers, one semantic colour per metric, and a warm, reassuring,
AI-forward tone. It also carries a **TCM (中医) layer** — 节气养生 · 体质画像 · 经络时辰.

This folder **distils the Home screen's visual language into the system foundation** — the
tokens, surfaces, and components every other screen (我的 / 绑定手环 / 基本信息录入 / 养生 …)
should be built from. The live source of truth is the prototype at
`Healio Prototype v2.html` (`healio-v2/tokens.jsx`, `healio-v2/components.jsx`).
Current visual spec: **`DESIGN.md`（v4 · 青玉玻璃）**. The older v3 (Apple Health cool-grey)
prototype lives in `archive/` for reference only.

---

## CONTENT FUNDAMENTALS

- **Voice:** a caring family member / steward, not a clinician. Warm, concrete, low-anxiety.
- **Address:** speaks to the user as **「您」**; refers to itself by the agent's name.
- **Numbers first, then plain meaning.** Never a bare metric — always the human read:
  *"静息心率 68 bpm，比平常高 3，跟昨晚睡得浅有关，不严重。"*
- **Natural-language status over raw deltas:** chips say 「更规律 / 偏高 3 / 需关注 / 稳定」,
  not just ↑↓ numbers.
- **Reassuring framing:** lead with what's fine; soften cautions ("不严重", "以后补也来得及").
- **Casing/punctuation:** Chinese full-width punctuation; Latin/numbers in Inter. Mono used
  only for eyebrow labels, IDs, timestamps.
- **No emoji** in product chrome (one 🟢/🟡 status dot is the only exception, used sparingly).
- **AI content is always marked** with the 4-point sparkle ✦ and the indigo AI accent.

---

## VISUAL FOUNDATIONS

**Palette.** Cool-neutral grays for surfaces (iOS system grouped `#F2F2F7` bg, pure-white
cards). Black/white carry a faint cool temperature. **One brand colour** (switchable — coral
today, with brighter emerald/mint/lake/sky options) used for primary actions, active states,
links and brand glows. **Semantic colours are fixed** and never borrowed by the brand: success
green `#34C759`, caution `#FF9500`, **alert red `#FF3B30`** (kept clearly distinct from the
brand), AI indigo `#5E5CE6`. **Each metric owns one hue** (heart/sleep/activity/…); cards tint
with that hue's `soft` variant.

**Type.** Inter + Noto Sans SC, one family, weights 400/500/600/700/800. Numbers use the same
family at 800 with tight tracking and `tabular-nums`. Scale: mono-label 11 · caption 13 ·
label 14 · body 17 · section 22 · title 24 · display 30 · metric 40+.

**Elevation is the signature — three tiers:**
1. **Flat** — a 1px `--line` border. Used only for inset chrome / form fields / dividers.
2. **Soft** — white surface + a very subtle layered shadow. The default card.
3. **Glass** — the hero/elevated surface: a `158–160°` white→warm→cool gradient, a **top inner
   highlight**, a **warm long drop-shadow**, a **0.7-alpha white hairline border**, and one or
   two **radial colour glows** in the corners (brand hue top-right ~24%, AI indigo bottom-left
   ~14%). This is what makes Home feel premium; reuse it for every primary surface.

**Corners & spacing.** Radii: tiles 11 · cards/panels 22 · pills 999. Spacing on a 4-grid;
card padding 16–24, inter-card gap 14–16. Dividers on glass use `rgba(60,60,67,0.07)`, not the
hard `--line`.

**Icon tiles.** Small rounded squares filled with a `white→<category>-soft` gradient, a top
inner highlight and a faint same-hue shadow + 0.5px same-hue border. The icon is stroked in the
category colour. This replaces flat gray chips everywhere.

**Motion.** Restrained. Count-ups for hero numbers; ring/progress eased with
`cubic-bezier(.22,1,.36,1)`; gentle drift/glow loops only on the body-age orb. Respect
`prefers-reduced-motion`. Press = soft; hover = slight tint. No bounces.

**Transparency/blur.** Reserved for floating chrome (the bottom nav `FloatingNav` is a glass bar
`backdrop-filter: blur(24px) saturate(180%)` with a home indicator) and for read-out chips laid
over glass heroes.

**Navigation.** A single app-level **4-tab `FloatingNav` — AI · 首页 · 养生 · 我的** (悬浮胶囊 + 渐变浮标：detached frosted capsule with a coral gradient orb that slides to the active tab).
The former standalone 「数据」 screen is now folded into Home, so there is no 数据/趋势 tab. The older
`HealioTabBar` (5-tab w/ center FAB) in `components.jsx` is **deprecated** — use `FloatingNav`.

---

## ICONOGRAPHY

Lightweight **stroke icons on a 24px grid**, ~2px stroke, round caps/joins (see
`healio/icons.jsx` in the prototype — `IconHeart, IconMoon, IconPulse, IconUser, IconPill, …`).
A few metric glyphs are drawn fill-style (SF-Symbols flavour). The brand/AI mark is a
**4-point sparkle**. No icon font, no emoji as icons, no Unicode glyphs. Icons are almost always
shown inside an **icon tile** (see Components) tinted to the relevant category colour.

---

## INDEX

- `tokens.css` — all foundation tokens as CSS vars (colour, type, radii, spacing, elevation,
  glass recipe, glow). Mirrors `healio/tokens.jsx`.
- `preview/` — the Design System tab cards (Type · Colors · Spacing/Elevation · Components).
- `SKILL.md` — how to design *with* this system.
- Live prototype: `../Healio Prototype.html` (components in `../healio/`).

> **Caveat:** the foundation is distilled from the Home/我的 screens. Marketing-web and slide
> kits are **not** built yet — say the word and I'll add them.

## Provenance

Formalized by Open Design from candidate 0ab9e044-b8c4-4ef3-a144-5b99319153cc.
