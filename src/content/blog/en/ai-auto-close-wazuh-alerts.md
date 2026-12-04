---
title: "When an AI agent is allowed to close a Wazuh alert"
date: "2026-12-03"
description: "Elastic's SOC lets agents auto-close a narrow slice of cases. Here is that design rebuilt around Wazuh: close the case and keep the alert, require five plain gates, and let only human decisions count as history."
tags: ["Security", "Wazuh", "Artificial Intelligence", "Detection Engineering"]
image: "/images/blog/covers/wazuh-ai-auto-close.png"
lang: "en"
translation: "cierre-automatico-alertas-wazuh-ia"
---

Most SOC teams eventually ask the same question about AI triage: not whether a model can write a decent investigation note, but whether it should be allowed to close anything without a person. The usual answers are "never" or "when it is confident", and both are too vague to build on.

[Maggie Musquez at Elastic Security Labs](https://www.elastic.co/security-labs/blog/ai-alert-triage-auto-close-soc-cases) published a concrete answer on 3 December 2026, in *How Elastic's SOC decided to let AI close 12% of cases on its own*. Their agents now close a narrow class of cases with no analyst, and the post explains exactly which conditions have to hold, where the confidence threshold came from, and how an auditor can retrace the model's work. It is the most useful write-up I have seen on the boundary between "AI assists" and "AI decides".

Their stack is Elastic Security, Kibana cases, and Elastic's agent tooling. Mine is Wazuh. I have not built this, and none of the figures below are my measurements. What I want from the article is the design, and then to ask what each piece becomes when the platform is Wazuh: a manager that writes alerts, an indexer that stores them, no built-in case system, and rules that can also be used, dangerously, to make alerts disappear.

## What Elastic decided

The numbers in this section are Elastic's, from their own SOC, not mine.

Elastic reports that their AI alert triage agents now close 12% of SOC cases with no analyst, and that analysts clear another 16% with a single click on a button that confirms the AI was right. The heading they put on that result is that less than 30% of their cases are now manually triaged.

They also report a more detailed split for the previous month. Of the cases that reached the analyst queue after merging and filtering, 71% were closed or directly supported by AI and automation:

| Share of the analyst queue | What Elastic reports |
| --- | --- |
| 28% | Resolved by AI triage with little or no manual work: 12% auto-closed with no analyst, and 16% closed with one click |
| 19% | Closed with AI assistance, with analysts querying cases and alerts in plain language through their internal IR MCP server |
| 24% | Handled by other automation: 11% closed after the user confirmed the activity was theirs, and 13% merged by analysts |
| 71% | Closed or directly supported by AI and automation, the three rows above |

The same article points back to Part 1 of their series, where they say they took AI alert triage from 60% to 92% accuracy. That figure is theirs, from the earlier post, not a result I measured and not the 30-day confidence study below.

The rule behind the 12% is deliberately narrow. A case auto-closes only if all five of these are true:

- The alert is medium severity.
- The investigation agent's verdict is benign.
- The agent's confidence is 90% or higher.
- The rule is common, meaning it has fired at least three times in the last 30 days.
- At least 90% of the last 50 cases for that rule were closed by analysts as false positive or benign.

Two more design choices matter as much as the thresholds. The final check is a plain `IF` condition plus API calls, not another agent, so there is no room for interpretation. And auto-closed cases never count as history for later alerts, so every auto-closure traces back to something an analyst decided by hand.

## Close the case, not the alert

The first thing I would change for Wazuh is the verb. Elastic closes a case: the alert and its evidence remain in the platform, and the case carries a tag and a note that says it was closed by AI. Wazuh has no equivalent object. It generates alerts, writes them to `alerts.json`, and ships them to the indexer. Cases live somewhere else: DFIR-IRIS, TheHive, a ticketing system, or the dashboard workflow you have built around saved queries.

That matters because Wazuh offers a second, much more dangerous way to "close" something. A rule at level 0 is ignored: the event is processed and then no alert is produced. A CDB list lookup can feed that decision. Done with care, it is a good tuning tool. Done as the output of an AI verdict, it removes evidence, and it does so before any analyst sees the volume of what was dropped.

My rule would be this: the AI is only ever allowed to close the case in the system that holds cases. The alert stays in the indexer, unmodified. Any change to the ruleset, including a level 0 override or a new CDB entry, is a separate, human-reviewed change that happens later, with the AI's history as one input. This is the same split I argued for in [the evidence-first Wazuh assistant](/en/blog/evidence-first-ai-soc/): the model gets read access and writes a recommendation, and it does not edit the thing that produces the evidence.

<figure>
  <img src="/diagrams/wazuh-autoclose-gates.svg" alt="Wazuh agents feed the manager, which writes alerts to the indexer. A triage layer pre-filters alerts, runs a read-only triage agent, and keeps analyst-closed case history. A plain script checks five gates: level band and benign verdict, AI confidence of 90 percent or higher, and a common rule with at least 90 percent past benign closes. If all five are true the case is tagged and closed with a chat summary. If any gate is missed the case goes to the analyst queue. The alert stays indexed and no level 0 rule is created." width="1076" height="850" style="width: 100%; height: auto;" />
  <figcaption>Elastic's five-gate design, redrawn for Wazuh. The triage layer sits outside Wazuh and only reads from it. The gate is a plain script, and a pass closes the case, never the alert. This is a design drawing, not a screenshot of a deployed pipeline.</figcaption>
</figure>

## The five gates, mapped to Wazuh

Each of Elastic's conditions has a Wazuh counterpart, though not always a tidy one.

**Severity.** Elastic starts with medium severity only, because their analysts already review medium, high, and critical, and low is informational. In Wazuh the natural field is `rule.level`. I would not copy a number from anyone else's environment. Pick the band your team already treats as routine, and take rules that must always have a human out of it explicitly. Elastic does this with a `NO_AUTOCLOSE` tag and by raising the severity of detections that always need a person. In Wazuh a rule group or a field in your case system can play the same role.

**Verdict.** The triage agent has to produce a verdict from a closed set, and only benign verdicts qualify. A suspicious verdict never auto-closes. Make the output schema strict and treat a missing or malformed field as "not benign".

**Confidence.** I will come back to this one, because it is the gate most likely to give false comfort.

**Uniqueness.** Elastic calls a rule rare when it has produced fewer than three cases in the last 30 days, and sends rare alerts to an analyst because there is no baseline to close against. In Wazuh this is a count of alerts grouped by `rule.id` over 30 days in the indexer, ideally also scoped by agent group or environment.

**Past benign rate.** This is the share of the last 50 closed cases for that rule that an analyst closed as false positive or benign. It cannot come from Wazuh, because Wazuh does not know what analysts decided. It has to come from the case system, which means your analysts have to close cases with a structured reason, not free text.

The point of making the gate a script is that every skipped auto-close can log which condition failed. Elastic's workflow writes the value of each threshold when it declines, and I would do the same: when a close is skipped, the first question is always which gate said no.

## A confidence number has to be earned

A language model will give you a number if you ask for one. That number is not a probability until you have checked it against what analysts later decided.

What Elastic did well is attach meaning to the scale inside the prompt. Their benign tiers are tied to evidence the agent must show: below 90% means unfinished steps or a need for user confirmation, 90 to 94% requires all investigation steps to have completed with non-empty results plus near-match past cases, and the top tiers require a prior analyst-closed case for the same rule with the same entity and behavior. Closures noted as unconfirmed, merged, batch-closed, or auto-closed do not qualify. A "90%" is therefore closer to "this checklist passed" than to a feeling.

Then they measured it. Over 30 days they compared the agent's verdict with what an analyst independently decided, using four case fields: the analyst's close reason, a flag the analyst sets when the AI was wrong, the AI verdict, and the AI confidence. A case counts as correct when the verdict matches the analyst's outcome and the AI Incorrect flag is not set. Their write-up says that above 90% confidence the agents are almost always correct, that accuracy is not 100%, and that the exact threshold depends on a team's tolerance for error.

The published chart is a table titled "Correctness by AI Confidence". Its alt text states that AI alert triage was 98.1% accurate at 90%+ confidence. The screenshot shows two rows from that 30-day set. I am quoting those rows as published. The query in the article also groups confidence 100, 70, and all, but those rows are not in the image, so I will not invent them.

| Confidence | Benign (correct / wrong) | Benign accuracy | Suspicious (correct / wrong) | Overall accuracy |
| --- | ---: | ---: | ---: | ---: |
| 90 | 102 / 2 | 98.1% | 1 / 0 | 98.1% |
| 80 | 358 / 30 | 92.3% | 4 / 0 | 92.3% |

The 90 row is the one the alt text describes as 90%+ confidence: 102 benign cases agreed with the analyst, 2 did not, and the single suspicious case at that grouping was correct, for 98.1% overall. The 80 row is larger, 358 benign correct and 30 wrong, plus four suspicious cases all correct, for 92.3% overall. In the FAQ, Elastic also says they have seen very similar correctness rates among malicious cases (90%+). The suspicious counts in the table are small, which is why I am including them rather than leading with 100%.

Elastic does not publish a hours-saved or minutes-per-case figure in this article. What they do say is that every well-understood, repetitive alert the AI closes gives an analyst more time for the cases that need human judgment.

For Wazuh I would require the same loop before a single close is allowed: record the AI verdict and confidence on every case in shadow mode, let analysts close as they would anyway, and compare. The threshold is a result of that comparison, not an input. If the first month shows that 90% is not accurate enough for your rules, the answer is a higher gate, a narrower band, or no auto-close.

There is a trap I wrote about in [my post on user context in LLM triage](/en/blog/llm-context-in-soc-triage/). In Kulkarni's lab, the model closed a domain-group enumeration by an administrator because the role and working hours fit, while its own note said confidence was only medium because the host was shared. A fluent justification is not the same as evidence. The Elastic design handles that case structurally: the confidence tiers demand matching history and completed steps, and the prompt contains a line telling the agent not to assume benign from history alone when the current behavior differs.

## History has to be human

The most important sentence in Elastic's article, in my view, is the quiet one: auto-closed cases never count as history. If a model's close can become the precedent for the next close, an early mistake compounds. Each new alert that resembles it looks like confirmation, and no person is ever in the loop again.

The consequence is a deliberate cold start. The first time a rule fires, the agent usually cannot reach 90% because there is no analyst-closed match, so a person reviews it. Auto-closing only begins when similar cases follow a human closure, and the volume it handles is bounded by what analysts have already seen.

<figure>
  <img src="/diagrams/wazuh-autoclose-history.svg" alt="An unfamiliar Wazuh rule fires and an analyst closes the case with a reason and an AI-incorrect flag, which adds it to closed-case history. The triage agent's benign confidence scale rises from under 90 percent to 90 to 94 percent when all steps are done to 95 to 99 percent when the same rule, entity and behavior match a past analyst-closed case. Prompt guardrails constrain the scale: behavior must match, null results fail, and weak closures do not count. At 90 percent and benign the case auto-closes, but auto-closed cases are excluded from history and every closure keeps a query trail and playbook steps for audit." width="1076" height="850" style="width: 100%; height: auto;" />
  <figcaption>The loop that keeps auto-closing honest. Only analyst decisions feed the history the agent reasons from, and auto-closed cases are explicitly excluded. The confidence tiers are Elastic's; they are a starting point to recalibrate, not values to copy.</figcaption>
</figure>

In Wazuh terms, I would store the case outcome with a structured field for who closed it: an analyst, or the pipeline. The history query then filters on analyst-closed only. If your case system cannot distinguish them, fix that before building anything else.

## Showing the work

Elastic added an audit step before they allowed auto-closing: every query the agent ran goes into the case comments with why it was run and what it returned. They call it the ES|QL Investigation Trail, and they also have the agent list which steps from the detection's investigation guide it completed and which remain.

Wazuh rules do not ship with investigation guides, so there is a prerequisite here that has nothing to do with AI. The rules in your auto-close band need a playbook: the lookups an analyst would do, the expected results, and the result that means "stop". That is the [detection-to-response work](/en/blog/detection-driven-incident-response/) most teams skip, and it is the cheapest way to make a model's checklist mean something. A rule that has no playbook should not be in the band.

The trail is the same idea with Wazuh data: each indexer query or Wazuh API call, the reason for it, and the result, written into the case in the order they ran. An empty result should be recorded as empty and should not count as a completed step. It has to be possible for a person to read the comment and disagree with the model without re-running the investigation.

The agent also needs credentials to read from the indexer and the API. That is the problem I covered in [the credentials series](/en/blog/keeping-credentials-out-of-ai-agents/). Give it a read-only role scoped to the indexes and endpoints it needs, and do not let it hold a token that can change rules or run active response.

## Where suppression belongs

Auto-closing and tuning are different jobs, and Elastic keeps them separate. They tag auto-closed cases so the detection team can see which rules are closed often, and the plan is to review those patterns as tuning candidates. That is the right place for Wazuh's suppression tools, with a person in the loop.

When a rule is consistently benign for a specific, understood reason, a narrowly scoped override is usually better than a model closing the same alert forever. For example, an approved scanner probing SSH can be handled with a CDB list and a child rule that ignores the alert only for that source:

```xml
<group name="local,triage,">
  <rule id="100210" level="0">
    <if_sid>5710</if_sid>
    <list field="srcip" lookup="address_match_key">etc/lists/approved-scanners</list>
    <description>Reviewed as benign: approved scanner probing SSH.</description>
  </rule>
</group>
```

The list file holds one `key:value` entry per line, for example `192.0.2.10:`, and has to be declared in the `<ruleset>` section of the manager configuration. I have taken the syntax from the ruleset reference and have not run this snippet, so treat it as the shape of the change rather than a tested one. What I would insist on is the process around it: the change comes from a reviewed pull request, it names an owner and a reason, and it is narrow enough that the scanner is the only thing hidden.

## What I would not automate

Elastic says it plans to go in the other direction for high-confidence suspicious cases: isolating hosts and resetting sessions. Wazuh has active response for that kind of action, scripts that run on an agent or manager when a rule matches. I would be cautious here. A false positive that closes a case costs an analyst a second look later. A false positive that disables an account or blocks an address costs a user their work. I would keep model-driven containment as a suggestion with one-click approval until the benign side has a long, boring record, and I would keep it out of the first iteration entirely.

I would also not widen the severity band quickly. Elastic extends it only after the medium tier looks good, and they keep the no-auto-close tag for anything that always needs a human.

## How I would start

1. Pick one band of rules that already have playbooks and a steady volume of benign closures.
2. Run the triage agent in shadow mode for several weeks. It records a verdict, confidence, and query trail on every case, and closes nothing.
3. Compare its verdicts with analyst closures per confidence bucket, and set the threshold from that, not from a published number.
4. Turn on the script gate for one rule, with a skip log that names the failed condition, and let analysts review every auto-closed case for the first few weeks.
5. Only then review the frequently auto-closed rules as tuning candidates, through the normal change process.

<aside role="note" style="margin-block: 2rem; padding: 1rem 1.2rem; border: 1px solid var(--post-line); border-radius: 14px; background: color-mix(in srgb, var(--post-accent) 7%, var(--post-surface));">
<p style="margin: 0 0 0.35rem; font-family: var(--font-display); font-size: 0.78rem; font-weight: 700; letter-spacing: 0.04em; text-transform: uppercase; color: var(--post-accent);">Still to record</p>
<p style="margin: 0; font-size: 0.98rem; line-height: 1.6; color: var(--post-text);">I have not run this pipeline against my own Wazuh lab. When I do, I will record the accuracy of the agent's verdicts per confidence bucket against analyst closures in shadow mode, which rule band is common and benign enough to be worth gating, how many alerts the pre-filter and dedupe steps remove before the agent sees them, whether the Wazuh API or indexer query trail is readable enough for an analyst to disagree with, and whether the CDB list and level 0 rule snippet above loads and behaves as described on my manager version.</p>
</aside>

The design in this post comes from Maggie Musquez's article, [How Elastic's SOC decided to let AI close 12% of cases on its own](https://www.elastic.co/security-labs/blog/ai-alert-triage-auto-close-soc-cases), including the five conditions, the confidence scale, the history rule, and every percentage quoted above. The Wazuh mapping, the case-not-alert rule, and the shadow-mode rollout are my reading of how to carry it across. If you want a prerequisite before any of this, start with [a maturity check of your detection engineering](/en/blog/detection-engineering-maturity-model/): a model can only close alerts safely where the detections and their playbooks are already in good shape.
