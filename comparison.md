# How intentbox compares

Others work on the same problem, and some have been at it longer.

| Solution | Where the limits come from | Who makes the final check |
|---|---|---|
| [Claude Code](https://code.claude.com/docs/en/sandboxing) and [Codex](https://learn.chatgpt.com/docs/sandboxing/auto-review.md) built-in protection | Settings, and your messages | You, or an AI reviewer |
| Symbolic Guardrails [3] | Rules written for each field of work | Fixed rules |
| CAPER [4] | Your task | An AI |
| Argus [5] | Your request, read by an AI | The system, with an AI for unclear cases |
| AaOS [6] | A policy set by an administrator | Fixed rules, then a person |
| **intentbox** | **Your request** | **Fixed rules, then you** |

**What we combine:** limits that come from your request, a final check by fixed rules and not by an AI, and file changes that wait on a copy. It runs on Linux without administrator rights.

**Where others are ahead:** most of the research projects were tested on larger sets of tasks, and the built-in tools are ready to use today.

## References

1. [Securing Agentic AI with OS-Level Intent-Driven Capabilities](https://arxiv.org/html/2612.38895v1), 2026. The idea that started intentbox.
2. [From Security to Safety: Towards Non-Adversarial Risks of AI Agents](https://arxiv.org/html/2612.40619v1) (NARA-Bench), 2026. Why mistakes matter even without an attacker.
3. [Don't Make Models Guess Security and Safety: Symbolic Guardrails for Domain-Specific AI Agents](https://arxiv.org/pdf/2604.15579), 2026.
4. ["Shall We Approve?" Consequence-Aware Approval for Autonomous Coding Agents](https://arxiv.org/pdf/2610.40753) (CAPER), 2026.
5. [Kernel-Layer Runtime Defense for LLM Agents Against Indirect Prompt Injection](https://arxiv.org/html/2611.36530) (Argus), 2026.
6. [The Agent Runs in Ring 3: An Operating System Kernel for LLM Agents](https://arxiv.org/html/2612.14107v1) (AaOS), 2026.
7. [Caging the Agents: A Zero Trust Security Architecture for Autonomous AI in Healthcare](https://arxiv.org/pdf/2603.17419), 2026.
8. [AgentWall: A Runtime Safety Layer for Local AI Agents](https://arxiv.org/pdf/2605.16265), 2026.
9. [Mostargate](https://github.com/0xballistics/mostargate), the public test requests used for the planner.
10. Anthropic, [Claude Code auto mode](https://anthropic.com/engineering/claude-code-auto-mode) and [the test with paid testers](https://claude.com/blog/auto-mode-default-in-claude-code). How often people approve, and what they miss. Anthropic sells the AI reviewer that it compares them with.

---

[Back to the article](README.md)
