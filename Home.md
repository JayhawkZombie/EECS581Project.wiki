Welcome to the EECS581Project wiki!  

#**Urgent Notice** [here](https://github.com/JayhawkZombie/EECS581Project/wiki/Urgent-Notices).  Please take note.  Notice of impending code deprecation.

![SFEngine](https://github.com/JayhawkZombie/EECS581Project/blob/master/SFEngine/Samples/Logos/SFEngineLogo_Dark_Flame_Analogized.png)

Right now our focus is keeping the programming team all on the same page, but we hope in the future to have a wiki dedicated to our fans so they don't have to make their own!   
---  
**SFEngine does multi-threaded resource pooling** ~~Currently, SFML does not have a released version that supports asynchronously loading assets.  SFML's pending 2.4.1 release should contain the feature that allows this.  Until this, SFEngine will use SMFL built straight off their most recent stable repo state.  Compiled files for this are available here~~  
As of SFML version 2.4.1, the internal OpenGL contexts for textures is no longer used in SFML (added in [this commit](https://github.com/SFML/SFML/commit/39208efb55dc7d94bb3fc7b393d34115a88924bb)).  As such, no custom build off the master branch of SFML's code is necessary.  The most recent version (2.4.1 as of this writing) is sufficient, and will contain bug fixes not present in the previously used code.  A pre-built version of SFML 2.4.1 for Visual Studio 2015 is available [here](https://www.dropbox.com/s/6gwgmbxgt21wxgd/WINDOWS_2_4_1.zip?dl=0). Instructions for integrating it are avaliable [here](https://github.com/JayhawkZombie/EECS581Project/wiki/Installing-&-Running-The-Engine)   
---  
##**Important wiki additions**  
[Encoding/Decoding Objects](https://github.com/JayhawkZombie/EECS581Project/wiki/Object-Encoding-&-Decoding)  
[Object File Formats](https://github.com/JayhawkZombie/EECS581Project/wiki/Object-File-Format)  
 
# Engine  
[Requirements](https://github.com/JayhawkZombie/EECS581Project/wiki/Engine-Requirements)   
[Using SFML](https://github.com/JayhawkZombie/EECS581Project/wiki/Using-SFML)   
[Using/Running The Engine](https://github.com/JayhawkZombie/EECS581Project/wiki/Installing-&-Running-The-Engine)  
##Base Classes  
* [BaseEngineInterface](https://github.com/JayhawkZombie/EECS581Project/wiki/BaseEngineInterface)  
* [BaseUIElement](https://github.com/JayhawkZombie/EECS581Project/wiki/BaseUIElement)  

##Event Handling  
* [EventHandler](https://github.com/JayhawkZombie/EECS581Project/wiki/EventHandler)  

##Rendering  
* [Rendering](https://github.com/JayhawkZombie/EECS581Project/wiki/Rendering)  
* [Lighting](https://github.com/JayhawkZombie/EECS581Project/wiki/Lighting-System)  

##Resource Management  
* [Resource Manager](https://github.com/JayhawkZombie/EECS581Project/wiki/Resource-Manager)  

##Game Loop
* [Main Game Loop](https://github.com/JayhawkZombie/EECS581Project/wiki/Main-Game-Loop)  

##UI    
* [ClickButton](https://github.com/JayhawkZombie/EECS581Project/wiki/ClickButton)


***

# Game Mechanics

##Fight Classes
* [Battle](https://github.com/JayhawkZombie/EECS581Project/wiki/Battle)
* [FightActor](https://github.com/JayhawkZombie/EECS581Project/wiki/FightActor)
* [Damage](https://github.com/JayhawkZombie/EECS581Project/wiki/Damage)
* [Skill](https://github.com/JayhawkZombie/EECS581Project/wiki/Skill)

##Character Classes
* [RPGActor](https://github.com/JayhawkZombie/EECS581Project/wiki/RPGActor)
* [HumanActor](https://github.com/JayhawkZombie/EECS581Project/wiki/HumanActor)
  * [MainCharacter](https://github.com/JayhawkZombie/EECS581Project/wiki/MainCharacter)
  * [Companion](https://github.com/JayhawkZombie/EECS581Project/wiki/Companion)
  * [HumanEnemy](https://github.com/JayhawkZombie/EECS581Project/wiki/HumanEnemy)
* [Party](https://github.com/JayhawkZombie/EECS581Project/wiki/Party): Contains 4 FightActors
* [Conversation](https://github.com/JayhawkZombie/EECS581Project/wiki/Conversation)

##Item Classes
* [Item](https://github.com/JayhawkZombie/EECS581Project/wiki/Item)
  * [Weapon](https://github.com/JayhawkZombie/EECS581Project/wiki/Weapon)
  * [Armor](https://github.com/JayhawkZombie/EECS581Project/wiki/Weapon)
  * [Useable](https://github.com/JayhawkZombie/EECS581Project/wiki/Weapon)
  * [QuestItem](https://github.com/JayhawkZombie/EECS581Project/wiki/QuestItem) : Dead link to be implemented later
* [Shop](https://github.com/JayhawkZombie/EECS581Project/wiki/Shop)

##Monster Classes
* [Monster](https://github.com/JayhawkZombie/EECS581Project/wiki/Monster)
* [MonserType](https://github.com/JayhawkZombie/EECS581Project/wiki/MonsterType)

##Travel Classes
* [Terrain](https://github.com/JayhawkZombie/EECS581Project/wiki/Terrain)
* [Map](https://github.com/JayhawkZombie/EECS581Project/wiki/Map)

***
#Game Assets
* [Characters](https://github.com/JayhawkZombie/EECS581Project/wiki/CharacterAssets)
* [Items](https://github.com/JayhawkZombie/EECS581Project/wiki/ItemAssets)
* [Monsters](https://github.com/JayhawkZombie/EECS581Project/wiki/MonsterAssets)
* [Locations](https://github.com/JayhawkZombie/EECS581Project/wiki/LocationAssets)
