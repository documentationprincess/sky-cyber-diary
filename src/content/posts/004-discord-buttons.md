---
title: "i put a Discord ban button next to my pillow"
description: "i can see Discord perfectly well from bed. why should i have to sit up to kick somebody?"
seoTitle: "Building Discord moderation buttons with 8BitDo and Hammerspoon"
technicalSummary: "I traced two physical button presses in Karabiner-EventViewer and mapped them to Lua shortcuts on macOS. Hovering over a Discord video tile and pressing a physical button now works for moderation, and the script now reads the current voice popout title instead of a fixed channel name. I tested it after renaming the VC and it works; the project is ongoing."
labType: "Personal automation project"
publishedAt: 2026-12-22
caseNumber: "004"
status: "ongoing"
tags: ["macOS", "Lua", "Hammerspoon", "Discord"]
featured: false
readTime: "2 minutes"
---

there are two buttons on the wall next to my bed. one says “BANS!!!” and the other says “Kicks u!!” i gave the person getting kicked the courtesy of addressing them directly.

![The wall-mounted buttons beside my pillow and the view of Discord on my TV](/images/case-004/bedside.png)

*Fig. 01 — What I can reach vs. what I can see from bed. Wall lettering covered and TV blurred with AI for privacy.*

i keep Discord on the TV above my desk. from bed i can see the call, see who’s talking and, on a good day, watch a movie with my friends. on a bad day i have to sit up.

i wanted to see how much of that last part i could eliminate.

## the keyboard came with two enormous buttons

i have the translucent green Xbox edition of the 8BitDo Retro 87 Mechanical Keyboard. it came with a pair of Super Buttons on a little matching green base. they plug into the keyboard with what looks like a headphone jack.

this is a very generous amount of surface area to give a person who usually just right-clicks a name.

![Green Xbox edition keyboard on my bed](/images/case-004/keyboard.jpg)
![The two 8BitDo Super Buttons before mounting](/images/case-004/buttons.jpg)
![The plug on the Super Buttons cable](/images/case-004/cable.jpg)

*Fig. 02 — The workbench is also where i sleep.*

i mapped the buttons to two shortcuts and checked what my Mac actually received in Karabiner-EventViewer. then i used Hammerspoon to run a little Lua script when i pressed either one in Discord.

- **A / BAN** — Ctrl + Shift + J → `!v ban <user ID>`
- **B / KICK** — Ctrl + Shift + K → `!v kick <user ID>`

the part i’d conveniently left out of my design was **who**.

## no fresh user ID

in the first version, i still had to copy someone’s Discord user ID. the script would read the number off my clipboard and put it at the end of the command. which meant the big dramatic gesture came *after* i’d already done most of the work.

so i tried making the button do the copying, too. hover over a name, press the button, let Hammerspoon right-click, tap the up arrow and hit Return to select Copy User ID.

sometimes i’d get “No fresh user ID.” Sometimes it took so long i could’ve done it by hand. i asked for the delays to come out. eventually i got a beautiful, entirely plausible string of digits.

> Wrong chat.

i’d spent all this time figuring out how to point at a person. i’d assumed Discord would also know where i wanted to type.

## it works. mostly.

update: i can now hover over someone’s face in a Discord video call, press the physical button and actually moderate the person i’m pointing at. no manually copying their ID. no getting out of bed. enormous technological achievement.

there is still one problem: scope. it isn’t reliably limited to the voice channel i’m currently in. selecting the person works, but making sure the action belongs to my current VC is still buggy. before i call this finished, i need that check to fail safely whenever the channel can’t be verified.

i did learn something useful about the layout, though. if you’re putting two identical black buttons next to your pillow, put the less permanent one closer to the pillow.

## update: the channel name is no longer hard-coded

the buttons now read the voice popout's current title when an action starts instead of relying on a fixed channel name. the side-chat check passed, and a no-send test verified a tile on the existing VC without typing or sending a moderation command.

I tested it after renaming the VC and it works. the voice popout and matching side chat still need to be present, and the script checks the window again before sending. The project is still ongoing.

I'm thinking about making a dashboard manager.

Nicole, if the buttons get a manager before I do, I'm requesting a raise in snacks.
