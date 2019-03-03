Adding brand new archetypes to existing classes couldn't be easier!

#### Basic setup:
1. Download this mod, add it (via the pom.xml) to your projects

![](https://i.imgur.com/v1xOU4F.png) 

2. Add it as a Maven dependency.

#### Adding a new archetype:
Assuming you have already made your cards (if not, make them first, it's probably easier to do this in one go) you will need to do 4 (technically 3) things:

1. Create an archetype json file with the ID's of your card. Put this anywhere in your resources folder. It should look something like this:
```json
{
  "archetypeAPI:ShivSilent": {
    "NAME": "Shiv",
    "CARD_IDS": [
      "Blade Dance",
      "Cloak And Dagger",
      "Infinite Blades",
      "Accuracy",
      "Storm of Steel"
    ]
  }
}
```
IF YOU ARE ADDING MULTIPLE ARCHETYPES, MAKE A UNIQUE JSON FILE FOR EACH ONE! When your archetype is loaded, *Every* single card ID in the json is loaded, even if they are separated with different objects/ID's!

2. Create an archetype class that extends `abstractArchetype`. All you need to provide it is the Json file, and call super with it:
```java
public class shivSilent extends abstractArchetype {
    private static String archetypeFile = "archetypeAPIResources/localization/eng/archetypes/theSilent/shiv-Silent-Archetype.json";

    public shivSilent() {
        super(archetypeFile);
    }
}
```

3. You will need to create a selection card. This is for when your archetypes aren't automatically selected, but instead, the players chooses which ones to play with themselves.
To do this, create a class that extends `AbstractArchetypeCard`. It should look something like this:
```java

public class ShivSilentArchetypeSelectCard extends AbstractArchetypeCard {
    // == Basic String/Type Declaration ==
    
    public static final String ID = "archetypeAPI:ShivSilentArchetypeSelectCard";
    public static final String IMG = "archetypeAPIResources/images/cards/shiv.png";
    private static final CardStrings cardStrings = CardCrawlGame.languagePack.getCardStrings(ID);
    public static final String NAME = cardStrings.NAME;
    public static final String DESCRIPTION = cardStrings.DESCRIPTION;

    private static final UIStrings uiStrings = CardCrawlGame.languagePack.getUIString("archetypeAPI:Flavor");
    public static final String FLAVOR_STRINGS[] = uiStrings.TEXT;

    public static final CardColor COLOR = CardColor.GREEN;
    public static final CardType TYPE = CardType.ATTACK;
    
    // ==/ Basic String/Type Declaration /==

    public ShivSilentArchetypeSelectCard() {
        super(ID, NAME, IMG, DESCRIPTION, TYPE, COLOR);
        if (Loader.isModLoaded("archetypeapi")) { // Make sure to check for the API before adding a tag from it
             tags.add(SINGLE); // Explanation of tags is just below
        }
    }

    @Override
    public void archetypeEffect() { // This is the important necessary bit that adds your archetype.
        shivSilent shivSilent = new shivSilent(); // Simply create a new instance of the archetype class you made in step 2.
    }


    @Override
    public List<TooltipInfo> getCustomTooltips() { // I like to add custom tooltips on cards to show some of the cards
        List<TooltipInfo> tips = new ArrayList<>(); // that will be added to the pool.
        tips.add(new TooltipInfo(FLAVOR_STRINGS[0], FLAVOR_STRINGS[4]));
        return tips;
    }

}
```
TAGS: 
```java
 public static AbstractCard.CardTags BASIC;
    // For custom characters, tag the archetype selection card of the non-archetype cards/cards you want always included with this.
    // THE ARCHETYPE TAGGED WITH THIS WILL *ALWAYS* BE ADDED TO THE CARDPOOL WHEN ROLLED RANDOMLY.
    // This is also to make sure you load at least a minimal number of cards. So make sure that pool adds at least 1 of each type and rarity.

    public static AbstractCard.CardTags SINGLE;
    // For single/core archetypes. Cards that say "poison" and only add the poison archetype and nothing more.
    // KEEP IN MIND THAT IF THE PLAYER DOESN'T HAVE THE "CHOOSE ARCHETYPES ON RUN START" OPTION SELECTED,
    // ONLY CARDS TAGGED WITH THIS WILL BE IN THE RANDOM AUTO-SELECT POOL. TAG UR CARDS!
    // This is to prevent the following 2 groups from being randomly selected in place of an actual archetype:

    public static AbstractCard.CardTags CUSTOM_MIX;
    // For exmaple, an option card that says "Poison + Discard" and adds only cards in those archetypes to a run.

    public static AbstractCard.CardTags OPTION;
    // For a card that doesn't add an archetype to the pool itself, but perhaps edits it in some other way
    // For exmaple "Upgrade all poison cards if any" or something like that.
```

The latter 2 tags aren't currently utilized, but exist for future-proofing.

4. Finally, add your archetype selection cards!
Don't load this card with Basemod.AddCard (it shouldn't really be in the card library).
Instead, go to your main mod file and in `receivePostInitialize()` add your selection card to the appropriate pool:
```java
        if (Loader.isModLoaded("archetypeapi")) {
            abstractArchetype.silentArchetypeSelectCards.addToTop(new BasicSilentArchetypeSelectCard().makeCopy());
            abstractArchetype.ironcladArchetypeSelectCards.addToTop(new BasicSilentArchetypeSelectCard().makeCopy());
            abstractArchetype.defectArchetypeSelectCards.addToTop(new BasicSilentArchetypeSelectCard().makeCopy());
        }
```

You are done! You should be able to see and select your archetype, or roll it from a random one so long as you tagged the card correctly!