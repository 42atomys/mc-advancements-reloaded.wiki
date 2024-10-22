# Translation Strategy for Criterions

## Overview

The translation system provides a way to display human-readable names for criterion progress in advancements. Depending on the configuration setting, the system either does no translation, translates compatible criteria using a fallback system, or attempts to translate criteria by looking them up in-game. This system offers flexibility while also considering performance constraints.

## Modes of Translation

There are three modes for handling translations, controlled by the `criterias_translation_mode` configuration setting. Each mode has a different impact on performance and translation behavior.

- `NONE`: No translation is performed. The system displays the criteria in their raw, unmodified form. This mode is suitable for users who prefer to see criteria exactly as they are defined in the game files or for when translation is not necessary.
- `ONLY_COMPATIBLE`: Translates criteria only when there is a clear, compatible translation available in the format advancements.{root-advancement-id}.{advancement-id}.criteria.{criterion-name}. Ideal for users who want basic translations of common criteria while avoiding potential performance impacts from trying to translate every item.
- `TRY_TO_TRANSLATE`: Attempts to translate all criteria by querying in-game objects such as blocks, biomes, and items. This method may occasionally produce incorrect results and can impact performance, especially when dealing with large numbers of criteria. Recommended for those who prefer fully translated advancement criteria, even at the cost of potential performance issues or inaccurate translations.

## Create your translations
As a mod developer or community contributor, you can add your own translations for specific criteria by providing the appropriate translation key. Here’s how you can contribute:
1. **Identify the Criterion**:

Each criterion within an advancement has a unique path and namespace. For example, in the advancement `adventure/adventuring_time`, the criterion might be named `forest`.

2. **Determine the Translation Key**:

Use the format: `advancements.{root-advancement-id}.{advancement-id}.criteria.{criterion-name}`
> Example: `advancements.adventure.adventuring_time.criteria.forest`

> [!WARNING]
> When the achievement don't have any parent (root achievement), the `{root-advancement-id}` arent present. 
> 
> So the correct format in this case ONLY are `advancements.{advancement-id}.criteria.{criterion-name}`
> > Example: `advancements.adventuring_time.criteria.forest`

3. **Add Translation to the Localization File**:

 Once you have the correct translation key, add it to your mod’s localization files (`en_us.json`, `fr_fr.json`, etc.).
> ```json
> {"advancements.adventure.adventuring_time.criteria.forest": "Visit the Forest"}
> ```

4. **Test Your Translation**:

After adding the translation key, ensure that the criterion displays correctly in-game by checking the advancements screen.

## Example for ressource/data pack makers
### Advancement file
_(e.g.: `data/achievements/exploration/master_explorer.json`)_
```json
{
  "display": {
    "title": "Master Explorer",
    "description": "Explore all the biomes."
  },
  "criteria": {
    "desert": {
      "trigger": "minecraft:location",
      "conditions": {
        "biome": "minecraft:desert"
      }
    }
  }
}
```

### Localization File
_(e.g., ` en_us.json`)_
```json
{
  "advancements.exploration.master_explorer.criteria.desert": "Visit the Desert"
}
```