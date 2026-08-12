# Changelog

All notable changes to the `anchorusapp/design` package are recorded
here. The package follows semver:

- **Patch** (1.0.x) -- typo, comment, lint fix. No selector or token change.
- **Minor** (1.x.0) -- additive: new component, new utility, new icon, new
  token, non-breaking changes to existing components.
- **Major** (x.0.0) -- rename, removal, contract change, breaking visual
  change.

Both consumers (`family-hub-app`, `anchorusapp-control`) bump together
for any minor or major. Branching the design system is forbidden.

## [1.1.0] -- 2026-08-12

Minor release bringing every shared control that sat **below** the compact
touch-target floor up to it, and moving the floor itself into the package so
both consumers get it.

Minor rather than patch because existing components change size; not major
because nothing is renamed, removed or contract-changed, and no consumer
needs a code change. Settings tabs grow 25px -> 32px, the largest visible
movement in the release.

### The floor is now stated in one place

`components.css` gains a "TOUCH-TARGET FLOOR" block above `.btn` recording
both tiers -- 44px standalone, 32px compact-in-cluster -- and, more usefully,
recording that the flat-44px reading was tried and reverted. The numbers were
previously spread across individual rules with no statement of the rule that
produced them, so "is this 32px control a bug or the design?" could not be
answered from the source. It now can.

### Changed

- `.settings-tab` -- 25px -> `min-height: 32px` (+ inline-flex centring).
  The worst offender in the fleet, and the primary navigation for that entire
  screen. `min-width` deliberately stays `0`: these flex to share a row, and
  a width floor would break narrow phones.
- `.btn-icon` -- 29x29 -> `min-height`/`min-width: 32px`. Square, so a
  height-only floor would leave it under in the other dimension.
- `.view-btn` -- gains `min-height`/`min-width: 32px`. The WIDTH is the real
  fix: budget's single-character "Y" range button measured 30x32, so a
  height-only floor reported it clean while it was still too small.
- `.view-toggle-btn` -- same floor, same centring.

### Fixed -- consumer drift on a shared component

The 32px floor for `.view-btn` / `.view-toggle-btn` shipped in June (audit
p19) but landed in **family-hub-app's own `css/app.css`**, not here. A local
override on a shared component means the control plane never received it, so
the two consumers have had visibly different segmented controls ever since.
The rules move here, and family-hub-app drops its override in the same
release. This is precisely the failure mode the package exists to prevent, so
it is named rather than quietly folded in.

### Consumer notes

Both consumers bump together, per the policy above.

- **family-hub-app** -- also deletes the now-redundant local
  `.view-toggle-btn` / `.view-btn` floor from `css/app.css`.
- **anchorusapp-control** -- measured by rendering the CP's real markup
  against its real stylesheet chain under both versions (the CP has no local
  stack, so this is the substitute for driving it):

  | Control | v1.0.9 | v1.1.0 |
  |---|---|---|
  | `.settings-tab` | 419x34 | 419x34 -- **unchanged** |
  | `.view-btn` | 32x29 | 32x**32** |

  The CP's tabs are its own underline design and already sit at 34px, above
  the floor, so `min-height: 32px` is inert for them. Its `.view-btn`
  (backups view) inherits the package outright and gains the floor it should
  have had since June -- the drift fix above, arriving on the consumer that
  never got it. No CP code change needed.

## [1.0.9] -- 2026-05-21

