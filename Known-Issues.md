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

## Scroll Lock and Alt+Enter do nothing in 2.0.0 and 2.0.1

This is fixed in the Christmas Beta. On 2.0.0 or 2.0.1 you can fix it by hand.

In a window, Scroll Lock should free the mouse so you can reach the title bar, and Alt+Enter should
swap between a window and the whole screen. In those two versions neither key responds. The
settings file writes the two keys as hex numbers, and the patch reads those as 0, so no key is set.

Open `engine_fixes.ini`, find these two lines under `[enhanced_resolution]` and write them as
ordinary numbers:

```
PointerReleaseKey=145
FullscreenToggleKey=13
```

145 is Scroll Lock and 13 is Enter. Both keys work from the next start.

## The Christmas Beta and 2.0.1 can't play co-op together

A session only accepts players with the same release. If the host has the Christmas Beta, everyone
needs it. Co-op on the beta hasn't been tested yet, so please
[tell us](Issues) if something goes wrong.

## The Italian disc installs, but the patches don't load

The Italian release has a compressed and copy protected `WMAIN.EXE`. Most patches can't find their
place in it, and the game still stops with "Wrong disc inserted". OpenPhantom supports the English
and German releases. The details are in
[issue 55](https://github.com/OpenPhantom/OpenPhantom/issues/55).
