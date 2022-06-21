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