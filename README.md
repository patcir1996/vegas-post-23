<h1 align="center">Vegas Post 23 - Video Editing and Compositing Suite for Windows 10/11</h1>

<p align="center"><i>A post-production environment from Magix that pairs a familiar timeline editor with a node-based compositor in one installed suite. Editors, motion designers and solo content producers use it to cut footage, build visual effects and finish grades without bouncing between separate applications.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-44cc11?style=flat&labelColor=1f2328" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-e11d48?style=flat&labelColor=1f2328" alt="Version v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Vegas Post 23 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://patcir1996.github.io/vegas-post-23/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Vegas Post 23

Vegas Post 23 is an integrated post-production suite from Magix that combines the Vegas timeline editor with a node-based compositing tool and a motion tracking and color grading layer in a single Windows application. Unlike standalone NLEs that pass finished cuts to a separate effects program, it keeps editing, compositing and grading inside one project file, so changes made in any module stay connected rather than being re-exported between stages.

The suite was built for people finishing real footage on a desktop or laptop: camera clips in common codecs, multi-track audio, motion graphics elements and HDR delivery for streaming or social platforms. It installs alongside other editing tools without conflict, reads media from local drives or attached storage, and writes standard deliverable formats, so it can sit in an existing pipeline as either the main editor or the effects and finishing stage.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit (version 1909 or later) | Windows 11 64-bit |
| CPU | Intel Core i5 or AMD equivalent, 4 cores | Intel Core i7 or AMD Ryzen 7, 8 cores or more |
| RAM | 8 GB | 16 GB or more |
| GPU | DirectX 11 compatible with 2 GB VRAM | DirectX 12 compatible with 4 GB VRAM or more |
| Storage | 2 GB free for installation | SSD with 20 GB or more free for media cache |
| Display | 1920x1080 | 2560x1440 or higher, HDR-capable monitor for grading |

## What It Does

* Cuts and arranges video and audio on a multi-track timeline with trim, ripple, slip and slide tools.
* Composites layered footage, text, masks and effects through a node graph that updates the timeline clip in place.
* Tracks motion in a clip and applies that tracked data to text, graphics or mask shapes.
* Grades color in HDR and standard dynamic range, with scopes and curve controls for shot matching.
* Converts mixed source formats and frame rates into a single project timeline without pre-transcoding.
* Renders finished sequences to common delivery formats and presets for web and social platforms.

## Why It's Useful

The hardest part of most small post-production jobs is moving footage between tools that don't talk to each other. A cut gets exported, opened in a compositor, rendered again, then regraded somewhere else, and every pass loses a little quality and a lot of time. Keeping the timeline and the node graph in one project means the comp you build for a shot stays attached to that clip, and if the cut moves, the effects move with it.

Motion tracking is another place where a single suite pays off. Tracking a sign or a face in one program and then getting that data into a titling tool usually means export files and manual keyframe matching. Here the tracker feeds the compositor directly, so a piece of text can be pinned to a moving surface in a few clicks instead of a spreadsheet of coordinates.

For anyone delivering to HDR displays or social platforms, having grading controls next to the edit avoids a separate finishing pass. You can judge a grade against the cut it belongs to, adjust it while the sequence plays, and render once at the end rather than exporting intermediate versions at each stage.

## Getting Started

1. Run the installer and choose a destination on your system drive, then let setup finish and launch Vegas Post 23 from the Start menu.
2. Open Settings > Project and set the scratch disk and media cache folders to a fast SSD with plenty of free space.
3. Create a new project, choose a resolution and frame rate that match your source footage, and set the color space to match your delivery target.
4. Import a clip with File > Import Media, drag it onto the timeline, and make one cut with the S key to confirm playback is smooth.
5. Switch to the compositing tab, add a title node to the clip, and scrub the timeline to verify the change appears on the edit.
6. Render a short test with File > Render As, pick a preset, and play the output file to confirm the export path works.

## Common Tasks

**Pin text to a moving surface.** Select the clip, open the motion tracking panel and run the tracker over the area you want to follow. Add a text node in the compositor, parent it to the track, and the title follows the surface as the clip plays.

**Match color between two shots.** Place both clips on the timeline, open the grading panel on the second clip, and use the scopes with the first clip as a reference. Adjust curves and white balance until the two shots read as the same scene.

**Build a simple green screen composite.** Add the foreground clip above the background on the timeline, apply a chroma key in the compositor, and refine the matte with the edge controls. Check the result at full resolution before rendering.

**Deliver a vertical cut for social.** Duplicate the project, change the sequence resolution to a vertical preset in Project Settings, and reframe shots using the pan and crop controls. Render with the platform preset to get the expected aspect ratio and bitrate.

## FAQ

### Can Vegas Post 23 open projects from earlier Vegas versions?

Yes. Projects saved by recent Vegas Pro releases open in Vegas Post 23, and the editor prompts to convert older project files on first load. Converted copies keep the original file untouched, so you can roll back if a plugin is missing.

### Does the compositor work without the timeline editor open?

The compositor runs as part of the same application and stays linked to the active project's timeline clips. You can work in the node graph on its own, but changes are saved into the project and applied to the timeline when you return to the edit.

### What video formats can I import directly?

The suite reads common camera and delivery codecs including H.264, HEVC, ProRes, DNxHD and several raw formats, depending on installed decoders. Unusual or proprietary formats may need a free codec pack installed before they appear in the media bin.

### Can I use third-party plugins and effects?

Vegas Post 23 supports the Vegas plugin ecosystem along with OpenFX effects in the compositor. Check the plugin vendor's compatibility notes for the specific version, since some older plugins need an update to load correctly.

## Notes

Vegas Post is a product name of Magix Software GmbH. Windows is a trademark of Microsoft Corporation. Other product and codec names mentioned are the property of their respective owners. Feature availability and interface details may differ between builds and regional releases.