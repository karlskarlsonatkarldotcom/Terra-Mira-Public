<img width="1260" height="1000" alt="New Project" src="https://github.com/user-attachments/assets/85b5eaae-1c7b-4c45-b422-f545cb4b2dd0" />

https://terramiradev.itch.io/terra-mira

https://www.youtube.com/@TerraMiraDev

## Summary

Terra Mira is a CDDA inspired high fantasy simulation game with a custom C++ ECS engine based on D&D (specifically Pathfinder 1e) mechanics and lore. It is a 2D grid based game with z-levels and a heavy focus on simulation and automation. The idea is CDDA but high fantasy with D&D inspired combat mechanics/spells/items, expanded NPC control/colony sim mechanics, a much greater focus on NPCs in general, and in depth automation both for the NPCs and player. I am hoping to combine the best aspects of survival simulations and colony sims while addressing what I believe to be the primary issues of both; tedium and performance.

**WARNING**


The game is currently in an engine/mechanics test phase. Graphics are purely functional colored squares while core systems are being built out.


**DISCLAIMER**


I use AI for education and code review.
I do NOT use AI for asset generation or game design.


**IF YOU WANT TO PLAY**

The game is free to download under releases.  Phase 1 will always be free and is intended as a demo.

I am currently between phase 1 and 2, adding pawn systems and expanding content for the existing systems.  Here are the current highlights

**Advanced Combat System**

Built on D&D style dice rolls, attacks are rolled against enemy AC and then another d20 is rolled to determine which body part is hit.  There is currently head, torso, and limbs (two arms two legs), head hits are rare (19 - 20), limb hits are most common (1 - 11).

There is a wound system based on the damage the attack deals relative to the current health of the body part.  There are 3 tiers of wounds; light, moderate, and critical.  There are also damage types; currently sharp, blunt, pierce, and magical which will be expanded in the future to frost/heat/acid/other types.  Sharp and pierce wounds can cause severe bleeding with a progressive penalty system for blood loss.

Damage resistance to these types exists on armor as well as Kenshi style coverage (Hauberk covers 100% of torso, 75% of arms, 25% of legs for example)  Since wounds are based on damage dealt to body part relative to that parts current HP, armor and DR greatly reduces wound chance.

**Undead Minions**

You can raise fallen entities as undead under your control.  They can aquire exp/levels and use equipment/be equipped by the player.

**Vitals Simulation**

Currently stamina, energy/fatigue, and encumbrance are currently implemented.  Pain and hunger are coming soon, and morale is a major system in the near future that will greatly impact pawn behavior.

**Building Destruction**

Walls/fences can be destroyed and NPCs will target them if they know a valid target is behind them and there is no better path to take.  Basic building construction and more generally material gathering/crafting is coming soon.

**Pawn Behaviors**

Worker NPCs will haul items to designated storage areas, haul corpses to a zone south of the inn, and clean blood.  Working on hooking undead minions and mud golems into this logic and also UI controls to set which jobs they do.  Also, functionality for the player to switch these behaviors on for their own character at willl.

**Pocket Inventory**

CDDA style nested inventory systems with smart insert/equip logic.  Will soon have basic waterfall templates so picked up items default to the "best" container, i.e. biggest container with highest weight reduction that can hold the item first.

**Defend the Inn**

Waves of orcs/goblins will attack from the basement until a cave in occurs and new paths open up below.  Once the enemies there are killed, a large raid will occur on ground level with 100+ enemies.  Allies will show up to assist but this will not be an easy battle.

**Technical Stuff**

Plane is my custom C++ ECS engine using spdlog for logging and SDL3/Dear imgui for rendering/UI.  It uses a recycled generational entity ID/paged sparse set system inspired by EnTT.  Structural change logic is strictly packetized/command buffered and general engine logic is deterministic/single threaded to prevent data corruption/race conditions/other weird crap.  Pathfinding is octile A* with a mostly allocation free scratchpad and indexed min heap setup.

There is a help card in the game that explains the controls and has more information

<img width="2560" height="1440" alt="First view" src="https://github.com/user-attachments/assets/a4f50eee-ab7e-4704-b0f0-1c2f466cb635" />

**IF YOU WANT TO DISCUSS THE GAME OR ASK ME QUESTIONS**

https://discord.gg/VPCpfkkDzW

## WHAT I'M CURRENTLY WORKING ON
0.2.5 is OUT

UP NEXT IS

