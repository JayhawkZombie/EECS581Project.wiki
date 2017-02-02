##Abstract

##Tiers

I personally hate tiering systems because it drains the creativity out of the process of level creation, but a tier-based implementation is becoming necessary

###Tier Names

|Level| Metal | Wood | Leather | Cloth |
|-----|-------|------|---------|-------|
|n<5|Rusted/training|ScrapWood/Training|fur|dirty|
|5<=n<10|Bronze|Pine|Rawhide|flax|
|10<=n<20|Iron| Oak|BuckSkin|wool|
|20<=n<30|Steel| elm | tanned |Cotton|
|30<=n<40|Mithril| yew| DrakeSkin| silk|
|n>=40|DragonBone| DragonHorn| DragonScale| DragonWebbing| 

##Weapons

###GuideLines
| Weapon Type| Physical Damage Multiplier | Magic Damage Multiplier | How Many Hands |Minimum Level Offset|BaseValueMultiplier|
|------------|----------------------------|-------------------------|----------------|--------------------|--------|
|Dagger|.7|0|1|0|.8|
|ShortSword|.85|0|1|3|.9|
|Hatchet|1|0|1|5|1|
|LongSword|1.05|0|1|7|1.2|
|Maul|1.1|0|2|2|1|
|BattleAxe|1.15|0|2|4|1.15|
|Claymore|1.2|0|2|6|1.25|
|Halberd|1.25|0|2|6|1.4|
|Tomes|0|1|1|0|.95|
|Wands|.1|.95|1|3|1.07|
|Orbs|.1|1.05|1|6|1.27|
|Staves|.25|1.2|2|8|1.34|
|LongBow|1|.1|2|2|1.13|
|CrossBow|1.2|.05|2|5|1.23|

###Base Damages By Tier

|Tier|BaseDamage|BaseValue|
|----|----------|---------|
|1|5|30|
|2|10|80|
|3|20|200|
|4|35|500|
|5|45|5000|

##Armor


|AreaProtected|DefenseContributed|
|-------------|------------------|
|Chest|40%|
|Legs/Feet|25%|
|Head|20%|
|Arms/Hands|15%|

###GuideLines
|ArmorType|AreaProtected|%defContributed|PhysicalDefenseMultiplier|MagicalDefenseMultiplier|BaseLevelOffset|BaseValueMultiplier|
|---------|-------------|---------------|-------------------------|------------------------|---------------|-------------------|
|Plate    |Chest|40|1.2|   0|6|1.5|
|ChainMail|Chest|40| .6|  .6|4|1.2|
|Robes    |Chest|40| .3| 1.2|4|1.15|
|Greaves  |Legs |25|.95|.15 |3|.98|
|Boots    |Legs |25|.55| .55|2|.95|
|Shoes    |Legs |25|.2 | 1  |1|.88| 
|Helmet   |Head |20|1  |0   |3|1.17|
|Hood     |Head |20|.5 | .5 |3|1.07|
|Hat      |Head |20|.1 |  .9|3|1.05|
|Gauntlets|Hands|15|1  |0   |4|.6  |
|Bracers  |Hands|15|.5 |.5  |3|.55|
|Gloves   |Hands|15|0  | 1  |2|.52|