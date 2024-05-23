# Index  

* [`Champion`](#champion)
* [`CharClass`](#defineCharClass-desc)
* [`Conditions`](#conditions)
* [`Skill`](#skill)
* [`Spells`](#spells)
* [`Weapon`](#weapon)
* [`Equipment`](#equipment)


# Champion
* `Champion:setData(str name, int value)`   
* `Champion:addData(str name, int value)`  
* `Champion:getData(str name)`  
Stores/gets values in a table  
* `Champion:setCooldown(index, value)`  
* `Champion:getCooldown(index)`  
Directly change a champion's current cooldown  
* `getConditionStacks(name)`  
Returns the stack count of a condition  

* `New stats usable with addStatModifier()`  
`critical_multiplier`: Default 25  
`critical_chance`: Default 5  
`dual_wielding`: Default 60  
`resist_fire_max`: Default 100  
`resist_cold_max`: Default 100  
`resist_shock_max`: Default 100  
`resist_poison_max`: Default 100  
`threat_rate`: Default 0. Max 1, min -1
`pierce`: Default 0


# CharClass
New defineCharClass properties:  
* `order`: Number to define the order the classes appear in the chass selection menu  
* `skillPointsPerLevel`: Number of skill points gained per level (Default 1)  
* `availableSkills`: Table of skill names this class can learn  


# Conditions
New defineCondition properties:  
* `maxStacks`: maximum number of stacks  
* `stackTimer`: timer it takes for each stack to count down after the initial timer has run  
* `healthBarColor`: {r,g,b,a} - colors the health bar  
* `energyBarColor`: {r,g,b,a} - colors the energy bar  
* `frameColor`: {r,g,b,a} - creates a frame around the champion, like with shields  
* `tickMode`: "deltaTime", "energy", "health". For energy and health, the tickInterval dictates amount per deltaTime  
* `leftHandTexture`, `rightHandTexture`: replaces hand graphic. Can use a GuiItem object or a * texture  
* `bool` `noAttackPanelIcon`: makes items unusable in hand (eg: bear form)  
* `bool` `transformation`:    
Hooks:  
* `Condition.onRecomputeFinalStats(self)`  
Updated hooks:  
`onStart(self, champion, new, power, stacks)`  
`onStop(self, champion, power, stacks)`  
`onRecomputeStats(self, champion, power, stacks)`  
`onTick(self, champion, power, stacks)`  
Now take the power and stacks parameters  
onStart also has the "new" boolean, to indicate that the condition is new and not a refresh of duration  
Methods:  
* `Condition:getName()`  
* `Condition:getStacks()`  
* `Condition:setStacks(number)`  
* `Condition:setDescription(string)`  


# Skill  
New defineSkill properties:  
* `skillTraits`: used by this mod to display traits in a more organized way  
* `maxLevel`: Default 5  
* `pointsCost`: Default 1  
* `requirements`:  
A table of levels and strings; Ex: {[5] = "Requires Fire Magic level 1"}, which means this skill's description will display that level 5 has a requirement.  
* `onCheckRestrictions(champion, skill, traitLevel)`:  
Adds restrictions to leveling a skill. Returning false prevents skill from being learnable  
`table` `skill`: Skill table  
`int` `traitLevel`: Current skill level being checked  
`return bool`  


# Spells
New defineSpell properties:
* `duration`  
Default duration  
For Ice Shards, this dictates the range  
For Fireburst, this dictates the burn chance  
* `durationScaling`  
Duration per skill point  
* `power`  
Default power  
For shield spells, this dictates the resistance gained  
* `powerScaling`  
Power added per skill point  


# Weapon
New weapon properties that work on all weapon types  
* `pierce`: base pierce amount
* `minDamageMod`: adds to the minimum damage of the weapon. The min damage doesn't go over the max damage -1  
* `maxDamageMod`: adds to the maximum damage of the weapon. The max damage doesn't go under the min damage +1  
* `attackPowerVariation`: changes damage variation of the weapon (default 0.5)  
* `critMultiplier`: adds to your current critical multiplier, which is 25 (2.5x) 
* `jamChance`: any weapon can jam if they contain this value  
* `jamText`: used to replace the "Jammed!" text  
* `velocity`: mutliplies the base velocity for projectiles. Works with missile weapons and throw weapons  
* `attackFire`, `attackCold`, `attackShock`, `attackPoison`: adds elemental damage to the attack


# Equipment
* `critMultiplier`: adds to your current critical multiplier, which is 25 (2.5x). Affects spells
* `criticalChance`: adds to your current critical chance. Affects spells
* `dualWielding`: adds to your current dual wielding damage, which is 60 (60%)
* `minDamageMod`: adds to the minimum damage of the weapon. The min damage doesn't go over the max damage -1  
* `maxDamageMod`: adds to the maximum damage of the weapon. The max damage doesn't go under the min damage +1  
* `threat`: affects the likelihood that an enemy targets you. Has a minimum  and maximum value of -1 and +1
* `requirements`: If the requirements aren't met, the stats aren't counted (but the item can still be equipped)
