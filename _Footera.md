# Parallax System

### INTRODUCTION

As a alternative for the parallax system from Sonic Worlds, we decided to work on a completely new system, built from the ground up. In addition to allowing easily animated parallaxes, it offers an better performance than using Background System Box, built-in layers system or through the Layer Object extension. However, it can be tricky to use without understanding how this system works first.

### BASIC USAGE

First, keep in mind that you can use whatever size you like, as long as all the pieces are at least the size of the window. If your game uses 320×224, all pieces must be **at least** this size. Otherwise, gaps between the parallax pieces can become visible. Furthermore, it is important that you keep all the pieces to the top left hotspot (0,0) and make sure all of the pieces have the same size (e.g. if you have a piece with 640x480 of size, make all the others have the same size). 

To generate a new parallax piece, simply clone a parallax piece by right-clicking on a parallax piece and accessing the "clone" option. This ensures that all parts maintain their properties correctly.

The system is fully automated, so you don't need to mess around with math for each piece to move. All you need to do is edit the Offset or Scroll values to the desired values. Recently, a system to facilitate the ordering of parallaxes was implemented. All you need to do is edit the "SubLayer" value to the desired value, considering that the higher the number, the further forward it will be.

Parallax has support for act transition, but this can be complex for beginners. The fact is that when the transition is activated, the framework automatically loads the positions that each piece of parallax had in the previous level room. Note that in ACT 1 the parallax IDs range from 1 to 4, but in ACT 2 they range from -1 to 4. This is because ACT 2 also uses the parallaxes from ACT 1. So to prevent them from appearing incorrectly in the transition, the IDs of each parallax piece need to match what they were in the previous level.