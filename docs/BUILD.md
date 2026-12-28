# Build instructions

In the pictures, **orange** parts are new in that step, **blue** parts are jigs that come off again, and grey parts are already in place. Left and right are as seen from behind the plane, looking forward. Some pictures leave out finished parts, so you can see the new ones better.

![Finished frame without covering](images/step-10-complete.png)

The [assembly video](mini-vapor-assembly.mp4) shows the same steps as an animation (4 minutes, no sound).

## What you need

### Printed parts

| Group | Parts |
|---|---|
| Body | Motor mount, front wing mount, rear wing mount, tail assembly |
| Wing | 2 wing connectors, 1 tall middle rib post, 2 short outer rib posts, 2 rib connectors A, 2 rib connectors B |
| Elevator | Elevator 1 left, Elevator 1 right, Elevator 2 (cross piece), Elevator 3, Elevator 4 (with control horn) |
| Fin | Vertistab main, 2 fin spacers |
| Landing gear | Landing gear, landing glides A and B, aft landing gear |
| Holders | Servo holder, 2 ESC holders (the second one holds the receiver), battery holder |
| Jigs | Multi rod cutter, motor spacer, 126 mm spar spacer, back spacer, 2 U-channel rib spacers, elevator jigs 1 and 2 |

The print plate has only one ESC holder, so print [`ESC Holder`](../stl/plane-parts/ESC%20Holder.stl) once more.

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
- **No landing gear:** the rear mount has the same length and strut height as the front one, so the wing stays the same. Leave out the landing gear, the glides, the aft landing gear, the two 90 mm rods and the tail skid rod. The plane is lighter, but has to be hand launched and landed on its belly.

### Carbon rods

| Diameter | Length | Pieces | Used for |
|---|---|---|---|
| 1.5 mm | 200 mm | 1 | Body spar |
| 1 mm | 25 mm | 1 | Front wing strut |
| 1 mm | 20 mm | 1 | Rear wing strut |
| 1 mm | 15.5 mm | 2 | Fin post and elevator hinge |
| 1 mm | about 6.4 mm | 2 | Motor mount stiffeners |
| 0.8 mm | 90 mm | 2 | Landing legs (approximate, adjust to suit) |
| 0.8 mm | about 20 mm | 1 | Tail skid (see Step 8) |
| 0.5 mm | 500 mm | 1 | Elevator outline |
| 0.5 mm | 300 mm | 2 | Wing outlines |
| 0.5 mm | 250 mm | 1 | Fin outline |
| 0.5 mm | 129.4 mm | 1 | Middle rib, top |
| 0.5 mm | 127.8 mm | 1 | Middle rib, bottom |
| 0.5 mm | 117 mm | 2 | Outer ribs, top |
| 0.5 mm | 116 mm | 2 | Outer ribs, bottom |
| 0.5 mm | 12 mm | 4 | Wing connector braces |

You also need a cutter knife with a cutting mat (or a fine saw blade no thicker than 0.5 mm), small PCB drill bits (0.5, 0.8, 1 and 1.5 mm) with a pin vise, glue for the frame, spray glue for the covering (3M Super 77 or similar), a lighter, a soldering iron for the heat-set inserts, thin cling film or another thin, flexible plastic film, small screws, and 1 small, thin elastic hair tie for the battery.

## Step 1: Cut the rods and drill the holes

![Rod cutter with one labelled groove for each length](images/step-01-cutter.png)

1. Lay the rod in the groove of the printed rod cutter with its length on it, and push it against the closed end.
2. Put a cutter knife in the cross slot and roll the rod under the blade with light pressure until it is cut through.
3. Printed holes often come out too small. Drill the holes for the rods to size with small PCB drill bits of exactly the rod diameter: 0.5, 0.8, 1 or 1.5 mm. Turn the bit by hand in a pin vise and keep it straight, because PCB bits snap easily.
4. Test each rod in its printed part before you use any glue.

A fine saw blade in the cross slot works too. Saw slowly, so the carbon doesn't splinter.

The rod cutter has no groove for the 200, 250, 300 and 500 mm rods. Buy them in that length, or measure them with a ruler and roll them under the knife on a cutting mat. The two short motor mount stiffeners have no groove either. Cut them the same way from a leftover piece of 1 mm rod.

> **Safety:** wear a dust mask and eye protection when you cut carbon, and wipe up the dust with a damp cloth.

## Step 2: Build the body

![Spar with motor mount, wing mounts and struts in the blue spacers](images/step-02-body.png)

1. Glue the two short 1 mm rods into the two channels on the front of the motor mount, as in the second picture. They make it stiffer. They must lie flush, because the motor sits on top of them, and must not stick into the hole for the spar.
2. If you use heat-set inserts, melt them into the front wing mount now, before any carbon rod is near it. Push them in slowly from the underside with a soldering iron until they are flush.
3. Slide the front and rear wing mounts onto the 1.5 mm spar. They are closed rings, so they must go on before the parts at the ends. The front mount is the one with the two screw holes. Point its flat screw plate down, away from the strut. If you build without landing gear, both mounts are the same.
4. Push the motor mount onto the front end of the spar. Its motor plate points up, the same way as the struts.
5. Lay the spar in the grooves of the three spacers: motor spacer, 126 mm spar spacer, back spacer. The motor and back spacers are mirror images. The hook of each one reaches over the wing mount to the strut, as in the first picture. If it points the wrong way, swap the two.
6. Push the parts against the spacers:
   - The motor spacer sits between the motor mount and the front wing mount.
   - The spar spacer sits between the two wing mounts and puts them 130 mm apart, centre to centre.
   - The back spacer sits behind the rear wing mount.
