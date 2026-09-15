# Troubleshooting

Symptoms first. If your problem is not here, please
[open an issue](https://github.com/ravibagri5/crossplane-mcp-server/issues/new?template=bug_report.yml)
or add it to this page once you work it out.

Two things worth knowing before you start:

- **Logs always go to stderr.** stdout carries the MCP protocol, so anything
  written there would corrupt the session. Run with `--log-level debug` to see
  what the server is doing.
- **You can call any tool without a client.** This separates "the server is
  wrong" from "the client or model is wrong":

  ```shell
  crossplane-mcp-server call crossplane_status
  crossplane-mcp-server call crossplane_diagnose '{"kind":"Bucket","name":"data"}' --json
  ```

## Contents

- [The client shows no tools](#the-client-shows-no-tools)
- [The server exits immediately](#the-server-exits-immediately)
- [Everything returns "forbidden"](#everything-returns-forbidden)
- [Tools return empty results on a control plane that is not empty](#tools-return-empty-results-on-a-control-plane-that-is-not-empty)
- [`crossplane_claims_list` returns nothing](#crossplane_claims_list-returns-nothing)
- [`crossplane_composition_render` fails](#crossplane_composition_render-fails)
- [A tool call times out](#a-tool-call-times-out)
- [The cluster argument is rejected](#the-cluster-argument-is-rejected)
- [The model calls the wrong tool, or invents one](#the-model-calls-the-wrong-tool-or-invents-one)
- [The model runs out of context](#the-model-runs-out-of-context)
- [Results look stale](#results-look-stale)

## The client shows no tools

Almost always one of three things.

1. **The binary is not where the client thinks it is.** Most clients give no
   useful error for this. Run the exact command from your client config by
   hand; if the shell cannot find it, neither can the client.
2. **Something is writing to stdout.** A shell profile that prints a banner, or
   a wrapper script that echoes, will corrupt the protocol stream. Invoke the
   binary directly rather than through a login shell.
3. **`--toolsets` is narrower than you remember.** With no flag you get all of
   them. Check with:

   ```shell
   crossplane-mcp-server tools
   ```

## The server exits immediately

Run it directly and read stderr. The usual causes:

- No kubeconfig found. The search order is `--kubeconfig`, then `$KUBECONFIG`,
  then `~/.kube/config`, then in-cluster credentials.
- The named `--context` does not exist in the kubeconfig.
- `--http-address` is already in use.

A client that launches the server will usually hide all of this, which is why
running it by hand is the fastest first step.

## Everything returns "forbidden"

The server only ever reads, but it does need read permission on Crossplane's
API groups and on the custom resources your providers install.

- In-cluster, check the ServiceAccount is bound to the role in
  [deploy/rbac-minimal.yaml](https://github.com/ravibagri5/crossplane-mcp-server/blob/main/deploy/rbac-minimal.yaml)
  or equivalent.
- Locally, you are using your own kubeconfig credentials, so confirm with
  `kubectl auth can-i list managed`.
- `rbac-minimal.yaml` intentionally grants less than cluster-wide read. Some
  tools will return warnings rather than results under it. That is expected.

## Tools return empty results on a control plane that is not empty

In rough order of likelihood:

1. **The wrong cluster.** With several kubeconfig contexts, the default target
   may not be the one you mean. Run `crossplane_clusters_list` and pass the
   `cluster` argument explicitly.
2. **A namespace filter.** `--namespace`, or a `namespace` argument on the
   call, narrows the result.
3. **Discovery could not see the CRDs.** If RBAC blocks discovery, the server
   cannot find your managed resource kinds. Check `crossplane_api_resources`.
4. **Crossplane v2 with no claims.** See the next section.

## `crossplane_claims_list` returns nothing

Expected on Crossplane v2. Claims are a v1 concept; v2 uses namespaced
composite resources instead. Use `crossplane_composite_resources_list`.

An empty result here on a v2 control plane is correct behaviour, not a bug.

## `crossplane_composition_render` fails

This tool shells out to the `crossplane` CLI, which in turn needs a container
runtime to execute Composition Functions. It therefore needs both:

- the `crossplane` binary on `PATH`, and
- a working container runtime (Docker or equivalent).

This matters most for **in-cluster deployments**, where neither is usually
present. If you are running the server as a Pod, expect this tool to fail
unless you have deliberately provided both. Every other tool works fine there.

## A tool call times out

`--tool-timeout` defaults to two minutes. On a large control plane, a broad
listing can exceed it.

- Narrow the call first: pass `kind`, `namespace`, `labelSelector` or `limit`.
- Raise the limit with `--tool-timeout 5m`, or disable it with
  `--tool-timeout 0`.

Prefer narrowing. A call that needs more than two minutes usually returns more
than a model can use anyway.

## The cluster argument is rejected

The `cluster` value must match a target name exactly. Call
`crossplane_clusters_list` to see the valid names rather than guessing.

If you started the server with `--clusters`, only the contexts you listed are
exposed, even if your kubeconfig has more.

## The model calls the wrong tool, or invents one

This is usually a tool **description** problem, and it is a real defect worth
reporting — the descriptions are the only API the model sees.

Before reporting, check that:

- the model is not working from a stale tool list (restart the client after
  upgrading the server);
- you are not on a narrowed `--toolsets` set.

Then please [open a documentation issue](https://github.com/ravibagri5/crossplane-mcp-server/issues/new?template=documentation.yml)
with the transcript. Telling us what the model *did* is far more useful than
telling us the sentence reads oddly.

## The model runs out of context

Large control planes produce large results.

- Always pass `limit` on listing tools.
- Prefer `crossplane_managed_resources_summary` over
  `crossplane_managed_resources_list` when you want counts.
- Prefer `crossplane_diagnose` on one resource over
  `crossplane_unhealthy_resources` across everything.
- Ask for a summary of a subtree rather than a full `crossplane_resource_tree`
  on a deep composite.

Result budgeting is a known gap and is tracked on the
[roadmap](https://github.com/ravibagri5/crossplane-mcp-server/blob/main/ROADMAP.md#v09--fleet-scale-and-observability).

## Results look stale

The server reads live from the API server on every call and holds no cache. If
a result looks stale, the staleness is upstream:

- the provider has not reconciled yet, so `status.atProvider` lags;
- the resource is paused, which `crossplane_drift_detect` reports;
- you are looking at a different cluster than you think.

`crossplane_resource_events` and the resource's conditions usually show which.
