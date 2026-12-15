# threejs-model-forge — Dedicated 3D Asset Project Instructions

This repository (`C:\Rich\Model`, remote `https://github.com/ASSHRiving/threejs-model-forge`) is a dedicated project for building interactive procedural Three.js 3D model generators and exporting clean assets (`.glb`, `.obj`, `.png` PBR maps, and Unity URP C# controllers).

## Workflow & Conventions

1. **Skill Reference**: Activate and follow [threejs-model-to-unity-pipeline](.agent/skills/threejs-model-to-unity-pipeline/SKILL.md) whenever generating or modifying a 3D model forge.
2. **Per-Asset Directory Layout**:
   - Place each asset in `<asset-name>/Tools/ModelForge/<asset_name>_forge.html` (or match existing repo layout if updating an existing asset).
   - Place accompanying Unity URP C# scripts in `<asset-name>/Assets/Scripts/` inside a unique `ModelForge.<AssetName>` namespace so multiple assets can coexist in one Unity project without class-name collisions.
3. **Showcase & Docs Sync**:
   - Add a new numbered card in `index.html` (updating the header model count badge if present) and a corresponding row in `README.md`.
   - Verify all relative links in `index.html` resolve to existing files before committing.
4. **Local Preview**:
   - Serve the repo root over HTTP (e.g., `python -m http.server 8767`) so `Blob` `.glb`/`.obj`/`.png` exports work cleanly without `file://` restrictions.
5. **Git & GitHub**:
   - Keep `main` synced with `origin` (`https://github.com/ASSHRiving/threejs-model-forge.git`) and commit/push verified changes when requested.
