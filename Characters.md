Characters are spawnable prefabs within Aquaticlysm. They contain pathing logic and implement Goal Driven Behaviour.

## Character-script
The Character-prefab contains the Character-script. This script holds all character-related information, such as the *energy level*, as well as the highest of the goals for goal-driven behavior.

![Character Class](https://i.imgur.com/5vGRb1f.png)

## Actions
Characters and other selectable entities within Aquaticlysm need a way to deal with different actions and orders. When a particular Selectable is selected, and the player right clicks an object, the Selectable entity needs to know what type of object is clicked and will determine an appropriate action based on the clicked entity.

### Usage

* SelectionController
* Tag
* ActionHandler
* GoalCommand

The ActionController loops through all the currently selected entities inside its Update() function. 

```C#

if (Input.GetButtonDown("RightMouseButton"))
{
    if (!EventSystem.current.IsPointerOverGameObject())
    {
        // Set the priority with the shift click.
        _priority = Input.GetKey(KeyCode.LeftShift) 
                 || Input.GetKey(KeyCode.RightShift);
                
        // Use a raycast to register a game object and send the data to the selected entities.
        if (Physics.Raycast(Camera.main.ScreenPointToRay(Input.mousePosition), out _hit, 100))
            SelectionController.selectedEntities.ForEach(s => s.ActionHandler(_hit.collider.gameObject.tag, _hit.point, _priority));
    }
}

```
#### ActionHandler
> Implementation depends on individual classes...

#### Adding goals

#### GoalCommand
![GoalCommand](https://i.imgur.com/EF3SBiO.png)