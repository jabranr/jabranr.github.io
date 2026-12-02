---
layout: post
title: Building an information platform
description: 'Why I built an information portal for public services in Pakistan on local.com.pk, from the first idea to an open source GatsbyJS site.'
date: 2019-01-25 01:00:00
categories: articles
tags: ['articles', pakistan, information, services, platform, portal]
excerpt: Why I'm building an information portal for Pakistani government services, and how it's built.
permalink:
thumbnail:
comment: true
private: false
---

## Background

I've lived in the UK since 2005 and used plenty of government services online. Using them has got a lot better over that time.

Each service used to have its own website, so every one felt different. [Gov.UK](https://www.gov.uk) changed that by putting them all on one platform with one consistent experience and easy access to information. It was a huge project and I watched it from the start as a user. Neil Williams and his team did an amazing job.

Every visit to Pakistan over those years widened the gap between what I expected and what I got. Using government services there means very different practices, familiar to me as they are. Lately that gap has left me frustrated, sometimes angry, when I expected it to be as easy as in the UK. You hope some revolution will change everything one day, but that isn't how it works. Government services in particular improve painfully slowly.

## The idea

I've built public resources before (hint: Google Maps), so I thought I'd build another. During the 2008 floods and the [Hunza landslide](https://maps.googleblog.com/2010/06/map-makers-respond-to-pakistan.html) I worked with some amazing [people and organisations](https://maps.googleblog.com/2009/10/featured-map-makers-faraz-jabran.html), and we ran a few data portals on [local.com.pk](http://www.local.com.pk). The domain had sat unmaintained for years. After a good chat with my wife [Ruby](https://www.hennabyruby.com), we decided to put it to use as an information portal, and spent a few brainstorming sessions working out the details. The idea is simple: a clean, very fast website with detailed information about government services in one place.

## Why another site?

Google anything about Pakistan and you'll find plenty of sites with decent information. So why one more? I want this one to be open and easy to use, without a cluttered interface, and to stay up to date. That last part depends on people contributing. You could argue the government should be doing this, and maybe one day it will.

## Tech / Architecture

The portal is built with [GatsbyJS](https://www.gatsbyjs.com), which is great for static pages that don't change often, and it can pull data from lots of different sources. I store the data in [Markdown](https://guides.github.com/features/mastering-markdown/), which is just a text file anyone can write. The whole point is useful information for everyone, so the project is open source and anyone can maintain it, add to it and discuss it.

I'm keeping the app and the data separate so it doesn't grow into one giant app that's a nightmare to manage. It'll be hosted on GitHub Pages, so there's no server side. Apart from the (cheap) domain and everyone's time, it costs nothing to run. That means no ads.

I've been building it in my spare time since the first week of October 2018, and it's nearly done. Content is now the main job, so I've set up some public places to start discussions and, hopefully, get contributions. There's a [GitHub organisation](https://www.github.com/localpk) with a content repository holding some basic data to start with. The other repositories will fill up over time. Each has a README explaining its structure and how to contribute.

There's also a Facebook Page and a Facebook group for discussion and updates, and a Twitter account for updates.

- GitHub Organisation: [https://www.github.com/localpk](https://www.github.com/localpk)
- Facebook Page: [https://www.facebook.com/localpakistan](https://www.facebook.com/localpakistan)
- Facebook Page Group: [https://www.facebook.com/groups/643030409449705](https://www.facebook.com/groups/643030409449705)
- Twitter: [https://www.twitter.com/localcompk](https://www.twitter.com/localcompk)

> We launch once there's a good basic set of content.
