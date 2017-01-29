##Abstract
The monster class handles all methods corresponding to the monster itself - regardless of what type it is

##Extends
[FightActor](https://github.com/JayhawkZombie/EECS581Project/wiki/FightActor)

##Dependencies
* [MonsterType](https://github.com/JayhawkZombie/EECS581Project/wiki/MonsterType)

##Member Variables
* int m_generation;
* Monster m_mother;
* Monster m_father;
* std::string m_name;
* MonsterType m_type;
* Element m_secondary;
* int m_physicalAttacks;
* int m_magicalAttacks;

##Functions
* getters and setters
* constructors
* Taking care of virtual methods from inheriting classes

##Design principles
Design principles are there to guide the development of the class

###Battle Principle 1: 4-hit rule for low levels
All other things being equal, at level x, 1<=x<=5, a level x monster should kill another level x monster in four hits

###Battle Principle 2: 3-hit rule for low-level advantage
All other things being equal, A level y=x+1 should kill a level x in three hits

###Battle Principle 3: 8-hit rule for high-level, same physical-magical ratio
All other things being equal, at level z, z>5 (stage 2 and higher monsters), a monster should kill a fellow level z monster in 8 hits if they have the same physical-magical association (physical vs physical or balanced vs balanced or magical vs magical)

###Battle Principle 4: 6-hit rule for high-level, same ration
All other things being equal, at level m=z+1, a monster should kill a fellow level z monster in 6 hits if they have the same physical-magical association.

###Battle Principle 5: Elemental Dominance outweighs tempo advantage
All other things being equal, even with a tempo disadvantage, an elementally-dominant monster should win an equally-leveled matchup

###Leveling Principle 1: Monsters Level Faster
Monsters level 25% faster than humans to balance level cap

###Leveling Principle 2: Monsters will have a level cap of generation*10

###Leveling Principle 3: Monsters will evolve into new Types at levels 5 (to adolescent), 15(to adult) and 25(to elder)

###Leveling Principle 4: When choosing a new type, the Monsters P/M ratio will be taken into account, if possible

###Leveling Principle 5: 
fifty percent of the leveling for health and magic will be based on P/M ratio, Physical favo

##JavaVersion
The old [Java Version](https://github.com/austinBailey5624/MonsterMaster/blob/master/MonsterMaster/src/ver0/Monster.java) Didn't do much and had a lot of extra stuff that wasn't used, but feel free to look at it if you are lost!