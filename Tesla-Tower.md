# DEPRECATED

The Tesla Tower is multiblock available at EV for Wireless power transmission. (There should be enough configs to gate it to any voltage)
It is highly configurable with config and crafttweaker

## How it works
1. Build the multiblock (I highly recommend MultiblockTweaker)
     - The middle coils height is variable
     - The torus blocks are variable
     - Torus blocks have different effects on range, energy loss and maximum voltage
     - The coil tier determines the amps
2. Place any Gregtech block that can receive energy
3. Put a wireless receiver cover on any side
4. you should now see in the controller `Receivers: 1` which means it found one block with a receiver cover in range
5. Provide power to a Energy input hatch
6. Voila... wireless energy

## Crafttweaker
To import the Tesla Tower class use:
`import mods.mechtech.TeslaTower;`

The ct getters start [here](https://github.com/brachy84/MechTech/blob/88ff343de90eebad55e601c8b1d95a7cabcd32aa/src/main/java/com/brachy84/mechtech/machines/multis/MetaTileEntityTeslaTower.java#L706)
There is also a setter for `lossFunction`;

An example would be:
```zenscript
TeslaTower.lossFunction = function(tower as TeslaTower, distance as double) {
        val a = 0.62; 
        val b = 0.067;
        val distanceDeci = distance / tower.range;
        return 1 - (1 / (1 + Math.exp((distanceDeci - a) / b)));
} as IEnergyLossFunction;
```
This is the default function btw.
To properly calculate the energy loss I also included a ct Math class in this mod.
The method gets called each time the tower trys to emitt energy.\
`tower` is the tower that emitts the energy and 
`distance` is the distance from the center of the multiblock to the receiver.\
The function should return how much energy is lost as a decimal. F.e. `0.2` would mean `20%` energy lost.\
Don't forget to import `mods.mechtech.IEnergyLossFunction`.  

