# Advanced-Table-Replacement

# Replace Advanced Table with Handsontable

## What we will use

- **Handsontable (React wrapper)**: Excel-like grid, copy/paste, autofill, validation, filters, merged cells, keyboard nav.
- **HyperFormula**: formula engine for spreadsheet expressions.
- Optional fallback: **AG Grid Community** if licensing blocks production use (no built-in formula engine).

## Where it is used today

- Define Schema modal: `src/components/Common/ModelInventoryAndAssociation/Modals/DefineSchemaModal.jsx`
- Render/edit in model forms: `src/components/Common/AttributesForm/FieldComponents/AdvancedTableRenderer.jsx`
- Read-only views: `src/components/Common/AdvancedTableViewer.jsx`
- Internal component to swap: `src/components/TableSchemaBuilder/*` (single integration point consumed by all above).

## Why replace (current problems)

- Custom-built Excel-like table causes frequent UI/UX bugs, high maintenance cost, limited features (clipboard, formulas, filtering, keyboard behavior), and performance issues at scale.

## How this solves it

- Handsontable provides proven spreadsheet UX with robust editing, selection, clipboard, and validation; HyperFormula brings real formulas. Maintaining only a thin adapter preserves API stability for callers.

## What needs to change (high level)

- Keep `TableSchemaBuilder` public props the same: `initialSchema`, `onSchemaChange`, `tableConfig`.
- Implement a new internal renderer that wraps `<HotTable />` and maps our schema to grid data and back.
- Add A1-to-index mapping utilities and value merge logic (aligns with current `AdvancedTableRenderer` merging behavior).
- Respect `tableConfig.readOnly/editMode/toolbar` and wire to Handsontable options.

## Key implementation details

- Data model mapping
- Our schema shape: `{ cells: { "A1": { value, ...meta } } }`.
- Convert to 2D array for Handsontable; convert back on `afterChange`/`afterPaste`.
- Preserve per-cell metadata in a side map keyed by A1; expose via `cell`/`cells` settings if needed.
- Events
- Use `afterChange`, `afterPaste`, `afterSelection`, `beforeKeyDown` to keep behavior parity.
- Debounce outbound `onSchemaChange` like today.
- Read-only
- Toggle `readOnly` and disable context menu/editing in viewer mode.
- Toolbar
- Keep existing toolbar UI; call Handsontable APIs (formatting, merge/unmerge, data type/validation, conditional formatting if used).

## Production readiness

- Licensing: Handsontable requires a commercial license; secure a license key and set `licenseKey` in env (`VITE_HOT_LICENSE_KEY`). If not feasible, switch to AG Grid path.
- Feature flag: `VITE_FLAG_ADV_TABLE_HOT=true` to gate the new implementation.
- Performance: Enable virtualization, set sensible row/column thresholds, and lazy formula recalculation via HyperFormula.
- Accessibility: Verify keyboard navigation, focus management inside MUI dialogs.
- Security: Sanitize pasted HTML/CSV input; limit allowed cell types for validation.

## Rollout plan

1. Add dependencies and env keys.
2. Implement the Handsontable-backed `TableSchemaBuilder` behind a flag, preserving API.
3. Add mapping utils and unit tests for A1<->index and serialization.
4. QA in two paths:

- Define Schema flow (create/edit schema, save, reopen).
- Model forms (edit values, copy/paste, read-only view).

5. Migrate existing schemas if needed (no migration expected if we keep A1 shape).
6. Canary to a subset of users; monitor errors and performance. Flip flag to default on success.

## Future benefits

- Faster delivery of spreadsheet features; fewer bugs; consistent UX; formula support; better performance for large tables.

## Implementation todos

- Keep API stable by swapping `TableSchemaBuilder` internals
- Add Handsontable + HyperFormula with env-driven feature flag
- Implement A1<->row/col mappers and serializer/deserializer
- Wire toolbar actions to Handsontable APIs
- Implement read-only/view-mode config parity
- Add unit tests for mappers and event adapter
- QA Define Schema and Model Forms flows with copy/paste and formulas
