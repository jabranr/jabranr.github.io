---
layout: post
title: 'CSS pseudo elements'
description: 'Add bullet separators between navigation items with CSS ::after, and use :not(:last-child) so the last item never gets a pseudo element to hide.'
date: 2016-06-03 07:00:00
categories: articles
tags: ['articles', CSS, CSS3, pseudo elements]
excerpt: 'Two ways to drop the separator after the last nav item, and why :not is the cleaner one.'
permalink:
thumbnail:
comment: true
private: false
---

I was styling a site's navigation recently and needed a bullet between each item. The usual way to do that is with the `::after` or `::before` pseudo element, so that's what I reached for. The markup is a plain unordered list:

```html
<div class="site">
  <ul class="site__nav">
    <li class="site__nav-item">Home</li>
    <li class="site__nav-item">Foo</li>
    <li class="site__nav-item">Bar</li>
    <li class="site__nav-item">Baz</li>
  </ul>
</div>
```

And the CSS for it:

```css
.site__nav {
  list-style-type: none;
  margin: 0;
  padding: 0;
}
.site__nav-item {
  display: inline-block;
  position: relative;
  margin-left: 10px;
}
```

This adds a bullet after each item with `::after`:

```css
.site__nav-item::after {
  position: absolute;
  display: inline-block;
  content: '\2022';
  color: #ddd;
  line-height: inherit;
  margin-left: 10px;
}
```

That leaves a stray bullet after the last item, which looks odd. There are two common ways to get rid of it.

#### Hide it

```css
.site__nav-item:last-child::after {
  display: none;
}
```

#### Empty its content

```css
.site__nav-item:last-child::after {
  content: ' ';
}
```

Either way the pseudo element still exists. You've only hidden it or blanked it out. With the `:not` selector the browser never creates it for the last item, so there's nothing to hide:

```css
.site__nav-item:not(:last-child)::after {
  position: absolute;
  display: inline-block;
  content: '\2022';
  color: #ddd;
  line-height: inherit;
  margin-left: 10px;
}
```

I haven't tested whether it makes any difference to performance, but it reads better and I'd go with it.
