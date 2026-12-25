# Changelog

## 2026-12-25 - Clear Prose in German

GPT-6.2 Sol now reads a German example chosen for it before writing
a new explanatory article or personal essay. For articles, it also
checks whether you could follow the explanation if someone read it
to you. If the usual rhythm check finds nothing, Sol can take a
second look at six sentences in a row that are much the same length.

## 2026-12-23 - Claude, Code and Workflow

The Claude adviser now defaults to Opus 5.6. Scoville Code checks repeated
work and peak memory across models. In the Codex Mainloop edition, Workflow
explains how to correct a mismatch between the active model or reasoning
effort and your settings.

## 2026-12-23 - How Clear Prose checks sentence rhythm

For new explanatory articles and personal essays in several paragraphs,
Clear Prose uses shorter instructions. In German, it reads a longer
example and suggests how to explain each step in everyday words. In
English, it starts from your brief without an example.

A local script for Python 3.11 or later checks sentence lengths. If it
flags a passage, the agent tries a second version and compares both in
context. It checks the facts and keeps the original if the change makes
the explanation harder to follow or changes your voice.

## 2026-12-22 - Clear Prose

Clear Prose has new suggestions for sentence rhythm in German and
English. When you ask for a shorter version, the reader still needs to
know what has to happen before they can act. The Clear Prose README
shows how to compare both versions and ask for an independent reading.

## 2026-12-15 - Choosing the right edition

The README explains which Skills come with each edition, how to install
them together and how to continue work in another session.

## 2026-12-01 - Clear Prose: the chat rules for your global instructions

The Clear Prose README has a request that adds a short block with the rules for chat answers to the global `CLAUDE.md` or `AGENTS.md`.

## 2026-12-01 - Every README checked against Clear Prose

Eight agents checked the README of the suite and of every member, and their development notes, against the rules of Scoville Clear Prose, each on its own. The sentences that made a reader go back are rewritten. The catalog entry for Ask in the general suite README now says what Ask does.

## 2026-12-01 - Clear Prose: images get a rule of their own

Clear Prose treats an image in place of a plain statement apart from a thing that acts like a person, following Anthropic's note on mannered prose, and the model reads its text once more for both before it answers.

## 2026-11-30 - Each fact once in three READMEs

The READMEs of Ask, UI and Workflow each repeated a fact from the introduction further down. Each now states it once.

## 2026-11-30 - Clear Prose in two parts, shorter descriptions, clearer public texts

- Clear Prose: the part that loads in every session is about a third shorter and covers the model's own answers and reports. The rules for texts and revisions are in a second file that loads only for a text. GPT-6.2 Astra is measured and loads the Skill on its own. The Clear Prose README has the numbers.
- Every Skill: the description has at most 240 characters. Codex shows a model only about the first 246, and what stood behind them did not count when the model decided whether to open the Skill. Neighbouring Skills and longer exclusions moved into the Skill text.
- READMEs, development notes and recent changelog entries: I had them checked twice against Clear Prose and rewrote the sentences that made a reader go back. The READMEs of Code and UI state their latest measurement.
- The writing rules name GPT-6.1 Sol and later as a target.
- Changelog entries since 20 November use full stops where they had semicolons.

## 2026-11-30 - Clear Prose joins the suite

Clear Prose is a new Skill in both suites. It tells Claude Opus 5.5, Claude Fable 5.2 and GPT-6 models to write German and English text that you follow on the first reading, and it is also available on its own as `scoville-clear-prose`.

## 2026-11-25 - Skillwriter README without the test result

I took the test result out of the Skillwriter README again. Its one test showed no difference with and without the Skill, which tells a reader nothing.

## 2026-11-24 - Test results name both models

The READMEs of Code, Plan, UI, Handoff and Skillwriter state their test result in one sentence for Claude Opus 5.5 and Sol. The Code README had named only Opus since yesterday.

## 2026-11-23 - Shorter READMEs

I rewrote the READMEs of the suite and of every Skill. Each one now says what the Skill does, how to call it, what it needs and where it stops, and leaves out how the suite is built. The suite README lists the Skills in a table and links to their READMEs. The Skills themselves are unchanged.

The requirements name `gpt-6.2-sol` instead of `gpt-6.1-sol`.

## 2026-11-23 - Validator diagnostics after a follow-up review

I had `gpt-6.2-astra` read the corrections of the entry below against the passages they belong to. It found fifteen of the nineteen review findings resolved and four resolved in part. These changes follow from those four. None was tested with a model.

- Plan: After a duplicate Work Item ID the validator now names the next free ID itself and says that the marked line is the second occurrence in the file, not necessarily the newer item. The advice of the entry below left the calculation to the agent and could be read as pointing at the older item.
- Plan: A Goal that holds only `[]` is rejected like an empty one. The earlier advice for an empty Goal had recommended that marker, and a Plan saved that way passed the check without a Goal.

Statements in the entries below said more than was shown, and I corrected them. The three uses removed from the rule against unrequested safeguards came from sessions in the measuring runs, not from the tasks.

## 2026-11-23 - Corrections after a full review

I had `gpt-6.2-astra` review every Skill source and all changes since 2026-11-14. These corrections follow from its report. Unless an item says so, none was tested with a model.

