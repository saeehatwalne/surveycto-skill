# scto — SurveyCTO / XLSForm Design Skill for Claude Code

A Claude Code skill that turns natural-language survey design requests into production-ready SurveyCTO / XLSForm `.xlsx` files and inline sheet tables. Built for development economists, field researchers, and survey programmers.

---

## What it does

Invoke this skill to:

- **Build a full survey form** from a module list or description
- **Add a section or module** to an existing form (household roster, agricultural plot roster, food consumption, health module, etc.)
- **Debug a form** — diagnose broken skip logic, repeat errors, constraint failures, or pulldata issues
- **Generate the `.xlsx` file** via a self-contained Python/openpyxl script, ready to upload to SurveyCTO

The skill produces:
1. Inline pipe-separated sheet tables (survey / choices / settings)
2. A Python/openpyxl script that writes the `.xlsx` file
3. The saved `.xlsx` file

---

## Who it's for

- Development economics researchers running household, agricultural, health, or panel surveys
- Field coordinators programming CAPI instruments in SurveyCTO or ODK
- Survey programmers building forms with complex rosters, cascading selects, preloaded data, or audio audit
- Anyone designing questionnaires for RCTs, impact evaluations, or LSMS-style surveys

---

## Installation

```bash
# Clone into your Claude Code skills directory
git clone https://github.com/yourusername/claude-scto-skill ~/.claude/skills/scto
```

Or manually copy the files:
```
~/.claude/skills/scto/
├── SKILL.md                          # Skill definition (loaded by Claude Code)
├── README.md                         # This file
├── assets/
│   └── scto_template.xlsx            # Blank XLSForm template with standard headers
└── references/
    ├── field-types.md                # All field types: syntax, appearance, constraints
    ├── xlsform-columns.md            # All survey/choices/settings columns
    ├── expressions-and-logic.md      # All operators, functions, skip logic patterns
    ├── repeats-and-rosters.md        # Repeat methods, nested repeats, indexed-repeat()
    ├── advanced-features.md          # Cascading selects, pulldata, server datasets, randomization
    └── dev-econ-modules.md           # 17 complete copy-paste module blocks
```

---

## Quick examples

### Build a household roster
> "Build a household roster module for up to 30 members. Collect name, gender, age, relationship to head, education level, and employment status. Use Method 2 (repeat_count driven by hh_size)."

### Add an agricultural plot module
> "Add an agricultural plot roster. Each plot should collect plot name, GPS center, area in acres, ownership, irrigation source, and soil quality. Then add a nested crop sub-roster per plot with crop name, area planted, whether harvested, quantity harvested, quantity sold, and price per kg."

### Fix a broken form
> "My repeat group isn't showing. The relevant= condition is: relevant=${o15_hhld_mem}>0. What's wrong?"

### Full survey from modules
> "Build a baseline household survey with: identification block, informed consent with audio audit, household roster, dwelling module, food consumption module (HDDS), non-food expenditure, shocks module, and enumerator quality close-out block."

---

## Available modules (17 ready-to-use blocks)

| # | Module | Key fields |
|---|--------|-----------|
| 1 | Form Header | start, end, deviceid, phonenumber, username, duration |
| 2 | Household Identification | enumerator, geographic cascades, HH serial, GPS |
| 3 | Informed Consent | audio audit, consent script, consent gate group |
| 4 | Household Roster | hh_size → repeat: name, gender, age, relationship, education, employment |
| 5 | Dwelling and Assets | roof, wall, floor, water source, fuel, toilet, rooms, asset select_multiple |
| 6 | Food Consumption (HDDS) | 12 food groups, 7-day recall, days consumed, HDDS score calculate |
| 7 | Non-Food Expenditure | 30-day and 12-month recall categories |
| 8 | Agricultural — Plot Roster | num_plots → repeat: GPS, area, ownership, irrigation, soil |
| 9 | Agricultural — Crop Sub-Roster | nested per plot: crop, area, harvest qty, price, revenue |
| 10 | Agricultural Inputs | fertilizer, pesticide, hired labor, family labor |
| 11 | Livestock | species select_multiple, per-species count/sales/milk |
| 12 | Income and Livelihoods | wage employment, self-employment, transfers, remittances |
| 13 | Shocks and Coping | 12-month recall, shock type, severity, months ago, coping strategies |
| 14 | Health | repeat over members: illness, care-seeking, expenditure, chronic |
| 15 | Anthropometrics | children <5: height, weight, MUAC, oedema, z-score note |
| 16 | Women's Empowerment | decision-making, asset ownership, violence (with privacy note) |
| 17 | Enumerator Quality / Close-out | duration_min, soft warning, comments, revisit flag, end GPS |

