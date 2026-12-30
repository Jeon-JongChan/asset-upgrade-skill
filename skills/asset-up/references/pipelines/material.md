# Materials and baking

1. Texel Density + UV Seam | Check seams with a grid | UV grid stays square and consistent across seams
2. Base Color + Metallic Map | Separate metal and coatings | No baked direct shadows
3. Roughness Map | Tune reflection spread | Materials read distinctly
4. Tangent Space + Normal Map | Match tangent conventions | No inverted relief or seams
5. Surface Imperfections | Place wear by contact | Large forms remain clear
6. Channel Packing + Mipmaps | Inspect channel imports and filtering | No incorrect channels or shimmer
7. Emissive Map | Isolate self-emission from direct and indirect light at fixed exposure | Only intended regions glow and nearby illumination matches the lighting design
