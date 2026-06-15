# Visual Impact Assessment (VIA)

A standalone browser-based tool for calculating the percentage of modified vegetation within a landscape photograph, following the [BC Visual Impact Assessment Handbook](https://www2.gov.bc.ca/assets/gov/farming-natural-resources-and-industry/forestry/visual-resource-mgmt/visual_impact_assessment_handbook.pdf).

## Live App

**[Open VIA App](https://axlesholtz.github.io/visual-impact-assessment/)**

## How to Use

1. Upload a landscape photograph (JPG, PNG, WebP)
2. Click to place vertices along the **landform boundary** (yellow) — double-click or click the first vertex to close
3. Lock the boundary, then click to place vertices of each **modified / cleared area** (red)
4. Click **Calculate %** to get the modification ratio
5. Export a PDF report

## Photo Requirements

> **Important — Focal Length Caveat**
> The BC VIA Handbook requires photos taken at a **50 mm equivalent focal length** to accurately replicate the human field of view. Wide-angle lenses understate modification; telephoto lenses overstate it. Smartphone photos (~24–28 mm) introduce distortion and should be used with caution. See in-app notice for full details.

## Tech

Single-file HTML/CSS/JS — no build step required. Uses [jsPDF](https://github.com/parallax/jsPDF) for PDF export.
