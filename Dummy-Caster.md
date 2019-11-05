:toc: macro
:toc-title:
:toclevels: 99

# Opening Words
DummyCaster is a system that allows for you to easily cast abilities without a thought in the world.
It takes care of allocation, cleaning up, deallocation and all the boring stuff and all you have to do is single line ability casting.

Just like with most system in this library, you need to perform DummyCaster.getInstance() to perform anything and have the system execute. Its also how you get it to allow running functions.

# Table of contents
toc::[]

# Dummy Caster API
Probably the most simplistic api, single line functions and optional configuration.

## unitTypeBase: string = "hgyr"
This is the unit type that is used by the engine to generate dummys, while human gyrocopters are apt casters, i personally think adding your own dummy caster unit here is a better choice.
Some things are changed like making it invulnerable, disabling its attacks, giving it extreme mana, removing its backswings, hide it and its shadow in general.

## addAlias
**(caster: unit, credit: unit)**
This adds an Alias so that when (caster) is credited for something it should go to credit instead.
This is mostly used internally by the DummySystem to credit attacking unit to a specific unit but if you want to add aliases yourself this is how you can do it.

## removeAlias
**(caster: unit)**
Remove it, no longer throwing credit at someone else.

## isUnitAlias
**(caster: unit): boolean**
Checks if the caster unit is a dummy and should credit another unit.

## getActualUnit
**(caster: unit): unit**
Usually used with isUnitAlias, returns the unit that should instead be credited instead of the dummy. If you use this without isUnitAlias first it might return null, so, dont do that.

## Legend
Here is some shared definitions for the casting natives below:
**AbilityID** is the ability type, as a string ('hpea') or akin.
**orderString** is still needed due to instance api not having it just yet, might be deprecated in the future
The **castingUnit** is the unit that should get Credit for damage/casting the ability, aka added as an Alias.
**origin** this is where the caster should cast the ability from, it defaults to the position of castingUnit.
**level** Set the level of the ability before casting, is 0 indexed so its level - 1.
**extraSeconds** The amount of extra seconds the dummy should remain allocated to this cast, it defaults to three seconds. It tries to use the duration of the spell it casts, the extraSeconds is added ontop of that.

## castAtWidgetInstant
**(abilityId: number, orderString: string, target: widget, castingUnit: unit, origin?: Point, level?: number, extraSeconds?: number): Caster**
This will cast a simple single target ability at the target widget, like stormbolt, or heal.
This will not retain the dummy for the duration, use channelAtWidget for that instead.
Refer to Legend for more info.

## channelAtWidget
**(abilityId: number, orderString: string, target: widget, castingUnit: unit, origin?: Point, level?: number, extraSeconds?: number): Caster**
This will cast a simple channel target ability at the target widget, like mana drain or life drain, and retain it for the duration.
Refer to Legend for more info.

## channelAtPoint
**(abilityId: number, orderString: string, target: Point, castingUnit: unit, origin?: Point, level?: number, extraSeconds?: number): Caster**
This will cast a ground target spell like flamestrike or blizzard or far sight.
Refer to Legend for more info.


## castImmediately
**(abilityId: number, orderString: string, castingUnit: unit, level?: number, extraSeconds?: number): Caster**
This will cast an immediate no target ability like thunder clap or divine shield.
This will not use a dummy, it will make the unit cast it itself, use castImmediatelyDummy to make a unit cast the ability instead.