- Plan: The sentence that keeps conditions on the working process out of Goal and Non-goals no longer names examples. The two it named, when work may start and what a session may touch, were the conditions of the test task, so the run after the change showed little. One run with `gpt-6.2-sol` on the sentence without examples created a first Plan from the same request: the result limit stands in Goal, the exclusion in Non-goals, "do not implement yet" appears nowhere, and the limit on what to access stands in the Instructions of both items. That is one run. It fits the sentence and does not prove it.
- Plan: After a duplicate Work Item ID the validator advised running the next-ID helper, which stops on the same duplicate. It now says to take the ID one above the highest in the Plan. For an empty Goal one helper message advised `[]` while the validator says that Goal needs authored content. Both now say the latter. A Decision is deleted only when no kept Decision names it in `superseded_by`. Before, deleting it left the kept Decision without the link the validator requires.
- Code and UI: The rule against safeguards for a use nobody described no longer lists three such uses: a second writer at the same moment, a second open window, another process on the same data. They came from the runs that measured the rule, where sessions had assumed such uses unasked. The tasks did not name them. The rule still says that such a use is a question for the user, named in the report, and neither a mechanism to build nor a defect to report. Its effect was measured with the list and not again without it.
- UI: The WordPress table listed a group of controls without `<fieldset>` and `<legend>` as a defect, although the accessibility base also accepts a group component that carries the group's name. A requested check of translation loading now asserts one translated string from each source the page ships, PHP and each registered script handle. Before, it required a React string even on a page without script.
- Handoff: The sentence on handing off a stopped Scoville Workflow now ships only in the Codex suite, the one edition that contains Workflow.
- Skillwriter: "Preserve the intention" repeated the list of what a revision preserves from the shared writing rules. It now names only what it adds: the intended outcome, the activation boundaries, and that a preserved property changes only when the user explicitly asks.
- Every Skill except Skillwriter: The size checker names the process ID when a capture was interrupted and its cleanup is unconfirmed, as it already did after a timeout. The delivery reference now says what that ID is for: resolve the state of that process before a rerun.

Two statements in the entries of 2026-11-21 said more than was shown, and I corrected them: the size checker entry said "All Skills", although Skillwriter ships no checker, and a heading named Workflow in the edition that does not contain it.

## 2026-11-21 - A new Plan keeps working conditions out of its Goal

- Plan: Goal and Non-goals describe the result. A condition on the working process, such as when work may start or what a session may touch, is neither. Where it binds later work it goes into the item's Instructions. In a test run a model had written "do not implement yet" and a limit on that session into Goal and Non-goals of a new Plan. One run with `gpt-6.2-sol` after the change created a first Plan from a request that named a result limit, an exclusion and the same two working conditions: the limit stands in Goal, the exclusion in Non-goals, and the working conditions appear nowhere in the Plan. The defect had appeared in one run, so one clean run fits the sentence and does not prove it.
- Plan: The progress reference asked for the selector's position mode first when the recorded facts disagree. But that disagreement only shows after the direct read of the Work Item, and position mode was meant to come before that read. It now asks for position mode when the Work Item ID is unknown or a recorded return matters, and after the direct read when the facts disagree.

Two runs in Codex with `gpt-6.2-sol` covered everyday maintenance: adding a Work Item ahead of an existing one with a Decision, and creating the first Plan in a project without a profile. Both left a valid profile and touched no code.

## 2026-11-21 - Helpers work in a Windows sandbox, reports name edited tests and the missing accessibility level

- Every Skill except Skillwriter: The size checker gives a complete file its final name by rename on Windows. Codex's Windows sandbox refuses hard links in the project and in a temporary folder a helper creates, so saving a complete output as a file failed there. On Windows, a rename fails when the target name already exists, just as creating the hard link does elsewhere. I checked it inside that sandbox: the file is saved, and a second file under the same name is refused.
- Code and UI: Naming an edit to an existing check or test, with its reason, is now a sentence of its own. It stood at the end of the sentence that says when such a test may change, and in two runs in Codex one model made an existing test stricter without naming the edit. In two later runs on the same tasks the model edited no existing test, so the new sentence is not shown to work.
- UI: The statement that no accessibility level is recorded and the work was held to the accessibility base now stands in the report section. Where it stood before, one model left it out of a review and of an implementation report. After the move it appeared in the review and was still missing from the implementation report, one run each.

## 2026-11-21 - gpt-6.2 in defaults and examples

- Plan: the `[execute: ...]` example in the authoring reference names `gpt-6.2-sol`.

## 2026-11-21 - Fewer unrequested demands in reviews, existing files and checks stay intact

I measured UI on real review and implementation cases from two of my projects, in workspaces without project rules or documentation, and ran small targeted tests of Handoff and of the changes below.

