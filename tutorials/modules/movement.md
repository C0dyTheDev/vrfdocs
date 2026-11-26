---
id: movement
title: 'Movement'
sidebar_label: 'Movement'
---

| Dependencies: | [Interaction](/tutorials/modules/interaction) |
| ------------- | --------------------------------------------- |

The Movement module lets the trainee move themselves around the scene, between places you have marked as
somewhere they are allowed to stand.

Add it from the **[Scene Builder](/tutorials/getting-started/scene-builder)** → **Modules** →
**Movement Module**. It adds the module, the aiming arc and a first **Teleport Point** on the floor
under the rig.

## How the trainee teleports

There is no controller and no button. With hand tracking:

1. **Hold a palm up** - the arc appears and starts aiming. The Teleport Points come up, all but the one
   the trainee is standing on.
2. **Point** the arc at a Teleport Point. It highlights when the arc is on it.
3. **Close the hand into a fist** - the view blinks out, the rig moves, the view comes back. The trainee
   arrives facing the way the point faces.

A fist only counts after the hand has been open, so a hand that comes up already clenched does not
teleport, and holding the fist closed does not teleport twice. To go again, open the hand and close it
again.

Aiming stops the moment the palm is turned away, so a hand doing something else never teleports by
accident.

## Teleport Points

A **Teleport Point** is one place the trainee may stand. Put one wherever standing makes sense; they are
placed under the **TELEPORTS** marker.

![A Teleport Point in the inspector](/img/vault/TeleportPointExample.png)

A Teleport Point *is* a [Player Recenter](/tutorials/additions/player-recenter): it carries the same
settings for where the head ends up and whether the player's height is set. Teleporting to a point and
recentering the player onto it are the same operation.

The trainee arrives facing the point's forward - the arrow drawn on the point in the Scene view - so turn
each point the way the trainee should be looking when they get there.

Each point can also:

- draw a **pedestal** model that fades in while the trainee is aiming, and
- **shrink** as the trainee gets near it, so the marker for where you are standing does not sit in your
  face. The near and far distances, the smallest size and how quickly it follows are all on the point.

**Events**: **On Select** and **On Deselect** fire as the arc lands on the point and leaves it - the
place to light something up or play a small sound.

## Locking a point

Sometimes a place should be visible but not reachable yet - the machine room before the safety briefing
is done. Add **Teleport Lock** to the Teleport Point.

- While **Locked** is ticked, the trainee still sees the point and can aim at it, but closing the fist on
  it does not move them. The arc and the highlight stay on the point, so they can see they aimed at the
  right place.
- **On Refused** fires when they try - once per fist, not every frame. It is the place for a buzz, a hint
  or a line of voice-over saying why not. Each point has its own lock and its own On Refused, so every
  point can answer differently.
- To open the point, call **Unlock()** from an event - typically from the step that finishes the
  briefing. **Lock()** closes it again.

The lock only stops the trainee *choosing* the point. A scripted move still goes there - a Player
Recenter called from an event, or a script moving the trainee through the movement service.

> **For programmers:** Teleport Lock is the framework's own `ITeleportGate`. Any script on the point that
> implements it can refuse the trainee by its own rule: `Allows` answers whether they may come, and
> `Refused` is called when it said no. Several gates can sit on one point; the first that refuses is the
> one that answers. A gate that is switched off is skipped.

## Switching movement off

A step often needs the trainee to stay where they are. The module can be switched off and on again from
any event, and while it is off the arc does not appear at all.

The module also knows **where the trainee is standing** - the point they teleported to, or the one they
are near - which is what a step means when it asks "is the trainee at the machine?".

> Placing the player somewhere *unmarked* is not this module's job. That is a scripted move, done with a
> [Player Recenter](/tutorials/additions/player-recenter) or through the interaction service.
