If you want to add new cards to existing archetypes:

After you complete the basic setup (home page of the wiki), simply add the path to the Json location to the corresponding archetype array in `receivePostInitialize()` in your main mod file:

```java
  @Override
    public void receivePostInitialize() {
        // Load the Mod Badge
        // Create the Mod Menu 
        // Blah blah...
        // BaseMod.registerModBadge...

        basicSilentArchetypeFiles.add("archetypeAPIResources/localization/eng/archetypes/theSilent/basic-Silent-Archetype.json");
```

That's it!