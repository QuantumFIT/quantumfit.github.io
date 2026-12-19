---
permalink: /games/
layout: page
title: Games
description: "Browser games built around quantum mechanics by the |QuantumFIT⟩ research group."
comments: false
modified: 2026-12-19
breadcrumbs: true
---

<!--
  Same card device as pages/tools.md: .member-grid / .member-card /
  .member-info from the Team page, so the dark-mode rules in _sass/_dark.scss
  and the heading-link underline rule in _sass/_site.scss already cover these.

  Two kramdown constraints, both of which silently mangle the page if broken:
    - markdown="1" is required on the description div, otherwise the links
      inside render as literal [text](url).
    - every tag and every line of content must start at column 0. Indenting
      them makes kramdown swallow the closing </div>s into the preceding
      paragraph, which nests the cards inside each other.

  The screenshots are captures of the two games' own pages, taken at
  1280x740 and saved as WebP at 1120px wide (about 50 KB each). They are
  served from this repo, so unlike the links below they DO go through
  site.url and stay inside a preview build.

  The addresses are written out in full rather than built from site.url.
  Each game is its own GitHub Pages site that happens to be served under this
  domain, so {{ site.url }}/qta/ would become /preview/qta/ in a preview
  build and 404 there. Same reason the Tools page spells out quvis.
-->

<style>
  /* One card per row, as on the Tools page: each carries a paragraph rather
     than the name and tag a person's card holds. */
  .member-grid {
    grid-template-columns: 1fr;
  }

  /* .member-card is already `display: flex; gap: 1rem; align-items:
     flex-start` in _sass/_site.scss, so a screenshot placed before
     .member-info sits beside the text with no extra layout here. */
  .game-shot {
    flex: 0 0 42%;
    display: block;
    line-height: 0;
    border-radius: 10px;
    overflow: hidden;
  }

  /* The two screenshots are natural captures of different pages, so they are
     cropped to one shape here rather than trimmed by hand: without this the
     cards would sit at two different heights. */
  .game-shot img {
    display: block;
    width: 100%;
    height: auto;
    aspect-ratio: 16 / 10;
    object-fit: cover;
  }

  /* The theme's `#page article a` puts a dotted underline and bold on every
     content link, which on an image link draws a line under the picture. It
     is an ID rule, so this has to out-specify it rather than simply follow
     it; two classes after #page .entry-content does that. */
  #page .entry-content a.game-shot,
  #page .entry-content a.game-shot:hover {
    border-bottom: none;
  }

  /* Side by side needs room for both. Below that the picture goes above the
     text, full width. */
  @media (max-width: 700px) {
    .member-card {
      display: block;
    }

    .game-shot {
      margin-bottom: 1rem;
    }
  }
</style>

<div class="member-grid">
<div class="member-card">
<a class="game-shot" href="https://quantum.fit.vut.cz/quantum-arcade/">
<img src="{{ site.url }}/images/games/quantum-arcade.webp" width="1120" height="648" loading="lazy" decoding="async"
     alt="The Quantum Arcade front page: its title over cards for Quak-Man, Quetris and MineQueeper, each with a small diagram of its quantum twist.">
</a>
<div class="member-info">
<h4><a href="https://quantum.fit.vut.cz/quantum-arcade/">Quantum Arcade</a></h4>
<div class="member-description" markdown="1">
Classic arcade games rebuilt around quantum mechanics, with superposition,
phase flips, entanglement, measurement and tunneling each turned into a game
mechanic. Nine of them so far --- among others Pac-Man, Tetris, Minesweeper,
Breakout and 2048 --- where ghosts come in entangled pairs, falling pieces are
superposed over two shapes until they touch something, and the minefield's
numbers are expectation values.

Every game is a static page: no install, no build step, and nothing leaves the
browser. English and Czech. The
[source](https://github.com/QuantumFIT/quantum-arcade) is on GitHub.
</div>
</div>
</div>
<div class="member-card">
<a class="game-shot" href="https://quantum.fit.vut.cz/qta/">
<img src="{{ site.url }}/images/games/qta.webp" width="1120" height="648" loading="lazy" decoding="async"
     alt="The Quant Theft Auto title screen over the lit streets of its city, with the map and the controls listed below it.">
</a>
<div class="member-info">
<h4><a href="https://quantum.fit.vut.cz/qta/">Quant Theft Auto</a></h4>
<div class="member-description" markdown="1">
A top-down open-city crime sandbox where some of the rules come from quantum
mechanics: superposed cars, entangled swaps and uncertain cops. Two maps --- an
island, and inner Brno with its real streets and buildings --- played alone or
online with a friend.

It runs in the browser from two files, installs as an app and then works
offline, and every released version stays playable. The
[source](https://github.com/QuantumFIT/qta) is on GitHub.
</div>
</div>
</div>
</div>
