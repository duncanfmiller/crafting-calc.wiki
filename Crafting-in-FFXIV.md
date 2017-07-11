# Introduction
_Final Fantasy XIV_ (XIV being the Roman numerals for 14) is a massively-multiplayer online role-playing game (MMORPG for short) in the same vein as video games like World of Warcraft or Runescape. A common aspect of such games with fantasy settings is the ability to craft items, such as equipment, food, or tools.

In Final Fantasy XIV, this takes the form of a sort of puzzle minigame. At its core, the goal of the game is to complete the crafting process by filling a _Progress_ meter using actions that cost various amounts of _Crafting Power_ and expend a limited amount of _Durability_. In addition, an optional goal is to fill a different meter that informs the likelihood that the resulting item is of _High Quality_; such items are desirable for their higher-than-normal stats, and getting them is often the main impetus for attempting crafts in the first place.

In addition to mundane actions that simply affect the amounts of _Progress_ and _Quality_, there are a wide variety of actions that bolster certain actions, change certain probabilities, or have other esoteric effects. An element of non-determinism is ever-present, as few actions are guaranteed to succeed, and everything has a chance of being affected by other conditions completely outside of player control.

Ultimately crafting serves as a challenge in resource management, with the "meta-game" of finding the best sequence of actions for achieving the best possible result.

# Stats
The particulars of an individual crafting session are governed by stats of both the player character and the crafted item in question

### The Player
For the purposes of crafting, these are the numbers that matter:
* **Level** - a simple number that doesn't mean much on its own
* **Craftsmanship** - affects the power of Synthesis Actions
* **Control** - affects the power of Touch Actions
* **Crafting Power (CP)** - most actions "cost" some amount of CP to perform
* **Player Buffs** - power-ups that the player has during the crafting session. These are largely unimportant on their own, as they only seem to matter insomuch as they boost the other player stats, but it's possible that certain calculations take them into account specially.

### The Item
The item's stats are much more dynamic, changing throughout the crafting process as the player's actions changes them. They are:
* **Level** - the player's actions will be less powerful if the item has a higher level, and vice versa if it's lower
* **Progress Goal** - the amount of progress needed for the craft to be completed
* **Current Progress** - the amount of progress currently achieved by the player. Starts out at 0
* **Durability** - starts out at some fixed value at the beginning of the crafting session, and is decreased by most actions. If at any point the durability is 0 or less and the Progress Goal has NOT been reached, the craft automatically fails
* **Quality Goal** - the amount of quality needed for a 100% probability that the resulting item will be High Quality
* **Current Quality** - the amount of quality currently achieved by the player. Unlike with Progress, the initial quality will be higher than zero depending on how many of the contributing ingredients are themselves High Quality
* **Player Buffs** - power-ups that the player has during the crafting session. These are largely unimportant on their own, as they only seem to matter insomuch as they boost the other player stats, but it's possible that certain calculations take them into account specially.
* **Brand** - each craftable item is associated with either one or two of several elemental affinities - water, wind, fire, ice, earth, and lightning. This has little bearing but for a few actions that take it into account

# Actions
For a list of the actions the program currently accounts for, see ((here))

Actions make up the individual steps of a crafting recipe. Most of them require some amount of CP to execute

While the actions in-game aren't divvied up into any particular categories, I find it helpful to categorize them as follows:

### Syntheses
The main purpose of these actions is to improve the craft's Progress

### Touches
The main purpose of these actions is to improve the craft's Quality

### Other Actions
These actions affect the craft in others ways, for example increasing the item's remaining durability or the player's CP. Most of the effects imparted take the form of Buffs

# Buffs
These are modifiers that endure for several turns, influencing the actions performed while they're active. Some are straightforward, doing things like increasing the probability of an action's success, while others are complex enough to warrant pages of their own.

# Condition
Finally, there's Condition. Logically speaking this is a part of the item's stats, but mechanically it can't be influenced by the player's actions and largely can't be played around due to its random nature.

At any given step, the "Condition" of the craft can be in one of 4 states: Normal, Good, Excellent, or Poor. The condition is always normal on the first step, and subsequently it transitions according to the following rules and probabilities

Normal --> Normal  
Normal --> Good --> Normal  
Normal --> Excellent --> Poor --> Normal  

A Good condition imparts a bonus to actions performed on that step, and Excellent even moreso, though the two occur accordingly rarely, and an Excellent condition is always followed by a Poor condition, which instead hampers actions.

