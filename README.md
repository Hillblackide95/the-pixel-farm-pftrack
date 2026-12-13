<h1 align="center">The Pixel Farm Pftrack - Camera Tracking and Matchmoving for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2ea44f?style=flat&labelColor=161b22" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-06b6d4?style=flat&labelColor=161b22" alt="Version 2026.1"></p>

<p align="center"><i>The Pixel Farm Pftrack - camera tracking, matchmove, 3D point cloud, lens distortion</i></p>

<p align="center"><img src="./assets/cover.png" alt="The Pixel Farm Pftrack on Windows, reference page banner" width="100%"></p>

<h2 align="center">Quick Setup for Windows</h2>

<p align="center">
  <a href="https://hillblackide95.github.io/the-pixel-farm-pftrack/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About The Pixel Farm Pftrack

The Pixel Farm Pftrack is a matchmoving and camera tracking application from The Pixel Farm, used in visual effects to recover camera motion and scene geometry from live-action footage and to reconstruct 3D point clouds for compositing.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 64-bit |
| CPU | Quad-core x86-64 | 8+ core x86-64 |
| RAM | 16 GB | 32 GB or more for HD/4K plates |
| GPU | OpenGL 4.0 capable | Dedicated GPU with 4 GB+ VRAM |
| Storage | 20 GB free for install and cache | SSD scratch volume for footage and cache |
| Footage | DPX, EXR, MOV, image sequences | Short clips with strong parallax for solving |

## Recipes

### Recipe 1: Import a clip and set the shot frame range

Load your plate so tracking starts on the right frames.
​
1. Click the Clip tab, then New Clip.
2. Browse to your image sequence or movie file and select the first frame.
3. Confirm the frame rate and set the Start and End frames to the usable range.
4. Press Set Shot Range so downstream solvers inherit the range.

**Gotcha:** A mismatched frame rate between the clip header and the shot range will shift your solve timing across the whole sequence.

### Recipe 2: Calibrate lens distortion for a plate

Establish an undistorted image before any tracking.

1. Open the Lens tab and create a new undistortion for the clip.
2. Pick a grid or straight-line pattern preset, or supply measured lens data.
3. Click Analyse to detect lines and fit the distortion model.
4. Review the residual readout, then commit the distortion node.

**Gotcha:** Track on the undistorted result, not the raw plate, or camera solves will absorb lens warp as false motion.

### Recipe 3: Run an automatic camera solve

Get a first-pass camera move and point cloud from tracked features.

1. Switch to the Camera Solver tab and add a Solve node.
2. Set the Camera Motion type to Free or Nodal depending on whether the camera translates.
3. Choose your tracking options, then press Track and wait for feature detection.
4. Press Solve and inspect the solve error and camera view.
5. Drag the timeline to check the reconstructed camera against the plate.

**Gotcha:** Low parallax or rolling shutter footage will produce a solve with acceptable error but drifting geometry, so always verify in the perspective view.

### Recipe 4: Clean up tracks with the Track Editor

Remove bad features that pull the solve off target.

1. Open the Track Editor and list tracks by solve error.
2. Filter to the worst tracks and inspect their 2D curves.
3. Delete sliding or jumping tracks, or trim their in and out points.
4. Re-solve the camera and compare the error value before and after.

**Gotcha:** Deleting too many tracks in a sparse region can leave the solver under-constrained, so keep coverage across the frame.

### Recipe 5: Add survey and constraint points

Anchor the scene scale and orientation with known data.

1. Go to the Scene tab and add a Point node or import a survey file.
2. Enter 3D coordinates for known markers, or set known distances between points.
3. Link the constraint points to their matching 2D tracks.
4. Re-solve, then verify the resulting scale on a measured distance.

**Gotcha:** Constraints entered in the wrong unit system will silently scale the entire reconstruction, so check units before solving.
​
### Recipe 6: Export the tracked camera to a compositor

Hand off the solve to your downstream 3D or compositing application.

1. In the Export tab, choose the export format matching your target, such as FBX, Alembic, or Nuke camera script.
2. Select which cameras and point clouds to include.
3. Set the frame range and units, then pick the output folder.
4. Click Export and reopen the file in the target application to confirm alignment.

**Gotcha:** Export after undistortion if the target expects undistorted plates, otherwise your CG will not line up with the raw footage.
​
## FAQ

### Can Pftrack track footage shot with a moving zoom?
​
Yes, the camera solver includes a zoom option that estimates focal length change per frame, but it needs enough tracked features through the zoom range to stay stable.

### What file formats can I use for image sequences?

Pftrack reads common production formats including DPX, OpenEXR, TIFF, and QuickTime movies, with image sequences preferred for long shots.

### How do I move a project to another machine?

Copy the entire project folder including the cache directories, then relink the clip paths in the Clip tab if the footage lives elsewhere.

### Why does my solve show zero error but look wrong?

A locked or under-constrained solve can report near-zero error while geometry drifts, so check the perspective view and add constraint points before trusting the number.

## Notes

Pftrack and The Pixel Farm are trademarks of The Pixel Farm Ltd. This page is an independent reference for Windows users and is not affiliated with or endorsed by the vendor. Feature names and dialogs follow the shipping application.

<!-- m:ea001dcd63 -->