---

## Key features

### Naming conventions (house style)
- Variable names capped at **32 characters** (Stata compatibility)
- Format: `[module_prefix][q_num]_[snake_case]` — e.g. `m5_age`, `h47_spend_food`, `ag3_plot_area`
- Group names: `grp_[triggering_field]` — e.g. `grp_o8`, `grp_m14`
- Calculator helpers: `calc_` prefix; new-round parallel repeats: `new_` prefix

### Special value conventions
- `-88` = Don't know | `-89` = Refused | `-90` = Not applicable | `99` = Other (specify)
- All integer/decimal constraints include these: `(.>=0 and .<=120) or .=-88 or .=-89 or .=-90`

### Supported SurveyCTO features
- All standard field types (integer, decimal, text, select_one, select_multiple, geopoint, image, audio, date, calculate, note, etc.)
- Audio audit and text audit
- Preloaded CSV data and server datasets with `pulldata()`
- Cascading selects with `choice_filter`
- Nested repeat groups (plot → crop)
- Panel survey roster with dynamic column names (`concat('member', index())`)
- Treatment randomization with `once(random())`
- Back-check dataset sampling
- Field plug-ins
- CATI / phone survey design
- Form encryption
- Multi-language forms (any ISO language code)

### Output
- `.xlsx` file via Python/openpyxl — three sheets (survey, choices, settings), bold frozen headers, auto-sized columns
- Inline pipe-separated tables in the response
- Stata-ready: long variable names capped at 32 chars, integer choice values, -88/-89/-90 special values

---

## Reference files

| File | Contents |
|------|----------|
| `references/field-types.md` | Every SurveyCTO field type: syntax, appearance values, constraints, Android/web notes |
| `references/xlsform-columns.md` | Every column for survey/choices/settings sheets with house style notes |
| `references/expressions-and-logic.md` | All XPath functions, operators, 10 relevant= patterns, 10 constraint= patterns, 12 calculate= patterns |
| `references/repeats-and-rosters.md` | Three repeat methods, nested repeats, indexed-repeat(), follow-up patterns, debugging checklist |
| `references/advanced-features.md` | Cascading selects, pulldata, server datasets, field plug-ins, randomization, encryption, CATI |
| `references/dev-econ-modules.md` | 17 complete copy-paste XLSForm module blocks |

---

## Template

`assets/scto_template.xlsx` — a blank XLSForm with:
- All three sheets (survey, choices, settings) with standard column headers
- Bold, frozen header rows
- Example rows for each sheet
- Standard `yesno` and `yesnodk` choice lists pre-loaded
- Auto-sized columns

---

## Conventions followed

This skill follows the house style of production CAPI forms used in development economics field research:

- Stata-compatible variable names (≤32 characters, integer choice values)
- Special values -88 / -89 / -90 in all numeric constraints and hints
- `once()` around all random draws and timestamps
- `calculate_here` used only for module elapsed-time snapshots
- Audio audit with `p=100; s=[start_field]; d=[end_field]` for full coverage
- `indexed-repeat()` extractions to flat `calculate` fields after each roster
- Cascading location selects for geographic identification
- Panel survey support via `pulldata()` + dynamic column name pattern

---

## License

MIT

---

## Acknowledgements

Built from analysis of production SurveyCTO forms used in development economics research, the official SurveyCTO documentation, and XLSForm specification. Modules follow LSMS / J-PAL / IPA best practices for household survey design.
