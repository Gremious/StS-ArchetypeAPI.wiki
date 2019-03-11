This guide assumes you have already created at least a barely fucntional custom character or understand how they are created.

Keep in mind that **currently**, setting up custom archetypes for a custom character requires a **Hard MTS Dependency** as it expects you to implement an interface from the API. This will be removed in the future.

After you complete the basic setup in the home page:

1. Create a new `archetypeAPI` package, and make a new archetype class that extends `abstractArchetype` inside of it. 
For that class, declare a new empty **public static** array list, and call super with it:
```java
public class CoolArchetype extends abstractArchetype {
    public static ArrayList<String> coolModdedCharArchetypeFiles = new ArrayList<>();

    public CoolArchetype() {
        super(coolModdedCharArchetypeFiles );
    }
}
```

2. You will need to create a selection card for this archetype. 
To do this, create a card class that extends `AbstractArchetypeCard`. It should look something like this:
```java

public class CoolModdedCharArchetypeSelectioCard extends AbstractArchetypeCard {
    // == Basic String/Type Declaration ==
    
    public static final String ID = "myModID:coolModdedCharArchetypeSelectioCard";
    public static final String IMG = "archetypeAPIResources/images/cards/YourImage.png";
    private static final CardStrings cardStrings = CardCrawlGame.languagePack.getCardStrings(ID);
    public static final String NAME = cardStrings.NAME;
    public static final String DESCRIPTION = cardStrings.DESCRIPTION;
    public static final String[] EXTENDED_DESCRIPTION = cardStrings.EXTENDED_DESCRIPTION;

    public static final CardColor COLOR = // Your Character Card Color;
    public static final CardType TYPE = CardType.ATTACK;
    
    // ==/ Basic String/Type Declaration /==

    public CoolModdedCharArchetypeSelectioCard() {
        super(ID, NAME, IMG, DESCRIPTION, TYPE, COLOR);
        if (Loader.isModLoaded("archetypeapi")) { // Make sure to check for the API before adding a tag from it
             tags.add(SINGLE); // Explanation of tags is just below
        }
    }

    @Override
    public void archetypeEffect() { // This is the important necessary bit that adds your archetype.
        CoolArchetype coolArchetype = new CoolArchetype (); // Simply create a new instance of the archetype class you made in step 1.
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
TAGS: For explanations as to how to tag your cards correctly (Very Important!) please check the `StS-ArchetypeAPI/src/main/java/archetypeAPI/patches/ArchetypeCardTags.java` file!!
      
The latter 2 tags aren't currently utilized, but exist for future-proofing.

YOU NEED TO HAVE AT LEAST 1 CARD TAGGED BASIC (i.e. non-archetype/default cards)!

3. In your character class, implement the `customCharacterArchetype` interface
```java
public class TheDefault extends CustomPlayer implements customCharacterArchetype
```
and implement the required methods:
```java
    public static CardGroup theDefaultArchetypeSelectionCards = new CardGroup(CardGroup.CardGroupType.UNSPECIFIED);

    public static int numberOfArchetypes;

    // . . . 

    CardGroup getArchetypeSelectionCardsPool(){    // Returns the CardGroup that will contain all the 
        return theDefaultArchetypeSelectionCards;  // archetype selection cards. 
    }

    int numberOfDefaultArchetypes(){    // Retuns the number of max archetypes to be loaded when 
         return numberOfArchetypes;     // archetypes are randomly selected.
    } 
}
```
4. Finally, add your archetype selection cards!
Don't load this card with Basemod.AddCard (it shouldn't really be in the card library).
Instead, go to your main mod file and in `receivePostInitialize()` add your selection card to the appropriate pool:
```java
        if (Loader.isModLoaded("archetypeapi")) {
        
        coolModdedCharArchetypeFiles.add("yourModResources/localization/eng/APIJsons/theSilent/cool-basic-Silent-Archetype-Expansion.json");
    // First, we need to add the card list json to that empty array of card lists from step 1.

            // Secondly, we need to add our selection card to the appropriate pool of selection cards.
            CustomPlayer.theDefaultArchetypeSelectionCards.addToTop(new CoolModdedCharArchetypeSelectioCard().makeCopy());
        }
```

You are done! You should be able to see and select your archetype, or roll it from a random one so long as you tagged the card correctly!