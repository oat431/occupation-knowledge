---
title: "Occupation Knowledge"
tags:
  - occupation
  - work
  - career
  - overview
  - index
created: 2026-12-03
---

# Occupation Knowledge

An Obsidian vault about what people do for a living: why humans work, where each kind of job came from, how you get into an occupation, and how you grow once you are in it.

> **Status:** 21 occupations, each with the same four starting notes (since 2026-12-20). `software_engineer` is the one developed beyond them, with 19 role folders. Migrated from other vaults on 2026-12-03.

## Pre-flight: set up `~/knowledge_base`

This repo is part of a series that lives side by side in one folder, `knowledge_base` in your home folder. Notes and agent skills point at each other with paths like `~/knowledge_base/swe-knowledge/…`, so the folder name and the repo names matter.

1. **Create the folder** if you don't have it yet (once per machine):

   ```powershell
   New-Item -ItemType Directory -Force ~\knowledge_base
   ```

   On Linux or macOS: `mkdir -p ~/knowledge_base`
2. **Clone into it.** Keep the default folder names. Clone this repo, plus any others from the series you want:

   ```bash
   cd ~/knowledge_base
   git clone https://github.com/oat431/occupation-knowledge.git
   ```

3. **Open it in Obsidian** as a vault from `~/knowledge_base/occupation-knowledge`.

| Repo | What it holds |
|---|---|
| [swe-knowledge](https://github.com/oat431/swe-knowledge) | Software engineering: SWEBOK v4, six Bodies of Knowledge, ship-day checklists |
| [cs-knowledge](https://github.com/oat431/cs-knowledge) | Computer science body of knowledge |
| [ai-knowledge](https://github.com/oat431/ai-knowledge) | AI engineering |
| [general-knowledge](https://github.com/oat431/general-knowledge) | Thai curriculum ป.1–ม.6, humanities, book notes |
| [occupation-knowledge](https://github.com/oat431/occupation-knowledge) ← this repo | Occupations by lineage of work, including the software engineer career paths |
| [document_template](https://github.com/oat431/document_template) | Document templates for spec-driven development |
| [hermes_config_backup](https://github.com/oat431/hermes_config_backup) | Hermes agent souls, skills and the setup runbook |
| [oralita_md](https://github.com/oat431/oralita_md) | Personal notebook: fitness, home lab, papers, musicals |

`~` is your home folder: `C:\Users\<you>` on Windows, `/home/<you>` on Linux, `/Users/<you>` on macOS. Don't rename the cloned folders: links between repos rely on the names.

## Three lenses, one spine

| Lens | Question | Where it lives |
|---|---|---|
| Work | Why do humans work, how is work mapped, where do new jobs come from? | `00_OCCUPATION/` |
| Guide | How do I get into this occupation? Degree, admission, licensing. | `NN_LINEAGE/<occupation>/00_guide.md` |
| Path | How do I grow inside it? Levels, branches, salaries. | `NN_LINEAGE/<occupation>/00_path.md` |

The spine is the **13 lineages of work**: ancestral kinds of work that already existed when writing began, and that today's jobs descend from. Every occupation in this vault lives under exactly one lineage, its primary parent. Its other parents link to it from their own tree notes.

## The 13 lineages

Ordered from work on **things**, through work on **people**, to work on **data**.

| # | Lineage | Works on | Occupations in this vault |
|---|---|---|---|
| 01 | `01_GROWER_AND_HERDER/` | things | agriculture |
| 02 | `02_HUNTER_FISHER_AND_GATHERER/` | things | geologist, park_ranger |
| 03 | `03_MAKER/` | things | engineer |
| 04 | `04_BUILDER/` | things | architect (civil engineering links from 03) |
| 05 | `05_CARRIER/` | things | pilot |
| 06 | `06_WARRIOR_AND_GUARD/` | people | police_officer, soldier |
| 07 | `07_HEALER/` | people | doctor, nurse, psychologist, medical_technologist, physical_therapist |
| 08 | `08_CARER_AND_SERVANT/` | people | chef (nurse links from 07) |
| 09 | `09_PERFORMER_AND_ARTIST/` | people | 3d_animator |
| 10 | `10_MERCHANT/` | people and data | trader (accountant links from 13) |
| 11 | `11_RULER_AND_STEWARD/` | people and data | lawyer, economist |
| 12 | `12_PRIEST_AND_SCHOLAR/` | data | teacher |
| 13 | `13_SCRIBE_AND_RECORD_KEEPER/` | data | accountant, software_engineer |

An empty lineage is an open slot, not a gap: an occupation joins when there is a real reason to write it.

## Folder shape

```
NN_LINEAGE/
├── NN_lineage-name.md        ← the family tree note
└── <occupation>/
    ├── 00_overview.md        ← what the occupation is
    ├── 00_guide.md           ← how to get in
    ├── 00_path.md            ← how to grow inside it
    ├── source.md             ← where every claim comes from, and what is still unchecked
    └── ...                   ← later: numbered study notes, or role folders
```

### Starting a new occupation

Every occupation starts with those four notes and nothing else. Copy the set from `07_HEALER/doctor/`, which is the model.

| Note | Sections |
|---|---|
| `00_overview.md` | What Is This · What the Job Is · Who Is Who · How the Branch Split Off · Who Sets the Rules · How Many Are There · Education Pathway · Key Terminology · Reading Paths · Study Notes (planned) |
| `00_guide.md` | Part A, §1–7: who can enter, schools, admission, cost, the years, the licence or what replaces it, checklist |
| `00_path.md` | Part B, §8–13: whole path, pay, settings, abroad, honest notes, questions to ask |
| `source.md` | Law and licence first, then schools, pay, history, Last Verified, How to verify |

Where an occupation has several doors or no licence, the guide's sections follow the doors instead (chef, police officer, soldier, trader).

- ✅ = page opened and read. 🔎 = seen only in a search summary. An unknown stays written as unknown.
- Go deeper only after the four are solid. `software_engineer` shows how far that can go: role folders, then modules, then topic notes.

## Conventions

- Notes inside the vault link with `[[wikilinks]]`, path-qualified where a filename repeats (`[[lawyer/00_guide|Lawyer guide]]`).
- Notes in other vaults are linked by GitHub URL, for example `https://github.com/oat431/swe-knowledge/blob/main/...`.
- Frontmatter carries `title`, `tags`, and `created: YYYY-MM-DD`.

## Where the notes came from

| Source | Destination | Notes |
|---|---|---:|
| `oralita_md/personal/work/` (01–12 + overview) | `00_OCCUPATION/` | 14 |
| `oralita_md/personal/work/lineage-of-work/` | the 13 lineage folders | 13 |
| `general-knowledge/career/` (8 occupation guides) | `<lineage>/<occupation>/` | 77, cut back to the four starting notes each on 2026-12-20 |
| `swe-knowledge/career-path/` (19 roles) | `13_SCRIBE_AND_RECORD_KEEPER/software_engineer/` | 1,055 |

## License

Public domain, under [The Unlicense](LICENSE).
