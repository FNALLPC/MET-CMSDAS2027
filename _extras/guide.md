---
title: "Instructor Notes"
---

These notes are for the facilitators of the MET short exercise at CMSDAS LPC 2027.

## Setup

The exercises run in `CMSSW_14_0_7` on `cmslpc-el9`. Follow the [setup page](../setup.html) from a fresh area to test them the way a student would.

## Input Files

The input files are on the LPC EOS, under `/store/user/cmsdas/2027/short_exercises/MET`:

* `DYJetsToLL_M50_amcatnloFXFX.root`: Run 2 (2018) Z+jets MiniAOD simulation, used in the MET 101 and MET Calibrations episodes
* `cmsdas_met_exercise3.root`: input for the MET performance plots
* `cmsdas_met_METFilters1.root` and `cmsdas_met_METFilters2.root`: inputs for the event filter exercise

The 2027 folder is a link to the 2026 one. Do not use `rm -r` on it, and do not add new files through it.

## Repository

* `main` branch: CMSSW analyzers, configuration files and plotting scripts
* `gh-pages` branch: this website


{% include links.md %}
