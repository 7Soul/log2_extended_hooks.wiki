# Index  

* [`Champion`](#champion)
* [`CharClass`](#charclass)
* [`Conditions`](#conditions)
* [`Skill`](#skill)
* [`Spells`](#spells)
* [`Traits`](#traits)
* [`Weapon`](#weapon)

* [`ContainerItemComponent`](#containeritemcomponent-component)
* [`EquipmentItemComponent`](#equipmentitemcomponent-component)
* [`MonsterComponent`](#monstercomponent-component)
* [`SlideComponent`](#slidecomponent-component)
* [`SocketComponent`](#socketcomponent-component)
* [`SurfaceComponent`](#surfacecomponent-component)
* [`UsableItemComponent`](#usableitemcomponent-component)
* [`WallObstacleComponent`](#wallobstacle-component)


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
`dual_wielding`: Default 0.6  
`resist_fire_max`: Default 100  
`resist_cold_max`: Default 100  
`resist_shock_max`: Default 100  
`resist_poison_max`: Default 100  


# Conditions
`maxStacks`: maximum number of stacks  
`stackTimer`: timer it takes for each stack to count down after the initial timer has run  
`healthBarColor`: {r,g,b,a} - colors the health bar  
`energyBarColor`: {r,g,b,a} - colors the energy bar  
`frameColor`: {r,g,b,a} - creates a frame around the champion, like with shields  
`tickMode`: "deltaTime", "energy", "health". For energy and health, the tickInterval dictates amount per deltaTime  
`leftHandTexture`, `rightHandTexture`: replaces hand graphic. Can use a GuiItem object or a texture  
`noAttackPanelIcon`: makes items unusable in hand (eg: bear form)  


# Weapon
New weapon properties that work on all weapon types  
`minDamageMod`: adds to the minimum damage of the weapon. The min damage doesn't go over the max damage -1  
`maxDamageMod`: adds to the maximum damage of the weapon. The max damage doesn't go under the min damage +1  
`attackPowerVariation`: changes damage variation of the weapon (default 0.5)  
`critMultiplier`: adds to your current critical multiplier, which is 25  
`jamChance`: any weapon can jam if they contain this value  
`jamText`: used to replace the "Jammed!" text  
`velocity`: mutliplies the base velocity for projectiles. Works with missile weapons and throw weapons  
`attackFire`, `attackCold`, `attackShock`, `attackPoison`: adds elemental damage to the attack

# Traits 

# ContainerItemComponent (Component)  
* `ContainerItemComponent.onAcceptItem(item, champion)`  
If return false causes container to not accept an item  
`return bool`
* `ContainerItemComponent.onOpen( champion)`  
If return false causes container to be unopenable  
`return bool`
* `ContainerItemComponent.onCalculateWeight(weight, item, champion)`  
Returns the new weight of the item while it exists inside the container  
`return weight`


# EquipmentItemComponent (Component)  
* `EquipmentItemComponent.onComputeAccuracy(self, champion, weapon, attack, attackType, monster)`  
Updated to include a reference to the monster being attacked  
`MonsterComponent` `monster`: monster being attacked   
* `EquipmentItemComponent.onComputeBackstabMultiplier(self, champion, weapon, attack)`  
Adds a value to the backstab multiplier. If the final multiplier is 0, it's not a backstab  
Melee/Firearm only  
`return number`  
* `EquipmentItemComponent.onCheckDualWielding(self, champion, weapon1, weapon2)`  
Returns true for when weapon1 + weapon2 is a valid dual wield option  
`ItemComponent` `weapon1`  
`ItemComponent` `weapon2`  
`return bool`  
* `EquipmentItemComponent.onCheckWound(self, champion, wound, action, actionName, actionType)`  
Overrides check that would cause a wound to prevent an action (eg a hand wound preventing an attack or head wound preventing casting)  
`str` `wound`: name of wound
`str` `action`: attack component. In the case of a spell, it's just the string "spell"  
`str` `actionName`: name of attack or name of spell  
`str` `actionType`: type of attack or skill of spell  
`return bool`  
* `EquipmentItemComponent.onComputeBombPower(self, bombitem, champion, power)`  
Modifies power of bomb being thrown  
`BombItemComponent` `bombitem`  
`int` `power`  
`return power` 
* `EquipmentItemComponent.onComputeBuildupTime(self, champion, weapon, attack, buildup, attackType)`  
Multiplies power attack buildup  
`int` `buildup`: reference to the attack's buildup time  
`str` `attackType`: "melee", "missile", "throw" or "firearm"  
`return number` 
* `EquipmentItemComponent.onComputeChampionAttackDamage(self, monster, champion, weapon, attack, dmg, damageType, crit, backstab)`  
Can modify attack retults  
Return false on the first value to cause damage number to not be displayed  
`bool` `crit`  
`bool` `backstab`  
`return dmg` or `return { true, dmg, heading, crit, backstab, damageType }` 
* `EquipmentItemComponent.onComputeConditionDuration(self, condition, champion, name, beneficial, harmful, transformation)`  
Multiplier to condition duration 
`table` `condition`  
`str` `name`: condition name  
`bool` `beneficial`  
`bool` `harmful`  
`bool` `transformation`  
`return number`  
* `EquipmentItemComponent.onComputeConditionPower(self, condition, champion, name, beneficial, harmful, transformation)`  
Multiplier to condition effect strength 
`table` `condition`  
`str` `name`: condition name  
`bool` `beneficial`  
`bool` `harmful`  
`bool` `transformation`  
`return number`  
* `EquipmentItemComponent.onComputeCritChance(self, champion, weapon, attack, attackType, monster)`  
Updated to include a reference to the monster being attacked   
`str` `attackType`: "melee", "missile", "throw" or "firearm"  
`MonsterComponent` `monster`: monster being attacked   
* `EquipmentItemComponent.onComputeCritMultiplier(self, champion, weapon, attack, attackType, monster)`  
Adds to the crit multiplier of the champion where 1 = 100% more crit damage  
`ItemComponent` `weapon`: weapon used, or `nil` for unarmed attacks  
`str` `attackType`: "melee", "missile", "throw" or "firearm"  
`MonsterComponent` `monster`: monster being attacked  
`return int`
* `EquipmentItemComponent.onComputeDamageModifier(self, champion, weapon, attack, attackType)`  
Adds attack damage (shows in stats window). Can add just the min or max damage  
`ItemComponent` `weapon`: weapon used, or `nil` for unarmed attacks  
`str` `attackType`: "melee", "missile", "throw" or "firearm"  
`return number` or `return { min, max }`
* `EquipmentItemComponent.onComputeDamageMultiplier(self, champion, weapon, attack, attackType)`  
Multiplies attack damage (shows in stats window)  
`ItemComponent` `weapon`: weapon used, or `nil` for unarmed attacks  
`str` `attackType`: "melee", "missile", "throw" or "firearm" 
`return number`  
* `EquipmentItemComponent.onComputeDamageTaken(self, champion, attack, attacker, attackerType, dmg, dmgType, isSpell)`  
Modifies damage taken by the champion  
`attack`: component causing the damage, if applyable. Ex: TileDamager or CloudSpell components  
`attacker`: if attacked my a monster, is the MonsterComponent doing the attack. Is nil if damaged by a trap or other environmental hazard  
`str` `attackerType`: either "monster" or "projectile"  
`int` `dmg`: damage post mitigation  
`str` `dmgType`: damage element  
`bool` `isSpell`: Is true when the damage is caused by TileDamager or CloudSpell  
`return dmg`  
* `EquipmentItemComponent.onComputeDualWieldingModifier(self, champion, weapon, attack, attackType)`  
Adds to dual wielding multiplier. By default it is 0.6, so returing 0.4 means dual wield damage is multiplied by 1 (shows in stats window)  
`return number`  
* `EquipmentItemComponent.onComputeItemWeight(self, champion, equipped)`  
Multiplies weight of item during champion:getLoad()  
`bool` `equipped`
`return number`
* `EquipmentItemComponent.onComputeItemStats(self, champion, slot, statName, statValue)`  
Runs during EquipmentItem stat calculation, before onRecomputeStats  
Can return a new value for the current statName being checked  
`return number`
* `EquipmentItemComponent.onComputeMalfunctionChance(self, champion, weapon, attack, attackType)`  
Multiplies weapon malfunction chance  
`ItemComponent` `weapon`: weapon used, or `nil` for unarmed attacks  
`return number`
* `EquipmentItemComponent.onComputePierce(self, monster, champion, weapon, attack, projectile, dmg, dmgType, attackType, crit, backstab)`   
Adds a value to your pierce amount. Works with all attack types   
`ItemComponent` `weapon`: weapon used, or `nil` for unarmed attacks  
`return number`  
* `EquipmentItemComponent.onComputePowerAttackCost(self, champion, weapon, attack, cost, attackType)`   
Multiplies power attack energy cost  
`ItemComponent` `weapon`: weapon used, or `nil` for unarmed attacks  
`return number`  
* `EquipmentItemComponent.onComputeRange(self, champion, weapon, attack, attackType)`   
Adds to firearms attack range  
`ItemComponent` `weapon`: weapon used  
`return number`  
* `EquipmentItemComponent.onComputeSpellCooldown(self, champion, name, cost, skill)` 
Returns a multiplier to the spell cooldown when casting  
`str` `name`: name of the spell  
`int` `cost`: energy cost for spell  
`str` `skill`: skill name that this spell scales of  
`return number`  
* `EquipmentItemComponent.onComputeSpellCost(self, champion, name, cost, skill)`   
Returns a multiplier to the cost of a spell when casting  
`str` `name`: name of the spell  
`int` `cost`: energy cost for spell  
`str` `skill`: skill name that this spell scales of  
`return number`  
* `EquipmentItemComponent.onComputeSpellDamage(self, champion, spell, name, cost, skill)`   
`spell`: is the damage component of the spell (tiledamager, projectile or cloudspell)
`str` `name`: name of the spell  
`int` `cost`: energy cost for spell  
`str` `skill`: skill name that this spell scales of  
`return { bool, spell }`  
* `EquipmentItemComponent.onComputeSpellCritChance(self, champion, damageType, monster)`   
`return number`  
* `EquipmentItemComponent.onComputeSpellCritDamage(self, champion, damageType, monster)`   
(Unused)  
`return number`  
* `EquipmentItemComponent.onComputeToHit(self, monster, champion, weapon, attack, attackType, damageType, toHit)`   
Modifies final hit chance with attacks. Can return a number lower or higher than the usual 5/95 min/max hit chance  
`return toHit`  
* `EquipmentItemComponent.onHitTrigger(self, champion, weapon, attack, attackType, dmg, crit, backstab, monster)`   
Called just before a monster takes damage  
* `EquipmentItemComponent.onKillTrigger(self, champion, weapon, attack, attackType, dmg, crit, backstab, monster)`   
Called from monster:damage() when the monster is about to die  
If it returns false, the monster will survive at 1 hp  
`return boolean`  
* `EquipmentItemComponent.onLevelUp(self, champion)`   
Triggers when a character levels up. Can return false to cancel level up  
`return bool`  
* `EquipmentItemComponent.onPerformAddedDamage(self, champion, weapon, attack, attackType, element)`   
Adds elemental damage to an attack  
This function is called for each element, so to add damage of an specific element you can do:  
`if (element == "fire") then  
	return 10  
end`  
This damage is then calculated the same way attackPower is calculated  
`return number`
* `EquipmentItemComponent.onRegainHealth(self, champion, item, amount)`   
Multiplier for all sources of health recover  
`bool` `item` is true if the source of healing is a onUseItem hook  
`return number`  
* `EquipmentItemComponent.onRegainEnergy(self, champion, item, amount)`   
Same as `onRegainHealth`  
* `EquipmentItemComponent.onUseItem(self, champion, item)`   
Triggers when an item with UsableItem component is used. Can return false to cancel item being consumed  
`ItemComponent` `item`
`return bool`  


# MonsterComponent (Component)

* `MonsterComponent:setData(str name, int value)`  
* `MonsterComponent:setDataDuration(str name, int value, int duration)`  
* `MonsterComponent:addData(str name, int value)`  
* `MonsterComponent:getData(str name)`  
* `MonsterComponent:getDataDuration(str name)`  
Stores/gets values in a table
* `MonsterComponent:getAIState()`  
Existed for MonsterGroupComponent but not for MonsterComponent


# PartyComponent (Component)

* `PartyComponent.onCalculateDamageWithAttack(self, champion, weapon, attack, power)`  
Runs at the start of damage calculation, the return value will replace the power of the attack  
`Champion` `champion`: the champion that attacked  
`ItemComponent` `weapon`: weapon used, or `nil` for unarmed attacks  
`AttackComponent` `attack`: attack component (MeleeAttack, RangedAttack, etc)  
`int` `power`: attackPower of the attack used  
`return int power`  
* `PartyComponent.onBrewPotion(self, potion, champion)`  
Runs before potion/bomb item is spawned  
Can be used to cancel potion making, alter the count or the item you get from crafting  
`Champion` `champion`: the champion crafting  
`str` `potion`: the name of the potion that gets created   
`return { bool, count, potion }` 
* `PartyComponent.onMultiplyHerbs(self, herbRates, champion)`  
Called after every step for a champion that has the "herb_multiplication" trait. Can be used to cancel herb multiplication or alter a particular herb rate
`Table` `herbRates`: table containing each herb name as a key and the number of steps taken as a value
`return { bool, herbRates }`  
* `PartyComponent.onLoadDefaultParty(self, defaultParty)`  
Can be used to override the default party table  
`Table` `defaultParty`: table containing a table for each champion and their properties. See [hooks_def.lua#L597](https://github.com/7Soul/log2_extended_hooks/blob/32f1978810b0d96188730ce6d68e477b4393e324/hooks_def.lua#L597) for reference  
`return defaultParty`


# SlideComponent (Component)  
(NEW) Allows for objects to be moved left and right. Mostly to be used with ladders. 
* `SlideComponent:push(direction)`  
* `SlideComponent:pushRight()`  
* `SlideComponent:pushLeft()`  
Attempts to move object in a direction  
* `SlideComponent:destinationBlocked()`  
* `SlideComponent:rightBlocked()`  
* `SlideComponent:leftBlocked()`  
Checks if object can be moved in a direction  
* `SlideComponent:activate()`  
* `SlideComponent:deactivate()`  


# SocketComponent (Component)
* `SocketComponent:getItemByIndex(index)`  
`int` `index`: index of the item  
Returns an item component from this socket  
* `SocketComponent:dropItem(item, bool)`  
Causes the socket to drop an item on the floor. Triggers onRemoveItem hook if 'bool' is true  
`ItemComponent` `item`: item you want to be dropped  


# SurfaceComponent (Component)
* `SurfaceComponent:getItemByIndex(index)`   
`int` `index`: index of the item  
Returns an item component from this surface  
* `SurfaceComponent:dropItem(item, bool)`  
Causes the surface to drop an item on the floor. Triggers onRemoveItem hook if 'bool' is true  
`ItemComponent` `item`: item you want to be dropped  


# UsableItemComponent (Component)  
New property:  
* `racialFood`: Name of race that has this as their racial food  


# WallObstacleComponent (Component)
(NEW) An obstacle that stands between tiles.

