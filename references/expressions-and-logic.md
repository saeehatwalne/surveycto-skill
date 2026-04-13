# Expressions and Logic — Complete Reference

---

## OPERATORS

### Arithmetic
| Operator | Meaning | Example | Result |
|----------|---------|---------|--------|
| `+` | Addition | `${a} + ${b}` | sum |
| `-` | Subtraction | `${total} - ${tax}` | difference |
| `*` | Multiplication | `${qty} * ${price}` | product |
| `div` | Division | `${total} div ${count}` | quotient |
| `mod` | Modulus (remainder) | `9 mod 2` | 1 |

### Comparison
| Operator | Meaning | Example |
|----------|---------|---------|
| `=` | Equal | `${gender} = 2` |
| `!=` | Not equal | `${status} != 99` |
| `<` | Less than | `${age} < 18` |
| `<=` | Less or equal | `${age} <= 5` |
| `>` | Greater than | `${income} > 0` |
| `>=` | Greater or equal | `${m5_age} >= 18` |

### Logical
| Operator | Meaning | Example |
|----------|---------|---------|
| `and` | Both must be true | `${gender}=2 and ${age}>10` |
| `or` | Either must be true | `${status}=1 or ${status}=2` |
| `not()` | Negation | `not(${consent}=1)` |

### String concatenation
Use `concat()` function — no `+` for strings.

---

## CORE FUNCTIONS

### Math Functions
| Function | Syntax | Returns | Example |
|----------|--------|---------|---------|
| `number()` | `number(field)` | Numeric | `number(${text_field})` |
| `int()` | `int(value)` | Integer (truncates) | `int(${decimal_field})` |
| `round()` | `round(field, digits)` | Rounded | `round(${area}, 2)` |
| `floor()` | `floor(value)` | Round down | `floor(${score})` |
| `ceiling()` | `ceiling(value)` | Round up | `ceiling(${qty})` |
| `abs()` | `abs(value)` | Absolute value | `abs(${temp})` |
| `pow()` | `pow(base, exp)` | Power | `pow(${side}, 2)` |
| `sqrt()` | `sqrt(value)` | Square root | `sqrt(${area})` |
| `log10()` | `log10(value)` | Log base 10 | |
| `min()` | `min(a, b, c, ...)` | Minimum of non-repeated fields | `min(${a}, ${b})` |
| `max()` | `max(a, b, c, ...)` | Maximum of non-repeated fields | `max(${a}, ${b})` |
| `pi()` | `pi()` | π constant | |

### String Functions
| Function | Syntax | Returns | Example |
|----------|--------|---------|---------|
| `concat()` | `concat(a, b, c, ...)` | Joined string | `concat(${city}, '_', ${hhid})` |
| `string()` | `string(value)` | String | `string(today())` |
| `string-length()` | `string-length(field)` | Length | `string-length(${phone}) = 10` |
| `substr()` | `substr(field, start, end)` | Substring (0-indexed) | `substr(${code}, 0, 3)` |
| `contains()` | `contains(field, 'text')` | True/False | `contains(${name}, 'Ali')` |
| `starts-with()` | `starts-with(field, 'pre')` | True/False | |
| `ends-with()` | `ends-with(field, 'suf')` | True/False | |
| `lower()` | `lower(field)` | Lowercase | |
| `upper()` | `upper(field)` | Uppercase | |
| `normalize-space()` | `normalize-space(field)` | Trim/collapse whitespace | |
| `translate()` | `translate(field, 'ABC', 'abc')` | Character substitution | |
| `regex()` | `regex(field, 'pattern')` | True/False | `regex(${phone}, '^[0-9]{10}$')` |
| `linebreak()` | `linebreak()` | Line break in labels | `concat(${a}, linebreak(), ${b})` |

### Date and Time Functions
| Function | Syntax | Returns | Example |
|----------|--------|---------|---------|
| `today()` | `today()` | Current date (YYYY-MM-DD) | |
| `now()` | `now()` | Current datetime | |
| `date()` | `date('2024-01-15')` | Date object | |
| `date-time()` | `date-time(string)` | Datetime object | |
| `decimal-date-time()` | `decimal-date-time(field)` | Days since Unix epoch | Used for date arithmetic |
| `decimal-time()` | `decimal-time(field)` | Fractional day (0.0–1.0) | Used for time arithmetic |
| `format-date-time()` | `format-date-time(field, format)` | Formatted string | `format-date-time(now(), '%Y-%b-%e %H:%M:%S')` |
| `duration()` | `duration()` | Seconds since form opened | Use inside `once()` |

