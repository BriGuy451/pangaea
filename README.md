# AI Directed Study Pangaea (Unreal Engine 5 for Beginners)
Information for anyone who wants a quick understanding of this Unreal Engine beginner project. Readme is focused on explaining the AI based entities and main factors for the interactivity within the project. For overall information on the chapters of the book, checkout the `README_SURPLUS.md` file.

![Desert Castle Map Image](./Readme_Images/dc_static.png)

## Project Information
A guided project focused book where we make the game: **Pangaea**, which includes the following:
- Main Maps: **Third Person Map** and **Desert Castle**.
- Main Enemy Type: **Troll** (Warrok & Boss)
- Player Entity: **Hero**

The book covers a wide range of beginner topics for Unreal Engine and blueprints: What is covered can be seen in the `README_SURPLUS.md` document within this repository.

Unreal Engine Details
- Unreal Engine Version: `5.6.1`
- Blueprint Project

## Technical Overview (AI Focused)

### Warrok
Troll enemy where the AI is implemented using Unreal Engines built-in **Behavior Tree** system.

#### Behavior Tree [BT_Warrok]

- Creates patrol, chase, and attack pseudo-states utilizing selectors and sequences.
- Uses the blackboard asset `BB_Warrok`.
- Custom behavior tree tasks made through blueprint: `Warrok_CheckAction`, `Warrok_Patrol`, `Warrok_Attack`.
- `Warrok_CheckAction`: determines what animation should be playing by utilizing Warrok's Animation Blueprint.
- `Warrok_Patrol`: Uses its spawn location and randomly obtains reachable point within a radius, which Warrok then moves to. Spawn location blackboard key is set in the AIController blueprint `AC_Warrok`.
- `Warrok_Attack`: Once in range of the player, randomly chooses 1 of the 2 attack animations to perform on the player.
- There is no specific chase task because the behavior tree is continually checking if the Player has been 'seen' by Warrok and utilizes Unreal built-in `MoveTo` task. This is done with the Perception System, where the Warrok blueprint (`BP_Warrok`) implements sight perception updates, updating proper data upon successfully seeing Player that contains a perception stimuli source component within it.

#### AI Controller [AC_Warrok]

- Runs the behavior tree for Warrok.
- Assigns the `InitLocation` variable that Warrok uses for finding random destination in it's patrol.

#### Warrok Blueprint [BP_Warrok]

- Includes use of 3 event methods: `EventBeginPlay`, `OnTargetPerceptionInfoUpdated`, and `EventAnyDamage`
- `EventBeginPlay`: Spawns hammer to hand socket and sets health value.
- `OnTargetPerceptionInfoUpdated`: Uses sight perception to check whether the Player (BP_Hero) is seen. If so, sets Warrok's blackboard variable **PlayerTarget** to the Player.
- `EventAnyDamage`: Determines what animation to play for Warrok upon being hit by the player. Either will be damaged or play the death animation if health is empty. Will also update the health bar in the **Desert Castle** level.

### Boss

Boss is essentially an exact replica of Warrok. The difference is in the animations, model, and weapon used. The blueprint graph for `BP_Boss`, `AC_Boss`, `BT_Boss`, `BB_Boss`, and the behavior tree tasks are exactly the same.

### Hero
Player character that is used throughout the project.

#### Hero Blueprint [BP_Hero]

Events: `EventBeginPlay`, `EventTick`, `EnhancedInputAction Action_Attack`, `EnhancedInputAction Action_Move`, `EnhancedInputAction Action_Hero_Look`, `EventAnyDamage`

- `EventBeginPlay`: Sets the starting animation for the Hero player character. Attaches the Sword to the appropriate socket of the Hero model. Sets the health of the Hero player character.
- `EventTick`: Synchronizes movement animations with the Hero player characters velocity, which is fueled by player input.
- `EventAnyDamage`: Determines what animation should play on successful hit/damage. Decreases Hero player characters health if not already dead. Shows failure screen if player is dead. Updates the Hero health bar upon successful damage.
- `EnhancedInputAction Action_Attack`: Performs the attack animation that swings the sword.
- `EnhancedInputAction Action_Move`: Moves the Hero character based WASD inputs that correlate to x-axis and y-axis
- `EnhancedInputAction Action_Hero_Look`: Performs camera rotation.