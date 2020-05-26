## 3D Models

All of the 3D Models made by the project team are imported from Blender. Materials are then created and added on the models in Unity.

  ![Fishing boat fresh out of Blender](https://github.com/JanMouwes/aquaticlysm/blob/master/docs/fishingBoatPlain.PNG)     ![Fishing boat with materials on Unity](https://github.com/JanMouwes/aquaticlysm/blob/master/docs/fishingBoatMaterials.PNG)

## Selection

If an entity is selectable in Aquaticlysm, it inherits from the 'Selectable' abstract class (see chapter '05. Agents').
When an object is Selectable, it gains the ability to be selected in the game. To aid readability, the object enables and disables a shader based on whether it is selected or not.