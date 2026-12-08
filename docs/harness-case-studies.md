# Harness case studies and lessons

These come from the author's own harnesses. They show the crash course ideas under real pressure: where each control failed, and what rule came out of it. The crash course lessons are in [lessons.md](lessons.md).

Each lesson has what happened, the evidence, the rule that came out of it, and how to try it yourself. Dates and figures belong to the author's own projects. The deeper playbook and the full lessons wiki are in the [Scrum Around and Find Out repository](https://github.com/ChiefGyk3D/scrum-around-and-find-out), and the portable edition is [Strategic Herding of IT Tasks](https://github.com/ChiefGyk3D/Strategic-Herding-of-IT-Tasks).

## The three failures the controls exist for

| Failure | What it looks like | Control |
| --- | --- | --- |
| Untracked | The agent changes things and nobody can say what or why | Every task has an issue and a board card first |
| Self-approved | One agent writes, reviews and declares done | Separate roles. The lead never implements. Reviewers are not the author. |
| Trusted | It merges because the summary sounded confident | A watcher pins the exact commit and requires a named CI check |

Prompt injection makes all three worse, because text an agent reads can tell it to skip a step. If a control lives only in the prompt, the thing you defend against can argue with it. Put controls in code and process the model does not control.

## Lesson 1: A timeout that failed open

- **What happened.** A guard check had a timeout. When it timed out, the action was allowed through.
- **Evidence.** The check passed on a fast machine every time, so tests were green. On a loaded CI runner it timed out, and the guard waved actions through.
- **Rule now.** A timeout denies. Slow is not safe, and an unknown answer is a no.
- **Try it.** Find every security check that has a timeout or an error path. For each, write down what happens on timeout. Then test it under load, not on your laptop.

## Lesson 2: Done, but never run for real

- **What happened.** An apply was reported done but was never run end to end. A placeholder address went live and caused a false outage of about seven hours. The idle alarm that should have caught problems failed on every run, so nothing said so. A patched guard then blocked the local model command itself.
- **Evidence.** Four separate failures, one habit: calling something done without proving it.
- **Rule now.** Three parts. A live end-to-end check. Automatic rollback. A rehearsal with a deliberately broken input, to confirm the safety net actually catches it.
- **Try it.** Add one deliberately broken input to your next change and confirm your alarm fires. If it does not, your alarm is decoration.

## Lesson 3: Tests that passed on stand-ins

- **What happened.** The test suite was green, but it passed against stand-ins for the real script. The real blocked script was still being denied.
- **Evidence.** The tests were checking a model of the system, not the system.
- **Rule now.** A pass on a stand-in proves the stand-in works. Test the real artifact, then trust the result.
- **Try it.** List what your tests replace with fakes. For each fake, name the one real run that proves the fake matches reality.

## Lesson 4: A rule without a measurement is a wish

- **What happened.** The policy said text work goes to a local model first. An audit flagged six days with many text writes by the lead and zero local model calls.
- **Evidence.** The audit output. The policy existed and the behavior did not.
- **Rule now.** Every routing rule has a counter. The harness reports drift instead of assuming compliance.
- **Try it.** Pick one rule your team believes it follows. Write the query that would show a violation, and run it.

## Lesson 5: Review stops on a result

- **What happened.** Review without a stop condition goes on until someone feels done, or until someone is tired.
- **Rule now.** Adversarial reviewers attack every change. The loop is review, findings, fixes, review again, and it ends when a round finds no High or Critical finding. Lower severity items are tracked and are not blockers. Cap the rounds, and bring a fresh reviewer after a few, so nobody burns tokens in a loop.
- **Try it.** Write your definition of a blocking finding before the first review, not during it.

## Lesson 6: The costly tier needs a human, and the human needs to approve the right thing

- **What happened.** Expensive models cost real money and are where the riskiest work goes. An agent that can spend them freely is an agent that can spend your budget.
- **Rule now.** The costliest tier runs only after a human approves the exact brief. A strong, phishing-resistant approval (for example a hardware security key that needs a PIN and a touch) signs the exact brief, a nonce and a short expiry. The approval is single use. A touch alone proves presence, not what was agreed, so the signature covers the brief itself.
- **Evidence.** The author's implementation went through 16 rounds of adversarial review and ended with a 26,512-test suite. That shows how much hostile attention an approval gate deserves. It is not a target.
- **Try it.** Whatever approval you use, check what it binds to. If it does not bind to the exact request, it can be replayed for a different one.

## Lesson 7: Cost savings are structural

- Text work goes to a local model first, and a check applies what it produced.
- Mechanical work goes to a cheap transcriber that reports every deviation from the spec.
- Routing shifts work off the costly model as the weekly quota is used up (the author uses five pace modes: normal, shift, lean, hard, lockdown).
- The author's own estimate is about 3X code output on personal projects, with fewer vulnerabilities reaching merge, and one local run triaged 114 issues in minutes. The sample is small (12 logged tasks on one day, on one host). Treat it as direction, not proof, and measure your own.

## Honest limits

These guards are speed bumps. They stop accidents and prompt-injected shortcuts. They are not a security boundary against a model that edits its own state files or signals the guard process. Closing that gap needs a protected component outside the model's reach.

Do not call a speed bump a wall. If your leaders ask whether this makes agents safe, the honest answer is that it makes agent work visible, reviewable and harder to do by accident, and that the remaining risk has an owner and a plan.

## Agile mapping

| Agile practice | What the harness does |
| --- | --- |
| Backlog | Every task is an issue before work starts |
| Sprint board | One card per task. The board is the record. |
| Scrum master | The lead manages and unblocks. It never implements. |
| Definition of done | A review round with no High or Critical finding, and a named CI check |
| Standup | An audit reports drift between the board and the work |
| Retro | Every failure becomes a rule, a hook or a test |

Teams and project managers already know these words, so the controls land in a language they use.
