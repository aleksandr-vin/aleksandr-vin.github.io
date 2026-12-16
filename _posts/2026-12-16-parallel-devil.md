---
title: "Parallel devil"
tags: dev, parallel, storm, stress, performance, agents, claude, omc, headaches
---

I'm developing my stuff with Claude Code for the last 1/2 year now, more precisely
with oh-my-claude-code and I like it. It feels closer to the idea that computers
should make humans life easier. I don't need to remember all the quirks of CSS,
or federation settings for OIDC connector, timings, GPIO pins, SSH control socket
arguments, etc. But I need to know they exist and what they are doing. And if I don't
know -- then I can ask.

The [*Birds* project](2026-09-24-birds.md) was one of the first where the potential
of omc was surfaced for me. I had couple of other projects (*Where Is*, *Games for U*),
which I made in the late May. They were still good in practicing omc but more focused
on one thing. The *Birds* shown to me that if you have good imagination, and dare to
try, you will learn and do many crazy things fast!

Then in July the [*Video Debriefs* project](https://2prutsers.com/video-debriefs/)
(and a helper tool
[*screenplay-scripter*](https://github.com/software-engineer-vinokurov/screenplay-scripter))
were done in a weekend. You can see *screenplay-scripter* in action in [this walkthrough
on youtube](https://youtu.be/pSTdEK-J-8M).

I've made MCP servers for namecheap to allow agents add new subdomains to `aleksandr.vin`
and for my IaC.

Then in last week of July, I've spent a week in Germany with a friend, working during
the day and hacking in the evening. We did an MVP for a project, called *BOMwatch*:
to monitor Bill of Materials (BOM) lists for lifecycle changes. Then the last day of that
week my [personal cloud on Hetzner](2024-02-12-personal-cloud-on-hetzner.md) went down
due to RAID failure and *omc* helped me to recover it and made it stronger and better,
here is a status page: [https://pumpking.aleksandr.vin](https://pumpking.aleksandr.vin).

Some changes, that I can quickly remember now, are:
1. Moved from microk8s to k3s
2. Postgress moved out of k8s into a docker-compose
3. added gitea and OIDC provider (also to docker-compose)
4. Souced heavily with healthcheck pings and backups
5. Terraformed provisioning of new projects to k8s and OIDC, so agents can add new project
   and grant access to it to users.

Recently we migrated gitea to foregejo with omc, made a plan first and then executed it.

Somewhere in September, I started a project *Dives* project -- a web app to track my dives.
I was sick and tired of PADI app and Suunto app -- you dive with Suunto computer but them
want to log dives in PADI with their oldstyle UX... Not anymore: I have my custom tailored
UX and fetch my dives from Suunto cloud and sync them to PADI (just in case) and **OWN MY
DATA**. Couple of weeks later, I cloned the concept and created a GYM web app. Where I
track my workouts, plan them with Claude *as a coach* (via MCP server) and again **OWN MY
F'N DATA**.

And since around a month ago I went on a streak: hardened Home Assistant with the help of
omc over weekend. I was already tracking my home server in a repo. Over a weekend we moved
all Tado thermostats to HA, added thermometers, custom scripted schedule with bathroom
boosts (when humidity spikes over 65%), added a bluetooth scanner (running on ESP32) to
listen for smart weight broadcasts and integrated it in HA with a push to VictoriaMetrics
and Grafana dashboards. Made same for OURA ring (check [open_oura
project](https://github.com/Th0rgal/open_oura)): hourly syncs (with pushes to VM and
Grafana dashbords) with HA notifications on the phone. And added periodic home network
scans, home computers status and updates reports with alerts and dashboards.

Couple of weeks ago, I had some crazy idea: what if I want to make a wall climbing spider-robot,
can I do that with omc? Started with a conversation, then handover doc for claude code, then
a new repo with plan, milestones and tickets to track. Project has now MuJoCo simulations
for physics and different gaits for climbing, walk and pressing levers with front legs.
A playground in GoDot for playing with robot on mac and in VR in Quest 2. All with specs,
thresholds, sensor readings, telemetry writings (so omc can inspect it if I spot some
weirdness or problems in playground. We designed the scenario to go from the floor to the
wall (robot has suction caps with syringe and pressure sensors and optional valves) and
optimised it with fuzzy search over night (I prompted smth. like _you have 6 hours to
run the fuzzy search for optimized move during the night_). And omc has custom instructions
to challenge the rules every now and then, with the goal to see non-optimal moves
and find new optimizations. And that is benchmarked across diff scenarios and tracked per
commit with *Air Speed Veolcity* tool [asv.readthedocs.io](https://asv.readthedocs.io/).
That robot needs a separate post. One of the milestones is to 3d print the body parts.
I have a Creality Ender 3 printer but I use it once in a year and everytime it is a pain:
bed is drifted, filament pops from the glass etc. So I asked ChatGPT (at the time when
my weekly limit is over mid week) on how to integrate agent with a printer -- and what
would be the effective use of the agent... And now I have a printer-lab as a code, where
I track inventory, changes, experiments, upgrades and milestones and benchmark changes.
That probably will need another post someday.

I've moved to host my git repos on my fj instance (and push to github from there). And
I split them using orgs: at least 2 are my "company" -- with
projects which I kinda think of potential services -- and my home stuff. In general I have
multiple sessions open in parallel (like now I have 6 terminals with omc sessions). I was
beginning with starting session in the repo folder, but once the number of projects grew,
and I needed to make common changes across many of the repos (like renovate chores, or
a project task with a IaC change), I started to open sessions in the top folder (for org)
and that just worked. But my recent thoughs are about the SDLC and obtined shareds
knowledge across all my projects. Imagine that agent discovers or builds/configures
something in my infra, obtains an instruction on how to do something in general for every
project, or runs an experiment and concludes something about the home network setup.
I want this knowledge be used in future sessions but also not used across the domains.
Like I don't want the knowledge about my home network to be used in "company" projects.
That's what my another project is right now: designing and implementing a superset of
agent's plugins that will pack the SDLC for my setup, that will curate and keep knowledge
base, enforce the standards and steer agents while they work on my projects. One killer
feature here is a continuous benchmarking of the changes in entities (skills, mcps, rules,
etc.) -- so I can see which knowledge or a change in wording improved or regressed
the quality of the SDLC (using asv for this). I've already seen that in practice last
night, while omc improved the wording in MCP server tools for a [*Applyfan*
porject](https://applyfan.aleksandr.vin): started with scenario, implemented it for
automation with anthropic api key, benchmarked across 3 models, spotted problems and
improvement points, then changed descriptions in MCP tools, confirmed with bench run.
BTW there are 2 way to benchmark such agented scenarios: using api keys (billed with $$)
and with isolated claude code runs (using your weekly limit), they do differ according
to Claude Code comparison: like the claude code scenario can perform differently when
run in Claude.ai or Claude Desktop, but at least it can give you first level estimates.
That idea needs a separate post too. Later someday.
