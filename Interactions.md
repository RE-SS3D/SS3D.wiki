*Author/Reference*: Nonanon

# User Requirements

Complete:

* We can write interactions
* Interactions can be attached to the player, a tool, or an object
* User can click to perform the 'most sensical' interaction
* User can right click to choose an interaction from a list
* Some interactions can operate 'continuously' until the player releases the click

Incomplete:

* Show all interactions in an area
* Make the interaction list look nice
* Prioritise the interactions based on some pre-determined order

# Developer Guide

## Creating and Attaching the Interaction

Interactions can be in two different forms. You can create a component (extending `MonoBehaviour`) that also implements the `Interaction` (or `ContinuousInteraction`) interface. Attach this component to the player, the tool you want to be able to perform the interaction, or to the object you want to be interacted with, whichever most suits the interaction.

Alternatively, you can have a non-component class that just extends from `Interaction` or `ContinuousInteraction`. This can be used in cases where you don't need the interaction to be a component as it doesn't need specific variables set in the editor. Currently (this needs changing however after the upgrade to 2019.3), you then need to make an asset form of the script via `[CreateAssetMenu]`, because Unity is stupid. This asset can then be added to the `InteractionAttacher` component, this component can be added to the player (for universal interactions), the tool that performs these interactions, or to the object this interaction happens to.

## Writing the Interaction

The basic `Interaction` interface only has two methods. They are `CanInteract` and `Interact`. In addition, they also have an `Event` property that contains details of the event.

*Event*: Has information about the Tool performing the interaction (if there is no tool, this is the player's hand), the Player, and the Target of the interaction. Is guaranteed to be present only when CanInteract or Interact are running.

*CanInteract*: Returns whether or not the interaction can happen (e.g. the Drop interaction cannot interact when the player isn't holding anything). This method is called client-side to determine whether to even show the interaction to the player, and is then called on the server to double-check that the interaction can happen before the interaction is performed.

Note: If the interaction relies on always being attached to the instigator of an action, or the target of the action, it might be good to double check here. Take for example a wrench action: you only want this action to happen when the wrench is performing it on something else. However, the interaction could be found and presented as an option when the player tries to perform an action on the wrench. You would therefore want to check that `Event.Tool == this.gameObject`. Vice versa for interactions attached to the target of an action.

*Interact*: Actually performs the interaction. This is only called on the server, meaning you don't have to make bunches of server-calls. `CanInteract` is guaranteed to be called before this, so if you need to you can perform setup common to both methods there.

*Other methods on ContinuousInteraction*: These other methods are also called on the server.

## Inner Workings & Notes

The InteractionHandler is what actually performs all of the logic. When the player clicks or right clicks, the InteractionHandler determines the player's Tool (what's in their active hand), and the Target (what the player is clicking on). The InteractionHandler then takes every interaction it can find attached to the player, the Tool, or the Target. On each it then runs CanInteract, filters out all the interactions that return `false`. If the player right clicked, it shows all of these in a list and lets the player choose. If the player left clicked, it chooses the first one. The chosen interaction is then sent to the server (actually we tell the server the index of the interaction for now), the server double checks that it CanInteract (for security purposes), then runs it.

Currently there is no in-depth prioritising of interactions to find which one is the 'most relevant' and which is 'least relevant'. Instead, we just order the interactions in order of: being on the target, being on the tool, then being on the player.

Continuous Interactions effectively work the same way, except every frame the interaction's appropriate method will be called and once the player releases the click, the EndInteraction method is called.
