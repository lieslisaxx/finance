# Finora app design system

Reference: `Finora Redesign.dc.html`. Reuse these conventions for any new screen/flow in this app rather than re-deriving them.

## Frame
390×844 iOS mockup, `border-radius:44px`, status bar at top (`9:41` + battery/signal bars), fixed shell, scroll only inside content areas.

## Palette
- Background: `#FAF7F5` (app), `#2B2440` (dark/splash)
- Hero gradient: `linear-gradient(135deg,#2B2440 0%,#6B3F9E 60%,#E8677D 140%)`
- Primary CTA gradient: `linear-gradient(135deg,#E8677D,#9B6FE0)`
- Text: `#241B35` (headings/body), `#8A8296` (secondary/labels)
- Card border: `#E8E1DC`; divider: `#F1ECE8`
- Accent purple: `#9B6FE0`; success green: `#22B37D`; warning gold: `#F0B429`
- Category tag tints: `rgba(240,180,41,.3)` due, `rgba(34,179,125,.35)` paid, red-tinted overdue

## Type
System font stack (`-apple-system,...`). Headings 800–900 weight, `-0.5px` to `-1px` letter-spacing. Labels: 11px uppercase, 700 weight, `.5px` letter-spacing, `#8A8296`.

## Components
- **Buttons**: primary = gradient pill, white bold text, `border-radius:13-16px`, no border. Secondary = white bg + `1px solid #E8E1DC`.
- **Inputs**: white bg, `1px solid #E8E1DC`, `border-radius:10px`, `padding:11px 13px`, label above in uppercase caption style.
- **Cards/list rows**: white bg, `1px solid #E8E1DC`, `border-radius:14-16px`; rows inside separated by `1px solid #F1ECE8`, no border on last row.
- **Avatars/icons**: 34-48px squares, `border-radius:10-14px`, colored fill + initial or emoji.
- **Progress bars**: 5-6px track `#F1ECE8`, filled bar colored or gradient, `border-radius:3-4px`.
- **Segmented pill toggles** (Personal/Family, tab filters): rounded pill container, active segment gets solid bg + dark text, inactive transparent + white/muted text.
- **Modals**: slide up from bottom (`@keyframes slideUp`), rounded top corners.

## Flow structure
Splash → Login/Signup → Onboarding (account type → family create/join with 4-digit code) → App shell with bottom tabs (Home, Bills, Grocery, Goals, Profile). Home = hero header with stat pills + quick actions + priority lists + progress cards, in that order.

## Build approach
1. Single DC file, `<sc-if>` per screen/step, all screens live in one component with state flags (`onSplash`, `onLogin`, `tabHome`, etc.) driven by the logic class.
2. All styles inline; no external CSS.
3. Use `image-slot.js` for user photos (goals, receipts, avatars) — never draw fake photos.
4. Keep new screens visually consistent: reuse existing hex values and radii above rather than introducing new ones.
