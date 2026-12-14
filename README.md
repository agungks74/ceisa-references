# CEISA References

Runtime master data for the ANC frontend.

## Files

- `manifest.json` lists the available reference datasets and their version.
- Each `*.json` file contains records with `code`, `name`, optional `documentCode`, and `isActive`.
- `negara-valuta.json` is a many-to-many relationship dataset with `countryCode`, `currencyCode`, and `isActive`. It maps current country/area codes to their current currencies; historic codes and areas without a universal currency are not mapped.
- `kantor.json`, `jenis-identitas.json`, and `fasilitas-ppn.json` migrate the existing BC 4.0 frontend options. They contain only the options previously present in the application, not a complete official reference list.

## HS Code BTKI 2022

`hs-code.json` contains all 11,552 eight-digit codes from the `HS_Master` sheet of `HS_Code_BTKI_2022.xlsx`. Codes remain strings, including their leading zeros.

Fields preserve the source data: `code`, `name` (original Indonesian description), `descriptionEn`, `contextId`, `contextEn`, `formattedCode`, `chapter`, `heading`, `subheading`, `importDutyText`, `sourcePage`, `reviewNote`, `sequence`, and `isActive`. Where available, `unit`, `bmRateText`, `ppnRateText`, and `pphRateText` hold supplementary values from the user-supplied BC 4.0 workbook, matched by HS code. Rates are stored as text.

For search and display, use `contextId` alongside `code`: many original descriptions are only "Lain-lain" or "Bibit" and require their parent context.

Source: the supplied workbook's extraction of PMK 26/PMK.010/2022, Lampiran III, PDF pages 230–673. The workbook reports OCR spelling errors and unresolved tariff reviews. Duty values are preserved as text without interpretation. `isActive: true` means enabled in this dataset, not verification of current regulatory validity. Subsequent regulatory amendments are not included.

The supplementary workbook data was merged only for HS codes present in the master. The existing `importDutyText` from BTKI 2022 was preserved. Workbook BM values that agreed across matching rows are stored in `bmRateText`; code `83021000` is omitted from that field because the workbook lists conflicting BM values (15% and 5%). The workbook does not state an effective date for these supplementary rates. Rows without an HS code could not be matched and were not added.

## Publishing with GitHub Pages

Enable GitHub Pages from the `main` branch and the repository root. The frontend should use:

```env
VITE_MASTER_DATA_URL=https://agungks74.github.io/ceisa-references
```

After changing a dataset, update `manifest.json`'s `version`, commit, and push. Keep old codes as inactive instead of deleting them when historical documents may still reference them.

This repository contains public reference data only. Do not add credentials, API keys, or company-sensitive data.

## Country and currency relationship

`negara-valuta.json` follows the country/area and currency mapping published by [IBAN.com](https://www.iban.com/currency-codes), updated July 30, 2026. It includes multiple currency rows where the source lists more than one currency. Kosovo (`XZ`) is mapped to EUR based on the [European Commission's euro reference](https://economy-finance.ec.europa.eu/euro/use-euro/euro-outside-euro-area_en), because it is not listed on the IBAN page. Currency codes needed by this mapping but absent from the original CEISA list were added to `valuta.json`; existing entries were preserved. Historical country codes and areas without a universal currency are not mapped.
