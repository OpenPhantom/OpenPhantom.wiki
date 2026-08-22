# Known Issues

Problems that are already understood, along with the reason and, where one exists, a workaround.
If your problem is not listed here, please report it on the [Issues](Issues) page instead.

## Cutscene letterbox bars show a thin line of bleed at wide resolutions

During scripted in engine cutscenes (not the intro movies), the black letterbox bars at the top
and bottom of the screen can fail to fully reach the screen edges. A thin, unmoving sliver of the
3D scene stays visible right at the seam.

This is not a bug in OpenPhantom or in the original game. It comes from `dxwrapper`, the graphics
wrapper this install uses to translate the game's original DirectDraw calls to Direct3D 9.
`dxwrapper` applies anti aliasing to the whole rendered frame, including the flat 2D bars, which
the original 1999 engine never anti aliased. That smooths the hard edge of the bar against the 3D
scene behind it and produces the sliver. The game's own bar positions were confirmed pixel exact
at every resolution, so nothing here can be patched on the OpenPhantom side.

If it bothers you, open `dxwrapper.ini` in your game folder and, under `[d3d9]`, set:

```
AntiAliasing = 0
```

This removes the sliver. It also turns off anti aliasing everywhere else in the game, so 3D edges
will look slightly more jagged. There is currently no way to disable it for the letterbox bars
alone.
