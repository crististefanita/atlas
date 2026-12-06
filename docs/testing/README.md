# Atlas testing strategy

## At a glance

Atlas is the public map of the projects, their verification contracts, and their evidence. Atlas checks its own documentation and navigation. Each project runs its tests and owns its acceptance decision.

[Atlas](../../README.md) · [Atlas checks](#atlas-checks) · [Shared test model](#shared-test-model) · [RAG and LangGraph](#rag-and-langgraph) · [Evidence and owners](#evidence-and-owners)

## Atlas checks

| When Atlas changes | Minimum verification | Acceptance |
| --- | --- | --- |
| A project link, section, or evidence route moves | Check file paths and fragments in both editions. Open affected public destinations. | The link reaches the intended guide, artifact, or run. A login page or repository landing page is insufficient when the link promises a specific file. |
| A dependency or verification claim changes | Check the owning project's current guides, build configuration, and relevant tests. | The wording names the owner, the actual scope, and any prerequisite that affects the result. |
| A diagram or language edition changes | Compare the node relationships, destinations, and legend in both editions. Check the narrow reading path. | The diagram and legend tell the same story. A reader can follow the text when the diagram is collapsed. |

Start by running `git diff --check` in each checkout. Apply the J0 documentation rules for structure, prose, diagrams, and links, then verify the affected facts against the owning projects. Atlas has an editorial verification scope, with application runs performed in the linked projects. [J0 documentation practices](https://github.com/crististefanita/atf_j0/blob/main/docs/practices/README_Atf_DocumentationBestPractices.md)

## Shared test model

Start with the behavior that could break. Choose the smallest test that observes it and derive the expected result from a rule, an invariant, or an independent reference.

```mermaid
%%{init: {"flowchart":{"rankSpacing":20,"nodeSpacing":20,"padding":8,"diagramPadding":28}}}%%
flowchart LR
    accTitle: Choosing a check from the behavior at risk
    accDescr: A change selects a focused test or a platform probe. The runner records what each check proves.
    Risk["Behavior at risk"] -->|selects| Focus["Focused test"]
    Risk -->|may require| Platform["Platform probe"]
    Focus -->|records| Evidence["Native result"]
    Platform -->|records| Evidence
```

<details>
<summary><strong>Legend — what each route observes</strong></summary>

- **Focused test** uses a controlled rule, position, state transition, or adapter input. Pair a passing case with a counterexample that distinguishes the failure.
- **Platform probe** observes real behavior such as input, rendering, process restart, or a signed upgrade. Keep the scenario small and declare the browser, device, or build that ran.
- **Native result** records expected and observed behavior, the verdict, and its scope. The report presents that evidence.

</details>

| Level | Use it for | Example |
| --- | --- | --- |
| Unit | A deterministic rule or calculation | A Chess position rejects a move that leaves its own king in check. |
| Component | State, persistence, view model, adapter, or report contract | The Rentz journal restores a completed tactic and keeps a single credit when the command is repeated. |
| Integration | A boundary between actual modules, a bridge, or an external capability | A Shop run reconciles the native case identities with the comparisons received by the reporting bridge. |
| Platform sanity or E2E | Actual browser input, Android lifecycle, accessibility, rendering, or deployment | An Android probe reopens a saved game after a process restart. |
| Governance | Source boundaries, documentation, test selection, or evidence admission | Reject a modified receipt whose digest no longer matches the admitted record. |

When porting a Shop contract, compare the scenario, expected outcome, fixture, and declared platform across runners. Compare Playwright and Selenium only on the common selection. Keep full games or AI benchmarks for questions that depend on the final outcome, and report their inputs, budget, and population separately.

## RAG and LangGraph

RAG retrieves cited project context. LangGraph can record the review state and coordinate resumption. Project checks supply the result used for acceptance.

```mermaid
%%{init: {"flowchart":{"rankSpacing":20,"nodeSpacing":20,"padding":8,"diagramPadding":28}}}%%
flowchart LR
    accTitle: Advisory review and native qualification
    accDescr: The advisory route links Git to a checkpoint. Native results reach the acceptance owner directly.
    Source["Pinned Git source"] -->|via RAG| Checkpoint["LangGraph checkpoint"]
    Checkpoint -.->|informs| Decision["Project decision"]
    Native["Native verification"] -->|supplies| Decision
```

<details>
<summary><strong>Legend — who owns the decision</strong></summary>

- **Solid arrows** show where source, review state, and native results move. **The dashed arrow** marks advisory input into the project's acceptance decision.
- **On resume**, compare the pinned source and bound evidence with the checkpoint. A changed input calls for a new review or a new run, according to the owner's contract.
- **Acceptance** reads the native sources of truth. A successful checkpoint only attests the workflow checks it actually performed.

</details>

| Project | Workflow output | Acceptance authority |
| --- | --- | --- |
| ATF TypeScript | The review checkpoint binds Git citations and evidence. Resume revalidates the inputs and returns the native verifier's result. | The native verifier supplies `PASS` or `BLOCKED`. [RAG and review contract](https://github.com/crististefanita/atf_ts/blob/main/docs/RAG.md#langgraph-review) |
| Chess Lab | The pilot reconciles the ordered JVM plan and receipts. `RECEIPTS_MATCHED` describes the advisory reconciliation. | `ReleaseGate` owns qualification and publication. [Chess LangGraph pilot](https://github.com/crististefanita/chess/blob/main/docs/release/README.md#langgraph-pilot) |

## Evidence and owners

Read the native result before the visualization. Match the Git commit, selected cases, environment, and run identity. For a release, also match the tested artifact and its digest.

| Evidence | What it establishes |
| --- | --- |
| Native result and execution receipt | Requested and executed cases, conditions, verdicts, and recorded omissions. |
| Extent and captures | Expected and observed comparisons and any images captured during the run. The report should lead back to the original evidence. |
| Published edition | The release catalog or manifest identifies the qualified artifact and its evidence. A later source run keeps its own identity. |

A report replay preserves the original run identity. Count a case once when it appears in multiple views of that run. Record failures, blocked checks, and unexecuted scope explicitly.

| Project | Decide what to run | Audit a result |
| --- | --- | --- |
| Whist | [Strategy and selection map](https://github.com/crististefanita/whist/blob/main/docs/testing/README.md) | [Release evidence](https://github.com/crististefanita/whist/blob/main/release/README.md) |
| Rentz | [Strategy and verification levels](https://github.com/crististefanita/rentz/blob/main/docs/rentz/verification/ATF_TestingStrategy.md) | [Release catalog](https://github.com/crististefanita/rentz/blob/main/release/README.md) |
| Chess | [Strategy by player journey](https://github.com/crististefanita/chess/blob/main/docs/testing/README.md) | [Release catalog](https://github.com/crististefanita/chess/blob/main/release/README.md) |
| ATF Shop | [J8](https://github.com/crististefanita/atf_j8/blob/main/docs/testing/README.md) · [C#](https://github.com/crististefanita/atf_CS/blob/main/docs/Testing.md) · [TypeScript](https://github.com/crististefanita/atf_ts/blob/main/docs/testing/README.md) | [J8 report index](https://github.com/crististefanita/atf_j8/blob/main/artifacts/reports/README.md) · [C# reporting contract](https://github.com/crististefanita/atf_CS/blob/main/docs/Reporting.md) |
| ATF-PY | [Testing strategy](https://github.com/crististefanita/atf_py/blob/main/docs/testing/README.md) | [Extent reports and provenance](https://github.com/crististefanita/atf_py/blob/main/artifacts/reports/README.md) |
