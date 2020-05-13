## Isometric video game graphics
[Wikipedia](https://en.wikipedia.org/wiki/Isometric_video_game_graphics)

[Introduction to Isometric Movement in Games](https://www.youtube.com/watch?v=KvSjJ-kdGio)

## Selection Shader

Every selectable and buildable entity has a material that uses a shader called Outline to highlight currently selected entities. Entities hold a script Selectable to take care of the switching of the materials.

The Outline shader creates the outline by expanding the vertices of the highlighted object and then rendering it in selected color in front of everything else, but the object itself.

Toggling the shader is not supported in Unity, so changing between the highlighted and the normal material is handled by SwitchToMaterial method.