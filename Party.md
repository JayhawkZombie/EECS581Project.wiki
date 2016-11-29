#Derives From
Doesn't derive from anything
#Dependencies
* BattleActor // m_content contains 4 fightActors
* RPGItem    // m_inventory need the size of items to initialize

#Member Variables
* FightActor[4] m_allies
  * This holds the people/monsters in the party
* Item[sizeof(Item)] m_inventory
  * This holds the items the people are carrying
* Int m_gold
  * amount of money attributed to the party, used in the shop
#Functions

## DisplayStatus()
This displays the status of the four characters
* Current vs Max HP
* Current vs Max MP
* Skillset
* Statuses
* Current Experience- exp to next level

## DisplayInventory()
* This displays the inventory of the party and which character is equipping which item
* Also allows for equipping new items

## Equip{item}
* Tries to equip an item on an actor if they are the right type
* Don't let a monster equip an item - no broadswords for pikachu

# Corresponding Java version
-none, all java work assumed one main character

# Future Plans
None right now