This is a short guide on how to implement new aptitudes and skills.

## Foreword

Second-in-Commands configuration allows for the addition of new aptitudes and skills.  
New aptitudes can be made to spawn on comm-links and spawn on cryopods.  
They can be also be made to spawn on NPC fleets, or even made exclusive to them.  

The integration can be done while keeping the mod entirely as an optional-dependency.  
This guide is written with the assumption of the reader knowing the basics of starsector modding.  

If you have any questions, ask them on my [Discord Server](https://discord.gg/wgDCgS7PF3).  

## Code Documentation

New Content for SiC is mostly made with the help of the [SCBaseAptitudePlugin](https://github.com/Lukas22041/SecondInCommand/blob/main/src/second_in_command/specs/SCBaseAptitudePlugin.java) and [SCBaseSkillPlugin](https://github.com/Lukas22041/SecondInCommand/blob/main/src/second_in_command/specs/SCBaseSkillPlugin.java) classes.  
I recommend opening both of those links, as most methods of their classes have atleast some documentation there. 

## Design

New aptitudes should try to stay within the same design concept as the base mod when possible.  
- Aptitudes should generaly have around **10** skills, at most **11**.  
- Aptitudes tend to to be more fun and versatile if they focus on more than **1** concept, but single concept aptitudes are fine.
- Aptitudes should avoid being useful for stacking the same stat, use **incompatibility** if it overlaps with another aptitude.
- Logistical aptitudes should be in the ``Logistical`` Category
- Colony buffs should be avoided.
- Permanent Changes should be avoided, and un-done on un-assignment if added anyways.
- Flagship specific skills should be avoided, or kept low in numbers.
- Unique XOs should not be stronger than normal ones, instead think of ways on how they could further synergise with the rest of the system.
- Unique XOs are prefered over additional basic ones. Multiple mods adding XOs that can be found on any comm directory may become overwhelming for users.
- An Aptitude should be fun to use with loads of different ships, not just ships from one specific faction. 

## Adding a new Aptitude

### Aptitudes CSV

Adding your own aptitudes requires a new file called ``SCAptitudes.csv`` under ``data/config/secondInCommand/``.  
I recommend downloading the mods own file, removing its content and using it as a template: [[Link]](https://github.com/Lukas22041/SecondInCommand/blob/main/data/config/secondInCommand/SCAptitudes.csv)

The CSV has different fields you need to fill out, those are:  
- **id**: The unique ID of the aptitude.
- **name**: The display name of the aptitude.
- **categories:** The categories an aptitude is part of, used for incompatibilities.
  - Categories can be added through ``SCCategories.csv``. 
  - As they are largely self explanatory, they are not explained here. 
- **spawnWeight**: Chance for this aptitude to spawn officers in cryopods and comm directory.
- **color**: The color used for the aptitude name, skill icon borders and a few other elements.
- **tags**: Field for specific string-based tags, comma seperated.
  - **startingOption**: Makes the aptitude appear in the unique bar event at the start of the game.
- **plugin**: The path towards a class that extends from ``SCBaseAptitudePlugin``

### Default Ranks

Every aptitude requires an entry in ``default_ranks.json`` in ``data/world/factions``.  
Once again you can use the file from the [mod itself as a template](https://github.com/Lukas22041/SecondInCommand/blob/main/data/world/factions/default_ranks.json), asuming you dont already have it in your mod.

The entry has to be under ``posts`` in the file, and the general format is like this:  
- "executive_officer_**AptitudeIDHere**": {"name":"Executive Officer (**AptitudeNameHere**)"}, 

### Aptitude Plugin

For the plugin you require a class that **extends** the [SCBaseAptitudePlugin](https://github.com/Lukas22041/SecondInCommand/blob/main/src/second_in_command/specs/SCBaseAptitudePlugin.java) class.  
Below you can find the most basic implementation of an aptitude you could make. 

```java
    //The ID of the skill that is always active
    @Override
    public String getOriginSkillId() {
        return "example_skill1";
    }

    //Determines which skills are added and how they are sectioned off in the UI
    @Override
    public void createSections() {

        //Parameters:
        // - canChooseMultiple: Can only one skill be selected from this section?
        // - requiredPreviousSkills: How many skills in previous sections are required for accessing this one?
        // - soundId what skill is played when clicking on skills from this section?
        SCAptitudeSection section1 = new SCAptitudeSection(true, 0, "leadership1");
        section1.addSkill("example_skill2");
        section1.addSkill("example_skill3");
        section1.addSkill("example_skill4");
        section1.addSkill("example_skill5");
        section1.addSkill("example_skill6");
        addSection(section1); // Finalize the section by adding it.

        SCAptitudeSection section2 = new SCAptitudeSection(true, 2, "leadership2");
        section2.addSkill("example_skill7");
        section2.addSkill("example_skill8");
        addSection(section2);

        SCAptitudeSection section3 = new SCAptitudeSection(false, 4, "leadership3");
        section3.addSkill("example_skill9");
        section3.addSkill("example_skill10");
        addSection(section3);

    }

    //Chance for the aptitude to appear on NPC fleets.
    //Lower value is rarer, higher is more common.
    //Should be around 1 on average.
    @Override
    public Float getNPCFleetSpawnWeight(SCData data, CampaignFleetAPI fleet) {
        return 1f;
    }
}
```

With all three of those done, the aptitude itself should be working. 
Make sure to replace the skill ids are you finish them. 

## Adding a new Skill

### Skills CSV

Adding your own aptitudes requires a new file called ``SCSkills.csv`` under ``data/config/secondInCommand/``.  
As with aptitudes i recommend downloading the mods own file, removing its content and using it as a template: [[Link]](https://github.com/Lukas22041/SecondInCommand/blob/main/data/config/secondInCommand/SCSkills.csv)

The CSV has different fields you need to fill out, those are:  
- **id**: The unique ID of the aptitude.
- **name**: The display name of the aptitude.
- **iconPath**: The path to the icon to be displayed.
- **npcSpawnWeight**: Chance for the fleet to be added on NPCs, can be overwriten in the plugin.
- **plugin**: The path towards a class that extends from ``SCBaseSkillPlugin``

### Skill Plugin

The plugin require a class that **extends** the [SCBaseSkillPlugin](https://github.com/Lukas22041/SecondInCommand/blob/main/src/second_in_command/specs/SCBaseSkillPlugin.java) class.  

A skills plugin functions very similarly to how hullmods do, so if you already made some before, you should feel the process to be rather familiar.  
Notably, the same as hullmods, **you should not create class-scope variables** in a skills plugin. For more complex combat effects, you may want to delegate towards an **AdvanceableListener**.

The methods available mostly share the same name as those used in **BaseHullmodPlugins**.
You can find a very simple example skill below. 

```java
public class ExampleSkill extends SCBaseSkillPlugin {
    @Override
    public String getAffectsString() {
        return "all ships in the fleet";
    }

    @Override
    public void addTooltip(SCData data, TooltipMakerAPI tooltip) {
        tooltip.addPara("Increases all ships combat readiness by 15%%", 0f, Misc.getHighlightColor(), Misc.getHighlightColor());
    }

    @Override
    public void applyEffectsBeforeShipCreation(SCData data, MutableShipStatsAPI stats, ShipVariantAPI variant, ShipAPI.HullSize hullSize, String id) {
        stats.getMaxCombatReadiness().modifyFlat(id, 0.15f);
    }
}

```

## The SCData class

This class exists for every fleet, both the players and all NPCs have one.  
It contains all relevant SiC data for that specific fleet in it, which officers are active, and information about the fleet itself.  

Within the Skill Plugin, most methods provide it through the "data" variable.  
You can however also get it through ``SCUtils.getFleetData()`` or ``SCUtils.getPlayerData()``.  

Importantly the class contains variables for determining if a fleet is a player one or an NPC one.  
It also lets you know which fleet the skill is being executed on.  

## Adding Unique Officers

If you want to create an aptitude that is only available through a unique officer, you have to follow a few steps.  

First off, you want to give the aptitude a ``spawnWeight`` of ``0`` in the ``SCAptitudes.csv``.  
In the aptitudes plugin, you also want to return a ``0f`` out of the ``getNPCFleetSpawnWeight`` method.  
Doing so prevents officers with this aptitude from generating normally.

Next up, you want to create the officer and add it to the fleet.
If you want to keep this mod as an optional dependency, make sure to only do this in a class that is only executed if the mod is loaded. 
You can use this code for checking it: ``Global.getSettings().getModManager().isModEnabled("second_in_command");``

The code below now shows how you can add the officer to a fleet.

```java
//Create a new Vanilla Person, or use one you already have.
PersonAPI person = Global.getFactory().createPerson();
person.setName(new FullName("Test", "Person", FullName.Gender.ANY));

//Create the SiC officer by providing it with the person we created, and giving them the ID of the aptitude they should have.
SCOfficer execOfficer = new SCOfficer(person, "aptitudeIDHere");

//In case you are assigning this officer to another fleet than the player, you want to provide them with skills unlocked by default.
//execOfficer.addSkill("exampleSkillIDHere");

//Get the SiC Data for the playerfleet.
//If your adding an officer to an opposing fleet, use SCUtils.getFleetData(CampaignFleetAPI_Here);
SCData data = SCUtils.getPlayerData();

data.addOfficerToFleet(execOfficer); //Adds the officer to the fleet.
data.setOfficerInEmptySlotIfAvailable(execOfficer); //Automaticly sets them in an empty slot if one is available.
//data.setOfficerInSlot(0, execOfficer); //If placed on another fleet, set Officer in to a slot 0, 1 or 2.
```

## Debug
You can press F3 in the campaign to open the Lunalib debug options. Under the snippet tab you can find in cheats for spawning in officers and giving them XP.

