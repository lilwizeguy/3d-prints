---
layout: default
title: "The Overengineered Coaster"
description: "A 3D-printed coaster with a cork insert, an integrated bottle opener, rubber feet, and a hidden magnet that catches bottle caps."
tags: [3D printing, home, functional design]
---

It's been about a month since I got my Bambu Lab X2D. Up until now, I've mostly been printing existing designs from MakerWorld, but I'm starting to make the transition from printing other people's models to creating my own. This coaster felt like a good place to start.

The concept of a coaster with a built-in bottle opener and a magnet to catch bottle caps isn't new. This project is my remix of the [Bottle Opener Coasters v2 by LoftedGoods](https://thangs.com/designer/LoftedGoods/3d-model/Bottle%20Opener%20Coasters%20v2-1376000). I wanted to preserve the functionality of the original while making a few changes to the design.

**[Download the coaster model on MakerWorld](https://makerworld.com/en/models/3956413-coaster-with-bottle-opener#profileId-4610089)**

![Finished blue coaster with a cork insert](https://github.com/user-attachments/assets/be4df7b3-5c53-4675-ac6f-5b7ef4fb97ce)

*The finished coaster, viewed from above.*

## The design

The coaster combines four features:

- A cork surface that absorbs condensation and protects the bottom of a glass.
- An integrated metal bottle opener on the underside.
- An embedded magnet that catches the bottle cap after opening.
- Four rubber feet to prevent the coaster from sliding around or scratching the table.

### What's different in my remix

- **Hidden magnet.** Instead of leaving the magnet exposed, I embedded it inside the printed body. The print pauses at layer 61 in my original profile so I can superglue the disc magnet into its pocket and resume printing, concealing it completely.
- **Straighter edges.** I gave the outer shell straighter side walls for a cleaner, more industrial look.
- **Raised cork insert.** The cork sits approximately 0.6 mm above the printed shell, creating a subtle transition between the two materials.

![Underside of the coaster with integrated metal bottle opener and four clear rubber feet](https://github.com/user-attachments/assets/0f2c861e-f24a-4dda-92fc-f20ced3c3823)

*The underside reveals the recessed opener and four rubber feet. The magnet is concealed inside the print.*

## Prototyping and iteration

One of the most important lessons from this project was to print small test pieces before printing the complete design. My first opener recess was too loose, and the screw holes did not align properly. Rather than waste a full coaster's worth of filament on every iteration, I printed a small fit gauge and adjusted the recess and screw spacing until the hardware fit.

I took a similar approach with the cork insert and the magnet. The cork is nominally 100 mm in diameter and 5 mm thick; the recess in my design is 101 mm in diameter and 4.4 mm deep, leaving approximately 0.6 mm of cork proud of the shell.

![Finished blue coaster supporting a coffee cup](https://github.com/user-attachments/assets/2c24b09e-30ac-41e9-9244-47cb24473229)

*The finished coaster in everyday use.*

## Hardware

| Component | Quantity per coaster |
| --- | ---: |
| [100 mm cork insert](https://www.amazon.com/dp/B08PZ15J2N) | 1 |
| [Metal bottle opener and included screws](https://www.amazon.com/dp/B09T6JSB51) | 1 opener, 2 screws |
| [Disc magnet](https://www.amazon.com/dp/B0GY32LRCR) | 1 |
| [Rubber/silicone feet](https://www.amazon.com/dp/B0DXH5D1FQ) | 4 |
| PLA filament | As required |
| Super glue | As required |

The finished printed body measures approximately 112 mm across and 17.6 mm tall, excluding the protruding cork and feet.

## Printing and assembly

I printed the prototype in blue PLA on my Bambu Lab X2D. A useful starting point for this design is a 0.2 mm layer height, five walls, and 35% gyroid infill. Use the cork-side-down orientation and inspect the supports and magnet pocket in the slicer preview.

1. Slice the model and add a pause immediately before the first layer that seals the magnet pocket. In my original slice this was layer 61; the exact layer can vary depending on orientation and profile, so verify it in the preview.
2. At the pause, insert the disc magnet into the open pocket with a small amount of super glue. Make sure it is fully seated below the next print layer, with no excess adhesive or exposed hardware in the nozzle's path. Let the adhesive set before resuming the print.
3. Once the print is complete, remove any supports and check that the metal opener sits flush in its recess. Fasten it with the two included screws.
4. Apply a small amount of super glue to the cork recess, press the cork insert into place, and allow the glue to cure according to its instructions. This keeps the cork from falling out when the coaster is inverted to open a bottle.
5. Install the four adhesive rubber feet in their recesses. Test that the coaster rests evenly and that the magnet catches a bottle cap.

## What's next

Blue was the filament I had available for the first prototype, and I actually like how it turned out. I plan to print a set in matte forest green and charcoal, along with a minimalist holder for four coasters. I'm also exploring a thinner version without the bottle opener for situations where that extra functionality isn't necessary.

## Credits

Inspired by [LoftedGoods' Bottle Opener Coasters v2](https://thangs.com/designer/LoftedGoods/3d-model/Bottle%20Opener%20Coasters%20v2-1376000). My remix focuses on the concealed magnet, straighter edges, and raised cork surface.
