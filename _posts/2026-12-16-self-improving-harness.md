---
title: "Self-improving harness"
tags: dev, performance, agents, techradar
---

Reading the latest [November Tech Radar](https://www.thoughtworks.com/content/dam/thoughtworks/documents/radar/2026/11/tr_technology_radar_vol_35_en.pdf),
taking notes.

1. [Self-improving harness](https://www.thoughtworks.com/radar/techniques/self-improving-harness) -- something that I touched yesterday with
   MCP tools improvements rigged with asv benchmarks. That's what I'm also build for my SDLC.
2. [Claude Code Mods](https://code.claude.com/docs/en/plugins/mods/overview).
3. [Plugin eval framework](https://github.com/wshobson/agents/blob/main/docs/plugin-eval.md).
4. [Backpass](https://github.com/kunchenguid/backpass) -- training your AGENTS.md with gradient descend.
5. [Context profiling](https://www.thoughtworks.com/radar/techniques/context-profiling) -- yep.
6. [Entire CLI](https://www.thoughtworks.com/radar/tools/entire-cli) or [AgentsView](https://www.agentsview.io/guide/)
   -- I need that to replace my PROMPTSLOG.md.
   
   _"From Code Review to Intent Review"_ (from [entire cli blog](https://entire.com/blog/the-entire-cli-how-it-works-and-where-its-headed)).

   Some ideas: they need a global `--checkpoint-remote` -- when I want to track all my checkpoints across all my sessions on this machine on
   one private repo. And also extend support for more providers (RN is only github, gitlab).
   
7. [`mise`](https://mise.jdx.dev)
8. [Agent suggestion box](https://www.thoughtworks.com/radar/techniques/agent-suggestion-box)

   - [Lovable vent tool](https://lovable.dev/blog/we-gave-our-agent-a-vent-tool)

9. [Feedback sensors for coding agents](https://www.thoughtworks.com/radar/techniques/feedback-sensors-for-coding-agents)
10. [Agent skill cognitive surrender](https://www.thoughtworks.com/radar/techniques/agent-skill-cognitive-surrender)
11. [Agent instruction bloat](https://www.thoughtworks.com/radar/techniques/agent-instruction-bloat)
12. [Progressive context disclosure](https://www.thoughtworks.com/radar/techniques/progressive-context-disclosure)
13. [Graphiti](https://www.thoughtworks.com/radar/platforms/graphiti) -- maybe the engine for storing knowledge in my SDLC?
14. [Herdr](https://www.thoughtworks.com/radar/tools/herdr) -- new term multiplexor -- YAY!!!
15. [Mutation testing](https://www.thoughtworks.com/radar/techniques/mutation-testing)
16. [Human-in-the-loop theater](https://www.thoughtworks.com/radar/techniques/human-in-the-loop-theater)
17. [TLA+](https://www.thoughtworks.com/radar/techniques/human-in-the-loop-theater)

    > ... coding agents have changed the calculus: the cost of using TLA+ has gone down, while its value has gone up

    Also [Quint](https://www.thoughtworks.com/radar/languages-and-frameworks/quint) as an alternative.
18. [Path-to-production mapping](https://www.thoughtworks.com/radar/techniques/path-to-production-mapping).
19. [agentgateway](https://www.thoughtworks.com/radar/platforms/agentgateway) and [litellm](https://www.thoughtworks.com/radar/platforms/litellm).
20. [Threat modeling](https://www.thoughtworks.com/radar/techniques/threat-modeling).
21. [Grilling](https://www.thoughtworks.com/radar/techniques/grilling) -- the `/deep-interview` of OMC.
22. [Codebase cognitive debt](https://www.thoughtworks.com/radar/techniques/codebase-cognitive-debt]
23. Tracking [Team cognitive load](https://www.thoughtworks.com/radar/techniques/team-cognitive-load)

    Example on [google form](https://docs.google.com/forms/d/e/1FAIpQLSfDjBs3KRdLp524ipvhrOIVeqqhBiR2CFDspvvhfWCphjV7XQ/viewform).

    Maybe also can be used in self-improving harness, when changes can also be benched via such forms?

24. [Architectural fitness function](https://www.thoughtworks.com/radar/techniques/architectural-fitness-function).
25. [Toxic flow analysis for AI](https://www.thoughtworks.com/radar/techniques/toxic-flow-analysis-for-ai).
26. [Agent Scan](https://www.thoughtworks.com/radar/tools/agent-scan).
27. [Anchoring coding agents to a reference application](https://www.thoughtworks.com/radar/techniques/anchoring-coding-agents-to-a-reference-application)

    and a [paper](https://martinfowler.com/articles/exploring-gen-ai/anchoring-to-reference.html).
28. [LLM wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) -- Need to build it.
29. [Meat proxy](https://www.thoughtworks.com/radar/techniques/meat-proxy).
