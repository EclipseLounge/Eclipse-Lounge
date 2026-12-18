<!doctype html>
<html lang="id">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#090710">
  <meta name="description" content="Temukan seluruh tautan resmi Eclipse Lounge.">
  <title>Eclipse Lounge — Enter the Night</title>
  <style>
    :root {
      color-scheme: dark;
      --bg: #090710;
      --panel: rgba(25, 19, 39, .82);
      --purple: #b99aff;
      --lavender: #e4d7ff;
      --muted: #a79bb9;
      --line: rgba(203, 177, 255, .22);
    }
    * { box-sizing: border-box; }
    body {
      margin: 0; min-height: 100vh; color: #f6f0ff;
      font-family: Inter, ui-sans-serif, system-ui, -apple-system, Segoe UI, sans-serif;
      background:
        radial-gradient(ellipse at 50% 8%, rgba(106, 64, 159, .25), transparent 42%),
        radial-gradient(ellipse at 8% 85%, rgba(65, 39, 103, .20), transparent 35%),
        linear-gradient(155deg, #08060e 0%, #100b1b 55%, #08060e 100%);
      display: grid; place-items: center; padding: 34px 16px;
      overflow-x: hidden;
    }
    body::before, body::after {
      content: "✦  ·       ✧       ·   ✦       ·      ✧";
      position: fixed; color: rgba(218, 197, 255, .28);
      letter-spacing: 1.1rem; font-size: 13px; white-space: nowrap;
      pointer-events: none;
    }
    body::before { top: 9%; left: -4%; transform: rotate(-12deg); }
    body::after { bottom: 10%; right: -8%; transform: rotate(12deg); }
    .shell { width: min(100%, 440px); position: relative; }
    .moon {
      width: 76px; height: 76px; margin: 0 auto 18px; border-radius: 50%;
      background: radial-gradient(circle at 35% 30%, #fff 0, #e7d9ff 24%, #b899ed 56%, #74539e 100%);
      box-shadow: 0 0 24px rgba(192, 155, 255, .45), 0 0 70px rgba(145, 97, 210, .2);
      position: relative;
    }
    .moon::after {
      content: ""; position: absolute; width: 69px; height: 69px; border-radius: 50%;
      background: #100b1b; top: -8px; left: 24px;
    }
    .eyebrow { text-align: center; color: var(--purple); letter-spacing: .34em; font-size: 10px; }
    h1 { text-align: center; font-family: Georgia, serif; font-weight: 500;
      letter-spacing: .12em; font-size: clamp(27px, 7vw, 36px); margin: 10px 0 8px; }
    .tagline { text-align: center; color: var(--muted); font-family: Georgia, serif;
      font-style: italic; font-size: 14px; margin: 0 0 28px; }
    .ornament { display: flex; align-items: center; gap: 12px; margin: 0 12px 23px; color: #b99aff; }
    .ornament::before, .ornament::after { content: ""; height: 1px; flex: 1; background: linear-gradient(90deg, transparent, var(--line)); }
    .ornament::after { transform: scaleX(-1); }
    .links { display: grid; gap: 13px; }
    .link {
      min-height: 68px; display: flex; align-items: center; gap: 15px;
      padding: 13px 17px; text-decoration: none; color: var(--lavender);
      border: 1px solid var(--line); border-radius: 15px;
      background: linear-gradient(110deg, rgba(40, 29, 60, .94), rgba(17, 13, 27, .92));
      box-shadow: 0 8px 28px rgba(0,0,0,.18), inset 0 1px rgba(255,255,255,.035);
      transition: transform .2s ease, border-color .2s ease, background .2s ease;
    }
    .link:hover { transform: translateY(-3px); border-color: rgba(207, 180, 255, .62); background: #21172f; }
    .icon {
      width: 39px; height: 39px; display: grid; place-items: center; border-radius: 12px;
      color: #e7d9ff; background: rgba(173, 132, 237, .14); font-size: 19px;
      border: 1px solid rgba(203,177,255,.16);
    }
    .copy { flex: 1; }
    .name { display: block; font-size: 14px; letter-spacing: .04em; font-weight: 650; }
    .desc { display: block; margin-top: 4px; font-size: 11px; color: #a99db8; }
    .arrow { color: #b99aff; font-size: 18px; }
    footer { text-align: center; margin-top: 27px; color: #81758f; font-size: 10px; letter-spacing: .16em; }
    footer span { display: block; color: #b39bd5; margin-top: 8px; letter-spacing: .08em; }
    @media (prefers-reduced-motion: reduce) { .link { transition: none; } }
  </style>
</head>
<body>
  <main class="shell">
    <div class="moon" aria-hidden="true"></div>
    <div class="eyebrow">✦ THE GATEWAY TO OUR WORLD ✦</div>
    <h1>ECLIPSE LOUNGE</h1>
    <p class="tagline">“A universe beyond the ordinary.”</p>
    <div class="ornament" aria-hidden="true">☾</div>

    <nav class="links" aria-label="Tautan Eclipse Lounge">
      <a class="link" href="https://discord.gg/9RRTRM8KR" target="_blank" rel="noopener noreferrer">
        <span class="icon" aria-hidden="true">◈</span>
        <span class="copy">
          <span class="name">Discord Community</span>
          <span class="desc">Join the circle beneath the moon</span>
        </span>
        <span class="arrow" aria-hidden="true">↗</span>
      </a>

      <a class="link" href="https://sociabuzz.com/eclipselounge/tribe" target="_blank" rel="noopener noreferrer">
        <span class="icon" aria-hidden="true">✧</span>
        <span class="copy">
          <span class="name">SociaBuzz</span>
          <span class="desc">Support and connect with us</span>
        </span>
        <span class="arrow" aria-hidden="true">↗</span>
      </a>

      <a class="link" href="https://www.instagram.com/_eclipse_lounge_/" target="_blank" rel="noopener noreferrer">
        <span class="icon" aria-hidden="true">◎</span>
        <span class="copy">
          <span class="name">Instagram</span>
          <span class="desc">Follow the Eclipse Lounge updates</span>
        </span>
        <span class="arrow" aria-hidden="true">↗</span>
      </a>
    </nav>

    <footer>
      EST. 31 MAY 2026
      <span>☾ &nbsp; WELCOME TO THE ECLIPSE &nbsp; ☽</span>
    </footer>
  </main>
</body>
</html>
