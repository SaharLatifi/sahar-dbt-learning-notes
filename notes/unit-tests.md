
# 🟣 dbt Unit Tests — Quick Notes

## 🔹 What are Unit Tests?

Unit tests check that the **logic** of a model is correct.

You give the model a few **made-up input rows** and the **output you expect**. dbt runs the model's SQL on those rows and compares the result with what you expected.

- ✅ **Actual output = expected output** → Test **PASS**
- ❌ **Any difference** → Test **FAIL**

Unit tests don't look at the real data in the warehouse. They test your SQL, not your data.

---

## 🔹 How Unit Tests Work

```text
Mocked input rows (given)
      │
      ▼
Run the model's SQL on them
      │
      ▼
Compare with expected rows (expect)
      │
 ┌────┴────┐
 │         │
Same    Different
 │         │
PASS     FAIL
```

---

## 🔹 Data Tests vs Unit Tests

| Data Tests | Unit Tests |
|------------|------------|
| Check the **data** | Check the **logic** |
| Run on real rows in the warehouse | Run on made-up rows you write |
| Catch bad values coming from the source | Catch mistakes in your SQL |
| Example: `duration_min` is not null and ≥ 0 | Example: a match with `duration_min = 0` gets `is_zero_duration = true` |
| Run in every environment | Usually run in development and CI only |

They work well together:
- **Data test** → "Is the data coming in OK?"
- **Unit test** → "Does my transformation do the right thing with it?"

> A unit test proves the logic is right for the cases you thought of. It can't tell you whether the real data has something you didn't expect. That's still the job of a data test.

---

## 🔹 When Should You Use Unit Tests?

Use unit tests where the logic can be wrong in ways you'd miss just by looking at the output.

**Worth a unit test:**
- `CASE WHEN` rules with edge cases (buckets, flags)
- Window functions, gaps-and-islands (streaks)
- Dedup logic (keep the latest row per key)
- Date logic (new vs returning, first seen date, retention)
- Special values (for example anonymous players `player_id = '-1'` filtered out)

**Not worth it:**
- Renaming or casting columns
- Simple joins to dimensions
- Simple `sum` / `count`

---

## 🔹 Where are Unit Tests Written?

Unit tests are written in YAML files, under the `unit_tests:` key.

They can live in the model's YAML file or in a separate file (for example `fct_match_unit_tests.yml`).

Main parts of a unit test:
- **`name`** — must be unique for the model
- **`model`** — the model being tested
- **`given`** — mocked input rows for each parent (`ref` or `source`)
- **`expect`** — the rows you expect the model to return
- **`overrides`** (optional) — replace macros, vars or env vars during the test

---

## 🔹 Example — Player Streaks (Gaps-and-Islands)

The model `fct_player_activity_streak` groups consecutive match days into streaks.

```yaml
unit_tests:
  # A gap in activity creates two separate streaks
  - name: test_player_streak_gap
    model: fct_player_activity_streak
    given:
      - input: ref('fct_match_player')
        rows:
          - {player_id: '101', match_date: '2026-01-01'}
          - {player_id: '101', match_date: '2026-01-02'}
          - {player_id: '101', match_date: '2026-01-04'}
          - {player_id: '101', match_date: '2026-01-05'}
          - {player_id: '102', match_date: '2026-01-05'}
          - {player_id: '102', match_date: '2026-01-06'}
    expect:
      rows:
        - {player_id: '101', streak_start_date: '2026-01-01', streak_end_date: '2026-01-02', streak_length_days: 2, is_current: false}
        - {player_id: '101', streak_start_date: '2026-01-04', streak_end_date: '2026-01-05', streak_length_days: 2, is_current: false}
        - {player_id: '102', streak_start_date: '2026-01-05', streak_end_date: '2026-01-06', streak_length_days: 2, is_current: true}
```

Why player `102` is there:
- If `partition by player_id` is missing, both players' dates merge into one streak and the test fails.
- `is_current` compares each streak's end date with the **max date in the data** (Jan 6), so player 101's last streak is `false`.

Other cases worth testing for the same model:
- Consecutive days → one streak
- One-day streak
- Duplicate dates for a player are counted once

---

## 🔹 Example — Duration Bucket (Edge Values)

