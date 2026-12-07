<img src="assets/icon.png" alt="SceneAgent" width="72" height="72">

# SceneAgent MCP server

[SceneAgent](https://sceneagent.dev/?utm_source=github&utm_campaign=agent-marketplaces) turns a 3D scan into a
simulation-ready robot scene, then runs policy evaluations in that scene. This repository holds the MCP connector
configuration, client manifests and agent skill for `https://app.sceneagent.dev/mcp`. Its MCP Registry name is
`dev.sceneagent/sceneagent`.

[![SceneAgent MCP connector on Glama](https://glama.ai/mcp/connectors/dev.sceneagent/sceneagent/badges/score.svg)](https://glama.ai/mcp/connectors/dev.sceneagent/sceneagent)

- **Scan to scene:** 3D Gaussian splats (3DGS `.ply`, `.splat`, `.spz`), photogrammetry photo sets, LiDAR scans and
  video become simulation-ready OpenUSD and MJCF scenes for NVIDIA Isaac Sim, Isaac Lab, MuJoCo and Unreal Engine.
- **Objects:** each object is segmented and gets predicted physical properties (material, mass, friction, rigidity),
  parts and articulated joints.
- **Policy evaluation:** agents start policy evaluation and real2sim2real workflows in the scene, generate digital
  sisters (lighting, scale and material variations) and read the results back.
- **Live robots:** agents read live robot camera streams and telemetry.
- **Sign-in:** OAuth 2.1 with Dynamic Client Registration and PKCE (`S256`) for hosted chat clients, or a personal
  `Authorization: Bearer sa_...` token from
  [app.sceneagent.dev/account](https://app.sceneagent.dev/account?utm_source=github&utm_campaign=agent-marketplaces).

## Install the agent skill

The skill in `skills/sceneagent` teaches a coding agent the SceneAgent workflow. Install it with the
[skills](https://github.com/vercel-labs/skills) CLI:

```bash
npx skills add lukehollis/sceneagent-mcp
```

The skill calls the MCP server, so connect the server too.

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

Or install the Claude Code plugin from this repository. It brings the server and the skill:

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
| `create_capture_upload` | Starts a direct-to-storage upload session for photos, video or scans |
| `upload_and_process_capture` | Submits a capture to the real2sim pipeline to segment objects, predict physics, articulate joints and export USD/MJCF |
| `list_scenes` | Lists converted 3DGS, OpenUSD and Isaac Lab scenes with pre-authenticated browser links |
| `inspect_scene` | Reads object counts, USD export readiness and ownership for a scene |
| `render_scene` | Renders a composite view of the 3DGS background and articulated foreground meshes |
| `run_experiment_workflow` | Registers or starts a policy evaluation, real2sim2real adaptation or bimanual autoresearch workflow |
| `list_experiments` / `get_experiment` | Lists and inspects policy evaluation, digital sisters and real2sim2real experiments |
| `generate_digital_sisters` | Launches a digital sisters variation grid across lighting, size and material |
| `estimate_processing` / `get_balance` | Quotes processing cost with zero charge and checks workspace compute credit |
| `list_live_robots` / `get_robot` | Reads live robot connection status, camera streams and sensor telemetry |

## Links

- Website: [sceneagent.dev](https://sceneagent.dev/?utm_source=github&utm_campaign=agent-marketplaces)
- Agent manual: [https://app.sceneagent.dev/agents.md](https://app.sceneagent.dev/agents.md)
- Privacy policy: [https://app.sceneagent.dev/privacy](https://app.sceneagent.dev/privacy)
- Terms of service: [https://app.sceneagent.dev/terms](https://app.sceneagent.dev/terms)
- Support: `hello@sceneagent.dev`
