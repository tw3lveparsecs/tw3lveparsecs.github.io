---
layout: post
title: "Hypervelocity Engineering: Specs to Agentic Delivery"
date: 2026-12-02 06:00:00 +1100
categories: [DevOps, AI]
tags: [devops, ai, github, copilot, agentic, hve, spec-driven-development]
image: assets/images/posts/2026-12-02-hypervelocity-engineering-spec-driven-delivery/post_image.png
featured_image: assets/images/posts/2026-12-02-hypervelocity-engineering-spec-driven-delivery/feature_image.png
author: AJ Bajada
toc: true
featured: true
mermaid: true
description: "Explore Hypervelocity Engineering, HVE Core and spec-driven development, with ways to guide AI agents, manage artifacts and change how your team delivers."
---

An AI agent can generate a lot of code while the team is still debating what the feature should do. That is activity, not necessarily progress. Giving the Millennium Falcon a faster hyperdrive does not help if nobody has agreed on the destination.

I've been moving from simply prompting GitHub Copilot towards a more structured, intentional way of working. **HVE stands for Hypervelocity Engineering**, a Microsoft approach to how organisations deliver with AI. HVE Core and **spec-driven development (SDD)** support that approach, but they are not interchangeable names for the same thing.

**TL;DR:** HVE is the operating model, spec-driven development makes intent explicit, and HVE Core provides workflows to support the practice. Start with one bounded change, not a document factory.

## Hypervelocity Engineering Is an Operating Model

