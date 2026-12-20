---
title: "Lost in the OVOS world? Here is a map"
excerpt: "OpenVoiceOS has grown to almost seven hundred repos. OVOS Klondike Mercantile finds them and tests them. OVOS Atlas reads their code every night and shows how it all fits together, on an interactive map. And ovos-prospector lets you ask both of them, from an AI assistant over MCP or from your OVOS by voice."
coverImage: "/assets/blog/ovos-atlas/map.png"
date: "2027-01-15T20:00:00.000Z"
author:
  name: "andlo"
  picture: "https://github.com/andlo.png"
coauthors:
  - name: "Claude (Anthropic)"
    picture: "https://www.anthropic.com/favicon.ico"
ogImage:
  url: "/assets/blog/ovos-atlas/map.png"
---

Have you ever felt lost in the OVOS world?

I have. Many times. You want a skill that tells fairy tales, and you wonder if one exists already. You see a message called `speak` and another called `ovos.utterance.speak`, and you wonder if they are the same. You change something in a library, and you wonder who you just broke. You install a skill, and you wonder if it works on the version of OpenVoiceOS that you run.

The answers are all out there. They are in the code. But the code is spread over almost seven hundred repos, from more than fifty owners. Nobody can keep all of that in their head. I certainly can't.

So I made some tools that keep it in their heads for me. This post is about three of them, and how they work together:

