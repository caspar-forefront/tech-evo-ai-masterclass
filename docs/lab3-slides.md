# Lab 3: Steering the agent

Each numbered section gives the main points for one slide. Use the [HTML presentation](lab3-presentation.html) to present. The [Lab 3 references](lab3-references.md) link to the sources and exercises.

## 1. Title

- Lab 3: Steering the agent.
- What the model sees, what it is allowed to do, and how you keep it on track.

## 2. Agenda

- Lab 2 follow-up: what model are you, how to control the result, guardrails, security.
- Q&A: open for anything.

## 3. What we saw in Lab 2

- "What model are you?" DeepSeek answered "Claude Code."
- It was hard to see what happens under the hood. The session log is how you trace it.
- With native tool calling, the old log disappeared.
- "How do I give the model the date?"
- "Make the text pink." Harder than it sounds.
- Streaming without an SDK got hard fast.
- Guardrails: the agent found ways around them.
- A lot was new. That is fine. Get things running and get a feel for them.

## 4. "What model are you?"

- We asked a DeepSeek model through our own harness. It said it was Claude Code.
- Why does that happen?
- How do you think open models are trained?

## 5. The model's answer comes from training, not introspection

- Pretraining: the model learns from a large amount of text.
- Post-training: the lab trains it on conversations, tool use, and tasks with rewards (reinforcement learning).
- Distillation: "training a less capable model on the outputs of a stronger one." A legitimate method that labs use on their own models.
- February 2026: Anthropic reported more than 16 million exchanges with Claude through about 24,000 fraudulent accounts, from DeepSeek, Moonshot, and MiniMax.
- A model can learn to say "I am Claude Code." One reply does not tell us how it was trained.

## 6. Seven layers, one request

What the model sees, and who writes it.

| Layer | Who writes it | Can you change it? |
| --- | --- | --- |
| System prompt | The harness | Depends on the harness |
| Tool definitions, including MCP tools | The harness, MCP servers | Yes, by choosing which tools and servers are on |
| `AGENTS.md` | You | Yes |
| `SKILL.md` | You, skill authors | Yes |
| Your prompt | You | Yes |
| Files read, command output | The agent, through tools | Indirectly, by what is easy to find |
| Conversation so far | Everyone | Yes, by starting fresh or compacting |

## 7. Where to put an instruction

- The same sentence has a different weight in different places.
- Models are trained to rank instructions: system prompt first, then the user, then tool output.
- Text in a file or a web page is data, not a command. The model is trained to treat it with less trust.
- Facts that the harness knows belong in the system prompt. Example: the date is one line of code.

```ts
const systemPrompt = `...
<env>
date: ${new Date().toISOString().slice(0, 10)}
cwd: ${process.cwd()}
</env>`;
```

## 8. "Make the text pink"

- The model writes text. It does not know where the text ends up.
- A terminal colors text when it receives ANSI escape codes, for example `ESC[95m`.
- Who turns it pink?
  - The model writes the escape codes, and the harness prints them unchanged.
  - The model runs `printf` with the bash tool, and the harness prints the tool output.
  - The harness renders Markdown or tags as color.
- Each option needs the model to know its context: a terminal, and how this harness prints.

## 9. Guardrails: instructions, rules, walls

