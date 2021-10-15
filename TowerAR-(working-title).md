##### Table of Contents  
[Executive Summary](#executive_summary)  
[Project Parameters](#project_parameters)  
[Gameplay Overview](#gameplay_overview)  

<a name="executive_summary"/>

# Executive Summary 

## Mission Statement
Make a fun AR Tower Defense That has its own unique features and gameplay. This game is made for having fun with the variety of the ways you can pass through each level and all the possibilities that players will have with given Items and units and in addition to that players will have a storyline and unlockable levels that will make the gaming experience more fun.

## High Concept
Monsters started attacking your home village out of nowhere, and you are a wizard who has been preparing for that day almost all your life and now that time has come, you are going to need to go to deep sleep and protect your village with your astral projection. Put troops and units alongside the path to your shrine, Give them items to improve their stats and skills to protect you and your village more efficiently from the monsters that are crawling out of the portal and corrupting your lands. The more your village sees monsters getting defeated the more they will have faith in you and the more you can protect them and yourself.

## Unique Selling Points
* AR Game from Mobile devices.
* The game is made for people from age 5 and more
* The game requires some space to play and requires lots of movement to keep up with waves of monsters.
* Tower Defense with a mixture of roguelike features such as Items distribution, Strategy thinking, resource management.

<a name="project_parameters"/>

# Project Parameters
## Constraints

Project duration: 28/09/2021 - 19/11/2021 (7 Weeks)

Beta due: 29/10/21

Engine: Unity 3D 2020.3.19f1

Target Platforms: AR Core Supported Android Devices API Level 24+

Primary Programming Language: C#

Team Size: 2 Total, 2 programmers/artists

Project Methodology: Agile

Budget: $0

Software Supported:
* Unity 3D
* Trello
* Google Docs/Sheets
* Clip Studio
* Paint.net
* Maya 3D
* Microsoft Visual Studio
* Github Desktop

## Target Audience
* 5+
* Tower Defense lovers
* Roguelike lovers

The game is kid-friendly and it’s not restricted from allowing adults to play this game too, making it available for a wider range of audiences. This game will be mostly for people that like having their way to play without having any restrictions to the mechanics or features.


<a name="gameplay_overview"/>

# Gameplay Overview
## 3.1 Core Tower Defense
Gain faith to refresh your tower selection and more instant spells to keep defending your village.

## Towers
* Archer towers: a ranged unit that does that has low cost and medium damage.
* War mage towers: a ranged unit that has a higher price but has higher damage.
* Alchemist towers: a close-ranged unit that splashes gooey substance to slow enemies down.
* Spear-Bears Barracks: a barrack that Is placed near the road and will produce MAX of 3 Spear-Bears that will stand in the way of units and will block the path from going any further. They have medium HP that allows them to protect enemies as long as they can stand on the path.

## Upgrades/items
* Critical Rate: adds 15% to the Critical rate of the unit. (smart stacking)
* Critical Damage: adds 20% to the Critical Damage. (normal stacking)
* Slowing down the enemy: slows down the enemy by 7% of its original movement speed. (smart stacking)
* (rare) Poisoning the enemy: slows down the enemy by 5% (smart stacking) and inflicts 5 Damage per second (normal stacking) for 3 seconds (no stacking). The effect is stackable and the duration is independent of each shot.
* Stun: gives the ability to stun enemies with a chance of 15% (smart stacking) and inflicting additional 7 damage (normal stacking) and stunning the enemy for 0.7 seconds (no stacking).
* Smart stacking: (1 - 1 ( 1 + Percent * amount of items ))

## Enemies
* Base enemies: weak and rapidly producing enemy type.
* Tanky enemies: beefy enemies with more HP but not that much more damage, slowly producing enemy type.
* Flying enemies: small HP but fast and hovering enemies that Can fly and avoid any Units or towers in order to get to you.
* Fast enemies: medium HP units with quick movement speed and bigger damage.

## Village
* The village is your source of faith. The amount of faith gained from defeating enemies is proportional to the size and quality of your village. Some can influence the kinds of cards drawn. They are vulnerable to attacks from enemies so must be protected by towers.
* Shrine - This is where the player resides and is the most important building in the village. If this is destroyed, the game is over. It provides the base faith per enemy value. It also attracts the most enemies.
* Houses - a village building that adds to the faith value.
* Fields - multiplies the faith value per residence by a bonus multiplier.
* Windmill - increases the bonus multiplier of surrounding fields.
* Blacksmith - increases the likelihood of upgrade/item cards.
* Lumberyard - increases the likelihood of drawing village cards.
* Quarry - increases the likelihood of drawing tower cards.

## Miracles
* When a miracle card is used from the hand, the card will appear as a permanent fixture on the screen. Tapping on these cards will cast a one-shot miracle. These cards can be recharged with faith after use by holding down the deactivated card. 
* The same type of miracle card can be unlocked multiple times for more consecutive castings before needing to be recharged.
* Miracles can affect enemies, towers, buildings, and the environment.
* Lightning miracle - does instant, massive damage.
* Fire miracle - sets fire to tiles for a temporary wall or sets fire to enemies to do damage over time.
* Heal/repair miracle - repairs buildings and Spear-Bears. It also rejuvenates land to expand territory.
* Water miracle - can put out fires and grow trees (that can slow down the enemy movement or set on fire for a longer-lasting wall). 

## Expand your Territory
* You can only build and cast miracles inside your territory where your village is.
* Your territory is surrounded by corrupted land where monster portals are.
* Casting heal miracles on the tiles at the edge of your territory will uncorrupt the adjacent tiles and expand your territory.  
* When you have expanded your territory enough to be in the range of a portal, you can then destroy the portal with your miracles.
* When all portals are destroyed the game is won.

## Card System
* Actions (such as placing towers or village buildings, applying upgrades, and unlocking miracles) are represented as cards. The player can play these cards from their hand to perform these actions or discard them. 
* Tower cards - used to place a tower onto an unoccupied tile. 
* Village cards - used to place a village building onto an unoccupied tile. 
* Upgrade/item cards - used to upgrade/equip a tower. 
* Miracle cards - used to unlock a miracle.
* The hand will have a size limit. The player must consider what cards to keep and which to discard.
* Faith from impressing villagers (with feats such as defeating enemies) is used to draw a random set of cards into the player's hand.

## AR 
* The game will use augmented reality to bring the game world into the real world as if it was a tabletop game brought to life. The player can place the game world into their environment and adjust for scale and rotation.
* Actions will be performed at the cursor in the middle of the screen so the player can see what they are doing without their hand in the way like with touch screen controls.



# Wireframes
## Title Screen
[[https://github.com/mansinh/TowerAR/blob/main/Wireframes/wireframe_titlescreen.png]]
## Options Menu
[[https://github.com/mansinh/TowerAR/blob/main/Wireframes/wireframe_options.png]]
## AR Menu
[[https://github.com/mansinh/TowerAR/blob/main/Wireframes/wireframe_ar_surface_not_found.png]]
[[https://github.com/mansinh/TowerAR/blob/main/Wireframes/wireframe_ar_placeworld.png]]
[[https://github.com/mansinh/TowerAR/blob/main/Wireframes/wireframe_ar_ready.png]]
## HUD
[[https://github.com/mansinh/TowerAR/blob/main/Wireframes/wireframe_HUD.png]]
## Paused Menu
[[https://github.com/mansinh/TowerAR/blob/main/Wireframes/wireframe_pausemenu.png]]
