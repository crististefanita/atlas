# Atlas testing strategy

## At a glance

Choose a check, resume a qualification, or trace a published edition to its evidence.

[Project index](../../README.md#testing-and-governance) · [Test model](#shared-test-model) · [Verify a change](#contract-continuity) · [Examples](#worked-examples-from-whist-and-chess) · [RAG and LangGraph](#rag-and-langgraph) · [Evidence](#evidence-and-owners)

## Atlas checks

Use the [project index](../../README.md#testing-and-governance) to find the matrix, strategy, evidence and register owned by each project.

| When Atlas changes | Check | Acceptance |
| --- | --- | --- |
| A link or section moves | Open the destination and its anchor without signing in. Check both editions. | Current guidance points to the owner’s branch. Historical evidence points to the source that produced it. |
| A claim changes | Read the owning guide, relevant source and original result. | The text identifies the observed behavior, selection and conditions. |
| A diagram or translation changes | Compare the nodes, links and legend. Check the narrow layout. | Both editions show the same relationships and references. |
| The Shop selection or evidence changes | Compare the expected behavior with the Java reference. | The [J8 review](j8-parity.md#latest-qualification) points to the matching results. |

[J0 documentation practices](https://github.com/crististefanita/atf_j0/blob/main/docs/practices/README_Atf_DocumentationBestPractices.md#diagrams-one-question-one-perspective)

<a id="contract-continuity"></a>

### Keep code, tests and guides in sync

Follow the affected contract through the implementation, the selected check and the owner’s guide.

| What changes | What to recheck | What to update |
| --- | --- | --- |
| Contract or build declaration | Run the focused check for the changed behavior. J3 also compares its matrix with Maven and JDK declarations. [J3 documentation checks](https://github.com/crististefanita/atf_j3/blob/main/docs/governance/README.md#shared-documentation-governance) | Keep the guide aligned with the actual behavior, build declaration and selection. |
| Protected test or selector | Find the eligible control for the reviewed base and path. Run the native selection required by the owner. [J8 test-change review](https://github.com/crististefanita/atf_j8/blob/main/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review) | Link the change to its original result and record the control in the project register. |
| Evidence or context for reuse | Check the scope and producing source again. TypeScript replay verifies the source and evidence inventory before and after the native check. [TypeScript replay](https://github.com/crististefanita/atf_ts/blob/main/atf-rag/README.md#operational-boundary) | Retain the source citation, the result that supports the claim and the conditions for reuse. |

After a Markdown-only change under `docs/`, Rentz verifies the original receipt and compares Gradle inputs before reusing the JVM XML. Gradle reruns the tests when its inputs differ. [Rentz editorial reuse](https://github.com/crististefanita/rentz/blob/main/docs/rentz/verification/ATF_Qualification.md#engine-editorial-reuse)

[Worked example — C# Selenium page-load timeout](j8-runner-parity.md#from-idea-to-a-verified-atf-change)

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

Evidence admission is a governance check. The C# guard rejects native evidence from a different run. [NUnit evidence controls](https://github.com/crististefanita/atf_CS/blob/main/atf-governance/src/test/NativeRunEvidenceTests.cs)

## Worked examples from Whist and Chess

| Behavior at risk | Focused check | When the platform matters |
| --- | --- | --- |
| Whist seats or cards shift on a turn change | Verify fixed seat bounds and expected card positions across controlled states. A displaced seat verifies that the check detects the regression. [Table continuity](https://github.com/crististefanita/whist/blob/main/whist-lab-app/card-table-core/README.md#verification) | Use the affected viewport when native composition, font sizing or browser input changes. |
| Chess replay controls squeeze the board | Check that a long explanation leaves the allotted square unchanged. [Replay layout test](https://github.com/crististefanita/chess/blob/main/atf-tests/src/test/java/ro/atf/chess/board/ReplayBoardLayoutTest.java) | Use the affected rendering profile when the layout or input adapter changes. [Android replay](https://github.com/crististefanita/chess/blob/main/docs/testing/android/android-replay.md#compact-release-probe) |
| Chess final review repeats a saved search | Restore the saved collector and verify that it requests only missing work. [Chess testing strategy](https://github.com/crististefanita/chess/blob/main/docs/testing/ATF_TestingStrategy.md#choosing-the-test-level) | Use the signed probe when the claim concerns the distributed APK and its provider. [Android Game Review](https://github.com/crististefanita/chess/blob/main/docs/testing/android/apk-review.md#android-game-review-qualification) |

### Move a check to a lower level

1. Preserve the fixture, independent expectation and useful counterexample. Record the previous selection and the one that now protects the behavior.
2. Run the focused check against the production contract. Give equivalent adapters the same input and compare each result with the same expectation.
3. Keep the shortest remaining platform transition. Use a legal checkpoint when it covers the change, and a complete game when the claim depends on it. [Whist test architecture](https://github.com/crististefanita/whist/blob/main/docs/testing/README.md#transfer-of-checks)

### Compare runners on the same contract

[Shop scenarios and expectations](j8-parity.md#observable-rules) · [Native results and reports](j8-runner-parity.md)

## RAG and LangGraph

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":16,"rankSpacing":14,"padding":5,"diagramPadding":8}}}%%
flowchart LR
    accTitle: From a protected change to the project decision
    accDescr: The reviewed base and path identify the control. The control specifies a native check whose result supports the project decision. LangGraph can flag gaps using the reviewed context.
    Scope["Base and path"] -->|selects| Control["Local control"]
    Control -->|requires| Native["Native check"]
    Native -->|supports| Decision["Project decision"]
    Scope -.->|provides context| Review["LangGraph"]
    Review -.->|flags gaps| Decision
    classDef advisory fill:#edf3f8,stroke:#7d98ae,color:#17354c
    class Review advisory
```

<details>
<summary>Legend — what informs the project decision</summary>

- The eligible control ties a protected path to a selection and its required proof. [Project registers](../../README.md#test-change-registers)
- The project checks the original result against that selection. A dashed route carries advisory observations from the reviewed context.

</details>

| Project | Review or recovery | Acceptance |
| --- | --- | --- |
| ATF TypeScript | Replay checks the source and evidence inventory before and after the native check. | The project verifier determines whether the evidence qualifies. [Replay guide](https://github.com/crististefanita/atf_ts/blob/main/atf-rag/README.md#operational-boundary) |
| Whist | The shadow compares recorded routes. The opt-in verdict pilot resumes pending stages. | The evaluator supplies the verdict and the release owner decides promotion. [Whist verdict recovery](https://github.com/crististefanita/whist/blob/main/docs/testing/execution/ATF_QualificationExecution.md#rag-verdict-recovery) |
| Chess | The pilot compares the ordered JVM plan and receipts. `RECEIPTS_MATCHED` describes advisory reconciliation. | `ReleaseGate` qualifies the candidate and validates its publication evidence. [Chess pilot](https://github.com/crististefanita/chess/blob/main/docs/release/README.md#langgraph-pilot) · [Release tools](https://github.com/crististefanita/chess/blob/main/release-tools/README.md#responsibilities) |

### Resume a qualification run

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":16,"rankSpacing":14,"padding":5,"diagramPadding":8}}}%%
flowchart LR
    accTitle: Decide what can be reused after a pause
    accDescr: Compare the source, selection and receipts with the checkpoint. Reuse an accepted result, complete a pending check or have the project review a discrepancy.
    Saved["Checkpoint"] -->|compares| Inputs{"Source and receipts"}
    Inputs -->|accepted| Resume["Resume remaining work"]
    Inputs -->|pending| Complete["Complete the check"]
    Inputs -->|changed| Review["Review the discrepancy"]
```

<details>
<summary>Legend — what each resume outcome means</summary>

| Observation | Action |
| --- | --- |
| Whist inputs and stage receipts match | Keep the original run. Resume at the first stage without a receipt, or return the admitted verdict when the chain is complete. [Whist recovery](https://github.com/crististefanita/whist/blob/main/docs/testing/execution/ATF_QualificationExecution.md#rag-verdict-recovery) |
| A planned JVM receipt in Chess is still missing | `PENDING`. Complete the planned check. |
| A previously admitted Chess receipt changed or disappeared | `RECEIPTS_INVALID`. Reconcile the original receipt before relying on it. [Chess checkpoint rules](https://github.com/crististefanita/chess/blob/main/release-tools/README.md#langgraph-pilot) |

For a protected change, confirm that the control is still eligible for the reviewed scope.

</details>

## Evidence and owners

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":16,"rankSpacing":14,"padding":5,"diagramPadding":8}}}%%
flowchart LR
    accTitle: Trace the qualified edition to its original run
    accDescr: The release index identifies the edition and links to the receipt. The receipt binds the run to the native result and the report when one is available.
    Edition["Release index"] -->|links to| Receipt["Run receipt"]
    Receipt -->|identifies| Native["Native result"]
    Receipt -->|binds| Report["Report"]
```

<details>
<summary>Legend — what the evidence can establish</summary>

- Match the edition, platform and variant to the original run before comparing results.
- The native result records the executed cases and verdicts. The report explains the comparisons and captures from that run where available.

</details>

### Close the audit

| Question | Check |
| --- | --- |
| Did the selected cases run? | Compare the requested and executed case identities. Record failures, blocked checks and cases that did not run, with their reasons. |
| Do the report and the native result agree? | Match outcomes, comparisons and original captures to that run. Count each case once across its views. [J8 reporting guide](https://github.com/crististefanita/atf_j8/blob/main/docs/testing/README.md#interpret-outcomes) |

## ATF documentation feedback

Record an evidence gap in the owning project’s feedback. Include the claim, its source, the missing observation and the check that could settle it.
