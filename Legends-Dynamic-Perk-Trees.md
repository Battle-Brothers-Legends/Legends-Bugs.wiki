# Legends Dynamic Perk Trees
This is a guide written by Hanter and is intended for Modders looking to understand how Dynamic Perk Trees work in the Battle Brothers Legends Mod.

Since this is a guide directed at Modders, it will reference a lot of code and may not be suitable for Players who are simply looking to understand what the Dynamic Perk Trees system does rather than how it works.

Nevertheless, here's the **TL;DR** of what it does:
- Perks organised in *Perk Trees* in Legends
- A character's possible Perk Trees are organised into the following Perk Tree *Groups*
	- Weapon
	- Defense
	- Traits
	- Enemy
	- Class
	- Magic (still disabled as of Legends 16.4.2, however some perktrees are classified as 'magic' still and exist in this category as such.)
- Each background has a maximum number of Perk Trees they can get from each Perk Tree *Group*
- A character will spawn with guaranteed Perk Trees defined for their background
- If they have not reached the maximum number of Perk Trees allowed within a particular *Group*, they will get randomly selected Perk Trees from that *Group* until they reach the limit
- Enemy, Class, and Magic Perk Trees are not guaranteed (they require a chance roll to be added) unless they are specifically guaranteed by the character's background
- Perk trees can still be added post generation via scrolls, events or conversions.

## What are Perk Trees
In Vanilla Battle Brothers, every character has the same standardised set of Perks they will be able to choose from.

In Legends, the Perks a given character spawns with is procedurally generated, giving rise to much more variety across different characters.

#### Perks are organised into different *Perk Trees* 
- For example, the "Large" Perk Tree grants the following Perks:
	- Colossus at Tier 1
	- Second Wind at Tier 5
	- Muscularity at Tier 7

#### *Perk Trees* are organised into different *Perk Tree Groups*
- There are 6 different *Perk Tree Groups*:
	- Weapon
	- Defense
	- Traits
	- Enemy
	- Class
	- Magic (still disabled as of Legends 16.4.2)
- For example, the "Large" Perk Tree is part of the Traits *Group*, which includes other Perk Trees such as "Fast", "Calm", "Intelligent" etc.

#### Each Perk Tree *Group* is given its own script
This script will define all the Perk Trees contained in the *Group*.

These scripts are all stored in `scripts/config/` under the following file names:
- `z_perks_tree_class.nut`
- `z_perks_tree_defense.nut`
- `z_perks_tree_enemy.nut`
- `z_perks_tree_magic.nut`
- `z_perks_tree_traits.nut`
- `z_perks_tree_weapons.nut`

The global functions that make up the Dynamic Perk Trees system are defined in `z_perks_tree.nut` in the same directory. We will be focusing most of this guide on the `GetDynamicPerkTree()` function from this script.

## Walkthrough of `::Const.Perks.GetDynamicPerkTree(_mins,_map)`
Let's go through how the `GetDynamicPerkTree()` function in `scripts/config/z_perks_tree.nut` works. This is the key function that performs the procedural generation of a character's Perks and Attribute Modifiers.

This function gets called every time a background's `buildPerkTree()` function is called (see `scripts/skills/background/character_background.nut`).

It will build both the character's *Perks* and *Attributes* (stats).

### Parameters
- `_mins`
	- Determines the maximum number of Perk Trees in each *Group* the character will get
	- The default is
		```Squirrel
		{
			Weapon = 8,
			Defense = 2,
			Traits = 8,
			Enemy = 1,
			EnemyChance = 0.01,
			Class = 1,
			ClassChance = 0.01,
			Magic = 1,
			MagicChance = 0
		}
		```
	- As of 16.4.2, all character in Beast Hunters Origin get a modified version
	- Some backgrounds may tweak individual values, e.g. Shieldmaidens have `Defense = 3`
- `_map`
	- The background's `m.PerkTreeDynamic`
	- Determines which Perk Trees are guaranteed in each *Group* 

### Step By Step

#### 1. How Perk Trees Are Organised
Perk Trees are organized by *Groups* in a map (Weapon group, Defense group, etc)
```Squirrel
{
	Weapon = [],
	Defense = [],
	Traits = [],
	Enemy = [],
	Class = [],
	Magic = []
}
```

#### 2. Establishing Guaranteed Perk Trees For Each Background
A background will have default trees that we will first populate the map with (based on their `m.PerkTreeDynamic`)

For example, based on their `m.PerkTreeDynamic`, the Barbarian will always have the following:
```Squirrel
{
	Weapon = [
		this.Const.Perks.GreatSwordTree,
		this.Const.Perks.AxeTree,
		this.Const.Perks.HammerTree,
		this.Const.Perks.MaceTree,
		this.Const.Perks.CleaverTree,
		this.Const.Perks.ThrowingTree
	],
	Defense = [
		this.Const.Perks.HeavyArmorTree
	],
	Traits = [
		this.Const.Perks.ViciousTree,
		this.Const.Perks.TrainedTree,
		this.Const.Perks.LargeTree,
		this.Const.Perks.SturdyTree,
		this.Const.Perks.FitTree
	],
	Enemy = [
		this.Const.Perks.CaravanTree,
		this.Const.Perks.NoblesTree
		],
	Class = [],
	Magic = []
}
```

