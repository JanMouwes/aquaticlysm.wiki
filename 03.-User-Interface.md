During game play the overlaying user interface keeps track of gathered resources, available characters and their actions and a mini map for viewing the world surrounding the habitat.

Unity provides the feature Canvas for drawing the overlaying UI. Canvas is a rectangle area, set on Render Mode Screen Space so it renders on top of the scene without interfering the rest of the view. 

The canvas has a option to set the scaling with the screen size to make it responsive for different resolutions. The reference resolution for this project is set to 1920 and 1080 to avoid elements getting too small in a big screen. This way the canvas and the components on it are very responsive. The only limitation with this setting is that neither a very small nor a very big window is optimal.

![UI Concept](https://i.imgur.com/NqqYG4v.png)

## Selection Box
The selection box is an adjustable rectangle that is used to give a visual representation of the current selection radius. By default the selection box is disabled in the view, as there is no need to visualize it until the **left mouse button** is pressed. Finally the design of the selection box is made into a transparent rectangle as you need to see the the entities through it.