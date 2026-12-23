# Aethis SDK for Python

[![PyPI](https://img.shields.io/pypi/v/aethis-sdk)](https://pypi.org/project/aethis-sdk/)
[![Python](https://img.shields.io/pypi/pyversions/aethis-sdk)](https://pypi.org/project/aethis-sdk/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Official Python SDK for the [Aethis](https://aethis.ai) developer API — eligibility decisions, ruleset schemas, and stateful decision sessions.

**Documentation:** [docs.aethis.ai](https://docs.aethis.ai) · [OpenAPI spec](https://docs.aethis.ai/api-reference/openapi.json) · agents via MCP: `claude mcp add aethis -- npx -y aethis-mcp`

## Two access boundaries

Know which one you are on before you write any code — the SDK will tell you the
same thing in the error message if you cross it.

| | **Evaluation** | **Authoring** |
|---|---|---|
| **Key** | None. `Aethis()` works anonymously. | Invite-only API key. |
| **What** | `decide` on a public ruleset, `list_rulesets`, `get_schema`, `get_graph`, `get_explanation` / `explain`. | Publishing rulesets, project endpoints, rulebook decide + rulebook schema, `whoami`, `get_source`. |
| **If you get it wrong** | — | HTTP 401/403 → `AethisAuthError` / `AethisPermissionError` with `.boundary == "authoring"` and the access-request link in the message. |

Authoring is in private beta. The CLI ([aethis-cli](https://pypi.org/project/aethis-cli/)) is the supported authoring path during the beta — see [docs.aethis.ai/recipes/author-a-rule](https://docs.aethis.ai/recipes/author-a-rule) for the test-driven workflow. Request access at [aethis.ai/developer-access](https://aethis.ai/developer-access).

```python
from aethis_sdk import Aethis, AethisAuthError

with Aethis() as client:                       # evaluation — no key
    response = client.decide(
        "aethis/concessionary-travel-pass",
        {"travel.applicant.is_uk_resident": False},
    )
    print(response.decision)                   # "not_eligible"
    try:
        client.whoami()                        # authoring — needs an invite
    except AethisAuthError as err:
        print(err.boundary)                    # "authoring"
```

## Install

```bash
uv add aethis-sdk

# Or, for a standalone venv:
uv pip install aethis-sdk
```

Python 3.11+. Requires `httpx` and `pydantic`. SDK v0.5.0+ ships the composed-rulebook decision surface (`decide_rulebook`) and `rulebook_id` on `DecideResponse`.

## Quickstart

Examples below target `aethis/concessionary-travel-pass`, a live public ruleset. It is a small teaching example written from an invented Act, not real law. Browse all live rulesets with `curl https://api.aethis.ai/api/v1/public/rulesets`.

Single-ruleset decision endpoints are anonymous on public rulesets — `Aethis()` works with no key. Composed-rulebook decisions (`decide_rulebook`) and authoring endpoints require an API key. Pass `api_key="ak_live_..."` to `Aethis(...)` for those paths.

### One-shot decision (sync)

```python
from aethis_sdk import Aethis

with Aethis() as client:
    response = client.decide(
        ruleset_id="aethis/concessionary-travel-pass",
        field_values={
            "travel.applicant.is_uk_resident": True,
            "travel.applicant.date_of_birth": "1950-01-01",   # dates as ISO text
            "travel.application.date": "2026-12-23",
        },
    )
    if response.has_blocking_errors:
        # Some inputs could not be used. The decision is undetermined and
        # there is no next question — do not read that as "finished".
        raise SystemExit(response.blocking_errors)

    print(response.decision)        # "eligible" | "not_eligible" | "undetermined"
    print(response.is_terminal)     # True only for a clean, unblocked verdict
    print(response.inputs_hash)     # canonical SHA-256 fingerprint of the input set
    print(response.decision_id)     # per-call audit identifier
    print(response.engine_version)  # "aethis-core@<version>"
```

### Blocking input errors

`field_errors` is the structured channel for inputs the engine could not use — an
unknown field key, a value that fails the field's type. Every entry is blocking,
so the decision is always `undetermined`, **and the engine stops proposing a next
question**. That last part is the trap: a blocked response and a finished one
look identical if you only test `next_question is None`.

```python
response = client.decide(RULESET_ID, answers)
if response.has_blocking_errors:
    for field, message in response.blocking_errors.items():
        print(f"{field}: {message}")
elif response.is_terminal:
    print("verdict:", response.decision)
else:
    print("next:", response.next_question.question)

# Or make it an exception instead of a branch:
response.raise_for_blocking_errors()   # raises AethisFieldErrors when blocked
```

The SDK also refuses to parse a response that reports `eligible`/`not_eligible`
beside blocking errors — that contradicts the API contract, so it raises
`AethisContractViolation` rather than handing you a verdict computed from inputs
you did not knowingly send.

### Replay identity

Retain these with your own inputs and a decision can be replayed and audited
later:

```python
identity = response.require_replay_identity()
identity.ruleset_id       # immutable id, never the slug you asked with
identity.ruleset_version  # published version label, e.g. "v99"
identity.content_digest   # sha256 of the exact rule content evaluated
identity.engine_version   # the engine build that decided
identity.decision_id, identity.inputs_hash
```

`require_replay_identity()` raises `AethisReplayIdentityError` — naming the
missing parts — when the engine could not resolve one (a rulebook decision, until
composed identity lands). It never invents a placeholder: `ruleset_version` is
`None` in that case, never the string `"unknown"`. Use `response.replay_identity`
for the non-raising form.

### One-shot decision (async)

```python
import asyncio
from aethis_sdk import AsyncAethis

async def main():
    async with AsyncAethis() as client:
        response = await client.decide(
            ruleset_id="aethis/concessionary-travel-pass",
            field_values={
                "travel.applicant.is_uk_resident": True,
                "travel.applicant.date_of_birth": "1950-01-01",
                "travel.application.date": "2026-12-23",
            },
        )
        print(response.decision)

asyncio.run(main())
```

### Composed rulebook (requires API key — v0.5.0+)

A Rulebook composes multiple rulesets via an `outcome_logic` expression, for example `section_a AND (section_b OR section_c)`. Get the whole-form decision with `decide_rulebook`. The slug and field below are placeholders; use a rulebook your key can read:

```python
from aethis_sdk import Aethis

with Aethis(api_key="ak_live_...") as client:
    response = client.decide_rulebook(
        rulebook_id="your-org/your-rulebook",
        field_values={"applicant.age": 35},
    )
    print(response.decision)      # "eligible" | "not_eligible" | "undetermined"
    print(response.rulebook_id)   # "rb_..." (the slug, resolved)
```

Rulebook decide is **always** scope-gated by the engine — anonymous callers get HTTP 401, regardless of rulebook visibility. The `decide_rulebook` method and the `rulebook_id` field on `DecideResponse` ship in SDK v0.5.0. `AsyncAethis.decide_rulebook(...)` is the async equivalent.

### Stateful decision session

Accumulate answers locally and query the API only when needed. Cached until an answer changes. The session does not manage the client — the caller keeps the `Aethis` context open for the session's lifetime.

```python
from aethis_sdk import Aethis, SyncDecisionSession

RULESET_ID = "aethis/concessionary-travel-pass"

with Aethis() as client:
    schema = client.get_schema(RULESET_ID)
    session = SyncDecisionSession(RULESET_ID, client, schema)
    session.answer("travel.application.date", "2026-12-23")

    while True:
        status = session.status()
        if status.blocked:                     # inputs the engine could not use
            raise SystemExit(status.field_errors)
        if status.is_complete:                 # a real verdict
            break
        if status.next_question is None:       # undetermined on these answers
            # undetermined on these answers; status.undetermined_reason says
            # why (e.g. "exhausted", or "awaiting_review" when only a
            # reviewer can move it). It is None on older engines.
            break
        question = status.next_question
        answer = input(f"{question.question} ")
        if question.field_type == "bool":      # send typed values, not "yes"
            answer = answer.strip().lower() in ("y", "yes", "true")
        session.answer(question.field_id, answer)

    print("Decision:", session.status().decision)
```

**Loop on `status()`, not on `next_question()`.** `next_question()` returns
`None` in three different situations — the decision is final, the ruleset cannot
settle on these answers, or blocking input errors are suppressing further
questions — and `while session.next_question() is not None:` treats all three as
success. `status.blocked` and `status.is_complete` tell them apart:

| | `blocked` | `is_complete` | `next_question` |
|---|---|---|---|
| Still asking | `False` | `False` | a field |
| Finished with a verdict | `False` | `True` | `None` |
| Undetermined on these answers | `False` | `False` | `None` |
| **Blocked by input errors** | **`True`** | **`False`** | **`None`** |

Pending human review is reported on `status.pending_reviews`
(`status.has_pending_reviews`). It never counts as completion, and it does not
stop the interview: keep going while `next_question` is set. When
`next_question` is `None`, `status.undetermined_reason` says why (for example
`"exhausted"`, or `"awaiting_review"` when only a reviewer can move the case);
it is `None` on older engines. Match pending entries to the schema's
`review_points` by `review_id`.

`status.field_errors` is always a dict (empty when clean) and
`status.replay_identity` carries the resolved identity of the content that
decided. `status.raise_if_blocked()` turns the blocked row into an exception if
you would rather not branch.

Note: `input()` returns a string. For bool and int fields, convert the answer before calling `session.answer()`, because the API expects the typed value. Dates are ISO text (`"2026-12-23"`) and enum values are strings.

### Source provenance

Every published citation is fetched, digested, quoted verbatim and licence-checked
at publish time — an unresolvable one blocks the publish. Both explanation
surfaces return the same typed `SourceReference`:

```python
explanation = client.get_explanation(RULESET_ID)   # flat `criteria`
for criterion_id, references in explanation.source_references().items():
    for reference in references:
        print(criterion_id, reference.authority, reference.locator)
        print(reference.quote.exact)   # verbatim, never a summary
        print(reference.deep_link)     # links straight to the quoted passage

decision = client.decide(RULESET_ID, answers, include_explanation=True)
decision.source_references()           # same DTO, from `explanation.groups[].criteria[]`
```

The two envelopes differ — `get_explanation()` returns a flat `criteria` list,
`decide(include_explanation=True)` nests criteria inside groups — so the SDK
models them separately (`ExplainResponse` vs `DecisionExplanation`). Provenance
records *what a rule cites* and that the citation was verified to exist; it is not
a claim that the rule's reading of it is correct.

### Authoring (requires a key)

```python
with Aethis(api_key="ak_live_...") as client:
    status = client.get_generation_status("proj_example")
    if status.job is not None:
        print(status.job.status, status.job.seconds_since_progress)

    # These top-level fields are authoritative. Retry only when readiness is
    # "ready"; an old heartbeat by itself does not prove worker death.
    print(status.telemetry_availability, status.worker_lifecycle)
    print(status.retry_readiness)

    # Explicit only: this is a destructive, cooperative request. It releases
    # the project but cannot interrupt an in-flight provider request.
    # The SDK rechecks generation_contract_version and this exact active job
    # before sending the destructive request; old engines are refused.
    cancelled = client.cancel_generation("proj_example", status.job.job_id)
    print(cancelled.outcome, cancelled.detail)  # cancelled | already_cancelled
```

Use `AsyncAethis` for the same HTTP-client methods with `await`.
`DecisionSession` remains the stateful async helper over `/decide` (`decide`,
`is_eligible`, `next_question`, `status`).

## What's included

| Import | Purpose |
|---|---|
| `Aethis`, `AsyncAethis` | HTTP clients for `/decide`, `/rulesets`, `/rulesets/{id}/schema`, `/rulesets/{id}/graph`, `/rulebooks/{id}/schema`, `/me`, `/rulesets/{id}/explain`, `/rulesets/{id}/source` |
| `decide`, `decide_rulebook` | Single-ruleset and composed-rulebook decisions; both take `include_trace`, `include_explanation`, and `include_graph_overlay` |
| `get_graph` | Fetch a ruleset's field → criterion → group → outcome dependency graph, plus a rendered Mermaid diagram (`GraphResponse`) |
| `get_rulebook_schema` | Fetch a rulebook's combined field schema, plus its `robot_hints` (conversational-agent guidance) and `engine_version` (`RulebookSchemaResponse`) |
| `explain_failure` | Diagnose a mismatched `/decide` — returns the failing criterion and a fix hint |
| `get_generation_status` | Read the latest typed lifecycle telemetry for an authoring project; it never changes the job |
| `cancel_generation` | Explicitly request cooperative cancellation of an observed generation job by project and job id (`GenerationCancellationResponse`) |
| `list_rulesets` | Page the public ruleset catalogue (`RulesetSummary` items) |
| `get_explanation` | Typed ruleset explanation (`ExplainResponse`) with resolved identity and `SourceReference` citations |
| `SyncDecisionSession`, `DecisionSession` | Stateful adapters over the stateless `/decide` endpoint |
| `DecideResponse`, `SchemaResponse`, `RulebookSchemaResponse`, `SchemaField`, `GraphResponse`, `RulesetGraph`, `NextQuestion`, `FieldNote`, `SectionResult`, `RulesetSummary` | Pydantic response models |
| `ExplainResponse`, `ExplainCriterion`, `DecisionExplanation`, `ExplanationGroup`, `ExplanationCriterion` | The two explanation shapes, modelled separately |
| `SourceReference`, `SourceQuote` | Publish-validated citation contract shared by both explanation surfaces |
| `ReplayIdentity`, `ContentIdentity` | Resolved immutable identity of the content a response came from |
| `AethisError`, `AethisAPIError`, `AethisUnavailable`, `AethisTimeout` | Exception hierarchy (`.detail` / `.body` carry the API's error payload; `.boundary` names the access boundary on 401/403) |
| `AethisAuthError` (401), `AethisPermissionError` (403), `AethisRateLimitError` (429) | Typed `AethisAPIError` subclasses carrying `.reason_code`, `.missing_permissions`, `.hint` from the API's structured error envelope |
| `AethisFieldErrors`, `AethisContractViolation`, `AethisReplayIdentityError` | Blocking input errors; a response that contradicts the API contract; an unresolved replay identity |

## Configuration

- `api_key` — **not needed** for evaluation endpoints (`/decide` on a public ruleset, `/rulesets`, `/schema`, `/graph`, `/explain`) during the developer beta. **Required, and invite-only**, for authoring endpoints (publishing rulesets, project and rulebook endpoints, `/source`). Request access at [aethis.ai/developer-access](https://aethis.ai/developer-access).
- `base_url` — defaults to `https://api.aethis.ai`. HTTP is only permitted for `localhost` / `127.0.0.1` or when passing a test `transport`.
- `timeout` — per-request, seconds. Defaults to 5.
- `iam_token` — optional bearer token for Cloud Run service-to-service auth.

## Status

Pre-1.0. The decision surface (`/decide`, `/schema`) is stable. The SDK also
exposes the narrow authoring recovery surface (`get_generation_status` and
explicit `cancel_generation`); it does not submit, resume, or automatically
cancel generation jobs. Use the [Aethis CLI](https://github.com/Aethis-ai/aethis-cli)
for the full authoring workflow.

## Verifying a release

Each release run records the exact bytes it shipped and the commit they were
built from. To check that PyPI serves those bytes, clone this repository, check
out the release tag, download the `integrity` artifact from that tag's
"Publish to PyPI" run on GitHub Actions, and run:

```bash
uv run python scripts/release_integrity.py --expect integrity.json --verify-registry
```

`integrity.json` maps `(package, version)` to each distribution's sha256 and to
the source commit. GitHub needs you to be signed in to download run artifacts,
and deletes them after a retention period. The release run also installs the
package from PyPI in a clean environment: temporary `HOME`, no keys, empty
cache. CI runs that install check on the built package across the supported
Python / OS / architecture matrix, with a poisoned-artefact control that must
fail.

## Links

- Issue tracker: https://github.com/Aethis-ai/aethis-sdk-python/issues
- API docs: https://aethis.ai
