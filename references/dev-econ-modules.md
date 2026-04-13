# Development Economics Survey Modules
# Copy-paste-ready XLSForm row blocks

# FORMAT KEY:
# Tables show: type | name | label | relevant | constraint | calculation | appearance | repeat_count | required | other
# Only non-empty columns shown per row.
# Adapt names, labels, and logic to your study. Notes mark what to change.

---

## MODULE 1 — FORM HEADER BLOCK

**Purpose:** Captures automatic metadata for every submission. Place at the very top of the survey sheet, before any visible questions.

**SURVEY SHEET:**

| type | name | label | calculation |
|------|------|-------|-------------|
| start | starttime | | |
| end | endtime | | |
| deviceid | deviceid | | |
| phonenumber | devicephonenum | | |
| username | username | | |
| calculate | device_info | | `device-info()` |
| calculate | duration | | `duration()` |
| caseid | caseid | | |
| calculate | cal_datetime | | `once(format-date-time(now(), '%Y-%b-%e %H:%M:%S'))` |
| calculate_here | time_start | | `once(duration())` |

**CHOICES SHEET:** None required for this module.

**SETTINGS SHEET (add these):**

| form_title | form_id | version | default_language | instance_name |
|------------|---------|---------|-----------------|---------------|
| My Survey Round 1 | my_survey_r1 | 2026041301 | english | `concat(${enum_code}, '_', ${hh_id}, '_R1')` |

**Adapt:** Change `form_title`, `form_id`, `version`, and `instance_name` expression per project.

---

## MODULE 2 — HOUSEHOLD IDENTIFICATION BLOCK

**Purpose:** Geo-administrative location, household ID, GPS coordinates, enumerator confirmation.

**SURVEY SHEET:**

| type | name | label | hint | required | constraint | constraint message | appearance | calculation | relevant |
|------|------|-------|------|----------|------------|-------------------|------------|-------------|----------|
| note | info_ident | **SECTION O: IDENTIFICATION** | | | | | | | |
| select_one o_enum | o1_enum_code | O1. Select enumerator name/code | Instruction: Select your own name | yes | | | | | |
| calculate | enum_name | | | | | | | `choice-label(${o1_enum_code}, ${o1_enum_code})` | |
| note | o1_confirm_enum | Confirm enumerator: **${enum_name}** | If wrong, go back and re-select | | | | | | |
| select_one o_region | o2_region | O2. Select region/state | | yes | | | | | |
| select_one o_district | o3_district | O3. Select district | | yes | | | `filter=${o2_region}` | | |
| select_one o_ea | o4_ea | O4. Select enumeration area | | yes | | | `filter=${o3_district}` | | |
| text | o5_hh_serial | O5. Enter household serial number | Enter the 3-digit code from your listing sheet. E.g. 006 for HH 6. | yes | `string-length(.) = 3` | Enter exactly 3 digits | numbers | | |
| calculate | hh_id | | | | | | | `concat(${o3_district}, '_', ${o4_ea}, '_', ${o5_hh_serial})` | |
| note | o5_confirm_id | Confirm household ID: **${hh_id}** | If wrong, go back | | | | | | |
| date | o6_survey_date | O6. Survey date | | yes | `. <= today()` | Date cannot be in the future | | | |
| note | o7_gps_note | O7. Record GPS — stand outside the household entrance | | | | | | | |
| geopoint | o7_gps | GPS location | | yes | | | maps | | |
| integer | o7_accuracy | GPS accuracy (metres) — note from GPS field | Instruction: Record accuracy shown in metres | | `. <= 15` | Accuracy must be 15m or better | | | |

**CHOICES SHEET (illustrative — replace with your actual lists):**

| list_name | name | label | filter |
|-----------|------|-------|--------|
| yesno | 1 | Yes | |
| yesno | 2 | No | |
| o_region | 1 | Region A | |
| o_region | 2 | Region B | |
| o_district | 101 | District 1 | 1 |
| o_district | 102 | District 2 | 1 |
| o_district | 201 | District 3 | 2 |
| o_ea | 1001 | EA 001 | 101 |
| o_ea | 1002 | EA 002 | 101 |

**Adapt:** Replace `o_region`, `o_district`, `o_ea` lists with your geographic hierarchy. Adjust `o5_hh_serial` string length constraint for your ID format. GPS accuracy threshold: 10–15m typical for field surveys.

---

## MODULE 3 — INFORMED CONSENT SCREEN

**Purpose:** Read consent text, record audio for the consent section, capture consent decision, gate remaining survey on consent.

**SURVEY SHEET:**

| type | name | label | hint | required | relevant | appearance |
|------|------|-------|------|----------|----------|------------|
| audio audit | audio_consent | | `p=100; s=consent_note; d=consent_end_marker` | | | |
| note | consent_note | **CONSENT SCRIPT**\n\nGreetings. My name is ${enum_name}. I am working with [ORGANISATION NAME] on a research project. We are conducting a study on [STUDY TOPIC]. We would like to interview you about [TOPICS COVERED].\n\nThis survey will take approximately [DURATION] minutes.\n\nAll answers will be kept strictly confidential. Your participation is completely voluntary. You may stop at any time.\n\nDo you agree to participate? | If there are questions, answer them before proceeding | | | |
| select_one yesno | consent | C1. Does the respondent consent to participate? | | yes | | |
| note | consent_refusal_note | Thank you for your time. The respondent has declined to participate. Please record the outcome and close the form. | | | `${consent} = 2` | |
| note | consent_end_marker | [Consent section end — audio audit stops here] | Instruction: This note marks the end of the consent section for audio audit purposes | | `${consent} = 1` | |
| begin group | grp_main_survey | Main survey | | | `${consent} = 1` | |

**Note:** Close `grp_main_survey` with `end group | grp_main_survey` at the very end of the form (before close-out block). Audio audit `d=consent_end_marker` stops recording when enumerator leaves that note field.

**CHOICES SHEET:**

| list_name | name | label |
|-----------|------|-------|
| yesno | 1 | Yes |
| yesno | 2 | No |

**Adapt:** Replace consent text with your IRB-approved script. Adjust audio audit start/end fields for your form's field names.

---

## MODULE 4 — HOUSEHOLD ROSTER

**Purpose:** Enumerate all current household members with demographics. Method 2 (repeat_count driven by hh_size).

**SURVEY SHEET:**

