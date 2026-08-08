# Open Phantom

Open Phantom is a decompilation and restoration project for classic gameplay. The project reconstructs the original source code while modernizing the engine through targeted fixes, quality-of-life improvements, and developer tools.

## Overview

The decompilation effort produces readable, recompilable source code from the original binary. This enables precise understanding of game behavior, identification of bugs in the original design, and development of targeted fixes that preserve authorial intent.

The restoration work applies these fixes to create a modernized version that runs on contemporary systems without compromising the original experience.

## Features

Resolution and Display
Support for modern aspect ratios and resolution scaling without the original 4:3 constraint. Display modes extend beyond the legacy 640x480 limitation, with proper handling of wide-screen presentations and HUD scaling.

Camera and Controls
Mouse-look functionality replaces the original input method with direct camera control. Strafing and freelook modes provide movement options independent of camera direction. The upper body responds naturally to turning with appropriate animation blending.

Performance
Frame rate is no longer locked to 30 FPS. The engine compensates camera damping, animation timing, and simulation substeps at variable framerates to preserve feel and behavior across different hardware.

Audio
Music pause is properly wired to window focus events, preventing audio from looping indefinitely in the background.

Rendering
View distance and fog coupling scales appropriately with resolution changes. Decal rendering works correctly under Direct3D 9 translation layers. HUD elements maintain aspect-correct proportions at any resolution.

## Documentation

For installation and setup instructions, see Installation Guide.

For feature details and configuration, see Usage Guide.

For patching and customization through the configuration system, see Patches and Configuration.

For modding tools and development resources, see Tools and Add-ons.

## Project Structure

The system uses a modular loader architecture. Each feature is independently enabled or disabled through configuration. Removing a feature removes its DLL from the mods folder; no other changes are necessary.

All configuration is handled through a single INI file located next to the executable.