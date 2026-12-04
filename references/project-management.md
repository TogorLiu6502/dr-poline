# Project management and service levels

## From scope to a schedule

**Deck 8, pp. 4–13.** A project delivers a defined outcome within a limited time and budget. The scope specifies the work and its acceptance criteria. A work breakdown structure (WBS) decomposes it into manageable packages. For a training project, a deliverable-based WBS could branch into course materials, a learning platform and job aids. A phase-based WBS could branch into planning, development, piloting and closure. Grouping by business function assigns responsibilities to training, IT and customer support. A WBS identifies the work. Dependencies and durations are still needed to schedule it.

A Gantt chart places a bar for each activity against time. It communicates planned dates, milestones and progress. On a crowded chart the effect of one delay can be hard to trace. A network diagram makes the predecessor relationships explicit. A task needing two inputs waits for the later of them.

## Drawing and reading the two network diagrams

**Deck 8, pp. 12–33.** The lecture’s precedence diagramming method (PDM) puts the activity on a node. In the classroom activity-on-arrow diagram labelled CPM, arrows carry activities and nodes are events. Critical path calculations can be performed on either representation. For the arrow drawing, use a single start and finish, increasing event numbers, and a unique pair of event numbers for each activity. A dummy arrow takes zero time and preserves a dependency.

For a day-0, finish-to-start exercise, set each starting ES to 0. EF = ES + duration. At a merge, ES is the greatest EF of the predecessors. Set the terminal LF to the earliest project finish unless the question specifies a deadline. LS = LF − duration. Moving backwards at a fork, use the least LS of the immediate successors for the predecessor’s LF. Total float = LS − ES = LF − EF. The lecture box reads **ES | activity | EF** on top and **LS | duration | LF** below. The critical path runs continuously from start to finish through activities with zero total float for the unconstrained earliest-finish deadline. Parallel paths can tie.

**The p. 33 exercise.** A takes 5 days. B (3) and C (4) depend on A. D (2) depends on both B and C. E (5) depends on D. Here is the activity-on-node drawing in plain text.

```text
                  ┌─ B (3) ─┐
Start ─ A (5) ────┤         ├─ D (2) ─ E (5) ─ Finish
                  └─ C (4) ─┘
```

The activity-on-arrow drawing below has the same dependencies. Event 4 can occur only after both arrows entering it have finished.

```text
                         B (3)              dummy (0)
                      ┌─────────► (3) ─────────────────┐
(1) ── A (5) ──► (2) ─┤                                ▼
                      └──────── C (4) ──────────────► (4) ── D (2) ──► (5) ── E (5) ──► (6)
```