**Format specifiers for `format-date-time()`:**
```
%Y = 4-digit year        %y = 2-digit year
%m = 2-digit month       %n = 1-2 digit month
%b = 3-letter month      %d = 2-digit day
%e = 1-2 digit day       %a = 3-letter weekday
%H = 2-digit hour (24h)  %h = 1-2 digit hour
%M = 2-digit minute      %S = 2-digit second
%3 = 3-digit millisecond
```
**Example:** `format-date-time(today(), '%Y-%b-%e')` → `2026-Apr-13`

### Select Field Functions
| Function | Syntax | Returns | Example |
|----------|--------|---------|---------|
| `selected()` | `selected(${field}, 'value')` | True/False | `selected(${crops}, '3')` |
| `selected-at()` | `selected-at(${field}, n)` | nth value (0-indexed) | `selected-at(${crops}, 0)` |
| `count-selected()` | `count-selected(${field})` | Count of selections | `count-selected(${shocks}) > 0` |
| `choice-label()` | `choice-label(${field}, ${field})` | Label text | `choice-label(${o3_city}, ${o3_city})` |

**Note:** `selected()` uses choice **values** (from choices sheet `name` column), not labels. String values must be in single quotes: `selected(${field}, 'yes')`. Numeric values: `selected(${field}, '1')`.

### Repeat / Node-set Functions
| Function | Syntax | Returns | Example |
|----------|--------|---------|---------|
| `count()` | `count(${repeat_group})` | Number of instances | `count(${hh_members})` |
| `count-if()` | `count-if(${rg}, expr)` | Count matching condition | `count-if(${hh_rg}, ${age}<18)` |
| `sum()` | `sum(${repeat_field})` | Sum across instances | `sum(${loan_amount})` |
| `sum-if()` | `sum-if(${field}, expr)` | Conditional sum | `sum-if(${loan_amt}, ${loan_amt}>0)` |
| `min()` | `min(${repeat_field})` | Min across instances | `min(${plot_area})` |
| `max()` | `max(${repeat_field})` | Max across instances | `max(${age})` |
| `join()` | `join(' ', ${field})` | Delimited list | `join(', ', ${member_name})` |
| `join-if()` | `join-if(' ', ${field}, expr)` | Conditional join | `join-if(' ', ${mem_idx}, ${still_there}=1)` |
| `index()` | `index()` | Current repeat instance (1-indexed) | Used inside repeat groups |
| `position()` | `position(..)` | Position in parent repeat | `position(..)` inside nested repeat |
| `indexed-repeat()` | `indexed-repeat(${field}, ${group}, n)` | Value at repeat index n | `indexed-repeat(${name}, ${hh_rg}, 3)` |

### Conditional and Utility Functions
| Function | Syntax | Returns | Example |
|----------|--------|---------|---------|
| `if()` | `if(condition, true_val, false_val)` | One of two values | `if(${age}>=18, 'adult', 'minor')` |
| `coalesce()` | `coalesce(a, b, c, ...)` | First non-empty value | `coalesce(${field1}, ${field2}, '0')` |
| `once()` | `once(expression)` | Value calculated once, frozen | `once(random())` |
| `empty()` | `empty(${field})` | True if blank | `not(empty(${hhid}))` |
| `relevant()` | `relevant(${field})` | True if field is currently shown | |
| `pulldata()` | `pulldata('file', 'col', 'keycol', val)` | Value from CSV/dataset | `pulldata('hhlist', 'name', 'hhid_key', ${hhid})` |
| `random()` | `random()` | Random 0–1 (exclusive) | **Always wrap with `once()`** |
| `uuid()` | `uuid()` | Unique random UUID | |
| `username()` | `username()` | Current user's username | For dynamic username tracking |
| `version()` | `version()` | Current form version | |
| `hash()` | `hash(field, ...)` | Hash of value(s) | |
| `device-info()` | `device-info()` | Device details string | |

