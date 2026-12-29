# Tesla-Coil-Resonator
A documentation of the resonator build process of the ZVS-DRSSTC project.

In this repo, we only consider the build process we have gone through to construct the Tesla coil resonator, without mentioning the driver circuit. We discuss how the four components (Topload, Secondary Coil, Primary Coil, Ground Plane) were constructed and assembled, and how the resonant frequency was measured.

Here is a photo of the final assembly:

<img width="1920" height="2560" alt="FinalRes_2" src="https://github.com/user-attachments/assets/f9a9f253-33db-4a1c-b86d-c65e8f96275e" />


1- Topload:

The topload was made with an 8cm diameter aluminum flex tube that was shaped into a toroid around an 11.5cm diameter plastic former.

<img width="960" height="1280" alt="Toroid_1" src="https://github.com/user-attachments/assets/ec38176d-937d-42ee-84bb-3b2921a85bc5" />

This torus is then wrapped in aluminum tape in order to make its surface smoother, then it is sat atop the secondary coil former (12.5cm in diameter).

<img width="1280" height="722" alt="Toroid_2" src="https://github.com/user-attachments/assets/ce57ca97-55b4-42e2-8c91-b9bf866c6d0b" />


2- Ground Plane:

This component is necessary to further reduce the resonant frequency.

A wooden disk of an approximate diameter of 48cm is cut, then covered by aluminum foil and aluminum tape from one side only, as can be seen in the full assembly photo.

<img width="960" height="1280" alt="GP" src="https://github.com/user-attachments/assets/8c5035d1-46ca-4eec-9902-eb3bb3be266e" />

After twisting four wires together, we connect one side to the ground plane, and the other side to a hot water radiator's exposed pipe. Then the bottom of the secondary connects to the ground plane too.

The purpose of that grounding cable was to ensure that the ground plane's voltage is forced to stay at or near 0V. In one instance, the cable got disconnected from the pipe during operation, causing a small corona discharge to form between the primary coil's terminals and the ground plane (they were in direct contact).


3- Primary Coil:

A 16cm diameter PVC pipe was cut 21.5cm long, and was used to wind the primary coil with 2.5mm isolated copper wire. However, this turned out to be a poor choice because the isolation melted during operation, causing its twisted terminal's inner copper cores to contact, which subsequently led to the explosion of the driver MOSFETs.

<img width="1280" height="722" alt="Pri" src="https://github.com/user-attachments/assets/65fa9085-16a3-444b-88f2-031c99df5107" />

An upgraded version of the coil was constructed with two 2.5mm wires in parallel instead of one:

<img width="828" height="960" alt="Pri_2" src="https://github.com/user-attachments/assets/3fbfcc4b-126c-4ee8-b8bb-284c387117e0" />

The primary coil inductance was about 3uH with three turns.


4- Secondary Coil:

The construction of this element was not as straightforward. We had to first build a manually operated winding machine that is able to count the number of turns using a Hall effect sensor and an Arduino.

First, a 43cm long PVC pipe with a diameter of 12.5cm was cut.

<img width="576" height="1062" alt="sec_2" src="https://github.com/user-attachments/assets/ed174668-1035-4566-9b99-351e6b20a8c2" />

We marked a line parallel to the central axis of the pipe, and drew two circles perpendicular to that axis using papers taped to that line as guides, each 3cm away from one edge of the tube, making the actual copper coil about 40cm long.

<img width="960" height="1280" alt="sec_1" src="https://github.com/user-attachments/assets/d17a2132-e63b-4859-84bc-dce522da9b06" />

<img width="720" height="1280" alt="sec_3" src="https://github.com/user-attachments/assets/2d0e42e9-7041-4839-aa66-a21f031196b6" />

It is important that the ends were cleanly cut, in order to guarantee that both coils had axes that are perpendicular to the ground plane.

Now we discuss the construction of the winding machine:

Two parallel slabs of wood were fixed to a wooden base, one from either side, then two ball bearings were mounted on top of them. This assembly is supposed to hold the PVC former and allow it to revolve about its axis freely.

<img width="960" height="1280" alt="mach4" src="https://github.com/user-attachments/assets/86ac6082-997e-4778-833f-a0694fe858e6" />

Now two square wooden pieces are cut, drilled with holes in the center, and are used to hold the pipe while allowing us to insert a threaded rod that is coaxial with the pipe.

<img width="1920" height="2560" alt="mach2" src="https://github.com/user-attachments/assets/5d118e24-c18b-470f-a187-7f74be761c19" />