D waits until day 9, giving **A → C → D → E, 16 days**. B normally finishes on day 8 and has one day of float. If B takes five days, it finishes on day 10. The critical path becomes **A → B → D → E, 17 days**. The [full p. 33 ES, EF, LS and LF table](worked-problems.md#full-timing-table) is also included in the package.

Earlier slides use different activity tables. On pp. 14, 18 and 21, A takes 5, B and C follow A for 4 and 5, D follows B for 6, E follows C for 3, and F waits for D and E for 4. D finishes on day 15 and E on day 13, so F finishes on day **19**. The critical path is A → B → D → F. The different eight-activity network on pp. 15, 19 and 22 also takes 19 days. Its route is A → B → D → G → H. The [page lookup](slide-pages.md#lecture-8-pdf) gives the inputs, earliest finishes and latest starts for that second network.

## BestBuddy consulting project

**Sample problem and reference solutions, pp. 1–2.** All times below are **weeks**. The predecessor and duration columns give the complete inputs. Cover the time columns for a fresh exercise. Time zero is the start and week 20 is the unconstrained finish. The timings are derived from the published task table.

| ID and work | Immediate predecessor | Duration | ES | EF | LS | LF | Total float |
|---|---|---:|---:|---:|---:|---:|---:|
| 1 Agree objectives and initial requirements | None | 2 | 0 | 2 | 0 | 2 | 0 |
| 2 Estimate the budget | 1 | 1 | 2 | 3 | 4 | 5 | 2 |
| 3 Investigate the current network | 1 | 3 | 2 | 5 | 2 | 5 | 0 |
| 4 Consolidate the requirements | 2, 3 | 2 | 5 | 7 | 5 | 7 | 0 |
| 5 Design the new network | 4 | 6 | 7 | 13 | 7 | 13 | 0 |
| 6 Choose and appoint vendors | 4 | 3 | 7 | 10 | 10 | 13 | 3 |
| 7 Install the network | 5, 6 | 4 | 13 | 17 | 13 | 17 | 0 |
| 8 Test performance | 7 | 2 | 17 | 19 | 17 | 19 | 0 |
| 9 Prepare the final report | 8 | 1 | 19 | 20 | 19 | 20 | 0 |

The first merge waits until week 5 for the investigation. The second waits until week 13 for design. The path **1 → 3 → 4 → 5 → 7 → 8 → 9** gives 2 + 3 + 2 + 6 + 4 + 2 + 1 = **20 weeks**. A manager should track the design task closely and prioritise resources if it slips. Vendor selection can use up to three weeks of float under the present schedule. If it takes five weeks instead of three, installation still starts in week 13. If it takes seven, it finishes in week 14 and the project takes 21 weeks. Recalculate float after a change.

## Five phases applied to two technologies

**Deck 8 PDF, pp. 34–37. The PowerPoint asks the question on slide 37 and gives the bimodal example on slide 38.** The left column below paraphrases the course approach. The cloud column is a worked transfer of the same five phases to the smartphone manufacturer in the updated review.

| Phase | A bank introducing Bimodal IT | Tech-Phone moving inventory coordination to the cloud |
|---|---|---|
| Initiation | Identify the reliable ledger and experimental services. Agree the objective, risks, sponsor and charter. | Confirm the problem and data owners. A shared stock view can reduce material-related delays. Increased assembly labour cost needs a separate staffing or process response. |
| Planning | Budget for the core and pilot, assign owners, choose a platform and agree safeguards. | Map interfaces, ownership and access. Select a service model, set a budget, migration sequence, fallback and acceptance criteria. |
| Execution | Integrate the pilot under controlled changes and train staff. | Pilot inventory synchronisation at one factory, connect the warehouse and retailers, train users and check reconciliation. |
| Monitoring and control | Track core availability alongside pilot release speed and user feedback. Manage scope changes. | Check stock accuracy, response time and stockouts against baseline. Investigate discrepancies before expanding. |
| Closing | Hand over support, assess outcomes and record lessons. | Obtain acceptance, hand over monitoring and recovery procedures, and review the measured business effect. |

## Delivery method and service agreement

**Deck 8, pp. 38–46.** Waterfall moves through requirements, design, implementation, testing, deployment and maintenance. Defined scope and formal approvals suit work with stable requirements. Changes late in the sequence can be costly. Agile uses short iterations, a prioritised backlog, a working increment and regular user feedback. It suits a product whose details evolve. A hybrid can establish regulatory requirements and budget up front, then pilot individual features in sprints. Give the case condition that makes the choice sensible.

A **service level agreement (SLA)** turns a service promise into measurable expectations for provider and user. Specify service hours, minimum performance, response or restoration target, measurement period, exclusions and responsibilities. The lecture groups concerns into performance, security and quality. Internal agreements can clarify resources and responsibilities. An external agreement also gives the parties a contractual basis for measuring service.

A new classroom example promises 99.5% availability over a 30-day month of continuous service. The scheduled window is 720 hours, so the allowed downtime is **3.6 hours** under that definition. Separately define how quickly urgent incidents are acknowledged and how restoration is measured. A fast acknowledgement alone does not restore the service.
