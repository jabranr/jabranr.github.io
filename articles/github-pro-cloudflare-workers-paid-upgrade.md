---
layout: post
title: 'GitHub Pro and Cloudflare Workers Paid: why I finally upgraded'
date: 2026-11-28 07:00:00
categories: articles
tags: [articles, GitHub, GitHub Actions, GitHub Pro, Cloudflare, Cloudflare Workers, AI, Automation]
excerpt: 'I used GitHub for 14 years and Cloudflare for 11 without paying either. Running AI agents on my side projects changed that.'
description: 'After more than a decade on free plans, AI agents and the checks they need pushed my side projects onto GitHub Pro and Cloudflare Workers Paid.'
comment: true
private: false
---

I joined GitHub on 10 August 2012 and Cloudflare in 2015, and until this month I'd never paid either of them a penny. GTA 6 came out before I upgraded.

I'm now on GitHub Pro and Cloudflare Workers Paid.

<img src="../../assets/images/github-joined-august-2012.jpg" alt="GitHub profile timeline showing Joined GitHub on August 10, 2012" />

### A decade on free tiers

Most of my side projects started as a way to learn something, or because something caught my interest. This site went the same way. It began as a [Jekyll site on GitHub Pages](/articles/finally-a-blog-and-folio/), moved to Eleventy, and now deploys to Cloudflare Pages.

I moved to Cloudflare when some projects needed a bit of server logic, which brought in Workers and the rest of the platform. I wrote about part of that setup in [waiting for a Cloudflare Pages deployment in GitHub Actions](/articles/github-pages-cloudflare-pages-deployment/).

I also like automating things, probably more than is healthy. I've used CircleCI, Travis CI and now GitHub Actions for everything from tests to [backing up a database with Git](/articles/automatic-database-backup-using-git-hosting/).

GitHub and Cloudflare both have generous free tiers. For one developer with a handful of side projects they covered everything, and I never hit a limit that made paying seem worth it.

### AI agents now do the routine work

I've handed most of the routine maintenance on my side projects to AI agents: keeping dependencies current, patching security issues and moving projects onto newer versions of their tooling. None of that needs my time any more.

I still need to trust what they ship. When an agent opens a pull request at 3am, I want enough checks behind it that what gets merged matches what I'd have written. In practice that means more GitHub Actions workflows: tests, linting, formatting, type checks, end-to-end runs and performance audits on every change.

A typical pull request on one of my projects now looks like this. Lint, build and functional tests are required checks, so the merge button stays disabled until they pass. [SecureCI](https://secure-ci.dev/?utm_source=jabran.me&utm_medium=blog&utm_campaign=github-pro-cloudflare-workers-paid-upgrade), a tool I built, checks the workflows themselves, Socket Security reports on dependencies, and Cloudflare Pages deploys a preview of the change.

<img src="../../assets/images/github-pull-request-required-checks.jpg" alt="GitHub pull request checks: required functional tests and lint-and-build, SecureCI, Socket Security and a Cloudflare Pages deployment" />

A few pull requests a week from me would be fine. Agents open them every day across several repositories, and the Actions minutes add up fast.

### Why GitHub Pro

On the free plan, private repositories get a monthly allowance of Actions minutes. With agents pushing changes and every change running the full set of checks, I started hitting it.

GitHub Pro raises the included minutes and adds protected branches and required reviews for private repositories, both useful when agents are opening the pull requests. It's a few dollars a month, which is less than my time would cost to trim the workflows down to fit the free limit.

### Why Cloudflare Workers Paid

The Cloudflare upgrade was about security. Small sites get attacked more and more, and even a personal project gets a steady stream of bots probing for weak spots. I've added extra protection in front of my projects, and some of it runs as Workers code on every request.

Across all my projects, Cloudflare served 3.03 million requests, 19.13 GB of bandwidth and almost a million visits over the last 30 days.

<img src="../../assets/images/cloudflare-30-day-requests-bandwidth-visits.jpg" alt="Cloudflare dashboard for the last 30 days: 3.03M requests, 19.13 GB bandwidth and 999.58k visits" />

That's about 100,000 requests a day on average, which is exactly the daily request cap on the free Workers plan. The free plan also limits CPU time per request, and protection code that runs on every request, bots included, eats into both. An average day already put me at the cap, so any spike would push me over. Workers Paid lifts those limits for a small monthly fee, so a burst of bot traffic can't take a project offline by using up the free allowance.

### Is the free tier still enough?

For most side projects, yes. If you write the code yourself and run a few checks per pull request, the free plans on GitHub and Cloudflare will probably last you years, as they did me.

Once agents are writing and shipping the code, the cost moves to the pipeline that checks it. For me that's two small subscriptions, which together cost less than a lunch out each month.
