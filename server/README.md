# Atuin AI Server

A minimal self-hosted server for the Atuin AI protocol, backed by any
OpenAI-compatible chat-completions endpoint.

The [client](../client) talks to it: set `endpoint` in the client's
`ai.toml` to this server, and chat runs against your own models.

Commands below run from this `server/` directory.

## Quick start (Docker)

```sh
# Copy the server config file into your local config file.
# Please see the comment lines in the example file for more details.
cp config.example.toml config.toml

# Run the server in your docker container.
docker run \
  -v ./config.toml:/etc/atuin-ai/config.toml \
  -p 8080:8080 \
  --add-host host.docker.internal:host-gateway \
  ghcr.io/atuinsh/atuin-ai-server:latest
```

Or build your own image:

```sh
docker build -t atuin-ai-server .
```

The example config reaches Ollama on the Docker host through
`host.docker.internal`. Docker Desktop defines that name, and `--add-host`
defines it on Linux, where it is the Docker bridge rather than loopback. Ollama
only listens on loopback by default, so on Linux start it with
`OLLAMA_HOST=0.0.0.0`, and keep port 11434 off the public network.

## Logging

Set `LOG_FORMAT` to choose the log output format:

- `text` (default): one human-readable line per entry.
- `json`: one JSON object per line, with `time`, `level`, `message` and
  `logger`.
- `ecs`: one [Elastic Common Schema](https://www.elastic.co/guide/en/ecs/current/index.html)
  JSON object per line, with `@timestamp`, `log.level`, `message`,
  `log.logger`, `log.origin.*`, `ecs.version` and `service.name`.

In both JSON formats, the engine's `[scope] event key=value ...` lines are
also broken out into fields: `scope`/`event`/`fields` for `json`, and
`event.dataset`/`event.action`/`labels` for `ecs`. Values are kept as
strings. Any other value fails startup with an error.

## Limitations

- Chat-completions APIs only. Models that are exclusively served via OpenAI's
  newer `/v1/responses` protocol are not supported.
- Model failures surface in the stream: a misconfigured model name or
  unreachable endpoint fails the request immediately with the upstream's status
  and error message in the Atuin AI TUI.

## License

Apache-2.0; see [LICENSE](../LICENSE). The engine lives in
[atuin-ai-core](https://github.com/atuinsh/atuin-ai-core).
