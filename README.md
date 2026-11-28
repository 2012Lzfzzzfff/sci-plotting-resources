# 科研绘图与 Slides 代码库清单

面向工程和物理方向（热管理、仿真、代理模型）的科研出图、配色、示意图、幻灯片和海报工具整理。

- 所有仓库都在 2026-11-28 通过 GitHub API 确认存在，星数和最近更新月份取自同一次查询。
- 星数用 k 表示千，例如 9.4k 约为 9,400。
- 优先推荐：SciencePlots、tueplots、cmcrameri、Rougier 的可视化书；海报用 gemini。

## A. matplotlib 论文出图

| 仓库 | 星数 | 最近更新 | 说明 |
| --- | --- | --- | --- |
| [garrettj403/SciencePlots](https://github.com/garrettj403/SciencePlots) | 9.4k | 2026-06 | 一行代码切换 science、ieee、nature 等期刊风格 |
| [pnkraemer/tueplots](https://github.com/pnkraemer/tueplots) | 763 | 2026-11 | 按期刊栏宽、海报、幻灯片自动设置图尺寸和字号 |
| [Ultraplot/UltraPlot](https://github.com/Ultraplot/UltraPlot) | 348 | 2026-11 | 多子图排版、共享色标；接替已停更的 [proplot](https://github.com/proplot-dev/proplot)（最后更新 2025-02） |
| [nschloe/matplotx](https://github.com/nschloe/matplotx) | 847 | 2023-01 | 额外样式，曲线末端直接标注；更新较少 |
| [cphyc/matplotlib-label-lines](https://github.com/cphyc/matplotlib-label-lines) | 336 | 2026-11 | 标签直接写在曲线上，适合参数扫描的多条曲线 |
| [Phlya/adjustText](https://github.com/Phlya/adjustText) | 1.7k | 2026-06 | 自动避开文字重叠，适合标注文献数据点 |
| [ponnhide/patchworklib](https://github.com/ponnhide/patchworklib) | 434 | 2026-10 | 用 `a\|b/c` 这种写法拼多面板图 |
| [rgerum/pylustrator](https://github.com/rgerum/pylustrator) | 904 | 2026-09 | 鼠标调整布局并写回代码，图仍由脚本生成 |
| [nschloe/tikzplotlib](https://github.com/nschloe/tikzplotlib) | 2.6k | 2024-08 | 导出 PGFplots 在 LaTeX/Overleaf 里排版；更新较少，注意兼容性 |

## B. 配色

温度场等连续变量建议用感知均匀的色图代替 jet，色盲读者也能分辨。

| 仓库 | 星数 | 最近更新 | 说明 |
| --- | --- | --- | --- |
| [callumrollo/cmcrameri](https://github.com/callumrollo/cmcrameri) | 240 | 2026-11 | Crameri 科学色图，适合温度场 |
| [1313e/CMasher](https://github.com/1313e/CMasher) | 499 | 2026-10 | 同类，色图更多 |
| [jiffyclub/palettable](https://github.com/jiffyclub/palettable) | 817 | 2025-08 | ColorBrewer、Tableau 等离散配色，适合多条曲线 |

## C. 学习材料

| 仓库 | 星数 | 最近更新 | 内容 |
| --- | --- | --- | --- |
| [rougier/scientific-visualization-book](https://github.com/rougier/scientific-visualization-book) | 11.7k | 2026-01 | 开放获取的 matplotlib 科学可视化书，每张图附源码 |
| [matplotlib/cheatsheets](https://github.com/matplotlib/cheatsheets) | 7.8k | 2026-08 | 官方速查表 |
| [jbmouret/matplotlib_for_papers](https://github.com/jbmouret/matplotlib_for_papers) | 2.2k | 2022-11 | 论文级出图教程 |
| [rougier/ten-rules](https://github.com/rougier/ten-rules) | 307 | 2023-04 | 论文 "Ten simple rules for better figures" 的配套代码 |

## D. 示意图、场图、数据提取

| 仓库 | 星数 | 最近更新 | 说明 |
| --- | --- | --- | --- |
| [pyvista/pyvista](https://github.com/pyvista/pyvista) | 3.9k | 2026-11 | 3D 场和网格可视化，可画 COMSOL/OpenFOAM 导出的温度场 |
| [MPh-py/MPh](https://github.com/MPh-py/MPh) | 614 | 2026-08 | 用 Python 驱动 COMSOL 并导出结果 |
| [cdelker/schemdraw](https://github.com/cdelker/schemdraw) | 288 | 2026-11 | 用代码画电路图，可画热阻网络和等效电路 |
| [janosh/diagrams](https://github.com/janosh/diagrams) | 717 | 2026-11 | 物理、化学、ML 概念图的 TikZ 合集，源码可改 |
| [HarisIqbal88/PlotNeuralNet](https://github.com/HarisIqbal88/PlotNeuralNet) | 25k | 2023-08 | 用 LaTeX 画神经网络结构图 |
| [PetarV-/TikZ](https://github.com/PetarV-/TikZ) | 1.4k | 2023-05 | 大量 ML 相关 TikZ 图源码 |
| [automeris-io/WebPlotDigitizer](https://github.com/automeris-io/WebPlotDigitizer) | 3.2k | 2026-07 | 从文献图里提取数据点 |
| [jgraph/drawio-desktop](https://github.com/jgraph/drawio-desktop) | 64k | 2026-11 | draw.io 桌面版，画流程图和结构示意图 |

## E. Slides 和海报

| 仓库 | 星数 | 最近更新 | 说明 |
| --- | --- | --- | --- |
| [gitbrent/PptxGenJS](https://github.com/gitbrent/PptxGenJS) | 6.4k | 2025-11 | 用 JavaScript 生成 PowerPoint |
| [scanny/python-pptx](https://github.com/scanny/python-pptx) | 3.6k | 2024-08 | Python 版，可直接把 matplotlib 图放进 pptx |
| [quarto-dev/quarto-cli](https://github.com/quarto-dev/quarto-cli) | 6.2k | 2026-11 | 一份 Markdown 同时出论文、reveal.js 幻灯片和网页 |
| [slidevjs/slidev](https://github.com/slidevjs/slidev) | 50k | 2026-11 | Markdown 写幻灯片，支持公式和代码高亮 |
| [marp-team/marp-cli](https://github.com/marp-team/marp-cli) | 4.0k | 2026-09 | Markdown 转 pptx/pdf，最轻量 |
| [hakimel/reveal.js](https://github.com/hakimel/reveal.js) | 73k | 2026-09 | HTML 幻灯片框架 |
| [matze/mtheme](https://github.com/matze/mtheme) | 6.9k | 2022-11 | Metropolis beamer 主题，学术报告常用 |
| [anishathalye/gemini](https://github.com/anishathalye/gemini) | 1.3k | 2026-11 | 现代风格 beamerposter 海报主题 |
| [tshoang/beamerthemeSouthampton](https://github.com/tshoang/beamerthemeSouthampton) | 0 | 2018-01 | 非官方 Southampton beamer 主题，只供参考 |
| [owlas/sotonbeamer](https://github.com/owlas/sotonbeamer) | 5 | 2016-03 | 同上，较旧 |
| [ManimCommunity/manim](https://github.com/ManimCommunity/manim) | 43k | 2026-11 | 数学和物理动画，可用于报告和教学 |

## F. AI 生成科研图或幻灯片

这一类比较新，质量参差不齐。第三方 agent skill 本质上是给 AI 助手的指令加脚本，安装前先读一遍 `SKILL.md` 和脚本。

| 仓库 | 星数 | 最近更新 | 说明 |
| --- | --- | --- | --- |
| [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | 58.7k | 2026-11 | 科研 agent skills 合集，含可视化相关 skill |
| [Haojae/scipilot-figure-skill](https://github.com/Haojae/scipilot-figure-skill) | 2.9k | 2026-06 | 面向 Claude Code 的论文级出图 skill |
| [Alto-R/nature-figure-craft](https://github.com/Alto-R/nature-figure-craft) | 261 | 2026-11 | 科研出图 skill |
| [lgwrightlab/schematic-figure](https://github.com/lgwrightlab/schematic-figure) | 220 | 2026-10 | 生成矢量科研示意图的 skill |
| [Dsadd4/AgentFigureGallery](https://github.com/Dsadd4/AgentFigureGallery) | 188 | 2026-09 | 可直接接入 coding agent 的作图 skill |
| [llmsresearch/paperbanana](https://github.com/llmsresearch/paperbanana) | 2.5k | 2026-09 | 开源复现 Google 的 PaperBanana，自动生成学术插图 |
| [HKUDS/Paper2Slides](https://github.com/HKUDS/Paper2Slides) | 3.9k | 2026-05 | 论文一键转幻灯片 |
| [Paper2Poster/Paper2Poster](https://github.com/Paper2Poster/Paper2Poster) | 4.1k | 2026-11 | 论文转海报，NeurIPS 2025 |
| [showlab/Paper2Video](https://github.com/showlab/Paper2Video) | 2.4k | 2026-03 | 论文转视频 |
