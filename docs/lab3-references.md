# Lab 3 references: Steering the agent

## Lab 2 follow-up

- [Detecting and preventing distillation attacks](https://www.anthropic.com/news/detecting-and-preventing-distillation-attacks): Anthropic’s report on the activity it attributed to DeepSeek, Moonshot, and MiniMax. A model’s answer about its own identity does not show how it was trained.
- [The Instruction Hierarchy](https://arxiv.org/abs/2404.13208): OpenAI’s paper on training models to give priority to trusted instructions over text from other sources.
- [Tell the model about its environment](lab-assignments.md#tell-the-model-about-its-environment) and [Record the session](lab-assignments.md#step-1-record-the-session): Try the date example and trace what the harness sends to the model.
- [XTerm control sequences](https://invisible-island.net/xterm/ctlseqs/ctlseqs.html): The terminal reference for the pink text example. Look for “Set Graphics Rendition.”

## Guardrails and security

- [Guardrails exercise](lab-assignments.md#guardrails): Compare an instruction with a rule that applies to only some tools.
- [Claude Code sandboxing](https://code.claude.com/docs/en/sandboxing), [Bubblewrap for Linux](https://github.com/containers/bubblewrap), and [Pi security guidance](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/security.md): See how different tools restrict access to files and networks.
- [The lethal trifecta](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/): Simon Willison explains why private data, untrusted input, and a way to send data out are a risky combination.
- [We Have a Package for You!](https://www.usenix.org/conference/usenixsecurity25/presentation/spracklen): A study of package names that models invent. Make sure that a package exists and that you trust its publisher before you install it.

## Instructions, skills, and tools

- [AGENTS.md](https://agents.md/): Repository instructions for coding agents. See the [project instructions exercise](lab-assignments.md#project-instructions) for a small example.
- [Agent Skills specification](https://agentskills.io/specification): The `SKILL.md` format and progressive disclosure. Progressive disclosure means that the agent loads details only when needed. Try the [skills exercise](lab-assignments.md#skills).
- [Model Context Protocol (MCP)](https://modelcontextprotocol.io/specification/latest): A protocol that connects an agent to tools and data.
- [Advanced Context Engineering for Coding Agents](https://github.com/humanlayer/advanced-context-engineering-for-coding-agents/blob/main/ace-fca.md) and [HumanLayer’s Research–Plan–Implement skill](https://github.com/humanlayer/skills/blob/main/plugins/rpi/skills/rpi/SKILL.md): Public examples of how to research, plan, and implement in separate sessions.

## llms.txt

- [The llms.txt proposal](https://llmstxt.org/): The format for a Markdown index of useful pages. It is a proposal, not a web standard.
- [FastHTML index](https://www.fastht.ml/docs/llms.txt) and [Web Devs Quickstart](https://www.fastht.ml/docs/tutorials/quickstart_for_web_devs.md): Start at the index for the demo. Ask the agent how to install FastHTML and run a minimal app. Ask it to cite the page that it used.
- [OpenAI](https://developers.openai.com/llms.txt), [Anthropic](https://platform.claude.com/docs/llms.txt), and [Gemini API](https://ai.google.dev/gemini-api/docs/llms.txt): Live examples from developer documentation.
- [Google Search guidance](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide): Google Search does not use this file. Publishing an index does not guarantee that agents will find or use it.

## Spec-driven development

A spec describes what a change must do. Review it before the agent writes code, then use it to test the result.

- [OpenSpec](https://github.com/Fission-AI/OpenSpec): Read the [concepts](https://github.com/Fission-AI/OpenSpec/blob/main/docs/concepts.md#delta-specs) for delta specs, which describe changes to existing requirements. See the [workflows](https://github.com/Fission-AI/OpenSpec/blob/main/docs/workflows.md) for how to propose, apply, and archive a change.
- [GitHub Spec Kit](https://github.com/github/spec-kit): Start with the [quickstart](https://github.github.com/spec-kit/quickstart) for the steps from specification to implementation. The [methodology](https://github.com/github/spec-kit/blob/main/spec-driven.md) explains the constitution, a set of project rules.
- [Kiro specs](https://kiro.dev/docs/specs/) and [Understanding Spec-Driven Development](https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html): Optional reading. Kiro builds specs into its coding environment. Birgitta Böckeler compares Kiro, Spec Kit, and Tessl.

## Native tool calling demo

With native tool calling, the model requests a tool in a structured API field. The harness still runs the tool and returns the result.

- [Use the OpenAI SDK](lab-assignments.md#use-the-openai-sdk) and [Native tool calling](lab-assignments.md#native-tool-calling): The two workshop exercises that the demo builds on.
- [OpenAI JavaScript SDK](https://github.com/openai/openai-node) and [OpenRouter setup](https://openrouter.ai/docs/quickstart#using-the-openai-sdk): Set up the SDK with the provider that the workshop uses.
- [OpenRouter tool calling guide](https://openrouter.ai/docs/guides/features/tool-calling) and [Chat Completions API reference](https://developers.openai.com/api/reference/resources/chat/subresources/completions/methods/create): Look for tool definitions, model tool requests, and how to send results back.
