# ROSS Authors Atlas

**Open the atlas: https://atlas-science.github.io/ROSS_atlas/**

A map of the people of **ROSS, the International Workshop on Runtime and Operating Systems for Supercomputers**: a workshop on operating systems and runtime systems for supercomputers.

- Every circle is a person who wrote a paper or gave a talk at ROSS.
- A line joins two people who wrote a paper together. A thicker line means more joint papers.
- People linked by a chain of co-authors (a co-author of a co-author, and so on) form a *group*.
  The colours show the largest groups.

Click a circle to see the person's ROSS papers and co-authors.
Type a name or a word of a title in the search box.

## A workshop with several hosts

ROSS has its own organizers and programme committee, but it always met together with a bigger
conference (its *host*). It began in 2011 with ICS (2011-2014), met with HPDC in 2015-2019, and has met with SC since 2020 (none in 2024).

| Host | Conference | Years |
|---|---|---|
| ICS | The ACM International Conference on Supercomputing | 2011-2014 |
| HPDC | The ACM International Symposium on High-Performance Parallel and Distributed Computing | 2015-2019 |
| SC | The International Conference for High Performance Computing, Networking, Storage and Analysis | 2020-2023, 2025-2026 |

In the [joint atlas of all conferences](https://zebozebo702.github.io/Atlas_Science/) the ROSS galaxy
lies partly inside each host galaxy that is already in the joint atlas, as much as its share of the editions
held there.

## What is inside

The papers of every edition that could be found (see `data/workshops.yaml`). The exact numbers of the current
build are in [`data/stats.json`](data/stats.json).

- **Papers** come from dblp (the dblp XML dump), from the ACM and IEEE records in Crossref for the books
  that dblp does not list, and from the SC programme pages (https://sc22.supercomputing.org/ and later years).
- **Talks**: keynotes, invited talks and panels are shown with a label and counted apart from the papers.
  A one- or two-page text by one author in the proceedings is a keynote (when it opens the book) or an
  invited talk.
- **Not complete yet**: the programme of 2026 (not published yet), and the sessions and session chairs of most years. There was no ROSS in 2024.

## Files

| File | What it is |
|---|---|
| `data/sources/editions.tsv` | one row per edition: year, own number, host, dates, place, record of the proceedings |
| `data/sources/items.tsv` | one row per paper or talk: year, kind, title, people (with their dblp ids), source |
| `data/programs/*.txt` | the programme of each year, written by `tools/import_items.py` |
| `data/workshops.yaml` | the list of editions, written by `tools/import_items.py` |
| `data/people.yaml` | our own decisions about people, and the dblp ids |
| `docs/` | the web page (GitHub Pages) |

Build: `python3 tools/import_items.py && python3 tools/check_atlas.py && python3 tools/build_atlas.py`.
The tools and the page are the same in every conference atlas: see [CONFERENCE-ATLAS.md](CONFERENCE-ATLAS.md).

Corrections are welcome: use the button "Suggestions & corrections" on the atlas page.
