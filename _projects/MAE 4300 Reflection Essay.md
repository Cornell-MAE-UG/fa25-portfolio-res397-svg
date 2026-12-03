---
layout: project
title: "MAE 4300 Reflection Essay"
subtitle: "Boeing 737 MAX And Engineering Ethics"
image: assets/images/materials-final/MAXnormalwithmark.png
tags: [materials, fem, analysis]
---
The two Boeing 737 MAX crashes killed 346 people, and the main lesson I took from them is that a design can pass certification and still be unsafe. On both Lion Air 610 and Ethiopian 302, a flight control software called MCAS repeatedly pushed the nose down after reading bad data from a single angle of attack sensor. Over Weeks 7 to 9 of MAE 4300 I worked through this case using the Luegenbiehl framework. This essay pulls that work together and finishes with the last two steps, practical constraints and how the problems could have been avoided.
In Week 7 I selected three ethical questions that investigate what directly led to the crashes.
Hiding MCAS from pilots. Should Boeing have removed MCAS from the pilot manual to avoid training costs and delays?
Expanding MCAS beyond its design. Should MCAS have been extended to new conditions without the people who designed and reviewed it being fully informed?
A schedule set by executives. Should business leaders racing to match the Airbus A320neo have set the timeline instead of the engineers who understood the design?
My Week 8 facts showed a chain of small decisions where information was missing or withheld. MCAS was added to offset the nose-up tendency of the larger LEAP-1B engines so the MAX could keep its 737 type rating. During flight testing it was expanded to low speeds and given more authority, but according to the DOT Inspector General, Boeing never submitted documents describing the change. MCAS still relied on one sensor. On the Lion Air flight it activated more than 20 times while other false alerts buried the real problem.
The NTSB found that Boeing's safety assessment assumed pilots would respond correctly within seconds and never tested how they would react to several alerts at once. Meanwhile Boeing had promised Southwest $1 million per aircraft if simulator training was required. Where facts were missing, I made reasonable assumptions. For example, since the hazard classification never changed after the expansion, I assumed the single-sensor design was never seriously re-reviewed.
Week 9 showed me that words like "demand" and "impact" mean different things to different stakeholders. To Boeing, demand meant delivering a competitive plane quickly. To the victims' families, it meant deadlines placed ahead of safety. Whoever controls the definition also controls which risks get taken seriously.
I then weighed the ASME canons. Hiding MCAS set Canon 4, loyalty to the employer, against Canon 1, public safety, and Canon 7, truthfulness. Expanding MCAS raised a Canon 2 competence problem because the people approving it did not fully understand the new system. The rushed schedule again pitted Canon 4 against Canon 1. In every case Canon 1 takes precedence, and I believe that holds for any life-critical system.
Some constraints help explain the choices of individual engineers. They faced heavy schedule pressure and often saw only one piece of the system. Under the FAA's delegation system, some did certification work for the FAA while being paid by Boeing. Speaking up could also have risked their jobs.
These constraints partly excuse engineers in narrow roles. They do not excuse leaders who set the schedule or people who knew MCAS had changed and kept it out of the manual. A constraint the organization created cannot be its own excuse.
Most of these problems could have been avoided with choices that were technically and financially possible at the time.
Redundancy. MCAS should have compared both angle of attack sensors, which the redesign after the crashes showed was feasible.
Re-assessment. When MCAS gained more authority, its safety review should have been redone and sent to the FAA.
Realistic testing. Testing with every alert a pilot might face at once would have shown that a few seconds was not a realistic reaction time.
Honesty with pilots. Pilots should have been told MCAS existed and trained to handle it.
A safe way to escalate. Engineers need the authority to slow a schedule when safety is in question.
The biggest thing I learned is that meeting regulations is the minimum, not proof of safety. As a mechanical engineer, I want to make sure that when a design changes, the analysis changes with it. I also want the people who depend on my work to know how it behaves when it fails.
Ethical failures rarely come from one bad decision. They build up through pressure and small compromises that each seem reasonable at the time. The Luegenbiehl framework gave me a way to slow down and separate facts from assumptions. When safety conflicts with schedule or cost, Canon 1 comes first.

#### Sources
National Transportation Safety Board, Safety Recommendation Report ASR-19-01, Assumptions Used in the Safety Assessment Process and the Effects of Multiple Alerts and Indications on Pilot Performance, September 19, 2019.
U.S. Department of Transportation Office of Inspector General, Timeline of Activities Leading to the Certification of the Boeing 737 MAX 8 Aircraft and Actions Taken After the October 2018 Lion Air Accident, Report No. AV2020037, June 29, 2020.
PBS FRONTLINE, Boeing's Fatal Flaw, documentary, and the MAE 4300 summary report based on it.
H. Luegenbiehl, Case Study Procedure and Guided Analysis, Appendices II and III, MAE 4300 course reading.
ASME Code of Ethics of Engineers, Fundamental Principles and Canons.


<div class="image-wrapper-large">
  <img src="{{ site.baseurl }}/assets/images/materials-final/Gauge.jpg" alt="Gauge footprint overlay" class="project-image" style="width:100%;">
</div>
