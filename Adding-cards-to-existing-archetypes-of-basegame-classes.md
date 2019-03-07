If you want to add new cards to existing archetypes (for exmaple, more poison cards for the Silent):

After you complete the basic setup (home page of the wiki), simply add the path to the Json to the corresponding archetype arrayList in `receivePostInitialize()`, in your main mod file:

```java
  @Override
    public void receivePostInitialize() {
        // Load the Mod Badge
        // Create the Mod Menu 
        // Blah blah...
        // BaseMod.registerModBadge...

        if (Loader.isModLoaded("archetypeapi")) {
        basicSilentArchetypeFiles.add("yourModResources/localization/eng/APIJsons/theSilent/cool-basic-Silent-Archetype-Expansion.json");
        }
```

That's it!