# Langfuse Observability Plugin

This plugin ships bundled with Hermes but is **opt-in** — it only loads when
you explicitly enable it.

## Enable

Pick one:

```bash
# Interactive: walks you through credentials + SDK install + enable
hermes tools  # → Langfuse Observability

# Manual
pip install langfuse
hermes plugins enable observability/langfuse
```

## Required credentials

Set these in `~/.hermes/.env` (or via `hermes tools`):

```bash
HERMES_LANGFUSE_PUBLIC_KEY=pk-lf-...
HERMES_LANGFUSE_SECRET_KEY=sk-lf-...
HERMES_LANGFUSE_BASE_URL=https://cloud.langfuse.com   # or your self-hosted URL
```

Without the SDK or credentials the hooks no-op silently — the plugin fails
open.

## Privacy defaults

Langfuse tracing is metadata-only by default:

```bash
HERMES_LANGFUSE_CAPTURE_CONTENT=false
HERMES_LANGFUSE_CAPTURE_TOOL_IO=false
```

With those defaults, the plugin sends identifiers and operational metadata
only: session/turn/task IDs, model/provider, latency, token/cost usage, tool
name/status/duration, payload character/byte counts, errors/retries, and
environment/release tags. It does not send system prompts, user or assistant
message bodies, prompt/response bodies, tool schemas, tool arguments, tool
results, file/vault contents, or secrets.

Full content capture requires explicit opt-in:

```bash
HERMES_LANGFUSE_CAPTURE_CONTENT=true   # prompt and model response bodies
HERMES_LANGFUSE_CAPTURE_TOOL_IO=true   # tool arguments and tool results
```

Existing truncation and data-URI redaction still apply when capture is enabled.
Use full capture only with synthetic or otherwise approved data.

## Isolated pilot profile

For a local metadata-only pilot, use a disposable profile and a clean
allowlisted environment so ambient shell credentials do not leak into Hermes:

```bash
env -i \
  HOME="$HOME" \
  PATH="$PATH" \
  HERMES_PROFILE=langfuse-pilot \
  HERMES_LANGFUSE_PUBLIC_KEY=pk-lf-example \
  HERMES_LANGFUSE_SECRET_KEY=sk-lf-example \
  HERMES_LANGFUSE_BASE_URL=http://localhost:3000 \
  HERMES_LANGFUSE_ENV=local-pilot \
  HERMES_LANGFUSE_RELEASE=metadata-only \
  HERMES_LANGFUSE_CAPTURE_CONTENT=false \
  HERMES_LANGFUSE_CAPTURE_TOOL_IO=false \
  hermes chat -q "synthetic observability smoke test"
```

Replace the example keys with credentials for the pilot project only. Do not
reuse the default profile for privacy testing.

## Verify

```bash
hermes plugins list                 # observability/langfuse should show "enabled"
hermes chat -q "hello"              # then check Langfuse for a "Hermes turn" trace
```

## Optional tuning

```bash
HERMES_LANGFUSE_ENV=production       # environment tag
HERMES_LANGFUSE_RELEASE=v1.0.0       # release tag
HERMES_LANGFUSE_SAMPLE_RATE=0.5      # sample 50% of traces
HERMES_LANGFUSE_MAX_CHARS=12000      # max chars per field (default: 12000)
HERMES_LANGFUSE_DEBUG=true           # verbose plugin logging
```

## Disable

```bash
hermes plugins disable observability/langfuse
```
