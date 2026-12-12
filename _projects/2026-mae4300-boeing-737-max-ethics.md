---
layout: project
title: "Safe Enough for Whom? An Ethical Analysis of the Boeing 737 MAX"
description: MAE 4300 project writeup applying the Luegenbiehl framework and the ASME Code of Ethics to the 737 MAX and MCAS
technologies: [Luegenbiehl Framework, ASME Code of Ethics, Case Analysis]
image: /assets/images/mae4300-737max.png
---

*MAE 4300 project writeup, Fall 2026. This essay brings together my Week 7 through 9 worksheets, the Luegenbiehl framework, and the other course readings into one analysis of the Boeing 737 MAX.*

## Background

On October 29, 2018, Lion Air Flight 610 crashed into the Java Sea about 13 minutes after takeoff from Jakarta, killing all 189 people on board. On March 10, 2019, Ethiopian Airlines Flight 302 crashed about six minutes after leaving Addis Ababa, killing all 157 people on board. Both airplanes were new Boeing 737 MAX 8s. In both crashes a single faulty angle of attack (AoA) sensor fed bad data into a flight control law called MCAS, the Maneuvering Characteristics Augmentation System, which pushed the nose down again and again while the pilots fought it [3], [4]. The MAX was grounded worldwide from March 2019 until the FAA cleared it to return in November 2020.

The engineering problem started with a business decision. Boeing launched the MAX in 2011 to compete with the Airbus A320neo. The MAX used larger, more fuel efficient engines, and to fit them under the wing they had to be mounted further forward and higher than on earlier 737s. That changed how the airplane pitched up at high angles of attack. Instead of changing the airframe, Boeing added MCAS, software that automatically trims the horizontal stabilizer nose down when it senses a high angle of attack [1].

The reason MCAS mattered so much commercially is that the MAX was certified as a variant of the existing 737 instead of as a new airplane. If pilots already qualified on the 737NG could fly the MAX with only short computer based differences training, airlines would save a lot of money. Boeing had even committed to pay Southwest Airlines one million dollars per airplane if the FAA required simulator training [1]. That promise is the background for almost every ethical issue in this case: anything that would trigger simulator training was a cost, and describing a new flight control system to pilots risked triggering it.

The course asked us to pose ethical "Should..." questions about the case and then answer them using the structured Luegenbiehl framework. In Week 7 I listed ten candidate issues and narrowed them to three. In Week 8 we separated facts from assumptions and studied stakeholder perspectives. In Week 9 I clarified the value laden terms in the case and refined my three issues into precise questions with named decision makers and ASME canons. This essay finishes that process: it answers the three questions and then turns to the constraints and solutions that the last steps of the framework ask for.

![Timeline of key 737 MAX decisions]({{ "/assets/images/mae4300-timeline.png" | relative_url }})

## Ethical issues and scope

### The ten issues I started with

In Week 7 I wrote ten questions that cover different kinds of ethical problems, each tied to ASME canons. They included whether engineers should sign off on a design that meets code but still seems unsafe (Canon 1), whether a cheaper material should be used if it shortens product life (Canons 1 and 4), whether engineers should assume users will read warnings instead of designing out the hazard (Canon 1), whether ambiguous test data should be framed as "passing" to meet a deadline (Canons 4 and 7), whether engineers should take work outside their field to keep a client happy (Canon 2), whether engineers should recommend a client they have a financial stake in (Canon 4), whether a plant should be built where pollution mostly affects a poor community (Canons 1 and 7), whether engineers should stay quiet when management overrides a safety concern (Canons 1 and 7), whether a product should be designed only for the "average" user (Canon 1), and whether engineers should exploit a regulatory loophole to boost performance or profit (Canons 1 and 4).

### The three I chose, and why they outrank the rest

I narrowed the list to three issues, which I refined in Week 9:

1. **Pilot assumptions and disclosure.** Before certification, should the engineers responsible for the MCAS safety assessment have required MCAS to be described in the manuals and covered in training, instead of assuming pilots would recognize and counter an uncommanded activation within seconds?
2. **Overruled concerns.** When managers set aside concerns about repeated MCAS activation from a single AoA sensor, should the engineers who raised them have escalated beyond the program, and eventually to the FAA?
3. **Delegated authority.** As FAA delegated representatives, should Boeing engineers have flagged the increase in MCAS authority from 0.6 to 2.5 degrees of stabilizer per activation for new FAA review?

