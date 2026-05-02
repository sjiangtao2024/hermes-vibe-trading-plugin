# Install

## 1. Deploy Vibe-Trading

Deploy Vibe-Trading first and confirm the API is reachable:

```bash
curl http://localhost:8899/health
```

Expected response:

```json
{"status":"healthy","service":"Vibe-Trading API"}
```

## 2. Install the Hermes Plugin

Copy the plugin into the Hermes user plugin directory:

```bash
mkdir -p ~/.hermes/plugins
cp -R plugins/vibe-trading ~/.hermes/plugins/vibe-trading
```

## 3. Enable the Plugin

Add it to Hermes config:

```yaml
plugins:
  enabled:
    - vibe-trading
```

## 4. Configure the API URL

Set the API URL in the environment used by Hermes:

```bash
export VIBE_TRADING_BASE_URL="http://localhost:8899"
```

If Vibe-Trading runs on another host, replace the URL with the address reachable from Hermes.

## 5. Restart Hermes

Restart Hermes Agent so it reloads the plugin.
