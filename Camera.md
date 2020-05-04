## Controls
The player can move the camera in with the **W**, **A**, **S** and **D** keys. The camera will move forward, left, backward and right respectively to the given input. The camera speed is faster at higher y-levels. The camera can also be zoomed in by scrolling the mouse scroll wheel backwards and forwards.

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

### Minimap camera
An orthographic camera is used to display a top down view of the map. The orthographic cameras position is determined by the camera controller of the main camera. It’s important to note that the target position of the camera controller is used instead of the actual position, this prevents the glitching behaviour in the camera.