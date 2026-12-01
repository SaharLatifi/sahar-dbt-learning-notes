## 🔵 dbt Column-Level Lineage — Quick Notes

## 🔹 What is Column-Level Lineage?

Column-level lineage (CLL) shows, for each column in a model, source or snapshot, where its data comes from and how it is transformed along the way.

Model-level lineage (the DAG) shows which models depend on which. Column-level lineage goes one level deeper: which upstream columns feed a column, and whether the column is passed through, renamed or transformed.

Useful for:
- Debugging a wrong value back to its source column
- Checking the impact of renaming or changing a column before making the change
- Understanding how a metric is built across models

---

## 🔹 Requirements

- dbt v2 (dbt Fusion engine). I use Fusion 2.0.6 in the Dota 2 project.
- Free to use locally. No paid plan or extra package needed.
- **`static_analysis: strict`** on the models you want lineage for.

The default static analysis mode is `baseline`. Column-level lineage needs `strict`.

---

## 🔹 Enabling `strict` Static Analysis

Option 1: project-wide in `dbt_project.yml`:

```yaml
models:
  my_project:
    +static_analysis: strict
```

Option 2: for one run only, with the CLI flag (overrides the model config):

```bash
dbt compile --static-analysis strict
```

Notes:
- `static_analysis` is a **model config**, set under `models:` like other configs.
- A subfolder or model can be set to a *less* strict mode (`baseline`, `off`) than the project, but not a stricter one.
- `off` cascades: every downstream model also loses static analysis, and with it column-level lineage.

---

## 🔹 Three Ways to See Column-Level Lineage

### 1. VS Code extension (interactive)

1. Open a model's SQL file.
2. Right-click the filename or the SQL.
3. Select **dbt: View Lineage → Show column lineage**.
4. Click a column to see where it comes from and how it's transformed.

### 2. dbt Docs v2

```bash
dbt compile --generate-info-schema --static-analysis strict
dbt docs generate --no-compile
```

The strict compile must run first. `dbt docs generate` has no `--static-analysis` flag, so without the compile step the docs site won't include column lineage.

### 3. Command line / query the metadata

```bash
dbt compile --generate-info-schema --static-analysis strict
dbt show --info column_lineage
```

The metadata is written as Parquet files under `target/info_schema/`. The `dbt.column_lineage` Parquet file can also be read directly (e.g. with DuckDB or Python).

---

## 🔹 Summary

- Column-level lineage = lineage per column, not just per model.
- Needs dbt v2 (Fusion) and `static_analysis: strict`.
- Enable strict with `+static_analysis: strict` under `models:` in `dbt_project.yml`, or `--static-analysis strict` on the CLI.
- VS Code: right-click a model → **dbt: View Lineage → Show column lineage**.
- Docs v2: `dbt compile --generate-info-schema --static-analysis strict`, then `dbt docs generate --no-compile`.
- CLI: same compile, then `dbt show --info column_lineage`. Files live in `target/info_schema/`.

---

## 🔹 References

- [Column-level lineage](https://docs.getdbt.com/docs/collaborate/column-level-lineage)
- [About static analysis](https://docs.getdbt.com/docs/build/about-static-analysis)
- [static_analysis config](https://docs.getdbt.com/reference/resource-configs/static-analysis)
- [VS Code extension features](https://docs.getdbt.com/docs/dbt-extension-features)
