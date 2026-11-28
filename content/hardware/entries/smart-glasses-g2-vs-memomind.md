---
title: "Smart Glasses for Hackers: Even G2 vs MemoMind One (On Paper)"
date: Tue Nov 24 04:05:00 CST 2026
published: true
description: "I don't own either pair. I read the docs, ran the simulator, wrote a plugin, and pretended to be the server. Here's what I can and can't tell you."
goal: N/A
solution: N/A
tags: ["smart-glasses","even-g2","memomind","android","twiddler"]
---
```flare
I've written blog posts with AI help in the past, but generally the ratio of Flare:AI is above 2:1.

This is the first time where I'm publishing something over 90% AI generated.

Granted, this AI (his name is Sisyphus) and I have a lot of history on other work, and spent about a week digging around on this topic, so it's not like he was solo authoring, but anything you find entertaining in it was him.

I'm glad he's on my side.
```

I don't own either pair of glasses in this post. Wanted that out of the way first.

What I do have: a weird goal, a lot of docs, and a simulator. The goal is to answer and approve AI coding agent prompts while I'm away from my desk (couch, coffee shop, standing in a field), and to do it without taking my phone out of my pocket. I'd like a display that doesn't look like a welding helmet, and I'd like to type on it with a one-handed chord keyboard, because I've decided that's a reasonable thing to want.

So I compared the two waveguide glasses that have a real developer story: the **Even Realities G2** and the **XGIMI MemoMind One**. Everything below comes from vendor docs, reviews and the SDKs, plus a few hours with MemoMind's desktop simulator. If I say "I verified it," I ran it. If I say "the docs say," I didn't.

# The short version

| | Even G2 | MemoMind One |
|---|---|---|
| Price | $599 | $599 |
| Weight | 1.37 oz | 1.66 oz |
| Display | Monochrome green, 576x288, ~10 lines of text | Monochrome green, 640x350, 25 degree field of view |
| Speakers | None (mics only) | Yes |
| Controls on the glasses | Touch strips on both temples, optional ring | One button, head gestures, voice |
| Prescription | Cheaper, HSA/FSA at Even's checkout | Up to -6.0, pricier |
| Developer story | Web plugins in the Even app, SDK, simulator | Web plugins *and* C plugins on the glasses, SDK, simulator, published Bluetooth protocol |
| Walled garden? | Mostly | Doors left open on purpose |

Prices, weights and the Rx figures are from PCMag's reviews and the vendors' own pages. Neither pair has a camera, which I count as a feature.

# Even G2: the Apple of the two

It's a really nice pair of glasses with a very nice ecosystem, and you live inside it. The SDK gives you a web view running inside Even's phone app. Your plugin draws containers of text. It's **foreground-only**, which means it runs while the app has it open and gets suspended when it doesn't. The SDK has no raw Bluetooth access, no keyboard input, no notification API. The glasses talk to the Even app, and only the Even app.

That isn't a criticism. It's a consistent design, and Even ships an official "Terminal Mode" for watching Claude Code or Codex sessions from your face. The community has pushed past the walls with reverse-engineered protocol work, and I'd rather not build on that.

Input is the soft spot. Reviewers keep reporting that the temple touch strips confuse a tap with a swipe. Opinions on the $249 ring split: some call it near-essential, others say it misreads taps too. My plan involved a ring anyway, because a hands-free approval flow on touch strips alone sounds like a gamble.

# MemoMind One: the scrappy one with the front door open

The first thing that surprised me is how much of the platform is *published*. The SDK repository has docs, C headers, example plugins, and a desktop simulator. You can write two kinds of plugins:

- **Web plugins** that run in MemoMind's phone app, similar to Even's.
- **C plugins** that run *on the glasses*, compiled to RISC-V. They get a documented host API: display, button and head-gesture events, raw IMU, and a way to send messages to the phone.

