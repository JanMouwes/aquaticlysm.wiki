Creating and destroying GameObjects is already a relatively easy task in Unity. However, to facilitate the needs of Aquaticlysm, some additional functionality is needed. 

The SpawnController is responsible for instantiating and destroying entities in the game. 
There is only one single instance of the SpawnController available at a time, which can be accessed through `SpawnController.Instance`. 

The SpawnController assigns a unique ID to every instantiated GameObject. This ID is returned when calling `SpawnController.Spawn()`. The ID is used to identify the entities and can also be used to destroy the game object by calling `GameController.DestroyGameObject()`.

# Using the SpawnController
Every implementation should follow the following guidelines:

* When spawning a GameObject, save the ID locally.
* Make public GameObjects and drag your prefabs into them via the inspector.

## Usage
There are a couple of ways to spawn game objects.

### SpawnController.Spawn
```c#
SpawnController.Instance.Spawn(prefab, Vector3.zero);
```

The above code instantiates a GameObject within the scene at (0, 0, 0). However, now there is no way of accessing the game-object, so it cannot be destroyed either.

To actually use the GameObject the ID needs to be stored, like so:

```c#
int id = SpawnController.Instance.Spawn(prefab, Vector3.zero);
```

The ID is now stored and can be used to retrieve the game-object with `SpawnController.GetGameObject()`:

```c#
GameObject gameObject = SpawnController.Instance.GetGameObject(objectID);
```

This returns a GameObject which is manipulatable by the programmer. The GameObject can also be stored, but always make sure that you keep track of the object's ID.

### SpawnController.SpawnTuple
If the programmer knows that the GameObject needs to be accessed continuously, it might be better to store the GameObject directly. `SpawnController.SpawnTuple()` returns a Tuple that contains the object ID and the GameObject itself.

```c#
Tuple<int, GameObject> tupleObject = SpawnController.Instance.SpawnTuple(prefab, Vector3.zero);
```

The programmer can now simply call `tupleObject.Item2` to access the GameObject.

### SpawnController.DestroyGameObject
Destroying a GameObject is a matter of calling `SpawnController.DestroyGameObject()` with the object ID as a parameter:

```c#
DestroyGameObject(objectId);
```

Or, using a Tuple:

```c#
DestroyGameObject(tupleObject.Item1);
```

## Selectables
Selecting objects can be achieved by adding the selectable component to the object. All the selectable objects will be automatically registered in the selection controller. From this point onwards the selectable controller will be aware of the object and further action is possible.

## Prefabs
The SpawnController makes working with prefabs easier, because any prefab can be inserted and be spawned and destroyed. 