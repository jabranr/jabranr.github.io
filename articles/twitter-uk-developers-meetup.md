---
layout: post
title: 'First ever Twitter UK Developers meetup'
description: 'Notes from the first Twitter UK Developers meetup at the new London office: talks from the Twitter developer relations team and what I took away.'
date: 2014-07-15 08:00:00
categories: articles
tags: ['articles', Twitter UK, Twitter API, Developer]
excerpt: 'Notes from the first Twitter UK developers meetup at their new London office.'
permalink:
thumbnail: assets/images/twitter-uk-office.jpg
comment: true
private: false
---

Last night I went to the first Twitter UK developers meetup at their London office. [Twitter UK](https://www.google.co.uk/maps/@51.510506,-0.136692,3a,75y,39.58h,107.19t/data=!3m4!1e1!3m2!1s3qn-bGKqq9Yb3AGP5EJOeA!2e0!6m1!1e1) [moved into a new office](https://twitter.com/romainhuet/status/478456251983347712) recently, and the building and interior are gorgeous. The meetup brought developers who build on Twitter together with people from Twitter itself. I met some new people and picked up some interesting facts from the Dev Relations team.

> Updates from the event are under [#TwitterDev](https://twitter.com/search?q=%23TwitterDev), [#TwitterDevUK](https://twitter.com/search?q=%23TwitterDevUK) and [#hackweek](https://twitter.com/search?q=%23hackweek).

[Katie Penn](https://twitter.com/@ktopenn) opened with a welcome and the agenda. Then [Romain Huet](https://twitter.com/@romainhuet) talked about the different ways people use Twitter. He had numbers on usage during the football World Cup, and examples like a bot that tweets as soon as a shark gets close to a beach. He also covered partnerships such as [Dataminr](http://www.dataminr.com/), whose system finds links between tweets to spot news and events before mainstream media picks them up.

Romain demoed Twitter's [streaming and media APIs](https://dev.twitter.com/docs/api/streaming) with [Node.js](http://nodejs.org) and a [Raspberry Pi](http://www.raspberrypi.org/). The live demo was his drone, [@twicopter](https://twitter.com/@twicopter), which takes off when someone tweets certain hashtags and words. Here it was "#TwitterDevUK takeoff". The drone also [replies to the person with its status](https://twitter.com/twicopter/status/488754315402956800), takes photos and posts them to Twitter. After the talk there was time to chat and put questions to the Twitter staff.

I finally got to ask Romain why Twitter doesn't build its own API SDKs. He said they get asked that a lot. They do want to, but there's no timeline yet because the team is busy, large as it is. For now they're leaving API users to rely on libraries built and maintained by other developers<sup>1</sup>. We also talked about a mailing list that would tell those developers about API changes so they can update their libraries. I think if Twitter wants more developers on its API, proper SDKs should be a priority.

The meetup lacked a clear focus, though, and the Twitter Dev team most of us hoped to meet wasn't really there. It was still engaging. Fewer people came than many expected, and Andrew Betts from FT Labs summed it up well:

<blockquote class="twitter-tweet" lang="en"><p><a href="https://twitter.com/hashtag/twitterdevuk?src=hash">#twitterdevuk</a> meetup at new twitter office in London. I think there are more FT employees here than Twitter staff.</p>&mdash; Andrew Betts (@triblondon) <a href="https://twitter.com/triblondon/statuses/488759388287795200">July 14, 2014</a></blockquote>

It was the first one, so I expect they'll improve it over time. Well done for now.

<footer>

1. Speaking of third party libraries, have a look at [Fetchwitter](http://git.io/fetchwitter) (PHP). Shameless self promotion.
2. Featured image by [Romain Huet](https://twitter.com/romainhuet/status/478456251983347712)

</footer>
