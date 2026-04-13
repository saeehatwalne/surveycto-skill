# XLSForm Columns — Complete Reference

---

## SURVEY SHEET COLUMNS

### `type` *(required)*
**Sheet:** survey  
**What it does:** Specifies the field type. For select fields, must include list name: `select_one listname` or `select_multiple listname`. For repeat groups: `begin repeat` / `end repeat`. For groups: `begin group` / `end group`.  
**Example:** `select_one yesno`, `begin repeat`, `calculate`, `integer`  
**Required:** Yes

---

### `name` *(required)*
**Sheet:** survey  
**What it does:** Unique variable name for the field. Used as column header in exported data. Referenced in expressions as `${name}`.  
**Rules:**
- Must start with a letter or underscore
- Only letters, digits, underscores, hyphens (avoid hyphens — use underscores)
- No spaces, no punctuation
- Case-sensitive
- **Max 32 characters (Stata compatibility)**
- Must be unique across the entire survey sheet (not just within a group)
- `begin group` / `end group` and `begin repeat` / `end repeat` also need names

**House style:** `[module_prefix][q_number]_[short_snake_case]` e.g. `m5_age`, `h47_spend_food`  
**Group names:** `grp_[triggering_field]` e.g. `grp_o8`, `grp_m14`  
**Timing fields:** `time_[module]_end`  
**Required:** Yes

---

### `label` *(required for visible fields)*
**Sheet:** survey  
**What it does:** Question or note text displayed to user. Supports HTML formatting.  
**HTML supported:** `<b>bold</b>`, `<i>italic</i>`, `<br>`, `<font color="red">text</font>`  
**Field references:** `${fieldname}` embeds the value of another field  
**Example:** `What is ${respondent_name}'s age?`  
**Required:** Yes for visible fields; optional for calculate, start, end, deviceid etc.

---

### `label::[language (code)]`
**Sheet:** survey  
**What it does:** Translation of label for an additional language.  
**Format:** `label::Hindi (hi)`, `label::Swahili (sw)`, `label::Odia (or)`  
**Note:** Keep base `label` column as English default. Add language columns as needed per project.  
**Example:** `label::Swahili (sw)` → `Jina lako ni nani?`

---

### `hint`
**Sheet:** survey  
**What it does:** Italicized instruction text displayed below the question label.  
**Rules:** No HTML formatting. Plain text only.  
**When to use:** Enumerator instructions, clarifications, special value codes  
**House style:** Prefix enumerator instructions with `"Instruction: "`. Include special value guide e.g. `"Include -88 (Don't know), -89 (Refused), -90 (Not applicable)"`  
**Required:** No

---

### `hint::[language (code)]`
**Sheet:** survey  
**What it does:** Translated hint text.  
**Example:** `hint::Hindi (hi)`

---

### `required`
**Sheet:** survey  
**What it does:** If `yes`, prevents advancing until a non-blank answer is given.  
**Values:** `yes` (to require) or blank (not required)  
**Note:** Blank is different from `no` — both mean not required, but explicit `yes` triggers enforcement.  
**Required:** No — use judiciously; not every field should be required

---

### `required_message`
**Sheet:** survey  
**What it does:** Custom message shown when required field is left blank.  
**Default message:** "This field is required."  
**Required:** No

---

### `relevant`
**Sheet:** survey  
**What it does:** Expression controlling whether field is shown. Field is visible when expression is `true`; hidden when `false` or blank.  
**Syntax:** XPath expression using `${fieldname}` references  
**Examples:**
```
${consent}=1
${m2_gender}=2 and ${m5_age}>10
selected(${h89_financl_tranctn}, 'head')
${reason_code}=99
${o15_hhld_mem}>0
```
**Required:** No

---

### `constraint`
**Sheet:** survey  
**What it does:** Validation expression for non-blank answers. Must evaluate to `true` for the answer to be accepted. `.` refers to the current field's proposed value.  
**Examples:**
```
. >= 0 and . <= 100
(.>=0 and .<=30) or .=-88 or .=-89 or .=-90
string-length(.) = 10
. > ${daughter_age}
```
**Required:** No

---

### `constraint message`
**Sheet:** survey  
**What it does:** Error message shown when constraint fails.  
**Default message:** "That entry is invalid."  
**Required:** No (but always include when constraint= is used)

---

### `appearance`
**Sheet:** survey  
**What it does:** Controls field display and behavior. See field-types.md for per-type values.  
**Common values:** `minimal`, `quick`, `compact`, `compact-2`, `show_formatted`, `numbers`, `field-list`, `randomized`, `maps`, `placement-map`  
**Required:** No

---

