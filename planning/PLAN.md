# PHYCUS FAIR publication pipeline: Milestone 0 findings and plan

Status: Milestone 0 (discovery). Nothing has been uploaded or published.
Machine-readable file inventory: `inventory.json` (preliminary; full QC is Milestone 3).

## Development bases

| Repository | Branch | Commit |
|---|---|---|
| phycus | main | `e34a714` |
| hfx (spec) | main | `a434a21` (schema 0.1.1) |
| hfx-tools | feature/reduce-loci | `0462e8f` (main is `fb0be8c`) |

## Source data (user-designated untrimmed set)

- 26 files, one population per file, `<CODE>.freqs.gz`, 858,644,382 bytes compressed, 42,508,890 records in total.
- Header `Haplo,Count,Freq`. Every haplotype has 9 `~`-separated positions:
  `A~C~B~DRB3/4/5~DRB1~DQA1~DQB1~DPA1~DPB1`. DRB3/4/5 occupies one position.
- Each file sums to 1.000000 and its smallest frequency is about 1e-45, consistent with untrimmed data. Full numbers are in `inventory.json`.
- Population codes: AAFA AFA AFB AINDI AISC ALANAM AMIND API CARB CARHIS CARIBI CAU EURCAU FILII HAWI HIS JAPI KORI MENAFC MSWHIS NAM NCHI SCAHIS SCAMB SCSEAI VIET.
  Five are broad groups (AFA, API, CAU, HIS, NAM) and 21 are detailed populations (the Gragert 2026 Table 1 list, which includes VIET). This inventory is derived from the files, not assumed.
- Layout: single population, long format, one multilocus (9-position) frequency set per file. No wide or multi-population files, so the current HFX schema can represent each file unambiguously.

## Existing Zenodo records (verified via the Zenodo API)

| Record | DOI | Title | Version | License | Files |
|---|---|---|---|---|---|
| 17966993 | 10.5281/zenodo.17966993 | Classical HLA Allele and Haplotype Frequency Estimates in US Populations | 1.0.0 | CC BY-NC-ND 4.0 | 25 xlsx, 570.6 MB |
| 19379479 | 10.5281/zenodo.19379479 | Nine-Locus HLA ... Frequency Estimates ... trimmed for spreadsheet files | none | CC BY-NC-ND 4.0 | 24 xlsx, 0.2 MB |
| 4474442 | 10.5281/zenodo.4474442 | NMDP 7-locus haplotype frequencies trimmed | 1.0 | CC BY-NC-ND 4.0 | 1 tar.gz |

None of the three is the untrimmed gzipped CSV set. They are trimmed or spreadsheet-format releases and are candidates for "related trimmed dataset" links. None is in a Zenodo community.

## Findings that affect the design

1. **Existing local HFX bundles embed the data.** `HF/HFX/9loc/*.hfx` each contain a full CSV (AAFA: 339 MB), so they cannot go in Git. Milestone 2 must add remote-location packing.
2. **hfx-tools gaps confirmed in code.**
   - `pack.py` raises for http(s) `frequencyLocation`.
   - `io.py` loader raises "not supported in MVP" for http.
   - Validation checks required fields but not the full JSON Schema.
3. **Header mapping direction.** Existing bundles use `frequencyFileHeader: {"Haplo": "haplotype", "Freq": "frequency"}` (original column to canonical). This matches `io.py`. The `Count` column is not mapped, and the schema does not obviously allow counts. This needs a decision (see questions).
4. **PHYCUS parser mismatches the 0.1.1 schema.**
   - `subdivision` is treated as a list of strings, but the schema defines objects with `name`.
   - It has no schema validation, no `hfxID`, license, location or DOI handling, and no de-duplication.
   - It silently skips only files whose names start with `invalid-`.
   - Submissions hold `test.hfx`, `test2.hfx` and an invalid fixture, which must not reach production.
5. **CI commits `docs/index.html` to main** with `contents: write`. This is replaced in Milestone 8.
6. **No tests exist in phycus.**
7. **`pyproject.toml` pins hfx-tools to `immunomath/hfx-tools@main`.** This needs to be reviewed once the HFX-tools PR lands.
8. **Schema.** `hfxID` is a free-form URI. `producer.publication` has only `doi` and `year`, so the data DOI needs a PHYCUS sidecar, as planned. `producer` is `additionalProperties: false` and requires name, organisation and email.

## Metadata needing human confirmation

- ~~Release license for the untrimmed data~~ Confirmed by the user on 2026-12-14: CC BY-NC-ND 4.0 (SPDX `CC-BY-NC-ND-4.0`). The existing bundles carry an NMDP ownership statement, which still needs confirming for this release.
- Whether `Count` (an estimated, fractional haplotype count) should be dropped from the HFX view, kept only in the original file, or described in the data dictionary.
- Nomenclature version. Existing bundles say IPD-IMGT/HLA 3.57.0 but I have not verified this against study documentation.
- Resolution: existing bundles use `g` for all loci. The paper says ARD-reduced via py-ard, so confirm `g` vs `ARD`-equivalent labelling.
- Cohort sizes: supplied by the user from the paper (2026-12-14) in `populations.csv` (26 populations, with the source table number for each). The 5 broad-group sizes exceed the sums of their detailed populations; treat broad and detailed groups as overlapping and never add them together.
- Creators, affiliations, ORCIDs, release date and version, and abstract text for the Zenodo record.
- Zenodo community (none exists on the three records) and whether this should be a new record or a new version of 17966993.
- Producer identity and email to publish in HFX (existing bundles name an individual).
- Whether the set intended for release should be 9loc only, or also 6loc, 4loc and others.

## Plan

| Milestone | Repo / branch | Key output |
|---|---|---|
| 1 Metadata config | hfx-tools | release config and population table schema, no data changes |
| 2 HFX-tools remote support | hfx-tools, own PR | remote pack, streaming and cached loader, full schema validation, tests |
| 3 Inventory and QC | hfx-tools | `inventory`, `qc` commands and reports |
| 4 Zenodo pipeline | hfx-tools | dry-run, sandbox, draft, upload and publish stages, resumable state |
| 5 HFX generation | phycus | one lightweight HFX per file and a catalog sidecar |
| 6 to 8 PHYCUS model, site, CI | phycus, own PRs | schema-aware parser, `catalog.json`, redesigned site, Pages-artifact deploy |
| 9 Docs | phycus and hfx-tools | worked synthetic example, CLI docs |
| 10 Production | all | needs your approval before any upload or publish |

Approval gates (not crossed yet): uploading real data, publishing a production Zenodo record, license decision, merging upstream PRs.
