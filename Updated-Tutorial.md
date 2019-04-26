```json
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