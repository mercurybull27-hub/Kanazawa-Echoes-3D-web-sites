KANAZAWA ECHOES — HTML / CSS / JAVASCRIPT

Files
  index.html   Page entry point
  style.css    Complete responsive styles
  script.js    Complete compiled application, including React and Three.js
  ../public/   Original GLBs, Draco decoders, audio and favicon

Run
  Keep browser-ready/ alongside public/. From the project root, run: python -m http.server 8000. Open http://localhost:8000/browser-ready/
  Do not open index.html with file://; browsers restrict model loading there.
  No npm install or build step is needed for this portable version.
  For Vercel/GitHub, use the full project root with package.json and vercel.json.
  Hash routes work on hosts without rewrite rules, including a subdirectory.

Controls
  Display below the compass: Day / Evening / Night; Automatic / Battery saver / High detail.
  Painted matte materials, seamless detail and soft AO; stationary clouds.
  Automatic graphics starts conservatively on touch/low-memory devices and reduces
  pixel density, texture detail and shadow resolution after sustained low FPS.
  High detail: denser vegetation, layered paint, stone/roof relief, rim highlights,
  water patterns, 512px desktop / 256px mobile detail and 2K desktop / 512px mobile shadows.
  Battery saver thins distant vegetation and disables shadows and surface relief.
  Nearby vegetation stays complete. Phones start Automatic without shadows.
  Phone distant vegetation: about 10% low / 18% auto / 45% high; near radius 24m.
  Desktop profiles are unchanged. Previously black roofs now match the gray castle roofs:
  silver-gray roofs, natural wood, white plaster,
  neutral stone and dark Nezumitamon walls. Colors stay consistent in every mode.
  Walls, model shapes, controls and mobile performance budgets are unchanged.
  Grass has varied tapered blades, shaded roots and a more natural green palette.
  The grass detail reuses its existing texture channel and resolution; no new meshes.
  Water, grass and paths have shared world-space textures; High adds finer detail.
  Spatial groups outside the camera view are skipped, preserving collisions and shadows.
  Both Auto and High can lower render resolution. The source GLBs are unchanged.
  Graphics and time selections persist locally. They do not change your camera.
  Keyboard: WASD/arrows, Space to jump, Shift to run, move the mouse to look with a hidden cursor; hold Ctrl to show the cursor without camera movement; E for a nearby location, Esc to exit.
  Orbit: WASD to move the map; drag to rotate; scroll to zoom. Mouse panning is disabled.
  Touch: joystick to walk; drag on the right to look; tap Jump. Open Menu for map and locations.

Compatibility
  Responsive portrait/landscape layouts, touch, keyboard and reduced motion.
  Interactive 3D requires a modern browser with WebGL 2 and sufficient memory.
  When 3D is unavailable, navigation, location histories, photos and culture remain usable.
  No claim is made that every older browser/device can render the 3D models.
  Web fonts and historical photographs use their existing online sources.
  Models, decoder, application code and audio are included locally.

Editing
  script.js is a readable compiled bundle (not handwritten vanilla JavaScript).
  All current features and model files are preserved. The production project remains
  React + TypeScript; these are its portable browser-ready HTML/CSS/JS outputs.
  Existing attribution and copyright comments are retained in the code and content.
