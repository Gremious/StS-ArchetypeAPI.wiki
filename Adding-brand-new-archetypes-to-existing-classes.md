#### Adding a new archetype:
Complete the basic setup from the homepage, then:

1. Create a new `archetypeAPI` package, and make a new archetype class that extends `abstractArchetype` inside of it. 

For that class, declare a new empty **public static** array list, and call super with it:
```java
public class CoolSilent extends abstractArchetype {
    public static ArrayList<String> coolSilentArchetypeFiles = new ArrayList<>();

    public CoolSilent() {
        super(coolSilentArchetypeFiles);
    }
}
```

2. You will need to create a selection card. 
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
        CoolSilent coolSilent = new CoolSilent(); // Simply create a new instance of the archetype class you made in step 1.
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

3. Finally, add your archetype selection cards!
Don't load this card with Basemod.AddCard (it shouldn't really be in the card library).
Instead, go to your main mod file and in `receivePostInitialize()` add your selection card to the appropriate pool:
```java
        if (Loader.isModLoaded("archetypeapi")) {
        
        coolSilentArchetypeFiles.add("yourModResources/localization/eng/APIJsons/theSilent/cool-basic-Silent-Archetype-Expansion.json"); // First, we need to add the card list json to that empty array of card lists from step 1.

            // Secondly, we need to add our selection card to the appropriate pool of selection cards.
            abstractArchetype.silentArchetypeSelectCards.addToTop(new CoolSilentArchetypeSelectCard().makeCopy());
            abstractArchetype.ironcladArchetypeSelectCards.addToTop(new CoolIroncladArchetypeSelectCard().makeCopy());
            abstractArchetype.defectArchetypeSelectCards.addToTop(new CoolDefectArchetypeSelectCard().makeCopy());
        }
```

You are done! You should be able to see and select your archetype, or roll it from a random one so long as you tagged the card correctly!