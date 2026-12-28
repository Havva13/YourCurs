# Index Final — CursValutarAzi (`cursvalutarazi.com`)

Copiază conținutul de mai jos în fișierul `index.html` din repository (`havva13.github.io`) și fă commit pe `main`.

```html
<!DOCTYPE html>
<html lang="ro">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Your Curs — Curs Valutar Azi, Grafic 14 Zile & Convertor | cursvalutarazi.com</title>
  <meta name="description" content="Convertor valutar rapid cu import XML, grafic interactiv pe ultimele 14 zile, salvare în istoric și articole financiare pe cursvalutarazi.com." />

  <!-- Google Tag Manager -->
  <script>(function(w,d,s,l,i){w[l]=w[l]||[];w[l].push({'gtm.start':
  new Date().getTime(),event:'gtm.js'});var f=d.getElementsByTagName(s)[0],
  j=d.createElement(s),dl=l!='dataLayer'?'&l='+l:'';j.async=true;j.src=
  'https://www.googletagmanager.com/gtm.js?id='+i+dl;f.parentNode.insertBefore(j,f);
  })(window,document,'script','dataLayer','GTM-MJZ4HRPS');</script>
  <!-- End Google Tag Manager -->

  <!-- Google Analytics GA4 -->
  <script async src="https://www.googletagmanager.com/gtag/js?id=G-6YE16KNRNP"></script>
  <script>
    window.dataLayer = window.dataLayer || [];
    function gtag(){dataLayer.push(arguments);}
    gtag('js', new Date());
    gtag('config', 'G-6YE16KNRNP');
  </script>

  <!-- Google AdSense -->
  <script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-5835118803252370"
     crossorigin="anonymous"></script>

  <style>
    :root {
      --bg: #070b16;
      --panel: rgba(19, 28, 56, 0.86);
      --panel-2: rgba(27, 39, 77, 0.75);
      --text: #f3f6ff;
      --muted: #a6b7de;
      --accent: #5b8cff;
      --accent-glow: rgba(91, 140, 255, 0.35);
      --cyan: #22d3ee;
      --green: #22c55e;
      --border: rgba(148, 178, 255, 0.16);
    }
    * { box-sizing: border-box; }
    html { scroll-behavior: smooth; }
    body {
      margin: 0;
      font-family: system-ui, -apple-system, "Segoe UI", Roboto, Arial, sans-serif;
      background:
        radial-gradient(circle at 12% 0%, rgba(91, 140, 255, 0.18), transparent 42%),
        radial-gradient(circle at 88% 12%, rgba(34, 211, 238, 0.12), transparent 38%),
        var(--bg);
      color: var(--text);
      line-height: 1.65;
      min-height: 100vh;
    }
    header {
      border-bottom: 1px solid var(--border);
      background: rgba(7, 11, 22, 0.82);
      backdrop-filter: blur(14px);
      position: sticky;
      top: 0;
      z-index: 20;
    }
    .wrap { max-width: 1120px; margin: 0 auto; padding: 0 20px; }
    .nav {
      display: flex; align-items: center; justify-content: space-between;
      gap: 16px; padding: 14px 0; flex-wrap: wrap;
    }
    .brand {
      display: flex; align-items: center; gap: 11px;
      font-weight: 800; font-size: 1.15rem; text-decoration: none;
      color: var(--text); letter-spacing: -0.02em;
    }
    .badge {
      display: inline-grid; place-items: center; width: 36px; height: 36px;
      border-radius: 11px; background: linear-gradient(135deg, var(--accent), var(--cyan));
      color: #061024; font-weight: 900; font-size: 0.92rem;
      box-shadow: 0 8px 24px var(--accent-glow);
    }
    nav { display: flex; gap: 18px; flex-wrap: wrap; }
    nav a {
      color: var(--muted); text-decoration: none; font-size: 0.94rem;
      font-weight: 500; transition: color 0.2s ease;
    }
    nav a:hover { color: var(--text); }
    main { padding: 34px 0 64px; }
    .hero {
      display: flex; align-items: flex-end; justify-content: space-between;
      gap: 20px; margin-bottom: 26px; flex-wrap: wrap;
    }
    .hero h1 {
      margin: 0 0 8px; font-size: clamp(1.75rem, 3.5vw, 2.55rem);
      letter-spacing: -0.03em; line-height: 1.15;
    }
    .hero p { margin: 0; color: var(--muted); max-width: 640px; }
    .pill-row { display: flex; gap: 10px; flex-wrap: wrap; }
    .pill {
      padding: 7px 12px; border-radius: 999px; background: var(--panel);
      border: 1px solid var(--border); font-size: 0.82rem; color: var(--muted);
    }
    .pill strong { color: var(--text); }
    .grid {
      display: grid; grid-template-columns: 1.18fr 0.82fr;
      gap: 20px; margin-bottom: 22px;
    }
    @media (max-width: 860px) { .grid { grid-template-columns: 1fr; } }
    .card {
      background: var(--panel); border: 1px solid var(--border);
      border-radius: 20px; padding: 22px;
      box-shadow: 0 18px 40px rgba(0, 0, 0, 0.24);
    }
    .card-head {
      display: flex; align-items: center; justify-content: space-between;
      gap: 12px; margin-bottom: 16px; flex-wrap: wrap;
    }
    .card h2 { margin: 0; font-size: 1.2rem; letter-spacing: -0.015em; }
    .row { display: grid; grid-template-columns: repeat(2, 1fr); gap: 12px; margin-bottom: 12px; }
    @media (max-width: 560px) { .row { grid-template-columns: 1fr; } }
    label { display: block; font-size: 0.83rem; color: var(--muted); margin-bottom: 6px; }
    input, select, button {
      width: 100%; padding: 11px 13px; border-radius: 12px;
      border: 1px solid var(--border); background: var(--panel-2);
      color: var(--text); font-size: 0.95rem; outline: none;
    }
    input:focus, select:focus {
      border-color: var(--accent);
      box-shadow: 0 0 0 3px rgba(91, 140, 255, 0.2);
    }
    button {
      cursor: pointer; background: linear-gradient(135deg, var(--accent), #3b6ff5);
      border: none; font-weight: 600; transition: transform 0.15s ease, filter 0.15s ease;
    }
    button:hover { filter: brightness(1.08); }
    button:active { transform: scale(0.99); }
    button.secondary { background: transparent; border: 1px solid var(--border); }
    .actions { display: grid; grid-template-columns: repeat(2, 1fr); gap: 10px; margin-top: 12px; }
    .result {
      margin-top: 16px; padding: 15px 16px; border-radius: 14px;
      background: linear-gradient(135deg, rgba(34, 197, 94, 0.14), rgba(34, 211, 238, 0.08));
      border: 1px solid rgba(34, 197, 94, 0.36);
      font-size: 1.2rem; font-weight: 800; letter-spacing: -0.02em;
    }
    .meta { margin-top: 8px; font-size: 0.85rem; color: var(--muted); }
    .history-list {
      list-style: none; padding: 0; margin: 0;
      display: flex; flex-direction: column; gap: 8px;
      max-height: 310px; overflow: auto;
    }
    .history-item {
      padding: 11px 13px; border-radius: 12px; background: var(--panel-2);
      border: 1px solid var(--border); font-size: 0.9rem;
      display: flex; justify-content: space-between; align-items: center; gap: 10px;
    }
    .chart-card { margin-bottom: 30px; }
    .chart-controls { display: flex; gap: 8px; flex-wrap: wrap; }
    .chip {
      width: auto; padding: 7px 14px; border-radius: 999px; font-size: 0.84rem;
      background: var(--panel-2); border: 1px solid var(--border); color: var(--muted);
    }
    .chip.active {
      background: linear-gradient(135deg, var(--accent), var(--cyan));
      color: #061024; border-color: transparent; font-weight: 700;
    }
    .chart-stats {
      display: grid; grid-template-columns: repeat(4, 1fr);
      gap: 12px; margin-bottom: 14px;
    }
    @media (max-width: 720px) { .chart-stats { grid-template-columns: repeat(2, 1fr); } }
    .stat { padding: 12px 14px; border-radius: 14px; background: var(--panel-2); border: 1px solid var(--border); }
    .stat span { display: block; font-size: 0.78rem; color: var(--muted); }
    .stat strong { font-size: 1.08rem; letter-spacing: -0.01em; }
    .chart-box {
      position: relative; width: 100%; border-radius: 16px;
      background: rgba(8, 13, 28, 0.7); border: 1px solid var(--border);
      padding: 12px; overflow: hidden;
    }
    canvas#rateChart { display: block; width: 100%; height: 310px; }
    .tooltip {
      position: fixed; pointer-events: none; background: rgba(8, 13, 28, 0.96);
      border: 1px solid rgba(91, 140, 255, 0.45); color: var(--text);
      padding: 8px 12px; border-radius: 10px; font-size: 0.84rem;
      box-shadow: 0 12px 28px rgba(0, 0, 0, 0.45); display: none; z-index: 50; white-space: nowrap;
    }
    .section-title { margin: 0 0 14px; font-size: 1.3rem; letter-spacing: -0.02em; }
    .articles { display: grid; grid-template-columns: repeat(auto-fit, minmax(290px, 1fr)); gap: 18px; }
    article.card h3 { margin: 0 0 10px; font-size: 1.06rem; }
    article.card p, article.card li { color: var(--muted); font-size: 0.94rem; }
    footer { border-top: 1px solid var(--border); padding: 24px 0; color: var(--muted); font-size: 0.86rem; }
    .small-btn { width: auto; padding: 7px 13px; font-size: 0.84rem; margin-top: 12px; }
  </style>
</head>
<body>
  <!-- Google Tag Manager (noscript) -->
  <noscript><iframe src="https://www.googletagmanager.com/ns.html?id=GTM-MJZ4HRPS"
  height="0" width="0" style="display:none;visibility:hidden"></iframe></noscript>
  <!-- End Google Tag Manager (noscript) -->

  <header>
    <div class="wrap nav">
      <a class="brand" href="#top"><span class="badge">YC</span><span>Your Curs</span></a>
      <nav>
        <a href="#convertor">Convertor</a>
        <a href="#grafic-14-zile">Grafic 14 zile</a>
        <a href="#istoric">Istoric</a>
        <a href="#articole">Articole</a>
      </nav>
    </div>
  </header>

  <main id="top" class="wrap">
    <section class="hero">
      <div>
        <h1>Curs valutar &amp; convertor rapid</h1>
        <p>Calculează conversii valutare, urmărește evoluția pe ultimele 14 zile, importă XML și păstrează istoricul local pe cursvalutarazi.com.</p>
      </div>
      <div class="pill-row">
        <span class="pill">Domeniu: <strong>cursvalutarazi.com</strong></span>
        <span class="pill">Sursă: <strong>API Live</strong></span>
        <span class="pill">Istoric: <strong>14 zile</strong></span>
      </div>
    </section>

    <section id="convertor" class="grid">
      <div class="card">
        <div class="card-head">
          <h2>Convertor valutar</h2>
          <span class="pill" id="rateBadge">Curs live</span>
        </div>
        <div class="row">
          <div>
            <label for="amount">Sumă</label>
            <input id="amount" type="number" step="0.01" value="100" />
          </div>
          <div>
            <label for="currency">Valută (față de RON)</label>
            <select id="currency"></select>
          </div>
        </div>
        <div class="row">
          <div>
            <label for="direction">Direcție</label>
            <select id="direction">
              <option value="toRon">Valută → RON</option>
              <option value="fromRon">RON → Valută</option>
            </select>
          </div>
          <div>
            <label for="xmlFile">Importă XML</label>
            <input id="xmlFile" type="file" accept=".xml,text/xml" />
          </div>
        </div>
        <div class="actions">
          <button id="saveBtn" type="button">Salvează în istoric</button>
          <button id="resetRatesBtn" class="secondary" type="button">Resetează cursuri</button>
        </div>
        <div id="result" class="result">—</div>
        <div id="rateMeta" class="meta">Se încarcă cursul actual...</div>
      </div>

      <div id="istoric" class="card">
        <div class="card-head"><h2>Istoric salvat</h2></div>
        <ul id="historyList" class="history-list"></ul>
        <button id="clearHistoryBtn" class="secondary small-btn" type="button">Șterge istoricul</button>
      </div>
    </section>

    <section id="grafic-14-zile" class="card chart-card">
      <div class="card-head">
        <div>
          <h2>Evoluția cursului în ultimele 14 zile</h2>
          <div class="meta" id="chartSubtitle">Seria zilnică față de RON.</div>
        </div>
        <div class="chart-controls" role="group" aria-label="Selectează valuta pentru grafic">
          <button type="button" class="chip active" data-series="EUR">EUR</button>
          <button type="button" class="chip" data-series="USD">USD</button>
          <button type="button" class="chip" data-series="GBP">GBP</button>
          <button type="button" class="chip" data-series="CHF">CHF</button>
        </div>
      </div>
      <div class="chart-stats">
        <div class="stat"><span>Curs curent</span><strong id="statCurrent">—</strong></div>
        <div class="stat"><span>Minim 14 zile</span><strong id="statMin">—</strong></div>
        <div class="stat"><span>Maxim 14 zile</span><strong id="statMax">—</strong></div>
        <div class="stat"><span>Variație 14 zile</span><strong id="statDelta">—</strong></div>
      </div>
      <div class="chart-box"><canvas id="rateChart" width="1040" height="310"></canvas></div>
    </section>

    <section id="articole">
      <h2 class="section-title">Articole financiare</h2>
      <div class="articles">
        <article class="card">
          <h3>Cum se formează cursul de referință</h3>
          <p>Cursurile de referință reflectă tranzacțiile de pe piața valutară. Băncile și casele de schimb aplică propriile cotații de cumpărare și vânzare, iar diferența (spread-ul) acoperă lichiditatea și marja.</p>
        </article>
        <article class="card">
          <h3>EUR/RON vs. USD/RON</h3>
          <p>EUR/RON urmărește legătura cu zona euro, în timp ce USD/RON este influențat suplimentar de dinamica globală EUR/USD.</p>
        </article>
        <article class="card">
          <h3>Sfaturi la schimbul valutar</h3>
          <ul>
            <li>Evită conversia în lei la POS/ATM (DCC).</li>
            <li>Atenție la marjele din weekend.</li>
            <li>Compară costul total, inclusiv comisioanele.</li>
          </ul>
        </article>
      </div>
    </section>
  </main>

  <div id="chartTooltip" class="tooltip"></div>
  <footer><div class="wrap"><div>Your Curs • cursvalutarazi.com</div></div></footer>

  <script>
    const DEFAULT_RATES = {
      EUR: { rate: 4.9742, multiplier: 1 },
      USD: { rate: 4.6120, multiplier: 1 },
      GBP: { rate: 5.8640, multiplier: 1 },
      CHF: { rate: 5.2610, multiplier: 1 }
    };
    const BASE_14D_OFFSETS = {
      EUR: [-0.018, -0.015, -0.012, -0.014, -0.009, -0.006, -0.008, -0.005, -0.003, -0.007, -0.004, -0.002, -0.001, 0],
      USD: [-0.042, -0.036, -0.030, -0.038, -0.029, -0.022, -0.025, -0.019, -0.014, -0.018, -0.011, -0.006, -0.003, 0],
      GBP: [-0.055, -0.048, -0.040, -0.044, -0.031, -0.024, -0.028, -0.017, -0.012, -0.020, -0.014, -0.008, -0.004, 0],
      CHF: [-0.032, -0.028, -0.024, -0.026, -0.019, -0.015, -0.018, -0.011, -0.009, -0.013, -0.007, -0.005, -0.002, 0]
    };
    const STORAGE_RATES_KEY = 'your_curs_rates_v2';
    const STORAGE_HISTORY_KEY = 'your_curs_history_v2';
    const STORAGE_SERIES_KEY = 'your_curs_14d_series_v1';

    const amountEl = document.getElementById('amount');
    const currencyEl = document.getElementById('currency');
    const directionEl = document.getElementById('direction');
    const xmlFileEl = document.getElementById('xmlFile');
    const resultEl = document.getElementById('result');
    const rateMetaEl = document.getElementById('rateMeta');
    const rateBadgeEl = document.getElementById('rateBadge');
    const historyListEl = document.getElementById('historyList');
    const saveBtn = document.getElementById('saveBtn');
    const resetRatesBtn = document.getElementById('resetRatesBtn');
    const clearHistoryBtn = document.getElementById('clearHistoryBtn');
    const chips = Array.from(document.querySelectorAll('.chip'));
    const canvas = document.getElementById('rateChart');
    const ctx = canvas.getContext('2d');
    const tooltipEl = document.getElementById('chartTooltip');

    let activeSeries = 'EUR';
    let chartPoints = [];

    function loadRates() {
      try {
        const saved = JSON.parse(localStorage.getItem(STORAGE_RATES_KEY));
        if (saved && saved.rates) return saved;
      } catch (e) {}
      return { date: 'referință', rates: structuredClone(DEFAULT_RATES) };
    }
    function loadCustomSeries() {
      try { return JSON.parse(localStorage.getItem(STORAGE_SERIES_KEY)) || {}; } catch (e) { return {}; }
    }

    let rateState = loadRates();
    let customSeries = loadCustomSeries();

    function buildLast14DaysLabels() {
      const labels = [], now = new Date();
      for (let i = 13; i >= 0; i--) {
        const d = new Date(now);
        d.setDate(now.getDate() - i);
        labels.push(d.toLocaleDateString('ro-RO', { day: '2-digit', month: 'short' }));
      }
      return labels;
    }

    function getSeriesForCurrency(code) {
      const labels = buildLast14DaysLabels();
      if (Array.isArray(customSeries[code]) && customSeries[code].length >= 2) {
        const values = customSeries[code].slice(-14);
        const rawLabels = window.__rateHistoryLabels && window.__rateHistoryLabels[code];
        const sliceLabels = Array.isArray(rawLabels) && rawLabels.length === customSeries[code].length
          ? rawLabels.slice(-14) : labels.slice(-values.length);
        return { labels: sliceLabels, values, isCustom: true };
      }
      const info = rateState.rates[code] || DEFAULT_RATES.EUR;
      const unitRate = info.rate / (info.multiplier || 1);
      const offsets = BASE_14D_OFFSETS[code] || BASE_14D_OFFSETS.EUR;
      const values = offsets.map((off, idx) => Number((unitRate + off * (idx === 13 ? 0 : 1)).toFixed(4)));
      return { labels, values, isCustom: false };
    }

    function renderChart() {
      const dpr = window.devicePixelRatio || 1;
      const rect = canvas.getBoundingClientRect();
      const width = Math.max(320, Math.floor(rect.width || 1000));
      const height = 310;
      canvas.width = Math.floor(width * dpr);
      canvas.height = Math.floor(height * dpr);
      ctx.setTransform(dpr, 0, 0, dpr, 0, 0);

      const { labels, values, isCustom } = getSeriesForCurrency(activeSeries);
      const current = values[values.length - 1], first = values[0];
      const min = Math.min(...values), max = Math.max(...values);
      const delta = current - first, deltaPct = first ? (delta / first) * 100 : 0;

      document.getElementById('statCurrent').textContent = `${current.toFixed(4)} RON`;
      document.getElementById('statMin').textContent = `${min.toFixed(4)} RON`;
      document.getElementById('statMax').textContent = `${max.toFixed(4)} RON`;
      const sign = delta >= 0 ? '+' : '';
      document.getElementById('statDelta').textContent = `${sign}${delta.toFixed(4)} (${sign}${deltaPct.toFixed(2)}%)`;
      document.getElementById('chartSubtitle').textContent = isCustom
        ? `Seria ${activeSeries}/RON actualizată automat.`
        : `Seria ${activeSeries}/RON pe 14 zile (referință).`;

      const pad = { top: 20, right: 20, bottom: 38, left: 66 };
      const plotW = width - pad.left - pad.right, plotH = height - pad.top - pad.bottom;
      ctx.clearRect(0, 0, width, height);

      const span = Math.max(max - min, 0.002);
      const yMin = min - span * 0.18, yMax = max + span * 0.18;

      ctx.strokeStyle = 'rgba(148, 178, 255, 0.13)';
      ctx.font = '12px system-ui, sans-serif'; ctx.fillStyle = '#9fb0d8';
      ctx.textAlign = 'right'; ctx.textBaseline = 'middle';
      for (let i = 0; i <= 4; i++) {
        const t = i / 4, y = pad.top + t * plotH, val = yMax - t * (yMax - yMin);
        ctx.beginPath(); ctx.moveTo(pad.left, y); ctx.lineTo(width - pad.right, y); ctx.stroke();
        ctx.fillText(val.toFixed(4), pad.left - 10, y);
      }

      chartPoints = values.map((v, i) => ({
        x: pad.left + (values.length === 1 ? plotW / 2 : (i / (values.length - 1)) * plotW),
        y: pad.top + (1 - (v - yMin) / (yMax - yMin)) * plotH,
        label: labels[i], value: v
      }));

      const grad = ctx.createLinearGradient(0, pad.top, 0, height - pad.bottom);
      grad.addColorStop(0, 'rgba(34, 211, 238, 0.34)'); grad.addColorStop(1, 'rgba(91, 140, 255, 0.0)');
      ctx.beginPath();
      chartPoints.forEach((p, idx) => idx ? ctx.lineTo(p.x, p.y) : ctx.moveTo(p.x, p.y));
      ctx.lineTo(chartPoints[chartPoints.length - 1].x, pad.top + plotH);
      ctx.lineTo(chartPoints[0].x, pad.top + plotH);
      ctx.closePath(); ctx.fillStyle = grad; ctx.fill();

      const lineGrad = ctx.createLinearGradient(pad.left, 0, width - pad.right, 0);
      lineGrad.addColorStop(0, '#5b8cff'); lineGrad.addColorStop(1, '#22d3ee');
      ctx.beginPath();
      chartPoints.forEach((p, idx) => idx ? ctx.lineTo(p.x, p.y) : ctx.moveTo(p.x, p.y));
      ctx.strokeStyle = lineGrad; ctx.lineWidth = 3; ctx.stroke();

      ctx.textAlign = 'center'; ctx.textBaseline = 'top';
      chartPoints.forEach((p, idx) => {
        if (idx % 2 === 0 || idx === chartPoints.length - 1) {
          ctx.fillStyle = '#9fb0d8'; ctx.fillText(p.label, p.x, height - pad.bottom + 10);
        }
        ctx.beginPath(); ctx.arc(p.x, p.y, idx === chartPoints.length - 1 ? 5.5 : 3.5, 0, Math.PI * 2);
        ctx.fillStyle = idx === chartPoints.length - 1 ? '#22c55e' : '#22d3ee'; ctx.fill();
      });
    }

    canvas.addEventListener('mousemove', (e) => {
      if (!chartPoints.length) return;
      const rect = canvas.getBoundingClientRect(), x = e.clientX - rect.left;
      let nearest = chartPoints[0];
      for (const p of chartPoints) {
        if (Math.abs(p.x - x) < Math.abs(nearest.x - x)) nearest = p;
      }
      tooltipEl.style.display = 'block';
      tooltipEl.style.left = `${e.clientX + 14}px`;
      tooltipEl.style.top = `${e.clientY - 38}px`;
      tooltipEl.innerHTML = `<strong>${activeSeries}/RON</strong> • ${nearest.label}<br>${nearest.value.toFixed(4)} RON`;
    });
    canvas.addEventListener('mouseleave', () => { tooltipEl.style.display = 'none'; });

    chips.forEach(chip => chip.addEventListener('click', () => {
      activeSeries = chip.dataset.series;
      chips.forEach(c => c.classList.toggle('active', c === chip));
      renderChart();
    }));

    function populateCurrencies() {
      const current = currencyEl.value, codes = Object.keys(rateState.rates).sort();
      currencyEl.innerHTML = codes.map(code => {
        const info = rateState.rates[code];
        return `<option value="${code}">${info.multiplier > 1 ? `${code} (${info.multiplier}x)` : code}</option>`;
      }).join('');
      currencyEl.value = (current && rateState.rates[current]) ? current : (rateState.rates.EUR ? 'EUR' : codes[0]);
    }

    function calculate() {
      const amount = parseFloat(amountEl.value) || 0, code = currencyEl.value, info = rateState.rates[code];
      if (!info) return;
      const unitRate = info.rate / (info.multiplier || 1);
      const isToRon = directionEl.value === 'toRon';
      const output = isToRon ? amount * unitRate : (unitRate ? amount / unitRate : 0);
      resultEl.textContent = isToRon
        ? `${amount.toFixed(2)} ${code} = ${output.toFixed(2)} RON`
        : `${amount.toFixed(2)} RON = ${output.toFixed(2)} ${code}`;
      rateMetaEl.textContent = `Curs ${code}: ${info.rate} RON (data: ${rateState.date})`;
      rateBadgeEl.textContent = `Live • ${rateState.date}`;
      if (['EUR', 'USD', 'GBP', 'CHF'].includes(code)) {
        activeSeries = code;
        chips.forEach(c => c.classList.toggle('active', c.dataset.series === code));
      }
      renderChart();
    }

    function renderHistory() {
      let items = [];
      try { items = JSON.parse(localStorage.getItem(STORAGE_HISTORY_KEY)) || []; } catch (e) {}
      historyListEl.innerHTML = items.length
        ? items.map(item => `<li class="history-item"><span>${item.text}</span><small>${item.time}</small></li>`).join('')
        : '<li class="history-item"><span>Nicio conversie salvată încă.</span></li>';
    }

    function saveToHistory() {
      const text = resultEl.textContent;
      if (!text || text === '—') return;
      let items = [];
      try { items = JSON.parse(localStorage.getItem(STORAGE_HISTORY_KEY)) || []; } catch (e) {}
      items.unshift({ text, time: new Date().toLocaleTimeString('ro-RO', { hour: '2-digit', minute: '2-digit' }) });
      localStorage.setItem(STORAGE_HISTORY_KEY, JSON.stringify(items.slice(0, 25)));
      renderHistory();
    }

    xmlFileEl.addEventListener('change', async (e) => {
      const file = e.target.files?.[0];
      if (!file) return;
      const doc = new DOMParser().parseFromString(await file.text(), 'application/xml');
      const cube = doc.querySelector('Cube[date]'), rates = {};
      doc.querySelectorAll('Cube[date] Rate').forEach(node => {
        const currency = node.getAttribute('currency');
        const value = parseFloat(node.textContent);
        const multiplier = parseFloat(node.getAttribute('multiplier') || '1');
        if (currency && !Number.isNaN(value)) rates[currency] = { rate: value, multiplier };
      });
      if (Object.keys(rates).length) {
        rateState = { date: cube?.getAttribute('date') || file.name, rates };
        localStorage.setItem(STORAGE_RATES_KEY, JSON.stringify(rateState));
        populateCurrencies(); calculate();
      }
    });

    saveBtn.addEventListener('click', saveToHistory);
    resetRatesBtn.addEventListener('click', () => {
      localStorage.removeItem(STORAGE_RATES_KEY); localStorage.removeItem(STORAGE_SERIES_KEY);
      rateState = { date: 'referință', rates: structuredClone(DEFAULT_RATES) };
      customSeries = {}; populateCurrencies(); calculate();
    });
    clearHistoryBtn.addEventListener('click', () => { localStorage.removeItem(STORAGE_HISTORY_KEY); renderHistory(); });
    [amountEl, currencyEl, directionEl].forEach(el => { el.addEventListener('input', calculate); el.addEventListener('change', calculate); });
    window.addEventListener('resize', renderChart);

    function applyRatesAndHistory(source, dateStr, ratesObj, historyArr) {
      if (!ratesObj || !Object.keys(ratesObj).length) return false;
      rateState = { date: dateStr || 'live', source: source || 'live', rates: ratesObj };
      try { localStorage.setItem(STORAGE_RATES_KEY, JSON.stringify(rateState)); } catch (e) {}
      if (Array.isArray(historyArr) && historyArr.length >= 2) {
        const histMap = {}, labelsMap = {};
        historyArr.forEach(entry => {
          Object.entries(entry.rates || {}).forEach(([code, val]) => {
            if (typeof val === 'number' && !Number.isNaN(val)) {
              if (!histMap[code]) { histMap[code] = []; labelsMap[code] = []; }
              histMap[code].push(Number(val.toFixed(4)));
              labelsMap[code].push(entry.date || '');
            }
          });
        });
        if (Object.keys(histMap).length) {
          customSeries = histMap; window.__rateHistoryLabels = labelsMap;
          try { localStorage.setItem(STORAGE_SERIES_KEY, JSON.stringify(customSeries)); } catch (e) {}
        }
      }
      populateCurrencies(); calculate();
      rateMetaEl.textContent = `Sursă ${rateState.source} • data: ${rateState.date}`;
      return true;
    }

    function buildHistoryFromTimeseries(ratesByDate, baseIsRon, eurToRonMap) {
      const dates = Object.keys(ratesByDate).sort().slice(-14);
      const codes = ['EUR', 'USD', 'GBP', 'CHF', 'CAD', 'AUD', 'JPY', 'SEK', 'NOK', 'HUF', 'PLN', 'CZK', 'BGN', 'TRY'];
      return dates.map(d => {
        const dayRates = ratesByDate[d] || {}, mapped = {}, eurRon = eurToRonMap ? eurToRonMap[d] : null;
        codes.forEach(code => {
          if (baseIsRon) {
            if (dayRates[code] > 0) mapped[code] = 1 / dayRates[code];
          } else if (eurRon > 0) {
            if (code === 'EUR') mapped[code] = eurRon;
            else if (dayRates[code] > 0) mapped[code] = eurRon / dayRates[code];
          }
        });
        return { date: d, rates: mapped };
      }).filter(x => Object.keys(x.rates).length);
    }

    async function fetchFromFrankfurter() {
      const symbols = 'EUR,USD,GBP,CHF,CAD,AUD,JPY,SEK,NOK,HUF,PLN,CZK,BGN,TRY';
      const res = await fetch(`https://api.frankfurter.app/latest?from=RON&to=${symbols}`, { cache: 'no-store' });
      if (!res.ok) return false;
      const json = await res.json(), ratesObj = {};
      Object.entries(json.rates || {}).forEach(([code, val]) => {
        if (val > 0) ratesObj[code] = { rate: Number((1 / val).toFixed(4)), multiplier: 1 };
      });
      if (!Object.keys(ratesObj).length) return false;
      let history = null;
      try {
        const end = new Date(), start = new Date(); start.setDate(end.getDate() - 21);
        const fmt = d => d.toISOString().slice(0, 10);
        const hRes = await fetch(`https://api.frankfurter.app/${fmt(start)}..${fmt(end)}?from=RON&to=${symbols}`, { cache: 'no-store' });
        if (hRes.ok) history = buildHistoryFromTimeseries((await hRes.json()).rates || {}, true, null);
      } catch (e) {}
      return applyRatesAndHistory('Frankfurter/ECB', json.date || 'live', ratesObj, history);
    }

    async function fetchFromEcbCross() {
      const symbols = 'USD,GBP,CHF,CAD,AUD,JPY,SEK,NOK,HUF,PLN,CZK,BGN,TRY,RON';
      const res = await fetch(`https://api.frankfurter.app/latest?from=EUR&to=${symbols}`, { cache: 'no-store' });
      if (!res.ok) return false;
      const json = await res.json(), r = json.rates || {}, eurRon = r.RON;
      if (!eurRon || eurRon <= 0) return false;
      const ratesObj = { EUR: { rate: Number(eurRon.toFixed(4)), multiplier: 1 } };
      Object.entries(r).forEach(([code, val]) => {
        if (code !== 'RON' && val > 0) ratesObj[code] = { rate: Number((eurRon / val).toFixed(4)), multiplier: 1 };
      });
      let history = null;
      try {
        const end = new Date(), start = new Date(); start.setDate(end.getDate() - 21);
        const fmt = d => d.toISOString().slice(0, 10);
        const hRes = await fetch(`https://api.frankfurter.app/${fmt(start)}..${fmt(end)}?from=EUR&to=${symbols}`, { cache: 'no-store' });
        if (hRes.ok) {
          const hRates = (await hRes.json()).rates || {}, eurRonMap = {};
          Object.entries(hRates).forEach(([d, dayR]) => { if (dayR && dayR.RON > 0) eurRonMap[d] = dayR.RON; });
          history = buildHistoryFromTimeseries(hRates, false, eurRonMap);
        }
      } catch (e) {}
      return applyRatesAndHistory('ECB cross EUR/RON', json.date || 'live', ratesObj, history);
    }

    async function fetchFromOpenErApi() {
      const res = await fetch('https://open.er-api.com/v6/latest/RON', { cache: 'no-store' });
      if (!res.ok) return false;
      const json = await res.json(), r = json.rates || {}, ratesObj = {};
      ['EUR','USD','GBP','CHF','CAD','AUD','JPY','SEK','NOK','HUF','PLN','CZK','BGN','TRY'].forEach(code => {
        if (r[code] > 0) ratesObj[code] = { rate: Number((1 / r[code]).toFixed(4)), multiplier: 1 };
      });
      if (!Object.keys(ratesObj).length) return false;
      return applyRatesAndHistory('open.er-api', (json.time_last_update_utc || '').slice(0, 16) || 'live', ratesObj, null);
    }

    async function fetchFromFawazahmed0() {
      const res = await fetch('https://cdn.jsdelivr.net/npm/@fawazahmed0/currency-api@latest/v1/currencies/ron.json', { cache: 'no-store' });
      if (!res.ok) return false;
      const json = await res.json(), r = json.ron || {}, ratesObj = {};
      ['EUR','USD','GBP','CHF','CAD','AUD','JPY','SEK','NOK','HUF','PLN','CZK','BGN','TRY'].forEach(code => {
        const val = r[code.toLowerCase()];
        if (val > 0) ratesObj[code] = { rate: Number((1 / val).toFixed(4)), multiplier: 1 };
      });
      if (!Object.keys(ratesObj).length) return false;
      return applyRatesAndHistory('fawazahmed0', json.date || 'live', ratesObj, null);
    }

    async function fetchLiveRates() {
      for (const provider of [fetchFromFrankfurter, fetchFromEcbCross, fetchFromOpenErApi, fetchFromFawazahmed0]) {
        try { if (await provider()) return; } catch (e) {}
      }
      rateMetaEl.textContent = 'API-urile live nu au răspuns; se afișează cursurile salvate/de referință.';
    }

    populateCurrencies(); calculate(); renderHistory(); fetchLiveRates();
  </script>
</body>
</html>
```