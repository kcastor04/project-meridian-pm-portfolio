# Project Meridian — A PM Story and Scenario Playbook

## Part 1: The Story

A project manager is leading **Project Meridian**, a high-visibility core infrastructure modernization for a regional financial services firm: replacing end-of-life network and server hardware across a headquarters campus and two branch data rooms, migrating 140 business applications, and passing final acceptance testing before a fixed regulatory audit window. The project runs on a **predictive (waterfall) approach**, chosen because the scope was well understood, the hardware was procured against fixed specifications, and the audit date cannot move. The budget is $1.4 million over nine months, the team is eleven people plus three vendors, and the executive sponsor is the Chief Operating Officer, who has staked her credibility with the board on the audit date.

The project is not smooth, but it is controlled. A hardware vendor ships two weeks late in month four, and the PM recovers the time by resequencing the branch migrations and fast-tracking the test environment build. A senior engineer and the security analyst clash openly in a status meeting over firewall rule changes, and the PM settles it privately before it poisons the team. At the 60 percent mark, earned value shows a cost performance index of 0.92, and the PM brings the sponsor a variance analysis with options instead of waiting for the overrun to become a surprise.

Then, **two weeks before final acceptance testing**, the CISO, a key sponsor, calls the PM directly. A new industry-wide compliance advisory has been published covering exactly the kind of infrastructure Meridian is installing. The CISO insists that a new security subsystem, network access control with full device profiling, be added to the project immediately. It is not in the scope. It is not in the budget; the estimate is $180,000 plus vendor lead time. No change request has been submitted. His position is simple: "This is mandatory. The auditors will ask about it. Just get it in."

The PM does not say no, and does not say yes. He thanks the CISO, confirms he understands the compliance exposure, and explains that an unbudgeted scope addition two weeks before acceptance testing goes through the same door as every other change: a formal change request with an impact analysis, so the sponsor group can decide with the real cost, schedule, and risk numbers in front of them. He commits to having that analysis ready in three business days.

The analysis shows the subsystem cannot be installed, integrated, and tested before the audit window without cutting acceptance testing on the core scope, the one outcome the project exists to deliver. It also shows a second path: a documented compensating control, already partially in place, that satisfies the advisory's intent for the audit, with the full subsystem delivered as a fast-tracked Phase 2 starting the week after acceptance. The Change Control Board approves the second path. The COO accepts the residual risk in writing. The auditors accept the compensating control and the funded Phase 2 plan. Meridian passes acceptance on the original date, and the security subsystem lands six weeks later, properly budgeted, tested, and documented.

The project did not succeed because nothing went wrong. It succeeded because every problem was forced through a process the whole team had agreed to before the pressure arrived.

## Part 2: Scenario Questions — Issues Across the Project, and How I Handled Them

### Initiation and Planning

**Q1. Two executives disagree about what the project is even for. The COO wants the audit passed; the CIO wants a full technology refresh while the walls are open. How did you handle it?**
I took it out of the hallway and into the charter. We held one working session where each objective had to be stated measurably. The charter that both signed names the audit date and acceptance criteria as the primary objective, and lists the refresh items as explicitly out of scope unless they arrive through change control. When the refresh requests came later, and they did, I pointed at a document both executives had signed instead of arguing from memory.

**Q2. A stakeholder with real influence refuses to attend project meetings and then criticizes decisions afterward. What did you do?**
I went to him directly and asked what format would actually work. He did not hate the project; he hated hour-long meetings. I moved him to a written five-line weekly summary with a standing offer: any decision affecting his area gets a 15-minute call before it is final. He never missed a decision again, and the criticism stopped because he was inside the process instead of outside it.

### Execution

**Q3. Your lead engineer and your security analyst argue in front of the whole team about a firewall change. How did you handle it?**
I ended the debate in the room without deciding it: "This one gets settled offline, today." Then I met each of them separately, heard the technical concern underneath the personal friction, and brought them back together with the actual decision criteria from the requirements document. They agreed on the change between them. My job was not to win the argument. It was to keep a technical disagreement from becoming a team split, and to get the decision made against documented criteria rather than volume.

