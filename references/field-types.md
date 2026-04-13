# SurveyCTO Field Types — Complete Reference

---

## TEXT

**Type column:** `text`

**What it collects:** Free-form string input of any length.

**When to use vs alternatives:**
- Use `text` when the answer is truly open-ended or alphanumeric
- Use `integer` or `decimal` for numeric-only answers
- For numbers >9 digits (e.g. phone, ID codes), use `text` with `appearance: numbers`
- For single-character codes, use `text` with a `string-length(.)=N` constraint

**Appearance values:**
| Value | Effect |
|-------|--------|
| (blank) | Standard keyboard |
| `numbers` | Numeric keypad; allows hyphens, leading zeros; use for IDs/codes >9 digits |
| `numbers_decimal` | Decimal numeric keypad |
| `numbers_phone` | Phone-number formatted keypad |
| `multiline` | Multi-line text box (XLSForm standard) |

**Common constraints:**
```
string-length(.) = 10          # exact length (e.g. phone number)
string-length(.) = 3           # 3-digit zero-padded code
string-length(.) >= 2          # minimum length
regex(., '^[A-Za-z0-9_-]+$')   # alphanumeric only
```

**Common defaults:** `default: ${previous_field}`

**Android Collect:** Full support.  
**Web (Enketo):** Full support. `numbers` appearance may show text keyboard on some browsers.  
**SurveyCTO-specific:** `numbers` appearance is the recommended workaround for IDs > 9 digits (use instead of `integer`).

---

## INTEGER

**Type column:** `integer`

**What it collects:** Whole numbers, no decimals. Limited to ≤9 digits.

**When to use vs alternatives:**
- Use for counts, ages, quantities, days, years
- For numbers >9 digits, use `text` with `appearance: numbers`
- For monetary amounts with decimals, use `decimal`

**Appearance values:**
| Value | Effect |
|-------|--------|
| (blank) | Standard numeric input |
| `show_formatted` | Displays locale-formatted number (e.g. 120,000) as user types |

**Common constraints:**
```
. >= 0 and . <= 100                          # range check
(.>=0 and .<=30) or .=-88 or .=-89 or .=-90 # days with special codes
(.>=0 and .<=100) or .=-88 or .=-89 or .=-90 # age with special codes
. > 0                                        # positive only
```

**Special values convention (house style):**
- `-88` = Don't know
- `-89` = Refused to answer  
- `-90` = Not applicable

**Common defaults:** `default: -90`

**Android Collect:** Full support.  
**Web (Enketo):** Full support.  
**SurveyCTO-specific:** Capped at 9 digits natively. Use `show_formatted` for large currency values.

---

## DECIMAL

**Type column:** `decimal`

**What it collects:** Numbers with decimal places.

**When to use vs alternatives:**
- Use for measurements (area in acres/ha, weight, height, GPS accuracy)
- For interest rates, ratios, durations in fractions
- For whole numbers use `integer` (cleaner data)

**Appearance values:**
| Value | Effect |
|-------|--------|
| (blank) | Standard decimal keypad |
| `show_formatted` | Locale-formatted display |

**Common constraints:**
```
. >= 0 and . <= 999.99
. > 0 and . <= 500
(.>=0 and .<=1000000) or .=-88 or .=-89 or .=-90
```

**Android Collect:** Full support.  
**Web (Enketo):** Full support.

---

## SELECT_ONE

**Type column:** `select_one listname`

**What it collects:** Single choice from a predefined list.

**When to use vs alternatives:**
- Use when exactly one answer is valid
- Use `select_multiple` when multiple answers are valid simultaneously
- For yes/no, use a shared `yesno` list (values 1=Yes, 2=No)

