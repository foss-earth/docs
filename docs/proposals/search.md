# Search in the new-tab picker

Status: initial implementation in `@g-ai/3d-ui` and the FOSS Earth app,
2026-12-05. Search opens from the first tile in the new-tab grid. It does not
add a permanent Search tab or require a generated index.

## Runtime search data

The shared picker searches current tab definitions, so it includes tabs that
are already open and follows the active app context. The FOSS Earth host adds
section titles and settings from its live `SettingsRegistry`. It searches
setting labels, descriptions, IDs, and static choice labels. Sensitive
settings and settings hidden by their current `visibleWhen` condition are
omitted. Registry subscriptions refresh results when feature settings are
registered or visibility changes.

Custom UI text is supplied as `WindowSearchEntry` metadata through the host's
`searchEntries` property. Entries identify their owning tab, title, optional
section, text, keywords, and an optional target. UI targets use a stable
`data-search-target` value. The Flight Weather panel provides entries for wind
direction, wind speed, and Calm. Future custom panels can reuse their visible
labels in entries and mark the existing target in the UI. Search does not mount
unopened panels to scrape their DOM, since that can start lazy feature work.

## Interaction and navigation

- The search tile is first in the grid and remains available when all tabs are
  open. Activating it expands a focused search field. The unopened-tab grid
  remains visible until a query is entered.
- Matching is local and token based. Exact title and title-prefix matches rank
  first. Results show the tab and section breadcrumb plus matching text.
- Up and Down move the active result, Enter selects it, and Escape closes the
  field and returns focus to the search tile.
- Selecting a tab opens it on the picker side. If it is already open, search
  selects it in its existing window. Settings and section targets expand their
  containing disclosure, reveal advanced settings where needed, then scroll to
  and focus the existing control. Action results navigate to their owner and
  never execute the action.
- Results are derived from the current in-memory tab and settings registrations.
  There is no generated data file, manual index refresh, or app update step.

## Data boundaries

Search is local; it does not send queries to a service. It omits sensitive
settings and entries hidden by their current visibility condition, including
developer-only settings when the developer feature is unavailable. It indexes
registered labels and descriptions, not current setting values, telemetry, or
arbitrary JSX text.

## Coverage

Tabs, settings, section names, setting descriptions, and registered choice
labels are searchable automatically. Custom copy in unopened React panels must
be exposed through `searchEntries` by the feature that owns that text. Search
does not index current setting values, telemetry, or arbitrary JSX text.

The shared UI in `g-AI-org/3d-ui` (package `@g-ai/3d-ui`) owns the picker and
navigation behavior. Hosts supply their own registered settings and custom
text, and retain their controls and feature state. No separate `search`
repository is needed.
