---
name: ui-check
description: Verify a UI/CSS change in the real browser at the project's target widths using chrome-devtools MCP — overflow, tap targets, missing CSS classes, console errors — fix what fails, re-check. Use after any frontend/layout change, or when the user says "check the UI", "does it look right", "ui-check".
argument-hint: "[url or route] [widths, e.g. 1340x800 390x844]"
---

Before you say a UI change is done, prove it works in the browser. Report in a few lines.

1. **Targets.** Use the URL and widths from the arguments. If none are given, use the project's target devices from CLAUDE.md or memory (e.g. the cc-consent-forms tablets are 1340×800 landscape). Fall back to 1280×800, 820×1180 and 390×844.
2. **Browser.** Use chrome-devtools MCP. If it isn't loaded, say so in one line and stop. Don't claim the change was verified. Load each target with `resize_page` (or `emulate`) and `navigate_page`.
3. **Measure, don't eyeball.** Run one `evaluate_script` per width that returns JSON with:
   - horizontal overflow: `document.documentElement.scrollWidth > innerWidth`, plus the elements whose right edge is past `innerWidth`
   - tap targets smaller than 44×44 px among `button, a, input, select, [role=button]`
   - class names used in the DOM that no loaded stylesheet rule matches (only for the classes you just added or changed)
   - console errors and failed network requests (`list_console_messages`, `list_network_requests`)
   - for the changed element: its bounding box and key computed styles, so you can confirm the change actually landed
4. **Fix and re-check.** Fix each failure in the source and reload. Repeat at most 5 passes. Don't touch problems outside the change's scope; list them instead.
5. **Screenshot** only when the change needs a visual judgment (alignment or spacing the user asked about). Take one per width, not one per pass.
6. **Report.** A TL;DR of 2-4 lines: what passed at each width, what you fixed, what remains, and anything you couldn't check.