### SELF CARE LOGIC
AI logic has been added so that they will disengage from combat if possible and tend to their wounds when certain thresholds have been reached.  Currently those are >750 pain, actual constitution < 50% baseline constitution, or a bleed rate which yields less than 10 minutes of life remaining.  Then once a safe position has been reached, they will try to heal themselves according to a priority list.

### MEDIC AI
Added NPCs who will spawn conditionally during/after the raid. Their goal is to find the most wounded friendlies, temporarily "claim" them as minions similar to how the player has minions, get them to a spot away from the fighting, and heal them.  If the target is incapacitated or very slow due to injuries, they can be dragged/assisted by the medic.  If the target is able to remove themselves from combat, medics can force injured targets to use combat flee instead of the medic getting near hostiles. 

### PAIN
Another tiered penalty 0 - 1000 bar that hooks into numerous systems and is added to dynamically based on body part damage and wounds/damage types.  Reduces over time and spells have been updated to help address/reduce pain.

### ACTION ORDER LOGIC
Actions are now formally categorized as either "instants" or "normals", and the difference is whether an actions outcome/effect will be processed immediately upon intent processing or after the full AP cost of the action is paid.  For example,

Basic melee attacks are instant and deal their damage and any wounds/outcomes of that damage immediately upon intent validation regardless of APcost or debt.

Spells are normal and their mana costs/effects/damage are manifested only after the entire AP cost of the spell has been paid, leaving room for interrupts on longer casts.

Crafting, equipping items, building/repairing, and most other actions are normal actions unless specified.  Soon I'll be adding the CDDA style "crafting item in progress" logic so interrupted crafting can be resumed at any point.

Abilities will be a case by case basis depending on the ability.  Things like counterspell and other abjuration reaction type things are also in the works.

### OWNERSHIP
Items now have owners which determines what needs to be hauled to a container and what can be kept on an actors person.  This logic also helps narrow search queries to only communal storage (chests/dropzones) and skip containers that are owned by an actor (mostly equipment pockets/smaller containers in their inventory.)  Ownership updates are currently handled soely by the new settlement manager.

### SETTLEMENT MANAGER
So the idea here is to have a single entity responsible for the maintenance and growth of a settlement as well as directing and caring for the actors within that settlement.  Currently the system only maintains a catalog of containers and items as well as their owners.  This allows actors to take care of themselves and then simply broadcast their need for more complex actions, like if they have empty equip slots they want to fill.

### AUTO EQUIP LOGIC
Actors within a settlement will now seek to auto equip themselves for any empty equip slots that the settlement can fill.  Currently this is only done by event, actors will not pulse this as the logic is fairly crunchy and actors might spend a few minutes finding and putting gear on so this should not be happening frequently.  The player can request undead minions auto equip themselves via a button in the actor status menu and the settlement can conditionally request assigned actors to do it.

### FOLLOWER/MINION JOB BUTTONS
Hauling, cleaning, and building can now be toggled on/off for each minion in the actor status menu.  This should be fine for the current low minion/follower counts.  In the future there will be a settlement management menu that will make this more centralized and easier to deal with large follower counts.

### UNIVERSAL CLAIMS
The logic for claiming something to be worked on has been standardized across all systems.  This handles any logic that needs to "claim" another entity for any reason, such as hauling, equipping (like through an auto equip function), corpses being reanimated, repairing/constructing buildings, and should cover any other function where an actor could be thought of to "be working with something" so that other actors don't interfere with that something.

### CONTENT PASS AND PHASE 1 WRAP UP
I'll be doing a general pass/long playtesting period to see how everything feels/works together.  Adding new things and tweaking existing things as needed so everything feels fun and satisfying.

Then I'm gonna put a bow on phase 1 and launch a steam page with whatever version I land on as the permanent demo.  There will be a few updates/fixes after that like JSON updates for modding/player customization and other UI stuff, but after pain and a bit more content/spells/items are added thats the end of phase 1 content/system wise.  This demo will very likely not have player UI/logic for construction/advanced crafting.

Phase 2 will begin with a map expansion, expanded building/crafting, hunger/food, and material gathering and updates from there will be much more colony sim focused vs combat/roguelike focused for a while.  Basically, I feel there's plenty of content/systems supporting combat in the game, and very few supporting non-combat so thats the first thing I wanna fix in phase 2.  

