# A two-chirality twistor correspondence for smooth Lorentzian Ricci-flat germs

Lior Isthmus · Version 1.1 · [ORCID](https://orcid.org/0009-0004-7908-9876)

**[Start with the illustrated overview · 9 pages](overview/smooth-twistor-germs-overview-v1.0.pdf)** · [Overview sources](overview/)

Two ordinary cohomology classes on the flat hypersurface twistor CR space supply the free data for a smooth Lorentzian vacuum germ. The paper constructs its metric at physical scale and gives the inverse in terms of local comparisons of presentations. The wave kernel transports those comparisons between spacelike carriers.

[Paper (PDF)](paper/smooth-twistor-germs-en-v1.1.pdf) · [Markdown](paper/smooth-twistor-germs-en-v1.1.md) · [Standalone TeX](paper/smooth-twistor-germs-en-v1.1.tex) · [Changes](CHANGELOG.md)

<img src="overview/figures/protected-disk.png" alt="A maximal disk is rescaled and extended. Its central data survive the extension and recover the local geometry." width="610">

*Recovering a smooth vacuum germ.* The extension preserves the data on the inner ball. After evolution, the dashed arrow identifies the common region at its original physical scale.

The [original checks](computations/README.md) and [additional experiments](additional-computations/paper3-smooth-twistor-additional-computations-2026-11-24-r2/README.md) give separate instructions, inputs and reference results. The additional package was verified with 56 jobs and 8178 matching scientific files. Both guides are accessible from the paper's computational supplement paragraph.

## Distribution

The version 1.1 [release](https://github.com/lioristhmus/smooth-twistor-germs/releases/tag/v1.1) includes the paper and computational supplements. The [version 1.1 DOI](https://doi.org/10.5281/zenodo.24498374) identifies this edition. The [concept DOI](https://doi.org/10.5281/zenodo.24385871) identifies the series. The [version 1.0 DOI](https://doi.org/10.5281/zenodo.24385872), [original release](https://github.com/lioristhmus/smooth-twistor-germs/releases/tag/v1.0) and [previous Hexagon edition](https://hexagonmath.org/2611.00698v2) identify the earlier work.

| Download | Contents |
|---|---|
| [smooth-twistor-germs-en-v1.1.pdf](https://github.com/lioristhmus/smooth-twistor-germs/releases/download/v1.1/smooth-twistor-germs-en-v1.1.pdf) | Standalone paper |
| [smooth-twistor-germs-v1.1.zip](https://github.com/lioristhmus/smooth-twistor-germs/releases/download/v1.1/smooth-twistor-germs-v1.1.zip) | Complete snapshot with PDF, sources and both supplements |
| [smooth-twistor-germs-source-v1.1.zip](https://github.com/lioristhmus/smooth-twistor-germs/releases/download/v1.1/smooth-twistor-germs-source-v1.1.zip) | Markdown, TeX, computations and citation metadata |
| [smooth-twistor-germs-computations-v1.0.zip](https://github.com/lioristhmus/smooth-twistor-germs/releases/download/v1.0/smooth-twistor-germs-computations-v1.0.zip) | Original exact checks in their archived package |
| [paper3-smooth-twistor-additional-computations-2026-11-24-r2.zip](https://github.com/lioristhmus/smooth-twistor-germs/releases/download/v1.1/paper3-smooth-twistor-additional-computations-2026-11-24-r2.zip) · [checksum](https://github.com/lioristhmus/smooth-twistor-germs/releases/download/v1.1/paper3-smooth-twistor-additional-computations-2026-11-24-r2.zip.sha256) | Additional experiments with their standalone runner |
| [SHA256SUMS](https://github.com/lioristhmus/smooth-twistor-germs/releases/download/v1.1/SHA256SUMS) | Digests of distribution files |

With all release assets in one directory, verify them with `shasum -a 256 -c SHA256SUMS` before extracting. From the root of the extracted full or source ZIP verify its own manifest with the same command. To typeset the paper, run `TZ=UTC pdflatex -no-shell-escape smooth-twistor-germs-en-v1.1.tex` three times from its paper directory.

## Citation and terms

Lior Isthmus (2026), *A two-chirality twistor correspondence for smooth Lorentzian Ricci-flat germs*, version 1.1. [Citation File Format](CITATION.cff) · [BibTeX](citation.bib) · [Licenses](LICENSES.md)
