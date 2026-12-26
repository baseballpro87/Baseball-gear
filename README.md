<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>baseball-gear</title>
  <meta name="description" content="Plain-language baseball gear guides for youth and travel players: bats, gloves, cleats, helmets, and tournament packing.">
  <link rel="icon" href="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA2NCA2NCI+CiAgPHJlY3Qgd2lkdGg9IjY0IiBoZWlnaHQ9IjY0IiByeD0iMTQiIGZpbGw9IiMxYzRhMzgiLz4KICA8Y2lyY2xlIGN4PSIzMiIgY3k9IjMyIiByPSIxOCIgZmlsbD0iI2Y3ZjFlNiIvPgogIDxwYXRoIGQ9Ik0yMCAyMGM2IDYgNiAxOCAwIDI0TTQ0IDIwYy02IDYtNiAxOCAwIDI0IiBmaWxsPSJub25lIiBzdHJva2U9IiM5ZTJiMjUiIHN0cm9rZS13aWR0aD0iMi40IiBzdHJva2UtbGluZWNhcD0icm91bmQiLz4KPC9zdmc+">
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Oswald:wght@500;600&family=Source+Sans+3:wght@400;600;700&display=swap" rel="stylesheet">
  <style>
:root {
  --paper: #eef5fb;
  --paper-2: #d9e6f2;
  --card: #ffffff;
  --ink: #142033;
  --muted: #4d5d70;
  --field: #1c3f6e;
  --field-deep: #0b1f3a;
  --clay: #1c3f6e;
  --clay-deep: #122844;
  --stitch: #c9a227;
  --line: #d5e1ec;
  --good: #1c3f6e;
  --warn: #8a5a12;
  --gold: #c9a227;
  --shadow: 0 10px 30px rgba(12, 36, 58, 0.08);
  --shadow-hover: 0 16px 36px rgba(12, 36, 58, 0.14);
  --radius: 20px;
  --max: 1120px;
}

