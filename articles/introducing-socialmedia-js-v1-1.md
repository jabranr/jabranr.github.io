---
layout: post
title: 'Introducing socialmedia.js v1.1'
description: 'socialmedia.js v1.1 is a small JavaScript library that sets up the Facebook SDK and its plugins in a web app with a few lines, instead of copied snippets.'
date: 2013-09-19 07:00:00
categories: articles
tags: ['articles', Facebook API, Facebook SDK, GitHub, Google Maps API, JavaScript, Socialmedia.js, Twitter API]
excerpt: 'Socialmedia.js is a small JavaScript library that sets up social media functions and plugins for you, so you stop copying SDK snippets into every page.'
comment: true
private: false
thumbnail: assets/images/socialmedia-js.png
---

If you work with the [Facebook API](https://developers.facebook.com/) a lot, you know how tedious it is to hunt down the right script for the [Facebook SDK](https://developers.facebook.com/docs/sdks/) every time you want an API function in your app. I ran into this when I started building [Facebook applications](http://jabran.me/understanding-user-journey-in-facebook-applications/) about six months ago.

Every file that uses the API needs the JavaScript snippet in its HTML, a channel file for cross-domain access, and the special div the SDK initialises into. Doing that over and over gets old, unless you have an MVC style app or your own templates to cut it down.

<img src="../../assets/images/socialmedia.js.jpg" alt="Socialmedia.js" />

So I wrote [socialmedia.js](https://github.com/jabranr/socialmedia.js#readme). It's a small JavaScript library that bundles what the Facebook SDK needs, and you add it to your HTML with a couple of script lines. It works with Facebook's built-in plugins like the [Like button](http://jabran.me/introducing-socialmedia-js-v1-1/https//developers.facebook.com/docs/reference/plugins/like/), [Comments Box](https://developers.facebook.com/docs/reference/plugins/comments/) and [Follow Button](https://developers.facebook.com/docs/reference/plugins/follow/), and with functions like [Share](https://developers.facebook.com/docs/plugins/share/) and [Invite](https://developers.facebook.com/docs/reference/dialogs/requests/).

It can also send a tweet. I built it for myself with only the bits I needed and have used it for over six months. Next I want to add setup for the [Twitter API](https://dev.twitter.com/) and the [Google Plus API](https://developers.google.com/+/api/).

It's open source under the [MIT license](http://opensource.org/licenses/MIT). The current stable version, 1.1, has [docs](https://github.com/jabranr/socialmedia.js#readme) and [examples](http://jabran.me/sandbox/socialmediadotjs/), and you can [download it from GitHub](https://github.com/jabranr/socialmedia.js/archive/1.1.zip).

Comments and feedback are welcome.
