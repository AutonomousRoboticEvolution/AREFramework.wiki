# Parts #
There are essentially 4 key parts to the arena:

1. Tiles
2. Walls
3. Obstacles
4. Beacon

## Tiles ##
The tile slot together like a jigsaw to provide points that the wall and obstacles are able to slot into. There are 25 holes on each tile which are spaced 50mm apart in a 5x5 grid. Each hole is 3mm in diameter and are designs to hold a metal pin. This grid of holes is 200mmx200mm and is 25mm from the edge of the tiles.

## Walls ##
Firstly there are the wall round the outside of the 2mx2m arena that at attached permanently to the off cuts from make the tiles. So there is less of a gap between where wall inside the arena can be placed and the outside walls they have been moved in by ~13mm. This causes a complication at the corners as the walls no longer run the length of the entire tile which has been corrected by having slightly shorter walls for specific corner parts.

Secondly there is the inside walls. These slot into feel that have metal pins that slot into the holes in the tiles. The feet as 8 gaps in them so that they can have wall slot in at different angles (every 45'). Most of them at 250mm long so stretch across the length of 1 tile. Some of then are ~350mm (root(2)*250) and are designed to go diagonally. 

Alternative angles: The 250mm walls go over 5 gaps so are able to set up additionally at 37 and 53 degrees like a 3,4,5 triangle. The problem this cause is that these angled walls will not be able to connect with the other walls because the angles won't match up. 

## Obstacles ##

These are simple shapes that can slot into the arena using the metal pins that either can be avoided or traversed. 

**Ridges**
Ridges are 124mm long with two pin holes that are off-center so that when lined up together there isn't a gap and there position can shift by 25mm. There are 3 types of ridge: square, slope and round. 

## Beacon ##
This is a target for the robot and is a ball that emits IR that the robot can be picked up. The plan is to put an aruco tag on top to detect its position. Important: For the IR beacon in hardware make sure that the LED is yellow. The IR intensity decreases with the battery level and when the LED is red the IR detection range of the sensors decreases to 0.5m. In the options set it to 12 if not already set. 

# Tuning Tracking #

So the masks are based on a max/min of HSV values. The mask tests if the colour of a pixel is in a range. HSV stands for Hue, Saturation and Value. Hue is the colour, Saturation is how pure the colour is and Value is how bright it is. Seeing as we are trying to detect colour of Red, Green and Blue its best to use the Value range primarily to do this. 

1. Run the sliders.py program on the video feed being used
2. Set all max's to their maximum
3. Start with the Hue and limit that to just get the correct colour
4. If there are still rough bits being picked up reduce the S & V range as little as possible to remove them

## Test it ##
    
*  cd to the build folder
    
*  run ./image_processing/test_camera_subscriber tcp://192.168.2.xxx:5557 1000000 where 192.168.2.xxx is the pi's IP address and 1000000 is the time in microseconds between requests.

# Position Coordinates #

There was an idea to have precise coordinates for each obstacle so that arena were exactly the same. The coordinate system first determines the tile using chess notation as its a 8x8 grid then which hole in the tile it uses. Both start indexing from 1.

![arena diagrm.png](https://bitbucket.org/repo/Mrpk74e/images/2424004954-arena%20diagrm.png)

## Wide Corridor : 
A4 (1,2) -> H4 (5,2) = ridge 1 and A6 (1,4) -> H6 (5,4) = ridge 2.

Where A4 = which tile, (1,2) = hole in that tile.

The robot starting position is between D2 and E2. The beacon is on the corner between D7 and E8.

## Exploration with edge houses
First obstacle:

* 	- C1(1,5), C2(1,5) straight
*  	- C2(1,5), D3(1,5) diagonal
*  	- D3(1,5), E2(1,5) diagonal
*  	- E2(1,5), E1(1,5) straight* 

Second obstacle:

*  	- A3(5,1), B3(5,1) straight
* 	- B3(5,1), C4(5,1) diagonal
* 	- C4(5,1), A5(5,1) diagonal
* 	- A5(5,1), B5(5,1) straight

Third obstacle:

* 	- D8(5,1), D7(5,1) straight
* 	- D7(5,1), E6(5,1) diagonal
* 	- E6(5,1), F7(5,1) diagonal
* 	- F7(5,1), F8(5,1) straight

Fourth obstacle:

* 	- H4(1,5), G4(1,5) straight
* 	- G4(1,5), F5(1,5) diagonal
* 	- F5(1,5), G6(1,5) diagonal
* 	- G6(1,5), H6(1,5) straight

Robot starting position: G7