```yaml
unit_tests:
  # Buckets (lower bound inclusive, upper bound exclusive):
  #   '<5'    = 0 to under 5 min (includes zero-duration matches)
  #   '5-10'  = 5 to under 10 min
  #   '10-15' = 10 to under 15 min
  #   '15-20' = 15 to under 20 min
  #   '20+'   = 20 min and over
  #   null duration -> null bucket
  - name: test_duration_buckets
    model: fct_match
    given:
      - input: ref('stg_matches__matches')
        rows:
          - {staging_match_id: '101', source_match_id: 101, match_date: '2026-01-01', duration_min: 0,    dlt_load_id: '1'}
          - {staging_match_id: '102', source_match_id: 102, match_date: '2026-01-01', duration_min: 4,    dlt_load_id: '1'}
          - {staging_match_id: '103', source_match_id: 103, match_date: '2026-01-01', duration_min: 5,    dlt_load_id: '1'}
          - {staging_match_id: '104', source_match_id: 104, match_date: '2026-01-01', duration_min: 10,   dlt_load_id: '1'}
          - {staging_match_id: '105', source_match_id: 105, match_date: '2026-01-01', duration_min: 15,   dlt_load_id: '1'}
          - {staging_match_id: '106', source_match_id: 106, match_date: '2026-01-01', duration_min: 20,   dlt_load_id: '1'}
          - {staging_match_id: '107', source_match_id: 107, match_date: '2026-01-01', duration_min: null, dlt_load_id: '1'}
      - input: ref('dim_lobby_type')
        rows: []
      - input: ref('dim_game_mode')
        rows: []
      - input: ref('dim_region')
        rows: []
    expect:
      rows:
        - {staging_match_id: '101', duration_bucket: '<5'}
        - {staging_match_id: '102', duration_bucket: '<5'}
        - {staging_match_id: '103', duration_bucket: '5-10'}
        - {staging_match_id: '104', duration_bucket: '10-15'}
        - {staging_match_id: '105', duration_bucket: '15-20'}
        - {staging_match_id: '106', duration_bucket: '20+'}
        - {staging_match_id: '107', duration_bucket: null}
```

### ***Test the edge values (5, 10, 15, 20). Off-by-one mistakes with `<` vs `<=` show up exactly on the boundary.***

---

## 🔹 Rules to Remember

- **Mock every parent.** Every `ref` and `source` used by the model needs a `given`, even if you don't care about it.
- **`rows: []` for parents you don't need.** This works only if the model uses a **left join** to them. With an inner join, empty parents remove all rows and the test fails.
- **Use the parent's column names in `given`.** The mock uses the columns of the upstream model, not the columns the tested model creates.
- **You only need the columns you care about.** dbt compares only the columns listed in `expect`, and missing input columns are filled with null.
- **`null` vs `'null'`.** `null` (no quotes) is a real NULL. `'null'` in quotes is the text "null".
- **Unique names.** Two unit tests on the same model can't have the same name.
- **Row order doesn't matter** in `expect`.

---

## 🔹 Incremental Models

For an incremental model, decide whether the test checks the **first (full) run** or an **incremental run**.

Force the full-run logic with `overrides`:

```yaml
unit_tests:
  - name: test_is_zero_duration_flag
    model: fct_match
    overrides:
      macros:
        is_incremental: false
    given:
      ...
```

To test the incremental branch, set `is_incremental: true` and mock the existing table with `input: this`.

---

## 🔹 Running Unit Tests

Run all unit tests:

```bash
dbtf test --select test_type:unit
```

Run unit tests for one model:

```bash
dbtf test --select fct_player_activity_streak,test_type:unit
```

Run only data tests:

```bash
dbtf test --select test_type:data
```

Unit tests also run as part of:

```bash
dbtf build
```

Skip unit tests in production (they test logic, not data, so running them in prod adds nothing):

```bash
dbtf build --exclude-resource-type unit_test
```

---

## 🔹 Unit Tests Still Need the Warehouse

Even though the rows are made up, dbt compiles the test into SQL and runs it **in the warehouse**. A warehouse connection is needed.

The cost is very small because the queries only work with a few mocked rows.

---

## 🔹 Unit Tests and `on-run-end` Hooks

The `results` object has a resource type for each result:
- data tests → `test`
- unit tests → `unit_test`

If a hook saves test results to a table, filtering on `'test'` keeps unit tests out:

```sql
{% for result in results if result.node.resource_type == 'test' %}
```

### ***Keep unit tests out of a data quality dashboard. They check logic on made-up rows, so counting them as "passed" would overstate the data checks.***

---

## 🔹 Unit Tests in the Docs

Unit tests appear in `manifest.json` and are counted under **Tests** in the docs site.

They don't create tables, so they don't change `catalog.json`.

> **Note:** dbt Fusion's docs viewer lists unit tests but can't open a detail page for them yet.

---

# 🔹 Best Practices

1. **Unit test complex logic, not everything**
   Focus on `CASE WHEN` rules, window functions, dedup, and date logic. Skip simple renames and joins.

2. **Test edge cases on purpose**
   Bucket boundaries, gaps, one-row groups, duplicates, nulls, and special values like `-1`.

3. **Add a second key (player, customer) to the mock**
   A missing `partition by` passes every test with only one key.

4. **Keep each test focused**
   One rule per test, with a short comment saying what it checks.

5. **Name tests by what they check**
   For example `test_player_streak_gap`, not `test_1`.

6. **Use data tests and unit tests together**
   Data tests check incoming data; unit tests check the transformation.

7. **Run unit tests in development and CI**
   Exclude them from production runs.

---

# 🔹 Summary

- 🧪 Unit tests check model **logic** using made-up input rows.
- 📄 They are written in YAML under `unit_tests:` with `given` and `expect`.
- 🔗 Every parent (`ref` / `source`) needs a `given`.
- 🎯 Test edge values, gaps, duplicates, and a second key.
- 🔁 Use `overrides` to control `is_incremental` for incremental models.
- 🚀 Run with `dbtf test --select test_type:unit`.
- ☁️ They still run in the warehouse, but the cost is tiny.
- 🚫 Exclude them from production with `--exclude-resource-type unit_test`.
