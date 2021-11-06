## What are Micro materials?
A micro material defines the look/properties of a given Micro block (Cover, Panel, Nook, etc.)

Several built-in micro materials exist, such as all Vanilla blocks which make sense.

## Adding micro materials

### Via config file
Micro materials can be added via the `custom-micromaterials.cfg` config file.

This file is intended for users/Modpack authors. This file must be synced between client and server.

### Via InterMods Messages
Mods can use InterMods Messages to register micro materials during startup.

```java
IterModsComms.sendTo("cb_microblock", "micro_material", () -> MyMod.someBlock);
// Or a specific BlockState
InterModsComs.sendTo("cb_microblock", "micro_material", () -> MyMod.someBlock.defaultState().setValue(PROPERTY, VALUE));
```
If mods wish to do anything else custom. Please see the scaladoc of [MicroMaterial](https://github.com/TheCBProject/CBMultipart/blob/master/src/main/scala/codechicken/microblock/api/MicroMaterial.scala).