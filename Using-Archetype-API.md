## Short Version:
1. Make a json in the template listed below. 
2. Add archetypeapi as a maven dependency.
3. In the recievePostInitialize() of your mod add the following line of code.
```java
        if (Loader.isModLoaded("archetypeapi")) {
            // The first line is for custom characters only:
            setCharacterDefaultNumOfCards(TheDefault.Enums.THE_DEFAULT, 71); 
            loadArchetypes("yourModResources/localization/eng/ArchetypeAPIJsons/");
        }
```
The file path being the **directory** where you put all the json's, not any actual individual json file.

(the `/` at the end if important btw)

4. Done.

An example of implementing it for a custom character can be seen here:

https://github.com/Gremious/StS-DefaultModBase/tree/example/ArchetypeAPI

***

## Detailed version

1. Download the latest release of this mod via the Steam Workshop.

2. Add it as a Maven dependency via your pom.xml like so:

```xml
       <dependency>
            <groupId>archetypeapi</groupId>
            <artifactId>ArchetypeAPI</artifactId>
            <version>2.0.0</version>
            <scope>system</scope>
            <systemPath>steam/steamapps/workshop/content/path/to/ArchetypeAPI.jar</systemPath>
        </dependency>
```
3. Make json file with your card ID's as detailed in the exmaple JSON bellow.

If you are adding multiple archetypes, make a unique JSON file for each one.

Don't add starter/special rarity cards to the json. Any card added to this file will be added to the reward pool, regardless of type/color/rarity. (This does also mean you can create cool cross-color/curse+ mixes)

If you have a card that fits in multiple ones (for example, "add 1 shiv to your hand and apply 5 poison") - put it in both Shiv and Poison archetypes. Duplicates are cleared so you can put the same card in as many places as you want.

If you are adding cards to an existing archetype like "Poison", name it something that differentiate your mod from others/the base game poison class. For exmaple "My Cool Mod's Poison". On the other hand, for the "ARCHETYPE_NAME", set it to the same one arch API uses - "Poison". That way, when a player rolls the basegame poison, yours will be added too. 

You can check the json names of the base classes in the resource folder of this mod to find the correct names. This is in `/src/main/resources/archetypeAPIResources/localization/eng/archetypes/`

If you're expanding the basegame archetypes, don't add the SINGLE tag.

If you therefore have no tags, just leave it empty i.e. `"TAGS": [],`

--- 

You can see examples of expanding basegame archetypes and creating new ones both, here:

https://github.com/The-Evil-Pickle/Replay-the-Spire/tree/master/src/main/resources/APIJsons/Replay

