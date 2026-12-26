<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>NEON DROP: Mini Royale — Competition Sample Project</title>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Orbitron:wght@500;700;900&family=Inter:wght@400;600;700&display=swap');

    :root {
      --cyan: #00f0ff;
      --magenta: #ff2a85;
      --green: #00ff9d;
      --amber: #ffb800;
      --dark: #060a17;
      --glass: rgba(8, 16, 36, 0.74);
      --glass-border: rgba(0, 240, 255, 0.35);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      user-select: none;
      -webkit-user-select: none;
    }

    html, body {
      width: 100%;
      height: 100%;
      overflow: hidden;
      background: var(--dark);
      font-family: 'Inter', system-ui, -apple-system, sans-serif;
      color: #eef6ff;
    }

    #game-canvas {
      position: fixed;
      inset: 0;
      width: 100vw;
      height: 100vh;
      display: block;
      z-index: 1;
    }

    #zone-vignette {
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 6;
      opacity: 0;
      transition: opacity 0.25s ease;
      background: radial-gradient(circle, transparent 52%, rgba(255, 42, 133, 0.42) 100%);
    }

    #zone-vignette.active {
      opacity: 1;
      animation: pulseVignette 1.1s infinite alternate;
    }

    @keyframes pulseVignette {
      from { opacity: 0.45; }
      to { opacity: 0.92; }
    }

    #screen-flash {
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 7;
      opacity: 0;
      transition: opacity 0.14s ease-out;
      background: radial-gradient(circle, transparent 45%, rgba(255, 42, 133, 0.6) 100%);
    }

    .glass-panel {
      background: var(--glass);
      backdrop-filter: blur(12px);
      -webkit-backdrop-filter: blur(12px);
      border: 1px solid var(--glass-border);
      border-radius: 14px;
      box-shadow: 0 8px 30px rgba(0, 0, 0, 0.38), inset 0 1px 0 rgba(255, 255, 255, 0.12);
    }

    /* HUD */
    #hud {
      position: fixed;
      inset: 0;
      z-index: 10;
      pointer-events: none;
      display: none;
    }

    #hud.active {
      display: block;
    }

    .hud-top-left {
      position: absolute;
      top: 18px;
      left: 18px;
      display: flex;
      align-items: center;
      gap: 12px;
    }

    #radar-container {
      width: 132px;
      height: 132px;
      border-radius: 50%;
      padding: 4px;
      border: 2px solid rgba(0, 240, 255, 0.55);
      background: rgba(5, 11, 26, 0.84);
      box-shadow: 0 0 22px rgba(0, 240, 255, 0.25);
    }

    #radar-canvas {
      width: 100%;
      height: 100%;
      border-radius: 50%;
      display: block;
    }

    .hud-top-center {
      position: absolute;
      top: 18px;
      left: 50%;
      transform: translateX(-50%);
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 8px;
    }

    #compass-bar {
      width: 280px;
      height: 28px;
      border-radius: 999px;
      background: rgba(7, 15, 34, 0.78);
      border: 1px solid rgba(0, 240, 255, 0.3);
      position: relative;
      overflow: hidden;
      display: flex;
      align-items: center;
      justify-content: center;
      font-family: 'Orbitron', sans-serif;
      font-size: 11px;
      letter-spacing: 2px;
      color: var(--cyan);
    }

    #compass-strip {
      position: absolute;
      white-space: nowrap;
      font-weight: 700;
      transition: transform 0.05s linear;
    }

    #compass-pointer {
      position: absolute;
      top: 0;
      width: 0;
      height: 0;
      border-left: 5px solid transparent;
      border-right: 5px solid transparent;
      border-top: 6px solid var(--magenta);
    }

    .zone-box {
      padding: 8px 20px;
      display: flex;
      align-items: center;
      gap: 16px;
    }

    .zone-phase-label {
      font-family: 'Orbitron', sans-serif;
      font-size: 11px;
      letter-spacing: 1.5px;
      color: var(--cyan);
    }

    .zone-timer {
      font-family: 'Orbitron', sans-serif;
      font-size: 19px;
      font-weight: 800;
      color: #fff;
      min-width: 58px;
      text-align: center;
    }

    .zone-timer.shrinking {
      color: var(--magenta);
      text-shadow: 0 0 12px rgba(255, 42, 133, 0.75);
    }

    .hud-top-right {
      position: absolute;
      top: 18px;
      right: 18px;
      display: flex;
      flex-direction: column;
      align-items: flex-end;
      gap: 8px;
    }

    .top-stats-row {
      display: flex;
      gap: 10px;
    }

    .stat-pill {
      padding: 10px 15px;
      display: flex;
      flex-direction: column;
      align-items: center;
      min-width: 82px;
    }

    .stat-value {
      font-family: 'Orbitron', sans-serif;
      font-size: 21px;
      font-weight: 900;
      line-height: 1.1;
    }

    .stat-value.alive { color: var(--green); }
    .stat-value.tags { color: var(--cyan); }

    .stat-label {
      font-size: 10px;
      font-weight: 700;
      letter-spacing: 1.3px;
      color: #9bb4d8;
      text-transform: uppercase;
      margin-top: 2px;
    }

    .hud-action-buttons {
      display: flex;
      gap: 8px;
      pointer-events: auto;
    }

    .hud-mini-btn {
      padding: 6px 12px;
      border-radius: 999px;
      border: 1px solid rgba(0, 240, 255, 0.4);
      background: rgba(8, 17, 40, 0.82);
      color: #dff5ff;
      font-family: 'Orbitron', sans-serif;
      font-size: 10px;
      font-weight: 700;
      letter-spacing: 1px;
      cursor: pointer;
      transition: all 0.15s ease;
    }

    .hud-mini-btn:hover {
      border-color: var(--cyan);
      box-shadow: 0 0 12px rgba(0, 240, 255, 0.35);
    }

    .hud-mini-btn.active {
      background: rgba(0, 255, 157, 0.2);
      border-color: var(--green);
      color: var(--green);
    }

    #zone-warning {
      position: absolute;
      top: 112px;
      left: 50%;
      transform: translateX(-50%);
      padding: 7px 18px;
      border-radius: 999px;
      background: rgba(255, 42, 133, 0.26);
      border: 1px solid var(--magenta);
      color: #fff;
      font-family: 'Orbitron', sans-serif;
      font-size: 11px;
      font-weight: 700;
      letter-spacing: 1.4px;
      display: none;
    }

    #zone-warning.show {
      display: block;
    }

    #event-feed {
      position: absolute;
      top: 145px;
      right: 18px;
      display: flex;
      flex-direction: column;
      gap: 6px;
      align-items: flex-end;
      max-width: 280px;
    }

    .feed-item {
      background: rgba(8, 15, 34, 0.82);
      border-left: 3px solid var(--cyan);
      padding: 6px 12px;
      border-radius: 6px;
      font-size: 12px;
      font-weight: 600;
      color: #e6f4ff;
    }

    .feed-item.elim {
      border-left-color: var(--magenta);
    }

    /* Crosshair */
    #crosshair {
      position: absolute;
      top: 50%;
      left: 50%;
      width: 24px;
      height: 24px;
      transform: translate(-50%, -50%);
    }

    #crosshair::before, #crosshair::after {
      content: '';
      position: absolute;
      background: var(--cyan);
      box-shadow: 0 0 8px var(--cyan);
      border-radius: 2px;
      transition: transform 0.08s ease, background 0.08s ease;
    }

    #crosshair::before {
      width: 14px;
      height: 2px;
      top: 11px;
      left: 5px;
    }

    #crosshair::after {
      width: 2px;
      height: 14px;
      top: 5px;
      left: 11px;
    }

    #crosshair .dot {
      position: absolute;
      width: 4px;
      height: 4px;
      background: #fff;
      border-radius: 50%;
      top: 10px;
      left: 10px;
    }

    #crosshair.onetap::before {
      width: 18px;
      left: 3px;
      background: var(--amber);
      box-shadow: 0 0 10px var(--amber);
    }

    #crosshair.onetap::after {
      height: 18px;
      top: 3px;
      background: var(--amber);
      box-shadow: 0 0 10px var(--amber);
    }

    #crosshair.hit::before, #crosshair.hit::after {
      background: var(--magenta);
      box-shadow: 0 0 12px var(--magenta);
      transform: scale(1.35) rotate(45deg);
    }

    /* Bottom Bars */
    .hud-bottom-left {
      position: absolute;
      bottom: 20px;
      left: 20px;
      width: 270px;
      padding: 13px 16px;
      display: flex;
      flex-direction: column;
      gap: 10px;
    }

    .bar-row {
      display: flex;
      flex-direction: column;
      gap: 4px;
    }

    .bar-header {
      display: flex;
      justify-content: space-between;
      align-items: baseline;
    }

    .bar-title {
      font-family: 'Orbitron', sans-serif;
      font-size: 10px;
      letter-spacing: 1.4px;
      font-weight: 700;
    }

    .bar-title.hp { color: var(--green); }
    .bar-title.sh { color: var(--cyan); }

    .bar-num {
      font-family: 'Orbitron', sans-serif;
      font-size: 15px;
      font-weight: 900;
      color: #fff;
    }

    .bar-track {
      width: 100%;
      height: 10px;
      background: rgba(255, 255, 255, 0.1);
      border-radius: 999px;
      overflow: hidden;
    }

    .bar-fill.hp {
      height: 100%;
      width: 100%;
      background: linear-gradient(90deg, #00c86b, #00ff9d);
      transition: width 0.15s ease-out;
    }

    .bar-fill.sh {
      height: 100%;
      width: 100%;
      background: linear-gradient(90deg, #0099ff, #00f0ff);
      transition: width 0.15s ease-out;
    }

    #speed-boost-badge {
      font-family: 'Orbitron', sans-serif;
      font-size: 10px;
      font-weight: 700;
      color: var(--amber);
      letter-spacing: 1px;
      display: none;
    }

    #speed-boost-badge.show {
      display: block;
    }

    /* Weapon Selector HUD (Bottom Right) */
    .hud-bottom-right {
      position: absolute;
      bottom: 20px;
      right: 20px;
      padding: 13px 16px;
      min-width: 255px;
      pointer-events: auto;
    }

    .weapon-slots {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 8px;
      margin-bottom: 10px;
    }

    .w-slot {
      padding: 8px 10px;
      border-radius: 10px;
      background: rgba(255, 255, 255, 0.04);
      border: 1px solid rgba(255, 255, 255, 0.12);
      cursor: pointer;
      transition: all 0.15s ease;
    }

    .w-slot.active {
      background: rgba(0, 240, 255, 0.14);
      border-color: var(--cyan);
      box-shadow: 0 0 14px rgba(0, 240, 255, 0.25);
    }

    .w-slot.active.onetap-slot {
      background: rgba(255, 184, 0, 0.15);
      border-color: var(--amber);
      box-shadow: 0 0 14px rgba(255, 184, 0, 0.25);
    }

    .w-slot-key {
      font-family: 'Orbitron', sans-serif;
      font-size: 10px;
      font-weight: 700;
      color: #9ec0e8;
    }

    .w-slot-name {
      font-family: 'Orbitron', sans-serif;
      font-size: 11px;
      font-weight: 900;
      color: #fff;
      margin-top: 2px;
    }

    .ammo-row {
      display: flex;
      justify-content: space-between;
      align-items: baseline;
      border-top: 1px solid rgba(255, 255, 255, 0.1);
      padding-top: 8px;
    }

    .weapon-mode-tag {
      font-family: 'Orbitron', sans-serif;
      font-size: 10px;
      letter-spacing: 1.2px;
      color: var(--cyan);
      font-weight: 700;
    }

    .weapon-mode-tag.onetap {
      color: var(--amber);
    }

    .ammo-count {
      font-family: 'Orbitron', sans-serif;
      font-size: 18px;
      font-weight: 900;
      color: #fff;
    }

    .hud-bottom-center {
      position: absolute;
      bottom: 20px;
      left: 50%;
      transform: translateX(-50%);
      padding: 6px 14px;
      font-size: 11px;
      color: rgba(220, 238, 255, 0.78);
      letter-spacing: 0.5px;
      border-radius: 999px;
      background: rgba(8, 15, 34, 0.65);
      border: 1px solid rgba(255, 255, 255, 0.12);
      white-space: nowrap;
    }

    /* Overlays & Modals */
    .overlay {
      position: fixed;
      inset: 0;
      z-index: 30;
      display: flex;
      align-items: center;
      justify-content: center;
      background: radial-gradient(circle at center, rgba(10, 22, 54, 0.58) 0%, rgba(5, 8, 20, 0.9) 100%);
      backdrop-filter: blur(8px);
      -webkit-backdrop-filter: blur(8px);
      padding: 20px;
    }

    .overlay.hidden {
      display: none;
    }

    .menu-card {
      width: 100%;
      max-width: 560px;
      padding: 32px 28px;
      text-align: center;
      border-radius: 22px;
      background: rgba(9, 17, 40, 0.88);
      border: 1px solid rgba(0, 240, 255, 0.45);
      box-shadow: 0 24px 64px rgba(0, 0, 0, 0.65), 0 0 40px rgba(0, 240, 255, 0.16);
      max-height: 92vh;
      overflow-y: auto;
    }

    .badge {
      display: inline-block;
      padding: 4px 14px;
      border-radius: 999px;
      font-family: 'Orbitron', sans-serif;
      font-size: 10px;
      font-weight: 700;
      letter-spacing: 2px;
      color: var(--cyan);
      background: rgba(0, 240, 255, 0.12);
      border: 1px solid rgba(0, 240, 255, 0.4);
      margin-bottom: 12px;
    }

    .game-title {
      font-family: 'Orbitron', sans-serif;
      font-size: clamp(30px, 5.5vw, 44px);
      font-weight: 900;
      line-height: 1.05;
      letter-spacing: 2px;
      background: linear-gradient(135deg, #ffffff 10%, #00f0ff 55%, #ff2a85 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      margin-bottom: 6px;
    }

    .game-subtitle {
      font-family: 'Orbitron', sans-serif;
      font-size: 12px;
      letter-spacing: 3.5px;
      color: #9ec0e8;
      margin-bottom: 20px;
      text-transform: uppercase;
    }

    .controls-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 9px;
      text-align: left;
      margin-bottom: 22px;
    }

    .ctrl-item {
      background: rgba(255, 255, 255, 0.05);
      border: 1px solid rgba(255, 255, 255, 0.1);
      border-radius: 10px;
      padding: 9px 11px;
      display: flex;
      align-items: center;
      gap: 9px;
      font-size: 12px;
      color: #d6e8ff;
    }

    .key-cap {
      font-family: 'Orbitron', sans-serif;
      font-size: 10px;
      font-weight: 700;
      padding: 4px 7px;
      border-radius: 6px;
      background: rgba(0, 240, 255, 0.15);
      border: 1px solid rgba(0, 240, 255, 0.45);
      color: var(--cyan);
      white-space: nowrap;
    }

    .btn-row {
      display: flex;
      gap: 10px;
      flex-wrap: wrap;
    }

    .btn-primary {
      flex: 1 1 200px;
      padding: 15px 22px;
      border: none;
      border-radius: 14px;
      cursor: pointer;
      font-family: 'Orbitron', sans-serif;
      font-size: 15px;
      font-weight: 900;
      letter-spacing: 1.6px;
      color: #050a18;
      background: linear-gradient(90deg, #00f0ff, #00ff9d);
      box-shadow: 0 0 26px rgba(0, 240, 255, 0.42);
      transition: transform 0.15s ease, box-shadow 0.15s ease;
    }

    .btn-primary:hover {
      transform: translateY(-2px);
      box-shadow: 0 0 36px rgba(0, 255, 157, 0.65);
    }

    .btn-secondary {
      flex: 1 1 150px;
      padding: 15px 18px;
      border-radius: 14px;
      cursor: pointer;
      font-family: 'Orbitron', sans-serif;
      font-size: 12px;
      font-weight: 700;
      letter-spacing: 1.2px;
      color: var(--cyan);
      background: rgba(0, 240, 255, 0.1);
      border: 1px solid rgba(0, 240, 255, 0.45);
      transition: all 0.15s ease;
    }

    .btn-secondary:hover {
      background: rgba(0, 240, 255, 0.2);
    }

    /* Blueprint Modal Content */
    .blueprint-content {
      text-align: left;
      font-size: 13px;
      line-height: 1.55;
      color: #d6e8ff;
      margin: 14px 0 20px;
    }

    .blueprint-section {
      background: rgba(255, 255, 255, 0.04);
      border: 1px solid rgba(255, 255, 255, 0.1);
      border-radius: 12px;
      padding: 12px 14px;
      margin-bottom: 10px;
    }

    .blueprint-section h3 {
      font-family: 'Orbitron', sans-serif;
      font-size: 12px;
      color: var(--cyan);
      letter-spacing: 1px;
      margin-bottom: 5px;
    }

    .end-title {
      font-family: 'Orbitron', sans-serif;
      font-size: clamp(28px, 5vw, 40px);
      font-weight: 900;
      letter-spacing: 2px;
      margin-bottom: 6px;
    }

    .end-title.victory {
      color: var(--green);
      text-shadow: 0 0 24px rgba(0, 255, 157, 0.55);
    }

    .end-title.eliminated {
      color: var(--magenta);
      text-shadow: 0 0 24px rgba(255, 42, 133, 0.55);
    }

    .stats-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 12px;
      margin: 20px 0 24px;
    }

    .end-stat-box {
      background: rgba(255, 255, 255, 0.06);
      border: 1px solid rgba(255, 255, 255, 0.12);
      border-radius: 12px;
      padding: 14px 8px;
    }

    .end-stat-val {
      font-family: 'Orbitron', sans-serif;
      font-size: 24px;
      font-weight: 900;
      color: var(--cyan);
    }

    .end-stat-lbl {
      font-size: 10px;
      letter-spacing: 1px;
      text-transform: uppercase;
      color: #9bb4d8;
      margin-top: 4px;
    }
  </style>
