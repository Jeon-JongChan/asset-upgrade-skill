# UVs and baking

| Term | Usage |
|---|---|
| **UV Unwrapping** | Flatten surfaces into texture coordinates. |
| **UV Seam / UV Island** | Choose cuts and separate UV regions to control stretching. |
| **Texel Density** | Match texture pixels per unit across adjacent surfaces. |
| **UV Packing** | Arrange UV islands with margins for filtering. |
| **Baking / High-to-Low Baking** | Store computed surface data in textures, often from a denser source. |
| **Bake Cage** | Limit projection rays to avoid capturing neighboring parts. |
| **Normal Map Baking** | Transfer surface directions from a detailed mesh. |
| **Ambient Occlusion Baking / AO Baking** | Precompute how much surrounding geometry blocks ambient light. |
| **Tangent Space** | Express directions relative to the surface and match baker conventions. |
| **Curvature Map** | Measure convex and concave regions for masks. |
| **ID Map** | Encode distinct regions as colors for material selection. |
