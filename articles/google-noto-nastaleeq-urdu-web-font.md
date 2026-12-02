---
layout: post
title: 'Quick overview of Google Noto Nastaleeq Urdu web font'
description: 'A first look at the Noto Nastaleeq Urdu draft in Google Fonts Early Access: using it as a desktop font and a web font, its issues and the alternatives.'
date: 2014-11-11 08:00:00
categories: articles
tags: ['articles', Urdu, Typeface, Type, Font, Webfont, Google]
excerpt: 'Google Web Fonts Early Access has released an experimental draft of Noto Nastaleeq, the first Urdu Nastaleeq font in its library.'
permalink:
thumbnail: assets/images/google-noto-nastaleeq-draft.jpg
comment: true
private: false
---

Google Web Fonts Early Access today [released an experimental draft of the Noto Nastaleeq](http://googledevelopers.blogspot.com.au/2014/11/i-can-get-another-if-i-break-it.html?utm_campaign=noto-urdu-1114&utm_source=jabran.me) (NN) typeface. It's the first Urdu Nastaleeq font in Google's web font library.

### As a desktop font

You can [download it as a single TrueType font](http://www.google.com/get/noto/) (TTF) file in a ZIP. The file is surprisingly small, about 289KB, though this is an experimental release and it may grow with later updates. Install it and you can use it in your desktop apps, and read websites that list it in their `font-family`.

### As a web font

If you run a website in Urdu and want Nastaleeq as the default `font-family`, the details are on the [Google Web Fonts Early Access](http://www.google.com/fonts/earlyaccess?utm_campaign=noto-urdu-1114&utm_source=jabran.me) page. Copy the CSS from there, or use this:

```html
<link rel="stylesheet" href="//fonts.googleapis.com/earlyaccess/notonastaliqurdudraft.css" />
```

Or import it in your CSS:

```css
@import url(http://fonts.googleapis.com/earlyaccess/notonastaliqurdudraft.css);
```

Then add Noto Nastaleeq to your `font-family`:

```html
body { font-family: 'Noto Nastaliq Urdu Draft', serif; }
```

### Reliability and issues

It's an experimental release, so I wouldn't rely on it fully yet:

1. Character kerning, mapping and rendering still have serious problems.
2. It may be missing glyphs that some Urdu words need.

Google engineer Behdad Esfahbod [tried out Noto Nastaleeq Urdu](http://behdad.org/urdu/) and worked around some of the known issues with CSS. Even with his fixes, the character mapping and kerning problems remain, as the screenshot below shows.

<img src="../../assets/images/noto-nastaleeq-character-mapping-gone-bonkers.png" alt="Example from Noto Nastaleeq Urdu Draft" />
<p class="help-block">Messed up character mapping and rendering with Noto Nastaleeq</p>

The [Noto project](https://code.google.com/p/noto/) is on Google Code, and the [known issues with Noto Nastaleeq](https://code.google.com/p/noto/issues/list?can=1&q=Noto+Nastaliq&colspec=ID+Type+Status+Priority+Milestone+Owner+Summary&cells=tiles) are in its issue tracker. If you're testing the release, you can [file a new issue](https://code.google.com/p/noto/issues/entry) there.

### Alternatives

On the desktop there are good Naskh and Nastaleeq fonts for Urdu, but on the web the support is still poor, especially for Nastaleeq. If you want something more complete for the web, with a mix of Naskh and Nastaleeq, there are a few existing projects to try.

The best known come from the [Center for Language Engineering](http://www.cle.org.pk) (CLE), formerly the Center for Research in Urdu Language Processing (CRULP). They have [several fonts](http://www.cle.org.pk/software/localization.htm) in both Naskh and Nastaleeq under public licenses, but only [Nafees Pakistani Web Naskh](http://www.cle.org.pk/software/localization/Fonts/nafeesPakistaniWebNaskh.html) is optimised for the web. [Taj Nastaleeq by Alqlm](http://taj.alqlm.org/) is another thorough Nastaleeq font, under a public license but for desktop only. The team is reportedly working on a web version.

If you just want to read and write Urdu (Naskh or Nastaleeq) on the web from your PC, try M Bilal's [Pak Urdu Installer](http://www.mbilalm.com/blog/pak-urdu-installer-en/). It sets up your PC for Urdu in a few steps.

### Conclusion

Noto Nastaleeq Urdu is a big step for Urdu on the web, and I'm looking forward to more updates from Google and a complete release.

PS. Don't take the TTF file to the Font Squirrel web font generator. It will refuse to convert it because Monotype has blacklisted the font. Duh!
