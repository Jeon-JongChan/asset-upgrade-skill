# Shaders and post-processing

1. Render Pipeline | Check passes and inputs | Required inputs are available on the target renderer
2. Vertex Shader + Fragment Shader | Separate deformation from shading | Depth and bounds align
3. UV Scrolling + Noise Texture | Animate texture samples | No wrapping or speed jumps
4. Alpha Blending + Alpha Clipping | Check blend and depth order | Stable overlap
5. Post-Processing + Anti-Aliasing | Compare effects at native scale | No smeared text or ghosts
6. GPU-Bound + Overdraw | Profile expensive views | Fallbacks work across tiers
7. Shader Compilation Stutter | Compare first use with repeat frames and trace shader or pipeline creation | First use meets the frame budget without compilation spikes
