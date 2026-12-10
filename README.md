# Deep Learning Practice (IIT Madras BS)

Course website with the lecture slides and notebooks for all 12 weeks: NLP (Weeks 1–4), Speech (Weeks 5–8) and Vision (Weeks 9–12).

**Live site:** https://manojkhara.github.io/Deep-Learning-Practice-IIT-Madras-BS/

## How this repository is organised

| Path | What it holds |
|------|---------------|
| `index.qmd`, `week1.qmd` … `week12.qmd`, `notebooks.qmd`, `resources.qmd` | Site pages (Markdown) |
| `notebooks/` | Jupyter notebooks, rendered as pages on the site |
| `slides/` | Lecture slides and notes (PDF) |
| `files/` | Downloads (requirements files, evaluation script) |
| `_quarto.yml` | Site settings and top menu |
| `docs/` | The built website that GitHub Pages serves (generated, do not edit by hand) |

## Updating the site

1. Install [Quarto](https://quarto.org/docs/get-started/).
2. Edit or add pages / notebooks, and add new pages to the NLP, Speech or Vision menu in `_quarto.yml`.
3. Run `quarto render` in this folder, then commit and push everything, including `docs/`.

Notebooks are not re-executed when the site is built; the outputs saved in each `.ipynb` are shown as they are.

## Credits

NLP slides: Prof. Mitesh M. Khapra (AI4Bharat, IIT Madras). NLP notebooks: Arun Prakash A, [Modern NLP with Hugging Face](https://github.com/Arunprakash-A/Modern-NLP-with-Hugging-Face) (MIT licence). TTS slides: Anusha Prakash (IIT Madras). Vision slides: Prof. Kaushik Mitra (EE, IIT Madras).
