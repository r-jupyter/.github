# AGENTS.md

Instructions for coding agents and contributors. This repository holds
the profile of the r-jupyter organisation, `profile/README.md`, which
GitHub shows on https://github.com/r-jupyter. This file is public.

## The profile

- **The thread:** R as a first-class citizen in Jupyter. The kernel,
  xeus-r, stays in jupyter-xeus; this organisation holds what grows
  around it.
- **Grouped by feature, not by kind of package.** A visitor looks for
  what they can do. A feature that needs an R package and a JupyterLab
  extension is one entry that lists both and says that both are needed.
  The two READMEs link to each other.
- **Order:** hera first, as what the others build on; then the features;
  then experiments.
- **Names nobody** for now, by decision of the owner.
- Every change to the profile is a pull request that the owner merges.

## Keeping it current

- Change routinely: a new repository added to its feature, or to
  experiments; a description that became false.
- Change only on request: the thread, the grouping, who is named.
- The line "Nothing here is released yet" goes when xeus-r 0.12.0 and the
  first packages are released. Say then where to install them from.
- Update "Last reviewed" at each review. Review after a release or a
  change of direction.

## Naming conventions in r-jupyter

- JupyterLab extensions: repository and PyPI `jupyterlab-r-<feature>`,
  npm `@r-jupyter/jupyterlab-<feature>`, MIME types
  `application/vnd.r-jupyter.<feature>+json`.
- R packages use dotted names, such as `jupyter.htmlwidgets`.
- An R package and its extension speak a versioned protocol, documented
  in `PROTOCOL.md` in the repository of the side that defines it: the
  extension's when the protocol serves that extension (jupyterlab-r-htmlwidget),
  the R package's when any frontend may implement it (jupyter.notifications).
