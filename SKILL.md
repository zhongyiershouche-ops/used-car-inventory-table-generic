---
name: used-car-inventory-table-generic
description: Maintain a used-car inventory Excel workbook for vehicle intake, purchase costs, sale progress, document checkboxes, itemized fee notes, and settlement tracking. Use when the user asks to add a used car, update vehicle fees, mark documents complete, record a sale, settle a vehicle, delete or clear a vehicle row, or manage a used-car stock/consignment workbook.
---

# Used Car Inventory Table

## Purpose

Use this skill to maintain a used-car inventory workbook. It is designed for reusable, GitHub-shareable workflows: do not assume a hardcoded workbook path or a specific user's local folders.

## Workbook Selection

Before editing, determine the workbook path.

1. If the user gives a workbook path, use it.
2. If the current workspace has exactly one likely workbook, such as a file named `*库存*`, `*寄售*`, `*二手车*`, or `*inventory*.xlsx`, use it after confirming from context.
3. If multiple workbooks could match, ask which one to use.
4. If the user wants a desktop copy, sync a copy after updating; otherwise do not assume a desktop path.

Always read the current saved workbook before editing. The user may manually edit and save it between turns.

## Workbook Contract

The skill expects a main inventory sheet with these logical columns:

- sequence number
- purchase date
- vehicle year
- model
- VIN
- configuration/version
- condition summary
- purchase price
- freight
- record fee
- repair fee
- preparation/reconditioning fee
- fee total
- total cost
- progress
- document checkboxes: paperwork, record, maintenance record, cloud
- sale date
- sale price
- settlement status
- gross profit
- settlement note
- fee note

If column names differ, map them by meaning before editing. If a required column is missing, ask before changing the workbook structure.

## Update Workflow

1. Locate the target vehicle by VIN when available.
2. If VIN is not available, use sequence number, then purchase date plus model.
3. If multiple same-name vehicles match, ask for a unique identifier.
4. Apply the requested change while preserving workbook structure, styles, formulas, dropdowns, and blank template rows.
5. Recalculate affected cached formula values, especially fee total, total cost, and gross profit.
6. Validate the workbook package and verify the changed cells.
7. If configured, sync a viewing copy.

## Data Entry Rules

- Purchase date: use the date the user gives the information, in the user's local timezone if known.
- Configuration: fill only the version/configuration text, not manufacturer, engine, or guide price unless the user explicitly asks.
- Purchase price: if context clearly uses ten-thousand-yuan shorthand, convert it to yuan. Example: `18.2` means `182000`.
- New vehicle: use the next blank template row, not a newly generated workbook.
- Delete/clear: clear filled data only. Preserve formulas, styles, dropdowns, checkbox cells, and template row behavior.

## Cost Classification

- Freight/transport: freight column.
- Record fee: record checks, maintenance-record checks, cloud checks, courier/express fees.
- Repair fee: fuel/gas.
- Preparation/reconditioning fee: paint, repair work, parts replacement, preparation work.

When adding a cost, update both the numeric fee column and the fee note. Keep the note compact and readable.

Example:

`记录费：维保8 + 快递23 + 快递12`

## Document Checkboxes

Document checkbox meanings:

- paperwork
- record
- maintenance record
- cloud

Use real checkbox characters where the workbook uses text checkboxes:

- unchecked: `☐` (U+2610)
- checked: `☑` (U+2611)

Mark checkboxes from user wording:

- `手续齐了`, `手续有了`, or equivalent: check paperwork.
- `记录齐了`, `记录有了`, or equivalent: check record.
- `维保齐了`, `维保有了`, or maintenance-record fee: check maintenance record.
- `云端齐了`, `云端有了`, or cloud fee: check cloud.
- `资料全齐了`, `资料都齐了`, `四项都齐了`, or equivalent: check all four.

## Sale and Settlement

When the user says a vehicle sold:

- Set progress to sold.
- Set sale date to the current local date.
- If no sale price is provided, leave sale price and gross profit blank.
- Set settlement status to pending settlement unless the user says it is already settled.

When sale price is provided:

- Fill sale price.
- Gross profit equals sale price minus total cost.

## Reference

For detailed field mapping, phrase handling, validation, and implementation notes, read `references/workbook-rules.md`.
