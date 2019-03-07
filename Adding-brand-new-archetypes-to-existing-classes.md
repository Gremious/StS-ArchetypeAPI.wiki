#### Adding a new archetype:
Make your cards first! Then come back here and read through this.

Also, the cards you made will still also appear while playing normally, without ArchetypeAPI, if your mod's loaded. The API is an extension, not a necessity.


1. In your resources folder, make a new directory called APIJsons. In there create an archetype Json file with the ID's of your cards. It should look something like this:
```java
{
  "yourID:CoolSilent": { // While you can separate different Json objects in 1 file with ID's,
                         // the mod loads the *whole* file. So use different files for different archetypes.
    "NAME": "Cool", //The name of the archetype. This, like the ID, isn't actually used/displayed anywhere, 
                    //but is useful for keeping track of archetypes.
    "CARD_IDS": [
      "Blade Dance",        //These are the IDs of the cards that appear in your archetype
      "Cloak And Dagger",   //Don't worry about adding the same card in 2 different archetypes.
      "Infinite Blades",    //Duplicates are cleared before adding cards to the pool,
      "Accuracy",           //So if you have a card that fits in 2 places - add it in both.
      "Storm of Steel"
    ]
  }
}
}
```
IF YOU ARE ADDING MULTIPLE ARCHETYPES, MAKE A UNIQUE JSON FILE FOR EACH ONE! When your archetype is loaded, *Every* single card ID in the json is loaded, even if they are separated with different objects/ID's!

2. Create a new `archetypeAPI` package, and make a new archetype class that extends `abstractArchetype` inside of it. 

For that class, declare a new empty **public static** array list, and call super with it:
```java
public class CoolSilent extends abstractArchetype {
    public static ArrayList<String> coolSilentArchetypeFiles = new ArrayList<>();

    public CoolSilent() {
        super(coolSilentArchetypeFiles);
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
    public static final String EXTENDED_DESCRIPTION[] = cardStrings.EXTENDED_DESCRIPTION;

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
        ShivSilent shivSilent = new ShivSilent(); // Simply create a new instance of the archetype class you made in step 2.
    }

    @Override
    public String getTooltipName() {     // The Abstract archetype card sets a custom tooltip by default.
        return EXTENDED_DESCRIPTION[0];  // You can override that directly if you want multiple ones, or, 
    }                                    // or simply pass the name and description in these two methods.
                                         // You can also return null and it will set a default description.
    @Override
    public String getTooltipDesc() {
        return EXTENDED_DESCRIPTION[1];
    }
}
```
TAGS: For explanations as to how to tag your cards correctly (Very Important!) please check:

https://github.com/Gremious/StS-ArchetypeAPI/blob/master/ArchetypeAPI/src/main/java/archetypeAPI/patches/ArchetypeCardTags.java
      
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