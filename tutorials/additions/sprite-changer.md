---
id: sprite-changer
title: 'Sprite Changer'
sidebar_label: 'Sprite Changer'
---

![SpriteChanger](/img/vault/SpriteChanger.png)
**Sprite Changer** swaps the **Base Map** of the object's material for one of the **Sprites**. Each entry is a localised sprite, picked by its key from the Sprite List, so the image follows the language as well - it needs the [Localization](/tutorials/modules/localization) module. Give the object a material of its own, because the change is written into the material it has. You can cycle through them with **NextSprite()** and **PreviousSprite()** or you can set one directly with an index through the method **SetSpriteIndex(index)**. **Set Emission Map**, if true, sets the **Emission Map** of the material as well in addition to the **Base Map**.
