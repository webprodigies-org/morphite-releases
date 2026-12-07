---
id: morphite-0-7-9
title: Watch your agents work
date: 2026-12-07
version: 0.7.9
tags: [new, improved, fixed]
summary: See your agent's browser live in its chat, and the images and files it looked at and changed.
cover: morphite-0-7-9/cover.jpg
highlight: true
---

You can now see what your agents do in the browser as they do it, and what they looked at and changed along the way.

## New

- **Watch your agent browse.** While an agent uses Morphite's browser, a small live view of the page floats in its chat. Click it to open the page beside the chat, or close it.
- **Pages that need you open beside the chat.** When a sign-in or a check needs you, the page opens in the side panel on its own.
- **See what your agent looked at and changed.** Images it viewed and files it edited show in its work, with the change and an Open button.
- **Agents can set up automations fully.** Schedule, where it runs, model, access and checks. Anything beyond the agent's own access asks you first.
- **Pair a computer with a code.** On the computer you want to control, open Settings › Devices › Pair a device and type its 8-digit code on your other computer. The pairing link still works.
- **More than one account per provider.** Try it in Settings › Labs.

## Improved

- Clicking an image in a chat opens it full size.
- While Codex works, its turn shows tools that are still starting or could not start, and a reconnect to the model, instead of a silent Working.
- Your agent's questions show their short title and what each choice means.
- When pairing over SSH fails, Morphite says why.

## Fixed

- Codex no longer stops when it generates a large image.
- Images in long chats load, and Try again works.
- The blue highlight stays while an agent works in the browser.
- Connections to your other devices recover by themselves.
- Scrolling never closes the chat box.
- A brief network hiccup no longer stops your agents.
- On Windows at 150% scaling, the window reopens at the same size.