* { box-sizing: border-box; }
html { scroll-behavior: smooth; }
body {
  margin: 0;
  color: var(--ink);
  background:
    radial-gradient(circle at 50% -10%, rgba(255, 255, 255, 0.92), transparent 42%),
    linear-gradient(180deg, #d9e4f2 0%, #eef3f9 280px, #f7f9fc 100%);
  font-family: "Source Sans 3", "Segoe UI", sans-serif;
  line-height: 1.65;
}
:focus-visible {
  outline: 3px solid var(--gold);
  outline-offset: 3px;
}
img, svg { max-width: 100%; }
a { color: var(--field); }
a:hover { color: var(--clay-deep); }
a.brand,
a.brand:hover,
a.brand:visited { color: #f7fbff; }
a.btn-primary,
a.btn-primary:hover,
a.btn-primary:visited { color: white; }
a.btn-ghost:hover { color: white; }

.skip {
  position: absolute;
  left: -999px;
  top: 0;
}
.skip:focus {
  left: 12px;
  top: 12px;
  z-index: 20;
  background: white;
  padding: 8px 12px;
}

.site-header {
  position: sticky;
  top: 0;
  z-index: 10;
  background: #0b1f3a;
  color: #f7fbff;
  border-bottom: 3px solid var(--gold);
  box-shadow: 0 2px 0 #f3e2b3, 0 10px 24px rgba(11, 31, 58, 0.18);
}
.header-inner, .wrap, .footer-inner {
  width: min(var(--max), calc(100% - 32px));
  margin: 0 auto;
}
.header-inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  min-height: 78px;
}
.brand {
  display: flex;
  align-items: center;
  gap: 12px;
  color: inherit;
  text-decoration: none;
}
.brand-mark {
  width: 38px;
  height: 38px;
  border-radius: 50%;
  background: #f7fbff;
  position: relative;
  flex: none;
  box-shadow: 0 0 0 2px var(--gold);
}
.brand-mark::before,
.brand-mark::after {
  content: "";
  position: absolute;
  top: 8px;
  width: 10px;
  height: 22px;
  border: 2px solid var(--stitch);
  border-top-color: transparent;
  border-bottom-color: transparent;
}
.brand-mark::before { left: 7px; border-right: 0; border-radius: 10px 0 0 10px; }
.brand-mark::after { right: 7px; border-left: 0; border-radius: 0 10px 10px 0; }
.brand strong {
  display: block;
  font-family: Oswald, sans-serif;
  letter-spacing: 0.04em;
  font-size: 1.12rem;
  font-weight: 600;
  line-height: 1.15;
  max-width: 16rem;
}
.brand span {
  display: block;
  color: #d5deea;
  font-size: 0.82rem;
}

.nav-toggle {
  display: none;
  background: transparent;
  color: inherit;
  border: 1px solid rgba(247, 251, 255, 0.4);
  border-radius: 999px;
  padding: 8px 12px;
  font: inherit;
}
.nav {
  display: flex;
  flex-wrap: wrap;
  gap: 4px;
  justify-content: flex-end;
}
.nav a {
  color: #f7fbff;
  text-decoration: none;
  font-size: 0.92rem;
  font-weight: 600;
  padding: 7px 10px;
  border-radius: 999px;
}
.nav a[aria-current="page"],
.nav a:hover {
  color: #0b1f3a;
  background: #f0d48a;
}

.hero {
  position: relative;
  padding: 108px 0 32px;
}
.year-mark {
  position: absolute;
  top: 14px;
  left: 0;
  width: min(58%, 620px);
  margin: 0;
  z-index: 0;
  pointer-events: none;
  user-select: none;
  text-align: center;
  font-family: Oswald, sans-serif;
  font-weight: 600;
  font-size: clamp(5.4rem, 11vw, 8.6rem);
  letter-spacing: 0.08em;
  line-height: 0.9;
  color: rgba(28, 63, 110, 0.13);
}
.hero-grid, .split, .cards, .stamp-grid, .footer-grid {
  display: grid;
  gap: 20px;
}
.hero-grid { position: relative; z-index: 1; grid-template-columns: 1.2fr 0.8fr; align-items: center; }
.kicker {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  margin: 0 0 12px;
  color: var(--clay-deep);
  font-weight: 700;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  font-size: 0.74rem;
}
.kicker::before {
  content: "";
  width: 18px;
  height: 2px;
  background: var(--gold);
}
h1, h2, h3 {
  font-family: Oswald, sans-serif;
  letter-spacing: 0.015em;
  line-height: 1.12;
  margin: 0 0 12px;
  font-weight: 600;
}
h1 { font-size: clamp(2.35rem, 4.6vw, 3.8rem); line-height: 1.18; }
h2 { font-size: clamp(1.65rem, 2.8vw, 2.15rem); }
h3 { font-size: 1.28rem; }
.lede { font-size: 1.12rem; color: #314056; max-width: 40rem; }
.actions { display: flex; flex-wrap: wrap; gap: 12px; margin-top: 22px; }
.btn, button.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-height: 48px;
  padding: 0 20px;
  border-radius: 999px;
  border: 0;
  text-decoration: none;
  font: inherit;
  font-weight: 700;
  cursor: pointer;
  transition: background 0.15s ease, color 0.15s ease, box-shadow 0.15s ease, transform 0.15s ease;
}
.btn-primary {
  background: var(--clay);
  color: white;
  box-shadow: 0 8px 18px rgba(28, 63, 110, 0.22);
}
.btn-primary:hover { background: var(--clay-deep); color: white; }
.btn-secondary { background: var(--field); color: white; }
.btn-secondary:hover { background: var(--field-deep); color: white; }
.btn-ghost {
  background: rgba(255, 255, 255, 0.86);
  color: var(--field);
  border: 2px solid var(--field);
}
.btn-ghost:hover {
  background: var(--field);
  color: white;
}

.diamond-card, .card, .panel, .tool, .note, table {
  background: var(--card);
  border: 1px solid var(--line);
  border-radius: var(--radius);
  box-shadow: var(--shadow);
}
.diamond-card {
  padding: 26px;
  border-top: 4px solid var(--clay);
}
.diamond-card ol {
  list-style: none;
  padding: 0;
  margin: 0;
  counter-reset: check;
}
.diamond-card li {
  counter-increment: check;
  display: grid;
  grid-template-columns: 28px 1fr;
  gap: 10px;
  align-items: start;
  margin: 0.55rem 0;
}
.diamond-card li::before {
  content: counter(check);
  width: 28px;
  height: 28px;
  border-radius: 50%;
  display: grid;
  place-items: center;
  background: #f4f7fb;
  color: var(--field);
  border: 1px solid #d5e0ee;
  font-weight: 700;
  font-size: 0.85rem;
}
.diamond-stage {
  height: 230px;
  display: grid;
  place-items: center;
  margin: 4px 0 8px;
}
.diamond {
  width: 148px;
  height: 148px;
  position: relative;
  transform: rotate(45deg);
  background:
    linear-gradient(135deg, #2a5488, #1c3f6e);
  border: 8px solid #c9a227;
  border-radius: 18px;
  box-shadow: 0 0 0 3px var(--gold);
}
.base {
  position: absolute;
  width: 18px;
  height: 18px;
  background: #f7fbff;
  border-radius: 3px;
}
.base.home { bottom: 16px; left: 16px; }
.base.first { bottom: 16px; right: 16px; }
.base.second { top: 16px; right: 16px; }
.base.third { top: 16px; left: 16px; }
.mound {
  position: absolute;
  inset: 50% auto auto 50%;
  width: 28px;
  height: 28px;
  margin: -14px 0 0 -14px;
  border-radius: 50%;
  background: #f4f8fc;
  box-shadow: 0 0 0 3px rgba(255, 255, 255, 0.35);
}

.section { padding: 22px 0 48px; }
.cards { grid-template-columns: repeat(3, 1fr); }
.card {
  padding: 24px;
  display: flex;
  flex-direction: column;
  min-height: 100%;
  transition: transform 0.15s ease, box-shadow 0.15s ease, border-color 0.15s ease;
}
.card:hover {
  transform: translateY(-3px);
  box-shadow: var(--shadow-hover);
  border-color: #c9d6e6;
}
.card-icon {
  width: 44px;
  height: 44px;
  border-radius: 14px;
  display: grid;
  place-items: center;
  margin-bottom: 14px;
  background: #f4f7fb;
  color: var(--field);
  border: 1px solid #d5e0ee;
}
.card-icon svg { width: 24px; height: 24px; }
.card p, .panel p, .note p { color: #314056; }
.card a {
  font-weight: 700;
  text-decoration: none;
  margin-top: auto;
  padding-top: 8px;
}
.card a::after { content: " →"; }

.page-hero { padding: 42px 0 10px; }
.page-hero p { max-width: 46rem; color: #314056; }

.panel, .tool, .note { padding: 24px; margin: 18px 0; }
.panel { border-top: 3px solid #e7eef6; }
.tool { border-top: 3px solid var(--gold); }
.note {
  background: #fffaf0;
  border-color: #ead9b0;
  border-left: 4px solid var(--gold);
}
.note strong { color: var(--warn); }

.split { grid-template-columns: 1fr 1fr; }
.stamp-grid { grid-template-columns: repeat(3, 1fr); }
.stamp {
  padding: 18px;
  border-radius: 16px;
  background: #f7f9fc;
  border: 1px solid #d5e0ee;
}
.stamp b {
  display: inline-block;
  margin-bottom: 8px;
  padding: 4px 8px;
  border-radius: 999px;
  background: var(--field);
  color: white;
  font-size: 0.82rem;
}

table {
  width: 100%;
  border-collapse: collapse;
  overflow: hidden;
  margin: 16px 0 8px;
}
th, td {
  text-align: left;
  padding: 12px 14px;
  border-bottom: 1px solid var(--line);
  vertical-align: top;
}
th {
  background: #e7eef6;
  font-size: 0.86rem;
  letter-spacing: 0.04em;
  text-transform: uppercase;
}
tbody tr:nth-child(even) td { background: #f8fbfd; }
tr:last-child td { border-bottom: 0; }

ul.clean, ol.clean { padding-left: 1.2rem; }
ul.clean li, ol.clean li { margin: 0.35rem 0; }

.tool label, .tool legend {
  display: block;
  font-weight: 700;
  margin-bottom: 6px;
}
.tool .fields {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 14px;
}
.tool select, .tool input[type="number"] {
  width: 100%;
  min-height: 46px;
  border: 1px solid #c5d5e4;
  border-radius: 12px;
  padding: 8px 12px;
  font: inherit;
  background: #fbfdff;
}
.result {
  margin-top: 16px;
  padding: 16px;
  border-radius: 14px;
  background: #eef6f1;
  border: 1px solid #c5ddcf;
}
.result[hidden] { display: none; }

.checklist { list-style: none; padding: 0; margin: 0; }
.checklist li {
  display: flex;
  gap: 10px;
  align-items: flex-start;
  padding: 10px 0;
  border-bottom: 1px solid var(--line);
}
.checklist li:last-child { border-bottom: 0; }
.checklist input {
  margin-top: 5px;
  width: 18px;
  height: 18px;
  accent-color: var(--field);
}
.checklist label { cursor: pointer; }
.progress {
  height: 8px;
  background: var(--paper-2);
  border-radius: 999px;
  overflow: hidden;
  margin: 8px 0 16px;
}
.progress span {
  display: block;
  height: 100%;
  width: 0;
  background: linear-gradient(90deg, var(--field), #3d6ea8);
}

.sources { font-size: 0.95rem; color: var(--muted); }
.site-footer {
  margin-top: 28px;
  background: var(--field-deep);
  color: #e7eef6;
  padding: 36px 0;
  border-top: 3px solid var(--gold);
  box-shadow: inset 0 2px 0 #f3e2b3;
}
.footer-grid { grid-template-columns: 1.4fr 1fr; align-items: start; }
.site-footer h2 { font-size: 1.6rem; }
.site-footer a { color: #f0d48a; text-decoration: none; font-weight: 700; }
.site-footer a:hover { color: white; }
.site-footer p { color: #d5deea; }

@media (max-width: 860px) {
  .hero { padding-top: 102px; }
  .year-mark {
    top: 12px;
    width: 100%;
    font-size: clamp(4.1rem, 19vw, 5.4rem);
  }
  .hero-grid, .split, .cards, .stamp-grid, .footer-grid, .tool .fields {
    grid-template-columns: 1fr;
  }
  .nav-toggle { display: inline-flex; }
  .nav {
    display: none;
    position: absolute;
    left: 16px;
    right: 16px;
    top: 78px;
    background: var(--field-deep);
    border: 1px solid rgba(247, 251, 255, 0.18);
    border-radius: 16px;
    padding: 14px;
    flex-direction: column;
  }
  .nav.open { display: flex; }
}

.page-block { padding-top: 12px; }
#home, #start, #bats, #sizing, #gloves, #cleats, #safety, #travel, #care, #about {
  scroll-margin-top: 96px;
}
@media (prefers-reduced-motion: reduce) {
  .card, .btn, button.btn { transition: none; }
  .card:hover { transform: none; }
}

main,
.site-footer {
  position: relative;
  z-index: 2;
}
.fireworks {
  position: fixed;
  inset: 0;
  pointer-events: none;
  z-index: 1;
  width: 100%;
  height: 100%;
}
@media (prefers-reduced-motion: reduce) {
  .fireworks { display: none; }
  html { scroll-behavior: auto; }
}

  </style>
</head>
<body>
  <canvas class="fireworks" id="fireworks" aria-hidden="true"></canvas>
  <a class="skip" href="#home">Skip to content</a>
  <header class="site-header">
    <div class="header-inner">
      <a class="brand" href="#home">
        <span class="brand-mark" aria-hidden="true"></span>
        <span><strong>baseball-gear</strong><span>Baseball gear guide · 2027</span></span>
      </a>
      <button class="nav-toggle" type="button" aria-expanded="false" aria-controls="site-nav">Menu</button>
      <nav class="nav" id="site-nav">
        <a href="#home">Home</a>
        <a href="#start">First season</a>
        <a href="#bats">Bat rules</a>
        <a href="#sizing">Bat finder</a>
        <a href="#gloves">Gloves</a>
        <a href="#cleats">Cleats</a>
        <a href="#safety">Safety</a>
        <a href="#travel">Travel ball</a>
        <a href="#care">Care</a>
      </nav>
    </div>
  </header>

  <main id="main">
<div id="home">
    <section class="hero wrap">
      <p class="year-mark" aria-hidden="true">2027</p>
      <div class="hero-grid">
        <div>
          <p class="kicker">For parents, players, and coaches</p>
          <h1>Good baseball gear starts with the right rules and the right fit.</h1>
          <p class="lede">baseball-gear is a practical guide for youth rec and travel baseball. Use it to choose a legal bat, size a glove, pack for a tournament, and skip the gear that looks impressive but does not belong on the field.</p>
          <div class="actions">
            <a class="btn btn-primary" href="#sizing">Find a starting bat size</a>
            <a class="btn btn-ghost" href="#start">Build a first-season kit</a>
          </div>
        </div>
        <aside class="diamond-card">
          <h2>Check these first</h2>
          <div class="diamond-stage" aria-hidden="true">
            <div class="diamond">
              <span class="base home"></span>
              <span class="base first"></span>
              <span class="base second"></span>
              <span class="base third"></span>
              <span class="mound"></span>
            </div>
          </div>
          <ol>
            <li>Which league stamp the bat needs</li>
            <li>Whether the helmet has a NOCSAE stamp</li>
            <li>Whether metal cleats are allowed</li>
            <li>Whether the gear fits this season</li>
          </ol>
        </aside>
      </div>
    </section>

    <section class="section wrap">
      <p class="kicker">Start with the question you have</p>
      <h2>Guides for the gear that causes the most confusion</h2>
      <div class="cards">
        <article class="card">
          <span class="card-icon" aria-hidden="true"><svg viewBox="0 0 24 24" aria-hidden="true"><path fill="currentColor" d="M17.1 2.8c1-.9 2.6-.9 3.6.1l.4.4c1 1 1 2.6.1 3.6L10.2 18.8l-3.8 1.3 1.3-3.8L17.1 2.8z"/><circle fill="currentColor" cx="5.4" cy="18.8" r="1.7"/></svg></span>
          <h3>Bat rules</h3>
          <p>USABat, USSSA, and BBCOR are different stamps. The wrong stamp can keep a player out of the batter’s box.</p>
          <a href="#bats">Read the bat rules</a>
        </article>
        <article class="card">
          <span class="card-icon" aria-hidden="true"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M7 11V7a2 2 0 0 1 4 0v3"/><path d="M11 10V6a2 2 0 0 1 4 0v5"/><path d="M15 11V8a2 2 0 1 1 4 0v6c0 4-2.5 7-7 7H9c-3 0-5-2-5-5v-3a2 2 0 0 1 3-1.7"/></svg></span>
          <h3>Gloves by position</h3>
          <p>Infield, outfield, pitcher, first base, and catcher gloves are built for different jobs. Fit matters more than the brand name.</p>
          <a href="#gloves">Choose a glove</a>
        </article>
        <article class="card">
          <span class="card-icon" aria-hidden="true"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round"><rect x="3" y="9" width="18" height="11" rx="2"/><path d="M8 9V7.2A2.2 2.2 0 0 1 10.2 5h3.6A2.2 2.2 0 0 1 16 7.2V9"/><path d="M3 13.5h18"/></svg></span>
          <h3>Travel weekends</h3>
          <p>Travel ball adds hotel bags, weather, backup gear, and tournament rules that can differ from the home league.</p>
          <a href="#travel">Pack for travel ball</a>
        </article>
        <article class="card">
          <span class="card-icon" aria-hidden="true"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M3.5 13.2h9.2l2.4-3.4H20v3.4h1.2v3.1H3.5v-3.1z"/><path d="M6.2 16.3v2.2M11 16.3v2.2M16.2 16.3v2.2"/></svg></span>
          <h3>Cleats</h3>
          <p>Most youth players need molded cleats. Metal spikes show up later, and only when the league allows them.</p>
          <a href="#cleats">Pick the right cleats</a>
        </article>
        <article class="card">
          <span class="card-icon" aria-hidden="true"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M5 13a7 7 0 0 1 14 0v2H5v-2z"/><path d="M4 15h16v2a2 2 0 0 1-2 2H6a2 2 0 0 1-2-2v-2z"/><path d="M12 6v2"/></svg></span>
          <h3>Helmets and catcher’s gear</h3>
          <p>Safety gear has to fit, stay intact, and meet the league’s certification rules. A loose helmet is the wrong size.</p>
          <a href="#safety">Review safety gear</a>
        </article>
        <article class="card">
          <span class="card-icon" aria-hidden="true"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M12 3l1.6 4.2L18 9l-4.4 1.8L12 15l-1.6-4.2L6 9l4.4-1.8L12 3z"/><path d="M18 14l.8 2.1L21 17l-2.2.9L18 20l-.8-2.1L15 17l2.2-.9L18 14z"/></svg></span>
          <h3>Care and replacement</h3>
          <p>A glove, bat, or helmet lasts longer with simple care. Some damage means the item should come off the field.</p>
          <a href="#care">Keep gear game-ready</a>
        </article>
      </div>
    </section>

    <section class="section wrap">
      <div class="note">
        <strong>League rules come first.</strong>
        <p>This site explains common youth and travel baseball equipment rules as of December 2026. Local leagues, tournament directors, and state associations can be stricter. Check the current rulebook before you buy or play.</p>
      </div>
    </section>
</div>

<div id="start" class="wrap page-block">
<section class="page-hero">
      <p class="kicker">First season</p>
      <h1>Buy the gear the player will use every practice.</h1>
      <p>A new player does not need a full pro bag on day one. Start with legal, well-fitting basics. Add specialty gear after you know the position, the league, and how often the player will catch or travel.</p>
    </section>

    <section class="split">
      <article class="panel">
        <h2>Rec league</h2>
        <p>Most local youth leagues care about safety, fit, and a legal bat. Many teams share helmets and catcher’s gear. Ask the coach before buying duplicates.</p>
        <ul class="clean">
          <li>USABat, if the league uses the USA Baseball standard</li>
          <li>A glove that closes without a fight</li>
          <li>Molded cleats</li>
          <li>A protective cup</li>
          <li>Water, hat, and weather layers</li>
        </ul>
      </article>
      <article class="panel">
        <h2>Travel ball</h2>
        <p>Travel players usually bring their own helmet and often their own catcher’s gear. Tournament rules can differ from the weekday league, so confirm both.</p>
        <ul class="clean">
          <li>A bat that is legal for that event</li>
          <li>A broken-in glove for the main position</li>
          <li>Personal NOCSAE helmet</li>
          <li>Backup socks, batting gloves, and a rain layer</li>
          <li>A bag that fits the helmet and cleats</li>
        </ul>
      </article>
    </section>

    <section class="tool">
      <h2>First-season checklist</h2>
      <p>Check items off as you get them. The list stays on this device.</p>
      <div class="progress" aria-hidden="true"><span id="season-progress"></span></div>
      <p data-progress-label="season-progress">0 of 10 packed or ready</p>
      <form id="season-checklist">
        <ul class="checklist">
          <li><input type="checkbox" name="rules" id="season-rules"><label for="season-rules">I know the league’s bat stamp and cleat rules</label></li>
          <li><input type="checkbox" name="bat" id="season-bat"><label for="season-bat">League-legal bat in a size the player can control</label></li>
          <li><input type="checkbox" name="glove" id="season-glove"><label for="season-glove">Fielding glove that fits the hand and position</label></li>
          <li><input type="checkbox" name="cleats" id="season-cleats"><label for="season-cleats">Molded cleats, unless the league allows metal</label></li>
          <li><input type="checkbox" name="helmet" id="season-helmet"><label for="season-helmet">NOCSAE batting helmet, or confirmation the team provides one</label></li>
          <li><input type="checkbox" name="cup" id="season-cup"><label for="season-cup">Protective cup for players who need one</label></li>
          <li><input type="checkbox" name="pants" id="season-pants"><label for="season-pants">Baseball pants, belt, and socks if the uniform requires them</label></li>
          <li><input type="checkbox" name="water" id="season-water"><label for="season-water">Water bottle and a hat</label></li>
          <li><input type="checkbox" name="bag" id="season-bag"><label for="season-bag">Bag that holds the bat, glove, and helmet</label></li>
          <li><input type="checkbox" name="catcher" id="season-catcher"><label for="season-catcher">Catcher’s gear plan, if the player will catch</label></li>
        </ul>
        <p><button class="btn btn-ghost" type="button" data-reset>Clear checklist</button></p>
      </form>
    </section>

    <section class="panel">
      <h2>What can wait</h2>
      <ul class="clean">
        <li>A second glove for every position</li>
        <li>Premium batting gloves, unless blisters are already a problem</li>
        <li>Metal cleats for a young player in a molded-only league</li>
        <li>A high-end composite bat before the player can control a simpler one</li>
        <li>Buying a size larger so the player can “grow into it”</li>
      </ul>
    </section>

    <section class="note">
      <strong>Fit beats a bargain that is the wrong size.</strong>
      <p>Helmets, cleats, and gloves should fit now. Extra room for growth usually means less protection, less traction, or a glove the player cannot close.</p>
    </section>
</div>
<div id="bats" class="wrap page-block">
<section class="page-hero">
      <p class="kicker">Bat rules</p>
      <h1>Find the stamp before you shop for a bat.</h1>
      <p>Youth baseball uses more than one bat standard. A bat can be the right length and still be illegal. Look at the permanent mark on the taper or barrel, then match it to the league or tournament.</p>
    </section>

    <section class="stamp-grid">
      <article class="stamp">
        <b>USABat</b>
        <h2>Most rec leagues</h2>
        <p>Little League, Cal Ripken, PONY, and many parks programs use the USA Baseball standard. Metal, composite, and multi-piece wood bats need the USA Baseball mark. Solid one-piece wood bats are allowed with or without the mark.</p>
      </article>
      <article class="stamp">
        <b>USSSA</b>
        <h2>Many travel events</h2>
        <p>USSSA travel play commonly uses the USSSA 1.15 BPF mark. USSSA also allows USA Baseball bats, BBCOR bats, and wood bats when the age rules allow them. A USSSA bat is not legal in a USABat rec league.</p>
      </article>
      <article class="stamp">
        <b>BBCOR</b>
        <h2>Older teen play</h2>
        <p>BBCOR bats carry a .50 certification mark, use a drop of -3, and have a barrel no wider than 2 5/8 inches. High school, college, Little League Senior League, and USSSA 15U big-barrel play use BBCOR or wood.</p>
      </article>
    </section>

    <section class="panel">
      <h2>The one-bat shortcut</h2>
      <p>If a player is in both a USABat rec league and USSSA travel ball, a USABat is legal in both places. A USSSA bat is legal for USSSA and illegal for USABat leagues. Families who want one bat for both seasons usually start with USABat.</p>
    </section>

    <section class="panel">
      <h2>Little League baseball bats</h2>
      <table>
        <thead>
          <tr><th>Division</th><th>Legal bats</th></tr>
        </thead>
        <tbody>
          <tr><td>Tee Ball, Minors, and Majors</td><td>USABat standard. Tee-ball bats used in coach pitch or machine pitch must be approved tee-ball bats used with approved tee balls.</td></tr>
          <tr><td>Intermediate 50/70 and Junior League</td><td>USABat or BBCOR, barrel 2 5/8 inches maximum.</td></tr>
          <tr><td>Senior League</td><td>BBCOR only.</td></tr>
        </tbody>
      </table>
      <p class="sources">Little League posted a July 7, 2026 note that a newly branded USA BBCOR standard does not change 2026 or 2027 Intermediate, Junior, or Senior tournament bat rules. Recheck Little League’s bat page before later seasons.</p>
    </section>

    <section class="panel">
      <h2>USSSA travel bats</h2>
      <ul class="clean">
        <li>For big-barrel bats at 14U and below, USSSA allows the USSSA mark, a qualified BBCOR bat, or a wood bat.</li>
        <li>USA Baseball bats made by a licensed USSSA manufacturer have been allowed since 2018.</li>
        <li>At 14U, the bat cannot be lighter than drop -5. Some 14U events are BBCOR-only.</li>
        <li>At 15U and above, big-barrel bats must be BBCOR or wood.</li>
        <li>The bat must come from a licensed manufacturer, and the mark must be permanent. Stickers do not count.</li>
        <li>A bat on a withdrawn or non-compliant list is illegal, even if it still has an old stamp.</li>
      </ul>
    </section>

    <section class="panel">
      <h2>How to check a bat in the store</h2>
      <ol class="clean">
        <li>Ask which organization runs the games: Little League, another USABat league, USSSA, or a BBCOR event.</li>
        <li>Find the permanent stamp. Do not trust a sales tag alone.</li>
        <li>Check barrel size. USABat and BBCOR max out at 2 5/8 inches. Many USSSA youth bats use 2 3/4 inches.</li>
        <li>Check drop and length against the age rule and the player’s swing.</li>
        <li>If the player is 14U in travel ball, confirm whether that tournament is drop -5 or BBCOR.</li>
      </ol>
      <p><a class="btn btn-primary" href="#sizing">Use the bat finder</a></p>
    </section>

    <section class="note">
      <strong>Old BPF 1.15 bats are not a USABat substitute.</strong>
      <p>USA Baseball leagues that adopted USABat do not allow bats marked only BPF 1.15. If a used bat has no current USABat, USSSA, or BBCOR mark for that league, leave it at home.</p>
    </section>

    <p class="sources">Sources: <a href="https://www.littleleague.org/playing-rules/bat-information/">Little League bat information</a>, <a href="https://www.usabaseball.com/bats/about">USA Baseball USABat overview</a>, and <a href="https://www.usssa.com/sports/baseball/rules">USSSA baseball rules and equipment</a>.</p>
</div>
<div id="sizing" class="wrap page-block">
<section class="page-hero">
      <p class="kicker">Bat finder</p>
      <h1>Get a starting bat, then test the swing.</h1>
      <p>Age charts are a first guess. The legal stamp comes first. After that, choose a length and weight the player can control through a full swing.</p>
    </section>

    <form class="tool" id="bat-finder">
      <h2>Bat finder</h2>
      <div class="fields">
        <div>
          <label for="age">Player age</label>
          <select id="age" name="age" required>
            <option value="5">5</option>
            <option value="6">6</option>
            <option value="7">7</option>
            <option value="8">8</option>
            <option value="9">9</option>
            <option value="10" selected>10</option>
            <option value="11">11</option>
            <option value="12">12</option>
            <option value="13">13</option>
            <option value="14">14</option>
            <option value="15">15</option>
            <option value="16">16</option>
            <option value="17">17</option>
            <option value="18">18</option>
          </select>
        </div>
        <div>
          <label for="league">Where the player competes</label>
          <select id="league" name="league" required>
            <option value="rec">Rec league, such as Little League Majors or younger</option>
            <option value="travel">Travel ball, such as USSSA</option>
            <option value="both">Both rec and travel</option>
            <option value="ll-teen">Little League Intermediate, Junior, or Senior</option>
          </select>
        </div>
        <div>
          <label for="size">Player size for their age</label>
          <select id="size" name="size">
            <option value="small">Smaller or newer to swinging</option>
            <option value="average" selected>Average</option>
            <option value="tall">Taller or stronger</option>
          </select>
        </div>
      </div>
      <p><button class="btn btn-primary" type="submit">Show a starting point</button></p>
      <div class="result" id="finder-result" hidden tabindex="-1"></div>
    </form>

    <section class="panel">
      <h2>Common length by age</h2>
      <p>These ranges follow widely used manufacturer charts, including Louisville Slugger’s youth length guide. They are starting points.</p>
      <table>
        <thead>
          <tr><th>Age</th><th>Common length</th></tr>
        </thead>
        <tbody>
          <tr><td>5–7</td><td>24–26 inches</td></tr>
          <tr><td>8–9</td><td>26–28 inches</td></tr>
          <tr><td>10</td><td>28–29 inches</td></tr>
          <tr><td>11–12</td><td>30–31 inches</td></tr>
          <tr><td>13–14</td><td>31–32 inches</td></tr>
          <tr><td>15–16</td><td>32–33 inches</td></tr>
          <tr><td>17+</td><td>33–34 inches</td></tr>
        </tbody>
      </table>
    </section>

    <section class="split">
      <article class="panel">
        <h2>What drop means</h2>
        <p>Drop is length in inches minus weight in ounces. A 30-inch, 20-ounce bat is a drop -10. A bigger drop number means a lighter bat. BBCOR game bats are drop -3.</p>
      </article>
      <article class="panel">
        <h2>Two quick fit checks</h2>
        <ul class="clean">
          <li>Stand the bat next to the player. A common check is whether it reaches about the hip.</li>
          <li>Have the player hold it straight out to the side. If the arm drops right away, the bat is too heavy or too long.</li>
        </ul>
      </article>
    </section>

    <section class="note">
      <strong>A slightly shorter, lighter bat is easier to learn with.</strong>
      <p>Too much length or weight slows the swing and pulls the barrel off plane. Move up only when the player can control the current bat.</p>
    </section>
</div>
<div id="gloves" class="wrap page-block">
<section class="page-hero">
      <p class="kicker">Gloves</p>
      <h1>Choose the glove for the position and the hand.</h1>
      <p>A good youth glove is one the player can close, transfer from, and keep on the hand. Brand and price come after fit, position, and leather the player will actually use.</p>
    </section>

    <section class="panel">
      <h2>Common starting sizes</h2>
      <p>Glove inches measure the glove, not the player’s hand. These ranges are common starting points for youth and younger travel players. Try the glove on with the hand that wears it.</p>
      <table>
        <thead>
          <tr><th>Role</th><th>Common starting size</th><th>What to look for</th></tr>
        </thead>
        <tbody>
          <tr><td>Younger youth, all-around</td><td>9–11 inches</td><td>Light enough to close, with a pocket the player can find.</td></tr>
          <tr><td>Infield</td><td>11–11.75 inches</td><td>A shallower pocket for quicker transfers.</td></tr>
          <tr><td>Pitcher</td><td>11.5–12 inches</td><td>A web that helps hide the grip if the league cares about that.</td></tr>
          <tr><td>Outfield</td><td>12–12.75 inches</td><td>A longer glove and deeper pocket for balls hit in the air.</td></tr>
          <tr><td>First base</td><td>11.5–12.5 inches</td><td>A mitt with no finger stalls, built to scoop.</td></tr>
          <tr><td>Catcher</td><td>31–32.5 inches</td><td>Catcher’s mitts are measured around the mitt, not like fielding gloves.</td></tr>
        </tbody>
      </table>
    </section>

    <section class="split">
      <article class="panel">
        <h2>Fit checks</h2>
        <ul class="clean">
          <li>The fingers should reach near the ends of the stalls without jamming.</li>
          <li>The wrist strap should hold the glove on without cutting circulation.</li>
          <li>The player should be able to close the glove around a ball.</li>
          <li>A little stiffness is normal in new leather. Pain or a glove that will not close is the wrong glove.</li>
        </ul>
      </article>
      <article class="panel">
        <h2>Youth vs travel</h2>
        <p>A rec player who moves around the field can start with one versatile glove. A travel player with a steady position often benefits from a glove built for that job, especially at first base, catcher, or outfield.</p>
        <p>Do not debut a brand-new glove the week of a big tournament. Break it in first. See the <a href="#care">care guide</a>.</p>
      </article>
    </section>

    <section class="note">
      <strong>Left-hand throw means a right-hand glove.</strong>
      <p>The glove goes on the non-throwing hand. Check the tag before you buy, especially online.</p>
    </section>
</div>
<div id="cleats" class="wrap page-block">
<section class="page-hero">
      <p class="kicker">Cleats</p>
      <h1>Buy the sole the field and the rulebook allow.</h1>
      <p>Running shoes slip on dirt and grass. Baseball cleats are part of safe play. The right pair depends on age, surface, and whether metal is legal.</p>
    </section>

    <section class="cards">
      <article class="card">
        <h3>Molded cleats</h3>
        <p>Rubber studs stay on the shoe. This is the usual choice for youth rec and many travel players. They work on dirt and grass and are legal at every youth level.</p>
      </article>
      <article class="card">
        <h3>Turf shoes</h3>
        <p>Small rubber nubs are better for cages, indoor work, and some turf fields. They are practice shoes more often than game shoes on a dirt diamond.</p>
      </article>
      <article class="card">
        <h3>Metal cleats</h3>
        <p>Metal spikes bite harder, especially in soft dirt. They are for older players, and only when the league allows them.</p>
      </article>
    </section>

    <section class="panel">
      <h2>Little League metal-cleat rules</h2>
      <ul class="clean">
        <li>Majors and below: metal spikes or cleats are not permitted. Molded cleats are allowed.</li>
        <li>Majors and below: removable spikes are allowed only if no metal remains exposed after they are removed.</li>
        <li>Intermediate 50/70, Junior League, and Senior League: metal spikes or cleats are permitted.</li>
      </ul>
      <p>Travel tournaments set their own footwear rules. Ask before a player shows up in metal.</p>
    </section>

    <section class="split">
      <article class="panel">
        <h2>Fit</h2>
        <ul class="clean">
          <li>Leave about a thumb’s width at the toe.</li>
          <li>The heel should stay put when the player jogs or cuts.</li>
          <li>Try them on with the baseball socks the player will wear.</li>
          <li>Do not buy a size up for growth. A sliding heel causes blisters and bad cuts.</li>
        </ul>
      </article>
      <article class="panel">
        <h2>Mid-cut or low-cut</h2>
        <p>Low-cut cleats feel lighter and freer. Mid-cut cleats add ankle coverage. Either can work if the shoe fits and the league allows the sole. Comfort and traction matter more than the collar height.</p>
      </article>
    </section>

    <p class="sources">Source: <a href="https://www.littleleague.org/help-center/are-cleats-with-metal-spikes-permitted/">Little League metal spike rules</a>.</p>
</div>
<div id="safety" class="wrap page-block">
<section class="page-hero">
      <p class="kicker">Safety gear</p>
      <h1>Protective gear has to fit, and it has to stay legal.</h1>
      <p>Helmets, cups, and catcher’s equipment are the gear you replace for safety, not for style. Inspect them before games, especially in travel ball where players bring their own.</p>
    </section>

    <section class="panel">
      <h2>Batting helmets</h2>
      <ul class="clean">
        <li>Little League requires batting helmets that meet NOCSAE specifications and bear the NOCSAE stamp.</li>
        <li>Youth helmets should cover both ears.</li>
        <li>The helmet should sit level and snug. If it shifts when the player shakes their head, it is too big.</li>
        <li>Do not size up so a child can grow into it.</li>
        <li>Cracks, missing padding, or a loose fit mean the helmet comes off the field.</li>
        <li>Painting, tape, or extra decals can void the certification. Leave the shell as the manufacturer made it unless the maker approves the change.</li>
      </ul>
    </section>

    <section class="split">
      <article class="panel">
        <h2>Face guards and C-flaps</h2>
        <p>A full face mask is optional in many youth leagues and required in some. A factory helmet with a mask is simpler than adding parts later.</p>
        <p>Little League allows some add-on attachments only when the helmet manufacturer provides notice that the attachment does not void NOCSAE certification, and that notice is shown to the umpire. If you cannot show that notice, leave the attachment off.</p>
      </article>
      <article class="panel">
        <h2>Cups and athletic support</h2>
        <p>Little League’s safety code says male catchers must wear a protective supporter and cup at all times. Many coaches expect the same from other players, especially as pitching gets harder. A cup only helps if the player actually wears it.</p>
      </article>
    </section>

    <section class="panel">
      <h2>Catcher’s gear</h2>
      <p>In Little League, a catcher needs a helmet with a face mask and a dangling throat protector, a chest protector, and shin guards. Skull caps are not a substitute. The same full set belongs on in warmups, not only during innings.</p>
      <ul class="clean">
        <li>Hockey-style and traditional helmet-and-mask sets can both be legal if they are NOCSAE-approved.</li>
        <li>The chest protector should cover the torso without blocking the throwing motion.</li>
        <li>Shin guards should cover the knee and the top of the foot, with straps that stay put in a crouch.</li>
        <li>Travel catchers usually own their own set so the fit stays consistent from event to event.</li>
      </ul>
    </section>

    <section class="note">
      <strong>Inspect gear before the first pitch.</strong>
      <p>Little League asks managers and coaches to check batting helmets and catcher’s equipment before games. Travel parents should do the same check in the hotel or parking lot.</p>
    </section>

    <p class="sources">Sources: <a href="https://www.littleleague.org/university/articles/playing-equipment-inspection-batting-helmets-and-catchers-gear/">Little League equipment inspection</a>, <a href="https://www.littleleague.org/playing-rules/modifying-helmets-with-additional-attachments/">Little League helmet attachments</a>, and <a href="https://www.littleleague.org/playing-rules/appendices/appendix-b/">Little League safety code</a>.</p>
</div>
<div id="travel" class="wrap page-block">
<section class="page-hero">
      <p class="kicker">Travel ball</p>
      <h1>Pack for two rulebooks, two weather days, and a long Sunday.</h1>
      <p>Travel baseball is still youth baseball, with more games, more driving, and more chances to arrive without the legal bat or the dry socks. A simple packing system beats a last-minute store run.</p>
    </section>

    <section class="split">
      <article class="panel">
        <h2>Before you leave</h2>
        <ul class="clean">
          <li>Read the tournament bat, cleat, and helmet rules.</li>
          <li>Confirm whether 14U is drop -5 or BBCOR for that event.</li>
          <li>If the player also has a USABat rec game that weekend, pack both bats and label them.</li>
          <li>Check glove laces, helmet padding, and cleat wear.</li>
          <li>Charge nothing into the gear bag that does not belong there. Keep phones with the adults.</li>
        </ul>
      </article>
      <article class="panel">
        <h2>Two-bat households</h2>
        <p>A common travel setup is a USABat for weekday rec games and a USSSA bat for tournaments. Write the league name on the bat grip tape area only if the league allows markings, or use a bat sleeve label. Never cover or alter the certification stamp.</p>
      </article>
    </section>

    <section class="tool">
      <h2>Tournament packing list</h2>
      <p>Check items as they go in the bag. The list stays on this device.</p>
      <div class="progress" aria-hidden="true"><span id="travel-progress"></span></div>
      <p data-progress-label="travel-progress">0 of 12 packed or ready</p>
      <form id="travel-checklist">
        <ul class="checklist">
          <li><input type="checkbox" name="legal-bat" id="legal-bat"><label for="legal-bat">Bat that is legal for this tournament</label></li>
          <li><input type="checkbox" name="backup-bat" id="backup-bat"><label for="backup-bat">Backup bat, if the player has one</label></li>
          <li><input type="checkbox" name="glove" id="travel-glove"><label for="travel-glove">Game glove, already broken in</label></li>
          <li><input type="checkbox" name="helmet" id="travel-helmet"><label for="travel-helmet">Personal NOCSAE helmet</label></li>
          <li><input type="checkbox" name="cleats" id="travel-cleats"><label for="travel-cleats">Game cleats and a dry backup pair or turf shoes</label></li>
          <li><input type="checkbox" name="uniform" id="uniform"><label for="uniform">Uniform, belt, two pairs of socks, and a hat</label></li>
          <li><input type="checkbox" name="layers" id="layers"><label for="layers">Jacket, hoodie, or rain layer</label></li>
          <li><input type="checkbox" name="catcher" id="travel-catcher"><label for="travel-catcher">Catcher’s gear, if the player catches</label></li>
          <li><input type="checkbox" name="batting-gloves" id="batting-gloves"><label for="batting-gloves">Batting gloves and a spare pair if the player uses them</label></li>
          <li><input type="checkbox" name="water" id="travel-water"><label for="travel-water">Water, snacks, and any needed medication with the adult</label></li>
          <li><input type="checkbox" name="sun" id="sun"><label for="sun">Sunscreen and eye black only if the team allows it</label></li>
          <li><input type="checkbox" name="rules" id="travel-rules"><label for="travel-rules">Tournament address, parking notes, and coach contact</label></li>
        </ul>
        <p><button class="btn btn-ghost" type="button" data-reset>Clear checklist</button></p>
      </form>
    </section>

    <section class="panel">
      <h2>Weather and composite bats</h2>
      <p>Composite bats can lose performance or crack in cold weather, especially below about 60°F. Keep bats and balls inside overnight. A cold, wet ball is harder on any bat. Alloy bats are the safer choice for early-spring tournaments.</p>
    </section>
</div>
<div id="care" class="wrap page-block">
<section class="page-hero">
      <p class="kicker">Care</p>
      <h1>Keep good gear legal, dry, and ready for the next game.</h1>
      <p>Most youth gear fails from neglect, heat, or a crack that someone hoped would last one more weekend. A short routine after practice prevents a lot of emergency shopping.</p>
    </section>

    <section class="panel">
      <h2>Break in a glove without ruining it</h2>
      <ol class="clean">
        <li>Play catch. Real use is still the best break-in.</li>
        <li>Use a small amount of glove conditioner if the leather is dry. More oil is not better.</li>
        <li>Close the glove around a ball and wrap it overnight if you need to set the pocket.</li>
        <li>Skip ovens, microwaves, and soaking. Those shortcuts can wreck the leather and stitching.</li>
        <li>Let a wet glove dry at room temperature. Do not bake it on a heater.</li>
      </ol>
    </section>

    <section class="split">
      <article class="panel">
        <h2>Bats</h2>
        <ul class="clean">
          <li>Store bats indoors, not in a hot or freezing car.</li>
          <li>Rotate the bat a quarter turn after contact so the barrel wears evenly.</li>
          <li>Follow the maker’s composite break-in instructions. There is no single swing count for every model.</li>
          <li>Retire a bat with a rattle, crack, dent, or peeling certification mark.</li>
        </ul>
      </article>
      <article class="panel">
        <h2>Helmets and catcher’s gear</h2>
        <ul class="clean">
          <li>Wipe dirt off after games and let padding dry.</li>
          <li>Replace a helmet after a hard impact if the maker says to, or if you see damage.</li>
          <li>Check straps, buckles, and throat guards before every catching day.</li>
          <li>Do not paint helmets or add unapproved parts.</li>
        </ul>
      </article>
    </section>

    <section class="panel">
      <h2>Replace it when</h2>
      <table>
        <thead>
          <tr><th>Item</th><th>Time to replace</th></tr>
        </thead>
        <tbody>
          <tr><td>Bat</td><td>The stamp is gone, the league banned the model, or the barrel is cracked, dented, or rattling.</td></tr>
          <tr><td>Helmet</td><td>The shell is cracked, padding is missing, the NOCSAE stamp is gone, or the fit is loose.</td></tr>
          <tr><td>Glove</td><td>Laces keep failing, the pocket collapsed, or the player’s hand has outgrown it.</td></tr>
          <tr><td>Cleats</td><td>Studs are worn smooth, the upper is split, or the heel no longer stays put.</td></tr>
        </tbody>
      </table>
    </section>
</div>
<div id="about" class="wrap page-block">
<section class="page-hero">
      <p class="kicker">About</p>
      <h1>A gear guide for families, written in plain language.</h1>
      <p>baseball-gear helps youth and travel baseball families choose equipment that is legal, safe, and the right size. It is an informational site. It does not sell gear.</p>
    </section>

    <section class="panel">
      <h2>How the guides are written</h2>
      <ul class="clean">
        <li>League and safety rules come from official pages published by Little League, USA Baseball, and USSSA.</li>
        <li>Bat length ranges follow widely used manufacturer charts and are labeled as starting points.</li>
        <li>Glove sizes are common fitting ranges, not league rules.</li>
        <li>The site does not claim to have lab-tested every current bat or glove model.</li>
        <li>When a local rule is stricter than the national summary, the local rule wins.</li>
      </ul>
    </section>

    <section class="panel">
      <h2>Official places to recheck rules</h2>
      <ul class="clean">
        <li><a href="https://www.littleleague.org/playing-rules/bat-information/">Little League bat information</a></li>
        <li><a href="https://www.littleleague.org/help-center/are-cleats-with-metal-spikes-permitted/">Little League metal cleat rules</a></li>
        <li><a href="https://www.usabaseball.com/bats/about">USA Baseball bat standard</a></li>
        <li><a href="https://usabat.com/">USABat approved bat list</a></li>
        <li><a href="https://www.usssa.com/sports/baseball/rules">USSSA baseball rules and equipment</a></li>
      </ul>
    </section>

    <section class="note">
      <strong>Rules checked for this version in December 2026.</strong>
      <p>Bat standards, approved lists, and tournament rules change. Recheck the official pages before a new season or a new event.</p>
    </section>
</div>
  </main>

  <footer class="site-footer">
    <div class="footer-inner footer-grid">
      <div>
        <h2>baseball-gear</h2>
        <p>An informational guide for youth and travel baseball gear. It is not affiliated with Little League, USA Baseball, USSSA, or any equipment brand.</p>
      </div>
      <div>
        <p><a href="#about">How these guides are written</a></p>
        <p><a href="#start">First-season checklist</a></p>
        <p><a href="#bats">Bat stamp guide</a></p>
      </div>
    </div>
  </footer>
  <script>
const navToggle = document.querySelector(".nav-toggle");
const nav = document.querySelector(".nav");

if (navToggle && nav) {
  navToggle.addEventListener("click", () => {
    const open = nav.classList.toggle("open");
    navToggle.setAttribute("aria-expanded", String(open));
  });
}

function setupChecklist(formId, storageKey, progressId) {
  const form = document.getElementById(formId);
  const progress = document.getElementById(progressId);
  if (!form) return;

  const boxes = [...form.querySelectorAll('input[type="checkbox"]')];
  const saved = JSON.parse(localStorage.getItem(storageKey) || "{}");

  const render = () => {
    const done = boxes.filter((box) => box.checked).length;
    if (progress) progress.style.width = `${Math.round((done / boxes.length) * 100)}%`;
    const label = document.querySelector(`[data-progress-label="${progressId}"]`);
    if (label) label.textContent = `${done} of ${boxes.length} packed or ready`;
  };

  boxes.forEach((box) => {
    box.checked = Boolean(saved[box.name]);
    box.addEventListener("change", () => {
      saved[box.name] = box.checked;
      localStorage.setItem(storageKey, JSON.stringify(saved));
      render();
    });
  });

  const reset = form.querySelector("[data-reset]");
  if (reset) {
    reset.addEventListener("click", () => {
      boxes.forEach((box) => {
        box.checked = false;
        saved[box.name] = false;
      });
      localStorage.setItem(storageKey, JSON.stringify(saved));
      render();
    });
  }

  render();
}

setupChecklist("season-checklist", "baseball-gear-season", "season-progress");
setupChecklist("travel-checklist", "baseball-gear-travel", "travel-progress");

const finder = document.getElementById("bat-finder");
if (finder) {
  finder.addEventListener("submit", (event) => {
    event.preventDefault();
    const age = Number(document.getElementById("age").value);
    const league = document.getElementById("league").value;
    const size = document.getElementById("size").value;
    const result = document.getElementById("finder-result");

    const lengthByAge = {
      5: "24–26 inches",
      6: "24–26 inches",
      7: "24–26 inches",
      8: "26–28 inches",
      9: "26–28 inches",
      10: "28–29 inches",
      11: "30–31 inches",
      12: "30–31 inches",
      13: "31–32 inches",
      14: "31–32 inches",
      15: "32–33 inches",
      16: "32–33 inches",
      17: "33–34 inches",
      18: "33–34 inches",
    };

    let stamp = "";
    let drop = "";
    let notes = [];

    if (age >= 15) {
      stamp = "BBCOR .50 or a solid one-piece wood bat";
      notes.push("High school, college, Little League Senior League, and USSSA 15U big-barrel play use BBCOR or wood.");
    } else if (league === "rec") {
      stamp = "USA Baseball mark, often called USABat";
      notes.push("Little League Majors and below require a USABat stamp on metal, composite, and multi-piece wood bats.");
      notes.push("A USSSA-only bat is not legal in Little League or other USABat leagues.");
    } else if (league === "travel") {
      stamp = "USSSA 1.15 BPF, USA Baseball, BBCOR, or solid wood";
      notes.push("USSSA allows USA Baseball bats, so a USABat can cover both rec and many travel events.");
      notes.push("A USSSA bat is for travel or other USSSA events. It is not legal in USABat rec leagues.");
    } else if (league === "both") {
      stamp = "USA Baseball mark";
      notes.push("If the player is in both rec and travel, one USABat is the simpler legal choice.");
      notes.push("Some travel families still buy a USSSA bat for tournament pop, then keep the USABat for league games.");
    } else if (league === "ll-teen") {
      stamp = "USABat or BBCOR";
      notes.push("Little League Intermediate 50/70 and Junior League allow USABat or BBCOR. Senior League requires BBCOR.");
    }

    if (age >= 15) {
      drop = "BBCOR bats are drop -3";
    } else if (age === 14 && (league === "travel" || league === "both")) {
      drop = "For USSSA 14U, the bat cannot be lighter than drop -5";
      notes.push("Some 14U events are BBCOR-only. Check the tournament rules before you buy.");
    } else if (league === "ll-teen") {
      drop = "USABat has no drop limit. BBCOR, if used, is drop -3";
    } else if (age <= 9) {
      drop = "A common starting range is drop -11 to -12";
    } else if (age <= 12) {
      drop = "A common starting range is drop -10 to -8";
    } else if (age === 13) {
      drop = "A common starting range is drop -8 to -5";
    } else {
      drop = "Start with the drop your league allows, then choose the weight the player can control";
    }

    const lengthNote = size === "small"
      ? "Start at the short end of the range."
      : size === "tall"
        ? "A taller or stronger player may use the long end, if the swing stays controlled."
        : "Start in the middle of the range, then adjust after a few real swings.";

    notes.push("The player should hold the bat out to the side for a few seconds without the arm dropping.");
    notes.push("League rules beat any chart. Confirm the current rulebook before game day.");

    result.hidden = false;
    result.innerHTML = `
      <h3>Starting point for a ${age}-year-old</h3>
      <p><strong>Look for:</strong> ${stamp}</p>
      <p><strong>Length:</strong> ${lengthByAge[age] || "Use a current manufacturer chart and a swing test"}. ${lengthNote}</p>
      <p><strong>Weight:</strong> ${drop}.</p>
      <ul class="clean">${notes.map((note) => `<li>${note}</li>`).join("")}</ul>
    `;
    result.focus();
  });
}


const fireworks = document.getElementById("fireworks");
const reduceMotion = window.matchMedia("(prefers-reduced-motion: reduce)");

function startFireworks() {
  if (!fireworks || reduceMotion.matches) return;
  const ctx = fireworks.getContext("2d");
  const colors = ["#c9a227", "#1c3f6e", "#d4af37", "#2f5f96", "#e0b84a", "#3d6ea8"];
  let rockets = [];
  let particles = [];
  let lastLaunch = 0;

  const resize = () => {
    fireworks.width = window.innerWidth;
    fireworks.height = window.innerHeight;
  };

  const isMobile = () => window.innerWidth < 700;

  const launch = () => {
    rockets.push({
      x: fireworks.width * (0.06 + Math.random() * 0.88),
      y: fireworks.height + 8,
      targetY: fireworks.height * (0.08 + Math.random() * 0.48),
      vy: -(5.2 + Math.random() * 2.1),
      color: colors[Math.floor(Math.random() * colors.length)]
    });
  };

  const burst = (x, y, color) => {
    const count = isMobile() ? 34 : 48;
    particles.push({
      x,
      y,
      vx: 0,
      vy: 0,
      life: 1,
      color,
      size: isMobile() ? 8 : 11,
      flash: true
    });
    for (let ring = 0; ring < 2; ring += 1) {
      const ringCount = ring === 0 ? count : Math.round(count * 0.55);
      for (let i = 0; i < ringCount; i += 1) {
        const angle = (Math.PI * 2 * i) / ringCount + (Math.random() - 0.5) * 0.16;
        const speed = (ring === 0 ? 2.1 : 1.1) + Math.random() * (ring === 0 ? 2.8 : 1.4);
        particles.push({
          x,
          y,
          vx: Math.cos(angle) * speed,
          vy: Math.sin(angle) * speed,
          life: 1,
          color,
          size: 2.1 + Math.random() * 1.8
        });
      }
    }
  };

  const frame = (time) => {
    ctx.clearRect(0, 0, fireworks.width, fireworks.height);
    const gap = isMobile() ? 280 : 180;
    const maxRockets = isMobile() ? 6 : 10;
    if (time - lastLaunch > gap && rockets.length < maxRockets) {
      launch();
      launch();
      if (Math.random() > 0.4) launch();
      if (!isMobile() && Math.random() > 0.45) launch();
      lastLaunch = time;
    }

    rockets = rockets.filter((rocket) => {
      rocket.y += rocket.vy;
      rocket.vy += 0.018;
      ctx.globalAlpha = 0.72;
      ctx.fillStyle = rocket.color;
      ctx.beginPath();
      ctx.arc(rocket.x, rocket.y, 2.1, 0, Math.PI * 2);
      ctx.fill();
      ctx.globalAlpha = 0.28;
      ctx.beginPath();
      ctx.arc(rocket.x, rocket.y + 10, 1.3, 0, Math.PI * 2);
      ctx.fill();
      if (rocket.y <= rocket.targetY) {
        burst(rocket.x, rocket.y, rocket.color);
        return false;
      }
      return rocket.y > -20;
    });

    if (particles.length > 1400) particles = particles.slice(-1400);
    particles = particles.filter((particle) => particle.life > 0.03);
    particles.forEach((particle) => {
      const prevX = particle.x;
      const prevY = particle.y;
      particle.x += particle.vx;
      particle.y += particle.vy;
      if (!particle.flash) {
        particle.vy += 0.03;
        particle.vx *= 0.992;
      }
      particle.life *= particle.flash ? 0.9 : 0.978;
      ctx.strokeStyle = particle.color;
      ctx.fillStyle = particle.color;
      if (particle.flash) {
        ctx.globalAlpha = particle.life * 0.45;
        ctx.beginPath();
        ctx.arc(particle.x, particle.y, particle.size * particle.life, 0, Math.PI * 2);
        ctx.fill();
      } else {
        ctx.globalAlpha = particle.life * 0.72;
        ctx.lineWidth = particle.size;
        ctx.lineCap = "round";
        ctx.beginPath();
        ctx.moveTo(prevX, prevY);
        ctx.lineTo(particle.x, particle.y);
        ctx.stroke();
      }
    });
    ctx.globalAlpha = 1;
    requestAnimationFrame(frame);
  };

  resize();
  window.addEventListener("resize", resize);
  launch();
  launch();
  launch();
  launch();
  if (!isMobile()) {
    launch();
    launch();
  }
  requestAnimationFrame(frame);
}

startFireworks();

const sectionIds = ["home", "start", "bats", "sizing", "gloves", "cleats", "safety", "travel", "care"];
const navLinks = [...document.querySelectorAll(".nav a")];

function markCurrentSection() {
  const marker = window.scrollY + 120;
  let current = "home";
  sectionIds.forEach((id) => {
    const section = document.getElementById(id);
    if (section && section.offsetTop <= marker) current = id;
  });
  navLinks.forEach((link) => {
    const active = link.getAttribute("href") === `#${current}`;
    if (active) link.setAttribute("aria-current", "page");
    else link.removeAttribute("aria-current");
  });
}

window.addEventListener("scroll", markCurrentSection, { passive: true });
markCurrentSection();

document.querySelectorAll('.nav a').forEach((link) => {
  link.addEventListener('click', () => {
    const nav = document.querySelector('.nav');
    const toggle = document.querySelector('.nav-toggle');
    if (nav) nav.classList.remove('open');
    if (toggle) toggle.setAttribute('aria-expanded', 'false');
  });
});
  </script>
</body>
</html>
