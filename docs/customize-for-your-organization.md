# Customize this for your organization

These materials are generic enough to reuse, but they are not finished for you. **You must update them with your own company information and your own specifics before you present or publish anything.** Some things in them are the author's own setup and numbers, and they only make sense as the author's.

## 1. Replace the placeholders

These markers appear in [leadership-brief.md](leadership-brief.md) and [rollout-checklist.md](rollout-checklist.md). Find them all with `grep -rn "\[YOUR\|\[PILOT\|\[DATE" docs`.

| Marker | Replace with |
| --- | --- |
| `[YOUR COMPANY]` | Your organization's name |
| `[YOUR TEAM]` | The team presenting or owning this |
| `[YOUR LEADERSHIP]` | The audience: your executives or security leadership |
| `[YOUR PRESENTER]` | Who is speaking |
| `[YOUR AI TOOLS]` | The AI tools you already use or will sanction |
| `[YOUR CODE HOST]` | Where your code lives and where branch protection is enforced |
| `[YOUR CI GATE]` | The named CI check a merge must pass |
| `[YOUR POLICIES]` | Your existing policies the new controls must fit (data handling, vendor risk, access) |
| `[YOUR DATA CLASSES]` | Your data classification scheme |
| `[YOUR RISK OWNER]` | The person or role accountable for AI risk |
| `[YOUR CURRENT AI POLICY AND APPROVED TOOLS]` | An honest statement of where you are today |
| `[YOUR STATUS]` | Your assessed state for each exposure row: known, partial, unknown |
| `[PILOT START]`, `[PILOT END]` | The pilot window you propose |
| `[DATE]` | The presentation date |

## 2. Replace the author's numbers and examples

These come from one maintainer's own tests and projects. Do not present them as your results.

| Item | The author's example | What to do |
| --- | --- | --- |
| Injection test | Three local 4 billion parameter models, 24 runs each, five attack kinds | Run your own, or present it clearly as the author's |
| Undefended success rate | Followed hidden instructions 71 to 84 percent of the time | Replace with your measurement |
| Prompt-only hardening | No detectable effect (7 points, interval minus 2 to 17) | Replace or attribute |
| Argument gate in code | Safe runs 67 to 75 percent rose to 92 to 100 percent | Replace or attribute |
| Model-based checker | About 84 down to about 5 percent, with about 38 percent of benign security text hard-blocked | Replace or attribute |
| Ambient access story | An agent used the author's SSH key | Use your own incident, or attribute |
| The PowerPoint in `slides/` | Image-only deck, watermarked ChiefGyk3D, with the author's examples and numbers | Use as a reference only. Build your own deck from these docs, or retype the slides |
| Routing slides | The author's four providers and how work is routed | Replace with your own stack, or cut |
| Harness case studies | Three failures from the author's harnesses ([harness-case-studies.md](harness-case-studies.md)) | Keep as attributed lessons, or add your own |
| Harness figures | 16 review rounds, a 26,512-test suite, about 7 hours of false outage, 114 issues triaged, about 3X code output on 12 logged tasks | Do not quote as yours. Measure your own. |

## 3. Re-check facts that change

- **Incidents.** EchoLeak (CVE-2025-32711) and CamoLeak. Re-read the vendor and CVE records and re-check severity, fix dates and exploitation status.
- **Studies.** The 2025 poisoning study (about 250 poisoned documents, a narrow backdoor in models up to 13 billion parameters). Re-check for newer results.
- **Frameworks.** OWASP Top 10 for LLM Applications (2025 numbering) and MITRE ATLAS technique IDs change between editions. Cite the year and check on their sites.
- **Vendors.** Product names, acquisitions and capabilities in the edge and device slides change often. Name products only after you have checked, and say which claims you tested.
- **Law and policy.** Anything about the EU AI Act, data residency or your sector's rules needs review by the people who own it.

## 4. Decisions only you can make

- Whether to ban, sanction or tolerate hosted AI tools. The materials recommend sanction, contain and monitor.
- Which data classes may touch which tools.
- How fast to move through crawl, walk and run.
- What to spend on a pilot.
- Who gets the Cybersecurity approver role and how fast an intake request is answered.

## 5. Things to keep out of anything public

Before you publish, share outside your organization or post a deck, remove or generalize: company names, internal hostnames and addresses, machine identifiers, credentials of any kind, unfixed security findings, private repository details and anything under an agreement that restricts disclosure. A war story is more useful with the identifying details taken out.

## 6. Pre-share checklist

- [ ] Every placeholder is replaced.
- [ ] Every figure is yours, or clearly marked as the author's example.
- [ ] Facts in section 3 were re-checked this week.
- [ ] Section 5 was applied.
- [ ] Someone who did not write it has read it.
- [ ] You can state the limits out loud: what you tested, how small the sample was and what you did not test.

## The worked examples

[Strategic Herding of IT Tasks](https://github.com/ChiefGyk3D/Strategic-Herding-of-IT-Tasks) and [Scrum Around and Find Out](https://github.com/ChiefGyk3D/scrum-around-and-find-out) are public repositories you can read and adapt under their own licenses. Using them is optional. The controls in these materials do not depend on either one.