Patch release fixing four WCAG AA contrast failures in the event-colour
palette (`--ev-*-text` tokens), surfaced by a Lighthouse audit of
family-hub-app's Contacts module. The audit flagged only `.ct-badge--
friends` (because that's the badge present in the test fixture), but
the same root issue applies to three other variants -- swept together
to avoid whack-a-mole on future module audits that exercise different
badges.

### Changed

- `dist/tokens.css` -- darkened four `--ev-*-text` token values so all
  six event-colour text tokens hit AA-normal (4.5:1+) when rendered on
  their alpha-blended badge backgrounds over a paper-coloured surface:

  | Token | Was | Now | Contrast |
  |---|---|---|---|
  | `--ev-gold-text`   | `#8b7340` (~3.7:1) | `#7a6230` | ~4.8:1 |
  | `--ev-green-text`  | `#4b823c` (~4.0:1) | `#3d6b30` | ~5.3:1 |
  | `--ev-purple-text` | `#9a4dba` (~4.2:1) | `#8a44a8` | ~5.1:1 |
  | `--ev-copper-text` | `#c07038` (~3.1:1) | `#94552a` | ~4.8:1 |

  `--ev-blue-text` (#2d64a0, ~5.0:1) and `--ev-red-text` (#b43c3c,
  ~5.0:1) were already passing AA on the same bg shape and are
  unchanged.

  Visual effect on consumers: gold/green/purple/copper badges, pills,
  and calendar event chips render with slightly darker label text. Hue
  is preserved -- it's a value-only shift, not a hue rotation.

### Migration

Consumers on v1.0.8 can upgrade with `composer update anchorusapp/
design`. No markup or stylesheet changes required. Calendar event chips,
`.pill-gold` / `.pill-green` / `.pill-purple` / `.pill-copper`,
Contacts category badges, and Budget's `.pill-purple` will all pick up
the darker text automatically.


## [1.0.8] -- 2026-05-21

Patch release fixing two WCAG AA contrast failures in `.summary-card`,
surfaced by a Lighthouse audit of family-hub-app's Budget module.

### Changed

- `dist/components.css` -- `.summary-label` color changed from
  `var(--ink-dim)` (`#9a8f80`, ~3.0:1 on `--linen-inset`) to
  `var(--ink-muted)` (`#6b6055`, ~6.0:1). Affects every "summary card"
  in the system: the budget INCOME / EXPENSES / REMAINING labels,
  Allowance dashboard labels, and any future card built on the same
  pattern.

- `dist/components.css` -- `.summary-value` font-weight changed from
  `500` to `700`. Reason: the value text is inline-coloured by the
  consumer (typically `var(--success)` for positive, `var(--danger)`
  for negative). Those semantic colours hover near the AA-normal
  threshold on `--linen-inset` (`--success` ~4.0:1, `--danger` ~5.0:1).
  Bolding the value brings the text into the AA-Large weight class
  (14pt bold), which only requires 3:1 contrast -- both colours
  comfortably pass at that threshold. Visual effect: summary numbers
  are now bolder, which matches the design intent of these cards
  (the value is the key takeaway, not the label).

### Migration

Consumers on v1.0.7 can upgrade to v1.0.8 with `composer update
anchorusapp/design`. No markup or stylesheet changes required. Expect
summary labels to darken (same shade as other muted text) and summary
values to render bolder.

### Out of scope

`--success` and `--danger` token values themselves are unchanged. If
non-summary surfaces (e.g. a small inline `<span style="color:var(--
success)">` outside a `.summary-card`) also fail AA, that would
warrant a separate review of the semantic-colour palette rather than
folding it into this patch.


## [1.0.7] -- 2026-05-20

Patch release fixing a follow-on WCAG AA contrast failure in the
sidebar-label surface, missed by the v1.0.6 audit. Surfaced by a fresh
Lighthouse pass on family-hub-app post-v1.0.6 deploy: the family-name
chip and nav-group labels still failed AA because they route through
`--sidebar-fg-dim`, which mapped to `--ink-dim` (`#9a8f80`, ~2.8:1 on
`--linen-shade` -- documented in tokens.css as "AA-large on linen only").

### Changed

- `dist/tokens.css` -- `--sidebar-fg-dim` now maps to `var(--ink-muted)`
  (`#6b6055`, AA 6.1:1 on `--linen`, ~4.7:1 on `--linen-shade`) instead
  of `var(--ink-dim)`. Affected selectors: `.sidebar-brand .brand-family`
  (the family-name chip rendered in the sidebar header).

  `--ink-dim` itself is unchanged -- the token's documented contract is
  "AA-large on linen only" and that's preserved for any consumer that
  legitimately needs an AA-Large weight (headings, oversized labels).
  This change tightens the *sidebar mapping* to use the AA-normal token
  because sidebar labels are visually small.

