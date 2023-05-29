**1.18.2 Work In Progress! Not Yet Implemented**

mod: [Parry This!](https://www.curseforge.com/minecraft/mc-mods/parrying)

The core of the mod is its mechanics, which add new ways to attack and defend. These are intended to supplement the vanilla combat system, and make new playstyles viable. If you aren't sure how to get started, a patchouli guidebook is available, crafted with a book and gold sword.

![image](https://user-images.githubusercontent.com/7347489/201410187-49c29382-55c0-4225-ba9c-6f77da497e42.png)

### Parrying

Parrying is a relatively simple mechanic. When you are hit with a melee attack, if you are swinging a weapon the attack will be deflected. A "weapon" in this case is any item with an attack damage value, eg a sword or pickaxe. To parry, you must be aiming at the attacker. Parrying is easier the higher the attack recharge meter is. A successful parry reduces the defense meter.

### Dual Wielding
![image](https://user-images.githubusercontent.com/7347489/201512831-de324350-cea3-497c-a2fa-bf052b5fcf5f.png)
![image](https://user-images.githubusercontent.com/7347489/201512834-f43fc92d-7e5e-4852-b7e3-b5c48e610c56.png)

Dual Wielding allows you to use a weapon from your offhand. Parry This! uses a unique implementation of dual wield. Instead of using right click to trigger an offhand attack, you will alternate between your main and off hands by attacking normally. Dual wielding grants a small boost in attack speed, as well as a penalty for using weapons with differing speeds. Some weapons are marked as "two handed", and cannot be used for dual wielding.

### Shield Bash

Shield bash is a special attack that can be performed using a shield. While blocking, pressing the attack button (default left click) will cause the shield to bash against anything in front of you. A bash can hit a maximum of 3 targets at once, though the "bashing" enchant can allow you to hit more. Bashing a target will do one of two things; Against players, bashing will briefly remove their ability to parry attacks. Against mobs, it will cause the them to briefly take 150% damage. Upon bashing, your shield will be placed on a cooldown. This cooldown increases with each target hit, and is drastically reduced if you miss your shield bash.

### Backstab

Backstab is a powerful special attack that can be performed by attacking a target from behind. It's hard to hit, but if you get your aim right, you can deal 300% damage to your target. Combined with vanilla stealth mechanics, such as sneaking and invisibility, a rouge or ninja playstyle becomes practical. In pvp, backstabs are practically impossible if your enemy knows you are coming, so use stealth to your advantage. Backstab works with both melee and ranged attacks, making sniping possible as well. Backstab only affects targets with 20 max health or less by default.  

### Dodge

Dodge is a movement ability, similar to sprinting. By holding alt (configurable) and tapping A, S, or D (or whatever keys your movement is bound to) you can leap left, backwards, or right, respectively. This ability has a short, invisible cooldown. Knockback resistance has an adverse effect on dodging, reducing its power. Thus, wearing Netherite armor will make dodging somewhat less effective. Additionally, you must be touching the ground to dodge, so it may not always be effective in pvp due to the large amount of jumping. The distance you dodge can be improved through the jump boost effect. Each level of jump boost adds roughly one block of dodge distance.

### Armor Penetration
![image](https://user-images.githubusercontent.com/7347489/201512476-27998ef2-26c4-451a-b0ee-cb6a49c2e9b6.png)

Certain weapons have a new attribute called "armor penetration". This attribute specifies a percentage of the weapon's damage that ignores armor. So if your weapon has 35% armor penetration, 35% of the weapon's damage will ignore armor. All bludgeoning weapons possess armor penetration to varying degrees.

### Defense Meter
![image](https://user-images.githubusercontent.com/7347489/201512425-97971ca3-2644-4822-9686-6563cefdd703.png)

The defense meter is the little shield under your crosshair that appears whenever you block or parry.  Whenever you parry a blow or block one with a shield, your defense meter is reduced. If it hits zero, you are briefly stunned, and any shield you were using is disabled briefly. It recharges fairly quickly, but higher damage blows will reduce the meter more, so be careful when up against high damage enemies such as vindicators or players with a hammer.

***
**WEAPONS:**

Parry This! adds several new weapons, with various strengths and weaknesses. These include armor penetrating bludgeons and throwable stabbers.

<details>
  <summary>Weapons List (click to show)</summary>

**Maces:**

![image](https://user-images.githubusercontent.com/7347489/201409977-9df214dd-4047-492e-83f1-7c85de3e54be.png)

Maces are relatively standard bludgeoning weapons. They deal the same damage as a sword, but are slower. The main advantage of a mace is their armor penetration, which allows them to kill armored targets faster than an equivalent sword.

**Hammers:**

![image](https://user-images.githubusercontent.com/7347489/201409944-df611d72-4400-4e1a-992c-e9593fa15589.png)


These heavy weapons deal a large amount of damage, and ignore a large portion of the target's armor. The downside is they are very slow, and as such are not very suitable for parrying.

**Flails:**

![image](https://user-images.githubusercontent.com/7347489/201409906-b4f01c11-348e-4ada-8185-2a95a0c5a097.png)

These unique weapons are very fast, and have a tiny amount of armor penetration. Their main advantage over other weapons is they can bypass a shield, dealing 50% damage to blocking targets. Flails also have a chain sound and unique animation.

**Spears:**

![image](https://user-images.githubusercontent.com/7347489/201410023-3c691f3f-ae42-46ac-a728-dcbc99e72738.png)

Spears have extended reach, and can be thrown. A thrown spear deals more damage than a melee attack with one. Yes, they can backstab, even at range. Spears cannot be used for dual wielding.

**Daggers:**

![image](https://user-images.githubusercontent.com/7347489/201410080-e74c4ecd-22b4-4af4-bfef-55f3df26995c.png)

Fast and throwable, daggers are versatile weapons. They have the unique ability to reduce the time a target is invulnerable after an attack, making them very useful for rapid attacks. Thrown daggers can indeed backstab, making them a rouge's favorite.

**Scoped Crossbow:**

This crossbow variant can zoom in like a spyglass, and fires zero gravity arrows, allowing for truly long range shots.

</details>

***

**ITEMS:**

 Weapons aren't the only items added by Parry This!, the mod adds a few utility items as well.

<details>
  <summary>Items List (click to show)</summary>

**Quivers:**

These items have been teased by Mojang on and off for years, and finally I decided to take matters into my own hands. Quivers work like bundles, with the following differences: they can only hold arrows, have a max item limit of 256, and can be cycled by right clicking. They can also be dyed, and can be obtained through crafting, trading, or looting. They will automatically provide arrows to any bows or crossbows that are based on the vanilla items. This includes the scoped crossbow, of course.

**Scabbards:**

Similar to quivers, but for swords! A scabbard can hold a single sword, which can be drawn with the press of a key. The scabbard can provide a sword from anywhere in the inventory, and any item you were holding will be moved elsewhere in your inventory, or dropped if you don't have enough space. Like the quiver, the scabbard can be dyed. While only minorly useful on its own, the scabbard becomes a deadly damage booster when combined with the Swift Strike enchantment.

</details>

***

**TWEAKS:**

In addition to new mechanics and items, Parry This! also changes a variety of vanilla mechanics.

* Pets no longer take damage from their owners.
* Potion arrows with positive effects no longer deal damage. The exception is instant health against undead mobs.
* Flaming arrows ignite blocks.
* Golden equipment is no longer useless, with stats similar to iron, but lower durability.
* Golden armor has knockback resistance.
* Piercing crossbows deal armor penetrating damage. The higher the level the greater the penetration percentage.

***

**ENCHANTMENTS:**

Parry This! adds multiple new enchantments to modify the new mechanics in various ways, or to add extra effects to a weapon.

<details>

  <summary>Enchantments List (click to show)</summary>

**Deflection:**

This enchantment can only be applied to swords, and allows arrows to be deflected if you are swinging the sword. The arrows will be redirected in the direction you are facing, with an offset relative to the aim of the shooter. The arrows will have their speed reduced upon being deflected, with each level of deflection retaining 20% of the arrow's speed, to a maximum of level 3 (60% speed). This enchantment is mutually exclusive with sweeping edge and riposte.

**Riposte:**

This rare enchantment grants strength 1 to the wielder upon parrying a blow. The effect does not stack. This enchant can be applied to swords or axes. This enchantment is mutually exclusive with sweeping edge and deflection.

**Bashing:**

The bashing enchantment increases the number of targets a shield bash can hit by 1 per level, to a max of 3. At max level, you can bash 6 targets, with a 10 second cooldown.

**Crippling:**

An enchantment for bludgeoning weapons, crippling has a random chance of applying slowness to your target. This is a rather nasty enchantment, particularly in pvp.

**Treachery:**

This powerful enchantment increases damage from backstabs. If you can pull one off, even a lowly iron dagger becomes a deadly weapon. Incompatible with venomous.

**Venomous:**

This enchantment inflicts a poison effect equal to its level on a successful backstab. While not as powerful as treachery, it is still useful if a target manages to survive the initial strike. Incompatible with treachery.

**Fragile:**

The curse of fragility can afflict any weapon, and causes the amount of durability lost from parrying to be tripled.

**Phasing:**

This dastardly curse causes parrying to have a 1 in 3 chance of failing (The deflection enchantment is unaffected). A sound will be played when a parry fails, as the enemy's attack phases through your weapon. 
Jousting:

This powerful enchantment is exclusive to spears. When riding an entity, the wielder of the spear will find that their spear has a considerable increase to damage. This works with any entity that is ridable. Yes, including vehicles like boats. Minecart jousts, anyone?

**Intrusion:**

A curse for quivers and scabbards that can sometimes be a blessing in disguise. Items enchanted with this curse will take priority over other similar items. This is especially useful when looting, as loot quivers and scabbards can sometimes come with items already inside.

**Providence:**

When an arrow is drawn from a quiver with the providence enchantment, there is a small chance the arrow won't be consumed, effectively duplicating the arrow. This works with any and all arrows, including tipped arrows. The chance is small though, so farming arrows with this is very difficult.

**Swift Strike:**

An enchantment for scabbards, swift strike is inspired by fictional representations of Japanese Iaido techniques. When a sword is drawn while sneaking, the player will perform a deadly special attack with the benefit of strength 5. This attack can hit up to three mobs at a time, provided they are close together. With a strong enough sword, this attack can easily one-shot many mobs, if you time it right. It also stacks with backstab, for even more damage. It is somewhat hard to time right though, and after performing it the scabbard is put on a very long cooldown, so it should be used sparingly.

</details>

***
![one_handed_slash-280](https://user-images.githubusercontent.com/7347489/201410566-f5fb1131-e494-461a-bdd5-378c8451cf4a.gif)
![one_handed_slam-280](https://user-images.githubusercontent.com/7347489/201410479-e2cc2697-44b8-4693-95a7-fc836e0662b5.gif)

mod: [Better Combat](https://www.curseforge.com/minecraft/mc-mods/better-combat-by-daedelus)

* Fancy attack animations

    This mod includes several one-handed, two-handed and dual wielded attack animation resources.
* Accurate weapon collision detection

    No more pixel hunting with your cursor, you can now just swing your weapon and hit whatever is in the way. Enjoy playing in third person view. :)
* Natural look and feel

    Attacks have an upswing phase before the hit is actually performed, like in real life.
* Weapon combos

    Some weapons have a sequence of different attacks.

* Hold to attack

    Hold the attack hotkey to spam attacks on cooldown.
* Swing thru grass

    Attack instead of mining zero hardness blocks.

* Better Combat also features a "feint" control, which cancels your attack animation early. This can be useful for faking out your enemies or to quickly block an attack with your shield

