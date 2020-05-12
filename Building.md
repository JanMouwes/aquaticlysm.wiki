## Controls

Handling the docks happen with keys Y, U, Z, X and escape. Y creates a new walkway, U sets the walkway down and Z and X are used to rotate the walkway left and right. Hitting escape while holding a newly created walkway destroys it using PIM.

When new walkways are created in the scene from a walkway prefab, they automatically become a child of the game object Docks and are marked with the tag 'Walkway'. When a walkway is set down, the NavMeshs walkable area is updated and the newly set walkway becomes part of it.

## Usage


## How it works