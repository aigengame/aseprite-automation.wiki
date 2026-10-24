# Case Study: Tests That Could Not Fail or Added Nothing (SPA Test Architecture Refactor)

*Recorded on 23 October 2026. This is a record of the evidence behind the SPA test standards, not a coverage report.*

This page records the cases behind the SPA
[test standards](https://github.com/aigengame/aseprite-automation/blob/main/docs/test-standards.md).
Until milestone 11 reaches `main`, the standards are in
[#311](https://github.com/aigengame/aseprite-automation/pull/311).
The standards state six principles in general terms. This page keeps the evidence: which
tests had each defect, how the defect was found, and what changed. It reviews milestone
11 ("test architecture"): the records
[#279](https://github.com/aigengame/aseprite-automation/issues/279),
[#280](https://github.com/aigengame/aseprite-automation/issues/280) and
[#281](https://github.com/aigengame/aseprite-automation/issues/281), the follow-up
issues [#294](https://github.com/aigengame/aseprite-automation/issues/294),
[#297](https://github.com/aigengame/aseprite-automation/issues/297) and
[#300](https://github.com/aigengame/aseprite-automation/issues/300), and their pull
requests #283 to #308. The test standards themselves are Part B of
[#282](https://github.com/aigengame/aseprite-automation/issues/282).

Each statement is limited to the cited revisions. Test names are as they were at the
integration head
[`ae2f745`](https://github.com/aigengame/aseprite-automation/commit/ae2f745f019191c2a0140bffdb7f982bcb852cc7);
later work can rename or delete them. The gda project made the same kind of review; its
[case study](https://github.com/aigengame/godot-agent/wiki/Case-Study:-Tests-That-Could-Not-Fail-or-Added-Nothing-(gda-Test-Architecture-Refactor))
gave this page its arrangement. Its mechanisms are not SPA requirements.

## 1. Background

A review of `tests/` on 2026-10-18, at main
[`9256186`](https://github.com/aigengame/aseprite-automation/commit/9256186f20e5cd2a0209435fec100f0d8f296a8f),
measured three problems:

- **Shared rules restated per command.** Every command obeys the same request rules,
  runtime rules and Edit-file or export destination rules. Each command had its own
  tests of some of these rules, and no test covered the set. #279 replaced them with one
  table for each rule.
- **Copied invocation steps.** An AST inventory found 44 private CLI helpers with 760 call
  sites, 35 native fixture runners with 567 call sites, 11 identical module-scope
  `runtime` fixtures, 5 render oracles and 3 copies of a Group opacity file patch. 12
  helpers hid `assert returncode == 0`, so their callers could not express a refusal. Five
  example modules resolved the CLI as `.venv/bin/spa`, while `tests.support` used
  `shutil.which`. #280 replaced them with one native invocation module.
- **Tests in the wrong tier, tests that repeated another test, and tests that passed
  with a broken subject.** A stand-in Aseprite ran the e2e tier
  (`-m "e2e and not slow"`, 2501 cases). It forwarded the runtime probe and the fixture
  calls to the real Aseprite, and it failed each Kernel call. 2297 cases failed, 191
  passed and 13 skipped. Of the 191 cases that passed, 164 made only fixture calls, 22
  made only the probe call, 2 made no Aseprite call, and 3 made a Kernel call that failed
  and still passed. Area reviews then read each case. #281 removed or corrected the tests
  in seven parts.

## 2. How the defects were found

### 2.1 Rule tables with a coverage guard

A rule table runs one rule over every command that the rule applies to. The rows come
from a predicate over `OPERATIONS`. Each Kernel port raises `PortReached`, so a row that
gets to the Kernel fails. The one exception is the `discovering` probe of `plan run`: its
rows give an Aseprite path that discovery refuses before a process starts (section 3.14). The expected exit status, category and code are literal values.
A guard compares the command set of each rule with a literal expected set, minus
exemptions that have a reason.

The tables found product defects that no per-command test had found. On main, mutants
that remove the Source/Target identity check from `layer add`, or from `sprite flatten`,
`sprite resize` and `sprite crop`, leave the fast tier passing. With the destination
table, the same mutants fail 3 and 9 rows
([#285](https://github.com/aigengame/aseprite-automation/pull/285)). The table also showed
that `export gif` ran the native `resolve` phase before its destination checks.
[#286](https://github.com/aigengame/aseprite-automation/pull/286) moved the checks: a
refused destination now takes 1 Aseprite invocation (the dispatch probe) instead of 2,
and a Source symlink to the destination gets the typed reason
`source_destination_alias` instead of a Lua error.

### 2.2 The stand-in Aseprite run

Section 1 gives the first run. After
[#288](https://github.com/aigengame/aseprite-automation/pull/288) moved the Kernel-free
cases, a second run found 88 cases that passed with no Kernel call. 82 are in the "Kept
in e2e" list of #281: they run the runtime probe, or Lua fixtures that exercise native
Aseprite behavior. One of them passed only when it ran alone, after a launch hang. The
other 6 are the preferences cases: their Lua fixture runs the packaged preparation
handler with `dofile`, so the Kernel runs, but the stand-in does not see a Kernel call.

The run has three limits that the reviews found:

- The MCP stdio client does not pass `PYTEST_CURRENT_TEST` to the server process. The
  log missed the probe of one MCP case (#281 Part A).
- The run lists only cases that pass. In #288, a helper change gave 6 import-context
  rows a `TypeError`. On the stand-in these rows fail anyway, so the run did not show the
  defect. A real-Aseprite run of the importing modules found it.
- Under parallel load on macOS, some Aseprite launches stopped at 0% CPU in
  `finishLaunching()` before the Lua script ran (#288). Each case finished in seconds when
  it ran alone. [#298](https://github.com/aigengame/aseprite-automation/pull/298) (issue #294) then gave each `run_lua` launch one
  deadline.

The first stand-in recognized a Kernel call by a `response=` script parameter. That
argument also appears in some fixture calls. The procedure in `docs/testing.md` uses
`request=`. The probe passes it too, so the stand-in checks for the probe first. On
2026-10-23 at `ae2f745`, this review ran that stand-in on a selection of cases. It failed
the Kernel call of a Plan e2e case. It passed the 8 native tool-state cases and the
probe-only `info` case, and it passed the 6 preferences cases with no logged Kernel call.

### 2.3 Mutant checks

A mutant is one change to `src/` that makes the code wrong on purpose. #281 measured most
items with a mutant, and each PR of #281 ran its mutants against the base test and the
changed test. A mutant that passes the base test and fails the changed test shows that the
change made the test able to fail.

Some mutants did not give evidence:

- A mutant that makes both the base test and the changed test fail does not separate
  them. In [#305](https://github.com/aigengame/aseprite-automation/pull/305), the
  `seed_check` mutant made the fill refusal succeed, so both versions failed. The PR used
  a mutant that keeps the failure path and changes only the reason.
- An equivalent mutant does not change the result for the input. In
  [#306](https://github.com/aigengame/aseprite-automation/pull/306), the mutant
  `if true then` on the affected-Layer check is equivalent for merge down, where every
  Layer is affected. Two more mutants were necessary: one that omits Groups, and one that
  reports only the first Cel.
- A mutant in a Lua module that the runtime probe loads stops the probe. The test then
  fails with `runtime_incompatible` before the Kernel call. This happened for
  `sprite_inspect` in #306 and for the first line of `selection_support.lua` in
  [#307](https://github.com/aigengame/aseprite-automation/pull/307). #307 moved its
  mutants to the handler entry files.
- For the R1 completion check of the Plan rule table, no mutant isolates the check: the
  product refuses the Plan result first, with exit 1.
  [#308](https://github.com/aigengame/aseprite-automation/pull/308) records this under
  "Not verified".

### 2.4 Assertion-by-assertion comparison

Before a test was deleted, the PR listed each of its assertions and named the test that
holds it now, with an input on the same code path. The mechanical migrations of #280
counted the assertions of each module before and after:
[#293](https://github.com/aigengame/aseprite-automation/pull/293) 727 to 670,
[#295](https://github.com/aigengame/aseprite-automation/pull/295) 1124 to 1029, and
[#296](https://github.com/aigengame/aseprite-automation/pull/296) 1352 to 1253. Each
removed assertion was a success-exit or stdout check that `expect_success` or `run` now
makes. No expected value changed, and the collected test ids stayed the same.

### 2.5 Independent review

Each PR had an independent review. Several defects in section 3 come from review
findings on PRs that already passed their own checks: the reviewer ran a control that
the author did not run, such as a removed row, a removed fault or a false exemption.

## 3. Defects and cases

Each defect below is a case of one or more principles of the standards:

| Principle | Sections |
| --- | --- |
| 1. The test can disprove its claim | 3.2, 3.3, 3.4, 3.5, 3.6 |
| 2. The evidence is independent and sufficient | 3.1, 3.5, 3.7 |
| 3. The test runs in the appropriate tier | 3.5, 3.12 |
| 4. Each claim has a clear owner | 3.8, 3.9, 3.10 |
| 5. The test reuses the existing helpers by their contracts | 3.11 |
| 6. A refactor keeps the verification | 3.13, 3.14 |

### 3.1 The expected value came from the code under test

- **Run lengths.** `test_apply_commits_only_validated_persisted_evidence` built the
  expected Kernel payload with the same serializer as the code. A mutant that writes
  `PixelRun.length` as `length + 1` in `contracts/raster.py` passed 284 fast tests; only
  an e2e test failed. #305 row 11 made the expected payload a
  [literal dict](https://github.com/aigengame/aseprite-automation/blob/66365d39cd94222c5887a950f6e78598a6820177/tests/paint/test_unit_use_cases.py#L190).
  The base test passes with the mutant; the changed test fails.
- **GIF loop count.** The animation export test read the loop count with SPA's own
  `decode_gif` and compared `result["loop"]` with a constant that the code also returns.
  [#302](https://github.com/aigengame/aseprite-automation/pull/302) reads it with Pillow.
  Mutant 1 makes the Lua write loop 1: the product check fails both versions. Mutant 2
  adds a `decode_gif` that reports 0: the base test passes and the changed test fails.
- **Color Mode reference.** The SPA observer read both sides of the comparison. A mutant
  that stops the observer digest from reading the first byte passed all 91 Color Mode e2e
  cases.
  [#304](https://github.com/aigengame/aseprite-automation/pull/304) added
  [`cel_dump.lua`](https://github.com/aigengame/aseprite-automation/blob/8032893f6624cf295ec027f0420cb6c5b1dc8fbf/tests/color_mode/fixtures/cel_dump.lua),
  which loads no SPA Kernel module, and compares FNV-1a digests of the dumped bytes. The
  digest mutant fails 45 cases at the head.
- **Failure codes.**
  [#303](https://github.com/aigengame/aseprite-automation/pull/303) compares
  `set(FAILURE_CODES)` with a literal set of 90 codes. Mutant M4 drops
  `TILESET_EXPORT_FAILURE_SPECS` from the registry: the base test passes, the changed test
  fails.

### 3.2 The assertion was weaker than the claim

- **Any nonzero exit.** The script failure tests accepted any nonzero exit. #303 asserts
  the exact status and message: 255 on POSIX for a Lua error, 7 for `return 7`, 9 for the
  nonzero-exit integration case, and `-SIGKILL` for a POSIX timeout. Mutant M1 maps every
  nonzero exit to 1, and M2 gives a timeout status 0. The base tests pass both; the
  changed tests fail.
- **`code != 0`.** The Paint refusal tests checked `code != 0` and "nothing published".
  #305 row 6 asserts exit 1, the Failure Code and the reason; row 8 asserts the reason. A
  mutant that changes the footprint messages passes the base fill and freehand tests and
  fails the changed tests. Mutants that change or delete the two color checks pass both
  base tests of row 8 and fail the changed tests.
- **Code without reason.** In #302, #304, #306 and #307, a mutant that gives another
  reason with the same Failure Code passed the base test and failed the changed test.
  Examples: the export refusals (4 of 4 base pass, 4 of 4 head fail), the Filter
  Background refusals (base 2 rows pass, head 6 fail), the Tilemap refusals (base 12 pass,
  head 18 fail), and the Frame refusals of #306 row 5.
- **`pytest.raises` without `match`.** #302 made 17 decoder mutants, each of which
  removes its own raise site. At the base, 7 rows passed with their own mutant: PNG CRC,
  truncation and scanline, and GIF GCE size, flags, terminator and out-of-canvas. With
  `match=re.escape(...)`, 0 of 19 rows pass. #304 gave each of the 14 uses of
  `pytest.raises(RuntimeIssue)` an `assert_malformed` check, which asserts the kind and
  the cause. 13 uses remain at the head, after deletions.
- **Subset where the claim is a set.** #306 row 1 compares the affected Layer sets with
  literal sets. The mutant `if true then` passed the base tests of move, set Layer and set
  Group.
- **An assertion that no result can break.** #288 removed `"evidence" not in gap`: the
  `CapabilityGap` model forbids extra fields, so the assertion cannot fail. In the kept
  Composite e2e rows, `not glob("*.spa-stage-*")` never matched a staged name. An exact
  directory check replaced it.
- **Too strong for the subject.** The first #307 Palette assertion fixed one fact for each
  case. A later run failed, because the fact comes from a Lua `pairs` order that can
  change. The test now asserts a pattern, and it passed 8 runs.

### 3.3 The input did not reach the rule

- **Argument parsing first.** `matrix --workers -1` stopped in argparse, so the workers
  check never ran. #303 uses `run --workers 0` and asserts the message "shards and
  workers must be positive integers". Mutant M6 drops the `workers < 1` check: the base
  test passes.
- **Another validation first.** At the #304 base, the Filter Palette rows failed on
  "Effective Palette coverage must end at the last Frame", and the color curve row failed
  the request schema (`points` needs one item). A mutant that removes the Palette checks
  passed 582 fast Filter tests; at the head, it fails 5 rows.
- **Another limit first.** The #307 region test gave 4097 copies of one entry. The
  `too_long` limit refused it first, and with the limit removed, the duplicate check
  refused it. The new input has unique entries. Other #307 inputs: a rectangle that starts
  at x=-1, so that only the origin check refuses; Slice Keys that only the Key order check
  refuses; and `{"slice_index": 1, "id": "native"}` in place of `{"id": "native"}`, so the
  extra field reaches `SliceAddress`.
- **Another evidence check first.** In the raster preparation test, the profile check
  refused the `retained_icc` row and the stored digest refused the `rgba_rgb_format` row,
  before the checks that the rows name. With both named checks removed, 174 fast
  preparation and import tests passed. The real decoder cannot give ICC bytes for this
  input. #305 row 3 adds the ICC bytes with a fake decoder and recomputes the stored
  digests, so each row reaches only its own check. The `icc` and `color_type` mutants pass
  the base test and fail the changed test.

### 3.4 A test had no case at each side of the limit

- **Plan Step limit.** The old test admitted only the reference size of the issue, which
  is below the limit. `MAX_PLAN_STEPS = 42` passed it. #306 row 3 renamed it to
  [`test_plan_step_limit_admits_64_steps_and_rejects_65`](https://github.com/aigengame/aseprite-automation/blob/b6f3cff3c802690eb08f65f2b803d6adaf0cdbab/tests/plan/test_integration_plan.py#L393);
  `MAX_PLAN_STEPS = 65` fails it.
- **Plan check.** The `plan check` test of creation Postcondition conflicts gave only
  conflicting Plans. The mutant `if True:` on the conflict condition in `plan.py` passed
  it. #306 row 6 added an accepted Plan with matching creation Postconditions (exit 0);
  the mutant fails it.
- **Tilemap size and region entries.** #307 added an accepted 1024×1024 Tilemap case;
  `>` changed to `>=` fails it
  ([test](https://github.com/aigengame/aseprite-automation/blob/159b5dd1f07841d8a4d4262697fe4114ae726f38/tests/tile/test_unit_cel_creation.py#L85)).
  The [region entries test](https://github.com/aigengame/aseprite-automation/blob/159b5dd1f07841d8a4d4262697fe4114ae726f38/tests/tile/test_integration_regions.py#L112)
  accepts 4096 unique entries and refuses 4097 with `too_long`. A limit of 1,000,000 fails
  the 4097 rows; a limit of 4095 fails the 4096 rows.

### 3.5 The test passed when its subject did not run

- **Footprint refusals.** With every Kernel call failing, the fill and freehand footprint
  refusal tests still passed: they checked only `code != 0`, and the failed Kernel call
  also gives that. #305 row 6 asserts exit 1 and the exact reason.
- **A CI policy test with no SPA code.** The `maxfail` test ran plain `pytest -x` on a
  generated file. #303 deleted it.
- **Wheel cases.** 11 `wheel` cases skipped in every CI job, because no job set
  `SPA_TEST_INSTALLED_CLI`. #303 runs them in the Release quality job, with `-k wheel`,
  and the step fails when the selection is empty.
- **Platform-only fast cases.** The pull request job runs on Linux. The Windows-only and
  macOS-only fast cases give local evidence only (#303).
- **Launch failure.** The Frame refusal tests of #306 row 5 asserted only a nonzero exit.
  A launch failure (`executable_not_found`, exit 1) also gives one. The tests now assert
  the code and the end of the reason.

### 3.6 A fault injection could not trip

- **Crash fake.** The CI crash fake exited 1 but wrote no result file, so the step failed
  on the missing file, not on the exit status. In #303 the fake writes the expected result
  and then exits 1. Mutant M5 adds `|| true` after the batch command: the base test passes
  4 of 4, and the corrected crash case fails.
- **Removed-fault control.**
  [#301](https://github.com/aigengame/aseprite-automation/pull/301) moved the Paint
  save-failure test to the shared observer's
  [`staged_path` seam](https://github.com/aigengame/aseprite-automation/blob/091b2f4f86467cd51018f117f5551f1753235caf/tests/fixtures/observe_cli.py#L89).
  With the seam changed to return the real path, both cases fail with exit 0. So the
  injected fault is what makes the save fail.
- **Fault on the wrong Key.** The Slice vendor fixture put its shape faults on Key 1,
  where the first-Key cross-check refuses them. Mutants of the coordinate and width
  checks left these rows passing. #307 puts the faults on Key 2, and each mode asserts its
  full reason. Each of three reader mutants now fails only its own mode. A reviewer also
  showed that the old `fractional_rectangle` row passed with the Rectangle coordinate
  validation removed.
- **Shared fault data.** In #288, `cel.image_bounds` and `sprite.cels[0].bounds` used the
  same module-level `_BOUNDS`. A `geometry` corruption changed both fields and every later
  replay. The `sprite_cel` corruption was refused by an earlier check, so it did not
  exercise the persisted-Sprite bounds check. A clean replay after a corrupt replay failed
  with `kernel_response_invalid`. Commit
  [`c11216b`](https://github.com/aigengame/aseprite-automation/commit/c11216ba7a74605baa8f45432d92a09ef6ba7a2a)
  gives each field its own copy on each call.

### 3.7 The observer did not record a fact that the subject can change

- **Cel position.** The Color Mode observer did not record the Cel position. A mutant that
  moves a Cel by 1 px passed all 91 cases at the base. With `cel_dump.lua` (#304), it fails
  45 cases.
- **Hidden RGB.** The transparent import test did not read back the RGB values under
  alpha 0. #305 row 10 reads them back with `image get` and asserts RGBA 17,31,53,0. The
  `import_clear` mutant clears the Image and disables three SPA content checks: the base
  test passes, and the changed test fails.
- **Stdout only.** The mutation completion observer parsed stdout and did not validate
  the envelope. [#299](https://github.com/aigengame/aseprite-automation/pull/299) moved it
  to `observe_cli`, which validates each of the 140 envelopes against its schema.

### 3.8 A coverage guard could not fail

- **Guard that did not close the set.** In
  [#283](https://github.com/aigengame/aseprite-automation/pull/283), the guard did not
  close the command set of each rule. A reviewer removed a row in a copy: 941 passed,
  guard included. Commit
  [`4990e79`](https://github.com/aigengame/aseprite-automation/commit/4990e7903b102c118c4f133fc924ab2a5cca7f94)
  compares each rule with a literal set; three guard mutants now fail it.
- **Table outside the guard.** In #285, the existing-Target table took its rows from
  `EDIT_COMMANDS`, outside the rule map. A control that drops its last row passed: 384
  cases, 0 failed. Commit
  [`bb56a79`](https://github.com/aigengame/aseprite-automation/commit/bb56a79db55255923a1037929546026e6211b6ad)
  adds `assert set(EDIT_COMMANDS) == edit`.
- **Guard that accepts a false exemption.** The #284 runtime guard checked only that
  each exemption names a command and has a reason. A reviewer exempted `tag add` from the
  `resources_absent` table with a false reason: the table lost one row (471 to 470), and
  the guard passed. Commit
  [`56eb23c`](https://github.com/aigengame/aseprite-automation/commit/56eb23ce04c8f954a8d4c32f72a1ca13a1e61441)
  compares the command set of each table with the Runtime set. That control and two more
  now fail the guard.
- **Closed set with no guard.** `RUNTIME_ISSUE_CASES` covered 12 of the 16
  `RuntimeIssueKind` values, and separate tests held the other 4. A mutant that adds a
  17th value left 1522 fast tests passing (#279).
  [#284](https://github.com/aigengame/aseprite-automation/pull/284) added the guard
  [`test_every_runtime_issue_kind_has_a_classification_case`](https://github.com/aigengame/aseprite-automation/blob/ba804ff1b10076a6674942c0468843a54f6ffa09/tests/contracts/test_unit_failures.py#L800);
  the 17th-value mutant fails it.
- **Guard that misses a source of members.** The Kernel resource test compared a hand
  list of 49 paths. #303 iterates `PROBE_RESOURCES` and the handlers (142 paths); mutant M3
  renames `tile/probe.lua` and passes the base test. The review then found that the new
  collector read module values only, and missed the 8 Selection handlers that `_invoke`
  builds at call time: the new test passed with `selection_create.lua` removed. Commit
  [`07a4a5c`](https://github.com/aigengame/aseprite-automation/commit/07a4a5c0afd40f1def5b38297bf32d8605b8f390)
  adds the literal
  [`SELECTION_HANDLERS`](https://github.com/aigengame/aseprite-automation/blob/3e6e5ed8d03efae4bf876e70554dab9314ca9967/tests/runtime/test_unit_kernel_resources.py#L15).
- **Each guard fails on its own mutant.** In #308, a mutant that leaves `frame duplicate`
  out of `ELIGIBLE_OPERATIONS` in `plan.py` fails only
  [`test_rule_table_covers_each_plan_eligible_operation`](https://github.com/aigengame/aseprite-automation/blob/6cc8989246f0354b487003a44ddefba62ab10cfd/tests/plan/test_e2e_plan_rules.py#L481).
  The refusal guard, the family guard and the Cel rejection caller guard each fail on
  their own mutant.

### 3.9 A test repeated a claim that another test at the same tier held

- **Deleted rows of #281.** #305 row 9 deleted an eraser e2e test: the `mirror_eraser`
  mutant passed it, and the holder fails 29 cases. #305 row 2 deleted an e2e test whose
  measured failure was the declared-rectangle check, which another test asserts.
- **Assertion that the helper already made.** The hybrid probe asserted
  `pixel_correspondence`. Mutant M9 failed both the base and the changed test through the
  own raise of `build_probe`. So the assertion line never decided, and #303 deleted it.
- **Copies of a table row.** After #308 added the Plan rule table, the R1 mutant that
  doubles `affected_cels` fails `R1[cel set]`, and the trimmed Cel set test passes. Only
  the table holds the comparison now.
- **Two tiers, one claim each.** A fast test and an e2e test that each hold their own
  claim are not a repeat. The "Checked and kept" list of #281 is for such tests, and for
  other tests that the review checked and kept (section 4).

### 3.10 A shared rule was restated per command

- **Identity rules.** Per-command tests did not find that `layer add`, `sprite flatten`,
  `sprite resize` and `sprite crop` can lose the Source/Target identity rules. The
  destination table fails 3 and 9 rows under those mutants (section 2.1).
- **`export gif` destination.** The table found that `export gif` checked its destination
  after native work. #286 moved the check before the first Kernel invocation.
- **Filter Palette rule.** #304 replaced the per-Filter Palette rows with one table and
  [`test_filter_tables_name_every_operation_filter`](https://github.com/aigengame/aseprite-automation/blob/8032893f6624cf295ec027f0420cb6c5b1dc8fbf/tests/filter/test_integration_filter_correspondence.py).
  A mutant that removes `palette_before == palette_after` from the application check
  passed 582 fast Filter tests. At the head it fails the brightness-contrast and
  hue-saturation rows: the review had not named these two Filters, but the same gap
  applied to them.
- **Plan rules.** #308 replaced per-command Plan tests with the rules R1 to R4 in
  `tests/plan/test_e2e_plan_rules.py` and R5 in
  `tests/cel/test_unit_rejection_consumers.py`. The R3 mutant that drops the
  `persisted != commit_required` check fails 9 `unverified_save` rows; the R4 mutant that
  saves to the Source on error fails 16 rows.

### 3.11 Tests copied the invocation steps

- **Private helpers.** Section 1 gives the counts. The 44 CLI helpers differed in which
  `aseprite` value wins: the environment value in 13, the request in 4. The 35 runners
  each found the GUI resource in their own way.
  [#287](https://github.com/aigengame/aseprite-automation/pull/287) added
  `tests/native_invocation.py`, and #289 to #293, #295 and #296 moved the copies to it.
- **Time limits.** Three tests ran their Lua fixture with their own subprocess timeout:
  45 s, 60 s and 120 s. Most other fixture calls had none.
  [#298](https://github.com/aigengame/aseprite-automation/pull/298) gave `run_lua` one
  deadline of 120 s; the fast test
  [`test_run_lua_stops_a_fixture_at_the_deadline`](https://github.com/aigengame/aseprite-automation/blob/0525b35624f10fa4a2ba3b598baafaa4e41a6c16/tests/contracts/test_integration_native_invocation.py#L140)
  failed with "DID NOT RAISE" after 30 s before the change.
- **Copied observers.** #297 and #300 moved two observer scripts that repeated the frame
  of `tests/fixtures/observe_cli.py`. Then that file is the only script in `tests/` that
  runs the CLI entry point with replaced adapters.
- **Copied request builder.** The #308 review found that a private `_plan` repeated
  `plan_request`. The PR extended `plan_request` instead.

### 3.12 Tests ran in a slower tier than their subject needed

- **Kernel-free e2e cases.** About 130 e2e cases in #281 Part A did not need the Kernel.
  #288 moved or deleted them, for example the Cel int16 bounds cases, which the request
  model refuses before the probe. One moved case is now the only guard of symlink
  resolution: a mutant that removes `resolve(strict=True)` from discovery leaves every
  other fast test in `tests/runtime` and `tests/cli` passing.
- **Wrong tier in the name.** #305 row 4 renamed `unit` files to `integration`, because
  their tests start the `spa` CLI (43 ids).

### 3.13 A replacement or a deletion lost an assertion

- **Diagnostics.** The deleted `script run` timeout cases asserted
  `diagnostics.exit_status is None`. Their replacement rows in #283 did not. A reviewer
  showed that a row accepted `exit_status = 7`. Commit `4990e79` asserts the null exit
  status in each row; with status 7, all 701 rule rows fail.
- **Files after the CLI call.** In #285, the identity rows checked the files only before
  the CLI call; the deleted Paint tests checked the Source after the call. Commit
  [`e21e5a4`](https://github.com/aigengame/aseprite-automation/commit/e21e5a4839409c059f7f26b2cd8fbede68c6d576)
  checks the files again after the call, and the Source-write mutant now fails the 3
  `paint apply` rows. The same commit validates the failure envelope of the `plan run`
  existing-Target row.
- **Destination and discard count.** #302 deleted two raster preparation tests that the
  preparation rows hold. The rows did not assert the destination path and the exact
  discard count, so the PR added both for all callers.
- **Restored tests.** #308 compared the deleted Plan tests assertion by assertion. No row
  held the typed refusal after a mutating Step: R4 uses a Kernel failure, and R2 starts
  with a read Step. The PR restored those tests. A mutant that saves on a typed refusal in
  `plan_run.lua` fails the restored tests and passes each R2 and R4 row.

### 3.14 A name, docstring or comment claimed more than the test checked

- **Rule table docstring.** The `command_rules.py` docstring said that every Kernel port
  raises `PortReached`, but the `discovering` mode used the installed
  `invoke_kernel_direct` (#284 review, P3).
- **Destination caption.** The caption said that each row fails when the refusal changes
  a file in its directory. The `in_place_without_overwrite` rows do not check the
  directory (#288 review, P3; commit `c26c93e`).
- **"Independent native" oracles.** The `test_e2e_invert_outline.py` docstring said that
  its tests were compared with independent native command invocations, but 10 of its 19
  tests ran no native oracle script. At the #304 head, the docstring names the 9 oracle
  tests, the 4 refusal tests and the 4 witness tests of the 17 that remain.
- **"Removed".** The observer docstring and `docs/testing.md` said that the
  `staged_path` seam records whether discard removed the staged file. The fault puts the
  staged path below a regular file, so the observation shows only that the file is absent
  after discard (#301 review, P3).
- **"Each directory is a Python package".** `docs/testing.md` said so, but `tests/export`
  and `tests/delivery` had no `__init__.py`. #303 added them.
- **A wrong cause in a comment.** The Tile save failure test gave a wrong cause. Native
  `Sprite:saveAs` returns true even when it cannot write the file, so the Kernel finds the
  failure when it reopens the staged Sprite. #307 corrected the comment, and the test
  asserts that reason.

## 4. Checked and kept

The reviews checked these tests and kept them. The list stops a later review from
reporting them again without new evidence.

- **An expected value from the code that a literal test guards.** The `x-cli-flags`
  expectations in the schema and projection unit tests come from `cli_flags`. A flag
  rename mutant fails the integration tests that use a literal `--aseprite`, so the claim
  has a test that can fail.
- **A probe test in the e2e tier.** The Convolution `info` test asserts native probe
  observations, so the e2e tier is correct.
- **A process check.** The MCP process ownership check `returncode not in (None, 0)` is
  correct, because the sleeping CLI exits 0.
- **Native baselines.** The native Lua baselines call `app.command.*`. The Despeckle
  median oracle is independent.
- **Fault fixtures.** In the Filter state e2e test, each fault fixture records the native
  effect before it raises.
- **Rows that failed under their mutants.** The hue `wrong_adjustment` and `wrong_alpha`
  rows, the replace-color tolerance row and the Despeckle `tiled_mode` row.
- **Kept in e2e.** The 82 cases of the "Kept in e2e" list of #281 pass on the stand-in
  with no Kernel call. Their claim is the runtime probe, a native state restore, a native
  fact, or caller-owned Lua. They need a real Aseprite, so they stay.

## 5. Transferable lessons

1. **Ask how the test can fail before you ask what it covers.** Most cases in section 3
   were found when a mutant, a stand-in run or a reviewer's control ran the test against
   a wrong subject.
2. **Run the mutant against the old test too.** A mutant that fails only the changed
   test is evidence. A mutant that fails both, or neither, is not.
3. **Read the reason of each failure.** An expected failure can come from argument
   parsing, the schema, another limit, a launch failure or the runtime probe.
4. **Give the closed sets a guard, and test the guard.** Four of the guards in this
   refactor passed their first review and failed a reviewer's control.
5. **Make the deletion as careful as the addition.** Four PRs lost an assertion when they
   replaced or deleted a test, and each loss was found by an assertion-by-assertion
   comparison or a reviewer's control.
6. **Keep the cases out of the standard.** The standard states the principle; this page
   keeps the evidence. A test name in the standard becomes false when the test moves.

## Case Sources and Review Scope

- Records: issues #279, #280, #281, #282, #294, #297 and #300, read on 2026-10-23.
- Pull requests and merge commits:
  [#283](https://github.com/aigengame/aseprite-automation/pull/283) `ef1920d`,
  [#284](https://github.com/aigengame/aseprite-automation/pull/284) `ba804ff`,
  [#285](https://github.com/aigengame/aseprite-automation/pull/285) `065ab2c`,
  [#286](https://github.com/aigengame/aseprite-automation/pull/286) `cca13c7`,
  [#287](https://github.com/aigengame/aseprite-automation/pull/287) `ad520bf`,
  [#288](https://github.com/aigengame/aseprite-automation/pull/288) `f1ee2f7`,
  [#289](https://github.com/aigengame/aseprite-automation/pull/289) `a45365a`,
  [#290](https://github.com/aigengame/aseprite-automation/pull/290) `b9e7c45`,
  [#291](https://github.com/aigengame/aseprite-automation/pull/291) `22fe463`,
  [#292](https://github.com/aigengame/aseprite-automation/pull/292) `6082c8b`,
  [#293](https://github.com/aigengame/aseprite-automation/pull/293) `e709ca7`,
  [#295](https://github.com/aigengame/aseprite-automation/pull/295) `8ed96fc`,
  [#296](https://github.com/aigengame/aseprite-automation/pull/296) `6967a8a`,
  [#298](https://github.com/aigengame/aseprite-automation/pull/298) `0525b35`,
  [#299](https://github.com/aigengame/aseprite-automation/pull/299) `c67e8a5`,
  [#301](https://github.com/aigengame/aseprite-automation/pull/301) `091b2f4`,
  [#302](https://github.com/aigengame/aseprite-automation/pull/302) `dd9bbf6`,
  [#303](https://github.com/aigengame/aseprite-automation/pull/303) `3e6e5ed`,
  [#304](https://github.com/aigengame/aseprite-automation/pull/304) `8032893`,
  [#305](https://github.com/aigengame/aseprite-automation/pull/305) `66365d3`,
  [#306](https://github.com/aigengame/aseprite-automation/pull/306) `b6f3cff`,
  [#307](https://github.com/aigengame/aseprite-automation/pull/307) `159b5dd`,
  [#308](https://github.com/aigengame/aseprite-automation/pull/308) `6cc8989`.
- The numbers come from the PR descriptions and their review threads. This page did not
  run them again, except the stand-in check of section 2.2.
- Mutable issues describe the scope. The PR descriptions, the review threads and the
  frozen source at the cited commits describe the behavior.
