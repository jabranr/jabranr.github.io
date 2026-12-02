---
layout: post
title: Test your geo skills with Guess Where? app
description: 'Guess Where? is a map quiz I built with the Google Maps API: name the unmarked capital city for a region or the whole world. Here is how it was built.'
date: 2015-09-07 8:00:00
categories: articles
tags: ['articles', Google Maps, Mapping, Geography, Quiz, Education, World Capitals]
excerpt: 'Guess Where? shows you an unmarked map of a capital city and asks you to pick its name. Play a single region or the whole world.'
permalink:
thumbnail: assets/images/guess_where_quiz_app.png
comment: true
private: false
---

A week ago I came across a [geo quiz in the Telegraph](http://www.telegraph.co.uk/travel/citybreaks/11825481/Quiz-Can-you-identify-these-cities.html). It shows 15 static, unmarked maps of well known capitals and asks you to name each one. I love maps and still only got 6 out of 15. I'm blaming it on playing straight after I woke up.

My first thought was that a live, interactive version would be great. My second was that I could build it. So I did: [http://jabran.me/guess-where/](http://jabran.me/guess-where/). Give it a go.

### How it's built

The app uses:

- Google Maps API for the maps
- JavaScript for the game logic and interactions
- jQuery for DOM manipulation
- Bootstrap for styling
- FontAwesome for icons

For development, deployment and maintenance I added:

- Git for version control
- GitHub for hosting and collaboration
- Sass to customise Bootstrap and write my own CSS
- Bower to manage frontend packages
- Grunt and npm for the build and deployment workflow

That's a long list for a one page app and probably overkill, but it's the setup I use by default for anything like this.

### Contributing

The code is open source under the MIT license and [on GitHub](https://github.com/jabranr/guess-where/), so you can fork it, contribute or just read it. You'll need these installed:

- Node
- Sass
- Grunt
- Bower

Clone the repository with `git clone https://github.com/jabranr/guess-where.git`. Run `grunt` while developing and `grunt build` for a production build. If you send a fix or a feature, please don't include a production build. Open a pull request with just the development changes.

Happy guessing!
