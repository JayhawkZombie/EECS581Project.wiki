
Battle Actor[] = array of 4 for allies
Battle Actor[] = array of 4 for enemies

When you call battle, you return an int run() which will hold the whole battle
Return conditions: 0 = failure, 1 = success, 2 = run away

turn 1() = good guy decisions are made by player
-int choice = int displaychoices();
-DisplayChoice() = displays the character options: 1) attack, 2) use skill, 3) wait, 4) run [sometimes run will be unavailable depending on game context]
-loop for choice 1,2,3,4:
-1 = BattleActor = SelectEnemy(enemy);
BattleActor.takeDamage();
turn 2() = access the bad guy's AI to determine his action

Queue Battle Queue<Battle Actor> = determines move order
