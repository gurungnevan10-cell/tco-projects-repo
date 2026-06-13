# tco-projects-repo
A repository of projects I'm making in The Coding Olympics 2026 on Khan Academy. During the Grand Finale challenge I will only be storing the parts of the project I have worked on, not the entire program.
/***
* a bird's-eye view survival game taking place in a burnt, barren volcano wasteland.
* for TCO
* gotta work, work, work, work!!!
* 
* @REQUIREMENTS_FOR_CHALLENGE_1 (remember these!!!) {
* Round 1
June 8 - June 22
Creative Theme

You could make a graphic about a dusty desert, or a dangerous jungle, or a disheveled sailor. You could make some many different types of game, from a battle one, to a escape the dungeon game, to a classic side scroller. Let your imagination run like danger is upon you!

Technical Theme

The technical theme is clean and commented code. We would like to see you use descriptive variable names and structure your code in such a way that makes it easy for anyone to read! *** REMEMBER THE TECHNICAL THEME ESPECIALLY
* 
* 
}
* 
* @TO_DO {
* (put a hashtag # by finished items)
* homescreen UI
* make drawings for volcanoes, terrain, player, coins, and enemies
* create inventory system
* battle system (turn-based)
* make at least 3 levels (Duneland, Inner Scorches, and Central Scorches)
* make lose screen and win screen
* shop UI
}
* 
* @CREDITS {
* none so far lol
* 
* 
}
* 
* 
* 
* 
* 
* 
* 
***/
// Global variables in the program

var player = {
    inventory: [], // Create an array for the inventory system
    health: 25, // The player's HP
    maxHealth: 25,
    attack: random(0, 5), // Randomized attack for the player, can change as they level up
    defense: random(0, 5), // When the player is attacked, subtract the damage they got by whatever random number this variable recieves
    weapon: "Dagger", // The weapon the player owns, increases attack. default weapon is the Dagger
    armor: "Brown Shirt", // Armor gives a player Defense
    level: 1, // When you level up, your stats increase
    xp: 0, // Make this variable the variable xpLimit to level up. XP can be acquired by defeating monsters or collecting coins
    xpLimit: 25 // The amount of XP a player needs to level up.
}; // An object to store the necessary variables that are in relation to the player

var enemies = {
    sandBeetle: {
        giveXpAmount: 5, // How much XP to give to the player once the enemy is dead
        attack: random(0, 5), // The amount of damage the enemy does to the player
        defense: random(0, 5), // How much defense the enemy has
        
        
    },
    
    
    
    
    
    
    
    
}; // Stores necessary objects and variables in relation to enemies

function drawPlayer() {} // The function to draw the player character. Their look can change as the player gets new armor

function levelSetup() {} // Function to define and create level arrays









