# Profiling service identity

This development contract defines how Beacon Profiling producers and receivers represent service name, deployment environment, and application version. Consistent labels let consumers group profiles by the same service identity used for other signals. Each implementation tracks release support independently.

## Input and normalization

Use standard OpenTelemetry Resource attributes on transports with a Resource model. For HTTP multipart on `/profiling/v1/input`, carry the identity as `key:value` entries in `event.json`'s comma-separated `tags_profiler` string. Keep accepting the existing multipart `tags[]` representation, with one `key:value` entry per field. When `tags[]` is present, it supplies the upload tags under the existing multipart precedence rule. Java JFR and pprof producers use the same identity keys.

| Normalized label | Upload keys, highest priority first |
| --- | --- |
| `service` | `service.name`, `service` |
| `env` | `deployment.environment.name`, `deployment.environment`, `env` |
| `service_version` | `service.version`, `service_version`, `version` |

Use the first nonempty value for each row. If every value is absent or empty, leave that identity label unset. Only explicit upload tags participate in this mapping. An event JSON field such as top-level `version: "4"` describes the upload protocol and does not supply the application version.

Receivers that forward the HTTP multipart payload write the normalized labels to `event.json.tags_profiler`. During migration, also emit `version` as a compatibility alias with the same value as `service_version` when the application version is available. Preserve the profile attachments, protocol metadata, and any incoming standard Resource keys carried as tags.

If a receiver supports configured version overrides, apply an override to both version labels. When both configured aliases supply a value, `service_version` takes precedence.

For example, existing `service:orders,env:prod,version:1.0.0` tags and standard `service.name:orders,deployment.environment.name:prod,service.version:1.0.0` tags both yield `service:orders`, `env:prod`, `service_version:1.0.0`, and the temporary `version:1.0.0` alias.

## Rollout

1. Deploy receivers that accept both sets of input keys. Keep existing producers and downstream `version` consumers working during this phase.
2. Verify existing Java JFR and pprof uploads, uploads with standard keys, missing values, and conflicting keys. Verify the forwarded `event.json` and confirm existing and new uploads group together at the destination. Compare attachment copying, allocation, and forwarding time for large JFR and pprof uploads before changing any producer default.
3. After receiver compatibility and downstream grouping are verified, allow producers to emit the standard keys by default. Remove the compatibility alias only after the downstream consumers that depend on it have migrated.