**Q4. A key vendor delivers core hardware two weeks late, threatening the migration sequence. What did you do?**
First, I got the real date in writing, not the optimistic one. Then I re-planned with the team: we resequenced the two branch migrations ahead of headquarters, and fast-tracked the test environment build by overlapping it with the branch work, accepting a small, documented increase in rework risk. I also invoked the late-delivery clause in the contract, which funded the extra weekend labor. The audit date never moved, and the vendor relationship survived because everything I asked for was in the agreement we had both signed.

**Q5. Your best network engineer resigns in month five. How did you handle it?**
I treated it as a risk that had just become an issue. Within her notice period I paired her with the engineer who would absorb the work, recorded configuration walkthroughs, and moved her undocumented knowledge into the project files. I re-planned the affected tasks, told the sponsor the same week with the recovery plan attached, and adjusted two non-critical milestones by days rather than pretending nothing had changed. The lesson I carried forward: no critical knowledge lives in exactly one person on any project I run.

### Monitoring and Controlling

**Q6. At 60 percent complete, your CPI is 0.92 and SPI is 0.97. The sponsor has heard nothing about it yet. What did you do?**
I told her before she could hear it anywhere else, with numbers and options, not just the problem. The variance analysis showed the overrun was concentrated in contractor labor from the vendor delay. My recommendation: fund the remaining gap from the management reserve, cut two low-value reporting enhancements through change control, and hold the rest of the scope untouched. She approved it in that meeting. Sponsors forgive bad numbers delivered early with a plan. They do not forgive surprises.

**Q7. During testing, end users keep asking your team for "small" extra features. Individually they are trivial. How did you handle it?**
Every request went on the same list, and the list went to change control. Most were genuinely good ideas, which is exactly why they were dangerous: fifteen trivial changes are a month of work and a missed audit date. Two were approved because they touched acceptance criteria. The rest were documented as the Phase 2 candidate list, which gave the users a real answer, later and funded, instead of a quiet no or an uncontrolled yes.

**Q8. This is the story's central event. The CISO demands an unbudgeted security subsystem two weeks before acceptance testing, citing a compliance advisory, with no change request. Walk through your handling.**
I did four things. First, I acknowledged the compliance risk as real; dismissing it would have lost the room. Second, I refused to bypass the process while agreeing to move at the process's fastest speed: a formal change request with a full impact analysis in three business days. Third, the analysis gave the Change Control Board a genuine choice: integrate now and cut acceptance testing on the core scope, or satisfy the audit with a documented compensating control and deliver the subsystem as a funded Phase 2. Fourth, the board chose the second path, and the sponsor accepted the residual risk in writing. The principle I would state in any interview: urgency changes the speed of change control, never the existence of it. A PM who folds under pressure two weeks before acceptance has not saved the project; he has just made the failure undocumented.

**Q9. Final acceptance testing fails on one subsystem, five days before the audit window. What did you do?**
We stopped and ran the defect process instead of patching in panic. Root cause was traced to a configuration drift between the test and production environments, not the subsystem itself. The fix was verified in the test environment first, the affected test cases were re-run in full rather than spot-checked, and I gave the sponsor a same-day written status: what failed, why, what the fix was, and what the retest plan protected. Acceptance passed on the original date because nobody hid the failure for the two days that would have made it fatal.

### Closing

**Q10. The project passes acceptance, and the sponsor says, "Great, let us skip the paperwork and move everyone to the next thing." How did you handle it?**
I closed the project properly anyway, and I said why in business terms: the audit trail, the vendor warranty claims, and the Phase 2 funding all depend on the closure documents. Formal acceptance was signed, contracts were closed with the vendors, the Phase 2 scope was chartered from the parking list, and we ran a one-hour lessons learned session while the experience was fresh. It took three days. Six months later, when a warranty dispute arose on the hardware, the closure packet settled it in one email. That is what the paperwork is for.
