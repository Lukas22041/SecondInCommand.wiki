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



## Adding a new Aptitude

### CSV

Adding your own aptitudes requires a new file called ``SCAptitudes.csv`` under ``data/config/secondInCommand/``.  
I recommend downloading the mods own file, removing its content and using it as a template: [[Link]](https://github.com/Lukas22041/SecondInCommand/blob/main/data/config/secondInCommand/SCAptitudes.csv)

The CSV has different fields you need to fill out, those are:  
- **id**: The unique ID of the aptitude
- **name**: The display name of the aptitude
- **categories:** The categories an aptitude is part of, used for incompatibilities.
  - Categories can be added through ``SCCategories.csv`` 
  - As they are largely self explanatory, they are not explained here. 
- **spawnWeight**: Chance for this aptitude to spawn officers in cryopods and comm directory.
- **color**: The color used for the aptitude name, skill icon borders and a few other elements.
- **tags**: Field for specific string-based tags, comma seperated.
  - **startingOption**: Makes the aptitude appear in the unique bar event at the start of the game.
- **plugin**: The path towards a class that extends from ``SCBaseAptitudePlugin``

### Default Ranks

Every aptitude requires an entry in ``default_ranks.json`` in ``data/world/config/factions``.  
Once again you can use the file from the [mod itself as a template](https://github.com/Lukas22041/SecondInCommand/blob/main/data/world/factions/default_ranks.json), asuming you dont already have it in your mod.

The entry has to be under ``posts`` in the file, and the general format is like this:  
- "executive_officer_**AptitudeIDHere**": {"name":"Executive Officer (**AptitudeNameHere**)"}, 

### Plugin



## Adding a new Skill

## Adding Unique Officers