# RADAR SART S4 — PlayCanvas Engine Interactive 3D Simulator (`RS_style`)

**Live Browser Test Link (PlayCanvas WebGL2):** https://ridvanbsaglam.github.io/radar-sart-s4-playcanvas/
**Godot 4.7.2 WebGL2 Twin (Side-by-Side):** https://ridvanbsaglam.github.io/radar-sart-s4-simulator/

Interactive 3D **9.2–9.5 GHz X-Band Radar SART (IMO A.802(19))** emergency deployment & engineering cutaway simulator built with **Autodesk Maya 2027** (115 zero-defect meshes, full internal cutaway) and **PlayCanvas Engine v2.24.3 + Vite + TypeScript**.

### Highlights vs. Godot WebGL2 Export
- **Ultra-Fast Web Boot:** Entire engine + app JS bundle is **354 KB gzipped** (~14.5 MB total with 8.17 MB hero GLB & audio vs 65.8 MB raw WASM+PCK).
- **Authentic `RS_style` UI:** Real CSS `backdrop-filter: blur()` smoky top-hairline glass, Retina SVG icon rail, 60fps HTML5 `<canvas>` X-Band PPI radar scope, and responsive mobile pinch-zoom + touch orbit.
- **Real-Time GLSL Cutaway Shader:** Custom PlayCanvas 2.24 `litUserMainStartPS` / `litUserMainEndPS` cutaway slice with glowing safety-orange cut edge and pixel-exact GPU `pc.Picker` selection through sliced shells.
- **Full SOLAS Narrative & Interlocks:** *M/V Borealis* North Sea distress briefing, 4-step Direct-3D hardware activation, 4-stage vertical pole (`> 1.0 m`), `SAR-07` X-Band homing (`12 dots → concentric arcs < 1.5 NM`), STCW Debrief, and Clean Light Studio Inspection Lab (`T`).
