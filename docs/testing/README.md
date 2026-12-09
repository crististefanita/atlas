# Atlas testing strategy

## At a glance

Use this guide to choose a test level, resume a qualification or audit evidence owned by a project.

[Project test index](../../README.md#test-levels) · [ATF-J8 parity](j8-parity.md#latest-qualification) · [Atlas checks](#atlas-checks) · [Shared test model](#shared-test-model) · [Whist and Chess examples](#worked-examples-from-whist-and-chess) · [RAG and LangGraph](#rag-and-langgraph) · [Evidence and owners](#evidence-and-owners) · [ATF documentation feedback](#atf-documentation-feedback)

## Atlas checks

Link to the owning project’s matrix for selection, its strategy for scope and acceptance, and its catalog for the original result. When a project publishes an inventory or execution guide, name that destination and record missing traceability in the [documentation feedback](#atf-documentation-feedback).

| When Atlas changes | Minimum verification | Acceptance |
| --- | --- | --- |
| A project link, section, or evidence route moves | Check file paths and fragments in both editions. Open affected destinations without signing in. | The link lands on the named matrix, policy, evidence catalog or historical run. Use the owning branch for current guidance and the producer revision for historical evidence. |
| A dependency or verification claim changes | Check the owning project's current guides, build configuration, and relevant tests. | The wording names the owner, the actual scope, and any prerequisite that affects the result. |
| A diagram or language edition changes | Compare the node relationships, destinations, and legend in both editions. Check the narrow reading path. | The diagram and legend tell the same story. A reader can follow the text when the diagram is collapsed. |
| The Shop scenarios or evidence change | Compare what each runner checks with the Java reference. | Update the results and links in the [J8 review](j8-parity.md#latest-qualification). |

[J0 documentation practices](https://github.com/crististefanita/atf_j0/blob/main/docs/practices/README_Atf_DocumentationBestPractices.md#diagrams-one-question-one-perspective)

## Shared test model

Start with the behavior that could break. Choose the smallest test that observes it and derive the expected result from a rule, an invariant, or an independent reference.

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":16,"rankSpacing":14,"padding":5,"diagramPadding":8}}}%%
flowchart LR
    accTitle: Choosing a check from the behavior at risk
    accDescr: A change selects a focused test or a platform probe. The runner records what each check proves.
    Risk["Risk"] -->|selects| Focus["Focused test"]
    Risk -->|may need| Platform["Platform probe"]
    Focus -->|records| Evidence["Result"]
    Platform -->|records| Evidence
```

<details>
<summary>Legend — what each route observes</summary>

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
| Governance | Source boundaries, documentation, test selection, or evidence admission | The gate rejects a receipt from a different run. |

## Worked examples from Whist and Chess

Whist starts with the module and test level. Chess also indexes the checks by player journey. Use both views to trace a report about a screen or action back to the smallest case that can reproduce it.

| Behavior at risk | Smallest useful check | When to add a platform probe |
| --- | --- | --- |
| Whist seats or cards shift when the turn changes | Feed the same public table states to the presentation contract. Assert fixed seat bounds and the intended card positions through the transition. A negative control moves or removes a seat to verify the oracle. [Shared table continuity](https://github.com/crististefanita/whist/blob/main/whist-lab-app/card-table-core/README.md#verification) | Observe one affected viewport when native composition, font sizing, or browser interaction changes. |
| Chess replay controls squeeze the board | Use a compact layout and increase the explanation text. Assert that the board stays square and retains its allotted size. [Chess testing strategy](https://github.com/crististefanita/chess/blob/main/docs/testing/README.md#choosing-the-test-level) | Open the affected replay profile when native layout resources or actual input handling change. |
| Chess final review resumes a saved search | Restore the saved review and assert that it requests only missing work. Treat a repeated completed request as the failure. [Chess testing strategy](https://github.com/crististefanita/chess/blob/main/docs/testing/README.md#choosing-the-test-level) | Run the signed probe when the claim concerns process restart or the provider shipped in the APK. |

### Move a check to a lower level

1. Keep the fixture, independent expected result, and a negative control that fails for the intended reason. Capture the old and new selection identifiers so the change can be reviewed.
2. Run the new check against production code. If two adapters implement the same contract, give each the same input and compare its output with the expected result.
3. Keep the shortest remaining platform transition. For scoring or restart, start from a legal checkpoint when that exercises the same behavior. Use a full game when the claim depends on the intact match or on playing strength. [Whist test architecture](https://github.com/crististefanita/whist/blob/main/docs/testing/README.md#transfer-of-checks)

### Compare runners on the same contract

[Shop cases and expected behavior](j8-parity.md#observable-rules) · [Matching native results to reports](j8-runner-parity.md)

## RAG and LangGraph

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":16,"rankSpacing":14,"padding":5,"diagramPadding":8}}}%%
flowchart LR
    accTitle: Advisory review and native qualification
    accDescr: RAG finds the relevant guidance. The project uses the test results to decide whether the evidence qualifies.
    Source["Guidance"] -->|feeds| Checkpoint["Checkpoint"]
    Checkpoint -.->|informs| Decision["Project decision"]
    Native["Native result"] -->|informs| Decision
```

<details>
<summary>Legend — who owns the decision</summary>

- **Advisory path** keeps a record of what was reviewed.
- **Native path** keeps the result used for the decision. For the shared controls that apply, see [Atlas governance](../../README.md#rag-langgraph).

</details>

| Project | Workflow output | Acceptance authority |
| --- | --- | --- |
| ATF TypeScript | The review remembers the sources and evidence it used. It checks them again when it resumes. | The project verifier determines whether the evidence qualifies. [RAG and review guide](https://github.com/crististefanita/atf_ts/blob/main/atf-rag/README.md#operational-boundary) |
| Whist Lab | The optional shadow compares routes. Opt-in verdict recovery dispatches existing admission and evaluation stages after validating the run and its receipts. | The native runner owns execution and the existing evaluator owns the release verdict. [Whist orchestration](https://github.com/crististefanita/whist/blob/main/docs/testing/execution/README.md#overview) |
| Chess Lab | The pilot reconciles the ordered JVM plan and receipts. `RECEIPTS_MATCHED` describes the advisory reconciliation. | `ReleaseGate` owns qualification and publication. [Chess LangGraph pilot](https://github.com/crististefanita/chess/blob/main/docs/release/README.md#langgraph-pilot) |

### Resume a qualification run

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":16,"rankSpacing":14,"padding":5,"diagramPadding":8}}}%%
flowchart LR
    accTitle: Checkpoint recovery
    accDescr: Recovery checks the inputs and prior receipts. Matching evidence leaves only missing work. A discrepancy goes back to the project policy.
    Checkpoint["Checkpoint"] -->|revalidates| Review["Inputs and proof"]
    Review -->|match| Resume["Resume work"]
    Review -->|differ| Policy["Project policy"]
```

<details>
<summary>Legend — when evidence can be reused</summary>

- **Revalidation** checks the source, selected work, and original receipts against the saved context.
- **Match** carries forward the accepted receipts with their original run identity and resumes missing work.
- **Discrepancy** requires a new plan or a blocked outcome under the project policy. Native checks still determine whether the candidate qualifies.

</details>

## Evidence and owners

### Close the audit

| Question | Check |
| --- | --- |
| Did the requested checks run? | Reconcile the requested and executed case IDs. Record blocked and omitted checks with the reason. |
| Does the report explain that run? | Compare its case outcomes with the runner's results. Look at the comparisons, expandable details and original captures. [J8 reporting guide](https://github.com/crististefanita/atf_j8/blob/main/docs/testing/README.md#interpret-outcomes) |
| What does the release evidence cover? | Follow the release index to the result for the edition, platform and variant you are reviewing. |

A report replay preserves the original run identity. Count a case once when it appears in multiple views of that run. Record failures, blocked checks, and unexecuted scope explicitly.

[Project test index](../../README.md#test-levels) · [Shop runner and reporting comparison](j8-runner-parity.md)

## ATF documentation feedback

**ATF J2 · Eventuate — resolved.** Each row links to the existing native selection, command and expected evidence. The matrix identifies the conditions for local, infrastructure and prepared LIVE selections. [J2 test matrix](https://github.com/crististefanita/atf_j2/blob/main/docs/testing/ATF_Testing_Guide.md#j2-test-matrix)
