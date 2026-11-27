---
name: sceneagent
description: Convert 3D captures (Gaussian splats, photogrammetry, LiDAR, video) into simulation-ready OpenUSD and MJCF robot scenes with segmented objects, predicted physics, articulated joints, Digital Sisters and policy evaluation via the SceneAgent MCP server. Use when building Isaac Sim, Isaac Lab, MuJoCo or Unreal scenes from real-world captures or inspecting SceneAgent scenes, GPU jobs, experiments and live robots.
---

# SceneAgent Real2Sim Workflow

SceneAgent (`https://app.sceneagent.dev/mcp`) turns real-world 3D captures into simulation-ready robot environments for NVIDIA Isaac Sim, Isaac Lab, MuJoCo and Unreal Engine.

## Key Procedures

1. **Inspect existing scenes and experiments**
   - Call `list_scenes` to find converted 3DGS, OpenUSD and Isaac Lab scenes and their pre-authenticated `browserUrl` links.
   - Call `inspect_scene` to read object counts, USD export readiness and ownership, or `render_scene` to render a composite view of the 3DGS background and articulated foreground meshes.
   - Call `list_experiments` and `get_experiment` to inspect policy evaluations, Digital Sisters runs and failure breakdowns.

2. **Upload and convert a new 3D capture**
   - For local photo sets, videos or scans, call `create_capture_upload` with relative file paths and byte sizes to obtain presigned object-storage targets, upload each file to its presigned URL, call `finalize_capture_upload` to verify byte sizes, and submit conversion with `upload_and_process_capture`.
   - Conversion segments objects, estimates physical properties (material, mass, friction, rigidity), decomposes articulated parts and joints, and exports OpenUSD and MJCF packages.

3. **Quote before metered GPU compute**
   - Check `get_balance` and call `estimate_processing` (zero charge) or `list_gpu_offers` before starting metered jobs (`submit_processing`, `run_gpu_job`, `generate_digital_sisters`).
   - Confirm expected cost and ceiling with the user before dispatching a GPU job.
   - Monitor progress, gate checks and critic verdicts with `get_gpu_job`, and send review corrections with `send_job_feedback`.
