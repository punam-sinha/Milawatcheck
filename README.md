<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Milawat Check</title>
  <meta name="description" content="A plain guide to common food adulterants in India, with one-minute home tests, the law, and where to report.">
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:opsz,wght@12..96,500;12..96,700;12..96,800&family=IBM+Plex+Mono:wght@400;500&family=Source+Sans+3:wght@400;600;700&display=swap">
  <style>
/* Layout concept: a lab-notebook feel. One wide column, mono labels like
   specimen tags, a single turmeric-amber accent on cool green-grey neutrals. */

:root {
  --bg: #F1F4EF;
  --paper: #FBFCFA;
  --tint: #E5EBE4;
  --ink: #12241C;
  --muted: #4F6157;
  --line: #CFD9D0;
  --accent: #E0A100;
  --accent-ink: #6F4D00;
  --on-accent: #1B1400;
  --bad: #B23A22;
  --good: #1F7A4D;

  --f-display: "Bricolage Grotesque", "Segoe UI", system-ui, sans-serif;
  --f-body: "Source Sans 3", "Segoe UI", system-ui, -apple-system, sans-serif;
  --f-mono: "IBM Plex Mono", ui-monospace, "SFMono-Regular", Menlo, Consolas, monospace;

  --radius: 6px;
  color-scheme: light;
}

@media (prefers-color-scheme: dark) {
  :root:not([data-theme="light"]) {
    --bg: #0E1A15;
    --paper: #14241D;
    --tint: #112019;
    --ink: #E8EFE9;
    --muted: #9FB1A6;
    --line: #26392F;
    --accent: #F2B51D;
    --accent-ink: #F2B51D;
    --on-accent: #1B1400;
    --bad: #F0836B;
    --good: #5CC18C;
    color-scheme: dark;
  }
}

:root[data-theme="dark"] {
  --bg: #0E1A15;
  --paper: #14241D;
  --tint: #112019;
  --ink: #E8EFE9;
  --muted: #9FB1A6;
  --line: #26392F;
  --accent: #F2B51D;
  --accent-ink: #F2B51D;
  --on-accent: #1B1400;
  --bad: #F0836B;
  --good: #5CC18C;
  color-scheme: dark;
}

*, *::before, *::after { box-sizing: border-box; }

html { scroll-behavior: smooth; scroll-padding-top: 72px; }

body {
  margin: 0;
  background: var(--bg);
  color: var(--ink);
  font-family: var(--f-body);
  font-size: 1.0625rem;
  line-height: 1.6;
  -webkit-text-size-adjust: 100%;
}

img, svg { max-width: 100%; }

a { color: var(--accent-ink); text-underline-offset: 3px; }
a:hover { text-decoration-thickness: 2px; }

:focus-visible {
  outline: 3px solid var(--accent);
  outline-offset: 2px;
  border-radius: 3px;
}

.wrap {
  width: 100%;
  max-width: 1080px;
  margin-inline: auto;
  padding-left: max(16px, env(safe-area-inset-left, 0px));
  padding-right: max(16px, env(safe-area-inset-right, 0px));
}

h1, h2, h3 {
  font-family: var(--f-display);
  line-height: 1.12;
  margin: 0;
  text-wrap: balance;
  letter-spacing: -0.01em;
}
h1 { font-size: clamp(2.1rem, 5.4vw, 3.6rem); font-weight: 800; }
h2 { font-size: clamp(1.6rem, 3.6vw, 2.2rem); font-weight: 700; }
h3 { font-size: 1.2rem; font-weight: 700; }
p { margin: 0; }

.eyebrow, .mono-label, .tag, .count, .progress, .strip-title, .strip-label {
  font-family: var(--f-mono);
  text-transform: uppercase;
  letter-spacing: 0.08em;
  font-size: 0.75rem;
}

