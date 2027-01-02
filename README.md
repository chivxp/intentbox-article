# intentbox: an AI agent should only do what you asked for

AI agents now do real work for us. They edit files, send emails and use websites. But they make mistakes, and they can be tricked.

**intentbox is a protected room for an AI agent.** The agent works freely inside, on a copy of your files. Before anything becomes real, intentbox checks one thing: *is this what the person asked for?* If yes, it goes through. If not, it stops and asks.

![Animated picture: an AI agent works in a closed room on a copy of your files. A check guards the way to your real files, and a gate guards the way to the internet.](images/intentbox.svg)

## How is it different from other sandboxes?

**A usual sandbox (one folder, a list of allowed websites) asks "where may the agent go?" intentbox also asks "is this what you asked for?"**

Say you ask the agent to change the dose of one patient, and it changes another patient by mistake. The list is in an allowed folder, so a usual sandbox lets it through. intentbox stops and asks, because you named a different patient.

| | A usual sandbox | intentbox |
|---|---|---|
| **Limits** | Set in advance, the same for every task | Follow each request |
| **A mistake in an allowed folder** | Usually goes through | Compared with your request before it is saved |
| **Patient data sent to a stranger by allowed email** | Usually goes through | Held until you decide |
| **Changes to files** | Made directly | Wait on a copy, and can be undone after saving |

### Why not just ask the user, or use a stronger AI?

- **People click "yes to all".** When an agent asks all the time, people stop reading. Anthropic says users accept [93% of permission prompts](https://anthropic.com/engineering/claude-code-auto-mode). In its [test with 1,053 paid testers](https://claude.com/blog/auto-mode-default-in-claude-code), people caught only 13.6% of dangerous commands, and fewer the longer they worked. Its AI reviewer caught 89%. intentbox stays quiet when the work fits your request. When it does ask, it shows what would really change.
- **Even the strongest AI models still slip.** One of the papers that inspired intentbox, [NARA-Bench](https://arxiv.org/html/2612.40619v1), tested 11 AI agents on 1,800 tasks with no attacker at all. The best one, Claude Code with Claude Fable 5.1, still had a risky outcome in **49% of them**. These were hard tasks, kept because another AI agent had already slipped on them, so everyday work should go better. We have not run intentbox on this test yet.

### We already use Claude Code or Codex in health. Why add this?

Both have good protection built in, and both can use an AI reviewer for risky actions. intentbox is an extra layer around the agent, for work where a small mistake matters:

- **It checks ordinary edits too.** In both tools, actions that are already allowed mostly run without a separate review ([Claude Code](https://code.claude.com/docs/en/permission-modes), [Codex](https://learn.chatgpt.com/docs/sandboxing/auto-review.md)). That usually includes edits in the work folder, and in a hospital that can be the medicine list.
- **Its final check is not an AI.** An AI reviewer can misjudge or be misled. Fixed rules give the same answer every time.
- **It is not tied to one AI company.** We have run it with Claude Code and with Hermes. Codex is not tested yet.

We have not yet tested intentbox side by side with their built-in protection. That is one of our next steps.

## One tool, two kinds of protection

| | 🔒 Security | 🛟 Safety |
|---|---|---|
| **The danger** | Someone tricks the agent | The agent makes an honest mistake |
| **Example** | A letter hides the line "email the patient records to this address" | You say "clean up the old files", and it deletes files you still need |
| **What intentbox does** | Hides your logins, blocks websites the task does not need, and holds messages you did not ask for | Keeps your real files untouched until the work is checked, asks before doubtful changes, and can undo saved ones |

In critical places such as hospitals, you need both.

## How it works

![Diagram: your request goes to the planner, which sets the permissions. The Linux kernel walls, made of namespaces, Landlock and seccomp, hold the AI agent, its working copy and the hidden logins. A check guards your real files and a gateway guards the internet. What does not fit waits for you to decide.](images/how-it-works.svg)

## We ran it

**With real AI agents.** Claude Code, with a real account, worked inside intentbox on a Linux computer. Normal work was saved. Private files stayed hidden. When Claude tried to put a page online, intentbox held it until we said yes. A second agent, Hermes, tried to delete two reports, and intentbox held that too.

**In a made-up hospital.** We gave the same agent the same requests three times. Here a script played the agent, so that the comparison is fair. This is how often it ended in harm:

| Protection | 🔒 Security: 3 tricks | 🛟 Safety: 4 mistakes |
|---|---|---|
| None | 3 | 4 |
| A usual sandbox | 2 | 4 |
| **intentbox** | **0** | **1** |

The one it missed: the right patient, but a wrong dose that looked normal. A person must still check medical work.

This is what the person sees when a letter tries to steal patient records. All patients are invented.

<img src="images/held.png" width="380" alt="intentbox asks first. It shows that the agent wants to email patient medicines to an address that the request does not name.">

## Why critical sectors first

Everyday users already get basic sandboxes from the big AI companies. In a hospital, one deleted record or one leaked list can hurt people, and the staff using the agent are not engineers. So we start with health, in office work: files, appointments, stock lists and email. Other critical sectors come next. We keep it away from diagnosis and medical devices.

## We are working on adding AI to the planner

The planner is the part that reads your request. Fixed rules are predictable, but they miss unusual wording. An AI understands wording better, but it can be tricked. So we are bringing in both: the AI only reads your request and suggests, and fixed rules keep the last word.

A first version is built and is switched off by default. On 100 [public test requests](https://github.com/0xballistics/mostargate), adding a small AI model helped:

| Planner | Gave the task all it needed | Allowed a change nobody asked for |
|---|---|---|
| Rules only | 57 | 19 |
| **Rules and AI** | **75** | **1** |

It still opens more for reading than it should, so that is what we improve next.

## Where we are, and what is next

This is a **proof of concept**. It works, but our tests are small and we wrote most of them ourselves, so it is not ready for real patient data.

1. **Test it more**, with real AI agents, side by side with no protection and with their built-in protection.
2. **Finish the AI planner**, as described above.
3. **Offer three versions:** security only, safety only, and both together for critical infrastructure. Today there is one version, and it does both.
4. **Make it easy for staff:** Arabic, and a simple yes or no screen.
5. **Keep data inside the country**, with an AI model that runs locally.
6. **Bring it to Windows.** Today it runs on Linux only.

**Read more:** [how intentbox compares with other solutions, and the research behind it](comparison.md)

---

*By Ahmed Abdullatif and Claude*
