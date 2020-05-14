## Controls

Handling the docks happen with keys Y, U, Z, X and escape. Y creates a new walkway, U sets the walkway down and Z and X are used to rotate the walkway left and right. Hitting escape while holding newly created dock cancels this action.

## Usage


## How it works

Building and updating the dock is handled in a class BuildWalkway. At Start() BuildWalkway creates the initial NavMesh for the docks already in place. BuildWalkway makes use of a method UpdateCreateEntity each time Y is pressed to firstly test, that there is not another dock currently being used and then to create a new GameObject. When new walkways are created from a walkway prefab, they become children of the game object Docks and are marked with the tag 'Walkway'. When a walkway is set down, the NavMeshes walkable area is updated and the newly set walkway becomes part of it.

Updating a newly created dock is done by a method UpdateCurrentEntity. This method checks for collision between the walkways to make sure walkways cannot be set on top of each other. In case player decides to cancel the build of a new walkway, this method destroys the newly created walkway using PIM.

# Snapping

Snapping happens during building when the cursor is near another building to make placing of new buildings easier. Snapping takes advantage of colliders placed on game objects and calculates possible placing positions with preset offset from the nearest collider.

## Usage
```c#
GameObject entity = this.gameObject;
Vector3 target = new Vector3(3, 0, 3);
float snapDistance = 3f;
float offset = 0.2f;
Vector3 snapPoint;

bool isNearSnappingPoint = SnappingUtil.TryGetSnappingPoint(target, snapDistance, offset, entity, out snapPoint);
```

