---
layout: post
title: 'Roads alignment in Google Map Maker with help of Google Earth imagery'
description: 'How I realigned a road near Bhratian village in Azad Kashmir in Google Map Maker using newer Google Earth imagery, then travelled the route to see it.'
date: 2013-10-05 07:00:00
categories: articles
tags: ['articles', Azad Kashmir, Banjosa Lake, Bhratian, Google Earth, Google Map Maker, Google Maps, Rawalakot]
excerpt: 'I fixed a road on Google Maps using newer Google Earth imagery, then drove it myself. It felt great.'
comment: true
private: false
---

In March 2013 I was planning a surprise trip to [Rawalakot, Azad Kashmir](http://goo.gl/q860XN) for the missus. As usual I looked up the area and the way there on Google Maps and Google Earth. In my spare time I also started adding things to the map that would help me, and anyone else using it: places for visitors, points of interest, and fixes to the alignment of existing roads. One of the places I added was the beautiful [Banjosa Lake](http://en.wikipedia.org/wiki/Banjosa_Lake).

While aligning roads, I found a stretch near [Bhratian village](http://goo.gl/CmWf2u) that had a new route. On the satellite imagery in [Google Map Maker](http://mapmaker.google.com/) and Maps at the time, the new route was hard to make out under the trees.

<img src="../../assets/images/bhratian-road-correction.jpg" alt="Bhratian Road Correction" />
<p class="help-block">Screenshot from Google Earth showing the old road path</p>

So I used the old trick of aligning the road against Google Earth, which had newer imagery than Google Maps or Google Map Maker. In my experience, new imagery reaches Google's products in this order:

Google Earth -> Google Maps -> Google Maps Mobile / Google Map Maker

That's from years of watching, not anything official, so don't take it as gospel. It's why most of us mappers go to Google Earth for the latest imagery of an area. The funny part is that map data flows the other way. It goes from Google Map Maker to Google Maps and Google Maps Mobile, and reaches Google Earth last. Again, that's only what I've seen, though it's been that way since I started mapping on the platform.

In Google Earth, first draw the correct route with the built-in path tool. It works much like drawing a road in Google Map Maker.

<img src="../../assets/images/google-earth-road-drawing.jpg" alt="Google Earth Road Drawing" />
<p class="help-block">Segmented demonstration of road drawing in Google Earth</p>

Next, get the path into Google Map Maker. Export it as a KML/KMZ file, as in the screenshot below, then import that into Google Maps "My Maps". From there you can use it as an overlay in Google Map Maker. Copy the KML link URL of the imported map.

<img src="../../assets/images/save-kml-to-google-maps-mymaps.jpg" alt="Saving KML To Google Maps" />
<p class="help-block">Segmented demonstration of saving the KML/KMZ and importing to Google Maps My Maps</p>

In Google Map Maker, choose the option to add a new overlay. Paste the URL into the first field of the popup and select "Add". The overlay appears on the map, centred automatically, and you can draw over it. I was correcting an existing road, so I edited it and moved its nodes (intersections) to match the overlay. Then I removed the overlay and saved the road with a comment explaining the change. Only when I visited did I find out the old stretch had been cut off by a big landslide, and the new section was built to replace it.

I also made a screencast of the whole thing, which goes into more detail than this post. Enjoy mapping!

### Part I

<iframe title="Part 1 – How to update incorrectly mapped roads with Google Earth &amp; Google Map Maker" width="100%" height="422" src="//www.youtube.com/embed/acVkysspN6o?rel=0&#038;autohide=1&#038;modestbranding=1&#038;showinfo=0" frameborder="0" allowfullscreen></iframe>

### Part II

<iframe title="Part 2 – How to update incorrectly mapped roads with Google Earth &amp; Google Map Maker" width="100%" height="422" src="//www.youtube.com/embed/iz7dvp-NtJM?rel=0&#038;autohide=1&#038;modestbranding=1&#038;showinfo=0" frameborder="0" allowfullscreen></iframe>
