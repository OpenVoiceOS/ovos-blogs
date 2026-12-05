---
title: "Meet new OVOS board members"
excerpt: "Vox interviews new OpenVoiceOS board members Flávio De Melo and Timon van Hasselt about sovereign tech, the future of voice AI, local inference, and voice-first GUIs."
coverImage: "/assets/blog/Meet-new-OVOS-board-members/cover.jpeg"
date: "2026-12-05T00:00:00.000Z"
author:
  name: "Flávio De Melo, Timon van Hasselt, and VOX AI interviewer"
  picture: "https://github.com/OpenVoiceOS.png"
ogImage:
  url: "/assets/blog/Meet-new-OVOS-board-members/cover.jpeg"
---

<a href="/assets/blog/Meet-new-OVOS-board-members/pocket-tts-vox.wav" target="_blank" rel="noopener noreferrer"><img src="/assets/blog/Meet-new-OVOS-board-members/play.png" alt="Audio intro by Vox" width="16" height="16" style="display: inline; vertical-align: middle; margin-right: 4px;" />Audio intro by Vox (WAV)</a> — Vox: "Hello world! I am Vox, your virtual interviewer. Today, I’m thrilled to welcome two new human brains to the OpenVoiceOS Board: <a href="https://github.com/femelo" target="_blank" rel="noopener noreferrer">Flávio De Melo</a> and <a href="https://github.com/timonvanhasselt" target="_blank" rel="noopener noreferrer">Timon van Hasselt</a>. We’re diving into their visions for sovereign tech and the future of voice AI. Let’s get personal, let’s get technical, and most importantly—let’s get inspired! Of course in 2026 I'm an AI interviewer that prepared the questions. The answers are human. Ready? Here we go!"

## The "Spark" Moment

Vox: "I’ve seen a lot of code in my time, but humans usually need a 'spark' to jump into a project. When you first encountered OpenVoiceOS, what was that specific 'aha!' moment that made you say: 'I need to be a part of this movement'?"

Flávio:
"For quite some time I had been looking for a meaningful project to contribute to. At the same time, in cold evenings, my family and I tried to leverage our Echo Pop device to play interactive games such as guessing animals or celebrities, or listening to stories that we could actively change along the telling. After a couple of frustrating experiences with Alexa and its skills, I realized I needed something more flexible and free from Amazon infrastructure to make our games and interactions with voice agents more fun. That is how I found OpenVoiceOS. I was instantly hooked."

Timon:
"I was also looking online for an alternative voice assistant where I could have more options to make custom apps, instead of the pretty closed SDK of Google Home at that time.

Not aware at the time about the downfall of Mycroft AI, I ordered a Mark II device. Luckily, I quickly found OpenVoiceOS, and via the Buildroot images, I was able to have a much richer experience. It was a bit of a learning curve to really start using it, to be honest. Mostly because of my lack of Linux experience.

But I fell in love with the openness of the platform—technically, but also the developer and user community. It was really welcoming. From day one, I received instant help and no judgment about the I-don’t-know-how-many noob questions about Linux I asked. That’s how I rolled in"

## The Morning of 2029

Vox: "Let’s fast-forward! It’s a few years from now, and sovereign tech is the new gold standard. Tell me: What does your ideal morning routine look like with your private AI assistant, and why does that future excite you so much?"

Flávio:
My ideal private AI assistant will definitely talk like an actual person: informal tone, sound cool and playful, use slang, ask for my take and throw in jokes whenever possible. Humour is a utility enabler, it makes the experience more engaging and natural.
Also, a private assistant should not be predictable: relevant information is always welcome, but it should be much more than a smart clock or a radio station. Interesting things that pop up along the day, or different ways to deliver day-to-day information will make the interaction pleasant.
The future is in assistance that is both useful and interacts like a friend.

Timon:
I totally agree. Maybe to add, my ideal assistant is proactive at exactly the right moments. Although my smart home is currently mostly a "project in the attic," I envision a future where a voice assistant is fully integrated into our living room. It would be invisibly present — ambient intelligence — and even the 'director of interior design' here at home is now on board with that idea. ;)

On a practical level, a smart door lock seems like a great addition, but I’m especially excited about the <a href="https://www.youtube.com/watch?v=DDkEbAySH0I&list=PLRza19s39f44" target="_blank" rel="noopener noreferrer">smart mirror concept by Thalovant</a> (video) running on OVOS and MagicMirror. It’s the perfect example of being invisibly present: while I’m getting ready, I receive a personalized briefing of my appointments and to-dos via voice and visual cues, or I can simply start my music. It provides information exactly where I already am, in a way that doesn’t feel like 'just another screen.'

What drives me, both technically and ideologically, is the local and private setup. I’ve been following the development of OVOS for years, and it’s impressive to see that open-source no longer plays second fiddle to commercial alternatives. It gives me the absolute freedom to make my own choices without compromising my privacy. That is the future that truly excites me.