### `default`
**Sheet:** survey  
**What it does:** Static pre-filled value for a visible field. User can edit.  
**Note:** For dynamic defaults, use the `calculation` column instead.  
**Example:** `default: 1` pre-selects option 1 in a select_one  
**Required:** No

---

### `calculation`
**Sheet:** survey  
**What it does:** 
- For `calculate`/`calculate_here` fields: the expression to evaluate
- For visible fields: a dynamically-calculated default (evaluated once on first display)  
**Examples:**
```
concat(${city_code}, '_', ${hh_code})
pulldata('household_list', 'name', 'hhid_key', ${hhid})
once(random())
(decimal-time(${endtime}) - decimal-time(${starttime})) * 1440
```
**Required:** Yes for `calculate` type

---

### `read_only`
**Sheet:** survey  
**What it does:** Displays field value but prevents user from editing it.  
**Values:** `yes` or blank  
**When to use:** Showing preloaded data for confirmation without allowing edits  
**Required:** No

---

### `repeat_count`
**Sheet:** survey  
**What it does:** For `begin repeat` rows — specifies how many times the group repeats.  
**Values:** Fixed number (e.g. `5`) or field reference (e.g. `${hh_size}`)  
**Rules:** Referenced field must be an integer type and ideally `required: yes`  
**Required:** No (if absent, repeat uses + button for open-ended repetition)

---

### `choice_filter`
**Sheet:** survey  
**What it does:** Expression filtering which choices from a list are shown, based on a `filter` column in the choices sheet.  
**Examples:**
```
filter=${city_code}
filter_region=${region} and filter_country=${country}
filter <= ${num_plots}
```
**Required:** No

---

### `accuracy_threshold`
**Sheet:** survey  
**What it does:** For `geopoint` fields — required GPS accuracy in meters before auto-accepting.  
**Values:** Number in meters (e.g. `10`, `15`)  
**Default:** 5 meters  
**SurveyCTO-specific column name:** `accuracy_threshold`  
**Required:** No (but always include for geopoint fields in field surveys)

---

### `body::accuracyThreshold`
**Sheet:** survey  
**What it does:** Alternative column name for GPS accuracy threshold (XLSForm standard name).  
**Note:** SurveyCTO accepts both `accuracy_threshold` and `body::accuracyThreshold`.  
**Required:** No

---

### `note`
**Sheet:** survey  
**What it does:** For `audio audit` fields — specifies which field name triggers end of recording when used with `d=fieldname` appearance syntax.  
**Required:** No

---

### `disabled`
**Sheet:** survey  
**What it does:** If `yes`, removes field from form entirely while preserving it in the form definition.  
**Use:** Temporarily disable a field during testing or field freeze without deleting it.  
**Required:** No

---

### `publishable`
**Sheet:** survey  
**What it does:** SurveyCTO-specific. If `yes`, field is excluded from encryption and can be streamed to server datasets/cloud publishing.  
**Required:** No (only relevant when encryption is enabled)

---

### `minimum_seconds`
**Sheet:** survey  
**What it does:** SurveyCTO-specific. Minimum seconds enumerator must spend on this field before advancing. Works with speed violation fields.  
**Values:** Number (e.g. `5`, `10`)  
**Required:** No

---

### `media:image` / `media:audio` / `media:video`
**Sheet:** survey  
**What it does:** Filename of media file to attach to a field (displayed alongside question).  
**Rules:** Filename must exactly match the uploaded media file name (case-sensitive).  
**Example:** `media:image: plot_diagram.jpg`  
**Required:** No

---

### `response_note`
**Sheet:** survey  
**What it does:** SurveyCTO-specific. Text shown after a field is answered (as feedback/confirmation).  
**Required:** No

---

### `parameters`
**Sheet:** survey  
**What it does:** Additional configuration for certain field types.  
**Examples:**
```
# For range fields:
start=1 end=10 step=1
# For image:
max-pixels=1024
# For audio:
quality=voice-only
```
**Required:** No

---

### `instance_name` (survey sheet)
**Sheet:** survey  
**What it does:** Not used here — see settings sheet.

---

### `bind::saveIncomplete`
**Sheet:** survey  
**What it does:** If `true()`, allows saving incomplete forms (partial submissions).  
**Required:** No

---

### `body::rows`
**Sheet:** survey  
**What it does:** For `text` fields — number of visible lines in text box.  
**Example:** `body::rows: 3`  
**Required:** No

---

---

## CHOICES SHEET COLUMNS

### `list_name` *(required)*
**What it does:** Groups related choices together. Referenced in survey sheet as `select_one listname`.  
**Rules:** No spaces, no punctuation. Unique per choice group.  
**House style:** Module-scoped (`m2`, `h54`, `p10`) or reusable (`yesno`, `m7`)  
**Required:** Yes

