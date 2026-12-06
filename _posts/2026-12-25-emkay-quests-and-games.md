---
title: "Emkay's Quest: voice adventures and games for OVOS"
excerpt: "Old King Mark the First is fading, and the fairy tales of Storyland are getting mixed up. Only Emkay can save them. This post is about the adventure engine behind Emkay's Quest, the game that started it all – Åke's underwater adventure for Mycroft – the other adventures, two arcade games you play by voice, and how you can make your own adventure in Emkay Blocks."
coverImage: "/assets/blog/emkay-games/cover.png"
date: "2026-12-25T20:00:00.000Z"
author:
  name: "andlo"
  picture: "https://github.com/andlo.png"
coauthors:
  - name: "Claude (Anthropic)"
    picture: "https://www.anthropic.com/favicon.ico"
ogImage:
  url: "/assets/blog/emkay-games/cover.png"
---

> *Once upon a time, in the kingdom of Storyland, there lived an old king
> called Mark the First. He had an oval face, two round eyes of little
> lights, and a mouth made of tiny pixels.*

If you have owned a Mycroft Mark 1, you know that face. In
**Emkay's Quest** he is a king, and he is fading. His lights are
flickering, and the fairy tales of Storyland are getting mixed up: Red
Riding Hood has turned up at a mad tea party, and a troll has moved in
under the wrong bridge. Worst of all, the Prince of the Cloud Kingdom wants
to buy every story and lock it away where only he can hear it.

*"Emkay,"* says the king, his pixel eyes blinking. *"You are young and
brave and can do a little of everything. Find the three treasures – and
keep our stories free."*

