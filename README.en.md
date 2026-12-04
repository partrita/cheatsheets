# Cheat sheets 🤗

[한국어](./README.md) | [English](./README.en.md)

![stars](https://img.shields.io/github/stars/partrita/cheatsheets?style=social)
![last commit](https://img.shields.io/github/last-commit/partrita/cheatsheets)
![license](https://img.shields.io/github/license/partrita/cheatsheets)

![](./cheatsheet_demo.png)

A personal collection of cheat sheets for programming languages, data science tools and the everyday command-line utilities I keep forgetting. Every sheet is typeset in [Typst](https://typst.app/) and released as a PDF — made to be printed and taped next to the monitor.

**Browse online:** <https://partrita.github.io/cheatsheets/> · **Download PDFs:** [Releases](https://github.com/partrita/cheatsheets/releases)

## What is in it

Around 94 sheets, each available in English (`src/en/`) and Korean (`src/ko/`):

- **Languages** — Python, R, Julia, Rust, Go, C/C++, C#, Java, Kotlin, Swift, JavaScript/TypeScript, Ruby, HTML/CSS, bash, Windows CMD, regex
- **Data science & bio** — pandas, NumPy, SciPy, seaborn, tidyverse, ggplot2, Seurat, statistics, bioinformatics, clinical trials, data science
- **Tools & workflows** — git, Docker, uv, Quarto, Typst, Vim, Helix, fzf, yazi, terminal utilities, YAML/TOML/JSON, glob patterns

PDFs from every build are attached to the latest release automatically, so you can download a sheet without building anything.

## Build

Dependencies (Typst, Quarto, Python) are managed with [pixi](https://pixi.sh/).

```bash
pixi install

# build every sheet into PDF
pixi run build

# check the sources without writing PDFs
pixi run check

# build one sheet and preview it while editing
pixi run typst compile --font-path src/fonts src/en/git.typ git.pdf
pixi run typst watch --font-path src/fonts src/en/git.typ
```

## Website

The site is generated with Quarto from the built PDFs:

```bash
pixi run site-preview   # local preview
pixi run site-build     # static build
```

Both tasks run `scripts/generate_site.py` first, and GitHub Actions publishes the result to GitHub Pages.

## Contributing

Contributions are welcome — a new `.typ` sheet or an improvement to an existing one.

1. Fork the repository and clone it.
2. Add or edit a file under `src/en/` (and `src/ko/` when you can).
3. Commit, push and open a pull request.

See [CONTRIBUTING.md](./CONTRIBUTING.md) for the details.

## License

MIT — see [LICENSE](./LICENSE). Use, modify and redistribute freely.
