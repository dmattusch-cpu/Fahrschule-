# <!DOCTYPE html>
<html lang="de">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Fahrlehrer Buch – Ausbildungsinhalte</title>
  <style>
    :root {
      --bg: #0f1115;
      --bg2: #151922;
      --card: #1a1f2a;
      --card2: #202634;
      --text: #f2f5f8;
      --muted: #b7c0cc;
      --accent: #7aa2ff;
      --accent2: #7ee0c4;
      --border: rgba(255,255,255,0.08);
      --shadow: 0 12px 30px rgba(0,0,0,0.35);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: Arial, Helvetica, sans-serif;
      background: linear-gradient(180deg, var(--bg), #0b0d12 100%);
      color: var(--text);
      line-height: 1.6;
    }

    .container {
      width: min(1100px, 92%);
      margin: 0 auto;
    }

    header {
      padding: 80px 0 50px;
      background: radial-gradient(circle at top, #1a2233 0%, var(--bg) 55%);
      border-bottom: 1px solid var(--border);
    }

    .hero {
      display: grid;
      gap: 24px;
      align-items: center;
    }

    .badge {
      display: inline-block;
      padding: 8px 14px;
      border: 1px solid var(--border);
      background: rgba(255,255,255,0.03);
      border-radius: 999px;
      color: var(--accent2);
      font-size: 0.92rem;
      width: fit-content;
    }

    h1 {
      font-size: clamp(2rem, 4vw, 3.8rem);
      line-height: 1.1;
      max-width: 12ch;
    }

    .lead {
      max-width: 700px;
      color: var(--muted);
      font-size: 1.05rem;
    }

    .hero-box {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 16px;
      margin-top: 18px;
    }

    .info {
      background: rgba(255,255,255,0.04);
      border: 1px solid var(--border);
      border-radius: 18px;
      padding: 18px;
    }

    .info strong {
      display: block;
      margin-bottom: 6px;
      color: var(--accent);
    }

    main {
      padding: 50px 0 70px;
    }

    section {
      margin-bottom: 28px;
    }

    .section-title {
      font-size: 1.5rem;
      margin-bottom: 14px;
    }

    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 18px;
    }

    .card {
      background: linear-gradient(180deg, var(--card), var(--card2));
      border: 1px solid var(--border);
      border-radius: 20px;
      padding: 22px;
      box-shadow: var(--shadow);
    }

    .card h3 {
      font-size: 1.15rem;
      margin-bottom: 10px;
      color: var(--accent2);
    }

    ul {
      list-style: none;
    }

    li {
      padding: 8px 0;
      border-bottom: 1px solid rgba(255,255,255,0.06);
      color: var(--text);
    }

    li:last-child {
      border-bottom: none;
    }

    .note {
      color: var(--muted);
      margin-top: 10px;
      font-size: 0.95rem;
    }

    .steps {
      display: grid;
      gap: 12px;
    }

    .step {
      display: flex;
      gap: 14px;
      align-items: flex-start;
      padding: 16px;
      border-radius: 16px;
      background: rgba(255,255,255,0.04);
      border: 1px solid var(--border);
    }

    .num {
      min-width: 34px;
      height: 34px;
      border-radius: 50%;
      display: grid;
      place-items: center;
      background: var(--accent);
      color: #fff;
      font-weight: bold;
      font-size: 0.95rem;
    }

    footer {
      padding: 24px 0 36px;
      border-top: 1px solid var(--border);
      color: var(--muted);
      text-align: center;
      font-size: 0.95rem;
    }

    a {
      color: var(--accent);
      text-decoration: none;
    }

    a:hover {
      text-decoration: underline;
    }

    @media (max-width: 768px) {
      header {
        padding: 60px 0 40px;
      }

      .hero {
        gap: 18px;
      }

      .card, .info, .step {
        border-radius: 16px;
      }
    }
  </style>
</head>
<body>

  <header>
    <div class="container hero">
      <span class="badge">Fahrlehrer Buch</span>
      <div>
        <h1>Ausbildungsinhalte klar erklärt.</h1>
        <p class="lead">
          Moderne Lernseite für Fahrschüler mit kurzen, verständlichen Inhalten zu Parken, Fahrzeugtechnik und Grundfahraufgaben.
        </p>
      </div>

      <div class="hero-box">
        <div class="info">
          <strong>Parken</strong>
          Einparken, Ausparken, Rückwärtsfahren.
        </div>
        <div class="info">
          <strong>Technik</strong>
          Wichtige Tipps zu Licht, Reifen, Spiegeln und Bedienung.
        </div>
        <div class="info">
          <strong>Grundfahraufgaben</strong>
          Sicher anfahren, bremsen, lenken und beobachten.
        </div>
      </div>
    </div>
  </header>

  <main class="container">

    <section>
      <h2 class="section-title">Parken Anleitungen</h2>
      <div class="grid">
        <div class="card">
          <h3>Parallel parken</h3>
          <ul>
            <li>Langsam neben das Auto fahren.</li>
            <li>Abstand halten.</li>
            <li>Rückwärts einlenken.</li>
            <li>Wagen gerade ausrichten.</li>
            <li>Abstand prüfen.</li>
          </ul>
        </div>

        <div class="card">
          <h3>Rückwärts einparken</h3>
          <ul>
            <li>Spiegel und Umgebung prüfen.</li>
            <li>Langsam zurücksetzen.</li>
            <li>Früh und ruhig lenken.</li>
            <li>Auf Linien achten.</li>
            <li>Gerade in der Box stehen.</li>
          </ul>
        </div>

        <div class="card">
          <h3>Ausparken</h3>
          <ul>
            <li>Blinker setzen.</li>
            <li>Spiegel kontrollieren.</li>
            <li>Tote Winkel beachten.</li>
            <li>Langsam herausfahren.</li>
            <li>Erst dann beschleunigen.</li>
          </ul>
        </div>
      </div>
    </section>

    <section>
      <h2 class="section-title">Technik Tipps</h2>
      <div class="grid">
        <div class="card">
          <h3>Vor Fahrtbeginn</h3>
          <ul>
            <li>Sitz richtig einstellen.</li>
            <li>Spiegel anpassen.</li>
            <li>Gurt anlegen.</li>
            <li>Lenkrad sicher greifen.</li>
          </ul>
        </div>

        <div class="card">
          <h3>Wichtige Kontrolle</h3>
          <ul>
            <li>Reifendruck prüfen.</li>
            <li>Licht testen.</li>
            <li>Bremse aufmerksam nutzen.</li>
            <li>Flüssigkeiten im Blick behalten.</li>
          </ul>
        </div>

        <div class="card">
          <h3>Während der Fahrt</h3>
          <ul>
            <li>Frühzeitig schauen.</li>
            <li>Ruhig lenken.</li>
            <li>Abstand halten.</li>
            <li>Sanft bremsen.</li>
          </ul>
        </div>
      </div>
    </section>

    <section>
      <h2 class="section-title">Grundfahraufgaben</h2>
      <div class="card">
        <div class="steps">
          <div class="step">
            <div class="num">1</div>
            <div>
              <h3>Anfahren</h3>
              <p>Langsam, sauber und ohne Hektik starten.</p>
            </div>
          </div>
          <div class="step">
            <div class="num">2</div>
            <div>
              <h3>Lenken</h3>
              <p>Ruhig und präzise die Spur halten.</p>
            </div>
          </div>
          <div class="step">
            <div class="num">3</div>
            <div>
              <h3>Bremsen</h3>
              <p>Vorausschauend bremsen und rechtzeitig reagieren.</p>
            </div>
          </div>
          <div class="step">
            <div class="num">4</div>
            <div>
              <h3>Beobachten</h3>
              <p>Spiegel, Schulterblick und Verkehr im Blick behalten.</p>
            </div>
          </div>
        </div>
        <p class="note">
          Inhalte bewusst kurz gehalten, damit Fahrschüler schnell lernen und Wiederholen leicht fällt.
        </p>
      </div>
    </section>

  </main>

  <footer>
    © 2026 Fahrlehrer Buch
  </footer>

</body>
</html>