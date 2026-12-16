# r-jupyter

R as a first-class citizen in Jupyter.

The Jupyter kernel for R is [xeus-r](https://github.com/jupyter-xeus/xeus-r),
in the jupyter-xeus organisation. Here are the pieces around it.

Nothing here is released yet. Most of it needs xeus-r 0.12.0.

**Extending the kernel:** [hera](https://github.com/r-jupyter/hera) gives R objects rich
representations, publishes display data and opens comms. The kernel works
without it; the packages below build on it.

**htmlwidgets:** leaflet maps, DT tables and other
[htmlwidgets](https://www.htmlwidgets.org/) as live widgets that can send
inputs back to R. You need both:

- [jupyter.htmlwidgets](https://github.com/r-jupyter/jupyter.htmlwidgets), the R package that sends
  them;
- [jupyterlab-r-htmlwidget](https://github.com/r-jupyter/jupyterlab-r-htmlwidget), the JupyterLab
  extension that renders them.

**Errors:** [jupyterlab-r-errors](https://github.com/r-jupyter/jupyterlab-r-errors) shows R errors as
panels, the message with cli's markup on one side and the backtrace on the
other. It uses the error data that xeus-r sends.

**Progress (design only):** [jupyterlab-r-progress](https://github.com/r-jupyter/jupyterlab-r-progress)
will show the progress of R code on the running cell and in the status bar,
rather than as text bars in its output.

**Experiments:** [jupyter.widgets.base](https://github.com/r-jupyter/jupyter.widgets.base),
[jupyter.widgets.controls](https://github.com/r-jupyter/jupyter.widgets.controls) and
[jupyter.widgets.generate](https://github.com/r-jupyter/jupyter.widgets.generate): Jupyter widgets
from R. Proofs of concept.

Questions and ideas: the issues of each repository, or
[xeus-r's](https://github.com/jupyter-xeus/xeus-r/issues) for the kernel.
New extensions, capabilities an extension needs from the kernel, and
ideas that span several projects: the [roadmap](https://github.com/r-jupyter/roadmap).
Extensions don't need to live here to be part of the ecosystem.

_Last reviewed: December 2026._
