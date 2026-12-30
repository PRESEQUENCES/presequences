---
layout: post
title: "Sonification Pt.2: Glass Houses"
date: 2026-12-29 04:30
summary: 
tags: data sonification, music
---
Despite the dismissive tone of my recent comments on data sonification, I think that artists really _should_ explore and experiment with data in their work. As an intellectual exercise alone, it’s worth the time to consider how you might use data as material in your art. Indulging this detour might even uncover new insights and understanding about your own practice. 

Regardless of your medium and at various and numerous points in the process, you will have to consider and contend with questions like:

- What role does the data play?
- How much of the process should be visible (or evident) in the art?
- How much technical knowledge about the process is required of the audience?
- Does the data even matter?[^1]
- Is simply incorporating data in the work an artistic end, in and of itself?


## It All Started With The Pandemic

I’d become interested in sonification after learning about a project by Valentina D’Efilippo and Duncan Geere called [London Under a Microscope](https://flowingdata.com/2021/11/04/sonified-animation-of-london-covid-19-rates/){:target="_blank"}, an animation about the first year of the COVID epidemic in London. The artists were rigorous and thoughtful, and their attention to detail throughout the project sets it apart. The visual design concept is very clever and the  illustration and animation are very well done. The sonification is… good. If you’ve read this far, you should check it out.

And it got me thinking…

- Did I learn something new about the onset and spread of the virus?
- Do I have a better understanding about how the virus spread in London in the first year of the pandemic?
- If I couldn’t _see_ the visualization, would hearing it be a useful way to understand it?

I’m not sure I can answer affirmatively to any of those, but it certainly provided a new way to _experience_ the data, and maybe that’s enough?


## Glass Houses, etc.

As the 2024 Jamuary[^2] season was coming to a close, I decided to try sonification as a basis for the 29th composition. I had played around with some of the sonification apps and utilities, but this was the first time I was using it with any purpose or intention. In the spirit of eating one’s own dogfood or not throwing stones, here’s a glimpse into the process.

**Technical Note:** There are many ways to get a bunch of numbers in a spreadsheet to make sounds on a synthesizer, and [MIDI provides](https://en.wikipedia.org/wiki/MIDI){:target="_blank"} a relatively straightforward way to do it, especially because converting CSV to MIDI is a relatively simple task. MIDI treats music notes as [numerical values](https://en.wikipedia.org/wiki/Piano_key_frequencies){:target="_blank"} that are mapped to an 88-key keyboard, and performance parameters like note velocity are numerical values that range from 0 and 127.  When you play a MIDI keyboard, pressing a key sends a message with the numeric value of that key. When you turn a knob or move the mod wheel, messages with numeric values (between 0-127) are sent to control parameters on the synthesizer. This is the same mechanism we’re using for sonification, but the MIDI messages will be generated from our data instead of played on a keyboard.


### What's With All The Guns?

I can’t recall exactly how I chose to focus on the particular topic of gun violence, but I somehow found my way to an absolute trove of data from the [NYC Open Data](https://opendata.cityofnewyork.us/overview/){:target="_blank"} project. I ultimately picked the [Shooting Incident Data](https://data.cityofnewyork.us/Public-Safety/ARCHIVED_NYPD-Shooting-Incident-Data-Historic-/833y-fsy8/about_data){:target="_blank"} dataset[^3], as it provided a series of events (shootings) over a span of time, and each event had a set of attributes about the incident, the shooter, and the outcome. I could use  the shooting incident as a MIDI event, and trigger a note that is shaped in some way by the circumstances of that shooting. 

The video description includes many production details. It is included below for reference with the embedded video.

For a first attempt, it’s not _terrible_. In hindsight, some of the decisions feel a bit too arbitrary, but that’s the thing about hindsight after all. Those decisions didn't _feel_ arbitrary at all when I agonized over them.

{% include youtube.html video_ID="HRNFanXfYFQ"%}

_From the beginning of 2006 to the end of 2022 there were about 27,000 (reported) shootings in NYC, and roughly half of those reports contain complete data about the perpetrator and victim. You're hearing a somewhat unsophisticated sonification of those shootings._

_Each note played represents a shooting._

_If you're wondering... to play this dataset from beginning to end (at this pace) would take about three hours. The pitch of each note is determined by a weighted combination of a few factors. Without going too deep into the weeds, the higher notes are shootings that resulted in death. The lower notes are those humdrum everyday shootings (quite literally) where the crime was committed by an average offender (not young, not old) and nobody died._

_The final dataset was converted to MIDI notes which are played back by the Disting Mk4. Plaits is the sound source, and it's going to Typhoon for some spacey reverb._ 

_The abandoned cab was generated with AI, and the rest of the video magic is done with Resolve. The audio-reactive stuff is made with the ProjectMilkSyphon running in OBS._

**Editor’s Note:** Earlier drafts of this article included a detailed description of the project constraints — undoubtedly to serve as an explanation for why the sonification wasn’t as good as it could have been. Electing to attempt a sonification project for Jamuary was foolhardy. Holding myself to an entirely arbitrary hardware constraint (“This Jamuary, I’m using the modular rig exclusively!”) simply served to double down on my foolhardiness — especially because at the time, my hardware setup offered very limited options to route MIDI. Since most of that sounded like whining and excuse-making, it was omitted from the final draft. 😏

## Coda

Finding sonically meaningful ways to express the data is the interesting stuff; getting to that point in the process can be a slog. If you’re just trying it out, you may not need to spend too much time obsessing over these decisions. But if you’re going after some kind of semantic expression, you’ll find that it gets complicated quickly.

My best advice is as follows:

- Aggregate your data
- Recode and composite your data
- Refactor your data
- Work intentionally and don’t default to arbitrary


---

[^1]:  i.e. If you used random data instead of your chosen dataset, would the resulting art be different? Does your data prove a point better than random data would? And yes, I am aware that data _are_ plural… to academics (and other worshippers of pedantry). It’ll be okay.

[^2]:  Jamuary (or JAMuary) is an annual worldwide event where musicians challenge themselves to record and share a piece of their music every day for the month of January. The progenitor of Jamuary is [True Cuckoo](https://www.youtube.com/@truecuckoo){:target="_blank"} (aka Andreas Paleologos), the brilliant and quirky Norwegian musician and sound designer who came up with the idea in 2016. Searching on YouTube or Instagram for the `#jamuary` hashtag (or with the year - `#jamuary2026`) will likely return an overwhelming number of results, as well as a wide range of interpretations of the challenge.

[^3]:  The Shooting Incident Data dataset that I used has been archived as of February, 2026. Shooting incidents are now broken out into three related datasets.