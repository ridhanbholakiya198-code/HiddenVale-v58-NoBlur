Hidden Vale v77 — Option 1: Hybrid 3D Mesh + True Planar Water Reflection (100% Offline)
========================================================================================
- ZERO 96-step terrain raymarching -> Pre-baked 3D heightfield mesh (assets/terrain.bin, 108k tris)
- ZERO 48-step monolith SDF raymarching -> Pre-baked Surface Nets 3D meshes (assets/monoliths.bin, 181k tris with animated cyan waterfalls!)
- ZERO 36-step water refraction raymarching -> Fast 1-step depth seabed refraction + caustics
- TRUE PLANAR WATER REFLECTION FBO (half-res exact y=0 mirror) -> ZERO waterfall/monolith reflection offset error anywhere on the map!
- 100% Offline NASA Jupiter (PIA07782) + Rings + Stars + Clouds + Early-Z Sky Pass -> Razor-sharp full resolution!
- Meter HUD moved below CINEMA button so buttons never overlap.

How to run (Termux / PC):
  cd vale
  python3 -m http.server 8080
  Open http://localhost:8080/index.html (or meter.html for FPS meter)