**Appearance values:**
| Value | Effect |
|-------|--------|
| (blank) | Radio buttons (default) |
| `quick` | Auto-advances on selection (mobile) |
| `minimal` | Dropdown selector |
| `compact` | Compact table |
| `compact-2` / `compact-3` | Compact with N columns |
| `quickcompact` | Compact + auto-advance |
| `likert` | Horizontal Likert scale |
| `likert-min` | Likert with labels at ends only |
| `likert-mid` | Likert with labels at ends and center |
| `randomized` | Randomizes choice order |
| `randomized(1,1)` | Randomize excluding top 1 and bottom 1 |
| `randomized(${hhid})` | Seed randomization with field value |
| `label` | Show labels only (for table layout) |
| `list-nolabel` | Show inputs without labels |

**Common constraint:** `selected(., 'value')` in downstream relevance fields.

**Android Collect:** Full support including all appearance options.  
**Web (Enketo):** `quick` auto-advance not supported. `likert` supported.  
**SurveyCTO-specific:** `randomized` uses Fisher-Yates shuffle. `choice-label(${field}, ${field})` extracts label text.

---

## SELECT_MULTIPLE

**Type column:** `select_multiple listname`

**What it collects:** One or more choices; stored as space-separated values.

**When to use vs alternatives:**
- Use when multiple answers can apply simultaneously
- For ranked order, consider sequential `select_one` questions instead
- For large lists (>50 items) consider `search()` from preloaded data

**Appearance values:** Same as `select_one` (compact, randomized, minimal, etc.)

**Data export:** Primary column = space-separated values. SurveyCTO also creates dummy (0/1) columns per choice by default.

**Key functions:**
```
selected(${field}, 'value')          # check if value was selected (use in relevant/constraint)
count-selected(${field})             # number of items selected
selected-at(${field}, 0)            # first selected item (0-indexed)
```

**Android Collect:** Full support.  
**Web (Enketo):** Full support.  
**SurveyCTO-specific:** Dummy columns can be disabled in SurveyCTO Desktop export settings.

---

## NOTE

**Type column:** `note`

**What it collects:** Nothing — display-only text field.

**When to use:**
- Enumerator instructions
- Section headers
- Confirmation of previously entered values (e.g. `Please confirm: ${name}`)
- Sensitive question warnings
- Module transition notes

**Appearance values:**
| Value | Effect |
|-------|--------|
| (blank) | Appears in normal form flow |
| `intro` | Appears on opening screen before first field |
| `thankyou` | Appears at end after form finalized |

**HTML supported in label:** `<b>bold</b>`, `<i>italic</i>`, `<font color="red">text</font>`, `<br>` line break.

**No constraints, no defaults, no required.**

---

## CALCULATE

**Type column:** `calculate`

**What it collects:** Computed value — hidden from UI, recalculates whenever dependencies change.

**When to use vs alternatives:**
- Use for all derived/computed values
- Use `calculate_here` only for point-in-time captures (timestamps, elapsed time)
- For editable pre-filled defaults, use `calculation` column on a visible field instead

**Key rules:**
- Always place in `calculation` column (not `default`)
- References `${fieldname}` for other fields
- Recalculates continuously — use `once()` wrapper to freeze a value

**Common patterns:**
```
once(format-date-time(now(), '%Y-%b-%e %H:%M:%S'))   # datetime stamp
once(duration())                                       # seconds elapsed at this point
concat(${field1}, '_', ${field2})                     # composite ID
if(${condition}=1, 'value_a', 'value_b')              # conditional
choice-label(${select_field}, ${select_field})        # get label of a select_one
(decimal-time(${endtime}) - decimal-time(${starttime})) * 1440  # duration in minutes
```

**Android Collect:** Full support.  
**Web (Enketo):** Full support.

---

## CALCULATE_HERE

**Type column:** `calculate_here`

**What it collects:** Computed value — executes only when the user reaches this field's position.

**When to use (limited):**
1. Capture elapsed time at a specific module point: `once(duration())`
2. Capture a timestamp when arriving at a point: `once(format-date-time(now(), '%Y-%b-%e %H:%M:%S'))`

**House style:** Used as `time_[module]_end` fields between modules to track per-module duration.

---

