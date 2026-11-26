---
id: player-recenter
title: 'Player Recenter'
sidebar_label: 'Player Recenter'
---

![CameraRecenterExample](/img/vault/CameraRecenterExample.png)

**Player Recenter** puts the trainee somewhere: it moves the XR rig so the headset ends up at this
object's position, and can turn the trainee to face the way this object faces - the arrow drawn on it in
the Scene view. The view fades out before the move and back in afterwards, so nobody is teleported with
their eyes open.

> This was called **Camera Recenter** in 3.0.

**Set Player Height**, when on, also matches the height of this object. Leave it off when you do not know
whether the trainee is standing or sitting - setting the height then shifts their whole world up or down.
With it off, only the X and Z are set.

**Play On Start** recenters as soon as the scene loads, which is the usual way to put the trainee in the
right place at the beginning. It always turns the trainee to face the arrow.

Calling **Recenter** from an event shows a tick box: ticked turns the trainee to face the arrow too,
unticked leaves them looking where they were.

**Events**:

- **Before Recenter** - just before the move, after the view has faded out.
- **After Recenter** - just after the move, before the view fades back in.
- **After Fade Out** - once the view is back.

## Teleport Points

A [Teleport Point](/tutorials/modules/movement) *is* a Player Recenter with a pedestal and an arc to aim
at it. If the trainee should be able to choose to go there, use a Teleport Point; if the app decides,
use a Player Recenter and call it from an event. A teleport always turns the trainee to face the point's
arrow.

## Recenter Watch

A trainee who has drifted or turned in their play space can put themselves back. Add **Recenter Watch**
from the **[Scene Builder](/tutorials/getting-started/scene-builder)** → **Modules** (it needs the
Interaction Module). It puts a watch on the left wrist; holding the right hand on its face for three
seconds plays its sound and recenters the trainee on the last recenter point used - wherever the scene
last put them, by Play On Start, a teleport or an event.

- **Worn On** - which wrist. The other hand presses it; this hand's own fingers never count.
- **Hold Seconds** - how long the hand has to stay on the face.
- **Turn Player** - whether the trainee is also turned to face the point's arrow. On by default, because
  someone reaching for the watch has usually turned somewhere the scene did not mean them to.
- **Sound** and **Progress Indicator** - what plays when the hold completes, and what shows while the
  count runs.
- **Events** - **On Begin**, **On Cancel** when the hand leaves too early, and **On Complete**.

## Safe Zone

**Player Safe Zone** shows the trainee where it is safe to stand. Add it next to a Player Recenter or a
Teleport Point. The boundary stays invisible until the head or a hand comes near it; then the part
nearest them lights up, the way a headset's own boundary comes up as you reach for it.

- **Zone** - the **Mesh** of the boundary (empty is a 2 x 2 m square of walls, 2.5 m high) and its
  **Position**, **Rotation** and **Scale** relative to the recenter. **Only While Current** draws it only
  while this is the recenter the trainee was last put at, so the walls of every other point stay out of
  the way.
- **Highlight** - whether the head and the hands light it up, its **Color**, how near they have to come
  (**Highlight Radius**), how the light fades (**Falloff**) and how visible it is with nobody near
  (**Base Opacity**).
- **Surface** - how solid it is, the grid on it, and whether it shows through scenery in front of it.
- **Outside the Zone** - with **Show the Room** on, a trainee whose head walks out through the walls sees
  the real room instead of the scene, with only their hands and the zone still drawn, so they can see
  what they are about to walk into and the way back. Walking back in brings the scene back, and the app
  keeps running meanwhile. Meta Quest only. **Player Left** and **Player Returned** fire as they go out
  and come back.

> Adding a zone sets up what the project needs to show the room. If that changes later, the
> [Validator](/tutorials/getting-started/validator) reports it and offers the same fix.

## VR point

The remaining settings are for the physical VR point some installations have - a marked spot on the real
floor. The **VR Point Parameter** names the platform parameter that says which spot the trainee is
standing on, and the offsets say where this recenter sits relative to it. Leave the parameter blank to
switch the whole thing off; the defaults are right when it is used.
