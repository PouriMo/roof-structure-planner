# Roof structure planner

A preliminary structural design tool for the Architectural Design Studio 2 course. It runs in the browser as a single page (`index.html`), with nothing to install.

## What students do

1. Import an image of their plan and set its scale by clicking two points of known distance.
2. Place columns, connect them with beams (or press Connect columns), and draw the zones of the roof, of any shape.
3. Give each zone its own material (steel, glulam and CLT, or concrete), structural system, number of storeys, storey height, roof build-up and use.
4. Read the sections of beams and columns storey by storey, the deflections, and the cost with its quantity table, and turn the building in 3D.

Structural systems: beams on columns, portal frames, Pratt and Warren trusses, storey-high truss with an open middle, tree or V columns, storey-high wall beam, RC flat plate, CLT platform with load-bearing walls, precast prestressed beams, steel space grid.

The drawing tools work both in the plan and in the 3D view. The page has a light and a dark mode.

## How it sizes

- Load combination 1.3 G1 + 1.5 G2 + 1.5 Q (NTC 2018, EN 1990/1991).
- Steel S275 in bending, HEB columns with buckling curve c (EN 1993-1-1).
- Glulam GL24h with kmod, kdef and kc (EN 1995-1-1).
- Concrete C25/30 with cracked stiffness for deflection (EN 1992-1-1).
- Each beam carries the part of its zone closer to it than to any other beam; each column the part closer to it, summed over every zone and storey it supports.

Costs are supplied-and-installed unit prices for northern Italy, about ±30%. Check them against the Prezzario Regionale dei Lavori Pubblici of Regione Lombardia; they can be edited on the page.

This is a teaching aid for choosing a system and a first size. It does not replace the structural calculation.

## Run it

Open `index.html` in a browser. The 3D view loads three.js from a CDN, so it needs an internet connection; the plan and the numbers work offline.

## Credits

- Font: Caviar Dreams by Lauren Thompson (free for personal and commercial use).
- People silhouettes: Freepik.
- 3D: three.js r128.
