# <!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>See You Again - Tyler, The Creator ft. Kali Uchis</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    html, body {
      width: 100vw;
      height: 100vh;
      overflow: hidden;
      background: #e69d3c;
      font-family: 'Segoe UI', system-ui, -apple-system, BlinkMacSystemFont, sans-serif;
      user-select: none;
      -webkit-tap-highlight-color: transparent;
    }

    /* Canvas principal que ocupa toda la pantalla sin bordes ni scroll */
    #sceneCanvas {
      position: fixed;
      inset: 0;
      width: 100vw;
      height: 100vh;
      display: block;
      z-index: 1;
    }

    /* Tarjeta central Glassmorphism estilo portada de álbum */
    .glass-card {
      position: fixed;
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%);
      z-index: 10;
      width: min(460px, 88vw);
      padding: 34px 36px 30px;
      border-radius: 30px;
      background: linear-gradient(
        145deg,
        rgba(255, 244, 214, 0.34) 0%,
        rgba(232, 184, 118, 0.24) 50%,
        rgba(198, 146, 82, 0.30) 100%
      );
      backdrop-filter: blur(18px) saturate(135%);
      -webkit-backdrop-filter: blur(18px) saturate(135%);
      border: 1px solid rgba(255, 250, 232, 0.52);
      box-shadow:
        0 24px 60px rgba(62, 30, 6, 0.28),
        0 4px 18px rgba(255, 216, 128, 0.22),
        inset 0 1px 1px rgba(255, 255, 255, 0.65);
      display: flex;
      flex-direction: column;
      align-items: center;
      text-align: center;
      transition: transform 0.35s ease, box-shadow 0.35s ease;
    }

    .glass-card:hover {
      box-shadow:
        0 28px 68px rgba(62, 30, 6, 0.33),
        0 6px 24px rgba(255, 222, 138, 0.3),
        inset 0 1px 1px rgba(255, 255, 255, 0.75);
    }

    /* Título principal en tipografía serif elegante */
    .track-title {
      font-family: Georgia, 'Times New Roman', Times, serif;
      font-size: clamp(1.75rem, 4.2vw, 2.55rem);
      font-weight: 700;
      letter-spacing: 0.045em;
      line-height: 1.12;
      color: #ffffff;
      text-shadow:
        0 2px 14px rgba(92, 48, 10, 0.35),
        0 0 24px rgba(255, 245, 210, 0.25);
      margin-bottom: 8px;
      text-transform: uppercase;
    }

    /* Subtítulo del artista */
    .track-artist {
      font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
      font-size: clamp(0.88rem, 1.8vw, 1.05rem);
      font-weight: 500;
      letter-spacing: 0.015em;
      color: rgba(255, 251, 238, 0.92);
      text-shadow: 0 1px 8px rgba(85, 44, 8, 0.3);
      margin-bottom: 24px;
    }

    /* Visualizador de onda de audio en el centro de la tarjeta */
    .waveform-box {
      width: 100%;
      height: 68px;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 4px;
      margin-bottom: 20px;
      padding: 0 6px;
      cursor: pointer;
    }

    .wave-bar {
      flex: 1;
      max-width: 5px;
      min-width: 3px;
      height: 14%;
      border-radius: 999px;
      background: linear-gradient(
        180deg,
        rgba(255, 255, 255, 0.96) 0%,
        rgba(255, 244, 214, 0.76) 100%
      );
      box-shadow: 0 0 8px rgba(255, 248, 224, 0.32);
      transition: height 0.08s ease-out, opacity 0.2s ease;
    }

    /* Barra de progreso minimalista */
    .progress-wrapper {
      width: 100%;
      padding: 8px 0;
      cursor: pointer;
      touch-action: none;
    }

    .progress-track {
      position: relative;
      width: 100%;
      height: 4px;
      border-radius: 999px;
      background: rgba(255, 248, 230, 0.42);
      box-shadow: inset 0 1px 2px rgba(90, 48, 12, 0.16);
    }

    .progress-fill {
      position: absolute;
      left: 0;
      top: 0;
      height: 100%;
      width: 43%;
      border-radius: 999px;
      background: rgba(255, 255, 255, 0.95);
    }

    .progress-thumb {
      position: absolute;
      top: 50%;
      left: 43%;
      width: 12px;
      height: 12px;
      border-radius: 50%;
      background: #ffffff;
      transform: translate(-50%, -50%);
      box-shadow: 0 2px 8px rgba(70, 35, 6, 0.35), 0 0 0 3px rgba(255, 255, 255, 0.28);
      transition: transform 0.15s ease;
    }

    .progress-wrapper:hover .progress-thumb {
      transform: translate(-50%, -50%) scale(1.2);
    }

    /* Tiempos debajo de la barra */
    .time-row {
      width: 100%;
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 0.78rem;
      font-weight: 500;
      letter-spacing: 0.04em;
      color: rgba(255, 252, 242, 0.9);
      text-shadow: 0 1px 5px rgba(80, 42, 8, 0.25);
      margin-top: 2px;
      margin-bottom: 18px;
      font-variant-numeric: tabular-nums;
    }

    /* Controles inferiores: anterior, play/pause circular grande, siguiente */
    .controls-row {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 32px;
    }

    .icon-btn {
      background: transparent;
      border: none;
      color: #ffffff;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      padding: 8px;
      border-radius: 50%;
      filter: drop-shadow(0 2px 8px rgba(82, 42, 8, 0.28));
      transition: transform 0.18s ease, opacity 0.18s ease, background 0.18s ease;
    }

    .icon-btn:hover {
      transform: scale(1.12);
      background: rgba(255, 255, 255, 0.14);
    }

    .icon-btn:active {
      transform: scale(0.95);
    }

    .play-pause-btn {
      width: 56px;
      height: 56px;
      border-radius: 50%;
      border: none;
      background: rgba(255, 253, 247, 0.95);
      color: #c8964e;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      box-shadow:
        0 8px 22px rgba(78, 38, 6, 0.28),
        0 0 18px rgba(255, 244, 206, 0.45);
      transition: transform 0.2s ease, box-shadow 0.2s ease, background 0.2s ease;
    }

    .play-pause-btn:hover {
      transform: scale(1.07);
      background: #ffffff;
      box-shadow:
        0 10px 26px rgba(78, 38, 6, 0.34),
        0 0 24px rgba(255, 248, 220, 0.65);
    }

    .play-pause-btn:active {
      transform: scale(0.96);
    }

    .play-pause-btn svg {
      width: 24px;
      height: 24px;
      fill: currentColor;
    }

    .step-btn svg {
      width: 24px;
      height: 24px;
      fill: currentColor;
    }

    /* Dedicatoria discreta en esquina inferior izquierda */
    .dedication-badge {
      position: fixed;
      bottom: 18px;
      left: 20px;
      z-index: 20;
      background: rgba(92, 48, 12, 0.36);
      backdrop-filter: blur(12px);
      -webkit-backdrop-filter: blur(12px);
      border: 1px solid rgba(255, 248, 224, 0.38);
      color: #fffaf0;
      padding: 8px 15px;
      border-radius: 999px;
      font-size: 0.84rem;
      font-weight: 600;
      letter-spacing: 0.02em;
      text-shadow: 0 1px 6px rgba(55, 25, 4, 0.45);
      box-shadow: 0 8px 22px rgba(45, 20, 4, 0.28);
      pointer-events: none;
    }

    /* Botón mágico superior para abrir girasoles, atraer abejas y lanzar fuegos artificiales */
    .magic-bloom-btn {
      position: fixed;
      top: 20px;
      left: 50%;
      transform: translateX(-50%);
      z-index: 25;
      background: linear-gradient(135deg, rgba(255, 210, 95, 0.38), rgba(195, 118, 28, 0.48));
      backdrop-filter: blur(14px) saturate(135%);
      -webkit-backdrop-filter: blur(14px) saturate(135%);
      border: 1px solid rgba(255, 248, 220, 0.58);
      box-shadow:
        0 10px 28px rgba(48, 22, 4, 0.35),
        0 0 22px rgba(255, 212, 102, 0.35),
        inset 0 1px 1px rgba(255, 255, 255, 0.5);
      color: #fffdf7;
      padding: 11px 22px;
      border-radius: 999px;
      font-size: 0.9rem;
      font-weight: 700;
      letter-spacing: 0.03em;
      cursor: pointer;
      display: flex;
      align-items: center;
      gap: 8px;
      text-shadow: 0 1px 8px rgba(60, 28, 4, 0.45);
      transition: transform 0.25s cubic-bezier(0.22, 1, 0.36, 1), box-shadow 0.25s ease, background 0.25s ease;
    }

    .magic-bloom-btn:hover {
      transform: translateX(-50%) translateY(-2px) scale(1.04);
      background: linear-gradient(135deg, rgba(255, 220, 115, 0.50), rgba(215, 132, 34, 0.58));
      box-shadow:
        0 14px 32px rgba(48, 22, 4, 0.45),
        0 0 30px rgba(255, 220, 120, 0.55),
        inset 0 1px 1px rgba(255, 255, 255, 0.65);
    }

    .magic-bloom-btn:active {
      transform: translateX(-50%) scale(0.96);
    }

    /* Botón para intensificar el brillo dorado y lanzar fuegos artificiales más detallados */
    .sparkle-boost-btn {
      position: fixed;
      top: 64px;
      left: 50%;
      transform: translateX(-50%);
      z-index: 25;
      background: linear-gradient(135deg, rgba(255, 245, 190, 0.34), rgba(245, 166, 48, 0.44));
      backdrop-filter: blur(14px) saturate(140%);
      -webkit-backdrop-filter: blur(14px) saturate(140%);
      border: 1px solid rgba(255, 252, 232, 0.62);
      box-shadow:
        0 10px 26px rgba(48, 22, 4, 0.32),
        0 0 22px rgba(255, 230, 130, 0.38),
        inset 0 1px 1px rgba(255, 255, 255, 0.58);
      color: #fffdf7;
      padding: 8px 18px;
      border-radius: 999px;
      font-size: 0.82rem;
      font-weight: 700;
      letter-spacing: 0.03em;
      cursor: pointer;
      display: flex;
      align-items: center;
      gap: 7px;
      text-shadow: 0 1px 8px rgba(60, 28, 4, 0.45);
      transition: transform 0.25s cubic-bezier(0.22, 1, 0.36, 1), box-shadow 0.25s ease, background 0.25s ease;
    }

    .sparkle-boost-btn:hover {
      transform: translateX(-50%) translateY(-2px) scale(1.04);
      background: linear-gradient(135deg, rgba(255, 250, 212, 0.48), rgba(255, 182, 58, 0.56));
      box-shadow:
        0 14px 30px rgba(48, 22, 4, 0.4),
        0 0 32px rgba(255, 238, 155, 0.65),
        inset 0 1px 1px rgba(255, 255, 255, 0.72);
    }

    .sparkle-boost-btn:active {
      transform: translateX(-50%) scale(0.96);
    }

    /* Botón discreto en esquina inferior derecha para alternar letra sincronizada */
    .lyrics-toggle-btn {
      position: fixed;
      bottom: 18px;
      right: 20px;
      z-index: 20;
      background: rgba(110, 58, 14, 0.32);
      backdrop-filter: blur(12px);
      -webkit-backdrop-filter: blur(12px);
      border: 1px solid rgba(255, 248, 224, 0.36);
      color: rgba(255, 252, 242, 0.92);
      padding: 8px 14px;
      border-radius: 999px;
      font-size: 0.78rem;
      font-weight: 500;
      letter-spacing: 0.03em;
      cursor: pointer;
      transition: all 0.2s ease;
    }

    .lyrics-toggle-btn:hover {
      background: rgba(110, 58, 14, 0.5);
      color: #ffffff;
    }

    /* Franja de letra sincronizada opcional debajo de la tarjeta */
    .lyrics-pill {
      position: fixed;
      bottom: 62px;
      left: 50%;
      transform: translateX(-50%) translateY(10px);
      z-index: 15;
      max-width: min(540px, 90vw);
      padding: 10px 20px;
      border-radius: 18px;
      background: rgba(88, 44, 10, 0.36);
      backdrop-filter: blur(14px);
      -webkit-backdrop-filter: blur(14px);
      border: 1px solid rgba(255, 246, 214, 0.35);
      color: #fffdf7;
      text-align: center;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.35s ease, transform 0.35s ease;
    }

    .lyrics-pill.visible {
      opacity: 1;
      transform: translateX(-50%) translateY(0);
    }

    .lyrics-main {
      font-size: 0.94rem;
      font-weight: 600;
      text-shadow: 0 1px 8px rgba(55, 25, 4, 0.45);
    }

    .lyrics-sub {
      font-size: 0.76rem;
      color: rgba(255, 244, 210, 0.85);
      margin-top: 2px;
    }

    @media (max-width: 480px) {
      .glass-card {
        padding: 26px 22px 24px;
        border-radius: 26px;
      }
      .waveform-box {
        height: 54px;
        gap: 3px;
        margin-bottom: 16px;
      }
      .controls-row {
        gap: 24px;
      }
      .dedication-badge {
        bottom: 14px;
        left: 14px;
        font-size: 0.76rem;
        padding: 7px 12px;
      }
      .magic-bloom-btn {
        top: 14px;
        padding: 9px 16px;
        font-size: 0.8rem;
        white-space: nowrap;
      }
      .sparkle-boost-btn {
        top: 54px;
        padding: 7px 14px;
        font-size: 0.75rem;
        white-space: nowrap;
      }
      .lyrics-toggle-btn {
        bottom: 14px;
        right: 14px;
      }
    }
  </style>
