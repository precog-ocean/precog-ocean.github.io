---
title: "Getting started with ```precog-esgf-intake```: a guide to searching and downloading ESM outputs
using our CLI software"
date: 2026-11-11
author: Leo Bertini
author_profile: true
categories:
  - blog
tags:
  - ESGF Datasets
  - Coding and Data Management
  - precog-esgf-intake
header:
  overlay_image: /assets/images/Globe_Grid.png
  overlay_filter: "0.5"
  overlay_color: "#103280"
layout: single
author_profile: true
read_time: true
comments: false
share: true
related: true
tagline: "" #this stops the first paragraph/line appearing in the header!

---

## Table of Contents

- [What beginners can learn here](#what-beginners-can-learn-here)
  - [Takeaways](#takeaways)
- [Workflow overview](#workflow-overview)
  - [Part 1. Installation](#part-1-installation)
  - [Part 2. Getting familiarised with `precog-esgf-intake`](#part-2-getting-familiarised-with-precog-esgf-intake)
- [You got the data. Time to inspect](#you-got-the-data-time-to-inspect)

## What beginners can learn here

In this tutorial, we will retrieve simulation outputs from the Earth System Grid
Federation [(ESGF)](https://metagrid.esgf-west.org) archive using an interactive Python Command-Line-Interface (CLI)
software we
developed called```precod-esgf-intake```
to discover, validate, filter through search results and ultimately download Earth System Model outputs.

This practice is based on a beginner-friendly [Jupyter notebook](https://github.com/precog-ocean/precog-esgf-intake/blob/main/notebooks/Workflow_Example_POCflux.ipynb)
that first guides you through the installation of ```precod-esgf-intake``` and how to configure your Python 
virtual environment. Then, it takes you through a workflow example showing you how to use the CLI 
software. If you're curious about the actual source code [you can check it out here](https://github.com/precog-ocean/precog-esgf-intake). But you do not need to be a coding savage to follow along. 
The key idea is that coding lets us turn a huge, scattered scientific data catalogue into a manageable, reproducible 
research workflow.

### Takeaways

Coding in science is not about memorising commands. It is about building a **reliable, reproducible and documented**
path for a scientific question to be addressed using evidence or data you can trust (most of the time given some
assumptions). If you are new to coding, try not to worry about understanding every line immediately.
Follow the workflow, break something safely in a copy of the notebook, and ask what each command is doing.

This is a strong introduction to real research alongside coding because it teaches more than Python syntax.

| Skill                          | Why it matters                                                     |
|--------------------------------|--------------------------------------------------------------------|
| Using Jupyter notebooks        | Lets you combine explanation, code, and results in one place.      |
| Activating environments        | Keeps project dependencies organised and reproducible.             |
| Working with folders and paths | Helps you manage real research data responsibly.                   |
| Searching catalogues           | Turns a vast archive into a targeted dataset.                      |
| Validating results             | Prevents incomplete or inconsistent data from misleading analysis. |
| Downloading selectively        | Saves time, storage, and computing resources.                      |
| Documenting a workflow         | Makes your science easier to understand, repeat, and share.        |

**Why use code for this?**
Climate-model archives contain enormous amounts of data: different models, experiments, time periods, variables, grids,
and file formats. Searching manually would be slow, inconsistent, and easy to get wrong.
The notebook uses ```precog-esgf-intake``` to automate this data discovery process.

## Workflow overview

The workflow presented here has the following objectives:

- Guide you through installing ```precog-esgf-intake``` and setting up a Python environment on your machine.
- Show you how to search across the ESGF catalogue using ```precog-esgf-intake```.
- Show you how to trigger automated downloads for your desired search hits and their auxiliary cell measures using
  ```precog-esgf-intake```.

That may sound technical, but each step is really just teaching the computer to do something repetitive on your
behalf, which will potentially save you a lot of time. 

🦑**So let's get started**🦑

### Part 1. Installation

First things first, follow along the video tutorial below to install a copy of ```precog-esgf-intake``` onto your
machine and configure your virtual environment correctly.

<div style="position: relative; padding-bottom: 50%; height: 0; overflow: hidden;">
  <iframe 
    src="https://www.youtube.com/embed/gylfSpUH8mQ?autoplay=0&mute=0" 
    style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; border: 0;" 
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" 
    referrerpolicy="strict-origin-when-cross-origin" 
    allowfullscreen>
  </iframe>
</div>

<br>

### Part 2. Getting familiarised with ```precog-esgf-intake```

We are now going to automate a search across the many endpoint nodes of the Earth System Grid Federation (ESGF)
archive for two variables produced as part of simulation outputs in IPCC-class Earth System Models:

| Variable  | Description |
|-----------|-------------|
| `expc`    | Export production of particulate organic carbon (POC flux), a fully resolved gridded field in time, latitude, longitude, and depth. It is usually reported in SI units of mol C m<sup>-2</sup> s<sup>-1</sup>. |
| `epc100`  | Export production at 100 m depth: essentially a two-dimensional slice of the `expc` field, with depth fixed to 100 m or the closest available model depth, depending on how the model’s vertical grid is defined. |



Now let's resume our workflow. Follow the video below to execute terminal-like prompts from within the Jupyter
Notebook shipped with ```precog-esgf-intake```, just as if you were executing ```precog-esgf-intake``` in any terminal
window.

In the end, you'll be able to: **(i)** do a search across the ESGF catalogue, **(ii)** automatically download some 
outputs 
from a simulation run of the UK Earth System Model (UKESM), **(iii)** check for
file integrity and **(iv)** automatically download model gridcell variables such as ```areacello``` and ```volcello```. 
These variables describe the geometry of an Earth system model’s ocean grid: the area represented by each horizontal
cell and the volume represented by each three-dimensional cell (things we need in order to calculate global
inventories - but that's a subject for another blogpost).

<div style="position: relative; padding-bottom: 50%; height: 0; overflow: hidden;">
  <iframe 
    src="https://www.youtube.com/embed/lMDPq8wFSxs?autoplay=0&mute=0"
    style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; border: 0;" 
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" 
    referrerpolicy="strict-origin-when-cross-origin" 
    allowfullscreen>
  </iframe>
</div>

## You got the data. Time to inspect

In the next blog post, we will visualise the downloaded outputs and use them to calculate the total Carbon stored in
the ocean interior by the Biological Carbon Pump (BCP) for a selected simulation year. We will also calculate the 
transfer efficiency (T<sub>eff</sub>), a measure of BCP strength that quantifies the fraction 
of exported organic Carbon that reaches a given depth before remineralisation. Finally, we will plot the global-mean
POC-flux depth profile, including shaded intervals representing one standard deviation around the mean—so stay tuned!
