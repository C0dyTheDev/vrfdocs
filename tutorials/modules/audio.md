---
id: audio
title: 'Audio'
sidebar_label: 'Audio'
---

| Dependencies: | none |
| ------------- | ---- |

The Audio module makes sure two things never talk over each other. Clips played on the same AudioSource
are **queued**: each waits for the one before it to finish, instead of cutting it off.

Add it from the **[Scene Builder](/tutorials/getting-started/scene-builder)** → **Modules** → **Audio
Manager**. It comes with a default AudioSource under the **SOUNDS** marker, which is what plays anything
that does not name a source of its own.

![AudioManagerExample](/img/vault/AudioManagerExample.png)

- **Default Source** - the AudioSource that plays anything that does not name one of its own.
- **Success Sound** - what a [Progress](/tutorials/modules/progress) step plays when it is completed.
- **Set System Volume On Start** and **Start Volume** - set the headset's media volume when the app
  starts, from 0 to 1. Not applied in the editor.

## Playing something

Add the **Play Audio** component to an object.

![PlayAudioScript](/img/vault/PlayAudioScript.png)

- **Audio** - which sound. With the [Localization](/tutorials/modules/localization) module in the scene
  it is a **localisation key**: press the big button to pick one from the audio list, filter it, and see
  which file belongs to which key. Without that module it is a plain audio clip.
- **Use Custom Audio Source** - play through the AudioSource in **Custom Audio Source** rather than the
  module's default one. Use it for anything that should come from a place in the room: a machine, a
  radio, a door.
- **After Audio** - fires when the clip has finished.

Call **Play()** from any event.

> With the Localization module, sounds are addressed by **key**, not by clip, so the same step plays
> Czech or English audio without the scene knowing which. The keys live in the audio list of the
> [Localization](/tutorials/modules/localization) module. A sound that never needs translating goes in
> the same list as an untranslated entry.

## Who else uses it

- The [Progress](/tutorials/modules/progress) module plays each step's instruction through this module,
  and its success sound.
- Anything of your own that wants to say something to the trainee should too. Playing a clip directly on
  an AudioSource works, but it will happily interrupt an instruction the trainee is still listening to.