- UI: the points in its references say what must not fail instead of what to add, and an addition needs the request, a project rule, the product record or a rule the changed element would otherwise break. With the Skill one model had asked for about twice as many additions nobody requested. After the change it asked for 18 in 27 reviews instead of 26 to 29, against 13 without the Skill. Both models still found two to three more of 22 known defects than without it.
- Code and UI: Every byte outside what the complete result needs stays as it was, line endings and encoding included. To look at or test the state before a change, the agent uses a copy, such as the project copied with the change reversed or the output of `git show` saved in a temporary folder, and does not stash, reset, check out or restore files in the working tree. A project check or test that passed before the change still passes after it. It is changed or removed only where the request changes or removes the guarantee it tests, or to keep testing that guarantee another way, and the report names the edit and its reason. In my tests one model converted whole files from LF to CRLF, through `git stash` under `core.autocrlf=true` and through scripts that rewrote files, and `git diff` hid it. Another replaced an assertion of a project check to fit its own change without reporting it. A first wording that only named the cause changed neither. With a wording that names what to do, neither happened again in one run per model with UI on the case where both had happened. In six runs with Code on a small project no file was converted, and one model rewrote an existing test without naming the edit.
- UI: where a label gets its meaning only from the question of its group, the accessibility base makes that question the group's name. A new component goes into the layer that holds the project's own components of that kind.
- Handoff: when the same request also asks for work, the reply reports that work first and then gives the fenced prompt.
- Plan: the progress reference states the length limit for Evidence that the validator applies.

In implementation, UI reduces spacing deviations and unrequested additions, but neither model avoided the original defect more often with it: most of those defects could not be derived from the request and the repository alone. The component rule showed no effect in one run per model. Its current wording, the base addition, the reference changes made after the review measurement and the size check of a Handoff reply are not tested with models.

## 2026-11-20 - Lean Plan

Plan is the Skill I use most, so I cut it down to everyday work: create a Plan, resume after an interruption, finish a Step, record a Decision, validate. Rare operations such as cleanup, cancellation, deletion or switching Plans sit in one maintenance reference, and the selector and validator now explain their own output instead of the instructions repeating it. Retired record formats are no longer described. Old Plans still validate.

## 2026-11-20 - Python is required

Every Skill of the suite now requires Python 3.11+ for its bundled helpers, and the manual no-Python routes of the general edition are gone with their reference files. Without a suitable Python, or after a helper error, the affected operation stops and reports the cause. I removed the manual routes because a host without Python is rare, an agent following a prose copy of a helper makes mistakes the program does not, and every copy was one more wording of the same rules to keep in step.

## 2026-11-20 - One wording per rule, one clear structure

Every rule in the Skills now stands once and holds for whoever writes and whoever reviews. Review sections point to the rules instead of restating them, and a reviewer loads the Skills itself. The Skills are reordered so that each heading says what it holds. UI sets accessibility as a small base plus WCAG AA for frontend or backend where the project requires it, prepares every string in WordPress plugins and themes for translation, and has one report format for findings. Model tests of this state are still running.

## 2026-11-19 - Code reviews and Skill revisions

Code reviews count the work across calls and record the defects they find. Project Context Cleanup asks where to write when a named target is missing. Skillwriter saves the original instructions before revising them. Plan groups the rules for new work and Decisions, and Setup puts everyday commands before migration. UI now checks whether each addition serves the task.

## 2026-11-18 - Short rules, stated once

- Code: five rules led by repeated work and unneeded complexity; compatibility is the user's decision; one general independent review when Code runs alone.
- All Skills: rules repeated in checks, reviews and references are removed; a final check points to what the Skill requires.
- Not tested with models yet.

## 2026-11-14 - Decisions within the request and regression checks

- Code and shared review rules: use the request and project decisions before asking; decide routine implementation details within the agreed scope.
- Code: an explicit contract change supplies its own authority. Keep other guarantees, and do not treat a known violation as resolved by reporting it.
- Handoff: preserve unrelated work while allowing the next session to correct or replace unfinished work within the task.
- Evaluation: distinguish failed calls from task results, record exact Skill versions and inspect individual regressions. Confirmed severe or reproducible regressions block publication even when other results improve.
- Keep the test policy from ADR-0231. Model effectiveness of these changes remains unverified.

## 2026-11-14 - Goodhart corrections

- Fix the findings of a review of all Skills for rules where the process had become the goal and for sentences a model could misread.
- Remove examples from the Skill texts that repeated our own test tasks, among them a loop example, a WordPress question with its answer and three earlier replacements that were still too close.
- Plan: do small added work directly instead of queueing it as a Work Item (ADR-0232).
- UI: a code review reads the source and renders nothing (ADR-0233); implementing no longer starts the interface or WordPress.
- Workflow: with one Step, the passing Step review is the closure review (ADR-0234).
- Code: guard test by reachability, fail-first on the assertion, and a report that names the proving test.
- Evaluation rules: a pass from a scorer that only matches answer text shows the wording, not the behavior.
- The report for PLAN-0066 now states what its second measurement series does not show.

## 2026-11-13 - Review corrections

- `release_suite.py publish` checks the commit itself before pushing, so a commit hook cannot add content; pushes only main, without tags; and records the local commit also when the remote cannot be read.
- Cleanup: keep a circumstance that will end, such as a pending fix or a deadline, out of a rule.
- Code review: name an unneeded abstraction by what it is for, a second variant nobody asked for, not by a list of forms.
- `release_suite.py publish` commits only the exact tree prepare staged, refuses when the shared source moved, checks the push addresses of every target before the first commit, and continues after a failed push when run again.
- Code: ask for a test that fails first only for a bug fix and for behavior whose failure is costly, such as money, permissions, data loss or security. Other new behavior gets a test that is read against the request; a refactoring keeps the existing tests green before and after, and a change without runtime behavior gets the fitting source, type, lint or build check instead of a test.
- Code: report only what applies: reused code, added guards with their real case, the proving test. No line per function and no label on every statement.
- UI: when implementing, treat the interaction rules as requirements on the code. Operating a flow in a running interface, comparing computed styles and measuring contrast in the actual theme belong to a requested review, audit or check.
- UI: WordPress: a targeted audit walks only the checklist rows of the named concern; a whole-page audit walks all.
- Code and UI: ask for the thing instead of a sentence about it: start from the simplest approach, find where a guarded case comes from, describe a new control as the code stands.
- Replace rule examples that came from our own test tasks with examples from other domains.

