# gel-reaction-diffusion: session guide

Read this first in every session, and update it when the status changes. Status as of 2026-12-22, from the repository itself.

## What this is

Reaction and diffusion in hydrogels for separating critical materials, with sample preparation on Science Jubilee. Author on GitHub: zrwylie.

## Objectives

Understand reaction diffusion in gels, and speed up sample preparation with Jubilee (from the README). Next steps are not written down in this repository. **Ask Lilo Pozzo or the maintainer before starting new work.**

## Status

- Early stage: six commits, last change 2025-11-13.
- There is a one-dimensional model and a gel recipe calculation.
- `jubilee-campaign/` has **reference notebooks only**, no campaign of its own yet.

## Where things are

| File | Contents |
|---|---|
| `reaction-diffusion-modeling/ReactionDiffusionModeling.ipynb` | 1D model and animations |
| `jubilee-campaign/Reference/PolyacrylamidePrep.ipynb` | Gel recipe |
| `jubilee-campaign/Reference/` (others) | Copies from other projects, as examples |

## Working here

The model needs numpy, scipy and matplotlib. For the robot: install [science-jubilee](https://github.com/machineagency/science-jubilee) in the same environment.

## Known gaps

- README has two sentences: no installation or maintainer.
- No environment file.
- `.ipynb_checkpoints` folders are committed.

## Rules

- **Never move a real robot without a clear go-ahead for that run.** Test in simulation first. The person at the machine starts it, with a hand near the emergency stop.
- Never invent offsets, calibration values or concentrations. They are measured at the machine.
- Changes go through a branch and a pull request. The maintainer decides what is merged.
- Follow the group's [repository guide](https://github.com/pozzo-research-group/.github/blob/main/REPOSITORY_GUIDE.md). No passwords, raw data or large files.