| type | name | label | hint | required | constraint | constraint message | relevant | calculation | repeat_count | appearance |
|------|------|-------|------|----------|------------|-------------------|----------|-------------|--------------|------------|
| note | info_roster | **SECTION M: HOUSEHOLD ROSTER** | Instruction: List all people who usually sleep and eat in this household | | | | | | | |
| integer | m0_hh_size | M0. How many people currently live in this household? | Include all members who usually eat and sleep here, including infants | yes | `. > 0 and . <= 30` | Enter between 1 and 30 | | | | |
| begin repeat | hh_rg | Household member | | | | | | | `${m0_hh_size}` | |
| calculate | m_idx | | | | | | | `index()` | | |
| text | m1_name | M1. What is this person's full name? | | yes | | | | | | |
| select_one m_gender | m2_gender | M2. Gender | | yes | | | | | | |
| integer | m3_age | M3. Age in completed years | Enter -88 if don't know | yes | `(.>=0 and .<=120) or .=-88 or .=-89 or .=-90` | Enter 0-120 or -88/-89/-90 | | | | show_formatted |
| select_one m_rel | m4_relation | M4. Relationship to household head | | yes | | | | | | |
| text | m4_relation_oth | M4a. Other relationship (specify) | | yes | | | `${m4_relation} = 99` | | | |
| select_one m_marital | m5_marital | M5. Marital status | | yes | | | `${m3_age} >= 10` | | | |
| select_one m_educ | m6_educ_level | M6. Highest education level completed | | yes | | | | | | |
| select_one yesno | m7_cur_school | M7. Currently enrolled in school/college? | | yes | | | `${m3_age} < 30` | | | |
| select_one m_employ | m8_employ | M8. Main employment status (last 7 days) | | yes | | | `${m3_age} >= 10` | | | |
| end repeat | hh_rg | | | | | | | | | |
| calculate_here | time_roster_end | | | | | | | `once(duration())` | | |
| calculate | name1 | | | | | | | `indexed-repeat(${m1_name}, ${hh_rg}, 1)` | | |
| calculate | name2 | | | | | | | `indexed-repeat(${m1_name}, ${hh_rg}, 2)` | | |
| calculate | name3 | | | | | | | `indexed-repeat(${m1_name}, ${hh_rg}, 3)` | | |
| calculate | name4 | | | | | | | `indexed-repeat(${m1_name}, ${hh_rg}, 4)` | | |
| calculate | name5 | | | | | | | `indexed-repeat(${m1_name}, ${hh_rg}, 5)` | | |

*(Continue name1–name15 following the same pattern for up to 15 members)*

**CHOICES SHEET:**

| list_name | name | label |
|-----------|------|-------|
| m_gender | 1 | Male |
| m_gender | 2 | Female |
| m_gender | 3 | Other / prefer not to say |
| m_rel | 1 | Head |
| m_rel | 2 | Spouse / partner |
| m_rel | 3 | Child |
| m_rel | 4 | Parent |
| m_rel | 5 | Sibling |
| m_rel | 6 | Grandchild |
| m_rel | 7 | Other relative |
| m_rel | 99 | Other (non-relative) |
| m_marital | 1 | Never married |
| m_marital | 2 | Married / union |
| m_marital | 3 | Divorced / separated |
| m_marital | 4 | Widowed |
| m_educ | 0 | No formal education |
| m_educ | 1 | Some primary |
| m_educ | 2 | Completed primary |
| m_educ | 3 | Some secondary |
| m_educ | 4 | Completed secondary |
| m_educ | 5 | Post-secondary / vocational |
| m_educ | 6 | University degree or higher |
| m_educ | 88 | Don't know |
| m_employ | 1 | Wage/salaried employment |
| m_employ | 2 | Self-employed |
| m_employ | 3 | Unpaid family work |
| m_employ | 4 | Student |
| m_employ | 5 | Homemaker |
| m_employ | 6 | Unemployed, looking |
| m_employ | 7 | Unemployed, not looking |
| m_employ | 8 | Too young / child |
| m_employ | 9 | Too old / retired |
| m_employ | 88 | Don't know |

**Adapt:** Extend name1–nameN extracts to match your expected maximum household size. Add `m3_age`-based relevance to marital/employment questions as appropriate for your survey population.

---

## MODULE 5 — DWELLING AND ASSETS MODULE

**Purpose:** Housing construction quality and durable goods inventory.

**SURVEY SHEET:**

| type | name | label | required | relevant | constraint | appearance |
|------|------|-------|----------|----------|------------|------------|
| note | info_housing | **SECTION H: DWELLING AND ASSETS** | | | | |
| select_one h_roof | h1_roof_matl | H1. Main material of the roof | yes | | | |
| text | h1_roof_matl_oth | H1a. Other roof material (specify) | yes | `${h1_roof_matl} = 99` | | |
| select_one h_wall | h2_wall_matl | H2. Main material of the walls | yes | | | |
| text | h2_wall_matl_oth | H2a. Other wall material (specify) | yes | `${h2_wall_matl} = 99` | | |
| select_one h_floor | h3_floor_matl | H3. Main material of the floor | yes | | | |
| text | h3_floor_matl_oth | H3a. Other floor material (specify) | yes | `${h3_floor_matl} = 99` | | |
| select_one h_water | h4_water_src | H4. Main source of drinking water | yes | | | |
| text | h4_water_src_oth | H4a. Other water source (specify) | yes | `${h4_water_src} = 99` | | |
| select_one h_fuel | h5_cook_fuel | H5. Main cooking fuel | yes | | | |
| text | h5_cook_fuel_oth | H5a. Other cooking fuel (specify) | yes | `${h5_cook_fuel} = 99` | | |
| select_one h_toilet | h6_toilet | H6. Type of toilet/latrine facility | yes | | | |
| text | h6_toilet_oth | H6a. Other toilet type (specify) | yes | `${h6_toilet} = 99` | | |
| integer | h7_num_rooms | H7. Number of rooms used for sleeping | yes | `. > 0 and . <= 20` | Enter 1–20 | show_formatted |
| note | info_assets | Instruction: Ask respondent about each asset below | | | | |
| select_multiple h_assets | h8_assets | H8. Which of the following does the household own? | yes | | | |

**CHOICES SHEET:**

