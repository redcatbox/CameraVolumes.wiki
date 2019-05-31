There are few things that should be implemented/fixed:

Done
> 1. in this implementation, camera volume actor is kinda static. This is because all calculations based on this parameters which are calculated once in editor:
> - CamVolWorldMin
> - CamVolWorldMax
> - CamVolWorldMinCorrected
> - CamVolWorldMaxCorrected
> So, to make dynamic camera volume, which can be moved, this parameters must be calculated every tick.

Done
> 2. I have one monitor 1920x1200 (16x10), and when I run game with camera aspect ratio 16*9 in full screen, I've noticed that camera blocking on closed sides calculated with some offset.
> I think this is because calculations based on camera aspect ratio, but should be corrected to screen aspect ratio.

Done
> 3. Add ability to override rotation in volume for movable camera.

Unnecessary
> 4. Add config for side-scroller/top-down implementation switch.

Done
> 5. Paper2D integration?

Done
> 6. Investigate orthographic camera

Done
> 7. Add ability to modify camera volumes during runtime

Done
> 8. Improve system to use in not only side-scroller games.

Done
> 9. Need to add some spring arm like tracing for camera component

Done
> 10. Improve third-person orbit camera integration