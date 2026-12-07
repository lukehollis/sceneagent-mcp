---
name: sceneagent
description: Turn a 3D scan (Gaussian splat, photogrammetry, LiDAR or video) into a simulation-ready OpenUSD or MJCF robot scene, then run policy evaluations in that scene, through the SceneAgent MCP server. Scenes get segmented objects, predicted physics, articulated joints and digital sisters. Use when building Isaac Sim, Isaac Lab or MuJoCo scenes from real-world captures, evaluating a robot policy in a scanned scene, or checking SceneAgent jobs, experiments and live robots.
---

# SceneAgent: scan to sim-ready scene, then policy evaluation

SceneAgent (`https://app.sceneagent.dev/mcp`) turns a 3D capture of a real room or object into a simulation-ready
scene for NVIDIA Isaac Sim, Isaac Lab, MuJoCo and Unreal Engine. Agents can then run policy evaluations in that scene.

## Connect the server first

This skill uses the tools of the SceneAgent MCP server. If tools such as `list_scenes` are not available, the server
is not connected. Ask the user to add this remote MCP server (Streamable HTTP) to their client and sign in with their
SceneAgent account:

```json
{
  "mcpServers": {
    "sceneagent": {
      "type": "http",
      "url": "https://app.sceneagent.dev/mcp"
    }
  }
}
```

The entry for each client (Claude Code, Codex, Cursor, VS Code, Gemini CLI, Antigravity) is in the Connect section of
https://github.com/lukehollis/sceneagent-mcp. Do not change the user's client configuration without asking.

## 1. Turn a capture into a sim-ready scene

- For local photo sets, videos or scans, call `create_capture_upload` with relative file paths and byte sizes to get
  presigned object-storage targets. Upload each file to its presigned URL, call `finalize_capture_upload` to verify
  byte sizes, and start the conversion with `upload_and_process_capture`.
- Conversion segments objects, predicts physical properties (material, mass, friction, rigidity), decomposes
  articulated parts and joints, and exports OpenUSD and MJCF packages.
- Follow a processing job with `get_processing_job` (stage and verified output artifacts). Follow a GPU job with
  `get_gpu_job` (stage, log lines, checkpoint progress, review evidence, gate results and critic verdicts). Send
  corrections with `send_job_feedback`, and continue a stopped checkpoint with `resume_gpu_job`.
- Check the result with `inspect_scene` (object counts, USD export readiness, ownership) or `render_scene` (a composite
  view of the 3DGS background and the articulated foreground meshes). `list_scenes` lists finished scenes.

## 2. Evaluate a policy in the scene

- Call `list_experiments` and `get_experiment` to read existing policy evaluations, digital sisters runs and failure
  breakdowns.
- Call `run_experiment_workflow` with an `experimentId` and a `workflow` to register or start a policy evaluation,
  real2sim2real adaptation or bimanual autoresearch workflow under the user's account.
- Call `generate_digital_sisters` to set up a grid of lighting, size and material variations of a scene.
- Read results back with `get_experiment`. They also appear on the experiments page of the user's account.

## 3. Quote before metered compute

- Check `get_balance` and call `estimate_processing` (no charge) or `list_gpu_offers` before starting metered jobs
  (`submit_processing`, `run_gpu_job`, `generate_digital_sisters`).
- Confirm the expected cost and ceiling with the user before starting a job. `run_gpu_job` rents a real GPU.

## Links for the user

Scene and experiment tools return a `browserUrl` that opens the result in the browser, already signed in. Give it to
the user to open. The links expire, so do not store them.