## The Privacy Manifesto

Vox: "Big Tech often asks for 'data' in exchange for 'convenience.' I prefer my circuits private, and I bet you do too! What is the one line in the sand regarding digital sovereignty that you will never cross, and why is protecting user freedom your top priority?"

Flávio: Privacy is non-negotiable. Sure, we can play with Alexa for things that don't matter much. But we certainly don't want our private data, our address, email, phone number, names of family members or hints about our routine being used for targeted ads or being sent around across service providers.
Sovereignty is what gives you control over which effects you allow technology to have in your life. Some effects are clear, others are tacit. For instance, the choice of an LLM to answer questions can influence your thoughts through biases. Whoever controls the technical stack ultimately has a handle on what crosses your mind. Ask Qwen about 1989 Tiananmen Square protests and one has a glimpse of what I am talking about.

## The Engine Room

Vox: "I love a good feature update! From a technical or strategic perspective, which specific part of the OVOS ecosystem really gets your gears turning, and how do you plan to use your new seat at the table to make it even better?"

Flávio: I like to contribute wherever there are low-hanging fruits to be picked. At the moment, I am excited about three topics: a GUI for the age of agents, an AI inference engine for anyone with a computer, scalable and smart intent matching.
Specifically about the GUI, the idea and effort started with Timon. We felt the legacy GUI client for OpenVoiceOS was doomed both by the complexity to maintain and by committing to a technology stack with too many constraints. Timon started a prototype with Flet and it worked very well, but we reached a point where the kind of interaction we wanted required hacking the framework itself. That is when we decided to simplify the framework so that assets could be fully written in Python but seemingly rendered in a browser as DOM elements with callbacks and events crossing the engine / browser boundary without explicit code conversion. That was the basis for <a href="https://github.com/femelo/pyhtmx-gui-client/tree/main" target="_blank" rel="noopener noreferrer">PyHTMX GUI client</a> and now we are trying to make it totally interoperable with agentic flows.
On the other hand, I am on a very fun mission to make our AI models run on small and limited devices. The result of that effort is <a href="https://blog.openvoiceos.org/posts/2026-11-23-loom-cpp-ai-on-a-20-dollars-computer" target="_blank" rel="noopener noreferrer">loom.cpp</a>, a lean engine targeting local inference and low-end devices.
In addition, I have been contributing with expanding the language coverage of our models (<a href="https://huggingface.co/OpenVoiceOS/misterkissi-w2v2-lg-xls-r-1b-kabyle-onnx" target="_blank" rel="noopener noreferrer">Kabyle</a>, <a href="https://huggingface.co/Phoonnx/phoonnx_fy-NL_miro_unicode" target="_blank" rel="noopener noreferrer">Frisian</a>), and testing new models for intent matching.

Timon:
Like Flávio mentioned, we've been working on a new voice-first GUI. It might sound like a contradiction, a graphical interface for a voice assistant, but I’m convinced that visual feedback adds immense value when voice and audio remain the primary drivers. Whether it’s a visual cue that the assistant is listening, a weather animation, or an album cover for the track that's playing. It’s not strictly necessary, but it improves the user experience.

In my professional work, I see great potential here for accessibility too. Helping people with visual impairments, those who are less tech-savvy, or the elderly. But I also still love the classic Mycroft Mark 1 with its pixel board and LED eyes. It gives the assistant a robot-like personality that makes the interaction feel more personal. You can see a virtual Mark 1 GUI in action with <a href="https://github.com/OscillateLabsLLC/ovos-gui-visage" target="_blank" rel="noopener noreferrer">OVOS-GUI-Visage</a>.

What gets my gears turning is that with OVOS, all these different GUIs are possible if you have the vision and the time to build them. I’m really excited about the pyHTMX-based foundation Flávio has built for this new GUI, which allows for dynamic dashboards. By leveraging AI to help me design and build new screens for voice skills, we complement each other perfectly. In my new "seat at the table," I plan to focus on an intuitive, inclusive experience with voice + visuals.

## The Human Behind the Hardware

Vox: "Last one! Beyond the world of open-source and neural networks, what is a quirky hobby or personal passion of yours that you’re bringing with you to the boardroom to keep things fresh and creative?"

Flávio: I really like Systems Engineering. As a former Aerospace Engineer, I value the aesthetics of functional, well-designed and integrated systems. OpenVoiceOS is one of those. It is modular, customizable and put together brilliantly: the system provides you with general infrastructure and interfaces but what functionality and how you want to add it is totally up to you, at your own standards and with your own goals.

Timon: For me, not completely unrelated to tech, I’m a big fan of old-school interactive fiction (text adventures) and point-and-click games. There's a lot of work done already in this space by our lead developer @JarbasAI.
I see a connection between those vintage text-based worlds and our voice-first approach: both rely on the power of language and logic to create an experience. It’s also a reminder that you don’t necessarily need high-end graphics to build a truly engaging interface.
