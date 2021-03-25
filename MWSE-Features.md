# NPC Corprusification
ALL NPCs are dynamically replaced with Corprus or Ash creatures. The stats of the creature are derived from the NPC it replaces. Dark Elves become Ash creatures, other races become corprus creatures.
## MWSE Coding Required:
* Replace all NPCs - done
* Dark Elves are Ash, others Corprus
* Select Ash type based on level
* Select Corprus type randomly
* Edit level and attributes to match the NPC
* Add random items from NPC inventory to creature
# Corprus Progression
## Progression
Corprus progression is split into two categories: Mental (insanity), and physical (corprus growths). 
## MWSE Coding Required
* UI to show how far your corprus has progressed
* Physical Transformation
* As your corprus advances, your body starts to develop fleshy tumours. Eventually your limbs become so fleshy that you can no longer equip items to that body part.

## Growths advance by performing the following:
* Eating corprus meat
* Being exposed to blight storms
* Fleshy body parts can be removed using a special tool. This will remove the buffs/debuffs caused by that body part and allow you to equip items to it again.

Fleshy body parts affect your stats, both positively and negatively. 
* All Limbs: +Health
* Arms: +Strength, -Agility
* Legs: +Strength, -Speed
* Head: -Intelligence, +Willpower
* Body: +Endurance, -Agility
## MWSE Coding Required
Adv* ancement mechanics
* Decals added to player skin
* Replace limbs with flesh variants
* Block equipment slots
* Add buffs/debuffs
* Implement removal mechanic

# Sanity
As your corprus progresses, you will find it harder to maintain your sanity. As your sanity degrades, you will start suffering from vivid nightmares which will make it very difficult to get a good night’s sleep. You will also begin suffering from auditory and visual hallucinations that make it difficult to tell what is reality. Eventually, you will begin performing involuntary actions, such as falling to the ground and praying to Dagoth Ur, grabbing your head etc.

Lose sanity by performing the following:
* Spending time in blight storms
* Getting too close to 6th house statues

Become more sane by performing the following actions:
* Being sheltered
* Being warm/comfortable
* Being away from enemies
* Playing a guarskin drum
## MWSE Coding Required
* Gain and lose sanity
* Interrupt sleep with nightmares
* Create shaders, sound effects for hallucinations
* Play animations on player
* Guarskin drum perform mechanic

# Scarcity

* Dynamically remove all notes from the world (Endoran will replace them with custom ones).
* Remove 80% of food, equipment etc placed in the world
* Filter removal against ASH plugin