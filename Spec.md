VIRSA — Coming Soon Page · Build Spec
Single-file static site: index.html
No framework, no build step, no dependencies except Google Fonts and Formspree.


1. Project structure
virsa/

├── index.html      ← entire site lives here

└── HERO.mp4        ← video background, place in same folder as index.html


2. Fonts (Google Fonts — load via <link> in <head>)
<link rel="preconnect" href="https://fonts.googleapis.com" />

<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />

<link href="https://fonts.googleapis.com/css2?family=Barlow+Condensed:wght@400;700;900&family=Montserrat:wght@200;300;400;500&display=swap" rel="stylesheet" />

Role
Family
Weight
Display (VIRSA, tagline, countdown numbers)
Barlow Condensed
900
Utility (eyebrow, labels, form, footer)
Montserrat
200–500



3. Design tokens
:root {

  --gold:     #c9a84c;

  --gold-dim: rgba(201,168,76,0.5);

  --white:    #f5f0e8;

  --bg:       #0a0a08;

  --fade:     2.5s;          /* hero cross-fade duration */

}


4. Layers (z-index stack, bottom to top)
z-index
Element
Notes
0
#fallback-bg
CSS radial gradient fallback if video fails
0
#video-bg
<video> — HERO.mp4
1
.vignette
Dark radial vignette overlay
5
.page-stack
All visible UI
10
footer
© 2026 VIRSA, fixed bottom



5. Video background
<div id="fallback-bg"></div>

<video id="video-bg" autoplay muted loop playsinline>

  <source src="HERO.mp4" type="video/mp4" />

</video>

CSS for #video-bg:

position: fixed;

inset: 0;

width: 100%;

height: 100%;

object-fit: cover;

opacity: 0.32;

z-index: 0;

filter: saturate(0.6) sepia(0.3);

Fallback gradient (shown when video fails or is loading):

#fallback-bg {

  position: fixed;

  inset: 0;

  z-index: 0;

  background:

    radial-gradient(ellipse 80% 60% at 28% 38%, rgba(28,52,14,0.9) 0%, transparent 60%),

    radial-gradient(ellipse 65% 55% at 74% 68%, rgba(72,22,6,0.75) 0%, transparent 58%),

    #0a0a08;

}

Vignette overlay:

.vignette {

  position: fixed;

  inset: 0;

  z-index: 1;

  background: radial-gradient(ellipse 120% 120% at 50% 50%, transparent 20%, rgba(0,0,0,0.78) 100%);

  pointer-events: none;

}

JS video error fallback — if HERO.mp4 fails to load, hide the video element (fallback gradient shows through):

document.getElementById('video-bg').addEventListener('error', function() {

  this.style.display = 'none';

});


6. Page layout
The entire UI sits inside .page-stack:

.page-stack {

  position: fixed;

  inset: 0;

  z-index: 5;

  display: flex;

  flex-direction: column;

  align-items: center;

  justify-content: center;

}

Three children stacked vertically, centred:

.hero — animated VIRSA / tagline panels
.divider — thin gold horizontal rule
.bottom — countdown + form (never animated)


7. Hero animation
HTML structure
<div class="hero">

  <!-- Invisible sizer — keeps .hero height stable while both panels are position:absolute -->

  <div class="hero-sizer" aria-hidden="true">

    <p class="eyebrow">Dropping in</p>

    <div class="tagline-text"><span>Roots.</span><span>Rewired.</span></div>

  </div>

  <!-- Panel 1 -->

  <div class="panel" id="panel-virsa">

    <div class="virsa-word">VIRSA</div>

  </div>

  <!-- Panel 2 -->

  <div class="panel" id="panel-tagline">

    <p class="eyebrow">Dropping in</p>

    <h1 class="tagline-text"><span>Roots.</span><span>Rewired.</span></h1>

  </div>

</div>
Panel CSS
.panel {

  position: absolute;

  display: flex;

  flex-direction: column;

  align-items: center;

  justify-content: center;

  text-align: center;

  opacity: 0;

  transition: opacity var(--fade) ease;   /* 2.5s slow fade */

  width: 100%;

  padding: 0 24px;

}