### Migration

Consumers on v1.0.6 can upgrade to v1.0.7 with `composer update
anchorusapp/design`. No markup changes required. Expect the sidebar's
family-name chip to darken visibly -- that is the intended fix.

Consumers that *also* use `var(--ink-dim)` directly on small text in
their own CSS (e.g. family-hub-app's `.nav-group-label`) need a parallel
consumer-side edit to swap to `var(--ink-muted)`; this package change
alone won't fix those.


## [1.0.6] -- 2026-05-20

Patch release fixing a WCAG AA contrast failure in the `--ink-muted`
token, surfaced by a Lighthouse accessibility audit of family-hub-app's
Us module.

### Changed

- `dist/tokens.css` -- `--ink-muted` value changed from `#8a8078` to
  `#6b6055`. The previous value rendered at 3.80:1 on `--linen` and
  3.20:1 on `--sage-50`, below the WCAG AA threshold of 4.5:1 for
  normal text. The new value hits 6.1:1 on `--linen` and 5.7:1 on
  `--sage-50`, comfortably AA.

  Token name unchanged; every existing `var(--ink-muted)` reference
  continues to work and now passes AA without any consumer edits.
  Affected surfaces (a partial list): `.btn-secondary` text,
  `.help-category`, `.help-trigger-btn`, all inactive tab labels,
  `.tfp-row` form labels, `.fbt-dash-label`, plus a long tail of
  consumer-specific muted-text rules in family-hub-app's `js/anchor.js`
  inline styles (Daily prompt meta, voice hero labels, response-text
  muted state, prompt-callout categories).

  `--ink-muted` and `--ink-subtle` now share the same value. This is
  intentional: `--ink-subtle` remains the print-context token (print
  captions/notes), `--ink-muted` is the screen-context token (UI
  secondary text). Same value today, but the print token can drift
  independently if print contexts ever need a different shade (e.g.
  darker for B&W printers).

### Migration

Consumers on v1.0.5 can upgrade to v1.0.6 with `composer update
anchorusapp/design`. No markup or stylesheet changes required.
Expect a visible darkening of muted secondary text everywhere
`var(--ink-muted)` is used -- that is the intended fix.


## [1.0.5] -- 2026-05-04

Minor release promoting the conversation-thread message bubbles to the
package.

### Added

- `dist/components.css` -- `.msg-row` (with `.msg-bubble-self` modifier
  flipping `flex-direction` to `row-reverse`), `.msg-bubble` (with
  `.msg-bubble-self` modifier swapping the paper background for
  `--sage-100`), `.msg-meta`, `.msg-when`, `.msg-body`.

  Pairs with the existing `.avatar-sm` chrome for chat-style threads.
  The `.msg-bubble-self` modifier is applied to both the row and the
  bubble; on the row it flips avatar position to the right, on the
  bubble it picks up the sage tint that reads as "this is us".

  Promoted from family-hub-app's local `css/app.css` (where the
  selectors had been the canonical chrome for feedback-triage and
  support threads) and anchorusapp-control's local `css/app.css`
  (where they were ported verbatim in CP PR #91 to bring the operator
  /support thread into parity). Both consumers now share a single
  source of truth.

### Migration

Consumers on v1.0.4 can upgrade to v1.0.5 with `composer update
anchorusapp/design`. No markup change required for consumers that
already render `.msg-row` / `.msg-bubble`. Consumers that previously
kept the selectors in their local CSS should remove them in the same
PR that bumps the dep, to avoid duplicate-rule cascade ambiguity.


## [1.0.4] -- 2026-05-04

Minor release promoting the bottom tab bar to the package.

### Added

