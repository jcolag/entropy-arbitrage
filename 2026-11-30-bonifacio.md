---
layout: post
title: Developer Diary, Bonifacio Day
date: 2026-11-30 06:40:05-0500
categories:
tags: [programming, project, dev-journal]
labels: [generic-board-game, itch, library-update, mini-server, newsletter, recipe, sercxteamo, uxuyu]
summary: Progress on assorted projects
thumbnail: /blog/assets/andres-bonifacio.png
offset: -53%
description: This week's projects include the November newsletter, a holiday recipe, Itch updates, my mini-server saga, Serĉteamo, and some library updates.
spell: Serĉteamo uxuyu sercxteamo pupusas endcook HjPdhg masa pupusa shakshouka Kabang YaCy Chofre Cia Cacho Hermanos
proofed: true
---

* Ignore for ToC
{:toc}

Today, the Philippines celebrates {% wiki Andrés Bonifacio %}, the "Father of the Philippine Revolution," founding and leading the movement to end Spanish rule over the archipelago.

![Andrés Bonifacio](/blog/assets/andres-bonifacio.png "For a minute, I thought that his jacket had fancy lapels, and I started wondering what kind of independence movement has leaders in business attire...")

And with that gem, on to the week's projects.

{% include newsletter.md
  media='Native American Heritage Month'
  preview='one of the timelines that I wrote about a few weeks ago'
  topics='remembering Patrick Stewart that resists looking up to Picard'
%}

## Recipes

