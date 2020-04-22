During game play the overlaying user interface keeps track of gathered resources, available characters and their actions and a mini map for viewing the world surrounding the habitat.

Unity provides the feature Canvas for drawing the overlaying UI. Canvas is a rectangle area, set on Render Mode Screen Space so it renders on top of the scene without interfering the rest of the view. 

Canvas can be set to scaling with the screen size and the reference resolution is set to 1920 and 1080 to avoid elements getting too small with a big screen. This way the canvas and the components on it are very responsive. The only limitation with this setting is that a very small window is not optimal.

![UI Concept](https://i.imgur.com/NqqYG4v.png)