# Resistance

Contains very few properties.

- [DamageType](https://github.com/Wolfrite/DeitiesAndMonsters/wiki/DamageTypes)
  - The type that this resistance is reducing or increasing.

- Amount
  - Typically between 100 and -100. Doesn't actually have a limit.
  - Values over 100% as no additional effect, other than protecting from reductions.
  - Values below 0, adds additional damage to hits of the defined Damage Type.
    - Damage = Damage * (1 - (Amount / 100))
  - Is saved as a float, but is displayed only has whole numbers rounding down always.
  