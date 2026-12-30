# Streaming and performance

| Term | Usage |
|---|---|
| **Level Streaming / World Streaming** | Load nearby regions and release distant content. |
| **World Partition** | Stream Unreal world cells relative to active sources. |
| **Streaming Cell / Streaming Source** | Select spatial chunks around players or future destinations. |
| **Data Layers** | Group Unreal actors for alternate world states. |
| **Level of Detail (LOD)** | Simplify objects as their projected size decreases. |
| **Hierarchical LOD (HLOD)** | Replace distant groups with simplified proxies. |
| **Impostor** | Substitute imagery for distant geometry. |
| **Frustum Culling / Occlusion Culling** | Reject geometry outside the view or hidden by occluders. |
| **Instancing / GPU Instancing** | Reuse meshes across many transforms with fewer submissions. |
| **Draw Call / Batching** | Group compatible rendering work to reduce CPU overhead. |
| **Overdraw** | Measure repeated shading of the same pixels. |
| **Mipmaps** | Use smaller filtered textures for distant surfaces. |
| **Texture Streaming** | Load texture detail levels according to visibility and memory. |
| **Object Pooling** | Reuse objects after resetting transient state. |
| **Frame Budget / Frame Time** | Compare measured frame cost with the target interval. |
| **Profiling / Bottleneck** | Measure where time and memory are consumed. |
| **Frame Pacing / Stutter** | Track uneven presentation intervals and isolated stalls. |
| **Quality Validation / Visual Regression Testing** | Compare matching views and check motion and cost. |
| **Frames Per Second (FPS)** | Measure rendered frames per second over an interval. |
| **CPU-Bound / GPU-Bound** | Identify whether CPU or GPU work limits throughput. |
| **Shader Compilation Stutter** | Check stalls when new shader variants first appear. |
