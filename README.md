# Structured Data — *Unwinding the Award: Post-Award Rejections, Relational Contracting, and Exit Incentives in Digital Public Procurement*

This repository hosts the **structured administrative datasets** (data only; no analysis scripts, raw PDFs, or raw extracted PDF text) accompanying the submission of:

> **Unwinding the Award: Post-Award Rejections, Relational Contracting, and Exit Incentives in Digital Public Procurement**  
> Utkirbek Azimov (Termez State University) — *Economics of Transition and Institutional Change* (`v1.7`, December 2026)

## Download

Download the archive from the **[Latest Release (`v1.7-data`)](../../releases/tag/v1.7-data)**: `n5_etic_v1.7_structured_data.zip`.

## Contents of `n5_etic_v1.7_structured_data.zip`

All primary records are publicly accessible administrative procurement records published without login on Uzbekistan's national electronic procurement portals (`https://etender.uzex.uz` and `https://xarid.uzex.uz`).

| File | Rows / Records | Format | Description |
|---|---:|---|---|
| `data/etender_deals.parquet` | 162,152 × 54 cols | Parquet | Primary `etender.uzex.uz` tender and selection transaction dataset (2022–2026). |
| `data/xarid_deals.parquet` | 226,137 × 43 cols | Parquet | Companion `xarid.uzex.uz` transaction dataset used for cross-portal checks. |
| `data/buyer_rej_classified_3803.parquet` | 3,803 × 45 cols | Parquet | Classified universe of all 3,803 buyer-rejection records (2023–2026), including `text_source`, `fine_cat`, and `broad_cat`. |
| `data/audit_coded_80_labels.json` | 80 records | JSON | Hand-coded 80-file stratified audit metadata, `audit_code`, and `audit_note` (raw PDF text omitted). |
| `data/pledge_meta_120.json` | 120 records | JSON | Bid-security / pledge metadata for 120 sampled exit records. |

## Notes on Scope & Privacy

- **Structured tables only:** Raw rejection-protocol PDFs (`~2.9 GB`) and raw extracted/OCR'd PDF text dumps are omitted from this public release; original public document paths are retained in `rej_file_path` so records can be retrieved directly from `etender.uzex.uz`.
- **Minor contact redaction:** Two free-text contact phone strings appearing in `financing_source` in `buyer_rej_classified_3803.parquet` were replaced with `[REDACTED CONTACT]`. No other fields were modified. Both `beneficiary` and `founder` columns are completely empty in the source exports.
- **Scripts:** This initial release contains data files only. Replication scripts and a full archival release (e.g., via Zenodo DOI) will follow in a subsequent update.
