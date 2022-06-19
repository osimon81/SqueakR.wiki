Welcome to the SqueakR wiki!

## Resources

This page serves as a hub for `SqueakR` resources:

-   The `SqueakR` [pkgdown website](https://osimon81.github.io/SqueakR/ "SqueakR Pkgdown Website on GitHub") available through GitHub. Detailed information about its functions can be found under the [Reference](https://osimon81.github.io/SqueakR/reference/index.html "Reference tab on pkgdown") tab. The [Get started](https://osimon81.github.io/SqueakR/articles/SqueakR.html "Getting started tab on pkgdown") the recommended site for learning how to use the package.

-   The [main `SqueakR` Package repository](https://github.com/osimon81/SqueakR "The GitHub repository for SqueakR"), and the corresponding [Wiki](https://github.com/osimon81/SqueakR/wiki "SqueakR Wiki") and [Discussions](https://github.com/osimon81/SqueakR/discussions "Discussions page for SqueakR repo") sections.

    -   **This Discussions section** under the main SqueakR repository will be the forum for announcements, discussions, and troubleshooting anything related to either SqueakR or the Shiny SqueakR Dashboard.

    -   However, *both sites have separate wikis,* to keep documentation organized.

-   The [Shiny `SqueakR` Dashboard repository](https://github.com/osimon81/SqueakR-Dashboard "Repository for Shiny SqueakR Dashboard"), and the accompanying [Wiki](https://github.com/osimon81/SqueakR-Dashboard/wiki "SqueakR-Dashboard Wiki") section, which contains documentation for running analysis and visualizing data through the `SqueakR` Shiny dashboard.

-   The [`SqueakR`](https://cran.r-project.org/package=SqueakR "SqueakR Website on CRAN") package itself, and documentation describing its functions, on CRAN.

## General Workflow for SqueakR

```
                                     ┌─────────────────────────┐
                                     │                         │
                                     │   Record data for       │◄──────────────────────────────────────────────────────────┐
                                     │   experimental groups   │                                                           │
                                     │                         │                                                           │
     ┌───────────────────────┐       └──────┬──────┬───────────┘            ┌───────────────────────────────────┐          │
     │                       │              │      │                        │                                   │          │
     │  (Optional)           │              │      │                        │  Use SqueakR to pre-plot exported │          │
     │                       │              │      │                        │  files as standard ethnograms     │          │
     │  Enter data fila      │ ◄────────────┘      │     ┌────────────────► │                                   │          │
     │  metadata in Google   │                     │     │                  │  (Ensuring the appropriate        │          │
     │  sheets (if using     │                     │     │                  │  timepoints were selected for     │          │
     │  fully-automatic      │                     │     │                  │  analysis)                        │          │
     │  pipeline)            │                     │     │                  │                                   │          │
     │                       │                     ▼     │                  └───────────────┬───────────────────┘          │
     └───────────┬───────────┘      ┌────────────────────┴────────┐                         │                              │
                 │                  │                             │◄────────────────────────┘                              │
                 │                  │   Detect calls in audio     │                                                        │
                 │                  │   files using DeepSqueak    │     ┌─────────────────────┐                            │
                 │                  │                             ├────►│ Syntax analysis and ├───┐                        │
┌────────────────┴────────────┐     └──────────────┬──────────────┘     │ call classification │   │                        │
│                             │                    │         ▲          └─────────────────────┘   │                        │
│  Create experiment using    │                    │         │                                    │                        │
│  SqueakR and loading data   │                    │         │                                    │                        │
│ (automatically or semi-     ├────────────────────┘         └────────────────────────────────────┘                        │
│automatically) using pipeline│                                                                                            │
│                             │                                                     ┌──────────────────────┐               │
│  Save  experiment locally   │                                                     │ Inspecting experiment│               │
│  or on cloud server         │                                              ┌─────►│    for outliers      ├─────┐         │
└─────────────┬───────────────┘                                              │      │                      │     │         │
              │                 ┌─────────────────────────────────────┐      │      └──────────────────────┘     │         │
              │                 │                                     │      │                                   │         │
              │                 │ Load experiment object into RStudio ├──────┘      ┌──────────────────────┐     │         │
              │                 │ using, plotting visualizations if   │             │                      │     │         │
              └────────────────►│ necessary (either using code in     │             │ Analyzing call feat- │     ▼         │
                                │ the console, or from the SqueakR    ├────────────►│ -ures between groups ├───────────────┤
                                │ Dashboard, without code)            │             │                      │          ▲    │
                                │                                     ├──────┐      │ (Dashboard or code)  │          │    │
                                └─────────────────────────────────────┘      │      └──────────────────────┘          │    │
                                                                             │                                        │    │
                                                                             │      ┌───────────────────────┐         │    │
                                                                             │      │ Export plots for      │         │    │
                                                                             └─────►│ sharing tentative     ├─────────┘    │
         ┌───              ───┐                                                     │ results               │              │
         │                    │                                                     └───────────────────────┘              │
         │  SqueakR Workflow  │                                                                                            │
         │                    │                                                                                            │
         └───              ───┘               ┌────────────────────┐                                                       │
                                              │                    │                                                       │
                                              │                    │                                                       │
                                              │      Results!      │◄──────────────────────────────────────────────────────┘
                                              │                    │
                                              │                    │
                                              └────────────────────┘

```

## Contact

If you have any questions that cannot be answered through any of these ways, feel free to contact me at [simon.ogundare\@columbia.edu](mailto:simon.ogundare@columbia.edu), and I'll get back to you as soon as possible.
