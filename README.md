# Roof structure planner

**Open the tool: https://pourimo.github.io/roof-structure-planner/**

A preliminary structural design tool for the Architectural Design Studio 2 course. It runs in the browser as a single page (`index.html`), with nothing to install.

## What students do

1. Set the number of storeys and the height of each one.
2. Import an image of their plan and set its scale by clicking two points of known distance.
3. Pick a storey and draw it: place columns, connect them with beams (or press Connect columns), and draw the zones. A zone is the outline (footprint) of a floor plate. The active storey is drawn solid and the others fade; a storey's plan can be copied to the one above and then changed.
4. Give each zone its own material (steel, glulam and CLT, or concrete), structural system, beam and column section shape (I, H, channel, rectangular and circular hollow, rectangle, square, round), number of storeys, roof build-up, roof deck, floor slab, floor build-up, partitions and use (NTC 2018 Tab. 3.1.II).
5. Read the sections of beams and columns storey by storey with their bending, shear, deflection and buckling checks, the deflection map of each floor, and the cost with its quantity table, and turn the building in 3D.

Structural systems: beams on columns, portal frames, Pratt and Warren trusses, storey-high truss with an open middle, tree or V columns, storey-high wall beam, RC flat plate, CLT platform with load-bearing walls, precast prestressed beams, steel space grid.

The drawing tools work in the plan and in the 3D Top view, which is a true orthographic plan. The snap step can be set from 0.10 to 5 m. The page has a light and a dark mode.

## How it sizes

- Load combination 1.3 G1 + 1.5 G2 + 1.5 Q (NTC 2018 §2.5.3). Imposed loads and partition loads from NTC 2018 Tab. 3.1.II and §3.1.3, snow from §3.4. Roof and floor finishes (G2) are separate and come from the layer weights of the chosen build-up (EN 1991-1-1 Annex A); they can be typed in.
- Steel S275: bending and shear (EN 1993-1-1 §6.2), column buckling with curve c for H sections and curve a for hot-finished hollow sections (§6.3.1).
- Glulam GL24h (EN 14080): kmod 0.8, kh, kdef 0.6, buckling factor kc (EN 1995-1-1 §6.1, §6.3.2).
- Concrete C25/30, B450C: bending with μ ≤ 0.295, shear, cracked long-term stiffness for deflection; columns with the course limit of 3.9 MPa and the EN 1992-1-1 §5.8 slenderness check by nominal curvature.
- Each beam carries the part of its zone closer to it than to any other beam; each column the part closer to it, summed over every zone and storey it supports. A roof under an upper zone carries that zone's floor loads.
- Foundations: a pad footing under every ground column, sized for its service load on 150 kPa soil and 0.6 m deep, and strip footings under CLT walls; the Foundations button shows them through the ground.
- Deflection map: each floor is a grillage of plate strips with the beams along their lines and the columns and walls as supports, under G1 + G2 + ψ2 Q with long-term stiffness. Hatched areas are over span/limit, with the span taken as twice the distance to the nearest support.

Costs are supplied-and-installed unit prices for northern Italy, about ±30%. Check them against the Prezzario Regionale dei Lavori Pubblici of Regione Lombardia; they can be edited on the page.

This is a teaching aid for choosing a system and a first size. It does not replace the structural calculation.

## Run it

Open `index.html` in a browser. The 3D view loads three.js from a CDN, so it needs an internet connection; the plan and the numbers work offline.

## Credits

- Font: Caviar Dreams by Lauren Thompson (free for personal and commercial use).
- People silhouettes: Freepik.
- 3D: three.js r128.
