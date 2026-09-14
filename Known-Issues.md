# Known Issues

Problems that are already understood, along with the reason and, where one exists, a workaround.
If your problem is not listed here, please report it on the [Issues](Issues) page instead.

## Cutscene letterbox bars show a thin line of bleed at wide resolutions

During scripted in engine cutscenes (not the intro movies), the black letterbox bars at the top
and bottom of the screen can fail to fully reach the screen edges. A thin, unmoving sliver of the
3D scene stays visible right at the seam.

This isn't a bug in OpenPhantom or in the original game. It comes from `dxwrapper`, the graphics
wrapper that translates the game's DirectDraw calls to Direct3D 9. `dxwrapper` anti aliases the
whole frame, including the flat 2D bars, which the 1999 engine never did. That softens the hard edge
of the bar against the 3D scene behind it and you get the sliver. We checked the game's own bar
positions and they're pixel exact at every resolution, so there's nothing to patch on our side.

If it bothers you, open `dxwrapper.ini` in your game folder and, under `[d3d9]`, set:

```
AntiAliasing = 0
```

This removes the sliver. It also turns off anti aliasing everywhere else, so 3D edges will look a
bit more jagged. There's no way to turn it off for the bars alone.
