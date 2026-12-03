# Unreal Engine 5 for Beginners
Explains what was covered in each chapter throughout the book.

## Chapter 1 Setup Unreal Engine and Introduction
- Introduces Unreal Engine and the concept of what a game engine is and why they exist.
- Walkthrough of Epics Game Launcher and Unreal starting page.
- How to create a project.
- How an Unreal project is structured upon creation.
- Core Unreal project configuration explanation (Maps, Modes) 

## Chapter 2 Level Prototyping (Bridge & Castle)
- The concept of Level Prototyping. Greyboxing, Blockout, etc
- Introduction into Mesh modeling tools offered within Unreal Engine.
- General explanation of the Unreal Editor, it's layout, and what individual panels within mean.
- Creating primitive level geometry objects provided by Unreal.
- Lighting: light types and light mobility.
- Ambient Environment creation workflow using skyboxes, fog system, and volumetric cloud system provided in Unreal.
- Creation of Levels in Unreal.
- Traversing through the viewport to inspect and move around a level.
- Coordinate Spaces: World and Local
- Editing Mesh topology with Polygon Group edit ability.
- Editing Mesh topology with logical and conditional operators to create new mesh

## Chapter 3 Blueprints & Materials
- Explanation of node-based visual logic system known as Blueprint.
- Blueprint types and the Unreal parent classes they inherit from.
- Introduction into the Unreal Gameplay Framework.
- EventGraph, Functions, Variables that exist within the Blueprint Editor window.
- Sequences, branches, loops, and other logic control/flow structures.
- Explanation of the wiring color scheme that explains the Blueprint execution and data flow.
- Material Graph which is similar to Blueprint, except for visuals in relation to in-game Actor objects.
- Introduction into Unreal's physically based rendering system.

## Chapter 4 Creating Hero Character, Character Blueprint, Animation Blueprint
- Asset Name Standardization 
- Hero Blueprint
    - Importing Assets 
        - Hero Model with Skeleton, Textures
        - Sword Model, Textures
    - Setting up Materials
    - Spawning Player with Blueprint Events
    - Attaching Animation Blueprint to drive Hero Animations
    - Referencing Animation Blueprint within Hero Blueprint to modify animation blend value.
    - Attaching Sword to socket made within Hero skeleton
- Animation Blueprint
    - Creation of Animation Blueprint
    - Syncing Hero Skeleton to Animation Blueprint
    - Import of Hero Animations
    - Creation of State Machine that controls animations playing
    - Animation Blueprint Editor overview
- Creation of 1D Blend Space to blend animations depending on Animation Blueprint variable.

## Chapter 5 Player Input System, Blueprint Functions, GameMode
- Player Input System
    - Input Action
    - Input Mapping Context
- PlayerController
- Blueprint Functions
    - Input/Output Parameters
    - Attack Function
    - Look Function
    - Move Function
- GameMode
- World Settings
- SpringArm and Camera

## Chapter 6 AI Character, AI Controller, Behavior Tree, NavMesh, Perception
- AI Controller
- Unreal Navigation Mesh, NavMesh Bounds Volume Actor, Unreal Provided Movement Functions
- Behavior Tree
    - Behavior Tree Tasks (Built-in, Custom)
    - Sequence, Selector Nodes
    - Decorators
- Blackboard: Keys & Values, Accessing & Assigning Values Programmatically
- AIPerception: Sight, Hearing | Stimuli Source
- Animation Blueprint, Blend Space 1D
- Events: AnyDamage, Execute AI, Animation Notify, AIPerceptionUpdate
-New Nodes: Finish Execute, RandomInteger

## Chapter 7 User Interface, Widget Blueprints, Unreal Motion Graphic
- What is Unreal Motion Graphic
- What are Widget Blueprints
- The Unreal Motion Graphic Windows and Panels
- Widget EventGraph to Connect UI to Game Data
- General UI Components used with Widget Blueprint
- The Canvas Component, Anchors, and Pivot Points
- Layout and Placement Guidelines
- Image, Text, Vertical Box Component
- Attaching Widget Blueprint to Level within the Level Blueprint using Create Widget Node

## Chapter 8 Gameplay Mechanics: Mission & Objectives, Weapon Damage, HUD Integration, Override World Settings, Spawner & Spawning, Trigger Volumes
- Level Design to Desert Castle
- Enemy Blueprint Placement
- Spawning enemies dynamically vs Static enemy placement
- Randomize boss spawning
- Mission and Objective tracking logic
- Triggers to spawn enemies on overlap
- Weapon collision setup for only pawns
- Hero, Trolls damage logic for weapons
- Integration for HUD health bars, enemy images during combat, and game end text
- Minimal use of timeline for gate that is supposed to be worked on in Chapter 9 

## Chapter 9 Creating Cinematics & Cut-Scenes
- Key difference and importance of Level Sequence Asset and Level Sequence Actor
- What the Sequencer is within Unreal Engine
- The layout of the Sequencer Editor: Track List, Timeline, Toolbar, Playback
- Timeline includes: Track Lanes, Keyframes, Scrubbing
- Interpolation & Interpolation Modes for values in-between keyframes within a track lane.
- The differences between Cinematic Camera and Gameplay Camera.
- Using the CineCameraActor to create a Cinematic Camera for the level.
- Blending the Cinematic Camera to the Gameplay Camera once the Sequence is complete.
- Blending sequence animations in the timeline
- Binding Static Hero Character for Sequence to Runtime Hero Instance when the Sequence ends.

## Chapter 10 Polish Game, Audio, VFX, Package & Build
- Audio (Simple) - Adding OneShot to play during attack animation.
- NiagraSystem (Particle System)
    - Add Emitter for Trail Ribbon, used for player attack animation.
- How to build and package application for Windows
    - Setting the maps that are included in the build.
    - Setting start map of the build.
- A small introduction into executing Unreal console commands through blueprints.