# Art, interface, and sound

## Art direction and asset production

Choose a visual direction and test it in a static mockup at the game's actual framing before producing a full asset set.
Use the game's landmarks, silhouette shapes, and lighting as the reference when generating new artwork.
Ask for isolated transparent assets when the art will be used as live sprites and specify consistent cell sizes, orientation, scale, and padding for atlases.
Inspect the atlas at the real gameplay size for opaque background pixels, clipped limbs, inconsistent scale, and outlines that disappear against the scenery.
Align animation frames to a stable foot or body anchor and vary poses through the cycle without shifting that anchor unintentionally.
Keep environment layers, UI overlays, and gameplay sprites as independent resources so each can be tuned in Godot.
Use the target visual style to choose texture filtering and display scale, then inspect the result at the actual window size.
For a requested approval step, show the selected concept or alternatives and finish unrelated work while waiting for the user's choice.

## Game interface and motion

Design title and pause screens around the actions the player needs, using readable contrast, clear focus indicators, and visible selection.
Use live buttons or controls over menu artwork to support pointer and keyboard input, focus movement, and settings changes.
Test that cancel returns to the expected state and that resuming a run does not leave a movement input stuck.
Keep hazard silhouettes legible against both day and night backgrounds and leave space around the HUD during active play.
For reduced motion, try a stable horizon, restrained camera acceleration, quieter foreground movement, and fewer particles or flashes.
Ask the player to assess comfort after a change and use frame captures to verify the visual behavior you changed.

## Audio and music

Play event cues at their gameplay source, such as a pickup at collection and a landing cue at ground contact.
Search for original recordings and retain the creator, source URL, license, and any required attribution when adding outside audio.
Use a separate music player so pauses, menu transitions, and active gameplay can change the mix without needlessly restarting the track.
For a supplied theme, inspect its beginning and ending, remove any long fade or silence that interrupts the loop, and align the join to the beat when the material supports it.
Keep a source recording when appropriate and verify the resulting loop in the actual game after encoding or editing.
Mix music below essential gameplay cues and use distance or state to control sustained effects such as nearby fire.
