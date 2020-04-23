Creating and destroying GameObjects is already a relatively easy task in Unity. To facilitate the needs of Aquaticlysm, some additional functionality is needed. 

A single GameObject called the SpawnController is needed inside a scene to instantiate and destroy entities in the game. 
The SpawnController itself is a Singleton, meaning there is only a single instance of it running at a time. The Controller keeps track of all the GameObjects that it has created inside of a Dictionary, with an integer as the key and a GameObject as its corresponding value. The SpawnController assigns a unique ID to every created GameObject. This ID is received when the _Spawn_ function is called and is also used to destroy the game object later.

# Working with the SpawnController
The SpawnController is very easy to work with. This controller is responsible for spawning and destroying game objects and keeping track of all of them. Using the controller is up to the programmer, as each individual implementation can differ.

Every implementation should follow the following guidelines:

* When spawning a GameObject, save the ID locally.
* Make public GameObjects and drag your prefabs into them via the inspector.

## Using the SpawnController
There are a couple of ways to Spawn game objects.

### Spawn
```c#
SpawnController.Instance.Spawn(prefab, Vector3.zero);
```

The above code instantiates a GameObject within the scene at the desired _Vector3_ position and adds it to the SpawnController Dictionary. This works, but now there is no of accessing the object or eventually destroy it.

To actually use the GameObject the ID needs to be stored locally, like so:

```c#
int objectID = SpawnController.Instance.Spawn(prefab, Vector3.zero);
```

The ID is now stored locally and can be accessed with the _GetGameObject_ function:

```c#
SpawnController.Instance.GetGameObject(objectID);
```

This returns a GameObject which is manipulatable by the programmer. The GameObject can also be stored, but always make sure that you keep track of the object ID.

For storing multiple GameObjects, a data structure like a list or array is used.

### SpawnTuple
If the programmer knows that the GameObject needs to be accessed continuously, it might be better to store the GameObject locally. The function _SpawnTuple_ returns a Tuple with the object ID and the GameObject.

```c#
Tuple<int, GameObject> tupleObject = SpawnController.Instance.SpawnTuple(prefab, Vector3.zero);
```

The programmer can now simply call `tupleObject.Item2` to access the GameObject.

### Destroy
Destroying a GameObject is a matter of calling the _DestroyGameObject_ function with the object ID as a parameter.

```c#
DestroyGameObject(objectID);
```

Or, if using a Tuple:

```c#
DestroyGameObject(tupleObject.Item1);
```

## Prefabs
The SpawnController makes working with prefabs easier, because a tailormade implementation can be built in accordance to the needs of a given situation. Any prefab can be inserted and can subsequently be spawned and destroyed. 
The Spawn functions take a _GameObject_ as a parameter. This parameter is explicitly meant to be a prefab.