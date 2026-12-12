# Medical Symptoms

**Medical Symptoms** is a LaTeX reference book covering 520 symptoms. It is organized alphabetically and gives readers a consistent place to find information about what a symptom can mean, possible causes, related symptoms, clinical evaluation, treatment options, and self-care. The book includes a preface, an introduction, and appendices on emergency warnings and human organs.

The content is intended for education and general reference. It is not a diagnostic tool and does not replace advice, diagnosis, or treatment from a qualified healthcare professional. Seek emergency care for a medical emergency.

## Repository contents

- `med_symptoms.tex` — main LaTeX document and chapter order.
- `chapters/` — the book's front matter, 520 symptom chapters, and appendices.
- `images/` — image assets used by the project.
- `data/` — symptom registry and source-link data.
- `reports/` — project review and coverage reports.
- `symptom_causes_graph.md` — symptom and cause reference graph.
- `patient_symptons.md` — printable-style worksheet for describing symptoms to a clinician.

## Build the PDF

Install a LaTeX distribution such as TeX Live or MiKTeX, including the packages used in the document (`geometry`, `microtype`, `tgpagella`, `newpxmath`, `newtxtt`, `hyperref`, and `tocloft`). From the repository root, run LaTeX twice to populate the table of contents and cross-references:

```sh
pdflatex -interaction=nonstopmode -halt-on-error med_symptoms.tex
pdflatex -interaction=nonstopmode -halt-on-error med_symptoms.tex
```

The output is `med_symptoms.pdf`. LaTeX build artifacts are excluded from version control by `.gitignore`.

## Contributing

Keep chapter structure and references consistent with the surrounding chapters. When changing the main book, check that each included file exists and that the document builds successfully. For medical content, use current, authoritative sources and preserve clear guidance on when readers should seek professional or urgent care.

## License and attribution

No license is currently specified in this repository. Please contact the repository owner before reusing or redistributing its content. Image credits and licensing information should be checked in the relevant asset source before reuse.
