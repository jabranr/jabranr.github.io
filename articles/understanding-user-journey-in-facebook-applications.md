---
layout: post
title: 'Understanding user journey in Facebook applications'
description: 'How Facebook sends users to canvas apps and page tab apps on desktop and mobile, explained through the app settings and a flow chart of the user journey.'
date: 2013-09-13 07:00:00
categories: articles
tags: ['articles', Facebook, Facebook API, Facebook App, Facebook Games, Graph API]
excerpt: 'Facebook apps are a good way to promote products and build a fan base. This post walks through what happens when someone opens a canvas app or a page tab app.'
comment: true
private: false
---

[Facebook applications](http://developers.facebook.com/) are a good way to promote products and build a fan base. They come in two types: canvas apps and page tab apps. You probably know canvas apps from Facebook games. A page tab app lives inside a [Facebook Page](https://www.facebook.com/pages/create/). Each type can do some things the other can't.

<img src="../../assets/images/facebook_app_basic_settings.jpg" alt="Facebook App Settings" />
<p class="help-block">Basic settings for a Facebook application</p>

In the app settings you set a destination for each version of your app, so people get a sensible experience whatever device they're on. The flow chart below shows how Facebook detects the device and sends the user to the right version.

<img src="../../assets/images/facebook_app_redirection_process.png" alt="User flow through Facebook App" />
<p class="help-block">Flow chart explaining process flow and user journey in Facebook applications</p>

Here's what happens when someone clicks a link to a made-up app, http://apps.facebook.com/afaketemporaryapp.

### Canvas app

On desktop, Facebook shows the app in an iframe inside the Facebook frame. On a phone or tablet it redirects to the app's mobile URL instead, outside Facebook. The mobile URL may or may not be the same as the desktop one.

### Page tab app

On desktop, users go to the page tab URL from the app settings. If that URL is wrong or incomplete they get a page not found error. If the settings are right but the app isn't installed on that page, they land on the page timeline. Phone and tablet users go to the mobile URL from the app settings, again outside Facebook.

Page tab apps can also tell whether the visitor has liked the page. Marketers use this a lot and call it a "fan gate".

Games and similar apps lean heavily on the [Graph API](https://developers.facebook.com/docs/reference/api/) to let connected users interact with each other. In the next part I'll cover the methods I've tried for improving the journey for people arriving on different devices.