| list_name | name | label |
|-----------|------|-------|
| h_roof | 1 | Thatch / grass |
| h_roof | 2 | Metal / iron sheets |
| h_roof | 3 | Tiles |
| h_roof | 4 | Concrete / slab |
| h_roof | 5 | Asbestos |
| h_roof | 99 | Other |
| h_wall | 1 | Mud / earth |
| h_wall | 2 | Burnt brick |
| h_wall | 3 | Concrete / stone |
| h_wall | 4 | Wood / timber |
| h_wall | 5 | Iron / metal sheets |
| h_wall | 99 | Other |
| h_floor | 1 | Earth / mud |
| h_floor | 2 | Cement / concrete |
| h_floor | 3 | Tiles |
| h_floor | 4 | Wood |
| h_floor | 99 | Other |
| h_water | 1 | Piped into dwelling |
| h_water | 2 | Piped to yard / plot |
| h_water | 3 | Public standpipe |
| h_water | 4 | Borehole / tubewell |
| h_water | 5 | Protected well |
| h_water | 6 | Unprotected well |
| h_water | 7 | Surface water (river/lake) |
| h_water | 8 | Rainwater harvesting |
| h_water | 9 | Tanker / vendor |
| h_water | 99 | Other |
| h_fuel | 1 | Electricity |
| h_fuel | 2 | LPG / gas |
| h_fuel | 3 | Kerosene |
| h_fuel | 4 | Charcoal |
| h_fuel | 5 | Firewood |
| h_fuel | 6 | Crop residue / dung |
| h_fuel | 99 | Other |
| h_toilet | 1 | Flush toilet (private) |
| h_toilet | 2 | Flush toilet (shared) |
| h_toilet | 3 | Pit latrine (improved, private) |
| h_toilet | 4 | Pit latrine (shared) |
| h_toilet | 5 | Open defecation |
| h_toilet | 99 | Other |
| h_assets | 1 | Radio |
| h_assets | 2 | Television |
| h_assets | 3 | Mobile phone (basic) |
| h_assets | 4 | Smartphone |
| h_assets | 5 | Motorcycle |
| h_assets | 6 | Bicycle |
| h_assets | 7 | Car / vehicle |
| h_assets | 8 | Refrigerator |
| h_assets | 9 | Generator |
| h_assets | 10 | Solar panel |
| h_assets | 11 | Computer / laptop |
| h_assets | 12 | Iron / metal roof |

---

## MODULE 6 — FOOD CONSUMPTION MODULE (7-day recall)

**Purpose:** Household food consumption over the last 7 days — standard HDDS/HFIAS-style.

**SURVEY SHEET:**

| type | name | label | hint | required | relevant | constraint | constraint message | appearance |
|------|------|-------|------|----------|----------|------------|-------------------|------------|
| note | info_food | **SECTION FC: FOOD CONSUMPTION (Last 7 days)** | Instruction: Ask about foods consumed by ANY member of the household | | | | | |
| note | food_recall_note | I will now read a list of food groups. For each, please tell me: did anyone in your household consume this food in the past 7 days? | | | | | | |
| select_one yesno | fc1_cereals | FC1. Cereals (rice, maize, wheat, bread, etc.) | | yes | | | | |
| integer | fc1_days | FC1b. How many days in the last 7 days? | | yes | `${fc1_cereals}=1` | `. >= 1 and . <= 7` | Enter 1–7 | |
| select_one yesno | fc2_roots | FC2. Roots and tubers (cassava, potato, yam, etc.) | | yes | | | | |
| integer | fc2_days | FC2b. How many days? | | yes | `${fc2_roots}=1` | `. >= 1 and . <= 7` | Enter 1–7 | |
| select_one yesno | fc3_pulses | FC3. Pulses (beans, lentils, peas, nuts) | | yes | | | | |
| integer | fc3_days | FC3b. How many days? | | yes | `${fc3_pulses}=1` | `. >= 1 and . <= 7` | Enter 1–7 | |
| select_one yesno | fc4_vegetables | FC4. Vegetables (including leafy greens) | | yes | | | | |
| integer | fc4_days | FC4b. How many days? | | yes | `${fc4_vegetables}=1` | `. >= 1 and . <= 7` | Enter 1–7 | |
| select_one yesno | fc5_fruits | FC5. Fruits | | yes | | | | |
| integer | fc5_days | FC5b. How many days? | | yes | `${fc5_fruits}=1` | `. >= 1 and . <= 7` | Enter 1–7 | |
| select_one yesno | fc6_meat | FC6. Meat, poultry, offal | | yes | | | | |
| integer | fc6_days | FC6b. How many days? | | yes | `${fc6_meat}=1` | `. >= 1 and . <= 7` | Enter 1–7 | |
| select_one yesno | fc7_fish | FC7. Fish or seafood | | yes | | | | |
| integer | fc7_days | FC7b. How many days? | | yes | `${fc7_fish}=1` | `. >= 1 and . <= 7` | Enter 1–7 | |
| select_one yesno | fc8_dairy | FC8. Dairy (milk, yogurt, cheese) | | yes | | | | |
| integer | fc8_days | FC8b. How many days? | | yes | `${fc8_dairy}=1` | `. >= 1 and . <= 7` | Enter 1–7 | |
| select_one yesno | fc9_eggs | FC9. Eggs | | yes | | | | |
| integer | fc9_days | FC9b. How many days? | | yes | `${fc9_eggs}=1` | `. >= 1 and . <= 7` | Enter 1–7 | |
| select_one yesno | fc10_sugar | FC10. Sugar, honey, sweets | | yes | | | | |
| select_one yesno | fc11_oil | FC11. Oils, fats, butter | | yes | | | | |
| select_one yesno | fc12_condiments | FC12. Condiments, spices, tea, coffee | | yes | | | | |
| calculate | fc_hdds | | | | | | | `(${fc1_cereals}=1) + (${fc2_roots}=1) + (${fc3_pulses}=1) + (${fc4_vegetables}=1) + (${fc5_fruits}=1) + (${fc6_meat}=1) + (${fc7_fish}=1) + (${fc8_dairy}=1) + (${fc9_eggs}=1)` |

**Adapt:** `fc_hdds` calculates Household Dietary Diversity Score (HDDS, 0–9 food groups). Extend with expenditure questions per food group if needed for consumption module.

---

## MODULE 7 — NON-FOOD EXPENDITURE MODULE

**Purpose:** Monthly and annual non-food household expenditures.

**SURVEY SHEET:**