[Microsoft's HVE architecture article](https://techcommunity.microsoft.com/blog/azurearchitectureblog/hypervelocity-engineering-accelerating-enterprise-ai-with-azure-ai-landing-zones/4536192){:target="\_blank" rel="noopener"} describes HVE as an engineering operating model combining reusable platforms, automation, AI assistance, security and continuous feedback. It is not another architecture standard or software product.

I find it useful to think about adoption at three levels: a **framework** for aligning outcomes and governance, a **methodology** for evidence and delivery, and a **culture** where people make intent explicit and remain accountable.

**HVE Core is the tooling, not HVE itself.** It is an SDD toolset that helps put HVE principles into practice through agents, instructions and repeatable workflows. Installing it does not mean your organisation has adopted HVE.

Treat the tool as disposable, not the discipline. You should be able to replace HVE Core while retaining your specifications, engineering standards and decision ownership. If you already use Spec Kit or another SDD approach, adopt useful HVE Core components to augment it rather than replacing a process that works.

Adoption reaches beyond engineering:

| Group           | What needs to change                                                                                                                     |
| --------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Leadership      | Fund outcomes and reusable capabilities, define decision authority, and remove approval bottlenecks.                                     |
| Business owners | Explain the problem, constraints and acceptable outcomes; stay available to resolve ambiguity and accept the result.                     |
| Engineering     | Provide reusable patterns, automated checks and permission boundaries; review agent work rather than treating generated code as trusted. |
| Delivery        | Break work into reviewable slices, connect evidence to acceptance, and use operational feedback to shape the next slice.                 |

If code arrives faster but funding and business acceptance still take weeks, you have moved the queue. Measure accepted outcomes, including waiting and rework, rather than generated lines.

Teams need time to learn specification and review skills, and permission to challenge an agent's confident answer. Human judgement is not a temporary inconvenience to automate away.

## Spec-Driven Development Makes Intent Reviewable

A specification captures **what should happen, why it matters and how we will know it works**. Useful ingredients include the user or business outcome, current context, scope, exclusions, constraints, acceptance criteria, assumptions and unresolved decisions.

The specification describes intended behaviour. The implementation plan explains how to deliver it. Keeping those distinct lets you question a technical approach without losing the business goal.

[GitHub's specification-driven development guidance](https://github.com/github/spec-kit/blob/main/spec-driven.md){:target="\_blank" rel="noopener"} treats specifications as living inputs to implementation, not documents abandoned after coding starts. Spec Kit is one toolkit for that practice, not the definition of it.

Consider this illustrative specification for a small Azure platform change:

```text
Outcome
New deployments using our shared storage module disable public
network access unless a caller explicitly selects otherwise.

Context to verify
The Bicep module already exposes publicNetworkAccess.

Constraints
Reuse existing naming, tags and supported API version.
Do not deploy to production or change private endpoint wiring.

Acceptance criteria
1. Omitting publicNetworkAccess produces "Disabled" in the
   compiled resource configuration.
2. Explicit inputs retain their existing behaviour and validation.
3. Existing private endpoint and diagnostic settings are unchanged.

Non-goals
Remediating deployed accounts or redesigning network access.

Decision owner
The platform owner approves the default and rollout scope.
```

Changing a default can affect connectivity when existing consumers redeploy. The plan must address that rollout risk; a compiled template alone does not prove runtime connectivity.

An agent cannot reliably infer these boundaries from "make storage secure". Explicit criteria expose gaps and give humans and agents something concrete to verify.

This is not waterfall with a chatbot. Keep the specification small, revise it when evidence changes, and review the changed intent alongside the code.

## HVE Core Turns the Practice into Workflows

[HVE Core](https://microsoft.github.io/hve-core/){:target="\_blank" rel="noopener"} packages its engineering guidance as agents, instructions and skills for GitHub Copilot.

The [repository describes it as opinionated and rapidly evolving](https://github.com/microsoft/hve-core){:target="\_blank" rel="noopener"}, recommending it as a source of patterns and learning rather than a stable production dependency. Retain ownership of your delivery process.

### Research, Plan, Implement and Review

**RPI is a workflow within HVE Core**, not another name for HVE. It structures work through Research, Plan, Implement and Review, keeping investigation separate from execution. The [RPI workflow guidance](https://microsoft.github.io/hve-core/docs/rpi/why-rpi/){:target="\_blank" rel="noopener"} explains each phase:

| Phase     | What it contributes                                                                                                          |
| --------- | ---------------------------------------------------------------------------------------------------------------------------- |
| Research  | Establish what is known, reuse existing evidence and investigate gaps before choosing a solution.                            |
| Plan      | Turn intent and evidence into scoped outcomes, tasks and dependencies. Critique the approach before implementation.          |
| Implement | Execute approved work, validate the changes and revisit the plan when material discoveries affect it.                        |
| Review    | Check the result against acceptance criteria and evidence. Route defects or missing decisions back to the appropriate phase. |

```mermaid
graph TD
    A[Research readiness and evidence] --> B[Plan and critique]
    B --> C[Implement and validate]
    C --> D[Review acceptance evidence]
    D -->|Missing evidence| A
    D -->|Plan needs revision| B
    D -->|Implementation defect| C
    D -->|Accepted outcome| E[Deliver and learn]

    style A fill:#2563eb,stroke:#1e40af,stroke-width:3px,color:#fff
    style B fill:#94a3b8,stroke:#64748b,stroke-width:2px,color:#0f172a
    style C fill:#2563eb,stroke:#1e40af,stroke-width:3px,color:#fff
    style D fill:#f59e0b,stroke:#d97706,stroke-width:3px,color:#fff
    style E fill:#059669,stroke:#047857,stroke-width:3px,color:#fff
```

The separation changes the agent's immediate job. Research should produce evidence, not a plausible implementation that quietly becomes the chosen design. Review checks the agreed outcome, not just whether tests pass.

Workflow constraints do not guarantee correctness or provide a security sandbox. Retain repository protections, tool permissions and appropriate human approval.

Durable artifacts preserve decisions beyond one chat. But adequate existing research can be reused: every typo fix does not need a fresh investigation and four substantial documents.

## Why I Prefer the Plugin Route

**In my experience**, installing HVE Core as a plugin produces better results and helps me stay aligned with updates across VS Code and the GitHub Copilot app. That is an observation, not a benchmark.

Choose a starting point that matches how much of the tooling you want to own:

| Route              | Starting point                                                                                                                                                                                      |
| ------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| VS Code extension  | Open the Extensions view (`Ctrl+Shift+X`), search for **HVE Core** (`ise-hve-essentials.hve-core`), and select **Install**. No plugin marketplace configuration is needed.                          |
| Copilot app plugin | Open **Customize**, use the marketplace settings control to add `microsoft/hve-core`, then find and install `hve-core` from Browse.                                                                 |
| Custom adoption    | Clone or fork `microsoft/hve-core`, pin a revision, and adapt the components your team needs. Install them in your repository or distribute your own plugin; you own configuration and maintenance. |

See the [VS Code extension installation guide](https://microsoft.github.io/hve-core/docs/getting-started/methods/extension/){:target="\_blank" rel="noopener"} and [Copilot app customisation guide](https://docs.github.com/en/copilot/how-tos/github-copilot-app/customize-github-copilot-app){:target="\_blank" rel="noopener"} for host setup.

The extension supplies agents and skills; the RPI canvas requires the plugin. Avoid loading the same components through multiple routes.

## Shape Your Customisations with HVE Builder

The [hve-builder skill](https://microsoft.github.io/hve-core/docs/reference/skills/hve-core/hve-builder/){:target="\_blank" rel="noopener"} helps create, improve, refactor, review and validate prompts, instructions, agents and skills. It can turn rough guidance into a reusable customisation, consolidate duplicated rules or extend an existing workflow without unnecessarily rebuilding it.

**In my experience**, it is particularly useful for improving and refactoring my natural language inputs into a well structured prompt designed for AI. I can start with the intent in my own words rather than trying to write a polished instruction set first.

Review the result for intent, not just tidy formatting. A clearer prompt should express what you meant, not quietly expand the task.

## Making the Artifacts Approachable

HVE Core is comprehensive, and I find its artifacts can feel overwhelming during the transition from conversational prompting. Hundreds of Markdown lines can feel like homework before you reach the decision.

The answer is not to discard the evidence. It is to make it easier to consume.

### Start with the Summary

Value the summary of each artifact before diving into its detail. Research, plan and review templates have an **Executive Summary**; the implementation changes log uses **Execution Summary**.

Look for recommendations, risks and decisions needed from you. The summary guides you to evidence; it does not replace review.

### Ask for a Brief Walkthrough

The [rpi-walkthrough skill](https://microsoft.github.io/hve-core/docs/rpi/rpi-walkthrough/){:target="\_blank" rel="noopener"} explains an artifact in segments linked to evidence and pauses between them. Attach the plan, then try:

```text
/rpi-walkthrough detail=brief chat
```

It is read only by default; explanation alone does not create another artifact.

### Use the RPI Canvas

The [RPI Workflow canvas](https://microsoft.github.io/hve-core/docs/rpi/rpi-workflow-canvas/){:target="\_blank" rel="noopener"} turns the artifacts into a visual navigable workspace beside chat. Instead of scrolling through hundreds of Markdown lines, you can move between research findings, the plan, implementation tasks and review outcomes.

Its **Focused** view keeps summaries, pending decisions, risks and required work prominent. Expand supporting detail when you need the evidence, follow linked findings, and see which tasks are complete or still need attention. This makes it easier to answer "what needs my judgement?" without reading everything with equal intensity.

You can answer decisions, comment on a specific section and suggest edits in context. Review and send that feedback to the agent, then check its readback. The Markdown files remain the record; the canvas helps you understand and steer the work, rather than replacing its evidence.

Ask the agent to open it. It comes with the plugin: in VS Code desktop, enable `chat.canvases.enabled` and use a local Copilot harness session; in the Copilot app, it opens in the side panel. Canvases are preview functionality.

### Compress Chat, Not Meaning

HVE Core's experimental [Caveman skill](https://microsoft.github.io/hve-core/docs/reference/skills/experimental/caveman/){:target="\_blank" rel="noopener"} makes chat output shorter and more precise by removing filler, pleasantries and repetitive framing. It changes how the assistant communicates, not the engineering workflow.

That is useful when you want the finding, its consequence and the next decision without several paragraphs of commentary. Try `/caveman lite` to keep full sentences, `/caveman` for more compressed prose, or `/caveman off` to return to normal.

Commands, identifiers and error messages stay intact. Safety warnings retain normal clarity; code and PR descriptions keep their normal style. Shorter chat does not replace reviewing evidence.

### Bound the Research

Be explicit about the decision you need:

```text
/rpi-research posture=focused

Research the storage-module default change described above.
Use existing repository evidence and current official docs.
Return a maximum of three decision-relevant findings, prioritising
blockers.
```

The [research skill's `posture=focused`](https://microsoft.github.io/hve-core/docs/reference/skills/rpi/rpi-research/){:target="\_blank" rel="noopener"} narrows investigation to the task, widening only when evidence and decision rules warrant it. It does not guarantee short artifacts or a fixed cost.

The limit of three findings is a natural language request, not a built-in `maxFindings` setting. The canvas's Focused view is a separate presentation control.

## Start with One Useful Change

HVE can support business transformation by connecting clearer intent, reusable engineering practices and faster feedback across leadership, business and delivery. HVE Core assists with the workflow, but the value comes from how people define, decide and accept work, not from installing a tool.

My learning has been to trade open ended prompting for explicit intent, and to make comprehensive artifacts approachable through summaries, walkthroughs and the canvas. More structure is useful when it improves a decision, not when it merely produces more documents.

Start with one small change and an agreed specification. Use `/rpi` or select **RPI Agent**, reuse existing evidence, and pause to review the plan before implementation. Check the outcome, identify where decisions or handoffs slowed delivery, and improve that bottleneck before scaling up.

_Have you tried HVE Core? If so, where did it help your team most? Share your experience in the comments._
