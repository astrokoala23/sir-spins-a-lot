# Journal - Building Sir Spins-a-lot
- Made by: @astrokoala23
- Repository link: [https://github.com/astrokoala23/sir-spins-a-lot](https://github.com/astrokoala23/sir-spins-a-lot/)
- Total hours so far: 3.5

## Journal 2 - Research (3 hrs)

Turns out I have no idea how a 3D printer works. I watched a 2-hour long video by Dr. D Flo (legend) and still didn't quite get how an extrusion drive worked.

Anyways, the main part of this session was really just discovering. I had inspiration for what it _could_ look like, but not what it _should_ look like. So, I went online and looked at a bunch of printers (really helps) and found the dream - Prusa i3 mk3! It was similar to the linear rod thingy that I wanted, and gave a solution that I spent a whole half hour figuring out - how to make the Z-axis _not_ fall when powered off. Turns out it just used screw thingies (not quite sure what they're called.

From what I could see the Prusa i3 mk3 (which now shall be referred to as the i3 bcoz I'm lazy) was actually pretty simple. I planned to change a decent amount. First of all, the bed that moved along the Y-axis would not be rectangular, nor would it need a rail/rod/anything to move on, since it would just be a circular spinning bed. I thought about adding a heated bed, but then I would have to do some fancy slip ring stuff that I could not be asked to do.

The i3 didn't have any visible aluminium extrusion (or i'm just dumb), but I'll add them along the Z-axis to hold linear rails, and prob the r-axis (it's a cylindrical coord printer), but I'm still looking.

next step is CAD!

## Journal 1 - Vision Board (0.5 hrs)

So, I got started on how my 3D printer, Sir Spins-a-lot (now referred to as SSAL for simplicity) will look like. I knew it had to be a polar 3D printer, but as I went down the rabbit hole, I learned that there are two types of polar 3D coord systems:

  - Cylindrical (r, theta, z)
  - Spherical (r, theta, phi)

I figured cylindrical would be easier, since the z-axis is basically the same in a Cartesian 3D printer.

Now, I had a really good idea of what is should look like, but knowing how it would work is kinda not really my thing. I'm not good at CAD (for now) so I made a vision board (first time making one, kinda satisfying)!

<img width="554" height="444" alt="image" src="https://github.com/user-attachments/assets/14b518ba-aaca-41f4-b178-f217c763381a" />

I realised I had a drawing robot that had a belt tensioner system thingy that would theoretically work, since `r` and `z` would be covered, and `theta` would be a spinning turntable-like baseplate. So, I basically had a chunk of part selection done for me.

For the screen, I saw two options, one in the middle, and one on the side. I chose the side one because it just looked cleaner. I thought about an enclosure, but decided against it.