#### 3. Adding Randomised Perk Trees 
This is where the fun begins. Now we go through each Perk Tree Group (Weapon, Defense, etc) and do the following:
- The corresponding value in `_mins` for this Group is the total number of Perk Trees from this Group that they can be given during this process.
	- For example, `Weapon = 8` means that the character will have a total of 8 trees from `::Const.Perks.WeaponTrees` (see `scripts/config/z_perks_tree_weapons.nut`)
- The character will get all their guaranteed trees based on `m.PerkTreeDynamic`, plus randomly selected ones from the Group, up to a total of the `_mins` value.
- If a character has *more* Perk Trees in a Group in their `m.PerkTreeDynamic` than their corresponding `_mins` value, they will still keep all of them. They just won't have any additional ones randomly added.
- Note the following difference between the following *Groups*:
	- Weapon, Defense, Traits
		- Characters will always get to roll for Perk Trees until up to the `_mins` value
	- Enemy, Class, Magic
		- Characters will need to roll each time for a chance to be given a Perk Tree from this *Group*
		- The chance of success is the corresponding `<Group>Chance` value in `_mins`
		- The default 10% chance for Enemy and Class may seem quite low, but bear in mind that most backgrounds will probably already have a default Class and Favoured Enemies baked into their `m.PerkTreeDynamic`
		- As of 16.4.2, Magic is still disabled in Legends, so the chance is 0.

#### 4. Handling Perk Overflows
- Due to what I'm guessing were UI Limitations (barring the Scrollable Perk Screen mod, which I can't seem to find right now), there's a limit of 12 Perks per Tier (there are 7 Perk Tiers each represented by a row in the Perk Screen)
- As we go over the Perk Trees (and hence corresponding Perks that have been assigned to the character), we will store any Perks that exceed the 12th spot in each Tier into an `_overflows` table
- If a Perk has overflown its Tier, we will try to shift it into the next Tier, all the way up to Tier 7
- If shifting up didn't work, then we try shifting it to the previous Tier, all the way down to Tier 1
- If we still can't find any place for it, then the Perk is lost.

#### 5. Modifying Attributes
- Base *Attributes* (Hitpoints, Bravery, Stamina, MeleeSkill, MeleeDefense, RangedSkill, RangedDefense, Initiative) are all `[-8,-8]` each
- The *Attribute* array contains 2 slots:
	- The 1st slot is the modifier for a character's eventual minimum *Attribute* value
	- The 2nd slot is the modifier for a character's eventual maximum *Attribute* value
- The Perk Trees in the Traits *Group* each come with modifiers for each *Attribute*
- For example, `FitTree` adds `[2,2]` to Hitpoints, `[4,4]` to Stamina, and `[2,2]` to Melee Defense
	- See `/scripts/config/z_perks_tree_traits.nut` for info on each Perk Tree, paying particular attention to the `Attributes` table each Perk Tree will have
- For each Perk Tree a character rolled in the Traits *Group*, we add the modifiers for each *Attribute*
- The actual finalisation of a character's exact points for each *Attribute* will happen in `character_background.buildAttribute()` (see `scripts/skills/backgrounds/character_background.nut`)
	- That process is out of scope for this Guide. For the purposes of this guide, it is enough to know that in the Dynamic Perk Trees system, a characters *Attributes* are affected by which Perk Tree they get from the Traits *Group*

### Return
We return a table containing the following:
```Squirrel
{
	Tree = [], // An array of arrays
	Attributes = {} // A table where the key is the Attribute and the value is an array for the Modifiers
}
```
Here is a *very* rough sample of what it could look like:
```Squirrel
{
	Tree = [
		[::Const.Perks.PerkDefs.Lookout, ... , ::Const.Perks.PerkDefs.LegendSpecialistSlingSkill], // Tier 1 Perks
		[::Const.Perks.PerkDefs.QuickHands, ... , ::Const.Perks.PerkDefs.ShieldBash], // Tier 2 Perks
		[...], // Tier 3 Perks (you get the idea)
		[...], // Tier 4 Perks
		[...], // Tier 5 Perks
		[...], // Tier 6 Perks
		[...], // Tier 7 Perks
	],

	Attributes = {
		Hitpoints = [2,2],
		Bravery = [0,0],
		Stamina = [4,4],
		MeleeSkill = [-8,-8],
		RangedSkill = [0,0],
		MeleeDefense = [2,2],
		RangedDefense = [1,1],
		Initiative = [-3,-3]
	}
}
```

### What Happens Next
- The values in `Tree` will be used to populate the character's finalized Perk Trees via `BuildCustomPerkTree()` (see `/scripts/config/z_perks_tree.nut`). I won't go into detail of how that works.
- The active Origin's `onBuildPerkTree()` function is called, allowing for custom behaviour
	- For example, in the Assassin Origin, the character will be given the Backstabber Perk (see `scripts/scenarios/world/legends_assassin_scenario.nut`)
- The values in `Attributes` is returned by `character_background.buildPerkTree()` (see `scripts/skills/backgrounds/character_background.nut`)
	- This will be used in `player.setStartValuesEx()` (see `scripts/entity/tactical/player.nut`) followed by `character_background.buildAttributes()` (see `scripts/skills/backgrounds/character_background.nut`) to finalise the character's actual *Attributes* points