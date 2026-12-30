# Materials

| Term | Usage |
|---|---|
| **Physically Based Rendering (PBR) / PBR Workflow** | Model plausible light response using measured surface properties. |
| **PBR Material / Material Style** | Define a consistent range of reflection and color for each material. |
| **Texturing** | Author color, relief and reflectance data. |
| **Base Color / Albedo** | Store unlit surface color or metallic reflectance in a metalness workflow. |
| **Normal Map** | Change shading directions without altering silhouette or collision. |
| **Detail Normal Map** | Layer fine relief over larger folds. |
| **Roughness Map** | Control reflection spread across a surface. |
| **Roughness Variation** | Distinguish polished contact areas from dull surroundings. |
| **Metallic Map / Metalness** | Separate exposed metal from dielectric coatings. |
| **Ambient Occlusion Map / AO Map** | Store ambient visibility and avoid double-darkening contact areas. |
| **Height Map** | Encode elevation relative to a reference surface. |
| **Displacement Mapping** | Move real surface positions with sufficient geometry. |
| **Parallax Occlusion Mapping (POM)** | Trace a height field in texture space to simulate recessed depth. |
| **Emissive Map / Emission Map** | Mask self-lit regions. Nearby illumination needs renderer support or lights. |
| **Subsurface Scattering (SSS)** | Approximate light entering and exiting at different surface points. |
| **Anisotropy** | Stretch highlights along directions such as hair or brushed metal. |
| **Micro Surface Detail / Skin Microdetail** | Add pores or fine grain only at visible scales. |
| **Surface Imperfections** | Place fingerprints, dust and scratches along use patterns. |
| **Flat Color** | Use uniform color to isolate shape and composition. |
| **Channel Packing** | Store independent scalar masks in separate texture channels. |
| **Triplanar Mapping** | Blend three axis projections to reduce stretching on cliffs. |
| **Material Instance** | Override parameters while sharing a parent material. |
