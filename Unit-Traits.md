## [Automatic Tracking of Unit Traits](#unit-traits-tracking)
Many unit traits are automatically tracked. This is done by matching the name of the trait on the unit sheet. This means that if your units have traits that match traits found in the book, they will automatically work.

Automatic tracking is done almost exclusively through the use of effects (more details on the [[Effects]] page). When a unit is added the combat tracker, if its traits match names with any of those that are automatically tracked, then the appropriate effect is added to the unit on the combat tracker.

If a trait is added to a unit on the combat tracker via drag/drop, then that trait's effect is automatically applied to the unit in the combat tracker. NOTE: You must add the trait to the combat tracker entry, and NOT the unit's reference sheet. Units on the combat tracker (like NPCs) are unique from the unit reference. Traits added to the reference unit will not update the combat tracker unit.

![adding trait](https://i.imgur.com/pFHAUEE.gif)

### Unit Traits that are Tracked Automatically
* Adaptable
* Arcadian
* Armored Carapace
* Big
* Chaos Vulnerability
* Cloud of Darkness
* Damage Resistant
* Dead
* Dire Hyena Mounts
* Draconic Ancestry
* Dragonkin
* Eternal
* Fearless
* Hard Hats
* Holy
* Harrowing
* Magic Resistant
* Regenerate
* Resolute
* Scourge of the Wild
* Stalwart

## [Martial Advantages as Traits](#unit-traits-martial-advantages)
Many martial advantages grant blanket bonuses to units. These can be handled exactly like unit traits: They can be drag/dropped onto a unit to add it as a trait, and if a unit has as trait that matches the name of a martial advantage when it is added to the combat tracker, that martial advantage's effect is applied.

If a martial advantage is added to a unit on the combat tracker via drag/drop, then that martial advantage's effect is automatically applied to the unit in the combat tracker. NOTE: You must add the martial advantage to the combat tracker entry, and NOT the unit's reference sheet. Units on the combat tracker (like NPCs) are unique from the unit reference. Martial advantages added to the reference unit will not update the combat tracker unit.

![adding advantage](https://i.imgur.com/F6JU5VQ.gif)

### Martial Advantages that are Tracked Automatically
* Furious Assault
* Berserkers
* Song of Battles Won
* Exorcizers
* Focused Resolve
* Cavaliers
* Hell's Hammer
* Archery Training
* Rough Terrain Training
* Sorcerous Training
* Righteous

## [Harrowing](#unit-traits-harrowing)

Harrowing is a unique trait that this extension handles automatically for you. Per the rules, a unit that attacks a harrowing unit must pass a morale test in order for the attack to continue. This extension handles that by looking for the "Harrowing" trait on units.

If the target of an attack test has the Harrowing trait, the attack is put on hold while the attacker rolls a morale test with the appropriate DC. On a successful morale test the attacking unit gains the "Fearless" condition and the attack is automatically rolled. If a unit fails the morale test, they gain the "Harrowed" condition, and their attack is not rolled. Units with the Fearless condition do not roll morale tests for Harrowing.

Certain [[Effects]] can allow units to roll harrowing tests with advantage or disadvantage, or automatically pass them no matter the roll result.

### Failing a Harrowing Check

![harrowing fail](https://i.imgur.com/j5Yt2ut.gif)

### Passing a Harrowing Check

![harrowing success](https://i.imgur.com/NZ1pE3l.gif)

