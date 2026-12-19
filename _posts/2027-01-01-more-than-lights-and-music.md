---
title: "I thought it would turn on the lights"
excerpt: "When you start with a voice assistant, you think of lights, timers and music. Then you start building, and you find out it can do much more. A skill that answers is simple. The step to a skill that explains, shows and asks again is small, but it makes a different thing. Some thoughts on what OVOS can be for, with five teachers as the example."
coverImage: "/assets/blog/more-than-lights/cover.png"
date: "2027-01-01T20:00:00.000Z"
author:
  name: "andlo"
  picture: "https://github.com/andlo.png"
coauthors:
  - name: "Claude (Anthropic)"
    picture: "https://www.anthropic.com/favicon.ico"
ogImage:
  url: "/assets/blog/more-than-lights/cover.png"
---

## Where I started

I got my first Mycroft in 2018. I knew what a voice assistant was for. It
turns on the lights. It sets a timer for the potatoes. It plays music, it
tells you the weather, and it knows what time it is.

But I didn't get it to use it. I got it because I wanted to make skills, and
see what it could do. So I did. The first one said hello to people. Then
came a stopwatch, a skill that set the volume by itself, one that played a
note so you could tune a guitar, and one that told you where the
International Space Station was. I made a skill that read fairy tales aloud.
Much later, I made one that farts. It owns up if it really was guilty, or it
blames the dog.

They were small skills, made for fun. And there were many more small ideas
that never became skills at all. They just went into the drawer.

That is what a smart speaker does: small things, and it is fine. It is also
where most of them stopped. The big ones still mostly turn on lights and play
music. I don't think that is an accident. A company earns money when you buy
something or when it learns something about you. It does not earn money when
somebody finally understands fractions.

OVOS is not a company product, so it doesn't have to stop there. And the
further I got, the more it surprised me. I started to look at the old skills
and the ideas in the drawer in another way: what if they didn't only answer,
but *taught*? Suddenly a small idea could become much more than a smart
speaker.

## The simple skill and the one that grew

And the step is small. You take a skill that *answers*,
and you make it *explain*, *show* and *ask again*. It does not need a bigger
model or a cloud. It needs a bit of teaching. But it turns into something
else.

Here are four examples, with five teachers. I made the teachers for Emkay,
my OVOS in a browser, but they are normal OVOS skills. They work on any OVOS,
and best on one with a screen.

### The space station and the sky

My ISS tracker from 2018 did one thing. Ask where the space station is, and
it tells you. Today OVOS has its own ISS skill that does the same. That is a
good answer, and then it is done.

