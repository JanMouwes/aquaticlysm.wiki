Creating and destroying GameObjects is already a relatively easy task in Unity. To facilitate the needs of Aquaticlysm, some additional functionality was needed. 

A single GameObject called the SpawnController is needed inside a scene to instantiate and destroy entities in the game. 
The SpawnController itself is a Singleton, meaning there is only a single instance of it running at a time. The Controller keeps track of all the GameObjects that it has created inside of a Dictionary, with an integer as the key and a GameObject as its corresponding value. The SpawnController assigns a unique ID to every created GameObject. This ID is received when the _Spawn_ function is called and is also used to later destroy the game object.

## Working with the SpawnController

### Calling the _Spawn_ function