This page contains information of the format of the different JSON files of this mod.

---

## How to read file layouts:
* \<text in angle brackets\> is required.
* \[text in square brackets\] is optional.
* \(text in round brackets\) should be replaced according to the format inside these brackets.

Three dots after an element indicate a list.

In the format descriptions, quotes are omitted for simplicity.

### `morph_nbt`:
Format:
```
{
    <entity_type>: (id of entity type, e.g. "minecraft:pig"),
    [tracked_nbt_keys]: [ (NBT path to preserve, e.g. "VillagerData;profession", use an ";" as a path separation character)... ],
    [data_transformers]: [ (data transformer id, e.g. "bmorph:age_cutter")... ],
    [default_nbt]: (default NBT data this morph should posses, e.g. "{OwnerUUID:\"\"}")
}
```

Examples:
* Wolf:
```json
{
    "entity_type": "minecraft:wolf",
    "tracked_nbt_keys": [ "CollarColor" ],
    "data_transformers": [ "bmorph:clear_owner" ]
}
```

### `configured_abilities`:
Test

### `morph_abilities`:
Test