Phase 2 will continue to be free until I feel its actually worth money, then it will be $5 USD to start.  At that point the public github will stop being updated with builds and link directly to steam/itchio.

## Development Path and Goals

So this is a long term passion project like DF or CDDA. The actual development process is broken up into phases, each with their own scope and completion metrics.

Essentially I will be doing semi development cycles for each phase, so phase 1 will have a pre-alpha stage, alpha stage, and beta stage (I will be adding at least a tileset, maybe some audio no promises)

However, once a phase is beta complete I will be moving onto the next phase instead of polishing/gold standardizing.

### Phase 0 - Design - Complete

Creation myth lore is complete and distinguished from Pathfinder.

Combat mechanics are based on Pathfinder 1e with some adjustments/exceptions. The spell slot system has been translated into mana. There is a stamina system similar to CDDA but more forgiving/workable due to magic/enchanted gear etc...

There is a limb system and an injury system that replaces the crit system, and a blood system meant to compliment the limb/wound system and act as a "total health pool" in a sense.

World mechanics are modeled off of CDDA with a focus on being high fantasy and D&D based. There are many aspects of CDDA that should not be adopted and I am very aware of that lol.

The core gameplay loop is basically just Rimworld + CDDA, with the colony sim aspects being optional if you really don't want that. The game will be playable as a basic roguelike, with towns and dungeons and loot and stats.

It will also not require the player to be magic capable, you can play however you want as long as I've implemented it.

Sound design will be minimal. I want to record my own high quality ambient sounds but this is not a promise lol and I don't know how it will pan out.

Narrative design will be very limited until phase 3 when the map is expanded. I have plenty of ideas and notes but nothing will be implemented until then.

Initial art design is towards the end of phase 1. It won't be a lot, likely just personal touch ups on some free 16x16 and 32x32 assets with generous licenses that I can find.

As you can see I do want to do my own audio/art but I am not an artist and my skills lie elsewhere. We'll see how it goes.

Again, to clarify, I WILL NOT be using AI generated art/audio/assets of any kind. I'd rather have colored squares and silence.

I will focus on an early iteration of modding/player editing after phase 1 is complete.

MULTIPLAYER
------------

So I have multiplayer designed too.  I think it should work but I won't try implementing it until phase 2 is complete.  Here's the gist:

Detaching tick progression from the player and onto a 0.6 - 1 second server pulse.  Player inputs are queued into the intent processing pipeline; the same one NPCs use except stored in a list to allow for queuing multiple inputs.  Intents are processed in strict receive order which eliminates race conditions.  Movement/action conflicts would have existing solutions from NPC work/testing.

Regarding fast forwarding I have two ideas, consensus time skipping and player pawn routines.

Consensus time skipping is the easiest and most straight forward.  There will be times when all players are locked in a long action (sleep, crafting, meditation etc...)  The systems can identify when all players are locked in and can prompt them to increase speed.  All the existing interrupt structure would already exist so that the speed would come back down to 1 when needed.

Player pawn routines is not multiplayer specific but it certainly solves the fast forwarding issue.  I will be working on surfacing the NPC behavior routines to the player for use when wanted. i.e., the player should be able to flip a switch and activate "pawn mode" to automate their character.  With the ECS structure this is literally just component additions.

Further I want to develop tools so that these "pawn modes" can be configured and customized.  For example a breakfast routine that you flip on after waking up that has your character gather food ingredients, cook, eat, clean, organize, and then prompt you for further input.  All of this would take around 6-7 keystrokes in CDDA JUST for the gathering ingredients/cooking/eating part.  Add movement, organizing, storing leftovers and its 20+ keystrokes.  Every time you wake up.

For combat I want to implement a logic waterfall type thing like Dragon Age Origins has.  Simple to start but we'll see how it can be expanded.  This is mostly so that the player can edit their controlled minions/pawns routines and do what they want in combat, but it can make multiplayer combat work in higher game speeds as well.  Or just use it at normal speed why not.

So I think this should work just fine.  Like I said I won't sincerely try to implement any of this until phase 2 is complete but as far as I can tell this should work lol.

---

### Phase 1 - Testing Room - Current Phase

Phase 1 is well into development

in addition to what was mentioned above I am working on the following:

* more items and spells
* expanding the playable area to include a procedural cave dungeon under the basement cave area
* filling that cave dungeon with loot and new, stronger enemies
* expanded combat system to simulate limbs and blood, with wounds and debuffs
* a verbose combat log inspired by Dwarf Fortress
* Traits skills and abilities
* an advanced inventory management window/system similar to CDDAs
* and more

