# Goal Driven Behaviour

Each agent has a high-level composite goal **ThinkGoal**, that the agent uses to determine whether it needs to meet a specific strategy. Since forming a strategy the agent could need bigger goals like constructing a boat and smaller tasks like gathering wood. 

The goal system inherits a class **BaseGoal**. Then to create a strategy the agent's composite goal creates a list of subgoals it needs to meet in order to succeed.

![Goal system](https://github.com/JanMouwes/aquaticlysm/blob/master/docs/GoalDrivenBehaviour.png)

The goal system makes use of methods `Activate()`, `Process()` and `Terminate()`. The `Activate()` function initializes the state of the goal and sets other useful information into place.

```C#
public override void Activate() 
{ 
   GoalStatus = GoalStatus.Active; 
   _playerScript = GetComponent<PlayerScript>(); 
}
```

Processing the goal itself is a more complicated method and includes all necessary subgoal processing and checking for what needs to be done to meet this goal and when it is successful or failed. After successful attempt to meet the goal, Terminate is called to set the status correctly and clean up other matters that need it, for example setting up a new target for the agent and to destroy unnecessary instance of a goal.
```C#
public override void Terminate()
{
   GoalStatus = GoalStatus.Completed;
   _playerScript.agent.SetDestination(new Vector3(0, 1.63f, 0));
   Destroy(this);
}
```

**ThinkGoal** gets an instance of the agent's `PlayerScript` to determine whether the agent has needs that it needs to attend to. If a need is not currently being taken care of, it is added to the subgoal list and so the agent gets a new goal.

```C#
if (_playerScript.energyLevel < 10 && gameObject.GetComponent<RestGoal>() == null) 
{ 
   RestGoal restGoal = gameObject.AddComponent<RestGoal>();
   AddSubGoal(restGoal);
}
```