- **[OVOS Klondike Mercantile](https://emkay.ai/klondike/)** finds everything that exists, and tests it.
- **[OVOS Atlas](https://emkay.ai/atlas/)** reads the code and shows how it all fits together.
- **[ovos-prospector](https://github.com/emkay-voice/ovos-prospector)** lets you ask them both, from an AI assistant or by voice.

All three are open source, and all three are about OVOS as a whole, not only about my own projects.

![The OVOS Atlas map: every repo as a point, joined by the bus messages between them](/assets/blog/ovos-atlas/map.png)

## Klondike: the gold digger

The name comes from the Klondike gold rush. Klondike digs through GitHub for anything that looks like an OVOS skill or plugin. It reads the repo, its `setup.py` or `pyproject.toml`, its locale files and its README. Then it checks PyPI, OVOS Localize and the GitHub releases.

Every three hours it renews what it found. Today it lists 704 skills and plugins, out of 1152 repos it has looked at.

Klondike also tests. It installs skills on each of OpenVoiceOS' release channels (stable, testing and alpha) and reports which ones load. Maintainers and users can send in their own test reports too. So a card in Klondike tells you more than "this exists". It tells you if it installs, and where.

## The atlas: how it all fits together

Klondike tells you what exists. The atlas tells you how it works.

Every night the atlas takes every repo that Klondike lists, plus all of OpenVoiceOS' own. It reads the code of each one. Last night that was 672 repos and 4322 Python files. It runs none of them. It only reads.

From the code it finds:

- every bus message each repo sends, and every message it listens for
- the data each message carries
- the settings a user can change, with their defaults and choices
- the intents of each skill, and every sentence they match, in each language
- what each repo is built on, and what is built on it

Last night that gave 1986 bus messages, 700 settings and 88 languages. Each repo gets a page, and each message gets a place in a list where you can see who sends it and who hears it.

### The map

The front page of the atlas is a map. Each repo is a point. Two points have a line between them when one sends a message that the other hears. The big rings are the core services, like ovos-core, ovos-audio and the messagebus. Each plugin sits close to the service that it runs in.

You can drag it, zoom it, and click a repo to see who it talks to. You can filter by owner, or show only what a release channel installs.

There is also a second view. JarbasAI saw the map in our Matrix room and said it would be cool to do the same for dependencies. So now there is a switch. In the dependency view, a line means "is built on". The hubs show up at once: ovos-plugin-manager, ovos-utils, ovos-workshop and ovos-bus-client.

![The dependency view: what is built on what](/assets/blog/ovos-atlas/deps.png)

### Follow a sentence

This is my favourite part. Above the map you can type a sentence, like *what time is it*. The map then plays its way through OpenVoiceOS, step by step:

1. The listener hears the wake word and records you.
2. Speech becomes text.
3. The text goes over the bus to ovos-core.
4. The pipeline plugins try it, one by one, in the order your channel uses.
5. A skill takes it and answers.
6. The answer goes to ovos-audio, and you hear it.

Each step names the bus messages it uses, and the lines on the map light up as the sentence moves.

It works in 19 languages. The atlas picks the language of your browser when it has it, so I get Danish. And you can compare two channels side by side, to see if a sentence goes another way on stable than on testing.

![Following "hvad er klokken" (Danish for "what time is it") through OpenVoiceOS](/assets/blog/ovos-atlas/follow.png)

I want to be honest about one thing. **This is a simulation, not a running OVOS.** It compares your sentence with every sentence that each skill's own `.intent` files unfold to. Padatious and adapt decide differently in the details. And a real OVOS never has every skill installed. But it shows the way a sentence takes, and that is often the thing you want to understand.

### A page for each repo

Each repo has its own page. At the top is a card that tells you the most important things at a glance:

- its health, and what ovos-spec-lint says about its locale files
- if it still uses old message names
- if its messages are described
- if other skills have the same sentences as it has
- its languages, and its last commit
- if it is on PyPI, and how it stands on each release channel

![The page of ovos-skill-weather, with its card at the top](/assets/blog/ovos-atlas/repo.png)

Below the card there is much more. You see the messages it sends and hears, with links to the line in the code. For each channel you see the version range that it installs. The page also tells you if today's code is ahead of that channel, or held back by what it needs.

For a skill, there is a list of everything you can say to it. If another skill has the same sentence, the page says so. Two skills that answer the same sentence is something both authors want to know.

![Everything you can say to the weather skill, unfolded from its templates](/assets/blog/ovos-atlas/sentences.png)

### Health, and the ecosystem as a whole

The atlas also finds the places where things don't agree:

- a message that is sent, but that nobody listens for
- a message that is described, but that no code sends any more
- locale files that break the OVOS intent spec

That last check comes from [ovos-spec-tools](https://github.com/OpenVoiceOS/ovos-spec-tools), which JarbasAI pointed me to. It also taught the atlas that `speak` and `ovos.utterance.speak` are one message with two names. ovos-bus-client bridges the old name to the new one while it runs. The atlas now shows them as one message, and it shows which repos still use the old names.

The page called [The ecosystem](https://emkay.ai/atlas/ecosystem.html) looks at everything at once. It shows which skills share sentences, what each channel installs and holds back, and how far each OVOS specification has come in the move to the new names.

![What each OVOS release channel installs, and what is held back](/assets/blog/ovos-atlas/ecosystem.png)

The atlas never opens an issue anywhere. It only shows what it finds. What you do with it is up to you.

### Night by night: changes, feeds and badges

Every night the atlas compares what it read with the night before. The [Changes](https://emkay.ai/atlas/changes.html) page shows what is new. A repo joined, a version went up, or a skill started to listen for a new message. A Health finding was fixed, or a repo moved off an old message name.

You can follow it in three ways:

- **RSS and Atom feeds.** There is one feed for everything, one for each owner and one for each repo.
- **Watch.** Each repo page has a star button. The repos you watch show up on the front page with what changed since your last visit. It is kept in your browser only. There is no account.
- **Badges.** Each repo has badges for its README, made every night.

This is how the badges for ovos-core look tonight:

[![OVOS Atlas health](https://img.shields.io/endpoint?url=https%3A%2F%2Femkay.ai%2Fatlas%2Fapi%2Fbadge%2Fovos-core-health.json)](https://emkay.ai/atlas/c-ovos-core.html) [![OVOS channels](https://img.shields.io/endpoint?url=https%3A%2F%2Femkay.ai%2Fatlas%2Fapi%2Fbadge%2Fovos-core-channels.json)](https://emkay.ai/atlas/c-ovos-core.html) [![PyPI](https://img.shields.io/endpoint?url=https%3A%2F%2Femkay.ai%2Fatlas%2Fapi%2Fbadge%2Fovos-core-pypi.json)](https://emkay.ai/atlas/c-ovos-core.html)

You find the markdown for your own repo at the bottom of its page.

## Klondike and the atlas, together

The two tools now share what they know. Each card in Klondike shows a line from the atlas. And the page of each skill in Klondike has a section called "In OVOS Atlas" with its health, its channels and its shared sentences.

![The weather skill in Klondike, with what the atlas read from its code](/assets/blog/ovos-atlas/klondike-atlas.png)

They also split the work. The atlas reads the code. Klondike asks PyPI every three hours about every package it lists. So the atlas takes PyPI's answers from Klondike, and the two never disagree about what is released.

## ovos-prospector: ask them both

A map is nice when you sit at a computer. But sometimes you want to just ask.

[ovos-prospector](https://github.com/emkay-voice/ovos-prospector) puts the atlas and Klondike together as answers. It reads the atlas' JSON API (also new, at [emkay.ai/atlas/api/](https://emkay.ai/atlas/api/index.json)) and Klondike's list. It keeps a copy, so it also works with no network.

It answers questions like these:

- Is there a skill for fairy tales?
- Who sends `ovos.intent.matched`, and who listens for it?
- What is built on ovos-utils? What can a change there reach?
- How does ovos-skill-weather stand on stable?
- What changed last night?
- Which skill would take the sentence "what time is it"?

You can use it in three ways.

**From Python, or from a shell:**

```bash
pip install ovos-prospector
python -m ovos_prospector follow "hvad er klokken" --language da | jq '{channel, order, taken_by, says}'
```

```text
{
  "channel": "testing",
  "order": [
    "stop-high",
    "common-reading-high",
    "converse",
    "ocp-high",
    "persona-high",
    "padatious-high"
  ],
  "taken_by": "padatious-high",
  "says": "padatious-high matches ovos-skill-date-time.openvoiceos's intent what_time_is_it (most like “Hvad er klokken”, 100%)"
}
```

**As an MCP server.** Install it with `pip install "ovos-prospector[mcp]"`. Then an AI assistant like Claude can use the atlas as a tool. Add it to Claude Desktop's config:

```json
{"mcpServers": {"ovos-prospector": {"command": "ovos-prospector"}}}
```

An OVOS persona can use it too, through the stdio transport of [ovos-tool-adapters](https://github.com/OpenVoiceOS/ovos-tool-adapters). There is no server to host. It starts as a small program on your own machine and only reads public files.

**By voice.** [ovos-skill-prospector](https://github.com/emkay-voice/ovos-skill-prospector) gives your OVOS the same answers. Ask it *which skill answers what time is it*, *how is the weather skill doing* or *what's new in OpenVoiceOS*.

There is one question that only the skill can answer: *which channel are you on?* It looks at the OVOS packages that are installed on the device, and it compares their versions with what each release channel installs. Then it tells you something like *"You are mostly on testing, but ovos-core and ovos-audio are alpha."* I think that is very useful when you report a bug.

The skill speaks all 14 of Emkay's languages. If you turned on local only, it fetches nothing and answers from what it has kept. And it tells you how old that is.

## What I hope it gives OpenVoiceOS

For **users**, I hope it makes the OVOS world less scary. You can find a skill, see if it works on your version, and follow how your sentence gets answered.

For **skill makers**, I hope it is a mirror. You can see your skill's health, and find out if another skill takes your sentences. You also get a badge for your README.

For **the people who keep OVOS core going**, I hope it is a map of what a change can reach. Before you rename a message, you can see who still uses the old name. Before you make a release, you can see what each channel holds back.

None of this is official OVOS documentation. That is the [OVOS technical manual](https://openvoiceos.github.io/ovos-technical-manual/) and the [message spec](https://openvoiceos.github.io/message_spec/), and the atlas reads and links to both. The atlas is only a picture of the code, made every night. Where the code says something else than the docs, the atlas shows what the code says.

## Try it

- The map: [emkay.ai/atlas](https://emkay.ai/atlas/)
- Klondike: [emkay.ai/klondike](https://emkay.ai/klondike/)
- ovos-prospector: [github.com/emkay-voice/ovos-prospector](https://github.com/emkay-voice/ovos-prospector)
- The skill: [github.com/emkay-voice/ovos-skill-prospector](https://github.com/emkay-voice/ovos-skill-prospector)

Is your repo missing, or does the atlas say something wrong about it? The page [Getting your repo in](https://emkay.ai/atlas/03-getting-your-repo-in.html) tells you how to fix that. Ideas and questions are very welcome in [Emkay Dev](https://github.com/orgs/emkay-voice/discussions/categories/emkay-dev) or in the OVOS Matrix rooms.

I hope you will feel a little less lost. I do.

*I wrote this post together with Claude (Anthropic), my co-author. Claude also helped me build the atlas, the new parts of Klondike and ovos-prospector. The ideas and the decisions are mine, and so are the mistakes.*
