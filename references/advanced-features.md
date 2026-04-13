# Advanced Features — Complete Reference

---

## CASCADING SELECTS

### What it is
Dynamically filtering a choice list based on a prior selection — e.g. region → district → ward → village.

### Setup: choices sheet
Add one or more filter columns. The column name can be anything (e.g. `filter`, `filter_region`, `filter_district`). Each choice row has values in these columns indicating which parent values should show it.

```
CHOICES SHEET:
list_name | name | label        | filter_region | filter_district
district  | 1    | Nairobi      | 1             |
district  | 2    | Mombasa      | 2             |
district  | 3    | Kisumu       | 3             |
ward      | 101  | Westlands    | 1             | 1
ward      | 102  | Langata      | 1             | 1
ward      | 201  | Nyali        | 2             | 2
```

### Setup: survey sheet
Use the `choice_filter` column on the select field that should be filtered:

```
SURVEY SHEET:
type              | name       | label          | choice_filter
select_one region | s1_region  | Select region  |
select_one district| s2_district| Select district| filter_region=${s1_region}
select_one ward   | s3_ward    | Select ward    | filter_region=${s1_region} and filter_district=${s2_district}
select_one village| s4_village | Select village | filter_district=${s2_district}
```

### Multi-level cascade (country → state → district → village)
```
choice_filter column values:
- state:    filter_country=${s1_country}
- district: filter_country=${s1_country} and filter_state=${s2_state}
- village:  filter_state=${s2_state} and filter_district=${s3_district}
```

### Loading choice list from preloaded CSV via search()
```
SURVEY SHEET:
type                | name       | appearance                                              | choice_filter
select_one district | s2_district| search('locations', 'matches', 'region_id', ${s1_region})|

CHOICES SHEET (one row defines the mapping):
list_name | name      | label
district  | region_id | district_name
```
The `name` column contains the CSV column name for the choice value; `label` contains the CSV column for display text.

### Notes
- `choice_filter` is evaluated client-side — all choices are loaded into memory
- For very large location lists (>2,000 choices), use `search()` from preloaded CSV instead
- Online form designer supports only single filter column; use spreadsheet for multi-column filters

---

## PRELOADING DATA

### What it is
Attaching an external CSV (or server dataset) to a form and pulling values from it during data collection using `pulldata()`.

### CSV format requirements
- First row: header with column names (short, unique, no spaces)
- Key column: name must end with `_key` (e.g. `hhid_key`, `plotid_key`, `concat_id_key`)
- At least one column uniquely identifies each row
- Comma-separated (not semicolons)
- UTF-8 encoding for non-Latin scripts
- Can be zipped (.zip) for large files

**Example CSV structure:**
```
hhid_key, respondent_name, gender, age, num_members, member1, member2, ...
1001,     Ali Hassan,      male,   42,  4,           Fatima,  Omar, ...
1002,     Grace Wanjiru,   female, 35,  3,           James,   Mary, ...
```

### pulldata() syntax
```
pulldata('dataset_id', 'column_to_pull', 'key_column_name', lookup_value)
```

**Examples:**
```
# Pull respondent name:
pulldata('household_list', 'respondent_name', 'hhid_key', ${hhid})

# Pull count of prior members:
pulldata('baseline_data', 'tot_members', 'hhid_key', ${hhid})

# Concatenated key lookup (house style):
pulldata('main_endline2', 'member1', 'concat_id', ${concat_id})

# Dynamic column lookup using calculated column name:
pulldata('baseline_data', ${calc_position}, 'hhid_key', ${hhid})
# where calc_position = concat('member', index())
```

**Type conversion:** Preloaded data arrives as text. Use `number()` or `int()` when numeric:
```
number(pulldata('rates', 'exchange_rate', 'currency_key', ${currency}))
int(pulldata('baseline', 'age', 'hhid_key', ${hhid}))
```

### Attachment methods
1. **Direct CSV upload:** Attach CSV when uploading form to SurveyCTO
2. **Named server dataset:** Upload CSV as a dataset, then attach by dataset ID — allows updating without re-uploading the form

### Using pulldata() for dynamic defaults on visible fields
```
# In a visible text field's `calculation` column (not a calculate field):
calculation: pulldata('household_list', 'phone', 'hhid_key', ${hhid})
```
This pre-fills the field with the pulled value; the enumerator can edit it.

### Dynamic column names in pulldata()
A powerful pattern from the sample form — use a calculated field name as the column argument:
```
calculate | calc_position | | concat('member', index())
calculate | prior_name    | | pulldata('baseline', ${calc_position}, 'hhid_key', ${hhid})
```
This dynamically fetches `member1`, `member2`, etc. based on the current repeat index.

---

## SERVER DATASETS

### What they are
Server-side datasets that persist independently of any single form. Forms can publish data into them and pull data from them.

### Use cases
1. **Listing → main survey:** Listing form populates a household sample dataset; main survey pulls from it
2. **Panel surveys:** Round 1 creates the roster; Round 2 pulls prior roster from dataset
3. **Back-checks:** Main survey randomly samples submissions into a back-check dataset; back-check form pulls from it
4. **Enumerator management:** Enumerator dataset linked to form for `enumerator` field type

