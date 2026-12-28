# Making a fold predictable

[Project](README.md) · [Design journal](PROCESS.md)

## One geometry for preview and outcome

A Blender round trip tested a 160 × 120 × 1.8 mm sheet with the pivot at the midpoint of its crease. Position, normal and UV checks helped catch changes that a still render could hide.

In the browser, the preview reflects the paper profile across the crease. The puzzle evaluates the reflected shape. A useful regression test exchanges the two snow profiles while keeping their labels. The accepted solution must move with the geometry.

In the desert, a ray intersects a deflector segment and the flow width determines overlap. The visible grains illustrate the result. Their frame rate cannot decide whether the steps are clear.

## Debugging the dark winter page

The page stayed dark until someone clicked the lantern. A timer started at negative infinity. Feeding the elapsed value to a sine calculation produced an invalid light intensity. Guarding inactive timers brought the first frame back to the same brightness range as the settled scene. The test now checks entry and reset without touching the lantern.

## A performance snapshot

Internal stage 19 measurements at 1280 × 720 on Intel Iris Xe with D3D11 and audio enabled.

| Sequence | Chrome | Edge |
| --- | --- | --- |
| Final restoration, 9.85 s | 60.0 fps | 60.0 fps |
| Closing sequence, 15 s | 60.0 fps | 60.0 fps |
| Longest interval during closing | 16.9 ms | 21.8 ms |

These are browser animation callback rates on one machine. They do not measure physical display output. Tests also tracked WebGL resource counts across ten resets. Stable counts alone cannot establish total memory usage. Later branding changes are outside this benchmark.