/* Header */
.site-header {
  position: sticky;
  top: env(safe-area-inset-top, 0px);
  z-index: 10;
  background: var(--bg);
  border-bottom: 1px solid var(--line);
}
.bar {
  display: flex;
  align-items: center;
  gap: 16px;
  padding-block: 10px;
  flex-wrap: wrap;
}
.brand {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  font-family: var(--f-display);
  font-weight: 800;
  font-size: 1.2rem;
  color: var(--ink);
  text-decoration: none;
  margin-right: auto;
}
.brand .drop { color: var(--accent); }
.nav { display: flex; gap: 4px 18px; flex-wrap: wrap; }
.nav a {
  color: var(--ink);
  text-decoration: none;
  font-weight: 600;
  font-size: 0.95rem;
  padding: 4px 0;
  border-bottom: 2px solid transparent;
}
.nav a:hover { border-bottom-color: var(--accent); }
.theme-btn {
  font: inherit;
  font-family: var(--f-mono);
  font-size: 0.75rem;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: var(--ink);
  background: var(--paper);
  border: 1px solid var(--line);
  border-radius: var(--radius);
  padding: 6px 10px;
  cursor: pointer;
}
.theme-btn:hover { border-color: var(--accent); }

/* Hero */
.hero { padding-block: clamp(32px, 7vw, 80px); }
.hero-grid {
  display: grid;
  grid-template-columns: minmax(0, 1.4fr) minmax(0, 1fr);
  gap: clamp(24px, 5vw, 56px);
  align-items: center;
}
.eyebrow { color: var(--accent-ink); margin-bottom: 14px; font-weight: 500; }
.lede { margin-top: 18px; max-width: 60ch; color: var(--muted); font-size: 1.15rem; }
.cta-row { display: flex; flex-wrap: wrap; gap: 12px; margin-top: 26px; }
.btn {
  display: inline-block;
  font-weight: 700;
  text-decoration: none;
  color: var(--ink);
  border: 1.5px solid var(--ink);
  border-radius: var(--radius);
  padding: 10px 18px;
}
.btn:hover { background: var(--tint); }
.btn.primary { background: var(--accent); border-color: var(--accent); color: var(--on-accent); }
.btn.primary:hover { filter: brightness(1.06); }