### Linking a listing survey to a main survey
```
# 1. Listing form publishes hhid, address, name, team to "hh_sample" dataset
# 2. Main survey attaches "hh_sample" as preloaded data
# 3. Main survey uses search() for HH selection:
type: select_one household
name: hhid
appearance: search('hh_sample')
# choices sheet: list_name=household, name=hhid_key, label=address,respondent_name

# 4. Then pull remaining data:
calculate | r_name | | pulldata('hh_sample', 'name', 'hhid_key', ${hhid})
calculate | r_team | | pulldata('hh_sample', 'team', 'hhid_key', ${hhid})
```

### Conditional publishing
Only publish submissions meeting a criterion (e.g. only sampled households):
- In SurveyCTO server console → Dataset configuration → set publish filter expression
- Example: publish only if `bc_selected = 1`

### pulldata() from a server dataset vs CSV
- Syntax is identical: `pulldata('dataset_name', 'col', 'key_col', val)`
- Server datasets update automatically as new forms are submitted (within ~10 minutes)
- CSVs require manual re-upload to update

### Back-check dataset pattern
```
# In main survey: random 15% sample
calculate | randnum_bc  | | once(random())
calculate | bc_selected | | if(${randnum_bc} <= 0.15, 1, 0)
calculate | survey_date | | once(string(today()))

# Back-check dataset receives: hhid, respondent_name, key_answer, survey_date
# (published only where bc_selected=1)

# Back-check survey: search and pull original answer for comparison
type: select_one backcheck_hh
name: bc_hhid
appearance: search('bc_sample')

calculate | orig_income | | pulldata('bc_sample', 'reported_income', 'hhid_key', ${bc_hhid})
integer   | bc_income   | Reported income (re-verify): | # ask same question again
calculate | discrepancy | | if(${bc_income} != number(${orig_income}), 1, 0)
```

---

## FIELD PLUG-INS

### Syntax in the type column
```
# Online designer:
type: text    appearance: custom-pluginname

# Spreadsheet: use plug-in name without .fieldplugin.zip extension
type: text
appearance: custom-slider
# or with parameters:
appearance: custom-slider(min=0, max=100, step=5)
# or with field references:
appearance: custom-slider(min=0, max=${plot_area}, step=0.5)
```

### Supported base field types for plug-ins
`text`, `integer`, `decimal`, `select_one`, `select_multiple`

### How to pass parameters
- Online designer: comma-separated in "Plug-in parameters" box: `min=0, max=10, color='blue'`
- Spreadsheet: parentheses in appearance: `custom-myplugin(min=0, max=10, color='blue')`
- Parameters can reference field values: `custom-slider(min=0, max=${hh_size})`

### Attachment
- File format: `pluginname.fieldplugin.zip`
- Attach via: Form settings → Attachments → upload .fieldplugin.zip
- Or attach like a CSV media file in spreadsheet-based definitions

### Web form compatibility
- Most plug-ins are mobile-only. Check plug-in developer documentation.
- Some plug-ins have web fallbacks; most do not.

### Common plug-ins for development economics surveys
- **Number slider** — for subjective scales, WTP questions
- **Signature** — for consent forms
- **Rating** — star ratings for satisfaction
- **Likert grid** — compact battery of Likert items
- **Geofencing** — alert if enumerator is outside allowed area
- Check the SurveyCTO field plug-in catalog for current options

---

## RANDOMIZATION

### Randomize choice order
```
type: select_one treatment_arm
appearance: randomized              # randomize all choices
appearance: randomized(1, 1)        # randomize all except first and last
appearance: randomized(${hhid})     # seed with household ID for reproducibility
appearance: randomized(329, 0, 1)   # fixed seed + keep last choice fixed
```

### Random number generation
```
type: calculate
name: r1_randnum
calculation: once(random())         # uniform 0–1, frozen at first evaluation
```
**Always** wrap `random()` in `once()` — without it, the value regenerates on every field navigation.

### Binary treatment assignment
```
calculate | r1_draw       | | once(random())
calculate | r1_treatment  | | if(${r1_draw} <= 0.5, 1, 0)
# Show treatment arm content:
begin group | grp_treatment | | relevant=${r1_treatment}=1
  note | treat_content | [Treatment content here] |
end group   | grp_treatment | |
```

### Stratified randomization (multiple arms)
```
calculate | r1_draw       | | once(random())
calculate | r1_arm        | | if(${r1_draw} < 0.33, 1, if(${r1_draw} < 0.66, 2, 3))
# Arm 1 (33%), Arm 2 (33%), Arm 3 (34%)
```

### Seeded randomization for reproducibility
```
# Seed with HH ID so same HH always gets same randomization:
appearance: randomized(${hhid})

# Or in a calculate field, store once to freeze:
calculate | r1_seed | | once(number(${hhid}) mod 1000)
```

