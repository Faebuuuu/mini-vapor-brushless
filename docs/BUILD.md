# Build instructions

In the pictures, **orange** parts are new in that step, **blue** parts are jigs that come off again, and grey parts are already in place. Left and right are as seen from behind the plane, looking forward.

![Finished frame without covering](images/step-10-complete.png)

## What you need

### Printed parts

| Group | Parts |
|---|---|
| Body | Motor mount, front wing mount, rear wing mount, tail assembly |
| Wing | 2 wing connectors, 1 tall middle rib post, 2 short outer rib posts, 2 rib connectors A, 2 rib connectors B |
| Elevator | Elevator 1 left, Elevator 1 right, Elevator 2 (cross piece), Elevator 3, Elevator 4 (with control horn) |
| Fin | Vertistab main, 2 fin spacers |
| Landing gear | Landing gear, landing glides A and B, aft landing gear |
| Holders | Servo holder, ESC holder, battery holder |
| Jigs | Multi rod cutter, motor spacer, 126 mm spar spacer, back spacer, 2 U-channel rib spacers, elevator jigs 1 and 2 |

### Choose the front wing mount

The front wing mount also holds the landing gear. Pick one of three options before you start:

![Front mount options: with inserts, without inserts, rear mount](images/front-mount-options.png)

| Option | Print | You also need |
|---|---|---|
| **With heat-set inserts** (left, standard) | `Wing Mount front`, already on the print plate | 2 M1.4 heat-set inserts, 2 M1.4 screws |
| **Without inserts** (middle) | [`Wing Mount front (no inserts)`](../stl/options/Wing%20Mount%20front%20%28no%20inserts%29.stl) | 2 M1.4 screws |
| **No landing gear** (right) | `Wing Mount back` twice, one for the front and one for the rear | Nothing |

- **With heat-set inserts:** the holes are 2 mm wide and 2 mm deep, so use inserts made for a 2 mm hole and no longer than 2 mm. This is the best choice if you want to take the landing gear off again.
- **Without inserts:** the holes are 1.2 mm wide, and the screws cut their own thread in the plastic. Don't overtighten them.
- **No landing gear:** the rear mount has the same length and strut height as the front one, so the wing stays the same. Leave out the landing gear, the glides and the two 90 mm rods. The plane is lighter, but has to be hand launched and landed on its belly.

### Carbon rods

| Diameter | Length | Pieces | Used for |
|---|---|---|---|
| 1.5 mm | 200 mm | 1 | Body spar |
| 1 mm | 25 mm | 1 | Front wing strut |
| 1 mm | 20 mm | 1 | Rear wing strut |
| 1 mm | 15.5 mm | 2 | Fin post and elevator hinge |
| 1 mm | about 6.4 mm | 2 | Motor mount stiffeners |
| 0.8 mm | 90 mm | 2 | Landing legs (approximate, adjust to suit) |
| 0.5 mm | 500 mm | 1 | Elevator outline |
| 0.5 mm | 300 mm | 2 | Wing outlines |
| 0.5 mm | 250 mm | 1 | Fin outline |
| 0.5 mm | 129.4 mm | 1 | Middle rib, top |
| 0.5 mm | 127.8 mm | 1 | Middle rib, bottom |
| 0.5 mm | 117 mm | 2 | Outer ribs, top |
| 0.5 mm | 116 mm | 2 | Outer ribs, bottom |
| 0.5 mm | 12 mm | 4 | Wing connector braces |

You also need a fine saw blade no thicker than 0.5 mm, small PCB drill bits (0.6, 0.9, 1.1 and 1.6 mm) with a pin vise, glue, a lighter, a soldering iron for the heat-set inserts, thin covering film, small screws and hook-and-loop tape.

## Step 1: Cut the rods

![Rod cutter with one labelled groove for each length](images/step-01-cutter.png)

1. Lay the rod in the groove with its length on it and push it against the closed end.
2. Saw through the rod in the cross slot. Cut slowly, so the carbon doesn't splinter.
3. Printed holes often come out too small. Drill them to size with small PCB drill bits. Turn the bit by hand in a pin vise and keep it straight, because PCB bits snap easily.
   - 0.5 mm rods: 0.6 mm bit
   - 0.8 mm rods: 0.9 mm bit
   - 1 mm rods: 1.1 mm bit
   - 1.5 mm rod: 1.6 mm bit
