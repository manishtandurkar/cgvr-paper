# Resource-Pressure-Aware Adaptive Rendering for 3D Gaussian Splatting

Paper source is `paper.tex`, references are in `refs.bib`.

## Humanising split

- Manish Tandurkar: Abstract, Introduction, Related Work, Conclusion, Acknowledgment
- Manish H Parashar: System Design, Experimental Setup
- Nikhil N Bharadwaj: Results, Discussion and Limitations

## Rules while rewriting

- Edit only your own part, so merges stay clean. Pull before you start and before you push.
- Keep all numbers, units, `\cite{}`, `\ref{}` and `\label{}` commands exactly as they are.
- Do not make claims stronger. Keep the hedges ("to our knowledge", "we do not claim", "preliminary") and the reported limitations.
- Keep quotations from other papers word for word.
- Keep terms the same across parts: tier, headroom, resource-pressure-aware, policy, eviction.
- The abstract and conclusion repeat numbers from the Results section. If a result changes, tell the others.

## Build

```
pdflatex paper
bibtex paper
pdflatex paper
pdflatex paper
```
