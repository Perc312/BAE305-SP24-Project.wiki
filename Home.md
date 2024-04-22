# Final Project Online Design File

Group members:
* Anastasia Myers
* Lauren Shackleford
* Rebecca Stacy

Date: 4/16/2024

## Summary

The purpose of this project was to create a functional claw machine. As a group, we worked to decide what functions to include in our project. We concluded that our claw machine should have the following functions: A functional claw, user control over the claw, a mechanism to sense "coin" placement to play the game, and a structure to house the game. The result of this project was a small functional claw machine. This project was completed over several steps, the first step was to create the box that was housing the game. The next step was to create the gantry system as well as the claw, this led to coding each aspect in Arduino IDE (claw movement, drop, and closing). Followed by the integration of our code into an app and the addition of the "coin" sensor to signal the game to start.

During this project, we were also introduced to "scrum". Scrum is commonly used in settings where groups are working on a large project together. Scrum encourages communication and frequent project updates between team members which in turn can increase the efficiency of teamwork. As a result, we were able to practice efficient communication as a team. Being able to communicate interpersonally is an important skill for many jobs, so practicing it now was a valuable experience.

## Design Description

### Box

#### Equipment
- 6 x 1/8" 11.5 x 23.5" Plywood
- 3 X 1/8" 12 x 12" Clear acrylic sheets
- Wood glue
- Epilog laser cutter
- Adobe Illustrator

#### Procedure

1. The files to laser-cut the required pieces for this build have been included in this repository. We created the files for this part of the project using Adobe Illustrator. There are a few small pieces included in this build so be mindful.
2. After cutting all the pieces, begin assembling by gluing supports to each wall of the box, followed by carefully gluing the walls of the machine to the base of the machine. The support pieces will aid in keeping the walls upright as the glue dries and will also serve as a resting point for the floor of the game.
![IMAGE](https://github.com/Perc312/BAE305-SP24-Project/blob/main/Gluing2.jpg)
3. Glue the floor of the game together this involves creating small walls around the toy drop area and the hole where the wires are strung from the base to the gantry system. You can also glue the chute for the toy drop together and then glue it within the box. Do not glue the floor of the game down because you will need to remove it to work on circuitry that is stored below the floor.
![IMAGE](https://github.com/Perc312/BAE305-SP24-Project/blob/main/FloorGlue.jpg)
![IMAGE](https://github.com/Perc312/BAE305-SP24-Project/blob/main/ToyDrop.jpg)
4. Glue the supports for the acrylic sheet into the corners of the box. After these finish drying, slide the acrylic sheets into the supports, the bottom of the sheet will rest on the floor of the game as well. The sheets of acrylic and the floor of the game will remain unfixed so it is easy to open the mechanism up.

### Claw

#### Equipment
- 1/8" Plywood
- Servo motor
- Bolts and nuts
- Wood glue
- Epilog laser cutter
- Adobe Illustrator

#### Procedure

1. The files to laser-cut the required pieces for this build have been included in this repository as well. We created the files for this part of the project using Adobe Illustrator. The files used to create the claw were inspired by designs found online. 
2. After cutting all the pieces, the servo motor should snap into the wood pieces, there are holes included to secure the two pieces to each other. Secure the two pieces together using a bolt and two nuts
3. Glue the end pieces of the claw onto the claw pieces, this increases the thickness of where the claw grips making it easier to grab things.
4. Finally, add the gear pieces to the servo motor, they should be interlocking. This is done by first gluing a servo piece to the gear with the larger hole, followed by securing this gear to the servo motor. Afterward, use hardware to gently secure the other gear to the first gear. The two gears should be interlocked so when one moves the other moves as well. Ensure that the gears are in the closed position when doing this to make the process easier. 

### Gantry

#### Equipment
- 4 x 12" long, .25" diameter aluminum rods
- Sliders
- 3 x Motors 
- Cardboard
- Rubber bands
- Glue
- String
- Cardboard
- 1/8" plywood
- scotch tape

#### Procedure

1. Cut one 3in by 10in strip of cardboard, four 3in by 1in strips of cardboard, and one 3in by 3in square of cardboard. 
2. Cut notches 2 inches apart into two of the 3x1in strips (shown below) 

![image](https://github.com/Perc312/BAE305-SP24-Project/assets/156240511/d1379599-dae8-4c38-bb2e-3324241431d5)


3. Glue two sliders onto the 3x10in strip of cardboard 2 inches apart such that the aluminum tubes can be slid through perpendicular to the cardboard's long edge. 
4. Flip the strip over so the sliders are on the bottom. Glue the two notched 3x1in strips upright on either side of the 10in edge of the 3x10in strip (shown below). 

![image](https://github.com/Perc312/BAE305-SP24-Project/assets/156240511/2fa5d70e-4c92-4aaf-a994-7d1ee640d097)


5. Glue two sliders onto the 3x3in cardboard square 2 inches apart. Slide two more aluminum rods through the sliders. 
6. Make sure the cardboard square can slide freely along the aluminum tubes. Glue each tube into the notches cut into the 3x1in strips so the sliders are facing down towards the long strip, and the tubes are parallel to each other and to the long side of the 3x10 in strip.
7. Once dry, flip the strip over and attach one motor in between the first set of sliders glued to the bottom of the long strip so the motor is parallel with the first set of rods and sliders. 
8. Once dry, flip the strip back over and attach a second motor onto the 3x3in square so it is parallel with the second set of rods and sliders. 
9. Glue the remaining two 3x1in cardboard strips vertically between the second set of rods so they stick up above them.
10. Poke a hole in each of these strips directly across from each other. Feed one rubber band through each hole and tie on each end so the rubber band is taught. The rubber band should go directly across one spoke of the second motor without touching the body of the motor. 
11. Wrap the rubber band around the spoke of the motor one time
12. Make a small disc out of scotch tape or any lightweight material to glue to the end of the spoke of the motor so the rubber band does not fall off. 
13. Cut two 3in by 4in rectangles of plywood with two 0.3in diameter holes drilled in the top 2 inches apart, and one 0.15in diameter hole drilled in between them (shown below).
 
![image](https://github.com/Perc312/BAE305-SP24-Project/assets/156240511/67c97481-730e-4d5c-94cf-3d4ab6c4cebe)

14. Glue these rectangles onto the top of the box across from each other so the holes align such that the first set of rods can be inserted into them. The apparatus should be inserted so that the long cardboard strip is on top and the cardboard square hangs below.  
15. Repeat steps 10, 11, and 12 using the motor glued to the long strip and the smaller hole in each wood rectangle to thread the rubber band through. 
16. stabilize as needed, final design shown below:

![image](https://github.com/Perc312/BAE305-SP24-Project/assets/156240511/9f1d7088-e3f0-487f-accd-e3c19898f681)
![image](https://github.com/Perc312/BAE305-SP24-Project/assets/156240511/b1388da8-1f9e-48a5-ab85-33a0d50a399d)



### Wiring

#### Equipment
- 2 x Arduino red boards
- 2 X Dual TB6612FNG, H-bridge motor driver
- Line sensor
- Various wires (boy, and girl)

#### Procedure

### Code & App

#### Equipment
- Arduino IDE
- MIT App inventor
- LG G7 Phone

## Testing Description

## Design Decision Discussion

## Test Results Discussion

## Testing Results