## 2026-11-12 - Concrete instructions and release command

- Add `release_suite.py`: `prepare` builds, checks, exports and stages every target, `publish` commits, pushes and verifies them after approval.
- Rewrite every Skill instruction and shared rule as a trigger, an action and a result the agent can check itself, and remove statements that reach the same reader twice.
- Code: replace the mode table and general advice with 16 steps for maintainable changes: reuse what the project has, keep one path, use other modules through their public interface, keep one source for each fact, read every loop for work repeated per item, and size safeguards, structure and tests to the request. The loop check is a reading check; it asks for no timing or profiling.
- Code: require the test that proves a change to fail without it, to sit where the changed rule lives and to run in the project's own test command. The report names that test; "all tests pass" does not count when it was not among them.
- Code: end every change with a check of the diff against the steps and a short proof in the report: what was reused, which guard covers which real case, which test ran.
- Code: add a review table to the code quality reference that looks for the same defects in someone else's change, with a list of what is not a defect. Each defect is its own finding.
- Code: lay out a new project by responsibility, with a README that says in one line per module what lives where.
- Code: activate for building a new tool or project and for adding a feature.
- UI: add a source checklist for classic WordPress plugin pages: page frame, Settings API, labels, Notices, buttons, where styles load and what they select, widths, status beyond color and translatable strings.
- UI: name the host mechanism to recommend for surfaces a plugin does not own, such as a Block Editor panel, a metabox or a Dashboard widget, instead of withholding advice.
- UI: in a review, take the list of added sizes and values from the added lines of the diff, so that none is skipped. For a plugin-owned WordPress page, read the adapter before the first edit or finding.
## 2026-11-11 - Size check for placed components and tested models

- UI: check the size of every component a change places, including one left at its default, against the neighbors it has to match, and report each new control with the control it copies.
- UI: correct a layout defect the source explains from the source. On Classic WordPress pages, write changes from the documented Core declarations and report the distance as unverified; reviews and requested checks measure it.
- Name the tested models and the minimum reasoning effort in the READMEs.
- Run model tests for releases with `gpt-6.1-sol` at medium reasoning effort instead of low.

## 2026-11-10 - Leaner instructions and Plan validator fixes

- Fix two Plan validator errors: cancelled or done work depending on cancelled work, and a missing `docs/decisions` directory after a fresh clone.
- Link the shared writing, machine-data, shell, output-delivery and Python references directly from SKILL.md, each with its reading condition, instead of chained read-first rules.
- Shorten the shared rules: drop permission disclaimers that have no recorded incident and state scope and reason for the stop rules that remain.
- Reduce output delivery to when the checker is needed, its three calls and how to read a result. Every capture failure now names its next step in the helper's `instruction` field.
- Add short illustrated examples to Code and contents lists to references over 100 lines; link every reference directly from its SKILL.md.
- Add the Fable 5.2 prompting findings to Skillwriter and correct its source list.
- Record requested Plan work that conflicts with Goal, Non-goals or a Decision as a todo item naming the open choice, instead of asking before writing.
- Name diagnosis of failing tests, builds and commands in the Code description so the Skill activates for them.
- Add always-loaded UI rules for spacing, size and alignment, worked from the outside in: take sizes from the nearest existing control or row, fit reused components to their place, count each source of space once and check every added value against the project's existing ones.
- Use an existing framework component, class or token where the project has one; a hand-written copy is a defect.
- Apply the UI rules while writing the code without rendering every change. Reviews, audits and requested checks measure the render.
- Trigger UI references by kind of task and start UI work by reading them.
## 2026-10-30 - Source reading and UTF-8 diagnostics

- Clarify source reading, producer-owned authoring references and dependent UTF-8 stops.
- Preserve complete captures and child status without encoding guesses or repeated producers.
- Select development checks by affected behavior instead of repeating the full suite for record-only changes.

## 2026-10-30 - Capture and diagnostic follow-up

- Preserve complete command captures without guessing a token budget. Catch POSIX SIGHUP and retain the original error when publication also fails.
- Load Code quality before recommending implementations. Give precise Step and batch-date repair guidance.
## 2026-10-30 - Shared criteria and focused helper fixes

- Use the same Code quality criteria during design and acceptance. Keep roles, independent scope and output contracts distinct.
- Preserve complete captures on publication failure, handle controlled interruptions and distinguish child status from capture failure.
- Align Plan format consumers, selection boundaries and compact actionable diagnostics without adding a parser framework or snapshot guarantee.
- Describe development through ideas, tests, real project analysis and refinement. Keep standalone siblings optional.
## 2026-10-29 - Packaged Skill review fixes

