# Factory: All Tests Green. Still No PR.

A talk at the Zühlke Engineering Meetup. The question of the talk: how do we stay in control when AI does more of the engineering?

Every automated check passed: 67 of 67. A QA agent said that all 10 requirements were met. The change was still not ready for a pull request.

## The talk in short

- **Factory is an experiment, not a product.** AI agents take an engineering request from a GitHub issue to a reviewed change. A person approves the requirements, the acceptance tests, and the final decision.
- **The hard part moves. It does not go away.** When AI writes more of the code, more of the work moves to review and verification.
- **Green checks are not the whole answer.** In the demo, an AI reviewer recommended approval. Factory blocked the approval, because three requirements need a person to check them. The block was not about a bug. Factory enforced a rule.
- **The process can fail too.** Test AI workflows with cases where they must stop, as you test software against known failures.
- **The role of the engineer grows.** Engineers define intent, evaluate design choices, decide what must be proven, and improve the process. We are not moving away from engineering. We are expanding what we engineer.

The closing question: are we building systems that produce code, or systems that can demonstrate the code is ready to ship?

## Watch the full demo — 11 minutes

The talk showed a short cut of 1 minute 49 seconds. This video is the full recording of the same run.

An AI Simulated User operated Factory at the owner's request. Claude Code played the AI Simulated User. No human appears in the video. The review in the video is an agent review.

Use the captions menu of the player for English captions. The video uses a synthetic voice. Waiting time is cut.

<video controls preload="none" style="width:100%" poster="../../assets/talk-zuhlke-factory/factory-december-demo-poster.png"><source src="https://github.com/mikara89/factory-engineering-portal/releases/download/demo-dec-2026-12-08/factory-december-demo.mp4" type="video/mp4"><track kind="captions" src="../../assets/talk-zuhlke-factory/factory-december-demo.vtt" srclang="en" label="English" default></video>

[Download the video](https://github.com/mikara89/factory-engineering-portal/releases/download/demo-dec-2026-12-08/factory-december-demo.mp4) · [English captions](https://github.com/mikara89/factory-engineering-portal/releases/download/demo-dec-2026-12-08/factory-december-demo.vtt)

| Time | Chapter |
| --- | --- |
| 0:00 | Title |
| 0:13 | Step 1: Import the issue |
| 1:11 | Step 2: Triage clarifies the request |
| 3:31 | Step 3: Design before code |
| 5:41 | Step 4: Acceptance tests before code |
| 7:16 | Step 5: Coding, checks, QA and Judge |
| 8:08 | Step 6: Review: the owner decides |
| 9:49 | Reviewer check outside Factory |
| 10:53 | End card: IDs, checks, and cost |

## What happened

The task is issue #45 of the TaskFlow demo app: "Mark the tasks that matter most". The recording is from 8 December 2026. Before the recording, the owner approved a shared model budget of USD 5.00.

- Triage asked one design question. The recommended answer added a fix for a bug that was already fixed on the main branch. The AI Simulated User wrote its own answer: keep the change about priority only.
- Before approval, the AI Simulated User read every requirement. It asked Triage to keep the API order unchanged and to sort only the lists on the page. Revision 3 of the work request has 10 requirements.
- A design agent drew one HTML mockup. The AI Simulated User approved the design and the work request.
- A separate QA agent wrote 14 acceptance tests from the approved requirements. All 14 tests failed on the unchanged code, as expected. Each test was reviewed as a Given–When–Then scenario. The coding agent cannot change the approved tests.
- One implementation loop ran coding, the checks, QA, and the AI Judge. All 67 checks and all 21 acceptance test results passed. QA reported 10 of 10 requirements as met. The Judge left three low findings open. No revision was needed.
- QA did not test a failed save or the order of the Completed list. The AI Simulated User ran the candidate locally, without model calls, and forced the save to fail. The page showed a message, kept the old priority, and did not reload.
- The AI Simulated User recommended approval. Factory blocked it: only the owner can sign off a human check. The notes and scores are saved. The review is pending. No pull request was opened.

| Step | Cost (USD) | Limit (USD) |
| --- | --- | --- |
| Triage | about 0.07 | 0.20 for each conversation |
| Design mockup | 0.0367 | 0.50 |
| Acceptance tests | 0.0445 | 0.50 |
| Implementation loop (coding, QA, and Judge) | 0.1039 | 2.00 |
| **Total** | **about 0.25** | 5.00 shared budget |

The costs are recorded model costs. They do not measure the total engineering cost.

## Evidence and limits

- One recorded run in a small demo app does not show general reliability or time savings.
- The review is an agent review with access to the Judge result. It is not independent of the Judge. Human review time is unknown.
- At the end of the video, the narration says that the owner verifies the last three checks and decides. That is the next step. On 9 December 2026, the owner has not recorded a decision.
- The reviewer check of the failed save ran outside Factory, on a local copy of the candidate.
- Three requirements are human checks: how the page shows priority, a change without a reload, and the list order. Automated browser tests for them do not exist yet.
- Factory has not shown that it saves human effort. A measurement of owner time with and without Factory is planned. No results exist.

## Read more

- [MVP status](../status.md) and [roadmap](../roadmap.md).
- [MVP architecture](../mvp/architecture.md).
- [Factory Demo v4](../updates/2026-11-16-factory-demo-v4.md): an earlier task, with three recordings.
- DORA, [Balancing AI tensions: Moving from AI adoption to effective SDLC use](https://dora.dev/insights/balancing-ai-tensions/), March 2026.
- The Claude Code team, [How the Claude Code team does code review](https://claude.dev/blog/solving-code-review-at-anthropic/), October 2026.
