# Alvin (`.alv` v5.6.1 Public Beta)

**A declarative programming language & zero-install browser studio for 2D vector puppet animations, 3D WebGL games, and live GPU raytracing—built to be 10× shorter than Java or Python.**

- **Desktop Studio:** Open `index.html` (or `https://<your-username>.github.io/<repo-name>/`)
- **iPhone / Mobile Studio:** Open `mobile.html` (or `https://<your-username>.github.io/<repo-name>/mobile.html`)

## Why Alvin?
- **Native 2D Vector Puppet Engine (`mode: "2d"`):** Custom SVG Bezier paths (`shape: path("...")`), parent-child joint rigging (`parent:` + `pivot:`), automatic volume-preserving squash-and-stretch (`squash:`), eye blinking (`blink:`), parallax layers, soft wispy expanding smoke (`style: smoke`), and feathered `light_cone` spotlights.
- **Live GPU SDF Raytracer (`render: raytrace`):** Per-pixel real-time ocean mirror reflections, raytraced soft penumbra shadows, 5-step AO crevice weathering, sculpted SDFs (`ship_hull`, `curved_sail`, `rock_crag`), per-pixel 3D PBR bump (`wood`, `stone`, `metal`, `fabric`), and Boolean CSG carving (`cut: true`).
- **3D WebGL PBR & AAA Game Engine:** 12 GLSL shaders, procedural loops (`for i in 0..N`), reusable `fn` blocks, `every Ns` timers, `if / else`, steering AI (`chase`, `flee`, `patrol`, `orbit`), ribbon trails, Web Audio synth, and 3D heightmap terrain with instanced swaying grass.
- **Built for Humans & AI:** Compact, deterministic syntax that compiles in ~1–3 ms locally for free and pairs seamlessly with Claude Projects (see `claude-project/`).

## Quick Example (`.alv`)
```alv
stage {
  render: raytrace;
  sky: #0b1636 -> #ff7f42;
  ocean: #043259;
  smooth: 0.12
}

camera { orbit: 15.5; height: 4.6; look_y: 2.6; speed: 0.2 }
light sun { dir: (0.58, -0.19, -0.79); color: #ffd093; intensity: 2.4 }

actor hull { shape: ship_hull(9.2, 3.2, 1.9); pos: (0, 0.55, 0); surface: wood; color: #6b3a19; y: 0.35 <~> 0.75 every 3s ease smooth }
actor sail { shape: curved_sail(3.6, 2.4, 0.7); pos: (0, 3.6, 0.4); surface: fabric; color: #fff6e5; y: 3.4 <~> 3.8 every 3s ease smooth }
actor mast { shape: cylinder(0.11, 7.8); pos: (0, 4.6, 0.25); surface: wood; color: #42220d; y: 4.4 <~> 4.8 every 3s ease smooth }
```

## Deploy Live in 2 Minutes (GitHub Pages)
1. Create a new public repository on **GitHub** (e.g., `alvin-lang`).
2. Upload all files from this folder (`index.html`, `mobile.html`, `README.md`, and `claude-project/`).
3. Go to **Settings → Pages → Source**, choose **Deploy from a branch** (`main` / `/root`), and click **Save**.
4. Your live beta studio will be online at `https://<your-username>.github.io/alvin-lang/` within ~60 seconds.

## Using With Claude Projects
Upload `claude-project/ALVIN_V561_CLAUDE_PROJECT_IPHONE.md` and `claude-project/alvin-v561-engine-core.js` to your Claude Project's **Context** tab to prompt live 2D/3D Alvin scenes directly on desktop or iPhone.

## Beta Status & Feedback
Alvin v5.6.1 is an **early public beta**. Open a GitHub Issue to report bugs, share `.alv` creations, or request new language primitives.
