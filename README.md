<h1 align="center">Ansys Maxwell 2024 R2 - 3D Electromagnetic Field Simulation on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2ea44f?style=flat&labelColor=24292e" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-ffa500?style=flat&labelColor=24292e" alt="Release v1.0"></p>
​
<p align="center"><i>Ansys Maxwell 2024 R2 - electromagnetic field simulation, motor design, wireless power, transformer modeling</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="Ansys Maxwell 2024 R2 on Windows, reference page banner" width="100%"></p>

<h2 align="center">⬇️ Setup Assistant</h2>

<p align="center">
  <a href="https://stardata986.github.io/ansys-maxwell-2024-r2/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## In 60 seconds

* Ansys Maxwell 2024 R2 is Windows electromagnetic field simulation software for motors, transformers and wireless power components.
* On day one you open a project, assign materials, and run a magnetostatic or eddy current solve on your geometry.
* After you press Analyze, the solver reports field plots, torque, flux linkage and loss values in the message window.

## First 3 clicks

1. Click File > Open and load a sample project such as RMxprt or a Maxwell 3D design from the Examples folder.
2. Click Maxwell 3D > Analysis Setup > Add Solution Setup and confirm the adaptive pass settings for your solve.
3. Click Maxwell 3D > Analyze All to launch the solver and watch progress in the message manager.

## Keyboard shortcuts
​
| Shortcut | Action |
| --- | --- |
| Ctrl+N | New project |
| Ctrl+S | Save project |
| Ctrl+O | Open project |
| Ctrl+Z | Undo last action |
| F5 | Start analysis |
| Ctrl+R | Show or hide the model tree |
| Ctrl+Shift+M | Open material assignment dialog |
| Ctrl+E | Edit selected object properties |
| Ctrl+Shift+F | Fit view to model |
| F9 | Toggle field overlay plot |

## Next steps

* **Mesh refinement** - Open Mesh Operations and add a length-based refinement on the air gap for cleaner torque results.
* **Parameter sweep** - Add a design variable for magnet thickness and run Optimetrics to compare torque across values.
* **Field report templates** - Create a named expression for flux linkage so repeated solves report the same quantity.

## FAQ

### How do I switch from magnetostatic to transient solving?
Open Analysis Setup, right click the existing setup and choose Properties to change the solver type, then re-run Analyze All.

### Why does my torque result show large oscillations?
The air gap mesh is likely too coarse or the time step too large; refine the gap mesh and reduce the step size before re-solving.
​
### Can I export field results to another tool?
Yes, use Maxwell 3D > Fields > Export to write field data to a file, or use the Results template to save plots as images.

## Notes

Ansys and Maxwell are trademarks of Ansys, Inc. This page describes the Windows edition of Ansys Maxwell 2024 R2 and is provided for reference only; all product rights belong to their respective owners.

<!-- m:3906beedbb -->
