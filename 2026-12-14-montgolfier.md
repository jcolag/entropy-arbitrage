---
layout: post
title: Developer Diary, Montgolfier Flight
date: 2026-12-14 06:45:05-0500
categories:
tags: [programming, project, dev-journal]
labels: [blog, chasing-phantoms, fictopedia, g-l-o-b-e, itch, iungimoji, library-update, mystic-t-square, salavi, twitter]
summary: Progress on assorted projects
thumbnail: /blog/assets/Montgolfier-brothers.png
offset: -26%
description: This week's projects include status on server changes, Itch updates, the Codeberg Pages migration, and some library updates.
spell: Kabang fictopedia iungimoji SaLaVi Scuttlers Miniboost Uxuyu frères Pigeot
proofed: true
---

* Ignore for ToC
{:toc}

Today marks the 244<sup>th</sup> anniversary of the final non-piloted test flight of the {% wiki Montgolfier brothers %}' hot air balloon, where they let it go a bit too far, losing control until it crashed about two miles away.  Interestingly, from a hundred twenty-one years later, we also have the anniversary of the {% wiki Wright brothers %}' first attempt to launch their plane.

![The Montgolfier brothers in profile, engraved](/blog/assets/Montgolfier-brothers.png "They could've powered something with that cowlick...")

And with that, on to the week's projects.

## Programming Note

The behind-the-scenes work on overhauling the web server has begun, but then I didn't have much time to deal with it past that point.  That does mean that we still have potential glitches out on the horizon.

## Itch, Week 5

Continuing the irregular (but increasingly regular) addition to these posts, I want to thank the people checking out the project pages.

This week, we have the following.

- One person checked out [Open Oubliette!](https://jcolag.itch.io/open-oubliette) on each of Monday, Tuesday, and Saturday.
- One person checked out [Kabang!](https://jcolag.itch.io/kabang) on Monday, two on Tuesday, and another one on Friday.  Somebody also downloaded the game on Saturday, without it registering as looking at the page.

Thanks to you!  Feel free to [follow me](https://jcolag.itch.io/) over there, because I do have more projects coming, eventually.

## Codeberg Pages, Part 2

As mentioned last week, Codeberg has chosen to replace their "use the repository as a website" approach with some continuous-integration nonsense that...look, I get that many people need something like that, but I would bet that *most* people do not.  I had hoped that they might realize that and add a simpler approach, but with the final change-over happening in two-and-a-half weeks, I need to get moving.

In short, this requires a user (such as myself) going to each repository that should show up as a website, add the web hook to copy-on-write to their web server while also making sure that the static HTML lives in the `pages` branch.  And on Codeberg, I did only that, this week, across a bunch of repositories.

- The [G.L.O.B.E. Archive](https://codeberg.org/jcolag/globe-archive) for instances of the game before I rebuilt it as an all-in-one file that generates the day's game dynamically
- My archive of the surviving [Fictopedia](https://codeberg.org/jcolag/fictopedia) material
- The [Iungimoji Archive](https://codeberg.org/jcolag/iungimoji-archive), again, for the puzzles that went out before I rebuilt it into a single application that dynamically generates the day's instance
- My archive of the productive posts from [Question Copyright](https://codeberg.org/jcolag/qco)
- The archive of [my Twitter history](https://codeberg.org/jcolag/twitter)
- [Chasing Phantoms](https://codeberg.org/jcolag/ChasingPhantoms)
- [Mystic T-Square](https://codeberg.org/jcolag/mystic-t-square)
- [SaLaVi](https://codeberg.org/jcolag/salavi)

At this point, I haven't needed to do much thinking, because even when the repositories have code in them, they "ship" as part of the website.  Eventually, though, I'll have trickier repositories to deal with.

And again, if you have anything over on Codeberg that you need accessible by a conventional web browser, then you'll want to check your progress with their [migration checker](https://codeberg.page/migration-check/check) tool.

Oh, by the way, did I mention that Codeberg lets you rename branches in their app?  I forget how I stumbled across it, because I can't find any path to that page anymore, but if you start with your repository URL and add `/branches` to the end of it---so, `https://codeberg.org/your-name/your-repository/branches` where you fill in the blanks---then you can "edit" the branch name, which (under the covers) creates a new branch and deletes the old.

## Library Updates

Because my attention on Codeberg went to updating their Pages setup, over on the GitHub side, I bumped library versions for repositories.  That includes that [generic board game](https://github.com/jcolag/generic-board-game) mess, [Little Scuttlers](https://github.com/jcolag/LittleScuttlers), [Miniboost](https://github.com/jcolag/Miniboost), and [Uxuyu](https://github.com/jcolag/Uxuyu).

## Next

I still have plenty of Codeberg repositories to get up to what they need, so expect attention to continue to focus there for a while unless something else comes up.

* * *

**Credits**:  The header image comes from [Les frères Montgolfier](https://libis-kul.primo.exlibrisgroup.com/discovery/collectionDiscovery?vid=32KUL_KUL:KULeuven&collectionId=81531994540001488&lang=en&sortItemsBy=date_a&query=any,contains,PA02761) by François Pigeot (or possibly someone with a similar surname), long in the public domain due to expired copyrights.