.panel.visible { opacity: 1; }

.hero-sizer {

  visibility: hidden;   /* takes up space but is invisible */

  display: flex;

  flex-direction: column;

  align-items: center;

  padding: 0 24px;

}
Typography
/* VIRSA wordmark */

.virsa-word {

  font-family: 'Barlow Condensed', sans-serif;

  font-weight: 900;

  font-size: clamp(96px, 22vw, 210px);

  color: var(--white);

  letter-spacing: 0.08em;

  line-height: 0.9;

  text-transform: uppercase;

}

/* "DROPPING IN" eyebrow */

.eyebrow {

  font-family: 'Montserrat', sans-serif;

  font-size: clamp(10px, 1.6vw, 13px);

  font-weight: 300;

  letter-spacing: 0.45em;

  color: var(--gold);

  text-transform: uppercase;

  margin-bottom: 10px;

}

/* "ROOTS. REWIRED." */

.tagline-text {

  font-family: 'Barlow Condensed', sans-serif;

  font-weight: 900;

  font-size: clamp(72px, 17vw, 168px);

  color: var(--white);

  line-height: 0.88;

  letter-spacing: 0.04em;

  text-transform: uppercase;

  text-align: center;

}

.tagline-text span { display: block; }
Animation loop (JavaScript)
const pV = document.getElementById('panel-virsa');

const pT = document.getElementById('panel-tagline');

const VIRSA_HOLD   = 6000;   // VIRSA visible for 6 seconds

const TAGLINE_HOLD = 11000;  // Tagline visible for 11 seconds

const FADE_MS      = 2500;   // Must match CSS --fade (2.5s)

function showVirsa() {

  pV.classList.add('visible');

  pT.classList.remove('visible');

  setTimeout(() => {

    pV.classList.remove('visible');          // begin fade out

    setTimeout(showTagline, FADE_MS);        // wait for fade, then show tagline

  }, VIRSA_HOLD);

}

function showTagline() {

  pT.classList.add('visible');

  pV.classList.remove('visible');

  setTimeout(() => {

    pT.classList.remove('visible');          // begin fade out

    setTimeout(showVirsa, FADE_MS);          // wait for fade, then show VIRSA

  }, TAGLINE_HOLD);

}

showVirsa(); // kick off on load

Cycle summary:

0s → VIRSA fades in
6s → VIRSA fades out (2.5s)
8.5s → Tagline fades in
19.5s → Tagline fades out (2.5s)
22s → VIRSA fades in again → repeats


8. Divider
<div class="divider"></div>

.divider {

  width: 40px;

  height: 0.5px;

  background: var(--gold-dim);

  margin: 18px 0 16px;

  flex-shrink: 0;

}


9. Bottom section (static — no animation)
<div class="bottom">

  <!-- countdown -->

  <!-- form -->

</div>

.bottom {

  display: flex;

  flex-direction: column;

  align-items: center;

  gap: 14px;

  width: 100%;

  padding: 0 24px;

}


10. Countdown timer
HTML
<div class="countdown" aria-label="Countdown to drop">

  <div class="count-block">

    <span class="count-num" id="cd-days">00</span>

    <span class="count-label">Days</span>

  </div>

  <span class="count-sep">:</span>

  <div class="count-block">

    <span class="count-num" id="cd-hrs">00</span>

    <span class="count-label">Hrs</span>

  </div>

  <span class="count-sep">:</span>

  <div class="count-block">

    <span class="count-num" id="cd-min">00</span>

    <span class="count-label">Min</span>

  </div>

  <span class="count-sep">:</span>

  <div class="count-block">

    <span class="count-num" id="cd-sec">00</span>

    <span class="count-label">Sec</span>

  </div>

</div>
CSS
.countdown {

  display: flex;

  align-items: flex-start;

  justify-content: center;

  gap: clamp(12px, 3vw, 32px);

}

.count-block {

  display: flex;

  flex-direction: column;

  align-items: center;

  gap: 3px;

}

