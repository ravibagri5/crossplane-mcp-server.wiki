# Glossary

Crossplane and MCP vocabulary, in the sense this project uses it. If a term
here contradicts the upstream Crossplane docs, the upstream docs are right and
this page is a bug.

## Crossplane

**Managed resource (MR)**
A Kubernetes object representing one external thing — an S3 bucket, a database,
a DNS record. Created by a provider. Carries `spec.forProvider` (what you want)
and `status.atProvider` (what exists). The gap between those two is drift.

**Composite resource (XR)**
A resource made of other resources. Its Composition decides what it creates. In
Crossplane v1 it is cluster-scoped; in v2 it can be namespaced.

**Claim**
A namespaced request for a composite resource, in Crossplane v1. **Removed in
v2**, where you use a namespaced composite directly. A tool returning no claims
on a v2 control plane is behaving correctly.

**CompositeResourceDefinition (XRD)**
Defines a platform API: the schema a developer writes against. Reports
`Established` and `Offered` rather than `Ready`, which is a common source of
confusion when reading conditions.

**Composition**
The implementation behind an XRD — what actually gets created, and how fields
flow from the XR to the composed resources. Either patch-and-transform or a
pipeline of Functions.

**Composition Function**
A container that participates in rendering a Composition. Because they are
containers, rendering offline needs a container runtime.

**Provider**
A package that installs CRDs and a controller for an external API.

**ProviderConfig**
Tells a provider *how to authenticate* for a given set of resources. A frequent
cause of `Synced=False`, and currently not visible to this server —
[issue #6](https://github.com/ravibagri5/crossplane-mcp-server/issues/6).

**Configuration**
A package of XRDs and Compositions — a platform API distributed as an artifact.

**Package revision**
An installed version of a package. Both providers and configurations keep
revision history, which is why a package can be healthy while its active
revision is not.

**`Usage` / `ClusterUsage`**
An object in `protection.crossplane.io` that declares one resource depends on
another, blocking deletion. The usual answer to "why will this not delete?".

**`deletionPolicy`**
Per managed resource: whether deleting the Kubernetes object also deletes the
external resource (`Delete`) or leaves it behind (`Orphan`). Getting this wrong
is expensive in both directions.

**Ready vs Synced**
Two independent conditions, and confusing them causes most misreadings.
`Synced` means Crossplane successfully talked to the external API. `Ready`
means the external resource is actually usable. `Synced=True, Ready=False` is
normal during provisioning; `Synced=False` means something is wrong now.

**Paused**
An annotation stopping reconciliation. A paused resource looks stable and is
not being managed — worth knowing before concluding all is well.

**Control plane**
The Kubernetes cluster running Crossplane. This project talks about control
planes rather than clusters because the distinction matters once you have
several.

## MCP

**MCP (Model Context Protocol)**
The protocol by which an assistant discovers and calls external capabilities.

**Tool**
A callable function the model can invoke, with a JSON schema for its arguments.
All 30 tools here are read-only.

**Tool description**
The prose attached to a tool. This is the API the model actually reads, and a
misleading description is a real defect — it causes wrong tool selection far
more often than a missing feature does.

**Prompt**
A reusable, parameterised template the user can invoke, usually surfaced as a
slash command. Four ship with this server.

**Resource** (MCP sense)
Context a client can attach directly, without spending a tool call. Not yet
used here — see [issue #12](https://github.com/ravibagri5/crossplane-mcp-server/issues/12).
Note the unfortunate collision with "resource" in the Kubernetes sense; this
wiki says "MCP resource" when it means this one.

**Elicitation**
The protocol mechanism by which a server asks the human a question mid-call.
The intended consent mechanism for write support.

**Transport**
How client and server talk. `stdio` for a locally launched process,
streamable HTTP for a shared server.

**Toolset**
This project's own grouping of tools — `resources`, `compositions`,
`packages`, `diagnostics`, `config` — selectable with `--toolsets`.

## This project

**Target / cluster**
One control plane the server can reach, named after a kubeconfig context. Every
tool takes an optional `cluster` argument naming one.

**Drift**
A difference between `spec.forProvider` and `status.atProvider` — desired
versus observed. Detected today; explained per field only once
[issue #8](https://github.com/ravibagri5/crossplane-mcp-server/issues/8) lands.

**Impact / blast radius**
What else is affected if a resource is deleted, including what is protected by
a `Usage` and what would be orphaned.
