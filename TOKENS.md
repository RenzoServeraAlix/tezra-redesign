# Tezra v4 — Corbel Token Mapping

Mapping of the CSS variables in `index.html`'s `:root` to the Corbel design-system tokens (`@alixpartners/ui-components`) resolved live via the Corbel MCP.

**Generated on:** 2026-11-18
**Source file:** `index.html` (same folder)

> Convention: every CSS var has a trailing `/* corbel: <dotted name> */` comment in the stylesheet. Fallbacks are noted inline when the Corbel semantic layer did not expose a direct equivalent.

## Backgrounds

| CSS var | Corbel token | Resolved value | Notes |
|---|---|---|---|
| `--bg-canvas` | `bg.canvas` | `#ffffff` | |
| `--bg-level-1` | `bg.level-1` | `#f1f1f1` | |
| `--bg-level-2` | `bg.level-2` | `#e4e4e4` | |
| `--bg-sidebar` | `bg.canvas` | `#ffffff` | fallback — `bg.sidebar` not found |
| `--bg-sidebar-hover` | `bg.level-1` | `#f1f1f1` | |
| `--bg-sidebar-active` | `bg.level-2` | `#e4e4e4` | fallback — `bg.sidebar-active` not found |
| `--bg-topbar` | `text.title` | `#28292c` | fallback — `bg.topbar` not found; v3 value matches `text.title` |

## Text

| CSS var | Corbel token | Resolved value | Notes |
|---|---|---|---|
| `--text-title` | `text.title` | `#28292c` | |
| `--text-primary` | `text.body-primary` | `#4a4a4a` | fallback — `text.primary` not found |
| `--text-secondary` | `text.body-secondary` | `#727272` | fallback — `text.secondary` not found |
| `--text-tertiary` | `text.body-secondary` | `#727272` | fallback — `text.tertiary` not found in Corbel (collapsed to secondary) |
| `--text-disabled` | `text.body-disabled` | `#b2b2b2` | fallback — `text.disabled` not found |
| `--text-link` | `text.link` | `#0369a3` | |
| `--text-contained` | `text.contained` | `#ffffff` | |
| `--text-ai` | `text.ai` | `#632494` | |

## Borders

| CSS var | Corbel token | Resolved value | Notes |
|---|---|---|---|
| `--border-subtle` | `border.light` | `#e4e4e4` | fallback — `border.subtle` not found |
| `--border-default` | `border.default` | `#cccccc` | |
| `--border-strong` | `border.default` | `#cccccc` | fallback — `border.strong` not found (collapsed to default) |
| `--border-focus` | `text.link` | `#0369a3` | fallback — `border.focus` not found; using link color for focus ring |

## Containers

| CSS var | Corbel token | Resolved value | Notes |
|---|---|---|---|
| `--container-green` | `container.green` | `#dff0db` | |
| `--container-green-text` | `text.success` | `#3f702a` | fallback — no `container.green.text`; semantic success text is the green-on-green pair |
| `--container-green-border` | `border.success` | `#a5d192` | fallback — no `container.green.border`; `border.success` is the green border |
| `--container-red` | `container.red` | `#ffebed` | |
| `--container-red-text` | `text.error` | `#bf494e` | fallback — no `container.red.text`; semantic error text |
| `--container-red-border` | `border.error` | `#f1b5b7` | fallback — no `container.red.border`; semantic error border |
| `--container-yellow` | `container.yellow` | `#fffbf0` | |
| `--container-yellow-text` | `text.warning` | `#b86a0f` | fallback — no `container.yellow.text` / `text.yellow`; warning text is the Corbel yellow-on-yellow pair |
| `--container-yellow-border` | `border.warning` | `#ffd0a7` | fallback — no `container.yellow.border` / `border.yellow`; warning border is the Corbel yellow border |
| `--container-blue` | `container.blue` | `#e0eaff` | |
| `--container-blue-text` | `text.link` | `#0369a3` | fallback — no `container.blue.text`; `text.link` is Corbel's info/blue text tone |
| `--container-blue-border` | `border.info` | `#b0deeb` | fallback — no `container.blue.border` / `border.blue`; `border.info` is the blue border |
| `--container-gray` | `container.gray` | `#f7f7f7` | |
| `--container-gray-text` | `text.body-primary` | `#4a4a4a` | fallback — no `container.gray.text`; `body-primary` is Corbel's neutral text on gray |
| `--container-gray-border` | `border.light` | `#e4e4e4` | fallback — no `container.gray.border`; `border.light` is the neutral gray border |
| `--container-ai` | `container.purple` | `#f5ecfd` | fallback — no `container.ai`; `container.purple` is Corbel's AI container |
| `--container-ai-border` | `color.purple.400` | `#d3adf7` | fallback — no `container.ai.border` / `border.purple`; primitive `purple-400` matches v3 AI border |

