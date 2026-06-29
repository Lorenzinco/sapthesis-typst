# sapthesis.typ

A Typst thesis template inspired by Francesco Biccari's LaTeX `sapthesis` class for theses at Sapienza University of Rome.

This repository contains:

- `lib.typ` — reusable Typst template/library.
- `assets/sapienzalogo.pdf` — Sapienza logo copied from the CTAN `sapthesis` package.
- `examples/thesis.typ` — minimal example thesis.
- `upstream/sapthesis/` — downloaded CTAN source used as implementation reference.

## Quick start

Compile the example:

```sh
typst compile --root . examples/thesis.typ examples/thesis.pdf
```

Use the template in your own file:

```typst
#import "lib.typ": sapthesis, dedication, abstract, mainmatter, backmatter

#show: sapthesis.with(
  title: [My thesis],
  author: "Name Surname",
  id_number: "123456",
  course: "Laurea Magistrale in Fisica",
  course_organizer: [Facoltà di Scienze Matematiche, Fisiche e Naturali],
  academic_year: "2025/2026",
  advisors: ([Prof. Advisor],),
  author_email: "name@example.com",
  copyyear: "2026",
  thesis_type: "Tesi di Laurea Magistrale",
  language: "italian",
  binding: 6mm,
)

#dedication[Dedicato a\\ Donald Knuth]

#abstract(title: [Sommario])[
Testo del sommario.
]

#outline(title: [Indice])

#mainmatter()

= Introduzione

Testo della tesi.

#backmatter()
```

## Supported sapthesis features

The Typst API mirrors the main LaTeX class fields:

| LaTeX command/option | Typst argument/function |
| --- | --- |
| `\title`, `\subtitle`, `\alttitle` | `title`, `subtitle`, `alttitle` |
| `\author` | `author` |
| `\IDnumber` | `id_number` |
| `\course`, `\courseorganizer`, `\cycle` | `course`, `course_organizer`, `cycle` |
| `\AcademicYear` | `academic_year` |
| `\advisor`, `\coadvisor`, `\director` | `advisors`, `coadvisors`, `directors` arrays |
| `\authoremail`, `\copyyear`, `\thesistype` | `author_email`, `copyyear`, `thesis_type` |
| `\examdate`, `\examiner`, `\reviewer` | `exam_date`, `examiners`, `reviewers` arrays |
| `a4paper`, `a5paper`, `b5paper` | `paper: "a4"`, `"a5"`, `"b5"` |
| `binding=...` | `binding: 6mm` |
| `oneside` / `twoside` | `two_sided: false` / `true` |
| `italian` / `english` | `language: "italian"` / `"english"` |
| `\dedication`, `abstract`, `acknowledgments` | `#dedication[...]`, `#abstract[...]`, `#acknowledgments[...]` |
| `\frontmatter`, `\mainmatter`, `\backmatter` | `#frontmatter()`, `#mainmatter()`, `#backmatter()` |

## Notes and limitations

- This is a Typst-native port, not a byte-for-byte clone of the LaTeX class.
- The main page geometry, Sapienza red (`#822433`), title pages, information page, and bilingual labels are implemented.
- A4/A5/B5 layouts are supported. The LaTeX class's A5/B5-on-A4 crop-mark mode is not yet implemented.
- Typst's bibliography system is different from BibTeX; use `#bibliography(...)` with Typst-supported bibliography files.

## Attribution and license

The original LaTeX `sapthesis` class is Copyright © 2008–2022 Francesco Biccari and distributed under LPPL 1.3 or later.
This Typst port is inspired by that class and keeps the same LPPL-1.3c license in `typst.toml`.

The Sapienza logo is a registered trademark of Sapienza University of Rome. The original package notes that it may be used in Sapienza theses according to the university visual identity rules.
