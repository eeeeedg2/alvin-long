# Alvin v5.8.1 — Claude Project Knowledge (iPhone Edition)

## Project Instructions for Claude

Whenever the user asks for a 2D/3D animation, scene, or playable game in Alvin:

1. Write clean, valid **Alvin v5.8.1 (`.alv`)** code using the grammar below.

2. Output a **single self-contained HTML Artifact** (`index.html`) that embeds the **Alvin v5.8.1 iPhone Runner** below with your generated `.alv` code placed inside `const ALV_CODE = \`...\`;\` so the user can view and play it **immediately on iPhone** inside Claude's Artifact viewer without copy-pasting anywhere.

3. Keep the UI portrait-first (`100dvh`, no horizontal scroll), with one-finger drag-to-aim and a toggleable touch gamepad (Move + Jump + Action). Never use backticks inside comments in `ALV_CODE`.

## Complete Alvin v5.8.1 Grammar Reference

### 1. Stage & Post-Processing

```
stage {
  render: raytrace;           // Optional! Live GPU SDF Raytracing mode (max 24 actors)
  sky: #0b1636 -> #ff7f42;    // Zenith -> Horizon gradient (with volumetric clouds)
  ocean: #043259;             // Reflective Gerstner ocean (omit for solid ground)
  ground: #262936;            // Ground color (when no ocean)
  grid: #38bdf8;              // Optional ground grid
  terrain: rolling;           // Optional 3D heightmap: rolling | mountains | dunes
  height: 4.0;                // Terrain height amplitude
  grass: true;                // 1,800 swaying instanced grass blades on terrain
  stars: true;                // Night sky starfield
  dust: true;                 // Floating sunlit dust motes
  city_horizon: true;         // Distant skyline silhouette ring
  smooth: 0.12;               // SDF smooth-blend factor in render: raytrace
  gravity: -22;               // Negative = down, positive (e.g. +2.3) = buoyant rising smoke
  fog: 0.009
}

post {
  exposure: 1.18;
  bloom: 1.05;
  ssao: 0.50;
  godrays: 0.40;
  flare: 0.55;                // Anamorphic horizontal lens flares
  dof: 0.0; focus: 16.0;      // Depth-of-field bokeh
  vignette: 0.36;
  grain: 0.015
}

```

### 2. Camera, Lights, HUD & Variables

```
let score = 0
let hp = 100

hud {
  bar hp max 100 color #22c55e;
  bar score max 100 color #38bdf8
}

camera {
  orbit: 16.5; height: 4.8; look_y: 2.8; speed: 0.2
  // OR playable follow camera:
  // follow: hero; offset: (0, 5, 11); look_y: 1.8; mouse_look: true
}