## Actions

| CSS var | Corbel token | Resolved value | Notes |
|---|---|---|---|
| `--action-primary` | `button.primary.container.color.default` | `#498e2b` | |
| `--action-primary-hover` | `button.primary.container.color.hover` | `#3f7b25` | |
| `--action-primary-tint` | `container.green` | `#dff0db` | fallback — no `button.primary.tint`; `container.green` is Corbel's light-green tint |
| `--action-danger` | `button.primary.container.color.danger.default` | `#cb282e` | |

## Shadows

| CSS var | Corbel token | Resolved value | Notes |
|---|---|---|---|
| `--shadow-sm` | `elevation.level-1` | `0 0 4px 0 #00000029` | |
| `--shadow-md` | `elevation.level-2` | `0 2px 8px 0 #00000029` | |
| `--shadow-lg` | `elevation.level-3` | `0 4px 12px 0 #00000029` | |
| `--shadow-xl` | `elevation.level-4` | `0 4px 16px 0 #00000029` | |

## Spacing (`--d-*`)

**Important:** Corbel has no primitive `d-*` scale — spacing lives inside component-specific tokens (`gap.*`, `padding.*`, `size.*`). The v3 scale (`4/8/12/16/20/24/32/40/48/64`) was retained as a fallback; each row below anchors the v3 value to the closest Corbel semantic context.

| CSS var | Corbel anchor | Resolved value | Notes |
|---|---|---|---|
| `--d-1` | `gap.menu.item.all` | `4px` | fallback — no primitive d-* scale |
| `--d-2` | `gap.toggle.all` | `8px` | fallback — no primitive d-* scale |
| `--d-3` | `gap.dialog.component` | `12px` | fallback — no primitive d-* scale |
| `--d-4` | `gap.dialog.button` | `16px` | fallback — no primitive d-* scale |
| `--d-5` | `gap.navbar.item-group` | `20px` | fallback — no primitive d-* scale |
| `--d-6` | `gap.navbar.tools` | `24px` | fallback — no primitive d-* scale |
| `--d-8` | `size.input.all` | `32px` | fallback — no primitive d-* scale |
| `--d-10` | `size.tabs.container` | `40px` | fallback — no primitive d-* scale |
| `--d-12` | `size.navbar.component` | `48px` | fallback — no primitive d-* scale |
| `--d-16` | — | `64px` | fallback — no 64px in Corbel scale; v3 value retained |

## Radii (`--r-*`)

Same situation as spacing — Corbel has no primitive `r-*` scale. Retained v3 values, anchored to the closest component-specific radius token.

| CSS var | Corbel anchor | Resolved value | Notes |
|---|---|---|---|
| `--r-sm` | `radius.input.all` | `4px` | fallback — no primitive r-* scale |
| `--r-md` | `radius.banner.md` | `6px` | fallback — no primitive r-* scale |
| `--r-lg` | `radius.dialog.all` | `8px` | fallback — no primitive r-* scale |
| `--r-xl` | — | `12px` | fallback — no 12px radius in Corbel; v3 value retained |
| `--r-full` | — | `999px` | fallback — Corbel pill `radius.tag.all = 240px`; v3 `999px` retained |

## Layout (preserved from v3)

These vars were NOT swapped — Corbel exposes no equivalent for application-shell geometry.

| CSS var | Resolved value | Notes |
|---|---|---|
| `--sidebar-w` | `232px` | preserved (v3 value; no Corbel sidebar width token) |
| `--topbar-h` | `48px` | preserved (matches Corbel `size.navbar.component=48px` by coincidence) |
| `--tezra-panel-width` | `400px` | preserved |
| `--tezra-rail-width` | `32px` | preserved |

## Transitions (preserved from v3 but mostly unused)

| CSS var | Resolved value | Notes |
|---|---|---|
| `--t-fast` | `120ms cubic-bezier(0.2, 0, 0.1, 1)` | preserved — mostly replaced by inline `150ms ease` on interactive rules (Task 16) |
| `--t-base` | `160ms cubic-bezier(0.2, 0, 0.1, 1)` | preserved — mostly replaced by inline `150ms ease` on interactive rules (Task 16) |
| `--t-slow` | `240ms cubic-bezier(0.2, 0, 0.1, 1)` | preserved — mostly replaced by inline `150ms ease` on interactive rules (Task 16) |

