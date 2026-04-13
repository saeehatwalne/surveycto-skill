# Repeats and Rosters — Complete Reference

---

## METHOD 1 — Open-ended Repeat (+ Button)

### What it is
A repeat group with no `repeat_count`. The user sees an "Add Group" button and can add as many instances as needed.

### When to use
- When the exact number of items is unknown and cannot be asked in advance
- For spontaneous enumeration (e.g. list all businesses, list all parcels)
- For situations where the "+ button" UX is acceptable (usually field staff rather than phone surveys)

### Full syntax example
```
type          | name        | label                          | relevant
begin repeat  | loan_rg     | Loan                           |
integer       | l1_amt      | How much is the loan amount?   |
select_one p29| l2_source   | Who is the lender?             |
decimal       | l3_rate     | What is the interest rate?     |
end repeat    | loan_rg     |                                |
```

### Pros
- Flexible — no need to ask count in advance
- Works well for items the respondent enumerates spontaneously

### Cons
- Enumerators can accidentally add extra instances
- "+" UX can confuse in low-literacy settings
- Data export is in "long" format (multiple rows per submission)

---

## METHOD 2 — repeat_count Driven by Integer Field

### What it is
A repeat group where the number of iterations is controlled by a previously entered integer field.

### When to use
- **Most common method for development economics surveys**
- Household member rosters (driven by `hh_size`)
- Plot rosters (driven by `num_plots`)
- Any roster where asking the count upfront makes sense
- When you need exact match between count and instances

### Full syntax example
```
type          | name         | label                                    | required | constraint
integer       | hh_size      | How many people live in this household?  | yes      | . > 0 and . <= 30
begin repeat  | hh_rg        | Household member                         |          |
  text        | m1_name      | M1. What is this member's full name?     | yes      |
  select_one m2| m2_gender   | M2. Gender                               | yes      |
  integer     | m5_age       | M5. What is their age?                   | yes      | (.>=0 and .<=120) or .=-88 or .=-89 or .=-90
end repeat    | hh_rg        |                                          |          |
```

**The `repeat_count` column entry on the `begin repeat` row:** `${hh_size}`

### Key rules
- The count field (`hh_size`) must be `required: yes` and an `integer` type
- Place the count field immediately before or near the repeat group
- Put a constraint on the count field to prevent impossible values
- The `repeat_count` value is evaluated once when the repeat begins — changing `hh_size` after entering the repeat does not add/remove instances mid-way in mobile Collect (it will in web forms)

### Pros
- Predictable number of instances
- Clean data — no accidental extra entries
- Easier to extract values with `indexed-repeat()` later

### Cons
- Requires knowing the count before entering the repeat
- If respondent revises the count, may need to restart the repeat

---

## METHOD 3 — Hybrid Method

### What it is
A controlled repeat where the count is driven by a previously collected enumeration (often a listing form or preloaded data), not a directly asked integer. The repeat count uses `count()` of a preloaded name list or the result of earlier selections.

### When to use
- **Panel surveys** where members were enumerated in a prior round (preloaded from server dataset)
- When the roster already exists and you're asking follow-up questions per item
- When the count is derived, not directly asked (e.g. count of selected crops, count of eligible members)

### Full syntax example (preloaded prior roster)
```
type          | name              | label                               | calculation
calculate     | o15_prior_members | (hidden)                            | pulldata('baseline_hh', 'tot_members', 'hhid_key', ${hhid})
begin repeat  | prior_mem_rg      | Prior household member              | (relevant=${o15_prior_members}>0)
  calculate   | mem_idx           | Member index                        | index()
  calculate   | calc_pos          | (hidden)                            | concat('member', index())
  calculate   | prior_name        | (hidden)                            | pulldata('baseline_hh', ${calc_pos}, 'hhid_key', ${hhid})
  select_one yesno | still_here   | Is ${prior_name} still in the household? | (required=yes)
end repeat    | prior_mem_rg      |                                     |
```

**The `repeat_count` column on `begin repeat`:** `${o15_prior_members}`

### Pros
- Handles panel attrition elegantly
- No need to re-enumerate the full roster
- Preloaded names appear dynamically in labels

### Cons
- More complex setup — requires preloaded dataset
- Performance can degrade with large rosters

---

## NESTED REPEATS

### When to use
- Agricultural surveys: plot roster → crop sub-roster per plot
- Household → child → vaccine sub-roster
- Firm → product line → sales channel

