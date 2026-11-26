# How this repository was made (Togo)

## Source

Every act comes from the Journal officiel de la RÃ©publique togolaise platform, <https://new.jo.gouv.tg>, through the
public JSON API its own pages call, `https://odoo.jo.gouv.tg/api/journal-officiel/`:

- `journals?limit=20&offset=0&date_from=<day>&date_to=<day>`: the issues published in a window, each with its text
  (`texte_extrait`, the platform's own text of the issue) and its list of acts (`publications`: number, title, signature
  date, first page). Windows are months, split in two while they hold more than 20 issues (the API's paging order is
  not stable, so pages are never chained).
- `publications/<id>`: one act's record (the `Source-api` trailer of each commit).

The platform's terms forbid commercial copying without written permission; this repository is free and non-commercial
(see LICENSE).

Earlier acts (Constitution 2024, Loi 2019-014, Code du travail 2021 and Loi 2022-019) came from the old jo.gouv.tg PDFs
in October 2026; their history is kept, and the folders were moved by a pure-rename commit.

## Build

Each act into articles ("Article premier:", "Art. 2:"), with the title and visas in `preambule.md` and the closing
formula and signatures in `signatures.md`. Running heads, page numbers and division headings between articles are
dropped; nothing else is changed: the publisher's OCR errors stay.

The code that builds this repository was written with AI tools. No model output is used as legal text.

Commits are appended to `main` by `git fast-import`, fast-forward only, one per act, dated as STRUCTURE.md says.

## Not included

- individual measures (appointments, careers, honours, individual licences and approvals);
- court decisions printed in the Journal officiel (Cour constitutionnelle, Cour suprÃªme): case law, kept for a
  separate repository;
- acts whose entry into force is deferred (a delay, a later act) or whose dates contradict each other;
- acts whose heading the issue text does not show, and issues the platform gives no text for.