These vars remain for backward-compatibility, but Task 16 replaced their usages in interactive hover/focus rules with the Corbel standard `transition: all 150ms ease` inline. They are now only referenced by a handful of animation-specific selectors.

## Structural divergences from v3

Known differences between Corbel and v3 that forced fallbacks or intentional reinterpretations:

- **No primitive spacing/radii scale.** v3's `--d-*` / `--r-*` are now fallbacks; for authentic Corbel look, component-specific tokens (e.g. `size.input.all = 32px`, `radius.input.all = 4px`) were used inline on component selectors (Tasks 6–15).
- **Backgrounds are darker.** Corbel's `bg.level-1` (`#f1f1f1`) is darker than v3's (`#F7F7F8`); same for `bg.level-2`. Visual tiering is more pronounced.
- **No tertiary text tier.** Corbel has no `text.tertiary`; `--text-tertiary` was collapsed to `text.body-secondary` (`#727272`).
- **No strong-border tier.** Corbel has no `border.strong`; `--border-strong` was collapsed to `border.default` (`#cccccc`).
- **Focus ring color changed.** v3 used Alix green `#498E2B` for `--border-focus`; Corbel has no `border.focus` and the task mapped it to `text.link` (`#0369a3`). Visible: focus rings are blue in v4, were green in v3.
- **Container palette shifts.** Yellow and blue containers differ meaningfully from v3; see per-row notes. All `container.*.{text,border}` triplets had to be reconstructed from the semantic `text.success/error/warning/info` + `border.success/error/warning/info` pairs since Corbel exposes no `container.*.text` or `container.*.border` members.
- **Shadows are warm-black.** Corbel uses `#00000029` with progressively larger blur/offset; v3 used cool-blue `rgba(16, 24, 40, ...)`.
- **Line-height convention.** Corbel per-component typography uses `line-height: 18px` for 13px text (~1.38); v4 keeps `line-height: 1.5` (~19.5px) as the base body rule since Corbel exposes no body-level token. May feel airier than Corbel designs.
- **AI container.** v3's `--container-ai` → Corbel `container.purple` (`#f5ecfd`); `--container-ai-border` → `color.purple.400` primitive since no `border.purple` semantic exists.
- **Active nav items.** Sidebar active state moved from green (`--container-green`) to neutral (`--bg-sidebar-active` + `--text-title`) — loses the Alix green brand accent.
- **No application-shell tokens.** `bg.sidebar`, `bg.sidebar-active`, and `bg.topbar` do not exist in Corbel; v4 reuses `bg.canvas` / `bg.level-2` / `text.title` to approximate the v3 chrome.

## Components re-skinned (summary)

| Component | Key values from Corbel |
|---|---|
| Button | `min-height: 32px`, `padding: 0 12px`, `border-radius: 2px`, `font-weight: 500`, `transition: all 150ms ease`, `.btn:focus-visible { outline: 2px solid var(--border-focus); outline-offset: 2px; }` |
| Input / Textarea | `height: 32px` (input), `padding: 6px 8px`, `border-radius: 4px`, `border: 1px solid var(--border-default)`, focus `var(--border-focus)` |
| Tabs (`.section-tab`) | `min-height: 40px`, `padding: 10px 22px 11px`, `border-bottom: 2px solid transparent`, hover color `var(--text-title)`, active indicator `var(--action-primary)` |
| Cards | `background: var(--bg-canvas)`, `border: 1px solid var(--border-default)`, `border-radius: var(--r-lg)` (fallback), hover `box-shadow: 0 4px 6px -1px rgba(0,0,0,0.1)` |
| Badges / Chips | Pill radius `240px` (`radius.tag.all`), padding `9px`, font 11-12px |
| Sidebar nav | `padding: 6px 12px`, hover `var(--bg-level-1)`, active `var(--bg-sidebar-active)` + `var(--text-title)` |
| Workspace / sidebar-toggle | hover `var(--bg-level-1)` |
| Modals | `background: var(--bg-canvas)`, `border-radius: 8px`, `border: 1px solid var(--border-subtle)`, `box-shadow: var(--shadow-xl)` |
| Popovers | `box-shadow: var(--shadow-lg)` (softer), `border-radius: var(--r-lg)` |
| Toasts | base + 4 variants (`success/error/warn/info`) via container tokens |
| Tables | row hover `rgba(0,0,0,0.04)`, header bg `var(--bg-level-1)`, header color `var(--text-title)` |
| Hover/focus audit | 81 transitions normalized to `150ms ease`, 66 new `:focus-visible` rules |