My Week 7 feedback pointed out that I never said why these three matter more than the seven I left out, so I want to make that argument here. I used three tests.

**They are upstream.** Each of the three is a point where one decision maker, at one time, could have broken the chain that ended in the crashes. A plant built near a poor community or a conflict of interest in recommending a client are real ethical problems, but they are not part of this case. The material choice and product life question is about long term cost, not about an accident sequence.

**They cover different layers of the system.** Issue 1 is about a technical design assumption, Issue 2 is about power inside the organization, and Issue 3 is about the regulatory structure. Together they describe the 737 MAX as a sociotechnical failure rather than a broken part. Picking three issues from the same layer would have repeated one lens.

**They absorb the others.** "Designing for the average user" is really part of Issue 1, because the four second assumption described an average, alert, well informed pilot. "Framing ambiguous data as passing" is part of Issue 3, because the problem there is how the MCAS change was described to the FAA. Signing off on a design that meets code but may not be safe runs through all three. The issues I left out either sit outside the case or are already answered once these three are answered.

### Facts versus interpretations

My Week 9 feedback said I needed to separate what is documented from what is interpretation. This table is the evidence base I use for the rest of the essay.

| Documented fact | Interpretation or assumption built on it |
|---|---|
| MCAS took its input from only one of the airplane's two AoA sensors at a time [1], [2]. | That a single sensor was an acceptable risk depended on how the failure was classified and on how fast pilots were assumed to react. |
| Boeing's safety assessment assumed pilots would respond to an uncommanded stabilizer trim within about four seconds [2]. | That real crews, startled and facing several alarms at once, would meet that time. The NTSB found the assumption was not validated for that situation [2]. |
| In 2012 a Boeing test pilot in a simulator took more than ten seconds to respond to an MCAS activation and called the result catastrophic [1]. | How seriously that result was taken inside Boeing is not fully documented. |
| In 2016 MCAS was expanded to work at low speed and its authority was raised from 0.6 to 2.5 degrees per activation, and it could activate repeatedly. The safety analysis the FAA relied on was not updated to match [1], [9]. | Whether this was a deliberate omission or a gap between teams is disputed. The DOJ found that two Boeing technical pilots misled the FAA group that set training requirements [6]. |
| MCAS was not explained in the flight crew operations manual, and most pilots learned it existed only after the Lion Air crash [1]. | That leaving it out was driven by the training cost commitment is strongly supported by internal records, but it is still an inference about motive. |
| The AoA disagree alert did not work on most MAX airplanes, Boeing knew in 2017, and it planned to fix the issue in a 2020 software update [1]. | Whether an earlier fix would have changed either crash outcome is uncertain. |
| After Lion Air, an FAA risk analysis estimated that without a fix the MAX fleet could see about 15 more fatal crashes over its life, and the airplane kept flying [1]. | That the FAA was "captured" by Boeing is a common interpretation, but the same evidence also fits an under resourced regulator that trusted its delegation system too much. |

## Assumptions and definitions

The worksheet in Week 9 asked how Boeing, the victims' families, and the FAA would each define five value laden terms. My feedback said I named the perspectives but did not tie them to evidence or show how the definition changes the judgment. Here is the fuller version.

**Safety.** Boeing acted as if *safe* meant *certifiable*: the airplane met the applicable regulations and the failure analysis fell inside the required probability limits, given the assumed pilot response. The families define safe as an airplane that does not kill people under foreseeable conditions, including a single sensor failure on a routine flight. The FAA defines safety through its rules, but its rules are written to stand for the families' meaning. *How it changes the judgment:* under Boeing's definition, the engineers did their job and the crews failed to follow the runaway trim procedure. Under the families' definition, an airplane that can be brought down by one bad vane is unsafe no matter what the paperwork says, and responsibility moves upstream to the people who chose the design and the assumption. I adopt the families' definition, because ASME Canon 1 talks about the safety of the public, not compliance with a rule.