### Full example: Plot roster → Crop sub-roster
```
type          | name            | label                              | repeat_count
integer       | num_plots       | How many plots does your HH farm?  |
begin repeat  | plot_rg         | Plot                               | ${num_plots}
  calculate   | plot_idx        | Plot number                        | index()
  text        | pl1_plot_name   | PL1. What do you call this plot?   |
  geopoint    | pl2_gps         | PL2. Record GPS of plot center     |
  decimal     | pl3_area_acres  | PL3. Plot area in acres            |
  integer     | num_crops       | How many crops grown on this plot? |
  begin repeat| crop_rg         | Crop                               | ${num_crops}
    calculate | crop_idx        | Crop number                        | index()
    calculate | parent_plot_idx | Parent plot number                 | position(..)
    select_one crop_list| cr1_crop_name | CR1. Crop name            |
    decimal   | cr2_area_acres  | CR2. Area planted (acres)          |
    select_one yesno| cr3_harvested | CR3. Was this crop harvested?  |
    decimal   | cr4_qty_kg      | CR4. Quantity harvested (kg)       | (relevant=${cr3_harvested}=1)
    decimal   | cr5_qty_sold_kg | CR5. Quantity sold (kg)            | (relevant=${cr3_harvested}=1)
    decimal   | cr6_price_unit  | CR6. Price per kg received         | (relevant=${cr5_qty_sold_kg}>0)
    calculate | cr7_revenue     | (hidden) Revenue                   | ${cr5_qty_sold_kg} * ${cr6_price_unit}
  end repeat  | crop_rg         |                                    |
end repeat    | plot_rg         |                                    |
```

### Syntax rules for nested repeats
- Inner repeat's `repeat_count` references a field **within the current outer repeat instance** — just use `${num_crops}` (SurveyCTO resolves to the current instance's value)
- `position(..)` inside an inner repeat gives the index of the **parent** repeat instance
- `index()` inside each repeat gives the **current level's** index (1-based)
- Variable names must still be globally unique — use prefixes (`pl_`, `cr_`)

### Referencing parent repeat values from child repeat
```
# Inside crop_rg, to reference the parent plot's name:
position(..)   # gives parent plot instance number
# To get parent plot name:
indexed-repeat(${pl1_plot_name}, ${plot_rg}, position(..))
```

### Performance considerations for nested repeats
- Memory = outer_count × inner_count × fields_per_level
- 10 plots × 8 crops × 15 fields = 1,200 field instances
- Keep nested repeat fields lean — pull only what you need
- Avoid `sum()` and `count()` across nested levels in `relevant=` — calculate them in separate `calculate` fields
- For very large nesting, consider flattening to a single-level repeat with a plot_id field

---

## REFERENCING ACROSS REPEAT INSTANCES

### Pattern 1: `current()/../fieldname` (within repeat, reference current instance)
Used **inside a repeat** to reference other fields in the same instance:
```
# These are equivalent inside a repeat:
${fieldname}
current()/../fieldname   # explicit form — rarely needed
```

### Pattern 2: `indexed-repeat()` (from outside, reference specific instance)
Used **outside a repeat** to extract a specific instance's value:
```
# Syntax: indexed-repeat(field_inside_repeat, repeat_group_field, index_number)
indexed-repeat(${member_name}, ${hh_rg}, 1)   # 1st member's name
indexed-repeat(${member_name}, ${hh_rg}, 3)   # 3rd member's name
indexed-repeat(${member_name}, ${hh_rg}, ${hh_size})  # last member's name

# Dynamic — get name for current position (use inside a 2nd parallel repeat):
indexed-repeat(${member_name}, ${hh_rg}, index())
```

**House style:** After a repeat, extract values into flat calculate fields:
```
calculate | old_calc_name1  | | indexed-repeat(${member_name}, ${hh_rg}, 1)
calculate | old_calc_name2  | | indexed-repeat(${member_name}, ${hh_rg}, 2)
...
calculate | old_calc_name20 | | indexed-repeat(${member_name}, ${hh_rg}, 20)
```

### Common mistakes with indexed-repeat()
1. **Index out of range** — if you ask for index 5 but only 3 instances exist, returns blank. Always wrap dependent fields with `relevant=${count_field} >= N`
2. **Wrong group name** — the second argument must be the `name` of the `begin repeat` row, not a field inside it
3. **Using inside the same repeat** — `indexed-repeat()` is for referencing from **outside** the repeat. Inside the repeat, just use `${fieldname}` directly.

---

## FOLLOW-UP PATTERNS

### Pattern 1: Follow-up repeat using count-selected (Method 1 — simple but fragile)
```
# Step 1: Multi-select
select_multiple crop_list | selected_crops | Which crops did you grow?

# Step 2: Repeat per selected crop
begin repeat | crop_followup | Crop follow-up | count-selected(${selected_crops})
  calculate  | crop_code     |                | selected-at(${selected_crops}, index()-1)
  calculate  | crop_name     |                | choice-label(${crop_code}, ${crop_code})
  decimal    | area_acres    | Area for ${crop_name} in acres |
end repeat   | crop_followup |                |
```
**Warning:** If user goes back and changes selections after entering follow-up data, data misaligns with crops.

