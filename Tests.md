## Play tests

| #? | Template |
| :-- | :-- |
| **Scenario** | - |
| **Exceptions** | - |

| Date | Findings |
| --- | :-- |
| - | - |

***

| #2 |  Camera Movement |
| :-- | :-- |
| **Scenario** | The player presses `W, A, S, or D` which moves the camera in the corresponding direction. |
| **Exceptions** |  |

| Date | Findings |
| --- | :-- |
| - | - |

***

| #3 | Camera Zooming |
| :-- | :-- |
| **Scenario**  | The player `scrolls` forwards or backwards on the mouse which zooms and tilts the camera in or out relative to an anchor point on the ground. |
| **Exceptions** |   |

| Date | Findings |
| --- | :-- |
| - | - |

***

| #4 | Camera Orbiting |
| :-- | :-- |
| **Scenario** | The player presses `Q or E` to orbit the camera clockwise or counterclockwise. |
| **Exceptions** | - |

| Date | Findings |
| --- | :-- |
| - | - |

***

| #5 | UI Overview |
| :-- | :-- |
| **Scenario** | The user interface is responsive in different aspect ratio’s and visible on the screen. |
| **Exceptions** | - |

| Date | Findings |
| --- | :-- |
| 22-04-2020 | The user interface scales perfectly with the different resolutions. It might be a bit to big in smaller resolutions but I still have to encounter someone who uses a resolution smaller than 720p. |

***

| #22 | Units move to specified position |
| :-- | :-- |
| **Scenario** | The play field has a boat which can move to its set destination, which is done by a `left mouse click`. |
| **Exceptions** | - |

| Date | Findings |
| --- | :-- |
| 20-04-2020 | The boat moves as intended the left mouse click to set the destination works with a limited range of 100. |
| 14-05-2020 | This has now been integrated in `#29`. |

***

| #24 | Character spawning |
| :-- | :-- |
| **Scenario** | Spawn a prefab instance through the PrefabInstanceManager |
| **Exceptions** | - |

| Date | Findings |
| --- | :-- |
| 14-05-2020 | Successful spawning of prefab |

***

| #24 | Character destroying |
| :-- | :-- |
| **Scenario** | Destroy a prefab instance through the PrefabInstanceManager |
| **Exceptions** | - |

| Date | Findings |
| --- | :-- |
| 14-05-2020 | Successful destroying of prefab |

***

| #28 | Character AI Goals |
| :-- | :-- |
| **Scenario** | Character is idle until it’s energy level drops enough for it to need some rest. It then goes to the resting place to rest and when done, moves back out. |
| **Exceptions** | - |

| Date | Findings |
| --- | :-- |
| 04-05-2020 | For now this simple prototype, the goaling system works well. As suspected the character automatically detects when it needs rest and moves to the resting place and also gets rid of the rest goal after meeting it. |
| 14-05-2020 | This system has been improved in `#29`, there are more options now. |

***

| #29 | Character Actions |
| :-- | :-- |
| **Scenario** | You select a character and then use the  `right mouse button` to click on an intractable object(Docks, Farms, Fisheries, etc...). Then the character should move to that place and interact with it. |
| **Exceptions** | If the interaction between the character and the intractable object is not defined nothing will happen. |

| Date | Findings |
| --- | :-- |
| 14-05-2020 | Everything seems to work as intended. |

***

| #35 | Basic Water |
| :-- | :-- |
| **Scenario** | The environment is loaded and water is generated with waves and shadows. |
| **Exceptions** | - |

| Date | Findings |
| --- | :-- |
| 15-05-2020 | Water seems to be there with waves and all, but the waves might go through the objects. |

***

| #36 | Character Class |
| :-- | :-- |
| **Scenario** | There is a base character that can be used for all kind off things. |
| **Exceptions** | - |

| Date | Findings |
| --- | :-- |
| 14-05-2020 | It's minimal but works. |

***