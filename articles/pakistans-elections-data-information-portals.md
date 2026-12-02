---
layout: post
title: 'Pakistan’s Elections Information Portals'
description: 'A look at the websites and maps built for the 2013 general elections in Pakistan, where they overlap or fall short, and a list of the resources I found.'
date: 2013-04-28 07:00:00
categories: articles
tags: ['articles', Constituency Maps, data mining, Elections, Google Maps, Information portals, Pakistan, Public data]
excerpt: 'With Pakistan’s general elections a few weeks away, people are building all kinds of tools around election data. More information is reaching the public than ever, but most of these portals are rebuilding the same thing.'
private: false
---

Pakistan's general elections are a few weeks away, and people are using technology around them in all sorts of new ways. More information and data is reaching the public than ever before. Most of these apps give a detailed overview, either as reports or as layers on a map. Below is one from [VoterMaps](https://votermaps.appspot.com/), and there's a [list of many more](#resources) at the end of this post.

<img src="../../assets/images/votermaps_pk_elections_2013.jpg" alt="Pakistan Elections Voter Map" />

The list grew quickly, and I started wondering why everyone was building their own system on much the same data. It duplicates effort without giving users anything extra. As a developer I think that's wasteful, and it makes things more confusing for users. After trying a few of them, I found they differed in a few ways:

- the kinds of area they map, such as constituencies or districts
- information that varies between them and is often out of date
- poor usability and accessibility

Anyone who can use the internet and a map could just go to the Election Commission of Pakistan (ECP) website, where the information is more current, more accurate and official. By that logic we wouldn't need any of these portals. That's not what I'm arguing, though. We need more initiatives like these, because they bring smart people together with different ways of tackling the problem.

What I want to look at is where the data in these portals comes from and how much of it there is, because that's what limits them, in ways that are easy to miss.

The data mostly comes from a handful of sources like the ECP. These portals need more official data to become richer and more useful. Because the data is limited:

- the portals can only show what official sources publish
- users don't contribute to them
- other developers can't contribute to them

I suspect that's why most developers who have an improvement in mind build their own version instead. Either they don't want to or can't contribute to an existing one, so they make something similar with one extra feature or slightly more precise information. The screenshot below is from [MyVote.pk](http://myvote.pk/), one of the portals with constituency maps based on the ECP's official maps.

<img src="../../assets/images/myvotepk_election_portal.jpg" alt="Pakistan Elections Voter Map" />

Even if these systems are only used at election time, this doesn't work in the long run. It also confuses users. They can't decide which one to actually use, so they visit, say how nice it is, and never come back.

My suggestion is to open these systems up and drop the proprietary limits. Let people contribute so the systems stay useful in the long term, and open the source code so developers can extend them. Users would trust them more and could settle on one standard system instead of being split across several.

How to get there is up to the developers building them.

NB: Each portal is different, so not all of this applies to every one.

Elections Information Resources [Updated: 09/05/2013]

- [Election Commission of Pakistan](http://ecp.gov.pk/)
- [2008 Election results map &#8211; BBC Urdu](http://www.bbc.co.uk/urdu/pakistan/2013/05/130502_pakistan_elections_2008_map.shtml)
- [Vote &#8211; Chalo.pk](http://www.chalo.pk/elections)
- [Pakistan Elections 2013 &#8211; Android Application/a><br />](https://play.google.com/store/apps/details?id=pakistan.elections2013)
- [Interactive Portal &ndash; PakVotes.com](http://pakvotes.com/)
- [Election Rigging Surveillance &ndash; JaagPakistan.pk](http://jaagpakistan.pk/)
- [Free and Fair Election Network (FAFEN)](http://ep.electionpakistan.org/election/observation_findings/map_grid)
- [Mobilink Elections &#8211; Android Application](http://mobilinkgsm.com/election)
- [Where is my ballot? (KPK &amp; Punjab atm.)](http://www.whereismyballot.com/)
- [Video: How to cast vote? (Urdu)](http://tinyurl.com/votepakistan)
- [Video: How to vote through postal ballot? (Urdu)](https://www.facebook.com/photo.php?v=10151909944112222)
- [Punjab Elections Monitoring – Android Application](https://play.google.com/store/apps/details?id=com.punjab.election.monitoring.system)
- [Constituencies Maps &amp; Information &ndash; MyVote.pk](http://www.myvote.pk/)
- [Code of conduct violation](http://ccv.pitb.gov.pk/home/report)
- [Voter Maps](https://votermaps.appspot.com/)
- [uElect Pakistan](http://www.uelect.org.pk/)
- [Google Politics &amp; Elections](http://www.google.com.pk/elections/ed/pk)
- [Dawn Pakistan Elections 2013](http://dawn.com/constituency-profile-party-position/)
- [Pak Elections](http://pakelection.org/election-constituencies/)
- [LokPunjab Elections Information Hub](http://lokpunjab.org/elections/Default.aspx)
- [Article: Express Tribune: The hunt for Karachi’s constituency map](http://blogs.tribune.com.pk/story/15312/the-hunt-for-karachi%E2%80%99s-constituency-map/)
