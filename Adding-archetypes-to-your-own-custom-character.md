This guide assumes you have already created at least a barely fucntional custom character or understand how they are created.

After you complete the basic setup in the home page:

In your character class, implement the `customCharacterArchetype` interface
```java
public class TheDefault extends CustomPlayer implements customCharacterArchetype
```
and implement the required methods:
```java
    public static CardGroup theDefaultArchetypeSelectionCards = new CardGroup(CardGroup.CardGroupType.UNSPECIFIED);
    public static in numberOfArchetypes;

    // . . . 

    CardGroup getArchetypeSelectionCardsPool(){    // Returns the CardGroup that will contain all the 
        return theDefaultArchetypeSelectionCards;  // archetype selection cards. 
    }

    int numberOfDefaultArchetypes(){    // Retuns the number of max archetypes to be loaded when 
         return numberOfArchetypes;     // archetypes are randomly selected.
    } 
}
```

Following that, go to the [Adding brand new archetypes to existing classes](https://github.com/Gremious/StS-ArchetypeAPI/wiki/Adding-brand-new-archetypes-to-existing-classes) page and follow that guide.
On the final step, instead of adding the archetype selection cards to the pre-existing card pools (i.e. `silentArchetypeSelectCards` or `ironcladArchetypeSelectCards`) add them to your character's one (the one you created in the step above i.e. `theDefaultArchetypeSelectionCards `)