# AI and Security: A Crash Course

Talk materials for "AI and Security: A Crash Course", a briefing by ChiefGyk3D for cybersecurity leadership, and for IT and executives who need the same ideas in plain language. Use it, adapt it and present it to your own leaders.

The talk explains what an AI agent is, how agents fail, and the controls that hold up. It ends with a request: make Cybersecurity a required approver for AI decisions.

> **Before you reuse anything:** you will have to update the materials with your own company information and your own specifics. They are generic enough to reuse, but the examples and numbers are the author's. [Customize for your organization](docs/customize-for-your-organization.md) lists every placeholder and every figure to replace.

## The three things to remember

1. **Agents are privileged non-human actors.** They read untrusted text, hold credentials and take actions.
2. **You cannot reliably filter the attack out.** Prompt injection has no complete fix, so limit the damage.
3. **Rules in code beat instructions to the AI.** Sandboxes, least privilege, hooks and independent review hold up, and they need testing too.

## What is in this repository

| File | What it is for |
| --- | --- |
| [slides/AI-and-Security-A-Crash-Course.pptx](slides/AI-and-Security-A-Crash-Course.pptx) | The 41-slide PowerPoint deck with speaker notes (slides are images, so not text-editable) |
| [docs/talk-outline.md](docs/talk-outline.md) | The slides in order, timed for about 30 minutes, with core slides, cuts and questions to expect |
| [docs/lessons.md](docs/lessons.md) | The ideas of the talk expanded: what to say, the evidence, what to do and how to try it |
| [docs/leadership-brief.md](docs/leadership-brief.md) | A brief you can adapt and present to your own leaders, with the decisions to ask for |
| [docs/rollout-checklist.md](docs/rollout-checklist.md) | A staged way to adopt the controls, with a proof for each stage |
| [docs/customize-for-your-organization.md](docs/customize-for-your-organization.md) | What to replace with your own company information and numbers |
| [docs/harness-case-studies.md](docs/harness-case-studies.md) | Three controls that failed in the author's harnesses, and the rule each produced |

The PowerPoint is the author's deck exactly as presented, watermarked ChiefGyk3D. Because each slide is an image, you cannot edit its text. Use it as a reference, then build your own deck from the documents, which carry the same content, with your own company information and specifics. Remove the author's watermark and examples from anything you present as your own.

## The worked examples: two harnesses

The crash course uses two projects by the author as worked examples of the controls.

- **Strategic Herding of IT Tasks** (SHIT) is the public, portable edition for teams. It works with any AI tool, or none, and a local model is optional. Repository: [Strategic-Herding-of-IT-Tasks](https://github.com/ChiefGyk3D/Strategic-Herding-of-IT-Tasks).
- **Scrum Around and Find Out** (SAFO) is the harness where new controls get built and broken first. Its public repository holds the playbook and a lessons wiki: [scrum-around-and-find-out](https://github.com/ChiefGyk3D/scrum-around-and-find-out). The maintainer's own configuration stays private.

Strategic Herding of IT Tasks and Scrum Around and Find Out are kept at parity on the base features. A control that only exists in one private copy is not one anybody else can verify. Using either project is optional, and nothing here depends on it.

## The short version of the controls

1. **Contain.** A sandbox, with outbound traffic blocked by default.
2. **Limit.** The agent gets its own identity, short-lived scoped credentials and no secrets in reach.
3. **Gate.** Code-enforced checks before each action, outside the model.
4. **Verify.** A second vendor reviews security-relevant changes, tests decide, and everything is logged.

These are speed bumps against accidents and prompt-injected shortcuts. They are not a security boundary against a model that can edit its own state files or signal the guard process.

## Licensing

This repository is licensed under the GNU General Public License, version 3 (see [LICENSE](LICENSE) and [NOTICE](NOTICE)). The two harnesses carry their own licenses in their own repositories. This is not legal advice.

## Contact

Everything is at [links.chiefgyk3d.com](https://links.chiefgyk3d.com).

