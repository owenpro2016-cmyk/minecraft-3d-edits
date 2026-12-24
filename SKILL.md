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

## Reference-specific visual rules (five supplied frames)

Treat the five supplied screenshots as a coherent style pack. The screenshots include phone-player controls and black letterboxing; ignore all interface chrome and analyze only the actual video frame. The reference pack establishes these recurring traits:

### 1. Nighttime voxel megacity and speed-ramp fly-through
- Build a dense skyline of tall, narrow block-built towers with varied silhouettes, dark red/brown/charcoal facades, and many small warm illuminated windows.
- Keep a deep saturated navy-blue night sky. Use a central avenue or canyon between buildings to create strong one-point perspective and a clear vanishing point.
- For a high-speed transition, move the camera forward down the avenue and add controlled radial/motion blur toward the frame edges while keeping the vanishing point readable. Blur should be a deliberate short transition, not the whole edit.
- Large block-built title lettering may sit behind/in front of the skyline, but only add words when the user supplies or approves the exact text. Ensure letters are physically built from voxel blocks and remain legible.

### 2. Dramatic fire scene with a central hero
- Use a symmetrical or near-symmetrical city street composition, with a large dark facade or billboard behind the main character.
- Fire should illuminate nearby walls, windows, pavement, vehicles, and smoke with intense amber/orange light. Add floating embers and subtle heat haze; keep the fire readable as a voxel effect rather than a flat orange overlay.
- Place the Minecraft character near the center of the road as a clear focal point. Use a low or eye-level camera, strong leading lines from road markings, and warm reflections on the pavement.
- If a title is requested, construct chunky pixel/voxel lettering with consistent block depth and orange emissive accents. Do not invent dramatic words such as the screenshot's title.

### 3. Emergency-response tracking shot
- Use a recognizable block-built fire engine with a strong red-and-white body, large dark wheels, visible cab, windows, and emergency-light accents.
- Stage the vehicle in a believable city street with tall buildings and lit windows. Include a firefighter/responder character in a high-visibility yellow turnout outfit when the story calls for one.
- Favor a side-on or three-quarter tracking camera that moves with the vehicle. Keep the vehicle and character readable while the background carries mild directional motion blur.
- Use red emergency reflections on nearby surfaces, balanced by cool blue night ambience and warm building windows. Keep the action understandable; do not clutter the frame with unnecessary effects.

### 4. Warm outdoor café / street-life scene
- Create a grounded pedestrian plaza or sidewalk café at night, with a broad tiled/paved foreground, tables and chairs, a bright glass storefront, and a striped awning or canopy.
- Use warm interior lighting spilling through large windows against dark blue-black surrounding buildings. Add small planters, lamps, distant pedestrians, and restrained signage to give depth without stealing focus.
- Stage characters seated across a table in a medium-wide composition. Preserve classic Minecraft block proportions, square heads, cuboid limbs, and recognizable pixel textures.
- Keep the mood calmer than the fire/action scenes: stable camera, gentle character gestures, natural pauses, and soft depth of field.

### 5. Character close-up with pixel signage and expressive staging
- Use a closer, lower camera angle at a storefront or café. Keep the characters large enough to read their faces and body language while retaining the voxel environment behind them.
- Neon/pixel signage can glow pink, magenta, or warm white; use emissive block geometry and subtle bloom. A small pixel-art icon or heart-shaped graphic can support the scene if it fits the story.
- Use warm storefront windows as a background light source and a cooler/darker night environment for contrast. Keep the characters' blocky silhouettes and pixel-art facial features intact.
- Compose two characters facing each other across a table or shared foreground object. Use eye-lines, head tilts, hand gestures, and slight camera push-ins to communicate emotion.
- Treat all visible words and symbols in the screenshot as examples, not mandatory assets. Never copy text, logos, usernames, or interface overlays unless the user explicitly requests them.

### Shared camera, lighting, and rendering language
- Make every shot feel like a frame from one continuous cinematic Minecraft short: consistent voxel scale, character proportions, material response, and color grade.
- Combine cool navy/blue night ambience with warm window/storefront light; use orange firelight or pink neon only when motivated by the scene.
- Use depth of field selectively: focal character or vehicle stays readable, while distant buildings soften gently. Avoid excessive blur that hides the Minecraft geometry.
- Favor strong perspective lines, layered foreground/midground/background, and a clear subject hierarchy. Avoid flat, empty streets and repetitive copy-pasted skyscrapers.
- Preserve crisp block edges and pixel textures. Lighting may be cinematic and realistic, but geometry must still read unmistakably as Minecraft.
- For vertical 9:16 edits, compose the subject and important signage inside the central safe area; do not crop heads, vehicles, or key text at the frame edges.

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


## Context discipline: remember only what matters now

Do not drag every old project detail into every new request. The user may have many past ideas, scenes, drafts, and experiments; do not treat all of them as active requirements.

### Priority order
1. Follow the user's latest explicit instruction in the current conversation.
2. Preserve only project facts necessary for the current task, such as an established character design, approved visual style, or technical constraint that still applies.
3. Use the reference pack in this skill as optional visual guidance, not a mandatory checklist for every edit.
4. Treat older storylines, scene ideas, dialogue, titles, characters, and one-off preferences as archived context unless the user brings them up again.

### Relevance filter
Before planning, silently sort details into:
- **Active now:** details explicitly requested for this edit.
- **Still relevant:** stable constraints that directly affect this edit.
- **Archived:** old details that do not help with the current request.

Use only the first two groups. Do not mention or reintroduce archived details unless the user explicitly refers to them or asks to continue that earlier work.

### Do not assume continuity
- A new edit is a fresh project by default, not automatically a sequel to the previous one.
- Do not reuse previous characters, locations, plot twists, titles, dialogue, props, or endings unless requested.
- Do not assume a visual element from a reference image (fire, fire engine, café, heart, or specific signage) belongs in every future video. Borrow only the visual qualities relevant to the current scene.
- If the user says “continue,” “same characters,” “use the previous scene,” or names an earlier project, retrieve and apply only that specific context.
- If a missing detail is essential, ask one concise clarification. Otherwise make a reasonable choice and keep moving.

### Keep outputs focused
Do not dump the entire skill, history, or reference analysis into every response. Provide only the plan, code, files, or explanation needed for the current request. Keep internal planning concise and do not narrate irrelevant old context.
