As crafting is at it's core about stringing together series of discrete steps, a stateful representation naturally emerges: game states form the vertices of a tree and actions represent the links between them. Essentially the game states just hold information about the world, and actions each have their own individual ways of modifying that information.

# Game State
This needs to hold all relevant information about the world, namely anything having to do with the player, the item being crafted, and info about the game's progress:
* Player level
* Player craftsmanship
* Player control
* Player max CP
---
* Item Level
* Item max progress
* Item max quality
* Item max durability
* Item brand
---
* Current item level
* Current CP
* Current progress
* Current quality
* Current durability
* Current condition
* Current buffs applied
* Current probability

This all follows relatively straightforwardly from the stats described [here](Crafting in FFXIV), save for the probability - since the flow of crafting is nondeterministic, it may be helpful to track the likelihood with which the current state was reached, especially when it comes to [scoring gamestates](Scoring).

These data also form a nice dichotomy - everything about the player and the item itself remain static throughout the duration of the crafting process, meaning that they can be pruned out and referenced externally, which may be helpful down the line when I have to worry about [optimization](Optimization).

# Actions
Following from that last remark, we're mostly concerned with how actions act as differentials over the last handful of the state variables. All actions have a few characteristics in common:

* Is this a Touch action?
* Efficiency
* Probability of success
* CP cost
* Durability cost
* Apply a buff?

That's not all, however; what makes this minigame fun is that actions can have a wide variety of other effects on the crafting process. Unfortunately, it's overbearing to represent all these extraneous effects within a set of default variables - most would only apply to one or two actions, and many of them fundamentally change how the action is applied in the first place. Fortunately, because of this state-and-differential model, it's easy enough to tailor the specific actions that need it.

# Buffs
While these are technically just a part of the game state, they warrant some discussion - namely about where and how they should affect the game. There are two possible ways of doing it: have them directly modify the game state after an action, or have them modify the actions themselves so that the actions modify the game state directly.

There are pros and cons to each approach, but the unfortunate reality is that it's inconvenient to use just one or the other. Many buffs affect the game state *through* actions in such a way that it would be annoyingly difficult to try and achieve the same result through two independent actions. On the other hand, some buffs affect the game state in such *novel* ways that the chain of interfaces from buff, to action, to state would have to be massively bloated to account for it all. Of course then, like with actions, there are the special buffs that require custom tailoring to work properly in the first place, complicating matters further.

The best solution is probably one that simply uses both methods to varying degrees. It may be less ideologically "pure," but it will be a lot easier to get it working and have it work *correctly*.