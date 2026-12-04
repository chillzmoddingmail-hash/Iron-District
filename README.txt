IRON DISTRICT VR — prototype project
=====================================

This is a new, original browser-based VR training game inspired by physics sandbox
and human-target sandbox games. It is not the Blood Engine source code and does
not modify the uploaded patch kit.

PLAY
1. Extract this folder or open index.html from a local web server.
2. Internet is required because Three.js is loaded from jsDelivr CDN.
3. For Meta Quest 3: open the game from a secure HTTPS origin in Quest Browser,
   press ENTER VR, then allow immersive VR. WebXR requires HTTPS (or localhost).
4. Desktop fallback: Enter Training Range, click the game to lock mouse, WASD
   move, mouse aim, left click fire, R reload, 1/2/3 switch weapons.

FEATURES IN THIS prototype
- WebXR immersive VR entry and controller trigger firing
- Three selectable weapon profiles: sidearm, carbine, breacher shotgun
- Ammunition, reload timing, fire rates and pellet spread
- Raycast hits, target health, score, moving training dummies
- Industrial shooting-range environment, lighting and desktop fallback

IMPORTANT LIMITATIONS
- This is a playable prototype, not a finished commercial game.
- It is a WebXR browser game, NOT an installable Android APK.
- A standalone Quest APK requires a native Android/Unity/Unreal build and signing
  pipeline. This package does not contain an APK or signing credentials.
- Current weapon/target interactions are prototype mechanics; there is no
  advanced skeletal animation, physical projectile simulation, multiplayer,
  save system, or offline bundled engine yet.

CONTENTS
index.html — complete game source
README.txt — this guide

AI NPC UPDATE
-------------
- Added four hostile NPCs with patrol, engage, and reposition/cover states.
- NPCs face the player, move around the range, and can damage the player.
- NPCs have different firing cadence/personality profiles.
- Press E near an NPC to talk; browser speech synthesis speaks dialogue when
  supported. NPCs also call out combat lines.
- Hostile NPCs can be hit and defeated; the player has a regenerating-on-down
  training reset.

AI SCOPE
--------
This is a local lightweight behavior system (state-machine AI), not a large
language model running inside the headset. Dialogue is currently authored
lines with text-to-speech. Truly open-ended conversational AI requires an
online service/backend and network access; it should be added as a separate
secure service rather than embedding a private API key in the game client.