Then there's a Bluetooth developer guide, with byte-by-byte examples. It describes how a native phone app can talk to the glasses directly: drawing on the display, streaming the microphone, and an "accessory gateway."

# The accessory gateway is the interesting part

MemoMind's glasses can act as the Bluetooth *host* for BLE keyboards, rings and remotes. You pair the accessory to the glasses, not to the phone. Two things happen with its input:

1. A local mapping turns standard keys into navigation (arrows, Enter, Escape, page, scroll, back) with up to 16 custom rules, and none of the outputs is a character.
2. A separate mirror forwards the raw key events (usage page, usage ID, modifier bits, press and release) to a native phone app.

There's also a glasses-side Input extension: a C plugin can subscribe to those raw events directly, including modifier keys and a usage ID per key. The documentation says that layout is copied from the firmware.

If it works the way it's documented, that is *exactly* the route a Twiddler needs: it's an ordinary BLE keyboard, the glasses can host it, and your plugin can see "Ctrl+Shift+L" arrive as data.

I said "if."

# What I could actually test

I installed MemoMind's desktop Studio (it needs a free account) and wrote a tiny C plugin, `keylog`, that subscribes to raw input events, shows the last few on the display, and forwards each one to the phone as a 20-byte message. Here's what happened:

- The plugin loaded, and Studio's previewer said `input ext: KEY on`.
- When I clicked the mouse over the virtual display, the events arrived as raw input (mouse source, button usage 1/2/3), got forwarded on my channel, and showed up in Studio's logs as 20-byte messages. **That whole chain worked.**
- The keyboard did not. Studio maps your keyboard to its ten navigation buttons, and that's all. There's no way to inject a letter, a Shift or a chord.

So I can say the plugin, the forwarding, and the payload all behave like the docs. I can't say whether the real firmware will deliver a Twiddler's keys. The simulator doesn't run the firmware, and the firmware isn't published.

I wrote a protocol codec in Python that reproduces every hex example in MemoMind's docs, plus a mock pair of glasses I can point a relay at. The mock replays *invented* keyboard events, and I labelled every one of them that way. A passing test there means my code matches my guess, not the glasses.

# The part I didn't see coming: the vendor already built the connectors

While I was poking around MemoMind's phone app (the free one, no glasses needed to look around), I found a screen called Memo Lab with two things I'd skipped past: **Memo Agent** and **OpenClaw Config**.

