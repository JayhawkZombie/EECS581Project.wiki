
* Battle Actor[]
    * array of 4 for allies
* Battle Actor[]
    * array of 4 for enemies

#run()
When you call battle, you return an int run() which will hold the whole battle
Return conditions:
* 0 = failure
* 1 = success
* 2 = run away

##turn 1(BattleActor Ally)
* Ally from an array of good guys
* good guy decisions are made by player here
* int choice = int displaychoices();
###DisplayChoice() = displays the character options:
* 1) attack
* 2) use skill
* 3) wait
* 4) run //sometimes run will be unavailable depending on game context
    * loop for choice 1,2,3,4:

+ if (choice == 1) //attack
   BattleActor = SelectEnemy(enemy);
   a.takeDamage(b.attackDamage); a = the enemy that's taking damage, b = ally's damage
   checkBattleStatus() = check victory conditions for the enemy and if the entire battle's over

+ if (choice == 2) //skill
   for (int = 0; i < skills.size(); i++)
       {check to see if skill can be used from the skillset of the allied class, if so, display}
   allow option to Execute() skill
   option to return

+ if (choice == 3) //wait
   pass turn, go to turn2()

+ if (choice == 4) //run
   check average of all Ally's level vs average of all Enemy's level
   if level difference is 5 where enemy > ally, 60% chance of leaving
   % of leaving on run = 10+10*(average level difference)

##turn 2()
access the bad guy's AI to determine his action

##Queue Battle Queue<Battle Actor>
determines move order
