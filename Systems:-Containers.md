# Introduction

Containers handle everything related to storing items. This goes for anything from a locker to the player's hands. They keep track of the items stored inside them, are networked and implement observer tracking.

# Structure Description

### The ContainerDescriptor class

The containerDescriptor contains every relevant container parameter. It’s the base of every container in the game. 
This script has a custom editor that allows contributors to build a container in a coherent manner. The ContainerDescriptor also contains references towards other relevant container related scripts, such as ContainerUI or ContainerSync. 
With the containerDescriptor, Contributors don't have to interact with more than one script when adding a container to a gameObject.

The containerDescriptor, when added, also adds relevant container related scripts to define the container properly. 


### The container class

The raw data for containers is stored in the **Container** class. This is a normal class and not a MonoBehaviour, so it can be treated abstracted from the game engine. 

### The attachedContainer class

To actually assign a container to a specific GameObject, an **AttachedContainer** is used. It is the glue between container data and the in-game representation.

### Networking

Networking is implemented in the **ContainerSync** class. It is responsible for synchronizing container changes by listening to change callbacks in containers. It keeps an internal list of attached containers on the GameObject and its children. Any addition or removal of containers must be the same on the server and client, to prevent index mismatch. When changes occur it sends the container id and the change data, which is then processed in the client ContainerSync.

![Networking Diagram](https://raw.githubusercontent.com/RE-SS3D/SS3D/master/Documents/Containers/networking.svg)

As you can see in this diagram, changes are only synchronized from server to client. To allow the client to interact with containers, there are commands implemented in the **Inventory** class. It is essential that the server parts of that class ensure all actions are valid, as missing any checks could allow cheats to modify things that wouldn't be possible in normal gameplay.

### Clothing containers

Clothing is handled in **ClothingContainers** by attaching containers to the player for the appropriate slots. The containers also get filters, so only the correct clothing items can be equipped. For now, suit storage is also simply added to the player. In the future, it should be a container on the suit.

### container user interface

All UI related code is in the Inventory.UI namespace. You don't want to look at it, trust me.

# Developer guide

## adding a container to a game object

To add a container to a game object, you simply need to add the containerDescriptor script to the said game object.
A custom editor will then help you to correctly set parameters and behavior of the container.

## Choosing the container type

## Choosing custom position in the container

## Filtering/Allowing only certain types of items


