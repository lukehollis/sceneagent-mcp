<img src="assets/icon.png" alt="SceneAgent" width="72" height="72">

# SceneAgent MCP server

[SceneAgent](https://sceneagent.dev) turns 3D captures into simulation-ready scenes for robotics (real2sim).
This repository holds the public MCP connector configuration and client manifests for `https://app.sceneagent.dev/mcp`
(Official MCP Registry: `dev.sceneagent/sceneagent`).

[![SceneAgent MCP connector on Glama](https://glama.ai/mcp/connectors/dev.sceneagent/sceneagent/badges/score.svg)](https://glama.ai/mcp/connectors/dev.sceneagent/sceneagent)

- **Inputs:** 3D Gaussian splats (3DGS `.ply`, `.splat`, `.spz`), photogrammetry photo sets, LiDAR scans and video.
- **Outputs:** Segmented objects, predicted physical properties (material, mass, friction, rigidity), decomposed parts and articulated joints, and Digital Sisters (lighting, scale and material variations), exported as **OpenUSD** and **MJCF** for **NVIDIA Isaac Sim**, **Isaac Lab**, **MuJoCo** and **Unreal Engine**.
- **Robot learning & live streams:** Inspect policy evaluation runs, bimanual manipulation experiments and live physical robot camera and telemetry feeds.
- **Sign-in:** OAuth 2.1 with Dynamic Client Registration and PKCE (`S256`) for hosted chat clients, or a personal `Authorization: Bearer sa_...` token from [app.sceneagent.dev/account](https://app.sceneagent.dev/account).

Built by the Harvard Computational Robotics Group (arXiv 2610.34745).

## Connect

### claude.ai and ChatGPT

Add a custom MCP connector with the URL:

```text
https://app.sceneagent.dev/mcp
```

Sign in with your SceneAgent account when prompted.

### Claude Code

OAuth over HTTP:

```bash
claude mcp add --transport http sceneagent https://app.sceneagent.dev/mcp
```

Or install the Claude Code plugin from this repository:

```bash
claude plugin marketplace add lukehollis/sceneagent-mcp
claude plugin install sceneagent@sceneagent-mcp
```

### OpenAI Codex

```bash
codex mcp add sceneagent --url https://app.sceneagent.dev/mcp
```

### Cursor (`mcp.json`)

```json
{
  "mcpServers": {
    "sceneagent": {
      "url": "https://app.sceneagent.dev/mcp"
    }
  }
}
```

### VS Code (`.vscode/mcp.json`)

```json
{
  "servers": {
    "sceneagent": {
      "type": "http",
      "url": "https://app.sceneagent.dev/mcp"
    }
  }
}
```

### Gemini CLI

```bash
gemini extensions install https://github.com/lukehollis/sceneagent-mcp
```

### Antigravity

```bash
agy mcp add sceneagent https://app.sceneagent.dev/mcp
```

## Key tools

| Tool | What it does |
| --- | --- |
| `list_scenes` | Lists converted 3DGS, OpenUSD and Isaac Lab scenes with pre-authenticated browser links |
| `inspect_scene` | Reads object counts, USD export readiness and ownership for a scene |
| `render_scene` | Renders a composite view of the 3DGS background and articulated foreground meshes |
| `create_capture_upload` | Starts a direct-to-storage upload session for photos, video or scans |
| `upload_and_process_capture` | Submits a capture to the real2sim pipeline to segment objects, predict physics, articulate joints and export USD/MJCF |
| `generate_digital_sisters` | Launches a Digital Sisters variation grid across lighting, size and material |
| `list_experiments` / `get_experiment` | Lists and inspects policy evaluation, digital sisters and real2sim2real experiments |
| `estimate_processing` / `get_balance` | Quotes processing cost with zero charge and checks workspace compute credit |
| `list_live_robots` / `get_robot` | Reads live robot connection status, camera streams and sensor telemetry |

## Links

- Website: [https://sceneagent.dev](https://sceneagent.dev)
- Agent manual: [https://app.sceneagent.dev/agents.md](https://app.sceneagent.dev/agents.md)
- Privacy policy: [https://app.sceneagent.dev/privacy](https://app.sceneagent.dev/privacy)
- Terms of service: [https://app.sceneagent.dev/terms](https://app.sceneagent.dev/terms)
- Support: `hello@sceneagent.dev`