(Thick defect and Weak silent are brand new defect/silent archetypes, where as the rest are extending basegame ones. Furthremore, they all *need* the fields they have so that API doesn't crash (i.e. `"TAGS": [],` is necessary, just ommiting the entire line will crash, and you still need a unique name and an image as it generates a card specifically for your mod) 

---

4. In the `recievePostInitialize()` in your class with spireInitialiser add the following line of code.
```java
        if (Loader.isModLoaded("archetypeapi")) {
            setCharacterDefaultNumOfCards(TheDefault.Enums.THE_DEFAULT, 71);
            // Necessary for custom characters only
            // It takes your AbstractPlayer.PlayerClass and the amount of cards you want to load as a base.
            // For example, if you have 150 cards but want every run to have ~75, put 75
            // If you skip this line it'll default to the max amount of cards your mod has.
            // ONLY FOR CUSTOM CHARACTERS. Don't override the Ironclad/Defect/Silent - I already set those.
            // Keep in mind that's it's not actually "75" cards usally, as starter cards don't count.
            // (Silent and defect is 71, Ironclad is 72)

            loadArchetypes("yourModResources/localization/eng/ArchetypeAPIJsons/");
        }
```
The file path being the **directory** where you put all the json's, not any actual individual json file.

(the `/` at the end if important btw)

For a custom character, to make sure you didn't miss any cards, just search for this log:
`This character has cards not registered with archetype API. Those cards are: [x, y, z]`

5. You are done!

***

### "Commented" json. Uncommented verstion for copy-pasting added below.
```java
{
  "CHARACTER": "THE_SILENT", // The character enum for the class you're adding this archetype to.
  "NAME": "Cool Poison Expac",  // The name of the archetype as shown on the selection card.
  "ARCHETYPE_NAME": "Poison", // The name of the basegame archetype you are expanding. 
  // If making a brand new one, put your own unique name in here.
  // Other mods can put that name to expand *your* archetype too.
  // When rolled randomly, ones with the same names include each-other.
  // You can check the json names of the base classes in the resource fodler of this mod to find the correct names.
  // DO NOT ADD SINGLE TAG IF EXPANDING BASE-GAME ARCHETYPES. Just having the same name is enough.
  "CARD_TYPE": "SKILL", // The selection cards' type.
  "IMG": "myModResources/images/cards/Card.png", // The selection cards' image.
  //  if you wish to use basegame images, put, for exmaple, "green/skill/adrenaline",
  "TAGS": [
    "SINGLE" // The tags of this archetype. VERY IMPORTANT. All of them are detailed below as well as in the tag patch. 
  // DO NOT ADD SINGLE TAG IF EXPANDING BASE-GAME ARCHETYPES. Just having the same name is enough. This is just an exmaple of how to write them.
  ],
  "FEATURES": [ 
   // The selection card has a tooltip that shows a couple of card names (usually 3, 1 of each rarity). Add them here.
    "myModID:CardOfThisArchetype1",
    "myModID:CardOfThisArchetype3",
    "myModID:CardOfThisArchetype4",
  ],
  "CARD_IDS": [ // The ID's of your cards!
    "myModID:CardOfThisArchetype1",
    "myModID:CardOfThisArchetype2",
    "myModID:CardOfThisArchetype3",
    "myModID:CardOfThisArchetype4"
    .
    .
    .
  ]
}
```

### Uncommented Json
```
{
  "CHARACTER": "THE_SILENT",
  "NAME": "Cool Archetype",
  "ARCHETYPE_NAME": "Unique", 
  "CARD_TYPE": "SKILL",
  "IMG": "myModResources/images/cards/Card.png", 
  "TAGS": [
    "SINGLE"
  ],
  "FEATURES": [
    "myModID:CardOfThisArchetype1",
    "myModID:CardOfThisArchetype3",
    "myModID:CardOfThisArchetype4",
  ],
  "CARD_IDS": [
    "myModID:CardOfThisArchetype1",
    "myModID:CardOfThisArchetype2",
    "myModID:CardOfThisArchetype3",
    "myModID:CardOfThisArchetype4"
  ]
}
```
### Card Tags
```java
public class ArchetypeCardTags {
    // Though these are card tags, you don't actually put them on any card yourself. These are put in your jsons.

    @SpireEnum
    public static AbstractCard.CardTags BASIC; // IMPORTANT!!!
    // For custom characters, this is the tag for the pool of non-archetype cards,
    // or, cards you want always included.
    // THE ARCHETYPE TAGGED WITH THIS WILL *ALWAYS* BE ADDED TO THE CARDPOOL WHEN ROLLED RANDOMLY.
    // YOU MUST HAVE AT LEAST 1 ARCHETYPE CARD TAGGED WITH THIS FOR A CUSTOM CHARACTER!
    // This is also to make sure you load at least a minimal number of cards and for smoother playing.
    // If a player selects too little cards manually, card from here will be randomly chosen to fill the gaps.

    @SpireEnum
    public static AbstractCard.CardTags SINGLE; // IMPORTANT!!!
    // For single/core archetypes. Cards that add unique archetypes and nothing more.
    // KEEP IN MIND THAT IF THE PLAYER DOESN'T HAVE THE "CHOOSE ARCHETYPES ON RUN START" OPTION SELECTED,
    // ONLY CARDS TAGGED WITH THIS WILL BE IN THE RANDOM AUTO-SELECT POOL. TAG YOUR CARDS!
    // ALL BASEGAME ARCHETYPES ARE PRE-TAGGED. DO NOT ADD SINGLE TAG IF EXPANDING BASE-GAME ARCHETYPES.
    // Just having the same name is enough.

    // This is to prevent OPTIONS/MIXES from being randomly selected in place of an actual archetype:

    @SpireEnum
    public static AbstractCard.CardTags INCLUDE_SUPPORT;
    // If you are adding *new* orb archetypes, tag them with this. This API checks for this tag to know
    // whether or not it can add the "Orb Support" archetype to the pool.
    // That archetype would not be added if you don't roll any orbs.

    @SpireEnum
    public static AbstractCard.CardTags SUPPORT;
    // SUPPORT is excluded from the RNG selection pool unless a card with INCLUDE_SUPPORT is rolled as an archetype.
    // There are cards that support Defect Orbs but would be useless if the player has NO orbs in the game (Focus cards for example).
    // Of course, if you are making a custom character that uses MECHANIC and SUPPORT_MECHANIC - feel free to use these tags too.

    @SpireEnum
    public static AbstractCard.CardTags CUSTOM_MIX;
    // For exmaple, an option card that says "Poison + Discard" and adds a specific selection of only cards in those archetypes to a run.
    // Or maybe "Nothing but Claw and Double-tap.". Or "Strenght ironclad + Shiv silent".
    // This is for fun custom mixes of cards that should not show up when randomly drafting archetypes
    // but should show if players choose to select it.

    @SpireEnum
    public static AbstractCard.CardTags OPTION;
    // For a card that doesn't add an archetype to the pool itself, but perhaps edits it in some other way
    // For exmaple "Upgrade all poison cards if any" or something like that.

    // The latter 2 tags aren't currently utilized, but exist for future-proofing.

}
```