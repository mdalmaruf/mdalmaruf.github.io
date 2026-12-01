---
title: "SkyDrop: A Teaching and Research Testbed"
collection: portfolio
project_group: current
order: 5
thumb: "/images/teaching/skydrop.png"
tag: "SE education"
summary: "A drone delivery simulator with seeded bugs that students grow through a term, and a small benchmark for AI-assisted debugging of CPS code."
excerpt: "A drone delivery simulator used in COSC 3506 and as a seeded-fault benchmark."
---

<figure class='project-media'><img src='/images/teaching/skydrop.png' alt='SkyDrop drone delivery simulator'><figcaption>SkyDrop 0.1: place orders on the map, launch, and watch the drone respect range and the no-fly zone</figcaption></figure>

## Why a small simulator

SkyDrop has the main parts of a cyber-physical system in a few hundred lines: a physical model (battery and position), safety rules (range and a no-fly zone) and a control loop. That makes it easy to teach with and easy to study.

## In the classroom

Students in [COSC 3506 Software Engineering](/teaching/cosc-3506/) start from a buggy version 0.1 and add one practice each week: debugging, requirements, UML, MVC architecture, code review, unit testing, CI/CD, security and maintenance.

## Research directions

- **Seeded-fault benchmark:** every version keeps known bugs with fixes, requirement IDs and bug reports, for evaluating automated and LLM-based bug detection and repair.
- **Requirements to runtime monitors:** turning safety requirements into monitors and comparing them with unit tests.
- **Human versus AI debugging:** how students and AI tools find and explain the same faults (with ethics approval and consent).
- **Toward real hardware:** porting the flight logic to a drone simulator or embedded target.

[Repository](https://github.com/mdalmaruf/skydrop) · [Testing and CI tutorial](https://github.com/mdalmaruf/skydrop-testing-ci)