### Geographic Functions
| Function | Syntax | Returns | Example |
|----------|--------|---------|---------|
| `distance-between()` | `distance-between(pt1, pt2)` | Distance in meters | |
| `area()` | `area(geoshape_or_geotrace)` | Area in sq meters | |
| `geo-scatter()` | `geo-scatter(geopoint, range)` | Point with random offset | For data privacy |
| `short-geopoint()` | `short-geopoint(${gps})` | Lat/long only (no alt/accuracy) | |

---

## RELEVANT= PATTERNS

### 1. Show if previous answer equals a value
```
${consent} = 1
${o8_status} = 1
${gender} = 2
```

### 2. Show if one of several values was selected
```
${marital_status} = 2 or ${marital_status} = 3 or ${marital_status} = 4
${reason_left} = 3 or ${reason_left} = 4
```

### 3. Show if select_multiple includes a specific value
```
selected(${shocks_exp}, '3')
selected(${crops_grown}, '5')
not(selected(${services_used}, 'none'))
```

### 4. Show if numeric answer is in a range
```
${age} >= 18 and ${age} <= 49
${m5_age} < 30
${num_plots} > 0
${income} >= 1000
```

### 5. Show based on position() inside a repeat
```
position(..) = 1                     # first repeat instance only
position(..) > 1                     # all instances except first
${position_field} = 1 and ${flag} = 0
```

### 6. Compound conditions with and/or
```
${gender} = 2 and ${age} > 10 and ${age} < 70
${consent} = 1 and ${num_members} > 3
${crop_harvested} = 1 or ${crop_partial} = 1
${hh_present} = 1 and not(${skip_flag} = 1)
```

### 7. Show based on preloaded value
```
${preloaded_status} = 1
number(${preloaded_count}) > 0
${pulled_value} != ''
```

### 8. Show if a calculated field has a specific value
```
${total_members_new} > 0
${total_members_new} > 4
${bc_selected} = 1
```

### 9. Show for "other specify" follow-up
```
${reason_code} = 99
${h2_first_busins} = 21
selected(${multi_field}, '99')
```

### 10. Consent gate (wrap entire module in group)
```
# begin group  name=grp_main  relevant=${o9_consent}=1
# ... all questions ...
# end group
```

---

## CONSTRAINT= PATTERNS

### 1. Numeric range check
```
. >= 0 and . <= 120
. > 0 and . <= 30
. >= 1900 and . <= 2026
```

### 2. Range check with special values (house style)
```
(.>=0 and .<=100) or .=-88 or .=-89 or .=-90
(.>=0 and .<=1000000) or .=-88 or .=-89 or .=-90
(.>=0 and .<=30) or .=-88 or .=-89 or .=-90
```

### 3. Consistency check across fields
```
. >= ${daughter_age}
. > ${baseline_income}
. <= ${total_land_area}
```

### 4. String length check
```
string-length(.) = 10      # exact length (phone number)
string-length(.) = 3       # 3-digit code
string-length(.) >= 2 and string-length(.) <= 50
```

### 5. Date range check
```
. >= date('2020-01-01')
. <= today()
. >= ${start_date} and . <= today()
```

### 6. Positive-only check
```
. > 0
. >= 0
```

### 7. Integer-only for decimal field
```
. = int(.)    # ensures no decimal component
```

### 8. Regex pattern
```
regex(., '^[0-9]{10}$')      # 10-digit number
regex(., '^[A-Z]{2}[0-9]+$') # 2 letters then digits
```

### 9. Not equal to specific value
```
. != -1
. != 0
```

### 10. Count constraint for select_multiple
```
count-selected(.) >= 1 and count-selected(.) <= 3
count-selected(.) > 0
```

---

## CALCULATE= PATTERNS

### 1. Interview duration in minutes
```
(decimal-time(${endtime}) - decimal-time(${starttime})) * 1440
```

### 2. Age from birthdate
```
int((decimal-date-time(today()) - decimal-date-time(${birthdate})) div 365.25)
```

