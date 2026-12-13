# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Initial template for documentation for Single Dissertation Single Honours FYP (Nottingham University Malaysia).
- `README.md` file
- `.gitignore` file.
- Acknowledgement and Introduction Background section.
- Limitations of SOTA, Research Objectives, Contributions sections to the Introduction.
- `LaTeX Auxiliary File Cleanup Command` section in `README.md`.
- Use package `amsfonts` in `preamble.tex`.
- Terminal command usage for `Check Bibliogrpahy and Citations` section in `README.md`
- Sections for Literature Review.
- `dedup.py` script in bibliography to check for similarities in citation references.
- Epigraph for a little motivation.
- Abbreviations section and proper usage of acronyms.
- Initial `Framework Pipeline` tikz picture diagram for Model Architecture.
- Framework Pipeline section with information.
- Configurations section in the Experiments Setup section.
- Inference pipeline high-level overview figure diagram `infer.tex`.
- Initial Datasets chapter information.
- Pronounciation footnote for `Soundsation`.
- Initial architecture for `LSTM` and `U-Net`.
- "Neural Network" section under the "Framework Pipeline" chapter.
- Our Variational Autoencoder figure diagram.
- `xlabel` for `tikz-nn/Ball.sty` file.
- Front Cover page.
- U-Net Architectures and Morphologies, and Loss Functions sections in Related Works.
- Research Questions (from Research Objectives).
- New`submitdate`, `supervisor`, `university`, `department`, `faculty` macros in `thesis.sty`, and defined in `thesis.tex`.

### Fixed

- Front matter page numbers and respective numbers in TOC.
- Citations and references for `framework-pipeline.tex` file.
- Proper file calling from `experimentsetup` to `experimentssetup`.

### Changed

- moved files into `src` directory.
- updated thesis template.
- Modified spacing between sections.
- Use IEEE referencing style.
- Renamed Background to Background and Motivation
- Updated Background information.
- updated Bibliography.
- Renamed `Background and Motivation` to `Background and Impetus`
- Moved Datasets section to be in new chapter called `Experimental Setup`
- Modified `.sty` for Nomenclature title to make sure there's spacing below the title.
- Made spacing after TOC, LOF, LOT, and the Nomenclature sections titles to be more or less the same.
- Tighter spacing between lines of texts.
- Moved the configuration and details from the Methodology to the Experiment setup.
- Moved the `tikz-nn` folder to the `src` directory.
- Refactored all figure diagram related codes are moved to segregated `figs` directory.
- Refactored `src/images` director to be in `images` directory.
- Moved all figures and tables to float to the top of page in `thesis.pdf` output file.
- Minor formatting adjustments for Declaration Page.
- Research Objectives to properly address proposed Research Questions.
- Footnote now counts continuously throughout paper and does not follow chapter.

### Removed

- `\vspace*{-6em}` spacing for the Nomenclature section (which presumably causes the "extra" empty page before it).
- Remove duplicate `setspace` use package (from preamble).
- `audio_waveform.png` image to dedicated `figs` folder inside each of the `sections` folder for each chapter.
- Additional Collateral Bibliography (not working).
