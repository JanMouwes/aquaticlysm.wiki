## Selecting Multiple Agents
Selecting selectables like units, boats, and buildings can be achieved by pressing the **left mouse button** on the desired selectable. Selecting multiple selectables at once is limited to selectables with the tag Character or Boat as you might want to select multiple characters or boats at once.

## Agent Controls
Agent movement is controlled by the mouse, clicking the mouse right button sets a destination for the agent to move to. The World maps NavMesh gives the agent the walkable area it can move on. Agent holds a MoveToClickPosition script that sets the Nav Mesh Agent to the agent currently using the script.

In the update method its checked if mouse left button is clicked and if so, a ray is set on the clicked target. Destination is set by the camera using a ScreenPointToRay method expecting pixel coordinates from the mouse click, a successful hit on the walkable area and a range of how far of a target it can react on. The reaction range is set on agents Nav Mesh Agent component. Camera raycast is called each frame to react to changing target.


[agent controls introduction, navmesh, navmeshagent, raycasting from camera, agent.destination]

// about shader script
https://docs.unity3d.com/Manual/SL-VertexFragmentShaderExamples.html
https://www.youtube.com/watch?time_continue=1022&v=SlTkBe4YNbo&feature=emb_logo
https://www.youtube.com/watch?v=OOkVADKo0IM

## Autonomous Agent Controls 
Agent controls that are not controlled by a player will move autonomously through the world. It's done by setting the destination. When the agent has reached the goal, it would decide what to do next.



