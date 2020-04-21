## Navigation

Navigation graph on the map is created by Unity's feature NavMesh, that automatically creates a walkable area on the layer its assigned to. NavMesh allows setting up parameters to restrict the walkable area, like how close to the border of the area the agent can travel to, how steep of a slope the agent can walk up on and how big of a stair step the agent can move on.

Using a NavMesh to move the agent also includes assigning a component Nav Mesh Agent to the agent itself. Nav Mesh Agent includes multiple parameters to set values on the speed and angle of rotation.