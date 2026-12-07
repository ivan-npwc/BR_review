# Branded Steller Sea Lion Crop Archive & Crop Reviewer

**English** | [Русский](README_RU.md)

A photo archive of ~2 million image crops of **individually known (hot-branded) Steller sea lions**
(*Eumetopias jubatus*) photographed by cameras in 2011–2024, together with a single-file
browser program — **Crop Reviewer** — for checking and cleaning it.

The goal of the project is a **clean, expert-verified archive** in which every crop is stored in
the folder of the right animal. Such an archive is training and test data for machine-learning
models (re-identification, brand reading, age and sex estimation). It also yields a reconciled
list of animals that is checked against the branding database.

* Code (this repository): `crop_reviewer.html` — open it in Google Chrome or Microsoft Edge;
  nothing to install.
* Photo archive: ~70 GB in 3 zip files on Google Drive; download link **on request** from
  **ivan@npwc.us** (see [Getting the archive](#3-getting-the-archive)).
* Animal database: `support_base.sqlite`, included in this repository (branding records: sex, age at
  branding, date and site).
* **Review results**: `crop_actions.sqlite`, created by the program **inside the crops folder**
  (marks ☑/🚩 and every change — see [section 10](#10-where-the-review-results-are-saved)).

---

## Contents

1. [Why this archive matters](#1-why-this-archive-matters)
2. [The archive at a glance](#2-the-archive-at-a-glance)
3. [Getting the archive](#3-getting-the-archive)
4. [How the archive is organized](#4-how-the-archive-is-organized)
5. [The animal database](#5-the-animal-database-support_basesqlite)
6. [Why the archive must be reviewed](#6-why-the-archive-must-be-reviewed)
7. [What we get at the end](#7-what-we-get-at-the-end)
8. [Getting started with Crop Reviewer](#8-getting-started-with-crop-reviewer)
9. [Reviewing: step by step](#9-reviewing-step-by-step)
10. [Where the review results are saved](#10-where-the-review-results-are-saved)
11. [Review rules](#11-review-rules-recommended)
12. [Program reference](#12-program-reference)
13. [Working as a team](#13-working-as-a-team)
14. [Files and tables (technical reference)](#14-files-and-tables-technical-reference)
15. [Using the clean archive for machine learning](#15-using-the-clean-archive-for-machine-learning)
16. [Troubleshooting](#16-troubleshooting)
17. [License, citation, contact](#17-license-citation-contact)
18. [References](#18-references)

---

## 1. Why this archive matters

**Known individuals, known age, known sex.** The animals were marked in the long-term Steller sea
lion branding program on rookeries of the Russian Far East. Pups were hot-iron branded with a unique
alphanumeric brand at the age of two to five weeks. Branding began in 1989 and was carried out on
all six study rookeries from 1996 [4]. The program is headed by **V. N. Burkanov**.
Almost every animal in the archive was branded as a pup (2,903 of the 2,910 animals found in
the database). The branding record tells its sex, its
exact year of birth and its natal rookery. Every crop has a date in its file name. So for every
crop of such an animal we know **who** it is, **how old** it was (0 to 29 years in this archive),
**its sex**, **where it was born**, and **when and on which camera** it was photographed.

**Long-term histories.** 577 animals were photographed in 5 or more different years, some in 12.
The archive follows the same individuals as they grow from juveniles into adults. This change of
appearance is exactly what re-identification models find hardest.

**Scale.** Open photo-identification datasets of seals are small. SealID (Saimaa ringed seal) has
57 individuals [1]. SealNet (harbor seal faces) was trained on 1,752 images of 408 individuals [2].
Public Steller sea lion brand data are **tables** of branding and resighting records, not images,
and they cover Alaska only [3]. This archive has about **2 million crops of 2,916 individuals**,
most of them branded as pups on Russian rookeries, all linked to a branding database. To our
knowledge, no other image archive of individually known pinnipeds comes close in size, number of
known-age animals and time depth.

**Why biologists need it.** Brand resightings are the basis of the population studies of Steller
sea lions: survival, recruitment, age at first breeding, natal dispersal, site fidelity.
Cameras now take far more photos than people can read. Models trained on a **verified** archive
can find and read brands in new camera data automatically and leave people to check the uncertain
cases. A model can only be as good as its training labels — hence this project.

## 2. The archive at a glance

Numbers as of **6 December 2026, before the review**. They will change as crops are moved or removed.

| | |
|---|---|
| Crops | **1,989,298** (JPEG, ~35 KB each on average, ~70 GB in total) |
| Animal folders with crops | **2,916** |
| … found in the animal database | 2,910 (1,663 females, 1,246 males, 1 not determined) |
| … branded as pups (exact age known) | 2,903 |
| Years of photos | 2011–2024 (almost all in 2012–2023) |
| Days with photos | 3,818 |
| Original photos (frames) the crops come from | 1,195,839 |
| Camera codes | 101 |
| Crops per animal | median 57, mean 682, maximum 17,416 |
| Animals with ≥ 100 / ≥ 1,000 crops | 1,277 / 512 |
| Animals photographed in ≥ 5 different years | 577 (up to 12 years) |
| Age of the animals in the crops | 0–29 years |
| Branding years | 1988–2023 |
| Natal (branding) rookeries | 18 |

Crops per year:

| 2011 | 2012 | 2013 | 2014 | 2015 | 2016 | 2017 | 2018 | 2019 | 2020 | 2021 | 2022 | 2023 | 2024 |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 317 | 121,856 | 39,003 | 20,206 | 228,543 | 157,699 | 218,513 | 235,349 | 121,412 | 117,110 | 264,060 | 366,751 | 98,468 | 11 |

## 3. Getting the archive

1. Ask for the download link: **ivan@npwc.us**. The archive is shared from Google Drive as
   **3 zip files**.
2. You need about **70 GB** of free space for the unpacked archive, plus room for the three zip files.
3. Unpack **all three** zip files into **one and the same folder** on a **local disk or a NAS**.
   Together they give one **crops folder** with one sub-folder per animal, about 2,900 in total
   (see [section 4](#4-how-the-archive-is-organized)).
4. **Do not review inside a folder that Google Drive (or any other cloud client) is syncing.**
   Two million small files and constant moves will keep the sync busy for days, and conflicts are possible.
5. Get this repository (**Code → Download ZIP**, or `git clone https://github.com/ivan-npwc/BR_review`).
   It contains `crop_reviewer.html` and `support_base.sqlite`; keep the two files together. They do
   not have to be next to the crops.

## 4. How the archive is organized

```
<crops folder>/                     the folder you choose in Crop Reviewer
├── 0BrL/                           one folder per animal (= its brand)
│   ├── 20220727_125551_BCR01__3088_807_3241_960.jpg
│   └── …
├── 100ML/
├── _100L/                          brand ">100L" ('>' is not allowed in Windows folder names)
├── …
├── crop_index.sqlite               list of all crops (made by the program)
├── crop_actions.sqlite             log of every change + review marks (made by the program)
└── _deleted/                       removed crops, kept per animal (made by the program)
    └── 0BrL/…
```

The results of the review are the animal folders themselves, `_deleted/` and `crop_actions.sqlite`
— see [section 10](#10-where-the-review-results-are-saved).

### Crop file names

```
20220727_125551_BCR01__3088_807_3241_960.jpg
└─date─┘ └time┘ └cam┘  └─ xmin_ymin_xmax_ymax ─┘
```

* `YYYYMMDD_HHMMSS` — when the original photo was taken;
* camera / station code (101 different codes: `01`, `02`, `1-23`, `Cam6`, `BCR01`, `E02`, …);
* after `__` — the box of the crop on the original photo, in pixels: left, top, right, bottom.
  `date_time_camera` (the part before `__`) identifies the **original photo**; several crops can
  come from one photo.
* If a moved crop meets a file with the same name, it gets a suffix: `img.jpg` → `img__2.jpg`.

Files are sorted by name = by date and time. The first file of a folder is the earliest photo of the
animal and is used as the picture on its card.

### Animal (folder) names

A folder name is the **brand** read on the animal plus the **side** of the body it is on
(`L` = left; 2,904 of the 2,910 animals). For example, `103ML` is brand `103M` on the left side.
The letters in the brand are the **rookery symbol**. In this archive each symbol belongs to one
natal rookery (taken from the animal database):

| Symbol | Natal rookery (branding site) | Example |
|---|---|---|
| `M` | Medny Island / Yugo-Vostochny | `103ML` |
| `Yar` | Yamsky Islands | `100YarL` |
| `Gr` | Tyuleny Island (Sakhalin) | `101GrL` |
| `Y` | Antsiferov Island | `101YL` |
| `Br` | Brat Chirpoyev | `0BrL` |
| `Lr` | Lovushki / Dolgaya | `103LrL` |
| `Ir` | Iony Island | `101IrL` |
| `P` | Raykoke | `104PL` |
| `C` | Srednego / Khitraya | |

Characters that Windows does not allow in folder names are replaced by `_` (`>100L` → `_100L`).
A few folders are not animals of the database (for example `No Brands`, `Clean`). The filter
**Show → Not in the animal base** lists them.

## 5. The animal database (`support_base.sqlite`)

An SQLite file with the branding records. Crop Reviewer uses:

* table **`id_animal_id`** (`species = 'SSL'`, 22,971 Steller sea lions):
  `animal_name` (brand + side), `t_sex` (F / M), `t_age` (age at branding: P = pup), `t_date`
  (branding date, YYYYMMDD), `t_site` (branding site), `is_dead`;
* table **`support_site_id`**: `site`, `site_name` (and coordinates).

From these the program shows sex and age on the cards (`♀ 6y`), the full branding record in the
gallery title and the animal's age in the year of each crop. **Age** = year of the photo − year of
branding. It is exact for animals branded as pups and shown only for them (and for yearlings).

The program only reads this file. It is picked once: the browser asks for permission (see
[section 8](#8-getting-started-with-crop-reviewer)). After that it is re-read at every start if it has changed.

## 6. Why the archive must be reviewed

The labels of the raw archive (the folder names) contain errors. In December 2026, for example, the same spot of the same photo carried two
different animal names in 894 cases, and in 676 photos one animal appeared twice at different
places of the same frame. Typical problems:

* a crop of animal **A** stored in the folder of animal **B** (similar or misread brand);
* crops in which the brand cannot be seen or read, so identity cannot be confirmed;
* crops without a branded animal at all;
* folders whose names are not in the database (typos, unknown brands).

For machine learning such errors are poison: a model learns the mistakes, and an evaluation on
noisy labels gives wrong accuracy. A few percent of wrong labels is enough to spoil a
re-identification benchmark. Therefore **every folder is checked by a person**, and the check is
recorded.

## 7. What we get at the end

1. **A clean archive (a versioned release, for example v1.0).** Every crop is in the folder of the
   right animal. Every animal is marked ☑ *verified* by a reviewer, with the reviewer's name and
   the date. Removed crops are separated.
2. **A verified list of animals.** Folder names are reconciled with the database. Each animal is
   linked to its sex, birth year and natal rookery.
3. **Full provenance.** `crop_actions.sqlite` records every change: who, when, which file, from
   which folder, to which folder. Anyone can see exactly how the clean archive differs from the
   raw one, and the work can be reproduced or audited (see [section 10](#10-where-the-review-results-are-saved)).
4. **Hard negatives.** Removed crops (`_deleted/<animal>/`) are confirmed *not this animal* or *not
   identifiable* examples. They are useful as a false-positive class and for testing detectors.
5. **Ready-to-use metadata.** `crop_index.sqlite` (animal, file, year) plus the database give a
   table of every crop with date, camera, box, sex and age (see [section 15](#15-using-the-clean-archive-for-machine-learning)).

What it enables:

* **Re-identification** of individuals from brands and appearance, closed-set (2,900 identities)
  and open-set, with long time gaps between photos of the same animal;
* **automatic brand reading** (brand = text), and detection of branded animals in camera photos;
* **age and sex estimation** from images, with exact known ages from 0 to 29 years;
* **benchmarks** with time-aware splits, which are rare in animal re-identification data;
* **biology**: automatic processing of new camera data into resighting histories for survival,
  dispersal and site-fidelity analyses, with people checking only the uncertain cases.

## 8. Getting started with Crop Reviewer

**Requirements:** Google Chrome or Microsoft Edge on a desktop computer (Windows, macOS or Linux).
Firefox and Safari cannot edit folders on disk. No internet connection or installation is needed.
SQLite (sql.js, MIT license) is built into the file.

1. **Open** `crop_reviewer.html` (double-click, or drag it into the browser).
2. **Choose crops folder** → select the crops folder (the one with the animal folders) →
   allow *View and edit files*.
   *First time only:* the program lists every animal folder and saves the list to
   `crop_index.sqlite`. For 2 million crops on a network disk this can take a long time
   (tens of minutes). It is done once. Later starts take seconds. If the unpacked archive already
   contains `crop_index.sqlite`, the first start is fast as well.
3. **Reviewer:** type your name in the top bar. It is written into the log with every change and mark.
4. **Animal database, once:** a blue bar above the animal list says
   *Sex and age: the browser needs your OK once…* → click **Pick support_base.sqlite** and select
   the file. The bar disappears and does not come back.
5. **Next time:** open `crop_reviewer.html` again. If the browser asks, click
   **↻ Reopen "…"**: one click re-allows the crops folder (and the database).
   Chrome may offer *Allow on every visit* — then no click is needed at all.

After an update of the program, reload the page with **Ctrl+F5**.

## 9. Reviewing: step by step

### The animal list

* **Show → To check (not ✔)** lists the animals that are not verified yet.
* **Sort** by number of crops or by name. The order is **frozen** while you work: numbers change
  after deletes and moves, cards do not jump. It is re-sorted only when you change Sort, Year or
  Show, or press Refresh.
* Each card shows the name, sex and age (`♀ 6y`), the number of crops, the first photo and the marks
  **☑** (verified) and **🚩** (deferred, come back later).
* Top bar: how many animals and crops are listed and the progress: `✔ 120/2919 (4%) · 🚩 7`.

### Checking one animal

1. Open the animal: click the card, or move with the arrows and press **Enter**.
2. The gallery shows the crops sorted by date. For large folders, go **year by year** with the
   **Year** filter. **🕓 Dates** writes date, time and camera on every crop.
3. Look at every crop. **Double-click** (or Enter) opens the viewer: ← → to go through, **mouse
   wheel / double-click / + −** to **zoom** into the brand, drag to move, **0** to reset.
4. For each crop decide (see [section 11](#11-review-rules-recommended)):
   * **correct** → do nothing;
   * **another animal** → select it and **Rename** (`R` or **right mouse button**). The rename
     dialog shows the crop being moved and, for the highlighted name, up to 8 crops of that animal
     (from the same year first), its sex and its **age in the year of the photo**. Compare them
     before moving. A pup cannot be a 12-year-old female.
     Type the brand → ↑/↓ → **Enter**. Names from the database without a folder (grey, *new
     folder*) can be chosen too: the folder is created.
   * **not identifiable / no branded animal** → **Delete** (`Del`). The crop goes to
     `_deleted/<animal>/`. Nothing is ever deleted for good.
5. Removed and moved crops stay in place as dark tiles with **↩** — one click brings a crop back.
   **Ctrl+Z** undoes the last action (repeat to go further back).
6. When **all** crops of the animal (all years) are right, mark it **☐ Mark verified** → **☑ Verified**
   (or press **V**). Your name and the date are saved in `crop_actions.sqlite`, table `reviews`
   (see [section 10](#10-where-the-review-results-are-saved)).
7. Press **Esc** to go back to the list and take the next animal.

### Other tools

* **🚩** on a card (or **D** on the highlighted card): *deferred* — you are not sure and want to come
  back later or ask a colleague. **Show → 🚩 Deferred** lists them.
* **+N new** on a verified card: N crops were moved into this animal after it was verified. Look at
  them again (**Show → ✔ with new crops**).
* **🕘 History**: the last 300 actions. **↩** on a delete row brings that crop back from `_deleted`.
* **Show → ♀ Females / ♂ Males / Not in the animal base**.

## 10. Where the review results are saved

Everything the review produces is written **into the crops folder itself** — not next to the program:

| What | Where |
|---|---|
| the corrected archive: crops in the folders of the right animals | the animal folders |
| removed crops | `_deleted/<animal>/` |
| **review marks**: ☑ verified, 🚩 deferred — who set them and when | **`crop_actions.sqlite`, table `reviews`** |
| **every change**: delete, move, bring back — who, when, from where, to where | **`crop_actions.sqlite`, table `actions`** |
| the current list of crops | `crop_index.sqlite` (see [section 14](#14-files-and-tables-technical-reference)) |

`crop_actions.sqlite` is an ordinary SQLite database. Open it with
[DB Browser for SQLite](https://sqlitebrowser.org/), R (RSQLite) or Python (sqlite3). The program
creates it at the first start and rewrites it after every action and every mark.

* It is **the record of all the review work**. It is small: **back it up regularly** (copy the file,
  for example once a day) and keep it together with the archive.
* If you review a **copy** of the archive, your results are in the `crop_actions.sqlite` of that copy.
* Marks belong to the animal **folder name**. If a folder is renamed outside the program, its mark
  stays under the old name.
* Read the file freely, but do not change it while the program is open.

### Table `reviews` — the state of each animal

One row per animal that has ever been marked. Animals never marked have no row.

| column | meaning |
|---|---|
| `animal` | animal folder name |
| `verified` | `1` = ☑ verified; `0` = not verified (the mark was removed) |
| `verified_at` | when it was marked verified (local time, ISO 8601: `2026-12-07T10:10:00`) |
| `verified_by` | who marked it (the Reviewer field) |
| `deferred` | `1` = 🚩 deferred (come back later) |
| `updated_at`, `updated_by` | last change of this row (any mark): when and who |

### Table `actions` — every change, one row per crop

| column | meaning |
|---|---|
| `id`, `ts` | running number; local time, ISO 8601 |
| `batch_id` | one click = one batch; undo batches start with `undo-` |
| `action` | `delete`, `rename` (moved to another animal) or `restore` (brought back from `_deleted`) |
| `crops_dir` | name of the crops folder (the browser does not see full paths) |
| `file_name`, `old_animal`, `old_path` | where the crop was (`animal/file`; for restore `_deleted/animal/file`) |
| `new_animal`, `new_file_name`, `new_path` | where it went (for delete: `_deleted/animal/file`, `new_animal` empty) |
| `user` | who did it (the Reviewer field) |
| `host`, `client_ip` | `browser` / empty |
| `suspicion_score`, `nearest_foreign` | not used (kept for old rows) |

Logs of the first program version (only `delete` / `rename`) are upgraded automatically. Old rows are kept.

### Useful queries

```sql
-- progress: how many animals are verified / deferred
SELECT SUM(verified) AS verified, SUM(deferred) AS deferred FROM reviews;
-- (the number of animals: SELECT COUNT(DISTINCT animal) FROM crops; in crop_index.sqlite)

-- verified animals: who and when
SELECT animal, verified_by, verified_at FROM reviews WHERE verified = 1 ORDER BY verified_at;

-- deferred animals
SELECT animal, updated_by, updated_at FROM reviews WHERE deferred = 1;

-- work per reviewer and day (crops deleted / moved / brought back; actions undone later are counted too)
SELECT user, substr(ts, 1, 10) AS day, action, COUNT(*) AS crops
FROM actions WHERE batch_id NOT LIKE 'undo-%'
GROUP BY user, day, action ORDER BY day, user;

-- all moves: which crop went from which animal to which
SELECT ts, user, old_animal, new_animal, file_name, new_file_name
FROM actions WHERE action = 'rename' ORDER BY id;

-- crops that are in _deleted now (deleted and not brought back)
SELECT d.old_animal, d.file_name, d.new_path, d.ts, d.user
FROM actions d
WHERE d.action = 'delete'
  AND NOT EXISTS (SELECT 1 FROM actions r
                  WHERE r.action = 'restore' AND r.old_path = d.new_path AND r.id > d.id);

-- which animals are confused with which (stored as -> really)
SELECT old_animal AS stored_as, new_animal AS really, COUNT(*) AS crops
FROM actions WHERE action = 'rename' AND batch_id NOT LIKE 'undo-%'
GROUP BY old_animal, new_animal ORDER BY crops DESC LIMIT 20;
```

From R or Python:

```r
library(DBI)
con <- dbConnect(RSQLite::SQLite(), "<crops folder>/crop_actions.sqlite")
dbGetQuery(con, "SELECT animal, verified_by, verified_at FROM reviews WHERE verified = 1")
```

```python
import sqlite3, pandas as pd
con = sqlite3.connect("<crops folder>/crop_actions.sqlite")
pd.read_sql("SELECT animal, verified_by, verified_at FROM reviews WHERE verified = 1", con)
```

## 11. Review rules (recommended)

Agree on the rules within the team before you start and apply them in the same way everywhere.
Suggested rules:

1. **Keep** a crop if you can confirm from it that it is this animal (the brand, or the part of it
   that is visible, matches and nothing contradicts it).
2. **Move** a crop if it clearly shows **another** animal whose brand you can read. If that animal
   has no folder yet but is in the database, choose it from the grey names — a folder is created.
3. **Delete** a crop if its identity **cannot be confirmed**: brand not visible or unreadable,
   heavy blur, animal cut off, no branded animal, not a sea lion. For a clean training set every
   label must be verifiable. Deleted crops are kept in `_deleted` and can be used later.
4. **Do not guess.** If you are not sure, leave the crop, mark the animal **🚩** and come back to it,
   or ask a colleague.
5. Use **sex and age** as a check. The rename dialog shows the candidate's age in the year of
   the photo. A crop of an adult male cannot belong to a 2-year-old or to a female.
6. Mark **☑ verified** only when the **whole** folder (all years) has been checked.
7. Type your name in **Reviewer** before you start, so the log shows who did what.

## 12. Program reference

### Mouse and keyboard

| Where | Action | How |
|---|---|---|
| Animal list | open an animal | click the card · arrows + **Enter** |
| | mark verified / deferred | click **☑** / **🚩** on the card · **V** / **D** on the highlighted card |
| Gallery | select | click · Ctrl+click (add) · Shift+click (range) · **arrows** (Shift+arrows extend) · **Ctrl+A** all |
| | open the viewer | double-click · **Enter** |
| | rename (move) selected | **Rename selected** · **R** · **right mouse button** |
| | delete selected | **Delete selected** · **Del** |
| | undo | **↩** on a dark tile · **↩ Undo** · **Ctrl+Z** |
| | mark the animal verified | **☐ Mark verified** · **V** |
| | back to the list | **Esc** · Backspace · **← Back** |
| Viewer | previous / next crop | **←** / **→** · ‹ › |
| | zoom | **mouse wheel** (at the cursor) · **double-click** (×3, again — back) · **+** / **−** · **0** reset · up to ×16 |
| | move a zoomed crop | drag with the mouse |
| | rename / delete this crop | **R** · right mouse button / **Del** |
| | close | **Esc** · click beside the crop · × |
| Rename dialog | choose a name | type to filter · **↑ / ↓** · **Enter** (or double-click a name) · **Esc** cancel |

A right click on a selected crop renames all selected crops. On another crop it renames just that
one. On the empty part of the gallery it renames the selection.

### Top bar of the animal list

* **Year** — only crops (and animals) of one year. Cards show `12 of 120 crops`; hover the number
  to see crops per year. Files without a date in the name are under *no date*.
* **Show** — all / to check / ✔ verified / ✔ with new crops / 🚩 deferred / ♀ / ♂ / not in the animal base.
* **Sort** — crops ↓ / ↑, name A→Z / Z→A. **Size** — size of the cards.
* **⟳ Refresh** — re-reads the list of animal folders (fast).
* **⟲ Full rescan** — lists every folder again and rebuilds `crop_index.sqlite` (slow). Use it after
  other programs added or removed crops inside existing folders.
* **📂 Change folder**, **🕘 History**, **Reviewer** (your name).
* At the right: the crops folder, the database file and the state of the index
  (*from …*, *saving…*, *saved hh:mm*; *(saved copy)* = the database copy kept in the browser is used).

## 13. Working as a team

* Crop Reviewer edits the folder it is pointed at and rewrites `crop_actions.sqlite` after every
  action. **Only one person (one browser tab) may work on one crops folder at a time.** Two people
  working on the same network folder at the same time will overwrite each other's log.
* Ways to share the work:
  * **one shared copy, in turns** — for example, on a NAS, one reviewer at a time;
  * **separate copies with a split list of animals** — each reviewer gets a copy of the archive and
    a list of animals to check. Nobody touches animals from someone else's list (moves into
    another reviewer's animals are fine, but tell them). At the end each reviewer sends their
    `crop_actions.sqlite`. It contains every move with old and new paths and the ☑/🚩 marks, so
    the changes can be applied to the master copy.
    *A merge script is not part of this repository yet.*
* Always type your name in **Reviewer**.

## 14. Files and tables (technical reference)

The program creates three things **inside the crops folder**:

### `crop_actions.sqlite` — review marks and the log of changes

See [section 10](#10-where-the-review-results-are-saved).

### `crop_index.sqlite` — the list of crops

| table / view | content |
|---|---|
| `crops` | `animal, file_name, year` — one row per crop (`year` is NULL for names without a date) |
| `folders` (view) | `animal, n_crops, first_file` |
| `folder_years` (view) | `animal, year, n_crops, first_file` |
| `meta` | `version, built_at, saved_at, last_log_id, last_log_ts, n_animals, n_crops` |

How it is kept up to date:

* deletes, moves and restores made in the program are applied to the index at once. The index file
  is not rewritten after every click: at the next start the program re-applies the log rows
  newer than `last_log_id` and saves the index;
* animal folders that appeared or disappeared on disk are found at every start;
* when an animal is opened, its folder on disk is compared with the index and the index is fixed;
* if the index is missing, unreadable or does not match the log (for example, the log was deleted),
  a full rescan runs automatically.

Do not edit `crop_index.sqlite` by hand. Deleting it just forces a full rescan.

### `_deleted/` — removed crops

`_deleted/<animal>/<file>` keeps every removed crop. The program never deletes files for good.
Empty `_deleted` yourself when you are sure, or keep it as a set of negative examples.
**Other scripts that read the crops folder must skip `_deleted`** (and the `.sqlite` files).

### Other behavior

* An animal folder that becomes empty is removed; it is re-created if a crop is brought back.
* The program keeps the folder permission, the database copy and small settings (year, filter,
  recent names, reviewer) in the browser.

## 15. Using the clean archive for machine learning

### One table of all crops

```python
import sqlite3
import pandas as pd

crops = pd.read_sql("SELECT animal, file_name FROM crops", sqlite3.connect("crop_index.sqlite"))
base = pd.read_sql(
    "SELECT animal_name, t_sex AS sex, t_age AS age_at_branding, t_date AS branded, t_site AS site "
    "FROM id_animal_id WHERE species = 'SSL'", sqlite3.connect("support_base.sqlite"))
base["animal"] = base["animal_name"].str.replace(r'[<>:"/\\|?*]', "_", regex=True)   # ">100L" -> folder "_100L"

p = crops["file_name"].str.extract(
    r"^(?P<date>\d{8})_(?P<time>\d{6})_(?P<camera>.+?)__(?P<xmin>-?\d+)_(?P<ymin>-?\d+)_(?P<xmax>-?\d+)_(?P<ymax>-?\d+)")
df = crops.join(p).merge(base, on="animal", how="left")
df["date"] = pd.to_datetime(df["date"], format="%Y%m%d")
df["frame"] = df["file_name"].str.split("__").str[0]          # the original photo
df["age"] = df["date"].dt.year - df["branded"] // 10000          # exact for animals branded as pups
df.loc[df["age_at_branding"] != "P", "age"] = None
df["path"] = "<crops folder>/" + df["animal"] + "/" + df["file_name"]
```

Run **⟲ Full rescan** once before exporting, so the index matches the disk exactly.

### Things to know before training

* **Do not use the crops folder directly as `ImageFolder`.** `torchvision.datasets.ImageFolder`
  would take `_deleted` as one more class. Build the file list from `crop_index.sqlite` as above,
  or copy the animal folders without `_deleted`.
* **Near-duplicates.** Cameras take series of photos seconds apart, so neighbouring crops are almost
  identical. **Never split randomly by crop** — the test set would contain near-copies of training
  images. Split by **sequence** (camera + day), for example
  `GroupShuffleSplit(test_size=0.2).split(df, groups=df.camera + "_" + df.date.dt.strftime("%Y%m%d"))`,
  or by **time** (e.g. train ≤ 2020, test 2021–2023) to test how a model generalizes to later years.
* **Several crops from one photo.** Crops with the same `frame` may overlap (the same animal cropped
  twice). Remove such duplicates (box overlap) when building a training set.
* **Long tail.** Crops per animal range from 1 to 17,416 (median 57), and 1,259 animals were seen in
  one year only. Balance classes (cap crops per animal and per sequence) and report results for
  rare and frequent animals separately.
* **Open-set evaluation.** Hold out whole animals (not only crops) to test re-identification of
  individuals the model has never seen.
* **Labels for other tasks:** brand text = folder name without the side letter (`103ML` → `103M`);
  sex and exact age from the database; date, time and camera from the file name.

## 16. Troubleshooting

| Problem | What to do |
|---|---|
| *This browser cannot edit folders on disk* | Use Google Chrome or Microsoft Edge. |
| The program asks for the folder again | Click **↻ Reopen "…"** (one click). |
| No sex / age on the cards | Click **Pick support_base.sqlite** in the blue bar (once). |
| Top bar says *(saved copy)* | The browser has not allowed reading `support_base.sqlite` since the last restart. The copy kept in the browser is used; **Reopen** asks again. |
| A crop was deleted or moved by mistake | **↩** on its dark tile, **Ctrl+Z**, or **↩** in **🕘 History**. |
| Crops were added / removed by another program | **⟲ Full rescan**. An opened animal is checked against the disk anyway. |
| *does not match the action log — listing all folders again* | The log was replaced or deleted. The program rebuilds the index by itself; wait. |
| The first start is slow | It lists all ~2 million files once. Later starts read `crop_index.sqlite`. |
| Something looks old after an update | Reload with **Ctrl+F5**. |
| Two people at once | Not supported on one folder; see [section 13](#13-working-as-a-team). |

## 17. License, citation, contact

* **Download link for the archive (3 zip files on Google Drive):** on request — **ivan@npwc.us**.
* **Code license:** MIT — see [LICENSE](LICENSE). sql.js, embedded in `crop_reviewer.html`, is MIT-licensed too.
* **Data license and terms of use:** **TODO** (set by the data owners).
* **How to cite:** **TODO**.

## 18. References

1. Nepovinnykh E. et al. (2022). SealID: Saimaa ringed seal re-identification dataset. *Sensors* 22(19): 7602.
   https://doi.org/10.3390/s22197602
2. Birenbaum Z., Do H., Horstmyer L., Orff H., Ingram K., Ay A. (2022). SEALNET: Facial recognition software
   for ecological studies of harbor seals. *Ecology and Evolution*. https://doi.org/10.1002/ece3.8851
3. NOAA Fisheries, Alaska Fisheries Science Center: Steller sea lion brand database / brand data.
   https://www.fisheries.noaa.gov/resource/data/steller-sea-lion-brand-database
4. Altukhov A. V., Andrews R. D., Calkins D. G., Gelatt T. S., Gurarie E. D., Loughlin T. R., Mamaev E. G.,
   Nikulin V. S., Permyakov P. A., Ryazanov S. D., Vertyankin V. V., Burkanov V. N. (2015). Age specific
   survival rates of Steller sea lions at rookeries with divergent population trends in the Russian
   Far East. *PLoS ONE* 10(5): e0127292. https://doi.org/10.1371/journal.pone.0127292
