# r-jupyter

R as a first-class citizen in Jupyter. Our website is
[paon.science](https://paon.science). *Paon* is French for peacock, the bird of
Hera 🦚

The Jupyter kernel for R is [xeus-r](https://github.com/jupyter-xeus/xeus-r),
in the jupyter-xeus organisation. Here are the pieces around it.

**[Try them in your browser](https://paon.science/demos/)**, with nothing to
install, or [get started](https://paon.science/get-started.html) on your
computer.

## Released

[hera](https://github.com/r-jupyter/hera) 1.0.0 extends the kernel: with it, R
packages give their objects rich representations, publish display data and open
comms. The kernel works without it, and the features below build on it.

A feature is an R package, where the kernel runs, and a JupyterLab extension,
where JupyterLab runs. You need both, unless the table says otherwise. These are
in version 0.1.0, and like xeus-r and hera, on conda-forge:

| Feature | R package | JupyterLab extension |
| --- | --- | --- |
| Data frames as tables, HTML as HTML, and you choose how | [jupyter.display](https://github.com/r-jupyter/jupyter.display) | [jupyterlab-r-display](https://github.com/r-jupyter/jupyterlab-r-display), optional |
| Errors as panels, with their causes and the backtrace | [jupyter.errors](https://github.com/r-jupyter/jupyter.errors), optional: shows the last one again | [jupyterlab-r-errors](https://github.com/r-jupyter/jupyterlab-r-errors) |
| Notifications, while the cell is still running | [jupyter.notifications](https://github.com/r-jupyter/jupyter.notifications) | [jupyterlab-r-notifications](https://github.com/r-jupyter/jupyterlab-r-notifications) |
| Items in the status bar | [jupyter.statusbar](https://github.com/r-jupyter/jupyter.statusbar) | [jupyterlab-r-statusbar](https://github.com/r-jupyter/jupyterlab-r-statusbar) |
| Progress on the cell, in a notification or in the status bar | [jupyter.progress](https://github.com/r-jupyter/jupyter.progress) | [jupyterlab-r-progress](https://github.com/r-jupyter/jupyterlab-r-progress) |

## In development

Not released yet. The [preview](https://github.com/r-jupyter/preview) builds and
runs what has been merged.

- **Everything at once:** [jupyter](https://github.com/r-jupyter/jupyter)
  attaches the packages with `library(jupyter)`, and
  [jupyterlab-r](https://github.com/r-jupyter/jupyterlab-r) installs the
  extensions.
- **Variables and completion:**
  [jupyter.variables](https://github.com/r-jupyter/jupyter.variables) shows the
  session in a panel, and
  [jupyter.completion](https://github.com/r-jupyter/jupyter.completion)
  completes code.
- **Widgets:**
  [jupyter.htmlwidgets](https://github.com/r-jupyter/jupyter.htmlwidgets) for
  leaflet, DT and other htmlwidgets, and
  [jupyter.widgets](https://github.com/r-jupyter/jupyter.widgets) for sliders,
  buttons and layouts.
- **Experiments:**
  [jupyter.conflicted](https://github.com/r-jupyter/jupyter.conflicted) resolves
  conflicts from the notebook, and
  [jupyter.run](https://github.com/r-jupyter/jupyter.run) makes code in outputs
  clickable.

## Take part

Questions and ideas go to the issues of each repository, or to
[xeus-r's](https://github.com/jupyter-xeus/xeus-r/issues) for the kernel. For
new extensions, and ideas that span several projects, there is the
[roadmap](https://github.com/r-jupyter/roadmap). Extensions don't need to live
here to be part of the ecosystem.

_Last reviewed: January 2027._
