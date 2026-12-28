# interactor-otel-guest

Spans, metrics and logs as OTLP/JSON bodies, built in a sandbox guest. It ports the engine's `open_telemetry` module; the host sends the bodies.

## What it is for

A host that runs sandbox guests can report spans, metrics and logs without the engine's `open_telemetry` module: the guest builds the bodies and the host only sends them.

- `guest/otel.sgd`: the guest.
- `tests/otel_gate.gd`: the gate and its planted controls.
- `tools/otlp_post.exs`: posts a drained body to a collector.
- `docs/otel.md`: the calls and what differs from the module.

## Build and run

There is nothing to build ahead: the sandbox compiles the script when it loads it. Run the gate with a double-precision editor that has the sandbox built in:

    godot --headless --path . -s tests/otel_gate.gd

## Status

The gates are run by hand. The hosted check covers file hygiene only.

## Licence

MIT; see `LICENSE`.