---

### Phase 2 - Wizard Tower

The second phase will be a wizard tower colony sim similar to Rimworld. The idea is to expand the map from the Inn to a Rimworld sized map and refactor things as needed. After the phase 1 systems work with the bigger map I will implement Rimworld esque mechanics like building (and dynamic building destruction), more complex entity stats (hunger, morale, sleep), and expanded gameplay loop with raids based on "wealth" and other map events. Also during this phase the existing phase 1 systems will be greatly expanded (more spells, more friendlies, more enemies, items, gear, materials, crafting, etc...)

---

### Phase 3 - Expanded Map

The third phase will be another map expansion and the addition of towns and dungeons. The idea is to create a hand crafted map with specific landmarks and POI in an attempt to create a realistic slice of high fantasy life. I have pages written on lore and world building and a rough idea of how this should look. This phase will have more systems expansions like phase 2 but will mostly focus on exploration expansions. Towns, villages, cities, dungeons, hostile fortresses, and so on. Some of these will be handcrafted but here I will be using procedural generation for some things (villages, bandit camps, and dungeons etc...)

An additional focus of phase 3 is the implementation of the "settlement" and palace manager system. Long story short, I want certain POIs to be living, expanding regions on the map. The actors in these regions should be governed by a palace manager who acts like any AI opponent would in any RTS with the actors as their units. Actors will have their own routines and needs but will also have times when they are idle. The palace manager will then take over and direct them towards settlement needs.

Settlements will also act as behavioral and pathfinding leashes for their inhabitants as well as major pathfinding landmarks for the open world hierarchical pathfinding system.

---

### Phase 4+ - Narrative/Exploration expansion

Once the hand handcrafted map and simulation mechanics are complete and functional it will be time for Narrative expansion, with implementation of world building/mythology/factions. I have ideas for some storylines involving the beings from the creation myth and their plans. Also this phase involves additional exploration expansion with other map regions acting similar to Rimworlds multiple base functionality. Planar travel also offers some fun late game potential.

---

# SOME LORE

So I should talk a bit about the lore for the stuff that has been implemented.  I have a TON of notes but the gist is that there is a magical empire ruled by a the head of a very old magical dynasty.  They have been in power for ~1500 years and it has been relatively prosperous and stable.

The flavor is ancient western Roman but the capital never moved and Rome never fell.  The dynasty took power in what is equivalent to ~200 BC and the time the game takes place in is the equivalent of ~1300 AD.  The empire has mastered steel and other high medieval technologies while maintaining western Roman sensibilities and paradigms.

Total land area is Rome circa 120AD + 10% total land area (about 5.5 million sqkm).  The empire is cautious and spends most time building infrastructure and wealth on already conquered land and fortifying the frontiers before moving on.

The military paradigm is an evolution of late Roman military tactics and can be generally defined by 3 pillars.

Defense in depth - Limitanei are the boarder defense forces whose job is to take account of threats and alert allies while harassing/slowing the incoming threat.  Comitatenses are the highly mobile mixed arms forces stationed at key locations so that they can rapidly deploy to meet the threat and destroy it.

Combined arms and mobility - Every soldier in the empire is trained in melee, ranged, and cavalry combat.  The mainstay comitatenses is hybrid skirmisher/heavy melee infantry with a steel helm, hauberk, steel spatha (arming sword basically), hasta (6 - 8 ft thrusting spear), large oval shield edge banded with steel and large steel boss in the middle (clipeus), and ~5x plumbata (throwing dart, these are to javelins kinda like crossbow bolts are to arrows, big armor pierce potential.)

Comitatenses Adamantii are ultra heavy armored Roman flavored knights basically. They have horses but are mostly unarmored while riding and serve as any standard comitat would. They have "squires" as well who carry most of their gear and also serve as light skirmish cavalry. Their real purpose is urban/tight space/dungeon crawling combat where the adamantii will dismount and armor up where needed with the help of the squire. Doused in armor compared to a standard comitat, and equipped with a large steel poleaxe with spear tip instead of hasta.

Also, EVERY soldier in the empire has a horse.  Food production is practically a solved science with magical and technological advancements and the maintenance/upkeep is well worth the tactical and logistical benefits.

