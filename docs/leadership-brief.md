# Leadership brief: AI and security

> **This is a template. Update it with your own company information and your own specifics before you use it.** Every `[YOUR ...]` marker must be replaced, and every figure marked "author's example" must be replaced with your own measurement or removed. It is generic enough to reuse, but it is not finished for you. [customize-for-your-organization.md](customize-for-your-organization.md) lists every placeholder.

**Prepared for:** [YOUR LEADERSHIP]
**Presented by:** [YOUR PRESENTER], [YOUR TEAM] at [YOUR COMPANY]
**Date:** [DATE]
**Decision needed:** make Cybersecurity a required approver for AI tools, tenants, agents, integrations and data access, and approve a first pilot (see the decisions below).

## Why you are reading this

AI agents are already in use at [YOUR COMPANY], whether or not they were approved. An agent is a model plus tools plus a goal, running in a loop. It reads untrusted text, it often holds credentials, and it takes actions. That combination makes it a privileged non-human actor, and it is a new risk class for [YOUR COMPANY]: [YOUR RISK OWNER] is accountable for it today only if you decide so.

Adoption is moving faster than security understanding across the industry, and much of the public material about AI security is vendor marketing, not tested evidence.

## Three things to remember

1. **Agents are privileged non-human actors.** The risk is the combination of untrusted input, credentials and the ability to act, not the model's intelligence.
2. **We cannot reliably filter the attack out.** Prompt injection has no complete fix. We assume it sometimes works and limit the damage.
3. **Rules in code beat instructions to the AI.** Sandboxes, least privilege, hooks and independent review hold up. They also need testing.

## This is not hypothetical

Public examples show the pattern, which is untrusted text in and privileged action out. EchoLeak (CVE-2025-32711) let a crafted email make an AI assistant in a widely used productivity suite leak data with no click, and it was rated Critical. CamoLeak hid instructions in a pull request comment so a coding assistant leaked private repository content. Both were fixed by the vendors. Both show that attackers do not need to talk to the AI, only to put text where it will read it. [Check and cite the current vendor and CVE records before you present this.]

## Where our exposure is

| Exposure | What it means for [YOUR COMPANY] | Status today |
| --- | --- | --- |
| Prompt injection | Text an outsider can write (email, tickets, web pages, repository files, logs) reaches an agent | [YOUR STATUS] |
| Excessive access | Agents run with a developer's credentials and reach whatever those can reach | [YOUR STATUS] |
| Data leaving | Sensitive text sent to hosted models, and the vendor's retention and training terms | [YOUR STATUS] |
| Poisoned data | Wikis, tickets and knowledge bases an AI trusts, and who can edit them | [YOUR STATUS] |
| Supply chain | Plugins, MCP servers, repository rules files and downloaded models | [YOUR STATUS] |
| Runaway cost | An agent loop that spends money on tokens and cloud calls | [YOUR STATUS] |

Fill the status column honestly. A row you have not looked at is "unknown", not "fine".

## Controls that hold up

Assume injection succeeds, and design so success does not matter.

1. **Contain.** A sandbox, with outbound traffic blocked by default. Exfiltration needs an outbound path.
2. **Limit.** The agent gets its own identity, short-lived scoped credentials and no secrets in reach.
3. **Gate.** Code-enforced checks before each action. A guardrail in a prompt is not a control.
4. **Verify.** A second vendor reviews security-relevant changes, tests and scanners decide, and everything is logged.

Two honest caveats: guards are code and can have bugs, so they need tamper protection and testing, and people rubber-stamp approvals, so make each approval small and readable.

## What testing showed

This section is the author's example of testing, not yours. [Replace it with your own results, or present it clearly as the author's.]

In the author's own tests of small local models, asking the model to be careful had no detectable effect, while checking tool arguments in code at the point of action improved safe runs substantially. Samples were small and the test set was the author's own. The lesson for [YOUR COMPANY] is not the numbers but the method: test the control, state the limits, and correct claims that do not hold up.

## What a managed setup looks like

There is a worked example you can read. Strategic Herding of IT Tasks is a public, portable edition of a management layer for AI work, built on Agile ideas that teams already know, and it works with any AI tool or none. Its older sibling, Scrum Around and Find Out, is where its author builds and breaks new controls first. The shared ideas are:

- Every task has an issue and a board card before work starts, so there is no hidden work.
- The lead acts as project manager and never implements.
- Reviewers attack every change, and review stops when a round finds no High or Critical finding.
- Merges go only through a watcher that pins the exact commit and requires a named CI check.
- Guards run as code outside the model, and an audit reports drift.

You do not have to use either project. The point is that these controls are specified, runnable and open to inspection, so you can judge whether your own approach does at least as well.

## Honest limits

These controls are speed bumps against accidents and prompt-injected shortcuts. They are not a security boundary against a model that edits its own state files or signals the guard process. Closing that gap takes a protected component outside the model's reach. Do not describe any of this as making AI safe. It makes agent work visible, reviewable and harder to do by accident, and it gives the remaining risk an owner.

## Plan: crawl, walk, run

This is a proposal for you to adjust. Today: [YOUR CURRENT AI POLICY AND APPROVED TOOLS]. Timing: [PILOT START] to [PILOT END], to be set with [YOUR LEADERSHIP].

**Crawl: control what exists**
- Company-controlled tenants for [YOUR AI TOOLS], with SSO, usage limits and audit logs
- An approved tools list, and which data class each tool may touch ([YOUR DATA CLASSES])
- Hardware security keys for developers, and agents that get their own limited identities
- Rules enforced in code for the teams you run

**Walk: see and block**
- A proof of concept for endpoint AI detection, browser security and CASB or DLP
- Block unsanctioned hosted models at the edge and on devices
- Signed commits with human sign-off, enforced by [YOUR CODE HOST]
- A vetting step for MCP servers and plugins

**Run: manage at scale**
- Brokered credentials for agents
- Visibility for teams and management into agent work
- Continuous red-team evaluations and regular reassessment

## Decisions we need from you

1. Make Cybersecurity a required approver for AI tools, tenants, agents and data access, with one light intake path: request, security assessment, controlled pilot, approval.
2. Approve the AI tools list and which data class each tool may touch.
3. Require hardware keys, signed commits and human sign-off, and give agents their own identities.
4. Block unsanctioned hosted AI at the edge and on devices, and provision company tenants so people have no reason to go around.
5. Set vetting for MCP servers and plugins, and policy for logging, retention and human-in-the-loop.
6. Approve a pilot: endpoint AI detection, browser security and CASB or DLP, from [PILOT START] to [PILOT END].

## If you ask "should we ban AI?"

Bans tend to push use to personal accounts, where you have no visibility. The recommendation is to sanction, contain and monitor.

## Before you present this

- [ ] Every `[YOUR ...]` marker is replaced.
- [ ] Every author's example figure is replaced with your own or removed.
- [ ] Vendor and incident facts were re-checked on the day you present.
- [ ] Policies, retention terms and legal points were reviewed by the people who own them.
- [ ] You can answer: who is accountable, what does a pilot cost, and how will we know it worked?

*License: GNU General Public License, version 3. Not legal advice.*
