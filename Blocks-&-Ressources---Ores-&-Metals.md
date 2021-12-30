# Ores & Metals

The game adds several ores. Each Ore Block can be crushed in the crusher to gain 2 powder of this ressource.

Here are all ores added by the mod:
name|icon|ingot|powder
-|-|-|-
copper|![Copper Ore](https://github.com/BluSunrize/ImmersiveEngineering/blob/6a2d1b14fd67bfdcb5810dfbd82875868e19916d/src/main/resources/assets/immersiveengineering/textures/block/metal/ore_copper.png?raw=true)|![Copper Ingot](https://github.com/BluSunrize/ImmersiveEngineering/blob/6a2d1b14fd67bfdcb5810dfbd82875868e19916d/src/main/resources/assets/immersiveengineering/textures/item/metal_ingot_copper.png?raw=true)|![Copper Powder](https://github.com/BluSunrize/ImmersiveEngineering/blob/6a2d1b14fd67bfdcb5810dfbd82875868e19916d/src/main/resources/assets/immersiveengineering/textures/item/metal_dust_copper.png?raw=true)
bauxite/aluminum|![aluminium Ore](https://github.com/BluSunrize/ImmersiveEngineering/blob/6a2d1b14fd67bfdcb5810dfbd82875868e19916d/src/main/resources/assets/immersiveengineering/textures/block/metal/ore_aluminum.png?raw=true)|![Aluinum Ingot](https://github.com/BluSunrize/ImmersiveEngineering/blob/6a2d1b14fd67bfdcb5810dfbd82875868e19916d/src/main/resources/assets/immersiveengineering/textures/item/metal_ingot_aluminum.png?raw=true)|![aluminum Powder](https://github.com/BluSunrize/ImmersiveEngineering/blob/6a2d1b14fd67bfdcb5810dfbd82875868e19916d/src/main/resources/assets/immersiveengineering/textures/item/metal_dust_aluminum.png?raw=true)
lead|![leadOre](https://github.com/BluSunrize/ImmersiveEngineering/blob/6a2d1b14fd67bfdcb5810dfbd82875868e19916d/src/main/resources/assets/immersiveengineering/textures/block/metal/ore_lead.png?raw=true)|![lead Ingot](https://github.com/BluSunrize/ImmersiveEngineering/blob/6a2d1b14fd67bfdcb5810dfbd82875868e19916d/src/main/resources/assets/immersiveengineering/textures/item/metal_ingot_lead.png?raw=true)|![lead Powder](https://github.com/BluSunrize/ImmersiveEngineering/blob/6a2d1b14fd67bfdcb5810dfbd82875868e19916d/src/main/resources/assets/immersiveengineering/textures/item/metal_dust_lead.png?raw=true)
silver|![silver Ore](https://github.com/BluSunrize/ImmersiveEngineering/blob/6a2d1b14fd67bfdcb5810dfbd82875868e19916d/src/main/resources/assets/immersiveengineering/textures/block/metal/ore_silver.png?raw=true)|![silver Ingot](https://github.com/BluSunrize/ImmersiveEngineering/blob/6a2d1b14fd67bfdcb5810dfbd82875868e19916d/src/main/resources/assets/immersiveengineering/textures/item/metal_ingot_silver.png?raw=true)|![silver Powder](https://github.com/BluSunrize/ImmersiveEngineering/blob/6a2d1b14fd67bfdcb5810dfbd82875868e19916d/src/main/resources/assets/immersiveengineering/textures/item/metal_dust_silver.png?raw=true)
nickel|![nickel Ore](https://github.com/BluSunrize/ImmersiveEngineering/blob/6a2d1b14fd67bfdcb5810dfbd82875868e19916d/src/main/resources/assets/immersiveengineering/textures/block/metal/ore_nickel.png?raw=true)|![nickel Ingot](https://github.com/BluSunrize/ImmersiveEngineering/blob/6a2d1b14fd67bfdcb5810dfbd82875868e19916d/src/main/resources/assets/immersiveengineering/textures/item/metal_ingot_nickel.png?raw=true)|![nickel Powder](https://github.com/BluSunrize/ImmersiveEngineering/blob/6a2d1b14fd67bfdcb5810dfbd82875868e19916d/src/main/resources/assets/immersiveengineering/textures/item/metal_dust_nickel.png?raw=true)
uranium|![uranium Ore](https://github.com/BluSunrize/ImmersiveEngineering/blob/6a2d1b14fd67bfdcb5810dfbd82875868e19916d/src/main/resources/assets/immersiveengineering/textures/block/metal/ore_uranium.png?raw=true)|![uranium Ingot](https://github.com/BluSunrize/ImmersiveEngineering/blob/6a2d1b14fd67bfdcb5810dfbd82875868e19916d/src/main/resources/assets/immersiveengineering/textures/item/metal_ingot_uranium.png?raw=true)|![uranium Powder](https://github.com/BluSunrize/ImmersiveEngineering/blob/6a2d1b14fd67bfdcb5810dfbd82875868e19916d/src/main/resources/assets/immersiveengineering/textures/item/metal_dust_uranium.png?raw=true)




## Generation

Each ore is naturally generated in the world. according to the source code (see below), here is a table with all the generation heights:

Ore Name|Min Height|Max Height|Number of ore per veins|Number of veins per Chunck
-|-|-|-|-
copper|40|72|8|8
bauxite|40|85|4|8
lead|8|36|6|4
silver|8|40|8|4
nickel|8|24|6|2
uranium|8|24|4|2

Code corresponding to the Ore Registration:

```java
// OreConfig(builder, name, maxBlocksPerVeins, MinHeight, MaxHeight, MaxVeinsPerChunck)
ore_copper = new OreConfig(builder, "copper", 8, 40, 72, 8);
ore_bauxite = new OreConfig(builder, "bauxite", 4, 40, 85, 8);
ore_lead = new OreConfig(builder, "lead", 6, 8, 36, 4);
ore_silver = new OreConfig(builder, "silver", 8, 8, 40, 4);
ore_nickel = new OreConfig(builder, "nickel", 6, 8, 24, 2);
ore_uranium = new OreConfig(builder, "uranium", 4, 8, 24, 2);
```


(source: [link](https://github.com/BluSunrize/ImmersiveEngineering/blob/05fec13c1c5a4e7a3f37043877339e1499df4aa3/src/main/java/blusunrize/immersiveengineering/common/config/IEServerConfig.java#L461))