.count-num {

  font-family: 'Barlow Condensed', sans-serif;

  font-weight: 900;

  font-size: clamp(36px, 7vw, 60px);

  color: var(--white);

  line-height: 1;

  min-width: 2ch;

  text-align: center;

}

.count-label {

  font-family: 'Montserrat', sans-serif;

  font-size: 8px;

  font-weight: 400;

  letter-spacing: 0.28em;

  color: var(--gold-dim);

  text-transform: uppercase;

}

.count-sep {

  font-family: 'Barlow Condensed', sans-serif;

  font-weight: 300;

  font-size: clamp(28px, 5.5vw, 48px);

  color: var(--gold-dim);

  line-height: 1;

  padding-top: 3px;

}
JavaScript
const dropDate = new Date('2027-12-31T00:00:00');

function pad(n) { return String(Math.max(0, n)).padStart(2, '0'); }

function tick() {

  const diff = dropDate - new Date();

  document.getElementById('cd-days').textContent = pad(Math.floor(diff / 86400000));

  document.getElementById('cd-hrs').textContent  = pad(Math.floor((diff % 86400000) / 3600000));

  document.getElementById('cd-min').textContent  = pad(Math.floor((diff % 3600000)  / 60000));

  document.getElementById('cd-sec').textContent  = pad(Math.floor((diff % 60000)    / 1000));

}

tick();

setInterval(tick, 1000);


