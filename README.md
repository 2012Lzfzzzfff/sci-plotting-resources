# Scientific Plotting and Slides Resources

A curated list of tools for scientific figures, colour maps, schematics, slides and posters, aimed at engineering and physics research (thermal management, simulation, surrogate modelling).

- Every repository was confirmed to exist through the GitHub API on 2026-11-28. Star counts and last-update months come from the same query.
- Stars are shown with k for thousands, e.g. 9.4k is about 9,400.
- Start here: SciencePlots, tueplots, cmcrameri and Rougier's visualisation book; gemini for posters.

## A. Publication figures with matplotlib

| Repository | Stars | Last update | Notes |
| --- | --- | --- | --- |
| [garrettj403/SciencePlots](https://github.com/garrettj403/SciencePlots) | 9.4k | 2026-06 | Journal styles (science, ieee, nature) in one line of code |
| [pnkraemer/tueplots](https://github.com/pnkraemer/tueplots) | 763 | 2026-11 | Sets figure size and font size for journal columns, posters and slides |
| [Ultraplot/UltraPlot](https://github.com/Ultraplot/UltraPlot) | 348 | 2026-11 | Multi-panel layouts and shared colour bars; successor to the unmaintained [proplot](https://github.com/proplot-dev/proplot) (last update 2025-02) |
| [nschloe/matplotx](https://github.com/nschloe/matplotx) | 847 | 2023-01 | Extra styles and line labels at curve ends; rarely updated |
| [cphyc/matplotlib-label-lines](https://github.com/cphyc/matplotlib-label-lines) | 336 | 2026-11 | Labels written directly on curves, useful for parameter sweeps with many lines |
| [Phlya/adjustText](https://github.com/Phlya/adjustText) | 1.7k | 2026-06 | Moves text labels automatically to avoid overlaps, e.g. when annotating literature data |
| [ponnhide/patchworklib](https://github.com/ponnhide/patchworklib) | 434 | 2026-10 | Compose multi-panel figures with expressions like `a\|b/c` |
| [rgerum/pylustrator](https://github.com/rgerum/pylustrator) | 904 | 2026-09 | Adjust the layout with the mouse and write the changes back as code, so the figure stays script-generated |
| [nschloe/tikzplotlib](https://github.com/nschloe/tikzplotlib) | 2.6k | 2024-08 | Export to PGFplots for LaTeX/Overleaf; rarely updated, check compatibility |

## B. Colour maps and palettes

For temperature fields and other continuous variables, use perceptually uniform colour maps instead of jet; they also work for colour-blind readers.

| Repository | Stars | Last update | Notes |
| --- | --- | --- | --- |
| [callumrollo/cmcrameri](https://github.com/callumrollo/cmcrameri) | 240 | 2026-11 | Crameri scientific colour maps, well suited to temperature fields |
| [1313e/CMasher](https://github.com/1313e/CMasher) | 499 | 2026-10 | Similar, with a larger set of maps |
| [jiffyclub/palettable](https://github.com/jiffyclub/palettable) | 817 | 2025-08 | Discrete palettes (ColorBrewer, Tableau and others), useful for multi-line plots |

## C. Learning material

| Repository | Stars | Last update | Content |
| --- | --- | --- | --- |
| [rougier/scientific-visualization-book](https://github.com/rougier/scientific-visualization-book) | 11.7k | 2026-01 | Open-access book on scientific visualisation with matplotlib; source code for every figure |
| [matplotlib/cheatsheets](https://github.com/matplotlib/cheatsheets) | 7.8k | 2026-08 | Official cheat sheets |
| [jbmouret/matplotlib_for_papers](https://github.com/jbmouret/matplotlib_for_papers) | 2.2k | 2022-11 | Tutorial on publication-quality figures |
| [rougier/ten-rules](https://github.com/rougier/ten-rules) | 307 | 2023-04 | Code for the paper "Ten simple rules for better figures" |

## D. Schematics, field plots and data extraction

| Repository | Stars | Last update | Notes |
| --- | --- | --- | --- |
| [pyvista/pyvista](https://github.com/pyvista/pyvista) | 3.9k | 2026-11 | 3D field and mesh visualisation, e.g. temperature fields exported from COMSOL or OpenFOAM |
| [MPh-py/MPh](https://github.com/MPh-py/MPh) | 614 | 2026-08 | Drive COMSOL from Python and export results |
| [cdelker/schemdraw](https://github.com/cdelker/schemdraw) | 288 | 2026-11 | Circuit diagrams in code, e.g. thermal resistance networks and equivalent circuits |
| [janosh/diagrams](https://github.com/janosh/diagrams) | 717 | 2026-11 | TikZ diagrams of physics, chemistry and ML concepts, with editable source |
| [HarisIqbal88/PlotNeuralNet](https://github.com/HarisIqbal88/PlotNeuralNet) | 25k | 2023-08 | Neural network architecture diagrams in LaTeX |
| [PetarV-/TikZ](https://github.com/PetarV-/TikZ) | 1.4k | 2023-05 | Large collection of ML-related TikZ figures |
| [automeris-io/WebPlotDigitizer](https://github.com/automeris-io/WebPlotDigitizer) | 3.2k | 2026-07 | Extract data points from published figures |
| [jgraph/drawio-desktop](https://github.com/jgraph/drawio-desktop) | 64k | 2026-11 | Desktop draw.io for flowcharts and structure diagrams |

## E. Slides and posters

| Repository | Stars | Last update | Notes |
| --- | --- | --- | --- |
| [gitbrent/PptxGenJS](https://github.com/gitbrent/PptxGenJS) | 6.4k | 2025-11 | Generate PowerPoint files with JavaScript |
| [scanny/python-pptx](https://github.com/scanny/python-pptx) | 3.6k | 2024-08 | Python equivalent; places matplotlib figures straight into pptx |
| [quarto-dev/quarto-cli](https://github.com/quarto-dev/quarto-cli) | 6.2k | 2026-11 | One Markdown source for papers, reveal.js slides and web pages |
| [slidevjs/slidev](https://github.com/slidevjs/slidev) | 50k | 2026-11 | Slides in Markdown with equations and code highlighting |
| [marp-team/marp-cli](https://github.com/marp-team/marp-cli) | 4.0k | 2026-09 | Markdown to pptx/pdf, the lightest option |
| [hakimel/reveal.js](https://github.com/hakimel/reveal.js) | 73k | 2026-09 | HTML presentation framework |
| [matze/mtheme](https://github.com/matze/mtheme) | 6.9k | 2022-11 | Metropolis beamer theme, common for academic talks |
| [anishathalye/gemini](https://github.com/anishathalye/gemini) | 1.3k | 2026-11 | Modern beamerposter theme for conference posters |
| [tshoang/beamerthemeSouthampton](https://github.com/tshoang/beamerthemeSouthampton) | 0 | 2018-01 | Unofficial University of Southampton beamer theme, for reference only |
| [owlas/sotonbeamer](https://github.com/owlas/sotonbeamer) | 5 | 2016-03 | Same, older |
| [ManimCommunity/manim](https://github.com/ManimCommunity/manim) | 43k | 2026-11 | Maths and physics animations for talks and teaching |

## F. AI-generated figures and slides

These tools are new and vary in quality. A third-party agent skill is a set of instructions and scripts for an AI assistant: read its `SKILL.md` and scripts before installing it.

| Repository | Stars | Last update | Notes |
| --- | --- | --- | --- |
| [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | 58.7k | 2026-11 | Collection of scientific agent skills, including visualisation |
| [Haojae/scipilot-figure-skill](https://github.com/Haojae/scipilot-figure-skill) | 2.9k | 2026-06 | Publication-grade figure skill for Claude Code |
| [Alto-R/nature-figure-craft](https://github.com/Alto-R/nature-figure-craft) | 261 | 2026-11 | Scientific figure skill |
| [lgwrightlab/schematic-figure](https://github.com/lgwrightlab/schematic-figure) | 220 | 2026-10 | Skill that draws vector scientific schematics |
| [Dsadd4/AgentFigureGallery](https://github.com/Dsadd4/AgentFigureGallery) | 188 | 2026-09 | Drop-in plotting skill for coding agents |
| [llmsresearch/paperbanana](https://github.com/llmsresearch/paperbanana) | 2.5k | 2026-09 | Open-source implementation of Google's PaperBanana for academic illustrations |
| [HKUDS/Paper2Slides](https://github.com/HKUDS/Paper2Slides) | 3.9k | 2026-05 | Paper to slides in one click |
| [Paper2Poster/Paper2Poster](https://github.com/Paper2Poster/Paper2Poster) | 4.1k | 2026-11 | Paper to poster (NeurIPS 2025) |
| [showlab/Paper2Video](https://github.com/showlab/Paper2Video) | 2.4k | 2026-03 | Paper to video |
