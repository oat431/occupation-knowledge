---
title: "Migration Plan: Occupation Knowledge"
tags:
  - occupation
  - migration
  - plan
created: 2026-12-03
---

# Migration Plan: Occupation Knowledge

> **Goal:** merge three career and work collections from three vaults into this one, organised by the 13 lineages of work.
> **Method:** copy first, verify, and only then remove the originals. At every phase the old vaults keep working.
> **Out of scope:** `interview-preparation` (private repo), `sre-knowledge` (in progress), `general-knowledge/work-careers-technology` (part of the Thai school-subject set), and the ikigai work (a later goal).

## Decisions

| # | Decision |
|---|---|
| D1 | Vault name `occupation-knowledge`, at `F:\obsidian_note\occupation-knowledge`, on branch `main`, public domain (Unlicense) like the source vaults. |
| D2 | `README.md` is the occupation overview. |
| D3 | `00_OCCUPATION/` holds the work series (01–12) plus its two overviews. |
| D4 | The 13 lineages are the top-level spine: `01_GROWER_AND_HERDER/` … `13_SCRIBE_AND_RECORD_KEEPER/`. Each holds its tree note and its occupations. |
| D5 | An occupation lives under its **primary parent** lineage. Other parents' tree notes link to it. |
| D6 | Each occupation folder has `00_overview.md`, `01_guide.md` (how to get in) and `01_path.md` (how to grow). Guide and path are separate notes. |
| D7 | Links to notes that stay in other vaults become **GitHub URL** links: `[Text](https://github.com/oat431/<repo>/blob/main/<url-encoded path>)`. |
| D8 | Migration doesn't add new content. Missing halves get a stub marked "to write". The writing happens in Phase 4. |

## Mapping

### Work series (`oralita_md/personal/work/`)

| Source | Destination |
|---|---|
| `00_work-overview.md`, `01_…` – `12_…` | `00_OCCUPATION/` (same filenames) |
| `lineage-of-work/00_lineage-of-work-overview.md` | `00_OCCUPATION/00_lineage-of-work-overview.md` |
| `lineage-of-work/NN_<name>.md` | `NN_<LINEAGE>/NN_<name>.md` (filename kept) |

### Occupation guides (`general-knowledge/career/`)

| Source folder | Destination | Also linked from |
|---|---|---|
| `agriculture/` | `01_GROWER_AND_HERDER/agriculture/` | — |
| `engineer/` | `03_MAKER/engineer/` | `04_BUILDER` (civil engineering) |
| `nurse/` | `07_HEALER/nurse/` | `08_CARER_AND_SERVANT` |
| `psychologist/` | `07_HEALER/psychologist/` | — |
| `3d_animator/` | `09_PERFORMER_AND_ARTIST/3d_animator/` | — |
| `lawyer/` | `11_RULER_AND_STEWARD/lawyer/` | — |
| `teacher/` | `12_PRIEST_AND_SCHOLAR/teacher/` | — |
| `accountant/` | `13_SCRIBE_AND_RECORD_KEEPER/accountant/` | `10_MERCHANT` |

Inside each occupation folder:

| Source file | Destination |
|---|---|
| `<Name> - Overview.md` | `00_overview.md` |
| `00_University_Guide_and_Career_Paths.md` | split at the "Career Paths" heading: the career-paths section goes to `01_path.md`, everything else (university guide, licensing, terminology, "is it right for you") goes to `01_guide.md`. Both keep the Related Notes section. |
| numbered study notes, `source.md`, course files | same filenames |
| `3d_animator/` (no university guide) | `01_guide.md` and `01_path.md` created as stubs |

### Software engineering career map (`swe-knowledge/career-path/`)

