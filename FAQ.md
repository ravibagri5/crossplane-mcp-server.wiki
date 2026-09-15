# FAQ

## About the project

### Is this an official Crossplane project?

No. It is a community project. Crossplane is a registered trademark of The
Linux Foundation, and this server is not endorsed by the Crossplane maintainers
or the CNCF.

### Why is everything read-only?

Because an assistant pointed at a production control plane should not be able
to change it by accident, and because the value of the project is in
*explaining* a control plane rather than driving one.

Write support is planned, but as an opt-in, tiered, consent-gated capability
that is off by default. See
[v0.8 on the roadmap](https://github.com/ravibagri5/crossplane-mcp-server/blob/main/ROADMAP.md#v08--opt-in-write-capabilities).
Nothing in that design lets a model write without a human approving a rendered
diff first.

### Why not just use a general Kubernetes MCP server?

You can, and for arbitrary object inspection you probably should — run one
alongside this.

The difference is that a generic server hands the model raw objects and hopes
it understands them. This one knows that a claim points at a composite, that a
composite owns composed resources, that Crossplane reports `Ready` and `Synced`
separately, that an XRD reports `Established` rather than `Ready`, and that a
`Usage` can block a delete. That domain knowledge is the product.

### Does it work with Crossplane v1 and v2?

Both. The layouts differ — v2 introduces namespaced composite resources and
drops claims — and the server adapts rather than assuming one. See
[Compatibility](Compatibility).

### Does it hard-code knowledge of AWS, GCP or Azure?

No, deliberately. Everything works through API discovery, categories and
conditions, so a provider released tomorrow works without a change here. This
is a standing design constraint, not an omission.

## Running it

### Which MCP clients work?

Anything that speaks MCP over stdio or streamable HTTP. Client configuration is
in the [README](https://github.com/ravibagri5/crossplane-mcp-server#readme),
which is kept current with the released binary.

### Can I run it inside the cluster it inspects?

Yes — see [deploy/](https://github.com/ravibagri5/crossplane-mcp-server/tree/main/deploy).
Use the HTTP transport for that. One caveat: `crossplane_composition_render`
needs the `crossplane` CLI and a container runtime, which a normal Pod does not
have. Every other tool is fine.

### Can one server see several control planes?

Yes. Every tool takes an optional `cluster` argument, and
`crossplane_clusters_list` enumerates the targets. By default every kubeconfig
context is exposed; `--clusters` narrows that.

What does *not* exist yet is a single call that aggregates across control
planes — "which of my twelve clusters has a failing provider?" still means
twelve calls. That is
[roadmapped](https://github.com/ravibagri5/crossplane-mcp-server/blob/main/ROADMAP.md#v09--fleet-scale-and-observability).

### How much permission does it need?

Read access to Crossplane's API groups and to the CRDs your providers install.
`deploy/rbac-minimal.yaml` is narrower than cluster-wide read, at the cost of
some tools returning warnings instead of results.

### Can I expose only some tools?

Yes: `--toolsets resources,diagnostics`. Available toolsets are `resources`,
`compositions`, `packages`, `diagnostics` and `config`. Run
`crossplane-mcp-server tools` to see what a given configuration exposes.

## Using it

### What can I actually ask it?

See the [Prompt cookbook](Prompt-cookbook). The short version: ask about state
("what is failing?"), causation ("why is this claim stuck?") and consequence
("what breaks if I delete this?").

### Does it send my cluster data to the model provider?

Yes — that is inherent to how MCP works. Tool results go back to whichever model
your client is using. Treat it exactly as you would treat pasting `kubectl`
output into that assistant.

The server never returns credential values, but it does return resource names,
namespaces, conditions and event messages, and an event message can contain
anything a provider chose to put in it. If that matters to you, run the
narrowest RBAC you can and review
[SECURITY.md](https://github.com/ravibagri5/crossplane-mcp-server/blob/main/SECURITY.md).

### Why did the model give a confidently wrong answer?

Two different failure modes, worth telling apart:

- **The tool returned the wrong data.** That is a bug — please
  [report it](https://github.com/ravibagri5/crossplane-mcp-server/issues/new?template=bug_report.yml)
  with the tool call and its output.
- **The tool returned correct data and the model misread it.** That is usually
  a tool description problem, and also worth reporting, as a
  [documentation issue](https://github.com/ravibagri5/crossplane-mcp-server/issues/new?template=documentation.yml).

You can tell which by running the same call yourself with
`crossplane-mcp-server call <tool> '<json>' --json`.

### Are there prompts, or only tools?

Both. Four prompts ship today: `diagnose_resource`, `control_plane_review`,
`explain_platform_api` and `assess_deletion`. List them with
`crossplane-mcp-server prompts`.

MCP *resources* are not used yet; XRD schemas are available through the
`crossplane_xrd_schema` tool instead. Exposing them as resources is
[issue #12](https://github.com/ravibagri5/crossplane-mcp-server/issues/12).

## Contributing

### How do I help?

The single most valuable contribution is a report of something your control
plane does that the server gets wrong. Crossplane setups vary enormously and we
cannot reproduce yours.

See [CONTRIBUTING](https://github.com/ravibagri5/crossplane-mcp-server/blob/main/CONTRIBUTING.md).
Note that pull requests go to `develop`, not `main` — see
[docs/branching.md](https://github.com/ravibagri5/crossplane-mcp-server/blob/main/docs/branching.md).

### Will you accept a tool for my specific provider?

Not as provider-specific code. If the need is real, there is almost always a
general version of it that works through discovery — open an
[idea](https://github.com/ravibagri5/crossplane-mcp-server/discussions/categories/ideas)
and we will look for it together.
