# finplanner – dark theme (VS Code colors)

Source of truth: the "Planned – VS Code colors" and "Recurring – VS Code colors" artboards.
Reference markup is in `design-reference/PlannedCode.html` and `design-reference/RecurringCode.html`
(inline-styled mockups; use them for exact spacing and structure, not as code to copy).

The layout and controls stay exactly as they are in the app today. Only colors change.

## Color tokens

Define these as CSS variables (or the equivalent in the project's theme system).

| Token | Value | Used for |
|---|---|---|
| `--bg` | `#1e1e1e` | page background, stat cards inside panels |
| `--surface` | `#252526` | sidebar, main panel/card, profile chip |
| `--surface-control` | `#3c3c3c` | dropdowns, month picker, arrow buttons, "Normal" selector |
| `--surface-active` | `#37373d` | active sidebar item |
| `--border` | `#3c3c3c` | panel and card borders, topbar divider, sidebar divider |
| `--border-control` | `#454545` | borders of controls and profile chip |
| `--row-divider` | `#333335` | list row separators |
| `--text` | `#cccccc` | default text, inactive nav items |
| `--text-strong` | `#ffffff` | headings, active nav item, logo text |
| `--text-row` | `#e6e6e6` | row titles, user name |
| `--text-muted` | `#9d9d9d` | subtitles, card labels, secondary text |
| `--text-dim` | `#858585` | section labels (PLÁN, RODINA), breadcrumb, "Owner", empty state |
| `--accent` | `#007acc` | primary button, logo tile, active nav left bar |
| `--on-accent` | `#ffffff` | text/icons on accent |
| `--income` | `#b5cea8` | income amounts, Income card value |
| `--expense` | `#ce9178` | expense amounts, Expenses card value, month text |
| `--net` | `#9cdcfe` | Net card value |
| `--count` | `#569cd6` | Planned transactions count |
| `--eyebrow` | `#6a9955` | "HOUSEHOLD ACTIVITY" eyebrow text |
| `--icon-income-bg` | `#26352a` | recurring row icon circle, income |
| `--icon-expense-bg` | `#1f3040` | recurring row icon circle, expense |
| `--avatar` | `#d97757` | avatar circle (unchanged) |

Icon colors: income row icon `#b5cea8`, expense row icon `#9cdcfe`.

## Where each token applies

- **Sidebar:** background `--surface`, right border `--border`. Section labels `--text-dim`. Items `--text`. Active item: background `--surface-active`, 3px left bar `--accent`, text `--text-strong`, weight 700.
- **Topbar:** bottom border `--border`. Breadcrumb `--text-dim`, current page `--text`. Primary button `--accent` with `--on-accent` text. Profile chip: background `--surface`, border `--border-control`.
- **Page header:** eyebrow `--eyebrow`, title `--text-strong`, subtitle `--text-muted`.
- **Controls (month nav, picker, type filter):** background `--surface-control`, border `--border-control`, text `--text`; the month value uses `--expense`.
- **Main panel:** background `--surface`, border `--border`.
- **Stat cards (Planned):** background `--bg`, border `--border`, label `--text-muted`, values colored by token (income, expense, net, count).
- **Recurring rows:** divider `--row-divider`, name `--text-row`, meta `--text-dim`, icons `--text-muted`, amount `--income` or `--expense`.

## Contrast notes

All text/background pairs above are at least 4.5:1 except `--text-dim` (#858585 on #252526, about 4.0:1), which is only used for non-essential labels. Raise it to `#8e8e8e` if you want strict AA.

## Not changed

Spacing, radii (cards 12px, panels 16px, controls 8px), font sizes and weights, icon set, and all layout stay as in the current app.