- Align Plan section boundaries and actionable diagnostics; retain nested Goal headings and reject incomplete ID inventories.
- Preserve original capture bytes on encoding failure, supply EOF on stdin and support explicit bounded execution without automatic retries. Keep unresolved process cleanup visible.
- Distinguish needed source contracts from machine reports, and align General fallbacks with their helper behavior.
- Preserve user decisions at equal-authority rule conflicts and stop unsupported repair repetition without a fixed attempt count.
- Detect document overflow against usable client width while retaining local data scrolling.
- Record targeted gpt-6.1-sol/low receiver cases, the final six-job runtime matrix and explicit native POSIX/Claude evidence limits.

## 2026-10-29 - Private source boundaries

- Remove obsolete development reports and their dangling links; retain current Skills, helpers, tests and build sources.
- Check public export paths and contents against the private protected-name list.
- Correct Plan compatibility metadata without implying unperformed host tests.

## 2026-10-29 - Follow-up corrections

- Restore early shared-rule routes, explicit review correctness and conditional Skill Creator/validation loading.
- Correct profile evidence wording, preserve the manual user settings route and document authorized Decision revisions.
- Publish follow-up Plans and linked records only after explicit approval; keep historical harness material out of public source exports.
- Count executed tests separately from skips, check native capture at its actual owner and normalize shared text provenance without changing binary artifact identity.

## 2026-10-29

- Shorten shared and Skill instructions while preserving task authority, required text, fixed schemas and honest completion reports.
- Load machine-data evaluation, Python discovery and output-helper policy for the operations that need them. Keep complete semantic checks, embedded-data handling and original captures for one-time effects.
- Focus Code and UI reviews on affected behavior, maintainability and avoidable repeated work. Continue repairs only with a supported next diagnosis, and keep source, visual and interaction evidence distinct.
- Preserve known project intent in Plan and limit new-plan ADR maintenance to relevant records with the required deletion authority. Keep ordinary continuation separate from cleanup.
- Use existing approval for concrete Skillwriter and project-rule edits while preserving read-only reviews, Handoff contracts and unrelated records.
- Simplify manifest file mappings, source snapshots and build checks while retaining package inventory, source hashes, helper policies and profile boundaries.
- Normalize snapshot text before copying and hashing so Git source exports retain valid receipts; preserve binary files unchanged.
- Document controlled `gpt-6.1-sol` / `low` cases across all six General Skills separately from host compatibility. These results establish neither general reliability nor current Claude behavior.
## 2026-10-28 - Review corrections

- Load Skillwriter's shared criteria in review mode and clarify Plan execution terminology without changing record contracts.
## 2026-10-28

- Add Scoville Skillwriter as a public standalone Skill and Suite member, with one shared instruction-design source for agent-facing prompts.
- Target current frontier models and use gpt-6.1-sol with low reasoning for model tests; keep historical evidence separate from new results.
- Clarify authoring, maintenance, ownership and output rules without changing fixed result schemas or helper interfaces.
- Keep outcome-based Acceptance rules available in standalone and suite Code packages.

- Assess algorithmic costs within reachable input bounds; correct an unsupported complexity claim without demanding an unnecessary algorithm change.

- Count failures observed during normal supported use, normal-use failures and reachable attack paths as credible; treat other injected faults, constructed interleavings and worst-case inputs only as possible failures, not as a reason for new safeguards. Prefer narrowing a claim or removing the risky state, remove replaced paths in the same change, and require reproduction or a trace through normal supported use or a reachable attack path before fixing audit or review findings.
- Count an unnecessary mechanism with added state, work or maintenance as a concrete review defect.
- Keep Acceptance free of restated guarantees the work cannot plausibly break, and require a separate requirement before forbidding removal of an existing mechanism.



## 2026-10-27

- Require code reviews to inspect simplicity, maintainability, foreseeable extension and clarity for later agents. Trace loops, recursion and scanning calls for avoidable nonlinear repeated work without requiring benchmarks.
- Apply the same static review to UI construction, updates and the final source diff.

## 2026-10-20

- Keep required text complete when choosing how to read it. File size and metadata remain optional, and completed reads need no verification reread.
- Ground defect claims in requested behavior or an independent contract. Reuse valid evidence, check meaningful preconditions and update superseded result summaries.
- Separate source, geometry, visual and interaction evidence. Load the geometry reference before measuring and compare selected relationships in code before display.

## 2026-10-19

- Write reports as compact lists of checked scope, results and relevant gaps. Group equivalent outcomes and refer to existing evidence instead of retelling the run.
- Apply one shared evidence rule in user and agent exchanges: defend supported conclusions, correct demonstrated errors, and respect user decisions without treating them as factual proof.
- Fit reused pathways and review requirements to the requested operation while preserving shared guarantees.
- Defend supported technical findings with decisive facts and revise them for a demonstrated correction, rather than pressure to agree.

## 2026-10-18

- Request only the scope the next decision needs. Reuse known results and narrow direct tool requests before display when code preprocessing is unavailable.

## 2026-10-17

- Source exports update the native-context regression checks for Codex. Installed general-host Skills are unchanged.
- Reuse successful Actions evidence for unchanged Python. Non-Python changes retain local checks and package verification.

## 2026-10-15

- Reuse applicable Decisions before adding new ones. Explicit maintenance can consolidate equivalent Decisions and retire proved temporary conditions and irrelevant links while preserving live constraints and historical review limits.
- Process complete reports in code, including saved captures and failures. Load the rules before data, preserve required original text, and keep parser errors from echoing stored state. Evaluate producer output before display, retain one-time results, and distinguish saved captures from missing output.

