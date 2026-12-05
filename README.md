# PROG101 Final Project --- Group D

## Project title

Designing Digital Solutions for Sierra Leone Using Programming Logic,
Digital Public Goods and Open Source Principles.

## Project overview

This project presents the logic-first design of a **Community
Recyclables & Waste Drop-Off Coordination System** for Sierra Leone. It
models how recyclable-material batches can be recorded, checked,
accepted or deferred according to a collection hub's available capacity.

The project focuses on programming logic and system design. It is a
logical model rather than a deployed application.

## Main features

-   Records a material code, batch weight in kilograms, and action type
    (DROP or PICKUP).
-   Validates material codes, positive batch weights, and action types.
-   Checks available hub capacity before accepting a batch.
-   Tracks approved and rejected/deferred batches.
-   Totals approved weights and material weights.
-   Produces a session summary and safely handles the case where no
    batches are approved.

## Material codes

-   `PLS` --- Plastic
-   `MTL` --- Metal
-   `PPR` --- Paper/cardboard
-   `ORG` --- Organic

## Initial system values

-   Maximum hub capacity: `500.0 kg`
-   Current hub load: `120.0 kg`

## Project contents

This repository is intended to hold the group's project materials,
including: - Final project report (PDF) - Pseudocode - Flowcharts -
Project presentation - Meeting minutes - This README file

## GitHub collaboration

This repository is for Group D's PROG101 final project. Group members
can contribute by committing their work and keeping the project
documentation up to date.

## Course information

-   Course: PROG101 --- Principles of Programming Logic & Design
-   Class: BSEM1101F
-   Group: Group D
-   Lecturer: Mr. Laggah
-   Institution: Limkokwing University of Creative Technology, Sierra
    Leone