.strip {
  background: var(--paper);
  border: 1px solid var(--line);
  border-radius: var(--radius);
  padding: 20px;
  display: flex;
  flex-direction: column;
  gap: 16px;
  min-width: 0;
}
.strip-title { color: var(--muted); }
.strip-row { display: flex; gap: 14px; align-items: center; }
.swatch {
  flex: none;
  width: 72px;
  height: 56px;
  border-radius: 4px;
  border: 1px solid var(--line);
}
.swatch.pure { background: linear-gradient(90deg, #F3E3A0, #EAD27C); }
.swatch.bad { background: linear-gradient(90deg, #FFC400, #FF9F00 55%, #F6D900); }
.strip-label { color: var(--ink); font-weight: 500; margin-bottom: 2px; }
.strip-note { font-size: 0.98rem; color: var(--muted); line-height: 1.4; }
.strip-foot { border-top: 1px dashed var(--line); padding-top: 12px; font-size: 0.92rem; color: var(--muted); }

/* Bands and sections */
.band { background: var(--tint); padding-block: clamp(32px, 6vw, 64px); border-block: 1px solid var(--line); }
.section { padding-block: clamp(32px, 6vw, 64px); }
.section-head { display: flex; flex-direction: column; gap: 10px; max-width: 68ch; margin-bottom: 24px; }
.section-head p, .band p { color: var(--muted); }

.three {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 24px;
  margin-top: 22px;
}
.three h3 { margin-bottom: 6px; }

/* Finder */
.controls {
  display: flex;
  flex-wrap: wrap;
  gap: 16px;
  align-items: flex-end;
  justify-content: space-between;
}
.chips { display: flex; flex-wrap: wrap; gap: 8px; }
.chip {
  font: inherit;
  font-size: 0.95rem;
  font-weight: 600;
  color: var(--ink);
  background: var(--paper);
  border: 1px solid var(--line);
  border-radius: 999px;
  padding: 6px 14px;
  cursor: pointer;
}
.chip:hover { border-color: var(--accent); }
.chip[aria-pressed="true"] { background: var(--ink); border-color: var(--ink); color: var(--bg); }

.search { display: flex; flex-direction: column; gap: 4px; min-width: min(100%, 260px); }
.search label { font-family: var(--f-mono); font-size: 0.75rem; letter-spacing: 0.08em; text-transform: uppercase; color: var(--muted); }
.search input {
  font: inherit;
  color: var(--ink);
  background: var(--paper);
  border: 1px solid var(--line);
  border-radius: var(--radius);
  padding: 9px 12px;
  width: 100%;
}
.search input::placeholder { color: var(--muted); opacity: 0.8; }

.count { color: var(--muted); margin: 18px 0 12px; }

.cards {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 16px;
}
.card {
  background: var(--paper);
  border: 1px solid var(--line);
  border-radius: var(--radius);
  padding: 18px 18px 16px;
  display: flex;
  flex-direction: column;
  gap: 12px;
  min-width: 0;
}
.card-top { display: flex; align-items: baseline; justify-content: space-between; gap: 12px; flex-wrap: wrap; }
.tag { color: var(--accent-ink); font-weight: 500; }
.card dl { margin: 0; display: grid; gap: 10px; }
.card dt {
  font-family: var(--f-mono);
  font-size: 0.7rem;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: var(--muted);
}
.card dd { margin: 2px 0 0; overflow-wrap: anywhere; }
.card dd.sign { color: var(--bad); font-weight: 600; }
.card dd.risk { color: var(--muted); font-size: 0.97rem; }
.lab-flag {
  font-family: var(--f-mono);
  font-size: 0.7rem;
  letter-spacing: 0.06em;
  text-transform: uppercase;
  border: 1px solid var(--bad);
  color: var(--bad);
  border-radius: 3px;
  padding: 1px 6px;
}
.empty {
  grid-column: 1 / -1;
  padding: 28px;
  border: 1px dashed var(--line);
  border-radius: var(--radius);
  color: var(--muted);
  text-align: center;
}
.note { margin-top: 22px; color: var(--muted); font-size: 0.95rem; max-width: 72ch; }

/* Checklist */
.two { display: grid; grid-template-columns: minmax(0, 1fr) minmax(0, 1.3fr); gap: clamp(20px, 5vw, 56px); align-items: start; }
.two > div { display: flex; flex-direction: column; gap: 12px; }
.progress { color: var(--accent-ink); font-weight: 500; }
.checklist { list-style: none; margin: 0; padding: 0; display: grid; gap: 10px; }
.checklist li {
  display: flex;
  gap: 12px;
  align-items: flex-start;
  background: var(--paper);
  border: 1px solid var(--line);
  border-radius: var(--radius);
  padding: 12px 14px;
}
.checklist input { flex: none; width: 20px; height: 20px; margin-top: 3px; accent-color: var(--accent); cursor: pointer; }
.checklist label { cursor: pointer; color: var(--ink); }
.checklist input:checked + label { color: var(--muted); text-decoration: line-through; text-decoration-color: var(--accent); }

/* Table */
.table-title { margin-bottom: 12px; }
.table-wrap { overflow-x: auto; border: 1px solid var(--line); border-radius: var(--radius); background: var(--paper); }
table { width: 100%; border-collapse: collapse; min-width: 480px; font-variant-numeric: tabular-nums; }
th, td { text-align: left; padding: 12px 16px; border-bottom: 1px solid var(--line); }
th { font-family: var(--f-mono); font-size: 0.75rem; letter-spacing: 0.08em; text-transform: uppercase; color: var(--muted); background: var(--tint); font-weight: 500; }
tbody tr:last-child td { border-bottom: 0; }
tbody tr:last-child td:first-child { font-weight: 700; }

/* Report */
.steps {
  list-style: none;
  counter-reset: step;
  margin: 0 0 28px;
  padding: 0;
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 18px;
}
.steps li { counter-increment: step; display: flex; flex-direction: column; gap: 6px; border-top: 2px solid var(--ink); padding-top: 12px; }
.steps li::before {
  content: "Step " counter(step);
  font-family: var(--f-mono);
  font-size: 0.75rem;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: var(--accent-ink);
}
.steps p { color: var(--muted); font-size: 0.98rem; }

.contact {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 16px;
  background: var(--paper);
  border: 1px solid var(--line);
  border-radius: var(--radius);
  padding: 20px;
}
.mono-label { color: var(--muted); margin-bottom: 4px; }
.contact .big { font-family: var(--f-display); font-weight: 700; font-size: 1.35rem; color: var(--ink); overflow-wrap: anywhere; }

/* Footer */
.site-footer { border-top: 1px solid var(--line); padding-block: 28px; color: var(--muted); font-size: 0.95rem; }
.foot { display: flex; flex-direction: column; gap: 6px; }

/* Responsive */
@media (max-width: 900px) {
  .hero-grid, .two { grid-template-columns: minmax(0, 1fr); }
  .steps { grid-template-columns: repeat(2, minmax(0, 1fr)); }
}
@media (max-width: 720px) {
  .three, .cards, .contact { grid-template-columns: minmax(0, 1fr); }
}
@media (max-width: 480px) {
  .steps { grid-template-columns: minmax(0, 1fr); }
  .nav { order: 3; width: 100%; }
}

@media (prefers-reduced-motion: reduce) {
  html { scroll-behavior: auto; }
}
  </style>
</head>
<body>

<header class="site-header">
  <div class="wrap bar">
    <a class="brand" href="#top" aria-label="Milawat Check, home">
      <svg class="drop" viewBox="0 0 24 24" width="22" height="22" aria-hidden="true"><path d="M12 2.5c3.6 4.3 6.5 7.6 6.5 11.3a6.5 6.5 0 0 1-13 0C5.5 10.1 8.4 6.8 12 2.5z" fill="currentColor"/></svg>
      <span>Milawat Check</span>
    </a>
    <nav class="nav" aria-label="Sections">
      <a href="#finder">Home tests</a>
      <a href="#buying">Before you buy</a>
      <a href="#law">The law</a>
      <a href="#report">Report</a>
    </nav>
    <button class="theme-btn" id="themeBtn" type="button" aria-label="Switch colour theme">Theme</button>
  </div>
</header>

<main id="top">

  <section class="hero">
    <div class="wrap hero-grid">
      <div class="hero-copy">
        <p class="eyebrow">Food adulteration in India</p>
        <h1>Check what is in your food before it reaches your plate.</h1>
        <p class="lede">Milawat is the Hindi word for adulteration: cheaper or harmful substances mixed into food to add weight, colour or profit. This guide lists the common ones, a home test you can try in a minute, and where to report what you find.</p>
        <div class="cta-row">
          <a class="btn primary" href="#finder">Find a home test</a>
          <a class="btn" href="#report">How to report</a>
        </div>
      </div>

      <aside class="strip" aria-label="Example result: turmeric in water">
        <p class="strip-title">Example result &middot; turmeric in a glass of water</p>
        <div class="strip-row">
          <span class="swatch pure" aria-hidden="true"></span>
          <div>
            <p class="strip-label">Pure</p>
            <p class="strip-note">Settles slowly. Water stays pale yellow.</p>
          </div>
        </div>
        <div class="strip-row">
          <span class="swatch bad" aria-hidden="true"></span>
          <div>
            <p class="strip-label">Suspect</p>
            <p class="strip-note">Bright yellow streaks that keep spreading.</p>
          </div>
        </div>
        <p class="strip-foot">Home tests are indicators. A lab confirms.</p>
      </aside>
    </div>
  </section>

  <section class="band">
    <div class="wrap">
      <h2>What counts as adulteration</h2>
      <div class="three">
        <div>
          <h3>Intentional</h3>
          <p>Added on purpose for profit. Water in milk, dyes in spices, sugar syrup in honey.</p>
        </div>
        <div>
          <h3>Incidental</h3>
          <p>Enters by accident through pesticide residue, poor storage or contaminated transport.</p>
        </div>
        <div>
          <h3>Metallic</h3>
          <p>Lead, arsenic or copper picked up from colours, processing equipment or packaging.</p>
        </div>
      </div>
    </div>
  </section>

  <section class="section" id="finder">
    <div class="wrap">
      <div class="section-head">
        <h2>Home test finder</h2>
        <p>Pick a food group or type a food name. Each entry shows what is commonly added, a quick test, and the sign that should make you suspicious.</p>
      </div>

      <div class="controls">
        <div class="chips" id="chips" role="group" aria-label="Filter by food group"></div>
        <div class="search">
          <label for="q">Search foods</label>
          <input id="q" type="search" placeholder="milk, haldi, honey, mango" autocomplete="off">
        </div>
      </div>
      <p class="count" id="count" aria-live="polite"></p>

      <div class="cards" id="cards"></div>
      <noscript><p class="note">This section needs JavaScript to list the tests. Turn it on and reload.</p></noscript>

      <p class="note">These tests come from simple kitchen chemistry, in the spirit of the FSSAI DART booklet (Detect Adulteration with Rapid Test). They can miss low levels and can give false alarms. When in doubt, send the sample to a food testing lab.</p>
    </div>
  </section>
  <section class="band" id="buying">
  <div class="wrap two">
    <div>
      <h2>Before you buy</h2>
      <p>Most adulteration is avoided at the shop, not in the kitchen. Tick these off as you check a packet.</p>
      <p class="progress" id="progress" aria-live="polite">0 of 6 checked</p>

      <h3>Percentge of adultrated food: <span id="percent">0</span>%</h3>
      <progress id="bar" value="0" max="100"></progress>
    </div>

    <ul class="checklist" id="checklist">
      <li><input type="checkbox" id="c1"><label for="c1">The pack shows the FSSAI logo and a 14-digit licence or registration number.</label></li>
      <li><input type="checkbox" id="c2"><label for="c2">The seal is intact and the pack is not leaking or swollen.</label></li>
      <li><input type="checkbox" id="c3"><label for="c3">Manufacturing or best-before date is printed and has not passed.</label></li>
      <li><input type="checkbox" id="c4"><label for="c4">Ghee, honey and spices carry an AGMARK or similar quality mark where one applies.</label></li>
      <li><input type="checkbox" id="c5"><label for="c5">Loose oil, milk and spices come from a seller you can return to and name.</label></li>
      <li><input type="checkbox" id="c6"><label for="c6">The price is not far below the usual market rate. Very cheap ghee or honey is a warning.</label></li>
    </ul>
  </div>
</section>

<script>
  const items = document.querySelectorAll('#checklist input[type="checkbox"]');

  function update() {
    const checked = document.querySelectorAll('#checklist input[type="checkbox"]:checked').length;
    const percent = (checked / items.length) * 100;

    document.getElementById('progress').textContent = checked + ' of ' + items.length + ' checked';
    document.getElementById('percent').textContent = percent.toFixed(0);
    document.getElementById('bar').value = percent;
  }

  items.forEach(function (box) {
    box.addEventListener('change', update);
  });

  update(); // set the initial state on page load
</script>

  <section class="section" id="law">
    <div class="wrap">
      <div class="section-head">
        <h2>The law in India</h2>
        <p>The Food Safety and Standards Act, 2006 replaced the older Prevention of Food Adulteration Act, 1954. It created the Food Safety and Standards Authority of India (FSSAI), which sets standards. State food safety officers inspect shops and factories, take samples and send them to notified labs.</p>
      </div>

      <h3 class="table-title">Section 59: punishment for selling unsafe food</h3>
      <div class="table-wrap">
        <table>
          <thead>
            <tr><th scope="col">Result of the unsafe food</th><th scope="col">Imprisonment</th><th scope="col">Fine</th></tr>
          </thead>
          <tbody>
            <tr><td>No injury</td><td>Up to 6 months</td><td>Up to &#8377;1 lakh</td></tr>
            <tr><td>Non-grievous injury</td><td>Up to 1 year</td><td>Up to &#8377;3 lakh</td></tr>
            <tr><td>Grievous injury</td><td>Up to 6 years</td><td>Up to &#8377;5 lakh</td></tr>
            <tr><td>Death</td><td>At least 7 years, up to life</td><td>At least &#8377;10 lakh</td></tr>
          </tbody>
        </table>
      </div>
      <p class="note">This is a summary for awareness. Penalties can be amended, so read the current text of the Act on fssai.gov.in before quoting it.</p>
    </div>
  </section>

  <section class="band" id="report">
    <div class="wrap">
      <div class="section-head">
        <h2>If you find adulterated food</h2>
        <p>Report it. One complaint can lead to a sample being taken from the whole batch.</p>
      </div>
      <ol class="steps">
        <li>
          <h3>Keep the evidence</h3>
          <p>Stop using the food. Keep the pack, the remaining food and the bill.</p>
        </li>
        <li>
          <h3>Photograph it</h3>
          <p>Capture the label, batch number, date and the shop name.</p>
        </li>
        <li>
          <h3>Make the complaint</h3>
          <p>Use the FSSAI Food Safety Connect app, call the toll-free number below, or visit your local Food Safety Officer.</p>
        </li>
        <li>
          <h3>Note the number</h3>
          <p>Save the complaint reference so you can follow up.</p>
        </li>
      </ol>

      <div class="contact">
        <div>
          <p class="mono-label">FSSAI toll-free</p>
          <p class="big">1800-11-2100</p>
        </div>
        <div>
          <p class="mono-label">App</p>
          <p class="big">Food Safety Connect</p>
        </div>
        <div>
          <p class="mono-label">Website</p>
          <p class="big"><a href="https://www.fssai.gov.in" target="_blank" rel="noopener">fssai.gov.in</a></p>
        </div>
      </div>
      <p class="note">Contact details can change. Confirm them on the FSSAI website. Anyone who feels unwell after eating a food should see a doctor first and report second.</p>
    </div>
  </section>

</main>

<footer class="site-footer">
  <div class="wrap foot">
    <p><strong>Milawat Check</strong> is an awareness project. It is not medical or legal advice.</p>
    <p>Further reading: <a href="https://www.fssai.gov.in/book-details.php?bkid=201" target="_blank" rel="noopener">FSSAI DART booklet</a> &middot; <a href="https://www.fssai.gov.in" target="_blank" rel="noopener">FSSAI</a></p>
  </div>
</footer>

<script>
(function () {
  "use strict";

  /* ---------- Data ---------- */
  var ITEMS = [
    {
      cat: "Dairy", food: "Milk", added: "Water",
      test: "Put a drop on a polished, slanting surface such as a steel plate.",
      sign: "The drop runs fast and leaves no white trail. Pure milk moves slowly and leaves a trail.",
      risk: "Lowers nutrition. Dirty water can carry germs."
    },
    {
      cat: "Dairy", food: "Milk", added: "Starch",
      test: "Boil and cool 1 teaspoon of milk. Add 2 to 3 drops of tincture of iodine.",
      sign: "The milk turns blue.",
      risk: "Added to thicken thin milk. Harder to digest and cuts real milk content."
    },
    {
      cat: "Dairy", food: "Milk", added: "Detergent",
      test: "Shake equal parts milk and water hard in a closed bottle.",
      sign: "A thick lather stays for a long time. Pure milk gives only a thin, short-lived foam.",
      risk: "Can irritate the stomach and cause food-poisoning symptoms."
    },
    {
      cat: "Dairy", food: "Paneer and khoa", added: "Starch",
      test: "Boil a crumbled pinch in water, let it cool, then add a few drops of tincture of iodine.",
      sign: "The water turns blue or black.",
      risk: "Reduces protein content and the real value of what you pay for."
    },
    {
      cat: "Spices", food: "Turmeric (haldi)", added: "Metanil yellow, lead chromate",
      test: "Stir a teaspoon into a glass of clear water and wait a few minutes.",
      sign: "Strong yellow streaks keep spreading. Pure turmeric settles and leaves a pale yellow tint.",
      risk: "Metanil yellow is linked to nerve damage. Lead chromate can cause lead poisoning."
    },
    {
      cat: "Spices", food: "Red chilli powder", added: "Brick powder, sand, artificial dye",
      test: "Sprinkle a teaspoon on a glass of water. Then rub a pinch between your fingers.",
      sign: "Colour streaks down at once and grit sinks. The pinch feels gritty.",
      risk: "Grit harms the gut. Some dyes are suspected carcinogens."
    },
    {
      cat: "Spices", food: "Black pepper", added: "Dried papaya seeds",
      test: "Drop a spoonful of whole pepper into a glass of water.",
      sign: "Light, wrinkled seeds float. Real pepper berries sink.",
      risk: "Mostly a cheating issue, but it can upset the stomach in large amounts."
    },
    {
      cat: "Spices", food: "Tea leaves", added: "Used tea, added colour",
      test: "Sprinkle a pinch on a wet white tissue or filter paper.",
      sign: "Coloured spots appear straight away. Genuine tea stains slowly.",
      risk: "Some added colours are not food-safe."
    },
    {
      cat: "Sweeteners", food: "Honey", added: "Sugar or jaggery syrup",
      test: "Add a spoonful of honey to a glass of water without stirring.",
      sign: "It dissolves into the water. Pure honey sinks as a thick lump.",
      risk: "Cheats on cost and sugar content. Matters for diabetics."
    },
    {
      cat: "Sweeteners", food: "Sugar", added: "Chalk powder",
      test: "Dissolve 2 teaspoons in a glass of water.",
      sign: "White powder settles at the bottom and the water looks cloudy.",
      risk: "Chalk can upset the stomach."
    },
    {
      cat: "Sweeteners", food: "Salt", added: "White stone powder, chalk",
      test: "Stir a spoonful into a glass of water.",
      sign: "The water stays cloudy and white sediment remains. Pure salt dissolves clear.",
      risk: "Stomach trouble, and it hides low iodine levels."
    },
    {
      cat: "Oils and ghee", food: "Mustard oil", added: "Argemone oil",
      test: "No safe home test. A lab uses a nitric acid test. Buy branded, sealed oil with an FSSAI licence number.",
      sign: "Not visible at home.",
      risk: "Argemone oil caused epidemic dropsy outbreaks, with swelling, heart and eye problems.",
      lab: true
    },
    {
      cat: "Oils and ghee", food: "Ghee", added: "Starch, mashed potato",
      test: "Heat a teaspoon of ghee until it melts, cool it, then add 2 drops of tincture of iodine.",
      sign: "The ghee turns blue or purple.",
      risk: "Cheats on purity and lowers nutritional value."
    },
    {
      cat: "Fruits and vegetables", food: "Mango and banana", added: "Calcium carbide ripening",
      test: "Look and smell before buying. Do not rely on a quick wash.",
      sign: "Skin is yellow all over but the flesh is hard or sour, with patchy colour and little aroma.",
      risk: "Carbide residue can irritate the gut and may carry traces of toxic impurities.",
      lab: true
    },
    {
      cat: "Fruits and vegetables", food: "Green vegetables", added: "Malachite green dye",
      test: "Rub a wet cotton ball on the surface of a green chilli, pea or capsicum.",
      sign: "The cotton picks up a green colour.",
      risk: "Malachite green is suspected to be harmful with repeated exposure."
    }
  ];

  var CATS = ["All"];
  ITEMS.forEach(function (i) { if (CATS.indexOf(i.cat) === -1) CATS.push(i.cat); });

  var state = { cat: "All", q: "" };

  var chipsEl = document.getElementById("chips");
  var cardsEl = document.getElementById("cards");
  var countEl = document.getElementById("count");
  var qEl = document.getElementById("q");

  function el(tag, cls, text) {
    var n = document.createElement(tag);
    if (cls) n.className = cls;
    if (text != null) n.textContent = text;
    return n;
  }

  function row(dl, label, text, cls) {
    var wrap = document.createElement("div");
    wrap.appendChild(el("dt", null, label));
    wrap.appendChild(el("dd", cls || null, text));
    dl.appendChild(wrap);
  }

  function buildChips() {
    chipsEl.innerHTML = "";
    CATS.forEach(function (c) {
      var b = el("button", "chip", c);
      b.type = "button";
      b.setAttribute("aria-pressed", String(state.cat === c));
      b.addEventListener("click", function () {
        state.cat = c;
        buildChips();
        render();
      });
      chipsEl.appendChild(b);
    });
  }

  function matches(i) {
    if (state.cat !== "All" && i.cat !== state.cat) return false;
    if (!state.q) return true;
    var hay = (i.food + " " + i.added + " " + i.cat + " " + i.test).toLowerCase();
    var q = state.q.toLowerCase();
    var alias = { haldi: "turmeric", mirch: "chilli", doodh: "milk", shahad: "honey", namak: "salt", chini: "sugar", tel: "oil", aam: "mango" };
    if (alias[q]) q = alias[q];
    return hay.indexOf(q) !== -1;
  }

  function render() {
    var list = ITEMS.filter(matches);
    cardsEl.innerHTML = "";
    countEl.textContent = "Showing " + list.length + " of " + ITEMS.length + " tests";

    if (!list.length) {
      cardsEl.appendChild(el("p", "empty", "No test matches that search. Try a food such as milk, turmeric or honey, or pick All."));
      return;
    }

    list.forEach(function (i) {
      var card = el("article", "card");
      var top = el("div", "card-top");
      var title = el("h3", null, i.food);
      top.appendChild(title);
      top.appendChild(el("span", "tag", i.cat));
      card.appendChild(top);

      var dl = document.createElement("dl");
      row(dl, "Commonly added", i.added);
      if (i.lab) {
        var w = document.createElement("div");
        w.appendChild(el("dt", null, "Home test"));
        var dd = document.createElement("dd");
        dd.appendChild(el("span", "lab-flag", "Lab needed"));
        dd.appendChild(document.createTextNode(" " + i.test));
        w.appendChild(dd);
        dl.appendChild(w);
      } else {
        row(dl, "Home test", i.test);
      }
      row(dl, "Suspicious if", i.sign, "sign");
      row(dl, "Why it matters", i.risk, "risk");
      card.appendChild(dl);
      cardsEl.appendChild(card);
    });
  }

  qEl.addEventListener("input", function () {
    state.q = qEl.value.trim();
    render();
  });

  buildChips();
  render();

  /* ---------- Checklist ---------- */
  var boxes = document.querySelectorAll("#checklist input[type=checkbox]");
  var progressEl = document.getElementById("progress");
  function updateProgress() {
    var n = 0;
    boxes.forEach(function (b) { if (b.checked) n++; });
    progressEl.textContent = n + " of " + boxes.length + " checked";
  }
  boxes.forEach(function (b) { b.addEventListener("change", updateProgress); });
  updateProgress();

  /* ---------- Theme ---------- */
  var root = document.documentElement;
  var btn = document.getElementById("themeBtn");

  function systemDark() {
    return window.matchMedia && window.matchMedia("(prefers-color-scheme: dark)").matches;
  }
  function current() {
    var t = root.getAttribute("data-theme");
    if (t === "dark" || t === "light") return t;
    return systemDark() ? "dark" : "light";
  }
  function label() {
    btn.textContent = current() === "dark" ? "Light" : "Dark";
  }

  try {
    var saved = localStorage.getItem("milawat-theme");
    if (saved === "dark" || saved === "light") root.setAttribute("data-theme", saved);
  } catch (e) { /* storage unavailable, use system theme */ }

  label();
  btn.addEventListener("click", function () {
    var next = current() === "dark" ? "light" : "dark";
    root.setAttribute("data-theme", next);
    try { localStorage.setItem("milawat-theme", next); } catch (e) { /* ignore */ }
    label();
  });
})();
</script>
</body>
</html>
