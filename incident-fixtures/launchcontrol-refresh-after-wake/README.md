# One-off incident fixture: LaunchControl refresh after wake

This fixture models a production macOS LaunchControl 1.0.5 incident where the service list stops
refreshing after the Mac wakes from sleep. `launchctl list` still succeeds, but
`launchctl print-disabled gui/501` returns an I/O error while LaunchControl builds its runtime
snapshot.

The Loki and Sentry payloads are paired by `request_id`, `trace_id`, and timestamp. The normalized
incident files are ready for manual intake replay. This directory is intentionally outside the
harness test fixtures and is not referenced by any test or package script.
