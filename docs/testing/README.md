# Atlas testing strategy

## At a glance

Use the [project index](#project-test-index) to find the test selection, original evidence and change register at their owners.

[Choose a check](#shared-test-model) · [Verify a change](#contract-continuity) · [Resume qualification](#resume-a-qualification-run) · [Trace the evidence](#evidence-and-owners)

<a id="project-test-index"></a>
<a id="test-change-registers"></a>

## Testing strategies and matrices by project

The strategy explains what can establish the behavior under review. The matrix identifies the executable selection. The evidence and register lead to the original results and the controls for protected changes.

| Project | Strategy and matrix | Evidence | Register |
| --- | --- | --- | --- |
| ATF J8 | [Shop](https://github.com/crististefanita/atf_j8/blob/main/docs/testing/ATF_TestingStrategy.md#module-test-matrix) | [Shop reports](https://github.com/crististefanita/atf_j8/blob/main/artifacts/README.md) | [Register](https://github.com/crististefanita/atf_j8/blob/main/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review) |
| ATF C# | [NUnit and Extent](https://github.com/crististefanita/atf_CS/blob/main/docs/testing/ATF_TestingStrategy.md#module-test-matrix) | [Shop reports](https://github.com/crististefanita/atf_CS/blob/main/artifacts/reports/README.md) | [Register](https://github.com/crististefanita/atf_CS/blob/main/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review) |
| ATF TypeScript | [Node and Extent](https://github.com/crististefanita/atf_ts/blob/main/docs/testing/ATF_TestingStrategy.md#module-test-matrix) | [Shop reports](https://github.com/crististefanita/atf_ts/blob/main/artifacts/reports/README.md) | [Register](https://github.com/crististefanita/atf_ts/blob/main/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review) |
| ATF Python | [pytest and Extent](https://github.com/crististefanita/atf_py/blob/main/docs/testing/ATF_TestingStrategy.md#module-test-matrix) | [Shop reports](https://github.com/crististefanita/atf_py/blob/main/artifacts/reports/README.md) | [Register](https://github.com/crististefanita/atf_py/blob/main/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review) |
| ATF J0 | [Libraries](https://github.com/crististefanita/atf_j0/blob/main/docs/execution/ATF_TestingStrategy.md#test-matrix) | [Reporting verdict and proof](https://github.com/crististefanita/atf_j0/blob/main/atf-reporting-tests/README.md#identical-preview-fail-proof) | [Register](https://github.com/crististefanita/atf_j0/blob/main/docs/governance/ATF_Test_Changes_Baseline.md) |
| ATF AI | [Proof levels](https://github.com/crististefanita/ATF_AI/blob/main/docs/testing/ATF_TestingStrategy.md#test-matrix) | [Native reports](https://github.com/crististefanita/ATF_AI/blob/main/artifacts/reports/README.md) | [Register](https://github.com/crististefanita/ATF_AI/blob/main/docs/governance/ATF_Test_Changes_Baseline.md) |
| ATF J1 | [Shop and AutoEx](https://github.com/crististefanita/atf_j1/blob/main/docs/testing/ATF_TestingStrategy.md#detailed-module--test-level-matrix) | [Published reports](https://github.com/crististefanita/atf_j1/blob/main/release/test-evidence/README.md) | [Register](https://github.com/crististefanita/atf_j1/blob/main/docs/governance/ATF_Test_Changes_Baseline.md) |
| ATF J2 · Eventuate | [MOCK, H2 and LIVE](https://github.com/crististefanita/atf_j2/blob/main/docs/ATF_TestingStrategy.md) · [Eventuate](https://github.com/crististefanita/atf_j2/blob/main/docs/testing/ATF_Testing_Guide.md#j2-test-matrix) | [Eventuate catalog](https://github.com/crististefanita/atf_j2/blob/main/docs/testing/ATF_Evidence_Catalog.md) | [Register](https://github.com/crististefanita/atf_j2/blob/main/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review) |
| ATF J3 · Speech | [Audio and devices](https://github.com/crististefanita/atf_j3/blob/main/docs/execution/ATF_Speech_Testing_Strategy.md) · [Modules and levels](https://github.com/crististefanita/atf_j3/blob/main/docs/execution/ATF_Speech_Testing.md#detailed-module--test-level-matrix) | [Verdict and Extent](https://github.com/crististefanita/atf_j3/blob/main/docs/handbook/Testing.md#evidence) | [Register](https://github.com/crististefanita/atf_j3/blob/main/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review) |
| Whist | [Platform checks](https://github.com/crististefanita/whist/blob/main/docs/testing/ATF_TestingStrategy.md#detailed-module--test-level-matrix) | [Android audit](https://github.com/crististefanita/whist/blob/main/artifacts/README.md#reading-the-audit) | [Register](https://github.com/crististefanita/whist/blob/main/docs/governance/ATF_TestChangesBaseline.md#test-change-proof-flow) |
| Rentz | [Rules and Android](https://github.com/crististefanita/rentz/blob/main/docs/rentz/verification/ATF_TestingStrategy.md) · [Levels](https://github.com/crististefanita/rentz/blob/main/docs/rentz/verification/ATF_TestMatrix.md) | [Qualified releases](https://github.com/crististefanita/rentz/blob/main/artifacts/README.md#latest-qualified-edition) | [Register](https://github.com/crististefanita/rentz/blob/main/docs/governance/ATF_Test_Changes_Baseline.md) |
| Chess | [Game flows](https://github.com/crististefanita/chess/blob/main/docs/testing/ATF_TestingStrategy.md#test-matrix) | [Release evidence](https://github.com/crististefanita/chess/blob/main/artifacts/releases/README.md#published-release) | [Register](https://github.com/crististefanita/chess/blob/main/docs/governance/ATF_Test_Changes_Baseline.md) |

## Shared test model

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":16,"rankSpacing":14,"padding":5,"diagramPadding":8}}}%%
flowchart LR
    accTitle: Choose a check for the behavior at risk
    accDescr: Choose a focused test for an isolated contract or a platform check for behavior that requires a real platform. The completed run has its own native result.
    Risk["Behavior at risk"] -->|sets| Boundary{"What must be observed?"}
    Boundary -->|isolated contract| Focus["Focused test"]
    Boundary -->|real platform| Platform["Platform check"]
    Focus -->|records| Result["Native result"]
    Platform -->|records| Result
```

<details>
<summary>Legend — choose the smallest check that can observe the behavior</summary>

- Derive the expectation from a rule, an invariant or an independent reference. Use a counterexample that fails for the intended reason.
- Keep a real browser, device or signed build in the selection when the behavior depends on it. Record the platform and the conditions observed.
- The runner identifies the cases and outcomes. Comparisons and captures in the report explain what the run observed.

</details>

| Level | Use it for | Example |
| --- | --- | --- |
| Unit | A deterministic calculation or rule | Whist checks the viewport bounds of the table. [Card Table Core](https://github.com/crististefanita/whist/blob/main/whist-lab-app/card-table-core/README.md#verification) |
| Component | State, persistence, view model or adapter behavior | Rentz restores a saved tactic and credits it once when the command is repeated. [Executable checks](https://github.com/crististefanita/rentz/blob/main/docs/rentz/verification/ATF_ExecutableTests.md) |
| Integration | A boundary between real modules or services | J2 follows a synthetic event through real Kafka and MySQL. The matrix lists the separate MOCK and embedded H2 component selections. [Eventuate matrix](https://github.com/crististefanita/atf_j2/blob/main/docs/testing/ATF_Testing_Guide.md#j2-test-matrix) |
| Platform sanity | A focused observation on a real platform | Chess restores a game review after restarting the installed app’s process. [Android Game Review](https://github.com/crististefanita/chess/blob/main/docs/testing/android/apk-review.md#android-game-review-qualification) |
| E2E | A user journey across the application | Shop follows the browser purchase journey through order confirmation. [Shop scenarios](j8-parity.md#observable-rules) |

### Worked examples from Whist and Chess

<details>
<summary>Focused checks and their platform limits</summary>

| Behavior at risk | Focused check | When the platform matters |
| --- | --- | --- |
| Whist seats or cards shift on a turn change | Verify fixed seat bounds and expected card positions across controlled states. A displaced seat verifies that the check detects the regression. [Table continuity](https://github.com/crististefanita/whist/blob/main/whist-lab-app/card-table-core/README.md#verification) | Use the affected viewport when native composition, font sizing or browser input changes. |
| Chess replay controls squeeze the board | Check that a long explanation leaves the allotted square unchanged. [Replay layout test](https://github.com/crististefanita/chess/blob/main/atf-tests/src/test/java/ro/atf/chess/board/ReplayBoardLayoutTest.java) | Use the affected rendering profile when the layout or input adapter changes. [Android replay](https://github.com/crististefanita/chess/blob/main/docs/testing/android/android-replay.md#compact-release-probe) |
| Chess final review repeats a saved search | Restore the saved collector and verify that it requests only missing work. [Chess testing strategy](https://github.com/crististefanita/chess/blob/main/docs/testing/ATF_TestingStrategy.md#choosing-the-test-level) | Use the signed probe when the claim concerns the distributed APK and its provider. [Android Game Review](https://github.com/crististefanita/chess/blob/main/docs/testing/android/apk-review.md#android-game-review-qualification) |

</details>

### Move a check to a lower level

1. Preserve the fixture, independent expectation and useful counterexample. Record the previous selection and the one that now protects the behavior.
2. Run the focused check against the production contract. Give equivalent adapters the same input and compare each result with the same expectation.
3. Keep the shortest remaining platform transition. Use a legal checkpoint when it covers the change, and a complete game when the claim depends on it. [Whist test architecture](https://github.com/crististefanita/whist/blob/main/docs/testing/README.md#transfer-of-checks)

### Compare runners on the same contract

[Shop scenarios and expectations](j8-parity.md#observable-rules) · [Same-run evidence](j8-parity.md#same-run-evidence)

<a id="contract-continuity"></a>

## Keep code, tests and guides in sync

Follow the affected contract through the implementation, the selected check and the owner’s guide.

| What changes | What to recheck | What to update |
| --- | --- | --- |
| Contract or build declaration | Run the focused check for the changed behavior. Compare the documented selections and requirements with the build configuration. | Keep the guide aligned with the actual behavior, configuration and selection. |
| Protected test or selector | Find the eligible control for the reviewed base and path. Run the native selection required by the owner. [J8 test-change review](https://github.com/crististefanita/atf_j8/blob/main/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review) | Link the change to its original result and record the control in the project register. |
| Evidence or context for reuse | Identify the source, executed selection and result. Compare the prior inputs with those for the change under review. | Retain the source citation, native result and reuse conditions. |

[When evidence can be reused](../../README.md#engineering-reuse) · [Worked example — C# Selenium page-load timeout](https://github.com/crististefanita/atf_CS/blob/main/artifacts/reports/README.md#selenium-stalled-page)

## RAG and LangGraph

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":16,"rankSpacing":14,"padding":5,"diagramPadding":8}}}%%
flowchart LR
    accTitle: How cited context and native results inform a review
    accDescr: RAG retrieves citations and LangGraph brings the context into the review. The native result supplies evidence to the project, whose policy governs the decision.
    Sources["Sources"] -.->|cited in| Context["RAG · LangGraph"]
    Context -.->|informs| Review["Review"]
    Native["Native result"] -->|supports| Review
    Review -->|informs| Decision["Decision"]
    classDef advisory fill:#edf3f8,stroke:#7d98ae,color:#17354c
    class Context advisory
```

<details>
<summary>Legend — what informs the project decision</summary>

- The local control identifies the native selection for a protected change. [Project registers](#test-change-registers)
- Dashed arrows carry cited context into the review. The project compares the native result with the selection and decides whether it meets its policy.

</details>

| Project | Review or recovery | Acceptance |
| --- | --- | --- |
| ATF TypeScript | Replay checks the source and evidence inventory before and after the native check. | The project verifier determines whether the evidence qualifies. [Replay guide](https://github.com/crististefanita/atf_ts/blob/main/atf-rag/README.md#operational-boundary) |
| Whist | The shadow compares recorded routes. The opt-in verdict pilot resumes pending stages. | The evaluator supplies the verdict and the release owner decides promotion. [Whist verdict recovery](https://github.com/crististefanita/whist/blob/main/docs/testing/execution/ATF_QualificationExecution.md#rag-verdict-recovery) |
| Chess | The pilot compares the ordered JVM plan and run records. `RECEIPTS_MATCHED` describes advisory reconciliation. | `ReleaseGate` qualifies the candidate and validates its publication evidence. [Chess pilot](https://github.com/crististefanita/chess/blob/main/docs/release/README.md#langgraph-pilot) · [Release tools](https://github.com/crististefanita/chess/blob/main/release-tools/README.md#responsibilities) |

### Resume a qualification run

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":16,"rankSpacing":14,"padding":5,"diagramPadding":8}}}%%
flowchart LR
    accTitle: Decide what a saved run can support
    accDescr: Compare the source, selection and saved records with the checkpoint. Reuse an admitted complete result, continue a pending selection or review inputs that differ.
    Saved["Checkpoint"] -->|compare| Inputs{"Inputs and records"}
    Inputs -->|evidence admitted| Reuse["Reuse result"]
    Inputs -->|pending| Continue["Resume check"]
    Inputs -->|changed| Review["Review inputs"]
```

<details>
<summary>Legend — what each resume outcome means</summary>

| Observation | Action |
| --- | --- |
| Whist inputs and stage records match | Keep the original run. Resume at the first stage without a record, or return the admitted verdict when the chain is complete. [Whist recovery](https://github.com/crististefanita/whist/blob/main/docs/testing/execution/ATF_QualificationExecution.md#rag-verdict-recovery) |
| The record for a planned Chess JVM run is missing | `PENDING`. Complete the planned check. |
| A previously admitted Chess run record changed or disappeared | `RECEIPTS_INVALID`. Reconcile the original record before relying on it. [Chess checkpoint rules](https://github.com/crististefanita/chess/blob/main/release-tools/README.md#langgraph-pilot) |

For a protected change, confirm that the control is still eligible for the reviewed scope.

</details>

## Evidence and owners

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":16,"rankSpacing":14,"padding":5,"diagramPadding":8}}}%%
flowchart LR
    accTitle: Trace the qualified edition to its original run
    accDescr: The release index identifies the edition and links to the run record. The record binds the run to the native result and the report when one is available.
    Edition["Release index"] -->|links to| RunRecord["Run record"]
    RunRecord -->|identifies| Native["Native result"]
    RunRecord -->|binds| Report["Report"]
```

<details>
<summary>Legend — what the evidence can establish</summary>

- Match the edition, platform and variant to the original run before comparing results.
- The native result records the executed cases and verdicts. The report explains the comparisons and captures from that run where available.

</details>

### Close the audit

- **Selection.** Match requested and executed cases. Record failures, blocked checks and cases that did not run, with their reasons.
- **Agreement.** Reconcile verdicts and observations with the original run. Count each case once across the native result and report. [J8 reporting guide](https://github.com/crististefanita/atf_j8/blob/main/docs/testing/README.md#interpret-outcomes)

## Atlas checks

| When Atlas changes | Check | Acceptance |
| --- | --- | --- |
| A link or section moves | Open the destination and its anchor without signing in. Check both editions. | Current guidance points to the owner’s branch. Historical evidence points to the source that produced it. |
| A claim changes | Read the owning guide, relevant source and original result. | The text identifies the observed behavior, selection and conditions. |
| A diagram or translation changes | Compare the nodes, links and legend. Check the narrow layout. | Both editions show the same relationships and references. |
| The Shop selection or evidence changes | Compare the expected behavior with the Java reference. | The [J8 review](j8-parity.md#latest-qualification) points to the matching results. |

[J0 documentation practices](https://github.com/crististefanita/atf_j0/blob/main/docs/practices/README_Atf_DocumentationBestPractices.md#diagrams-one-question-one-perspective)

## ATF documentation feedback

Record an evidence gap in the owning project’s feedback. Include the claim, its source, the missing observation and the check that could settle it.