</head>
<body>
  <canvas id="game-canvas"></canvas>
  <div id="zone-vignette"></div>
  <div id="screen-flash"></div>

  <!-- Live Gameplay HUD -->
  <div id="hud">
    <div class="hud-top-left">
      <div id="radar-container">
        <canvas id="radar-canvas" width="256" height="256"></canvas>
      </div>
    </div>

    <div class="hud-top-center">
      <div id="compass-bar">
        <div id="compass-pointer"></div>
        <div id="compass-strip">NW • N • NE • E • SE • S • SW • W • NW • N • NE • E</div>
      </div>
      <div class="zone-box glass-panel">
        <div class="zone-phase-label" id="zone-phase-label">ZONE PHASE 1</div>
        <div class="zone-timer" id="zone-timer">0:20</div>
      </div>
    </div>

    <div class="hud-top-right">
      <div class="top-stats-row">
        <div class="stat-pill glass-panel">
          <div class="stat-value alive" id="alive-count">7</div>
          <div class="stat-label">Alive</div>
        </div>
        <div class="stat-pill glass-panel">
          <div class="stat-value tags" id="tags-count">0</div>
          <div class="stat-label">Tags</div>
        </div>
      </div>
      <div class="hud-action-buttons">
        <button class="hud-mini-btn" id="autopilot-hud-btn" title="Toggle Auto-Pilot Demo (P)">AUTO-DEMO: OFF</button>
        <button class="hud-mini-btn" id="blueprint-hud-btn">BLUEPRINT</button>
      </div>
    </div>

    <div id="zone-warning">⚠ OUTSIDE SAFE ZONE — MOVE INWARD</div>
    <div id="event-feed"></div>

    <div id="crosshair"><div class="dot"></div></div>

    <div class="hud-bottom-left glass-panel">
      <div class="bar-row">
        <div class="bar-header">
          <span class="bar-title hp">HEALTH</span>
          <span class="bar-num" id="hp-num">100</span>
        </div>
        <div class="bar-track">
          <div class="bar-fill hp" id="hp-fill"></div>
        </div>
      </div>
      <div class="bar-row">
        <div class="bar-header">
          <span class="bar-title sh">SHIELD</span>
          <span class="bar-num" id="shield-num">100</span>
        </div>
        <div class="bar-track">
          <div class="bar-fill sh" id="shield-fill"></div>
        </div>
      </div>
      <div id="speed-boost-badge">⚡ OVERDRIVE SPEED BOOST</div>
    </div>

    <div class="hud-bottom-center">
      WASD Move • SPACE Jump • 1/2 or Scroll Gun • Hold/Click Fire • P Auto-Demo • ESC Pause
    </div>

    <div class="hud-bottom-right glass-panel">
      <div class="weapon-slots">
        <div class="w-slot active" id="slot-auto">
          <div class="w-slot-key">[1] AUTO</div>
          <div class="w-slot-name">PULSE RIFLE</div>
        </div>
        <div class="w-slot onetap-slot" id="slot-onetap">
          <div class="w-slot-key">[2] ONE-TAP</div>
          <div class="w-slot-name">RAIL PISTOL</div>
        </div>
      </div>
      <div class="ammo-row">
        <span class="weapon-mode-tag" id="weapon-mode-label">FULL-AUTO • 18 DMG</span>
        <span class="ammo-count" id="ammo-label">36 / ∞</span>
      </div>
    </div>
  </div>

  <!-- Start Screen -->
  <div class="overlay" id="start-screen">
    <div class="menu-card">
      <div class="badge">COMPETITION SAMPLE PROJECT • 3D</div>
      <h1 class="game-title">NEON DROP</h1>
      <div class="game-subtitle">Cyber Arena Battle Royale</div>
      <div class="controls-grid">
        <div class="ctrl-item"><span class="key-cap">WASD + MOUSE</span> Move &amp; Aim</div>
        <div class="ctrl-item"><span class="key-cap">SPACE / SHIFT</span> Jump &amp; Sprint</div>
        <div class="ctrl-item"><span class="key-cap">[1] AUTO</span> Rapid Hold-to-Fire</div>
        <div class="ctrl-item"><span class="key-cap">[2] ONE-TAP</span> High-Power Single Shot</div>
        <div class="ctrl-item"><span class="key-cap">SCROLL / R</span> Switch / Reload</div>
        <div class="ctrl-item"><span class="key-cap">P</span> Auto-Pilot Demo Mode</div>
      </div>
      <div class="btn-row">
        <button class="btn-primary" id="play-btn">PLAY MATCH</button>
        <button class="btn-secondary" id="open-blueprint-start">PROJECT BLUEPRINT</button>
      </div>
    </div>
  </div>

  <!-- Pause Screen -->
  <div class="overlay hidden" id="pause-screen">
    <div class="menu-card">
      <div class="badge">MATCH PAUSED</div>
      <h2 class="game-title" style="font-size: 32px; margin-bottom: 18px;">STANDBY</h2>
      <div class="btn-row">
        <button class="btn-primary" id="resume-btn">RESUME MATCH</button>
        <button class="btn-secondary" id="open-blueprint-pause">PROJECT BLUEPRINT</button>
      </div>
    </div>
  </div>

  <!-- End Screen -->
  <div class="overlay hidden" id="end-screen">
    <div class="menu-card">
      <div class="badge" id="end-badge">MATCH COMPLETE</div>
      <h2 class="end-title" id="end-title">VICTORY!</h2>
      <div class="stats-grid">
        <div class="end-stat-box">
          <div class="end-stat-val" id="end-placement">#1</div>
          <div class="end-stat-lbl">Placement</div>
        </div>
        <div class="end-stat-box">
          <div class="end-stat-val" id="end-tags">0</div>
          <div class="end-stat-lbl">Tags</div>
        </div>
        <div class="end-stat-box">
          <div class="end-stat-val" id="end-time">0:00</div>
          <div class="end-stat-lbl">Survived</div>
        </div>
      </div>
      <div class="btn-row">
        <button class="btn-primary" id="restart-btn">PLAY AGAIN</button>
        <button class="btn-secondary" id="open-blueprint-end">PROJECT BLUEPRINT</button>
      </div>
    </div>
  </div>

  <!-- Project Blueprint Modal (For Competition Judges) -->
  <div class="overlay hidden" id="blueprint-modal">
    <div class="menu-card">
      <div class="badge">AI GAME-BUILDING COMPETITION DOC</div>
      <h2 class="game-title" style="font-size: 26px; margin-bottom: 10px;">PROJECT BLUEPRINT</h2>
      <div class="blueprint-content">
        <div class="blueprint-section">
          <h3>1. 3D Neon City &amp; Articulated Operators</h3>
          Built procedurally in a single HTML file with <strong>Three.js</strong>: neon skyline towers, streetlamps, jersey barriers, cyber cars, shrinking plasma zone, and articulated male &amp; female humanoid operators with visors, hair/ponytails, armored torsos, and animated limbs.
        </div>
        <div class="blueprint-section">
          <h3>2. Automatic Gun vs. One-Tap Gun</h3>
          <strong>[1] Pulse Rifle (Auto):</strong> Hold left-click for rapid-fire bolts (18 damage).<br />
          <strong>[2] Rail Pistol (One-Tap):</strong> Crisp single-tap precision shots with high impact (52 damage) and distinct viewmodel geometry.
        </div>
        <div class="blueprint-section">
          <h3>3. Competition Demo Ready</h3>
          Includes real-time mini-radar, compass strip, HP &amp; Shield bars, Web Audio synthesized sound effects, and a one-key <strong>Auto-Pilot Demo (P)</strong> mode so judges can watch live gameplay hands-free.
        </div>
      </div>
      <button class="btn-primary" id="close-blueprint-btn">CLOSE BLUEPRINT</button>
    </div>
  </div>

  <script>
    (() => {
      // ============================================================
      // 1. SYNTHESIZED WEB AUDIO API SOUND ENGINE
      // ============================================================
      class SoundEngine {
        constructor() {
          this.ctx = null;
        }
        init() {
          if (!this.ctx) {
            const AudioCtx = window.AudioContext || window.webkitAudioContext;
            if (AudioCtx) this.ctx = new AudioCtx();
          }
          if (this.ctx && this.ctx.state === 'suspended') {
            this.ctx.resume();
          }
        }
        playAutoShot() {
          if (!this.ctx) return;
          const t = this.ctx.currentTime;
          const osc = this.ctx.createOscillator();
          const gain = this.ctx.createGain();
          osc.type = 'sawtooth';
          osc.frequency.setValueAtTime(640, t);
          osc.frequency.exponentialRampToValueAtTime(160, t + 0.09);
          gain.gain.setValueAtTime(0.1, t);
          gain.gain.exponentialRampToValueAtTime(0.001, t + 0.1);
          osc.connect(gain);
          gain.connect(this.ctx.destination);
          osc.start(t);
          osc.stop(t + 0.11);
        }
        playOneTapShot() {
          if (!this.ctx) return;
          const t = this.ctx.currentTime;
          const osc = this.ctx.createOscillator();
          const gain = this.ctx.createGain();
          osc.type = 'square';
          osc.frequency.setValueAtTime(1180, t);
          osc.frequency.exponentialRampToValueAtTime(190, t + 0.18);
          gain.gain.setValueAtTime(0.15, t);
          gain.gain.exponentialRampToValueAtTime(0.001, t + 0.19);
          osc.connect(gain);
          gain.connect(this.ctx.destination);
          osc.start(t);
          osc.stop(t + 0.2);
        }
        playSwitchWeapon() {
          if (!this.ctx) return;
          const t = this.ctx.currentTime;
          const osc = this.ctx.createOscillator();
          const gain = this.ctx.createGain();
          osc.type = 'triangle';
          osc.frequency.setValueAtTime(480, t);
          osc.frequency.exponentialRampToValueAtTime(760, t + 0.07);
          gain.gain.setValueAtTime(0.08, t);
          gain.gain.exponentialRampToValueAtTime(0.001, t + 0.08);
          osc.connect(gain);
          gain.connect(this.ctx.destination);
          osc.start(t);
          osc.stop(t + 0.09);
        }
        playBotShoot() {
          if (!this.ctx) return;
          const t = this.ctx.currentTime;
          const osc = this.ctx.createOscillator();
          const gain = this.ctx.createGain();
          osc.type = 'triangle';
          osc.frequency.setValueAtTime(410, t);
          osc.frequency.exponentialRampToValueAtTime(115, t + 0.1);
          gain.gain.setValueAtTime(0.055, t);
          gain.gain.exponentialRampToValueAtTime(0.001, t + 0.11);
          osc.connect(gain);
          gain.connect(this.ctx.destination);
          osc.start(t);
          osc.stop(t + 0.12);
        }
        playHit() {
          if (!this.ctx) return;
          const t = this.ctx.currentTime;
          const osc = this.ctx.createOscillator();
          const gain = this.ctx.createGain();
          osc.type = 'sine';
          osc.frequency.setValueAtTime(920, t);
          osc.frequency.exponentialRampToValueAtTime(1450, t + 0.06);
          gain.gain.setValueAtTime(0.14, t);
          gain.gain.exponentialRampToValueAtTime(0.001, t + 0.07);
          osc.connect(gain);
          gain.connect(this.ctx.destination);
          osc.start(t);
          osc.stop(t + 0.08);
        }
        playElim() {
          if (!this.ctx) return;
          const t = this.ctx.currentTime;
          [540, 400, 250].forEach((freq, i) => {
            const osc = this.ctx.createOscillator();
            const gain = this.ctx.createGain();
            osc.type = 'square';
            osc.frequency.setValueAtTime(freq, t + i * 0.045);
            osc.frequency.exponentialRampToValueAtTime(freq * 0.5, t + i * 0.045 + 0.14);
            gain.gain.setValueAtTime(0.085, t + i * 0.045);
            gain.gain.exponentialRampToValueAtTime(0.001, t + i * 0.045 + 0.15);
            osc.connect(gain);
            gain.connect(this.ctx.destination);
            osc.start(t + i * 0.045);
            osc.stop(t + i * 0.045 + 0.16);
          });
        }
        playPickup() {
          if (!this.ctx) return;
          const t = this.ctx.currentTime;
          [523, 659, 880].forEach((freq, i) => {
            const osc = this.ctx.createOscillator();
            const gain = this.ctx.createGain();
            osc.type = 'sine';
            osc.frequency.setValueAtTime(freq, t + i * 0.055);
            gain.gain.setValueAtTime(0.11, t + i * 0.055);
            gain.gain.exponentialRampToValueAtTime(0.001, t + i * 0.055 + 0.16);
            osc.connect(gain);
            gain.connect(this.ctx.destination);
            osc.start(t + i * 0.055);
            osc.stop(t + i * 0.055 + 0.17);
          });
        }
        playZoneWarning() {
          if (!this.ctx) return;
          const t = this.ctx.currentTime;
          const osc = this.ctx.createOscillator();
          const gain = this.ctx.createGain();
          osc.type = 'triangle';
          osc.frequency.setValueAtTime(300, t);
          osc.frequency.linearRampToValueAtTime(460, t + 0.18);
          gain.gain.setValueAtTime(0.075, t);
          gain.gain.exponentialRampToValueAtTime(0.001, t + 0.24);
          osc.connect(gain);
          gain.connect(this.ctx.destination);
          osc.start(t);
          osc.stop(t + 0.25);
        }
        playVictory() {
          if (!this.ctx) return;
          const t = this.ctx.currentTime;
          [523.25, 659.25, 783.99, 1046.5].forEach((freq, i) => {
            const osc = this.ctx.createOscillator();
            const gain = this.ctx.createGain();
            osc.type = 'triangle';
            osc.frequency.setValueAtTime(freq, t + i * 0.11);
            gain.gain.setValueAtTime(0.14, t + i * 0.11);
            gain.gain.exponentialRampToValueAtTime(0.001, t + i * 0.11 + 0.45);
            osc.connect(gain);
            gain.connect(this.ctx.destination);
            osc.start(t + i * 0.11);
            osc.stop(t + i * 0.11 + 0.46);
          });
        }
      }

      const sound = new SoundEngine();

      // ============================================================
      // 2. DOM & CONSTANTS
      // ============================================================
      const canvas = document.getElementById('game-canvas');
      const radarCanvas = document.getElementById('radar-canvas');
      const radarCtx = radarCanvas.getContext('2d');

      const hudEl = document.getElementById('hud');
      const startScreen = document.getElementById('start-screen');
      const pauseScreen = document.getElementById('pause-screen');
      const endScreen = document.getElementById('end-screen');
      const blueprintModal = document.getElementById('blueprint-modal');

      const playBtn = document.getElementById('play-btn');
      const resumeBtn = document.getElementById('resume-btn');
      const restartBtn = document.getElementById('restart-btn');
      const autopilotHudBtn = document.getElementById('autopilot-hud-btn');
      const blueprintHudBtn = document.getElementById('blueprint-hud-btn');
      const closeBlueprintBtn = document.getElementById('close-blueprint-btn');

      const compassStripEl = document.getElementById('compass-strip');
      const zonePhaseLabelEl = document.getElementById('zone-phase-label');
      const zoneTimerEl = document.getElementById('zone-timer');
      const aliveCountEl = document.getElementById('alive-count');
      const tagsCountEl = document.getElementById('tags-count');
      const zoneWarningEl = document.getElementById('zone-warning');
      const zoneVignetteEl = document.getElementById('zone-vignette');
      const screenFlashEl = document.getElementById('screen-flash');
      const crosshairEl = document.getElementById('crosshair');
      const eventFeedEl = document.getElementById('event-feed');

      const hpNumEl = document.getElementById('hp-num');
      const hpFillEl = document.getElementById('hp-fill');
      const shieldNumEl = document.getElementById('shield-num');
      const shieldFillEl = document.getElementById('shield-fill');
      const speedBadgeEl = document.getElementById('speed-boost-badge');

      const slotAutoEl = document.getElementById('slot-auto');
      const slotOneTapEl = document.getElementById('slot-onetap');
      const weaponModeLabelEl = document.getElementById('weapon-mode-label');
      const ammoLabelEl = document.getElementById('ammo-label');

      const endBadgeEl = document.getElementById('end-badge');
      const endTitleEl = document.getElementById('end-title');
      const endPlacementEl = document.getElementById('end-placement');
      const endTagsEl = document.getElementById('end-tags');
      const endTimeEl = document.getElementById('end-time');

      const ARENA_RADIUS = 58;
      const PLAYER_HEIGHT = 2.0;
      const PLAYER_RADIUS = 0.7;
      const BOT_COUNT = 6;
      const GRAVITY = 28;

      const WEAPONS = {
        auto: {
          id: 'auto',
          name: 'PULSE RIFLE',
          modeText: 'FULL-AUTO • 18 DMG',
          cooldown: 0.11,
          damage: 18,
          speed: 92,
          color: 0x00f0ff,
          magSize: 36,
          spread: 0.015
        },
        onetap: {
          id: 'onetap',
          name: 'RAIL PISTOL',
          modeText: 'ONE-TAP • 52 DMG',
          cooldown: 0.34,
          damage: 52,
          speed: 125,
          color: 0xffb800,
          magSize: 8,
          spread: 0.002
        }
      };

      const ZONE_PHASES = [
        { wait: 20, shrink: 18, targetRadius: 34, dps: 4 },
        { wait: 16, shrink: 16, targetRadius: 17, dps: 8 },
        { wait: 12, shrink: 15, targetRadius: 5,  dps: 14 }
      ];

      // ============================================================
      // 3. THREE.JS SCENE, SKY & LIGHTING
      // ============================================================
      const renderer = new THREE.WebGLRenderer({ canvas, antialias: true, powerPreference: 'high-performance' });
      renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
      renderer.setSize(window.innerWidth, window.innerHeight);
      renderer.shadowMap.enabled = true;
      renderer.shadowMap.type = THREE.PCFSoftShadowMap;
      renderer.outputEncoding = THREE.sRGBEncoding;

      const scene = new THREE.Scene();
      scene.fog = new THREE.FogExp2(0x101c42, 0.0078);

      const camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 360);
      scene.add(camera);

      function createSkyDome() {
        const c = document.createElement('canvas');
        c.width = 512;
        c.height = 512;
        const ctx = c.getContext('2d');
        const grad = ctx.createLinearGradient(0, 0, 0, 512);
        grad.addColorStop(0.0, '#061029');
        grad.addColorStop(0.42, '#142b68');
        grad.addColorStop(0.65, '#2b58ad');
        grad.addColorStop(0.78, '#7b3fa3');
        grad.addColorStop(1.0, '#0e152b');
        ctx.fillStyle = grad;
        ctx.fillRect(0, 0, 512, 512);

        ctx.fillStyle = 'rgba(255,255,255,0.75)';
        for (let i = 0; i < 150; i++) {
          ctx.beginPath();
          ctx.arc(Math.random() * 512, Math.random() * 230, Math.random() * 1.4, 0, Math.PI * 2);
          ctx.fill();
        }
        const tex = new THREE.CanvasTexture(c);
        const sky = new THREE.Mesh(
          new THREE.SphereGeometry(230, 32, 24),
          new THREE.MeshBasicMaterial({ map: tex, side: THREE.BackSide, fog: false })
        );
        scene.add(sky);
      }
      createSkyDome();

      const hemiLight = new THREE.HemisphereLight(0x8be4ff, 0x22264a, 0.95);
      scene.add(hemiLight);

      const dirLight = new THREE.DirectionalLight(0xfff4e0, 1.35);
      dirLight.position.set(44, 70, 32);
      dirLight.castShadow = true;
      dirLight.shadow.mapSize.width = 2048;
      dirLight.shadow.mapSize.height = 2048;
      dirLight.shadow.camera.near = 10;
      dirLight.shadow.camera.far = 170;
      const shadowBound = 68;
      dirLight.shadow.camera.left = -shadowBound;
      dirLight.shadow.camera.right = shadowBound;
      dirLight.shadow.camera.top = shadowBound;
      dirLight.shadow.camera.bottom = -shadowBound;
      dirLight.shadow.bias = -0.0005;
      scene.add(dirLight);

      const rimLight = new THREE.DirectionalLight(0x00f0ff, 0.55);
      rimLight.position.set(-45, 25, -40);
      scene.add(rimLight);

      // ============================================================
      // 4. NEON CITY ARENA, BARRIERS, CARS, LAMPS & COLLIDERS
      // ============================================================
      const colliders = [];

      function registerCollider(x, z, w, d, height) {
        colliders.push({
          minX: x - w / 2,
          maxX: x + w / 2,
          minZ: z - d / 2,
          maxZ: z + d / 2,
          height
        });
      }

      function addNeonBox(x, y, z, w, h, d, bodyColor, trimColor, hasCollider = true) {
        const group = new THREE.Group();
        const body = new THREE.Mesh(
          new THREE.BoxGeometry(w, h, d),
          new THREE.MeshStandardMaterial({ color: bodyColor, roughness: 0.45, metalness: 0.25 })
        );
        body.castShadow = true;
        body.receiveShadow = true;
        group.add(body);

        const trim = new THREE.Mesh(
          new THREE.BoxGeometry(w + 0.14, 0.2, d + 0.14),
          new THREE.MeshStandardMaterial({
            color: trimColor,
            emissive: trimColor,
            emissiveIntensity: 1.0,
            roughness: 0.2
          })
        );
        trim.position.y = h / 2 - 0.12;
        group.add(trim);

        group.position.set(x, y, z);
        scene.add(group);
        if (hasCollider) registerCollider(x, z, w, d, y + h / 2);
        return group;
      }

      function addCyberCar(x, z, rotY, bodyColor, neonColor) {
        const car = new THREE.Group();
        const chassis = new THREE.Mesh(
          new THREE.BoxGeometry(2.2, 0.85, 4.4),
          new THREE.MeshStandardMaterial({ color: bodyColor, roughness: 0.35, metalness: 0.55 })
        );
        chassis.position.y = 0.65;
        chassis.castShadow = true;
        chassis.receiveShadow = true;
        car.add(chassis);

        const cabin = new THREE.Mesh(
          new THREE.BoxGeometry(1.8, 0.65, 2.2),
          new THREE.MeshStandardMaterial({ color: 0x101c36, roughness: 0.2, metalness: 0.7 })
        );
        cabin.position.set(0, 1.32, -0.2);
        cabin.castShadow = true;
        car.add(cabin);

        const strip = new THREE.Mesh(
          new THREE.BoxGeometry(2.26, 0.1, 4.46),
          new THREE.MeshStandardMaterial({ color: neonColor, emissive: neonColor, emissiveIntensity: 1.2 })
        );
        strip.position.y = 0.55;
        car.add(strip);

        car.position.set(x, 0, z);
        car.rotation.y = rotY;
        scene.add(car);

        const cosR = Math.abs(Math.cos(rotY));
        const sinR = Math.abs(Math.sin(rotY));
        const w = 2.2 * cosR + 4.4 * sinR;
        const d = 2.2 * sinR + 4.4 * cosR;
        registerCollider(x, z, w, d, 1.7);
      }

      function addStreetLamp(x, z, neonColor) {
        const lamp = new THREE.Group();
        const pole = new THREE.Mesh(
          new THREE.CylinderGeometry(0.12, 0.16, 6.2, 8),
          new THREE.MeshStandardMaterial({ color: 0x263559, metalness: 0.6, roughness: 0.35 })
        );
        pole.position.y = 3.1;
        pole.castShadow = true;
        lamp.add(pole);

        const bulb = new THREE.Mesh(
          new THREE.BoxGeometry(0.9, 0.22, 0.35),
          new THREE.MeshStandardMaterial({ color: neonColor, emissive: neonColor, emissiveIntensity: 1.5 })
        );
        bulb.position.set(0.35, 6.2, 0);
        lamp.add(bulb);

        lamp.position.set(x, 0, z);
        scene.add(lamp);
      }

      function buildNeonCityArena() {
        const deck = new THREE.Mesh(
          new THREE.CylinderGeometry(ARENA_RADIUS + 2, ARENA_RADIUS - 8, 6, 48),
          new THREE.MeshStandardMaterial({ color: 0x182546, roughness: 0.65, metalness: 0.2 })
        );
        deck.position.y = -3;
        deck.receiveShadow = true;
        scene.add(deck);

        const grid = new THREE.GridHelper(ARENA_RADIUS * 2, 28, 0x00f0ff, 0x243c70);
        grid.position.y = 0.03;
        grid.material.opacity = 0.42;
        grid.material.transparent = true;
        scene.add(grid);

        const rim = new THREE.Mesh(
          new THREE.TorusGeometry(ARENA_RADIUS + 1.2, 0.45, 12, 64),
          new THREE.MeshStandardMaterial({ color: 0x00f0ff, emissive: 0x00f0ff, emissiveIntensity: 1.0 })
        );
        rim.rotation.x = Math.PI / 2;
        rim.position.y = 0.1;
        scene.add(rim);

        // Central Tower & Rotating Core
        addNeonBox(0, 3.5, 0, 7, 7, 7, 0x253766, 0x00f0ff);
        const spire = new THREE.Mesh(
          new THREE.OctahedronGeometry(1.5, 0),
          new THREE.MeshStandardMaterial({ color: 0xff2a85, emissive: 0xff2a85, emissiveIntensity: 1.2 })
        );
        spire.position.set(0, 9.5, 0);
        spire.name = 'central-spire';
        scene.add(spire);

        // Quadrant Neon Buildings
        addNeonBox(22, 3.0, 22, 9, 6.0, 6.5, 0x223461, 0x00f0ff);
        addNeonBox(-22, 3.4, 22, 6.5, 6.8, 9, 0x2d2b5c, 0xff2a85);
        addNeonBox(22, 2.7, -22, 8.5, 5.4, 8.5, 0x1f3d59, 0x00ff9d);
        addNeonBox(-22, 3.2, -22, 10, 6.4, 6.0, 0x27325c, 0xffb800);

        // Background Skyline Towers outside arena
        const skylineCoords = [
          [-55, -55, 14, 26, 14, 0x162244, 0x00f0ff],
          [55, -52, 16, 30, 14, 0x1c1c42, 0xff2a85],
          [-58, 48, 13, 22, 15, 0x152b47, 0x00ff9d],
          [56, 52, 15, 25, 13, 0x1b244a, 0xffb800]
        ];
        skylineCoords.forEach(([x, z, w, h, d, col, tr]) => addNeonBox(x, h / 2 - 2, z, w, h, d, col, tr, false));

        // Jersey Barriers & Cover Blocks
        addNeonBox(11, 1.1, 0, 1.6, 2.2, 6.2, 0x3b4d7a, 0x00ff9d);
        addNeonBox(-11, 1.1, 0, 1.6, 2.2, 6.2, 0x3b4d7a, 0xff2a85);
        addNeonBox(0, 1.1, 12, 6.2, 2.2, 1.6, 0x3b4d7a, 0x00f0ff);
        addNeonBox(0, 1.1, -12, 6.2, 2.2, 1.6, 0x3b4d7a, 0xffb800);
        addNeonBox(34, 1.5, 4, 2.6, 3.0, 6.8, 0x314370, 0xff2a85);
        addNeonBox(-34, 1.5, -4, 2.6, 3.0, 6.8, 0x314370, 0x00ff9d);

        // Cyber Cars
        addCyberCar(15, 28, 0.35, 0x2b4c7e, 0x00f0ff);
        addCyberCar(-16, -26, -0.5, 0x5c264a, 0xff2a85);
        addCyberCar(28, -14, 1.35, 0x1e4d45, 0x00ff9d);

        // Streetlamps
        addStreetLamp(14, 14, 0x00f0ff);
        addStreetLamp(-14, 14, 0xff2a85);
        addStreetLamp(14, -14, 0x00ff9d);
        addStreetLamp(-14, -14, 0xffb800);
      }
      buildNeonCityArena();

      // ============================================================
      // 5. SHRINKING SAFE ZONE
      // ============================================================
      const zoneWall = new THREE.Mesh(
        new THREE.CylinderGeometry(1, 1, 50, 64, 1, true),
        new THREE.MeshBasicMaterial({
          color: 0xff2a85,
          transparent: true,
          opacity: 0.22,
          side: THREE.DoubleSide,
          depthWrite: false
        })
      );
      zoneWall.position.y = 25;
      scene.add(zoneWall);

      const zoneFloorRing = new THREE.Mesh(
        new THREE.RingGeometry(0.97, 1.0, 64),
        new THREE.MeshBasicMaterial({ color: 0xff2a85 })
      );
      zoneFloorRing.rotation.x = -Math.PI / 2;
      zoneFloorRing.position.y = 0.08;
      scene.add(zoneFloorRing);

      // ============================================================
      // 6. FIRST-PERSON VIEWMODELS: [1] AUTO PULSE RIFLE & [2] ONE-TAP RAIL PISTOL
      // ============================================================
      const weaponRoot = new THREE.Group();
      camera.add(weaponRoot);

      // [1] Automatic Pulse Rifle Viewmodel
      const autoGunMesh = new THREE.Group();
      const rifleBody = new THREE.Mesh(
        new THREE.BoxGeometry(0.18, 0.22, 0.66),
        new THREE.MeshStandardMaterial({ color: 0x1e2d52, metalness: 0.6, roughness: 0.3 })
      );
      const rifleCore = new THREE.Mesh(
        new THREE.BoxGeometry(0.2, 0.06, 0.46),
        new THREE.MeshStandardMaterial({ color: 0x00f0ff, emissive: 0x00f0ff, emissiveIntensity: 1.4 })
      );
      rifleCore.position.set(0, 0.03, -0.05);
      const rifleBarrel = new THREE.Mesh(
        new THREE.CylinderGeometry(0.05, 0.065, 0.22, 12),
        new THREE.MeshStandardMaterial({ color: 0x00ff9d, emissive: 0x00ff9d, emissiveIntensity: 1.0 })
      );
      rifleBarrel.rotation.x = Math.PI / 2;
      rifleBarrel.position.set(0, 0.02, -0.4);
      autoGunMesh.add(rifleBody, rifleCore, rifleBarrel);

      // [2] One-Tap Rail Pistol Viewmodel (sleek amber/gold precision frame)
      const oneTapGunMesh = new THREE.Group();
      const pistolFrame = new THREE.Mesh(
        new THREE.BoxGeometry(0.13, 0.17, 0.48),
        new THREE.MeshStandardMaterial({ color: 0x2b2438, metalness: 0.7, roughness: 0.25 })
      );
      const pistolRail = new THREE.Mesh(
        new THREE.BoxGeometry(0.07, 0.06, 0.56),
        new THREE.MeshStandardMaterial({ color: 0xffb800, emissive: 0xffb800, emissiveIntensity: 1.5 })
      );
      pistolRail.position.set(0, 0.09, -0.08);
      oneTapGunMesh.add(pistolFrame, pistolRail);
      oneTapGunMesh.visible = false;

      weaponRoot.add(autoGunMesh, oneTapGunMesh);
      weaponRoot.position.set(0.36, -0.31, -0.58);

      // ============================================================
      // 7. ARTICULATED MALE & FEMALE HUMANOID OPERATORS
      // ============================================================
      function createHumanoidOperator(options = {}) {
        const {
          gender = 'male',
          armorColor = 0x1e3a5f,
          accentColor = 0x00f0ff,
          skinColor = 0xd8a37e,
          hairColor = 0x241914
        } = options;

        const root = new THREE.Group();

        // Pelvis / Hips
        const hips = new THREE.Mesh(
          new THREE.BoxGeometry(0.76, 0.28, 0.44),
          new THREE.MeshStandardMaterial({ color: 0x182238, roughness: 0.5 })
        );
        hips.position.y = 0.96;
        hips.castShadow = true;
        root.add(hips);

        // Armored Torso (slightly tapered for female vs broader for male)
        const torsoW = gender === 'female' ? 0.74 : 0.88;
        const torso = new THREE.Mesh(
          new THREE.BoxGeometry(torsoW, 0.82, 0.48),
          new THREE.MeshStandardMaterial({ color: armorColor, roughness: 0.38, metalness: 0.35 })
        );
        torso.position.y = 1.5;
        torso.castShadow = true;
        root.add(torso);

        // Chest Accent Plate
        const chestPlate = new THREE.Mesh(
          new THREE.BoxGeometry(torsoW + 0.04, 0.26, 0.52),
          new THREE.MeshStandardMaterial({
            color: accentColor,
            emissive: accentColor,
            emissiveIntensity: 0.85,
            roughness: 0.25
          })
        );
        chestPlate.position.y = 1.62;
        root.add(chestPlate);

        // Shoulder Pauldrons
        const pauldronGeo = new THREE.BoxGeometry(0.28, 0.24, 0.52);
        const pauldronMat = new THREE.MeshStandardMaterial({ color: accentColor, roughness: 0.3, metalness: 0.4 });
        const leftPauldron = new THREE.Mesh(pauldronGeo, pauldronMat);
        leftPauldron.position.set(-(torsoW / 2 + 0.14), 1.82, 0);
        const rightPauldron = new THREE.Mesh(pauldronGeo, pauldronMat);
        rightPauldron.position.set(torsoW / 2 + 0.14, 1.82, 0);
        root.add(leftPauldron, rightPauldron);

        // Head
        const headGroup = new THREE.Group();
        headGroup.position.y = 2.24;
        const head = new THREE.Mesh(
          new THREE.BoxGeometry(0.56, 0.58, 0.56),
          new THREE.MeshStandardMaterial({ color: skinColor, roughness: 0.55 })
        );
        head.castShadow = true;
        headGroup.add(head);

        // Tactical Visor
        const visor = new THREE.Mesh(
          new THREE.BoxGeometry(0.58, 0.17, 0.2),
          new THREE.MeshStandardMaterial({
            color: accentColor,
            emissive: accentColor,
            emissiveIntensity: 1.35,
            roughness: 0.15
          })
        );
        visor.position.set(0, 0.04, 0.22);
        headGroup.add(visor);

        // Distinct Hair / Ponytail
        const hairMat = new THREE.MeshStandardMaterial({ color: hairColor, roughness: 0.75 });
        if (gender === 'female') {
          const cap = new THREE.Mesh(new THREE.BoxGeometry(0.6, 0.24, 0.6), hairMat);
          cap.position.set(0, 0.22, -0.02);
          const ponytail = new THREE.Mesh(new THREE.BoxGeometry(0.24, 0.68, 0.26), hairMat);
          ponytail.position.set(0, -0.04, -0.38);
          ponytail.rotation.x = 0.25;
          headGroup.add(cap, ponytail);
        } else {
          const crewCut = new THREE.Mesh(new THREE.BoxGeometry(0.59, 0.2, 0.59), hairMat);
          crewCut.position.set(0, 0.23, 0);
          headGroup.add(crewCut);
        }
        root.add(headGroup);

        // Articulated Legs
        const legGeo = new THREE.BoxGeometry(0.28, 0.86, 0.32);
        const legMat = new THREE.MeshStandardMaterial({ color: 0x162036, roughness: 0.55 });
        const leftLeg = new THREE.Mesh(legGeo, legMat);
        leftLeg.position.set(-0.22, 0.43, 0);
        leftLeg.castShadow = true;
        const rightLeg = new THREE.Mesh(legGeo, legMat);
        rightLeg.position.set(0.22, 0.43, 0);
        rightLeg.castShadow = true;
        root.add(leftLeg, rightLeg);

        // Articulated Arms + Held Rifle
        const armGeo = new THREE.BoxGeometry(0.22, 0.68, 0.24);
        const armMat = new THREE.MeshStandardMaterial({ color: armorColor, roughness: 0.45 });
        const leftArm = new THREE.Mesh(armGeo, armMat);
        leftArm.position.set(-(torsoW / 2 + 0.13), 1.45, 0.14);
        leftArm.rotation.x = -0.65;
        const rightArm = new THREE.Mesh(armGeo, armMat);
        rightArm.position.set(torsoW / 2 + 0.13, 1.45, 0.18);
        rightArm.rotation.x = -0.8;

        const heldGun = new THREE.Mesh(
          new THREE.BoxGeometry(0.14, 0.16, 0.72),
          new THREE.MeshStandardMaterial({ color: accentColor, emissive: accentColor, emissiveIntensity: 0.7 })
        );
        heldGun.position.set(0, -0.32, 0.24);
        heldGun.rotation.x = Math.PI / 2;
        rightArm.add(heldGun);

        root.add(leftArm, rightArm);

        return {
          root,
          leftLeg,
          rightLeg,
          leftArm,
          rightArm,
          stridePhase: Math.random() * Math.PI * 2
        };
      }

      function animateHumanoid(rig, dt, moving) {
        if (moving) {
          rig.stridePhase += dt * 10;
          const swing = Math.sin(rig.stridePhase) * 0.65;
          rig.leftLeg.rotation.x = swing;
          rig.rightLeg.rotation.x = -swing;
          rig.leftArm.rotation.x = -0.7 - swing * 0.35;
          rig.rightArm.rotation.x = -0.8 + swing * 0.25;
        } else {
          rig.leftLeg.rotation.x *= 0.85;
          rig.rightLeg.rotation.x *= 0.85;
        }
      }

      // ============================================================
      // 8. GAME STATE, WEAPONS & ENTITIES
      // ============================================================
      let gameState = 'menu'; // 'menu' | 'playing' | 'paused' | 'ended'
      let isPointerLocked = false;
      let autoPilotEnabled = false;
      let isMouseDown = false;

      let yaw = 0;
      let pitch = 0;
      const player = {
        pos: new THREE.Vector3(0, PLAYER_HEIGHT, 34),
        vel: new THREE.Vector3(0, 0, 0),
        onGround: true,
        hp: 100,
        maxHp: 100,
        shield: 100,
        maxShield: 100,
        tags: 0,
        speedBoostTimer: 0,
        fireCooldown: 0,
        recoil: 0,
        bobPhase: 0,
        activeWeapon: 'auto',
        ammo: {
          auto: WEAPONS.auto.magSize,
          onetap: WEAPONS.onetap.magSize
        },
        reloadTimer: 0
      };

      const keys = {};
      let bots = [];
      let projectiles = [];
      let particles = [];
      let pickups = [];
      let matchTime = 0;
      let aliveCount = BOT_COUNT + 1;

      const zone = {
        center: new THREE.Vector2(0, 0),
        targetCenter: new THREE.Vector2(0, 0),
        radius: ARENA_RADIUS,
        startRadius: ARENA_RADIUS,
        startCenter: new THREE.Vector2(0, 0),
        phaseIndex: 0,
        timer: ZONE_PHASES[0].wait,
        shrinking: false,
        warnCooldown: 0
      };

      // ============================================================
      // 9. WEAPON SELECTION & HUD SYNC
      // ============================================================
      function updateWeaponHUD() {
        const w = WEAPONS[player.activeWeapon];
        const isOneTap = player.activeWeapon === 'onetap';

        slotAutoEl.classList.toggle('active', !isOneTap);
        slotOneTapEl.classList.toggle('active', isOneTap);

        autoGunMesh.visible = !isOneTap;
        oneTapGunMesh.visible = isOneTap;

        crosshairEl.classList.toggle('onetap', isOneTap);
        weaponModeLabelEl.textContent = w.modeText;
        weaponModeLabelEl.className = 'weapon-mode-tag' + (isOneTap ? ' onetap' : '');

        if (player.reloadTimer > 0) {
          ammoLabelEl.textContent = 'RELOADING...';
        } else {
          ammoLabelEl.textContent = `${player.ammo[player.activeWeapon]} / ∞`;
        }
      }

      function selectWeapon(key) {
        if (!WEAPONS[key] || player.activeWeapon === key) return;
        player.activeWeapon = key;
        player.reloadTimer = 0;
        player.fireCooldown = 0.08;
        sound.playSwitchWeapon();
        updateWeaponHUD();
      }

      function reloadActiveWeapon() {
        const w = WEAPONS[player.activeWeapon];
        if (player.reloadTimer > 0 || player.ammo[player.activeWeapon] === w.magSize) return;
        player.reloadTimer = 0.85;
        updateWeaponHUD();
      }

      function toggleAutoPilot() {
        autoPilotEnabled = !autoPilotEnabled;
        autopilotHudBtn.textContent = `AUTO-DEMO: ${autoPilotEnabled ? 'ON' : 'OFF'}`;
        autopilotHudBtn.classList.toggle('active', autoPilotEnabled);
        addFeedItem(autoPilotEnabled ? 'Auto-Pilot Demo ENABLED (Press P to stop)' : 'Manual control restored');
      }

      // ============================================================
      // 10. COLLISION, PARTICLES, BOTS & PICKUPS
      // ============================================================
      function resolveCircleCollision(pos, radius) {
        const distFromOrigin = Math.hypot(pos.x, pos.z);
        const maxDist = ARENA_RADIUS - radius;
        if (distFromOrigin > maxDist) {
          const s = maxDist / distFromOrigin;
          pos.x *= s;
          pos.z *= s;
        }
        for (const box of colliders) {
          const closestX = Math.max(box.minX, Math.min(pos.x, box.maxX));
          const closestZ = Math.max(box.minZ, Math.min(pos.z, box.maxZ));
          const dx = pos.x - closestX;
          const dz = pos.z - closestZ;
          const distSq = dx * dx + dz * dz;
          if (distSq < radius * radius) {
            const dist = Math.sqrt(distSq);
            if (dist > 0.0001) {
              const overlap = radius - dist;
              pos.x += (dx / dist) * overlap;
              pos.z += (dz / dist) * overlap;
            } else {
              pos.x += radius;
            }
          }
        }
      }

      function spawnBurst(pos, color, count = 12, speed = 8) {
        const geo = new THREE.BoxGeometry(0.22, 0.22, 0.22);
        const mat = new THREE.MeshBasicMaterial({ color });
        for (let i = 0; i < count; i++) {
          const mesh = new THREE.Mesh(geo, mat);
          mesh.position.copy(pos);
          const dir = new THREE.Vector3(
            (Math.random() - 0.5) * 2,
            Math.random() * 1.4,
            (Math.random() - 0.5) * 2
          ).normalize();
          scene.add(mesh);
          particles.push({
            mesh,
            vel: dir.multiplyScalar(speed * (0.4 + Math.random() * 0.8)),
            life: 0.45 + Math.random() * 0.3
          });
        }
      }

      function addFeedItem(text, isElim = false) {
        const div = document.createElement('div');
        div.className = 'feed-item' + (isElim ? ' elim' : '');
        div.textContent = text;
        eventFeedEl.prepend(div);
        if (eventFeedEl.children.length > 4) {
          eventFeedEl.removeChild(eventFeedEl.lastChild);
        }
        setTimeout(() => {
          if (div.parentNode) div.parentNode.removeChild(div);
        }, 4200);
      }

      function flashScreen() {
        screenFlashEl.style.opacity = '0.85';
        setTimeout(() => { screenFlashEl.style.opacity = '0'; }, 120);
      }

      function formatTime(sec) {
        const s = Math.max(0, Math.ceil(sec));
        const m = Math.floor(s / 60);
        const r = s % 60;
        return `${m}:${r < 10 ? '0' : ''}${r}`;
      }

      const BOT_PROFILES = [
        { name: 'KAI-01', gender: 'male', armor: 0x1e4d6b, accent: 0x00f0ff, skin: 0xd8a37e, hair: 0x1d1612 },
        { name: 'VEXA', gender: 'female', armor: 0x592248, accent: 0xff2a85, skin: 0xf0c2a0, hair: 0x3a1c14 },
        { name: 'STRIKER', gender: 'male', armor: 0x24473a, accent: 0x00ff9d, skin: 0x8d5b3c, hair: 0x141414 },
        { name: 'NOVA-9', gender: 'female', armor: 0x4c3a1d, accent: 0xffb800, skin: 0xe3b08b, hair: 0x5c2b16 },
        { name: 'CYPHER', gender: 'male', armor: 0x35295c, accent: 0x9b51e0, skin: 0xc9936e, hair: 0x1b1824 },
        { name: 'LYRA', gender: 'female', armor: 0x1d3b5c, accent: 0x00f0ff, skin: 0xebb996, hair: 0x2b1912 }
      ];

      function createHealthBarTexture(ratio) {
        const c = document.createElement('canvas');
        c.width = 128;
        c.height = 18;
        const ctx = c.getContext('2d');
        ctx.fillStyle = 'rgba(5,10,25,0.85)';
        ctx.fillRect(0, 0, 128, 18);
        ctx.fillStyle = ratio > 0.5 ? '#00ff9d' : (ratio > 0.25 ? '#ffb800' : '#ff2a85');
        ctx.fillRect(3, 3, Math.max(0, 122 * ratio), 12);
        return new THREE.CanvasTexture(c);
      }

      function spawnBots() {
        bots.forEach(b => scene.remove(b.mesh));
        bots = [];

        const spawnAngles = [0, 1.05, 2.1, 3.15, 4.2, 5.25];
        for (let i = 0; i < BOT_COUNT; i++) {
          const prof = BOT_PROFILES[i % BOT_PROFILES.length];
          const ang = spawnAngles[i] + (Math.random() - 0.5) * 0.25;
          const dist = 24 + Math.random() * 16;
          const x = Math.cos(ang) * dist;
          const z = Math.sin(ang) * dist;

          const rig = createHumanoidOperator({
            gender: prof.gender,
            armorColor: prof.armor,
            accentColor: prof.accent,
            skinColor: prof.skin,
            hairColor: prof.hair
          });

          const barTex = createHealthBarTexture(1);
          const barSprite = new THREE.Sprite(new THREE.SpriteMaterial({ map: barTex, depthTest: false }));
          barSprite.position.set(0, 3.0, 0);
          barSprite.scale.set(1.8, 0.25, 1);
          rig.root.add(barSprite);

          rig.root.position.set(x, 0, z);
          scene.add(rig.root);

          bots.push({
            name: prof.name,
            color: prof.accent,
            rig,
            mesh: rig.root,
            barSprite,
            pos: rig.root.position,
            hp: 100,
            maxHp: 100,
            alive: true,
            moveDir: new THREE.Vector3(Math.random() - 0.5, 0, Math.random() - 0.5).normalize(),
            dirTimer: 1 + Math.random() * 2,
            fireTimer: 1.5 + Math.random() * 2.2
          });
        }
      }

      function spawnPickups() {
        pickups.forEach(p => scene.remove(p.mesh));
        pickups = [];

        const spots = [
          { x: 14, z: 14, type: 'shield' },
          { x: -14, z: 14, type: 'speed' },
          { x: 14, z: -14, type: 'shield' },
          { x: -14, z: -14, type: 'speed' },
          { x: 0, z: 24, type: 'shield' },
          { x: 0, z: -24, type: 'shield' }
        ];

        spots.forEach(s => {
          const isShield = s.type === 'shield';
          const color = isShield ? 0x00ff9d : 0xffb800;
          const mesh = new THREE.Mesh(
            new THREE.OctahedronGeometry(0.65, 0),
            new THREE.MeshStandardMaterial({ color, emissive: color, emissiveIntensity: 1.15, roughness: 0.2 })
          );
          mesh.position.set(s.x, 1.1, s.z);
          scene.add(mesh);
          pickups.push({ type: s.type, color, mesh, active: true, respawnTimer: 0 });
        });
      }

      // ============================================================
      // 11. SHOOTING & DAMAGE
      // ============================================================
      function fireProjectile(origin, direction, owner, color, speed, damage) {
        const bolt = new THREE.Mesh(
          new THREE.SphereGeometry(owner === 'player' && player.activeWeapon === 'onetap' ? 0.22 : 0.16, 8, 8),
          new THREE.MeshBasicMaterial({ color })
        );
        bolt.position.copy(origin);
        scene.add(bolt);
        projectiles.push({
          mesh: bolt,
          pos: bolt.position,
          vel: direction.clone().normalize().multiplyScalar(speed),
          owner,
          color,
          damage,
          life: 1.4
        });
      }

      function attemptPlayerFire() {
        if (gameState !== 'playing' || player.fireCooldown > 0 || player.reloadTimer > 0) return;
        const w = WEAPONS[player.activeWeapon];

        player.ammo[player.activeWeapon]--;
        if (player.ammo[player.activeWeapon] <= 0) {
          player.ammo[player.activeWeapon] = w.magSize;
          player.reloadTimer = 0.7;
        }
        updateWeaponHUD();

        player.fireCooldown = w.cooldown;
        player.recoil = player.activeWeapon === 'onetap' ? 1.4 : 0.85;

        if (player.activeWeapon === 'onetap') {
          sound.playOneTapShot();
        } else {
          sound.playAutoShot();
        }

        const dir = new THREE.Vector3(0, 0, -1).applyQuaternion(camera.quaternion);
        dir.x += (Math.random() - 0.5) * w.spread;
        dir.y += (Math.random() - 0.5) * w.spread;
        dir.z += (Math.random() - 0.5) * w.spread;
        dir.normalize();

        const origin = camera.position.clone().addScaledVector(dir, 1.0);
        fireProjectile(origin, dir, 'player', w.color, w.speed, w.damage);
      }

      function updateBotHealthBar(bot) {
        const ratio = Math.max(0, bot.hp / bot.maxHp);
        if (bot.barSprite.material.map) bot.barSprite.material.map.dispose();
        bot.barSprite.material.map = createHealthBarTexture(ratio);
      }

      function eliminateBot(bot, byPlayer) {
        if (!bot.alive) return;
        bot.alive = false;
        spawnBurst(bot.pos.clone().add(new THREE.Vector3(0, 1.5, 0)), bot.color, 22, 11);
        scene.remove(bot.mesh);
        sound.playElim();

        aliveCount = Math.max(0, bots.filter(b => b.alive).length + ((player.hp > 0 || player.shield > 0) ? 1 : 0));
        aliveCountEl.textContent = aliveCount;

        if (byPlayer) {
          player.tags++;
          tagsCountEl.textContent = player.tags;
          addFeedItem(`YOU tagged ${bot.name}!`, true);
        } else {
          addFeedItem(`${bot.name} eliminated`, true);
        }

        if (bots.filter(b => b.alive).length === 0) {
          endMatch(true);
        }
      }

      function syncVitalsHUD() {
        hpNumEl.textContent = Math.ceil(player.hp);
        hpFillEl.style.width = `${(player.hp / player.maxHp) * 100}%`;
        shieldNumEl.textContent = Math.ceil(player.shield);
        shieldFillEl.style.width = `${(player.shield / player.maxShield) * 100}%`;
      }

      function damagePlayer(amount, sourceText) {
        if (gameState !== 'playing') return;
        let rem = amount;
        if (player.shield > 0) {
          const absorbed = Math.min(player.shield, rem);
          player.shield -= absorbed;
          rem -= absorbed;
        }
        if (rem > 0) {
          player.hp = Math.max(0, player.hp - rem);
        }
        syncVitalsHUD();
        flashScreen();

        if (player.hp <= 0) {
          sound.playElim();
          addFeedItem(sourceText || 'Eliminated!', true);
          endMatch(false);
        }
      }

      // ============================================================
      // 12. MATCH FLOW & INPUTS
      // ============================================================
      function resetMatch() {
        projectiles.forEach(p => scene.remove(p.mesh));
        projectiles = [];
        particles.forEach(p => scene.remove(p.mesh));
        particles = [];
        eventFeedEl.innerHTML = '';

        player.pos.set(0, PLAYER_HEIGHT, 34);
        player.vel.set(0, 0, 0);
        player.onGround = true;
        player.hp = 100;
        player.shield = 100;
        player.tags = 0;
        player.speedBoostTimer = 0;
        player.fireCooldown = 0;
        player.reloadTimer = 0;
        player.recoil = 0;
        player.activeWeapon = 'auto';
        player.ammo.auto = WEAPONS.auto.magSize;
        player.ammo.onetap = WEAPONS.onetap.magSize;
        yaw = 0;
        pitch = 0;

        syncVitalsHUD();
        updateWeaponHUD();
        tagsCountEl.textContent = '0';
        speedBadgeEl.classList.remove('show');

        zone.phaseIndex = 0;
        zone.radius = ARENA_RADIUS;
        zone.startRadius = ARENA_RADIUS;
        zone.center.set(0, 0);
        zone.startCenter.set(0, 0);
        const angle = Math.random() * Math.PI * 2;
        const offset = 5 + Math.random() * 9;
        zone.targetCenter.set(Math.cos(angle) * offset, Math.sin(angle) * offset);
        zone.timer = ZONE_PHASES[0].wait;
        zone.shrinking = false;
        zone.warnCooldown = 0;

        spawnBots();
        spawnPickups();

        matchTime = 0;
        aliveCount = BOT_COUNT + 1;
        aliveCountEl.textContent = aliveCount;
        zoneWarningEl.classList.remove('show');
        zoneVignetteEl.classList.remove('active');
        addFeedItem('Match live — [1] Auto or [2] One-Tap');
      }

      function startMatch() {
        sound.init();
        resetMatch();
        gameState = 'playing';
        startScreen.classList.add('hidden');
        pauseScreen.classList.add('hidden');
        endScreen.classList.add('hidden');
        blueprintModal.classList.add('hidden');
        hudEl.classList.add('active');
        if (!autoPilotEnabled) {
          canvas.requestPointerLock?.();
        }
      }

      function endMatch(victory) {
        gameState = 'ended';
        isMouseDown = false;
        if (document.pointerLockElement === canvas) {
          document.exitPointerLock?.();
        }
        hudEl.classList.remove('active');
        zoneVignetteEl.classList.remove('active');
        endScreen.classList.remove('hidden');

        if (victory) {
          sound.playVictory();
          endBadgeEl.textContent = 'CHAMPION';
          endTitleEl.textContent = 'VICTORY!';
          endTitleEl.className = 'end-title victory';
          endPlacementEl.textContent = '#1';
        } else {
          const place = bots.filter(b => b.alive).length + 1;
          endBadgeEl.textContent = 'ELIMINATED';
          endTitleEl.textContent = 'ELIMINATED';
          endTitleEl.className = 'end-title eliminated';
          endPlacementEl.textContent = `#${place}`;
        }
        endTagsEl.textContent = player.tags;
        endTimeEl.textContent = formatTime(matchTime);
      }

      function openBlueprint() {
        blueprintModal.classList.remove('hidden');
        if (document.pointerLockElement === canvas) {
          document.exitPointerLock?.();
        }
      }

      function closeBlueprint() {
        blueprintModal.classList.add('hidden');
      }

      playBtn.addEventListener('click', startMatch);
      restartBtn.addEventListener('click', startMatch);
      resumeBtn.addEventListener('click', () => {
        if (gameState === 'paused') {
          gameState = 'playing';
          pauseScreen.classList.add('hidden');
          hudEl.classList.add('active');
          if (!autoPilotEnabled) canvas.requestPointerLock?.();
        }
      });

      autopilotHudBtn.addEventListener('click', toggleAutoPilot);
      blueprintHudBtn.addEventListener('click', openBlueprint);
      document.getElementById('open-blueprint-start').addEventListener('click', openBlueprint);
      document.getElementById('open-blueprint-pause').addEventListener('click', openBlueprint);
      document.getElementById('open-blueprint-end').addEventListener('click', openBlueprint);
      closeBlueprintBtn.addEventListener('click', closeBlueprint);

      slotAutoEl.addEventListener('click', () => selectWeapon('auto'));
      slotOneTapEl.addEventListener('click', () => selectWeapon('onetap'));

      document.addEventListener('pointerlockchange', () => {
        isPointerLocked = document.pointerLockElement === canvas;
        if (!isPointerLocked && gameState === 'playing' && !autoPilotEnabled && blueprintModal.classList.contains('hidden')) {
          gameState = 'paused';
          pauseScreen.classList.remove('hidden');
          isMouseDown = false;
        }
      });

      document.addEventListener('mousemove', (e) => {
        if (gameState !== 'playing' || !isPointerLocked || autoPilotEnabled) return;
        const sens = 0.0022;
        yaw -= e.movementX * sens;
        pitch -= e.movementY * sens;
        pitch = Math.max(-Math.PI / 2.2, Math.min(Math.PI / 2.2, pitch));
      });

      document.addEventListener('mousedown', (e) => {
        if (e.button === 0 && gameState === 'playing' && !autoPilotEnabled) {
          if (!isPointerLocked) {
            canvas.requestPointerLock?.();
          } else {
            isMouseDown = true;
            attemptPlayerFire();
          }
        }
      });

      document.addEventListener('mouseup', (e) => {
        if (e.button === 0) isMouseDown = false;
      });

      window.addEventListener('wheel', (e) => {
        if (gameState !== 'playing') return;
        selectWeapon(player.activeWeapon === 'auto' ? 'onetap' : 'auto');
      }, { passive: true });

      window.addEventListener('keydown', (e) => {
        keys[e.code] = true;
        if (e.code === 'Digit1') selectWeapon('auto');
        if (e.code === 'Digit2') selectWeapon('onetap');
        if (e.code === 'KeyR') reloadActiveWeapon();
        if (e.code === 'KeyP' && (gameState === 'playing' || gameState === 'paused')) {
          toggleAutoPilot();
        }
        if (e.code === 'Space' && gameState === 'playing' && player.onGround) {
          player.vel.y = 11.5;
          player.onGround = false;
        }
      });

      window.addEventListener('keyup', (e) => {
        keys[e.code] = false;
      });

      window.addEventListener('resize', () => {
        camera.aspect = window.innerWidth / window.innerHeight;
        camera.updateProjectionMatrix();
        renderer.setSize(window.innerWidth, window.innerHeight);
      });

      // ============================================================
      // 13. RADAR & COMPASS UPDATE
      // ============================================================
      function drawRadarAndCompass() {
        const deg = (((-yaw * 180) / Math.PI) % 360 + 360) % 360;
        const shift = (deg / 360) * 140;
        compassStripEl.style.transform = `translateX(${-shift}px)`;

        const w = radarCanvas.width;
        const h = radarCanvas.height;
        const cx = w / 2;
        const cy = h / 2;
        const scale = (w / 2 - 12) / ARENA_RADIUS;

        radarCtx.clearRect(0, 0, w, h);

        radarCtx.strokeStyle = 'rgba(0, 240, 255, 0.18)';
        radarCtx.lineWidth = 1.5;
        [0.33, 0.66, 1].forEach(r => {
          radarCtx.beginPath();
          radarCtx.arc(cx, cy, (w / 2 - 12) * r, 0, Math.PI * 2);
          radarCtx.stroke();
        });

        radarCtx.strokeStyle = '#ff2a85';
        radarCtx.lineWidth = 3;
        radarCtx.beginPath();
        radarCtx.arc(
          cx + zone.center.x * scale,
          cy + zone.center.y * scale,
          Math.max(2, zone.radius * scale),
          0,
          Math.PI * 2
        );
        radarCtx.stroke();

        pickups.forEach(p => {
          if (!p.active) return;
          radarCtx.fillStyle = p.type === 'shield' ? '#00ff9d' : '#ffb800';
          radarCtx.beginPath();
          radarCtx.arc(cx + p.mesh.position.x * scale, cy + p.mesh.position.z * scale, 3.5, 0, Math.PI * 2);
          radarCtx.fill();
        });

        bots.forEach(b => {
          if (!b.alive) return;
          radarCtx.fillStyle = '#ff2a85';
          radarCtx.beginPath();
          radarCtx.arc(cx + b.pos.x * scale, cy + b.pos.z * scale, 5, 0, Math.PI * 2);
          radarCtx.fill();
        });

        const px = cx + player.pos.x * scale;
        const py = cy + player.pos.z * scale;
        radarCtx.save();
        radarCtx.translate(px, py);
        radarCtx.rotate(-yaw);
        radarCtx.fillStyle = '#00f0ff';
        radarCtx.beginPath();
        radarCtx.moveTo(0, -9);
        radarCtx.lineTo(6, 7);
        radarCtx.lineTo(0, 4);
        radarCtx.lineTo(-6, 7);
        radarCtx.closePath();
        radarCtx.fill();
        radarCtx.restore();
      }

      // ============================================================
      // 14. MAIN SIMULATION LOOP
      // ============================================================
      let lastTime = performance.now();

      function update(dt) {
        const spire = scene.getObjectByName('central-spire');
        if (spire) {
          spire.rotation.y += dt * 0.9;
          spire.position.y = 9.5 + Math.sin(performance.now() * 0.002) * 0.4;
        }

        if (gameState === 'menu') {
          const t = performance.now() * 0.00018;
          camera.position.set(Math.cos(t) * 44, 17, Math.sin(t) * 44);
          camera.lookAt(0, 3, 0);
          weaponRoot.visible = false;
          return;
        }

        if (gameState !== 'playing') return;
        weaponRoot.visible = true;
        matchTime += dt;

        if (player.reloadTimer > 0) {
          player.reloadTimer = Math.max(0, player.reloadTimer - dt);
          if (player.reloadTimer === 0) updateWeaponHUD();
        }

        let move = new THREE.Vector3();
        let isSprinting = keys['ShiftLeft'] || keys['ShiftRight'];

        if (autoPilotEnabled) {
          let nearestBot = null;
          let nearestDist = Infinity;
          bots.forEach(b => {
            if (!b.alive) return;
            const d = b.pos.distanceTo(player.pos);
            if (d < nearestDist) {
              nearestDist = d;
              nearestBot = b;
            }
          });

          const toZone = new THREE.Vector2(zone.center.x - player.pos.x, zone.center.y - player.pos.z);
          const distFromZoneCenter = toZone.length();

          if (distFromZoneCenter > zone.radius * 0.75) {
            move.set(toZone.x, 0, toZone.y).normalize();
          } else if (nearestBot) {
            const toBot = new THREE.Vector3().subVectors(nearestBot.pos, player.pos);
            toBot.y = 0;
            if (toBot.length() > 11) {
              move.copy(toBot).normalize();
            } else {
              const strafe = new THREE.Vector3(-toBot.z, 0, toBot.x).normalize();
              move.copy(strafe);
            }
            const targetYaw = Math.atan2(-toBot.x, -toBot.z);
            const diffYaw = Math.atan2(Math.sin(targetYaw - yaw), Math.cos(targetYaw - yaw));
            yaw += diffYaw * Math.min(1, dt * 8);
            const targetPitch = Math.atan2((nearestBot.pos.y + 1.5) - player.pos.y, Math.max(1, toBot.length()));
            pitch += (targetPitch - pitch) * Math.min(1, dt * 8);

            if (Math.abs(diffYaw) < 0.14 && nearestDist < 42) {
              selectWeapon(nearestDist < 16 ? 'auto' : 'onetap');
              attemptPlayerFire();
            }
          }
        } else {
          const forward = new THREE.Vector3(-Math.sin(yaw), 0, -Math.cos(yaw));
          const right = new THREE.Vector3(Math.cos(yaw), 0, -Math.sin(yaw));
          if (keys['KeyW'] || keys['ArrowUp']) move.add(forward);
          if (keys['KeyS'] || keys['ArrowDown']) move.sub(forward);
          if (keys['KeyD'] || keys['ArrowRight']) move.add(right);
          if (keys['KeyA'] || keys['ArrowLeft']) move.sub(right);
          if (move.lengthSq() > 0) move.normalize();

          if (isMouseDown && player.activeWeapon === 'auto') {
            attemptPlayerFire();
          }
        }

        const boostMult = player.speedBoostTimer > 0 ? 1.38 : 1.0;
        if (player.speedBoostTimer > 0) {
          player.speedBoostTimer = Math.max(0, player.speedBoostTimer - dt);
          speedBadgeEl.classList.toggle('show', player.speedBoostTimer > 0);
        }

        const speed = (isSprinting ? 14.5 : 10.0) * boostMult;
        player.pos.addScaledVector(move, speed * dt);

        player.vel.y -= GRAVITY * dt;
        player.pos.y += player.vel.y * dt;
        if (player.pos.y <= PLAYER_HEIGHT) {
          player.pos.y = PLAYER_HEIGHT;
          player.vel.y = 0;
          player.onGround = true;
        }

        resolveCircleCollision(player.pos, PLAYER_RADIUS);

        camera.position.copy(player.pos);
        camera.quaternion.setFromEuler(new THREE.Euler(pitch, yaw, 0, 'YXZ'));

        if (player.fireCooldown > 0) player.fireCooldown -= dt;
        player.recoil = Math.max(0, player.recoil - dt * 8.5);
        const bobSpeed = move.lengthSq() > 0 && player.onGround ? (isSprinting ? 12 : 8) : 1.8;
        player.bobPhase += dt * bobSpeed;
        const bobAmp = move.lengthSq() > 0 && player.onGround ? 0.018 : 0.004;
        weaponRoot.position.set(
          0.36 + Math.cos(player.bobPhase * 0.5) * bobAmp,
          -0.31 + Math.sin(player.bobPhase) * bobAmp,
          -0.58 + player.recoil * 0.09
        );
        weaponRoot.rotation.x = player.recoil * 0.16;

        // Safe Zone Progression
        const phase = ZONE_PHASES[Math.min(zone.phaseIndex, ZONE_PHASES.length - 1)];
        zone.timer -= dt;
        if (!zone.shrinking) {
          zonePhaseLabelEl.textContent = `ZONE PHASE ${zone.phaseIndex + 1}`;
          zoneTimerEl.classList.remove('shrinking');
          if (zone.timer <= 0) {
            zone.shrinking = true;
            zone.timer = phase.shrink;
            zone.startRadius = zone.radius;
            zone.startCenter.copy(zone.center);
            sound.playZoneWarning();
            addFeedItem(`Safe Zone Phase ${zone.phaseIndex + 1} shrinking!`);
          }
        } else {
          zonePhaseLabelEl.textContent = `SHRINKING • P${zone.phaseIndex + 1}`;
          zoneTimerEl.classList.add('shrinking');
          const progress = 1 - Math.max(0, zone.timer / phase.shrink);
          zone.radius = THREE.MathUtils.lerp(zone.startRadius, phase.targetRadius, progress);
          zone.center.lerpVectors(zone.startCenter, zone.targetCenter, progress);
          if (zone.timer <= 0) {
            zone.shrinking = false;
            if (zone.phaseIndex < ZONE_PHASES.length - 1) {
              zone.phaseIndex++;
              zone.timer = ZONE_PHASES[zone.phaseIndex].wait;
            } else {
              zone.timer = 999;
            }
          }
        }
        zoneTimerEl.textContent = zone.timer > 200 ? 'FINAL' : formatTime(zone.timer);

        zoneWall.scale.set(zone.radius, 1, zone.radius);
        zoneWall.position.set(zone.center.x, 25, zone.center.y);
        zoneFloorRing.scale.set(zone.radius, zone.radius, 1);
        zoneFloorRing.position.set(zone.center.x, 0.08, zone.center.y);

        const outsideZone = Math.hypot(player.pos.x - zone.center.x, player.pos.z - zone.center.y) > zone.radius;
        zoneWarningEl.classList.toggle('show', outsideZone);
        zoneVignetteEl.classList.toggle('active', outsideZone);
        if (outsideZone) {
          zone.warnCooldown -= dt;
          if (zone.warnCooldown <= 0) {
            damagePlayer(phase.dps * 0.5, 'Eliminated outside Safe Zone!');
            zone.warnCooldown = 0.5;
          }
        }

        // Pickups
        pickups.forEach(p => {
          if (p.active) {
            p.mesh.rotation.y += dt * 2.2;
            p.mesh.position.y = 1.1 + Math.sin(performance.now() * 0.004) * 0.2;
            if (player.pos.distanceTo(p.mesh.position) < 2.2) {
              p.active = false;
              p.mesh.visible = false;
              p.respawnTimer = 14;
              sound.playPickup();
              if (p.type === 'shield') {
                player.shield = Math.min(player.maxShield, player.shield + 35);
                player.hp = Math.min(player.maxHp, player.hp + 15);
                syncVitalsHUD();
                addFeedItem('+35 Shield & +15 HP');
              } else {
                player.speedBoostTimer = 6.5;
                speedBadgeEl.classList.add('show');
                addFeedItem('Overdrive Speed Boost!');
              }
            }
          } else {
            p.respawnTimer -= dt;
            if (p.respawnTimer <= 0) {
              p.active = true;
              p.mesh.visible = true;
            }
          }
        });

        // AI Bots + Humanoid Limb Animation
        bots.forEach(bot => {
          if (!bot.alive) return;
          const bDistZone = Math.hypot(bot.pos.x - zone.center.x, bot.pos.z - zone.center.y);
          let botMoving = true;

          if (bDistZone > zone.radius - 2) {
            bot.moveDir.set(zone.center.x - bot.pos.x, 0, zone.center.y - bot.pos.z).normalize();
            if (bDistZone > zone.radius) {
              bot.hp -= phase.dps * dt * 0.7;
              updateBotHealthBar(bot);
              if (bot.hp <= 0) {
                eliminateBot(bot, false);
                return;
              }
            }
          } else {
            bot.dirTimer -= dt;
            if (bot.dirTimer <= 0) {
              bot.dirTimer = 1.2 + Math.random() * 2.2;
              const ang = Math.random() * Math.PI * 2;
              bot.moveDir.set(Math.cos(ang), 0, Math.sin(ang));
            }
          }

          bot.pos.addScaledVector(bot.moveDir, 6.2 * dt);
          resolveCircleCollision(bot.pos, 0.85);
          animateHumanoid(bot.rig, dt, botMoving);

          const toPlayer = new THREE.Vector3().subVectors(player.pos, bot.pos);
          const distToPlayer = toPlayer.length();
          if (distToPlayer < 38) {
            bot.mesh.lookAt(player.pos.x, 0, player.pos.z);
            bot.fireTimer -= dt;
            if (bot.fireTimer <= 0) {
              bot.fireTimer = 1.5 + Math.random() * 1.4;
              const dir = toPlayer.clone().normalize();
              dir.x += (Math.random() - 0.5) * 0.08;
              dir.y += (Math.random() - 0.5) * 0.05;
              dir.z += (Math.random() - 0.5) * 0.08;
              const origin = bot.pos.clone().add(new THREE.Vector3(0, 1.75, 0));
              fireProjectile(origin, dir, bot, bot.color, 52, 8);
              sound.playBotShoot();
            }
          } else {
            bot.mesh.rotation.y = Math.atan2(bot.moveDir.x, bot.moveDir.z);
          }
        });

        // Projectiles
        for (let i = projectiles.length - 1; i >= 0; i--) {
          const p = projectiles[i];
          p.life -= dt;
          p.pos.addScaledVector(p.vel, dt);

          let hit = false;
          for (const box of colliders) {
            if (
              p.pos.x >= box.minX && p.pos.x <= box.maxX &&
              p.pos.z >= box.minZ && p.pos.z <= box.maxZ &&
              p.pos.y <= box.height
            ) {
              hit = true;
              spawnBurst(p.pos, p.color, 6, 5);
              break;
            }
          }

          if (!hit && p.owner === 'player') {
            for (const bot of bots) {
              if (!bot.alive) continue;
              const center = bot.pos.clone().add(new THREE.Vector3(0, 1.55, 0));
              if (p.pos.distanceTo(center) < 1.25) {
                hit = true;
                bot.hp -= p.damage;
                updateBotHealthBar(bot);
                spawnBurst(p.pos, p.color, 9, 7.5);
                sound.playHit();
                crosshairEl.classList.add('hit');
                setTimeout(() => crosshairEl.classList.remove('hit'), 110);
                if (bot.hp <= 0) {
                  eliminateBot(bot, true);
                }
                break;
              }
            }
          }

          if (!hit && p.owner !== 'player') {
            if (p.pos.distanceTo(player.pos) < 1.05) {
              hit = true;
              damagePlayer(p.damage, `Eliminated by ${p.owner.name}!`);
            }
          }

          if (hit || p.life <= 0 || p.pos.y < 0) {
            scene.remove(p.mesh);
            projectiles.splice(i, 1);
          }
        }

        // Particles
        for (let i = particles.length - 1; i >= 0; i--) {
          const pt = particles[i];
          pt.life -= dt;
          pt.vel.y -= 16 * dt;
          pt.mesh.position.addScaledVector(pt.vel, dt);
          pt.mesh.scale.setScalar(Math.max(0.01, pt.life * 1.6));
          if (pt.life <= 0) {
            scene.remove(pt.mesh);
            particles.splice(i, 1);
          }
        }

        drawRadarAndCompass();
      }

      function animate(now) {
        requestAnimationFrame(animate);
        const dt = Math.min(0.05, (now - lastTime) / 1000);
        lastTime = now;
        update(dt);
        renderer.render(scene, camera);
      }

      window.onload = function () {
        spawnBots();
        spawnPickups();
        updateWeaponHUD();
        requestAnimationFrame(animate);
      };
    })();
  </script>
</body>
</html>
