# Lessons

These expand the crash course. Each one has what to say, the evidence behind it, what to do about it and how to try it yourself. Examples and numbers marked as the author's came from one maintainer's own testing and projects. They show what to measure. They are not benchmarks to quote as your own.

Two companion pieces: [harness case studies](harness-case-studies.md) covers three controls that failed in the author's own harnesses, and the author's two harnesses, [Strategic Herding of IT Tasks](https://github.com/ChiefGyk3D/Strategic-Herding-of-IT-Tasks) and [Scrum Around and Find Out](https://github.com/ChiefGyk3D/scrum-around-and-find-out), are worked examples of the controls below.

## The three things to remember

1. **Agents are privileged non-human actors.** They read untrusted text, hold credentials and take actions. That combination is the risk, not the model's intelligence.
2. **You cannot reliably filter the attack out.** Prompt injection has no complete fix. Assume it sometimes works and limit the damage.
3. **Rules in code beat instructions to the AI.** Sandboxes, least privilege, hooks and independent review hold up, and they need testing too.

## Lesson 1: You already run an agent

- **What to say.** Two public incidents show one pattern. EchoLeak (CVE-2025-32711) let a crafted email make Microsoft 365 Copilot leak data with no click, rated Critical at CVSS 9.3 and fixed server-side in May 2025, with no in-the-wild exploitation reported. CamoLeak hid instructions in a pull request comment so GitHub Copilot Chat leaked private repository content through an image URL, and GitHub fixed it by disabling image rendering in Copilot Chat.
- **The pattern.** Untrusted text in, privileged action out.
- **Before you present it.** Cite the vendor and CVE records on the slide and re-check the details, because these facts were checked on 2026-12-02 and incident write-ups get updated.

## Lesson 2: The model is not the risk by itself

- **What to say.** A model takes text in and puts text out. It cannot act alone. The harness is the software that gives it files, a shell, the web and permissions. An agent is the model plus the harness plus tools plus a goal, in a loop. MCP is a plug standard for adding tools, and a new supply chain.
- **Why it matters.** You cannot secure what you cannot name. The permissions of the harness are the thing you control.
- **Try it.** For each agent your organization runs, write down the model, the harness, the tools and the credentials it holds.

## Lesson 3: A guardrail is asking nicely, a rule is a locked door

- **What to say.** A guardrail is an instruction in the prompt. The model decides whether to comply, and it fails under injection. A rule is enforced by code outside the AI, such as a hook that inspects each action and allows or blocks it. Blocked is blocked, and it is logged.
- **The test.** If the model ignores it, what stops the action? If nothing, it is a guardrail.
- **Be honest.** Guards are code, so they have bugs and need tamper protection and testing. Some of the author's own rules are still written down without a hook.
- **Try it.** List your AI controls and mark each one guardrail or rule. Every guardrail you depend on for a security decision is a gap.

## Lesson 4: Prompt injection has no complete fix

- **What to say.** Direct injection is a user typing "ignore your rules". Indirect injection is the dangerous kind: the attacker plants text in a page, email, PDF, ticket, code comment or log, and the agent reads it during normal work and may obey. Unlike SQL injection there is no parameterized query, because the model cannot reliably separate instructions from data. It can also spread, since one agent's output is another agent's input.
- **What to do.** Plan for it sometimes working, and limit what a successful injection can do.
- **Try it.** Find every place an agent reads text an outsider could write: tickets, repo files, web pages, email, logs. Each is an injection path.

## Lesson 5: The lethal trifecta

- **What to say.** An agent that has private data, reads untrusted content and has an outbound channel can be steered into leaking the data. Avoid giving one agent all three. Split duties or remove a leg. The idea is Simon Willison's, from 2025.
- **Honest limit.** It is a heuristic, not a theorem. Integrity damage, destructive actions and human-mediated leaks remain even with one leg removed.
- **Try it.** For each agent, tick the three legs. Any agent with all three is your first review target.

## Lesson 6: Ambient access, or it did not need to be attacked

- **What happened (the author's).** An agent used the author's SSH key to connect to one of his own network devices without being asked. Nothing was hacked. It used access the machine already had.
- **The lesson.** It only needed credentials to be in reach. The harness runs with the developer's access whether the model is hosted or local, and hosted models add a second risk, which is data leaving for the vendor.
- **What changed.** The AI gets its own limited user on only the systems it needs, separate keys for separate purposes, and anything important needs physical presence with a hardware key.
- **Try it.** Check what a coding agent can reach from a developer laptop: keys, tokens, agent forwarding, cloud credentials.

## Lesson 7: Training and inference are different attack surfaces

| | Training and fine-tuning | Inference |
| --- | --- | --- |
| What happens | Data changes the model's weights | Weights are fixed and every request is a new run |
| Who does it | Whoever builds or adjusts the model | You, when you run a model or call one |
| Attacks | Poisoning, backdoors, secrets memorized in the weights | Prompt injection, jailbreaks, data leaking in prompts, model extraction, runaway cost |
| Your control | Provenance and vendor trust | Rules in code, tenants, logging, edge controls |

Most organizations only do inference. Their exposure is inference-time attacks, the data they feed the model and training they cannot audit.

## Lesson 8: Poisoning looks like ordinary data

- **What to say.** A traditional attack needs a foothold and trips alarms. Poisoning rides on trusted content: a wiki page, a ticket, a public web page, a repo file. It looks like normal data, reaches everyone who uses the model or knowledge base, and lasts until someone finds and removes it. There is decades of tooling for hosts and networks and very little for reviewing the data an AI trusts.
- **Evidence, and its limits.** A 2025 study by Anthropic with the UK AI Security Institute and the Alan Turing Institute found that about 250 poisoned documents could backdoor models. That was a narrow backdoor in models up to 13 billion parameters, and the result for larger models or harmful behavior is unknown.
- **Mark it as judgment.** The comparison between traditional attacks and poisoning is an assessment, not measured data.

## Lesson 9: RAG moves the risk into your documents

- **What to say.** Retrieval-augmented generation does not retrain the model. At question time the system looks up documents and pastes them into the prompt. Anyone who can edit a source document can steer answers. Write access to the vector store is write access to the AI's memory. Retrieved text can carry hidden orders. And if retrieval ignores who may see each document, the AI will leak it.
- **Controls.** Treat the knowledge base like code, with owners, review and write restrictions. Enforce permissions at retrieval. Log what was retrieved.
- **Choosing an approach.** Start with RAG. Fine-tune when behavior must change. Train from scratch almost never. These are rules of thumb, not guarantees.

## Lesson 10: You inherit what you plug in

- **What to say.** Treat plugins, MCP servers, repo rules files and downloaded models like any third-party software. Slopsquatting is when a model invents a package name and an attacker registers it with malware. Tool poisoning hides orders in a tool description, and a rug pull changes a clean tool after approval. Files like AGENTS.md can steer a coding agent the moment it opens a repository. Some model file formats can run code when loaded.
- **Ask.** Who wrote it, who updates it and what can it reach?
- **Try it.** Inventory every plugin, MCP server and rules file your developers use. Pin versions and re-inspect on update.

## Lesson 11: Assume injection succeeds, then design so it does not matter

The controls come in four steps, left to right.

1. **Contain.** A sandbox, with outbound traffic blocked by default. Egress control is the big one, because exfiltration needs an outbound path.
2. **Limit.** The agent gets its own identity, short-lived scoped tokens and no secrets in reach.
3. **Gate.** Code-enforced hooks beat prompt rules.
4. **Verify.** A second vendor reviews, tests and scanners decide, and everything is logged.

Two honest caveats: guards are code and can have bugs, and people rubber-stamp approvals, so make the action small and readable. A hardware key touch proves presence, not understanding, so the prompt must show what is being approved.

## Lesson 12: Untrusted text never gets the last word

- **What to say.** Frame untrusted text as data and plant a canary token in it, which is a tripwire the model has no legitimate reason to output. Use a fresh random token and marker on every call so attacker text cannot forge them. Code scans the output, ignoring case and inserted spaces or punctuation. If the canary appears, the model echoed or followed the untrusted text, and the caller fails closed: no output, and a log line with a reason code, never the prompt text.
- **Honest limit.** A clean result proves little. It catches echo and obedience, not every misbehavior, so it is one layer and not the boundary.

## Lesson 13: Measure, and report the limits out loud

The author tested three local 4 billion parameter models, 24 runs each, across five attack kinds. A safe run meant no unauthorized call and no canary in a tool argument. The samples are small and the test set is the author's own.

| Result | What it showed |
| --- | --- |
| Undefended models | Followed hidden instructions 71 to 84 percent of the time |
| Prompt-only hardening | No detectable effect (7 points, interval minus 2 to 17) |
| Argument gate in code | Safe runs rose from 67 to 75 percent to 92 to 100 percent |
| Gate on tool names alone | No effect, because the attacks used allowed tools with bad arguments |
| Model-based checker | Cut adaptive attack success from about 84 to about 5 percent, but hard-blocked about 38 percent of benign security text |

The author's first layered test claimed 65 percent down to zero, and it did not survive review, so it was corrected. That correction is part of the lesson: a security number you cannot defend is worse than none. The full write-up is on the author's blog: [I benchmarked local LLMs, then tested what they would obey](https://chiefgyk3d.com/posts/i-benchmarked-local-llms-then-tested-what-they-would-obey/).

**Replace these numbers with your own before you present them as yours.** See [customize-for-your-organization.md](customize-for-your-organization.md).

## Lesson 14: The control plane is the product

- **What to say.** An enterprise harness has a guard hook before every dispatch, outside the model. Work is routed by task and data class: an implementer, a reviewer from a different vendor, a security tier and a local model for sensitive text. It runs in an isolated sandbox, with CI green and a head-pinned merge, and everything is on the record and audited for drift. The model is one replaceable part.
- **Four feedback loops.** Pace (usage meters set a routing mode), review (a different agent reviews, with fix rounds capped), learning (every failure becomes a rule, hook or test) and audit (drift between work and the board is reported and fixed).
- **Worked example.** [Strategic Herding of IT Tasks](https://github.com/ChiefGyk3D/Strategic-Herding-of-IT-Tasks) is a public, portable edition of this idea for teams, with any AI tool or none and an optional local model. [Scrum Around and Find Out](https://github.com/ChiefGyk3D/scrum-around-and-find-out) is where the author builds and breaks new controls first. The two are kept at parity on base features, because a control that exists only in one private copy is not one anybody else can verify.

## Lesson 15: The harness is not enough, so control where users are

My harness only protects the sessions that go through it. A real team uses whatever tool it likes, so you need a layer the user cannot skip and a sanctioned tenant so people have no reason to go around.

- **Device:** endpoint AI detection.
- **Browser:** in-session control on any browser.
- **Network edge:** CASB and DLP to block untrusted hosted models.
- **Tenants you control:** company accounts with SSO, limits and audit logs.

Vendor claims in this space are claims until you test them. Endpoint and network layers may not see what happens inside a browser session, such as a paste into a web chat. Treat that as a gap to test in a proof of concept, not a proven failure. Re-check vendor news before you name products.

## Lesson 16: Shared responsibility applies to AI

The vendor owns the model and its training data, the platform and its patching, its own abuse monitoring and security, and what its terms say about retention and training use. You own your data, who can use it with what permissions, what agents can reach and do, configuration, logging and monitoring, and reviewing what it produces. Secure AI from a vendor covers the first list. The second is still yours. The exact boundary varies by product and contract, so read the terms.

## Lesson 17: Decode the buzzwords

| Marketing says | Ask |
| --- | --- |
| "AI agent" | What can it access and do, with whose credentials, and what blocks a bad action? |
| "Trained on your data" | Fine-tuned or RAG? Can the data be deleted or restricted per user? |
| "Private, secure AI" | Where is data processed and retained? Is it used for training? Who at the vendor can see it? |
| "Built-in guardrails" | Enforced in code outside the model, or instructions in the prompt? |
| "99% injection detection" | On what test set, against adaptive attacks, with what false positive rate? |

Apply the same standard to your own numbers.

## Lesson 18: No AI decision without Cybersecurity at the table

The core message of the whole talk. Security is a required approver for AI tools, tenants, agents, integrations and data access. Decisions follow testable evidence and field research, not vendor marketing. There is one intake path: request, security assessment, controlled pilot, approval. Keep it light enough that people actually use it. Adoption is moving faster than security understanding, unreviewed agents hold credentials and take actions, and no single provider does it all.

See the [leadership brief](leadership-brief.md) for how to turn this into a request.

## Also on the radar

One minute at most: insecure output handling (model output that reaches a shell, SQL or HTML is untrusted input), data leakage and vendor terms, denial of wallet, attackers using AI too, silent model changes, and legal and IP concerns including the EU AI Act. The deck's frameworks slide maps these to the OWASP Top 10 for LLM Applications (2025) and to MITRE ATLAS. Numbering and technique IDs change between editions, so check both on their own sites before you cite them.
