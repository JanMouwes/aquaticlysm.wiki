# Goal Driven Behaviour

Each agent has a high-level composite goal ThinkGoal, that the agent uses to determine whether it needs to meet a specific strategy. Since forming a strategy the agent could need bigger goals like Build a Boat and smaller tasks like Get Wood, the goal system inherits a class BaseGoal. Then to create a strategy the agents composite goal creates a list of sub goals it needs to meet in order to succeed.

ThinkGoal gets an instance of the agents PlayerScript to determine whether the agent has needs that it needs to attend to. If a need is not currently being taken care of, it is added to the sub goal list.

`        if (_playerScript.energyLevel < 10 && gameObject.GetComponent<RestGoal>() == null)
        {
            RestGoal restGoal = gameObject.AddComponent<RestGoal>();
            AddSubGoal(restGoal);
        }`


