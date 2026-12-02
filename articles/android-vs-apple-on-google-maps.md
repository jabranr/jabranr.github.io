---
layout: post
title: Android vs Apple at Google Maps
description: 'How an Android logo, then a Skype logo, came to be drawn on Google Maps near Rawalpindi and Lahore in 2015, and what Google Map Maker showed about it.'
date: 2015-04-25 18:00:00
categories: articles
tags: ['articles', Pakistan, Google Maps, Android, Apple, Skype, Mapping, Google Map Maker]
excerpt: 'A run of vandalism on Google Maps, including an Android bot peeing on the Apple logo, all came in through Google Map Maker. What happened and how.'
permalink:
thumbnail: assets/images/android_bot_peeing_on_apple_logo.png
comment: true
private: false
---

Yesterday was a fun day on Google Maps. People spotted some unusual drawings in the suburbs of [Rawalpindi](https://maps.google.com/?q=Rawalpindi,Pakistan), and later [Lahore](https://maps.google.com/?q=Lahore,Pakistan). The first, which [Awais Imran](https://www.facebook.com/photo.php?fbid=10155466704930557&set=a.10150211745255557.446940.533855556&type=1&fref=nf&pnref=story) told me about, was the Android bot peeing on the Apple logo, drawn in the southern suburbs of Rawalpindi. Google Maps gets a lot of its data from [Google Map Maker](http://mapmaker.google.com), a crowdsourced mapping platform.

<img src="../../assets/images/android_bot_peeing_on_apple_logo.png" alt="Android bot peeing at Apple logo" />

Map Maker gets a lot of spam by its nature, but most edits are reviewed and everything is on record, so it was a surprise to see features that big go live across all the mapping products. Out of curiosity I went to Map Maker to edit or remove it. It couldn't be selected, so it couldn't be edited. That surprised me again, because user contributed features can normally be selected with Browse even when they're locked for editing, like a territorial boundary. I tried and tried with no luck.

With the feature unselectable, there was no easy way to find out who drew it. Normally when you zoom into an area in Map Maker, the nicknames of its top contributors appear at the bottom right, and clicking one shows their editing history. None of the listed contributors had anything like this in theirs. So I started to suspect someone with special privileges was behind it.

<img src="../../assets/images/not_selectable_using_mapmaker_browse.png" alt="Feature not selectable at Google Map Maker" />

It soon went viral and was on [every](https://news.ycombinator.com/item?id=9432504) [other](http://www.washingtonpost.com/blogs/the-switch/wp/2015/04/24/googles-sorry-that-this-crudely-offensive-image-of-the-apple-logo-turned-up-in-maps/) [news](http://tribune.com.pk/story/875209/apple-google-rivalry-android-bot-marks-its-territory-in-rawalpindi/) and [tech](http://www.theverge.com/2015/4/24/8489127/android-apple-google-maps-urinating-mascot) [blog](http://propakistani.pk/2015/04/24/rawalpindi-becomes-the-home-of-android-vs-apple-rivalry/) and [site](http://www.theguardian.com/technology/2015/apr/24/google-maps-hides-an-image-of-the-android-robot-pissing-on-apple). Mashable got a statement from Google:

> A Google spokesperson got back to us, explaining that the image is likely a result of a user abusing Map Maker, the tool that allows everyone to contribute to Google Maps. "Even though edits are moderated, occasionally the odd inaccurate or cheeky edit may slip through our system," he said in a statement to Mashable. "We've been made aware of the issue and are working on getting it removed." <br/> &mdash; [Mashable UK](http://mashable.com/2015/04/24/android-bot-peeing-on-apple-logo-google-maps/?utm_cid=mash-com-Tw-main-link)

In the comments on ProPakistani I found [someone reporting something similar](http://propakistani.pk/2015/04/24/rawalpindi-becomes-the-home-of-android-vs-apple-rivalry/#comment-1984890374) a little south-east of the first drawing. This one was a message aimed at Map Maker's review system: "Google review policy is crap", with a sad face next to it. I went through the same steps as before and came to the same conclusion.

<img src="../../assets/images/google_review_crap_policy.png" alt="Google review policy is crap" />

Soon there were [reports of more spam](https://www.facebook.com/photo.php?fbid=982631348436963&set=a.312369038796534.78446.100000703205137&type=1&hc_location=ufi). This time it had nothing to do with Google or Apple. It was a creative Skype logo in the suburbs of Lahore, and again it couldn't be selected or edited.

<img src="../../assets/images/skype_google_maps_lahore.png" alt="Skype logo at Google Maps in Lahore" />

By now everyone wanted to know who did it, and this made me more sure it was someone with special privileges. If these really were ordinary contributions, how did they get enough approvals in Map Maker to reach Maps? Then [Richard Hintz](https://www.facebook.com/groups/mapmaker/permalink/902549959808739/?comment_id=902689746461427&offset=0&total_comments=25&comment_tracking=%7B%22tn%22%3A%22R1%22%7D) posted a [Reddit thread](http://www.reddit.com/r/technology/comments/33p9w3/android_logo_found_urinating_on_apple_logo_in/cqn9ufs) linking to a [Map Maker profile](https://www.google.com/mapmaker?gw=66&ptab=1&uid=200619129451972425213&start=0) whose editing history included most of these features. Google had already removed them from Maps by then. From the [profile](https://www.google.com/mapmaker?gw=66&ptab=1&uid=200619129451972425213&start=0) it's hard to tell where the user is from or what they intended. Maybe it was just for fun.

There's a funny side too. In a rush to hide the drawing from all the attention, Google's editors tried to cover it with a big lake. Mid-attempt, Twitter engineer [Pascal Hartig took a screenshot](https://twitter.com/passy/status/591571520620736512) and posted it to show it was a user contributed feature. He didn't realise the selected feature wasn't the drawing but the shape covering it, added two minutes earlier by an editor named Prashant, as you can see on the left of the screenshot below.

<img src="../../assets/images/android_bot_apple_cover_up.png" alt="Pascal Hartig notice the cover up on Android bot peeing at Apple logo" />

## Reviewing at Google Map Maker

To make sense of this you need to know how reviewing (once called moderation) works in Map Maker. Anyone who adds or edits a feature is an editor, and anyone who reviews an edit is a reviewer. An algorithm gives each user a trust level for editing and for reviewing. The more of your edits or reviews are accepted, the more you're trusted for that. So new or less active users have more of their edits go to review, and a review from a newer reviewer still needs checking by more senior ones.

Then there are power users: very active contributors with high trust levels for both. Over the years they've been given titles like Regional Expert Reviewer (RER) and Advocate. They kept the community motivated and made sure new users got help. They organised mapping events, spoke at them, and ran MapUps (once called [Mapping Parties](http://local.com.pk/mappingparty/)), where everyone maps a chosen area together. I think RER is the only one of those titles left right now.

On top of that, Google has its own layer of editors and reviewers: a mix of bots and real people Google pays. These Googlers, as the Map Maker community calls them, add features, review edits and more. They usually work from Google's offices in Bangalore or Hyderabad, India, so they don't have much local knowledge. What they add usually comes from a mix of Google's own and third party data, and isn't reliable. People also say they have more editing and reviewing power than regular contributors.

Sadly, this extra layer hasn't helped the community much. Most long time contributors like me haven't found Google reviewers very helpful. They'd get into long, pointless discussions with editors over an edit and never approve or deny it, and sometimes they'd forget about it altogether. Once they'd voted on a review, nobody else's vote counted, so the review sat on hold, literally forever. A lot of the data their bots added came from outdated third party sources, and to local mappers it made no sense at all, like features in the middle of nowhere. That's a topic for another day, though.

Back to the drawings. A [Reddit user suggested](http://www.reddit.com/r/technology/comments/33p9w3/android_logo_found_urinating_on_apple_logo_in/cqn8f5v) a Googler was behind it, in which case someone was probably getting fired. If so, Google wouldn't make it public. But does blaming the crowdsourcing community make it easier to cover this kind of thing up? That's only a guess. The [nitricboy profile](https://www.google.com/mapmaker?gw=66&ptab=1&uid=200619129451972425213&start=0) clearly isn't new. It has over 1000 edits and over 700 reviews, enough trust for its usual edits to be approved automatically. [Edits like this smiley face](https://www.google.com/mapmaker?gw=55&editids=IQzK-qyasyb9dOujNU&iwloc=0_0), which went live without any review, confirm that trust level and the kind of edits this user was making. Maybe Google needs to tighten its algorithm.

#### Update [05 May 2015]

I got in touch with the person behind the nitricboy profile. He goes by Sahir Khan, though that isn't his real name. He said he did it out of frustration, after long review delays and repeated denials with no reasonable explanation, especially from Google reviewers. He's an experienced mapper but not an Advocate or a Regional Expert Reviewer. Since this was reported, Google Map Maker has been in full review mode worldwide, so every edit now goes to review and is only published once a Google reviewer approves it.

#### Update [11 May 2015]

Google Map Maker is being upgraded to strengthen the algorithm and prevent incidents like this. Until that's done it's read only, with no editing or reviewing, which is normal during upgrades. Read the full [announcement on the product forum](https://productforums.google.com/forum/#!category-topic/map-maker/news-and-announcements/crFEbGXJ-HI).
