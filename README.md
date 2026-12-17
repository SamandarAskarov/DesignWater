# The Water Lab

An interactive academic website for the **Design of Water and Wastewater Systems** course: eleven unit presentations with live labs, the **Water Design Studio** (sixteen step-by-step design tools) and a final quiz.

Prepared by **Askarov Samandar · C204 Group** for the Retake Course, under the guidance of **Professor Chang Hwan Park** (Ajou University in Tashkent).

## Pages

| File | Content |
|---|---|
| `index.html` | Home page: collection, learning path, design criteria at a glance, about, academic credits |
| `1-introduction-and-water-quality.html` | Unit 1 · Water Systems & Water Quality |
| `2-population-and-water-demand.html` | Unit 2 · Population Forecasting & Water Demand (forecast lab) |
| `3-water-sources-intakes-and-wells.html` | Unit 3 · Water Sources, Intakes & Wells (cone-of-depression lab) |
| `4-pipe-flow-and-pumping.html` | Unit 4 · Pipe Flow, Head Loss & Pumping (operating-point lab) |
| `5-distribution-networks-and-storage.html` | Unit 5 · Distribution Networks & Storage (Hardy Cross step-through, storage mass diagram) |
| `6-coagulation-flocculation-sedimentation.html` | Unit 6 · Coagulation, Flocculation & Sedimentation (ideal basin lab) |
| `7-filtration-and-disinfection.html` | Unit 7 · Filtration & Disinfection (breakpoint chlorination lab) |
| `8-wastewater-characteristics-and-flows.html` | Unit 8 · Wastewater Characteristics & Flows (BOD curve lab) |
| `9-sewers-and-stormwater.html` | Unit 9 · Sewer Systems & Stormwater Drainage (partly full pipe lab) |
| `10-wastewater-treatment-processes.html` | Unit 10 · Wastewater Treatment Processes (activated sludge designer) |
| `11-sludge-and-effluent-discharge.html` | Unit 11 · Sludge Treatment & Effluent Discharge (oxygen sag lab) |
| `design-studio.html` | Water Design Studio: 16 tools with full working |
| `water-quiz.html` | Ultimate Water & Wastewater Quiz (132 questions, 11 topics, 3 modes, review mode) |
| `assets/deck.css`, `assets/deck.js` | Shared presentation styles and engine |

## Water Design Studio

Population forecast · design and fire flows · pipe head loss and pump power · Hardy Cross network solver (with drawing and node HGLs) · service reservoir sizing · Thiem well drawdown · rapid mix and flocculation · sedimentation tanks (water, primary, secondary) · rapid gravity filters · chlorination and CT · BOD test and kinetics · sanitary sewer design · storm drains (rational method) · activated sludge · sludge and digester · river oxygen sag (Streeter–Phelps). Every result comes with the full working and can be copied or printed to PDF.

## Main sources

Davis, *Water and Wastewater Engineering* (2019); Viessman et al., *Water Supply and Pollution Control* (2009); Metcalf & Eddy / AECOM, *Wastewater Engineering* (2014); MWH, *Water Treatment: Principles and Design* (2012); WHO *Guidelines for Drinking-water Quality* (2022); Directive 91/271/EEC; *Recommended Standards for Water Works* and *for Wastewater Facilities* (Ten States Standards).

## Presentation controls

Arrow keys or swipe to move between slides, ☰ for the slide list, ⛶ for full screen, 🔊 to narrate a slide. Each unit ends with an interactive learning lab.

## Publish on GitHub Pages

1. Upload all files (keep the `assets` folder) to a new repository.
2. Settings → Pages → Source: *Deploy from a branch*, branch `main`, folder `/ (root)`.
3. The site appears at `https://<username>.github.io/<repository>/`.

No build step or libraries are needed; only Google Fonts are loaded from the web.