11. Notify Me form — Formspree integration
Setup
Create a free account at formspree.io
Create a new form → copy the endpoint URL (format: https://formspree.io/f/XXXXXXXX)
Replace YOUR_FORMSPREE_ID in the code below with your actual endpoint
HTML
<div class="form-wrap">

  <form class="form-row" id="notify-form" novalidate>

    <input id="input-name"  type="text"  name="name"  placeholder="Your name"    autocomplete="given-name" />

    <input id="input-email" type="email" name="email" placeholder="Email address" autocomplete="email"      />

    <button type="submit" id="submit-btn">Notify me</button>

  </form>

  <div class="form-error" id="form-error">

    <span class="form-error-icon">!</span>

    <span id="form-error-msg"></span>

  </div>

</div>

<p class="form-success" id="form-success">You're on the list. Stay close.</p>

Note: Add name="name" and name="email" attributes to inputs — Formspree uses these as field labels in your dashboard.
CSS
.form-wrap {

  position: relative;

  width: 100%;

  max-width: 520px;

}

.form-row {

  display: flex;

  gap: 8px;

  width: 100%;

  align-items: stretch;

}

.form-row input {

  background: rgba(255,255,255,0.07);

  border: 0.5px solid rgba(201,168,76,0.28);

  border-radius: 2px;

  padding: 13px 15px;

  font-family: 'Montserrat', sans-serif;

  font-size: 11px;

  font-weight: 300;

  letter-spacing: 0.07em;

  color: var(--white);

  outline: none;

  transition: border-color 0.2s, background 0.2s;

}

#input-name  { flex: 0 0 110px; }   /* narrow fixed width */

#input-email { flex: 1 1 auto; }    /* stretches to fill */

.form-row input::placeholder { color: rgba(245,240,232,0.28); }

.form-row input:focus {

  border-color: var(--gold);

  background: rgba(255,255,255,0.1);

}

.form-row button {

  flex: 0 0 auto;

  background: var(--gold);

  color: #0a0a08;

  border: none;

  border-radius: 2px;

  padding: 13px 22px;

  font-family: 'Montserrat', sans-serif;

  font-size: 10px;

  font-weight: 500;

  letter-spacing: 0.28em;

  text-transform: uppercase;

  cursor: pointer;

  white-space: nowrap;

  transition: background 0.2s, transform 0.12s;

}

.form-row button:hover  { background: #dfc060; transform: translateY(-1px); }

.form-row button:active { transform: translateY(0); }

.form-row button:disabled { opacity: 0.5; cursor: not-allowed; transform: none; }

/* Error — absolutely positioned, takes NO layout space, nothing above it moves */

.form-error {

  display: none;

  position: absolute;

  top: calc(100% + 8px);

  left: 0;

  right: 0;

  font-family: 'Montserrat', sans-serif;

  font-size: 10px;

  font-weight: 300;

  letter-spacing: 0.15em;

  color: rgba(201,168,76,0.75);

  text-transform: uppercase;

  align-items: center;

  gap: 8px;

}

.form-error.visible { display: flex; }

.form-error-icon {

  width: 16px;

  height: 16px;

  border: 1px solid rgba(201,168,76,0.55);

  border-radius: 50%;

  display: flex;

  align-items: center;

  justify-content: center;

  flex-shrink: 0;

  font-size: 10px;

  color: rgba(201,168,76,0.8);

  line-height: 1;

}

input.error-field {

  border-color: rgba(201,168,76,0.65) !important;

  background: rgba(201,168,76,0.04) !important;

}

.form-success {

  display: none;

  font-family: 'Montserrat', sans-serif;

  font-size: 11px;

  font-weight: 300;

  letter-spacing: 0.3em;

  color: var(--gold);

  text-transform: uppercase;

}
JavaScript — validation + Formspree fetch
const FORMSPREE_URL = 'https://formspree.io/f/YOUR_FORMSPREE_ID'; // ← replace this

function showError(msg) {

  document.getElementById('form-error-msg').textContent = msg;

  document.getElementById('form-error').classList.add('visible');

}

function clearErrors() {

  document.getElementById('input-name').classList.remove('error-field');

  document.getElementById('input-email').classList.remove('error-field');

  document.getElementById('form-error').classList.remove('visible');

}

// Clear errors when user starts correcting a field

['input-name', 'input-email'].forEach(id => {

  document.getElementById(id).addEventListener('focus', clearErrors);

});

document.getElementById('notify-form').addEventListener('submit', async function(e) {

  e.preventDefault();

  clearErrors();

  const name     = document.getElementById('input-name').value.trim();

  const email    = document.getElementById('input-email').value.trim();

  const emailOk  = /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);

  const btn      = document.getElementById('submit-btn');

  // Client-side validation — errors stay visible until user fixes and resubmits

  if (!name && !email) {

    document.getElementById('input-name').classList.add('error-field');

    document.getElementById('input-email').classList.add('error-field');

    showError('Enter your name and email to continue');

    return;

  }

  if (!name) {

    document.getElementById('input-name').classList.add('error-field');

    showError('Your name is missing');

    return;

  }

  if (!email || !emailOk) {

    document.getElementById('input-email').classList.add('error-field');

    showError(!email ? 'Your email is missing' : "That email doesn't look right");

    return;

  }

  // Submit to Formspree

  btn.disabled = true;

  btn.textContent = '...';

  try {

    const res = await fetch(FORMSPREE_URL, {

      method: 'POST',

      headers: { 'Accept': 'application/json', 'Content-Type': 'application/json' },

      body: JSON.stringify({ name, email })

    });

    if (res.ok) {

      document.getElementById('notify-form').style.display = 'none';

      document.getElementById('form-error').style.display  = 'none';

      document.getElementById('form-success').style.display = 'block';

    } else {

      btn.disabled = false;

      btn.textContent = 'Notify me';

      showError('Something went wrong — try again');

    }

  } catch {

    btn.disabled = false;

    btn.textContent = 'Notify me';

    showError('No connection — try again');

  }

});


12. Footer
<p class="footer-copy">© 2026 VIRSA</p>

.footer-copy {

  position: fixed;

  bottom: 18px;

  left: 0;

  right: 0;

  text-align: center;

  z-index: 10;

  font-family: 'Montserrat', sans-serif;

  font-size: 9px;

  font-weight: 300;

  letter-spacing: 0.3em;

  color: rgba(201,168,76,0.25);

  text-transform: uppercase;

}


13. Mobile breakpoints
@media (max-width: 480px) {

  #input-name { flex: 0 0 85px; }

  .form-row button { padding: 13px 14px; letter-spacing: 0.15em; }

  .divider { margin: 14px 0 12px; }

}

@media (prefers-reduced-motion: reduce) {

  .panel { transition: none; }

}

