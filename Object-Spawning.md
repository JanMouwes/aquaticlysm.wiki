Creating and destroying GameObjects is already a relatively easy task in Unity. However, to facilitate the needs of Aquaticlysm, some additional functionality is needed. 

The **PrefabInstanceManager (PIM)** is responsible for easily instantiating and destroying prefabs in the game.
There is only one single instance of the PIM available at a time, which can be accessed through `PrefabInstanceManager .Instance`.

When a GameObject gets instantiated, it is assigned a unique ID by Unity. The PIM uses this ID as a key within a dictionary in which the GameObject will be stored. The ID is used to identify the entities and can also be used to destroy the game object by calling `PrefabInstanceManager.DestroyEntity()`.

# Using the PrefabInstanceManager
Every implementation should follow the following guidelines:

* Make public GameObjects and drag your prefabs into them via the inspector.
* Make sure to call the `DestroyEntity` function within the _PrefabInstanceManager_ when deleting GameObjects.

## Usage
There are a couple of ways to spawn game objects.

### Spawning prefab instances

```c#
PrefabInstanceManager.Instance.Spawn(prefab, Vector3.zero);
```

The above code instantiates a GameObject within the scene at (0, 0, 0). However, now there is no way of accessing the game-object, so it cannot be destroyed either.

To actually use the GameObject it needs to be stored, like so:


```c#
GameObject entity = SpawnController.Instance.Spawn(prefab, Vector3.zero);
```

The Spawn function returns an instance of a prefab in the form of a GameObject.
The **prefab** parameter is used to spawn an instance of a given prefab. A Script that would utilize the PIM would contain all the prefabs that the user wants to instantiate instances of locally. 

### Getting instances via ID

A GameObject is always retrievable by calling `SpawnController.Instance.GetEntity()`.

```c#
GameObject gameObject = SpawnController.Instance.GetEntity(id);
```

This returns a GameObject which is manipulatable by the programmer. The GameObject can also be stored, but always make sure that you keep track of the object's ID.

### Destroying entity instances
Destroying a GameObject is a matter of calling `SpawnController.DestroyEntity()` with the object ID as a parameter:

```c#
SpawnController.Instance.DestroyEntity(id);
```

## Selectables
Selecting objects can be achieved by adding the selectable component to the object. All the selectable objects will be automatically registered in the selection controller. From this point onwards the selectable controller will be aware of the object and further action is possible.

## Prefabs
The SpawnController makes working with prefabs easier, because any prefab can be inserted and be spawned and destroyed. 