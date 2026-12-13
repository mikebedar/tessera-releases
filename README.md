<p align="center">
  <img src="Docs/icon.png" width="128" alt="Tessera's icon: seven hexagonal tiles on a deep blue-green ground">
</p>

<h1 align="center">Tessera</h1>

<p align="center">
  <strong>Wall art and lampshades, 3D printed one small piece at a time.</strong>
</p>

<p align="center">
  Tessera is a Mac app. Pick a pattern, a piece shape and a few filament colours.<br>
  It works out every piece, shows you the panel on a wall, and writes all you need to print it and put it together.
</p>

<p align="center">
  <a href="https://github.com/mikebedar/tessera-releases/releases"><img src="Docs/download.svg" width="230" alt="Download Tessera for Mac"></a>
</p>

<p align="center">
  <sub>Needs macOS 27 &nbsp;·&nbsp; Signed and notarized by Apple &nbsp;·&nbsp; Updates itself &nbsp;·&nbsp; <a href="https://github.com/mikebedar/tessera-releases/releases">What's new</a></sub>
</p>

![Tessera's window: the library of presets, a panel of leaning blue and white pyramids on a wall, and the controls](Docs/window.png)

## Start from a preset, or from nothing

Tessera comes with 39 presets, and new ones reach the app on their own. Each is somewhere to start: change
anything about it and the design is yours.

![Sixteen of the presets, each on a wall](Docs/presets.png)

## Design with a handful of settings

A panel is a few hundred pieces, each with its own height, lean, twist and colour. You never place one by hand:
change a setting and the whole panel is worked out again while you watch.

- **Panel.** Any size, as a rectangle, oval, arch, hexagon, diamond, ring or starburst, on a grid of squares,
  hexagons or triangles.
- **Pattern.** Spirals, dunes, ripples, contours, facets, a lattice, or a picture of your own set how tall each
  piece stands. Guides bend the pattern wherever you put them.
- **Pieces.** Pyramids, columns, wedges, fins and domes, sharp or rounded, that can face, lean and twist with the
  pattern. Every one prints without supports.
- **Preview.** The panel stands on a wall, lit. Drag to turn it, right round to its back.

Not sure what you want? **Explore** lays variations of your design side by side: other piece shapes, patterns,
poses and colourings, close to what you have or far from it. It looks at each before showing it, and offers
only ones that look good and look different. Choose one and carry on from there.

![Explore: nine variations of one design side by side, with other piece shapes and patterns](Docs/window-explore.png)

## Colours you can buy

A palette is a few filaments, chosen from 2,895 real ones in eleven brands. Start from colours of your own, or
from a picture, and Tessera finds the filaments nearest to them. Painting then says which piece takes which
colour: by its height, in sweeps or rings, in patches, as a mosaic or by a second pattern, mixed as much as you
like, with an accent scattered over the top. The shopping list says how many spools of each to buy, and where.

![A wreath of leafy green pieces with red berries, in four filaments you can buy, beside the Palette and Painting controls](Docs/window-colours.png)

## Not only for walls

The same design goes round a lampshade, straight or tapered, in a frame of its own with a top that sits on the
lamp. A straight shade's frame can print lying flat, as staves hinged to one another that roll round into the
shade. A ring of leaning pieces with a scatter of round red ones makes a wreath.

![A wreath of leafy green spikes with round red berries, and three lampshades: pyramids from red to yellow, dark blocks with gold, and a tapered shade of pyramids from teal to white](Docs/showcase.png)

## Made to be printed

Tessera designs the parts as well as the picture.

- **Pieces that snap on.** Behind every piece the frame has a ball, and the piece has a socket in its back. Press
  it on from the front until it clicks; pull it off again if you change your mind. Nothing is glued. Pieces
  smaller than about 18 mm, and a tapered lampshade's, are glued into openings instead.
- **A frame that fits your printer.** The frame is cut into sections that fit the bed, with tabs that lock one
  section to the next where there is room for them. 54 printers from ten makers are built in, and any bed can be
  typed in.
- **Keyholes to hang it by.** The frame hangs on two screws, and Tessera says how far apart to put them.

![Two sections of a ball-joint frame a little apart, with some pieces on and one piece turned over: a ball behind every place, tabs facing their sockets, and the six-fingered socket in the piece's back](Docs/ball-joint.png)

**Export** writes a kit: a Bambu Studio project with every plate laid out and ready to slice, or STL files for
any other slicer, a map of where each piece goes to print on paper, and two sheets of instructions.
**Show Plates** lays every plate out on its bed first, as the slicer will get it.

<table>
  <tr>
    <td width="50%"><img src="Docs/frame-sections.png" alt="The frame of a panel alone, drawn apart into the six sections it prints in, a ball at every place"></td>
    <td width="50%"><img src="Docs/placement-map.png" alt="The placement map: every piece of a panel marked with its plate and its place, and a list of the four filaments"></td>
  </tr>
  <tr>
    <td align="center"><sub>The frame alone, split into the sections it prints in</sub></td>
    <td align="center"><sub>The map: which plate each piece is printed on, and where it goes</sub></td>
  </tr>
</table>

## Get Tessera

**[Download the latest version](https://github.com/mikebedar/tessera-releases/releases)**: open the newest release,
download `Tessera-<version>.dmg`, open it and drag Tessera into Applications.

Tessera needs macOS 27. It is signed and notarized by Apple, so it opens like any other app, and it offers each
new version itself. It is an early version: expect rough edges. Each
[release](https://github.com/mikebedar/tessera-releases/releases) says what is new in it.

## What else is here

Besides the app's releases, this repository holds two lists the app keeps up to date from here, so a new filament
or a new preset reaches it without a new build.

- **`filaments.json`** has 2,895 filaments in 301 lines of eleven brands (Bambu Lab, Anycubic, Creality, ELEGOO,
  eSUN, Hatchbox, Inland, Overture, Polymaker, Prusament and SUNLU): each one's line, material, density, colour,
  the weight of a spool and a page it is sold on. Bambu Lab's are from the colour table Bambu Studio ships with.
  The other brands' are filament data from the [Open Filament Database](https://openfilamentdatabase.org), used
  under its MIT licence ([`OPEN-FILAMENT-DATABASE-LICENSE.txt`](OPEN-FILAMENT-DATABASE-LICENSE.txt)). Missing or
  wrong filament? [Add it to the Open Filament Database](https://openfilamentdatabase.org), and it reaches Tessera
  with the next list.
- **`presets.json`** has the app's 39 presets, each a design as Tessera saves one.
