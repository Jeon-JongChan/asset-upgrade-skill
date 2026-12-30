# Indirect light and shadows

| Term | Usage |
|---|---|
| **Direct Lighting / Indirect Lighting** | Separate light arriving directly from light reflected by surfaces. |
| **Global Illumination (GI)** | Estimate light transport between surfaces. |
| **Bounce Light / Color Bleeding** | Let nearby colored surfaces tint indirect light. |
| **Baked Lighting / Lightmap** | Precompute illumination and store it on surfaces. |
| **Real-Time Lighting / Mixed Lighting** | Compute light at runtime or combine it with baked contributions. |
| **Light Probe** | Sample spatial lighting data for moving objects. |
| **Reflection Probe** | Capture nearby surroundings for reflective surfaces. |
| **Ambient Occlusion (AO)** | Approximate reduced ambient visibility in crevices. |
| **Screen Space Ambient Occlusion (SSAO)** | Estimate ambient visibility from screen data with limited off-screen coverage. |
| **Contact Shadows** | Resolve small shadows where objects meet. |
| **Soft Shadows / Penumbra** | Represent partial occlusion at shadow edges. |
| **Shadow Map** | Compare surface depth with depth seen from a light. |
| **Cascaded Shadow Maps (CSM)** | Allocate directional shadow resolution by camera distance. |
| **Shadow Bias** | Offset depth comparisons to reduce acne without detaching shadows. |
| **Lumen** | Unreal's dynamic indirect lighting and reflection system. |
