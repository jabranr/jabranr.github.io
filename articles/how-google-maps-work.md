---
layout: post
title: 'Everything you need to know on how Google Maps work?'
description: 'How Google Maps and Google Earth get satellite imagery, Street View, traffic and map data, and why the satellite images you see on them are not live.'
date: 2014-06-20 08:00:00
categories: articles
tags: ['articles', Google, Maps, StreetView, Earth, Live satellite images]
excerpt: 'How Google Maps, Google Earth, Street View and Map Maker get their imagery and data, and why none of it is live.'
permalink:
thumbnail: assets/images/google-maps-logo.jpg
comment: true
private: false
---

Probably not the way you think. A few years ago I amazed my father by showing him satellite images of our home on [Google Maps](https://maps.google.com). His first question was whether they were live, showing the place as it is right now. They weren't, of course, and I explained how it works. Most people who use these products wonder the same thing, and plenty fill in the answer themselves because there isn't much explanation out there.

This post is based on my 5+ years with Google's mapping products and covers the main points of how they work. I'm writing it now because of the recent [terrorist attack at Karachi airport](http://www.bbc.co.uk/news/world-asia-27758032), after which some people shared [screenshots of satellite images from Google Maps](https://twitter.com/jabranr/status/475750198036402176) as if they were live. First, what Google Maps and Google Earth are.

### Google Maps and Google Earth

Google Maps is a free web service for geographic information that works on lots of devices. The most interesting parts are its static true colour satellite images of [Earth](http://google.com/maps), the [Moon](http://google.com/moon), the [Sky](http://google.com/sky) and [Mars](http://google.com/mars), and the interactive 360&deg; panoramas of Earth ([StreetView](http://google.com/maps/views)). There's a [mobile version](https://www.google.com/mobile/maps/), and an installable program called [Google Earth](http://earth.google.com). Then there's [Google Map Maker](http://mapmaker.google.com), where anyone can sign up to add or update map data. All of these are connected in one way or another.

### How does Google get satellite images?

Mostly, Google doesn't take them. Partners who own commercial satellites do. Well known providers include [DigitalGlobe](http://digitalglobe.com), GeoEye (now part of DigitalGlobe) and [NASA](http://earthobservatory.nasa.gov). The list is long, and every image is credited in the copyright notice at the bottom right of Google Maps.

The images are taken now and then, analysed, processed and added to the products. The conditions that matter probably include:

- bright sun light
- no clouds
- no long shadows
- less traffic on roads
- less human activity on streets
- less air traffic activity

and so on. You'll notice, for example, that Street View images are mostly taken at weekends or at quiet times of day, which is why most businesses look shut. _hint_

> There are no live satellite images in Google's mapping products. Not yet, anyway.

There's no fixed schedule either. Satellites take pictures all the time, but not all of them are usable. Depending on the place, the imagery on Google's products can be anything from a week to 6 or 7 years old.

When Google updates its imagery, it posts about it on the [Google LatLong Blog](http://google-latlong.blogspot.com). It also publishes a [Google Earth file](http://mw1.google.com/mw-earth-vectordb/Imagery_Updates/imagery_updates.kml) that marks every place with new imagery with a red rectangle<sup>1</sup>. New imagery usually shows up in Google Earth first, then reaches Google Maps, Google Maps Mobile and Google Map Maker.

### How is Google Earth different?

Google Earth is an extended, installable version of Google Maps that you can only view in satellite or hybrid mode. It has layers from various sources, including Google and a [community layer](https://productforums.google.com/forum/#!forum/gec) anyone can publish to. Unlike contributions to Google Map Maker (more on that below), community layer contributions don't become part of the data in Google's mapping products. You can also create your own layers, maps and tours.

### What is Google Street View?

Street View is street level 360&deg; panoramas stitched together. Google captures them with [cars, trekkers, trolleys, snowmobiles and trikes](http://www.google.co.uk/intl/en-GB/maps/about/behind-the-scenes/streetview/#devices). It started on streets, hence the name, but now goes [under the ocean](https://www.google.com/maps/views/streetview/oceans), [inside museums and historic landmarks](https://www.google.com/maps/views/streetview/art-project), up ski slopes and more.

You can also [make your own Street View with a camera](http://google-latlong.blogspot.com/2013/12/create-your-own-street-view.html?m=1) and submit it to the [Google Maps Views](https://google.com/maps/views) gallery. From there it eventually appears on Google Maps as part of the [Street View coverage layer](http://www.google.co.uk/intl/en-GB/maps/about/behind-the-scenes/streetview/#where).

### How does Google Maps get traffic information?

Live traffic is probably one of the most useful features. The data comes through [Google Transit](http://maps.google.co.uk/intl/en/landing/transit/), a separate product, and is supplied by third parties, mostly local transport agencies and government departments that send it to Google in set formats. Like Street View, it's only available in some countries.

### Where does the map data come from?

Google has a long list of data providers in each country, including local government departments and companies like Yellow Pages. In some parts of the world, though, that data was very hard to get, especially in countries that restrict what public data they release.

From 2008 Google started sourcing data for those places through Google Map Maker, a web based mapping platform where registered users can add, edit and sometimes remove data. Other contributors review every change, and contributors gain or lose trust depending on the quality of their edits.

Places like that saw a huge amount of input. All the data you see for [Pakistan on Google Maps](https://maps.google.com?q=Pakistan) today came from [individuals contributing on Google Map Maker](http://j.mp/pk-mappers), and there are [many more examples](http://google-latlong.blogspot.com) like Pakistan.

Map data flows the opposite way to satellite imagery. Reviewed and approved data from Google Map Maker goes to Google Maps, then Google Maps Mobile, and reaches Google Earth last.

> [Google Business](https://www.google.com/business/) (previously Places) and [Panoramio](http://www.panoramio.com/) are also connected to Google Maps, less directly.

### Live imagery is coming <sup>3</sup>

[Google recently bought Skybox](http://www.fastcompany.com/3023325/fast-feed/proof-that-cheaper-satellites-still-can-take-incredibly-detailed-photos-of-earth), a company that wants to make HD live satellite footage publicly available. Judging by [these satellite images and HD videos](http://www.firstimagery.skybox.com/) from its SkySat-1 satellite, live imagery isn't far off. Here's the Burj Khalifa in Dubai in one of them:

<iframe title="SkySat-1 satellite footage of Burj Khalifa, Dubai" src="//player.vimeo.com/video/92251790?title=0&amp;byline=0&amp;portrait=0" width="100%" height="432" frameborder="0" webkitallowfullscreen mozallowfullscreen allowfullscreen></iframe>

If you think I've missed something, ask in the comments and I'll try to answer.

Enjoy this beautiful universe!

<footer>

1. The last imagery update in that file was on 27 February 2014. Google doesn't seem to have updated the file since, although imagery has changed in various places.
2. Google Maps logo copyright Google Inc. All products mentioned here are registered trademarks of Google. This post doesn't represent Google's views or have its endorsement.
3. Updated 13th July 2014

</footer>