</head>
<body>
  <!-- Escenario ilustrado completo: cielo, rayos de sol, nubes, campo de girasoles, abejas y polen -->
  <canvas id="sceneCanvas"></canvas>

  <!-- Botón mágico para abrir girasoles, atraer abejas y lanzar fuegos artificiales -->
  <button class="magic-bloom-btn" id="magicBloomBtn" title="Abrir girasoles, atraer abejas y lanzar fuegos artificiales">
    <span>🌻</span>
    <span id="magicBtnLabel">Florecer y Celebrar 🎆</span>
  </button>

  <!-- Botón para aumentar el brillo general y lanzar fuegos artificiales detallados -->
  <button class="sparkle-boost-btn" id="sparkleBoostBtn" title="Aumentar el brillo dorado y lanzar fuegos artificiales detallados">
    <span>✨</span>
    <span id="sparkleBtnLabel">Más Brillo y Fuegos</span>
  </button>

  <!-- Tarjeta central Glassmorphism -->
  <main class="glass-card" id="playerCard" aria-label="Reproductor See You Again">
    <h1 class="track-title">SEE YOU AGAIN</h1>
    <p class="track-artist">Tyler, The Creator ft. Kali Uchis</p>

    <!-- Visualizador de forma de onda de audio -->
    <div class="waveform-box" id="waveformBox" title="Haz clic para reproducir o pausar"></div>

    <!-- Barra de progreso -->
    <div class="progress-wrapper" id="progressWrapper" role="slider" aria-label="Progreso de la canción" aria-valuemin="0" aria-valuemax="194" aria-valuenow="84">
      <div class="progress-track">
        <div class="progress-fill" id="progressFill"></div>
        <div class="progress-thumb" id="progressThumb"></div>
      </div>
    </div>

    <!-- Marca de tiempo -->
    <div class="time-row">
      <span id="currentTimeLabel">01:24</span>
      <span id="durationTimeLabel">03:14</span>
    </div>

    <!-- Controles: Anterior, Play/Pausa, Siguiente -->
    <div class="controls-row">
      <button class="icon-btn step-btn" id="prevBtn" aria-label="Retroceder 10 segundos" title="Retroceder 10s">
        <svg viewBox="0 0 24 24">
          <path d="M6 6h2.2v12H6zm3.3 6 8.7 6V6z" />
        </svg>
      </button>

      <button class="play-pause-btn" id="playPauseBtn" aria-label="Reproducir o pausar" title="Reproducir / Pausar">
        <svg id="playPauseIcon" viewBox="0 0 24 24">
          <path d="M6 5h4v14H6zm8 0h4v14h-4z" />
        </svg>
      </button>

      <button class="icon-btn step-btn" id="nextBtn" aria-label="Adelantar 10 segundos" title="Adelantar 10s">
        <svg viewBox="0 0 24 24">
          <path d="M15.8 6H18v12h-2.2zM6 18l8.7-6L6 6z" />
        </svg>
      </button>
    </div>
  </main>

  <!-- Dedicatoria en la esquina inferior izquierda -->
  <div class="dedication-badge" id="dedicationBadge">🌻 para la caca de fanny</div>

  <!-- Letra sincronizada opcional -->
  <div class="lyrics-pill" id="lyricsPill">
    <div class="lyrics-main" id="lyricsMain">Can I get a kiss? And can I make it last forever?</div>
    <div class="lyrics-sub" id="lyricsSub">¿Me das un beso? ¿Y podemos hacer que dure para siempre?</div>
  </div>
  <button class="lyrics-toggle-btn" id="toggleLyricsBtn" title="Mostrar o esconder letra sincronizada">♪ Letra</button>

  <script>
    // =========================================================================
    // 1. ESCENA ILUSTRADA EN CANVAS (CIELO DORADO, RAYOS, NUBES, GIRASOLES, ABEJAS, FUEGOS ARTIFICIALES Y POLEN)
    // =========================================================================
    const canvas = document.getElementById('sceneCanvas');
    const ctx = canvas.getContext('2d');

    let W = 0;
    let H = 0;
    let dpr = 1;

    // Colecciones de elementos del escenario
    let sunflowers = [];
    let clouds = [];
    let bees = [];
    let pollenMotes = [];
    let grassBlades = [];
    let fireworks = [];
    let fireworkSparks = [];

    // Estado de floración de los girasoles (false = capullos cerrados, true = abiertos con abejas y fuegos artificiales)
    let isBloomed = false;
    let bloomStartTime = 0;

    // Nivel extra de brillo ambiental y destellos dorados controlado por botón
    let glowBoostLevel = 0;
    let extraSparkles = [];

    // Semilla determinista ligera para mantener armonía visual al redimensionar
    function seededRandom(seed) {
      const x = Math.sin(seed * 9301 + 49297) * 233280;
      return x - Math.floor(x);
    }

    function resizeCanvas() {
      dpr = Math.min(window.devicePixelRatio || 1, 2);
      W = window.innerWidth;
      H = window.innerHeight;
      canvas.width = Math.floor(W * dpr);
      canvas.height = Math.floor(H * dpr);
      ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
      buildSceneEntities();
    }

    function buildSceneEntities() {
      sunflowers = [];
      clouds = [];
      pollenMotes = [];
      grassBlades = [];

      // 1. Nubes pintadas con iluminación cálida del atardecer
      const cloudDefs = [
        { rx: 0.14, ry: 0.24, scale: 1.05, speed: 0.0045 },
        { rx: 0.36, ry: 0.20, scale: 0.85, speed: 0.0035 },
        { rx: 0.56, ry: 0.25, scale: 0.72, speed: 0.003 },
        { rx: 0.82, ry: 0.22, scale: 1.15, speed: 0.004 }
      ];
      clouds = cloudDefs.map((c, idx) => ({
        baseX: W * c.rx,
        baseY: H * c.ry,
        x: W * c.rx,
        y: H * c.ry,
        scale: c.scale * Math.min(1.15, Math.max(0.68, W / 1280)),
        speed: c.speed,
        phase: idx * 1.7
      }));

      // 2. Campo de girasoles en perspectiva desde el horizonte (H * 0.49) hasta el primer plano (H * 1.04)
      const horizonY = H * 0.495;
      const rows = 9;
      let seedCounter = 1;

      for (let r = 0; r < rows; r++) {
        // t va de 0 (lejos en el horizonte) a 1 (cerca en primer plano)
        const t = r / (rows - 1);
        const easedT = Math.pow(t, 1.32);
        const rowY = horizonY + easedT * (H * 0.54);

        // Separación horizontal proporcional a la profundidad
        const spacing = Math.max(26, (W / 18) * (0.42 + easedT * 1.35));
        const cols = Math.ceil(W / spacing) + 3;
        const offsetX = (r % 2) * (spacing * 0.5);

        for (let c = -1; c < cols; c++) {
          const rnd1 = seededRandom(seedCounter++);
          const rnd2 = seededRandom(seedCounter++);
          const rnd3 = seededRandom(seedCounter++);

          const x = c * spacing + offsetX + (rnd1 - 0.5) * spacing * 0.42;
          const y = rowY + (rnd2 - 0.5) * (8 + easedT * 16);

          // Dejar una ligera apertura central en las filas intermedias para realzar la tarjeta glassmorphism
          const centerDist = Math.abs(x - W * 0.5) / (W * 0.5);
          const centerFactor = 0.76 + 0.24 * Math.min(1, centerDist * 1.25);

          const baseRadius = (6 + easedT * 46) * (0.82 + rnd3 * 0.36) * centerFactor * Math.min(1.25, Math.max(0.75, W / 1280));
          const tilt = (rnd1 - 0.5) * 0.55;

          sunflowers.push({
            x,
            y,
            radius: baseRadius,
            tilt,
            depth: easedT,
            swayPhase: rnd2 * Math.PI * 2,
            swayAmp: 0.025 + (1 - easedT) * 0.02,
            petalCount: Math.floor(20 + easedT * 8),
            hueShift: (rnd2 - 0.5) * 8,
            hasStem: easedT > 0.25,
            bloomDelay: rnd1 * 1100 + (1 - easedT) * 450,
            currentOpen: 0.14,
            triggeredByBee: false
          });
        }
      }

      // 3. Motas de polen dorado flotantes en el aire y sobre los girasoles
      const moteCount = Math.floor(Math.min(95, Math.max(45, (W * H) / 18000)));
      for (let i = 0; i < moteCount; i++) {
        const r1 = seededRandom(500 + i);
        const r2 = seededRandom(900 + i);
        const r3 = seededRandom(1300 + i);
        pollenMotes.push({
          x: r1 * W,
          y: H * 0.12 + r2 * H * 0.88,
          r: 1.2 + r3 * 2.6,
          vx: (r1 - 0.5) * 0.22,
          vy: -0.12 - r2 * 0.28,
          phase: r3 * Math.PI * 2,
          pulseSpeed: 0.0018 + r1 * 0.0022
        });
      }

      // 4. Hojas y tallos de primer plano
      const bladeCount = Math.floor(W / 24);
      for (let i = 0; i < bladeCount; i++) {
        const g1 = seededRandom(2000 + i);
        const g2 = seededRandom(2500 + i);
        grassBlades.push({
          x: (i / bladeCount) * W + (g1 - 0.5) * 20,
          y: H + 8,
          h: 36 + g2 * 58,
          lean: (g1 - 0.5) * 34,
          phase: g2 * Math.PI * 2
        });
      }

      // 5. Partículas extra de brillo dorado cuando se activa el modo de más brillo
      extraSparkles = [];
      const extraCount = 55;
      for (let i = 0; i < extraCount; i++) {
        const s1 = seededRandom(3200 + i);
        const s2 = seededRandom(3800 + i);
        const s3 = seededRandom(4400 + i);
        extraSparkles.push({
          x: s1 * W,
          y: s2 * H,
          size: 2.2 + s3 * 4.2,
          vx: (s1 - 0.5) * 0.35,
          vy: -0.25 - s2 * 0.4,
          phase: s3 * Math.PI * 2,
          rot: s1 * Math.PI
        });
      }
    }

    // Inicializar abejas en distintos puntos de la escena (por encima de los girasoles y en el cielo)
    function initBees() {
      const beeSpecs = [
        { rx: 0.24, ry: 0.24, orbitX: 52, orbitY: 22, speed: 0.0014, scale: 1.05, phase: 0.2, flip: false },
        { rx: 0.18, ry: 0.37, orbitX: 34, orbitY: 16, speed: 0.0017, scale: 0.72, phase: 1.6, flip: false },
        { rx: 0.35, ry: 0.72, orbitX: 46, orbitY: 20, speed: 0.0015, scale: 0.95, phase: 2.7, flip: true },
        { rx: 0.75, ry: 0.28, orbitX: 56, orbitY: 24, speed: 0.0013, scale: 1.02, phase: 3.8, flip: true },
        { rx: 0.83, ry: 0.39, orbitX: 32, orbitY: 14, speed: 0.0019, scale: 0.64, phase: 4.9, flip: false },
        { rx: 0.75, ry: 0.76, orbitX: 48, orbitY: 22, speed: 0.0016, scale: 0.96, phase: 5.6, flip: true }
      ];

      bees = beeSpecs.map((b, idx) => {
        const fromLeft = idx % 2 === 0;
        const startX = fromLeft ? -70 - idx * 26 : W + 70 + idx * 26;
        const startY = H * (0.22 + (idx % 3) * 0.18);
        return {
          targetX: W * b.rx,
          targetY: H * b.ry,
          x: startX,
          y: startY,
          orbitX: b.orbitX,
          orbitY: b.orbitY,
          speed: b.speed,
          scale: b.scale,
          phase: b.phase,
          flip: b.flip,
          wingPhase: idx * 1.1,
          focusFlower: null
        };
      });
    }

    // Dibuja el cielo cálido del atardecer, el resplandor solar y los rayos diagonales
    function drawSkyAndSun(time) {
      const skyGrad = ctx.createLinearGradient(0, 0, 0, H * 0.56);
      skyGrad.addColorStop(0.0, '#d8822b');
      skyGrad.addColorStop(0.32, '#eb9d3e');
      skyGrad.addColorStop(0.68, '#f7c46c');
      skyGrad.addColorStop(1.0, '#ffe29a');
      ctx.fillStyle = skyGrad;
      ctx.fillRect(0, 0, W, H * 0.58);

      const sunX = W * 0.52;
      const sunY = H * 0.25;
      const sunRadius = Math.max(W, H) * (0.42 + glowBoostLevel * 0.08);

      const sunGlow = ctx.createRadialGradient(sunX, sunY, 10, sunX, sunY, sunRadius);
      sunGlow.addColorStop(0.0, `rgba(255, 253, 232, ${Math.min(1, 0.95 + glowBoostLevel * 0.05)})`);
      sunGlow.addColorStop(0.18, `rgba(255, 236, 168, ${Math.min(0.9, 0.62 + glowBoostLevel * 0.14)})`);
      sunGlow.addColorStop(0.48, `rgba(248, 190, 92, ${Math.min(0.55, 0.24 + glowBoostLevel * 0.12)})`);
      sunGlow.addColorStop(1.0, 'rgba(232, 148, 52, 0)');
      ctx.fillStyle = sunGlow;
      ctx.fillRect(0, 0, W, H * 0.65);

      ctx.save();
      const rayCount = 11;
      for (let i = 0; i < rayCount; i++) {
        const baseAngle = -0.52 + (i / (rayCount - 1)) * 1.12;
        const drift = Math.sin(time * 0.00035 + i * 1.3) * 0.025;
        const angle = baseAngle + drift;
        const rayLen = Math.hypot(W, H) * 0.95;
        const spread = 0.045 + (i % 3) * 0.022;

        const rayGrad = ctx.createLinearGradient(
          sunX,
          sunY,
          sunX + Math.cos(angle) * rayLen,
          sunY + Math.sin(angle) * rayLen
        );
        const alpha = (0.075 + (i % 2) * 0.035) * (1 + glowBoostLevel * 0.55);
        rayGrad.addColorStop(0, `rgba(255, 249, 218, ${Math.min(0.42, alpha)})`);
        rayGrad.addColorStop(0.55, `rgba(255, 224, 138, ${Math.min(0.24, alpha * 0.45)})`);
        rayGrad.addColorStop(1, 'rgba(255, 210, 110, 0)');

        ctx.fillStyle = rayGrad;
        ctx.beginPath();
        ctx.moveTo(sunX, sunY);
        ctx.lineTo(sunX + Math.cos(angle - spread) * rayLen, sunY + Math.sin(angle - spread) * rayLen);
        ctx.lineTo(sunX + Math.cos(angle + spread) * rayLen, sunY + Math.sin(angle + spread) * rayLen);
        ctx.closePath();
        ctx.fill();
      }
      ctx.restore();
    }

    // Dibuja una nube ilustrada con volumen suave e iluminación dorada
    function drawCloud(cloud, time) {
      cloud.x = cloud.baseX + Math.sin(time * cloud.speed + cloud.phase) * 18;
      cloud.y = cloud.baseY + Math.cos(time * cloud.speed * 0.8 + cloud.phase) * 4;

      ctx.save();
      ctx.translate(cloud.x, cloud.y);
      ctx.scale(cloud.scale, cloud.scale);

      const puffs = [
        { x: -68, y: 14, r: 34 },
        { x: -38, y: -6, r: 46 },
        { x: -4, y: -22, r: 54 },
        { x: 34, y: -8, r: 44 },
        { x: 66, y: 12, r: 34 },
        { x: -42, y: 20, r: 36 },
        { x: 0, y: 18, r: 42 },
        { x: 40, y: 20, r: 36 }
      ];

      ctx.fillStyle = 'rgba(214, 134, 62, 0.36)';
      ctx.beginPath();
      for (const p of puffs) {
        ctx.moveTo(p.x + p.r, p.y + 7);
        ctx.arc(p.x, p.y + 7, p.r, 0, Math.PI * 2);
      }
      ctx.fill();

      const cloudGrad = ctx.createLinearGradient(0, -65, 0, 48);
      cloudGrad.addColorStop(0.0, '#fffdf5');
      cloudGrad.addColorStop(0.55, '#ffe8b8');
      cloudGrad.addColorStop(1.0, '#f2b56b');

      ctx.fillStyle = cloudGrad;
      ctx.beginPath();
      for (const p of puffs) {
        ctx.moveTo(p.x + p.r, p.y);
        ctx.arc(p.x, p.y, p.r, 0, Math.PI * 2);
      }
      ctx.fill();

      ctx.restore();
    }

    // Dibuja colinas lejanas y la base verde-dorada del campo de girasoles
    function drawFieldGround() {
      const horizonY = H * 0.495;

      const hillGrad = ctx.createLinearGradient(0, horizonY - 24, 0, horizonY + 34);
      hillGrad.addColorStop(0, '#c99842');
      hillGrad.addColorStop(1, '#8c772b');
      ctx.fillStyle = hillGrad;
      ctx.beginPath();
      ctx.moveTo(0, horizonY + 26);
      ctx.quadraticCurveTo(W * 0.25, horizonY - 14, W * 0.52, horizonY + 4);
      ctx.quadraticCurveTo(W * 0.78, horizonY + 18, W, horizonY - 10);
      ctx.lineTo(W, horizonY + 40);
      ctx.lineTo(0, horizonY + 40);
      ctx.closePath();
      ctx.fill();

      const fieldGrad = ctx.createLinearGradient(0, horizonY, 0, H);
      fieldGrad.addColorStop(0.0, '#857d28');
      fieldGrad.addColorStop(0.35, '#5d691e');
      fieldGrad.addColorStop(0.75, '#3a4b15');
      fieldGrad.addColorStop(1.0, '#24330d');
      ctx.fillStyle = fieldGrad;
      ctx.fillRect(0, horizonY, W, H - horizonY);
    }

    // Lanza un fuego artificial desde la parte baja hacia el cielo dorado
    function launchFirework(customX = null, customTargetY = null) {
      const startX = customX !== null ? customX : W * (0.14 + Math.random() * 0.72);
      const startY = H * 0.58;
      const targetX = startX + (Math.random() - 0.5) * (W * 0.14);
      const targetY = customTargetY !== null ? customTargetY : H * (0.11 + Math.random() * 0.24);

      const palettes = [
        ['#fff8d6', '#ffd15c', '#ff9f1c'],
        ['#ffffff', '#ffe58f', '#f77f00'],
        ['#fff3b0', '#ffb703', '#fb8500'],
        ['#fffdf2', '#ffe082', '#ff8c42']
      ];
      const palette = palettes[Math.floor(Math.random() * palettes.length)];

      fireworks.push({
        x: startX,
        y: startY,
        startX,
        startY,
        targetX,
        targetY,
        progress: 0,
        speed: 0.024 + Math.random() * 0.012,
        palette,
        trail: []
      });
    }

    function explodeFirework(fw) {
      const sparkCount = 68;
      for (let i = 0; i < sparkCount; i++) {
        const angle = (i / sparkCount) * Math.PI * 2 + (Math.random() - 0.5) * 0.14;
        const ringFactor = i % 3 === 0 ? 1.28 : (i % 2 === 0 ? 0.95 : 0.62);
        const speed = (1.3 + Math.random() * 3.9) * ringFactor;
        const color = fw.palette[i % fw.palette.length];
        fireworkSparks.push({
          x: fw.targetX,
          y: fw.targetY,
          prevX: fw.targetX,
          prevY: fw.targetY,
          vx: Math.cos(angle) * speed,
          vy: Math.sin(angle) * speed - 0.55,
          alpha: 1,
          decay: 0.011 + Math.random() * 0.011,
          size: 1.4 + Math.random() * 2.5,
          color,
          twinklePhase: Math.random() * Math.PI * 2,
          canSplit: i % 8 === 0
        });
      }

      // Destello central luminoso de la explosión
      fireworkSparks.push({
        x: fw.targetX,
        y: fw.targetY,
        prevX: fw.targetX,
        prevY: fw.targetY,
        vx: 0,
        vy: 0,
        alpha: 0.95,
        decay: 0.045,
        size: 18,
        color: '#fffef2',
        isFlash: true,
        twinklePhase: 0,
        canSplit: false
      });
    }

    function updateAndDrawFireworks() {
      for (let i = fireworks.length - 1; i >= 0; i--) {
        const fw = fireworks[i];
        fw.progress += fw.speed;
        const p = Math.min(1, fw.progress);
        const easeOut = 1 - Math.pow(1 - p, 2);

        const prevX = fw.x;
        const prevY = fw.y;
        fw.x = fw.startX + (fw.targetX - fw.startX) * easeOut;
        fw.y = fw.startY + (fw.targetY - fw.startY) * easeOut;

        fw.trail.push({ x: fw.x, y: fw.y });
        if (fw.trail.length > 9) {
          fw.trail.shift();
        }

        ctx.save();
        for (let t = 0; t < fw.trail.length; t++) {
          const pt = fw.trail[t];
          const trailRatio = (t + 1) / fw.trail.length;
          ctx.fillStyle = `rgba(255, 236, 165, ${trailRatio * 0.55})`;
          ctx.beginPath();
          ctx.arc(pt.x, pt.y, 1.2 + trailRatio * 2.2, 0, Math.PI * 2);
          ctx.fill();
        }

        ctx.strokeStyle = 'rgba(255, 248, 210, 0.85)';
        ctx.lineWidth = 2.2;
        ctx.beginPath();
        ctx.moveTo(prevX, prevY);
        ctx.lineTo(fw.x, fw.y);
        ctx.stroke();

        ctx.fillStyle = '#fffef5';
        ctx.shadowBlur = 12;
        ctx.shadowColor = '#ffd15c';
        ctx.beginPath();
        ctx.arc(fw.x, fw.y, 2.8, 0, Math.PI * 2);
        ctx.fill();
        ctx.restore();

        if (fw.progress >= 1) {
          explodeFirework(fw);
          fireworks.splice(i, 1);
        }
      }

      for (let i = fireworkSparks.length - 1; i >= 0; i--) {
        const sp = fireworkSparks[i];
        sp.prevX = sp.x;
        sp.prevY = sp.y;
        sp.x += sp.vx;
        sp.y += sp.vy;
        sp.vy += sp.isFlash ? 0 : 0.042;
        sp.vx *= sp.isFlash ? 1 : 0.985;
        sp.alpha -= sp.decay;
        sp.twinklePhase += 0.28;

        if (sp.canSplit && sp.alpha < 0.58 && sp.alpha > 0.42) {
          sp.canSplit = false;
          for (let s = 0; s < 3; s++) {
            const subAngle = (s / 3) * Math.PI * 2 + sp.twinklePhase;
            fireworkSparks.push({
              x: sp.x,
              y: sp.y,
              prevX: sp.x,
              prevY: sp.y,
              vx: sp.vx * 0.45 + Math.cos(subAngle) * 1.15,
              vy: sp.vy * 0.45 + Math.sin(subAngle) * 1.15,
              alpha: sp.alpha * 0.85,
              decay: 0.024,
              size: Math.max(1.1, sp.size * 0.65),
              color: '#fff7c2',
              twinklePhase: s,
              canSplit: false
            });
          }
        }

        if (sp.alpha <= 0) {
          fireworkSparks.splice(i, 1);
          continue;
        }

        ctx.save();
        if (sp.isFlash) {
          const flashRadius = sp.size * (1.8 - sp.alpha);
          const flashGrad = ctx.createRadialGradient(sp.x, sp.y, 0, sp.x, sp.y, Math.max(2, flashRadius));
          flashGrad.addColorStop(0, `rgba(255, 254, 240, ${sp.alpha * 0.75})`);
          flashGrad.addColorStop(0.5, `rgba(255, 214, 102, ${sp.alpha * 0.35})`);
          flashGrad.addColorStop(1, 'rgba(255, 180, 50, 0)');
          ctx.fillStyle = flashGrad;
          ctx.beginPath();
          ctx.arc(sp.x, sp.y, Math.max(2, flashRadius), 0, Math.PI * 2);
          ctx.fill();
        } else {
          const flicker = 0.65 + 0.35 * Math.sin(sp.twinklePhase);
          ctx.globalAlpha = Math.max(0, sp.alpha * flicker);
          ctx.strokeStyle = sp.color;
          ctx.lineWidth = Math.max(1, sp.size * 0.72);
          ctx.lineCap = 'round';
          ctx.beginPath();
          ctx.moveTo(sp.prevX, sp.prevY);
          ctx.lineTo(sp.x, sp.y);
          ctx.stroke();

          ctx.fillStyle = sp.color;
          ctx.shadowBlur = 12 + glowBoostLevel * 6;
          ctx.shadowColor = sp.color;
          ctx.beginPath();
          ctx.arc(sp.x, sp.y, sp.size, 0, Math.PI * 2);
          ctx.fill();
        }
        ctx.restore();
      }
    }

    /**
     * Dibuja un girasol ilustrado con pétalos en dos capas, sombra interior y disco central texturizado.
     * Permanece cerrado hasta que una abeja llega sobre él y activa su apertura.
     */
    function drawSunflower(sf, time) {
      let beeIsOverFlower = false;
      if (isBloomed && bees.length > 0) {
        const proximityThreshold = Math.max(46, sf.radius * 2.15);
        for (let b = 0; b < bees.length; b++) {
          const bee = bees[b];
          const dx = bee.x - sf.x;
          const dy = bee.y - sf.y;
          const dist = Math.hypot(dx, dy);
          if (dist <= proximityThreshold) {
            beeIsOverFlower = true;
            sf.triggeredByBee = true;
            break;
          }
        }
      }

      const targetOpen = (isBloomed && (beeIsOverFlower || sf.triggeredByBee)) ? 1 : 0.14;
      const openLerpSpeed = targetOpen > sf.currentOpen ? 0.065 : 0.04;
      sf.currentOpen += (targetOpen - sf.currentOpen) * openLerpSpeed;
      const openFactor = sf.currentOpen;

      const sway = Math.sin(time * 0.0014 + sf.swayPhase) * sf.swayAmp;
      const r = sf.radius;

      ctx.save();
      ctx.translate(sf.x, sf.y);
      ctx.rotate(sf.tilt + sway);

      if (sf.hasStem) {
        const stemLen = r * 1.95;
        ctx.strokeStyle = '#364d14';
        ctx.lineWidth = Math.max(2, r * 0.13);
        ctx.lineCap = 'round';
        ctx.beginPath();
        ctx.moveTo(0, r * 0.45);
        ctx.quadraticCurveTo(r * 0.25, r * 1.2, r * 0.1, stemLen);
        ctx.stroke();

        if (r > 18) {
          ctx.fillStyle = '#435e18';
          ctx.beginPath();
          ctx.ellipse(-r * 0.42, r * 1.15, r * 0.46, r * 0.17, -0.45, 0, Math.PI * 2);
          ctx.fill();
        }
      }

      const closedScaleX = 0.24 + openFactor * 0.76;
      const closedScaleY = 0.72 + openFactor * 0.28;
      ctx.scale(closedScaleX, closedScaleY);

      const backCount = sf.petalCount;
      const backLen = r * (0.58 + openFactor * 0.42);
      const backWid = r * (0.14 + openFactor * 0.08);

      for (let i = 0; i < backCount; i++) {
        const a = (i / backCount) * Math.PI * 2 + 0.08;
        ctx.save();
        ctx.rotate(a);
        ctx.fillStyle = i % 2 === 0 ? '#d97b14' : '#e68c19';
        ctx.beginPath();
        ctx.ellipse(0, -r * 0.42 - backLen * 0.45, backWid, backLen * 0.56, 0, 0, Math.PI * 2);
        ctx.fill();
        ctx.restore();
      }

      const frontCount = sf.petalCount;
      const frontLen = r * (0.54 + openFactor * 0.44);
      const frontWid = r * (0.15 + openFactor * 0.085);

      for (let i = 0; i < frontCount; i++) {
        const a = (i / frontCount) * Math.PI * 2;
        ctx.save();
        ctx.rotate(a);

        const pGrad = ctx.createLinearGradient(0, -r * 0.35, 0, -r * 0.35 - frontLen);
        pGrad.addColorStop(0.0, '#f39c1b');
        pGrad.addColorStop(0.45, '#ffbe2e');
        pGrad.addColorStop(1.0, '#ffe066');

        ctx.fillStyle = pGrad;
        ctx.beginPath();
        ctx.moveTo(-frontWid * 0.65, -r * 0.36);
        ctx.quadraticCurveTo(-frontWid * 1.15, -r * 0.36 - frontLen * 0.58, 0, -r * 0.36 - frontLen);
        ctx.quadraticCurveTo(frontWid * 1.15, -r * 0.36 - frontLen * 0.58, frontWid * 0.65, -r * 0.36);
        ctx.closePath();
        ctx.fill();
        ctx.restore();
      }

      const centerR = r * (0.44 + openFactor * 0.06);
      const diskGrad = ctx.createRadialGradient(-centerR * 0.2, -centerR * 0.2, centerR * 0.1, 0, 0, centerR);
      diskGrad.addColorStop(0.0, '#5a3212');
      diskGrad.addColorStop(0.65, '#3b1e08');
      diskGrad.addColorStop(1.0, '#241104');

      ctx.fillStyle = diskGrad;
      ctx.beginPath();
      ctx.arc(0, 0, centerR, 0, Math.PI * 2);
      ctx.fill();

      if (centerR > 6 && openFactor > 0.25) {
        ctx.fillStyle = 'rgba(255, 198, 78, 0.26)';
        const dots = Math.min(28, Math.floor(centerR * 1.1));
        for (let d = 0; d < dots; d++) {
          const rad = Math.sqrt(d / dots) * centerR * 0.78;
          const theta = d * 2.39996;
          ctx.beginPath();
          ctx.arc(Math.cos(theta) * rad, Math.sin(theta) * rad, Math.max(0.8, centerR * 0.055), 0, Math.PI * 2);
          ctx.fill();
        }
      }

      if (openFactor < 0.72) {
        const budAlpha = 1 - openFactor / 0.72;
        ctx.save();
        ctx.globalAlpha = budAlpha * 0.92;
        const budGrad = ctx.createLinearGradient(0, -centerR * 1.25, 0, centerR * 1.15);
        budGrad.addColorStop(0, '#5e7a22');
        budGrad.addColorStop(0.55, '#435e18');
        budGrad.addColorStop(1, '#2b3e0e');
        ctx.fillStyle = budGrad;
        ctx.beginPath();
        ctx.ellipse(0, 0, centerR * 0.88, centerR * 1.22, 0, 0, Math.PI * 2);
        ctx.fill();

        ctx.strokeStyle = 'rgba(182, 212, 92, 0.35)';
        ctx.lineWidth = Math.max(1, r * 0.03);
        ctx.beginPath();
        ctx.moveTo(0, -centerR * 1.1);
        ctx.lineTo(0, centerR * 1.05);
        ctx.stroke();
        ctx.restore();
      }

      ctx.restore();
    }

    /**
     * Dibuja una abeja ilustrada con alas translúcidas en movimiento rápido, rayas y brillo cálido.
     * Guiada progresivamente hacia los girasoles cerrados para ir abriéndolos a su paso.
     */
    function drawBee(bee, time) {
      if (!isBloomed) return;

      if (!bee.focusFlower || bee.focusFlower.triggeredByBee) {
        const closedCandidates = sunflowers.filter(s => !s.triggeredByBee && s.depth > 0.12);
        if (closedCandidates.length > 0) {
          const pickedIndex = Math.floor((Math.sin(time * 0.0017 + bee.phase * 5) * 0.5 + 0.5) * closedCandidates.length);
          bee.focusFlower = closedCandidates[pickedIndex % closedCandidates.length];
        } else {
          bee.focusFlower = null;
        }
      }

      const anchorX = bee.focusFlower ? bee.focusFlower.x : bee.targetX;
      const anchorY = bee.focusFlower ? bee.focusFlower.y - Math.max(8, bee.focusFlower.radius * 0.35) : bee.targetY;

      const orbitX = anchorX + Math.cos(time * bee.speed * 1.45 + bee.phase) * Math.min(24, bee.orbitX);
      const orbitY = anchorY + Math.sin(time * bee.speed * 1.85 + bee.phase) * Math.min(14, bee.orbitY);

      bee.x += (orbitX - bee.x) * 0.042;
      bee.y += (orbitY - bee.y) * 0.042;

      const x = bee.x;
      const y = bee.y;
      const pitch = Math.sin(time * bee.speed * 2.2 + bee.phase) * 0.14;
      const flap = Math.sin(time * 0.055 + bee.wingPhase);

      ctx.save();
      ctx.translate(x, y);
      ctx.scale(bee.flip ? -bee.scale : bee.scale, bee.scale);
      ctx.rotate(pitch);

      const halo = ctx.createRadialGradient(0, 0, 2, 0, 0, 28);
      halo.addColorStop(0, 'rgba(255, 232, 130, 0.35)');
      halo.addColorStop(1, 'rgba(255, 200, 70, 0)');
      ctx.fillStyle = halo;
      ctx.beginPath();
      ctx.arc(0, 0, 28, 0, Math.PI * 2);
      ctx.fill();

      ctx.save();
      ctx.translate(-2, -7);
      ctx.rotate(-0.45 + flap * 0.52);
      ctx.fillStyle = 'rgba(255, 252, 236, 0.72)';
      ctx.strokeStyle = 'rgba(255, 240, 190, 0.85)';
      ctx.lineWidth = 1;
      ctx.beginPath();
      ctx.ellipse(-4, -7, 11, 5.5, -0.35, 0, Math.PI * 2);
      ctx.fill();
      ctx.stroke();
      ctx.restore();

      ctx.save();
      ctx.translate(2, -6);
      ctx.rotate(-0.2 - flap * 0.38);
      ctx.fillStyle = 'rgba(255, 248, 220, 0.56)';
      ctx.beginPath();
      ctx.ellipse(-2, -5, 8.5, 4.2, -0.2, 0, Math.PI * 2);
      ctx.fill();
      ctx.restore();

      ctx.strokeStyle = '#2b1606';
      ctx.lineWidth = 1.5;
      ctx.lineCap = 'round';
      for (let l = -1; l <= 1; l++) {
        const lx = l * 4.5;
        ctx.beginPath();
        ctx.moveTo(lx, 5);
        ctx.lineTo(lx - 2, 11);
        ctx.lineTo(lx - 5, 12.5);
        ctx.stroke();
      }

      const bodyGrad = ctx.createLinearGradient(-14, -7, 12, 7);
      bodyGrad.addColorStop(0.0, '#3a1d08');
      bodyGrad.addColorStop(0.28, '#f7a61c');
      bodyGrad.addColorStop(0.65, '#ffca28');
      bodyGrad.addColorStop(1.0, '#4a250a');

      ctx.fillStyle = bodyGrad;
      ctx.beginPath();
      ctx.ellipse(0, 0, 13.5, 8.2, 0, 0, Math.PI * 2);
      ctx.fill();

      ctx.fillStyle = '#2c1505';
      const stripes = [-6.5, -1.5, 3.5];
      for (const sx of stripes) {
        ctx.beginPath();
        ctx.ellipse(sx, 0, 2.1, 7.6, 0, 0, Math.PI * 2);
        ctx.fill();
      }

      ctx.fillStyle = '#241104';
      ctx.beginPath();
      ctx.arc(11.5, -1, 5.4, 0, Math.PI * 2);
      ctx.fill();

      ctx.fillStyle = '#120802';
      ctx.beginPath();
      ctx.ellipse(13.2, -1.8, 2.2, 2.8, -0.2, 0, Math.PI * 2);
      ctx.fill();

      ctx.fillStyle = 'rgba(255, 255, 255, 0.75)';
      ctx.beginPath();
      ctx.arc(13.8, -2.6, 0.9, 0, Math.PI * 2);
      ctx.fill();

      ctx.strokeStyle = '#241104';
      ctx.lineWidth = 1.3;
      ctx.beginPath();
      ctx.moveTo(14.5, -5.2);
      ctx.quadraticCurveTo(18.5, -11, 21, -9.5);
      ctx.moveTo(15.5, -3.5);
      ctx.quadraticCurveTo(20, -7.5, 22.5, -5.5);
      ctx.stroke();

      ctx.restore();
    }

    function drawPollenMotes(time) {
      const moteScale = 1 + glowBoostLevel * 0.45;
      for (const m of pollenMotes) {
        m.x += m.vx + Math.sin(time * 0.001 + m.phase) * 0.18;
        m.y += m.vy;

        if (m.y < H * 0.08) {
          m.y = H * 0.98;
          m.x = Math.random() * W;
        }
        if (m.x < -10) m.x = W + 10;
        if (m.x > W + 10) m.x = -10;

        const twinkle = 0.45 + 0.55 * Math.sin(time * m.pulseSpeed + m.phase);

        ctx.save();
        const glowR = m.r * 4.5 * moteScale;
        const g = ctx.createRadialGradient(m.x, m.y, 0, m.x, m.y, glowR);
        g.addColorStop(0, `rgba(255, 250, 210, ${Math.min(1, 0.9 * twinkle * moteScale)})`);
        g.addColorStop(0.4, `rgba(255, 214, 92, ${Math.min(0.85, 0.42 * twinkle * moteScale)})`);
        g.addColorStop(1, 'rgba(255, 190, 60, 0)');
        ctx.fillStyle = g;
        ctx.beginPath();
        ctx.arc(m.x, m.y, glowR, 0, Math.PI * 2);
        ctx.fill();

        ctx.fillStyle = `rgba(255, 253, 232, ${Math.min(1, 0.95 * twinkle)})`;
        ctx.beginPath();
        ctx.arc(m.x, m.y, m.r * 0.65 * moteScale, 0, Math.PI * 2);
        ctx.fill();
        ctx.restore();
      }

      // Destellos de estrella dorada adicionales cuando el brillo está potenciado
      if (glowBoostLevel > 0) {
        for (const sp of extraSparkles) {
          sp.x += sp.vx;
          sp.y += sp.vy;
          sp.rot += 0.015;
          if (sp.y < -20) {
            sp.y = H + 15;
            sp.x = Math.random() * W;
          }
          if (sp.x < -20) sp.x = W + 15;
          if (sp.x > W + 20) sp.x = -15;

          const starAlpha = Math.min(1, (0.35 + 0.65 * Math.sin(time * 0.0035 + sp.phase)) * glowBoostLevel);
          const arm = sp.size * (1.4 + 0.4 * Math.cos(time * 0.004 + sp.phase));

          ctx.save();
          ctx.translate(sp.x, sp.y);
          ctx.rotate(sp.rot);
          ctx.globalAlpha = Math.max(0, starAlpha);
          ctx.strokeStyle = '#fffbe0';
          ctx.lineWidth = 1.4;
          ctx.shadowBlur = 14;
          ctx.shadowColor = '#ffd15c';
          ctx.beginPath();
          ctx.moveTo(-arm, 0);
          ctx.lineTo(arm, 0);
          ctx.moveTo(0, -arm);
          ctx.lineTo(0, arm);
          ctx.stroke();
          ctx.restore();
        }
      }
    }

    function drawForegroundGrass(time) {
      for (const b of grassBlades) {
        const sway = Math.sin(time * 0.0018 + b.phase) * 5;
        ctx.strokeStyle = '#23330b';
        ctx.lineWidth = 2.4;
        ctx.lineCap = 'round';
        ctx.beginPath();
        ctx.moveTo(b.x, b.y);
        ctx.quadraticCurveTo(b.x + b.lean * 0.5, b.y - b.h * 0.55, b.x + b.lean + sway, b.y - b.h);
        ctx.stroke();
      }
    }

    function renderScene(time) {
      drawSkyAndSun(time);
      updateAndDrawFireworks();

      for (const cloud of clouds) {
        drawCloud(cloud, time);
      }

      drawFieldGround();

      for (let i = 0; i < sunflowers.length; i++) {
        drawSunflower(sunflowers[i], time);
      }

      drawPollenMotes(time);

      for (let i = 0; i < bees.length; i++) {
        drawBee(bees[i], time);
      }

      drawForegroundGrass(time);

      requestAnimationFrame(renderScene);
    }

    window.addEventListener('resize', () => {
      resizeCanvas();
      initBees();
    });

    resizeCanvas();
    initBees();
    requestAnimationFrame(renderScene);

    // =========================================================================
    // 2. REPRODUCTOR GLASSMORPHISM, FORMA DE ONDA, LETRA Y SÍNTESIS DE AUDIO
    // =========================================================================
    const TOTAL_DURATION = 194; // 03:14 en segundos
    const INITIAL_TIME = 84;    // 01:24 como punto inicial de referencia

    let currentTime = INITIAL_TIME;
    let isPlaying = true;
    let lastTickTime = performance.now();
    let isDraggingProgress = false;
    let lyricsVisible = false;

    const waveformBox = document.getElementById('waveformBox');
    const progressWrapper = document.getElementById('progressWrapper');
    const progressFill = document.getElementById('progressFill');
    const progressThumb = document.getElementById('progressThumb');
    const currentTimeLabel = document.getElementById('currentTimeLabel');
    const durationTimeLabel = document.getElementById('durationTimeLabel');
    const playPauseBtn = document.getElementById('playPauseBtn');
    const playPauseIcon = document.getElementById('playPauseIcon');
    const prevBtn = document.getElementById('prevBtn');
    const nextBtn = document.getElementById('nextBtn');
    const toggleLyricsBtn = document.getElementById('toggleLyricsBtn');
    const lyricsPill = document.getElementById('lyricsPill');
    const lyricsMain = document.getElementById('lyricsMain');
    const lyricsSub = document.getElementById('lyricsSub');
    const magicBloomBtn = document.getElementById('magicBloomBtn');
    const magicBtnLabel = document.getElementById('magicBtnLabel');
    const sparkleBoostBtn = document.getElementById('sparkleBoostBtn');
    const sparkleBtnLabel = document.getElementById('sparkleBtnLabel');

    // Construir barras de forma de onda simétricas y expresivas
    const BAR_COUNT = 54;
    const waveBars = [];
    const barProfile = [];

    for (let i = 0; i < BAR_COUNT; i++) {
      const norm = i / (BAR_COUNT - 1);
      const centerEnvelope = 0.42 + 0.58 * Math.sin(norm * Math.PI);
      const detail =
        0.55 +
        0.25 * Math.sin(i * 1.15) +
        0.2 * Math.cos(i * 2.45);
      const baseHeight = Math.max(0.14, Math.min(0.96, centerEnvelope * detail));
      barProfile.push(baseHeight);

      const bar = document.createElement('div');
      bar.className = 'wave-bar';
      bar.style.height = `${Math.round(baseHeight * 100)}%`;
      waveformBox.appendChild(bar);
      waveBars.push(bar);
    }

    function formatTime(sec) {
      const clamped = Math.max(0, Math.min(TOTAL_DURATION, Math.floor(sec)));
      const m = Math.floor(clamped / 60);
      const s = clamped % 60;
      return `${String(m).padStart(2, '0')}:${String(s).padStart(2, '0')}`;
    }

    durationTimeLabel.textContent = formatTime(TOTAL_DURATION);

    const lyricSegments = [
      { start: 0, end: 24, en: "20-20-20-20 vision, Cupid hit me, Cupid hit me with precision", es: "Visión 20/20, Cupido me dio justo en el blanco" },
      { start: 24, end: 52, en: "Wonder if you look both ways when you cross my mind", es: "Me pregunto si miras a ambos lados al cruzar mi mente" },
      { start: 52, end: 84, en: "I said, I said, I'm sick of seein' all these sorries on the reel", es: "Ya me cansé de ver tantas disculpas en el carrete" },
      { start: 84, end: 116, en: "Can I get a kiss? And can I make it last forever?", es: "¿Me das un beso? ¿Y podemos hacer que dure para siempre?" },
      { start: 116, end: 148, en: "I said I'm 'bout to go to war, and I don't know if I'ma see you again", es: "Dije que voy a la guerra y no sé si te volveré a ver" },
      { start: 148, end: 174, en: "Ok, ok, ok, ok, ok, ok, oh — you live in my dream state", es: "Ok, ok, ok, ok, ok, ok, oh — vives en mi estado de ensueño" },
      { start: 174, end: 194, en: "Can I get a kiss? Can I make it last forever?", es: "¿Me das un beso? ¿Podemos hacer que dure para siempre?" }
    ];

    function updateLyrics() {
      if (!lyricsVisible) return;
      const active = lyricSegments.find(seg => currentTime >= seg.start && currentTime < seg.end) || lyricSegments[3];
      if (lyricsMain.textContent !== active.en) {
        lyricsMain.textContent = active.en;
        lyricsSub.textContent = active.es;
      }
    }

    function updateProgressUI() {
      const pct = (currentTime / TOTAL_DURATION) * 100;
      progressFill.style.width = `${pct}%`;
      progressThumb.style.left = `${pct}%`;
      currentTimeLabel.textContent = formatTime(currentTime);
      progressWrapper.setAttribute('aria-valuenow', String(Math.floor(currentTime)));
      updateLyrics();
    }

    function setPlayState(playing) {
      isPlaying = playing;
      if (isPlaying) {
        playPauseIcon.innerHTML = '<path d="M6 5h4v14H6zm8 0h4v14h-4z" />';
        unlockAndStartAudio();
      } else {
        playPauseIcon.innerHTML = '<path d="M8 5.5v13l11-6.5z" />';
      }
    }

    playPauseBtn.addEventListener('click', (e) => {
      e.stopPropagation();
      setPlayState(!isPlaying);
    });

    waveformBox.addEventListener('click', () => {
      setPlayState(!isPlaying);
    });

    prevBtn.addEventListener('click', (e) => {
      e.stopPropagation();
      currentTime = Math.max(0, currentTime - 10);
      updateProgressUI();
      if (isPlaying) unlockAndStartAudio();
    });

    nextBtn.addEventListener('click', (e) => {
      e.stopPropagation();
      currentTime = Math.min(TOTAL_DURATION, currentTime + 10);
      updateProgressUI();
      if (isPlaying) unlockAndStartAudio();
    });

    function seekFromClientX(clientX) {
      const rect = progressWrapper.getBoundingClientRect();
      const ratio = Math.max(0, Math.min(1, (clientX - rect.left) / rect.width));
      currentTime = ratio * TOTAL_DURATION;
      updateProgressUI();
    }

    progressWrapper.addEventListener('pointerdown', (e) => {
      isDraggingProgress = true;
      progressWrapper.setPointerCapture(e.pointerId);
      seekFromClientX(e.clientX);
      if (isPlaying) unlockAndStartAudio();
    });

    progressWrapper.addEventListener('pointermove', (e) => {
      if (!isDraggingProgress) return;
      seekFromClientX(e.clientX);
    });

    progressWrapper.addEventListener('pointerup', () => {
      isDraggingProgress = false;
    });

    toggleLyricsBtn.addEventListener('click', (e) => {
      e.stopPropagation();
      lyricsVisible = !lyricsVisible;
      lyricsPill.classList.toggle('visible', lyricsVisible);
      toggleLyricsBtn.style.background = lyricsVisible
        ? 'rgba(255, 236, 178, 0.34)'
        : 'rgba(110, 58, 14, 0.32)';
      updateLyrics();
    });

    let fireworkShowTimer = null;

    function triggerCelebrationSequence() {
      if (!isBloomed) {
        isBloomed = true;
        bloomStartTime = performance.now();
        for (let i = 0; i < sunflowers.length; i++) {
          sunflowers[i].triggeredByBee = false;
        }
        magicBtnLabel.textContent = 'Más Fuegos Artificiales 🎆';
      }

      if (isPlaying && !audioUnlocked) {
        unlockAndStartAudio();
      }

      launchFirework(W * 0.22, H * 0.16);
      setTimeout(() => launchFirework(W * 0.78, H * 0.15), 240);
      setTimeout(() => launchFirework(W * 0.50, H * 0.12), 480);

      if (fireworkShowTimer) {
        clearInterval(fireworkShowTimer);
      }
      let burstsLeft = 4;
      fireworkShowTimer = setInterval(() => {
        launchFirework();
        burstsLeft--;
        if (burstsLeft <= 0) {
          clearInterval(fireworkShowTimer);
          fireworkShowTimer = null;
        }
      }, 650);
    }

    magicBloomBtn.addEventListener('click', (e) => {
      e.stopPropagation();
      triggerCelebrationSequence();
    });

    sparkleBoostBtn.addEventListener('click', (e) => {
      e.stopPropagation();
      glowBoostLevel = glowBoostLevel >= 1.5 ? 0.5 : glowBoostLevel + 0.5;
      sparkleBtnLabel.textContent = `Más Brillo (${Math.round(glowBoostLevel * 100)}%) ✨`;

      // Lanzar una salva de fuegos artificiales detallados
      launchFirework(W * 0.18, H * 0.18);
      setTimeout(() => launchFirework(W * 0.38, H * 0.13), 180);
      setTimeout(() => launchFirework(W * 0.64, H * 0.15), 340);
      setTimeout(() => launchFirework(W * 0.84, H * 0.19), 500);
    });

    // =========================================================================
    // 3. SÍNTESIS DE AUDIO EN WEB AUDIO API (PIANO ELÉCTRICO RHODES, BAJO Y MELODÍA)
    // =========================================================================
    let audioCtx = null;
    let masterGain = null;
    let compressorNode = null;
    let schedulerInterval = null;
    let nextNoteTime = 0;
    let stepIndex = 0;
    let audioUnlocked = false;

    const songSequence = [
      { chord: [261.63, 329.63, 392.00, 493.88], bass: 130.81, lead: 523.25, dur: 1.45 },
      { chord: [261.63, 329.63, 392.00, 493.88], bass: 130.81, lead: 493.88, dur: 1.45 },
      { chord: [246.94, 293.66, 369.99, 440.00], bass: 123.47, lead: 440.00, dur: 1.45 },
      { chord: [246.94, 293.66, 369.99, 440.00], bass: 123.47, lead: 392.00, dur: 1.45 },
      { chord: [220.00, 261.63, 329.63, 392.00], bass: 110.00, lead: 440.00, dur: 1.45 },
      { chord: [220.00, 261.63, 329.63, 392.00], bass: 110.00, lead: 493.88, dur: 1.45 },
      { chord: [196.00, 246.94, 293.66, 392.00], bass: 98.00,  lead: 392.00, dur: 1.45 },
      { chord: [196.00, 246.94, 293.66, 392.00], bass: 98.00,  lead: 329.63, dur: 1.45 }
    ];

    function ensureAudioContext() {
      if (!audioCtx) {
        const AudioContextClass = window.AudioContext || window.webkitAudioContext;
        if (!AudioContextClass) return null;
        audioCtx = new AudioContextClass();

        compressorNode = audioCtx.createDynamicsCompressor();
        compressorNode.threshold.setValueAtTime(-16, audioCtx.currentTime);
        compressorNode.knee.setValueAtTime(18, audioCtx.currentTime);
        compressorNode.ratio.setValueAtTime(4, audioCtx.currentTime);
        compressorNode.attack.setValueAtTime(0.005, audioCtx.currentTime);
        compressorNode.release.setValueAtTime(0.22, audioCtx.currentTime);

        const warmthFilter = audioCtx.createBiquadFilter();
        warmthFilter.type = 'lowpass';
        warmthFilter.frequency.setValueAtTime(2600, audioCtx.currentTime);

        masterGain = audioCtx.createGain();
        masterGain.gain.setValueAtTime(0.32, audioCtx.currentTime);

        warmthFilter.connect(compressorNode);
        compressorNode.connect(masterGain);
        masterGain.connect(audioCtx.destination);
      }
      return audioCtx;
    }

    function playTone(freq, startTime, duration, peakGain = 0.06, type = 'sine', detuneCents = 0) {
      if (!audioCtx || !compressorNode) return;

      const osc = audioCtx.createOscillator();
      const gain = audioCtx.createGain();

      osc.type = type;
      osc.frequency.setValueAtTime(freq, startTime);
      if (detuneCents !== 0) {
        osc.detune.setValueAtTime(detuneCents, startTime);
      }

      gain.gain.setValueAtTime(0.0001, startTime);
      gain.gain.linearRampToValueAtTime(peakGain, startTime + 0.025);
      gain.gain.exponentialRampToValueAtTime(0.0001, startTime + duration);

      osc.connect(gain);
      gain.connect(compressorNode);

      osc.start(startTime);
      osc.stop(startTime + duration + 0.04);
    }

    function triggerRhodesMeasure(step, time) {
      const item = songSequence[step % songSequence.length];

      playTone(item.bass, time, item.dur * 0.96, 0.14, 'triangle', 0);
      playTone(item.bass * 2, time, item.dur * 0.65, 0.045, 'sine', 0);

      item.chord.forEach((freq, idx) => {
        const stagger = idx * 0.032;
        playTone(freq, time + stagger, item.dur * 0.92, 0.055, 'sine', -5);
        playTone(freq, time + stagger + 0.012, item.dur * 0.88, 0.038, 'triangle', 6);
      });

      playTone(item.lead, time + 0.14, item.dur * 0.52, 0.075, 'sine', 0);
      playTone(item.lead * 1.125, time + item.dur * 0.56, item.dur * 0.36, 0.052, 'sine', 4);
    }

    function audioScheduler() {
      if (!audioCtx || !isPlaying) return;
      while (nextNoteTime < audioCtx.currentTime + 0.25) {
        triggerRhodesMeasure(stepIndex, nextNoteTime);
        const dur = songSequence[stepIndex % songSequence.length].dur;
        nextNoteTime += dur;
        stepIndex++;
      }
    }

    function unlockAndStartAudio() {
      const ctxAudio = ensureAudioContext();
      if (!ctxAudio) return;

      if (ctxAudio.state === 'suspended') {
        ctxAudio.resume().catch(() => {});
      }

      if (!audioUnlocked) {
        audioUnlocked = true;
        nextNoteTime = ctxAudio.currentTime + 0.03;
      } else if (nextNoteTime < ctxAudio.currentTime) {
        nextNoteTime = ctxAudio.currentTime + 0.03;
      }

      if (!schedulerInterval) {
        schedulerInterval = setInterval(audioScheduler, 80);
      }
      audioScheduler();
    }

    window.addEventListener('pointerdown', () => {
      if (isPlaying) {
        unlockAndStartAudio();
      }
    }, { passive: true });

    // =========================================================================
    // 4. BUCLE PRINCIPAL DE TIEMPO Y ANIMACIÓN DE LA FORMA DE ONDA
    // =========================================================================
    function tickPlayer(now) {
      const dt = Math.min(0.25, (now - lastTickTime) / 1000);
      lastTickTime = now;

      if (isPlaying && !isDraggingProgress) {
        currentTime += dt;
        if (currentTime >= TOTAL_DURATION) {
          currentTime = 0;
        }
        updateProgressUI();
      }

      const waveTime = now * 0.0055;
      for (let i = 0; i < BAR_COUNT; i++) {
        const profile = barProfile[i];
        const motion = isPlaying
          ? 0.72 + 0.28 * Math.sin(waveTime + i * 0.42) * Math.cos(waveTime * 0.65 - i * 0.21)
          : 0.48 + 0.05 * Math.sin(now * 0.0015 + i * 0.3);
        const heightPct = Math.max(12, Math.min(98, profile * motion * 100));
        waveBars[i].style.height = `${heightPct.toFixed(1)}%`;
      }

      requestAnimationFrame(tickPlayer);
    }

    updateProgressUI();
    requestAnimationFrame(tickPlayer);
  </script>
</body>
</html>
