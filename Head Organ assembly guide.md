The Head organ is quite complicated, and the order of assembly of components is important. This is some work-in-progress notes on the order that has worked best for me (Matt).

# Parts needed #

* Fixture box
* Mother board and 2 daughter boards
* Pi A+ and camera
* 3D print parts: Top L, main box, base, 2x locking levers, 2x release blocks for levers
* Battery
* Fan
* Cables; Battery, camera, x2 daughter power cables and x2 data cables
* SD card
* Two large springs
* x4 bottom metal plates

![fastenings and tool roll.jpg](https://bitbucket.org/repo/Mrpk74e/images/1293672849-fastenings%20and%20tool%20roll.jpg)

# Assembly instructions #
* Clean up all the 3D printed parts in general. In particular, clean up the slot and hole in the bottom of the base (ORG.03.105) until it slots easily onto the Assembly fixture, and the bottom edge of the base so it slides and rotates easily into a Skeleton clip.
* Pre-install the nuts that come with the magnetic plates into the base (you might find it easiest to use a long M3 screw to help you do this)
* Install the 4 off 4mmx18mm dowels, 2 off lever arms (ORG.03.106) and 2 off springs into the base. The dowels that act as pivot points for the arms need to be loose enough in the arms so they move freely, but should be firm enough in the base that they won't fall out.

At this point, is should look like this:

![Base assembly.PNG](https://bitbucket.org/repo/Mrpk74e/images/111721306-Base%20assembly.PNG)

* Pre-install the nuts for attaching the base (2 off M3) into the main body (ORG.03.102)
* Attach the main body to the base, using one M3x8 (front) and one M3x16 (back) screws
* Install the 4 magnetic plates to the bottom
* Connect the camera ribbon cable to the pi.
* Connect the motherboard and Raspberry Pi together using the standoffs (size?), passing the ribbon cable through the slot in the motherboard
* Put the following cables into the motherboard (it is easier to have the other ends of the cables not plugged in yet):
    * 2 off daughterboard power cables
    * 2 off daughterboard data cables
* Install the battery into the main body (ensure the shorter cable is to the left as you look at it going in)
* Plug the battery into the motherboard
* Install the Pi+motherboard into the main body; this takes some careful jiggling, but shouldn't need much force. It's not that hard once you get the technique down, I promise.

At this point, is should look like this:
**note cables not shown in CAD picture** (to do: take photos to replce CAD images)

![with pi and battery.PNG](https://bitbucket.org/repo/Mrpk74e/images/1522603146-with%20pi%20and%20battery.PNG)


* One borad at a time, connect the power and data cables to the daughterboards and install them (be careful not to put pressure directly on the LEDs...)
* Pre-install 2 off M2 nuts for the camera into the lid (ORG.03.103)
* Screw the fan to the lid using 4 M3x16 countersunk screws and M3 nuts (this is untested! I think this is the right length but might need slightly longer):

![fan holes closeup.PNG](https://bitbucket.org/repo/Mrpk74e/images/2357480199-fan%20holes%20closeup.PNG)

* Plug the camera to the loose end of the ribbon cable and the fan into the motherboard
* Screw the camera to the lid
* Put the lid onto the main body and screw in; I recommend 2 off M3x12 (top) and 2 off M3x16 (front). You also need to put the nuts in at this point.