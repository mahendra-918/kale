# KEP-0852: Inspect a pipeline run in JupyterLab

| Field | Details |
| --- | --- |
| **Author** | [Mahendra Kasula](https://github.com/mahendra-918) |
| **Created** | 2027-01-01 |
| **Updated** | 2027-01-02 |
| **Status** | Proposed for discussion |
| **Scope** | [#852, Deliverable 1](https://github.com/kubeflow/kale/issues/852) |
| **Related work** | [#855, History](https://github.com/kubeflow/kale/issues/855) · [#851, SDK migration](https://github.com/kubeflow/kale/issues/851) |

## Table of Contents

- [Summary](#summary)
- [Motivation](#motivation) · [Goals](#goals) · [Non-Goals](#non-goals)
- [User Stories](#user-stories)
- [Proposal](#proposal) · [Architecture](#architecture) · [API](#api)
- [Design Details](#design-details)
  - [Parameters](#parameters) · [Artifacts](#artifacts) · [Access and refresh](#access-and-refresh)
  - [Risks and Mitigations](#risks-and-mitigations) · [Test Plan](#test-plan) · [Graduation Criteria](#graduation-criteria)
- [Implementation Plan](#implementation-plan) · [Migration](#migration) · [Implementation History](#implementation-history)
- [Drawbacks](#drawbacks) · [Alternatives Considered](#alternatives-considered) · [Consequences](#consequences)
- [Open Questions](#open-questions)
- [Appendix](#appendix)
  - [A1. Client choice](#a1-client-choice) · [A2. Fetching details](#a2-fetching-details) · [A3. Parameter sources](#a3-parameter-sources)
  - [A4. Artifact sources](#a4-artifact-sources) · [A5. Refresh policy](#a5-refresh-policy) · [A6. Sidebar layout](#a6-sidebar-layout)

## Summary

Add **Inspect** to the **History → Runs** list proposed in
[KEP-0855](https://github.com/kubeflow/kale/pull/1118). In the Kale sidebar,
users can check a run’s status, compare recorded inputs with pipeline defaults
and trace artifacts while editing their notebook.

## Motivation

How many trees did I request for my Iris classifier? My local pipeline defaulted to
100, but Kubeflow Pipelines (KFP) recorded 200 for run `a191b6`. The local
file would have given me the wrong answer.

I inspected two runs on standalone KFP 2.18.3 with Python client 2.16.0.
Run IDs are abbreviated.

| Run | Recorded `n_estimators` | Pipeline default | Evidence |
| --- | --- | --- | --- |
| `6a28d5` | Not reported | 100 | Embedded specification, no runtime configuration |
| `a191b6` | 200 | Version unavailable | The referenced version returned HTTP 404. |

All 34 task records for `6a28d5` had empty inputs and outputs, yet ML Metadata
(MLMD) returned 15 distinct artifacts across 22 events. Empty task fields
alone cannot establish that a run produced no artifacts.

### Goals

- Use one History view for browsing and inspection.
- Distinguish recorded values, defaults and missing data.
- Identify which steps produced or consumed each authorized artifact.
- Preserve list position and keyboard focus.

### Non-Goals

- Run comparison, metric charts and MLflow integration (Deliverable 2).
- Artifact downloads, content previews or exposure of storage credentials.
- Changes to submission polling, generated pipelines, authentication or SDK dependencies.

## User Stories

1. **Check an input.** While editing a notebook, I can check a previous run’s
   recorded value even if its pipeline version is gone.
2. **Trace a model.** I can follow a model from training to evaluation. If the
   metadata service times out, I can still read permitted inputs and retry.

## Proposal

History owns pagination, status labels and KFP links. Opening a notebook
sends no History request.

| Action | Sidebar behavior |
| --- | --- |
| Open **Runs** | Load one page of summaries. Refreshing the list returns to the newest page. |
| **Inspect** | Fetch one run by full ID and focus the detail heading. |
| **Refresh** in the inspector | Repeat the detail request. Update the matching row’s status by ID without reordering the page. |
| **Back to runs** | Restore the cached page, scroll position and row focus if the connection and user scope still match. |
| **View run** in the list | Open KFP for logs if a valid link exists. |

### Architecture

![Run inspection architecture](images/run-inspection-architecture.webp)

1. The sidebar calls `kfp.get_run_details(run_id, context_id)` through
   [Kale RPC](../../../labextension/src/lib/RPCUtils.tsx). It passes the row’s
   full `id` and the list response’s `context_id` as arguments.
2. The [Python handler](../../../kale/rpc/kfp.py) uses the
   [configured client](../../../kale/common/kfp_client_factory.py) to check scope,
   then reads the run as the current user. Only an authorized, in-scope run
   can trigger a version lookup or a request for missing artifact metadata.
3. A helper returns permitted fields as JSON. The sidebar accepts only the
   latest request’s data, loading state and errors.

Increment the request number on selection, refresh and navigation away.
For A → B → A, this prevents the first A’s reply from affecting the second A.

### API

The signatures omit Kale’s implicit request object. The diagram omits the
`kfp.` prefix.

| RPC | Status | Responsibility |
| --- | --- | --- |
| `kfp.list_runs(page_token="")` | Proposed by KEP-0855 | Return `namespace`, `items` and `next_page_token` for one page. |
| `kfp.get_run(run_id)` | Existing | Preserve the submission status response with `id`, `name` and `status`. |
| `kfp.get_run_details(run_id, context_id)` | Proposed here | Return permitted details for one selected run. |

**Compatibility.** KEP-0855 would need to add an optional `context_id` to
list responses. This opaque value identifies the connection, user scope and
kernel session. It grants no access. The kernel checks it on each inspection
and invalidates it on reset. A mismatch clears History and requires a new list.

Without `context_id`, hide **Inspect** and retain **View run** for valid links.
Kernels without History still support compilation and submission.

**Example `result` inside the RPC success envelope.** This simulates a partial
lookup for [A6](#a6-sidebar-layout) using an illustrative ID with the same
six-character prefix.

```json
{
  "id": "6a28d500-0000-4000-8000-000000000001",
  "name": "untitled-untitled-dw2p9",
  "status": "SUCCEEDED",
  "finished_at": "2026-12-26T12:15:11Z",
  "defaults_source": "embedded",
  "parameters": [
    {"name": "n_estimators", "default": 100},
    {"name": "test_size", "default": 0.2}
  ],
  "artifacts": {
    "state": "partial",
    "items": [
      {
        "id": "35",
        "name": "model_output_artifact",
        "type": "Model",
        "roles": [
          {"step": "train-model-step", "role": "output"},
          {"step": "evaluate-model-step", "role": "input"}
        ]
      }
    ]
  }
}
```

## Design Details

Show the list’s `namespace` and the detail response’s name and status. Use
the ID for an unnamed run. Only display labels may abbreviate IDs.

Calculate elapsed time from the row’s `created_at` to the detail response’s
`finished_at` before rounding for display. In A6, `12:04:36Z` to `12:15:11Z`
gives **10m 35s**. Omit duration if either timestamp is missing.

### Parameters

Read recorded inputs from `runtime_config.parameters`. Read defaults from
the embedded specification’s root input definitions, unwrapping `pipeline_spec`
if present. If the run includes only a version reference, fetch that exact
version using `pipeline_id` and `pipeline_version_id`. Never substitute a local
file or the latest version.

Show every parameter from either source. **Recorded** maps to `runtime` and
**Default** to `default`. Preserve `0`, `false`, `""` and explicit `null`.
Only an omitted `runtime` means **Not reported**. When `default` is absent,
use `defaults_source` to explain why.

| Source | What the panel shows when the default is absent |
| --- | --- |
| `embedded` or `version` | No default defined, if the input definitions were read successfully. |
| `version_unavailable` | Version unavailable. Keep the recorded value visible. |
| `unavailable` | Default unavailable. The specification is missing or unreadable. |

A recorded input describes the submitted configuration. A default alone
cannot establish what a step executed.

### Artifacts

Use authorized KFP task fields first. For gaps, allow an MLMD lookup only
through a route that verifies this user’s access to this run. Keep it disabled
in shared deployments until isolation is verified. Never query a privileged
store directly or retry a denial through another service.

Verify each execution belongs to the run. The helper groups by artifact ID
and resolves steps by stable ID before returning display labels in `roles[].step`.
The sidebar groups items by type. Each `output` appears as **Output of** and
each `input` as **Input to**. Model `35` counts once across both roles.

| `artifacts.state` | `items` | Panel behavior |
| --- | --- | --- |
| `complete` | Array, possibly empty | Show the verified list. Only an empty complete result means **No artifacts**. |
| `partial` | Nonempty array | Show verified items and **Some artifact details are unavailable**. Omit the total. |
| `unavailable` | `null` | No items could be verified. Offer **Retry** for transient failures. |
| `access_denied` | `null` | Clear artifact names and links. Keep only other permitted run fields. |

If coverage is uncertain, including after a timeout or when no authorized
fallback exists, use `partial` for verified items and `unavailable` for none.
An explicit metadata denial overrides both and clears prior artifact results.

### Access and refresh

The kernel resolves the effective KFP namespace, which can differ from the
notebook namespace. In shared deployments, withhold details unless the run’s
parent experiment belongs to the active scope. Allow unscoped reads only in
confirmed single-user mode. Build History links with the verified scope.

For a changed context, stop before reading the run and reload History.
For a missing or denied run, stop further lookups, clear details and offer
**Back to runs**. Use the existing RPC error envelope for these failures.
Version and metadata failures affect only their own sections of a successful
detail response.

Show the last successful check time separately from creation time. Format
`SUCCEEDED` as **Succeeded** and `FAILED` as **Failed**. Preserve unfamiliar
states and label missing states **Unknown**.
On a transient refresh failure, mark the last permitted status as stale and
offer **Retry**. Retry repeats the read and scope checks without resubmitting
the pipeline. Announce loading and errors to screen readers.

### Risks and Mitigations

| Risk | Mitigation |
| --- | --- |
| A user changes accounts, kernels or namespaces. | Clear rows, details, context and page tokens. Reject late replies and check settings again on the next action. |
| A version or metadata request stalls. | Bound optional lookups and return permitted fields with the appropriate availability state. |
| Sensitive data appears in logs or markup. | Render values as text. Redact sensitive arguments in the panel and [kernel](../../../kale/rpc/run.py). Keep credentials, parameter values and raw errors out of logs. |

### Test Plan

- **Python** — Test both Iris cases, missing keys, nulls, false-like values, duplicate IDs and all artifact states. Assert that run denial stops further calls.
- **RPC** — Test older, list-only and inspection-capable kernels. Preserve the status response, reject stale contexts and verify that browsing makes no detail calls.
- **Jest** — Test out-of-order A → B → A replies, refresh failures, permission changes, unknown states and kernel restarts. For the [example](#api), expect two **Not reported** cells, one model with two roles and no total.
- **Playwright** — Use 21 runs, 20 per page, with duplicate names. Inspect by ID on page two, go back and check focus, scroll position and notebook edits. Test compilation during an outage.
- **Multi-user** — Switch accounts mid-request and after a successful lookup. Verify that no unauthorized data appears.

### Graduation Criteria

1. Users can distinguish recorded inputs from defaults without leaving JupyterLab.
2. Older kernels keep existing workflows. Late replies cannot change the active selection.
3. Each artifact route passes allowed and denied access tests. Shipping parameters alone leaves this goal open.

## Implementation Plan

Plan **one design PR and three implementation PRs**. If #855 delivers History
separately, #852 needs only the design and two implementation PRs. Include
tests and user documentation with each implementation.

| PR | Scope | Completion criterion |
| --- | --- | --- |
| 1. Design | Agree on the boundary with KEP-0855. | Reviewers settle the shared entry point, capability signal and SDK sequencing. |
| 2. History (#855) | Provide paginated run and pipeline lists, status, manual refresh and KFP links. | Scope changes, empty results, older kernels and outages are covered. |
| 3. Run inspection (#852) | Add the details RPC, parameter columns and sidebar navigation. Report artifacts as unavailable until supported. | Both Iris cases, stale responses and return navigation pass. |
| 4. Artifacts (#852) | Add authorized metadata and step relationships. | All four lookup states and account isolation pass. |

PR 3 needs an agreed History interface. PR 4 needs a verified metadata route.
Reviewers can consider releasing parameter inspection first.

## Migration

Users keep their notebooks, compiled pipelines and credentials. Reuse the
response fixtures to evaluate the SDK migration.

## Implementation History

- 2027-01-01 — Drafted the design against Kale [`fda131a`](https://github.com/kubeflow/kale/tree/fda131abf9c28742e2b51f7481b9e13d806b4308). An offline replay confirmed nine status responses and the absence of the proposed handlers.
- 2027-01-02 — Clarified partial results, compatibility and the implementation sequence. Live multi-user validation remains pending.

## Drawbacks

Version and metadata requests can delay inspection. Long values can be
hard to read in a narrow sidebar.

## Alternatives Considered

Links alone require leaving the notebook. A second list duplicates pagination,
scope checks and error handling. Fetching details for every row increases
the [list payload](#a2-fetching-details) even when users inspect nothing.

## Consequences

Users can investigate a run alongside their code. Kale must keep cached
results within the active scope and explain gaps in the available data.

## Open Questions

1. Can History expose an optional `context_id` and invalidate page tokens when the connection changes?
2. Can the inspector reuse the current client factory while #851 evaluates the Kubeflow SDK?
3. Which metadata route enforces access per user and run? Can parameter inspection ship first if that route is still under review?

## Appendix

The ratings reflect design trade-offs for v1. 🟢 Good fit · 🟡 Trade-off or
unverified assumption · 🔴 Significant drawback

### A1. Client choice

**C. Reuse the KFP client with a Python helper.** Keep access checks and
requests in the handler. Test field mapping separately without a cluster.

[SDK #125](https://github.com/kubeflow/sdk/issues/125) is closed.
[Kubeflow SDK 0.5.0](https://github.com/kubeflow/sdk/releases/tag/0.5.0)
includes `PipelinesClient`, whose [initial integration](https://github.com/kubeflow/sdk/pull/591)
requires the KFP Python package 2.17 or later. The [Kale baseline](../../../pyproject.toml)
supports 2.16. Our [Iris runs](#motivation) used that older client against a
newer server.

| Criterion | A. Direct KFP calls | B. Kubeflow SDK now | C. KFP with helper |
| --- | --- | --- | --- |
| Initial work | 🟢 Reuse existing calls | 🔴 Adapt client setup and tests | 🟡 Add one mapping function |
| Saved authentication | 🟢 Keep the factory | 🟡 Verify Dex, tokens and custom CAs | 🟢 Keep the factory |
| KFP 2.16 support | 🟢 Preserved | 🔴 Raise the minimum dependency | 🟢 Preserved |
| Missing fields | 🟡 Each handler interprets gaps | 🟡 Still needs display rules | 🟢 Apply one tested policy |
| Testing | 🟡 Mock client responses | 🟡 Cover a new client boundary | 🟢 Replay small fixtures |
| History integration | 🟢 Same connection path | 🟡 Requires agreement with #855 | 🟢 Same connection path |
| Future migration | 🔴 SDK fields can spread across handlers | 🟢 Adopt the target client now | 🟢 Update the helper |
| Artifact coverage | 🟡 Task fields can be empty | 🟡 Verify metadata coverage | 🟡 A helper cannot recover missing IDs |

Revisit B when the new client passes the same saved-host, certificate, Dex,
token refresh, namespace, pagination and run/version tests. Keep the helper
limited to inspection until another caller needs it.

### A2. Fetching details

**B. Fetch details on selection.** For nine captured runs, compact JSON
fell from 247,088 bytes to 1,247 when limited to ID, name, state and creation
time. This reduces only the kernel-to-panel payload. KFP still sends the full
response to the kernel.

| Criterion | A. Extend `get_run` | B. Separate details RPC | C. Include in list |
| --- | --- | --- | --- |
| Initial payload | 🟢 Summaries only | 🟢 Summaries only | 🔴 Full page of details |
| First inspection | 🟡 Extra call | 🟡 Extra call | 🟢 Already loaded |
| Compatibility | 🟡 Support two response shapes | 🟢 Preserve the status call | 🔴 Couple browsing to inspection |

### A3. Parameter sources

**C. Resolve defaults from the embedded specification or the exact version.**
The [Iris runs](#motivation) show why either column can be missing.

| Criterion | A. Runtime only | B. Add embedded defaults | C. Also resolve exact versions |
| --- | --- | --- | --- |
| Embedded defaults | 🔴 Missing | 🟢 Available | 🟢 Available |
| Referenced version | 🔴 Missing | 🔴 Missing | 🟡 Depends on access and retention |
| Extra requests | 🟢 None | 🟢 None | 🟡 At most one version lookup |

### A4. Artifact sources

**C. Use KFP with an authorized fallback.** On shared clusters, rely on
KFP alone until isolation is verified. Report [coverage](#artifacts) explicitly.

| Criterion | A. KFP fields | B. MLMD only | C. KFP with authorized fallback |
| --- | --- | --- | --- |
| Iris coverage | 🔴 No task artifact IDs | 🟢 15 distinct IDs in the capture | 🟡 Depends on the approved route |
| Metadata outage | 🟢 Independent of MLMD | 🔴 No result | 🟡 Retain verified items as partial |
| Access checks | 🟢 Existing KFP scope | 🔴 Direct access risks crossing profiles | 🟡 Verify both sources before enabling |

### A5. Refresh policy

**A. Refresh on demand.** Revisit polling a single active run if users
repeatedly refresh it.

| Criterion | A. Manual refresh | B. Poll the page | C. Poll one active run |
| --- | --- | --- | --- |
| Freshness | 🟡 Stale until refreshed | 🟢 Updates visible rows | 🟢 Updates the selection |
| Idle traffic | 🟢 No timer | 🔴 Continues on finished pages | 🟢 Stops at a final state |
| Selection | 🟢 Stable between clicks | 🟡 New rows can shift pages | 🟢 Update by ID |

All nine saved histories included `RUNNING`. An offline replay of the
[submission code](../../../labextension/src/lib/Commands.ts) at `fda131a`
showed that checking only for `Running` or `null` could stop polling early.
Use this case in status-label tests.

### A6. Sidebar layout

**A. Replace the list in the sidebar.** Wrap long values, offer **Copy**
for IDs and group artifacts by type.

![Proposed Kale sidebar showing run details, parameters and artifacts](images/a6-sidebar-preview.webp)

The mockup shows a **complete** result for `6a28d5` with 15 artifacts
(1 model, 6 datasets, 4 HTML reports and 4 execution logs). The [partial example](#api) shows only the verified model and a warning, without a total.
The mockup uses sample data and omits the last-check time and copy controls.

| Criterion | A. Same sidebar | B. Modal dialog | C. Main-area tab |
| --- | --- | --- | --- |
| Edit notebook | 🟢 Stays visible | 🔴 Close dialog first | 🟡 Switch tabs or split |
| Long IDs and paths | 🔴 Narrow width | 🟡 More width | 🟢 Most room |
| Inspect 15 artifacts | 🟡 Expand groups | 🟡 Scroll inside dialog | 🟢 Space for columns |
| Return to the list | 🟡 Restore page and focus | 🟢 Close dialog | 🟢 List stays visible |
| Keyboard use | 🟢 Move focus to heading and back | 🟡 Manage modal focus | 🟡 Manage tab focus |

Test the sidebar with all 15 artifacts and long values. If users repeatedly
widen it to read a model’s relationships, compare it with a reusable main-area
tab before committing to the layout.