**Accountability.** For Boeing in 2019, accountability first meant fixing the software and defending the original design as compliant. Boeing's early public statements emphasized that pilots had a procedure that would have worked. For the families, accountability means someone answers for the decisions, which is why they pushed for criminal prosecution and for executives to testify. For the FAA, accountability is about oversight structures, which is why the reforms after the crashes focused on ODA rules [7]. *How it changes the judgment:* if accountability only means fixing the bug, then the 2020 return to service closes the case. If it means answering for decisions, then the three issues in this essay are exactly the questions that must still be answered.

**Diligence.** Boeing could argue it was diligent: it ran a system safety assessment, flight tested MCAS, and followed the certification process. The families would say diligence means testing the actual failure case, a stuck AoA sensor with repeated activation and a startled crew, which the 2012 simulator result shows was knowable [1]. The FAA would define diligence as review proportional to risk, and its own reviewers later said they did not fully understand MCAS's final design [1]. *How it changes the judgment:* a process definition of diligence clears almost everyone, and an outcome or risk based definition makes the 2016 change the central failure.

**Reliability.** Boeing's reliability argument was statistical: a single AoA sensor failing is rare. The families see reliability as the whole system working when one part fails, which a single sensor design cannot promise. The FAA thinks of reliability in failure probability terms, the same framework Boeing used. *How it changes the judgment:* if reliability means component failure rates, MCAS looked acceptable. If it means fault tolerance, a single point of failure on a flight control system is a design defect, and the redesign that compares both sensors is the admission of it.

**Integrity.** For Boeing, integrity in practice meant meeting commitments to customers, including the training cost promise. For the families, integrity means telling pilots and regulators the truth about how the airplane behaves. For the FAA, integrity is about whether the documents it receives are complete and accurate. *How it changes the judgment:* if integrity means keeping promises to customers, leaving MCAS out of the manual can look loyal. If it means honesty to the people who rely on your statements, it is a direct violation of Canon 7.

The pattern across all five terms is the same. Boeing's definitions are procedural and inward facing, the families' are outcome based and outward facing, and the FAA sits in between because its rules are supposed to translate the public's meaning into procedure. Most of the ethical failure in this case lives in the gap between "we followed the process" and "the process produced a safe airplane." In the analysis below I use the outcome based definitions, because the ASME code is written around the public, not around the process.

## Ethical analysis

For each issue I identify who held decision authority, when, and what they knew at the time, then apply the ASME canons, rank the conflicting duties with a reason, and consider legal and long term effects. The four canons I use are Canon 1 (hold paramount the safety, health, and welfare of the public), Canon 2 (perform services only in areas of competence), Canon 4 (act as faithful agents or trustees for employers while avoiding conflicts of interest), and Canon 7 (issue public statements only in an objective and truthful manner) [8].

### Issue 1: Pilot assumptions and disclosure

**The question.** Before the MAX was certified, should the engineers responsible for the MCAS safety assessment have required MCAS to be described in the flight manuals and covered in training, instead of assuming pilots would recognize and counter an uncommanded activation within seconds?

**Who decided, when, and with what information.** The decision makers were Boeing's system safety and flight controls engineers who wrote and approved the MCAS assessment, along with the 737 MAX program leadership and technical pilots who set the training approach. The key window was 2016 to March 2017, when MCAS was expanded and the FAA certified the airplane. At that time they had the 2012 simulator result showing a response over ten seconds, knowledge that the expanded MCAS could fire repeatedly from one sensor, and an existing runaway trim procedure they believed pilots could use. Boeing also asked the FAA to remove references to MCAS from pilot materials, and the FAA agreed [1].

**Stakeholders.** Primary: passengers and pilots, who carry the risk and had no say. Secondary: airlines, who paid for the airplane and trained to Boeing's materials; the FAA; Boeing employees and shareholders.

**Canons applied.** Canon 1 applies because the safety case depended on a human response that the people being relied on were never told to expect. You cannot count on a pilot to counter a system they do not know exists. Canon 7 applies because the flight manual is the manufacturer's statement to its users about how the airplane behaves, and a manual that leaves out a system able to drive the nose down is not objective and truthful. Canon 2 applies in a quieter way: the four second figure is a human factors claim, and the NTSB found it was not validated against realistic multi alarm conditions [2], so the engineers were making an assumption outside what their analysis could support. Canon 4 pulls the other way, because keeping training minimal was a real employer interest and a contractual promise.