4. Test each rod in its printed part before you use any glue.

The 200, 250, 300 and 500 mm rods are used at their full length. The two short motor mount stiffeners have no groove in the cutter, so cut them by hand from a leftover piece of 1 mm rod.

> **Safety:** wear a dust mask and eye protection when you cut carbon, and wipe up the dust with a damp cloth.

## Step 2: Build the body

![Spar with motor mount, wing mounts and struts in the blue spacers](images/step-02-body.png)

1. Glue the two short 1 mm rods into the two channels on the front of the motor mount. They make it stiffer. They must lie flush, because the motor sits on top of them, and must not stick into the hole for the spar.
2. If you use heat-set inserts, melt them into the front wing mount now, before any carbon rod is near it. Push them in slowly from the underside with a soldering iron until they are flush.
3. Slide the front and rear wing mounts onto the 1.5 mm spar. They are closed rings, so they must go on before the parts at the ends. The front mount is the one with the two screw holes. Point its flat screw plate down, away from the strut.
4. Push the motor mount onto the front end of the spar.
5. Lay the spar in the grooves of the three spacers: motor spacer, 126 mm spar spacer, back spacer.
6. Push the parts against the spacers:
   - The motor spacer sits between the motor mount and the front wing mount.
   - The spar spacer sits between the two wing mounts and puts them 130 mm apart, centre to centre.
   - The back spacer sits behind the rear wing mount.
7. Put the 25 mm strut in the front mount and the 20 mm strut in the rear mount. Lay each strut in the short groove of its spacer, so both point the same way.
8. Glue the motor mount, wing mounts and struts with small drops. Keep the glue off the spacers, and take them away once it has set.

![The two stiffening rods in the front of the motor mount](images/motor-mount-stiffeners.png)

## Step 3: Add the wing connectors

![Wing connectors with braces on the struts](images/step-03-connectors.png)

1. Glue two 12 mm braces into the lower slots of each wing connector.
2. Push the connectors onto the struts. The rib slots of the front and rear connector must face each other.
3. Look along the spar from behind. Both connectors must line up before you glue them.

The front strut is 5 mm longer, so the wing sits slightly nose up.

## Step 4: Build the outer ribs on the table

![Two finished outer ribs lying flat on the table](images/step-04-outer-ribs.png)

Build both outer ribs completely before you touch the 300 mm wing rods. Once the wing outline is closed, they can't be fitted any more. The two ribs are identical.

1. Cover the table with baking paper, so the glue doesn't stick to it.
2. Thread a short rib post onto one 117 mm and one 116 mm rod.
3. Lay rib connector A on the left and B on the right. Their flat backs lie on the table, the open slots face up, and the slotted ends point at each other.
4. Lay the rods in the slots. The 117 mm rod is the curved one and goes in the slanted slots, away from you. The 116 mm rod goes in the straight slots.
5. Centre the rods, because they reach only about 1.7 mm into each slot. The holes in the two connectors should be about 124.6 mm apart, centre to centre.
6. Slide the post to the middle, then glue the rods and the post. Keep glue out of the holes in the connectors, because the wing rod has to slide through them.
7. Build the second rib in the same way, and let both set.

## Step 5: Wing outline and middle rib

![Finished outer ribs threaded onto the 300 mm wing rods](images/step-05-thread-ribs.png)

1. Thread one finished outer rib onto each 300 mm wing rod: push the rod through one connector, bend it round gently, and push it through the other. The open slots face the wing tip, and the rod ends come out on the flat back.
2. Turn the ribs the right way round, with the curved rod on top:
   - Right wing: B at the front, A at the rear
   - Left wing: A at the front, B at the rear
3. Push the ends of each rod into the front and rear wing connector arms.
4. Check that both wing halves have the same shape, then glue the rod ends into the arms.

![Outer ribs positioned with the blue U-channel spacers, and middle rib](images/step-05-wing.png)

