---
title: "Different agentalities"
tags: dev, agents, codex, claude-code, comparison, subjecting
---

I mostly work with Claude Code. Like 99% of the time. But Codex was the first cli agent that I tried. And once I tried Claude Code (CC) I didn't come back.

I'm back to it sometimes, when my Claude weekly limit is due, and mostly when it is due in the middle of the week. If it is a day into reset, I'll
better wait.

The problem I observe is that these two agents (I'm talking about their high models, something like Opus 5.5 and GPT-6.3-Astra or GPT 6.2-Sol) are
very different. And I'm not talking about only bare agents, I use orchestrators like oh-my-claude-code (OMC) and oh-my-codex (OMX). And I think I'm
saying it in polite way. In more direct it would sound like this: Codex is dumb.

I do see a lot of people use Codex and they are fine with the result. I am not. And I'm trying to explain it to myself. Maybe it's like different
human personalities: some just click and some just does not. Maybe I just have a click with CC and I feel like I know how to steer it and
the result I get does not surprize me (in bad way). And with Codex it's always like disappointment.

I can remember quickly the case when I was adding new features to my media hosting web app, and reached weekly limit on Thursday night because we
were rocking with CC: we did a lot of new cool things over the week. Then I was still loaded and decided that some tasks we can buld with Codex until the
Sunday reset. I gave him task (don't really remember now -- either with `$autopilot` or with `$deep-interview`) and eventually he started working on
building a HEIC to AVIF conversion on the server, trying to keep HDR. And then he just ended in a loop of experiments, iterating for almost 12 hours
with prompts, different docker runs and whatsoever, like he was in a lab to research a cure for something. Until I yelled at him asking why he is doing
all that and what's going on! At the end on Sunday I reworked the task with CC and it took us maybe an hour in total. It's not really a good comparison
for that particular task, cause I was approaching CC with the knowledge I already got from that session with Codex and frankly speaking I should have been
asking the same task strickly, if I would be in a mood for comparison. Which I was not. So it all is subjective since then. But that does not stop me
from writing it here now.

Another case I noticed yesterday. Again Claude limit was due on Wednesday (working in 5 and more parallel sessions burns tokens fast). And on Thursday night
I decided to give Codex a try again, a greenfield with writing an Obsidian Keeper agent based on the
[LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f). That docc describes a concept of an agent that acts as book-keeper for your
Obsidian vault wiki. Normally keeping your personal knowledge Wiki is hard exactly because of the cost of maintanance of it. And agent is never tired. The
concept defines 3 top ops: *ingestion* -- when you have a raw source (clipped, link or pdf file for ex.) and asks keeper to read it, summarize it and add
entities, links, update other places where it fits, etc. *Query* -- when you ask keeper to find the knowledge about something and he gives you cited results.
And *lint* -- when you aks keeper to revise the wiki, remove conflicts, duplicates etc.

I asked him to make it as an agent plugin, provided that concept file and explained that my Obsidian vault is on iCloud drive, so git control could be tricky.
Technically he completed all that, with high effort on GPT-6.3 Astra it was a fast burn of 5h limit in around an hour or two, then a 3h break, and then
next day, on Friday we continued. I have a plugin now, it's version 0.4.2. Codex made tests, everything is working every time he publishes a version,
a test with isolated `codex`, etc. But fuck how stupid the solution is showing itself eventually. And I am literally considering going greenfield tomorrow
with CC, and again the comparison would be unfair. I'll give some mid-tech details: the plugin has a `keeper.py` script that covers the flows for ingestion,
lint and query. `keeper.py` starts a transaction for ingest operation and then has a commit step, when it updates the wiki index and wiki log. That sounds
like a good architectural choice, cause it keeps a control on the structure of the index and log files, so agent will not _(re)write it at different styles_
each time. So using the `$keeper` agent for 2 days, we released version 0.4.2 last night and I see limitations now. When I asked it to rename the produced
intermediate result (I wanted to review ingest results before commits), he concluded that `keeper.py` does not allow renames. This means that lint op is
limited too, and also my keeper can't reorganize the wiki easily. That led me to thoughts of the design of this keeper: it has good intentions to solve
the inconsistency problems that can occur, but it also heavily limits the agent's possibilities. And then you end up with a bureaucratic keeper in your
vault.