**Conflict and ranking.** The conflict is Canon 1 and 7 against Canon 4. I rank them 1, then 7, then 4, for three reasons. First, the code says safety is *paramount*, which is a ranking word, not just one duty among others. Second, the people at risk never consented to the trade. Passengers did not know MCAS existed, so the training savings were paid for with risk placed on third parties. Third, Canon 4 is about being a *faithful* agent, and a faithful agent protects the employer's real long term interest. The grounding, compensation, and lost orders cost Boeing tens of billions of dollars, far more than any simulator training would have. So the ranking is not even a close call once you count the employer's actual interest instead of the short term schedule.

**Legal and long term factors.** Legally, the certification rules require a failure analysis that is supportable, and the DOJ's 2021 deferred prosecution agreement, with more than 2.5 billion dollars in penalties and compensation, was built specifically on misleading the FAA group responsible for pilot training requirements about MCAS [6]. The long term precedent is worse: if a manufacturer can decide what pilots need to know based on training cost, the manual stops being a safety document and becomes a sales document.

**Answer.** Yes. The engineers responsible for the safety assessment should have required MCAS to be disclosed and trained, and should have refused to rely on the four second assumption for a repeating, single sensor system once the 2012 simulator result existed.

### Issue 2: Overruled concerns and escalation

**The question.** When managers set aside concerns about repeated MCAS activation from a single AoA sensor, should the engineers who raised them have escalated beyond the program, and eventually to the FAA?

**Who decided, when, and with what information.** Two sets of people made decisions here. Program managers decided not to add the proposed protections. Individual engineers decided whether to push further. Reporting after the crashes showed that around 2014 a Boeing flight deck engineer's group proposed a backup airspeed system that draws on several sensors, and a manager declined to pursue it because of cost and the chance it would require more pilot training. That system was not MCAS, but it shows how the same cost and training pressure shaped safety decisions on the program. The engineer filed an internal ethics complaint only in 2019, after both crashes, and said he had waited because he feared retaliation [10]. The House investigation documented other concerns that were raised and not acted on [1]. The information became much stronger over time. Before October 2018, the hazard was a prediction. After Lion Air, the hazard was a fact: Boeing knew MCAS had driven an airplane into the sea, and the FAA's own analysis predicted more crashes, yet the airplane kept flying for almost five months [1].

**Stakeholders.** Primary: passengers and pilots. Also the engineers themselves, whose careers were at risk if they escalated, and their families.

**Canons applied.** Canon 1 is again the main duty. The NSPE code, which our course also covered, says it directly: engineers whose judgment is overruled where life is endangered should notify "such other authority as may be appropriate" [11]. Canon 4 is the pull toward keeping disagreements inside the company. Canon 7 matters if escalation happens, because any report has to be accurate and limited to what the engineer actually knows.

**Conflict and ranking.** The conflict is employer loyalty against public safety, and again Canon 1 comes first. But this issue needs a more careful ranking than Issue 1, because escalation to a regulator is a serious act. I used the whistleblowing conditions from De George, which we discussed in class [12]: the harm must be serious, the engineer must have reported it internally first, the engineer should have documented evidence, and there should be good reason to think going outside will actually prevent the harm. Before Lion Air, an engineer who had been overruled met the first two conditions and maybe the third, so the duty was to escalate internally in writing, through the ethics and safety channels, and to keep records. After Lion Air, all four conditions were met. The harm had happened once, the evidence was public, and the airplanes were still in service. At that point the duty to go to the FAA was strong.

**Legal and long term factors.** Aviation employees who report safety concerns to the FAA have federal whistleblower protection under the AIR21 law, so the legal risk of escalation was lower than the career risk. The fact that an engineer still waited until after two crashes, out of fear of retaliation, shows that legal protection alone is not enough. The long term factor is the one Diane Vaughan described for the Challenger disaster: when concerns are raised and quietly set aside again and again, the organization starts treating the risk as normal [13]. Each silent decision makes the next one easier. The precedent of silence is the most dangerous outcome of this issue, because it carries into every future program.

**Answer.** Yes. Engineers who were overruled should have escalated internally in writing, and once Lion Air confirmed the hazard, they had a duty to take it to the FAA if Boeing did not act.

