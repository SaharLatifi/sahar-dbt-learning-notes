 ## 🔵 dbt Documentation — Quick Notes

## 🔹 What is dbt Documentation?

dbt can automatically generate documentation for your project.

The generated documentation includes:
- Models
- Sources
- Snapshots
- Seeds
- Columns
- Lineage (dependency graph)
- Metadata

The documentation is presented as an interactive website that helps developers and business users understand the project.

---

## 🔹 Where is Documentation Written?

Documentation is not written inside SQL models.

Instead, dbt documentation is typically written in YAML files.

A common approach is to create one YAML file for each model (or one YAML file per folder).

Example:

```text
models/
├── staging/
│   ├── stg_sales__customers.sql
│   ├── stg_sales__customers.yml
│
├── marts/
│   ├── dim_customer.sql
│   ├── dim_customer.yml
```

The YAML file typically has the same name as the model it documents.

Inside the YAML file you can define:
- descriptions
- tests
- metadata (meta)
- model configuration (config)

Example:

```yaml
models:
  - name: dim_customer
    description: Customer dimension.

    columns:
      - name: customer_id
        description: Unique customer identifier.
      - name: city
        description: Customer city.
```

---

## 🔹 Using `meta`

Example:

```yaml
models:
  - name: dim_customer
    meta:
      owner: Analytics Team
      contact: data-team@company.com
      business_domain: Sales
```

Common uses:
- Owner
- Contact
- Team
- Business domain
- Slack channel
- Jira ticket

---

## 🔹 Persisting Documentation to the Warehouse

Enable `persist_docs` to write model and column descriptions into the warehouse (when supported).

```yaml
models:
  my_project:
    +persist_docs:
      relation: true
      columns: true
```

---

## 🔹 Generating Documentation

```bash
dbtf docs generate
```

Creates three files in the `target/` folder:
- `manifest.json`
- `catalog.json`
- `index.html`

### manifest.json vs catalog.json

The difference is **where each file gets its information**.

| manifest.json | catalog.json |
|---------------|--------------|
| Comes from **your project files** | Comes from **the warehouse** |
| Descriptions, tests, `meta`, `config`, lineage | Column names, data types, row counts, table size |
| Does **not** need a warehouse connection | **Needs** a warehouse connection (reads the information schema) |

`index.html` is the website itself. It reads both JSON files and shows them as the docs site.

> **Important:** The catalog only shows tables that **already exist** in the warehouse. Run `dbtf build` first, then `dbtf docs generate`. Otherwise new or changed models are missing their columns in the docs.

### Unit tests and the catalog

Unit tests don't create tables, so they only appear in `manifest.json`. Adding unit tests later does not change the catalog.

---

## 🔹 Viewing Documentation

```bash
dbtf docs serve
```

Starts a small local web server and opens the docs site with lineage, models, columns, sources, snapshots, seeds and metadata.

If the browser doesn't open by itself, copy the address from the terminal (for example `http://127.0.0.1:8580`) and paste it into the browser. Use `http`, not `https`.

> **Note:** `docs generate` only writes the files. It never shows the `127.0.0.1` address. The address comes from `docs serve`.

### Why `docs serve` and not just opening `index.html`?

If you double-click `index.html`, the browser usually blocks it from loading the two JSON files from your disk, so the page is blank or broken.

`docs serve` gets around this by serving the files from a real (local) web server.

The `127.0.0.1` link only works on your own machine.

---

## 🔹 Publishing Documentation (GitHub Pages)

To share the docs, host the files on a static web server. **GitHub Pages** is a free option for a GitHub repo.

**Simple way** (no warehouse needed):
1. Copy `index.html`, `manifest.json` and `catalog.json` into a folder in the repo (for example `docs/`).
2. In the repo settings, point GitHub Pages at that folder.
3. Add the Pages link to the README.

**Automatic way:**
A GitHub Action runs `dbtf docs generate` and publishes the result on every change. This needs a warehouse connection in CI.

> **Important:** Don't publish the whole `target/` folder. It also contains compiled SQL (with real database and schema names) and stored test failures (real data rows). Publish only the three docs files.

> **Tip:** Back up the three docs files. If the warehouse is gone (for example a trial account ends), you can't regenerate `catalog.json` until the data is restored.

---

## 🔹 dbt Fusion Notes

- Fusion's docs site looks different from classic dbt docs: column data types and row counts are not shown on the model pages.
- The `docs generate` output shows **"reading info schema"**. That's the step that builds the catalog from the warehouse.
- The docs list unit tests (the Tests count goes up), but Fusion's viewer can't open a detail page for them yet.

---

## 🔹 dbt Platform Catalog

The dbt Platform provides **Catalog**, an enhanced documentation experience with richer search, navigation, governance and collaboration features.

---

## 🔹 Best Practices

- Create one YAML file per model (or folder).
- Keep the YAML filename the same as the model name.
- Document every model.
- Document important columns.
- Use `meta` for ownership and governance.
- Enable `persist_docs` when supported.
- Keep documentation up to date.
- Run `dbtf build` before `dbtf docs generate` so the catalog is complete.
- Publish only the three docs files, never the whole `target/` folder.

---

## 🔹 Summary

- Documentation is written in YAML files.
- Typically create one YAML file per model.
- Use `description` for models and columns.
- Use `meta` for custom metadata.
- Enable `persist_docs` to write descriptions to the warehouse.
- Generate docs with `dbtf docs generate`.
- `manifest.json` comes from the project; `catalog.json` comes from the warehouse.
- View docs with `dbtf docs serve`.
- Share docs by hosting the three files, for example on GitHub Pages.
- dbt Platform Catalog provides a richer documentation experience.