The [Space Teacher](https://github.com/emkay-voice/ovos-skill-space-teacher)
starts from the sky over *you*. "What can I see in the sky tonight?" It works
out when it gets dark where you are, what the Moon looks like, and which
planets you can see with your own eyes, and in which direction. It does this
on the device, with no network.

![The Space Teacher: the sky tonight, with the Moon drawn in its phase](/assets/blog/more-than-lights/space-tonight.png)

Then it offers the star map: the whole sky over you at this moment. Hold the
screen over your head with the top to the north, and it matches the sky.

![The star map: the sky over the device at that moment](/assets/blog/more-than-lights/space-star-map.png)

And it can still tell you when the space station flies over, if you turn
that on. But that answer sits next to lessons at four levels, from day
and night to black holes and the Big Bang, and small games
like "How big? How far?": how many Earths fit in the Sun, and how long it
would take to walk to the Moon.

### The calculator and the maths teacher

A calculator skill is simple. "What is 47 plus 38?" "85." On the screen,
there is nothing to see. The answer is said, and that is it.

![The calculator: the answer is said, and the face smiles](/assets/blog/more-than-lights/calculator-answer.png)

That is exactly right when you need the number. It is no help when you
want to learn how to get it.

The [Maths Teacher](https://github.com/emkay-voice/ovos-skill-math-teacher)
does what a good teacher does. First *I show you*: it solves one out loud,
step by step. Then *we do one together*, and it asks the small questions on
the way. Then *you practise*. A wrong answer gets a hint, or an explanation
of the mistake: "I think you forgot the carry". It moves up a level when you
get four out of five right, and down again when it gets too hard.

![The Maths Teacher sets the sum out the way you write it by hand](/assets/blog/more-than-lights/maths-column-addition.png)

Everything it says is written on the screen while it says it. The sum is set
out the way you write it by hand, with the carry small above the next column.
Hearing and reading go well together. And when you are stuck on a sum of
your own, you can ask "help me with 47 plus 38", and the teacher works it out
with you.

### Spelling a word, and learning to spell

OVOS has a spelling skill. "How do you spell rhythm?" It says the letters,
and on a screen it shows them too. That is handy when you are writing a
letter and are not sure.

But if you want to *learn* to spell, you need something else. The
[Reading Teacher](https://github.com/emkay-voice/ovos-skill-reading-teacher)
answers the same question, and then asks: "Shall we do a little dictation?"
It says a word, and you write it, or spell it out loud if there is no
keyboard. It practises the spelling rules too: silent letters, double
letters and the silent e. "How do you spell tube? Is it t-u-b-e or t-u-b?"

![The Reading Teacher: tube or tub? A silent e at the end makes the vowel say its name](/assets/blog/more-than-lights/reading-spelling.png)

When you get it wrong, it tells you the rule, not only the right answer: "A
silent e at the end makes the vowel say its name: cake, bike, hope." And it
is a whole reading teacher, with rhymes, syllables, sounds and stories, from
the first letters and up.

### Wikipedia, and the teachers who explain

The Wikipedia skill knows a lot. Ask "what is Diwali?", and it reads you the
start of the article. On a screen, you get the article too.

![The Wikipedia skill: a good answer, read out and written out](/assets/blog/more-than-lights/wikipedia-diwali.png)

It is correct. But unless you already know a bit about Hinduism, it is a
wall of words: *Dharma over Adharma*, *lunisolar months*, *Kārtika*. A
ten-year-old may know as little about religion as a twenty-year-old – or
as a fifty-year-old. What matters is not your age, but where you start.

The [Religion Teacher](https://github.com/emkay-voice/ovos-skill-religion-teacher)
starts somewhere else. It puts religions and worldviews side by side, and it
always compares: what do they have in common, and what is different? It
describes and never preaches. No religion is put in the middle, and none is
ranked. At the first level, it is festivals and stories. Diwali becomes a
small question: where does it belong?

![The Religion Teacher: "Diwali – where does it belong?", with three religions to choose from](/assets/blog/more-than-lights/religion-diwali.png)

The [Science Teacher](https://github.com/emkay-voice/ovos-skill-science-teacher)
does the same for physics and chemistry. Wikipedia can tell you what Ohm's
law is. The science teacher draws it as water in a pipe, so you can *see*
that the resistance is how narrow the pipe is.

![The Science Teacher explains Ohm's law as water in a pipe](/assets/blog/more-than-lights/science-ohms-law.png)

Every explanation has three levels (simple, normal and technical), and
"explain it simpler" and "more technical" always work. It also has
experiments you can do at home with things from the kitchen: guess, do it,
see what happens, and then hear why.

## What makes the difference

When I look at the teachers side by side, the difference is not that
they know more. Wikipedia knows far more than any of them. The difference is
how they teach:

- **Levels.** The curious one asks, and the answer meets them where they
  are. Each learner has a level, and it moves up and down.
- **The board.** What is said is also shown, while it is said.
- **Listening.** The teacher asks, and waits for your answer.
- **Patience.** A wrong answer gets a hint, not just the right answer.
- **Remembering.** It knows what you have been through, and brings old things
  back from time to time so they stick.

None of this is special to one teacher. It lives in a shared library,
[ovos-teacher-core](https://github.com/emkay-voice/ovos-teacher-core): the
lessons (*I show you, we do one together, you practise*), the levels, the
learners and the board. A new teacher is mostly content. That is why there
are more than these five: languages, code, health, cooking and more.
You can see them all at [emkay.ai/teachers](https://emkay.ai/teachers).

## Not only lessons

The same thought works outside school, too. A timer is simple. An
[exercise coach](https://github.com/emkay-voice/ovos-skill-exercise-coach)
shows each exercise as a small moving picture, and counts in time with the
music while you train.

Reading out a recipe is simple. The
[recipe helper](https://github.com/emkay-voice/ovos-skill-recipe-helper) is a
step up: it reads one step and waits until you say "next step", while your
hands are full of flour. And the
[Cooking Teacher](https://github.com/emkay-voice/ovos-skill-cooking-teacher)
goes further still. It uses the same cookbooks, but it also explains what
goes on in the kitchen:

- **Safety and hygiene:** clean hands, raw chicken (don't rinse it), the
  fridge, leftovers, and what to do if the oil catches fire.
- **What is in the food:** "How much protein is in an egg?" It answers from
  the national food table nearest your language, and says where the numbers
  come from.
- **How you do it:** "How do you chop an onion?", "how do you whisk cream?",
  and how many teaspoons go in a tablespoon.
- **Cooking together:** "Let's make pancakes together", one step at a time.

And a voice assistant can be good company in a game, too. But that was the
[last post](/posts/2026-12-25-emkay-quests-and-games).

## Why it belongs in OVOS

I could not have made this for a closed speaker, and I don't think it would
be right to.

- **It works on any OVOS.** These are skills and plugins you install with
  pip, not a feature locked into one product.
- **You can see what it says.** Every text is in the repository. A teacher,
  an expert or anybody else can read it, and fix it.
- **It stays in the house.** What you ask the teacher, and how you are
  doing, is kept on the device. Nobody else learns what you didn't know, or
  that you are struggling with fractions.

That last one matters more for a teacher than for a light switch.

## Honest about where it is

The teachers are new. Most of them are alpha. Several have not yet been read
through by people who teach the subject, or (for the Religion Teacher) by
people from the religions themselves. They say so, on the screen and in
their READMEs. Try them, and tell me when something is wrong.

## What could your skill become?

This is my wondering, and maybe it is yours too. Look at the simple skills
you already have, and ask what they could grow into. A weather skill could
explain why it rains. A timer could become a coach. An encyclopedia could
become a teacher.

And you don't have to code to help. If you teach, or know a subject well, the teachers need people to read them through, and to suggest
what they should teach next. Open an issue on the teacher's repository, or
find me in the OVOS chat.

You can try the teachers on any OVOS, or in a browser at
[emkay.ai](https://emkay.ai).