### Issue 3: Delegated authority

**The question.** As FAA delegated representatives, should Boeing engineers have flagged the increase in MCAS authority from 0.6 to 2.5 degrees of stabilizer per activation as a change requiring new FAA review?

**Who decided, when, and with what information.** Under the Organization Designation Authorization (ODA) system, Boeing employees act as FAA authorized representatives and make compliance findings on the FAA's behalf [1], [5]. The engineers in these roles, and the Boeing ODA leadership above them, decided how the 2016 MCAS change was reported. FAA engineers decided how much to re review. The decision window was 2016 to early 2017. The representatives knew the new authority and the low speed operation. The safety assessment the FAA relied on still described the earlier, weaker version [9], and FAA technical staff later told investigators they were not fully aware of the final design [1].

**Stakeholders.** Primary: passengers and pilots. Secondary: the FAA, whose oversight depends on the honesty of its delegates, and the public's trust in certification in general, including for other manufacturers.

**Canons applied.** Canon 1 applies because a fourfold increase in authority on a single sensor system is the kind of change that safety review exists to catch. Canon 7 applies with extra force, because a delegated representative's statements to the FAA are effectively the regulator's own findings. Canon 2 applies to the FAA side: the agency delegated because it lacked the staff and expertise to review everything, and a regulator that cannot evaluate a design should not certify it without knowing what it is missing. Canon 4 is the conflict, because a new review could have delayed certification and threatened the training plan.

**Conflict and ranking.** I rank this 1, then 7, then 4. My Week 9 feedback asked whether my hierarchies always apply or only here. Canon 1 over Canon 4 applies to any safety critical system. Canon 7 over Canon 4 is specific to delegated roles. A normal engineer's main audience is the employer. A delegated representative wears two hats, and when the two conflict, the regulatory hat has to win, because otherwise the delegation system is just the manufacturer certifying itself.

**Legal and long term factors.** After the crashes, Congress passed the Aircraft Certification, Safety, and Accountability Act in December 2020, which added protections for delegated staff against pressure from their employer and required more disclosure of safety critical information to the FAA [7]. That law is basically a legal answer to Issue 3. The long term precedent is about the whole aviation system: certification only works if regulators can trust what manufacturers tell them, and the MAX damaged that trust internationally. Other regulators did not simply follow the FAA when the MAX returned to service, and conducted their own reviews [5].

**Answer.** Yes. The 2016 change should have been flagged for new FAA review, and the safety assessment should have been updated to describe the system as built.

## Constraints and solutions

The last part of the framework asks what constraints the decision makers actually faced and what solutions would address the issues within those constraints. It is easy to say "they should have done the right thing." It is harder, and more useful, to say what would have made the right thing possible.

### Constraints

* **Competitive and schedule pressure.** The MAX was a response to the A320neo, and every month of delay was lost sales.
* **The commonality promise.** The training cost commitment to Southwest and the business case built on a shared type rating made any disclosure that might trigger simulator training feel like a financial threat.
* **Regulatory structure.** The FAA did not have the staff to review every system in detail, so it depended on ODA, which put Boeing employees in a conflicted position by design.
* **Organizational silos and hierarchy.** Information about the 2016 MCAS change did not flow cleanly between flight controls, safety, training, and certification groups, and engineers who raised concerns faced managers who controlled their careers.
* **Assumed human performance.** Industry practice used standard pilot response times that were not validated for startling, multi alarm situations [2].

### Solutions

**Design level.** Design out the hazard instead of relying on pilots to counter it. Boeing's own fix does this: MCAS now compares both AoA sensors and will not activate if they disagree, activates only once per high AoA event, and can never command more nose down trim than the pilot can overcome with the control column [5]. Those three changes answer Issue 1 directly and show that the safer design was technically simple. That is a strong sign that the original design was a choice, not a constraint.

**Information level.** Treat the flight manual and training as part of the safety system. The return to service required MCAS to be described to pilots and required simulator training [5]. As a general rule, any automated system that can move a flight control surface should be disclosed to the people expected to respond to it.

**Organizational level.** Give engineers a safety reporting channel that is independent of program management, and track how concerns are closed. Boeing created a permanent aerospace safety committee on its board after the crashes. The real test is whether an engineer in the position of Issue 2 can now be heard without risking a career.

