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

##JavaVersion
The old [Java Version](https://github.com/austinBailey5624/MonsterMaster/blob/master/MonsterMaster/src/ver0/Monster.java) Didn't do much and had a lot of extra stuff that wasn't used, but feel free to look at it if you are lost!