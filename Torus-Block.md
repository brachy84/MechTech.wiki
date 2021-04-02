Torus Blocks are blocks that can be used in the torus of the Tesla Tower.\
You can add and remove Torus Blocks via crafttweaker.\
Torus blocks have different effects on range, energy loss and max voltage.\

```zenscript
import mods.mechtech.TorusBlock;

TorusBlock.addTorusBlock(@NotNull Material material, int meta, float rangeMod, float conductivity, int maxVoltage)
```
`material` is the block material to use f.e. `<material:aluminium>`\
`meta` is the meta of the material block\
`rangeMod` is the additional rangeModifier when the whole torus is made out of this block. `1.0f` would have no effect and `0.5f` would be half range\
`conductivity` is the additional energy loss modifier when the whole torus is made out of this block. 0.5f would mean half energy is lost 1.0f would mean no energy lost