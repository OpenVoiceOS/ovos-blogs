---
title: "Peers: think for yourself, borrow from each other"
excerpt: "Several OVOS devices in one home can work alone, or as satellites of one brain with HiveMind. Peers is a third way in between: every device hears, understands and answers by itself, but it can borrow what another device can do – the lights behind a hub, the family calendar, the speakers in the living room. Only the command and its answer cross."
coverImage: "/assets/blog/peers/cover.png"
date: "2027-01-08T20:00:00.000Z"
author:
  name: "andlo"
  picture: "https://github.com/andlo.png"
coauthors:
  - name: "Claude (Anthropic)"
    picture: "https://www.anthropic.com/favicon.ico"
ogImage:
  url: "/assets/blog/peers/cover.png"
---

Most homes with one voice assistant soon have two. A Pi in the living room,
an old tablet in the bedroom, a phone. And sooner or later you say "turn off
the light" to the one that can't.

The Pi by the router can reach the IKEA hub, or Home Assistant. The tablet
can't: maybe it runs OVOS in a browser, maybe it is just not set up for it.
This post is about a small set of OVOS plugins that lets the tablet borrow
the lights from the Pi – and the family calendar, the shopping list and the
speakers in the living room – while it keeps thinking for itself.

## Three ways to have more than one device

![Standalone, HiveMind and peers side by side](/assets/blog/peers/three-ways.png)

**Standalone.** Every device runs the whole stack: listener, speech to text,
intents, skills and voice. It is simple and private, and it works well – until
a device needs something only another device has. Then you install and set up
the same thing twice, or you can't do it at all.

