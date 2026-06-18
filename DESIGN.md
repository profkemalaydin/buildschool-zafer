# DESIGN — My 20-Year Portfolio Projection

**Mood:** Calm & confident. Soft off-white background, muted greens for the chart. The feel of a private banker's quiet office — no noise, no flashing numbers, no jargon. You open it and exhale.

---

## Layout on a phone screen (top → bottom)

```
┌─────────────────────────────┐
│  PORTFOLIO                  │   ← tiny uppercase label
│                             │
│     $ 1 4 7 , 5 0 0         │   ← HUGE number (today's total)
│     today                   │   ← small caption
│                             │
│  ── 20-year projection ──   │   ← subtle divider
│                             │
│  ╭─────────────────────╮    │
│  │                ___---│    │   ← chart, 3 lines fanning out
│  │           __--      │    │   ← lines draw left-to-right
│  │      _---           │    │
│  │ ----                │    │
│  │ Today    10y   20y  │    │
│  ╰─────────────────────╯    │
│                             │
│  ○ Conservative   $278,400  │   ← legend rows with end values
│  ● Moderate       $421,900  │
│  ● Aggressive     $642,300  │
│                             │
│  ── Assumptions ──          │   ← divider
│  Monthly contribution       │
│  [   $ 500             ]    │
│  Rates: 4% / 7% / 10%       │   ← tap to edit sliders
│                             │
│  ── Holdings (3) ──         │   ← divider
│                             │
│  ┌─────────────────────┐    │
│  │ Index fund   $80,000│    │   ← card
│  └─────────────────────┘    │
│  ┌─────────────────────┐    │
│  │ Apple stock  $42,500│    │
│  └─────────────────────┘    │
│  ┌─────────────────────┐    │
│  │ Crypto       $25,000│    │
│  └─────────────────────┘    │
│                             │
│   [  + Add holding   ]      │   ← full-width, thumb-friendly
│                             │
└─────────────────────────────┘
```

---

## Color palette (4 hex codes)

| Role | Hex | Use |
|---|---|---|
| **Background** | `#F7F4ED` | Soft off-white / warm cream, page bg |
| **Ink** | `#1C2A24` | Deep forest-charcoal, text & primary number |
| **Sage** | `#9CAE9B` | Conservative line (muted, calm) |
| **Forest** | `#3F6B4E` | Moderate line + primary accent (buttons, focus) |
| **Emerald** | `#1B4332` | Aggressive line (deepest green = biggest growth) |

Card surface: pure white `#FFFFFF` with a hair-thin border `#E5E0D6` and a very soft shadow.

---

## Typography

- **Heading + numbers:** Inter (Google Font) — weight 700 for the big total, 600 for section headers. Uses tabular numerals so digits don't jitter when they count up.
- **Body:** Inter — weight 400 for labels, 500 for emphasis.
- **Tiny uppercase labels** ("PORTFOLIO", "Assumptions", "Holdings"): Inter 600, letter-spacing wide, slate gray.

One font family, varied weights. Clean, modern, trustworthy.

---

## First thing the user sees + first thing they tap

**Sees first:** the giant **today's total** value — currency-formatted, calm forest-ink color, the only thing that big on the screen.

**Taps first:** the **`+ Add holding`** button (or, on a fresh install with no data, a friendly empty-state CTA: "Add your first holding to begin").

---

## Key interactions

1. **Add holding** → bottom-sheet style form slides up → name + value → tap "Save" → card appears in the list, today's total animates up to new value, chart redraws.
2. **Tap a holding card** → reveals "Edit / Delete".
3. **Tap monthly contribution** → inline edit, chart recomputes on blur.
4. **Tap a rate** (4% / 7% / 10%) → opens slider, drag to adjust, chart line moves in real time.
5. **All values save instantly** to localStorage. No "save" button on the whole form.

---

## The delight detail

- **Chart lines draw in left-to-right** the first time the page loads, and again whenever a holding/rate/contribution changes. ~900ms ease-out.
- **Big numbers count up** from their previous value to the new value over ~600ms when anything changes. Uses tabular numerals so nothing jumps.

Subtle. No confetti. No bouncing. Just a quiet "the math is recalculating, here's where you stand now."

---

## Mobile-first sizing

- Min tap target: **48×48px**
- Body text: **16px** minimum (no squinting)
- Big total: **48–56px**
- Generous vertical rhythm: **24px** between sections
- Side padding: **20px** so nothing hugs the screen edge
- Full-width primary button at the bottom — reachable with one thumb

---
