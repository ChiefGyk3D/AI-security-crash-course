# Talk outline: AI and Security, A Crash Course

A briefing for cybersecurity leadership, and for IT and executives who need the same ideas in plain language. About 30 minutes, then conversation. The numbers below add up to 30 minutes for 34 core slides, and each is a suggestion you should change to fit your room.

The goal: your audience leaves able to say what an agent is, why it is a new risk class, which controls work, and what decision you need from them.

> **Update this for your own use.** The slide titles and points here are generic, but the worked examples (the author's testing, routing and harnesses) are the author's. Replace them with your own, or present them clearly as the author's. See [customize-for-your-organization.md](customize-for-your-organization.md).

| # | Slide | Min | The point |
| --- | --- | --- | --- |
| 1 | AI and security: a crash course | 0.5 | Goal: leave able to say what an agent is, why it is a new risk class, what controls work, and what decision you need. |
| 2 | Three things to remember | 1 | Agents are privileged non-human actors. You cannot reliably filter the attack out. Rules in code beat instructions to the AI. |
| 3 | You already run an agent | 1 | Real incidents: untrusted text in, privileged action out. |
| 4 | What an LLM is, and isn't | 1.5 | Predicts the next word, can be confidently wrong, memory is just text, cost is in tokens. |
| 5 | Model, harness, agent | 1 | The model is the brain. The harness gives it hands. An agent is both plus tools and a goal, in a loop. |
| 6 | Guardrail or rule? | 2 | Core slide. A guardrail is asking the AI nicely. A rule is a locked door enforced by code outside the model. |
| 7 | ReAct: reason, act, observe, repeat | 0.5 | The observe step is where untrusted content enters the decision. |
| 8 | It didn't need to be attacked | 1 | An agent used a credential that was simply in reach. Give the AI its own limited identity. |
| 9 | Prompt injection | 1.5 | Direct and indirect. No complete fix exists, so plan for it sometimes working. |
| 10 | The lethal trifecta | 1 | Private data, untrusted content, an outbound channel. Do not give one agent all three. |
| 11 | Training versus inference | 1 | Two stages, two sets of attacks, two sets of controls. |
| 12 | If I were the attacker, I'd poison the data | 1 | Poisoning rides on trusted content and scales to every user. |
| 13 | RAG: the model looks things up in your documents | 1 | Anyone who can edit a source steers the answers. Permissions must hold at retrieval. |
| 14 | RAG, fine-tuning or training | 0.5 | Start with RAG. Optional if short on time. |
| 15 | The AI supply chain | 1 | Slopsquatting, plugins and MCP servers, repo rules files, downloaded models. |
| 16 | OWASP and MITRE ATLAS | 0.5 | Frameworks the audience already knows, applied to AI. |
| 17 | Six more things you will be asked about | 0.5 | Insecure output, vendor terms, denial of wallet, attackers using AI, silent model changes, legal and IP. |
| 18 | No single provider does it all | 0.5 | Same logic as vendor risk elsewhere. Independent review needs a second vendor. |
| 19 | Assume injection succeeds | 1.5 | Contain, limit, gate, verify. Egress control is the big one. |
| 20 | Hardware keys and signed work | 1 | A touch proves presence, not understanding. Show what is being approved. |
| 21 | Untrusted text never gets the last word | 0.5 | Frame untrusted text as data, then check mechanically and fail closed. |
| 22 | What a canary looks like | 0.5 | A tripwire token the model has no reason to output. |
| 23 | What testing showed | 1.5 | Code at the point of action beat asking the model. Small samples, said out loud. |
| 24 | What an enterprise harness looks like | 1 | The model is one replaceable part. The control plane is the product. |
| 25 | Four providers, each with a job | 0.5 | Worked example: how the author's harness routes work. |
| 26 | Four feedback loops | 0.5 | Pace, review, learning, audit. |
| 27 | Models inside your boundary | 0.5 | Maximum control, with honest trade-offs. |
| 28 | The harness is not enough | 0.5 | Control it where users actually are: device, browser, network edge, sanctioned tenants. |
| 29 | SAFO and SHIT, one base | 1 | The management layer around AI work, built on Agile. |
| 30 | Shared responsibility for AI | 0.5 | The cloud model you already know. |
| 31 | Buzzword decoder | 0.5 | What to ask instead of accepting a vendor claim. |
| 32 | No AI decision without Cybersecurity at the table | 1 | The point of the whole talk. |
| 33 | Crawl, walk, run | 1 | A phased plan. Fill in where you are today and your timing. |
| 34 | What I need from you | 1 | End the talk on the ask. Do not add content after it. |

## Sections

| Section | Slides | What it does |
| --- | --- | --- |
| Why this matters and what an agent is | 1 to 8 | Frames the risk and defines the words |
| The threats | 9 to 17 | Injection, the trifecta, poisoning, RAG, the supply chain, frameworks |
| Why one provider is not enough | 18 | Vendor risk logic applied to AI |
| Controls that hold up, and testing | 19 to 23 | Contain, limit, gate, verify, with measured results |
| The enterprise path and the decisions | 24 to 34 | How it fits together, the roadmap and the ask |

## Core slides

If you only have time for a few slides, keep these: **Guardrail or rule?**, **What testing showed** and **What an enterprise harness looks like**. They carry the argument.

## If you need to cut time

Cut in this order: RAG, fine-tuning or training; Four feedback loops; Models inside your boundary; the OWASP and ATLAS slide. Never cut the guardrail versus rule slide, the testing slide or the ask.

## Optional slide left out of the timing

The deck also has a **Routing criteria** slide (a table of which task goes to which model, enforced in code). It is left out of the timing above. Use it if your audience wants the detail behind the routing slide.

## Backup slides

Only if asked: the guard rules, the agile work lifecycle, which threats to fix first, if an agent is compromised, and a glossary. The talk ends on the decisions slide, and the appendix is for questions.

## Questions to expect

- **Should we ban AI?** Bans tend to push use to personal accounts. The recommendation is to sanction, contain and monitor.
- **Can a detection filter solve prompt injection?** No complete fix exists. Filters help and get bypassed, so design so a successful injection does not matter.
- **Is the model the risk?** The model alone cannot act. The harness is where it gets power, and its permissions are what you control.
- **Which vendor should we buy?** The talk is not a ranking. Ask the buzzword decoder questions, and test claims on your own data.
- **Do you have proof?** Say what you tested, how small the sample was and what you did not test.