### Pattern 2: Follow-up for ALL options with relevant= filter (Recommended)
Repeat for all possible options, show only selected ones:
```
# Pre-defined max of 10 crop types
# Follow-up question shown only if that crop was selected:

select_one crop_list | cr1_crop_maize | Follow-up: Maize | relevant=selected(${selected_crops}, '1')
select_one crop_list | cr1_crop_rice  | Follow-up: Rice  | relevant=selected(${selected_crops}, '2')
# etc. for all options
```
**Advantage:** Backward navigation safe. Blank values for unselected items are handled cleanly in Stata.

### Pattern 3: Ask each option individually with yes/no (Most robust)
```
select_one yesno | grew_maize | Did you grow maize?
# follow-ups for maize relevant=${grew_maize}=1
select_one yesno | grew_rice  | Did you grow rice?
# follow-ups for rice relevant=${grew_rice}=1
```

### Linking a follow-up to earlier repeat entries
Use `indexed-repeat()` to display a roster member's name in a follow-up question:
```
# Outside the roster repeat, in a follow-up section:
note | mem1_followup | Follow-up for ${old_calc_name1} | relevant=${old_calc_name1} != ''
integer | mem1_income | Monthly income for ${old_calc_name1} | relevant=${old_calc_name1} != ''
```

---

## MULTIPLE PARALLEL REPEATS

### When to use
- Separate plot roster and crop roster that reference each other by plot ID
- Member roster and employment roster where members are referenced by name
- Two rosters collected at different points in the form that share a common key

### Pattern: Parallel repeats linked by position
```
# Repeat 1: Household roster (collected earlier)
begin repeat | hh_rg | Household member | ${hh_size}
  text       | m1_name | Name |
  integer    | m2_age  | Age  |
end repeat   | hh_rg   |      |

# Extract names from first repeat:
calculate | name1 | | indexed-repeat(${m1_name}, ${hh_rg}, 1)
calculate | name2 | | indexed-repeat(${m1_name}, ${hh_rg}, 2)
...

# Repeat 2: Health module (same members, different section)
begin repeat | health_rg | Health follow-up | ${hh_size}
  calculate  | h_mem_idx  |                  | index()
  calculate  | h_mem_name |                  | indexed-repeat(${m1_name}, ${hh_rg}, index())
  select_one yesno | h1_sick | Was ${h_mem_name} sick in the last 4 weeks? |
end repeat   | health_rg |                   |
```

### Pattern: Plot roster linked to crop roster by plot_id
```
# Plot repeat: collect plot_id as calculate using index()
begin repeat | plot_rg | Plot | ${num_plots}
  calculate  | plot_id | | index()
  text       | pl_name | Plot name |
end repeat   | plot_rg | |

# Crop repeat: ask crop + which plot (use select from 1 to num_plots)
begin repeat | crop_rg | Crop | ${total_crops}
  select_one plot_nums | cr_plot_id | Which plot? |
  select_one crop_list | cr_name    | Crop name?  |
end repeat   | crop_rg | |
```

---

## DATA EXPORT IMPLICATIONS

- Repeat group data exports in **"long" format**: multiple rows per submission (one row per repeat instance)
- SurveyCTO Desktop can reformat to **"wide" format**: one row per submission with repeat data spread across columns
- **Stata note:** Long format is more analysis-friendly. Use `reshape` in Stata if wide format needed
- **Naming in export:** Repeat fields are exported with the repeat group name prefix, e.g. `hh_rg-m1_name` (SurveyCTO format varies — check export settings)
- For Stata users, the `indexed-repeat()` + flat calculate pattern (extracting up to N values) gives a wide-format output directly in the survey, without needing post-export reshaping

---

## COMMON DEBUGGING CHECKLIST FOR REPEATS

- [ ] `begin repeat` and `end repeat` names match exactly
- [ ] `repeat_count` field is an `integer` type with `required: yes`
- [ ] All field names inside the repeat are globally unique (not just unique within the repeat)
- [ ] `indexed-repeat()` second argument = the `name` of the `begin repeat` row
- [ ] `indexed-repeat()` index does not exceed the actual count (wrap in `relevant=${count} >= N`)
- [ ] Nested repeats: inner `repeat_count` references a field in the current outer instance
- [ ] No `calculate_here` inside repeat groups (can cause evaluation issues)
- [ ] Audio audit does not use a repeated field as start/end point
