# Godot implementation

## Scene and project setup

Choose a base viewport and test the scaling behavior at the intended window size and aspect ratio.
Use Input Map actions for gameplay when input needs to support remapping, multiple devices, or shared handling across scenes.
Keep the main scene responsible for entering the game and use reusable scenes for behaviors that recur across characters, hazards, or levels.
A player that needs built-in collision response can use `CharacterBody2D`, while pickups and triggers can use `Area2D`.
Simple custom drawing and collision rectangles can fit a small project when they keep the gameplay and rendering easy to inspect.

## Simulate in world coordinates

Advance movement and collision logic in `_physics_process(delta)` at a fixed tick rate.
With `CharacterBody2D.move_and_slide()`, supply velocity in units per second and let Godot apply the physics timestep to movement.
With custom motion, update velocity from acceleration and integrate position with the timestep once.
On a jump, set an upward velocity and apply gravity until the player lands.
For a slide, lower the collision shape while preserving the player's contact with the floor.
Resolve a coin or damaging contact once per encounter so repeated overlap across ticks cannot inflate rewards or drain health.
At top speed, verify that hazards have a realistic clearance window and that fast movement cannot skip collision checks.

## Project the world onto the screen

Keep the player, obstacles, and terrain on a common world coordinate system and use the same camera transform to draw them.
For a custom renderer, compute screen position by subtracting the camera position from world position.
If motion looks uneven, interpolate visual transforms between physics ticks while keeping collision checks on simulation state.
Reset interpolation history when teleporting, restarting, or changing scenes so the view cannot sweep through invalid positions.
Use separate parallax rates for distant scenery and near layers, and inspect how those rates feel once the game accelerates.
When players report discomfort, soften peripheral movement and contrast while keeping the player and hazards visibly grounded in the same world.

## Progression and game states

Teach one mechanic at a time with an encounter the player can read at the current speed.
For an endless runner, spawn patterns ahead of the player and retire them behind the camera.
Measure reaction time between hazards in seconds as well as distance, since the usable window shrinks as speed rises.
Use a seeded random sequence when testing whether a generated obstacle combination is repeatable and solvable.
Represent title, active play, pause, and end-of-run states explicitly so only the relevant controls and clocks run in each state.
When saving settings and records under `user://`, separate durable progress from run state and preserve older saves when changing the game's title.

See [Godot's 2D documentation](https://docs.godotengine.org/en/stable/tutorials/2d/index.html) and [physics interpolation guide](https://docs.godotengine.org/en/stable/tutorials/physics/interpolation/physics_interpolation_introduction.html) for the corresponding engine APIs.