5. On one wing, clip the two U-channel spacers over the wing rod, one at the front and one at the rear. One end of each spacer sits against the tip of the wing connector.
6. Slide the rib up to the other ends of the spacers. It now sits 44 mm from the wing connectors.
7. Stand the rib upright and glue its connectors to the wing rod. Keep the glue off the spacers. Take them off once it has set, and repeat on the other wing.
8. Thread the tall rib post onto the 129.4 mm and 127.8 mm rods. The longer rod goes on top.
9. Fit both rods between the two wing connectors. Slide the post to the middle, stand it upright and glue it.

> **Safety:** wear eye protection while you bend the rods. They can snap or spring out.

## Step 6: Elevator

![Elevator on its two blue jigs, front on the left](images/step-06-elevator.png)

![Photo of the elevator on the printed jigs](images/photo-elevator-jigs.webp)

1. Warm the control horn on Elevator 4 briefly with a lighter and bend it up, square to the part. Do this before you add any carbon rod.
2. Lay the two elevator jigs flat on the table, point to point, and put the elevator parts in their places. The large jig is the rear edge. Elevator 2 goes where the points meet.
3. Start the 500 mm rod at one rear corner. Run it diagonally through the cross piece to the opposite front corner.
4. Lead the rod round in a loop to the rear edge, along the rear edge, and round in a second loop to the other front corner.
5. Run it diagonally back through the cross piece to the last rear corner.
6. Even out the two loops, then glue the rod at each printed part. Keep the glue off the jigs, and lift the elevator off once it has set.

## Step 7: Tail and fin

![Tail assembly with elevator and fin](images/step-07-tail.png)

1. Glue the tail assembly onto the rear end of the spar. Its upright tube must be parallel to the wing struts.
2. Join the elevator to the tail with one 15.5 mm rod as the hinge. Glue the rod only to the elevator parts, so the hinge stays free.
3. Glue the other 15.5 mm rod into the Vertistab main part. This is the fin post.
4. Bend the 250 mm rod into a loop and glue both ends into the Vertistab main part.
5. Put one fin spacer on the post, push the post through the tail tube, and glue the second spacer to the post underneath. Keep glue out of the tube.
6. Check that the fin and the elevator both move freely.

## Step 8: Landing gear

Skip this step if you chose the option without landing gear.

![Landing gear, legs and glides](images/step-08-gear.png)

1. Snap the landing gear onto the spar from below, at the front wing mount.
2. Fix it from below with two M1.4 screws, 3 to 4 mm long. They go through the landing gear into the inserts, or straight into the plastic if you chose the mount without inserts. If a screw is tight in the landing gear, open that hole slightly with a 1.5 mm drill.
3. Glue the two 90 mm legs into the landing gear. Use very little glue, and wipe off anything that comes out at the edge.
4. Glue glide A onto the right leg and glide B onto the left leg, with their round ends facing forward. Set both flat to the ground before the glue sets.

The legs are a weak spot: they tend to snap where they leave the printed part. Keep spare rods ready.

## Step 9: Holders and electronics

![ESC holder and servo holder on the spar](images/step-09-holders.png)

1. Screw the motor to the motor mount with its three screws.
2. Clip the ESC holder and the servo holder onto the spar. In the model, their centres are about 67 mm and 122 mm behind the front end of the spar.
3. Clip on the battery holder and stick hook-and-loop tape to it.
4. Screw the two servos to the servo holder, and fix the ESC and the receiver.
5. Connect everything **without the prop** and check that the motor turns the right way.
6. Centre the servos, then link one to the horn on the fin and the other to the horn on Elevator 4.

Don't glue the holders yet. You may need to move them to balance the plane.

## Step 10: Covering

![Photo of the covered fin](images/photo-fin.webp)

1. Cut the film slightly larger than each frame.
2. Put a thin line of glue on the outline rod and lay the film on without pulling it tight. Too much tension twists the frame.
3. Cover both wing halves, the elevator and the fin. The wing film lies on top of the ribs.
4. Let the glue dry, then trim the film a few millimetres outside the rod.

The elevator is easier to cover flat on the table, before Step 7.

## Before the first flight

- [ ] Both wing halves have the same shape and height
- [ ] The elevator is level with the wing, and the fin stands upright
- [ ] Fin and elevator move freely and return to centre
- [ ] The controls move the right way
- [ ] The prop is on the right way round and spins freely
- [ ] The plane balances with the battery fitted

## Not documented yet

- The exact balance point
- The position of the battery holder and the aft landing gear
- The control links from the servos to the fin and elevator