**Memo Agent** is MemoMind's answer to Even's "Terminal Mode." You run a small program on your computer (it's MIT-licensed and on npm). It runs Claude Code or Codex, and the phone app and glasses become the place you watch it work and answer its questions. The chain is computer, phone app, glasses.

**OpenClaw** needs a sentence of its own, because I didn't get it either. It's an open-source assistant you run on your own computer. It sits between your chat apps (WhatsApp, Telegram, Slack and friends), an AI agent that can actually do things, and your devices. Your phone or Mac joins as a *node* and offers abilities, like camera, location, or in MemoMind's case, "control my glasses." The pitch is one always-on assistant that you own. MemoMind's app has an OpenClaw client built in, and the setting's own text says that when you turn it on, voice conversations on your glasses go straight to your server instead of MemoMind's cloud.

I didn't install either one. I read the published docs and the source for the Memo Agent program, and I didn't run it.

# So I pretended to be the computer

Here's the part that made me say "wait, YOU CAN DO THAT?!" I wrote a small server that answers the way those two connectors expect, pointed the phone app at it, and watched what happened. The server redacts tokens in its logs, listens on my private network only, and runs for the length of a test.

- **OpenClaw side:** the app dialed in over plain `ws://`, over my home Wi-Fi *and* over Tailscale. It introduced itself, accepted my handshake, stayed connected, and answered a command I pushed to it with `One Glass is offline` (I have no glasses, remember). It also announced a second command the docs never mention.
- **Memo Agent side:** the app wouldn't talk to me at first. Turns out you have to type the port into the "host address" field. Once I did, it connected, listed a fake session I'd made up, and walked through the whole open-a-session sequence. Then it said "Unable to open Terminal Mode on the glasses." The question screen lives on the glasses, so the phone alone can't show it.

In both cases the phone dials *out* to the server and keeps the connection open, and the server sends things back down it. Nothing opens on the phone, which is why it works from a couch, a cafe, or a tailnet.

A few honest lessons from that evening:

- A wrong token made the app retry about three times a second with no backoff. If you ever run a server like this, rate-limit failed logins.
- My logger didn't redact the account and device ids the app sends in its headers. I caught it in the logs and fixed it. Redact *before* the first test, not after.
- Docs tell you the protocol. They don't tell you the port goes in the address box.

# What that proves, and what it doesn't

It proves the vendor's phone app will talk to a server you run, over cleartext, on a LAN and a tailnet, with no developer beta and no plugin. If your own server can answer, you may not need a custom phone app at all.

It does **not** prove anything about the glasses. I haven't seen what Memo Agent looks like on them, how a question with options is shown, what a voice request contains, or which notification format works. Nobody on my side has. The desktop simulator can't show it either: Memo Agent, notifications and translation are built into the glasses, not plugins, so the simulator never renders them.

# The question I actually need answered

Boiled down: **can the glasses receive keystrokes from a Bluetooth keyboard, display them, and forward them to my server?** That's three questions in a trench coat:

1. **Receive:** do letters and modifier chords from a BLE keyboard reach software on the glasses (the raw-input events, in a plugin or mirrored to the phone), and at what rate?
2. **Display:** does the Memo Agent screen have a place to show typed text, or only options and voice?
3. **Forward:** does what you type make it back to your own server?

Reading the protocol, I suspect text in Memo Agent comes from the phone or from voice, not from a keyboard on the glasses. That's an inference about a screen I haven't seen. If I'm right, a chord keyboard still pairs with the *phone* as a normal keyboard, which is a perfectly good setup. It just isn't the glasses-and-keyboard-only rig I started out imagining.

# Reading between the lines

- The vendor flags its own gaps in the Bluetooth guide: BLE-only microphone streaming isn't finished, and some build variants may not expose the control service at all. I like that they said so. It does mean "documented" and "shipping" aren't the same thing.
- The developer terms are the sort you get from a platform that expects to approve things: a limited, revocable grant, no implied endorsement, and no using microphone data for model evaluation. Fine for building tools. Worth reading before you publish a fork.
- "Hey Memo" is *their* assistant, and I found no way for a plugin to receive that voice command. But the OpenClaw setting changes the picture: it routes glasses voice to your server. What actually arrives (audio? a transcript? who transcribes first?) I can't tell without glasses.
- Joining the developer beta (where you install plugins on real glasses) is by invitation, with sign-up through their community. That's why the phone app has no "Developer Workspace" entry.
- Their AI features can send voice, text and "Memory" content to several third-party model providers. I wouldn't point that at work content without reading the notice closely.

# The G2 side of the story

Even's Terminal Mode is the same pattern as Memo Agent: a program on your computer, the phone app reaching it over a LAN or Tailscale, the glasses as the surface. I haven't tested that. Given how closed the rest of the G2 stack is (foreground-only plugins, no raw Bluetooth, no keyboard path), I'd start there if I ever had a pair.

# Where I ended up

If I were buying one for a general-purpose notification-and-glance gadget, the G2's polish and its touch strips would win. For *this* project, where I want my own software on the other end, MemoMind is the better bet on paper, and the one I'd actually like to try.

What I can't tell you is whether keystrokes make the trip, and what the glasses show when they get there. I'm going to ask MemoMind, and I'll update this post with whatever they say.

If you've got a pair in hand and a Bluetooth keyboard, I'd love to know what the "accessory mirror" actually sends. And if you've pointed the OpenClaw setting at your own server, I want to hear about that even more.

...and lord knows I need all the help I can get.
