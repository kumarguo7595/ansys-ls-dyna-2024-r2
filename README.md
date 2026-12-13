<h1 align="center">Ansys Ls Dyna 2024 R2 - Explicit FEA Solver for Windows 10/11</h1>
​
<p align="center"><img src="https://img.shields.io/badge/Status-Working-44cc11?style=flat&labelColor=1f2328" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-44cc11?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-0a7ea4?style=flat&labelColor=1f2328" alt="Version 2026"></p>

<p align="center"><i>Ansys Ls Dyna 2024 R2 - crash simulation, impact analysis, explicit solver, material modeling</i></p>

<p align="center"><img src="./assets/cover.png" alt="Ansys Ls Dyna 2024 R2 on Windows, reference page banner" width="100%"></p>

<h2 align="center">✅ Get Started on Windows</h2>

<p align="center">
  <a href="https://kumarguo7595.github.io/ansys-ls-dyna-2024-r2/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## In 60 seconds

* Explicit finite element solver for crash, impact and drop-test simulation on Windows desktop.
* Open a keyword deck, set run time and output interval, then submit the solve.
* Results land in d3plot and ASCII files, ready for LS-PrePost review.

## First 3 clicks

1. Click File > Open and load a keyword deck such as `main.k`.
2. Click Run > Keyword Check to validate the model before solving.
3. Click Start to submit the job and watch progress in the solver console.

## Keyboard shortcuts
​
| Shortcut | Action |
| --- | --- |
| Ctrl+N | New keyword file |
| Ctrl+O | Open keyword deck |
| Ctrl+S | Save keyword file |
| F5 | Run keyword check |
| F6 | Submit solve job |
| F7 | Open LS-PrePost |
| Ctrl+R | Restart from d3dump |
| Ctrl+T | Open Termination panel |
| Ctrl+D | Time step control dialog |
| Ctrl+L | Clear solver console |

## Next steps

* **Set the output interval** - Adjust DT and d3plot write frequency before longer runs.
* **Tune mass scaling** - Add explicit mass scaling to raise the stable time step on small elements.
* **Review in LS-PrePost** - Load d3plot files for fringe plots and animation playback.

## FAQ
​
### Can I run an LS-DYNA solve from a batch script?
Yes, the solver supports command-line submission, so you can pass a keyword deck and queue jobs without opening the GUI.

### Where do d3plot and d3dump files go?
They are written to the working directory set in the run panel, or to the folder named in `*DATABASE_BINARY_D3PLOT`.

### Does restart work after an interrupted solve?
Yes, restart from the d3dump file using Ctrl+R or the Restart command, and the run resumes from the last dump.

## Notes
​
Ansys and LS-DYNA are trademarks of Ansys, Inc. or its subsidiaries. This page provides quick-start guidance for licensed users; feature availability follows your Ansys license agreement.

<!-- m:e8b7232065 -->
