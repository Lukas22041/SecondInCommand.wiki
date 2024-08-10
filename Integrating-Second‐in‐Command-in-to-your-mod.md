This is a short guide on how to implement new aptitudes and skills.

## Foreword

Second-in-Commands configuration allows for the addition of new aptitudes and skills.  
New aptitudes can be made to spawn on comm-links and spawn on cryopods.  
They can be also be made to spawn on NPC fleets, or even made exclusive to them.  

## Method Documentation

New Content for SiC is mostly made with the help of the [SCBaseAptitudePlugin](https://github.com/Lukas22041/SecondInCommand/blob/main/src/second_in_command/specs/SCBaseAptitudePlugin.java) and [SCBaseSkillPlugin](https://github.com/Lukas22041/SecondInCommand/blob/main/src/second_in_command/specs/SCBaseSkillPlugin.java) classes.  
All skills and aptitudes need to extend from them.   
Due to that, i recommend opening both of those links, as most methods of their classes have atleast some documentation there. 


## Adding Unique Officers to the fleet