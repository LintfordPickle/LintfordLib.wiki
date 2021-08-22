# Introduction

Sprite graphs are graphs of nodes, in which each node of a graph can potentially contain a renderable sprite, and the meta-data needed to render that sprite as part of a larger entity. Changes made to a node of the graph propagate down to the children ([forward kinematics](https://en.wikipedia.org/wiki/Forward_kinematics))

The aim of sprite graphs are to allow developers to create a hierarchy of sprites which can be manipulated in the game world as a single entity. An example of this would be a video game character which consists of multiple smaller sprites, perhaps body parts and clothing. This technique is known as [paper dolling](https://en.wikipedia.org/wiki/Paper_doll_(video_games)).

# Structure

Sprite graphs have a single root node, the instance of which defines the position of the graph in the world. All sprites attached to the graph (as child nodes) are rendered relative to the root node. Each node, including the root, can have any number of child nodes.

SpriteGraphInstanceNodes comprise the following properties:

| Property Name  | Comment |
| ------------- | ------------- |
| Name   | used to identify the node within the graph. This is useful for getting the positions of place-holders from within the graph, like a hand position for weapon placement.  |
| Anchor Node Name | The name of an anchor point within a parent's current sprite frame onto which this node should be attached |
| zDepth | A relative z-depth used during rendering. See [Painter's algorithm](https://en.wikipedia.org/wiki/Painter%27s_algorithm) | 
| Attachment Category | The attachment category is used as a filter which attaching NodeAttachments to the sprite graph. For example, ensuring you cannot wear a sword on your head |  
| Child Parts | A collection of child nodes. |


# Instantiating
All SpriteGraphDefinitions are loaded from resource files by the resource manager. After which, the definitions can be accessed by name.
In order to use a sprite graph, one needs to request an instance of the graph (the SpriteGraphInstance and SpriteGraphNodeinstance) from the SpriteGraphManager.


# Updating

The parent nodes set the transform of child nodes before calling update. If the current node has a sprite attached, then the position of the child node will be based on the anchor point of the current node and the pivot point of the child. This utilizes the 'anchorNodeName' property of the node in the SpriteGraphDefinition.

# Rendering

SpriteGraphInstances can be rendered using an instance of the SpriteGraphRenderer class.

During the rendering of a sprite graph, the graph is flattened, and the result ordered and stored in a list. The renderer then iterates over the list. The ordering of the flattened list is usually based on the z-depth.

## Pivot Points

Pivot points are properties of the individual sprite frames, but worth mentioning here, as the sprite graphs capitalize on the idea of linking parent and child sprites via pivot points and anchor points. Each sprite frame can have a single pivot point, which defines the origin of the sprite (used for rotations).

## Anchor Points

A sprite frame can contain any number of anchor points. An anchor point is used to transform child nodes. Anchors comprise a name, position (relative to the centre point) and a rotation. 
During the update of a SpriteGraphInstance, a SpriteGraphInstanceNode will check which anchor a child node should be attached to (if any) and apply the necessary transform from the current SpriteFrame to update that child.

# Sprite Graph Attachments

Each SpriteGraphNodeInstance of a SpriteGraph can have a specific sprite sheet assigned to it, which will then be used to render the node, as well as provide anchors for other child nodes further down the graph. Spritesheets can be assigned to the node by using instances of ISpriteGraphAttachments. Nodes which have nothing attached will still have their child nodes rendered, and thus place-holder nodes can be added to the graph.