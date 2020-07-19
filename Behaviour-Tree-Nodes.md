# How do they work?

A behaviour node has an `OnBehave` function which is run in the Update loop when it the node is active. 
# NodeTypes

Nodes with base functionality that others can inherit from easily

## LeafNode

**Description:** A node with no children, should be used to perform actions with the entity. 

## Decorator

**Description:** A node with a single child, should be used to manipulate the child's output

## Composite 

**Description:** A node with several children

## WaitUntil

**Description:** A node which runs one child until a condition is true. On the condition becoming true it will immediately run another. 

# Utility Nodes

Non-level specific actions

## MoveToLocation

**Node Type:** Leaf

**Description:** Moves an entity with a rigid body to a point using A* pathfinding to navigate. 

**Success Criteria:** Entity gets to within `changeWaypointTolerance ` of the `destination`

**Failure Criteria:** A path cannot be found

| Parameter               | Type        | Description                                                            |
|-------------------------|-------------|------------------------------------------------------------------------|
| seeker                  | Seeker      | A* Seeker Component                                                    |
| destination             | Vector2     |                                                                        |
| rb                      | Rigidbody2D | The entity's rigidbody                                                 |
| changeWaypointTolerance | float       | How far from the next step in the path the entity must before changing |
| speed                   | float       | How fast the entity should travel along the path                       |

## RepeaterNode
**Node Type:** Decorator

**Description:** Loops a node until it fails

**Success Criteria:** N/A

**Failure Criteria:** The child fails
| Parameter | Type          | Description        |
|-----------|---------------|--------------------|
| node      | BehaviourNode | The node to repeat |

## SequenceNode
**Node Type:** Composite

**Description:** Runs a list of child nodes in order

**Success Criteria:** All children are successful

**Failure Criteria:** Any child fails
| Parameter | Type          | Description        |
|-----------|---------------|--------------------|
| nodes      | BehaviourNode[] | List of nodes to execute |

# Context

The context singleton is used to pass information to the behaviour tree for it to use when it behaves.
`Context.GetInstance()` returns the context object.