| Source | Destination |
|---|---|
| `00_Career_Path_Overview.md` | `13_SCRIBE_AND_RECORD_KEEPER/software_engineer/01_path.md` |
| `audit.md` | `…/software_engineer/audit.md` |
| `01_Software_Engineer/` … `19_Forward_Deployed_Engineer/` | `…/software_engineer/` (same folder names) |
| (none) | `…/software_engineer/00_overview.md` and `01_guide.md` as stubs |

## Link rules

1. **Inside the vault:** keep wikilinks. Rewrite `[[career-path/…]]` to `[[13_SCRIBE_AND_RECORD_KEEPER/software_engineer/…]]` (about 6,000 links). Rewrite links to renamed files (`[[Lawyer - Overview]]` → `[[lawyer/00_overview|Lawyer]]`, and the same for guide and path). Keep the original display text as the alias.
2. **To other vaults:** rewrite to GitHub URLs (D7). Measured on 2026-12-03:

   | Source | Outbound links | Distinct targets | Files |
   |---|---|---|---|
   | `career-path` | 1,056 | 145 | 354 |
   | `work` | 197 | 30 | 24 |
   | `general-knowledge/career` | 6 | 4 | 7 |

   Heading anchors become GitHub heading slugs. Embeds (`![[…]]`) of external notes become ordinary links.
3. **Already broken links** (10 in `general-knowledge/career`, 23 in `career-path`) are left as they are and listed in the Phase 2 report.
4. **Links back into the moved folders** (28 notes in `swe-knowledge`, none in `oralita_md` or `general-knowledge`) are rewritten in Phase 3, not before, because the originals still exist until then.

## Phases

### Phase 1: Create the vault ✅ (2026-12-03)

- [x] Folder, `git init` on `main`, `.gitignore` (`.obsidian`, `.vscode`, `.DS_Store`)
- [x] `.obsidian` set up: Blue Topaz theme, obsidian-git plugin
- [x] `LICENSE` (Unlicense), `README.md`, this plan
- [x] `00_OCCUPATION/` and the 13 lineage folders (`.gitkeep` placeholders)
- [ ] First commit
- [ ] GitHub repo `oat431/occupation-knowledge` (public): Panomete creates it, or approves it first

### Phase 2: Migrate by copying

- [ ] Copy the files per the mapping. The originals stay untouched.
- [ ] Rename the overview, guide and path files, and split the 7 university guides.
- [ ] Create the stubs (D8).
- [ ] Rewrite links per the link rules, with a script that writes a report: links changed per file, external targets, and anything it could not resolve.
- [ ] Link check: no broken links except those already broken in the sources.
- [ ] Open the vault in Obsidian, spot-check the graph and a few notes from each source.
- [ ] Update `README.md` (status line, note counts), remove the `.gitkeep` files from folders that now have notes, commit.

### Phase 2b: Relocate the Hermes references

- [ ] Scan `hermes_config_backup` (known: 151 lines in 53 files, including 9 SOUL files) and the live config at `%LOCALAPPDATA%\hermes`.
- [ ] Rewrite the paths to the new locations. SOUL files and profile configs change only after Panomete approves the exact diff.

### Phase 3: Remove the originals

- [ ] Confirm Phase 2 and 2b are done and verified.
- [ ] Rewrite the 28 links in `swe-knowledge` that point into `career-path` to GitHub URLs into this vault.
- [ ] Update the source vaults' READMEs and indexes (for example, the `career-path` row in the `swe-knowledge` README).
- [ ] Delete `swe-knowledge/career-path/`, `general-knowledge/career/` and `oralita_md/personal/work/`, after confirming each deletion. One commit per source repo.

### Phase 4: Write (after migration)

- [ ] `software_engineer/00_overview.md` and `01_guide.md` (Thai CS/SE degree, TCAS)
- [ ] `3d_animator/01_guide.md` and `01_path.md`
- [ ] Cross-links from secondary parents (04 → engineer, 08 → nurse, 10 → accountant)
- [ ] Occupations for the empty lineages, when a real question appears
- [ ] Ikigai: the later goal
