# Deity

## Properties

Has a number of properties, some, if not all, of which is listed below.

- ElementId
  - A uniquely named id for the Deity as a string.
  - Used to bind different references to one another.

- Name
  - Name of the Deity as a string.
  - Uses Localization to support multiple languages.

- Description
  - Description of the Tower as a string.
  - Uses Localization to support multiple languages.

- PersistedLevel
  - Level of the deity that is saved between maps played.
  - Part of Meta Progression.

- CurrentLevel
  - Level of the deity during a map.
  - Allows players to try Persisted level benefits before unlocking permanently.
  - Is initialized to match PersistedLevel, at map start.
  - Only part of experience earned to this, is persisted.
    - 10%?, 15%?.
  - Is reset upon completion (victory/defeat) of a map.
    - On startup of game, if any Deity.CurrentLevel is not reset, an abnormal closing of the game has happend.
    - On an abnormal closing of the game, it will on be able to ask if progress should be roled.
    - On start of a map, a dump of player data to Json is made, which then can be rolled back to.
