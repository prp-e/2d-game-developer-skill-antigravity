# Debugging and verification

## Trace the player-visible symptom

Reproduce the issue through the normal player entry point and record the smallest sequence that triggers it.
Capture the relevant input, game state, simulation values, and rendered behavior until you can identify the first boundary that differs from expectation.
For a movement issue, compare world position, camera offset, and screen projection before changing controls or physics.
For a collision issue, inspect the bounds at the failure frame and compare the same encounter at the slowest and fastest supported pace.
For a build issue, distinguish asset import, export configuration, signing, packaging, publication, and download as separate failure points.
Change the narrowest cause you can demonstrate and reproduce the original scenario with fresh evidence after the fix.

## Choose checks that prove the result

Check launch, input, the primary mechanic, pause and resume, end of run, and restart when changing the full player flow.
Add focused boundary checks for the exact regression, such as a pickup resolving once, a day rolling over, or a pause menu leaving the run cleanly.
Use a stepped game clock or fixed test coordinates to verify long-running phases without skipping the code that transitions into them.
Use screenshots or recordings to check animation anchors, obscured hazards, motion comfort settings, and menus at a representative size.
Check persistence with temporary test data or preserve and restore the existing save when the test genuinely needs it.
Test an audio loop across the actual playback boundary and verify that playback continues in the expected state.
Match each final claim to a fresh command, observation, or result and state any platform or behavior that remains untested.
