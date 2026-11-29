<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#030609">
<title>Earth & Space Observatory</title>
<style>
* { box-sizing: border-box; }
:root {
  color-scheme: dark;
  --text: #e2e8f0;
  --muted: #94a3b8;
  --cyan: #38bdf8;
  --panel: rgba(12,18,28,.78);
  --line: rgba(71, 105, 140, .32);
}
body {
  margin: 0; min-height: 100vh; padding: 25px;
  background: radial-gradient(ellipse at 50% 25%, #101e32 0%, #070d17 48%, #030609 100%);
  color: var(--text); font-family: system-ui, sans-serif;
}
.homepage { max-width: 1500px; margin: auto; }
.clock-panel { text-align: center; padding: 30px 15px 15px; }
.clock {
  font-size: clamp(3rem, 7vw, 5.5rem); font-weight: 300;
  letter-spacing: 5px; color: #7dd3fc; font-variant-numeric: tabular-nums;
  text-shadow: 0 0 30px rgba(56,189,248,.25);
}
.clock-date { color: var(--muted); margin-top: 8px; letter-spacing: 2px; }
.clock-label { color: #64748b; font-size: .7rem; letter-spacing: 4px; margin-top: 12px; }
.local-clock { color: #64748b; margin-top: 8px; font-size: .85rem; }
.search-container { max-width: 650px; margin: 30px auto 55px; position: relative; }
.search-container input {
  width: 100%; padding: 17px 55px 17px 22px; border-radius: 40px;
  border: 1px solid #263c55; background: rgba(12,22,36,.9);
  color: white; outline: none; font-size: 1rem; box-shadow: 0 0 25px rgba(56,189,248,.06);
}
.search-container input:focus { border-color: var(--cyan); box-shadow: 0 0 25px rgba(56,189,248,.15); }
.search-container button {
  position: absolute; right: 8px; top: 7px; height: 40px; width: 40px;
  border: 0; border-radius: 50%; background: #0ea5e9; color: white;
  font-size: 19px; cursor: pointer;
}
.dashboard { display: grid; grid-template-columns: 1fr 1fr; gap: 35px; align-items: start; }
.panel { text-align: center; min-width: 0; }
h2 {
  color: var(--muted); font-size: .9rem; font-weight: 500;
  letter-spacing: 3px; margin: 0 0 25px;
}
.earth-stage {
  width: min(100%, 570px); aspect-ratio: 1; margin: auto; position: relative;
  display: grid; place-items: center; isolation: isolate;
}
.earth-stage::before {
  content: ""; position: absolute; inset: 2%;
  border-radius: 50%;
  background: radial-gradient(circle, transparent 58%, rgba(72,174,255,.12) 68%, rgba(28,126,255,.20) 73%, transparent 79%);
  filter: blur(12px); z-index: -1; animation: atmosphere 8s ease-in-out infinite alternate;
}
.earth-stage::after {
  content: ""; position: absolute; inset: 4%; border-radius: 50%;
  box-shadow: 0 0 35px rgba(55,150,255,.22), 0 0 95px rgba(40,130,255,.12);
  pointer-events: none;
}
#earth-view {
  width: 90%; height: 90%; object-fit: contain; border-radius: 50%;
  display: block; filter: saturate(1.07) contrast(1.04);
  background: radial-gradient(circle, #071323, #02050a 70%);
}
@keyframes atmosphere {
  from { opacity: .65; transform: scale(.985); }
  to { opacity: 1; transform: scale(1.025); }
}
.capture-time { color: var(--muted); font-size: .85rem; margin-top: 22px; }
.status { color: #64748b; font-size: .75rem; margin-top: 8px; }
.source-note { color: #52647a; font-size: .72rem; margin: 8px auto 0; max-width: 520px; line-height: 1.5; }
.moon-panel, .missions-panel {
  background: var(--panel); border: 1px solid #1e293b; border-radius: 18px;
  padding: 20px; box-shadow: 0 10px 40px rgba(0,0,0,.2);
}
.moon-visual {
  min-height: 300px; display: grid; place-items: center;
  background: radial-gradient(ellipse at center, rgba(30,54,82,.25), transparent 68%);
}
#moon-image {
  width: min(300px, 82%); aspect-ratio: 1; object-fit: contain;
  border-radius: 50%; display: block; filter: drop-shadow(0 0 22px rgba(210,225,255,.18));
  background: radial-gradient(circle, #172235, #05080d 72%);
}
.moon-image-status { color: #64748b; font-size: .72rem; margin-top: 10px; min-height: 1.2em; }
.moon-info { padding-top: 12px; }
#moon-name { font-size: 1.2rem; color: var(--cyan); font-weight: 600; }
#moon-illumination, #moon-age { color: var(--muted); font-size: .85rem; margin-top: 7px; }
.moon-source { color: #64748b; font-size: .72rem; margin-top: 12px; line-height: 1.5; }


/* SOLAR SYSTEM POSITION MAPS */
.solar-section { margin-top: 58px; }
.solar-heading { text-align: center; margin-bottom: 20px; }
.solar-heading h2 { margin-bottom: 8px; }
.solar-subtitle { color: #64748b; font-size: .8rem; line-height: 1.5; }
.solar-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 18px; }
.solar-card {
  min-width: 0; padding: 18px; border-radius: 17px;
  background: linear-gradient(150deg, rgba(13,25,42,.94), rgba(5,10,18,.96));
  border: 1px solid var(--line); box-shadow: 0 12px 36px rgba(0,0,0,.2);
}
.solar-card h3 { margin: 0 0 5px; color: #cbd5e1; font-size: .86rem; font-weight: 600; letter-spacing: 2px; text-align: center; }
.solar-card-subtitle { color: #64748b; text-align: center; font-size: .7rem; margin-bottom: 12px; }
.solar-canvas-wrap { width: 100%; aspect-ratio: 1.28; min-height: 250px; }
.solar-canvas { display: block; width: 100%; height: 100%; }
.solar-legend { display: flex; flex-wrap: wrap; justify-content: center; gap: 8px 14px; margin-top: 10px; color: #94a3b8; font-size: .7rem; }
.legend-item { display: inline-flex; align-items: center; gap: 6px; }
.legend-dot { display: inline-block; width: 8px; height: 8px; border-radius: 50%; }
.legend-diamond { display: inline-block; width: 8px; height: 8px; background: #fbbf24; transform: rotate(45deg); }
.solar-status { text-align: center; color: #64748b; font-size: .72rem; margin-top: 13px; min-height: 1.2em; }
.solar-footnote { max-width: 1000px; margin: 14px auto 0; color: #52647a; font-size: .7rem; line-height: 1.55; text-align: center; }
.mission-priority-heading { grid-column: 1 / -1; color: #fbbf24; font-size: .72rem; letter-spacing: 2px; padding: 8px 2px 0; border-top: 1px solid rgba(251,191,36,.25); }
.mission-standard-heading { grid-column: 1 / -1; color: #94a3b8; font-size: .72rem; letter-spacing: 2px; padding: 12px 2px 0; border-top: 1px solid var(--line); }
.mission-card.deep-space { border-color: rgba(251,191,36,.42); box-shadow: inset 3px 0 0 rgba(251,191,36,.75); }
.priority-tag { display: inline-block; color: #fbbf24; border: 1px solid rgba(251,191,36,.35); border-radius: 20px; padding: 3px 7px; font-size: .61rem; letter-spacing: 1px; margin-top: 8px; }
.mission-destination { color: #a5b4fc; }
@media(max-width: 900px) { .solar-grid { grid-template-columns: 1fr; } .solar-canvas-wrap { aspect-ratio: 1.35; } }

.missions-section { margin-top: 55px; }
.missions-heading { display: flex; justify-content: space-between; align-items: end; gap: 15px; margin-bottom: 20px; }
.missions-heading h2 { margin: 0 0 7px; text-align: left; }
.missions-subtitle { color: #64748b; font-size: .8rem; }
.mission-updated { color: #64748b; font-size: .72rem; text-align: right; }
.mission-list { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 14px; }
.mission-card {
  background: linear-gradient(145deg, rgba(15,29,47,.9), rgba(7,13,23,.9));
  border: 1px solid var(--line); border-radius: 14px; padding: 17px;
  display: grid; grid-template-columns: 1fr auto; gap: 12px; min-width: 0;
}
.mission-title { font-weight: 650; line-height: 1.35; overflow-wrap: anywhere; }
.mission-provider { color: #8496ab; font-size: .76rem; margin-top: 5px; }
.mission-timer {
  color: #7dd3fc; font-size: .92rem; font-weight: 650; text-align: right;
  font-variant-numeric: tabular-nums; white-space: nowrap;
}
.mission-timer small { display: block; color: #64748b; font-size: .65rem; font-weight: 400; margin-top: 4px; }
.mission-meta { color: #64748b; font-size: .72rem; margin-top: 12px; grid-column: 1 / -1; }
.mission-status { color: #a5b4fc; }
.mission-link { color: inherit; text-decoration: none; }
.mission-link:hover .mission-title { color: var(--cyan); }
.empty-state { grid-column: 1 / -1; color: var(--muted); padding: 25px; text-align: center; border: 1px dashed var(--line); border-radius: 12px; }
.footer { text-align: center; color: #475569; font-size: .7rem; letter-spacing: 2px; margin-top: 65px; padding-bottom: 20px; }
@media(max-width: 800px) {
  body { padding: 15px; }
  .clock-panel { padding-top: 20px; }
  .search-container { margin: 25px auto 40px; }
  .dashboard { grid-template-columns: 1fr; gap: 45px; }
  .earth-stage { width: min(100%, 500px); }
  .mission-list { grid-template-columns: 1fr; }
  .missions-heading { align-items: start; flex-direction: column; }
  .mission-updated { text-align: left; }
}
@media(max-width: 420px) {
  .mission-card { grid-template-columns: 1fr; }
  .mission-timer { text-align: left; }
}
</style>
</head>
<body>
<main class="homepage">
  <section class="clock-panel">
    <div id="live-clock" class="clock">Loading...</div>
    <div id="utc-date" class="clock-date"></div>
    <div class="clock-label">UNIVERSAL COORDINATED TIME</div>
    <div id="local-clock" class="local-clock"></div>
  </section>

  <form class="search-container" onsubmit="searchWeb(event)">
    <input id="search-input" type="search" placeholder="Search the universe..." aria-label="Search the web">
    <button type="submit" aria-label="Search">⌕</button>
  </form>

  <section class="dashboard">
    <section class="panel earth-panel">
      <h2>NASA DSCOVR EARTH VIEW</h2>
      <div class="earth-stage">
        <img id="earth-view" alt="Latest full-disc Earth photograph from NASA's DSCOVR EPIC camera">
      </div>
      <div id="timestamp" class="capture-time">Retrieving latest Earth photograph...</div>
      <div id="earth-status" class="status">Connecting to NASA EPIC...</div>
      <p class="source-note">Full-disc natural-colour imagery from DSCOVR, approximately one million miles from Earth. Europe is visible when it lies on the sunlit face shown in the latest frame; the satellite view cannot keep one continent centred continuously.</p>
    </section>

    <section class="panel">
      <h2>LIVE MOON PHASE TRACKER</h2>
      <div class="moon-panel">
        <div class="moon-visual">
          <img id="moon-image" alt="NASA photorealistic visualization showing the Moon as it appears at the current time" loading="lazy">
        </div>
        <div class="moon-info">
          <div id="moon-name">Calculating...</div>
          <div id="moon-illumination"></div>
          <div id="moon-age"></div>
          <div id="moon-image-status" class="moon-image-status">Loading NASA lunar imagery...</div>
          <div class="moon-source">NASA's phase-accurate lunar imagery; if the live image fails, an archived NASA frame with a matching phase is used.</div>
        </div>
      </div>
    </section>
  </section>

  <section class="solar-section" aria-labelledby="solar-title">
    <div class="solar-heading">
      <h2 id="solar-title">LIVE SOLAR SYSTEM POSITION TRACKER</h2>
      <div class="solar-subtitle">Sun-centred ecliptic projection · JPL approximate planetary ephemerides + optional live spacecraft vectors</div>
    </div>
    <div class="solar-grid">
      <article class="solar-card">
        <h3>INNER SOLAR SYSTEM</h3>
        <div class="solar-card-subtitle">Mercury · Venus · Earth · Mars · nearby spacecraft</div>
        <div class="solar-canvas-wrap"><canvas id="inner-solar-map" class="solar-canvas" width="1000" height="780" aria-label="Top-down map of the inner Solar System"></canvas></div>
        <div class="solar-legend" id="inner-solar-legend"></div>
        <div class="solar-status" id="inner-solar-status">Waiting for JPL Horizons data...</div>
      </article>
      <article class="solar-card">
        <h3>OUTER SOLAR SYSTEM</h3>
        <div class="solar-card-subtitle">Jupiter · Saturn · Uranus · Neptune · distant spacecraft</div>
        <div class="solar-canvas-wrap"><canvas id="outer-solar-map" class="solar-canvas" width="1000" height="780" aria-label="Top-down map of the outer Solar System"></canvas></div>
        <div class="solar-legend" id="outer-solar-legend"></div>
        <div class="solar-status" id="outer-solar-status">Waiting for JPL Horizons data...</div>
      </article>
    </div>
    <p class="solar-footnote">Planet markers use JPL's approximate Keplerian orbital elements (valid for 3000 BC–3000 AD); spacecraft markers, when available, use current JPL Horizons vectors. Orbital circles are reference guides based on mean orbital distances, not exact paths. Probe markers are placed at their actual heliocentric positions, even when travelling toward a more distant destination.</p>
  </section>

  <section class="missions-section">
    <div class="missions-heading">
      <div>
        <h2>SPACE MISSIONS & RECENT LAUNCHES</h2>
        <div class="missions-subtitle">Deep-space and lunar missions first · then Earth-orbit launches, newest first</div>
      </div>
      <div id="missions-updated" class="mission-updated">Loading mission data...</div>
    </div>
    <div id="mission-list" class="mission-list">
      <div class="empty-state">Retrieving recent launch records...</div>
    </div>
    <p class="source-note">Launch records supplied by The Space Devs Launch Library. Deep-space priority is based on the mission target body and orbit classification in the launch record. Elapsed timers indicate time since launch, not the operational age or remaining lifetime of each spacecraft. This is a recent-launch feed, not a verified list of currently operational spacecraft.</p>
  </section>

  <footer class="footer">EARTH & SPACE OBSERVATORY | NASA EPIC & LUNAR MONITOR</footer>
</main>

<script>
/* SEARCH */
function searchWeb(event) {
  event.preventDefault();
  const query = document.getElementById("search-input").value.trim();
  if (query) {
    window.open("https://www.google.com/search?q=" + encodeURIComponent(query), "_blank", "noopener,noreferrer");
  }
}

/* CLOCK */
function updateClock() {
  const now = new Date();
  document.getElementById("live-clock").textContent =
    new Intl.DateTimeFormat("en-GB", {
      timeZone: "UTC", hour: "2-digit", minute: "2-digit", second: "2-digit", hour12: false
    }).format(now);
  document.getElementById("utc-date").textContent =
    new Intl.DateTimeFormat("en-GB", {
      timeZone: "UTC", weekday: "long", day: "numeric", month: "long", year: "numeric"
    }).format(now);
  document.getElementById("local-clock").textContent =
    "LOCAL TIME: " + new Intl.DateTimeFormat(undefined, {
      hour: "2-digit", minute: "2-digit", second: "2-digit", hour12: false
    }).format(now);
}

/* NASA DSCOVR EPIC EARTH IMAGERY */
const EPIC_API = "https://epic.gsfc.nasa.gov/api/natural";
const EARTH_REFRESH_MS = 30 * 60 * 1000;
const earthImage = document.getElementById("earth-view");
const earthTimestamp = document.getElementById("timestamp");
const earthStatus = document.getElementById("earth-status");

function formatUTC(date) {
  return new Intl.DateTimeFormat("en-GB", {
    timeZone: "UTC", year: "numeric", month: "short", day: "2-digit",
    hour: "2-digit", minute: "2-digit", second: "2-digit", hour12: false
  }).format(date);
}
function formatLocal(date) {
  return new Intl.DateTimeFormat(undefined, {
    hour: "2-digit", minute: "2-digit", second: "2-digit", hour12: false
  }).format(date);
}

async function loadEarth() {
  earthStatus.textContent = "Retrieving latest NASA EPIC image metadata...";
  try {
    const response = await fetch(EPIC_API, { cache: "no-store" });
    if (!response.ok) throw new Error("NASA EPIC metadata request failed (" + response.status + ")");
    const frames = await response.json();
    if (!Array.isArray(frames) || frames.length === 0) throw new Error("No recent natural-colour frames were returned");

    // Use the newest frame in the response.
    const frame = frames.reduce((latest, item) =>
      new Date(item.date) > new Date(latest.date) ? item : latest, frames[0]);

    const date = frame.date.slice(0, 10).split("-");
    const imageUrl = `https://epic.gsfc.nasa.gov/archive/natural/${date[0]}/${date[1]}/${date[2]}/jpg/${frame.image}.jpg`;

    const preload = new Image();
    preload.onload = () => {
      earthImage.src = imageUrl;
      const capture = new Date(frame.date.endsWith("Z") ? frame.date : frame.date + "Z");
      earthTimestamp.textContent = "IMAGE TIME: " + formatUTC(capture) + " UTC | " + formatLocal(capture) + " LOCAL";
      earthStatus.textContent = "Latest available DSCOVR EPIC natural-colour image loaded";
    };
    preload.onerror = () => {
      earthStatus.textContent = "The latest image could not be loaded. Retrying shortly.";
    };
    preload.src = imageUrl;
  } catch (error) {
    console.error("Earth imagery error:", error);
    earthStatus.textContent = "NASA EPIC unavailable: " + error.message;
  }
}

/* NASA DIAL-A-MOON: LIVE IMAGE + LOCAL PHASE BACKUP
   NASA's endpoint requires YYYY-MM-DDTHH:MM. Its "phase" field is already
   an illumination percentage (0=new, 100=full), not an angle. */
const moonImage = document.getElementById("moon-image");
const moonImageStatus = document.getElementById("moon-image-status");
let moonNeedsRetry = false;

function localMoonEstimate(date) {
  const reference = Date.UTC(2000, 0, 6, 18, 14);
  const synodicMonth = 29.530588853;
  const age = ((date.getTime() - reference) / 86400000 % synodicMonth + synodicMonth) % synodicMonth;
  const phase = age / synodicMonth;
  const illumination = (1 - Math.cos(2 * Math.PI * phase)) * 50;
  let name;
  if (age < 1.1 || age >= 28.4) name = "New Moon";
  else if (age < 6.4) name = "Waxing Crescent";
  else if (age < 8.2) name = "First Quarter";
  else if (age < 13.8) name = "Waxing Gibbous";
  else if (age < 15.8) name = "Full Moon";
  else if (age < 21.3) name = "Waning Gibbous";
  else if (age < 23.1) name = "Last Quarter";
  else name = "Waning Crescent";
  return { age, illumination, name };
}
function showLocalMoonPhase() {
  const moon = localMoonEstimate(new Date());
  document.getElementById("moon-name").textContent = moon.name;
  document.getElementById("moon-illumination").textContent =
    `${moon.illumination.toFixed(1)}% illuminated (local estimate)`;
  document.getElementById("moon-age").textContent =
    `Moon age: ${moon.age.toFixed(2)} days`;
}

const NASA_MOON_ARCHIVE_2026 =
  "https://svs.gsfc.nasa.gov/vis/a000000/a005500/a005587/frames/730x730_1x1_30p/moon.";
const LUNAR_SYNODIC_MONTH = 29.530588853;

// NASA publishes 8,760 hourly Moon frames for 2026. Choose the archived frame
// whose illuminated fraction and waxing/waning direction best match the
// locally calculated current phase. These are photorealistic NASA renderings
// built from Lunar Reconnaissance Orbiter terrain data, not generic drawings.
function findArchivedMoonFrame(target) {
  let bestFrame = 1;
  let bestScore = Infinity;
  const targetWaxing = target.age < LUNAR_SYNODIC_MONTH / 2;
  for (let hour = 0; hour < 8760; hour++) {
    const date = new Date(Date.UTC(2026, 0, 1, hour));
    const candidate = localMoonEstimate(date);
    const sameDirection = (candidate.age < LUNAR_SYNODIC_MONTH / 2) === targetWaxing;
    const illuminationError = Math.abs(candidate.illumination - target.illumination);
    let ageError = Math.abs(candidate.age - target.age);
    ageError = Math.min(ageError, LUNAR_SYNODIC_MONTH - ageError);
    const score = illuminationError + (sameDirection ? 0 : 100) + ageError * 0.15;
    if (score < bestScore) {
      bestScore = score;
      bestFrame = hour + 1;
    }
  }
  return bestFrame;
}
function loadMoonFallback(ageOverride, illuminationOverride) {
  moonNeedsRetry = true;
  const local = localMoonEstimate(new Date());
  const target = {
    age: Number.isFinite(Number(ageOverride)) ? Number(ageOverride) : local.age,
    illumination: Number.isFinite(Number(illuminationOverride))
      ? Number(illuminationOverride) : local.illumination
  };
  // Guard against impossible/inconsistent API values; the local estimate
  // determines waxing/waning direction and is the fallback if age is invalid.
  if (target.age < 0 || target.age >= LUNAR_SYNODIC_MONTH) target.age = local.age;
  if (target.illumination < 0 || target.illumination > 100) {
    target.illumination = local.illumination;
  }
  const frame = findArchivedMoonFrame(target);
  const frameName = `moon.${String(frame).padStart(4, "0")}.jpg`;
  const archiveUrl = NASA_MOON_ARCHIVE_2026 + String(frame).padStart(4, "0") + ".jpg";
  moonImage.onload = () => {
    moonImageStatus.textContent =
      `NASA live image unavailable; showing a phase-matched archived NASA lunar frame (${frameName}, 2026).`;
  };
  moonImage.onerror = () => {
    moonImageStatus.textContent =
      "NASA lunar image sources are unavailable; phase and illumination text remain available.";
  };
  moonImage.src = archiveUrl;
  moonImage.alt =
    `${local.name}, approximately ${local.illumination.toFixed(1)} percent illuminated; archived NASA photorealistic lunar terrain rendering, 2026`;
}
async function updateMoonPhase() {
  moonNeedsRetry = false;
  showLocalMoonPhase(); // Always show phase and illumination, even if NASA is offline.
  moonImageStatus.textContent = "Loading NASA's current lunar image...";
  const now = new Date();
  const stamp =
    `${now.getUTCFullYear()}-${String(now.getUTCMonth()+1).padStart(2,"0")}-` +
    `${String(now.getUTCDate()).padStart(2,"0")}T` +
    `${String(now.getUTCHours()).padStart(2,"0")}:00`;
  const apiUrl = `https://svs.gsfc.nasa.gov/api/dialamoon/${stamp}`;

  try {
    const response = await fetch(apiUrl, { cache: "no-store" });
    if (!response.ok) throw new Error(`NASA Moon service returned HTTP ${response.status}`);
    const data = await response.json();
    const imageUrl = data?.image?.url;
    if (!imageUrl || !/^https:\/\//i.test(imageUrl)) {
      throw new Error("NASA did not return a valid lunar image URL");
    }

    const age = Number(data.age);
    const illumination = Number(data.phase); // NASA defines this as percent illuminated.
    const localEstimate = localMoonEstimate(now);
    if (Number.isFinite(illumination) &&
        Math.abs(illumination - localEstimate.illumination) > 18) {
      console.warn("NASA Moon phase and local estimate disagree; avoiding a potentially mismatched image.");
      loadMoonFallback(localEstimate.age, localEstimate.illumination);
      moonImageStatus.textContent =
        "NASA phase/image data did not match the local estimate; showing a phase-matched archived NASA lunar frame.";
      return;
    }

    const preload = new Image();
    preload.onload = () => {
      moonNeedsRetry = false;
      moonImage.src = imageUrl;
      moonImage.alt = data.image.alt_text || `NASA Moon image for ${stamp} UTC`;
      if (Number.isFinite(age)) {
        const lunarReference = Date.UTC(2000, 0, 6, 18, 14);
        const phaseName = localMoonEstimate(new Date(lunarReference + age * 86400000)).name;
        document.getElementById("moon-name").textContent = phaseName;
        document.getElementById("moon-age").textContent = `Moon age: ${age.toFixed(2)} days`;
      }
      if (Number.isFinite(illumination)) {
        document.getElementById("moon-illumination").textContent =
          `${illumination.toFixed(1)}% illuminated`;
      }
      moonImageStatus.textContent = `NASA phase-accurate image: ${data.time || stamp} UTC`;
    };
    preload.onerror = () => {
      loadMoonFallback(
        Number.isFinite(age) ? age : localEstimate.age,
        Number.isFinite(illumination) ? illumination : localEstimate.illumination
      );
    };
    preload.src = imageUrl;
  } catch (error) {
    console.warn("NASA Dial-A-Moon unavailable; using archived NASA lunar frame:", error);
    loadMoonFallback();
  }
}

/* SPACE LAUNCHES: PRIORITISE MISSIONS BEYOND EARTH ORBIT */
// LL2 v2.3.0 returns mission as an object. Deep-space classification uses
// the mission orbit's target celestial body, with orbit-name fallbacks.
const LAUNCH_API = "https://ll.thespacedevs.com/2.3.0/launches/previous/?limit=100&ordering=-net&mode=detailed&format=json";
const launchRecords = [];
const missionList = document.getElementById("mission-list");
const missionUpdated = document.getElementById("missions-updated");

function escapeHTML(value) {
  return String(value ?? "").replace(/[&<>"']/g, char => ({
    "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;"
  })[char]);
}
function elapsedText(launchDate) {
  const seconds = Math.max(0, Math.floor((Date.now() - launchDate.getTime()) / 1000));
  const days = Math.floor(seconds / 86400);
  const hours = Math.floor((seconds % 86400) / 3600);
  const minutes = Math.floor((seconds % 3600) / 60);
  const secs = seconds % 60;
  return `${days}d ${String(hours).padStart(2,"0")}:${String(minutes).padStart(2,"0")}:${String(secs).padStart(2,"0")}`;
}
function getMissionDetails(launch) {
  const mission = Array.isArray(launch.mission) ? launch.mission[0] : launch.mission;
  const orbit = mission?.orbit || {};
  const body = orbit.celestial_body?.name || orbit.celestial_body_name || "";
  const orbitName = orbit.name || "";
  const destinationText = `${body} ${orbitName} ${mission?.name || ""} ${mission?.description || ""}`.toLowerCase();
  const beyondEarth = (body && body.toLowerCase() !== "earth") ||
    /lunar|moon|trans.?lunar|cislunar|heliocentric|interplanetary|escape trajectory|mars|jupiter|saturn|venus transfer|mercury transfer|deep.space|solar orbit/.test(destinationText);
  return {
    missionName: mission?.name || "",
    orbitName,
    body,
    deepSpace: Boolean(beyondEarth),
    destination: body || orbitName || (beyondEarth ? "Beyond Earth orbit" : "Earth orbit / destination not specified")
  };
}
function renderMissionCard(launch) {
  const date = new Date(launch.net);
  const name = launch.name || "Unnamed launch";
  const provider = launch.launch_service_provider?.name || "Launch provider not listed";
  const details = getMissionDetails(launch);
  const location = launch.pad?.location?.name || launch.pad?.name || "";
  const status = launch.status?.name || "Launch recorded";
  const rawUrl = launch.url || "https://thespacedevs.com/llapi";
  const href = /^https:\/\//i.test(rawUrl) ? rawUrl : "https://thespacedevs.com/llapi";
  return `
    <article class="mission-card ${details.deepSpace ? "deep-space" : ""}">
      <div>
        <a class="mission-link" href="${escapeHTML(href)}" target="_blank" rel="noopener noreferrer">
          <div class="mission-title">${escapeHTML(name)}</div>
        </a>
        <div class="mission-provider">${escapeHTML(provider)}</div>
        ${details.deepSpace ? '<span class="priority-tag">★ HIGH PRIORITY · BEYOND EARTH ORBIT</span>' : ""}
      </div>
      <div class="mission-timer" data-launch-time="${date.getTime()}">${elapsedText(date)}<small>ELAPSED SINCE LAUNCH</small></div>
      <div class="mission-meta">
        ${details.missionName ? escapeHTML(details.missionName) + " · " : ""}
        <span class="mission-destination">${escapeHTML(details.destination)}</span>
        ${location ? " · " + escapeHTML(location) : ""}
        · ${escapeHTML(date.toLocaleString())}
        <span class="mission-status"> · ${escapeHTML(status)}</span>
      </div>
    </article>`;
}
function renderMissions() {
  const deep = launchRecords.filter(item => getMissionDetails(item).deepSpace)
    .sort((a,b) => Date.parse(b.net) - Date.parse(a.net));
  const earth = launchRecords.filter(item => !getMissionDetails(item).deepSpace)
    .sort((a,b) => Date.parse(b.net) - Date.parse(a.net));
  const parts = [];
  if (deep.length) {
    parts.push(`<div class="mission-priority-heading">★ HIGH PRIORITY — LUNAR & DEEP-SPACE MISSIONS (${deep.length})</div>`);
    parts.push(...deep.map(renderMissionCard));
  }
  if (earth.length) {
    parts.push(`<div class="mission-standard-heading">EARTH-ORBIT & OTHER LAUNCHES (${earth.length})</div>`);
    parts.push(...earth.map(renderMissionCard));
  }
  if (!parts.length) {
    missionList.innerHTML = '<div class="empty-state">No launch records are currently available.</div>';
  } else {
    missionList.innerHTML = parts.join("");
  }
}
function updateMissionTimers() {
  document.querySelectorAll(".mission-timer[data-launch-time]").forEach(node => {
    const launchDate = new Date(Number(node.dataset.launchTime));
    node.innerHTML = `${elapsedText(launchDate)}<small>ELAPSED SINCE LAUNCH</small>`;
  });
}
async function loadMissions() {
  missionUpdated.textContent = "Updating launch records...";
  try {
    const response = await fetch(LAUNCH_API, {
      method: "GET", headers: { "Accept": "application/json" }, cache: "no-store"
    });
    if (!response.ok) {
      if (response.status === 429) throw new Error("API rate limit reached; it will retry automatically later");
      throw new Error(`Launch Library returned HTTP ${response.status}`);
    }
    const data = await response.json();
    if (!data || !Array.isArray(data.results)) throw new Error("Unexpected launch feed format");
    const valid = data.results.filter(item => item.net && Number.isFinite(Date.parse(item.net)));
    valid.sort((a,b) => Date.parse(b.net) - Date.parse(a.net));
    launchRecords.splice(0, launchRecords.length, ...valid);
    renderMissions();
    updateMissionTimers();
    missionUpdated.textContent = `Live feed · checked ${new Date().toLocaleTimeString()}`;
  } catch (error) {
    console.error("Mission data error:", error);
    missionUpdated.textContent = "Could not refresh mission feed";
    if (!launchRecords.length) {
      missionList.innerHTML = `<div class="empty-state">${escapeHTML(error.message)}. Check your internet connection or try again in a few minutes. The feed is rate-limited by its provider.</div>`;
    } else {
      missionUpdated.textContent = "Showing last loaded data · refresh failed";
    }
  }
}

/* PLANET POSITIONS: JPL APPROXIMATE KEPLERIAN EPHEMERIDES
   This local calculation keeps both maps working even when browser CORS rules
   block remote APIs. JPL's approximate elements are valid for 3000 BC–3000 AD.
   Spacecraft positions are requested separately from Horizons when permitted. */
const HORIZONS_API = "https://ssd.jpl.nasa.gov/api/horizons.api";
const HORIZONS_REFRESH_MS = 6 * 60 * 60 * 1000;
const solarPositions = { planets: [], probes: [], timestamp: null };
const PLANET_ORBITAL_ELEMENTS = [
  {name:"Mercury", id:"199", color:"#b8a99a", region:"inner", a:0.38709843, adot:0, e:0.20563661, edot:0.00002123, I:7.00559432, Idot:-0.00590158, L:252.25166724, Ldot:149472.67486623, peri:77.45771895, peridot:0.15940013, node:48.33961819, nodedot:-0.12214182},
  {name:"Venus", id:"299", color:"#e8c27a", region:"inner", a:0.72332102, adot:-0.00000026, e:0.00676399, edot:-0.00005107, I:3.39777545, Idot:0.00043494, L:181.97970850, Ldot:58517.81560260, peri:131.76755713, peridot:0.05679648, node:76.67261496, nodedot:-0.27274174},
  {name:"Earth", id:"399", color:"#4da6ff", region:"inner", a:1.00000018, adot:-0.00000003, e:0.01673163, edot:-0.00003661, I:-0.00054346, Idot:-0.01337178, L:100.46691572, Ldot:35999.37306329, peri:102.93005885, peridot:0.31795260, node:-5.11260389, nodedot:-0.24123856},
  {name:"Mars", id:"499", color:"#e87955", region:"inner", a:1.52371243, adot:0.00000097, e:0.09336511, edot:0.00009149, I:1.85181869, Idot:-0.00724757, L:-4.56813164, Ldot:19140.29934243, peri:-23.91744784, peridot:0.45223625, node:49.71320984, nodedot:-0.26852431},
  {name:"Jupiter", id:"599", color:"#d9b38c", region:"outer", a:5.20248019, adot:-0.00002864, e:0.04853590, edot:0.00018026, I:1.29861416, Idot:-0.00322699, L:34.33479152, Ldot:3034.90371757, peri:14.27495244, peridot:0.18199196, node:100.29282654, nodedot:0.13024619, b:-0.00012452, c:0.06064060, s:-0.35635438, f:38.35125},
  {name:"Saturn", id:"699", color:"#e8d49a", region:"outer", a:9.54149883, adot:-0.00003065, e:0.05550825, edot:-0.00032044, I:2.49424102, Idot:0.00451969, L:50.07571329, Ldot:1222.11494724, peri:92.86136063, peridot:0.54179478, node:113.63998702, nodedot:-0.25015002, b:0.00025899, c:-0.13434469, s:0.87320147, f:38.35125},
  {name:"Uranus", id:"799", color:"#7dd3d8", region:"outer", a:19.18797948, adot:-0.00020455, e:0.04685740, edot:-0.00001550, I:0.77298127, Idot:-0.00180155, L:314.20276625, Ldot:428.49512595, peri:172.43404441, peridot:0.09266985, node:73.96250215, nodedot:0.05739699, b:0.00058331, c:-0.97731848, s:0.17689245, f:7.67025},
  {name:"Neptune", id:"899", color:"#648cff", region:"outer", a:30.06952752, adot:0.00006447, e:0.00895439, edot:0.00000818, I:1.77005520, Idot:0.00022400, L:304.22289287, Ldot:218.46515314, peri:46.68158724, peridot:0.01009938, node:131.78635853, nodedot:-0.00606302, b:-0.00041348, c:0.68346318, s:-0.10162547, f:7.67025}
];
const SPACECRAFT_TARGETS = [
  { name:"JUICE", id:"-28", color:"#fbbf24" },
  { name:"Europa Clipper", id:"-159", color:"#fb923c" }
];

function julianDate(date) {
  return date.getTime() / 86400000 + 2440587.5;
}
function normalizeDegrees(value) {
  return ((value % 360) + 360) % 360;
}
function calculatePlanetPosition(elements, date) {
  const T = (julianDate(date) - 2451545.0) / 36525;
  const a = elements.a + elements.adot * T;
  const e = elements.e + elements.edot * T;
  const inc = (elements.I + elements.Idot * T) * Math.PI / 180;
  const L = elements.L + elements.Ldot * T;
  const peri = elements.peri + elements.peridot * T;
  const node = elements.node + elements.nodedot * T;
  const omega = (peri - node) * Math.PI / 180;
  let Mdeg = L - peri;
  if (elements.b !== undefined) {
    const fT = elements.f * T * Math.PI / 180;
    Mdeg += elements.b * T * T + elements.c * Math.cos(fT) + elements.s * Math.sin(fT);
  }
  Mdeg = ((Mdeg + 180) % 360 + 360) % 360 - 180;
  const M = Mdeg * Math.PI / 180;
  let E = M + e * Math.sin(M) * (1 + e * Math.cos(M));
  for (let i=0; i<12; i++) {
    const delta = (E - e * Math.sin(E) - M) / (1 - e * Math.cos(E));
    E -= delta;
    if (Math.abs(delta) < 1e-12) break;
  }
  const xp = a * (Math.cos(E) - e);
  const yp = a * Math.sqrt(1 - e*e) * Math.sin(E);
  const cosO=Math.cos(node*Math.PI/180), sinO=Math.sin(node*Math.PI/180);
  const cosW=Math.cos(omega), sinW=Math.sin(omega);
  const cosI=Math.cos(inc), sinI=Math.sin(inc);
  const x=(cosW*cosO - sinW*sinO*cosI)*xp + (-sinW*cosO - cosW*sinO*cosI)*yp;
  const y=(cosW*sinO + sinW*cosO*cosI)*xp + (-sinW*sinO + cosW*cosO*cosI)*yp;
  const z=(sinW*sinI)*xp + (cosW*sinI)*yp;
  return {...elements, x, y, z, distance:Math.hypot(x,y,z)};
}
function parseHorizonsVector(resultText) {
  const match = resultText.match(/\$\$SOE([\s\S]*?)\$\$EOE/);
  if (!match) throw new Error("No vector table in Horizons response");
  const row = match[1].split(/\r?\n/).map(s=>s.trim()).find(s=>s.includes(","));
  if (!row) throw new Error("Empty Horizons vector row");
  const fields = row.split(",").map(s=>s.trim());
  const xyz = fields.slice(-3).map(s=>Number(s.replace(/[dD]/g,"E")));
  if (xyz.length !== 3 || !xyz.every(Number.isFinite)) {
    throw new Error("Horizons vector row could not be parsed");
  }
  return {x:xyz[0], y:xyz[1], z:xyz[2], distance:Math.hypot(...xyz)};
}
async function fetchProbePosition(target, date) {
  const time = `${date.getUTCFullYear()}-${String(date.getUTCMonth()+1).padStart(2,"0")}-${String(date.getUTCDate()).padStart(2,"0")} ${String(date.getUTCHours()).padStart(2,"0")}:${String(date.getUTCMinutes()).padStart(2,"0")}`;
  const params = new URLSearchParams({
    format:"json", COMMAND:`'${target.id}'`, OBJ_DATA:"NO", MAKE_EPHEM:"YES",
    EPHEM_TYPE:"VECTORS", CENTER:"'500@10'", TLIST:`'${time}'`, TLIST_TYPE:"CAL",
    TIME_TYPE:"UT", REF_PLANE:"ECLIPTIC", OUT_UNITS:"AU-D",
    VEC_TABLE:"1", VEC_LABELS:"NO", CSV_FORMAT:"YES"
  });
  const response = await fetch(`${HORIZONS_API}?${params.toString()}`, {cache:"no-store"});
  if (!response.ok) throw new Error(`Horizons HTTP ${response.status}`);
  const data = await response.json();
  if (data.error) throw new Error(data.error);
  return parseHorizonsVector(data.result || "");
}

function orbitalPoint(elements, date, eccentricAnomaly) {
  const T = (julianDate(date) - 2451545.0) / 36525;
  const a = elements.a + elements.adot * T;
  const e = elements.e + elements.edot * T;
  const inc = (elements.I + elements.Idot * T) * Math.PI / 180;
  const peri = elements.peri + elements.peridot * T;
  const node = elements.node + elements.nodedot * T;
  const omega = (peri - node) * Math.PI / 180;
  const xp = a * (Math.cos(eccentricAnomaly) - e);
  const yp = a * Math.sqrt(1 - e * e) * Math.sin(eccentricAnomaly);
  const cosO = Math.cos(node * Math.PI / 180), sinO = Math.sin(node * Math.PI / 180);
  const cosW = Math.cos(omega), sinW = Math.sin(omega);
  const cosI = Math.cos(inc), sinI = Math.sin(inc);
  return {
    x: (cosW*cosO - sinW*sinO*cosI)*xp + (-sinW*cosO - cosW*sinO*cosI)*yp,
    y: (cosW*sinO + sinW*cosO*cosI)*xp + (-sinW*sinO + cosW*cosO*cosI)*yp
  };
}
function drawSolarMap(canvasId, region, objects, maxAU) {
  const canvas = document.getElementById(canvasId);
  const ctx = canvas.getContext("2d");
  const W=canvas.width, H=canvas.height;
  ctx.clearRect(0,0,W,H);
  const bg=ctx.createRadialGradient(W/2,H/2,20,W/2,H/2,W*.55);
  bg.addColorStop(0,"#0b1b2d"); bg.addColorStop(1,"#030812");
  ctx.fillStyle=bg; ctx.fillRect(0,0,W,H);
  const cx=W/2, cy=H/2, radius=Math.min(W*.405,H*.405), pxPerAU=radius/maxAU;
  ctx.strokeStyle="rgba(100,145,185,.12)"; ctx.lineWidth=1;
  ctx.beginPath(); ctx.moveTo(cx-radius,cy); ctx.lineTo(cx+radius,cy);
  ctx.moveTo(cx,cy-radius); ctx.lineTo(cx,cy+radius); ctx.stroke();
  // AU guide rings and text labels removed; the plotted elliptical orbit
  // paths are the sole orbital guides, avoiding misleading/misplaced distances.
  const sunGlow=ctx.createRadialGradient(cx,cy,4,cx,cy,52);
  sunGlow.addColorStop(0,"rgba(255,224,130,1)");
  sunGlow.addColorStop(.18,"rgba(255,177,60,.75)");
  sunGlow.addColorStop(1,"rgba(255,150,40,0)");
  ctx.fillStyle=sunGlow; ctx.beginPath(); ctx.arc(cx,cy,52,0,Math.PI*2); ctx.fill();
  ctx.fillStyle="#ffe6a3"; ctx.beginPath(); ctx.arc(cx,cy,10,0,Math.PI*2); ctx.fill();
  ctx.font="bold 17px system-ui"; ctx.fillStyle="#ffe6a3"; ctx.textAlign="left";
  ctx.fillText("SUN",cx+16,cy-17);

  const plot=objects.filter(o=>o.region===region);
  // Draw each planet's actual projected Keplerian ellipse, not just a circular
  // mean-distance guide. The curve is sampled in orbital-plane eccentric anomaly.
  const orbitDate = solarPositions.date || new Date();
  PLANET_ORBITAL_ELEMENTS.filter(p=>p.region===region).forEach(planet=>{
    ctx.beginPath();
    for (let step=0; step<=240; step++) {
      const E = (step / 240) * Math.PI * 2;
      const point = orbitalPoint(planet, orbitDate, E);
      const x = cx + point.x * pxPerAU;
      const y = cy - point.y * pxPerAU;
      if (step===0) ctx.moveTo(x,y); else ctx.lineTo(x,y);
    }
    ctx.save();
    ctx.strokeStyle = planet.color;
    ctx.globalAlpha = 0.58;
    ctx.lineWidth = 2.4;
    ctx.setLineDash([]);
    ctx.shadowColor = planet.color;
    ctx.shadowBlur = 5;
    ctx.stroke();
    ctx.restore();
  });
  plot.filter(o=>o.kind==="planet").forEach(o=>{
    const x=cx+o.x*pxPerAU, y=cy-o.y*pxPerAU;
    const rr=Math.max(7,Math.min(13,9+Math.log10(o.distance+1)*1.8));
    ctx.save(); ctx.shadowColor=o.color; ctx.shadowBlur=18;
    ctx.fillStyle=o.color; ctx.beginPath(); ctx.arc(x,y,rr,0,Math.PI*2); ctx.fill(); ctx.restore();
    ctx.font="bold 19px system-ui"; ctx.fillStyle="#e2e8f0";
    ctx.textAlign=x>=cx?"left":"right";
    ctx.fillText(o.name,x+(x>=cx?14:-14),y-rr-5);
  });
  plot.filter(o=>o.kind==="probe").forEach((o,i)=>{
    const x=cx+o.x*pxPerAU, y=cy-o.y*pxPerAU;
    ctx.save(); ctx.translate(x,y); ctx.rotate(Math.PI/4);
    ctx.shadowColor=o.color; ctx.shadowBlur=15; ctx.fillStyle=o.color;
    ctx.fillRect(-8,-8,16,16); ctx.restore();
    ctx.font="bold 18px system-ui"; ctx.fillStyle=o.color;
    ctx.textAlign=x>=cx?"left":"right";
    ctx.fillText(o.name,x+(x>=cx?15:-15),y+(i%2===0?-13:20));
  });
  ctx.font="16px system-ui"; ctx.fillStyle="rgba(148,163,184,.65)"; ctx.textAlign="center";
  ctx.fillText("ECLIPTIC PLANE · SUN-CENTRED",cx,H-20);
}
function renderSolarMaps() {
  const objects=[
    ...solarPositions.planets.map(o=>({...o,kind:"planet"})),
    ...solarPositions.probes.map(o=>({...o,kind:"probe",region:o.distance<=2.2?"inner":"outer"}))
  ];
  drawSolarMap("inner-solar-map","inner",objects,2.2);
  drawSolarMap("outer-solar-map","outer",objects,32.5);
  const probeText=solarPositions.probes.length
    ? `${solarPositions.probes.length} live spacecraft vector(s) plotted`
    : "Planet maps loaded; live probe vectors unavailable in this browser";
  const stamp=solarPositions.timestamp || "Current UTC epoch";
  document.getElementById("inner-solar-status").textContent=`${stamp} UTC · ${probeText}`;
  document.getElementById("outer-solar-status").textContent=`${stamp} UTC`;
  document.getElementById("inner-solar-legend").innerHTML=
    '<span class="legend-item"><i class="legend-dot" style="background:#4da6ff"></i> Planets</span><span class="legend-item"><i class="legend-diamond"></i> Live spacecraft</span><span class="legend-item">Solid curves: calculated orbits · dashed rings: mean-distance guides</span>';
  document.getElementById("outer-solar-legend").innerHTML=
    '<span class="legend-item"><i class="legend-dot" style="background:#648cff"></i> Planets</span><span class="legend-item"><i class="legend-diamond"></i> Live spacecraft</span><span class="legend-item">Solid curves: calculated orbits · dashed rings: mean-distance guides</span>';
}
async function loadSolarPositions() {
  const innerStatus=document.getElementById("inner-solar-status");
  const outerStatus=document.getElementById("outer-solar-status");
  const now=new Date();
  solarPositions.date=now;
  solarPositions.timestamp=now.toISOString().replace("T"," ").slice(0,16);
  solarPositions.planets=PLANET_ORBITAL_ELEMENTS.map(p=>calculatePlanetPosition(p,now));
  solarPositions.probes=[];
  renderSolarMaps();
  innerStatus.textContent=`Planets calculated for ${solarPositions.timestamp} UTC using JPL approximate orbital elements. Checking probe vectors...`;
  outerStatus.textContent="Planet positions are displayed immediately; attempting optional JPL Horizons spacecraft vectors.";

  // Optional live spacecraft vectors. A browser/API CORS restriction will not
  // prevent the locally calculated planetary maps from displaying.
  const probeErrors=[];
  for (const target of SPACECRAFT_TARGETS) {
    try {
      const pos=await fetchProbePosition(target,now);
      solarPositions.probes.push({...target,...pos,kind:"probe"});
    } catch(error) {
      console.warn(`Live vector unavailable for ${target.name}:`,error);
      probeErrors.push(target.name);
    }
  }
  renderSolarMaps();
  if (probeErrors.length) {
    innerStatus.textContent=`Planets loaded from JPL's approximate ephemeris. Live probe vectors unavailable (${probeErrors.join(", ")}); this can happen when browser CORS restrictions block Horizons.`;
  } else {
    innerStatus.textContent=`Planet positions calculated locally; ${solarPositions.probes.length} live JPL spacecraft vector(s) loaded.`;
  }
  outerStatus.textContent=`Positions calculated for ${solarPositions.timestamp} UTC.`;
}

/* START */
updateClock();
updateMoonPhase();
loadEarth();
loadMissions();
loadSolarPositions();

setInterval(updateClock, 1000);
setInterval(updateMoonPhase, 60 * 60 * 1000);
setInterval(() => { if (moonNeedsRetry) updateMoonPhase(); }, 5 * 60 * 1000);
setInterval(loadEarth, EARTH_REFRESH_MS);
setInterval(loadMissions, 60 * 60 * 1000);
setInterval(loadSolarPositions, HORIZONS_REFRESH_MS);
setInterval(updateMissionTimers, 1000);
</script>
</body>
</html>
