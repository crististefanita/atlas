# Atlas testing strategy

## At a glance

Use this guide to choose a test level, resume a qualification or audit evidence owned by a project.

[Project test index](../../README.md#test-levels) · [ATF-J8 parity](j8-parity.md#latest-qualification) · [Atlas checks](#atlas-checks) · [Shared test model](#shared-test-model) · [Whist and Chess examples](#worked-examples-from-whist-and-chess) · [RAG and LangGraph](#rag-and-langgraph) · [Evidence and owners](#evidence-and-owners) · [ATF documentation feedback](#atf-documentation-feedback)

## Atlas checks

Link to the owning project’s matrix for selection, its strategy for scope and acceptance, and its catalog for the original result. Link to the test-change register for the control and proof required by a protected change.

Name inventories and execution guides by their purpose. Record missing traceability in the [documentation feedback](#atf-documentation-feedback).

| When Atlas changes | Minimum verification | Acceptance |
| --- | --- | --- |
| A project link, section, or evidence route moves | Check file paths and fragments in both editions. Open affected destinations without signing in. | The link lands on the named matrix, strategy, evidence source or register. Use the owning branch for current guidance and the producer revision for historical evidence. |
| A dependency or verification claim changes | Check the owning project's current guides, build configuration, and relevant tests. | The wording names the owner, the actual scope, and any prerequisite that affects the result. |
| A diagram or language edition changes | Compare the node relationships, destinations, and legend in both editions. Check the narrow reading path. | The diagram and legend tell the same story. A reader can follow the text when the diagram is collapsed. |
| The Shop scenarios or evidence change | Compare what each runner checks with the Java reference. | Update the results and links in the [J8 review](j8-parity.md#latest-qualification). |

[J0 documentation practices](https://github.com/crististefanita/atf_j0/blob/main/docs/practices/README_Atf_DocumentationBestPractices.md#diagrams-one-question-one-perspective)

## Shared test model

Start with the behavior that could break. Choose the smallest test that observes it and derive the expected result from a rule, an invariant, or an independent reference.

![Choose a check for the behavior at risk](../diagrams/test-selection.svg)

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

<details>
<summary>Executable cases — a controlled sequence and a platform check</summary>

- **Whist.** `WebTableContinuityComponentTest` feeds controlled table states to the production Web oracle and uses a displaced seat as a negative control. The imported Node TAP covers that sequence. [Card Table Core checks](https://github.com/crististefanita/whist/blob/main/whist-lab-app/card-table-core/README.md#verification)
- **Chess.** `ReplayCheckpointTest` checks restoration of the branch and its independent cursors and rejection of changed source, line order or replay mode. The signed Android probe checks activity recreation, board layout and the saved game. [Chess replay probe](https://github.com/crististefanita/chess/blob/main/docs/testing/README.md#native-source-sized-replay-sanity)

</details>

### Move a check to a lower level

1. Keep the fixture, independent expected result, and a negative control that fails for the intended reason. Capture the old and new selection identifiers so the change can be reviewed.
2. Run the new check against production code. If two adapters implement the same contract, give each the same input and compare its output with the expected result.
3. Keep the shortest remaining platform transition. For scoring or restart, start from a legal checkpoint when that exercises the same behavior. Use a full game when the claim depends on the intact match or on playing strength. [Whist test architecture](https://github.com/crististefanita/whist/blob/main/docs/testing/README.md#transfer-of-checks)

### Compare runners on the same contract

[Shop cases and expected behavior](j8-parity.md#observable-rules) · [Matching native results to reports](j8-runner-parity.md)

## RAG and LangGraph

![From a protected test change to the project decision](../diagrams/langgraph-decision.svg)

<details>
<summary>Legend — who owns the decision</summary>

- **Base and path.** For a protected test, the project finds the eligible control at the reviewed base and path. [Project registers](../../README.md#test-change-registers)
- **Native proof.** The project checks that the original result matches the selection required by the control.
- **LangGraph checkpoint.** It retains the context reviewed and can flag gaps in the selection or evidence.

</details>

| Project | Workflow output | Acceptance authority |
| --- | --- | --- |
| ATF TypeScript | The review remembers the sources and evidence it used. It checks them again when it resumes. | The project verifier determines whether the evidence qualifies. [RAG and review guide](https://github.com/crististefanita/atf_ts/blob/main/atf-rag/README.md#operational-boundary) |
| Whist Lab | The optional shadow compares routes. Opt-in verdict recovery resumes the existing admission and evaluation stages. [Whist verdict recovery](https://github.com/crististefanita/whist/blob/main/docs/testing/execution/ATF_QualificationExecution.md#rag-verdict-recovery) | The native runner executes the tests. The evaluator supplies the verdict and the release owner decides promotion. |
| Chess Lab | The pilot verifies the ordered JVM plan and receipts. `RECEIPTS_MATCHED` describes the advisory reconciliation. [Chess LangGraph pilot](https://github.com/crististefanita/chess/blob/main/docs/release/README.md#langgraph-pilot) | `ReleaseGate` qualifies the candidate and validates the publication evidence. [Release tools](https://github.com/crististefanita/chess/blob/main/release-tools/README.md#responsibilities) |

### Resume a qualification run

![Resume a qualification from a checkpoint](../diagrams/checkpoint-recovery.svg)

<details>
<summary>Legend — when evidence can be reused</summary>

On resume, compare the source, selection and original receipts with the saved context. For a protected test path, check the control’s eligibility against the reviewed scope.

| Observation on resume | Decision |
| --- | --- |
| Whist inputs match and the stage receipt is accepted | Keep its original run identity and resume the remaining stages. [Whist verdict recovery](https://github.com/crististefanita/whist/blob/main/docs/testing/execution/ATF_QualificationExecution.md#rag-verdict-recovery) |
| A planned JVM result is missing in Chess | `PENDING`. Complete the planned check and resume the review. |
| A recorded Chess receipt changed or disappeared | The pilot marks the receipt invalid. Replacing it requires a new plan and run. [Chess checkpoint rules](https://github.com/crististefanita/chess/blob/main/release-tools/README.md#langgraph-pilot) |

</details>

## Evidence and owners

![Trace a published release to its native result](../diagrams/release-evidence-chain.svg)

<details>
<summary>Legend — from the released edition to the observed result</summary>

- **Release index** identifies the qualified artifact and links to the run receipt.
- **Native result** records the cases that ran and their verdicts.
- **Extent** explains the observed comparisons and captures from that same run.

</details>

### Close the audit

| Question | Check |
| --- | --- |
| Did the requested checks run? | Reconcile the requested and executed case IDs. Record blocked and omitted checks with the reason. |
| Does the report explain that run? | Compare its case outcomes with the runner's results. Look at the comparisons, expandable details and original captures. [J8 reporting guide](https://github.com/crististefanita/atf_j8/blob/main/docs/testing/README.md#interpret-outcomes) |
| What does the release evidence cover? | Follow the release index to the result for the edition, platform and variant you are reviewing. |

A report replay preserves the original run identity. Count a case once when it appears in multiple views of that run. Record failures, blocked checks, and unexecuted scope explicitly.

[Project test index](../../README.md#test-levels) · [Shop runner and reporting comparison](j8-runner-parity.md)

## ATF documentation feedback

**ATF J2 · Eventuate.** The matrix links native selections, commands and expected evidence for local, infrastructure and prepared LIVE runs. [J2 test matrix](https://github.com/crististefanita/atf_j2/blob/main/docs/testing/ATF_Testing_Guide.md#j2-test-matrix)
