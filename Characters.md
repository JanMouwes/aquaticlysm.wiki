Characters are spawnable prefabs within Aquaticlysm. They contain pathing logic and implement Goal Driven Behaviour.

## Character-script
The Character-prefab contains the Character-script. This script holds all character-related information, such as the *energy level*, as well as the highest of the goals for goal-driven behavior.

![Character Class](https://i.imgur.com/5vGRb1f.png)

## Actions
Characters and other selectable entities within Aquaticlysm need a way to deal with different actions and orders. When a particular Selectable is selected, and the player right clicks an object, the Selectable entity needs to know what type of object is clicked and will determine an appropriate action based on the clicked entity.

### Usage
The SelectionController keeps track of all currently selected entities.
The ActionController loops through these entities inside its Update() function.

```C#

if (Input.GetButtonDown("RightMouseButton"))
{
    if (!EventSystem.current.IsPointerOverGameObject())
    {
        // Set the priority with the shift click.
        _priority = Input.GetButton("Shift");
                
        // Use a raycast to register a game object and send the data to the selected entities.
        if (Physics.Raycast(Camera.main.ScreenPointToRay(Input.mousePosition), out _hit, 100))
            SelectionController.selectedEntities.ForEach(s => s.ActionHandler(_hit.collider.gameObject.tag, _hit.point, _priority));
    }
}

```

This makes the ActionController responsible for detecting events like button clicks and to subsequently send these events to the individual selectables so that these can handle them.

#### ActionHandler

To add the ability to be selected, a GameObject needs to implement the interface `ISelectable`. 
This interface enforces an implementation of the `ActionHandler` function, which is called when the ActionController detects an action.

The ActionController will send the tag of the entity that has been registered as clicked. This gives the implementation of the Selectable the responsibility to handle events individually.

#### Adding goals
Since implementation of action handling is up to individual selectables, the Character class has its own unique way to handle a large amount of different actions.

The Character class uses a dictionary to associate tags with goals.
```C#
// A dictionary with all the possible actions for the characters.
private static Dictionary<string, Func<GoalCommand, IGoal>> _actions;
```
If the tag sent by the ActionController exists within the dictionary, the linked goal is added to the Character's AI GoalBehaviour.
This is achieved by utilizing a function delegate class `Func<GoalCommand, IGoal>`. This calls the function like this:
```C#
public void ActionHandler(string tag, Vector3 position, bool priority) 
{
    if (_actions.ContainsKey(tag))
    {
        // Set the goal with the current data.
        _goaldata.Position = position;
        IGoal goal = _actions[tag].Invoke(_goaldata);
        
        // Add the goal to the brain.
        if (priority)
            _brain.AddSubGoal(goal);
        else
            _brain.PrioritizeSubGoal(goal);
    }
}
```
Associating goals to different actions is made considerably accessible. To add a goal to this list, do the following inside the `InitGoals()` function:

```C#
private static void InitGoals()
{
    Func<GoalCommand, IGoal> goal;

    goal = input => new MoveTo(input.Owner, input.Position);
    _actions.Add("Walkway", goal);
        
    goal = input => new Rest(input.Owner);
    _actions.Add("Rest", goal);
}
```

In this particular case, goal is a `Func<GoalCommand, IGoal>` object, and input is a `GoalCommand` object.
Because the `Func<T,T>` class only allows for a single parameter as input, all the necessary input for every possible Goal is wrapped inside a single class called `GoalCommand`.

![GoalCommand](https://i.imgur.com/EF3SBiO.png)

If a goal needs additional information, this can simply be added to the GoalCommand class.