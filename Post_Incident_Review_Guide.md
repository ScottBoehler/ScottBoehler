# Post-Incident Review Template & Facilitation Guide
### IT Operations & Managed Services | Turning an Incident Into Something the Organization Learns From

**Author:** Scott Boehler — Service Delivery & Operations Leader | Six Sigma Green Belt  
**Version:** 1.0  
**Last Updated:** December 2026  
**Applies To:** Major incident managers, service delivery managers, problem managers, and team leads responsible for running reviews after Severity 1 and Severity 2 incidents

---

## Purpose & Scope

Most organizations hold post-incident reviews. Far fewer get anything from them.

The usual pattern: a meeting is scheduled, a timeline is read aloud, someone proposes a few action items, and the document is filed. Three months later the same failure returns, and nobody can find the action items from the first one. The review happened. The learning did not.

This guide covers how to run a review that changes something. It is built around three ideas:

1. **A review is a piece of work with a deadline and an owner,** not a meeting. Most of its value is created before and after the session.
2. **A review examines the response as well as the cause.** Root cause is one question. How the organization detected, assembled, decided and communicated is another, and it's often the cheaper one to improve.
3. **The output is only as good as the follow-through.** An action item without an owner, a date and a place it will be tracked is a wish.

The [Incident Management Runbook](https://github.com/ScottBoehler/ScottBoehler/blob/main/Incident_Management_Runbook.md) defines when a review is required and gives a short structure and template. The [Problem Management & RCA Guide](https://github.com/ScottBoehler/ScottBoehler/blob/main/Problem_Management_RCA_Guide.md) covers root cause analysis methods in depth. The [Major Incident Management Playbook](https://github.com/ScottBoehler/ScottBoehler/blob/main/Major_Incident_Management_Playbook.md) covers running the incident itself. This guide covers the review that sits between them, and does not repeat what those documents already say.

---

## Section 1 — What a Review Is For

### Four Purposes

A good review does four things. A weak one usually does only the first.

| Purpose | Question It Answers |
|---|---|
| **Understand** | What happened, in what order, and why? |
| **Learn** | What did the response reveal about how we detect, decide and communicate? |
| **Improve** | What specific, owned changes will make the next incident smaller, shorter or less likely? |
| **Account** | What do customers and leadership need to be told, and have we told them? |

### What a Review Is Not

- **Not a trial.** If people leave feeling judged, they will withhold information next time, and the next review will be worse.
- **Not a ceremony.** A review held because policy requires it, with no intention of acting on the result, trains the team to treat it as theater.
- **Not a root cause hunt only.** A team can find the cause and still have a slow, disorganized response that will repeat on the next incident, whatever it is.

### Cause Versus Contributing Conditions

Complex failures rarely have a single cause. Use "root cause" if your process requires it, but go on to ask what *conditions* allowed it: a missing safeguard, an unclear owner, an alert nobody was watching, a change process that didn't catch the risk. A review that names one cause and stops usually fixes one symptom.

---

## Section 2 — Which Incidents Get a Review

The runbook sets the standard schedule: always for Severity 1 and 2, conditionally for Severity 3. In practice, add judgment for these cases:

| Situation | Review? | Format |
|---|---|---|
| Sev 1 or Sev 2 | Always | Full review |
| Sev 3 that is recurring | Yes | Short review, focused on the pattern |
| Near miss (caught before customer impact) | Yes, if the near miss was luck rather than design | Short review |
| Repeat of a previous incident | Always | Full review, starting with what happened to the earlier action items |
| Incident with an unusually good response | Worth a short review | Capture what to repeat |
| Minor, one-off, well understood | No | Note in the ticket |

**Near misses are the cheapest learning an organization gets.** Nobody was hurt, and the same conditions are still in place. A team that only reviews incidents that hurt customers is learning at the most expensive price.

---

## Section 3 — Before the Session: Preparation

The quality of a review is mostly decided before anyone enters the room. Allow time for this. It is the difference between a 60-minute discussion and a 3-hour argument.

### Preparation Checklist

- [ ] Facilitator assigned (see Section 4), and not someone who ran the incident response
- [ ] Review scheduled within the standard window, while memory and logs are fresh
- [ ] Incident record, work notes, chat logs, bridge notes, monitoring data and change records collected
- [ ] Draft timeline built **from records, not memory**
- [ ] Draft timeline circulated to participants at least a day ahead for corrections
- [ ] Customer impact quantified as far as the data allows
- [ ] Attendees confirmed, with a reason for each
- [ ] Individual conversations held with anyone likely to be defensive or unable to attend
- [ ] Previous related incidents and open action items pulled up
- [ ] Ground rules and agenda sent in advance

### Build the Timeline First

A timeline built in the room from recollection will be wrong in ways that cause arguments. Assemble it beforehand from:

- Monitoring alert timestamps
- Ticket creation and work notes
- Bridge recordings or notes, and chat transcripts
- Change and deployment records
- Vendor case logs
- Customer or stakeholder communications as sent

Mark every entry with its source. Mark gaps as gaps, and don't fill them with guesses. Circulate it for correction in advance, so the session is spent analyzing and not reconstructing.

### Choose Attendees Deliberately

| Role | Why They're There |
|---|---|
| Incident Manager / Commander | Decisions made, and the response timeline |
| Technical Lead and SMEs who worked the incident | What was done and why |
| Someone who did *not* work the incident, ideally with relevant knowledge | The fresh view that spots assumptions the responders can't |
| Communications Lead | What was sent, to whom, and how it landed |
| Service Delivery Manager / service owner | Business and customer impact, and accountability for actions |
| Change or release representative, if a change is implicated | How the change was assessed and approved |
| Vendor representative, if a third party contributed | Their account, on the record |

Keep the room small enough to talk, usually under ten. People who need the outcome but not the discussion get the written report.

Executive attendance deserves a deliberate decision. The runbook recommends keeping executives out of the working session, because senior presence changes how candid people are. That's the right default. Give executives their own briefing from the facilitator, built from the same facts, so they aren't excluded or surprised.

---

## Section 4 — The Facilitator

### Who Should Facilitate

The facilitator should be someone who:

- Was **not** the incident commander or a primary responder, so they can ask naive questions and aren't defending their own decisions
- Is trusted by the team
- Has enough technical and process understanding to follow the discussion
- Has enough standing to keep a senior person on topic

In smaller teams, the service delivery manager or problem manager often does it. If the same person must both run the incident and facilitate its review, say so openly at the start and invite challenge.

### What the Facilitator Does

- Sets the tone and the ground rules
- Keeps the discussion on the timeline and the evidence
- Asks the questions that surface conditions rather than culprits
- Notices who hasn't spoken, and asks them
- Stops blame, speculation and solutioneering before they take over
- Makes sure every action item leaves the room with an owner, a date and a home

### What the Facilitator Does Not Do

- Argue a position on the cause
- Rescue people from hard questions by changing the subject
- Fill silence. Silence is often where the useful answer is forming.

---

## Section 5 — Running the Session

A 60–90 minute session is enough for most Sev 1 and Sev 2 reviews. Longer than two hours and the group is tired and the quality of thinking falls off.

### Suggested Agenda

| Segment | Time | Purpose |
|---|---|---|
| **Opening and ground rules** | 5 min | Set blameless framing and the purpose of the session |
| **Timeline review** | 15 min | Agree the facts. Correct gaps and errors. |
| **Impact** | 5 min | Who and what was affected, and for how long |
| **Cause and contributing conditions** | 20 min | Why it happened, and what let it |
| **Response review** | 15 min | Detection, assembly, decisions, communication, escalation |
| **What went well** | 5 min | What to protect and repeat |
| **Action items** | 15 min | Owners, dates, tracking |
| **Close** | 5 min | Read back actions, confirm next steps |

### The Opening

Say something close to this, in your own words:

> "We're here to understand what happened and make the next incident smaller or less likely. We are not here to decide who's at fault. Everyone in this room made the best decision they could with what they knew at the time. If a decision looks wrong now, our question is what information, tool or process would have made the better choice easier. Everything here stays in this room except what we agree to write down. If you're unsure whether to say something, say it."

Then mean it. The team will test the stated principle early, usually by watching how the first mistake is handled.

### The Questions That Do the Work

| Instead of | Ask |
|---|---|
| "Why did you do that?" | "What did you know at that point, and what were you seeing?" |
| "Who approved that change?" | "How did the change process assess the risk, and what would have shown it?" |
| "Why didn't you escalate sooner?" | "What would have made escalation feel like the obvious move at that time?" |
| "Whose fault is this?" | "What allowed this to reach customers?" |
| "How do we make sure this never happens?" | "What would make this less likely, and what would make it smaller if it does?" |

### Questions on the Response

Include these every time. They are often where the cheapest improvement sits.

- How long from the first symptom to our detecting it? What would have shortened that?
- How long from detection to declaring a major incident? What delayed it?
- How long from declaration to the right people being on the bridge?
- Which decisions took longer than they should have, and what was missing?
- Did our communication cadence hold? What did stakeholders and customers actually hear, and when?
- Did escalation happen on time? Was it clear who could authorize what?
- What did we lack: a runbook, access, a contact, a tool, a decision-maker?
- What did we do well that we should make standard?

### Questions on the Cause

- What was the sequence of events that led to the failure?
- What was the change, if any, in the days before?
- Which safeguards existed? Why didn't they stop this?
- Which safeguards didn't exist? What would it cost to add them?
- Had we seen this before, as a smaller event, a near miss or a similar incident?
- Is there a known error or an open problem record that applies?

For the analysis methods themselves, such as 5 Whys and fishbone, see the Problem Management & RCA Guide. Choose the tool to fit the problem.

---

## Section 6 — Difficult Dynamics

| Situation | What To Do |
|---|---|
| **Someone is blamed, openly or by implication** | Interrupt early and without drama: "Let's keep to what the system allowed. What would have caught this?" Don't let it pass, or others will stay quiet from then on. |
| **The person involved is defensive** | Speak to them privately before the session if you can. In the room, ask them to walk through their thinking at the time, and treat the answer as information. |
| **A senior person dominates** | Ask others first. Use a round-robin on key questions. Say, "I'd like to hear from people who haven't spoken before we decide." |
| **The group jumps to solutions** | Park them visibly: "Let's capture that as an idea. First I want to be sure we understand the cause." |
| **Everyone agrees too quickly** | Be suspicious. Ask, "What would convince us we're wrong?" or "What's the version of this story where the cause is something else?" |
| **A vendor deflects** | Keep the discussion to evidence. Ask for their logs and their timeline. Record their position and note what remains unresolved. |
| **Nobody will say what really happened** | Return to the records. Ask what the logs show. Offer the option to share privately afterward. |
| **The discussion becomes a technical argument** | Time-box it. Assign two people to settle it offline and report back. |
| **A fix is proposed that clearly won't work** | Ask what problem it solves and how we'd know. Let the group test it. |
| **The real issue is organizational** (staffing, priorities, budget) | Record it honestly as a systemic finding. Don't leave it out because it's uncomfortable. Route it to the person who can act. |
| **Time runs out before actions are set** | Don't let the action items slip. Book a short follow-up within days. |

### On Human Error

When a person's action appears to be the proximate cause, treat it as the start of the analysis, not the end. Ask why that action was possible, why it seemed reasonable, and why nothing caught it. If the answer is "someone should have been more careful," the review is unfinished. People get tired, distracted and rushed. A system that depends on none of that happening is fragile, and fixing it is the job.

---

## Section 7 — Action Items That Get Done

Review outcomes are judged by what changes afterward. This section is where most reviews fail.

### What a Good Action Item Looks Like

Every item has all of these:

- **A specific description** of what will be done, in a form someone could verify as complete
- **A named owner,** one person, not a team
- **A due date**
- **A priority** that reflects the risk it addresses
- **A tracking location,** a ticket or record where it will be seen, not only the review document
- **A link** to the incident and problem record

| Weak | Strong |
|---|---|
| "Improve monitoring" | "Add an alert on queue depth above [threshold] for the payments service. Owner: [name]. Due: [date]. Tracked in [ticket]." |
| "Better communication" | "Add a customer-notification step to the Sev 1 checklist with a 30-minute target. Owner: [name]. Due: [date]." |
| "Review the change process" | "Add a required rollback test to the change template for database changes. Owner: [name]. Due: [date]." |

### Three Types of Action

Sort items into these, because they behave differently:

| Type | Purpose | Example |
|---|---|---|
| **Prevent** | Stop it happening again | Fix the defect; add a safeguard |
| **Detect** | Find it sooner | Add an alert; improve a health check |
| **Respond / Mitigate** | Make it smaller or faster to fix | Write a runbook; add a rollback; fix the escalation path |

A review that produces only "prevent" items is often unrealistic. Some causes can't be fully prevented, and detection and response improvements can usually be delivered sooner.

### Be Selective

A list of twenty actions is a list nobody will finish. Prioritize. A short list of items that are owned, funded and tracked beats a long one that isn't. Items the team agrees are worthwhile but won't do now belong in a backlog, labelled as accepted risk, with the decision recorded.

### Accepting Risk Explicitly

Sometimes the right answer is not to fix something. If so:

- Record the decision and who made it
- State the risk being accepted
- Set a date to revisit it

An unfixed issue that was consciously accepted is a decision. One that was forgotten is a failure.

### Follow-Through

- Action items live in the same system as other work, not in the review document alone
- The owner of the review also owns checking progress
- Review open actions at the regular operations review (see the metrics in Section 9)
- Overdue items are escalated to the person who assigned the priority
- The review is formally closed only when the actions are done or consciously deferred

---

## Section 8 — Writing and Sharing the Report

A review's learning stays local unless it is written down and shared. Write for the reader, not for the file.

### Two Versions, Two Audiences

| Version | Audience | Content |
|---|---|---|
| **Internal report** | Operations, engineering, service management | Full timeline, analysis, contributing conditions, response review, all actions |
| **Customer or executive summary** | Customers, account teams, leadership | What happened in plain language, impact, what we are changing, when |

**For customers**, keep it short and honest. State what happened, how long it lasted, what was affected, what has been done and what will be done, and who to contact. Avoid jargon. Avoid internal blame. Do not claim a cause that hasn't been confirmed. Check contractual obligations on timing and content before sending, and have the account lead review.

**For executives**, lead with impact, cause in a sentence, actions with owners and dates, and any decision or resource needed from them.

### Writing Style

- Plain, specific and past tense for events
- Describe actions by role or by function where names add nothing: "the on-call engineer" rather than a person's name, unless the person agrees
- State evidence and uncertainty separately: "the logs show X; we believe Y but have not confirmed it"
- Give reasons. "We chose to fail over because…" is more useful than "we failed over."
- Keep it as short as the substance allows

### Share the Learning

- Publish internal reports where the wider operations and engineering teams can find them
- Summarize recurring themes at the monthly operations review
- Add confirmed workarounds to the Known Error Database
- Update runbooks, escalation contacts and checklists affected by the findings
- Feed the review into the Problem Management process so the problem record is linked and its fix is tracked

A review that nobody outside the room ever reads has taught the room and no one else.

---

## Section 9 — Measuring Whether Reviews Work

| Measure | What It Tells You |
|---|---|
| **Reviews completed within standard** (% of required) | Whether the discipline exists |
| **Action items completed on time** (%) | Whether reviews lead to change |
| **Age of oldest open action** | Whether things are stalling |
| **Repeat incidents with the same cause** | Whether the learning stuck. The most telling measure. |
| **Time to detect / declare / assemble, trend over time** | Whether response improvements are working |
| **Near misses reviewed** | Whether the team learns before customers are hurt |
| **Team feedback on the review process** | Whether people feel safe being candid |

Be careful with the first two on their own. A team can complete every review on time and close every action while changing nothing that matters. The repeat-incident measure is the one that tests the whole system.

---

## Section 10 — Common Failures

| # | Failure | What It Looks Like | Prevention |
|---|---|---|---|
| 1 | **Review held too late** | Memory faded, logs rotated, people moved on | Schedule at declaration; hold within the standard window |
| 2 | **Timeline built in the room** | An hour spent arguing over what happened when | Build and circulate it beforehand, from records |
| 3 | **Responder facilitates** | Defensive, or too close to see the gaps | Assign a neutral facilitator |
| 4 | **Blame, openly or quietly** | People go silent or edit their accounts | Interrupt early; model curiosity; reframe to conditions |
| 5 | **Stopping at human error** | "Operator mistake" recorded as the cause | Ask why the action was possible and why nothing caught it |
| 6 | **Cause only, no response review** | Fix the bug; same slow response next time | Always review detection, decisions and communication |
| 7 | **Too many actions** | Twenty items, three done | Prioritize; backlog the rest with a recorded decision |
| 8 | **Vague actions** | "Improve monitoring" | Specific, verifiable, owned, dated |
| 9 | **Actions only in the document** | Never seen again | Track in the work system, with a link back |
| 10 | **No executive path** | Leadership surprised, or pressing to join the session | Separate executive briefing from the same facts |
| 11 | **Report never shared** | The same lesson is learned twice by different teams | Publish; feed the KEDB, runbooks and problem records |
| 12 | **Repeat incident, earlier actions never reviewed** | Same cause, no one checks what happened last time | Start every repeat review with the previous actions |
| 13 | **Systemic issues omitted** | Staffing or priority problems quietly dropped | Record honestly; route to someone who can act |

---

## Appendix A — Pre-Review Checklist

- [ ] Incident number, severity, dates and duration confirmed
- [ ] Facilitator assigned (not a primary responder)
- [ ] Session scheduled within the standard window
- [ ] Records gathered: tickets, work notes, monitoring, chat and bridge logs, change records, vendor cases, communications sent
- [ ] Draft timeline built from records, sources marked, gaps marked
- [ ] Draft circulated at least a day ahead
- [ ] Customer impact quantified as far as data allows
- [ ] Attendees confirmed, each with a purpose
- [ ] Defensive or absent participants spoken to individually
- [ ] Related incidents, problem records and open actions retrieved
- [ ] Agenda and ground rules sent
- [ ] Executive briefing planned separately

---

## Appendix B — Post-Incident Review Template

**Incident:** [Number]  **Severity:** [ ]  **Date:** [ ]  
**Duration:** [First symptom → detected → declared → restored → closed]  
**Review date:** [ ]  **Facilitator:** [ ]  **Author:** [ ]  
**Attendees:** [Names and roles]  
**Related records:** [Problem record, change records, previous incidents]

### 1. Summary
*Three to five sentences, in plain language. What happened, who was affected, how it was resolved.*

### 2. Customer and Business Impact

| Measure | Detail |
|---|---|
| Customers / users affected | |
| Services affected | |
| Duration of impact | |
| Business or contractual consequences | |
| Data affected, if any | |

### 3. Timeline
*Built from records. Mark source for each entry. Mark gaps.*

| Time | Event | Source |
|---|---|---|
| | First symptom | |
| | Detection | |
| | Major incident declared | |
| | Bridge opened / key people engaged | |
| | Key decisions | |
| | Escalations | |
| | Communications sent | |
| | Service restored | |
| | Incident closed | |

### 4. Cause and Contributing Conditions

**What failed:**  

**Why it failed:**  

**Conditions that allowed it** *(missing safeguards, gaps in process, unclear ownership, tooling, staffing)*:
- 
- 

**Evidence and confidence** *(what we know, what we believe, what remains unconfirmed)*:  

### 5. Response Review

| Area | What Happened | What Would Have Helped |
|---|---|---|
| Detection | | |
| Declaration | | |
| Assembly of the right people | | |
| Decisions and their speed | | |
| Communication (internal and external) | | |
| Escalation (internal and vendor) | | |
| Tools, access and documentation | | |

### 6. What Went Well
- 
- 

### 7. Action Items

| # | Type (Prevent / Detect / Respond) | Action | Owner | Due | Priority | Tracked In |
|---|---|---|---|---|---|---|
| 1 | | | | | | |
| 2 | | | | | | |

**Accepted risks** *(not being fixed now)*:

| Risk | Decision | Decided by | Revisit date |
|---|---|---|---|
| | | | |

### 8. Knowledge and Process Updates
- [ ] Known Error Database entry created or updated — Record #: ____
- [ ] Runbook(s) updated: ____
- [ ] Escalation contacts or paths updated
- [ ] Monitoring or alerting changes raised
- [ ] Problem record linked and owner confirmed

### 9. Communication
- [ ] Customer summary prepared and approved
- [ ] Executive briefing delivered
- [ ] Report published to: ____

### 10. Closure
**Review closed when all actions are complete or consciously deferred.**  
**Closed by:** ______  **Date:** ______

---

## Appendix C — Customer-Facing Summary Template

**Subject:** Summary of service disruption on [date]

**What happened:**  
[Plain language, two to four sentences. No internal jargon.]

**Who and what was affected:**  
[Services and customers affected, with times.]

**What we did:**  
[How service was restored.]

**What we're doing to prevent a recurrence:**  
[Specific changes and expected timing. Only commit to what you will deliver.]

**What you need to do, if anything:**  
[Actions for the customer, or "no action required."]

**Contact:**  
[Named person or channel.]

*Check contractual notice requirements and confirm the cause is verified before sending.*

---

## Appendix D — Facilitator Quick Reference

**Before:** Build the timeline from records. Circulate it. Speak to the defensive. Keep the room small.

**Open with:** Purpose, blameless framing, confidentiality.

**Ask:** "What did you know then?" "What would have made the better choice easier?" "What allowed this to reach customers?"

**Always cover:** Cause, contributing conditions, *and* the response.

**Watch for:** Blame, dominance, quick agreement, solution-jumping.

**Close with:** Every action has one owner, a date and a tracking location. Read them back.

**After:** Publish. Track. Check progress. Close only when done or consciously deferred.

---

## Change Log

| Version | Date | Changes |
|---|---|---|
| 1.0 | December 2026 | Initial release |

---

*The review is not the meeting. It is the change that happens because of it.*
