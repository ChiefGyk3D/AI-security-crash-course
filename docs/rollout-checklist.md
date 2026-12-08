# Rollout checklist

> **Update this for your organization.** The structure is generic. The owners, tools, dates and thresholds are yours to fill in. Replace every `[YOUR ...]` marker and delete steps that do not apply. See [customize-for-your-organization.md](customize-for-your-organization.md).

Work through the stages in order. Each stage has a check you can run to prove it is done, because a control you have not verified is a wish.

## Stage 0: Know what exists

- [ ] List every AI tool in use at [YOUR COMPANY], approved or not (ask, then check network and endpoint data).
- [ ] For each: the model, the harness, the tools it can call and the credentials it holds.
- [ ] Mark each agent for the lethal trifecta: private data, untrusted content, outbound channel. Any agent with all three goes to the top of the list.
- [ ] Name an owner for AI risk: [YOUR RISK OWNER].
- **Proof:** a written inventory that someone other than its author has reviewed.

## Stage 1: Crawl, control what exists

- [ ] Provision company tenants for [YOUR AI TOOLS] with SSO, usage limits and audit logs.
- [ ] Publish an approved tools list and the data class each tool may touch ([YOUR DATA CLASSES]).
- [ ] Give agents their own limited identities. Remove developer credentials from reach: no agent forwarding, no long-lived shared keys.
- [ ] Hardware security keys for developers (FIDO2 SSH keys that need a touch).
- [ ] Stand up one intake path: request, security assessment, controlled pilot, approval.
- **Proof:** try to make an agent do something it should not, using a developer's laptop, and confirm it cannot.

## Stage 2: Rules in code, not instructions

- [ ] List every AI control and mark it **guardrail** (prompt instruction) or **rule** (code outside the model). Any guardrail you rely on for a security decision is a gap.
- [ ] Add a hook or gate before each consequential action. Log allows and blocks, recording rule names and never prompt text.
- [ ] Decide for each guard what happens on timeout or error. It must deny.
- [ ] Test each rule against the real artifact, not a stand-in.
- **Proof:** a deliberately bad action is blocked and logged, and the log line appears.

## Stage 3: Contain and verify

- [ ] Run agents in a sandbox with outbound traffic blocked by default.
- [ ] Require review by a different agent, and a different vendor for security-relevant changes.
- [ ] Define "blocking finding" before the first review (for example, High or Critical), cap the rounds and bring a fresh reviewer after a few.
- [ ] Merge only through a watcher that pins the exact commit and requires a named CI check.
- [ ] Every task has an issue and a board card before work starts, and an audit reports drift.
- **Proof:** push a commit after the check passes and confirm the merge refuses.

## Stage 4: Knowledge bases and the supply chain

- [ ] Give each knowledge base source an owner, review and write restrictions.
- [ ] Enforce per-user permissions at retrieval and log what was retrieved.
- [ ] Inventory plugins, MCP servers, repository rules files and downloaded models. Pin versions and re-inspect on update.
- [ ] Check model files for unsafe formats and verify provenance.
- **Proof:** an unreviewed edit to a knowledge base source or rules file is caught before an agent uses it.

## Stage 5: Walk, see and block

- [ ] Proof of concept for endpoint AI detection, browser security and CASB or DLP. Test claims on your data, including paste into a web chat.
- [ ] Block unsanctioned hosted models at the edge and on devices, once sanctioned tenants exist.
- [ ] Signed commits and human sign-off, enforced by [YOUR CODE HOST].
- [ ] Vetting step for MCP servers and plugins.
- **Proof:** a documented test result per vendor claim, with what was and was not tested.

## Stage 6: Measure and learn

- [ ] Pick one number per control that shows whether it works. A rule without a measurement is a wish.
- [ ] Run your own injection tests: undefended versus gated, with small samples called small.
- [ ] Turn every failure into a rule, a hook or a test, and record it.
- [ ] Rehearse an AI incident: kill the session, revoke tokens, preserve prompts and tool logs, scope what it read and sent, clean poisoned data and restore with tighter limits.
- **Proof:** an incident drill with a written result.

## Stage 7: Run, manage at scale

- [ ] Brokered credentials for agents.
- [ ] Visibility for teams and management into agent work.
- [ ] Continuous red-team evaluations and regular reassessment, including after silent model changes.
- [ ] Re-check legal and IP concerns, data residency and the rules that apply to you.

## Reporting back to leadership

For each stage report: what was done, what the proof showed, what is still a speed bump and not a boundary, and what you need next. Use the [leadership brief](leadership-brief.md) as the frame.
