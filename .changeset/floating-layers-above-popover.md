---
'@aakashiic/ui': patch
---

Open select, dropdown-menu and tooltip in front of a popover.

Without `--ds-z-overlay`, popovers sat on `z-index: 100` and select, dropdown-menu and tooltip on `50`. A select opened inside a popover, like the time fields of a date-time picker, showed behind the popover and was cut off. They now default to `100`, the same as popovers, and the later one in the DOM paints on top. Dialog, alert-dialog, sheet and drawer stay at `50`. Apps that set `--ds-z-overlay` see no change.
