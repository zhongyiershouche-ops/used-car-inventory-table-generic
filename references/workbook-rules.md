# Workbook Rules

## Sheet and Column Mapping

Preferred main sheet names:

- `库存表`
- `Inventory`
- `Stock`
- a user-specified sheet

Preferred columns:

| Meaning | Common Chinese Header | Common English Header |
|---|---|---|
| sequence | 序号 | No. |
| purchase date | 采购日期 | Purchase Date |
| year | 年限 | Year |
| model | 车型 | Model |
| VIN | 车架号 | VIN |
| configuration | 配置 | Configuration |
| condition | 车况概述 | Condition |
| purchase price | 采购价格 | Purchase Price |
| freight | 运费 | Freight |
| record fee | 记录费 | Record Fee |
| repair fee | 维修费 | Repair Fee |
| preparation fee | 整备费 | Prep Fee |
| fee total | 费用合计 | Fee Total |
| total cost | 总成本 | Total Cost |
| progress | 进度 | Progress |
| paperwork | 手续 | Paperwork |
| record | 记录 | Record |
| maintenance record | 维保 | Maintenance |
| cloud | 云端 | Cloud |
| sale date | 售卖日期 | Sale Date |
| sale price | 售卖价格 | Sale Price |
| settlement status | 结算状态 | Settlement |
| gross profit | 毛利 | Gross Profit |
| settlement note | 结算备注 | Settlement Note |
| fee note | 费用备注 | Fee Note |

If the workbook uses a different layout, inspect headers before writing. Do not write by hardcoded column letters until the mapping is known.

## Formula Intent

Formula columns should preserve these meanings:

- sequence: blank unless the row has a vehicle.
- fee total: freight + record fee + repair fee + preparation fee.
- total cost: purchase price + fee total.
- gross profit: sale price - total cost; blank if no sale price.

When editing with low-level XLSX operations, update cached formula values so spreadsheet apps display correct values before recalculation.

## Vehicle Identification

Prefer vehicle lookup in this order:

1. VIN
2. sequence number
3. purchase date plus model
4. model only, if unique

If the user names a model that appears more than once, ask for sequence number, VIN, VIN suffix, or purchase date.

## Cost Parsing

Use these mappings:

- `运费`, `拖车`, `物流`, `运输`: freight.
- `记录`, `查记录`, `出险记录`, `维保`, `查维保`, `云端`, `快递`, `快递费`: record fee.
- `加油`, `油费`: repair fee.
- `喷漆`, `补漆`, `修车`, `维修`, `换件`, `整备`: preparation fee.

When multiple costs are included in one message, sum each category separately.

Examples:

- `查维保15 查云端10元`: add 25 to record fee; fee note `记录费：维保15 + 云端10`; check maintenance and cloud.
- `快递费23元`: add 23 to record fee; append `快递23`.
- `运费800`: add 800 to freight.
- `加油200`: add 200 to repair fee.
- `喷漆500 修车300`: add 800 to preparation fee.

## Fee Notes

Use a compact note per category:

- `记录费：维保15 + 云端10`
- `整备费：喷漆500 + 换件300`
- `维修费：加油200`

If multiple categories exist, separate with semicolons:

`记录费：维保15 + 云端10；整备费：喷漆500`

When adding a new fee to an existing note, append the item rather than replacing prior composition.

## Document Checkbox Rules

Use checkboxes to represent document completion.

Common Chinese user phrases:

- `手续齐了`, `手续有了`, `手续全了`
- `记录齐了`, `记录有了`, `记录全了`
- `维保齐了`, `维保有了`, `维保全了`
- `云端齐了`, `云端有了`, `云端全了`
- `资料全齐了`, `资料都齐了`, `资料全了`

`资料全齐了` and equivalent means all document checkboxes should be checked.

## Add Vehicle Rules

When adding a vehicle from text and images:

- Extract VIN if visible.
- Extract model and configuration from the user's message first; use image text only for missing fields.
- Configuration should be the trim/version phrase only.
- Condition summary should include concise facts: owner count, mileage, paint, keys, insurance, and notable defects.
- Leave unknown values blank.

## Delete Rules

Deletion means clearing the record's data, not deleting worksheet structure.

Preserve:

- row styles
- formulas
- dropdowns
- checkbox cells
- blank template row

If rows below contain vehicles, ask before shifting rows.

## Validation Checklist

After edits:

- Confirm the XLSX zip package has no corrupt entries.
- Parse workbook XML, sheet XML, styles XML, and relationship XML.
- Verify the edited row's display values.
- Verify numeric totals and cached formula results.
- If a viewing copy is configured, copy the updated workbook there.