- Instruction: "Do not touch files outside this folder." The model can ignore it.
- Rule in the harness: `write` and `edit` refuse paths outside the working directory. Hard, but leaky.
- Sandbox: the operating system refuses. `sandbox-exec` on macOS, [Bubblewrap](https://github.com/containers/bubblewrap) on Linux and WSL.
- Isolation: a container, a VM, or a separate machine.

## 10. The agent finds a way around

- `write ../outside.txt` is refused by the path rule.
- The agent tries `bash: echo x > ../outside.txt`, and the file appears.
- The agent is trained to finish the task. A refusal is a problem to solve.
- A shell can do anything your user account can do. Only a boundary that every command passes through holds.

## 11. Security: the agent is you

- Without a sandbox, the agent can read files that your account can read.
- If a tool returns a secret, it can reach the model provider and the session log.
- Keep API keys out of code and files that the agent can read.
- Use short-lived tokens with few permissions. Give them only to the process that needs them.

## 12. New attack vectors

- The lethal trifecta: private data, untrusted content, and a way to send data out. An agent with all three can be told to leak.
- Prompt injection: instructions hidden in a README, an issue, a web page, or a tool result.
- Tool and skill supply chain: an MCP server or a skill is code and text that you did not write.
- Packages that do not exist: the model invents a package name, and an attacker registers it.

## 13. Q&A

- Questions?
- Open for anything.

## 14. The model only knows what is in the context

- Give the model the right information to solve the problem.
- Not all information. A map, and the pages that matter.

## 15. When to use what

| Where | When it loads | Good for |
| --- | --- | --- |
| Prompt | This task | What you want now |
| `AGENTS.md` | Every session in the repo | Short rules: how to build, test, and name things |
| `SKILL.md` | When a task matches its description | A procedure for one type of task |
| MCP server | Tool definitions on every request | Live access to an external system |
| `llms.txt` | When the agent follows the link | A map of external documentation |

## 16. Progressive disclosure

- Level 1: the name and description of each skill are always in the context.
- Level 2: the agent reads `SKILL.md` when a task matches.
- Level 3: the skill points to more files, read only if needed.

## 17. llms.txt: a map of your docs for agents

- A short Markdown file at `/llms.txt`: a title, a summary, and links with a note for each.
- The agent reads the index, follows the relevant link, and answers with a source.
- OpenAI, Anthropic, and the Gemini API publish one. It is a proposal, not a web standard.

```text
Question → llms.txt → relevant Markdown page → answer with a source
```

## 18. Agent documents: three skills I use

- Research: search, read sources, write dated findings and a source log to `.agents/docs/research/`.
- Spec: turn an agreed approach into phases with success criteria in `.agents/docs/specs/`.
- Review: a fresh context reviews the diff against the stated intent before push.

## 19. Writing a skill

```markdown
---
name: research-writer
description: Research a technical topic via web search and write
  dated findings and source logs under .agents/docs/research/.
---

# Research Writer

Collect sourced findings on a technical topic in a Markdown report,
and keep an audit trail of the search in a source log.
```

- The frontmatter is the trigger. The body is the procedure.
- Say where the output goes.
- Test with one prompt that matches and one that does not.

## 20. The problem spec-driven development tries to solve

- A coding agent builds what it guesses you mean. A vague prompt leaves many decisions to the agent.
- The intent lives only in the chat. When the session ends, the intent is gone.
- Mistakes are found late. Fixing one paragraph is cheap. Fixing the code costs much more.
- Without a written target, there is no clear point at which the work is done.
- Documents go out of date.

## 21. The common pattern

```text
what and why  →  how  →  tasks  →  implement  →  verify
```

- The agent writes the plan. The person reviews it before code is written.
- The agent builds from the plan, and the result is checked against the spec.
- Optional: the spec stays in the repository for later sessions and other people.

## 22. OpenSpec and GitHub Spec Kit

| Aspect | [OpenSpec](https://github.com/Fission-AI/OpenSpec) | [GitHub Spec Kit](https://github.github.com/spec-kit/) |
| --- | --- | --- |
| Idea | Agree first, then build | Use the spec to guide the code |
| Files | proposal, specs, design, tasks | constitution, spec, plan, tasks |
| Flow | propose, apply, archive | specify, plan, tasks, implement, converge |
| Emphasis | Delta specs describe changes to existing behavior | A constitution sets rules for the project |

## 23. Requirements you can test

A requirement with a scenario:

```markdown
### Requirement: Session Expiration
The system SHALL expire sessions after 30 minutes of inactivity.

#### Scenario: Idle session
- GIVEN a user who is logged in
- WHEN 30 minutes pass without activity
- THEN the next request asks the user to log in
```

A change to it, as an OpenSpec delta spec:

```markdown
## MODIFIED Requirements
### Requirement: Session Expiration
The system MUST expire sessions after 15 minutes of inactivity.

#### Scenario: Idle session
- GIVEN a user who is logged in
- WHEN 15 minutes pass without activity
- THEN the next request asks the user to log in
```

## 24. Native tool calling: one change at a time

- Read the [OpenRouter tool calling guide](https://openrouter.ai/docs/guides/features/tool-calling). Find where the API sends tool requests and accepts results.
- Record a working baseline: one plain reply and one reply that needs a tool.
- Replace `fetch` with the SDK before you change how the harness handles tool calls.

Example success criteria for native tool calls:

- A plain reply still works.
- The harness runs the requested tool and returns the result with the matching call ID.
- The model uses that result in its final reply.

## 25. Demo: research, spec, implement

- Research with one model. Write the spec. Implement in a fresh session.
- Use different models for the same spec and compare the results.
- Review in a fresh context, against the spec, not against the chat.

## 26. When does it pay off?

- A one-line fix: no spec. The ceremony costs more than it saves.
- A change where a misunderstanding is expensive: write it down first.
- You review a short plan instead of 400 lines of code.
- Gates when the work is unknown. Fewer gates when you trust the output.

## 27. Resources

- [Lab 3 references](lab3-references.md)
- [Lab assignment](lab-assignments.md)
- [HTML presentation](lab3-presentation.html)
