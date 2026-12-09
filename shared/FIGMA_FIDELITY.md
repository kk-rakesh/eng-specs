---
name: figma-fidelity-review
description: "Check that an implemented screen or component matches its Figma design: layout, spacing, type, color, states, responsiveness, copy, assets, accessibility. Also checks that backend contracts carry what the design needs. Use for UI PRs and design-to-code reviews."
---

# Figma fidelity review

Goal: the shipped UI is indistinguishable from the approved Figma at every supported size and state, and uses design tokens instead of magic numbers. Backend work is in scope where the design needs data the API must supply.

## Inputs
Figma file and frame links (with version or node ID), the implementation (PR, preview URL or build), design tokens export, target devices and breakpoints. If the Figma version is not stated, ask which one is approved before reviewing.

## Method
1. **Inventory.** List every frame and variant in Figma: default, hover, focus, pressed, disabled, loading, empty, error, success, long text, small and large screens, dark mode, RTL if supported.
2. **Capture.** Screenshot the implementation at each breakpoint and state. Render the Figma frame at the same size.
3. **Compare** side by side and by overlay (50% opacity or pixel diff). Measure, do not eyeball: use Figma Dev Mode values.
4. **Report** each deviation with frame/node, expected value, actual value, screenshot reference, severity.

## Checklist
- **Layout.** Grid, container widths, alignment, auto-layout direction, gaps, constraints and resizing behavior.
- **Spacing.** Padding and margin match to the token scale. Tolerance: 0 px at 1x unless the design says otherwise.
- **Typography.** Family, weight, size, line height, letter spacing, truncation and wrapping, number formatting.
- **Color.** Exact tokens for text, fill, border, shadow, opacity, gradients. No raw hex when a token exists. Contrast meets WCAG AA.
- **Shape and effects.** Radii, border widths, shadows, blurs, z-order.
- **Assets.** Icons and images are the exported SVG/PNG from Figma at correct sizes and 2x/3x; no substitutes. Image aspect ratio and crop.
- **Components.** Reuse the design system component, not a lookalike. New variant means update the system, not a one-off.
- **States and motion.** Every state in the inventory exists. Transitions match duration and easing from the spec. Loading uses skeletons if designed.
- **Responsive.** Behavior between breakpoints matches the auto-layout intent; no overflow, clipped text or overlap on narrow screens or large font scale.
- **Copy and i18n.** Text matches final copy; strings externalized; longer translations do not break layout.
- **Accessibility.** Focus order and visible focus ring, touch target at least 44x44 pt (48 dp), labels and roles, reduced motion, dynamic type.
- **Data realism.** Layout holds with real data: very long names, missing images, zero, huge numbers, many items.

## Backend contract check
For each screen: does the API return every field the design displays, in the displayed format (currency, dates with timezone, localized text)? Are empty, error and partial-failure responses defined so the designed states can be rendered? Pagination, sort and filters match the design. Error codes map to the designed messages. Flag contract gaps before UI work starts.

## Process rules
- Design tokens are the single source: generate code from the tokens export in CI; do not hand-copy values.
- Visual regression tests (Storybook + Chromatic/Percy, Playwright screenshots, or platform screenshot tests) for each component state; review diffs in the PR.
- Designer sign-off on a preview build before merge for new screens.

## Output
```
## Verdict
Matches / Minor deviations / Major deviations
## Deviations
Frame or node | element | expected | actual | severity | fix
## Missing states
## Contract gaps
## Accessibility
## Questions for design
```
Order by user-visible impact. If it matches, say so briefly and stop.
