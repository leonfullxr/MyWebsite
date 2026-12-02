---
title: "Detection as code when the SOC has more than one platform"
date: "2026-11-02"
description: "A multi-platform SOC cannot keep one rulebook in the SIEM console. Content packs, one production branch, and native artifacts per platform are a better unit of delivery than a branch or repository per customer."
tags: ["Security", "Detection Engineering", "Wazuh"]
image: "/images/blog/covers/detection-as-code.png"
lang: "en"
translation: "deteccion-como-codigo-multiplataforma"
---

Detection as code is no longer a niche practice. A team that keeps rules in git, reviews them in a pull request, and deploys them through a pipeline gets a straight answer to a question every SOC eventually asks: what is running in production, who changed it, and whether the change was tested. Style checks, unit tests, and automated deploys reduce the drift that appears when someone edits a correlation in the console and forgets to tell the next shift. AI makes the same pipeline more useful, not less: it can draft a query, suggest a tune, or drive a hunt, but only if there is a repository and a review path for the result to land in.

The difficult case is not a single SIEM. It is a managed or shared SOC that has to keep several platforms in step, and to give each customer or environment a different slice of the library. That is the problem [Rcegan](https://detect.fyi/implementing-detection-as-code-as-a-multi-platform-mssp-6518cc5289b4) sets out in Detect FYI on 2 November 2026, from his work as a security engineer at an MSSP that runs four platforms at once. I have not built his toolchain, and I will not treat his screenshots or volumes as my own measurements. What I want from the article is the design: how you organise consumers, how you store a rule that cannot be the same file on every backend, and what has to be true of the pipeline before a merge is allowed to reach more than one tenant.

A lot of that design, as he says, starts with [NVISO Labs' series on practicing detection as code](https://blog.nviso.eu/series/detection-engineering-practicing-detection-as-code/). The series is still the place I would send a team that needs a blueprint for the repository, the content pack, and the deployment job. This post is about the extra pressure that appears when the pack has to ship to more than one product, including a Wazuh stack whose rules, decoders, and CDB lists are not a KQL query in another dialect.

## The hard part is the consumers

The first design choice is not the query language. It is who downstream will receive a change. A detection that is ready for one customer may be wrong for another: the log source is missing, the SLA does not include that story, or the environment already has a local exception. If you model that difference as a git branch per environment, you will spend the rest of the programme merging the same fix through a tree of branches that were never meant to hold product state. If you model it as a repository per customer, with submodules for the shared rules, the context that explains a rule is no longer in one place, and a pack that should be identical for every subscriber starts to diverge in ways that are hard to see.

Rcegan tried both shapes and discarded them, for the same reason NVISO gives: git is good at recording work on a single line of production, and bad at being a configuration-management database for tenants. The shape that survives is simpler. The `main` branch is production. Work happens on feature branches. Nothing reaches `main` until the pipeline has tested it. The unit that decides *who* gets the change is not the branch. It is a content pack.

## Content packs, not a branch per customer

A content pack is a small JSON definition that groups detections around a purpose. Most packs in his description follow the log source: Azure activity, Active Directory, a cloud provider's audit trail. Others follow an attack story, or they are customer-agnostic. The important example is a Baseline pack: a set of detections that every customer is supposed to receive. Once that file exists, adding a rule is a change to a pack, and shipping the pack is a change to the list of subscribers, not a new fork of the repository.

Each customer or environment is then a record of its own: which platforms it has, and which packs it is subscribed to. One customer can take Sentinel packs only. Another can mix a Splunk pack with a Wazuh pack. The same Baseline pack can be bound to different backends because the pack names the detections, and each detection is stored in the native format of its platform. The promise is narrow and worth stating carefully: every subscriber of a given pack, on a given platform, should receive the same rule text. It is not a promise that a Sentinel rule and a Wazuh rule with the same title are byte-for-byte the same, or that they will fire on the same event.

<figure>
  <img src="/diagrams/detection-as-code-content-packs.svg" alt="A single production branch in a git repository defines content packs such as Baseline, Azure, and Endpoint. Customer A subscribes to packs and runs Microsoft Sentinel. Customer B subscribes to packs and runs Splunk and Wazuh. A delivery rule states that the same pack ships the same rule text to every subscriber." width="1076" height="850" style="width: 100%; height: auto;" />
  <figcaption>Packs, not environment branches, decide who receives a change. Customer A runs Sentinel; customer B runs Splunk and Wazuh. The delivery rule is that a pack ships the same rule text to every subscriber of that pack on that platform. This is a design drawing, not a screenshot of a deployed library.</figcaption>
</figure>

That model also explains how I would place Wazuh in the same programme, rather than treating it as a special console on the side. A Wazuh environment still has a native artifact: a rule, a decoder, a CDB list, perhaps an `ossec.conf` fragment that the pipeline is allowed to change. Those files belong in the repository under a platform directory, grouped by the same log-source or attack-story packs that the Sentinel and Splunk trees use. A customer that only has Wazuh subscribes to the Wazuh packs it has signed up for. A customer that has Wazuh and a cloud SIEM subscribes to both. The pack is the contract. The platform directory is the implementation.

## Native files, and what Sigma is for

Rcegan stores detections as discrete files in the format the platform already understands: JSON ARM templates for Microsoft Sentinel, `.conf` files for Splunk, and the equivalent for the other backends he supports. The directory tree is deliberately boring: `detections/<platform>/<log-source>/<rule>`. He considered the alternative that a lot of detection-as-code talks start with, a single Sigma (or similar) source that a compiler turns into each backend, and decided not to make that the source of truth.

I think that is the right default for a multi-platform SOC, and I would apply it to Wazuh as well. Sigma is excellent reference material. It is a way to describe the idea of a detection, to search public rule sets, and to brief an engineer or a model about what "rare subscription-level operations in Azure" is supposed to mean. It is a poor source of truth once the backends disagree about field names, time windows, event pipelines, and the last mile of deployment. A Wazuh decoder that extracts a field, a rule that matches it, and a CDB list that exceptions a known admin host are not a translation of a Sigma search. They are the thing that will actually run.

He is frank that editing raw ARM or `.conf` files is not what a person wants to do by hand, and that an agent in the loop makes that pain less important than it was a few years ago. I would still treat the agent as a drafter. Cross-platform maintenance without a shared compiler is easier than it used to be, because a model can take a tested Sentinel rule and propose a Wazuh pair of decoder and rule, or the other way around. It is not automatic correctness. The review still has to catch the cases where the event never reaches the Wazuh manager, the decoder never extracts the field the rule expects, or the Sentinel table the query assumes is not in that customer's workspace.

## Documentation has to move with the rule

Each rule in his repository sits next to a markdown file in the same folder: a description, a technical account of how the detection works, the blind spots and SOC notes that an analyst will need at 2 a.m., and whatever else that team has decided must travel with the rule. The documentation is linted in the pull request, so a change to the query that silently drops the investigation notes should fail the same way a broken field name fails. At deploy time the markdown is rendered in a frontend and, in his setup, synced into Confluence.

The point is not the wiki product. The point is that documentation which lives in a different system from the rule will rot first when you have several syntaxes to keep aligned. I would keep the same rule: a Wazuh rule that ships without a note on false-positive sources, decoder dependencies, and what "level 10" is supposed to mean for that customer is not ready to merge. If the pipeline cannot see the markdown, the pack is not complete.

## The merge path has to know the platform

The workflow itself is not exotic, and that is a virtue. Work starts on a new branch. A pre-commit hook runs the cheap tests that should never reach the server: schema, obvious style breaks, a missing markdown file. A pull request starts a heavier validation job. Rcegan's pipeline, adapting logic from NVISO, identifies the change by file type and platform, routes it to the right validators, checks metadata and style, runs the query against a lab, and stages the rule in a lab environment so that a deploy failure is found before production. A senior detection engineer still has to approve the merge. Only then does a deployer look at which packs include the change, and push it to the customers subscribed to those packs.

Where the platform supports it, an update is applied in place rather than by creating a second rule and leaving the first one behind. For Splunk, he describes packaging rules and uploading them to remote storage for a later install step; the details of that last hop are outside the article, which is the right level of honesty. A Wazuh deployer would have its own last hop: reload a rule file, restart a manager, push an agent configuration. I would not pretend that job is generic. A failed decoder reload on a pack that twenty customers subscribe to is a production incident, not a CI annotation.

<figure>
  <img src="/diagrams/detection-as-code-pipeline.svg" alt="An engineer or an agent commits to a feature branch, local pre-commit tests run, a pull request is opened, a validation pipeline lints the change and runs it in a lab, a senior engineer approves, the change is merged to main, and a deployer ships the pack to subscribed Sentinel, Splunk, and Wazuh environments." width="1076" height="850" style="width: 100%; height: auto;" />
  <figcaption>A change reaches production only after local checks, a pull request, platform-aware validation, and a human approval. The deployer then ships the pack to the subscribers that include it, in the native format of each platform.</figcaption>
</figure>

The pipeline also has to fail closed. If the lab query cannot run, if the staging deploy errors, or if the approver is missing, `main` does not move. That is more important in a multi-tenant deploy than in a single SIEM, because the blast radius of a bad merge is no longer one workspace.

## What the repository can become

Once the library is in git, it stops being only a deploy artifact. Rcegan describes a search tool that can run against any environment from the repository, first as a way to test a rule and later as a harness for longer hunts, including agents that call threat-intelligence APIs and other internal tools. I would treat that as a direction, not as something I have running.

A more concrete idea, and one I would want early, is the data map he builds daily per environment: an inventory of the tables or indices that actually have events, plus a hand-curated schema for each source. The schema records the MITRE data components the source can support, the field names the SIEM or the Wazuh decoder exposes, and a place for analysts to note traps. He credits [Cauchy](https://blog.cauchy.org/blog/detection-validation/) with the Splunk sourcetype documentation workflow that inspired it, and says he extended the same idea to Sentinel and the other platforms he supports. On a Wazuh stack the equivalent is not a table name. It is the combination of a log file, a decoder, and the fields that rules are allowed to use. A pack that assumes `sysmon` fields will not help a customer whose agents only ship `journald`.

He also built a frontend so that analysts who should not have to read raw markdown can still browse the library, see which packs a rule belongs to, read the documentation, and look at how similar alerts have been closed. The grid and the MITRE views in the article are fictionalised; I will not copy their numbers. The design point stands without them. Detection as code in 2026 is a versioned library you can hang reporting, gap analysis, and hunting on. It is not, by itself, a substitute for an analyst who can tell you why last week's closures were mostly the backup account.

## Failure modes I would not skip

A pipeline that can update four platforms for many customers makes a mistake more expensive, not less. The controls he lists are the ones I would insist on before I let an agent open a pull request, let alone before I let a deployer touch production: branch protection, linting, staging against a lab that actually resembles the tenants, required reviewers, CI security scanning, secret management for any agent that can query a live environment, and sandboxing so that the agent cannot become a second path around the approval.

Two failure modes sit underneath those controls. The first is a pack that is logically right and operationally wrong: the rule is subscribed, the platform file is valid, and the customer's log source is not there. The data map is how you catch that before the pack is assigned, not after the SOC spends a week wondering why a detection is silent. The second is a migration that tries to move every historical rule into the repository because they are already "in production." He is explicit that he had to choose which rules were worth managing as code, and that moving environments onto the new set without a coverage gap was slow, manual work. I would budget for that. A Wazuh `local_rules.xml` that has grown for years will not become a clean pack tree in a weekend, and a half-migrated tree is a second source of drift.

I would also keep a human in the merge. An agent can draft the Wazuh rule, the Sentinel query, and the markdown in one branch. It should not be allowed to approve its own change, and it should not have a standing secret that can deploy to a customer tenant.

## Where I would start

If I were putting this in front of a SOC that already has Wazuh and at least one other platform, I would not begin with a frontend or an autonomous hunter. I would begin with one repository, `main` as production, and two packs: a Baseline pack that every environment is supposed to have, and one log-source pack I actually understand, with native files for each platform I am prepared to support. The first pipeline would lint the files, require a markdown note, and deploy to a lab tenant of each platform. Only after a failed staging deploy has blocked a merge, and a successful one has updated a rule in place, would I add a second log source or a second customer subscription.

The rest of Rcegan's platform — the grid, the closure summaries, the MITRE overlay, the hunt harness — is what you can build once that contract is real. It is not what you should simulate in a screenshot to look finished.

<aside role="note" style="margin-block: 2rem; padding: 1rem 1.2rem; border: 1px solid var(--post-line); border-radius: 14px; background: color-mix(in srgb, var(--post-accent) 7%, var(--post-surface));">
<p style="margin: 0 0 0.35rem; font-family: var(--font-display); font-size: 0.78rem; font-weight: 700; letter-spacing: 0.04em; text-transform: uppercase; color: var(--post-accent);">Still to record</p>
<p style="margin: 0; font-size: 0.98rem; line-height: 1.6; color: var(--post-text);">I have not yet built this content-pack pipeline in front of my own Wazuh lab, or in front of a second platform beside it. When I do, I will record whether a pack subscription can ship the same Wazuh rule and decoder to two environments, whether a staging failure (a broken decoder, a missing field, a rejected reload) blocks the merge, whether the markdown lint catches a rule change that left the investigation notes behind, and whether the deploy logs can explain what was shipped without containing a secret.</p>
</aside>

Rcegan's article is the source for the four-platform MSSP problem, the pack-and-subscriber model, the choice of native artifacts over a compiler, the data map, and the shape of the validation pipeline. The [NVISO series](https://blog.nviso.eu/series/detection-engineering-practicing-detection-as-code/) remains the deeper blueprint for packs and deployment, and [Cauchy's work on sourcetype documentation](https://blog.cauchy.org/blog/detection-validation/) is the right starting point for the schema side of a data map. I would read all three before I opened the first pull request.
