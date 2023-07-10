Each organ is a new line in the csv. The first line is always the Head organ. Each line consists of 8 numbers, in this order:

* ID of the skeleton part this organ is attached to (always 0 at the moment)
* Organ type (see below)
* x position
* y position
* z position
* rotation about x
* rotation about y
* rotation about z

The orientation is should be applied in the order x, y, z.

The organ ID numbers are:

* 0 = Head
* 1 = Wheel
* 2 = Sensor
* 3 = Leg
* 4 = Castor