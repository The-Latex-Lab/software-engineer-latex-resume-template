# Software engineer resume template in LaTeX

A one-page, single-column resume for software engineers. Each job gets one heading line, so more of the page is left for what you did. There are two versions, both plain `.tex` files.

| Experienced engineer | New graduate |
|:---:|:---:|
| <a href="resume.pdf"><img src="preview.webp" alt="Experienced software engineer resume" width="380"></a> | <a href="new-grad.pdf"><img src="new-grad.webp" alt="New graduate software engineer resume" width="380"></a> |
| Summary, experience, skills, education | Education, internships, projects, skills |
| [![Open in Overleaf](docs/open-in-overleaf.svg)](https://www.overleaf.com/docs?engine=pdflatex&snip_uri=https://raw.githubusercontent.com/The-Latex-Lab/software-engineer-latex-resume-template/main/resume.tex) | [![Open in Overleaf](docs/open-in-overleaf.svg)](https://www.overleaf.com/docs?engine=pdflatex&snip_uri=https://raw.githubusercontent.com/The-Latex-Lab/software-engineer-latex-resume-template/main/new-grad.tex) |
| [resume.tex](resume.tex) · [PDF](resume.pdf) | [new-grad.tex](new-grad.tex) · [PDF](new-grad.pdf) |

## Use it

- **On Overleaf:** the buttons above open a copy in your own Overleaf account.
- **On your computer:** with TeX Live, MiKTeX or MacTeX:

  ```bash
  git clone https://github.com/The-Latex-Lab/software-engineer-latex-resume-template.git
  cd software-engineer-latex-resume-template
  pdflatex resume.tex
  ```

- **Without LaTeX:** [fill in a form](https://thelatexlab.com/latex-resume/software-engineer-latex-resume-template/) on our site and download the PDF. What you type stays in your browser.

## Change it

**Your name and contact details.** Replace the long `\tllheader` line with this. The second part is your job title, and you can leave it empty.

```latex
\newcommand{\contact}{(555) 010-0000 \textperiodcentered\ john.doe@example.com \\ linkedin.com/in/john\_doe \textperiodcentered\ github.com/john\_doe}
\tllheader{John Doe}{Software Engineer}{\contact}{\contact}{\contact}
```

**Add a job.** Copy this into the Experience section, between `\begin{tllblock}` and `\end{tllblock}`:

```latex
\vspace{\tllentrygap}
\tllentry{\textbf{Software Engineer}, Company, City}{Jan 2024 -- Present}
\begin{tllbullets}
  \item What you did, and the result
\end{tllbullets}
```

**Add projects.** `new-grad.tex` has a Projects section you can copy. A new one looks like this:

```latex
\section{Projects}
\begin{tllblock}
\tllentry{\textbf{Project name}, Go, PostgreSQL}{2025}
\begin{tllbullets}
  \item What it does, and who uses it
\end{tllbullets}
\end{tllblock}
```

**Fit more, or less, on the page.** Change the margin in `\newgeometry{margin=0.5in}`, and the space between jobs in `\setlength{\tllentrygap}{3pt}`.

**A4 paper.** Replace both `letterpaper` options near the top with `a4paper`.

**Sans-serif type.** Add this line before `\begin{document}`:

```latex
\renewcommand{\familydefault}{\sfdefault}
```

## Good to know

- Applicant tracking systems (ATS) read the text of your PDF. This one is a single column of real text, with no icons and no text drawn as pictures, so it is read in the same order as you see it.
- One file and common packages only (`geometry`, `titlesec`, `enumitem`, `hyperref`, `lmodern`), so there is no class file to install.
- Compile it with pdfLaTeX.
- If your resume is longer than a page, it continues on the next one.
- John Doe and the details in the examples are placeholders.

## More templates

- [Academic CV template](https://github.com/The-Latex-Lab/academic-latex-cv-template), for PhD students, postdocs and faculty
- [LaTeX resume builder](https://github.com/The-Latex-Lab/latex-resume-builder): all our templates, with the code of the online editor
- [LaTeX resume and CV templates](https://thelatexlab.com/latex-resume/) on our site

## Licence

MIT ([LICENSE](LICENSE)). Made by [TheLaTeXLab](https://thelatexlab.com/). The licence doesn't cover our name or logo ([TRADEMARKS.md](TRADEMARKS.md)).

Found a problem? [Open an issue](https://github.com/The-Latex-Lab/software-engineer-latex-resume-template/issues) with the smallest `.tex` file that shows it, and made-up details.