- `dist/responsive.css` -- `.bottom-tabs` (and its children
  `.tab-item`, `.tab-icon`, `.tab-label`). Hidden by default; activates
  inside the existing `@media (max-width: 768px)` block as a fixed bar
  at the viewport bottom, sized by `--tab-bar-h`, with iOS
  `env(safe-area-inset-bottom)` padding for the home indicator.

  Consumers opt in by setting `--tab-bar-h` on `:root` (e.g. `56px`)
  and rendering a `<nav class="bottom-tabs">` with `.tab-item` children
  in their shell HTML. The existing `.content` `padding-bottom` and
  `.install-banner` offset rules already read `--tab-bar-h` and default
  to `0px` for consumers that don't opt in.

  Promoted from family-hub-app's local `css/app.css`, where the
  selectors lived as a "shippable in two repos" duplicate. Both
  consumers now share a single source of truth -- `anchorusapp-control`
  (operator console) had stub markup with the comment "DS responsive.css
  unhides .bottom-tabs below 768px" that wasn't actually true; this
  release makes the comment accurate.

### Migration

Consumers on v1.0.3 can upgrade to v1.0.4 with `composer update
anchorusapp/design` -- no markup change required for consumers that
already render `.bottom-tabs`. Consumers that previously kept the
selectors in their local CSS should remove them in the same PR that
bumps the dep, to avoid duplicate-rule cascade ambiguity.


## [1.0.3] -- 2026-05-04

Minor release adding the Help Center component family.

### Added

- `dist/components.css` -- Help Center drawer + triggers. Selectors:
  `.help-scrim`, `.help-panel`, `.help-panel-header`, `.help-back`,
  `.help-close`, `.help-category`, `.help-title`, `.help-body` (with
  prose typography for `h1`/`h2`/`h3`/`p`/`ul`/`ol`/`li`/`a`/`code`/
  `img`), `.help-empty`, `.help-topbar-btn` (route-aware `?` button),
  `.help-trigger-btn` (inline `?` icon next to a form label or modal
  title), plus the two media queries (`max-width: 600px` for full-
  width mobile drawer; `prefers-reduced-motion` to drop the slide +
  fade).

  Promoted from family-hub-app's local `css/app.css`. Both consumers
  now ship the same Help Center -- `anchorusapp-control` (operator
  console) gains it for operator runbooks; `family-hub-app` (customer
  app) drops the duplicate from its local CSS. Each consumer brings
  its own JS module + corpus + endpoint; the CSS is the only shared
  surface.

### Migration

Consumers on v1.0.2 can upgrade to v1.0.3 with `composer update
engle/design-system` (or `anchorusapp/design`). No breaking changes.
Consumers carrying local copies of any `.help-*` selectors can delete
those after upgrading.

## [1.0.2] -- 2026-05-03

Patch release fixing one issue surfaced minutes after v1.0.1 published.

### Fixed