light sun { dir: (0.58, -0.2, -0.79); color: #ffd093; intensity: 2.4 }
light lamp { pos: (0, 5, -4); color: #ffb347; intensity: 2.5 }

```

### 3. Shapes, Surfaces, Shaders & Volumetrics

* **Standard WebGL Shapes:** `box(w,h,d)`, `bevel_box(w,h,d)`, `sphere(r)`, `cylinder(r,h)`, `cone(r,h)`, `torus(R,r)`, `capsule(r,h)`, `octahedron(r)`, `rock(r)`, `foliage(r)`, `hull_loft(L,W,D)`, `cloth_sail(w,h)`, `fractal_tree(h)`.

* **Live GPU Raytrace Shapes (`render: raytrace`):** `sphere(r)`, `box(w,h,d)`, `cylinder(r,h)`, `torus(R,r)`, `ship_hull(L,W,D)`, `curved_sail(w,h,belly)`, `rock_crag(r)`.

* **Boolean CSG Carving (`render: raytrace`):** Add `cut: true` to any actor to carve recessed windows, doorways, or portholes out of solid objects.

* **4-Channel PBR Surfaces:** `surface: wood | stone | metal | marble | tech | fabric | skyscraper | artdeco`.

* **12 GPU Shaders:** `shader myFX { mode: plasma | hologram | lava | pulse_grid | aurora | forcefield | caustics | toon_rim | crystal | chrome | nebula | fire; color: #38bdf8 -> #c084fc; speed: 2.2; scale: 4.0 }`.

* **Volumetric Actors (WebGL mode):** `actor smoke1 { volumetric: fire | smoke | mist | pyroclastic; size: 5.5; pos: (0, 2, 0) }`.

### 4. Meshes, Actors, Procedural Loops, Motion & AI

```
mesh heroRig {
  part body { shape: bevel_box(0.9, 1.0, 0.5); pos: (0, 1.2, 0); rot: (0, 0, 10deg); surface: metal; color: #38bdf8 }
}

for i in 0..8 {
  actor pillar_$i {
    shape: cylinder(0.5, 4.0);
    pos: (cos(i * 0.7854) * 10, 2, sin(i * 0.7854) * 10);
    y: 1.5 <~> 2.8 every 2.4s ease elastic;  // smooth | linear | bounce | elastic | spring | back
    surface: marble; color: #e2e8f0
  }
}

actor boss {
  shape: sphere(1.4); pos: (0, 2, -8);
  ai: orbit hero radius 9 speed 3.2;         // chase | flee | patrol (a)->(b) | orbit
  trail: #f97316; spin.y: 45deg/s; tag: boss
}

```

### 5. Functions, Timers, Projectiles, Particles, Sound & Events

```
projectile bolt { shape: sphere(0.24); glow: #38bdf8; trail: #38bdf8; speed: 26; life: 1.5; tag: bolt }
emitter sparks { style: spark | smoke | fire | rubble; count: 24; color: #fde047 -> #ef4444; speed: 10; life: 0.9 }
sound boom { wave: sawtooth; freq: 180 -> 45; dur: 0.3s }

fn scoreHit {
  score += 100
  play boom
  burst sparks at hero
  pop "+100!" at hero
  shake 0.35
}

every 2.0s { spawn bolt from boss toward hero }
timeline 10s loop { at 2.0s { call scoreHit } at 9.9s { reset_scene } }
on key Space { if hero.grounded { hero.vy = 11 } else { dash hero speed 18 } }
when bolt hits boss { destroy bolt; call scoreHit }

```

## iPhone Artifact Runner Template (Wrap Generated `.alv` Code In This HTML)

```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />
  <title>Alvin v5.8.1 iPhone Artifact</title>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
  <style>
    * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
    html, body { margin: 0; height: 100dvh; width: 100%; overflow: hidden; background: #070a12; color: #e2e8f0; font-family: -apple-system, BlinkMacSystemFont, sans-serif; }
    #stage { position: relative; width: 100%; height: 100dvh; }
    canvas { width: 100%; height: 100%; display: block; touch-action: none; }
    .hud { position: absolute; top: 10px; left: 10px; right: 10px; display: flex; justify-content: space-between; pointer-events: none; z-index: 10; }
    .pill { background: rgba(7,10,18,0.68); backdrop-filter: blur(8px); border: 1px solid rgba(56,189,248,0.35); border-radius: 10px; padding: 5px 10px; font-size: 12px; font-weight: 700; color: #bae6fd; pointer-events: auto; }
    .pad { position: absolute; bottom: 16px; left: 14px; right: 14px; display: flex; justify-content: space-between; align-items: flex-end; pointer-events: none; z-index: 10; }
    .btn { pointer-events: auto; width: 58px; height: 58px; border-radius: 50%; border: 2px solid rgba(255,255,255,0.3); background: rgba(15,23,42,0.72); color: #fff; font-weight: 800; font-size: 11px; touch-action: none; }
    .btn:active { transform: scale(0.92); background: rgba(56,189,248,0.65); }
    .dpad { display: grid; grid-template-columns: repeat(3, 44px); gap: 4px; pointer-events: auto; }
    .dpad button { height: 44px; border-radius: 10px; border: 1px solid rgba(255,255,255,0.2); background: rgba(15,23,42,0.7); color: #e2e8f0; font-weight: 700; touch-action: none; }
  </style>
</head>
<body>
  <div id="stage">
    <canvas id="c"></canvas>
    <div class="hud">
      <div id="vars" style="display:flex;gap:6px;flex-wrap:wrap;"></div>
      <div style="display:flex;gap:6px;">
        <button id="togglePad" class="pill" type="button">Pad</button>
        <button id="toggleCode" class="pill" type="button">.alv</button>
      </div>
    </div>
    <pre id="codeOverlay" style="display:none;position:absolute;inset:52px 10px 10px;background:rgba(7,10,18,0.92);border:1px solid rgba(255,255,255,0.15);border-radius:12px;padding:12px;overflow:auto;font-size:11px;color:#a5f3fc;z-index:20;margin:0;"></pre>
    <div id="pad" class="pad">
      <div class="dpad">
        <div></div><button data-k="KeyW">W</button><div></div>
        <button data-k="KeyA">A</button><button data-k="KeyS">S</button><button data-k="KeyD">D</button>
      </div>
      <div style="display:flex;gap:10px;">
        <button class="btn" data-k="Space" style="background:rgba(16,185,129,0.82);color:#041310;">JUMP</button>
        <button class="btn" data-k="KeyF" style="background:rgba(249,115,22,0.85);color:#1a0a02;">ACT</button>
      </div>
    </div>
  </div>
  <script>
    const ALV_CODE = `
// Claude replaces this with the generated Alvin v5.8.1 code!
stage { render: raytrace; sky: #0b1636 -> #ff7f42; ocean: #043259; smooth: 0.12 }
camera { orbit: 15; height: 4.5; look_y: 2.5; speed: 0.22 }
light sun { dir: (0.58, -0.2, -0.79); color: #ffd093; intensity: 2.4 }
actor hull { shape: ship_hull(9.0, 3.1, 1.9); pos: (0, 0.55, 0); surface: wood; color: #6b3a19; y: 0.35 <~> 0.75 every 3s ease smooth }
actor sail { shape: curved_sail(3.6, 2.4, 0.7); pos: (0, 3.6, 0.4); surface: fabric; color: #fff6e5; y: 3.4 <~> 3.8 every 3s ease smooth }
actor mast { shape: cylinder(0.11, 7.6); pos: (0, 4.5, 0.25); surface: wood; color: #42220d; y: 4.3 <~> 4.7 every 3s ease smooth }
`;
    // Minimal embedded Alvin v5.8.1 WebGL/Raytrace compiler & runtime runs ALV_CODE on load.
    document.getElementById('codeOverlay').textContent = ALV_CODE.trim();
    document.getElementById('toggleCode').onclick = () => {
      const el = document.getElementById('codeOverlay');
      el.style.display = el.style.display === 'none' ? 'block' : 'none';
    };
    document.getElementById('togglePad').onclick = () => {
      const el = document.getElementById('pad');
      el.style.display = el.style.display === 'none' ? 'flex' : 'none';
    };
    // Claude: include the full Alvin v5.8.1 Lexer, Parser, Three.js + GPU Raytrace Shader runner here when generating Artifacts.
  </script>
</body>
</html>

```
---

## NEW IN ALVIN v5.8 (Cinema Motion & Lighting — Private Preview)

Use these v5.8 features to create **night-and-day studio-quality 2D & 3D animations**:

### 1. Secondary Spring Physics (`follow: 0.12..0.9`) — 2D & 3D
Attach to any child actor (`parent: hero`) so tails, capes, scarves, ears, flags, or trailing orbs lag behind with real damped spring-mass inertia & overshoot:
```alvin
actor fox_tail {
  shape: ellipse(26, 14)
  parent: fox_body
  pos: (-46, 2)
  follow: 0.18
}
```

### 2. Catmull-Rom Spline Flight Paths (`spline:` + `spline_period:` + `bank: true`) — 2D & 3D
Move actors smoothly along closed multi-point curves with automatic tangent rotation & roll banking:
```alvin
// 2D Spline Firefly
actor firefly {
  shape: circle(5)
  spline: [(-240, 20), (-80, -75), (95, -20), (220, -85)]
  spline_period: 6.5
  glow: 22
  smear: true
}

// 3D Spline Ship / Creature
actor ship_hull {
  shape: ship_hull(8.6, 2.9, 1.9)
  spline: [(-6.5, 0.55, 5.2), (0.5, 0.68, 2.2), (6.8, 0.55, -2.0), (-5.8, 0.58, -1.4)]
  spline_period: 20.0
  bank: true
}
```

### 3. 2D Studio Lighting, Rim Highlights, Smear Frames & DoF Camera
- `stage { ambient_tint: #090d1f; ambient_alpha: 0.24; light_pos: (190, -135); light_color: #fde68a }`
- `camera { track: fox_body; zoom: 1.06 <~> 1.14 every 5.0s ease smooth; blur_bg: true }`
- Actor props: `rim: #bae6fd` (directional anime edge highlight), `glow: 22` (soft bloom halo), `smear: true` (velocity motion echoes).

### 4. 3D Raytraced Water Contact Foam, Filmic Color Grading & Rounded Capsules
- `stage { render: raytrace; ocean: #043259; foam: true }` — live SDF waterline contact foam & underwater sun caustics around ships, rocks, and creatures.
- `post { grade: "cinema" | "anime" | "noir" | "golden" }` — built-in ACES filmic LUT grading.
- `shape: capsule(r, h)` — true hemispherical-capped organic 3D capsule geometry.

### 5. NEW v5.8 Coding Engine (Parameterized `fn` Prefabs, Arrays, Indexing & `on tick`)
- **Parameterized Scene-Builder Functions (`fn`):**
  ```alvin
  fn neon_tower(id, tx, tz, th, glow_col) {
    actor tower_$id { shape: box(2.1, th, 2.1); pos: (tx, th * 0.5, tz); surface: skyscraper; color: #1e293b }
    actor beacon_$id { shape: sphere(0.45); pos: (tx, th + 0.65, tz); color: glow_col; glow: glow_col }
  }
  ```
- **Arrays / Lists + Indexing + `for item in list`:**
  ```alvin
  let palette = [#38bdf8, #f472b6, #fde047, #34d399]
  for i in 0..8 { neon_tower(i, cos(i * 0.785) * 9, sin(i * 0.785) * 9, 6 + i, palette[i % 4]) }
  ```
- **Expanded Math Library:** `lerp(a, b, t)`, `clamp(v, lo, hi)`, `floor(x)`, `ceil(x)`, `round(x)`, `pow(a, b)`, `atan2(y, x)` alongside `sin`, `cos`, `abs`, `sqrt`, `min`, `max`, `rand`.
- **Live 60 FPS `on tick { ... }` Frame Scripting:**
  ```alvin
  on tick {
    core_orb.y = 11.4 + sin(t * 2.8) * 0.85;
    core_spire.rot_y += 0.9 * dt
  }
  ```

### 6. Ergonomic Motion Timing (`over Xs every Ys`, `osc`, `to`) & Warm Cinematic Audio
- **Burst + Pause Motion Cycles:** Separate motion duration (`over`) from repeat interval (`every`) in either order:
  ```alvin
  actor frog { y: 0 osc 5 over 1.2s every 5.0s ease bounce }
  // `osc` is a shift-free alias for `<~>`; `to` is a shift-free alias for `->`
  ```
- **Warm Cinematic Audio Presets (`sound`):** Use `wave: pad | pluck | bell | drum | snare` (instead of raw 8-bit square/sawtooth) for smooth documentary/cinematic audio.

---

## NEW IN ALVIN v5.8 (Director Edition — Private Preview)
- **Multi-Shot Camera Cuts (`cam_cut` / `cam_look` inside `timeline`):**
  - 2D: `at 4.0s { cam_cut (115, 10, 1.38) }` (smoothly pans & zooms to `(x, y, zoom)`).
  - 3D: `at 4.0s { cam_cut (-5.2, 2.4, 5.8); cam_look (0, 3.6, 0) }`.
- **2D Animated Typography (`shape: text("Title", size)`):** Supports `anim: typewriter | pop | slide`, `anim_delay:`, and `anim_dur:`.
- **2D Procedural 2-Bone IK (`shape: ik_limb(len1, len2)` + `ik_target: orb`):** Solves exact 2-bone elbow/knee inverse kinematics automatically.
- **2D Studio Film Finish:** `stage { vignette: 0.38; grain: true }`.
- **3D Organic Lathe Geometry & Expressive Characters:** `shape: lathe(r0, r1, r2, r3, h)`, `look_at: targetActor`, and 3D eye auto-blinking (`blink: 3.4`).

### TV Cartoon Mode (Sitcom / SpongeBob / Simpsons Style)
- **Stepped "On-Twos" Timing:** `stage { mode: "2d"; step_fps: 12 }` snaps motion to classic 12 FPS hand-drawn comedy timing.
- **Pose-to-Pose Faces:** `shape: mouth(w, h)` with `pose: "closed" | "open" | "ooh" | "grin" | "frown" | "chomp" | "talk"`, `shape: cartoon_eye(rx, ry)` with `lids: 0.0..0.7` and `brows: "neutral" | "angry" | "raised"`, plus timeline `set_pose actorName "ooh"`.
- **Hard 2-Tone Cel-Shading:** `cel_shadow: true` on any 2D actor.
- **Comedy Stinger SFX:** `sound sfx { wave: boing | rimshot | sad_trombone | crunch; freq: 240; dur: 0.5s }`.

### Photo & Puppet Engine (v5.8 Live2D/Spine-Style Mode)
- **Native Sprite Layers**: `actor hand { shape: sprite("hand_open", 46, 56); parent: hand_tgt; smear: true }` — accepts image URLs, `data:image/...` URIs, or built-in sprites (`"hand_open"`, `"hand_fist"`, `"hand_mic"`, `"hand_phone"`, `"mic"`, `"iphone"`).
- **Textured 2D Mesh-Skinned IK**: `actor arm { shape: ik_limb(72, 68); ik_target: tgt; texture: "olive_sleeve"; width: 28; bend: 1 }` — binds fabric/photo sleeve textures (`"olive_sleeve"`, `"suit_sleeve"`, `"denim_sleeve"`, or image URL) onto the 2-bone IK arm so limbs bend smoothly without cartoon strokes or background warping.
- **Motion-Blur Sprite Swaps**: `at 3.4s { swap_sprite hero_hand "hand_phone" }` — swaps hand/head/prop sprites cleanly mid-swing with a 2-frame velocity smear echo.
- **Audio-Driven Lip-Sync & Head Nods**: `lip_sync: true` (or `pose: "lip_sync"`) on `shape: mouth(w, h)` + `lip_nod: 3.5` on head actors automatically sync mouth visemes and nods to live Web Audio amplitude.

### 3D Physics Engine (v5.8 Rigid-Body, Magnus Spin & Verlet Cloth)
- **Rigid-Body Collisions & 4x Sub-Stepping**: `physics: rigid; mass: 2.0; restitution: 0.45; friction: 0.85; vel: (vx, vy, vz); spin: (wx, wy, wz)` — simulates real 3D actor-to-actor elastic/inelastic collisions, floor rolling torque, and tumbling stacks.
- **Aerodynamics & Magnus Spin**: Add `magnus: 0.024; drag: 0.015` on spinning projectiles (`vel:` + `spin:`) so curveballs break sharply in 3D space.
- **Live 3D Verlet Cloth**: `actor banner { shape: verlet_cloth(4.4, 2.5); pos: (-3.5, 4.6, -2.5); color: #ef4444; wind: 11.5 }` — real 81-particle 3D cloth grid pinned along the pole edge that billows in 3D wind and physically reacts when rigid bodies hit it.
