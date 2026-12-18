# From hypersurface twistor classes to smooth vacuum germs

Lior Isthmus · Overview v1.0 · Revised 18 December 2026

[Read the PDF](smooth-twistor-germs-overview-v1.0.pdf) · [Markdown and MathJax source](smooth-twistor-germs-overview-v1.0.md) · [Standalone TeX](smooth-twistor-germs-overview-v1.0.tex) · [Bibliography](references.json)

This overview has its own version. For the other three papers, see the [illustrated overviews](https://github.com/lioristhmus#start-with-the-illustrated-overviews).

## Reference edition

Paper 3 · [v1.1](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.md) · [Original PDF](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.pdf) · Proof guide on page 8

- Manuscript Git blob `0157dc216f0cca994d066b93fc70376c2de7a347`
- Manuscript SHA-256 `71c7ca189f5dfae30997de3cac819ab7a6603a0a983626983050308b0cddf070`

Page 1 distinguishes the small normalized data from the arbitrary smooth vacuum germ they can represent. Page 4 relates the sign convention of the constraint in Paper 2 to the decay in Paper 3, Theorem A.7. This explains the restriction to zero cosmological constant in this construction. Page 5 describes how the protected disk and physical scale are recovered. Page 6 asks how the same point evaluation can be compared on different spacelike slices.

The analytic comparison follows Paper 1 v1.1. Page 8 links to the global smooth wave construction of Paper 4.

## Figures

| Figure | Editable TikZ | Vector artwork | Markdown image |
| --- | --- | --- | --- |
| 1 | [three-contact-responses.tex](figures/three-contact-responses.tex) | [PDF](figures/three-contact-responses.pdf) | [PNG](figures/three-contact-responses.png) |
| 2 | [protected-disk.tex](figures/protected-disk.tex) | [PDF](figures/protected-disk.pdf) | [PNG](figures/protected-disk.png) |

## Rebuilding the PDF

The standalone TeX file includes the typeset references and uses the vector PDFs in [figures/](figures/). To reproduce the document in a clean directory, copy the TeX file and the figures folder there. With TeX Live 2026, run the following in that directory.

~~~sh
for pass in 1 2 3; do
  SOURCE_DATE_EPOCH=1797552000 pdflatex -no-shell-escape -interaction=nonstopmode -halt-on-error smooth-twistor-germs-overview-v1.0.tex || break
done
~~~

The Markdown source uses the PNG illustrations. Each figure also has an editable TikZ source.

## License

Lior Isthmus, 2026. This overview, its sources and its figures are licensed under [CC BY 4.0](../LICENSE-CC-BY-4.0.txt).
