---
layout: post
title: Migrating from Sublime Text to Visual Studio Code
description: 'Why I moved from Sublime Text to Visual Studio Code, and how the welcome screen, interactive playground, themes and extensions helped me settle in.'
date: 2017-03-06 07:00:00
categories: articles
tags: ['articles', Workflow, Frontend tools, SublimeText, Sublime text, vscode, visual studio code]
excerpt: How I moved from Sublime Text to Visual Studio Code over a weekend, and what I set up.
permalink:
thumbnail:
comment: true
private: false
---

I'm a frontend web developer at [Rated People](https://ratedpeople.com) (RP). The team lets everyone use whatever tools they're comfortable with, so we all have different editors, and the company supports whatever setup we choose. When I joined in 2015 I got a [PHP/WebStorm](https://www.jetbrains.com/phpstorm/) license, but I hardly used it and stuck with [SublimeText](https://www.sublimetext.com/) because I knew it well. PHPStorm is a great IDE, to be clear.

I kept hearing good things about [Visual Studio Code](https://code.visualstudio.com/) (vscode), on Twitter and from our team lead, Simon Delaney. Last weekend I was learning some advanced HTML5 Canvas, so I tried vscode for it.

<img src="../../assets/images/vscode.png" />

I started on the Welcome screen, which has plenty to get you going.

"Interactive Playground" is the best place to start. It lets you try vscode's main features hands on.

"Interface Overview" comes next. It's an interactive tour of the editor's UI that shows you where the important options are.

"Keyboard Shortcuts Reference" gives you every shortcut as a printable PDF, which helps if you want to learn the vscode key bindings.

Coming from SublimeText or Atom, a lot will feel familiar, but some key bindings differ. For example, `CMD/Ctrl + I` expands the selection to the whole line instead of `CMD/Ctrl + L`. You don't have to relearn them, though. Search for "Import Keyboard Shortcuts" and install the extension for your old editor, whether that's SublimeText, Atom, PHPStorm, Emacs, Eclipse or vim.

<img src="../../assets/images/interface-overview.png" />
<img src="../../assets/images/interactive-playground.png" />

You can install a theme too. I went with my favourite, [Wesbos](https://twitter.com/wesbos)'s [Cobalt2 theme](https://marketplace.visualstudio.com/items?itemName=wesbos.theme-cobalt2). Most themes include code formatting and styling, and they're easy to configure.

I also work with PHP and Symfony a lot, so I added a couple of extensions for PHP formatting and debugging. In total I needed fewer than a dozen extensions to get everything working the way it did in SublimeText. Emmet, Git, the debugger, the terminal and the console all come built in, which is a lot less work than my [initial](https://gist.github.com/jabranr/ec6f20f7f50070710c15) [setup](https://gist.github.com/jabranr/383625c25b8c0c9b36383e0a4c49d6d5) for [SublimeText](https://gist.github.com/jabranr/5a7597531c297033db4e).

<img src="../../assets/images/themes.png" />
<img src="../../assets/images/extensions.png" />

What I like most so far:

- Built-in support for things like jumping to an object's definition. Some languages, PHP included, need extra configuration for this.
- A built-in debug console, terminal and version control
- It's very fast ⚡

I'll stick with it for now and give SublimeText a well earned break. If you want to try it, download it from the [Visual Studio website](https://code.visualstudio.com/).

Happy programming!
