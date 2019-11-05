# Opening
The damage detection system is a wrapper of the new official blizzard DDS (Generic unit takes damage/damaging event). It allows to get/set the damage and its values before calculated, or after its calculated (where mostly only the damage matters).
It also comes with quick filters that you can quickly use to just narrow the scope, ofc you can still write your own detection logic in the callbacks, use a CustomFilter or simply implement the interface DDSFilter and write your own.

Just like with most system in this library, you need to perform DamageDetectionSystem.getInstance() before it starts listening for damage events, since it does not need to run unless you register them.


# DamageDetectionSystem public API
## registerBeforeDamageCalculation(callback: (hitObject: DamageHitContainer) => void)): HitCallback
This register a callback function to be used before damage is calculated, that means you can change everything before it starts figuring out how much damage should be dealt like damage type or changing a units armor.
Your callback function will recive a DamageHitContainer, which will provide the information about the attack, i highly reccommend you use it as its shared with all the hitCallbacks so everything gets syncronized as it stores the data.
Will return a hitCallback that can be used to modify your DDSEvent.


## registerAfterDamageCalculation(callback: (hitObject: DamageHitContainer) => void)): HitCallback
Exacly the same as registerBeforeDamageCalculation except its after the damage is calculated, that means that changing damage type or armor or whatever wont do a thing anymore, ofc eventDamage still works and you can still get all the information but setting most things wont change much anymore.


## allowRecursiveDDS: boolean = false
Recursive DDS is where you have a damage callback that inflicts additional damage to the unit.
Now, in general cases you dont want that... it might cause an infinite loop when using UnitDamageTarget or akin in the damage callback. But if you are an advanced user that know what you are doing, or really need it, you have the ability to turn the recursive DDS on again which will make it not lock up the damage events. But then you have to make sure it does not create an infinite loop yourself.
Recursive DDS is also less memory/performance efficent.



# The DamageHitContainer
The DamageHitContainer allows for setting and getting the data of the event, it provides quite a bit of helper functionality and an integration into the DummyCaster system.


## _rawAttackingUnit: unit
This is the actual damage source, if its a dummy caster, it will be the dummy caster, if its a unit, it will be that unit.


## attackingUnit: unit
This is the general damage source, if its a unit, it will be that unit, if its a dummy caster, it will be the unit defined as "credit" if it is defined in the DummyCaster event.
More information on this can be found in DummyCaster, but in simple terms, this is the unit that should be credited for the damage, event if there is a dummy caster.
## attackingUnitType: number
Simple helper to get the unitType


## targetUnit: unit
The unit that was damaged.
## targetUnitType: number
Simple helper to get the unitType


## attackingPlayer: player (get)
The owner of the attacking unit.

## attackedPlayer: player (get)
The owner of the target unit (should be changed to targetPlayer.

## eventDamage: number (get; set)
The amount of damage that should be dealt.

## damageType: damagetype (get; set)
The DAMAGE_TYPE_ of the attack.

## attackType: attacktype (get; set)
The ATTACK_TYPE_ of the attack.

## weaponType: weapontype (get; set)
The WEAPON_TYPE_ of the attack.


## toString(): string
Stringify some of the data, generally used for debugging purposes.


# HitCallback
This is the DTO containing the data related to the callback, here you can add filters to it.

## addFilter(filter: DDSFilter) / addFilters(filters: DDSFilter[])
Adds DDSFilters to be evaluated before it executes the callback.
These filters stack as AND (all need to pass) but most of them are multi units/players that stack as OR to offset this.

# DDSFilter interface
The DDSFilter is an interface that all filters use, its pretty much just a function that recives a DamageHitContainer and returns true (if passed) or false.
Every DDSFilter has different needs, just use a good autocomplete and strict mode to make sure you input the needed variables.
The rule of thumb is that all filters that have multiple entries (units/unittypes/players) stack as OR, as in, if any of those are found it should return true.

# DDSFilterCustom class
If you just need a quick one time filter but do not want to make your own class that extends DDSFilter, you can use this class which in the constructor takes a function that recives a DamageHitContainer and should return the true/false boolean.
I highly reccomend that you use the interface to keep your code cleaner, but its there if you want to use it.