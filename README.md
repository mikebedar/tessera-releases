# Tessera

<img src="Docs/icon.png" width="128" alt="Tessera's icon: seven hexagonal tiles on a deep blue-green ground">

A Mac app for wall art that you 3D print in small pieces. You pick a pattern, a piece shape, filament colours and a
light; Tessera works out every piece, shows the panel on a wall, and writes what you need to print it and put it
together.

![Sixteen of the presets, each on a wall](Docs/presets.png)

## Download

**[Download the latest version](../../releases)**: open the newest release, download `Tessera-<version>.zip`, unzip
it and move Tessera to Applications.

Tessera needs macOS 27. The app is signed and notarized by Apple, so it opens like any other. It is an early
version: expect rough edges.

## What it does

![Tessera's window: the library, a panel of leaning pyramids on a wall, and the controls](Docs/app.png)

- **Design.** Start from one of 33 presets or from nothing. Choose the panel's size and outline, a square, hexagon
  or triangle grid, the pieces' shape, and the pattern that sets their heights. Colours come from a palette of
  filaments, one of your own, or a picture.
- **Look.** The panel stands on a wall in 3D, lit, and turns as you drag.
- **Print.** Export writes a kit: a Bambu Studio project with every plate laid out and ready to slice, or STL files
  for any other slicer, a placement map to print on paper, and two sheets of instructions.
- **Build.** The frame is cut into sections that fit your printer's bed and key together. Each piece has one
  opening it fits, and the map says which.

54 printers from ten makers are built in, and any bed can be typed in. The Bambu Studio project is written for ten
Bambu Lab printers with one nozzle; every other printer gets the STL files.

This repository holds the app's releases only.
