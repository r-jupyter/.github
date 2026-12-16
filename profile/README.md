# r-jupyter

R as a first-class citizen in Jupyter.

The Jupyter kernel for R is [xeus-r](https://github.com/jupyter-xeus/xeus-r),
in the jupyter-xeus organisation. Here are the pieces around it.

Nothing here is released yet. Most of it needs xeus-r 0.12.0.

**Extending the kernel:** [hera](https://github.com/r-jupyter/hera) gives R objects rich
representations, publishes display data and opens comms. The kernel works
without it; the packages below build on it.

**Everything at once:** [jupyter](https://github.com/r-jupyter/jupyter) attaches
the r-jupyter packages with `library(jupyter)`, as tidyverse does, and
`jupyter_sitrep()` says which features work in the notebook and how to install
what is missing. [jupyterlab-r](https://github.com/r-jupyter/jupyterlab-r)
installs every extension in one line, where JupyterLab runs. Extensions tell
R what they support through
[jupyterlab-frontend-capabilities](https://github.com/r-jupyter/jupyterlab-frontend-capabilities).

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

**Notifications:** `notify("Model fitted")` from R shows a notification in
JupyterLab, with JupyterLab's own toasts, while the cell is still running and
without writing to its output. You need both:

- [jupyter.notifications](https://github.com/r-jupyter/jupyter.notifications), the R package that
  sends them, and documents their protocol for any frontend;
- [jupyterlab-r-notifications](https://github.com/r-jupyter/jupyterlab-r-notifications), the
  JupyterLab extension that shows them.

**Status bar:** `status_item("Fitting")` from R shows an item in JupyterLab's
status bar, and updates it while the code runs. You need both:

- [jupyter.statusbar](https://github.com/r-jupyter/jupyter.statusbar), the R package;
- [jupyterlab-r-statusbar](https://github.com/r-jupyter/jupyterlab-r-statusbar), the
  JupyterLab extension.

**Progress (design only):** [jupyterlab-r-progress](https://github.com/r-jupyter/jupyterlab-r-progress)
will show the progress of R code on the running cell and in the status bar,
rather than as text bars in its output.

**Run (design only):** code in outputs, such as cli's `{.run}` links, becomes
clickable, with the user deciding what may run. You will need both
[jupyter.run](https://github.com/r-jupyter/jupyter.run), the R package, and
[jupyterlab-r-run](https://github.com/r-jupyter/jupyterlab-r-run), the
JupyterLab extension.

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
