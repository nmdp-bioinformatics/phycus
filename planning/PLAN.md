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
- Nomenclature version: IPD-IMGT/HLA 3.57.0 confirmed by the user (2026-12-14).
- Resolution: `g` for all loci confirmed by the user (2026-12-14).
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

## Zenodo community (Milestone 4 input, 2026-12-14)

Public API lookup found three candidate communities. The slug is configuration, not code.

**Decision (user, 2026-12-14, supersedes the earlier `immunomath` choice): SIP is the sole community.** Name: Society for Immune Polymorphism. Slug `sip`. UUID `5e36a46f-682c-4a37-bef9-e8104c9be3c9`. URL https://zenodo.org/communities/sip. The `immunomath` and `phycus` communities are redundant and the user will remove them manually. No community is created or deleted programmatically. All NMDP frequency datasets are submitted to `sip`. PHYCUS stays an HFX-aware discovery and indexing service, independent of the Zenodo community structure. The community identifier remains a configuration value so other organizations can use their own.

| Slug | UUID | Title | Type | Created (UTC) |
|---|---|---|---|---|
| `immunomath` | `f1058f69-e615-48c0-bdf2-5351de6cedbd` | "Society for Immune Polymoriphism" (sic) | none | 2026-12-14 15:12 |
| `sip` | `5e36a46f-682c-4a37-bef9-e8104c9be3c9` | Society for Immune Polymorphism | organization | 2026-08-24 |
| `phycus` | `1b7bc4f2-581f-4521-b8d8-fc7db25bcedb` | PHYCUS | project | 2026-04-21 |

All three are public, with `record_submission_policy: open` (any Zenodo user may submit), `review_policy: closed` (a curator must accept every submission) and `member_policy: closed`. None has records yet. Ownership and permissions are not visible without an authenticated token.

Requirements recorded from the user:

- Use an existing community. Never create one. The slug (and optionally UUID) is configurable, and the pipeline may also run with no community.
- Datasets are Zenodo dataset records, independent of GitHub software releases.
- A record counts as published only after community acceptance and publication are verified.
- NMDP and the paper authors stay as producers and creators. SIP is the curator.
- Contributors use their own Zenodo accounts and token. No dependence on the `immunomath` account anywhere in the generic tools.
- Explicit user approval is required before production publication, including any community acceptance that publishes automatically.
- PHYCUS site links to the SIP community. Contributor docs explain submission to it. Evaluate the same link and instructions for the `hfx` and `hfx-tools` READMEs.

### Zenodo authentication check (2026-12-14, read-only requests)

`ZENODO_TOKEN` is supplied through the environment (from the macOS Keychain) and sent only in the `Authorization: Bearer` header. It is never logged, put in URLs, or committed.

| Request (GET, production `https://zenodo.org/api`) | Result |
|---|---|
| `/deposit/depositions?size=1` | 200, the account has no depositions |
| `/user/records?size=1` | 200, 0 records |
| `/communities/sip` | 200, UUID matches `5e36a46f-682c-4a37-bef9-e8104c9be3c9` |
| `/user/communities` | 200, lists `sip`, so the account is a member |
| `/communities/sip/members` and `/members/public` | 400 validation error (request parameters not worked out) |
| `/communities/sip/requests?size=1` | 403 permission denied |

Not yet verified: the token's scopes (whether it includes `deposit:write` and `deposit:actions`; this cannot be tested without a write) and the account's role in `sip`. The community links include `rename`, `invitations` and `settings_html`, which suggests an elevated role, but the 403 on `requests` means curation through this token is unconfirmed. Treat both as open until checked on the Zenodo sandbox or with the community owner.

Sandbox (`https://sandbox.zenodo.org/api`), read-only check, 2026-12-14: `/deposit/depositions`, `/user/records` and `/user/communities` all return 200. The account has no depositions, records or communities. The sandbox has no `sip` community, so community submission can only be tested there if a sandbox community is created by hand. Write scopes are still untested until the first sandbox draft.

Sandbox community for pipeline testing: slug `sip-sandbox`, UUID `d7fc3e77-96c8-42f5-8398-a2b51ba52165`, created 2026-12-14 from the user's account, which is listed as a member. Policies match production (`record_submission_policy: open`, `review_policy: closed`, `member_policy: closed`). `GET /communities/sip-sandbox/requests` returns 403 even for the account that created the community, so the same 403 on production `sip` does not show a missing curator role. The curation endpoints (requests and review actions) must be tested on the sandbox before the pipeline relies on them. The title contains a typo ("Polymorpism").

