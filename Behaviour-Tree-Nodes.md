# Utility Nodes

Non-level specific actions

## MoveToLocation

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

**Description:** Loops a node until it fails

**Success Criteria:** N/A

**Failure Criteria:** The child fails
| Parameter | Type          | Description        |
|-----------|---------------|--------------------|
| node      | BehaviourNode | The node to repeat |

## SequenceNode

**Description:** Runs a list of child nodes in order

**Success Criteria:** All children are successful

**Failure Criteria:** Any child fails
| Parameter | Type          | Description        |
|-----------|---------------|--------------------|
| nodes      | BehaviourNode[] | List of nodes to execute |
