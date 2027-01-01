# AGENTS.md

Instructions for coding agents and contributors. This repository holds
the profile of the r-jupyter organisation, `profile/README.md`, which
GitHub shows on https://github.com/r-jupyter, and its avatar, in
`avatar/`. This file is public.

## The profile

- **The thread:** R as a first-class citizen in Jupyter. The kernel,
  xeus-r, stays in jupyter-xeus; this organisation holds what grows
  around it.
- **Grouped by feature, not by kind of package.** A visitor looks for
  what they can do. A feature that needs an R package and a JupyterLab
  extension is one entry that lists both and says that both are needed.
  The two READMEs link to each other.
- **Order:** hera first, as what the others build on; then the features;
  then experiments. Released features come before those in development.
- **Names nobody** for now, by decision of the owner.
- Every change to the profile is a pull request that the owner merges.

## The avatar

- The eye of a peacock feather, Hera's bird, with three of Jupiter's moons
  around it: `avatar/README.md` says why.
- Changes only on request. It is a drawing of its own: it uses neither
  Jupyter's logo nor R's.
- The SVGs are the sources. Render the PNGs again after changing them, as
  `avatar/README.md` shows; the owner uploads the new one by hand.

## Keeping it current

- Change routinely: a new repository added to its feature, or to
  experiments; a description that became false.
- Change only on request: the thread, the grouping, who is named.
- A feature moves from "In development" to "Released" when both its halves
  are on conda-forge.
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
