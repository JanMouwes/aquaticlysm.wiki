## Agent Controls
Agent movement is controlled by the mouse, clicking the mouse left button sets a destination for the agent to move to. The World maps NavMesh gives the agent the walkable area it can move on. Agent holds a MoveToClickPosition script that sets the Nav Mesh Agent to the agent currently using the script.

In the update method its checked if mouse left button is clicked and if so, a ray is set on the clicked target. Destination is set by the camera using a ScreenPointToRay method expecting pixel coordinates from the mouse click, a successful hit on the walkable area and a range of how far of a target it can react on. The reaction range is set on agents Nav Mesh Agent component. Camera ray cast is called each frame to react to changing target.


[agent controls introduction, navmesh, navmeshagent, raycasting from camera, agent.destination]

// about shader script
https://docs.unity3d.com/Manual/SL-VertexFragmentShaderExamples.html
https://www.youtube.com/watch?time_continue=1022&v=SlTkBe4YNbo&feature=emb_logo

***
## Autonomous Agent Controls 
Agent controls who are not controlled by a player will move autonomous trough the world.
it's done by setting the destination. if it reached the goal it would decide what tho do next.





