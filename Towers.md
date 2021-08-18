# Towers

Has a number of properties, some of which is listed below.

- Range
  - Monsters inside the Range will be attacked by the Tower
  - Uses a Int
- Attack Speed
  - Denoted in attacks per seconds
  - Uses a Float
- Damage
  - Is a List containing minimum one Damage instance.
  - Only one [Damage](https://github.com/andr9528/DeitiesAndMonsters/wiki/Damage) instance of each [DamageType](https://github.com/andr9528/DeitiesAndMonsters/wiki/DamageTypes) can exist.
  - Multiple Damage instances, means it deals damage of multiple types.
- Health
  - If a Tower is out of health, than it will cease attacking for a set amount of time.
  - Not all Monsters attack or deal damage to towers.
  - Uses a Float, but always displays it rounded up.
- Recovery
  - Controls amount of health returned every seconds to the tower.
  - If a tower that has been reduced to 0 health, is healed to above 75% HP than it will re-engage monsters.
  - Uses a Float.
- Deity
  - Deity that the towers has an affinity for.
  - Is a Reference to the [Deity](https://github.com/andr9528/DeitiesAndMonsters/wiki/Deity)
- Name
  - Name of the tower as a string.
  - Uses Localization to support multiple languages.
- Level
  - Increases other stats of the tower, and adds to the Deities experience.
  - Is increased when experience reaches the needed amount.
  - Is a Reference to a [Level](https://github.com/andr9528/DeitiesAndMonsters/wiki/Level)
- Resistance
  - Is a List of [Resistances](https://github.com/andr9528/DeitiesAndMonsters/wiki/Resistance).
  - Any [DamageType](https://github.com/andr9528/DeitiesAndMonsters/wiki/DamageTypes) without a Resistance object, will be counted as a 0% resistance, meaning neither a increase or decrease in damage taken.
- Abilities
  - Is a List, which can be empty, of [Abilities](https://github.com/andr9528/DeitiesAndMonsters/wiki/Ability).
  - A tower can have multiple Abilities, unlocked at different Levels.