The third pillar is recon/intel and it is handled by the empires intelligence organization, the Curiosi.  They are basically explorers/secret service types that are responsible for maintaining full awareness of the empires threats, both internal and external.  The exploratores are the highly trained grunts of this organization, and are your standard high dex rogue types currently.

# On phase 3 design and optimization systems
So I have pretty grand plans for phase 3 and I want to outline the systems I have in mind to help keep things fast.

*actor = entity that can act (i.e. NPCs and players)*
# SETTLEMENT BUBBLES
A settlement will have a kind of reality bubble around it that defines its "sphere of influence" and is a function of the # of actors assigned to it and its general wealth.  Actors assigned to that settlement live under its "bubble" and don't need to know what's going on in the rest of the world.  The only things that an actor assigned to a settlement need to worry about are settlement duties and their own well being.  Thus, their awareness of the world map is contained to this bubble entirely.  All of their checks and behaviors run on what is within that bubble; this acts as a leash for intent generation, pathfinding, and crucially, entity ID lookups.

# BATTLEFIELD BUBBLES
Battlefield bubbles work on the same concept and are spawned dynamically when any actor begins hostilities with another.  The size of the bubble is a function of the # of combatants and their combat rating (another system that functions as an effective power level, weighing actual stats vs baseline stats to reflect buffs/debuffs etc...)  These bubbles will exist until only one faction is left standing.  These bubbles will act as leashes in the same way but for the combatants of a specific fight.

# PATHFINDING IN PHASE 3
So settlement and battlefield bubbles handle a lot of this.  Entities within a battlefield/settlement will only view their bubble as valid pathfinding.  When an entity is assigned to a bubble, the rest of the world is hidden from them.

The other piece of this is map chunking.  Outside of settlements/POIs, most of the map will be empty except for maybe plants/wildlife which don't need a lot of per tick care.  The map can be condensed into a high level grid of POIs and I guess like "biome" chunks.  This way there are WAY fewer nodes for A* to sift through.  The system will granularize POIs/settlements and also any player touched chunks into the actual GridSpace nodes, but most of the world will just exist as large abstracted chunks until a player arrives.

Also there will be a "road" system.  There will be hardcoded connections between POIs/settlements that will help simplify A* calculations.  Some of them will be visible but some won't be.

Also, the vast majority of entities will be bound to settlements/POIs.  "Wanderers" aren't really going to be a common thing.  Mostly because its really difficult to give them reasonable logic lol.  Entities may travel between POIs, but those are directed travel, point a to point b, and often to another settlement or back to their origin after.

So while the game will have a wide open world, we can avoid dealing with the pathfinding/NPC headaches with these systems.

# AMORTIZATION  AND QUEUING
Put simply, amortization is just doing things over long periods of time instead of every tick.  For example hunger does not need to be checked every tick it can be checked every minute of in game time, or even 10 minutes.  Non-combat entities probly don't need their health/mana and other non-AP vitals checked every tick, how about every 10 seconds instead?  Non-combat entities also don't need the interleaving AP system; that system really doesn't add much value to non-combat scenarios.  

Pathfinding can be amortized as well.  You can have an entity pathfinds only up to 50 tiles in one tick and then stop, saving the work and finishing the rest of the path next tick.  You can also have a pathfinding queue that goes in order and only processes a certain number of intents before pausing for the tick.  There are A LOT of options here.

So the default for most NPCs would be amortization and a queued processing system.  Full system resolution would only occur for entities in combat.

I think these systems will solve a majority of the performance issues you would expect from the phase 3 goals while also making settlements and battlefields operate in a more controlled and effective manner.

---

## Technical Aspects

# Generational ECS
Generational indexing with a recycling system keeps entity lists clean, unique, and safe.  The high level idea of this system is that it adds an extra dimension to entityIDs to more easily make them unique.  It prevents a very severe issue known as the **Zombie Entity**

With a freelist/recycling system its possible to have an entity be destroyed and then have that entityID be recycled while intents are still targetting the old user of that ID.  This leads to "teleporting effects" as those effects will affect the new entity because it has the old ID the effect was targeting.

Generation is an addition to the EntityID struct that simply adds a 2nd dimension to it, which makes it much more unique.  On entity destruction, the generation of that ID is incremented.

Now the effect sees "ID: 4 GEN: 2"
it knows this new generation of ID 4 is not "ID: 4 GEN 1" and thus the effect fizzles out.