An aluminum tube is added to hold the enameled copper wire spool and allow it to spin and slide freely to the left or right.

<img width="2560" height="1920" alt="mach3" src="https://github.com/user-attachments/assets/0925c928-7a16-41d4-9d24-3cc7ac1d38c5" />

A 3D printed wheel is attached to one wooden piece. Using heat, we inserted a nut into the printed wheel and tightened two other nuts from both sides of the pipe to hold everything together. Now rotating the threaded rod won't cause the bolts to come loose.

<img width="1280" height="689" alt="x" src="https://github.com/user-attachments/assets/8e032d6f-9754-46fa-8258-faceeca968e0" />

<img width="930" height="960" alt="t" src="https://github.com/user-attachments/assets/d39202f4-b534-4659-94d1-b031d96f5b27" />

Now, to spin the PVC pipe, we fix a 12V DC motor with a gearbox to a wooden board using 1mm copper wires fed through holes in the board.

<img width="2560" height="1444" alt="h" src="https://github.com/user-attachments/assets/95842038-8c30-48ef-af15-604590654b39" />

And we connect the motor shaft to the threaded rod using a stepper motor shaft coupler.

<img width="2560" height="1444" alt="f" src="https://github.com/user-attachments/assets/9e5efc48-1c5a-4863-82a0-183897fc0cde" />

The board is fixed orthogonally to the right side wooden slab using screws and a drill, making sure to align the motor with the axis of rotation.

<img width="1280" height="722" alt="c" src="https://github.com/user-attachments/assets/bdddc9c6-1d9a-44a2-95e4-b681e444edb9" />

A demonstration of the machine's operation is shown here: https://youtu.be/DmCdJi5Fo2E

We also constructed a roller to feed the wire from the spool to the PVC pipe. A fixed one is not ideal because it would require a third operator to move it to the side as the coil winds,

<img width="1280" height="722" alt="s" src="https://github.com/user-attachments/assets/5b9371cc-e501-414a-94bd-4eb8717a4a07" />

so we made another handheld one that can be seen in the following winding demo of the actual secondary coil: https://youtube.com/shorts/lrv3J_hzXcg?feature=share

As you can see in the video, this machine requires two people to be operated, one to feed the wire to the PVC pipe and make sure no gaps or overlaps happen between the turns, and a second one to control the speed of the motor and free the wire when it gets stuck in the spool. The winding process took about 45 mins.

The completed coil is shown in the following figure:

<img width="1444" height="2560" alt="o" src="https://github.com/user-attachments/assets/06e6847a-b91c-4f31-8b35-4b8cd34df3bc" />

The total number of turns was approximated to be 1416 turns by counting that of a 2cm segment measured by a caliper because of the validity of the constant pitch assumption:

<img width="1280" height="960" alt="a" src="https://github.com/user-attachments/assets/520969bf-be10-4e98-a7c5-c80936ad3098" />

The nominal copper core diameter is 0.25mm and the length of the coil is 39.98cm.

Using a Styrofoam spacer, the secondary coil is inserted coaxially into the primary coil former as shown here:

<img width="1280" height="1280" alt="b" src="https://github.com/user-attachments/assets/0fc3f258-cb71-4f6a-b6cc-de5631ea9480" />

To protect the secondary winding from mechanical damage, or racing sparks, we cover the coil with four clear A4 cover sheets that are made with rigid PVC; it can withstand high voltages. We recommend the use of Kapton tape instead if available.
<img width="1280" height="722" alt="h" src="https://github.com/user-attachments/assets/20140533-4526-4c45-8cbc-3cd7d11f2a00" />



5- Measurement of the resonant frequency:

By driving the primary coil with a function generator through a 100ohm resistor, we can excite this distributed system with a variable frequency and observe the response on the oscilloscope.

Channel 1 is connected to a probe that is suspended in the air close to the topload, and channel two measures the output voltage of the function generator. A frequency meter is also connected across the output of the generator to validate the readings on its screen, as shown in the following setup:

<img width="1444" height="2560" alt="c" src="https://github.com/user-attachments/assets/8da0335c-e2bc-4029-972a-dc054a7e931d" />

<img width="2560" height="1444" alt="p" src="https://github.com/user-attachments/assets/f6e162b6-dea8-4e95-b6e1-1bff4872003c" />

This helical transmission line supports infinitely many resonant modes, the first of which being the fundamental quarter-wave resonance, in which the voltage profile looks like sin(x) over the domain [0,pi/2]. The voltage is 0V at the bottom of the coil, and maximum at the top.

