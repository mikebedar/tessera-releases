# Tessera

<img src="Docs/icon.png" width="128" alt="Tessera's icon: seven hexagonal tiles on a deep blue-green ground">

A Mac app for wall art and lampshades that you 3D print in small pieces. You pick a pattern, a piece shape,
filament colours and a light; Tessera works out every piece, shows the panel on a wall or the shade standing, and
writes what you need to print it and put it together.

![A wreath of leafy green spikes with round red berries, and three lampshades: pyramids from red to yellow, dark blocks with gold, and a tapered shade of pyramids from teal to white](Docs/showcase.png)

![Sixteen of the presets, each on a wall](Docs/presets.png)

## Download

**[Download the latest version](../../releases)**: open the newest release, download `Tessera-<version>.zip`, unzip
it and move Tessera to Applications.

Tessera needs macOS 27. The app is signed and notarized by Apple, so it opens like any other. It is an early
version: expect rough edges.

## New in 0.7: palette and painting

![The palette's window: two colours are filaments you can buy, and a third is being picked from the swatches of two lines](Docs/palette-window.png)

The Colour section is now two. **Palette** says which filaments there are; **Painting** says which piece takes
which.

- **The palette's window.** **Open…** opens the palette in use in a window of its own. Each colour is either a
  colour of its own or a filament you can buy, named with its line and ticked. **Use** makes one colour the
  nearest filament; **Match Every Colour** does the rest, giving no spool to two colours.
- **Pick from filaments.** On the window's *Filament* side the lines you print with are laid out as swatches,
  from dark to light, with the eight nearest the colour above them. Click one and the colour is that filament.
  **New Palette…**, then + and a click for each, makes a whole palette out of spools you can buy.
- **The spool you picked is the spool you buy.** A filament picked for a colour is kept with the palette and the
  design, so the shopping list names that spool whatever lines you match in later.
- **Shares.** A bar in Painting shows how many pieces each filament has, with its ends named. *Natural* is what
  the pattern gives, *Even* gives every filament the same number, and *Custom* lets you drag the joins between
  filaments. Even and Custom hold through any change of pattern, size or *Colour By*: mostly navy with a little
  white stays that.
- **Explore keeps the original.** Choosing a variation leaves the original in the middle with the same
  variations round it; **Vary This** moves on from the chosen one. Dragging any picture turns them all.
- **Frames sliced solid.** In the Bambu Studio project a wall panel's frame is printed with four walls, so a
  spring latch's beam, the keys between sections and the tops of the bars are solid.

![The Painting section: a bar of three filaments with two joins to drag, an accent's swatch at its end, and Shares set to Custom](Docs/painting.png)

## In 0.6: frames

![A deep frame of square openings in two sections, keyed together down the middle, standing on a wall](Docs/frame-deep.png)

0.6 is mostly about a wall panel's frame: stiffer, and harder to put together wrongly.

- **Deeper frames.** On a panel, *Frame Depth* now goes from 2 mm to 80 mm. The pieces' feet reach in as far as
  they did; behind them the bars go straight back, and a frame twice as deep bends about an eighth as much.
- **Wider slim bars.** *Bar Width* makes slim bars wider than the slimmest (1.6 mm, up to 12 mm).
- **Orientation Key.** A small rib on one side of every opening fits a slot in the piece's foot, so a piece goes in
  the right way round only: turned any other way it stands visibly proud of its neighbours. On for a new design.
- **Spring Latch (experimental).** Off unless you turn it on. A small springy beam with a catch in two sides of each
  opening, and a pocket for each catch in the piece's foot: a piece clicks in when pressed down, stays without
  glue, and comes out again with a firm pull. Neighbouring openings have their latches in different sides, so that
  a bar is not notched from both sides. Try a few pieces before you print a whole panel with it.
- **Updates from inside the app.** From 0.6 on Tessera looks for a new version once a day and offers to install
  it; **Check for Updates…** is in the Tessera menu and in Settings. 0.5 and earlier cannot: download 0.6 by hand.

![Two frames seen straight on, one of squares and one of hexagons: each opening has a beam with a catch in two opposite bars, the openings beside it have theirs in other bars, and the small blocks are the orientation key's ribs](Docs/frame-spring-latch.png)

## In 0.5: explore

Pick the shape, the size and the colours; then look around for something you like, by eye instead of by slider.

![Explore showing every pattern side by side in 3D, each on the same white panel of smooth surfaces](Docs/explore-patterns.png)

- **Explore Variations** (⇧⌘E) puts the design in the middle with eight variations of it all round. Click one and
  it moves to the middle, with new ones round it. Chips say what may change (the pieces, the pattern, the pose,
  the colouring), and *Close*, *Further* and *Wild* how far they stray. **Back** goes to the design you came from,
  **More** makes others, and a heart keeps a design in a row along the bottom to come back to.
- **Focused panels.** A switch at the top of Explore, or the small grid button beside *Style*, *Shape*, *Facing*
  and *Colour By* in the controls, shows every *Piece Shape*, *Pattern*, *Colouring* or *Facing* side by side,
  large, on your own panel: click one to use it. Piece shapes show a few pieces close up from an angle; patterns
  are coloured by height so each one shows, or as the panel is coloured.
- **Drawn in 3D** (from 0.6). Every picture is the preview's own 3D scene, lights, shadows and wall, held still and
  drawn at the size it is shown.

Every choice is a step Undo takes back. 0.6 also puts the controls back as they were in 0.4, every section in
its place.

![Explore showing the six piece shapes in 3D, a few pieces of the Wreath close up in each](Docs/explore-shapes.png)

## In 0.4: how big can it be?

- **Frame Sections.** How many sections the frame prints in on your printer, and a menu of the largest panel for
  each number of them, worked out for your pieces, outline and frame: choose one and the panel takes that size.
  For 1 in hexagon pieces in a ring on an X1 Carbon, 8 sections go up to 25 × 25 in.
- **Lock Ratio.** The width and height held to a ratio, 1:1 to begin with, or 4:3, 16:9 and others, wide or tall.

## In 0.3: filaments you can buy, and a wreath

![The Wreath preset: blunt hexagon spikes that lean and twist every way, in three greens, with round red berries in clusters](Docs/wreath.png)

- **Filaments you can buy.** Every colour of a design is matched to the nearest filament on sale, from 2,895
  filaments in 301 lines of eleven brands. Tick the lines you print with, and set the design to the spools' own
  colours, so the preview shows what will print (from 0.7 in the palette's window: **Match Every Colour**).
- **A shopping list.** What to buy for the panel as it stands: each filament, about how many grams and spools,
  and a link to its page. The kit carries the same list.
- **Greens that go with a green.** Pick one filament and **Fill with Filaments Like This** finds the others of
  its kind that you can buy, from dark to light.
- **Berries.** An accent can now be scattered instead of following the tallest pieces: *Sprinkled* singly or in
  *Clusters* of two and three, and **Shuffle Accent** moves them. With **Accent Shape** and **Accent Height** the
  accent pieces take a shape of their own at one height: round berries among spikes. A ring's **Hole** can be
  sized, from a full wreath to a thin hoop.
- **Wreath**, a new preset that is all of that together, its points rounded so nothing on the wall is sharp, in
  four Bambu Lab filaments as they are sold.
- **Millimetres or inches**, switched at the top of the controls.
- **Slim bars** for an open frame, with each piece's number on a small strip beside its opening.
- **Lists that keep themselves up to date.** Once a day the app looks here for new filaments and new presets,
  so both arrive without a new version. Nothing about you or your designs is sent.

![The shopping list: a filament, an amount and a link for every colour](Docs/shopping-list-brands.png)

The Wreath's kit slices cleanly in Bambu Studio, without supports. A spool's colour differs a little from batch to batch and from its picture on a screen.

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

Lampshades are new: the exported projects slice cleanly in Bambu Studio, and *Frame ▸ Joint Gap* is the setting
to change if the sides slide together tightly. Use an LED bulb, as printed plastic softens with heat.

## What it does

![Tessera's window: the library, a panel of leaning pyramids on a wall, and the controls](Docs/app.png)

- **Design.** Start from one of 34 presets or from nothing. Make wall art or a lampshade. Choose the size and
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
library. From 0.3 on the app looks here for a later copy of each once a day, so a new filament or a new preset
reaches it without a new build; 0.2 and earlier have the lists they were built with.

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
with a wide hole, of tall hexagon spikes with rounded points that lean and twist every way, like leaves, in three
greens that drift in clumps, with short round red berries in twos and threes, in four filaments that are sold as they are drawn (Bambu Lab's PLA Matte Dark Green, PLA Basic Mistletoe Green, PLA Matte Grass Green
and PLA Basic Red). It needs Tessera 0.3, which can scatter an accent, give it a shape of its own, and size a ring's hole.
