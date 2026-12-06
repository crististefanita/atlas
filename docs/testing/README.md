# Atlas testing strategy

## At a glance

Atlas is the public map of the projects, their verification contracts, and their evidence. Atlas checks its own documentation and navigation. Each project runs its tests and owns its acceptance decision.

[Atlas](../../README.md) · [Atlas checks](#atlas-checks) · [Shared test model](#shared-test-model) · [Whist and Chess examples](#worked-examples-from-whist-and-chess) · [RAG and LangGraph](#rag-and-langgraph) · [Evidence and owners](#evidence-and-owners)

## Atlas checks

External references in Atlas READMEs lead to the owning README and, when available, its relevant section. The owner README leads to code, execution records, reports or the web app. Verify public destinations and anchors in both editions.

| When Atlas changes | Minimum verification | Acceptance |
| --- | --- | --- |
| A project link, section, or evidence route moves | Check file paths and fragments in both editions. Open affected public destinations. | The link reaches the intended guide, artifact, or run. A login page or repository landing page is insufficient when the link promises a specific file. |
| A dependency or verification claim changes | Check the owning project's current guides, build configuration, and relevant tests. | The wording names the owner, the actual scope, and any prerequisite that affects the result. |
| A diagram or language edition changes | Compare the node relationships, destinations, and legend in both editions. Check the narrow reading path. | The diagram and legend tell the same story. A reader can follow the text when the diagram is collapsed. |

Start by running `git diff --check` in each checkout. Apply the J0 documentation rules for structure, prose, diagrams, and links, then verify the affected facts against the owning projects. Atlas has an editorial verification scope, with application runs performed in the linked projects. [J0 documentation practices](https://github.com/crististefanita/atf_j0/blob/main/docs/practices/README_Atf_DocumentationBestPractices.md)

## Shared test model

Start with the behavior that could break. Choose the smallest test that observes it and derive the expected result from a rule, an invariant, or an independent reference.

![Choosing a check from the behavior at risk](../diagrams/test-selection.svg)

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

Keep the requirement, expected result and native case identity together.

- Start with a unit check for a rule and a component case for a screen or saved state.
- Add a platform probe when the claim depends on rendering, input or process lifecycle.
- Audit expected and observed behavior, including the negative case. [Shop contract, test and evidence](https://github.com/crististefanita/atf_py/blob/main/docs/testing/README.md#contract-test-and-evidence).

## Worked examples from Whist and Chess

Whist starts with the module and test level. Chess also indexes the checks by player journey. Use both views to trace a report about a screen or action back to the smallest case that can reproduce it.

| Behavior at risk | Smallest useful check | When to add a platform probe |
| --- | --- | --- |
| Whist seats or cards shift when the turn changes | Feed the same public table states to the presentation contract. Assert fixed seat bounds and the intended card positions through the transition. A negative control moves or removes a seat to verify the oracle. [Shared table continuity](https://github.com/crististefanita/whist/blob/main/whist-lab-app/card-table-core/README.md#verification) | Observe one affected viewport when native composition, font sizing, or browser interaction changes. |
| Chess replay controls squeeze the board | Use a compact layout and increase the explanation text. Assert that the board stays square and retains its allotted size. [Chess testing strategy](https://github.com/crististefanita/chess/blob/3b95bace0946389f089e4db46007b01ca98d4bc4/docs/testing/README.md#choosing-the-test-level) | Open the affected replay profile when native layout resources or actual input handling change. |
| Chess final review resumes a saved search | Restore the saved review and assert that it requests only missing work. Treat a repeated completed request as the failure. [Chess testing strategy](https://github.com/crististefanita/chess/blob/3b95bace0946389f089e4db46007b01ca98d4bc4/docs/testing/README.md#choosing-the-test-level) | Run the signed probe when the claim concerns process restart or the provider shipped in the APK. |

<details>
<summary>Executable cases — a controlled trace and a real platform transition</summary>

| Project | Reproduce and reject | Finish on the platform |
| --- | --- | --- |
| Whist | `WebTableContinuityComponentTest` feeds the production Web oracle controlled states for three to six seats. The stable-deals case fixes seat bounds and permits hand recentering only after a confirmed deposit. The rejection case injects one-unit drift and rejects malformed traces or an unconfirmed card removal. | Open one affected table profile when rendering or interaction changed. Observe the actual turn transition and capture the relevant comparison. The Node TAP transcript imported by the component covers the controlled trace. [Card Table Core verification](https://github.com/crististefanita/whist/blob/main/whist-lab-app/card-table-core/README.md#verification) |
| Chess | `ReplayCheckpointTest#rotationRoundTripKeepsTheBranchAndEveryIndependentCursor` restores the branch and cursors. `rejectsChangedSourceOrderedLinesAndReplayMode` exercises stale inputs. | The signed Android rotation probe checks Activity recreation, measures the board again and verifies the stored game stayed unchanged. Process death and TalkBack require their own evidence. [Chess replay strategy](https://github.com/crististefanita/chess/blob/main/docs/testing/README.md#native-source-sized-replay-sanity) |

</details>

### Move a check to a lower level

1. Keep the fixture, independent expected result, and a negative control that fails for the intended reason. Capture the old and new selection identifiers so the change can be reviewed.
2. Run the new check against production code. If two adapters implement the same contract, give each the same input and compare its output with the expected result.
3. Keep the shortest remaining platform transition. For scoring or restart, start from a legal checkpoint when that exercises the same behavior. Use a full game when the claim depends on the intact match or on playing strength. [Whist test architecture](https://github.com/crististefanita/whist/blob/main/docs/testing/README.md#transfer-of-checks)

### Compare runners on the same contract

ATF J8 runs the same Shop scenarios with Playwright and Selenium. Compare class, method, source revision, and declared evidence scope before comparing results. Read the native result for each engine and use Extent to locate the comparisons that support it. [J8 testing strategy](https://github.com/crististefanita/atf_j8/blob/main/docs/testing/README.md#interpret-outcomes)

## RAG and LangGraph

RAG retrieves cited project context. LangGraph can record the review state and coordinate resumption. Project checks supply the result used for acceptance.

![Advisory review and native qualification](../diagrams/langgraph-decision.svg)

<details>
<summary>Legend — who owns the decision</summary>

- **Solid arrows** show where source, review state, and native results move. **The dashed arrow** marks advisory input into the project's acceptance decision.
- **On resume**, compare the pinned source and bound evidence with the checkpoint. A changed input calls for a new review or a new run, according to the owner's contract.
- **Acceptance** reads the native sources of truth. A successful checkpoint only attests the workflow checks it actually performed.

</details>

| Project | Workflow output | Acceptance authority |
| --- | --- | --- |
| ATF TypeScript | The review checkpoint binds Git citations and evidence. Resume revalidates the inputs and returns the native verifier's result. | The native verifier supplies `PASS` or `BLOCKED`. [RAG and review contract](https://github.com/crististefanita/atf_ts/blob/main/atf-rag/README.md#operational-boundary) |
| Whist Lab | The optional shadow compares routes. Opt-in verdict recovery dispatches existing admission and evaluation stages after validating the run and its receipts. | The native runner executes tests and the evaluator calculates readiness. Human review owns promotion. [Whist orchestration](https://github.com/crististefanita/whist/blob/main/docs/testing/execution/README.md#overview) |
| Chess Lab | The pilot reconciles the ordered JVM plan and receipts. `RECEIPTS_MATCHED` describes the advisory reconciliation. | `ReleaseGate` owns qualification and publication. [Chess LangGraph pilot](https://github.com/crististefanita/chess/blob/main/docs/release/README.md#langgraph-pilot) |

### Resume a qualification run

A checkpoint records what can be resumed. Each project revalidates the evidence needed by its own qualification process.

- **Whist** ties recovery to the source manifest, the release inventory, and the release index. The LangGraph shadow compares routes. Opt-in recovery dispatches the existing admission and verdict stages.
- **Chess** compares the ordered JVM plan with its receipts and delegates qualification to `ReleaseGate`. [Whist execution and recovery](https://github.com/crististefanita/whist/blob/main/docs/testing/execution/README.md#overview) · [Chess release process](https://github.com/crististefanita/chess/blob/3b95bace0946389f089e4db46007b01ca98d4bc4/docs/release/README.md#langgraph-pilot)

![Checkpoint recovery](../diagrams/checkpoint-recovery.svg)

<details>
<summary>Legend — when evidence can be reused</summary>

- **Revalidation** checks the source, selected work, and original receipts against the saved context.
- **Match** carries forward the accepted receipts with their original run identity and resumes missing work.
- **Discrepancy** requires a new plan or a blocked outcome under the project policy. Native checks still determine whether the candidate qualifies.

</details>

### Decide what to reuse

| Observation on resume | Decision |
| --- | --- |
| Whist has matching inputs and an admitted stage receipt | Preserve the receipt. The opt-in recovery runs the existing stages that lack accepted evidence. [Whist execution guide](https://github.com/crististefanita/whist/blob/main/docs/testing/execution/README.md#overview) |
| A planned Chess receipt has yet to arrive | The pilot can report `PENDING` with exit code 0. Complete the missing selection and resume on the same bound inputs. |
| A receipt already recorded by Chess was changed or removed | The pilot treats it as invalid. Start a new plan and run to replace it. A matched checkpoint remains advisory. [Chess release tools](https://github.com/crististefanita/chess/blob/main/release-tools/README.md#langgraph-pilot) |

## Evidence and owners

Read the native result before the visualization. Match the Git commit, selected cases, environment, and run identity. For a release, also match the tested artifact and its digest.

| Evidence | What it establishes |
| --- | --- |
| Native result and execution receipt | Requested and executed cases, conditions, verdicts, and recorded omissions. |
| Extent and captures | Expected and observed comparisons and any images captured during the run. The report should lead back to the original evidence. |
| Published edition | The release catalog or manifest identifies the qualified artifact and its evidence. A later source run keeps its own identity. |

![Follow a release claim to its native evidence](../diagrams/release-evidence-chain.svg)

<details>
<summary>Legend — from the published edition to the observed result</summary>

- **Release index** identifies the qualified artifact and its digest.
- **Run receipt** ties the source revision, exact selection and original result to that qualification.
- **Extent** shows the captured comparisons and screenshots that a reader can audit against the native result.

</details>

### Close the audit

| Question | Check |
| --- | --- |
| Did the requested checks run? | Reconcile the requested and executed case IDs. Record blocked and omitted checks with the reason. |
| Does the report represent that run? | Match the receipt, report hash, and case outcomes. Open the published HTML to check the comparisons, expandable details, and original captures it promises. [J8 audit of one engine](https://github.com/crististefanita/atf_j8/blob/main/docs/testing/README.md#interpret-outcomes) |
| Does the published artifact match the qualified artifact? | Follow the release index to the exact artifact and receipt. Confirm its digest and match the platform and variant that supplied the result. |

A report replay preserves the original run identity. Count a case once when it appears in multiple views of that run. Record failures, blocked checks, and unexecuted scope explicitly.

| Project | Decide what to run | Audit a result |
| --- | --- | --- |
| Whist | [Strategy and selection map](https://github.com/crististefanita/whist/blob/main/docs/testing/README.md) | [Release evidence](https://github.com/crististefanita/whist/blob/main/release/README.md) |
| Rentz | [Strategy and verification levels](https://github.com/crististefanita/rentz/blob/main/docs/rentz/verification/README.md#guides) | [Release catalog](https://github.com/crististefanita/rentz/blob/main/release/README.md) |
| Chess | [Strategy by player journey](https://github.com/crististefanita/chess/blob/main/docs/testing/README.md) | [Release catalog](https://github.com/crististefanita/chess/blob/main/release/README.md) |
| ATF Shop | [J8](https://github.com/crististefanita/atf_j8/blob/main/docs/testing/README.md) · [C#](https://github.com/crististefanita/atf_CS/blob/main/README.md#run-and-understand) · [TypeScript](https://github.com/crististefanita/atf_ts/blob/main/docs/testing/README.md) | [J8 report index](https://github.com/crististefanita/atf_j8/blob/main/artifacts/reports/README.md) · [C# reporting contract](https://github.com/crististefanita/atf_CS/blob/main/atf-reporting/README.md) |
| ATF-PY | [Testing strategy](https://github.com/crististefanita/atf_py/blob/main/docs/testing/README.md) | [Extent reports and provenance](https://github.com/crististefanita/atf_py/blob/main/artifacts/reports/README.md) |