The first resonance is measured to be about 153.4kHz, during which the response is 180deg out of phase with the input voltage of the generator.

<img width="1280" height="720" alt="n" src="https://github.com/user-attachments/assets/434fab57-0614-44af-b49c-7dc82da2b1a0" />

That is because the current of the primary is almost in phase with its voltage, due to the 100ohm resistor dominating the 2\*pi\*153.4kHz\*3uH = 2.3ohms of the primary, which implies the induced current in the secondary is 90deg out of phase with the source voltage, and because the coil is operating at its first resonance, the voltage at the top is 90deg out of phase with the current at the bottom, hence arg(Vtop)-arg(Vsource) = 90+90 = 180deg.

A second resonance is found at about 405.39kHz. This is the three-quarter-wave resonance, in which the ideal voltage profile looks like |sin(x)| over the domain [0,3pi/2], as shown in the following video: https://youtu.be/d0Woq6SOBrg

The voltage amplitude first increases from the bottom to a maximum, then decreases to a minimum, and rises again towards the top, where it is not zero. For an ideal uniform line, the maximum is at L/3 and the minimum at 2L/3, such that L is the length of the coil. In the real coil, these positions can be shifted by the topload.

Explanation of the voltage profile:

Because this is a linear system (no magnetic saturation), exciting the system with a sinusoidal input guarantees that the voltage and current at every point along the coil is going to be sinusoidal. Hence we can represent the voltage at every point as a phasor. If we plot the phasor magnitude of the voltage of each turn along the length of the secondary, we get different profiles according to the frequency of excitation.


6- Winding machine counting system:

Our stated goal in the beginning was to make a winding machine that could count in two directions, such that clockwise rotation increments the counter, and backwards rotation decrements it. My idea was to use two reed switches, but those were not available. Then the usage of a single Hall effect sensor was proposed (yes, we only had one module). By properly processing the analog output of the sensor, the code, if well written, could theoretically figure out the direction of rotation, as in this particular implementation:

<img width="1080" height="2400" alt="u" src="https://github.com/user-attachments/assets/27f00f2f-43a8-4143-bbe7-7299d6d4ddf2" />

<img width="1280" height="722" alt="j" src="https://github.com/user-attachments/assets/bb736c2a-3295-4f98-9db7-ca5ae471d0ed" />

The only problems faced was that at high angular speeds the code glitches and it skips some counts, and that the Arduino occasionally freezes after a random amount of time. Fearing that we won't obtain a highly reliable solution in time, we decided to just approximate the number of turns, instead of continuing to debug the code.

The other team members have proposed using two infrared sensors and have designed the code, but for the same reason, we decided not to implement them.

/////////////////////////////////////

Collaborators: Special thanks to everyone who contributed to this project.

@Ghi06les:

- Measuring and cutting the primary and secondary coils' PVC formers with high accuracy.
- Hammering the two wooden slabs into the sides of the base.
- Fixing the ball bearings atop the slabs.
- Attaching the printed wheel to the wooden side piece.
- Co-designed dual IR sensor counting system (wrote the Arduino code).

@yourduck:

- Forming the topload into its intended toroidal shape.
- Covering the topload with aluminum tape.
- Traced the circular outline of the ground plane with the intended diameter.
- Laminated the ground plane with aluminum foil and tape.
- Made the Styrofoam primary-secondary spacer.
- Co-operated the winding machine by controlling the speed of the motor and freeing the wire when it gets stuck in the spool.
- Attached the motor assembly to the right hand side wooden slab.
- Carved the circular trenches that hold the secondary former during rotation.
- Glued the wire spool rail to the winding machine .

@Anniii888:

- Making the twisted pair cable of the primary coil.
- Making the primary coil.

@idir456:

- Co-designed dual IR sensor counting system (determined optimal placement of the IR sensors and helped develop the logic for the code).
- Helped in the measurement of the resonant frequency.

@attia-abdallah:

- Wrote code for the Hall effect sensor module based counting system.
- Made the grounding cable (2.5 meter bundle of 4 cables twisted together) alongside Chemsou.

@yacine-abd11:
 -Laminated the surface of the secondary coil with transparent sheets.
 -made the connections for the secondary and helped assemble the final system.

 
Abdelmalek helped in the troubleshooting of the Hall effect sensor module based counting system, and helped in writing the code.

Massil proposed rotary encoder based solution for turn counting system and helped cut the wooden disk alongside with salah (still dont have thier usernames)