## GEOPOINT

**Type column:** `geopoint`

**What it collects:** Single GPS coordinate (latitude, longitude, altitude, accuracy).

**When to use vs alternatives:**
- Use `geopoint` for a single location (household, plot center, facility)
- Use `geoshape` for a polygon boundary
- Use `geotrace` for a path/route
- For background invisible location capture, use `appearance: background`

**Appearance values:**
| Value | Effect |
|-------|--------|
| (blank) | GPS capture, no map |
| `maps` | Show captured location on map |
| `placement-map` | Show map + allow manual pin adjustment |
| `background` | Invisibly record location (mobile only) |

**Key column:** `accuracy_threshold` (or `body::accuracyThreshold`) — sets required accuracy in meters.
- Default: 5m. Common field survey setting: 10–15m.
- SurveyCTO-specific column: use `accuracy_threshold` in the survey sheet.

**Constraint example:**
```
# GPS accuracy check is handled via accuracy_threshold, not constraint=
# But you can reference accuracy component in a calculate:
# geopoint stores as "lat lng alt accuracy" space-separated string
```

**Default hint:** "GPS coordinates can only be collected when outside." — override with custom hint.

**Android Collect:** Full support including all appearances.  
**Web (Enketo):** No `background` appearance. No accuracy threshold enforcement. No offline maps.  
**SurveyCTO-specific:** `background` appearance not supported on web.

---

## GEOSHAPE

**Type column:** `geoshape`

**What it collects:** GPS polygon (closed boundary — for plot/field boundaries, administrative areas).

**Android only** — iOS and web not supported (web falls back to single geopoint).

**When to use:** Plot boundary mapping, land parcel delineation.

**No appearance options.** Internet required for map display. Offline MBTile support on Android.

---

## GEOTRACE

**Type column:** `geotrace`

**What it collects:** GPS polyline or polygon traced by walking/driving.

**Android only** — iOS and web not supported.

**Modes:** Manual (tap to drop pins) or Automatic (pins at set time intervals).  
**Output:** Save as polyline (open) or polygon (closed).

---

## BARCODE

**Type column:** `barcode`

**What it collects:** Scanned barcode or QR code value.

**Android:** Requires QR & Barcode Reader app installed.  
**iOS:** No additional app needed.  
**Web:** Not supported.

**When to use:** Household/respondent ID cards, product codes, asset tracking.

---

## DATE / DATETIME / TIME

**Type column:** `date`, `datetime`, `time`

**Appearance values:**
| Value | Effect |
|-------|--------|
| (blank) | Full calendar picker |
| `no-calendar` | Smaller spinner UI |
| `month` | Month only |
| `month-year` | Month + year only |

**Common uses:**
- `date`: birthdate, survey date
- `datetime`: start/end timestamps (though `start`/`end` field types are preferred)
- `time`: appointment times, activity times

**Key functions:**
```
format-date-time(${date_field}, '%Y-%m-%d')
decimal-date-time(${datetime_field})   # days since epoch — use for date arithmetic
today()                                # current date
```

---

## IMAGE

**Type column:** `image`

**Appearance values:**
| Value | Effect |
|-------|--------|
| (blank) | Take photo or choose from gallery |
| `new` | Force new photo capture |
| `annotate` | Allow markup on image (mobile only) |
| `draw` | Free-form drawing (mobile only) |
| `signature` | Signature capture (mobile only) |

**Important:** Always adjust "Image size" in Collect's General Settings to avoid large files slowing uploads.

**Web:** No annotate, draw, or signature support.

---

## AUDIO

**Type column:** `audio`

**Appearance values:**
| Value | Effect |
|-------|--------|
| (blank) | Record or select existing file |
| `new` | Force new recording |

**Note:** Files may export as MP4 or 3GPP depending on device. Use VLC for playback of 3GPP.

---

## START / END

**Type columns:** `start`, `end`

**What they collect:** Automatic hidden timestamps — start time and end time of the interview.

