# DEPRECATED

Torus Blocks are blocks that can be used in the torus of the Tesla Tower.\
You can add and remove Torus Blocks via crafttweaker.\
Torus blocks have different effects on range, energy loss and max voltage.

[Here](https://github.com/brachy84/MechTech/blob/master/src/main/java/com/brachy84/mechtech/utils/TorusBlock.java) is the java class. 

```zenscript
import mods.mechtech.TorusBlock;

TorusBlock.addTorusBlock(@NotNull Material material, int meta, float rangeMod, float conductivity, int maxVoltage)
```
`material` is the block material to use f.e. `<material:aluminium>`\
`meta` is the meta of the material block\
`rangeMod` is the additional rangeModifier when the whole torus is made out of this block. `1.0f` would have no effect and `0.5f` would be half range\
`conductivity` is the additional energy loss modifier when the whole torus is made out of this block. 0.5f would mean half energy is lost 1.0f would mean no energy lost
**!Note!** the conductivity will be multippied with the result of the `IEnergyLossFunction`
`maxVoltage` (a value between 0 (ULV) and 14 (MAX)) is the maximum voltage the tower can emitt when all blocks have at least this maxVoltage. f.e. if all blocks have maxVoltage 3 (HV), but one has 2 (MV) then the tower can only emitt MV power

```zenscript
 addTorusBlock(IBlockState blockState, float rangeMod, float conductivity, int maxVoltage)
```
this is the same as above exept of material and meta you specify a blockstate

to remove blocks use
```zenscript
removeTorusBlock(Material material, int meta)
removeTorusBlock(IBlockState blockState)
```
 