Similar to last Thanksgiving, I made a variation on the "batter" for the Budget Bytes [chipotle sweet potato burgers {% cc %}](https://www.budgetbytes.com/chipotle-sweet-potato-burgers/) earlier in the week, then made (embarrassingly sloppy) pupusas with it as the filling.  I have done that before several times, but this time served it with...something off-book.

{% cook 1|Cranberry Tomato Sauce %}
Put @diced tomatoes{15%oz%can}, @fruit juice{½%cup} of choice (or water), @dried cranberries{1½%cup},  @onion{½}, @brown sugar{2%Tbsp}, @ginger, grated{½%Tbsp}, @cumin{½%tsp}, and @cinnamon{½%tsp} to the slow cooker pot, cooking on medium for *nearly* ~{5%hour}.

Add @apple cider vinegar{¼%cup} and @hot sauce{½%tsp}, stirring occasionally for ~{2%min}.  Salt and pepper to taste.  Finish out the cook time covered.
{% endcook %}

I know, it seems like a lot of ingredients for my style of cooking, but I had a flavor in mind and had everything on the list either in recent shopping or sitting in the pantry.

My somewhat ill-advised fruit juice came from someone leaving me "sparkling grape juice" a while back, under the misguided impression that my not drinking alcohol[^HjPdhg] meant that I would want some substitute around, like trying to break an addiction for...something that I never drink, I guess.  Points for trying, really.  Something more sour would've probably worked better for the recipe, but I worked with what I had on-hand, and finally using the grape juice appealed to me, instead of leaving it abandoned in a cabinet.

[^HjPdhg]:  In case anybody wonders, no, I don't have some grand origin story or moralizing assertion, here.  Vaporized alcohol---what I'd call a *smell* if pedants didn't love to point out that alcohol itself has no smell---does give me a mild headache, disinclining me to try having it right up against my nasal passages.  Add in a lack of aggressive peer pressure growing up, and sobriety works fine for me.

For the hot sauce, I had some ancient sriracha---seriously, I probably bought it shortly after the fad, and it has largely turned black and extremely viscous---but it somehow still has a kick.

Meanwhile, as I discovered a couple of weeks ago, the rice cooker can pose as a slow cooker, so I used that instead of working out how to cook this on the stove, making the large ingredient list less irritating.

In my opinion, the last step needs mostly pepper to balance the flavor, but not much salt if any.

Add Brussels sprouts and some---admittedly leftover from a local restaurant---yucca fries with some toasted pecan pieces, and I think that it worked pretty well.  Actually, maybe it warrants a picture, this year.

![A square blue plate with the two pupusas - one cut into, to (barely) show the filling - on the left with a bit of the sauce on top and some pecan pieces scattered around, Brussels sprouts in the background, and the yucca fries along the left](/blog/assets/Thanksgiving-2026.png "I used to make great turkey, but this beats it, no question")

I didn't say that I had a *good* picture...

### Verdict on the Sauce

It got thumbs-ups.

Flavor-wise, I think that I nailed exactly what I wanted out of this, though maybe sweet enough that I should've skipped even the small amount of sugar, especially with the grape juice in the mix.  It stands up to the heavier tasting sweet potato and bean mixture, and it echoes a typical Thanksgiving---the cranberry, in this case---but has something original.  And the bright color also contrasts nicely with the toasted masa.

Two aspects flopped, though.

First, it only *barely* qualifies as a sauce, in my opinion.  You pretty much have the same solid bits that went in, sitting in a watery base.  On the stove, I would've reduced the juice or cooked in some flour to thicken it, or maybe blended at least some of the solids, but I didn't trust the slow cooker to handle any of those situations well.

Second, this recipe makes a ton of the sauce.  I served a fair bit of it, and still have almost a quart left over.  It'll need to go with a lot of dinners in the near future...

Those misses aside, though, the sauce worked a *lot* better than last year's idea of using the [pumpkin seed butter]({% post_url 2025-08-18-hearts %}) that I made.  The flavors do work well together, but a dry paste on a fairly dry pupusa didn't help anything.  Over the weekend, I also used the sauce as the base for {% wiki shakshouka %}---letting the liquid reduce and then thickening it with a bit of cornmeal, as I suggested earlier---which...I'd call it too far off the beaten path to have a strong opinion, but I *think* that I liked it.

## Itch, Week 4

Continuing the irregular addition to these posts, I want to thank the---anonymous; the Itch dashboard doesn't provide any further information than daily numbers---people checking out the project pages.

This week, we have the following.

- Two people checked out [Open Oubliette!](https://jcolag.itch.io/open-oubliette), one each on Monday and Wednesday, plus three on Sunday (last night).  I can't see them to point you in their direction, but it looks like the game has landed in two (presumably private) collections.
- One person checked out [Kabang!](https://jcolag.itch.io/kabang) on Tuesday.

Thanks to you!  Feel free to [follow me](https://jcolag.itch.io/) over there, because I do have more projects coming, eventually.

## Mini-Server, Part 40

After getting fed up last week and filing for a refund for the tablet and PinePhone batteries, I did get the refund and can see it on my credit card statement.  In a bizarre twist, though, almost a week later, I got a notification telling me that the PinePhone batteries had shipped and should show up today, as in when this post goes out.  The package tracking shows that it shipped significantly after the refund announcement, too, greatly reducing the odds that they didn't know.  But then I got an e-mail on Friday, telling me that it had arrived at my front door, with no evidence of that actually happening. {% emoji person shrugging %}

## Serĉteamo

{% codeberg jcolag/sercxteamo %}

The repository now should have everything that it needs for the project to get moving, though with no actual code.  We have full REUSE compliance.  The instructions-for-AI files should ward off at least casual attempts to use an "assistant" or "agent" with the code, based on Ross A. Baker's [No Agents](https://codeberg.org/rossabaker/no-agents.md) project.  The code of conduct takes its cues from the [Contributor Covenant](https://www.contributor-covenant.org/).  The `Makefile` provides the start for getting the executable and documentation from the literate code.  We have the default [Dune](https://dune.readthedocs.io/en/stable/) project.  And we have the (stub) literate source file.

Consider Serĉteamo *open for business*, then, or at a minimum open for the work to start, if anybody wants to jump in.

## Library Updates

This week, to occupy the GitHub side of things, I bumped library versions for that [Generic Board Game](https://github.com/jcolag/generic-board-game) mess and [Uxuyu](https://github.com/jcolag/Uxuyu).

## Next

Ironically, now that I have Serĉteamo ready to start, expect work to slow down dramatically, because I now need to start reading through the YaCy code to find what we'll need to use their communications protocol.  While I do that, expect me to return to **Open Oubliette!**, to set up the repository in a way that someone other than me can reproduce the version found on Buy Me a Coffee and Itch.

* * *

**Credits**:  The header image is the [Andrés Bonifacio photo](https://commons.wikimedia.org/wiki/File:Andr%C3%A9s_Bonifacio_photo_(cropped).jpg) by Chofre y Cia (Cacho Hermanos Inc), long in the public domain due to expired copyrights.
