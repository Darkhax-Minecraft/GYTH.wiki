Gyth provides an API which allows other mods to add/remove tank tiers. This API uses Forge's IMC system, allowing other mods to add support without any sort of dependency on Gyth. There are several mods which allow configs and scripts to interact with the IMC API as well. (Those will be listed here later?) If you plan to interact with the Gyth API, I would highly recommend using the `GythWrapper` which can be found in `src/main/java/net/darkhax/gyth/api/`. Feel free to copy, modify and distribute that class as needed. 

**NOTICE: All API calls must be made before Gyth enters the init phase!**

**How to remove a tier?**
This can be done by sending a `removeTier` message to `gyth`. The message must be a `ResourceLocation` message, where the location matches a tier identifier. The list of all identifiers for default tiers can be found above. 

**How to add a tier?**
This can be done by sending an `addTier` message to `gyth`. The message must be a `NBTTagCompound` message. There are several properties which must be set to the attached tag.
- `tierName` - The name of the tier as a string. This must be an all lower case string with no spaces. This is used to create the identifier. Note that the modID is added automatically, similarly to the way forge adds it. 
- `blockId` - The identifier for the block to use as the case material, as a string. This is used for pulling texture info for the case.
- `meta` - The meta value of the case block. This must be an integer from 0 to 15. 
- `tier` - The position of the tier on the tier hierarchy. Must be an integer greater than 0 but less than 11.
- `recipe` - The item/block to use for crafting the tier. This must be a string, however there are two ways this can be used. The first is to use any ore dictionary name, the second is to use a generic itemstack format which follows a identifier#meta pattern. The identifier is a string based item/block id which follows mc's format, and the meta is any integer. Blocks require a meta of 0-15. 