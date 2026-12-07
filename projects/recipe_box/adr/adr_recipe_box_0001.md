---
id: adr_recipe_box_0001
title: PDF from the print engine
feature: feature_recipe_box_01
supersedes: []
---

## Context

The PDF export turns the recipes of a collection into pages, and each recipe is already rendered as HTML for the screen.

## Decision

The system's print engine turns the HTML of each recipe into the PDF.

## Rejected

- A PDF library, which adds a dependency and a licence to check for a layout that HTML already handles.
