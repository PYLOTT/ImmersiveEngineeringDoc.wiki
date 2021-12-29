# Thermoelectric Generator

The Thermoelectric Generator is a power generation block that generates electricity by using the difference in temperature between two blocks. The maximum power it is capable of providing is limited to 250 F/t. The greater the difference in temperature between the two block in pairs of temperature source, the more it produces.

The power Output is calculated as such

![Power Output of a Thermoelectric Generator](https://raw.githubusercontent.com/PYLOTT/ImmersiveEngineeringDoc/main/src/images/ThermoGenPowerOutput.gif)

    n is either 1 or 2 depending on how the block is surounded (see below)
    i is a coefficient multiplier value defined in configuration
    Δθ is the absolute diference in temperature between the two blocks

as the square root of the absolute difference in temperature between the two blocks divided times 2 then multiplied by the config coefficient and the number of pair surrounding the block.

You can either make a single pair generator or a dual pair generator:

![The two patterns possible](https://github.com/PYLOTT/ImmersiveEngineeringDoc/blob/main/src/images/ThermoGenSinglevCrossPattern.png?raw=true)

the X pattern is two times more productive than the simpler I Pattern.

## Blocks & Fluids Temperatures

Here is the list of every Block & Fluid that can be used with the device as well as their temperature in Kelvin:
Blocks & Fluids|Temperature in °K
-|-
\*Gelid Cyrotheum (fluid from Thermal Foundation mod)|50K
\*Tinkers' Construct Glue|200k
\*\*Blue Ice (block)|200K
\*\*Packed Ice (block)|240K
\*\*Ice (block)|273K
\*Water (fluid)|300K
\*Lava (fluid)|1300K
\*\*Magma Block|1300K
\*\*Uranium Block|2000K
\*\*\*Fiery Metal Block (from The Twilight Forest Mod)|2000K
\*Yellorium Block (from Big Reactors mod)|2000k
\*Blutonium Block|4000k

(\*: external modes temp values from ftb wiki: [ftb](https://ftbwiki.org/Thermoelectric_Generator) (last updated since 2017))

(\*\*: Value ripped in source code & in-game Guide: [source code](https://github.com/BluSunrize/ImmersiveEngineering/blob/0f328bd3da179f9da730dcec9587564456cdefaa/src/main/java/blusunrize/immersiveengineering/common/IEContent.java#L840))

(\*\*\*: Value from the in-game Guide Only)