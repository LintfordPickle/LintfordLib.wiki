# Introduction

A sprite graph is a graph of nodes, in which every node of the graph contains a sprite and meta-data needed to render that sprite as part of a larger entity. The aim of the sprite graph is to allow a developer to create a hierarchy of sprites with some dependencies between them, such as relative positions of child sprites and Z-Depth information. An example of this would be a video game character which consists of multiple smaller sprites, perhaps body parts and clothing. This technique is known as [paper dolling](https://en.wikipedia.org/wiki/Paper_doll_(video_games)).

A sprite graph has a single root node

# Structure

A node can optionally have any of the following properties:

| Property Name  | Comment |
| ------------- | ------------- |
| Name   | used to identify the node within the graph. This is useful for getting the positions of place-holders from within the graph, like a hand position for weapon placement.  |
| Anchor Node Name | The name of an anchor point within a parent's current sprite frame onto which this node should be attached |
| zDepth | A relative z-depth used during rendering. See [Painter's algorithm](https://en.wikipedia.org/wiki/Painter%27s_algorithm) | 
| Attachment Category | The attachment category is used as a filter which attaching NodeAttachments to the sprite graph. For example, ensuring you cannot wear a sword on your head |  
| Child Parts | A collection of child nodes. |


## Pivot Points

Pivot points are properties of the individual sprite frames, but worth mentioning here, as the sprite graphs capitalize on the idea of linking parent and child sprites via pivot points and anchor points. Each sprite frame can have a single pivot point, which defines the origin of the sprite (used for rotations).

## Anchor Points

A sprite frame can contain any number of anchor points. An anchor point is a named position on the sprite frame defined relative to the center point of the sprite frame. Optionally, the anchor point can also contain a rotation

Rendering