| type | name | label | hint | required | constraint | constraint message | appearance |
|------|------|-------|------|----------|------------|-------------------|------------|
| note | info_nfe | **SECTION NFE: NON-FOOD EXPENDITURE** | | | | | |
| note | nfe_30day_note | I will now ask about money your household spent in the **last 30 days** on the following items | | | | | |
| integer | nfe1_clothing | NFE1. Clothing and footwear (last 30 days) | Include -88 (don't know), -89 (refused), -90 (N/A) | yes | `(.>=0 and .<=9999999) or .=-88 or .=-89 or .=-90` | Enter 0 or more, or -88/-89/-90 | show_formatted |
| integer | nfe2_hygiene | NFE2. Soap, toiletries, personal hygiene (last 30 days) | Include -88/-89/-90 | yes | `(.>=0 and .<=9999999) or .=-88 or .=-89 or .=-90` | Enter 0 or more | show_formatted |
| integer | nfe3_health | NFE3. Health and medical expenses (last 30 days) | Include -88/-89/-90 | yes | `(.>=0 and .<=9999999) or .=-88 or .=-89 or .=-90` | Enter 0 or more | show_formatted |
| integer | nfe4_transport | NFE4. Transport / commuting (last 30 days) | Include -88/-89/-90 | yes | `(.>=0 and .<=9999999) or .=-88 or .=-89 or .=-90` | Enter 0 or more | show_formatted |
| integer | nfe5_communication | NFE5. Mobile phone airtime / data (last 30 days) | Include -88/-89/-90 | yes | `(.>=0 and .<=9999999) or .=-88 or .=-89 or .=-90` | Enter 0 or more | show_formatted |
| integer | nfe6_utilities | NFE6. Electricity, water, fuel (last 30 days) | Include -88/-89/-90 | yes | `(.>=0 and .<=9999999) or .=-88 or .=-89 or .=-90` | Enter 0 or more | show_formatted |
| note | nfe_12month_note | Now I will ask about money spent in the **last 12 months** on larger expenses | | | | | |
| integer | nfe7_education | NFE7. Education fees and expenses (last 12 months) | Include -88/-89/-90 | yes | `(.>=0 and .<=99999999) or .=-88 or .=-89 or .=-90` | Enter 0 or more | show_formatted |
| integer | nfe8_ceremonies | NFE8. Ceremonies (weddings, funerals, festivals) (last 12 months) | Include -88/-89/-90 | yes | `(.>=0 and .<=99999999) or .=-88 or .=-89 or .=-90` | Enter 0 or more | show_formatted |
| integer | nfe9_remittances | NFE9. Remittances sent to family outside household (last 12 months) | Include -88/-89/-90 | yes | `(.>=0 and .<=99999999) or .=-88 or .=-89 or .=-90` | Enter 0 or more | show_formatted |
| integer | nfe10_durables | NFE10. Major durable goods purchased (furniture, appliances) (last 12 months) | Include -88/-89/-90 | yes | `(.>=0 and .<=99999999) or .=-88 or .=-89 or .=-90` | Enter 0 or more | show_formatted |
| integer | nfe11_other | NFE11. Any other major expenditures not mentioned (last 12 months) | Include -88/-89/-90 | yes | `(.>=0 and .<=99999999) or .=-88 or .=-89 or .=-90` | Enter 0 or more | show_formatted |

---

## MODULE 8 — AGRICULTURAL MODULE — PLOT ROSTER

**Purpose:** Enumerate all plots farmed by household. Method 2 (repeat_count driven by num_plots).

**SURVEY SHEET:**

| type | name | label | hint | required | constraint | constraint message | relevant | calculation | repeat_count | accuracy_threshold | appearance |
|------|------|-------|------|----------|------------|-------------------|----------|-------------|--------------|-------------------|------------|
| note | info_ag | **SECTION AG: AGRICULTURAL MODULE** | | | | | | | | | |
| select_one yesno | ag0_farms | AG0. Does any household member currently farm any land? | | yes | | | | | | | |
| begin group | grp_ag | | | | | | `${ag0_farms}=1` | | | | |
| integer | ag1_num_plots | AG1. How many plots does the household farm? | Include all plots, rented-in, owned, or sharecropped | yes | `. > 0 and . <= 50` | Enter 1–50 | | | | | |
| begin repeat | plot_rg | Plot | | | | | | | `${ag1_num_plots}` | | |
| calculate | pl_idx | | | | | | | `index()` | | | |
| text | pl1_plot_name | PL1. What do you call this plot? | | yes | | | | | | | |
| note | pl2_gps_note | PL2. Record GPS at the center of this plot | Stand at the center of the plot | | | | | | | | |
| geopoint | pl2_gps | GPS — Plot ${pl_idx} center | | yes | | | | | | 10 | maps |
| decimal | pl3_area | PL3. What is the area of this plot? | Enter best estimate | yes | `(.>0 and .<=10000) or .=-88 or .=-89 or .=-90` | Enter positive area or -88/-89/-90 | | | | | |
| select_one pl_area_unit | pl4_area_unit | PL4. What unit is that area in? | | yes | | | | | | | |
| select_one pl_own | pl5_ownership | PL5. Land ownership status | | yes | | | | | | | |
| text | pl5_own_oth | PL5a. Other ownership (specify) | | yes | | | `${pl5_ownership}=99` | | | | |
| select_one pl_irrig | pl6_irrigation | PL6. Main irrigation source | | yes | | | | | | | |
| text | pl6_irrig_oth | PL6a. Other irrigation source (specify) | | yes | | | `${pl6_irrigation}=99` | | | | |
| select_one pl_soil | pl7_soil_type | PL7. Soil type | | yes | | | | | | | |
| end repeat | plot_rg | | | | | | | | | | |
| end group | grp_ag | | | | | | | | | | |

**CHOICES SHEET:**

| list_name | name | label |
|-----------|------|-------|
| pl_area_unit | 1 | Acres |
| pl_area_unit | 2 | Hectares |
| pl_area_unit | 3 | Local unit (specify in notes) |
| pl_own | 1 | Owned (with title) |
| pl_own | 2 | Owned (no title) |
| pl_own | 3 | Rented in |
| pl_own | 4 | Sharecropped |
| pl_own | 5 | Borrowed / free use |
| pl_own | 6 | Communal |
| pl_own | 99 | Other |
| pl_irrig | 1 | Rainfed (no irrigation) |
| pl_irrig | 2 | Canal / surface irrigation |
| pl_irrig | 3 | Groundwater / borehole pump |
| pl_irrig | 4 | Seasonal river / floodwater |
| pl_irrig | 99 | Other |
| pl_soil | 1 | Sandy |
| pl_soil | 2 | Clay |
| pl_soil | 3 | Loam |
| pl_soil | 4 | Silty |
| pl_soil | 88 | Don't know |

---

## MODULE 9 — AGRICULTURAL MODULE — CROP SUB-ROSTER (nested inside plot)

**Purpose:** Enumerate crops grown per plot. Nested repeat inside the plot repeat from Module 8.

**Insert these rows INSIDE the `plot_rg` repeat, before `end repeat | plot_rg`:**

| type | name | label | hint | required | relevant | constraint | constraint message | calculation | repeat_count | appearance |
|------|------|-------|------|----------|----------|------------|-------------------|-------------|--------------|------------|
| integer | pl_num_crops | How many crops were grown on Plot ${pl_idx} this season? | | yes | | `. >= 0 and . <= 20` | Enter 0–20 | | | |
| begin repeat | crop_rg | Crop on Plot ${pl_idx} | | | | | | | `${pl_num_crops}` | |
| calculate | cr_idx | | | | | | | `index()` | | |
| calculate | cr_plot_ref | | | | | | | `position(..)` | | |
| select_one cr_crop | cr1_crop | CR1. Crop name | | yes | | | | | | |
| text | cr1_crop_oth | CR1a. Other crop (specify) | | yes | `${cr1_crop}=99` | | | | | |
| decimal | cr2_area | CR2. Area planted (acres) | Enter best estimate | yes | `(.>0 and .<=10000) or .=-88 or .=-89 or .=-90` | Positive area or -88/-89/-90 | | | | |
| select_one yesno | cr3_harvested | CR3. Was this crop harvested this season? | | yes | | | | | | |
| decimal | cr4_qty_harv | CR4. Total quantity harvested | | yes | `${cr3_harvested}=1` | `(.>0 and .<=999999) or .=-88 or .=-89 or .=-90` | Positive quantity or -88/-89/-90 | | | |
| select_one cr_unit | cr5_harv_unit | CR5. Unit for harvest quantity | | yes | `${cr3_harvested}=1` | | | | | |
| decimal | cr6_qty_sold | CR6. How much was sold? (same unit as harvest) | | yes | `${cr3_harvested}=1` | `(.>=0 and .<=999999) or .=-88 or .=-89 or .=-90` | Enter 0 or more | | | |
| decimal | cr7_price_unit | CR7. Average sale price per unit | | yes | `${cr6_qty_sold}>0` | `(.>0 and .<=999999) or .=-88 or .=-89 or .=-90` | Positive price or -88/-89/-90 | | | show_formatted |
| calculate | cr8_revenue | | | | | | | `if(${cr6_qty_sold}>0 and ${cr7_price_unit}>0, ${cr6_qty_sold}*${cr7_price_unit}, 0)` | | |
| end repeat | crop_rg | | | | | | | | | |

**CHOICES SHEET:**

| list_name | name | label |
|-----------|------|-------|
| cr_crop | 1 | Maize |
| cr_crop | 2 | Rice |
| cr_crop | 3 | Wheat |
| cr_crop | 4 | Sorghum |
| cr_crop | 5 | Millet |
| cr_crop | 6 | Cassava |
| cr_crop | 7 | Sweet potato |
| cr_crop | 8 | Yam |
| cr_crop | 9 | Groundnuts |
| cr_crop | 10 | Soybean |
| cr_crop | 11 | Beans / pulses |
| cr_crop | 12 | Vegetables (mixed) |
| cr_crop | 13 | Banana / plantain |
| cr_crop | 14 | Coffee |
| cr_crop | 15 | Tea |
| cr_crop | 16 | Cotton |
| cr_crop | 17 | Sugarcane |
| cr_crop | 99 | Other |
| cr_unit | 1 | Kg |
| cr_unit | 2 | 50-kg bag |
| cr_unit | 3 | 90-kg bag |
| cr_unit | 4 | Tonnes |
| cr_unit | 5 | Litres |
| cr_unit | 6 | Local unit |

---

## MODULE 10 — AGRICULTURAL INPUTS MODULE

**Purpose:** Input use and costs per plot. Add inside `plot_rg` repeat (after Module 9's crop sub-roster).

| type | name | label | hint | required | relevant | constraint | constraint message | appearance |
|------|------|-------|------|----------|----------|------------|-------------------|------------|
| note | info_inputs | **INPUTS for Plot ${pl_idx}** | | | | | | |
| select_one yesno | ai1_fert_used | AI1. Was any fertilizer used on this plot this season? | | yes | | | | |
| select_multiple ai_fert_type | ai2_fert_type | AI2. What type(s) of fertilizer? | | yes | `${ai1_fert_used}=1` | | | |
| decimal | ai3_fert_qty_kg | AI3. Total fertilizer quantity applied (kg) | Include -88/-89/-90 | yes | `${ai1_fert_used}=1` | `(.>=0 and .<=99999) or .=-88 or .=-89 or .=-90` | Enter kg or -88/-89/-90 | show_formatted |
| integer | ai4_fert_cost | AI4. Total cost of fertilizer (currency) | Include -88/-89/-90 | yes | `${ai1_fert_used}=1` | `(.>=0 and .<=9999999) or .=-88 or .=-89 or .=-90` | Enter 0 or more | show_formatted |
| select_one yesno | ai5_pest_used | AI5. Were any pesticides or herbicides used? | | yes | | | | |
| integer | ai6_pest_cost | AI6. Total cost of pesticides/herbicides (currency) | Include -88/-89/-90 | yes | `${ai5_pest_used}=1` | `(.>=0 and .<=9999999) or .=-88 or .=-89 or .=-90` | Enter 0 or more | show_formatted |
| integer | ai7_hired_days | AI7. Total hired labour days on this plot this season | Include -88/-89/-90 | yes | | `(.>=0 and .<=999) or .=-88 or .=-89 or .=-90` | Enter 0 or more | show_formatted |
| integer | ai8_hired_cost | AI8. Total cost of hired labour (currency) | Include -88/-89/-90 | yes | `${ai7_hired_days}>0` | `(.>=0 and .<=9999999) or .=-88 or .=-89 or .=-90` | Enter 0 or more | show_formatted |
| integer | ai9_fam_lab_male | AI9. Family labour days — male members | Include -88/-89/-90 | yes | | `(.>=0 and .<=999) or .=-88 or .=-89 or .=-90` | Enter 0 or more | |
| integer | ai10_fam_lab_fem | AI10. Family labour days — female members | Include -88/-89/-90 | yes | | `(.>=0 and .<=999) or .=-88 or .=-89 or .=-90` | Enter 0 or more | |

**CHOICES SHEET:**

| list_name | name | label |
|-----------|------|-------|
| ai_fert_type | 1 | Urea / nitrogen (N) |
| ai_fert_type | 2 | DAP / phosphorus (P) |
| ai_fert_type | 3 | NPK compound |
| ai_fert_type | 4 | Organic / compost |
| ai_fert_type | 5 | Lime |
| ai_fert_type | 99 | Other |

---

## MODULE 11 — LIVESTOCK MODULE

**Purpose:** Livestock ownership and productivity by species.

**SURVEY SHEET:**

| type | name | label | hint | required | relevant | constraint | constraint message | appearance |
|------|------|-------|------|----------|----------|------------|-------------------|------------|
| note | info_livestock | **SECTION LV: LIVESTOCK** | | | | | | |
| select_one yesno | lv0_owns | LV0. Does your household own any livestock? | | yes | | | | |
| begin group | grp_lv | | | | `${lv0_owns}=1` | | | |
| note | lv_list_note | Instruction: Ask about each livestock species listed below. If they own none, enter 0. | | | | | | |
| select_multiple lv_species | lv1_species_own | LV1. Which species does the household own? | | yes | | | | |
| integer | lv2_cattle_own | LV2. Cattle — number currently owned | Include -88/-89/-90 | yes | `selected(${lv1_species_own},'1')` | `(.>=0 and .<=9999) or .=-88 or .=-89 or .=-90` | Enter 0 or more | |
| integer | lv3_cattle_sold | LV3. Cattle — number sold in last 12 months | Include -88/-89/-90 | yes | `selected(${lv1_species_own},'1')` | `(.>=0 and .<=9999) or .=-88 or .=-89 or .=-90` | Enter 0 or more | |
| integer | lv4_cattle_price | LV4. Average sale price per cattle | Include -88/-89/-90 | yes | `${lv3_cattle_sold}>0` | `(.>=0 and .<=9999999) or .=-88 or .=-89 or .=-90` | Enter 0 or more | show_formatted |
| select_one yesno | lv5_cattle_milk | LV5. Do you have milk-producing cattle? | | yes | `selected(${lv1_species_own},'1')` | | | |
| decimal | lv6_milk_daily | LV6. Average daily milk production (litres) | Include -88/-89/-90 | yes | `${lv5_cattle_milk}=1` | `(.>=0 and .<=999) or .=-88 or .=-89 or .=-90` | Enter litres | |
| integer | lv7_goat_own | LV7. Goats — number owned | | yes | `selected(${lv1_species_own},'2')` | `(.>=0 and .<=9999) or .=-88 or .=-89 or .=-90` | Enter 0 or more | |
| integer | lv8_sheep_own | LV8. Sheep — number owned | | yes | `selected(${lv1_species_own},'3')` | `(.>=0 and .<=9999) or .=-88 or .=-89 or .=-90` | Enter 0 or more | |
| integer | lv9_pigs_own | LV9. Pigs — number owned | | yes | `selected(${lv1_species_own},'4')` | `(.>=0 and .<=9999) or .=-88 or .=-89 or .=-90` | Enter 0 or more | |
| integer | lv10_poultry_own | LV10. Poultry (all types) — number owned | | yes | `selected(${lv1_species_own},'5')` | `(.>=0 and .<=99999) or .=-88 or .=-89 or .=-90` | Enter 0 or more | |
| end group | grp_lv | | | | | | | |

**CHOICES SHEET:**

| list_name | name | label |
|-----------|------|-------|
| lv_species | 1 | Cattle |
| lv_species | 2 | Goats |
| lv_species | 3 | Sheep |
| lv_species | 4 | Pigs |
| lv_species | 5 | Poultry (chickens, ducks, etc.) |
| lv_species | 6 | Donkeys / horses / camels |
| lv_species | 99 | Other |

---

## MODULE 12 — INCOME AND LIVELIHOODS MODULE

**Purpose:** Household income from all sources over last 30 days and 12 months.

| type | name | label | hint | required | relevant | constraint | constraint message | appearance |
|------|------|-------|------|----------|----------|------------|-------------------|------------|
| note | info_income | **SECTION IN: INCOME AND LIVELIHOODS** | | | | | | |
| select_one yesno | in1_wage_any | IN1. Did any member earn wages or salary in the last 30 days? | | yes | | | | |
| begin group | grp_in1 | | | | `${in1_wage_any}=1` | | | |
| text | in2_employer | IN2. Name of main employer | | yes | | | | |
| select_one in_employ_type | in3_employ_type | IN3. Type of employment | | yes | | | | |
| integer | in4_monthly_wage | IN4. Total monthly wages/salary received (last month) | Include -88/-89/-90 | yes | | `(.>=0 and .<=9999999) or .=-88 or .=-89 or .=-90` | Enter 0 or more | show_formatted |
| integer | in5_months_worked | IN5. How many months were they employed in the last 12 months? | | yes | | `. >= 0 and . <= 12` | Enter 0–12 | |
| end group | grp_in1 | | | | | | | |
| select_one yesno | in6_selfempl | IN6. Did any member have self-employment income in the last 30 days? | | yes | | | | |
| begin group | grp_in6 | | | | `${in6_selfempl}=1` | | | |
| select_one in_biz_type | in7_biz_type | IN7. Type of business | | yes | | | | |
| text | in7_biz_type_oth | IN7a. Other business (specify) | | yes | `${in7_biz_type}=99` | | | |
| integer | in8_monthly_profit | IN8. Net monthly profit from self-employment (last month) | Include -88/-89/-90 | yes | | `(.>=-9999999 and .<=9999999) or .=-88 or .=-89 or .=-90` | Enter amount or -88/-89/-90 | show_formatted |
| end group | grp_in6 | | | | | | | |
| select_multiple in_transfer | in9_transfer_type | IN9. What types of transfers or assistance did the household receive in the last 12 months? | | yes | | | | |
| integer | in10_transfer_amt | IN10. Total value of transfers received (last 12 months) | Include -88/-89/-90 | yes | `count-selected(${in9_transfer_type})>0` | `(.>=0 and .<=9999999) or .=-88 or .=-89 or .=-90` | Enter 0 or more | show_formatted |
| select_one yesno | in11_remit_recd | IN11. Did the household receive any remittances from outside in the last 12 months? | | yes | | | | |
| integer | in12_remit_amt | IN12. Total amount of remittances received (last 12 months) | Include -88/-89/-90 | yes | `${in11_remit_recd}=1` | `(.>=0 and .<=9999999) or .=-88 or .=-89 or .=-90` | Enter 0 or more | show_formatted |

**CHOICES SHEET (abbreviated):**

| list_name | name | label |
|-----------|------|-------|
| in_employ_type | 1 | Permanent salaried |
| in_employ_type | 2 | Casual / daily wage |
| in_employ_type | 3 | Seasonal |
| in_employ_type | 4 | Government / public sector |
| in_employ_type | 99 | Other |
| in_biz_type | 1 | Retail / trade |
| in_biz_type | 2 | Food preparation / restaurant |
| in_biz_type | 3 | Transport |
| in_biz_type | 4 | Construction / artisan |
| in_biz_type | 5 | Agriculture-based |
| in_biz_type | 6 | Professional services |
| in_biz_type | 99 | Other |
| in_transfer | 1 | Government cash transfer |
| in_transfer | 2 | Food aid |
| in_transfer | 3 | NGO / charity support |
| in_transfer | 4 | Religious institution |
| in_transfer | 5 | Community group |
| in_transfer | 6 | Private gifts from individuals |

---

## MODULE 13 — SHOCKS AND COPING STRATEGIES MODULE

**Purpose:** 12-month recall of shocks and coping strategies.

| type | name | label | hint | required | relevant | constraint | constraint message |
|------|------|-------|------|----------|----------|------------|-------------------|
| note | info_shocks | **SECTION SH: SHOCKS AND COPING** | | | | | |
| note | sh_recall_note | I will now read a list of difficult events. Please tell me if any happened to your household in the last 12 months. | | | | | |
| select_multiple sh_type | sh1_shocks | SH1. Which of these events affected your household in the last 12 months? | Select all that apply | yes | | | |
| begin group | grp_sh1 | | | | `count-selected(${sh1_shocks})>0` | | |
| select_one sh_severity | sh2_severity | SH2. Overall, how severe was the impact of these shocks on your household? | | yes | | | |
| integer | sh3_months_ago | SH3. How many months ago did the most severe shock occur? | | yes | | `. >= 0 and . <= 12` | Enter 0–12 |
| select_multiple sh_coping | sh4_coping | SH4. What did your household do to cope? | Select all that apply | yes | | | |
| text | sh4_coping_oth | SH4a. Other coping strategy (specify) | | yes | `selected(${sh4_coping},'99')` | | |
| integer | sh5_asset_loss_val | SH5. Estimated value of assets lost or destroyed (if applicable) | Include -88/-89/-90 | yes | `selected(${sh1_shocks},'5') or selected(${sh1_shocks},'6')` | `(.>=0 and .<=9999999) or .=-88 or .=-89 or .=-90` | Enter 0 or more |
| end group | grp_sh1 | | | | | | |

**CHOICES SHEET:**

| list_name | name | label |
|-----------|------|-------|
| sh_type | 1 | Drought / insufficient rainfall |
| sh_type | 2 | Flood |
| sh_type | 3 | Crop failure |
| sh_type | 4 | Livestock disease or death |
| sh_type | 5 | Major illness / injury of household member |
| sh_type | 6 | Death of income earner |
| sh_type | 7 | Job loss |
| sh_type | 8 | Sharp price increase (food or inputs) |
| sh_type | 9 | Conflict / violence / displacement |
| sh_type | 10 | Fire / destruction of property |
| sh_type | 11 | Business failure |
| sh_type | 99 | Other |
| sh_severity | 1 | Mild |
| sh_severity | 2 | Moderate |
| sh_severity | 3 | Severe |
| sh_coping | 1 | Used savings |
| sh_coping | 2 | Borrowed from relatives / friends |
| sh_coping | 3 | Took out a formal loan |
| sh_coping | 4 | Sold livestock |
| sh_coping | 5 | Sold household assets |
| sh_coping | 6 | Sold land |
| sh_coping | 7 | Reduced food consumption / meals |
| sh_coping | 8 | Sent children to work |
| sh_coping | 9 | Migrated for work |
| sh_coping | 10 | Received assistance (NGO/govt/church) |
| sh_coping | 11 | Nothing / could not cope |
| sh_coping | 99 | Other |

---

## MODULE 14 — HEALTH MODULE

**Purpose:** Health status and healthcare utilisation for household members.

**Best practice:** Loop over household members using the names extracted from the roster (see Module 4 name1–name15 pattern). Below shows per-member questions with relevance based on age.

| type | name | label | hint | required | relevant | constraint | constraint message | appearance |
|------|------|-------|------|----------|----------|------------|-------------------|------------|
| note | info_health | **SECTION HE: HEALTH** | | | | | | |
| note | he_roster_note | I will now ask about the health of each household member | | | | | | |
| begin repeat | health_rg | Health — member | | | | | | | `${m0_hh_size}` |
| calculate | he_mem_idx | | | | | | | `index()` | |
| calculate | he_mem_name | | | | | | | `indexed-repeat(${m1_name}, ${hh_rg}, index())` | |
| calculate | he_mem_age | | | | | | | `indexed-repeat(${m3_age}, ${hh_rg}, index())` | |
| select_one yesno | he1_ill | HE1. Was ${he_mem_name} ill in the last 4 weeks? | | yes | | | | |
| select_multiple he_illness | he2_illness_type | HE2. What type of illness? | | yes | `${he1_ill}=1` | | | |
| text | he2_illness_oth | HE2a. Other illness (specify) | | yes | `selected(${he2_illness_type},'99')` | | | |
| select_one yesno | he3_care_sought | HE3. Did ${he_mem_name} seek care for this illness? | | yes | `${he1_ill}=1` | | | |
| select_one he_provider | he4_provider | HE4. Where was care sought? | | yes | `${he3_care_sought}=1` | | | |
| text | he4_provider_oth | HE4a. Other provider (specify) | | yes | `${he4_provider}=99` | | | |
| integer | he5_health_cost | HE5. Total health expenditure for this illness (currency) | Include -88/-89/-90 | yes | `${he3_care_sought}=1` | `(.>=0 and .<=9999999) or .=-88 or .=-89 or .=-90` | Enter 0 or more | show_formatted |
| select_one yesno | he6_chronic | HE6. Does ${he_mem_name} have any chronic condition? | | yes | | | | |
| end repeat | health_rg | | | | | | | | |

**CHOICES SHEET:**

| list_name | name | label |
|-----------|------|-------|
| he_illness | 1 | Fever / malaria |
| he_illness | 2 | Diarrhoea |
| he_illness | 3 | Respiratory illness |
| he_illness | 4 | Injury / accident |
| he_illness | 5 | Eye / ear problem |
| he_illness | 6 | Skin condition |
| he_illness | 7 | Maternal / reproductive |
| he_illness | 8 | Mental health |
| he_illness | 99 | Other |
| he_provider | 1 | Public hospital |
| he_provider | 2 | Public health centre / clinic |
| he_provider | 3 | Community health worker |
| he_provider | 4 | Private clinic / doctor |
| he_provider | 5 | Pharmacy / drug store |
| he_provider | 6 | Traditional healer |
| he_provider | 7 | No care sought |
| he_provider | 99 | Other |

---

## MODULE 15 — ANTHROPOMETRICS MODULE

**Purpose:** Child growth measurement (children under 5). For use in health/nutrition surveys.

| type | name | label | hint | required | relevant | constraint | constraint message | appearance |
|------|------|-------|------|----------|----------|------------|-------------------|------------|
| note | info_anthro | **SECTION AN: ANTHROPOMETRICS** | | | | | | |
| begin repeat | anthro_rg | Child measurement | | | | | | | *(count children under 5 from roster — adapt based on your roster structure)* |
| calculate | an_child_idx | | | | | | | `index()` | |
| calculate | an_child_name | | | | | | | *(indexed-repeat to get child name from roster)* | |
| calculate | an_child_age | | | | | | | *(indexed-repeat to get child age in months from roster)* | |
| note | an_protocol_note | Instruction: Measure lying down for children under 24 months. Standing for 24 months and above. Use WHO measurement protocol. | | | | | | |
| select_one an_position | an1_measure_pos | AN1. Measurement position | | yes | | | | |
| decimal | an2_height_cm | AN2. Height / length (cm) | Measure to nearest 0.1 cm | yes | | `(.>=40 and .<=130) or .=-88 or .=-89 or .=-90` | Enter 40–130 cm or -88/-89/-90 | |
| decimal | an3_weight_kg | AN3. Weight (kg) | Measure to nearest 0.1 kg | yes | | `(.>=1 and .<=50) or .=-88 or .=-89 or .=-90` | Enter 1–50 kg or -88/-89/-90 | |
| decimal | an4_muac_mm | AN4. MUAC (mid-upper arm circumference) in mm | For children 6–59 months | yes | `${an_child_age}>=6 and ${an_child_age}<=59` | `(.>=60 and .<=250) or .=-88 or .=-89 or .=-90` | Enter 60–250 mm | |
| select_one yesno | an5_oedema | AN5. Does the child have bilateral pitting oedema? | Press both feet for 3 seconds | yes | `${an_child_age}>=6` | | | |
| note | an_zscores_note | Note: HAZ, WAZ, and WHZ z-scores will be calculated in Stata using WHO reference tables post-collection. Do not calculate on device. | | | | | | |
| end repeat | anthro_rg | | | | | | | | |

**CHOICES SHEET:**

| list_name | name | label |
|-----------|------|-------|
| an_position | 1 | Lying (recumbent — under 24 months) |
| an_position | 2 | Standing |

---

## MODULE 16 — WOMEN'S EMPOWERMENT MODULE (abbreviated WEAI-style)

**Purpose:** Women's decision-making and autonomy indicators. Administer to women aged 15–49 in household.

**Note:** Administer to one eligible woman per household (or adapt to all eligible women using roster-linked repeat).

| type | name | label | hint | required | relevant |
|------|------|-------|------|----------|----------|
| note | info_weai | **SECTION WE: WOMEN'S EMPOWERMENT** | | | |
| note | we_intro | I will now ask you some questions about decisions in your household. There are no right or wrong answers. | | | |
| note | we_privacy_note | **Instruction: Ensure privacy. If others are present, ask them to step away before continuing.** | | | |
| select_one we_decision | we1_food_dec | WE1. Who usually decides how money is spent on food for the household? | | yes | |
| select_one we_decision | we2_asset_dec | WE2. Who usually decides about purchasing major assets (e.g. land, livestock, equipment)? | | yes | |
| select_one we_decision | we3_health_dec | WE3. Who usually decides about your own healthcare? | | yes | |
| select_one we_decision | we4_visit_dec | WE4. Who usually decides about visiting family or friends? | | yes | |
| select_one we_decision | we5_input_dec | WE5. Who usually makes decisions about agricultural inputs on the plots you work? | | yes | |
| select_one yesno | we6_owns_asset | WE6. Do you personally own any productive assets (land, livestock, equipment)? | | yes | |
| note | we_sensitive_note | **Instruction: The next question is sensitive. Ensure complete privacy before asking.** | | | |
| select_one yesno | we7_violence | WE7. In the last 12 months, has anyone in your household threatened you, pushed you, hit you, or otherwise hurt you physically? | If uncomfortable, respondent can decline | yes | |

**CHOICES SHEET:**

| list_name | name | label |
|-----------|------|-------|
| we_decision | 1 | Myself alone |
| we_decision | 2 | Mostly myself |
| we_decision | 3 | Jointly with partner / spouse |
| we_decision | 4 | Mostly partner / spouse |
| we_decision | 5 | Partner / spouse alone |
| we_decision | 6 | Other household member |
| we_decision | 7 | Someone outside the household |
| we_decision | 88 | Don't know |

---

## MODULE 17 — ENUMERATOR QUALITY AND CLOSE-OUT BLOCK

**Purpose:** Duration check, GPS close, enumerator comments, submission flag. Place at very end of form.

| type | name | label | hint | required | relevant | constraint | constraint message | calculation | appearance |
|------|------|-------|------|----------|----------|------------|-------------------|-------------|------------|
| calculate_here | survey_endtime | | | | | | | `once(duration())` | |
| calculate | duration_min | | | | | | | `(${survey_endtime} - ${time_start}) div 60` | |
| note | duration_warning | **Warning:** This interview appears very short (${duration_min} minutes). Please verify that all sections were completed before submitting. | Instruction: Review the form if duration is below expected | | `${duration_min} < 25` | | | |
| note | info_closeout | **SECTION Z: CLOSE-OUT** | | | | | | | |
| text | z1_comments | Z1. Any comments or observations from this interview? | | | | | | | |
| select_one yesno | z2_issues | Z2. Were there any issues or problems during this interview? | | yes | | | | | |
| text | z3_issue_desc | Z3. Please describe the issue | | yes | `${z2_issues}=1` | | | | |
| select_one yesno | z4_revisit | Z4. Does this household need to be revisited? | | yes | | | | | |
| text | z5_revisit_reason | Z5. Why does this household need a revisit? | | yes | `${z4_revisit}=1` | | | | |
| note | z6_gps2_note | Z6. Record GPS location at end of interview (for quality check) | | | | | | | |
| geopoint | z6_gps_end | GPS at end | | | | | | | maps |
| select_one submit_status | z7_submit_status | Z7. Confirm this form is complete and ready for submission | | yes | | | | | |

**CHOICES SHEET:**

| list_name | name | label |
|-----------|------|-------|
| submit_status | 1 | Complete — ready to submit |
| submit_status | 2 | Partial — needs revisit |
| submit_status | 3 | Incomplete — technical issue |

**Adapt:** Change `time_start` to match your form header's timing field name. Adjust `duration_min < 25` threshold for your expected interview duration.