**No label, no name requirement beyond a unique name.** Never appear in UI.  
**Always include both in every form.**

**House style:**
```
type: start   name: starttime
type: end     name: endtime
```

---

## DEVICEID / PHONENUMBER / USERNAME / CASEID

All are **automatic hidden metadata fields**.

| Type | What it captures |
|------|-----------------|
| `deviceid` | IMEI (Android <10) or ANDROID_ID (Android 10+); "(web)" on browser |
| `phonenumber` | Device SIM phone number (if accessible) |
| `username` | Collect app username or web login |
| `caseid` | Case ID from SurveyCTO case management workflow |

**username note:** Captured once at form open. For dynamic current user, use `calculate` with `username()` function instead.

**House style:** Include `deviceid`, `phonenumber`, `username` in every form header block.

---

## ENUMERATOR

**Type column:** `enumerator`

**What it collects:** Enumerator identity from an attached enumerator dataset.

**Identification modes:**
- `list` (default) — select from dropdown
- `entry` — type enumerator ID
- `scan` — scan barcode (mobile only)
- `confirmation` — confirm remembered selection

**Appearance values:**
| Value | Effect |
|-------|--------|
| `default-to-entry` | Start in entry mode |
| `default-to-scan` | Start in scan mode |
| `add-new-code(xyz)` | Restrict "Add new" with code |
| `other-user-code(xyz)` | Restrict "Show other enumerators" |

**Data stored:** `"Name (ID)"` — use `enumerator-name()` and `enumerator-id()` calculate fields to separate.

**Requires:** SurveyCTO Collect v2.72+. Enable "enforce minimum app version" on server.

---

## AUDIO AUDIT

**Type column:** `audio audit`

**What it collects:** Invisible audio recording of the interview (mobile only).

**Appearance parameters (semicolon-separated):**
| Parameter | Meaning |
|-----------|---------|
| `p=#` | Probability sampling: record `#`% of submissions |
| `s=fieldname` | Start recording when reaching this field |
| `s=#` | Start recording after `#` seconds |
| `s=#-#` | Start at random point within range |
| `d=fieldname` | Stop recording when leaving this field |
| `d=#` | Stop after `#` seconds (default: 300s = 5min) |

**House style examples:**
```
p=100; s=consent; d=amt_credited    # record entire interview from consent to end
p=100; s=0; d=900                   # record first 15 minutes, all submissions
p=50; s=300-600; d=120              # sample 50%, random start 5-10min, 2min duration
```

**Rules:**
- Cannot use repeated fields as start/end points
- Multiple time-based audits are mutually exclusive (only one triggers per submission)
- Multiple question-based audits are independent
- **Mobile only** — not supported on web

---

## TEXT AUDIT

**Type column:** `text audit`

**What it collects:** Metadata about form completion — time per field, events log.

**Appearance values:**
| Value | Effect |
|-------|--------|
| (blank) | Default: field name + total duration + first appeared time |
| `p=#` | Sample `#`% of submissions |
| `eventlog` | Detailed event log with millisecond timestamps |
| `choices` | Record choice values/labels shown to user |
| Combined: `p=100; eventlog; choices` | All options |

**Export:** Per-submission CSV file with columns: field name, total duration (sec), first appeared (sec).

---

## SPEED VIOLATIONS

Three types for monitoring enumerator pace:

| Type | What it captures |
|------|-----------------|
| `speed violations count` | Count of fields advanced too quickly |
| `speed violations list` | Comma-separated field names with violations |
| `speed violations audit` | Audio triggered after N violations: `appearance: v=5; d=120` |

**Works with:** `minimum_seconds` column on individual fields to set minimum time before advancing.

**Mobile only.**

---

## COMMENTS

**Type column:** `comments`

**What it collects:** Free-form comments associated with any field, entered via three-dot menu.

**Export:** Separate per-submission CSV file with field name + comment columns.

**When to use:** Quality monitoring, allowing enumerators to flag issues without disrupting flow.