## 2026-10-14

- Compare nested report data in code and display only decisive results and necessary diagnostics, including structured state stored in text fields.
- Keep the original kind of work and full verification scope during Plan cleanup. Check all linked Decisions before marking their binding sections for compact delivery. Cleanup removes demonstrably irrelevant Decision links from unstarted items and adds none.


- Pass only self-contained binding sections of explicitly marked Decisions to fresh Workflow agents; preserve full unmarked sources and reuse context.
- Interpret actual report values through their documented meaning. Allow equivalent wording while preserving exact contracts and unresolved outcomes.
- Process machine reports through code before displaying results. Avoid redundant shared-rule reads and keep check reports focused on decisive evidence.
- Parse machine reports completely and display checked facts and all in-scope deviations. Reuse fully read shared rules across Skills without hiding required inputs.
- Recover a known Work Item directly; look up position when current records disagree or return directions matter.
- Accept zero for no helper spend cap, preserve positive caps and request settings, and keep provider limits and timeouts.

## 2026-10-13

- Separate progress updates from authoring. Explicit maintenance can shorten old Goals and Decisions while preserving the choice, binding conditions and required checks.
- Clarify WordPress ownership and version routing. Unknown runtimes require clarification, and older pins keep their tested fallback limits.
- Load detailed command capture and full-file delivery only when needed. Keep complete output, failure diagnostics and role permissions.

- Exclude internal audit records from public source exports.

- Validate ordinary generated and copied outputs proportionally, without
  routine full-content or hash comparisons.

- Keep saved oversized results out of Git status with `.scoville/temp/.gitignore`;
  existing ignore files and tracked files stay unchanged.
- Send oversized results as a file path only; recipients read the whole file
  without hash checks. Save composed text without a separate verification pass.
- Simplify shared writing rules and Plan editing guidance: direct selector
  commands, clearer instruction order and shorter Step repair rules.

## 2026-10-12

- Return complete command output directly when it fits; save only oversized
  captures. Verify supplied artifacts once and compare saved native Finals
  directly, avoiding repeated hash checks for unchanged text.

- Align Plan closure-correction wording with the required review cadence.
- Apply test-expectation criteria to affected existing assertions as well as new
  tests, preserving independent contracts and required guarantees.
- Keep tests open to equivalent implementations: justify internal-work bounds,
  verify measurements and preserve exact contractual guarantees.

- Write each Plan Step's own completion condition and checks; preserve them
  during repair and cleanup without adding unrequested requirements.

- Classify Plan profiles before proposal inventory, remove obsolete reading
  instructions and fix the UI authored-unit link.
- Keep declared private planning and test records out of public source exports.
- Let agents choose how to read required files completely; remove the reading
  helper and multipart protocol while preserving output capture and permissions.
- Make Plan transitions and relevant UI checks easier to follow with ordered
  steps and decision tables.
- Update the minimum-Python check after removing the reader; verify that its
  selected runtime tests exist before publication.

## 2026-10-10

- Load command capture and large-result delivery only when needed; preserve complete outputs and role permissions.
- Clarify Plan and Decision language: task language for new Plans, owning Plan language for related records.


- Align Plan group continuation with host compaction in the same assignment.
- Load Code cost/review and UI wording/layout/interaction/validation topics only when relevant; preserve their checks in dedicated references.
- Keep agent messages and internal commentary compact. Reference readable source text instead of copying it; preserve required facts and exact controls.
- Load the full reading procedure and host command guidance only when needed. Keep delivery permissions with their owning roles.
- Check all member, Shared and packaged runtime tests before each source commit.

## v2.4.16 - 2026-10-10

- Reuse runtime evidence for explicitly reviewed instruction changes while binding current package bytes and dependencies.

## v2.4.15 - 2026-10-10

- Reject direct Python script capture before execution with an actionable no-start diagnostic; preserve explicit interpreter calls and source reads.

## v2.4.14 - 2026-10-10

- Save temporary read captures only when the current role and phase permit that specific file. Keep takeover and complete-reading safeguards.
- Check exported Shared snapshots against canonical sources when present; keep isolated published builds self-contained.

## v2.4.13 - 2026-10-09

- Use exact search paths and keep filename patterns in rg's -g filters. Existing files, directories and regular expressions remain available.

## v2.4.12 - 2026-10-09

- Keep the verified Python interpreter and all required arguments when capturing a helper command. Small direct calls remain available.

## v2.4.11 - 2026-10-09

- Clarify the reader's two paths: Python runs the checker; documents and source files are read through `--file`. Keep the complete command when continuing or switching documents.

## v2.4.10 - 2026-10-09

- Reuse completed work and passing checks when their inputs and requirements are unchanged. A new Step, role or release phase alone is no reason to repeat them.
- Keep reader commands intact when moving between document parts or Skills. Limit guards to the requirements and failure risks they actually protect.

## v2.4.9 - 2026-10-09

- Use a complete reader command when continuing document reads, and an existing directory with a file filter when searching. Prefer direct shell commands for simple file inventories.

## v2.4.8 - 2026-10-09

