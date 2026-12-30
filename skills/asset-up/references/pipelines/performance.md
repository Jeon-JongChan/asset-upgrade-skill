# Streaming and frame cost

1. Frame Time + Profiling | Record repeatable routes | Repeated runs use the same route and settings
2. CPU-Bound + GPU-Bound | Separate CPU and GPU work | Timings isolate the limiting workload
3. Instancing + Occlusion Culling | Tune repeated and hidden objects | Visible objects remain
4. LOD + HLOD | Adjust distance proxies | No visible gaps or silhouette jumps at LOD switches
5. Texture Streaming + Level Streaming | Tune loading and release points | Required assets are ready on arrival
6. Frame Pacing + Stutter | Compare cold and warm runs | Cold and warm runs meet agreed frame-time and memory limits
