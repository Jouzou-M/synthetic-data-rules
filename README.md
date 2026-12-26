# Artificial data that obeys your rules

<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="docs/thesis-figure-dark.svg"><img src="docs/thesis-figure-light.svg" width="620" alt="Rows that say a patient was discharged before being admitted are moved to the nearest values that obey the rule"></picture>
</p>

**Interactive Constraint Specification for Synthetic Tabular Data Generation.** MSc individual project, Imperial College London (2026), supervised by Dr Eleonora Giunchiglia.

**[Try the live app](https://thesis-dashboard-five.vercel.app)** (free, make an account) · **[Read the dissertation](dissertation.pdf)** (108 pages)

Artificial (synthetic) data lets you share the shape of a dataset without sharing anyone's real rows. But the models that generate it don't know the rules of your world: they will happily produce a patient discharged before being admitted.

This web app fixes that for people who don't code. You upload a table, write rules in plain English, pick one of four generative models, and get data where every row obeys every rule.

<p align="center"><img src="docs/screenshot.png" width="480" alt="Writing a rule in the app"></p>

## What it does

- **Three ways to write a rule:** plain English, a form, or a formula. An impossible set of rules is refused before any model trains.
- **Four generators:** CTGAN, TVAE, TabDDPM and GReaT (a language model).
- **Either/or rules** as well as simple ones. The published library this builds on keeps only the first option of an either/or rule, so I wrote that part.
- **Quality scores beside every result**, so you can see what the rules cost you.

## Results

| | |
|---|---|
| Rows obeying the rules, after enforcement | **100%** in all 93 runs (four models, four rule sets, three seeds, two rounds) |
| Rows obeying the rules, without it | as low as **1.8%** |
| Effect on data quality | smaller than the noise in the quality score itself |
| Cost | under one second per 100,000 rows |
| Usability test (9 people, 6 of them non-programmers) | **81.4 / 100** on the System Usability Scale; all 27 tasks completed without help |

**What it doesn't do:** rules on text columns are not supported, and for either/or rules the 100% is measured, not mathematically proved.

## Built with

React, TypeScript and Vite · FastAPI · PyTorch · SDV and be-great · Modal for training. The app's code is private while it is live; I'm happy to walk through it.

The rule enforcement for simple rules is the Constraint Layer of Stoian et al. (ICLR 2024), through their PiShield library.
