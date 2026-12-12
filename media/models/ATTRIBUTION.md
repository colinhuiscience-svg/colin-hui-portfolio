# 3D media attribution

- `Flamingo.glb` and `Stork.glb`: Three.js examples repository, https://github.com/mrdoob/three.js, downloaded from the official examples/models/gltf directory. Verify the repository license before public publication and retain this note.
- `colin-driver-avatar.glb`: generated from the user-supplied Colin portrait for this portfolio.
- `dromedary-camel.glb`: generated for this portfolio; retain the generation provenance in project history.
- `concert-grand-piano.glb`: generated for this portfolio; retain the generation provenance in project history.

Do not represent a generated asset as an external stock model. Recheck license/provenance before final publication.

## Real-time studio update — 7 December 2026

`hero-gears.glb`, `method-build.glb`, `method-code.glb`, `studio-synthesizer.glb`, `studio-organ.glb`, `studio-percussion.glb` and `achievement-badge.glb` were generated for this portfolio using P2-20260801 with detailed PBR textures, delight enabled and v3.5-20260815 generation. Gears, robot/computer and badge used completed generated studio references; laptop, synthesizer, organ and percussion used text descriptions. They are generic decorative props, not representations of Colin’s actual projects or a specific earned badge.

Raw masters are retained privately in the ignored `render-production/models/` folder. The browser copies were optimized with the MIT-licensed [glTF Transform CLI 4.5.1](https://github.com/donmccurdy/glTF-Transform), following [official CLI guidance](https://gltf-transform.dev/cli): texture resize to maximum 1536px and WebP quality 90, without removing geometry. Reproduction: `tools/optimize-studio-models.sh`. The older `concert-grand-piano.glb` is reused, not regenerated.

Book geometry and procedural paper/cloth textures are authored locally in `createBookObject.ts`. Actual extruded letterform meshes use Noto Serif CJK HK Regular under SIL OFL 1.1, retained in `../letterforms/OFL.txt` and `../letterforms/ATTRIBUTION.md`. Lighting uses Three.js’s bundled RoomEnvironment (Three.js MIT licence), PMREM and real-time physical lights; no external HDRI download or generated video is involved.