**Regulatory level.** Keep delegation, since the FAA cannot realistically do everything itself, but protect delegates from employer pressure and require significant design changes to be re reviewed. The 2020 law moves in that direction [7]. I would add that changes to human performance assumptions should automatically count as significant.

**Individual level.** For me as a future engineer, the lessons are practical. Document concerns in writing. Know the escalation path before I need it. Do not accept an assumption about a person's response time as a substitute for designing out a failure. I see the same principle in combat robotics, which I help lead at Cornell. Our robots are required to fail safe, so the weapon and drive shut down automatically if the radio signal is lost. We do not rely on the driver noticing and reacting in time, because people under stress do not react the way the analysis assumes. MCAS violated that principle on a system carrying hundreds of people.

## Conclusion

The 737 MAX is not a story about one bad sensor. It is a story about three decisions made upstream by people who had enough information to decide differently: to rely on pilots to counter a system they were never told about, to set aside concerns about a single point of failure, and to let a major change pass without the regulator fully understanding it. Each decision looked defensible under a procedural definition of safety, diligence, and integrity. Each one fails under the outcome based definitions that the ASME code actually uses when it says the public's safety is paramount.

Working through the Luegenbiehl framework changed how I think about engineering ethics. At the start, my questions were broad, like whether engineers should resist pressure. By the end they were specific: which engineer, at what point, knowing what, should have done what. That specificity is what makes an ethical question answerable, and it is also what makes it uncomfortable, because the answer points at real decisions that real engineers could have made. The fix Boeing eventually shipped shows that the safer design was within reach the whole time. The hard part was never the engineering. It was deciding that the public came first when the schedule, the contract, and the hierarchy all pointed the other way.

## References

[1] U.S. House Committee on Transportation and Infrastructure, *Final Committee Report: The Design, Development and Certification of the Boeing 737 MAX*, Sept. 2020.

[2] National Transportation Safety Board, *Assumptions Used in the Safety Assessment Process and the Effects of Multiple Alerts and Indications on Pilot Performance*, Safety Recommendation Report ASR 19 01, Sept. 2019.

[3] Komite Nasional Keselamatan Transportasi (Indonesia), *Final Aircraft Accident Investigation Report, PT. Lion Mentari Airlines Boeing 737 8 (MAX), PK LQP*, Oct. 2019.

[4] Ethiopian Aircraft Accident Investigation Bureau, *Final Report on the Accident of Ethiopian Airlines Flight ET302, Boeing 737 8 (MAX), ET AVJ*, Dec. 2022.

[5] Federal Aviation Administration, *Summary of the FAA's Review of the Boeing 737 MAX: Return to Service of the Boeing 737 MAX Aircraft*, Nov. 2020.

[6] U.S. Department of Justice, "Boeing Charged with 737 Max Fraud Conspiracy and Agrees to Pay over $2.5 Billion," press release, Jan. 7, 2021.

[7] Aircraft Certification, Safety, and Accountability Act, enacted in the Consolidated Appropriations Act, 2021, Pub. L. 116 260, Dec. 2020.

[8] American Society of Mechanical Engineers, *Code of Ethics of Engineers*.

[9] D. Gates, "Flawed analysis, failed oversight: How Boeing, FAA certified the suspect 737 MAX flight control system," *The Seattle Times*, Mar. 17, 2019.

[10] Reporting on engineer Curtis Ewbank's internal ethics complaint, *The New York Times* and *The Seattle Times*, Oct. 2, 2019.

[11] National Society of Professional Engineers, *NSPE Code of Ethics for Engineers*, Rule II.1.a.

[12] R. T. De George, "Ethical Responsibilities of Engineers in Large Organizations: The Pinto Case," *Business and Professional Ethics Journal*, vol. 1, no. 1, 1981.

[13] D. Vaughan, *The Challenger Launch Decision: Risky Technology, Culture, and Deviance at NASA*. Chicago, IL, USA: Univ. of Chicago Press, 1996.

[14] H. C. Luegenbiehl, Framework Steps 9 and 10, MAE 4300 course materials, Cornell University, Fall 2026.

[15] M. Anazco, Week 7 and Week 9 In Class Activity Worksheets, MAE 4300, Cornell University, Fall 2026.