![King Mark the First on his throne – the Mark 1's oval face, ring eyes and pixel mouth](/assets/blog/emkay-games/quest-king-mark.png)

You play young Emkay, and you play it by voice: *look at the king*, *take
the rope*, *go to the courtyard*, *use the goat on the troll*. It is a big
game, the size of the old Sierra adventures – not one you finish in an
evening. Storyland has 44 places in six lands, and more than thirty fairy
tales: the princess and the pea, Rumpelstiltskin, Mother Holle, Hansel and
Gretel, Rapunzel's tower, Sleeping Beauty's thorn hedge, Alice's rabbit
hole and the Queen of Hearts, the three billy goats, the Tinderbox and its
dogs with eyes as big as teacups, the beanstalk, the little mermaid and
Aladdin's lamp.

There are three treasures to find, and each stands for something we care
about in OVOS:

- the **Storyteller's Mirror** – *open*: it shows things as they really are
- the **Tinderbox** – *free*: it calls the three great dogs
- the **Golden Goose** – *private*: whoever touches her sticks to her

Along the way you get help from the crown prince, **Mark the Second**. He is
square, with his screen lying on its side, and he never quite worked the
way he should. So the kingdom calls him *Clumsy Hans*, after Hans Christian
Andersen's story – and just like in the story, the useless things he gives
you turn out to be exactly what you need.

![Clumsy Hans – Mark the Second – in the castle courtyard with his billy goat](/assets/blog/emkay-games/quest-clumsy-hans.png)

Being kind is worth points: help the little match girl, the grandmother,
Hansel and Gretel and the genie in the lamp. And the prize at the end is
not gold. When you bring the treasures home, the whole kingdom gathers
below the balcony, and the king gives you a crown that is *open, so anyone
can see how it works*.

![The end of the quest: King Mark the First and Clumsy Hans on the balcony](/assets/blog/emkay-games/quest-balcony.png)

I won't tell you more. Say *play Emkay's Quest*, and *help* when you are
stuck.

## Where it started: Åke's underwater adventure

Emkay's Quest is not where this began. It began at the bottom of the sea.

Back in 2019, Åke Forslund (forslund) – who worked on Mycroft's core for
years – wrote
[Underwater Adventure](https://github.com/forslund/underwater-adventure), a
small text adventure, and made it a
[Mycroft skill](https://github.com/forslund/underwater-adventure-skill):
*"You're trapped inside a sunken ship. You need to get out."* Four verbs –
*take*, *go*, *use* and *look* – and a wreck full of puzzles. Åke had already
put Zork on Mycroft with his
[white-house-adventure](https://github.com/forslund/white-house-adventure),
and with these he showed that a voice assistant is a wonderful way to play
an adventure. You don't type. You just say what you want to do.

When I went through the old Mycroft skills to see what Emkay should have, I
wanted that game back. So I built it again – and this time I built the
engine first.

![The sunken ship, rebuilt from Åke's Underwater Adventure](/assets/blog/emkay-games/sunken-ship.png)

## The adventure engine

[ovos-skill-adventure](https://github.com/emkay-voice/ovos-skill-adventure)
is the engine. It doesn't hold any adventure itself. **An adventure is a
plugin, and a plugin is data:** rooms and their ways out, things, rules,
hints, pictures and music, and the words in as many languages as you like.
[The sunken ship](https://github.com/emkay-voice/ovos-adventure-plugin-sunken-ship)
was the first: the same wreck and the same puzzles as Åke's game, now as
data, with a picture of every room and in 14 languages.

What the engine gives every adventure:

- **The room is on the screen.** Each room is a picture, and the things in
  it are drawn on top. Take the torch, and it leaves the floor and turns up
  in the strip of things you carry. In a dark room you only see the torch's
  circle of light. It is one plain SVG – no scripts, no animation – so it
  shows on every screen, a Mark II's too. On a phone standing up, the
  picture stands up too.
- **Music.** The [jam band](https://github.com/emkay-voice/ovos-skill-jamband)
  plays quiet background music, and each adventure picks its own style for
  each place: blues in the dark forest, disco down the rabbit hole, march in
  the land of the Tinderbox. When you win, the music changes.
- **Voices.** An adventure can have characters who speak on their own, with
  a lamp in the corner that lights up when they talk.
- **Hints.** *Help* gives a small nudge first, then a bigger one, and at
  last the answer.
- **Saved as you go.** The game is saved after every move. Say *continue
  Emkay's Quest* tomorrow, and you are back where you were. With
  [My Emkay](https://github.com/emkay-voice/ovos-PHAL-plugin-sync) the save
  follows you: start in the kitchen, carry on in the living room.
- **"Play ..." just works.** OVOS's media player (OCP) answers every *play
  ...*, so the adventure skill is a common play skill too, and the
  adventures show up as games. Say *what games can I play?* to hear what you
  have.
- **The game goes first.** While you play, what you say goes to the game
  before any other skill, until you say *stop playing*.

The engine itself (`engine.py`) is plain Python with no OVOS in it, and
every adventure has tests that win the whole game in every language.

## More adventures

Once the engine was there, the adventures came quickly.

**[Emkay in space](https://github.com/emkay-voice/ovos-adventure-plugin-emkay-in-space).**
You wake up alone on a spaceship. The crew is gone. A red lamp lights up on
the wall, and a soft voice says good morning: AURA, the ship's computer –
polite, helpful, and very keen that you stay. Somewhere on board sits a
little robot with no power. Wake it up, and together you might just reach
the escape pod. Yes, the little robot is Emkay.

![Emkay, out of power on a workbench – find a battery](/assets/blog/emkay-games/space-emkay.png)

![The bridge, with AURA's red lamp lit](/assets/blog/emkay-games/space-aura.png)

**Three adventures for the OVOS egg.** The OpenVoiceOS logo is an egg, so I
made three adventures with it:

- [**The Hatchery**](https://github.com/emkay-voice/ovos-adventure-plugin-hatchery) –
  crack! You tumble out of your egg as a brand new skill. Find your intents,
  your dialogs and your manifest, catch the Message Bus, get through the
  foggy Fallback marsh where all the questions nobody understood end up, and
  find your way onto a real device. Watch out for the wake-word owl.
- [**The Great Egg Hunt**](https://github.com/emkay-voice/ovos-adventure-plugin-egg-hunt) –
  it is the morning of the Voice Festival in Openville, and the golden Voice
  Egg is gone. All that's left is a sticker: *"Property of Cloud. All rights
  reserved."* Get help from the volunteer translators in their tower, clear
  the tracking cookies out of the privacy maze, and talk your way past
  Cloud's guard robot, who only speaks in the tiniest print.
- [**The Dragon's Egg**](https://github.com/emkay-voice/ovos-adventure-plugin-dragons-egg) –
  a lonely dragon has shut the world's voices inside an egg. Its door has
  three locks: the glass key (*open*), the feather key (*free*) and the
  shadow key (*private*). And the dragon isn't wicked – just very, very
  lonely.

![The three OVOS-egg adventures: the Hatchery, the Dragon's Egg and the Great Egg Hunt](/assets/blog/emkay-games/ovos-eggs.png)

**[The Night Watch](https://github.com/emkay-voice/ovos-adventure-plugin-night-watch).**
Your first night as the museum's night guard, and at midnight the exhibits
wake up. The T. rex wants to play, the mummy is coming undone, the Vikings
are lost and the wax figures are melting. Every exhibit can be calmed with
one of two things – but a thing you give away is gone, and the wrong thing
costs you one of your three chances. Old Bertha, the day guard, talks to
you on the radio now and then.

![The Night Watch: the T. rex in the entrance hall](/assets/blog/emkay-games/night-watch.png)

**And two classics.**
[Colossal Cave](https://github.com/emkay-voice/ovos-adventure-plugin-colossal-cave)
is the most famous part of the very first text adventure, Will Crowther and
Don Woods' Adventure from 1976–77 – *XYZZY* and all – after Eric S.
Raymond's Open Adventure.
[Cloak of Darkness](https://github.com/emkay-voice/ovos-adventure-plugin-cloak-of-darkness)
is Roger Firth's little opera-house adventure, the "hello world" of
interactive fiction. It is short on purpose: every file can be read in a
few minutes, so it is the one to copy when you make your own.

## Not only adventures: Pixman and Star Patrol

Some games are not about rooms and things, so they have their own engines.

**[Pixman](https://github.com/emkay-voice/ovos-skill-pixman)** is a maze game
by voice. You are Pixman, in a neon maze full of golden dots, and the
ghosts are after you. It goes turn by turn: you say *left*, *up* or
*forward*, Pixman walks until the corridor turns or a ghost comes close, and
then the ghosts take their steps. Emkay tells you what you need to know:
*"Misty is 3 steps left."* Eat a golden star, and the ghosts turn blue –
now you can catch them.

![Pixman: the neon maze and the score panel](/assets/blog/emkay-games/pixman.png)

**[Star Patrol](https://github.com/emkay-voice/ovos-skill-star-patrol)** is
for those of us who grew up with the old space game from 1971, the one we
typed in on home and school computers. I played it on an ABC80. Now you
command the starship Emkay by voice: *shields 500*, *torpedo*, *course 2.5
warp 1*, *long range scan*. The galaxy is 8 × 8 quadrants, the Krakons are
in it, you have 40 days, and the bridge's control panel glows on the
screen. The Krakons and the rest are our own – it is a new game with an old
idea.

![Star Patrol: red alert, two Krakons on the viewscreen](/assets/blog/emkay-games/star-patrol.png)

Both are saved as you go, both are common play games, and the jam band
plays along: funk, disco and pop in Pixman's mazes, rock when the ghosts
are blue, and rock at red alert in Star Patrol.

## Make your own adventure

This is the part I am most happy about. You don't need to write Python to
make an adventure.

In [Emkay Blocks](https://blocks.emkay.ai) there is an **Adventure**
category. You put rooms, ways out, things and rules together as blocks,
give each room a picture, pick the music from the jam band, and write the
words in your own language. Press *Try it*, and Emkay plays your adventure
right next to your blocks. When it is done, Blocks makes it a normal OVOS
skill that hands its adventure to the engine, so it runs on any OpenVoiceOS
that has the adventure skill.

![Emkay Blocks with the elves' workshop example: an adventure made of blocks](/assets/blog/emkay-games/blocks-adventure.png)

You don't have to start from nothing:

- **[The elves' workshop](https://github.com/emkay-voice/ovos-skill-adventure-example)** –
  a little Christmas adventure: find the key to Santa's sleigh.
  [Open it as blocks](https://blocks.emkay.ai/?example=adventure) and make
  it yours.
- **[Cloak of Darkness](https://github.com/emkay-voice/ovos-skill-cloak-of-darkness-example)** –
  the same adventure as the plugin, as blocks, so you can see both ways side
  by side.
- Under *Examples* in Blocks there are small games too, like guess the
  number, a number quiz and dice, to take apart and build on.

If you would rather write it by hand, copy Cloak of Darkness or the sunken
ship, rename it `ovos-adventure-plugin-<yours>`, and change the files. The
format is in
[ADVENTURES.md](https://github.com/emkay-voice/ovos-skill-adventure/blob/main/ADVENTURES.md).
All the words of an adventure are in one JSON file per language, so a new
language is one new file.

## Try them

They are made for [Emkay](https://emkay.ai), but they work on any
OpenVoiceOS. They are still alpha, so ask pip for pre-releases:

```
pip install --pre ovos-adventure-plugin-emkays-quest
pip install --pre ovos-skill-pixman ovos-skill-star-patrol
```

Installing an adventure installs the adventure engine too. Add
`ovos-skill-jamband` for the music. Then say *play Emkay's Quest*, *play
Pixman* or *play Star Patrol* – or *what games can I play?*

Everything is in 14 languages. English and Danish are written by hand. The
rest is machine translated and only loosely read through by me, a Dane, so
corrections from native speakers are very welcome in the repos.

And if you make an adventure, I would love to play it. Tell me in the OVOS
chat – and thank you, Åke, for the sunken ship.
