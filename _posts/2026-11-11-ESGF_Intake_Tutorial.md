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

# Introduction

Primary production by marine microorganisms in the sunlit surface ocean converts dissolved inorganic carbon (DIC)
into organic matter, a fraction of which sinks and is remineralised at depth. This decay of organic matter at depth
injects regenerated DIC into the ocean interior, which then accumulates with the pre-existing (i.e. pre-formed) DIC.
This pathway is known as the biological carbon pump (BCP). Although the BCP involves only a small standing stock of
living biomass when compared to the total DIC in the ocean interior (~10 <i>vs</i> ~40,000 Petagrams of
C, [Wilson and Planchat (2026)](https://www.sciencedirect.com/science/chapter/referencework/pii/B9780443157486001064)),
it is the major conduit through which organic carbon passes from the surface ocean to the deep ocean. By transporting
carbon to depth, the BCP helps maintain the vertical DIC gradient, with lower concentrations in the surface ocean and
higher concentrations at depth. The regenerated carbon delivered to the interior by the BCP can remain isolated from the
atmosphere for centuries to millennia, making the BCP an important mechanism for long-term ocean carbon storage.
For a fresh-off the press review on all aspects of the BCP please have a look
at [Wilson and Planchat (2026).](https://www.sciencedirect.com/science/chapter/referencework/pii/B9780443157486001064)

The particulate organic carbon flux (POC) is a central component of ocean biogeochemical cycling and the biological
carbon pump (BCP). This quantity measures the amount of organic carbon particles passing through a unit area of a depth
horizon per unit time [mol C m<sup>-2</sup> s<sup>-1</sup>]. The deeper these particles travel before decaying and being
remineralised into regenerated DIC, the longer the carbon remains locked into the interior and away from contact with
the atmosphere, where it could undergo gas exchange and re-equilibrate if brought up to the surface. Quantifying how
BCP-driven carbon storage changes under a changing climate is therefore essential for understanding the ocean’s role in
the global carbon cycle.
Earth system models (ESMs) simulate the coupled physical, biological, and biogeochemical processes that mediate BCP
strength and carbon sequestration.

## What beginners can learn here

In this tutorial, we will retrieve simulation outputs from the Earth System Grid
Federation [(ESGF)](https://metagrid.esgf-west.org) archive using an interactive Python Command-Line-Interface (CLI)
software we
developed called```precod-esgf-intake```
to discover, validate, filter through search results and ultimately download Earth System Model outputs.

Firstly, this practice is based on a
beginner-friendly [Jupyter notebook workflow](https://github.com/precog-ocean/precog-esgf-intake/blob/main/notebooks/Workflow_Example_POCflux.ipynb)
that guides you through
the installation of the```precod-esgf-intake``` software and how to configure your Python virtual environment
to use the software. Then in a second video, it takes you through using the software via the Jupyter Notebook. If 
you're curious about the actual source code [you can check it out here](https://github.com/precog-ocean/precog-esgf-intake). But you do not
need to be a coding savage to follow along. The key idea is that coding lets us turn a huge, scattered scientific 
data catalogue into a manageable, reproducible research workflow.

## Takeaways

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

**The workflow presented here has the following objectives:**

- Guide you through installing ```precog-esgf-intake``` and setting up a Python environment on your machine.
- Show you how to search across the ESGF catalogue using ```precog-esgf-intake```.
- Show you how to trigger automated downloads for your desired search hits and their auxiliary cell measures using
  ```precog-esgf-intake```.

That may sound technical, but each step is really just teaching the computer to do something repetitive on your
behalf, which will potentially save you a lot of time.

**So let's get started**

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

## Now let's get familiarised with how to use```precog-esgf-intake```

### What are we looking for?

We are now going to automate a search across the many endpoint nodes of the Earth System Grid Federation (ESGF)
archive for two variables produced as part of simulation outputs in IPCC-class Earth System Models:

```expc```: export production of particulate organic carbon (a fully resolved gridded field in Time,Lat,Lon,Depth) -
essentially another name for the POC flux, usually reported in SI units of mol C m<sup>-2</sup> s<sup>-1</sup>.

```epc100```: export production at 100 m depth (essentially a '2D' slice of the `expc` field where Depth is fixed to
100 m or closest to this depth - depending on how the model boxes are defined in the vertical).


Now let's resume our workflow. Follow the video below to execute terminal-like prompts from within the Jupyter
Notebook shipped with ```precog-esgf-intake```, just as if you were executing ```precog-esgf-intake``` in any terminal
window.

In the end, you'll be able to do a search across the ESGF catalogue and automatically download some outputs from a
simulation run of the UK Earth System Model (UKESM), check for
file integrity and automatically download model gridcell variables such as ```areacello``` and ```volcello```. These
variables describe the geometry of an Earth system model’s ocean grid: the area represented by each horizontal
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

## You got the data, now let's inspect it.

In the next blog post, we will inspect and visualise the data and calculate the total BCP-driven carbon storage in the
ocean interior for a given simulation year. We will also compute the transfer efficiency (T<sub>eff</sub>), a metric of
BCP strength that describes the fraction of exported organic carbon reaching a given depth before remineralisation and plot
the global mean POC flux depth profile, with shaded intervals representing one standard deviation around the mean, 
so stay tuned.