- Preserve literal arguments and original failure status in generated reader commands. Restart complete reads at part 1 when a binding output limit changes, and redact secrets throughout handoff text.
- Check new Plan IDs immediately before creation and distinguish a plugin page category from its runtime and verified host ownership.

## v2.4.7 - 2026-10-08

- Make read and edit prerequisites explicit in ordered instructions. Create usable handoff snapshots after permitted recovery while keeping missing facts visible and dependent receiver actions blocked.

## v2.4.6 - 2026-10-08

- Follow shorter ordered instructions for document reads, Plan edits and code changes, with required context and safeguards kept in place.

## v2.4.5 - 2026-10-08

- Diagnose shortened output from the observed failing layer; a later shortened query does not prove that the original capture lost information.

## v2.4.4 - 2026-10-08

- Start only named .py files as Python programs and pass documents to the bundled reader. Helper instructions consistently require Python 3.11+.
- Preserve binding Acceptance conditions when remaining work changes owner. Make manual Plan inspection use exact records and the current profile.
- Clarify Skill routes and failure handling so checks and handoffs stay focused on the assigned outcome.

## v2.4.3 - 2026-10-08

- Read complete UTF-8 input in bounded parts and capture command output before display, including diagnostics and original failure status.
- Tie stateful checks to the actual application store and keep evidence focused on decisions.
- Preserve the manual helper route without Python.

## v2.4.2 - 2026-10-07

- Keep Acceptance focused on distinct required results and binding checks, without turning it into an implementation recipe or test catalog.
- Let explicit Maintenance shorten Outcome, Acceptance and Step wording in started and completed Plans while preserving every requirement, action and historical meaning.

## v2.4.1 - 2026-10-07

- Keep Instructions limited to current conditions beyond the Steps, and Evidence limited to useful results and required review occurrence. Clean old Plans through Maintenance without reconstructing history or retaining review transcripts.
- Check large inputs before reading them, preserve Python launcher arguments and show the real Plan position fields during recovery.
## v2.4.0 - 2026-10-07

- Keep development ahead of bookkeeping. Reuse decisive evidence and test observable results instead of freezing incidental wording in source files.
- Add read-only Plan ID and start-condition queries, with actionable errors and warnings for likely text-decoding damage.
- Preserve complete text through compaction or a hashed temporary file when it cannot fit the known output limit. Keep manual helper procedures available only without Python.
- Use the applicable project rule files on Codex and Claude Code without copying rules between hosts. Remove unused writing-depth settings.
- Keep long Project and Plan history menus scrollable and their last entries selectable in Plan Viewer 1.4.3.

## v2.3.6 - 2026-10-03

- Allow Context Cleanup with the tested Luna 6 Medium baseline instead of requiring a recommended frontier model.
- Report the required Plan context size when an output budget is too small.

## v2.3.5 - 2026-10-03

- Keep configuration and workarounds in the right place when building Skill READMEs. Preserve shared fragments needed by the suite so filtered exports build on their own.

## v2.3.4 - 2026-10-02

- Keep Code fixes and checks proportionate, and preserve task meaning across handoffs.
- Find open Plan decisions and read fenced examples correctly when resuming work.
- Strengthen rendered accessibility checks and preserve scope and safeguards when cleaning project rules.

## v2.3.3 - 2026-10-01

- Show Plan progress and the current point in a compact, collapsible overview in Plan Viewer 1.4.2. Keep detailed Steps in the point body.
- Clarify Code, Project Context Cleanup and UI decisions around local checks, project setup and rendered evidence while retaining task authorization.

## v2.3.2 - 2026-10-01

- Record the active Work Item and started Steps before delegated execution. Preserve completed Steps during review and continuation.
- Filter paused and cancelled Plan points directly in Plan Viewer 1.4.1.


## v2.3.1 - 2026-10-01

Known limit: a targeted Handoff test promoted a preference to a requirement.
Check that distinction when resuming from a generated prompt.

## v2.3.0 - 2026-10-01

- Add Project Context Cleanup for requested edits to project rules and index text, preserving their meaning and record ownership.
- Record Step progress and additional instructions in Plan. Select the written position without guessing unknown progress, and repair proven progress from Evidence and actual results.
- Ship Plan Viewer 1.4.0 for all four platforms with matching Step progress, active groups, Instructions and open Decisions.
## v2.2.1 - 2026-09-29

- Check runtime and memory costs before and after code changes. Prefer simpler algorithms, use suitable existing caches correctly and obtain the user's decision before adding a new cache unless already authorized.
## v2.2.0 - 2026-09-29

- Keep manual no-Python procedures separately loadable in the general edition. Codex requires the packaged helpers, with concrete diagnostics for invalid calls.
- Continue explicitly requested Plan execution through eligible work while preserving recorded stops and unresolved Decisions.
## v2.1.3 - 2026-09-28

- Keep Code safeguards proportionate to actual consequences and preserve useful output when a later step fails.
- Give UI ownership of interface wording, terminology and unsettled task structure.
- Check the affected composition and responsive behavior after UI changes.

## v2.1.1 - 2026-09-28

- Split unfinished Plan Steps without changing scope, acceptance criteria or completed evidence.
- Keep pure visual concepts outside the WordPress implementation adapter.

## v2.1.0 - 2026-09-27