### 3. Composite household/submission ID
```
concat(${city_code}, '_', ${slum_name}, '_', ${o5_family_code})
concat(${district}, ${ea_code}, ${hh_serial})
```

### 4. Datetime stamp (frozen at point of entry)
```
once(format-date-time(now(), '%Y-%b-%e %H:%M:%S'))
```

### 5. Conditional assignment
```
if(${gender} = 2 and ${age} >= 15 and ${age} <= 49, 1, 0)
if(${income} > 0, ${income}, 0)
if(${preloaded_val} = '', 'new', 'returning')
```

### 6. Count selected items in select_multiple
```
count-selected(${crops_selected})
count-selected(${shocks_faced})
```

### 7. Running total / sum across repeat
```
sum(${loan_amount})
sum(${plot_area_acres})
sum-if(${female_eligible}, ${female_eligible} = 1)
```

### 8. Pulling name out of repeat at specific index
```
indexed-repeat(${member_name}, ${hh_roster}, 1)
indexed-repeat(${member_name}, ${hh_roster}, index())
```

### 9. Getting choice label for a select_one
```
choice-label(${o3_city_name}, ${o3_city_name})
choice-label(${crop_code}, ${crop_code})
```

### 10. Module-level elapsed time
```
once(duration())    # use in calculate_here field at end of module
```

### 11. Random assignment (reproducible)
```
once(random())                          # random draw, frozen
if(${randnum} <= 0.5, 'treatment', 'control')   # binary treatment
```

### 12. Pulldata from preloaded dataset
```
pulldata('household_list', 'respondent_name', 'hhid_key', ${hhid})
pulldata('plot_data', 'area_acres', 'plotid_key', ${plot_id})
number(pulldata('rates', 'exchange_rate', 'currency_key', ${currency}))
```

---

## PERFORMANCE NOTES

1. **Avoid `count()` and `sum()` on large repeats in `relevant=` or `constraint=`** — these recalculate on every field navigation. Place them in `calculate` fields instead and reference the calculated result.

2. **Use `once()` to prevent recalculation** — any expression that should be locked after first evaluation (random numbers, timestamps, IDs) must be wrapped in `once()`.

3. **Limit repeat group size** — a repeat × N instances × K fields = N×K field evaluations in memory. For large member rosters, consider extracting only needed values via `indexed-repeat()` rather than adding many fields inside the repeat.

4. **Move large choice lists to preloaded CSV** — lists >500 choices should be served via `search()` from attached CSV rather than embedded in the choices sheet.

5. **`calculate_here` vs `calculate`** — use `calculate_here` only for timestamp/duration snapshots. Using it for logic creates hard-to-debug one-time calculations.

6. **String functions in constraints are slow** — `regex()` and `string-length()` are fine for individual fields but avoid them inside `relevant=` of groups with many dependent fields.

7. **Nested repeats compound memory** — a 3-level deep nested repeat (household × plot × crop) with 10 households × 5 plots × 5 crops = 250 instances × fields per level. Keep nested repeat fields minimal.

---

## SYNTAX RULES AND COMMON MISTAKES

### Quote marks
- String literals in expressions: **single quotes** `'Male'`, `'yes'`, `'treatment'`
- Use double quotes only when value contains a single quote: `"it's valid"`
- **Never use curly/smart quotes** — these break expressions silently

### Field references
- Always use `${fieldname}` syntax — never bare variable names
- Inside repeat groups, `${fieldname}` refers to the current instance's value
- To reference a field outside the current repeat: use `indexed-repeat()` or define a calculate above the repeat

### The dot (`.`) in constraints
- `.` = the proposed value of the **current field** being validated
- Only valid in `constraint=` column, not in `relevant=`
- In `relevant=`, always use `${fieldname}`

### Boolean comparisons
- `true` and `false` are not values — use `1` and `0` or `'yes'` and `'no'`
- `empty(${field})` checks for blank, not `${field} = ''`

### Numeric vs string choice values
- Choice values stored as numbers (1, 2, 3) in the choices sheet: use `${field} = 1`
- Choice values stored as strings ('yes', 'no'): use `${field} = 'yes'`
- In `selected()`: always use string: `selected(${field}, '1')` even if the value is numeric