7. Put the 25 mm strut in the front mount and the 20 mm strut in the rear mount. Lay each strut in the short groove of its spacer, so both point the same way.
8. Glue the motor mount, wing mounts and struts with small drops. Keep the glue off the spacers, and take them away once it has set.

![The two stiffening rods in the front of the motor mount](images/motor-mount-stiffeners.png)

## Step 3: Add the wing connectors

![Wing connectors with braces on the struts](images/step-03-connectors.png)

1. Glue two 12 mm braces into each wing connector, one on each side. They run from the slot under the wing arm down to the slot at the foot.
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
2. Lay the two elevator jigs flat on the table, point to point, with the large jig at the rear. Put the elevator parts in their places:
   - Elevator 1 left and right: the two rear corners
   - Elevator 2: the middle, where the points meet
   - Elevator 3: the front right corner
   - Elevator 4: the front left corner, with the horn pointing up
3. Start the 500 mm rod at one rear corner. Run it diagonally through the cross piece to the opposite front corner.
4. Lead the rod round in a loop to the rear corner on the same side, along the rear edge to the other rear corner, and round in a second loop to the other front corner.
5. Run it diagonally back through the cross piece to the rear corner on the other side.
6. Even out the two loops, then glue the rod at each printed part. Keep the glue off the jigs, and lift the elevator off once it has set.

**Tip:** cover the elevator now, while it still lies flat on the table. Step 10 explains how.

## Step 7: Tail and fin

![Tail assembly with elevator and fin](images/step-07-tail.png)

1. Glue the tail assembly onto the rear end of the spar. Its upright tube must be parallel to the wing struts.
2. Join the elevator to the tail with one 15.5 mm rod as the hinge. Glue the rod only to the elevator parts, so the hinge stays free.
3. Glue the other 15.5 mm rod into the Vertistab main part. This is the fin post.
4. Bend the 250 mm rod into a loop and glue both ends into the Vertistab main part.
5. Put one fin spacer on the post and push the post through the tail tube. Glue the aft landing gear to the end of the post underneath, with its arm pointing straight back. Keep glue out of the tube. If you build without landing gear, glue the second fin spacer there instead.
6. Check that the fin and the elevator both move freely.

## Step 8: Landing gear

Skip this step if you chose the option without landing gear.

![Landing gear, legs and glides](images/step-08-gear.png)

1. Snap the landing gear onto the spar from below, at the front wing mount.
2. Fix it from below with two M1.4 screws, 3 to 4 mm long. They go through the landing gear into the inserts, or straight into the plastic if you chose the mount without inserts. If a screw is tight in the landing gear, open that hole slightly with a 1.5 mm drill.
3. Glue the two 90 mm legs into the landing gear. Use very little glue, and wipe off anything that comes out at the edge.
4. Glue glide A onto the right leg and glide B onto the left leg, with their round ends facing forward. The glides stand upright on their edge, like skates, with the flat side facing out. Line both up with the spar before the glue sets.
5. Cut a 20 mm piece of 0.8 mm rod for the tail skid. You can use the 20 mm groove of the rod cutter. Push it into the arm of the aft landing gear, but don't glue it yet.
6. Stand the plane on a table and hold the elevator in neutral, in line with the spar. It must not touch the table. In the model, a 12 mm rod is just long enough, and 20 mm leaves a gap of about 8 mm. If the elevator touches, use a longer rod. Then glue the rod in.

![Tail skid on the table, with a gap under the elevator](images/step-08-tail-skid.png)

The legs are a weak spot: they tend to snap where they leave the printed part. Keep spare rods ready.

## Step 9: Holders and electronics

![ESC, battery, receiver and servo holders on the spar](images/step-09-holders.png)

1. Screw the motor to the motor mount with its three screws.
2. Clip the first ESC holder onto the spar right behind the front wing mount. Turn it so its flat plate lies on top of the spar.
3. Clip the battery holder on right behind it, with its plate below the spar. One small, thin elastic hair tie holds the battery against the underside. The holder has hooks at its corners for it.
4. Clip the servo holder on with its plate below the spar. In the model, its centre is about 122 mm behind the front end of the spar.
5. Clip the second ESC holder on for the receiver, about 10 mm in front of the servo holder. Its plate lies on top of the spar, like the first one.
6. Screw the two servos to the servo holder. Fix the ESC and the receiver on top of their holders.
7. Connect everything **without the prop** and check that the motor turns the right way.
8. Centre the servos, then link one to the horn on the fin and the other to the horn on Elevator 4.

Don't glue the holders yet. You may need to move them to balance the plane.

## Step 10: Covering

![Photo of the covered fin](images/photo-fin.webp)

Normal thin cling film works well, and so do other thin, flexible plastic films. A spray glue such as 3M Super 77 is perfect for sticking it on.

1. Cut the film slightly larger than each frame.
2. Cover the electronics and the hinges, so no glue gets on them. Spray a thin coat of glue on the side of the frame that gets the film, and lay the film on without pulling it tight. Too much tension twists the frame.
3. Cover both wing halves, the fin and, if you haven't done it yet, the elevator. The wing film lies on top of the ribs.
4. Let the glue dry, then trim the film a few millimetres outside the rod.

> **Safety:** spray glue is very flammable. Use it in a well-ventilated place, away from flames and sparks.

## Before the first flight

- [ ] Both wing halves have the same shape and height
- [ ] The elevator is level with the wing, and the fin stands upright
- [ ] Fin and elevator move freely and return to centre
- [ ] The controls move the right way
- [ ] The prop is now fitted, the right way round, and spins freely
- [ ] The plane balances with the battery fitted

## Not documented yet

- The exact balance point
- The control links from the servos to the fin and elevator
- The glue for the frame and the exact screws
