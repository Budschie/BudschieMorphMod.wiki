The goal of this page is to show how to interact with the code of this mod via Java. If you want to instead write a datapack, you should take a look at [File Layouts](https://github.com/Budschie/BudschieMorphMod/wiki/File-Layouts) and [Datapack Overview](https://github.com/Budschie/BudschieMorphMod/wiki/Datapack-Overview

---

# The API
There are currently a bunch of ways to interact with this mod. 

For example, there is the class `MorphUtil`: It contains a bunch of useful utils related to this mod. If you want to automatically morph the player to an entity, calling `MorphUtil.morphToServer` is your best bet, just make sure to insert a `if(!level.isClientSide())` check to make sure that this method is indeed only being called on the logical server side.

There are also a bunch of events dedicated to handle morphing. For a full list of them, just look into the class `PlayerMorphEvent`. If you want to prevent a player from morphing, this is probably the best event for this kind of thing.

If your goal is to modify the creation of morphs which is **not covered by data transformers and morph_nbt files**, use the `MorphCreatedFromEntityEvent`.

