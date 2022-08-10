This page contains information of the format of the different JSON files of this mod.

---

# How to read file layouts:
* \<text in angle brackets\> is required.
* \[text in square brackets\] is optional.
* \(text in round brackets\) should be replaced according to the format inside these brackets.

Three dots after an element indicate a list.

In the format descriptions, quotes are omitted for simplicity.

# `morph_nbt`
## Format:
```
{
    <entity_type>: (id of entity type, e.g. "minecraft:pig"),
    [tracked_nbt_keys]: [ (NBT path to preserve, e.g. "VillagerData;profession", use an ";" as a path separation character)... ],
    [data_transformers]: [ (data transformer id, e.g. "bmorph:age_cutter")... ],
    [default_nbt]: (default NBT data this morph should posses, e.g. "{OwnerUUID:\"\"}")
}
```

## Examples:
### Wolf
```json
{
    "entity_type": "minecraft:wolf",
    "tracked_nbt_keys": [ "CollarColor" ],
    "data_transformers": [ "bmorph:clear_owner" ]
}
```
[Source](https://github.com/Budschie/BudschieMorphMod/blob/1.18.x/src/main/resources/data/bmorph/morph_nbt/wolf.json)

Here you can see that we try to preserve the collar color of the killed dog. 

A rather interesting thing is the used data transformer named `bmorph:clear_owner`. This data transformer checks whether the NBT data of the wolf contains a tag named `Owner`, and replaces its content with an "empty" UUID if that very tag was found. The reason that this is being done is that only wolfs which have been tamed display their collar. The presence of the `Owner` tag in the NBT data of the wolf effectively means that the dog has been tamed. We cannot just copy the `Owner` tag over to the morph data though because that would mean that you could have two dogs with the same collar color in your morph inventory. This is because the mod views those two dogs as two distinct morphs because of their different `Owner` tag. To avoid this problem, we simply replace the `Owner` tag with a zeroed UUID before copying it over. 

This solves the problem described above, we effectively told the game that it does not matter who the owner is but simply that an owner exists.

---

# `configured_abilities`
## Format:
```
{
    <ability>: (ability blueprint ID, e.g. "bmorph:shoot_projectile"),
    [config]:
    {
        (further config data, contents depend on the ability blueprint ID)
    }
}
```

## Examples:
### `bmorph:attack_range`
```json
{
    "ability": "bmorph:attribute_modifier",
    "config":
    {
        "attribute": "forge:attack_range",
        "operation": "multiply_base",
        "name": "Increased Reach",
        "amount": 1.5
    }
}
```
[Source](https://github.com/Budschie/BudschieMorphMod/blob/1.18.x/src/main/resources/data/bmorph/configured_abilities/attack_range.json)

This particular configured ability multiplies the base value of the `forge:attack_range` attribute by 1.5. Its blueprint ability is `bmorph:attribute_modifier`.

### `bmorph:flying`
```json
{
    "ability": "bmorph:flying",
    "config":
    {
        "flying_speed": 0.0225
    }
}
```
[Source](https://github.com/Budschie/BudschieMorphMod/blob/1.18.x/src/main/resources/data/bmorph/configured_abilities/flying.json)

This configured ability allows one to fly as if they were in creative mode, with the exception being that the flight speed is at a much slower 0.0225.

---

### `morph_abilities`:
Test