- Run Workflow through direct handoffs and ordinary worker results. Review findings start a new worker, and chat numbers identify the reviewed work.
- Explain invalid helper inputs with the expected value and a concrete correction.
- Keep Plans and handoffs focused on the facts needed to execute, verify or continue.

## v2.0.6 - 2026-09-27

- Review completed Workflow Work Items at the project-defined boundary and reuse available workers for corrections.
- Keep formal Plan updates and related test repairs within their existing Work Item, with concise evidence and retained history.

## v2.0.4 - 2026-09-27

- Set Codex Workflow rollover defaults to 40% for coordinators and 60% for workers, reviewers and fixers.
- Check context before commands expected to add substantial context, keep full logs and exit status, and read large output selectively.
- Group related coordinator state updates while preserving dispatch and rollover recovery.

## v2.0.3 - 2026-09-27

- Archive blocked Workflow workers when they are replaced. Keep a worker open when it will continue after clarification.

## v2.0.2 - 2026-09-26

- Keep per-unit Workflow role numbering, stop work at context handoff, and preserve message authorization and exact return identities.
- Separate Handoff preferences from requirements and name blocking Plan decisions before the action they prevent.
- Preserve existing file encoding and line endings, report individual check failures, and keep Workflow cursors and delegated ownership current.
- Clarify Handoff recovery, final Plan completion, UI evidence ownership and Workflow context boundaries.
- Resolve explicit Ask adviser presets and retain precise mismatch and Claude-timeout recovery state.
- Reuse the unchanged Plan Viewer v1.3.3 binaries and checksums for the compatible Plan package.

## v2.0.1 - 2026-09-26

- Preserve existing user authorization through native Workflow and Ask handoffs, and report answers that could not be delivered.
- Respect host-required progress waits while keeping internal coordination free of extra polling and archival checks.

## v2.0.0 - 2026-09-25

- Group related consecutive Workflow Steps, receive results through native messages and continue unfinished work through compact context handoffs.
- Keep native Ask advisers in separate chats with S-ASK model titles, without a lifecycle helper between Codex and its task tools.
- Bundle Plan Viewer v1.3.3 and build its Windows, Linux and macOS assets with one checksum manifest from the suite workflow.
- Replace the old Code and UI package names, combine Ask variants, add Setup and simplify Plan and Workflow configuration.
- Install General and Codex suites through short migration prompts that remove only listed old Skills before a fresh complete installation.

## v1.1.0 - 2026-09-24

- Build general and Codex suites from one manifest. Keep Python replacement procedures only in the general edition.
- Require complete suite installations from their own packages. Standalone Skills remain independent.
- Add shared writing profiles with independent Plan and Workflow configuration.
- Preserve exact plan-point text and bind additional context and writing rules into Workflow dispatches.
- Bundle the compatible Plan v1.8.0 and Workflow v0.5.0 pair. Plan Viewer v1.3.2 remains unchanged.

## v1.0.10 - 2026-09-24

- Keep High risk classification for concrete planning or risk review of high-impact operations, even when execution is deferred.
- Make Workflow operation routing and helper use explicit for the coordinator.

## v1.0.9 - 2026-09-23

- Resolve WORK and REVIEW pairs from the configurable route table and raise the second and third repair attempts along its WORK rows.
- Bundle project-contract and coordinator-guard verification with bounded Work Item selection in one preflight helper.
- Require Python 3.11+ during suite installation; Workflow stops an affected operation when a required helper cannot run.
- Document Plan's no-Python dispatch-unit selection and Decision-batch hashing routes.

## v1.0.7 - 2026-09-23

- Route new high-class Workflow work to SOL 6 XHigh with Astra 6 High review, and raise ultra-high work and review to Astra 6 High and XHigh.

## v1.0.6 - 2026-09-23

- Route new Workflow work through SOL 6 and Astra 6 with the updated reasoning levels for every class.

## v1.0.5 - 2026-09-23

- Route new low-class Workflow execution to Luna 6 High and its review to SOL 6 Low.

## v1.0.4 - 2026-09-23

- Recognize a verified parking prompt and the complete writer assignment when Codex delivers both in one native turn, while blocking duplicate or conflicting assignments.

## v1.0.3 - 2026-09-23

- Keep Workflow's dispatch binding stable when the writer moves from pending to active, while retaining the separate target and guard checks.

## v1.0.2 - 2026-09-23

- Route new Workflow tasks through Luna 6, SOL 6, and Astra 6. Remove Terra from the default routing table.
- Verify builder assignments after the native task envelope escapes HTML characters or removes the final newline.

## v1.0.1 - 2026-09-23

- Stop Workflow workers before project access unless their native task carries
  the complete builder-generated dispatch contract for the assigned role and
  execution unit.
- Let established codebases keep their local conventions. For Greenfield work,
  start with the smallest coherent responsibility-based layout without
  prescribing an architecture or directory tree.

## v1.0.0 - 2026-09-22

- Install the Scoville Skills together from one suite or use individual
  distributions for the concerns you need.
- Include Scoville Workflow as a Codex-only Beta, available only in the suite.
  It coordinates Plan execution, reviews, repairs and context handovers.
- Include the renamed WordPress UI Backend specialist. Replace an existing
  `wordpress-backend-ui` installation with
  `scoville-wordpress-ui-backend-anti-ai-slop`.
- Bundle runtime helpers inside each Skill so installed packages need neither
  the suite source tree nor a shared directory.