- `dist/components.css` -- `.modal-share-btn[hidden] { display: none }`.
  Without this, the class-based `display: inline-flex` on
  `.modal-share-btn` beat the UA-stylesheet `[hidden] { display: none }`
  on specificity, so the share button rendered on every modal
  regardless of whether the JS gate (`#modal-share` `hidden` attribute,
  toggled by `setModalShareTitle` in family-hub-app's `js/app.js`)
  intended it to be visible. The button is now correctly scoped to
  the deep-link-shareable detail modals (Recipes, Lists items, Notes
  items, etc.) and stays hidden on every other modal.

This bug also affected family-hub-app `main` before the design-system
extraction, but only became visible during PR-FHA-1's visual review.

## [1.0.1] -- 2026-05-03

Patch release closing four items surfaced during the family-hub-app
canary adoption (PR-FHA-1).

### Added

- `dist/sprite.svg` -- new symbol `icon-user-plus`. Used by Lists and
  Notes module headers for the "share with someone" affordance. Was
  added to FHA's local sprite during the deep-links work after v1.0.0
  was cut; promoted here so all consumers have it.
- `dist/components.css` -- new components `.modal-header-actions`
  (right-aligned share + close pair) and `.modal-share-btn` (inline
  share affordance in the modal header). Same provenance as the icon
  above.
- `dist/tokens.css` -- new surface-indirection variable
  `--sidebar-fg-dim` (defaults to `var(--ink-dim)`). Lets consumers
  retint the sidebar sub-label without rewriting the `.brand-sub` /
  `.brand-family` rule. Operator console (anchorusapp-control) will
  set this to a translucent linen for legibility on the sage-700
  ground.

### Changed

- `dist/components.css` -- `.topbar` and `.content` padding changed
  from `var(--space-5)` (24 px) to `1.25rem` (20 px). The 24 px value
  was operator-console drift that crept into v1.0.0 during extraction;
  the 20 px value matches family-hub-app's pre-adoption rendering and
  is the canonical brand value.
- `dist/components.css` -- `.sidebar-brand .brand-sub` / `.brand-family`
  re-aligned to 10 px / .08 em / `var(--sidebar-fg-dim)` (defaults to
  `--ink-dim`). v1.0.0 used 11 px / .04 em / `--sidebar-fg`, also
  operator-console drift.

### Migration

Consumers on v1.0.0 can upgrade to v1.0.1 with `composer update
anchorusapp/design`. No breaking changes; no consumer-side rule changes
required. Consumers that carried local drift-compensation overrides
matching the values above can delete those overrides after upgrading.

## [1.0.0] -- 2026-05-03

Initial extraction from `family-hub-app/css/app.css`. The package is the
new source of truth for Anchor Us Brand v2 tokens, base styles, canonical
components, responsive rules, icon sprite, and brand marks.

### Added

- `dist/tokens.css` -- Brand v2 tokens (sage, gold, copper, linen, ink,
  divider, semantic, event, chart, meal, print, typography, layout,
  radius, shadow, spacing). Plus surface-indirection variables
  (`--sidebar-bg`, `--sidebar-fg`, `--auth-bg`) so consumers can carry
  approved divergences without forking components.
- `dist/base.css` -- reset, typography utility classes (display-lg,
  display, display-sm, title, subtitle, body-sm, caption, eyebrow), bare
  heading defaults, `.icon` family, atomic utility classes (text-*,
  flex, gap-*, mt-*, mb-*, hidden, etc.).
- `dist/components.css` -- canonical shared components: app-shell grid,
  sidebar shell, topbar, content, auth screen, buttons, forms, cards,
  page-header, pills, modals, toasts, segmented control, empty-state,
  skeleton, spinner, dot, avatars, definition list, filter popover,
  settings tabs, install banner, copper accents, notice, sr-only.
- `dist/responsive.css` -- breakpoints at 768/600/480 px, plus
  `display-mode: standalone` (iOS safe-area-inset), `prefers-reduced-motion`,
  and `hover: none` rules.
- `dist/tokens.json` -- token catalog as JSON, for tooling that needs
  programmatic access.
- `dist/sprite.svg` -- canonical icon sprite (27 symbols) with copper
  metallic gradient definition.
- `dist/brand/mark-glyph.svg` -- brand mark (copper-on-transparent
  gradient anchor-heart). Used in auth hero, sidebar, favicons, OG
  cards.
- `dist/brand/mark-full.svg` -- brand wordmark variant.

### Architectural notes

- Pure static-asset package. No PHP autoload, no JS, no build step, no
  tests. Consumers reference assets directly from
  `vendor/anchorusapp/design/dist/`.
- Approved consumer divergences (operator console sage-700 sidebar/auth)
  are expressed via CSS-var override of `--sidebar-bg` and `--auth-bg`,
  not by forking components.
- `body.mode-intimate` toggles the intimate-mode rules (Fraunces hero,
  pill buttons, larger card radius, etc.). Consumers who don't use
  intimate mode simply never add the class.
