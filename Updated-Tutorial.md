## Short Version:
1. Make a json in the template listed below. 
2. Add archetypeapi as a maven dependency.
3. In the recievePostInitialize() of your mod add the following line of code.
```java
        if (Loader.isModLoaded("archetypeapi")) {
            loadArchetypes("yourModResources/localization/eng/ArchetypeAPIJsons");
        }
```
The file patch being the **directory** where you put the json's, not any actual individual json file.

4. Done.

***

### Json with comments. Uncommented verstion for copy-pasting added below.
```
{
  "CHARACTER": "THE_SILENT", - The character enum for the class you're adding this archetype to.
  "NAME": "Cool Archetype",  - The name of the archetype.
  "CARD_TYPE": "SKILL", - The selection cards' type.
  "IMG": "lotusMarksResources/images/cards/Mark.png", - The selection cards' image.
  "TAGS": [
    "SINGLE" - The tags of this archetype. VERY IMPORTANT. All of them are detailed below.
  ],
  "FEATURES": [ - The selection card has a tooltip that shows a couple of card names (usually 3, 1 of each rarity). Add them here.
    "lotusMarks:Mark",
    "lotusMarks:LotusChain",
    "lotusMarks:SkilledExecution"
  ],
  "CARD_IDS": [ - The ID's of your cards!
    "myModID:CardOfThisArchetype1",
    "myModID:CardOfThisArchetype2",
    "myModID:CardOfThisArchetype3"
    .
    .
    .
  ]
}
```

## Uncommented Json
```
{
  "CHARACTER": "THE_SILENT",
  "NAME": "Cool Archetype",
  "CARD_TYPE": "SKILL",
  "IMG": "lotusMarksResources/images/cards/Mark.png",
  "TAGS": [
    "SINGLE"
  ],
  "FEATURES": [
    "lotusMarks:Mark",
    "lotusMarks:LotusChain",
    "lotusMarks:SkilledExecution"
  ],
  "CARD_IDS": [ - The ID's of your cards!
    "myModID:CardOfThisArchetype1",
    "myModID:CardOfThisArchetype2",
    "myModID:CardOfThisArchetype3"
  ]
}
```