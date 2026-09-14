---
title: "SoFlare Tutorial"
date: Tue Jun 30 06:37:28 PM CDT 2026
published: true
description: "Learn how to use my keymap better than me!"
goal: N/A
solution: N/A
tags: ["electronics","sofle","tutorial"]
---
# Before We Start - Welcome to Wireless!

I ship the SofleKeyboards I sell with my "SoFlare" keymap, so that's what you'll see by default when you scan for new devices with Bluetooth.

To start, flip the power button for both sides (order doesn't matter). I ship them with their sync clear, so they should show up immediately.

If you want to use multiple devices, use the main `Thumb` button on the right half and the keys along the right edge (normally `-`, `\`, `'`, and `=`) for profile 1, 2, 3, and 4. For details, see [Is That The Only Layer](#hardware/electronics/soflare-tutorial?scrollTo=is-that-the-only-layer).

# A New Beginning

If you've never had an [ortholinear](https://www.daskeyboard.com/blog/what-is-an-ortholinear-keyboard) keyboard before (or even if you have, since the Sofle is also _staggered_), the first thing you're going to want to do is get used to hitting some of the keys with new fingers, depending on [how you learned](#hardware/electronics/sofle-v2-classic?scrollTo=hurdles).

For those adverse to clicking my links - you're likely going to run into issues with `c`, `v` and `b` as well as `[Space]` and `[Enter]`.

These are the keys that all behave "Normally" on the base layer:

![Normal Keys](images/thumbnail/sofle-layer_0_simple.png)

> I know it sounds lame, but I actually highly recommend...

# The Basics First

`the quick brown fox jumped over the lazy dog[Enter]`

```flare
You'll **probably** want to pay attention to the bottom row on the right - that's where you'll find `Backspace`.
```

Slam through a few times, avoid caps and punctuation at first. You're teaching your left hand where to find the letters on the bottom row **and** that it is now solely in charge of `Space`.

You're teaching your right hand `Backspace` and how to hit `Enter` quickly...

Because within one or two rounds, you'll probably realize that the main thumb button on the right-half _isn't green_ on my chart - it's **_Special_**. Don't worry about it yet; as long as you don't hold it in too long, it's just the `Enter` key!

# Shift-ing Around

Along with the letters, _most_ of the other keys _above the bottom row_ are also normal... Except `Right Shift`. That's the first **Tap vs. Hold** key you're going to learn in a bit.

`The Quick Brown Fox Jumped Over The LaZy Dog!`

```flare
Yes, capital `Z`, to see how you feel about it. I actually cheat - I use `Left Shift` with my pinky and `Z` with my ring finger. I rarely use `Right Shift`, but you might!
```

Start getting a feel for `Shift` - it shouldn't feel **TOO** strange - `Left Shift` is in about the same place as normal, and `Right Shift` isn't too far.

# Numbers, Dude-aranami

`5+6=11`

> Wait, where the fork is `+`?! Or `=`?!?!

Welcome to **Tap vs. Hold** `101`. These keys all do something _different_ whether you **_Tap_** or **_Hold_** them:

![Hold Keys](images/thumbnail/sofle-layer_0_hold.png)

`Right Shift` is only `Right Shift` if you hold it for longer than a **_Tap_** (**200ms**). If you just hit it like a normal key, you should get `=`, and if you hold `Left Shift` while you tap it, you'll get `+`, just like the normal `=` key.

Also, I'm specifically advising you to do `5` and `6` because they represent a physical split on the keyboard you'll want to record to your mental map. Once your brain gets used to where `5` and `6` are, you'll find that the rest of the numbers are actually _easier_ to find on the Sofle than on a normal keyboard.

```flare
Well, I do, at least. I never got the hang of the number keys due to infrequent give-a-crap.
```

> Last note on the **Tap vs. Hold** - `Tab` is a tap, and holding it is `Alt`. I blame `tmux` for the idea of making it `Alt`.
>
> And there's no `Caps Lock` BECAUSE IF YOU'RE GOING TO YELL, IT SHOULD TAKE EFFORT.

## Except, This Is Your Keyboard

The key between `Backspace` and `Delete` is setup as a sort of "Meta" key - it sends `Alt` + `Shift` while you're pressing it, which is normally a rather awkward combo, so it's great for custom _Global Hotkeys_.

For example, I have "Meta" + `M` mapped to Zoom's **Mute** toggle. I can have other windows open during a meeting and if someone suddenly goes "What do you think, Flare?" I can hit that and say "I think this could have been an email."

But, if that doesn't sound interesting to you, **and** you want `Caps Lock`, you found your first reason to create your own key mapping! I'll be putting together a walk-through later, but it's actually pretty easy! Stay tuned!

# Symbolic

All of the numbers and the symbols you can see work the way your brain wants them to:

```
`~!@#$%^&*()-_\|;:'",<.>/?
```

However, the astute reader will notice an absent pair - where are `[` and `]`?

Welcome to `Layers: Your New Best Friends`

```flare
`Esc` is a very important key for me. I use `vim` on the daily, and that's how you get out of `Input` Mode.

I use it almost as much as `Backspace`!
```

If you press-and-hold `Escape` with you _left thumb_, you activate a layer I refer to as `Syms`:

![Syms Layer](images/thumbnail/sofle-layer_2_syms.png)

> Keys with `∇` fall through to the "Lower" layer, while blank keys explicitly do **nothing** (ideally, reduces typos)

So, while holding `Esc`, your _right middle_ and _right ring_ fingers get access to `[` and `]`, respectively...

But they **also** get access to `<` and `>` below, and `(`, `)`, `{`, and `}` above!

```flare
You can also do `Esc` + `Shift` + `[` to get `{` if that feels more "correct" to you!
```

The left-hand side of the keyboard looks like a lot, doesn't it? But it's not actually that bad (unless you use a lot of `F-`keys in your daily life, I guess).

The keys usually labeled `1`, `2`, `3`, `4`, `5` map to `F1`, `F2`, `F3`, `F4` and `F5`, which makes sense.

The keys UNDER those map to the number+`5` (so, `F6`-`F10`), and then the next row is the number+`10` (`F11`-`F15`), so **TECHNICALLY** this layout gives you three extra `F`-keys (lame keyboards stop at `F12`)!

Yay?

Honestly, it's the shortcuts at the bottom that make this all feel REALLY good, particularly if you edit a lot of Markdown.

```markdown
[this is link text](url)
```
Assuming you have a URL on your clipboard, the key sequence for this would be:

```
[Esc+k]this is link text[Esc+livo]
# Where
Esc+k = [
Esc+l = ]
Esc+i = (
Esc+v = Paste
Esc+o = )
```
But you don't need to let go of `Escape` between the keys at the end - it all just flows, particularly since your brain is already used to `Ctrl`/`Cmd` + `v` for pasting, so `Esc` + `v` isn't too much of a mental stretch (on OSx it actually feels great)!

`Esc` + `z`, `x` and `c` all come along for the ride with their normal `Ctrl` shortcuts. `Esc` + `b` mapping to `F20` is 'cause I couldn't think of anything fun for it, not that I needed `F20` for anything - it just fit the pattern from above.

# Is That The Only Layer?

It's not even my favorite layer! If you think WAY back to the first exercise, the `Enter` key was weird, right? Well, if you hold it in, you activate `MOUS`:

![Mous Layer](images/thumbnail/sofle-layer_1_mous.png)

The keys outlined in _green_ above are for mouse controls.

Anyone who has played a computer game where `W`, `A`, `S`, and `D` move your character will recognize the mapping for `E`, `S`, `D`, an `F` on the left.

```flare
I talk about the logic behind WASD -> ESDF below, stay with me for now, though.
```

On the right, the key normally marked `N` is left-click, and `M` is right-click, while `Y` is `Scroll Up` and `U` is `Scroll Down`. To round out the motions:

- `I` scrolls left
- `O` scrolls right
- `Backspace` is `Middle Click`
- "Meta" is `Mouse 4`
- `Del` i `Mouse 5`

And right between them is _probably_ the mapping that will make _immediate_ sense to some but everyone else will have some learning ahead of them.

Because in Vim:

- `h` moves left
- `j` moves down
- `k` moves up
- `l` moves right

So, if you're holding `Enter`, those are your arrow keys.

```flare
I will NOT be offended if you remap:

- `I` to `Up`
- `J` to `Left`
- `K` to `Down`
- `L` to `Right`
- `H` to scroll left
- `;` to scroll right

to mimic the shape of the arrow keys on a normal keyboard and left/right scroll to the edges of homerow.

In fact, you could try out [SoRatty](images/thumbnail/sofle-layer_1_mous_soratty.png) - the mapping I'm building for my kiddo!

I just use Vim a LOT.
```

Lastly, on the far-right of the _right half_ are the Bluetooth controls. Top-to-bottom toggle between Profiles 1-4, and the bottom row's far right clears the bond information for the active Profile.

# Wait, Why ESDF?

Look at the configuration of **WASD** on a normal keyboard and you'll see that `A`, `S`, and `D` are in a neat row, so your fingers fit there nicely.

On the Sofle, that is significantly _less true_.

However, `S`, `D`, and `F` **are** rather nicely lined up.

So, instead of dooming myself to remapping every forking game I ever play, I added a **layer toggle**.

When I jump into a game, I do this weird, kind-of-uncomfortable thumb motion to hit the TG(4) key to fully switch to this layer:

![ESDF Layer](images/thumbnail/sofle-layer_4_esdf.png)

Yes, `T` and `G` take some mental gymnastics while learning the key binds for a game, but if I'm being honest, the biggest drawback to this approach is that to ~talk shit~ send texts, you have to toggle _back to normal_ send your `gg`, then toggle _back to ESDF_ again.

But it makes the `MOUS` layer feel amazing, and my fingers resisted the stagger of `WASD` way more than I expected, so this was my middle ground.

It also disables the "Windows" key and makes `Tab` always `Tab`, even if you hold it, ('cause leader-boards) and `Meta` on the right turns into `Print Screen`.

# What's On The Other Side Of The Keyboard

That's my `FF14` layer:

![FF14 Layer](images/thumbnail/sofle-layer_3_ffxiv.png)

It's basically the normal layout, but `Tab` and `Escape` are holdable, "Windows" is disabled, and "Meta' is `Print Screen`.

Because MMO's I do the full `ESDF` remap.

# Encoders and The Keys Time Forgot

I never ended up getting super fancy with my encoders, so they behave the same on every Layer:

| Side | Clockwise | Anti-Clockwise | Click      | 2x Click |
|------|:---------:|:--------------:|:----------:|:--------:|
| Left | Vol. Up   | Vol. Down      | Play/Pause | Skip     |
| Right| Pg. Up    | Pg. Down       | Home       | End      |

(You kinda gotta click 'em fast for 2x click)

## What About The Other Keys On MOUS

Well, in the top left you have shortcuts to `Ctl` + `W`, which is a `vim` shortcut for buffer navigation, and then `Alt` + `A` which is my [tmux](https://github.com/Flare576/dotfiles/blob/main/.tmux.conf#L16) binding.

The _left pointer_ finger has quick access to `Home` and `Page Up` above it, and `End` and `Page Down` below it...

...in theory, but with the right encoder wired the way it is, why would you ever do that?

And the `Print Screen`, `Scroll Lock`, and `Pause` are all basically "Oh, these should go somewhere."

```flare
I also just realized I don't have `Insert` anywhere in the mapping... and I haven't missed it for 6+ years. `¯\_(ツ)_/¯`
```