### Auditing randomization
Add a text audit field with `choices` appearance to record which options were shown:
```
type: text audit
name: audit_randomization
appearance: choices
```

---

## DYNAMIC FORM NAMING (instance_name)

### What it does
Creates a human-readable label for each saved/submitted form in the Collect app.

### Where to set it
In the **settings sheet**, `instance_name` column (row 2). Cannot be set in the online designer — must be done in spreadsheet.

### Syntax
```
concat('PREFIX - ', ${hhid}, ' - ', ${respondent_name})
concat(${district_code}, ${ea_code}, '_', ${hh_serial})
concat('Round', ${round_num}, '_HH', ${hhid}, '_', string(today()))
```

### Rules
- Must evaluate to a **string**
- Use `string(today())` for dates (bare `today()` won't work)
- Reference any form field
- Evaluated at finalization — uses values entered during interview

### Best practices for panel surveys
```
# Include: study ID + round + HH ID + interviewer code
concat(${study_id}, '_R', ${round_num}, '_', ${hhid}, '_', ${enum_code})
```

---

## AUDIO AUDIT — EXTENDED REFERENCE

### Covering specific sections
```
# Start at field X, end at field Y:
appearance: p=100; s=consent; d=closeout_note

# Multiple section-based audits (all fire independently):
# Row 1: audio audit starting at consent section
type: audio audit  name: audit_consent  appearance: p=100; s=consent; d=grp_section2

# Row 2: audio audit for sensitive section only
type: audio audit  name: audit_sensitive  appearance: p=100; s=sensitive_intro; d=sensitive_end
```

### Sampling strategies
```
p=100           # all submissions
p=50            # 50% random sample
p=10; s=0-1800; d=120   # 10% sample, random start 0-30min, 2min recording
```

### Storage and export
- Recordings export as `.mp4` files in media subdirectory
- File size: ~500KB-2MB per minute at default quality
- Set `quality=voice-only` in parameters for smaller files
- Factor storage into server plan when using `p=100`

---

## TEXT AUDIT — EXTENDED REFERENCE

### Using text audit to flag fast responses
```
# In calculate field post-survey:
calculate | fast_fields | | join-if(', ', ${field_name_in_text_audit}, ${duration_seconds} < 2)
```
Text audit exports a CSV per submission; flag analysis typically done in Stata/R post-export.

### eventlog for detailed quality monitoring
```
type: text audit
name: form_audit
appearance: eventlog; choices
```
Records every visit, re-visit, and backtrack with millisecond timestamps. Useful for CATI call management analysis.

---

## ENCRYPTION

### Setup
1. Generate key pair: SurveyCTO Design tab → Tools → Create new key
2. Key files: `keyname_public.pem` (share widely) + `keyname_PRIVATEDONOTSHARE.pem` (guard closely)
3. Add `public_key` to settings sheet — paste entire contents of the `.pem` file
4. **Must be set before any data is collected. Cannot be added after deployment.**

### What gets encrypted
- All field data in the submission
- File attachments (photos, audio) — always encrypted even if field is `publishable: yes`
- Data at rest on SurveyCTO server

### What stays unencrypted
- Fields marked `publishable: yes` in the survey sheet (their values only, not file attachments)
- Form metadata (submission ID, timestamps) needed for server operations

### Decryption workflow
1. Export via SurveyCTO Desktop or Data Explorer
2. Provide private key when prompted
3. Decrypted CSV/Stata dataset is generated locally

### Key management best practices
- Store private key in a password manager (text) rather than a file
- Generate on an air-gapped computer if data is highly sensitive
- Keep a secure backup — **losing the private key means data is permanently inaccessible**

---

## CATI / PHONE SURVEY DESIGN

### Differences from CAPI
- No GPS collection (no device GPS; enumerator is in call center)
- No image, video, barcode, geoshape, or geotrace fields
- No audio audit (web-based call center) — but `phone-call-log()` and `phone-call-duration()` work on Android
- Navigation must be keyboard-friendly
- Questions must be readable aloud — avoid matrices, avoid long select lists
- Web forms on desktop/laptop for call centers; SurveyCTO Collect on Android for mobile CATI

### Key CATI-compatible field types
`text`, `integer`, `decimal`, `select_one`, `select_multiple`, `note`, `calculate`, `date`, `time`

### Managing call outcomes
```
select_one call_status | s1_call_status | Call outcome
# choices: 1=Completed, 2=Partial, 3=Refused, 4=No answer, 5=Wrong number, 6=Callback
calculate | callback_date | | if(${s1_call_status}=6, string(today()), '')
```

### Call metadata collection
```
calculate | call_duration | | phone-call-duration()   # Android only
calculate | call_log      | | phone-call-log()         # Android only
```

### CATI form design rules
- Keep select lists short (≤8 options for phone)
- Use `field-list` appearance sparingly — better to paginate
- Add a call management section at the start (visit number, call outcome, callback scheduling)
- Use `case management` for systematic callbacks and multi-call tracking
- Avoid `show_formatted` appearance — not needed for phone surveys
