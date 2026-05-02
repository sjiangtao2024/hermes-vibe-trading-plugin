# Hermes Vibe-Trading Plugin

Hermes plugin that bridges Hermes Agent to a running [Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) API service.

It lets Hermes forward natural-language finance research requests to Vibe-Trading Agent, then return the final report back to the chat channel where Hermes is running.

## What It Provides

- `vibe_ask`: forward a general finance or trading research question to Vibe-Trading Agent.
- `vibe_ask_ashare`: forward A-share research questions with AKShare-first instructions.
- `vibe_health`: check the Vibe-Trading API health endpoint.
- `vibe_list_skills`: list Vibe-Trading finance skills.
- `vibe_list_swarm_presets`: list available Vibe-Trading swarm presets.
- `vibe_run_swarm`: start a Vibe-Trading multi-agent swarm run.
- `vibe_get_swarm_run`: fetch a swarm run result.
- `vibe_create_session`: create a Vibe-Trading Agent session.
- `vibe_send_message`: send a message to an existing session.
- `vibe_get_run_result`: fetch a Vibe-Trading run result.
- `vibe_list_runs`: list recent Vibe-Trading runs.

## Requirements

- Hermes Agent with local/user plugin support.
- A running Vibe-Trading API service.
- Network access from Hermes Agent to the Vibe-Trading API.

The plugin uses only Python standard library modules.

## Install

Copy the plugin directory into your Hermes user plugins directory:

```bash
mkdir -p ~/.hermes/plugins
cp -R plugins/vibe-trading ~/.hermes/plugins/vibe-trading
```

Enable it in your Hermes config:

```yaml
plugins:
  enabled:
    - vibe-trading
```

Set the Vibe-Trading API URL:

```bash
export VIBE_TRADING_BASE_URL="http://localhost:8899"
```

Restart Hermes Agent after changing plugin config.

## Configuration

| Environment variable | Default | Description |
| --- | --- | --- |
| `VIBE_TRADING_BASE_URL` | `http://localhost:8899` | Base URL for the Vibe-Trading API |
| `VIBE_TRADING_TIMEOUT_SECONDS` | `20` | Timeout for single HTTP requests |
| `VIBE_TRADING_AGENT_TIMEOUT_SECONDS` | `600` | Max time to wait for a Vibe-Trading Agent answer |
| `VIBE_TRADING_AGENT_POLL_SECONDS` | `3` | Poll interval for session messages |

## Example Prompts

General health check:

```text
Check whether Vibe-Trading is available.
```

A-share research:

```text
Use Vibe-Trading to summarize recent trend, technical indicators, and risk points for 600519.SH.
```

Swarm research:

```text
Run the Vibe-Trading investment_committee preset for target=600519.SH and market=A股.
```

## Why Plugin Instead of MCP

This plugin keeps Hermes core unchanged and calls the existing Vibe-Trading REST API.

That is intentionally lighter than exposing every Vibe-Trading MCP tool directly to Hermes:

- Vibe-Trading already has its own Agent workflow.
- Hermes only needs a focused bridge for routing and result cleanup.
- Fewer tools are exposed to the Hermes model, reducing tool-selection noise.
- Vibe-Trading and Hermes can be deployed and upgraded independently.

MCP can still be useful if you want Hermes to call low-level Vibe-Trading tools directly. This plugin is optimized for the natural-language Agent forwarding workflow.

## Financial Disclaimer

This plugin is for financial research workflow automation only.

It does not provide investment advice, personalized trading recommendations, brokerage integration, or automated order execution. Outputs from Vibe-Trading should be treated as research material and reviewed independently.

## Development

Run tests:

```bash
python -m pytest
```

The tests mock HTTP calls and do not require a live Vibe-Trading service.