# Interleaved AP/combat system
The game is tick based but each tick is played out in accordance to a strict AP hierarchy.  At the beginning of a turn the entity with the highest AP gets to act.  After that action the entity with the next highest entity gets to act.  If that happens to be the same entity, it gets to act twice before anybody else.  This cycle repeats until all entity AP is spent and then the tick is over.

In this system AP generation is speed and AP max is initiative basically.  It allows for interrupts and multi-attacks based on speed.

# Flattened arrays and scratchpad pathfinding
Flattened arrays are contiguous in memory and allow for efficient A* traversal between z levels.  Gridspace (the games hidden 3D lattice of nodes on which the actual tiles are drawn on) is flattened into a 1D array using this equation,

```cpp
(x + (y * GRID_WIDTH) + (z * GRID_AREA));
```

A good visual aid for this is those plastic multiplication blocks from elementary school.  You had ones that were planes, rows, and singles.  The planes would be separated into individual tiles with grooves but still connected overall, forming a tiled plane.

So to visualize this, imagine stacking 10 of those planar shaped things on top of each other.
z here is sifting through those planes.  z = 4 has you skipping the first 4 planes from the bottom to land on the 5th plane. (because of indices starting at 0)

y here is sifting through the rows within that plane, from the top.  so y = 5 would have you skip the first 5 rows within that plane from the top, landing on the 6th row.

x here is moving you tile by tile within the y axis row, moving right from x = 0.  so x = 7 would have you skip 7 tiles to the right and land on the 8th tile.

This is how gridspace is stored in memory.

Regarding the scratchpad, normally A* has to dynamically allocate during its processing.  Dynamic allocation involves talking to the OS and searching for adequate memory.  The size of my gridspace is explicitly known which allows us to pre-allocate a scratchpad of the exact needed size for A* to use instead of dynamic allocation.  This avoids dynamic allocation entirely.

Also because of the single allocation the scratchpad is one contiguous pieces of memory.

Oh also it's flattened just like gridspace so directly checking a node is O(1) lol.

# Sparse Sets
```
m_Sparse (Index = Entity ID):
Index:  [ 0 ]   [ 1 ]   [ 2 ]   [ 3 ]   [ 4 ]   [ 5 ]   [ 6 ]   [ 7 ]  ... [ 9999 ]
Value:  [NULL]  [NULL]  [NULL]  [ 0 ]   [NULL]  [NULL]  [NULL]  [ 1 ]  ... [ NULL ]
                                  │                               │
                                  └──────────────┐ ┌──────────────┘
                                                 ▼ ▼
m_Dense (Contiguous components):        [ Health #1 ] [ Health #2 ]
                                Index:      [ 0 ]         [ 1 ]
                                Entity:    Entity 3      Entity 7  <-- (Tracked by m_DenseEntities)
```

So the way this works is that when a component is added to an entity, that entity will be added to the corresponding sparse list index.  The index of that entry on the sparse set is the EntityID.  You can see above that entity 3 is given index 3 on the sparse, and entity 7 is given index 7.

Then there are two dense arrays, one for the component data and one for the entity ID.  These correspond with each other and work on a stack system which ensures contiguity.  New entities are placed directly next to old ones.

On component removal, the last entity in the lists information is copied into the index of the destroyed entity and the last element is popped off of the dense arrays.  So in the above example, if entity 3 lost its health component then entity 7s information would be copied into index 0 of the dense arrays and element 1 of these arrays would be popped off (vector size - 1)

And that's it; it functions entirely off of component addition and removal.  Previously I had a static 10k vector which had to be completely iterated through each time a system needed to process entities.  This brings the number of iterations down from a guaranteed 10k to the number of active components (currently maybe 20 - 40 at any given time).  Individual entity lookups like "does this entity have mana?" are now O(1) which is basically one step away from free.

## Whys

### WHY A HANDCRAFTED MAP

One of the key reasons of the handcrafted map instead of procedural generation is that I want the ENTIRE MAP to be the reality bubble. I don't like the idea of simulation regions being abstracted into simpler forms when the player is not nearby. It took CDDA YEARS to figure out how to make fires in basements go out properly over time or how to not have fresh milk spawn 6 months after the world ended. I don't want to deal with it.

This is the reason for the ECS engine and focus on performance. I do also have ideas for general amortization and queuing systems for non-combat entities, but these are not the same as completely abstracting something into a different state permanently until the player nears.

To clarify, I just mean source code protection. I don't care if you crack or pirate my game, it's free right now anyway lol.
