# Compatibility

What works with what. This page is maintained between releases; the
authoritative statement for any given binary is its release notes.

If you find a combination that does not work, please
[report it](https://github.com/ravibagri5/crossplane-mcp-server/issues/new?template=bug_report.yml)
so it can be recorded here.

## Crossplane

| Crossplane | Supported | Notes |
| --- | --- | --- |
| v2.x | Yes | Namespaced composite resources. Claims do not exist; `crossplane_claims_list` correctly returns nothing. `ManagedResourceDefinition` and activation policy tools apply only here. |
| v1.x | Yes | Claims, cluster-scoped composites. The v2-only config tools return nothing. |
| v0.x | No | Untested and not supported. |

The server detects the layout rather than being told, so the same binary works
against both. Nothing is hard-coded per provider.

## Kubernetes

Built against `k8s.io/client-go v0.37.0`. In practice the server uses discovery
and the dynamic client rather than typed APIs, so it is tolerant of version
skew in both directions.

Anything Crossplane itself supports should work. If you find a Kubernetes
version where discovery behaves differently, that is worth reporting.

## MCP

| Component | Version |
| --- | --- |
| SDK | `github.com/modelcontextprotocol/go-sdk v1.7.0` |
| Transports | stdio, streamable HTTP |
| Capabilities used | tools, prompts |
| Capabilities not yet used | resources ([#12](https://github.com/ravibagri5/crossplane-mcp-server/issues/12)), elicitation (planned for write support) |

Any client implementing a protocol version the SDK negotiates should work. The
[README](https://github.com/ravibagri5/crossplane-mcp-server#readme) carries
tested client configurations.

## Build

| | |
| --- | --- |
| Go | 1.26 or newer |
| Platforms | linux, darwin, windows |
| Architectures | amd64, arm64 (no windows/arm64) |
| Container images | `ghcr.io/ravibagri5/crossplane-mcp-server` |

Release candidates publish the `:rc` tag; `:latest` only ever points at a final
release. See
[docs/branching.md](https://github.com/ravibagri5/crossplane-mcp-server/blob/main/docs/branching.md#tags-and-versions).

## External dependencies at runtime

Almost nothing — which is deliberate. The one exception:

| Tool | Needs | Consequence if missing |
| --- | --- | --- |
| `crossplane_composition_render` | The `crossplane` CLI on `PATH`, plus a container runtime to execute Composition Functions | This tool fails. Everything else is unaffected. |

This matters for in-cluster deployments, where neither is normally present.

## Stability of the tool contract

Before v1.0 the tool contract is **not** frozen. Tool names, arguments and
result shapes can change in a minor release, and such changes break prompts
that referenced them.

- Breaking changes are labelled
  [`breaking change`](https://github.com/ravibagri5/crossplane-mcp-server/labels/breaking%20change)
  and called out first in release notes.
- From v1.0, renames follow a deprecation policy with at least one minor
  release of overlap. See
  [the roadmap](https://github.com/ravibagri5/crossplane-mcp-server/blob/main/ROADMAP.md#v10--stability).

If you are building automation on top of this server, pin an exact version.
