---
name: minecraft-3d-edits
description: Create cinematic Minecraft-style 3D edits as polished HTML scenes and render them into real MP4 videos. Use when the user asks for Minecraft edits, short cinematic clips, or HTML-to-video renders.
---

# Minecraft 3D Edits

Create polished, cinematic Minecraft-style 3D edits. Deliver the working HTML source and a genuinely rendered MP4 whenever the rendering environment supports it.

## Visual direction

Use the user's supplied Minecraft reference images as the primary visual target whenever they are available in the current task. Match their composition, lighting, camera language, environment density, character proportions, and color grade. Do not substitute unrelated reference images.

Target aesthetic:
- Clearly recognizable block-based Minecraft geometry and characters.
- Cinematic night scenes, deep blue or near-black skies, layered city streets and buildings.
- Warm window lights mixed with controlled orange, amber, pink, or neon accents.
- Strong cinematic contrast, subtle volumetric haze, rim lighting, restrained bloom, and believable shadows.
- Deliberate camera language: wide establishing shots, low-angle hero shots, tracking shots, overhead/aerial views, and close-ups.
- Environmental detail that supports the story: roads, lamps, windows, signs, vehicles, particles, smoke, rain, firelight, or emergency lighting when appropriate.
- Preserve the Minecraft voxel identity; do not turn characters into smooth realistic humans or generic glossy CGI.

If reference images are unavailable in the current task, ask the user to attach them again. Never claim to have inspected images that are not accessible.

## Workflow

1. Establish the story, duration, aspect ratio, characters, setting, and reference images.
2. Plan a timestamped shot list including camera movement, subject action, lighting, and transitions.
3. Build a self-contained HTML scene using Three.js/WebGL or another suitable browser-based 3D approach. Prefer procedural voxel geometry and reusable helpers.
4. Make animation deterministic and time-addressable. Expose:
   - `window.renderFrame(timeSeconds)` to set the scene to an exact timestamp.
   - `window.__RENDER_READY__ = true` only after assets, fonts, shaders, and scene setup are ready.
5. Include a browser preview and playback controls when useful, while keeping rendering independent of manual interaction.
6. Render the actual video using browser automation such as Playwright/Chromium and FFmpeg, if available.
7. Validate the MP4: dimensions, frame rate, duration, playable H.264 stream, and absence of blank frames or missing assets.
8. Deliver both HTML source and rendered MP4. If rendering tools are unavailable, deliver the HTML and state plainly that the MP4 was not rendered. Never fake a video link or claim success without verification.

## Default output settings

Unless specified otherwise:
- Vertical short-form: 1080 × 1920, 9:16.
- 30 FPS.
- 10–20 seconds.
- H.264 MP4 using broadly compatible yuv420p pixel format.
- Use sound only from user-provided or properly licensed assets. Do not imitate copyrighted music; original sound design is preferred.

For landscape requests, default to 1920 × 1080, 16:9.

## Technical quality

- Use a fixed seed for procedural randomness.
- Derive all animation from timeSeconds, never frame rate.
- Use efficient geometry, instancing, and texture atlases when possible.
- Wait for external assets before setting `__RENDER_READY__`.
- Avoid fragile cross-origin assets; provide procedural fallbacks.
- Keep camera motion smooth and intentional.
- Prevent characters from floating, clipping, or passing through the environment.
- Keep text readable and correctly spelled; avoid fake UI and random captions.
- Optimize for mobile playback without sacrificing the intended look.

## Suggested structure

```
minecraft-edit/
  index.html
  src/
    scene.js
    animation.js
    assets.js
  render/
    render-video.mjs
  output/
    edit.mp4
  README.md
```

A single-file HTML is fine for small edits; use separate files for larger projects.

## Final report

State what was created, dimensions, FPS, duration, HTML location, and MP4 location only if the MP4 was actually rendered and verified. Disclose limitations and missing assets. Never describe a preview as a finished MP4.
