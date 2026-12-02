---
layout: post
title: 'Fetch tweets with Twitter API v1.1'
description: 'Fetch tweets from Twitter API v1.1 in PHP with application-only OAuth: create an app, exchange its credentials for a bearer token, then request the feed.'
date: 2013-10-09 07:00:00
categories: articles
tags: ['articles', 'Tweets, Twitter API, Twitter API v1.1, PHP']
excerpt: 'A PHP wrapper for the Twitter API v1.1, which, unlike the previous version, needs OAuth on every endpoint.'
comment: true
private: false
---

> There's a better version of this library called <a href="http://j.mp/fetchwitter" title="Fetchwitter">Fetchwitter</a>

If you follow me on Twitter you may have seen me [ranting about bugs](https://twitter.com/jabranr/statuses/354288195694886912) in the Twitter API v1.1 docs.

<blockquote class="twitter-tweet" data-cards="hidden" lang="en"><p>The worse documentation of <a href="https://twitter.com/search?q=%23twitterapi&amp;src=hash">#twitterapi</a> 1.1 suggests make use of <a href="https://twitter.com/anywhere">@anywhere</a> that actually deprecated on March 5th! <a href="https://t.co/WZ9aRfqlRD">https://t.co/WZ9aRfqlRD</a></p>&mdash; Jabran Rafique (@jabranr) <a href="https://twitter.com/jabranr/statuses/354288195694886912">July 8, 2013</a></blockquote>
<script async src="//platform.twitter.com/widgets.js" charset="utf-8"></script>

With version 1.1, Twitter made OAuth mandatory for every request to its API. Data that used to be public now sat behind a complicated authorisation flow, and [most developers weren't happy about it](https://dev.twitter.com/discussions/rest-api-v11).

I put it off for a few months before accepting I'd have to deal with it eventually. The threads on the [Twitter developer forums](https://dev.twitter.com/discussions/) and [Stack Overflow](http://stackoverflow.com/questions/tagged/twitter) didn't help, so I went to the official docs, and those did.

The API has [two authentication models](https://dev.twitter.com/docs/auth): user authentication and application-only authentication. With user authentication the user authorises your app before it can call the API. With application-only authentication the app makes requests on its own behalf, with some limits on what it can do.

Either way, you exchange your credentials for an `access token` and use that to call the v1.1 endpoints. Here's the flow.

### Step 1: Create an application

Sign in at [https://dev.twitter.com/apps](https://dev.twitter.com/apps) and create a new application. Fill in the required fields and Twitter generates your credentials. You only need the consumer key and consumer secret.

### Step 2: Exchange credentials for an access token

Make a POST request to the API's OAuth endpoint to swap those credentials for an `access token`. This request needs Authorization headers, and the response contains an app level bearer `access token`. Save or cache it so you don't request a new one every time.

### Step 3: Request the feed

With the `access token` you can call the API endpoints and get data back. These requests need Authorization headers too.

Tweets come back as plain text, so links, hashtags and mentions aren't linked. A regex match and replace fixes that, and the example has one as the <del>`text2html()`</del> `text2tweet()` function. The [full source is on GitHub](https://github.com/jabranr/twitter-api-v1.1).