## Zenodo pipeline findings (Milestone 4, sandbox, 2026-12-14)

Tested the whole workflow on sandbox.zenodo.org with synthetic files and the community `sip-sandbox` (record 660877, safe to ignore). Production Zenodo was not touched.

- Through the deposit API, publishing is immediate. The record is public and has a DOI as soon as the draft is published. The `community-inclusion` request stays `submitted` until a curator accepts it. The web form behaves differently. So approval has to gate `publish`, and a release is only complete once the request is accepted and the record lists the community.
- The API can list inclusion requests (`GET /requests`) and accept them (`POST /requests/{id}/actions/accept`) for an account with the right community role. Whether the production `sip` role allows this is untested. If the API refuses, accept in the community Requests page.
- Server-side MD5 on upload matches local MD5. Anonymous downloads of the published files match the SHA-256 and MD5 in the manifest. File URLs are `https://<host>/api/records/<record id>/files/<name>/content`, and the record id belongs to one version.
- The sandbox reserves a `10.5281` DOI but mints `10.5072`. The tool records the difference. On production they should match.
- Default limits are 100 files and 50 GB per record. The planned release is about 31 files and about 0.86 GB.
- Tool: `hfx-zenodo` (hfx-tools PR #11), docs in `docs/zenodo-publishing.md`.

Still to do before a production release: README and data dictionary files for the record, the `Count` column decision, creators and ORCIDs, new record versus new version of 17966993, and your approval of the reviewed fingerprint.

## Decisions from the user (2026-12-14)

1. Role in the `sip` community: owner (account `martinmaiers`). The `sip` account is also an owner. Accepting the community request through the API may be tried, but only after a separate approval.
2. README and data dictionary: draft all of it (A). The full file list is in `zenodo-release.nmdp-9loc.json`. A `provenance.csv` was added to record how each released file relates to its source.
3. The `Count` column is removed from the released CSV files. The new files keep the `Haplo` and `Freq` text exactly as written, with the same row order and line endings. Each file is read back and compared with its source row by row. The source files are not modified. HFX needs only `Haplo` and `Freq`, so the HFX header mapping is unchanged.
4. Creators: the seven on record 17966993, in that order, with the user's ORCID 0000-0002-0198-2064. No affiliations were supplied, so none are set. Record 17966993 is the one cited in the paper. The other trimmed record is not referenced anywhere.
5. The untrimmed data are a separate Zenodo record.
6. Stop for the user's review before even the private draft upload. The user is the only reviewer for now.

Files: `release-prep.nmdp-9loc.json` (release text and QC settings for `hfx-prepare-release`) and `zenodo-release.nmdp-9loc.json` (record metadata for `hfx-zenodo`). Neither contains credentials or local paths.

## Production draft (2026-12-14, private, not published)

With the user's approval, a private draft of the untrimmed release was created on production Zenodo and the 33 files were uploaded: deposition 25205224, reserved DOI 10.5281/zenodo.25205224, community `sip`. `hfx-zenodo review` reported that the draft matches the local release (checksums, sizes and metadata). The draft is `unsubmitted`: not public, no DOI minted. Publishing and community acceptance still need the user's separate approvals.

The first upload attempt hit a fixed 60 s timeout on the 47 MB AAFA file, although Zenodo finished the upload. The tool now scales upload timeouts with file size (hfx-tools PR #11). If any file in the release directory changes, re-run `upload` and `review` and approve the new fingerprint. The release contact email was added to the README at the user's request.

## Published (2026-12-14, with the user's approval)

The record was published on production Zenodo: record 25205224, version DOI 10.5281/zenodo.25205224, concept DOI 10.5281/zenodo.25205223, https://zenodo.org/records/25205224. The approval fingerprint equalled the one shown at review, so the files and metadata were exactly those reviewed. Anonymous downloads of `ALANAM.freqs.gz` and `README.md` match the local files.

The community inclusion request for `sip` is `submitted` and not yet accepted. The record is public but not listed in the community, so this release is not complete. Accepting it needs the user's separate approval. File URLs for the HFX files are `https://zenodo.org/api/records/25205224/files/<name>/content` (version-specific).

## Community acceptance (2026-12-14)

`sip` accepted the inclusion request. `hfx-zenodo community-status --require-complete` reports `complete: true` and the record appears in the public `sip` listing. The release manifest (record id, version and concept DOI, 33 file URLs with MD5 and SHA-256, all matching the local files) was written with `hfx-zenodo manifest`. Milestone 4 is complete. The manifest is public information and will be added to the repository with the HFX files in Milestone 5.
