# FinMate v2.7

Compact Planner, three navigation tabs, explicit row add/delete with confirmation, temporary validation messages. Deletion removes matching templates and overrides across all dates; paid rows are protected. Back up before deleting. Refresh is available in More.

# FinMate v1.7
Upload all files to the existing GitHub Pages repository root. Existing Firebase configuration and rules are unchanged. No migration required for v1.0 profiles. Refresh the installed app after deployment.

Expenses: select month and pay period, tap +, enter a positive planned amount, and select one-time or monthly recurrence. Monthly both creates a payment in each period. Tap a row to edit that occurrence only; checkbox records paid status. Actual amount defaults to planned if marked paid. Unpaid total excludes paid entries. Recurring schedules can be edited or ended from Manage recurring schedules; template edits affect all non-overridden periods, including historical periods. Use occurrence edits to preserve individual values. Ending a schedule excludes selected month onward. Removing an occurrence stores a skip override. No automatic bank integration or payroll calculation. No spreadsheet migration yet.

Data is stored under finmate_users/{uid}/expenses. Monetary values are integer centavos. Existing rules isolate accounts but do not enforce field validation or single-account exclusivity. Live Firebase, device and upgrade testing pending. Network required for reliable access. Do not enter real records until testing with sample data.

## v1.2
Income tab: effective-dated salary defaults separately for 15th and month-end; edit payday to save a snapshot and optionally enter actual net received. Other income supports bonus, 13th month and other net amounts. Home shows selected payday expected income less planned expenses and received less paid expenses. These are period movements, not cumulative balances. Withholding tax and contributions are manual inputs, not statutory calculators. Salary is annual/24; ND is annual/divisor/hours × rate × ND hours. Monetary values are integer centavos. Defaults are blank for private amounts; no spreadsheet data is embedded. Saved payday snapshots are not changed by later settings; unsaved projections follow effective-dated defaults. Existing Firestore rules unchanged. Live device and Firebase tests pending.

## v1.3
Debt schedules use existing expense documents, with fixed installments and a smaller final payment when needed. Enter remaining contractual payments, not principal alone. Actual payments reduce the tracked balance but do not reschedule the contractual plan. Existing manually entered loan expenses must be removed or ended before adding the same debt. No rule changes. Schedule terms are locked after creation; name and notes remain editable. No automatic interest or early settlement calculations.

## v1.4
Forecast tab: save start month, signed opening cash and 3–36 month horizon. Monthly and semi-monthly views share the same underlying payday balances. Uses planned income and expense occurrences (including debt schedules) only, not actual cash receipts. Missing salary settings are flagged and counted as zero. First shortfall and first recovery refer to payday closing balances, not daily bank balances. Settings saved on existing private profile document; no rule changes. No migration or live testing performed.

## v1.5 — Vacations and savings goals
Plans tab: create a vacation with group budget, headcount and personal budget; schedule individual personal payments into Expenses and Forecast. Edit or mark payments paid via Expenses. Goal balances are manually updated earmarks, not cash expenses. Trip deletion is blocked while linked payment records exist to preserve history. No new rules or indexes required. Existing records are unchanged. Live authentication and device testing required.

## v1.6 — What-if simulations
Open Forecast → What-if. Uses saved forecast settings and planned records. Add temporary net salary percentage changes, one-time net income, extra expenses per payday, reductions or early settlement using a lender quote. Settlement replaces that debt's planned installments from the selected payday onward. No automatic interest, tax or statutory contribution recalculation. Changes are not saved and clear on leaving, refresh or live data re-render. Compare monthly closing balances and payday shortfall/recovery. No Firestore changes. Live browser and Firebase testing pending.

## v1.7 — Import and export
Home → Import, export and backup. Download TSV template, replace sample with planned records, paste tab-separated rows and preview. Columns: type (expense/income), month (YYYY-MM), period (15/end), name, category, amount (PHP decimal). One-time expenses and other income only; salary settings, loans, vacation links and actual payments must be configured separately. Import up to 400 rows per transaction. Stable IDs skip previously imported names for the same type/payday; existing manually created records are not deduplicated. Do not import overlapping schedules or salary. JSON export includes expense/income documents and forecast settings; restore is not implemented. Keep backup private. No real workbook data included. Live Firebase testing pending.

## v1.8
Deploy only this ZIP. Private migration JSON is separate. Home > Import, export and backup > Restore private JSON / migration. Prefer empty account; existing IDs are skipped, overlapping manual schedules are not detected. Source archive preserves all nonempty workbook cells and formulas, including old sheets; active forecast uses current Expenses only. Imported debts use exact irregular budget slots. Workbook withholding formula is optional and is not a statutory tax engine. Vacation source details are informational, not duplicate cash payments. Baguio date discrepancy is retained in source text. Restore is additive, not destructive; batches may partially complete and can be retried.

## v1.9
Planner is default. Swipe across cutoff columns; desktop drag or use the move icon on touch devices. Moves are occurrence overrides, not contractual changes. Paid cards cannot move. Vacation plans and linked payments are excluded from active views; legacy data remains in Firebase and backups. Known imported Pasay/Baguio payments are excluded; other manually entered travel expenses remain. Savings goals are under More. Cumulative starts at saved forecast opening month. No rules changes.

## v2.0
Compact iOS styling, contained dialogs, dotted touch drag grip, per-cutoff ordering stored in profile, simplified forecast and debt rows. Drag within a cutoff to reorder; drag across to reschedule unpaid payments. Swipe the board outside the grip.

## v2.2
Spreadsheet planner: inline occurrence name and amount edits, one-time payable entry, cutoff totals and drag scheduling. Existing recurring and debt setup screens remain.

## v2.2
Aligned payable-name rows, grouped month headers, inline amounts, row ordering and bottom financial summaries. Same-name payments share a row; multiple occurrences remain individually editable.

## v2.3
12-month matrix; tap to edit, hold for 420 ms to move a payment within its row or reorder a row. Tap the blank row name to create a payable, then enter amounts. Occupied destinations are rejected; paid cells are locked. Existing shared expense and income collections remain the source of calculations. Safari gesture behavior requires device testing.

## v2.4
Planner starts at forecast start, with 24 cutoffs. Columns control hides individual cutoffs without changing calculations. Drag ghost and destination feedback; planner scroll area sits above navigation.

## v2.6
- Compact spreadsheet: 11px display text, approximately 23px payable rows, 132px name column and 94px cutoff columns on phones. Editing retains 16px input text to avoid Safari focus zoom.
- Refined toolbar and dialog buttons, with separated Cancel and destructive Delete actions. Existing confirmation, gesture, data and calculation logic retained.
- Actual iPhone rendering and live Firebase tests remain pending.

## v2.7
Planner permits clearing unpaid debt occurrences. Income uses a 12-month editable payroll matrix; edits create individual payday snapshots. Existing defaults and extra-income dialogs remain available. Paid history remains protected.

## v2.9
Unified white application surfaces, right-side drawer with outside dismissal, keyboard-aware sheet viewport. Expenses removed from drawer; stored records retained. Live iOS testing pending.
