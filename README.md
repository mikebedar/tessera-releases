# Tessera

<img src="Docs/icon.png" width="128" alt="Tessera's icon: seven hexagonal tiles on a deep blue-green ground">

A Mac app for wall art and lampshades that you 3D print in small pieces. You pick a pattern, a piece shape,
filament colours and a light; Tessera works out every piece, shows the panel on a wall or the shade standing, and
writes what you need to print it and put it together.

![Sixteen of the presets, each on a wall](Docs/presets.png)

## Download

**[Download the latest version](../../releases)**: open the newest release, download `Tessera-<version>.zip`, unzip
it and move Tessera to Applications.

Tessera needs macOS 27. The app is signed and notarized by Apple, so it opens like any other. It is an early
version: expect rough edges.

## New in 0.2: lampshades

![A lampshade of 288 pyramids in red, orange and yellow, standing in Tessera's window](Docs/lampshade.png)

Any design can now be a lampshade: choose **Project ▸ Lampshade** and the pattern goes all the way round without a
seam.

- **Straight or tapered.** A drum, or a shade that narrows toward its top, its pieces narrowing with it row by row.
- **A frame that slides together.** The sides print standing up, without supports, and slide into each other down
  a round bead and channel. A ring, spokes and a hub carry the shade on the lamp.
- **Four lamp fittings.** Harp and finial, an Uno ring, and E27 or E14 shade rings.
- **Numbers that keep the light.** Each piece's number can be cut into its place on the frame: on a back behind
  the opening, or small on the opening's edge with the grid left open, so the light still comes through.
- **The same kit.** A Bambu Studio project or STL files, a placement map of the shade unrolled, and a sheet that
  says how the parts print and go together.

![A tapered lampshade in blues and white](Docs/lampshade-tapered.png)

![A lampshade taken apart: its sides with their pieces, and the top lifted off](Docs/lampshade-apart.png)

Lampshades are new, and none has been printed yet: the exported projects slice cleanly in Bambu Studio, but how
tightly the sides slide together is untried. Use an LED bulb, as printed plastic softens with heat.

## What it does

![Tessera's window: the library, a panel of leaning pyramids on a wall, and the controls](Docs/app.png)

- **Design.** Start from one of 33 presets or from nothing. Make wall art or a lampshade. Choose the size and
  outline, a square, hexagon or triangle grid, the pieces' shape, and the pattern that sets their heights. Colours come from a palette of
  filaments, one of your own, or a picture.
- **Look.** The panel stands on a wall in 3D, lit, and turns as you drag.
- **Print.** Export writes a kit: a Bambu Studio project with every plate laid out and ready to slice, or STL files
  for any other slicer, a placement map to print on paper, and two sheets of instructions.
- **Build.** The frame is cut into sections that fit your printer's bed and key together. Each piece has one
  opening it fits, and the map says which.

54 printers from ten makers are built in, and any bed can be typed in. The Bambu Studio project is written for ten
Bambu Lab printers with one nozzle; every other printer gets the STL files.

This repository holds the app's releases, and two lists the app keeps up to date from here: `filaments.json`,
the filaments one can buy that Tessera matches a design's colours to, and `presets.json`, the presets in its
library. From the release after 0.2 the app looks here for a later copy of each once a day, so a new filament or
a new preset reaches it without a new build; the 0.2 beta has the lists it was built with.

## The filaments

`filaments.json` has 2,895 filaments in 301 lines of eleven brands (Bambu Lab, Anycubic, Creality, ELEGOO, eSUN,
Hatchbox, Inland, Overture, Polymaker, Prusament and SUNLU): each one's line, material, density, colour, the
weight of a spool and a page it is sold on. Bambu Lab's are from the colour table Bambu Studio ships with. The
other brands' are filament data from the [Open Filament Database](https://openfilamentdatabase.org), used under
its MIT licence ([`OPEN-FILAMENT-DATABASE-LICENSE.txt`](OPEN-FILAMENT-DATABASE-LICENSE.txt)). Missing or wrong
filament? [Add it to the Open Filament Database](https://openfilamentdatabase.org), and it reaches Tessera with
the next list.

## The presets

`presets.json` has the app's 34 presets, each a design as Tessera saves one. The newest is **Wreath**: a ring
with a wide hole, three greens that drift in clumps, and red berries in twos and threes, in four filaments that
are sold as they are drawn (Bambu Lab's PLA Matte Dark Green, PLA Basic Mistletoe Green, PLA Matte Grass Green
and PLA Basic Red). It needs the release after 0.2, which can scatter an accent and size a ring's hole.