---

### `name` / `value` *(required)*
**What it does:** Internal stored value for this choice option. Appears in exported data.  
**Rules:** Numeric values preferred for Stata compatibility. No spaces if used in `select_multiple`.  
**House style:** Integer values (1, 2, 3...). Special codes: 88=Don't know, 89=Refused, 90=N/A, 99=Other.  
**Required:** Yes  
**Note:** SurveyCTO uses `name` column; older XLSForm specs may use `value` — SurveyCTO accepts both.

---

### `label` *(required)*
**What it does:** Text displayed to user for this choice option.  
**Required:** Yes

---

### `label::[language (code)]`
**What it does:** Translated label for this choice.  
**Required:** No

---

### `image` / `image::[language (code)]`
**What it does:** Image filename to display alongside choice label.  
**Required:** No

---

### `audio` / `video`
**What it does:** Audio/video file to play alongside choice.  
**Required:** No

---

### `filter` (and custom filter columns)
**What it does:** Value(s) used by `choice_filter` expression in survey sheet to show/hide this choice.  
**Rules:** Column name must match what is referenced in `choice_filter`. Can have multiple filter columns (e.g. `filter_region`, `filter_country`).  
**Example:** `filter: 3` means this choice appears only when `choice_filter: filter=${region}` matches 3.  
**Required:** No (only needed for cascading selects)

---

---

## SETTINGS SHEET COLUMNS

### `form_title` *(required)*
**What it does:** Human-readable form name shown in Collect app and server.  
**Rules:** Can contain spaces. Changeable after deployment.  
**Example:** `Household Survey Round 2 — Kenya`  
**Required:** Yes (technically optional but always include)

---

### `form_id` *(required)*
**What it does:** Unique machine identifier for the form. **Cannot be changed after deployment.**  
**Rules:** No spaces. Letters, numbers, underscores, hyphens only. Must begin with a letter.  
**Example:** `ke_hh_survey_r2`  
**Required:** Yes

---

### `version`
**What it does:** Version string for tracking form updates.  
**Convention:** `YYYYMMDDNN` (date + sequential number within that day), e.g. `2026041301`  
**House style (from sample):** `2604130758` — timestamp-based  
**Required:** No (strongly recommended)

---

### `default_language`
**What it does:** Sets which language column is displayed by default.  
**Values:** Must match a language name used in `label::` columns, or just `english` for single-language forms.  
**Example:** `english`, `English (en)`, `Swahili (sw)`  
**Required:** No (defaults to first label column)

---

### `instance_name`
**What it does:** Expression evaluated to create a human-readable label for each completed submission.  
**Rules:** Must evaluate to a string. Use `concat()` for multiple fields.  
**Examples:**
```
concat(${city_code}, '_', ${slum_name}, '_', ${hh_code})
concat('HH-', ${hhid}, ' ', ${respondent_name})
concat(${form_id}, '_R', ${round}, '_', string(today()))
```
**When to use:** Panel surveys (include HH ID + round), any multi-submission form  
**Important:** Must be set in spreadsheet (not accessible in online designer)  
**Required:** No (strongly recommended for panel surveys)

---

### `public_key`
**What it does:** Base64-encoded RSA public key for end-to-end encryption.  
**Rules:** Generated via SurveyCTO Design tab → Tools → Create new key.  
**Important:** **Must be set before deployment. Cannot enable encryption after form is deployed.**  
**Required:** No (only for encrypted forms)

---

### `submission_url`
**What it does:** Custom server endpoint for form submissions (non-standard server).  
**Required:** No (leave blank for standard SurveyCTO server)

---

### `style`
**What it does:** Form theme/layout.  
**Values:** `pages` (one group per page), `theme-grid` (grid layout)  
**Required:** No

---

## COLUMN ORDER CONVENTIONS

### Survey sheet — recommended column order:
```
type | name | label | label::[lang] | hint | hint::[lang] | required | required message | relevant | constraint | constraint message | appearance | default | calculation | repeat_count | read only | choice_filter | accuracy_threshold | media:image | media:audio | publishable | minimum_seconds | disabled
```

### Choices sheet — recommended column order:
```
list_name | name | label | label::[lang] | image | filter | [additional filter columns]
```

### Settings sheet — recommended column order:
```
form_title | form_id | version | default_language | instance_name | public_key | submission_url
```

**Formatting rules (for .xlsx output):**
- Row 1: Column headers — bold, frozen (freeze top row)
- No merged cells anywhere
- All values as plain strings
- Sheet tab order: survey → choices → settings
