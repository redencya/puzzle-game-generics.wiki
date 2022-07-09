# Definition
StreamInterface is a general purpose class, meant to handle Input/Output objects in the game.
This class is extendible, and has multiple implementations.

## Properties
### General
- Immutable: Prevents changes to the object's state.
- Enabled: Used primarily for debug purposes, lets you preview the active state of an object. In Sources, this means the source is technically active, and in Sinks it means the sink is technically recieving power.
### Input
- Stream Mode: An enumerator to differentiate between flip-flop logic and held logic for inputs.
- Duration: Defines how long the internal condition has to be true to be passed into outputs.
### Output
- Targets: Lists Stream nodes that receive input from this node.

***

![image](https://user-images.githubusercontent.com/65304194/178113945-75526913-7757-45f2-b459-e43a4523c7cf.png)
> This is how the StreamInterface properties appear in Inspector.

# Implementation examples

## ButtonStream

The ButtonStream implementation of the Stream interface makes it a Source in the Stream cycle.
ButtonStream is a shortcut object for both clickable and weighted buttons.

### Properties



## GateStream

## DoorStream