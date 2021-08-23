# Location

Contains a few values to determine the location of the accessing tower or unit of some sort.

- XCord
  - The X coordinate for the unit or tower.
  - Stored as a Float, as units especially doesn't have to be fixed to a grid.
  - Is Readonly for Towers, but writeable for units.
- YCord
  - The X coordinate for the unit or tower.
  - Stored as a Float, as units especially doesn't have to be fixed to a grid.
  - Is Readonly for Towers, but writeable for units.
- IsUnitLocation
  - Is a boolean that is used to lock/unlock writeability of the coordinates.
