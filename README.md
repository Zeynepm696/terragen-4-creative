<h1 align="center">Terragen 4 Creative - Procedural Landscape Renderer on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-3fb950?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-1f6feb?style=flat" alt="Release 2026"></p>

<p align="center"><i>Terragen 4 Creative - procedural terrain, cloud layers, path-traced lighting</i></p>

<p align="center"><img src="./assets/cover.png" alt="Terragen 4 Creative on Windows, reference page banner" width="100%"></p>

<h2 align="center">📥 PowerShell Setup Button</h2>

<p align="center">
  <a href="https://zeynepm696.github.io/terragen-4-creative/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release
​
* Added a shadow catcher option to the Render Output node so rendered terrain can be composited onto live-action plates without re-rendering the sky.
* Fixed cloud layer density artifacts that appeared when a Cloud Layer was animated across a frame boundary with motion blur enabled.
* Improved displacement preview responsiveness in the Terrain viewport when stacking more than four Heightfield Shader nodes.
* Added support for 16-bit TIFF export from the Render Output node, with linear and sRGB profile selection in the file dialog.
* Removed the legacy OBJ terrain importer from the File menu; use the Heightfield Load node for terrain geometry import.
​
## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 4.9.2 | 2026-02-11 | Shadow catcher output, cloud motion blur fix, 16-bit TIFF export |
| 4.9.1 | 2025-12-09 | Viewport preview speedup, cloud density fix, PNG alpha correction |
| 4.9.0 | 2025-10-21 | Deferred deferred-render queue, OSL shader updates, render log export |
| 4.8.3 | 2025-08-14 | Path tracer noise fix, EXR metadata, camera import corrections |
| 4.8.2 | 2025-06-30 | Terrain displacement cache, node search filtering, stability fixes |

## Core features

* Procedural terrain generation from Heightfield Shader and Heightfield Load nodes, with displacement and erosion operations.
* Cloud layers with altitude, density, and shadow controls, composited over terrain in the atmosphere pass.
* Path-traced lighting for direct sunlight, skylight, and cloud shadow interaction across the scene.
* Built-in renderer with output to EXR, PNG, and TIFF, including pass separation for shadows and alpha.
* Node graph editor with real-time preview in the Terrain and Cloud views.
* Camera controls for focal length, depth of field, and motion blur across animation frames.
* Scene and object import from OBJ and other geometry formats for placement inside rendered terrain.
* Project files saved as TGD documents with relative path handling for external assets.

## Migration from previous versions

Version 4.9 keeps TGD project compatibility with 4.x releases, but the legacy OBJ terrain importer has been removed from the File menu. Scenes that reference imported terrain geometry now resolve through a Heightfield Load node; open older projects and confirm the terrain appears, then re-save. Render output defaults have shifted to linear color for EXR and 16-bit TIFF, so check the profile selection in Render Output if your pipeline expects sRGB.
​
Before upgrading, back up your TGD project folders and the Terragen settings directory under `%APPDATA%\Terragen`. Install 4.9.2 over the existing 4.x installation, launch Terragen 4 Creative once, then open your most recent project and verify terrain and cloud nodes load correctly. Keep the previous installer until a full project renders end to end.

## FAQ

### Can I keep rendering projects started in Terragen 4.8 after updating?

Yes. TGD project files from 4.8 open in 4.9, with the exception of scenes relying on the removed OBJ terrain importer. Re-link those terrains through a Heightfield Load node and save the project again.

### Does the new 16-bit TIFF export affect EXR pipelines?

No. EXR output behaves as before. The 16-bit TIFF option is additive and appears only when TIFF is selected in the Render Output node, with its own profile setting.

### Where are my Terragen settings stored on Windows?

Application preferences and node presets live under `%APPDATA%\Terragen`. Back that folder up before installing a new build if you want to preserve custom node presets and viewport layouts.

### Can cloud layers be animated with motion blur in 4.9.2?

Yes. The density artifacts that appeared when animated cloud layers crossed frame boundaries have been fixed, so motion blur now renders across the full animation range.

## Notes

Terragen is a trademark of Planetside Software. Windows is a trademark of Microsoft Corporation. Terragen 4 Creative is distributed by Planetside Software; this page references version numbers and dates for release tracking only.

<!-- m:1c47b69031 -->