**HiveMind.** [HiveMind](https://github.com/JarbasHiveMind) connects
satellites to a master. In the usual setup, a satellite is thin: it listens,
sends what it heard to the master (as audio, or as text), and plays the
answer. One brain does the
thinking for the whole house. That is a great fit for small devices that
can't run a full OVOS, and it is how many people build a house full of
microphones.

**Peers** is in between. Every device keeps its own listener, speech, intents,
skills and voice, and answers by itself. What it *borrows* is a tool: a part
of the message bus that another device can serve. "Turn off the light in the
living room" is heard and understood on the tablet. Only the command –
`ovos.home.set` – and its answer travel to the Pi.

What is heard and what is said never leaves the device. That is the
difference from HiveMind, and the reason I built it.

## How it works

The plugin is
[ovos-PHAL-plugin-peers](https://github.com/emkay-voice/ovos-PHAL-plugin-peers),
a normal PHAL plugin that talks on the bus. A device **offers** a namespace of
bus messages, and the others **borrow** it:

```json
{
  "ns": "ovos.home",
  "title": "The home",
  "requests": {
    "read":    ["ovos.home.get", "ovos.home.find", "ovos.home.device.get", "ovos.home.room.get"],
    "control": ["ovos.home.set", "ovos.home.scene.activate"]
  },
  "events": ["ovos.home.changed", "ovos.home.updated", "ovos.home.event"]
}
```

On the borrowing device, peers picks up the request on the local bus, sends
it to the lender, and puts the answer back on the local bus. **Nothing changes
for skills.** The home skill sends `ovos.home.set` and waits for
`ovos.home.set.response`, as it always does. It doesn't know the lights are
on another device.

A few details make that work:

- **The room comes along.** The original `context` is kept, with the
  session's `site_id`. So "turn off the light", said in the bedroom, means
  the bedroom on the lending device too.
- **The answer finds its way back** by a request id in `context.peers`.
  OVOS' `message.response()` copies the context, so a lender that answers
  that way needs no change.
- **No loops.** A message that came from a peer is never sent on.
- **When the lender is away,** peers answers for it with
  `peer_unavailable`, `peer_timeout` or `not_allowed`, and the device's
  name. The skill can then say *"the Pi by the router isn't answering"*
  instead of going quiet.

A device borrows an offer by itself when another device lends it and it
doesn't have the namespace itself. A device with its own
`ovos-PHAL-plugin-home` uses its own home and borrows none. You can turn
borrowing off on any device: the guest room tablet doesn't have to control
the house.

## One hub, every device

The first thing worth lending is the home. In OVOS,
[ovos-PHAL-plugin-home](https://github.com/emkay-voice/ovos-PHAL-plugin-home)
is a manager for lights, switches, sensors and scenes, with one small plugin
per brand: IKEA DIRIGERA, Philips Hue, Shelly, Home Assistant, openHAB and
more. It merges what they see into one home, with rooms, and answers the
`ovos.home.*` contract.

Install it on one device, the one that can reach the hub, and let it lend
`ovos.home`:

```json
{"PHAL": {"ovos-PHAL-plugin-peers": {"offer": ["ovos.home"]}}}
```

Now every other device in the house can turn on the lights, with only
`ovos-skill-home` and peers installed. Nobody else needs the hub's address,
its key or its library.

## More than the lights

The same works for any contract on the bus. These are the ones I have made
so far:

- **The calendar and lists.**
  [ovos-PHAL-plugin-calendar](https://github.com/emkay-voice/ovos-PHAL-plugin-calendar)
  answers `ovos.calendar.*` and `ovos.lists.*`, with sources as plugins: the
  device's own, what ovos-skill-alerts holds, an ICS address, your own
  calendar following you between your devices with sync,
  [Home Assistant](https://github.com/emkay-voice/ovos-calendar-plugin-homeassistant)'s
  calendars and to-do lists (and with them Google, Microsoft 365, Todoist,
  Bring! and more), and
  [CalDAV](https://github.com/emkay-voice/ovos-calendar-plugin-caldav) servers
  such as Nextcloud and iCloud. The house lends the family
  calendar and the shopping list. Here a device often has its own too, so
  this offer is borrowed **alongside**: "what's on tomorrow?" gives your own
  appointments and the family's as one answer. A child's device can be
  allowed to *read* the family calendar and add to the shopping list,
  without moving anyone's appointments.
- **Music.** The house searches its own music – a folder, a NAS share,
  radio – with
  [ovos-PHAL-plugin-media-lender](https://github.com/emkay-voice/ovos-PHAL-plugin-media-lender).
  On the borrowing device,
  [ovos-media-provider-peer](https://github.com/emkay-voice/ovos-media-provider-peer)
  is a normal OCP MediaProvider that asks the house. OCP picks among the
  results as usual, and the device plays the music itself.
- **The speakers.** With
  [ovos-PHAL-plugin-media-output](https://github.com/emkay-voice/ovos-PHAL-plugin-media-output),
  the house lends its Chromecasts, DLNA renderers, Snapcast groups and Home
  Assistant media players. "Play some jazz in the kitchen", said to the
  tablet, plays on the kitchen speaker.
- **A bigger model.** A house with a GPU can run a large model that a tablet
  can't. [ovos-peer-persona-plugin](https://github.com/emkay-voice/ovos-peer-persona-plugin)
  makes the house's personas available to ovos-persona on the device. It is
  off by default, and it is only asked when nothing on the device could
  answer – because here, the text of what you asked does leave the device.
- **Messages between the devices.** Some things are not lent but *sent*:
  "say dinner is ready in the bedroom". For that, peers has an *addressed*
  offer, where every device both sends and receives, and the request says
  who it is for: a device, a room or all of them.
  [ovos-skill-intercom](https://github.com/emkay-voice/ovos-skill-intercom)
  uses it: "send a message to the bedroom", "say it in the kitchen", "say it
  on all devices". The house decides who may send to whom. And the intercom
  keeps its one rule: it speaks messages, it never runs commands. Only the
  text of the message crosses, never `speak` and never an utterance.

The rule I keep coming back to: **the house lends what belongs to the
household, and the thinking stays on each device.** A device borrows a tool it
doesn't have – a hub, the network, a key, a lot of compute. It never borrows
the thinking itself.

## What can never cross

Some message types are blocked, whatever the configuration says:
`recognizer_loop:*`, `speak`, `mycroft.audio.*`, the utterance and intent
handling, `mycroft.skills.*`, installing, and `configuration.*`. Write one of
them into an offer, and it is refused in the log, not forwarded. So a lender
can't make another device say something, and a borrower can't change another
device's settings or install a skill on it.

Inside an offer, the requests are grouped as **read**, **control** and
**admin**. The lender decides which groups each device gets. `admin` – pairing
a hub, renaming rooms – is never lent by default; that is done on the device
itself.

Every request to or from another device is also put in the network log
(`ovos.network.request`, kind `peer`): which device, which message type, ok
or not – never the data. So you can always see what crossed.

## Who may connect

There are two kinds of group, and a device can be in one of each:

- **My devices:** one person's own devices. Peers uses the group from
  [ovos-PHAL-plugin-sync](https://github.com/emkay-voice/ovos-PHAL-plugin-sync),
  which keeps that person's settings and data in step between them.
- **The house:** everybody's devices in one home. It shares only what is
  lent – no settings, no skills, no data. The house has its own secret, so
  the Pi that lends the lights never holds anyone's personal secret, and
  family members never see each other's.

Joining the house is a QR code or a code on the lending device's page in
[ovos-control-panel](https://github.com/OpenVoiceOS/ovos-control-panel).

## On the LAN only

The devices talk over **WebRTC data channels**. A normal OVOS uses
[aiortc](https://github.com/aiortc/aiortc), and a browser has it built in.
The channel is encrypted from the start, with no certificates to make or
renew.

To connect, two devices swap connection offers through sealed files in the
group's storage. Only a device with the group's secret can read or write
them, so only the group can connect.

And there is **no STUN server and no relay**. A STUN server is somebody
else's server that learns the house's public address every time a device
connects. Without one, devices only find each other on the same network.
That is on purpose: what belongs to the house stays in the house. Devices
that are far apart, like the work PC and home, share state through sync
instead, not live actions.

## Emkay is the reference, not the point

I made this for [Emkay](https://emkay.ai), which runs OVOS in a browser, and
for Emkay Home, which runs on a Pi. A browser can't reach a hub on the LAN,
so Emkay needed this more than most. But every part of it is a plain OVOS
plugin, found through the usual entry points and set up in `mycroft.conf`.
Two Raspberry Pis with a normal OVOS can lend to each other in exactly the
same way:

```
pip install "ovos-PHAL-plugin-peers[webrtc]"
```

## Some thoughts on where it goes

Peers works, but some things are still taking shape, and I keep turning a
few of them over.

**Two browsers on the same network.** Between a browser and a normal OVOS,
WebRTC on the LAN works well. Between two browsers, it depends on mDNS
working on the network, and that is not always the case. A device in the
house could pass messages between them. It would be on the LAN and belong to
the house, so not a stranger's relay. But it would still be a relay, and I
want to think that through before I build it.

**Waking up.** When a device has been asleep, it connects again through the
group's storage, and that takes seconds. That is fine once, but a bit slow
every morning. Keeping the channel alive, or using a device in the house as a
faster meeting point, are the ideas I have.

**Offers from the plugins themselves.** Peers comes with presets for the
contracts it knows. I think it would be better if a plugin could ship its own
offer, the way it ships a `controlpanel.json`. Then the one who knows a
contract best also decides how it can be lent.

**HiveMind.** HiveMind already has a shared bus and messages that travel
through a mesh. So I have wondered whether "lend a namespace, keep your own
brain" could be a mode of HiveMind, rather than a thing of its own. I would
rather have something working to show first, and then talk about it.

The whole design is in the
[SPEC](https://github.com/emkay-voice/ovos-PHAL-plugin-peers/blob/dev/SPEC.md).
If you have more than one OVOS at home, try it, and tell me what you would
want to lend.
