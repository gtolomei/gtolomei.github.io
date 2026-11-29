# CV sources

LaTeX sources of `assets/docs/Gabriele_Tolomei_CV_EN.pdf` and `Gabriele_Tolomei_CV_IT.pdf`.

Build (requires XeLaTeX and the Inter font):

```
cd assets/docs/cv-src
xelatex cv_en.tex && xelatex cv_en.tex   # run twice (TikZ overlays)
xelatex cv_it.tex && xelatex cv_it.tex
cp cv_en.pdf ../Gabriele_Tolomei_CV_EN.pdf
cp cv_it.pdf ../Gabriele_Tolomei_CV_IT.pdf
```

- `common.tex`: palette (blue #00264D, set in cv_*.tex via `\unimihex`) and shared macros.
- `sidebar_*.tex`: page-1 sidebar (photo from `assets/img/profile.jpg`).
- `body_*.tex`: all sections. Publications use `\pub{J|C}{venue}{authors}{\href{url}{title}}{details}{IF/rank}`.
