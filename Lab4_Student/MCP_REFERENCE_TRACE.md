# MCP reference trace — actual protocol test

**Reference evidence, not your own assistant run.** Generated from the supplied
course server using the official MCP Python SDK 1.22.0, stdio transport.
No AI agent was involved. Use it for the reference path in Step 4, and say
that you used it; do not present it as your own run.

## 1. Initialize and discover

Server: `OPIM5515 Fictional Sales — read only`. Client: the SDK `ClientSession` test harness.
Negotiated protocol: `2025-06-18`.
Discovered tools: `list_sales_datasets`, `preview_sales`.
Both describe read-only, non-destructive, idempotent, closed-world operations.
Those annotations are hints; inspect the server implementation for enforcement.

## 2. Read the manifest

Tool: `list_sales_datasets`; arguments: `{}`.

```json
{
  "datasets": [
    {
      "period": "H1",
      "filename": "Q1Q2_sales_raw.csv",
      "raw_rows": 1040,
      "sha256": "6017cf07e9e37baa41055c47d476e12efa94b1f650b7ca37acaa17891bca12b0",
      "status": "fictional, raw and unvalidated"
    },
    {
      "period": "H2",
      "filename": "Q3Q4_sales_raw.csv",
      "raw_rows": 923,
      "sha256": "904a2869c4e84e124b28ef4b423db86c0a61dd58d5077a14a4ddfbb9f1ef3a17",
      "status": "fictional, raw and unvalidated"
    }
  ],
  "scope": "two bundled fictional files only; read only"
}
```

These are raw-file inventory counts, not validated business results.

## 3. Read a small raw preview

Tool: `preview_sales`; arguments: `{"period":"H1","rows":3}`.

```json
{
  "filename": "Q1Q2_sales_raw.csv",
  "period": "H1",
  "raw_rows": 1040,
  "sha256": "6017cf07e9e37baa41055c47d476e12efa94b1f650b7ca37acaa17891bca12b0",
  "preview": [
    {
      "transaction_id": "T100676",
      "date": "2025-01-15",
      "region": "East",
      "store_id": "301",
      "product_category": "Outerwear",
      "units": "9",
      "unit_price": "177.78",
      "revenue": "1440.02"
    },
    {
      "transaction_id": "T100730",
      "date": "02/26/2025",
      "region": "West",
      "store_id": "401",
      "product_category": "Apparel",
      "units": "4",
      "unit_price": "31.26",
      "revenue": "125.04"
    },
    {
      "transaction_id": "T100838",
      "date": "11-Mar-2025",
      "region": "SOUTH",
      "store_id": "202",
      "product_category": "Equipment",
      "units": "9",
      "unit_price": "54.68",
      "revenue": "492.12"
    }
  ],
  "warning": "Raw unvalidated preview only; use the complete project CSV for analysis."
}
```

The warning matters: three rows are not the full 1,040-row file.
Your skills use the complete project CSV files, not this preview.

## 4. Scope rejection

`preview_sales({"period":"../../private","rows":3})` returned a tool error:
the period must be H1 or H2; no arbitrary path is accepted.
`preview_sales({"period":"H1","rows":100})` returned a tool error:
the preview is limited to 1–5 rows. These were real tested rejections.

## 5. Close the protocol session

The client session was closed. A new `list_sales_datasets` call failed.
This tests a closed protocol connection, not a particular host UI toggle.
The previously printed manifest/preview remained in this record; closing
a connection does not erase data already retrieved.

## Your comparison

The skills supply procedures and handoff rules. MCP exposes tools and
their schemas/results. The fixed allowlist, input validation and absence
of write operations constrain this server; text descriptions alone do not.
Other tools in an assistant may have separate, broader access.
