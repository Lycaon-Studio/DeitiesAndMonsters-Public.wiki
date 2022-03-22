# Content

An overarching entity used to track different content groups (i.e mods)

## Properties

- ElementId
    - A uniquely named id for the Content as a string.
    - Used to bind different references to one another.

- Name
  - Name of the Content as a string.
  - Uses Localization to support multiple languages.

- Description
  - Description of the Content as a string.
  - Uses Localization to support multiple languages.

- IsActive
  - Is a Readonly Boolean.
  - Determines if Content in lists in this entity, are accessible ingame.

- LoadOrder
    - Is an Integer
    - Determines when the content is added.
    - If multiple content groups add things with the same id, the one with the lowest 'LoadOrder' is chosen for references.
    - Lower number means earlier loading.

- Dependencies
    - Is a list of strings, being the Id's of other Content groups that this Content Group depends on.
    - 'LoadOrder' is forced to be higher (i.e after) dependencies.

- FolderLocation
    - Is a string, where the Content group is located on the device, for easy navigation to it.

- Boons
    - Is a list of Boons added by this Content group.

- Deities
    - Is a list of Deities added by this Content group.

- Towers
    - Is a list of Towers added by this Content group.

- Monsters
    - Is a list of Monsters added by this Content group.

- Abilities
    - Is a list of Abilities added by this Content group.

- Tags
    - Is a list of Tags added by this Content group.