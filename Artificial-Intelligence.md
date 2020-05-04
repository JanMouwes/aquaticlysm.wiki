# Goal Driven Behaviour

Each agent has a high-level composite goal ThinkGoal, that the agent uses to determine whether it needs to meet a specific strategy. Since forming a strategy the agent could need bigger goals like Build a Boat and smaller tasks like Get Wood, the goal system inherits a class BaseGoal. Then to create a strategy the agents composite goal creates a list of sub goals it needs to meet in order to succeed.

The goal system makes use of methods Acitvate(), Process() and Terminate(). Activation is for initializing the state of the goal and setting other useful information into place.

`    public override void Activate()
    {
        GoalStatus = GoalStatus.Active;
        _playerScript = GetComponent<PlayerScript>();
    }`

Processing the goal itself is a more complicated method and includes all necessary sub goal processing and checking for what needs to be done to meet this goal and when it is successful or failed. After successful attempt to meet the goal, Terminate is called to set the status correctly and clean up other matters that need it, for example setting up a new target for the agent and to destroy unnecessary instance of a goal.

`    public override void Terminate()
    {
        GoalStatus = GoalStatus.Completed;
        _playerScript.agent.SetDestination(new Vector3(0, 1.63f, 0));
        Destroy(this);
    }`

ThinkGoal gets an instance of the agents PlayerScript to determine whether the agent has needs that it needs to attend to. If a need is not currently being taken care of, it is added to the sub goal list and so the agent gets a new goal.

`if (_playerScript.energyLevel < 10 && gameObject.GetComponent<RestGoal>() == null) { 
RestGoal restGoal = gameObject.AddComponent<RestGoal>();
AddSubGoal(restGoal);
}`


