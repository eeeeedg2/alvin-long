# Alvin (.alv v5.7) — Declarative 2D/3D Animation, Games & Live GPU Raytracing

Write playable 3D games, 2D vector puppet animations, and live GPU SDF raytraced scenes right in your browser—with zero installs, no logins, and ~10x less code than raw Three.js or Canvas.

- **Live Desktop Studio:** https://eeeeedg2.github.io/alvin-long/
- **Live Mobile / iPhone Studio:** https://eeeeedg2.github.io/alvin-long/mobile.html
- **Share Feedback (20 sec):** https://docs.google.com/forms/d/e/1FAIpQLSfFoJwuEbCG0kevQIBTLMLgLdSVMC6TPNlwY4D02AbI2skYHw/viewform

## What's New in v5.7
- **Coding Engine:** Parameterized reusable `fn` scene prefabs, real `let` arrays with indexing (`palette[i % 4]`), `for item in list` loops, expanded math (`lerp`, `clamp`, `floor`, `ceil`, `round`, `pow`, `atan2`), and live 60 FPS `on tick { ... }` scripting.
- **Motion & Directing:** Secondary spring physics (`follow:`), 2D/3D Catmull-Rom `spline:` paths with auto-banking (`bank: true`), burst-and-pause cycles (`over Xs every Ys`), and shift-free `osc` / `to` aliases.
- **2D & 3D Visuals:** 2D moonlight/rim lighting (`rim:`, `ambient_tint`, `light_pos`), velocity smear echoes (`smear: true`), background DoF blur (`blur_bg: true`), live 3D raytraced water contact foam (`foam: true`), true rounded 3D capsules, and filmic color grading (`grade: "cinema" | "anime" | "noir" | "golden"`).
- **Warm Cinematic Audio & Clean UI:** Built-in `pad`, `pluck`, `bell`, `drum`, and `snare` synth presets, one-click **Share** (`#code=`) links, and a **Dev: OFF** toggle that hides the AST/VM Console by default for beginners.

Licensed under the MIT License.
