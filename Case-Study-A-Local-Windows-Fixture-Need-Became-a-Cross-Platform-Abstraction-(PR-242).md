# Case Study: A Local Windows Fixture Need Became a Cross-Platform Abstraction (PR 242)

*Recorded on 14 October 2026. This is a retrospective of a rejected change, not a Windows support announcement.*

[PR #242](https://github.com/aigengame/aseprite-automation/pull/242) tried to restore existing SPA tests on Windows. It introduced `console_program`, which built and installed a small Python console package for each controlled executable. The implementation applied to every host and migrated already working macOS/Linux fixtures into the same construction path. The owner closed the PR without merging it, with the reason [“NFR drift.”](https://github.com/aigengame/aseprite-automation/pull/242#issuecomment-6145662140)

The case concerns non-functional requirement (NFR) scope growth: a Windows compatibility repair imposed new construction obligations on unaffected platforms. The Windows launch gap was real. The unsupported step was turning that local gap into a requirement for one mechanism on every platform. Functional test obligations survived the rejection; the proposed universal construction mechanism did not.

This article uses the progression found in the godot-agent case studies: start with the intended result, trace the decisions that changed its scope, identify the control failure, and distinguish the recovery decision from completed delivery. Related examples are [Cross-Platform Contracts, Testing, and Boundaries in gda](https://github.com/aigengame/godot-agent/wiki/Case-Study%3A-Cross-Platform-Contracts%2C-Testing%2C-and-Boundaries-in-gda), [Requirement Drift and Scope Inflation](https://github.com/aigengame/godot-agent/wiki/Case-Study%3A-Requirement-Drift-and-Scope-Inflation-%28PR-999-and-PR-1002%29), and [Escaping a Symptom-Patch Loop and NFR Platformization](https://github.com/aigengame/godot-agent/wiki/Case-Study%3A-Escaping-a-Symptom%E2%80%90Patch-Loop-and-Non%E2%80%90Functional-Requirement-%28NFR%29-Platformization). Their mechanisms are not SPA requirements.

## 1. The intended result

Milestone #9 exists to expose and repair Windows friction in SPA's existing tests and workflows. The owner required native Windows execution, incremental fixes, and small additions or adapters. There was no authorization for a large Core rewrite, an NFR platform, a separate Windows distribution contract, or Windows CI. The current execution scope excludes slow tests. Source-owned text must use UTF-8; that policy does not authorize a new CJK/code-page framework or a separate Unicode-path project. These constraints and the final acceptance gate belong to [issue #234](https://github.com/aigengame/aseprite-automation/issues/234).

The environment matters to this goal. Tool commands use PowerShell; the recorded shell is `pwsh 7.6.5`. Tests use native Windows Python (`win32` / `nt`) and Windows Aseprite where the runtime is applicable, with direct `subprocess` execution. The verification rules require Windows filesystem fixtures to invoke `powershell.exe` explicitly. Git Bash or WSL must not be enabled implicitly, injected into `PATH`, or used as a fallback. This exposes the platform behavior being repaired. A successful run under a substituted Unix shell would not provide the required Windows evidence. [Native verification constraints](https://github.com/aigengame/aseprite-automation/issues/234).

## 2. The existing tests and the real gap

Controlled external programs were already part of the test suite. The original [`fake_aseprite` and `fake_probe_response`](https://github.com/aigengame/aseprite-automation/blob/08711223425709bbe5357164707c5d5c2b3f8fc6/tests/support.py) created POSIX text executables, resource files, and controlled request/echo/response effects. The original [`script_runtime`](https://github.com/aigengame/aseprite-automation/blob/08711223425709bbe5357164707c5d5c2b3f8fc6/tests/script/support.py) already wrote a Python driver and used a shell entry to invoke the project interpreter. Its probe path also preserved a particular startup/timing behavior.

Those programs allowed tests to observe exit status, missing or truncated responses, typed failures, literal arguments, resource selection, and file effects. Windows did not create the need for these observations. It exposed that the existing POSIX entries could not be started at some Windows boundaries.

The native audit recorded invalid text-executable startup failures, two XML readers that used the host encoding for UTF-8 reports, and skipped tests with Windows-applicable assertions. It also revealed a classification mistake: eight skipped nodes were wholly generic, while two mixed ordinary-file checks with Unix FIFO checks. A Windows launcher could not supply `os.mkfifo`. The correction was to retain ordinary-file evidence on Windows and separate the genuine Unix FIFO witness, preserving its assertions. [Issue #227 and its evidence](https://github.com/aigengame/aseprite-automation/issues/227).

Python portability was not in dispute. A bounded experiment used the same UTF-8 Python producer in two ways: explicit interpreter-plus-script execution succeeded, while direct execution of the script path raised WinError 193. SPA's selected-runtime invocation starts from one executable path; it does not accept an interpreter prefix at that boundary. This supports a directly launchable Windows fixture where that path is actually exercised. It does not prescribe wheel construction, or migration of a working POSIX entry. [Published backtrace correction](https://github.com/aigengame/aseprite-automation/pull/242#issuecomment-6145306228), [existing invocation](https://github.com/aigengame/aseprite-automation/blob/08711223425709bbe5357164707c5d5c2b3f8fc6/src/spa/adapters/aseprite/aseprite.py#L261).

## 3. How the scope changed

The relevant base is `08711223425709bbe5357164707c5d5c2b3f8fc6`; the rejected PR's final head is `894e8902eb7271ed9ae554e4975627d26d546853`.

| Stage | Action or observation | Scope consequence |
| --- | --- | --- |
| Existing Windows audit | POSIX fixture entries fail to start; source-owned diagnostic readers expose encoding assumptions. | Establishes bounded launch and reader gaps. It does not establish a universal launcher requirement. |
| First implementation, [`71b9a4b`](https://github.com/aigengame/aseprite-automation/commit/71b9a4bac77047c15336668c47104fa2b7061eeb) | Introduces a console-package factory using the existing uv toolchain. | Every construction enters an environment/build/install path on every host. |
| Fixture migration, [`fcb2563`](https://github.com/aigengame/aseprite-automation/commit/fcb256316310fc6ebeec399f7dac686cf4389d52) | Converts controlled producers across Runtime, Plan, Sprite, script and CLI tests. Adds launcher-identity and stream-byte corrections. | Working POSIX mechanisms now depend on the new factory. Its selected behavior requires additional accommodation. |
| Evidence and final correction, [`d7ef0a6`](https://github.com/aigengame/aseprite-automation/commit/d7ef0a67ad354c8323636c5bf168b86170fd0fbb) / [`894e890`](https://github.com/aigengame/aseprite-automation/commit/894e8902eb7271ed9ae554e4975627d26d546853) | Records a full Windows checkpoint and node mapping; corrects a Linux CI diagnostic-description mismatch. | Proves specific behavior of the candidate, while many Windows failures remain. It does not establish necessity or delivery. |
| Initial backtrace and speed proposal | Initially recommends retaining the shared factory, then proposes a shared installed template to reduce construction cost. | Optimizes the wider premise before validating it. The proposal is not an implemented replacement. |
| Owner challenge and corrected review | Withdraws both all-platform recommendations and limits the launch correction to Windows. | Restores the distinction between shared observations and local mechanisms. |
| Owner decision, 13 October 2026 | Closes PR #242 without merge for NFR drift. | The implementation remains rejected history. The fact-backed work in #227 remains open. |

The review correction publicly records the earlier recommendations and their withdrawal. The closure records the owner's decision. Neither is evidence that a replacement has been delivered. [Correction](https://github.com/aigengame/aseprite-automation/pull/242#issuecomment-6145306228), [closure](https://github.com/aigengame/aseprite-automation/pull/242#issuecomment-6145662140).

## 4. The causal chain

### A shared contract was treated as a shared construction requirement

The tests needed the same meaningful observations on supported hosts. The implementation inferred that their producers should therefore use one console-package factory on all hosts. This changed an outcome requirement into a mechanism requirement. No independent failure required macOS/Linux to replace their existing launch paths.

The [`console_program` implementation](https://github.com/aigengame/aseprite-automation/blob/894e8902eb7271ed9ae554e4975627d26d546853/tests/console_program.py#L48) ran three offline uv commands for each construction: create an environment, build a wheel, and install that wheel. It then copied the installed entry into an Aseprite-style layout. Reuse of an existing tool and build backend avoided a new dependency, but did not remove the new construction, environment, installation, and layout obligations.

### Mechanism validity was mistaken for necessity

The factory was small, produced real processes, preserved useful assertions, and changed no SPA production source. These are relevant implementation properties. They do not answer why unaffected platforms must use it. The original review defended the mechanism before checking the standing of that requirement.

The corrected backtrace identifies this missing check. The problem was not that a helper existed; it was that a local adaptation became mandatory infrastructure for already valid implementations. A test-support change can drift in this way without changing Core or becoming a large public framework. [Scope correction](https://github.com/aigengame/aseprite-automation/pull/242#issuecomment-6145306228).

### The selected mechanism attracted local compensation

The uv entry omitted the Windows `.exe` suffix from `sys.argv[0]`; the fixture added it back to preserve executable identity. Stream configuration also made UTF-8 and LF output explicit. These changes responded to observations of the selected launcher and producer. The original suite already had executable/resource assertions; their meaning was not invented to defend the helper. [Original launch test](https://github.com/aigengame/aseprite-automation/blob/08711223425709bbe5357164707c5d5c2b3f8fc6/tests/runtime/test_integration_aseprite.py), [rejected helper](https://github.com/aigengame/aseprite-automation/blob/894e8902eb7271ed9ae554e4975627d26d546853/tests/console_program.py).

The two corrections do not, by themselves, prove a repeated symptom-patch cycle. The established failure is scope inflation. The risk is that review keeps perfecting a mechanism whose wider adoption was never justified. Source-owned UTF-8 remains necessary independently of this launcher decision; discarding the abstraction is not a reason to restore locale-dependent text handling.

### A performance improvement preserved the wrong premise

Per-construction setup adds work when more tests use the factory. A local Windows experiment measured three current-factory constructions at approximately 1.079–1.499 seconds each. A standalone template experiment measured approximately 1.244 seconds for initial setup and 0.868 milliseconds median for 25 individual case constructions. These are construction measurements, not whole-test or full-suite timings.

The experiment retained process, byte and file observations, but did not validate a formal pytest fixture lifecycle, concurrent use, or macOS/Linux adoption. The review first proposed applying the template across hosts. It later withdrew that proposal: a cheaper Windows construction method could be considered within a necessary Windows fixture, but speed did not supply a requirement for other hosts. [Published limitation and withdrawal](https://github.com/aigengame/aseprite-automation/pull/242#issuecomment-6145306228). The small measurement record is summarized in section 7.

### Successful execution obscured the scope question

Direct producer witnesses and Linux CI showed that the selected mechanism could execute. Internal Standards and Spec reviews reported no findings. These observations were useful, but they did not test whether the all-platform migration was needed. The owner rejected it despite those results. The internal reviews reported in the PR description were not GitHub review approvals; the retrieved GitHub review list was empty. [PR record](https://github.com/aigengame/aseprite-automation/pull/242), [Linux CI](https://github.com/aigengame/aseprite-automation/actions/runs/38379098916).

## 5. The root cause and the general rule

The control failure occurred at the transition from “this Windows fixture cannot satisfy its existing launch boundary” to “all controlled programs should use this construction mechanism.” Implementation uniformity was allowed to establish scope. Review then assessed consistency and cost inside that scope before challenging its origin.

The owner's rule, now recorded in [#234](https://github.com/aigengame/aseprite-automation/issues/234), is that a bounded compatibility need in part of one platform's existing tests must remain within the demonstrated need and existing adaptation boundary. It must not become a cross-platform abstraction or force platforms with already valid implementations to migrate into it. That form of NFR inflation and scope drift is prohibited in all cases.

This rule does not remove functional coverage. It requires the repair to follow the actual assertion and the platform that lacks the capability. A helper's size, private visibility, reuse of a standard tool, or absence of production changes cannot establish a wider support obligation.

## 6. Reset the route from the assertion

The owner clarified three routes: real Python subprocesses for pure process checks; existing external paths for CLI, executable identity, resources and component collaboration; and separate installation-delivery verification. The resulting issue revisions preserve those boundaries. [#227](https://github.com/aigengame/aseprite-automation/issues/227), [#230](https://github.com/aigengame/aseprite-automation/issues/230), [#234](https://github.com/aigengame/aseprite-automation/issues/234).

| What the existing test observes | Route to retain | Bounded correction |
| --- | --- | --- |
| Only capture, timeout, EOF or cleanup | Owning module with real Python children and real pipes/process effects. | Use a structured interpreter-plus-script command. Package construction is not needed. |
| CLI entry, selected executable identity, resources, protocol projection or full component collaboration | The existing external CLI/adapter/component route. | Supply a private directly launchable Windows test entry only where required. Preserve the effective POSIX implementation. |
| Preparation rejection, no-launch behavior, or an intentionally invalid executable | Existing public/adapter refusal and file-layout assertions. | Do not build a valid executable that is unused or immediately overwritten as invalid. |
| Installed distribution delivery | Explicit isolated-wheel consumer outside the checkout. | Keep its installed identity and import isolation. A normal installed `spa()` invocation alone is not this proof. |
| Ordinary files plus Unix FIFO behavior | Applicable ordinary-file checks and separate genuine Unix FIFO checks. | Preserve both; do not invent Windows FIFO support or weaken the Unix assertion. |

Filenames such as `test_integration_*` do not determine the route. A test containing a timeout can still verify an external CLI's typed failure, selected path, schema, and output limit. Replacing that whole test with a direct module call would lose coverage. Conversely, a pure process test does not need an installed launcher merely because it is labelled integration. At the base revision, the linked process guard uses a mocked `Popen`, real pipes and a virtual clock; the real-Python-child route is recovery work, not existing native execution evidence. [Mixed timeout/CLI test](https://github.com/aigengame/aseprite-automation/blob/08711223425709bbe5357164707c5d5c2b3f8fc6/tests/runtime/test_integration_aseprite.py), [process guard test](https://github.com/aigengame/aseprite-automation/blob/08711223425709bbe5357164707c5d5c2b3f8fc6/tests/runtime/test_integration_process_guards.py).

The existing [`Cli` cancellation cases](https://github.com/aigengame/aseprite-automation/blob/08711223425709bbe5357164707c5d5c2b3f8fc6/tests/mcp/test_integration_process.py) already use an interpreter-plus-script command for a controlled Python parent and child. They do not need a wheel or fixture `.exe`. They also do not prove cancellation of installed SPA or real Aseprite. These two variants are POSIX-only and use `ps`; Windows cancellation and cleanup remain unverified. The five [normal MCP stdio cases](https://github.com/aigengame/aseprite-automation/blob/08711223425709bbe5357164707c5d5c2b3f8fc6/tests/mcp/test_integration_stdio.py) exercise a different boundary: a real client, MCP bootstrap, and selected SPA executable. Their selected-path requirement remains under [#228](https://github.com/aigengame/aseprite-automation/issues/228).

This reset selects scope, not a mandatory Windows launcher technology. It does not prescribe a global cache, generic factory, shell-to-Python translator, or product invocation change.

## 7. Evidence and its limits

The following records refer to different revisions and coverage. They cannot be added together or substituted for an integrated acceptance run.

| Record | Results | What it establishes |
| --- | --- | --- |
| Latest recorded non-slow checkpoint associated with delivered #226, `c7eab36` | 4,470 nodes: 1,847 passed; 1,432 failed; 1,140 setup errors; 51 skipped. | Historical post-#226 evidence. It is not a fresh exact-integration-head run. |
| Closed PR #242, final head `894e890` | 4,478 non-slow nodes: 1,869 passed; 1,441 failed; 1,140 setup errors; 28 skipped; zero warnings. | Candidate observations from the rejected branch. Original identities were retained literally or mapped through explicit splits. |
| Linux CI at `894e890`, run `38379098916` | Fast tests: 2,076 passed; 15 skipped. Source quality and distribution build/smoke also passed. | That candidate's Linux CI checks. No macOS run or complete Windows acceptance follows. |

Sources: [delivered #226 evidence](https://github.com/aigengame/aseprite-automation/blob/08711223425709bbe5357164707c5d5c2b3f8fc6/docs/evidence/issue-226-literal-cli-input.md), [rejected-branch checkpoint](https://github.com/aigengame/aseprite-automation/blob/894e8902eb7271ed9ae554e4975627d26d546853/docs/evidence/issue-227-native-runtime-fixtures.md), [node mapping](https://github.com/aigengame/aseprite-automation/blob/894e8902eb7271ed9ae554e4975627d26d546853/docs/evidence/issue-227-node-mapping.csv), [CI run](https://github.com/aigengame/aseprite-automation/actions/runs/38379098916).

The final rejected-branch JUnit SHA-256 is `a1e62e8fd556db7fc1f3129149337aacab926aede168a770d1341be70b6d2f8a`. Its native environment used PowerShell 7.6.5, Windows CPython 3.13.7, CP936 with UTF-8 mode 0, and Aseprite v1.3.18.5. It applied no global encoding override or Git Bash injection. The audit refused 63 explicit excluded-shell attempts before creation; those remained harness failures, not passes. That audit hook was not an OS-wide security boundary. Slow and separate windowed evidence are not included in these non-slow totals. [Checkpoint provenance](https://github.com/aigengame/aseprite-automation/pull/242).

The remaining WinError 10038 capture failures belong to the existing process boundary tracked by [#230](https://github.com/aigengame/aseprite-automation/issues/230), not to `console_program`. A later bounded module probe reproduced that error with one real Windows Python child, without constructing a package or controlled Aseprite executable. The probe reaped its own child; this was diagnostic cleanup, not successful production cleanup. This supports independent module diagnosis while leaving public CLI and native regressions necessary.

Small experiments retained during the backtrace provide narrower evidence:

| Experiment | Method and observation | Limit |
| --- | --- | --- |
| Direct Python launch comparison | Same UTF-8 producer, direct path versus explicit native interpreter. Direct path: WinError 193; interpreter: exit 0, literal arguments and UTF-8 output retained. | Establishes the launch distinction, not a package requirement. The comparison is published in the PR correction. |
| Rejected factory cost | Three fresh current-factory constructions on Windows with cached tooling: 1.499, 1.123 and 1.079 seconds. | Measures construction, excluding the separate producer launch. It does not predict suite duration. |
| Standalone template cost | One setup: 1.244 seconds. Twenty-five case constructions: median 0.868 ms, range 0.610–5.707 ms. Selected argv, UTF-8/LF bytes, exits, file effects and case isolation were observed. | A local Windows prototype, not a pytest implementation, concurrency proof, POSIX validation or measured full-suite speedup. |
| Module capture probe | Unchanged `_run` with one real Python child: WinError 10038; the probe retained and reaped its own process handle. | Confirms a launcher-independent fault observation. It does not prove the final cause or cleanup repair. |

The timing and module rows summarize retained local diagnostic receipts; they are not additional CI results. The publicly posted backtrace correction records the template experiment's limited scope. No application tests were rerun to write or publish this article.

## 8. Recovery status and incremental work

As checked on 14 October 2026, PR #242 is closed and unmerged; the milestone integration ref remains `08711223425709bbe5357164707c5d5c2b3f8fc6`. Its producer passes, new node splits and failure-ownership table remain experimental history. They are not integrated milestone results. [PR status](https://github.com/aigengame/aseprite-automation/pull/242), [integration branch](https://github.com/aigengame/aseprite-automation/tree/codex/milestone-9-windows-adaptation).

The approved issue revisions made these corrections:

- [#227](https://github.com/aigengame/aseprite-automation/issues/227) remains open for Windows-private launch fixtures at retained boundaries and UTF-8 diagnostic readers. The all-host construction requirement was removed.
- [#230](https://github.com/aigengame/aseprite-automation/issues/230) can begin with module-level real-Python evidence. Its affected external-CLI regressions still require valid #227 fixtures for completion.
- [#228](https://github.com/aigengame/aseprite-automation/issues/228) owns the selected SPA fixture for its real MCP wire checks. It no longer has a blanket dependency on #227's Aseprite fixture or launcher choice.
- [#233](https://github.com/aigengame/aseprite-automation/issues/233) can begin with the existing Python parent/child cancellation observation. Its final normal wire/native regressions still depend on #228 and #230. No observed orphan or chosen process-management mechanism is asserted in advance.
- [#224](https://github.com/aigengame/aseprite-automation/issues/224) retains all 30 undelivered pre-native rejection nodes. Eighteen passes in the closed branch are experiments. Unused launcher construction is not an acceptance condition.
- [#234](https://github.com/aigengame/aseprite-automation/issues/234) must rebuild the integrated candidate's actual node mapping and outcomes, retain separate wheel/resource/windowed evidence, and apply the native-tool and NFR-scope rules. Delivered [#235](https://github.com/aigengame/aseprite-automation/issues/235) and [#226](https://github.com/aigengame/aseprite-automation/issues/226) remain closed.

These are tracker corrections, not code delivery. Replacement work should start from the integration branch and preserve the rejected PR as history. The first increment can isolate #230's real process failure and implement only the selected Windows fixture entries required by #227 or #228. Pre-native refusal checks and initial cancellation observation can proceed without the rejected universal factory. Completion still requires the existing public boundaries and real effects to pass; #234 remains the final evidence gate.

## 9. Review lessons

This case suggests a small set of questions to ask before optimizing an adaptation:

1. Which existing assertion requires this process or executable boundary?
2. Which platform has demonstrated failure, and at what first boundary?
3. Does the proposed repair make already working hosts adopt a new mechanism?
4. Is a build, installation, cache or lifecycle obligation required by that assertion, or only by the selected implementation?
5. Does an experiment establish behavior, requirement standing, or delivery? Which of those remains unproved?
6. If the mechanism is removed, which original CLI, protocol, resource, file or cleanup observations must remain?

A practical recovery is to freeze the accepted functional observations, withdraw the unsupported migration, select the smallest local route, and reconcile issues and dependencies before resuming implementation. Keep failures and prerequisites visible. Optimize construction cost only after the remaining construction is shown to be necessary.

The lesson is specific and repeatable: a local compatibility repair must not create a mandatory cross-platform abstraction for implementations that already work. Passing tests cannot authorize that expansion, and rejecting the expansion cannot justify weakening the tests.

## 10. Source notes

The case uses the PR's four commits, description, corrected backtrace comment and closure comment; frozen source at `0871122` and `894e890`; the rejected candidate's checkpoint and node map; and current issue bodies read on 14 October 2026. Mutable issues describe the approved recovery scope, while frozen code and reports describe historical behavior. The godot-agent series was read from its Wiki Git source at `ebae7e3e23d34cb45c282f3eaef1eb2110e48e72`. It supplies the article's arrangement and reasoning discipline, not additional SPA support promises.
