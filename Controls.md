## Agent controls
Agent movement is controlled by the mouse, clicking the mouse left button sets a destination for the agent to move to. The World maps NavMesh gives the agent the walkable area it can move on. Agent holds a MoveToClickPosition script that sets the Nav Mesh Agent to the agent currently using the script.

In the update method its checked if mouse left button is clicked and if so, a ray is set on the clicked target. Destination is set by the camera using a ScreenPointToRay method expecting pixel coordinates from the mouse click, a successful hit on the walkable area and a range of how far of a target it can react on. The reaction range is set on agents Nav Mesh Agent component. Camera ray cast is called each frame to react to changing target.


[agent controls introduction, navmesh, navmeshagent, raycasting from camera, agent.destination]

## Camera controls
The player can move the camera in with the W, A, S and D keys. The camera will move forward, left, backward and right respectively to the given input. The camera can also be zoomed in by scrolling the mouse scroll wheel backwards and forwards.

The in-game camera itself is a prefab within Unity. The main camera is added as a child to an empty GameObject called the CameraController. This simplifies the movement of the camera significantly. For simple horizontal and vertical movement, the CameraController is moved and with it, the main camera as well. More sophisticated movement, such as camera rotation, is applied to the main camera object itself.

### Orbiting

The buttons **Q** and **E** can be used to orbit the camera around the point it is looking at. The camera will orbit at 90 degrees per second, so it will take four seconds to rotate around the centre.

The point the camera is looking at is calculated as such:
 ```c#
float thetaX = (90f - cameraRotation.x) * Mathf.Deg2Rad;
float thetaY = (cameraRotation.y)       * Mathf.Deg2Rad;

// Total diagonal distance to the target
double localTargetDist = cameraPosition.y * Math.Tan(thetaX);

double localTargetZ = localTargetDist * Math.Cos(thetaY);
double localTargetX = localTargetDist * Math.Sin(thetaY);

return new Vector3
{
    x = cameraPosition.x + (float) localTargetX,
    y = 0,
    z = cameraPosition.z + (float) localTargetZ
};
```

UNFINISHED
