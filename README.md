<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<title>Dual-Joystick IPA Chord Writer v4 (US English)</title>
<style>
  :root, [data-theme="midnight"] {
    --bg: #0f172a;
    --panel: #1e293b;
    --surface: #0f172a;
    --input-bg: #0b1120;
    --border: #334155;
    --text: #f8fafc;
    --muted: #94a3b8;
    --accent: #38bdf8;
    --accent-2: #818cf8;
    --action-accent: #34d399;
    --btn-primary: #0369a1;
    --chip-best: #312e81;
    --chip-text: #e0e7ff;
    --ipa-text: #bae6fd;
    --key-active: #0284c7;
    --stick-grad: radial-gradient(circle at 50% 50%, #162238 0%, #090e1a 75%);
    --cap-grad: radial-gradient(circle at 35% 30%, #334155, #0f172a 75%);
    --cap-held: radial-gradient(circle at 35% 30%, #38bdf8, #0369a1 80%);
    --pod-bg: rgba(15, 23, 42, 0.65);
  }
  [data-theme="paper"] {
    --bg: #e2e0d8;
    --panel: #f4f3ef;
    --surface: #e8e6df;
    --input-bg: #ffffff;
    --border: #b8b5aa;
    --text: #1c1b18;
    --muted: #57534e;
    --accent: #0f766e;
    --accent-2: #4338ca;
    --action-accent: #15803d;
    --btn-primary: #ccfbf1;
    --chip-best: #ddd6fe;
    --chip-text: #1e1b4b;
    --ipa-text: #0f766e;
    --key-active: #0d9488;
    --stick-grad: radial-gradient(circle at 50% 50%, #ffffff 0%, #dcdad1 80%);
    --cap-grad: radial-gradient(circle at 35% 30%, #f5f5f4, #d6d3d1 80%);
    --cap-held: radial-gradient(circle at 35% 30%, #14b8a6, #0f766e 80%);
    --pod-bg: rgba(232, 230, 223, 0.85);
  }
  [data-theme="amber"] {
    --bg: #0c0904;
    --panel: #1a1308;
    --surface: #120d05;
    --input-bg: #080602;
    --border: #4d3814;
    --text: #fde68a;
    --muted: #b48a3e;
    --accent: #f59e0b;
    --accent-2: #fb923c;
    --action-accent: #84cc16;
    --btn-primary: #78350f;
    --chip-best: #451a03;
    --chip-text: #fef3c7;
    --ipa-text: #fcd34d;
    --key-active: #d97706;
    --stick-grad: radial-gradient(circle at 50% 50%, #24190a 0%, #0a0702 80%);
    --cap-grad: radial-gradient(circle at 35% 30%, #453012, #171005 80%);
    --cap-held: radial-gradient(circle at 35% 30%, #fbbf24, #b45309 80%);
    --pod-bg: rgba(20, 14, 6, 0.78);
  }
  [data-theme="forest"] {
    --bg: #07130d;
    --panel: #0f2419;
    --surface: #091911;
    --input-bg: #050e09;
    --border: #1e4632;
    --text: #ecfdf5;
    --muted: #6ee7b7;
    --accent: #34d399;
    --accent-2: #38bdf8;
    --action-accent: #a3e635;
    --btn-primary: #065f46;
    --chip-best: #064e3b;
    --chip-text: #d1fae5;
    --ipa-text: #6ee7b7;
    --key-active: #059669;
    --stick-grad: radial-gradient(circle at 50% 50%, #143323 0%, #06100b 80%);
    --cap-grad: radial-gradient(circle at 35% 30%, #1e4d36, #0a1c13 80%);
    --cap-held: radial-gradient(circle at 35% 30%, #34d399, #047857 80%);
    --pod-bg: rgba(9, 25, 17, 0.75);
  }
  [data-theme="contrast"] {
    --bg: #000000;
    --panel: #0a0a0a;
    --surface: #000000;
    --input-bg: #000000;
    --border: #ffffff;
    --text: #ffffff;
    --muted: #d4d4d4;
    --accent: #facc15;
    --accent-2: #22d3ee;
    --action-accent: #4ade80;
    --btn-primary: #3f3f46;
    --chip-best: #1e3a8a;
    --chip-text: #ffffff;
    --ipa-text: #fde047;
    --key-active: #ca8a04;
    --stick-grad: radial-gradient(circle at 50% 50%, #18181b 0%, #000000 80%);
    --cap-grad: radial-gradient(circle at 35% 30%, #3f3f46, #09090b 80%);
    --cap-held: radial-gradient(circle at 35% 30%, #facc15, #a16207 80%);
    --pod-bg: rgba(10, 10, 10, 0.9);
  }

  * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
  html, body {
    margin: 0; padding: 0; height: 100%; width: 100%;
    background: var(--bg); color: var(--text);
    font-family: system-ui, -apple-system, sans-serif;
    overflow: hidden;
  }
  #app {
    display: flex; flex-direction: column; height: 100dvh; max-width: 1280px;
    margin: 0 auto; padding: 8px; gap: 6px;
    background: var(--bg);
    transition: background 0.15s, color 0.15s;
  }

  /* Forced 90-degree rotation mode for stubborn devices */
  body.rot-90 #app {
    position: fixed;
    top: 0; left: 0;
    width: 100dvh !important;
    height: 100dvw !important;
    max-width: none !important;
    margin: 0 !important;
    transform-origin: top left;
    transform: rotate(90deg) translateY(-100dvw);
    z-index: 10;
  }

  .bar {
    display: flex; flex-wrap: wrap; align-items: center; gap: 5px;
    background: var(--panel); border: 1px solid var(--border);
    border-radius: 10px; padding: 5px 8px; flex-shrink: 0;
  }
  .bar b { color: var(--accent); font-size: 13.5px; margin-right: 2px; }
  button, select {
    background: var(--surface); color: var(--text); border: 1px solid var(--border);
    border-radius: 7px; padding: 4px 8px; font-size: 12px; cursor: pointer;
  }
  button:hover, select:hover { border-color: var(--accent); }
  button.primary { background: var(--btn-primary); border-color: var(--accent); font-weight: 600; }
  button.active-toggle { background: var(--btn-primary); border-color: var(--accent); font-weight: 700; box-shadow: 0 0 0 1px var(--accent); }
  .pill {
    font-size: 11.5px; color: var(--muted); background: var(--surface);
    padding: 3px 7px; border-radius: 999px; border: 1px solid var(--border);
    display: inline-flex; align-items: center; gap: 4px;
  }

  /* Timed Practice Panel */
  #practiceBar {
    display: none; flex-direction: column; gap: 6px;
    background: var(--panel); border: 1.5px solid var(--accent);
    border-radius: 10px; padding: 7px 10px; flex-shrink: 0;
  }
  #practiceBar.open { display: flex; }
  .prac-top {
    display: flex; flex-wrap: wrap; justify-content: space-between; align-items: center; gap: 6px;
  }
  .prac-stats { display: flex; flex-wrap: wrap; align-items: center; gap: 6px; }
  .prac-stat {
    font-size: 12px; font-weight: 700; color: var(--text); background: var(--surface);
    border: 1px solid var(--border); padding: 3px 8px; border-radius: 7px;
  }
  .prac-stat span { color: var(--accent); }
  .prac-prompt {
    display: flex; flex-wrap: wrap; align-items: center; gap: 8px;
    background: var(--input-bg); border: 1px solid var(--border);
    border-radius: 8px; padding: 6px 10px; font-size: 15px; line-height: 1.45;
  }
  .prac-word { padding: 1px 4px; border-radius: 5px; transition: background 0.1s; }
  .prac-word.done { color: var(--action-accent); opacity: 0.85; }
  .prac-word.curr {
    background: var(--btn-primary); color: var(--text);
    border: 1px solid var(--accent); font-weight: 700;
  }
  .prac-hint {
    font-size: 12px; color: var(--muted); display: flex; flex-wrap: wrap; align-items: center; gap: 6px;
  }
  .prac-hint code {
    background: var(--surface); color: var(--ipa-text); border: 1px solid var(--border);
    padding: 2px 6px; border-radius: 5px; font-family: inherit; font-size: 12px;
  }

  #workspace {
    display: grid; grid-template-columns: 1fr 1fr; gap: 8px;
    flex: 1; min-height: 0;
  }
  .pane {
    display: flex; flex-direction: column; background: var(--panel);
    border: 1px solid var(--border); border-radius: 10px; padding: 7px; min-height: 0;
  }
  .pane-hdr {
    display: flex; justify-content: space-between; align-items: center; gap: 6px;
    font-size: 11px; color: var(--muted); margin-bottom: 4px; font-weight: 600;
  }
  textarea {
    flex: 1; width: 100%; resize: none; background: var(--input-bg); color: var(--text);
    border: 1px solid var(--border); border-radius: 8px; padding: 7px;
    font-size: 16.5px; line-height: 1.4; outline: none; min-height: 0;
  }
  #ipaBox { font-family: "Segoe UI", "DejaVu Sans", system-ui, sans-serif; color: var(--ipa-text); }
  #engBox { font-family: Georgia, serif; color: var(--text); }

  #suggStrip {
    display: flex; align-items: center; gap: 6px; overflow-x: auto;
    background: var(--panel); border: 1px solid var(--border);
    border-radius: 9px; padding: 4px 8px; min-height: 34px; flex-shrink: 0;
  }
  .chip {
    background: var(--surface); border: 1px solid var(--accent-2); color: var(--chip-text);
    border-radius: 7px; padding: 3px 9px; font-size: 13px; white-space: nowrap;
    cursor: pointer; display: inline-flex; align-items: center; gap: 5px;
  }
  .chip small { color: var(--muted); font-size: 11px; }
  .chip.best { background: var(--chip-best); border-color: var(--accent); font-weight: 700; }

  /* Bottom dock: Side-by-Side Dual Joysticks + Chord Legend */
  #bottomDock {
    display: grid;
    grid-template-columns: minmax(380px, 1.45fr) minmax(240px, 1fr);
    gap: 8px; flex-shrink: 0; height: 240px;
  }
  #stickDeck {
    display: grid; grid-template-columns: 1fr 1fr; gap: 10px;
    background: var(--panel); border: 1px solid var(--border);
    border-radius: 12px; padding: 8px; user-select: none; touch-action: none;
    min-height: 0;
  }
  .stick-pod {
    display: flex; flex-direction: column; align-items: center; justify-content: space-between;
    background: var(--pod-bg); border: 1px solid var(--border);
    border-radius: 10px; padding: 6px 8px; min-height: 0; gap: 4px;
  }
  .stick-hdr {
    width: 100%; display: flex; justify-content: space-between; align-items: center;
    font-size: 10.5px; font-weight: 700; letter-spacing: 0.04em; color: var(--muted);
  }
  .stick-arena {
    position: relative;
    width: 154px; height: 154px;
    max-width: 100%; aspect-ratio: 1 / 1;
    border-radius: 50%;
    background: var(--stick-grad);
    border: 2px solid var(--border);
    box-shadow: inset 0 0 18px rgba(0,0,0,0.45);
    display: flex; align-items: center; justify-content: center;
    flex-shrink: 0;
  }
  .dir-badge {
    position: absolute;
    display: flex; flex-direction: column; align-items: center; justify-content: center;
    pointer-events: auto; cursor: pointer;
    padding: 2px 5px; border-radius: 8px;
    transition: transform 0.06s, background 0.08s;
    z-index: 2;
  }
  .dir-badge .num { font-size: 9.5px; color: var(--muted); font-weight: 700; line-height: 1; }
  .dir-badge .sym { font-size: 17px; font-weight: 800; color: var(--accent); line-height: 1.05; }
  .dir-badge .hint { font-size: 9px; color: var(--muted); line-height: 1; }
  .dir-badge.held {
    background: var(--key-active);
    box-shadow: 0 0 12px rgba(56, 189, 248, 0.55);
    transform: scale(1.08);
  }
  .dir-badge.held .sym, .dir-badge.held .num, .dir-badge.held .hint { color: #fff; }

  .dir-n { top: 4px; left: 50%; transform: translateX(-50%); }
  .dir-n.held { transform: translateX(-50%) scale(1.08); }
  .dir-s { bottom: 4px; left: 50%; transform: translateX(-50%); }
  .dir-s.held { transform: translateX(-50%) scale(1.08); }
  .dir-w { left: 6px; top: 50%; transform: translateY(-50%); }
  .dir-w.held { transform: translateY(-50%) scale(1.08); }
  .dir-e { right: 6px; top: 50%; transform: translateY(-50%); }
  .dir-e.held { transform: translateY(-50%) scale(1.08); }

  .thumb-cap {
    position: relative;
    width: 58px; height: 58px;
    border-radius: 50%;
    background: var(--cap-grad);
    border: 2.5px solid var(--border);
    box-shadow: 0 5px 14px rgba(0,0,0,0.6), inset 0 2px 4px rgba(255,255,255,0.12);
    display: flex; flex-direction: column; align-items: center; justify-content: center;
    z-index: 4; cursor: grab;
    transition: transform 0.05s ease-out, border-color 0.08s, background 0.08s;
  }
  .thumb-cap .num { font-size: 9.5px; color: var(--muted); font-weight: 700; line-height: 1; }
  .thumb-cap .sym { font-size: 18px; font-weight: 800; color: var(--accent); line-height: 1.05; }
  .thumb-cap .hint { font-size: 9px; color: var(--muted); line-height: 1; }
  .thumb-cap.held {
    background: var(--cap-held);
    border-color: var(--text);
    box-shadow: 0 0 16px rgba(56, 189, 248, 0.65);
  }
  .thumb-cap.held .sym, .thumb-cap.held .num, .thumb-cap.held .hint { color: #fff; }

  .stick-actions {
    width: 100%; display: grid; grid-template-columns: 1fr 1fr; gap: 5px; flex-shrink: 0;
  }
  .stick-actions button {
    padding: 4px 4px; font-size: 11px; font-weight: 600;
  }

  #chordLegend {
    background: var(--panel); border: 1px solid var(--border);
    border-radius: 10px; padding: 8px; overflow-y: auto; font-size: 12px; min-height: 0;
  }
  .leg-tabs { display: flex; gap: 4px; margin-bottom: 6px; flex-wrap: wrap; }
  .leg-tab { padding: 3px 7px; font-size: 11px; border-radius: 6px; }
  .leg-tab.active { background: var(--btn-primary); border-color: var(--accent); font-weight: 600; }
  .leg-grid {
    display: grid; grid-template-columns: repeat(auto-fill, minmax(115px, 1fr)); gap: 4px;
  }
  .leg-item {
    background: var(--surface); border: 1px solid var(--border); border-radius: 6px;
    padding: 3px 6px; display: flex; justify-content: space-between; align-items: center;
    cursor: pointer; gap: 4px;
  }
  .leg-item:hover { border-color: var(--accent); }
  .leg-item b { color: var(--accent); font-size: 13px; }
  .leg-item span { color: var(--muted); font-size: 10.5px; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }

  /* Portrait / Narrow Screen (ignored when forced 90-deg landscape rotation is active) */
  @media (max-width: 780px), (orientation: portrait) and (max-width: 900px) {
    body:not(.rot-90) #workspace {
      grid-template-columns: 1fr;
      grid-template-rows: 0.72fr 1fr;
      gap: 5px;
    }
    body:not(.rot-90) textarea { font-size: 15px; padding: 6px; }
    body:not(.rot-90) #bottomDock {
      grid-template-columns: 1fr;
      height: auto;
      gap: 5px;
    }
    body:not(.rot-90) #stickDeck {
      grid-template-columns: 1fr 1fr;
      gap: 6px;
      padding: 6px;
    }
    body:not(.rot-90) .stick-pod { padding: 5px; }
    body:not(.rot-90) .stick-arena { width: 142px; height: 142px; }
    body:not(.rot-90) .thumb-cap { width: 52px; height: 52px; }
    body:not(.rot-90) #chordLegend { display: none; }
    body:not(.rot-90) #chordLegend.open {
      display: flex; flex-direction: column;
      position: fixed; inset: 10px; z-index: 50; height: auto;
      box-shadow: 0 12px 40px rgba(0,0,0,0.85);
    }
  }

  /* Compact Landscape Phone / Tablet */
  @media (max-height: 540px) and (orientation: landscape) {
    #app { padding: 4px 6px; gap: 4px; }
    .bar { padding: 3px 6px; }
    #workspace { gap: 5px; }
    textarea { font-size: 14px; padding: 4px 6px; }
    #suggStrip { min-height: 28px; padding: 2px 6px; }
    #bottomDock { height: 180px; gap: 6px; }
    .stick-arena { width: 118px; height: 118px; }
    .thumb-cap { width: 44px; height: 44px; }
    .dir-badge .hint, .thumb-cap .hint { display: none; }
    .stick-actions button { padding: 3px 4px; font-size: 10.5px; }
  }

  /* Compact layout when rotated 90° on narrow portrait screen */
  body.rot-90 #app { padding: 4px 6px; gap: 4px; }
  body.rot-90 .bar { padding: 3px 6px; }
  body.rot-90 #bottomDock { height: 185px; grid-template-columns: 1.45fr 1fr; }
  body.rot-90 .stick-arena { width: 120px; height: 120px; }
  body.rot-90 .thumb-cap { width: 45px; height: 45px; }
  body.rot-90 .dir-badge .hint, body.rot-90 .thumb-cap .hint { display: none; }
  body.rot-90 #chordLegend.open {
    display: flex; flex-direction: column;
    position: absolute; inset: 8px; z-index: 50; height: auto;
  }

  dialog {
    background: var(--panel); color: var(--text); border: 1px solid var(--accent);
    border-radius: 12px; max-width: 560px; width: 92vw; padding: 14px;
  }
  dialog::backdrop { background: rgba(0,0,0,0.72); }
  .row { display: flex; gap: 6px; flex-wrap: wrap; align-items: center; }
  #stickDeck.float .dir-badge { pointer-events: none; }

  /* Landscape: sticks in the lower corners, chord dictionary between them */
  body.land #app { max-width: none; padding: 4px max(6px, env(safe-area-inset-right)) max(4px, env(safe-area-inset-bottom)) max(6px, env(safe-area-inset-left)); gap: 4px; }
  body.land .bar { flex-wrap: nowrap; overflow-x: auto; padding: 3px 6px; }
  body.land .bar > * { flex-shrink: 0; white-space: nowrap; }
  body.land #workspace { grid-template-columns: 1fr 1fr; grid-template-rows: minmax(0, 1fr); gap: 5px; }
  body.land #suggStrip { min-height: 28px; padding: 2px 6px; }
  body.land #suggStrip > * { flex-shrink: 0; }
  body.land #bottomDock {
    display: grid; grid-template-columns: minmax(165px, 27%) minmax(0, 1fr) minmax(165px, 27%);
    grid-template-rows: minmax(0, 1fr); gap: 6px; height: clamp(190px, 57%, 320px);
  }
  body.land #stickDeck { display: contents; }
  body.land .stick-pod { container-type: size; grid-row: 1; justify-content: flex-end; padding: 4px; gap: 3px; touch-action: none; user-select: none; -webkit-user-select: none; }
  body.land #leftPod { grid-column: 1; }
  body.land #chordLegend { grid-column: 2; grid-row: 1; padding: 6px; }
  body.land #chordLegend:not(.open) { display: block; }
  body.land #rightPod { grid-column: 3; }
  body.land .stick-hdr { margin-bottom: auto; }
  body.land #bottomDock .stick-arena { width: min(100cqw, calc(100cqh - 48px), 190px); height: auto; }
  body.land #bottomDock .thumb-cap { width: 46px; height: 46px; }
  body.land .dir-badge .hint, body.land .thumb-cap .hint { display: none; }
  body.land #practiceBar.open { max-height: 34%; overflow-y: auto; padding: 4px 8px; }
  body.land #practiceBar.open ~ #workspace { display: none; }
  body.land.short #workspace .pane-hdr { display: none; }
  body.land.short .pane { padding: 4px; }
</style>
</head>
<body data-theme="midnight">
<div id="app">
  <div class="bar">
    <b>Dual-Joystick IPA Chord v4</b>
    <span class="pill" id="chordPreview">Chord: —</span>
    <button id="btnPractice" class="primary" title="Open Timed Practice Mode drills">⏱ Practice</button>
    <select id="themeSel" title="Switch color theme">
      <option value="midnight">Theme: Midnight</option>
      <option value="paper">Theme: Daylight Paper</option>
      <option value="amber">Theme: Retro Amber</option>
      <option value="forest">Theme: Forest Green</option>
      <option value="contrast">Theme: High Contrast</option>
    </select>
    <button id="btnFull" title="Toggle forced full screen">⛶ Full Screen</button>
    <button id="btnRotate" title="Force 90° screen rotation for stubborn devices">↻ Rotate 90°</button>
    <label class="pill" style="cursor:pointer" title="Flick/tap one stick direction, then flick/tap the second within 420ms">
      <input type="checkbox" id="stickyMode"> Two-Flick
    </label>
    <label class="pill" title="How close together two inputs must be to count as one chord"><select id="winSel" style="padding:1px 3px"><option value="40">40ms</option><option value="60" selected>60ms</option><option value="90">90ms</option><option value="130">130ms</option></select></label>
    <label class="pill" title="Drag diagonally to press two adjacent directions at once"><input type="checkbox" id="diagOn" checked> Diags</label>
    <label class="pill" title="Touch anywhere in each half: the stick appears under your thumb"><input type="checkbox" id="floatOn" checked> Float</label>
    <label class="pill" title="Space completes a partly typed word to your most likely match"><input type="checkbox" id="smartOn" checked> SmartSpc</label>
    <button id="btnOpt" title="Reassign word chords by how often you use each word">Optimize</button>
    <button id="btnReset" title="Forget learned word usage">Reset</button>
    <span class="pill" id="speedPill">0 wpm · 0.0/s</span>
    <span class="pill" id="padPill">🎮 none</span>
    <button id="btnLegend">Chord Map</button>
    <button id="btnCustom">+ Word</button>
    <button id="btnClear">Clear</button>
    <button id="btnCopy">Copy</button>
  </div>

  <!-- Timed Practice Mode Panel -->
  <div id="practiceBar">
    <div class="prac-top">
      <div class="row">
        <b style="color:var(--accent);font-size:13px">⏱ TIMED PRACTICE</b>
        <select id="pracCat" title="Choose practice drill category">
          <option value="singles">Drill 1: Single Sounds (10)</option>
          <option value="pairs">Drill 2: Phoneme Pairs (30)</option>
          <option value="wordchords">Drill 3: Whole-Word Chords</option>
          <option value="sentences" selected>Drill 4: Everyday Sentences</option>
        </select>
        <select id="pracDur" title="Round duration">
          <option value="30">30 sec</option>
          <option value="60" selected>60 sec</option>
          <option value="120">2 min</option>
          <option value="0">Untimed</option>
        </select>
        <button id="pracStart" class="primary">▶ Start / Restart</button>
        <button id="pracSkip">Skip ⏭</button>
        <button id="pracClose">✕ Close</button>
      </div>
      <div class="prac-stats">
        <div class="prac-stat">Time: <span id="pracTime">60s</span></div>
        <div class="prac-stat">WPM: <span id="pracWpm">0</span></div>
        <div class="prac-stat">Hits: <span id="pracHits">0</span></div>
        <div class="prac-stat">Acc: <span id="pracAcc">100%</span></div>
        <div class="prac-stat">Best: <span id="pracBest">0</span></div>
      </div>
    </div>
    <div class="prac-prompt" id="pracPrompt">Click <b>Start</b> to begin a timed chord drill!</div>
    <div class="prac-hint" id="pracHint">Target guide will appear here during drills.</div>
  </div>

  <div id="workspace">
    <div class="pane">
      <div class="pane-hdr">
        <span>1. IPA STREAM (DUAL-STICK CHORDS)</span>
        <span id="curWordTag">Current IPA: —</span>
      </div>
      <textarea id="ipaBox" placeholder="Flick Left & Right sticks (or tap center L●/R●) together to chord phonemes, or use WASD+Q / IJKL+O / 1–0..." readonly></textarea>
    </div>
    <div class="pane">
      <div class="pane-hdr">
        <span>2. EVERYDAY US ENGLISH TRANSLATION</span>
        <span id="statusTag">Ready (v4: Practice + Themes + Fullscreen + 90° Rotate)</span>
      </div>
      <textarea id="engBox" placeholder="Translated everyday US English appears here automatically as you commit words..."></textarea>
    </div>
  </div>

  <div id="suggStrip">
    <span style="font-size:12px;color:var(--muted)">Tip:</span>
    <span style="font-size:12px;color:var(--muted)">Drag each thumb stick (<b>↑ ↓ ← →</b>) or tap the <b>center cap (L●/R●)</b>. Use <b>⏱ Practice</b> for timed speed drills, or <b>↻ Rotate 90°</b> + <b>⛶ Full Screen</b> on stubborn mobile screens.</span>
  </div>

  <div id="bottomDock">
    <div id="stickDeck">
      <div class="stick-pod" id="leftPod">
        <div class="stick-hdr"><span>LEFT STICK (L)</span><span id="leftState">—</span></div>
        <div class="stick-arena" id="leftArena"></div>
        <div class="stick-actions">
          <button id="actBksp">⌫ Del</button>
          <button id="actPeriod">. Period</button>
        </div>
      </div>
      <div class="stick-pod" id="rightPod">
        <div class="stick-hdr"><span>RIGHT STICK (R)</span><span id="rightState">—</span></div>
        <div class="stick-arena" id="rightArena"></div>
        <div class="stick-actions">
          <button id="actSpace" class="primary">␣ Space / Commit</button>
          <button id="actEnter">↵ Line</button>
        </div>
      </div>
    </div>

    <div id="chordLegend">
      <div class="pane-hdr" style="margin-bottom:4px">
        <span>CHORD REFERENCE — CLICK ANY TO INSERT</span>
        <button id="closeLegend" style="display:none">Close</button>
      </div>
      <div class="leg-tabs">
        <button class="leg-tab active" data-tab="all">All</button>
        <button class="leg-tab" data-tab="singles">Singles</button>
        <button class="leg-tab" data-tab="pairs">Phoneme Pairs</button>
        <button class="leg-tab" data-tab="actions">Actions</button>
        <button class="leg-tab" data-tab="words">Words</button>
      </div>
      <div class="leg-grid" id="legGrid"></div>
    </div>
  </div>
</div>

<dialog id="customDlg">
  <h3 style="margin:0 0 8px">Add Custom IPA → US English Word</h3>
  <p style="font-size:13px;color:var(--muted);margin:0 0 10px">
    Teach the translator new names, slang, or technical words. Use the current IPA word or type IPA symbols directly.
  </p>
  <div style="display:flex;flex-direction:column;gap:8px">
    <input id="custIpa" placeholder="IPA string (e.g. tʃæt or kɔrd)" style="padding:8px;border-radius:7px;border:1px solid var(--border);background:var(--input-bg);color:var(--text);font-size:16px">
    <input id="custEng" placeholder="US English spelling (e.g. chat or chord)" style="padding:8px;border-radius:7px;border:1px solid var(--border);background:var(--input-bg);color:var(--text);font-size:16px">
    <div class="row" style="justify-content:flex-end;margin-top:4px">
      <button id="custCancel">Cancel</button>
      <button id="custSave" class="primary">Save Mapping</button>
    </div>
  </div>
</dialog>

<script>
// 10-Input Dual Joystick Layout:
// Left Stick (1..5):  1 = L-Up (↑), 2 = L-Right (→), 3 = L-Down (↓), 4 = L-Left (←), 5 = L-Click (●)
// Right Stick (6..10): 6 = R-Up (↑), 7 = R-Right (→), 8 = R-Down (↓), 9 = R-Left (←), 10 = R-Click (●)
const STICK_DEFS = {
  left: [
    { id: 1, dir: "n", codeLbl: "L↑", sym: "ə", hint: "uh" },
    { id: 2, dir: "e", codeLbl: "L→", sym: "t", hint: "t" },
    { id: 3, dir: "s", codeLbl: "L↓", sym: "n", hint: "n" },
    { id: 4, dir: "w", codeLbl: "L←", sym: "s", hint: "s" },
    { id: 5, dir: "c", codeLbl: "L●", sym: "ɪ", hint: "ih" }
  ],
  right: [
    { id: 6,  dir: "n", codeLbl: "R↑", sym: "l", hint: "l" },
    { id: 7,  dir: "e", codeLbl: "R→", sym: "r", hint: "r" },
    { id: 8,  dir: "s", codeLbl: "R↓", sym: "d", hint: "d" },
    { id: 9,  dir: "w", codeLbl: "R←", sym: "ð", hint: "th" },
    { id: 10, dir: "c", codeLbl: "R●", sym: "␣", hint: "space" }
  ]
};

const ID_TO_STICK_LBL = {};
[...STICK_DEFS.left, ...STICK_DEFS.right].forEach(k => { ID_TO_STICK_LBL[k.id] = k.codeLbl; });

const CHORD_MAP = {
 "1": { ipa: "ə", ex: "about", fallback: "a", kind: "single" },
 "2": { ipa: "t", ex: "top", fallback: "t", kind: "single" },
 "3": { ipa: "n", ex: "no", fallback: "n", kind: "single" },
 "4": { ipa: "s", ex: "see", fallback: "s", kind: "single" },
 "5": { ipa: "ɪ", ex: "sit", fallback: "i", kind: "single" },
 "6": { ipa: "l", ex: "let", fallback: "l", kind: "single" },
 "7": { ipa: "r", ex: "red", fallback: "r", kind: "single" },
 "8": { ipa: "d", ex: "dog", fallback: "d", kind: "single" },
 "9": { ipa: "ð", ex: "this", fallback: "th", kind: "single" },
 "10": { action: "space", ex: "Space / Commit (R●)", kind: "single" },
 "1-2": { ipa: "p", ex: "pen", fallback: "p", kind: "pair" },
 "2-3": { ipa: "k", ex: "cat", fallback: "k", kind: "pair" },
 "1-4": { ipa: "f", ex: "fan", fallback: "f", kind: "pair" },
 "3-4": { ipa: "m", ex: "man", fallback: "m", kind: "pair" },
 "6-7": { ipa: "w", ex: "we", fallback: "w", kind: "pair" },
 "7-8": { ipa: "ʒ", ex: "vision", fallback: "zh", kind: "pair" },
 "8-9": { ipa: "u", ex: "food", fallback: "oo", kind: "pair" },
 "6-9": { ipa: "j", ex: "yes", fallback: "y", kind: "pair" },
 "1-6": { ipa: "ʌ", ex: "cup", fallback: "u", kind: "pair" },
 "1-7": { ipa: "h", ex: "hat", fallback: "h", kind: "pair" },
 "1-8": { ipa: "b", ex: "bat", fallback: "b", kind: "pair" },
 "1-9": { ipa: "ɝ", ex: "bird", fallback: "er", kind: "pair" },
 "2-6": { ipa: "aʊ", ex: "now", fallback: "ow", kind: "pair" },
 "2-7": { ipa: "oʊ", ex: "go", fallback: "oh", kind: "pair" },
 "2-8": { ipa: "æ", ex: "cat", fallback: "a", kind: "pair" },
 "2-9": { ipa: "eɪ", ex: "day", fallback: "ay", kind: "pair" },
 "3-6": { ipa: "ŋ", ex: "sing", fallback: "ng", kind: "pair" },
 "3-7": { ipa: "v", ex: "van", fallback: "v", kind: "pair" },
 "3-8": { ipa: "ɡ", ex: "go", fallback: "g", kind: "pair" },
 "3-9": { ipa: "ɔ", ex: "thought", fallback: "aw", kind: "pair" },
 "4-6": { ipa: "z", ex: "zoo", fallback: "z", kind: "pair" },
 "4-7": { ipa: "ʃ", ex: "she", fallback: "sh", kind: "pair" },
 "4-8": { ipa: "dʒ", ex: "jam", fallback: "j", kind: "pair" },
 "4-9": { ipa: "i", ex: "see", fallback: "ee", kind: "pair" },
 "5-6": { ipa: "ɛ", ex: "bed", fallback: "e", kind: "pair" },
 "5-7": { ipa: "ɚ", ex: "butter", fallback: "er", kind: "pair" },
 "5-8": { ipa: "ɑ", ex: "father", fallback: "ah", kind: "pair" },
 "5-9": { ipa: "ʊ", ex: "book", fallback: "oo", kind: "pair" },
 "3-10": { ipa: "aɪ", ex: "my", fallback: "eye", kind: "pair" },
 "4-10": { ipa: "θ", ex: "thin", fallback: "th", kind: "pair" },
 "1-10": { action: "comma", ex: "Comma + Space", kind: "action" },
 "2-10": { action: "period", ex: "Period + Space", kind: "action" },
 "5-10": { action: "bksp", ex: "Backspace (L● + R●)", kind: "action" },
 "9-10": { action: "enter", ex: "New Line (keyboard/pad)", kind: "action" },
 "7-10": { action: "qmark", ex: "Question + Spc (keyboard/pad)", kind: "action" }
};

function formatStickChord(code) {
  return code.split("-").map(n => ID_TO_STICK_LBL[+n] || n).join(" + ");
}

const IPA_TO_CHORD = {};
Object.entries(CHORD_MAP).forEach(([k, v]) => {
  if (v && v.ipa && !IPA_TO_CHORD[v.ipa]) IPA_TO_CHORD[v.ipa] = k;
});

const BASE_LEXICON = {
  "aɪ": ["I", "eye"], "ju": ["you"], "hi": ["he"], "ʃi": ["she"], "ɪt": ["it"],
  "wi": ["we"], "ðeɪ": ["they"], "mi": ["me"], "hɪm": ["him"], "hɝ": ["her"],
  "ʌs": ["us"], "ðɛm": ["them"], "maɪ": ["my"], "jɔr": ["your", "you're"],
  "hɪz": ["his"], "aʊr": ["our", "hour"], "ðɛr": ["their", "there", "they're"],
  "ðɪs": ["this"], "ðæt": ["that"], "ðiz": ["these"], "ðoʊz": ["those"],
  "hu": ["who"], "wɑt": ["what"], "wɛr": ["where"], "wɛn": ["when"],
  "waɪ": ["why"], "haʊ": ["how"], "wɪtʃ": ["which"], "ðə": ["the"],
  "ə": ["a", "uh"], "æn": ["an"], "ənd": ["and"], "bʌt": ["but"], "ɔr": ["or"],
  "soʊ": ["so"], "ɪf": ["if"], "bɪkɔz": ["because"], "æz": ["as"], "ʌv": ["of"],
  "ɪn": ["in"], "tu": ["to", "too", "two"], "fɔr": ["for", "four"], "wɪð": ["with"],
  "ɑn": ["on"], "æt": ["at"], "baɪ": ["by", "buy"], "frʌm": ["from"], "ʌp": ["up"],
  "əbaʊt": ["about"], "ɪntu": ["into"], "oʊvɚ": ["over"], "æftɚ": ["after"],
  "ʌndɚ": ["under"], "əɡɛn": ["again"], "hɪr": ["here", "hear"], "naʊ": ["now"],
  "ðɛn": ["then"], "dʒʌst": ["just"], "oʊnli": ["only"], "ɔlsoʊ": ["also"],
  "vɛri": ["very"], "mɔr": ["more"], "moʊst": ["most"], "sʌm": ["some"],
  "ɛni": ["any"], "noʊ": ["no", "know"], "nɑt": ["not"], "jɛs": ["yes"],
  "jɛt": ["yet"], "stɪl": ["still"], "wɛl": ["well"], "bi": ["be", "bee"],
  "æm": ["am"], "ɪz": ["is"], "ɑr": ["are"], "wʌz": ["was"], "wɝ": ["were"],
  "bɪn": ["been"], "hæv": ["have"], "hæz": ["has"], "hæd": ["had"], "du": ["do"],
  "dʌz": ["does"], "dɪd": ["did"], "wɪl": ["will"], "wʊd": ["would"], "kæn": ["can"],
  "kʊd": ["could"], "ʃʊd": ["should"], "meɪ": ["may"], "maɪt": ["might"],
  "mʌst": ["must"], "ɡoʊ": ["go"], "ɡoʊz": ["goes"], "wɛnt": ["went"],
  "ɡɔn": ["gone"], "kʌm": ["come"], "keɪm": ["came"], "si": ["see", "sea"],
  "sɔ": ["saw"], "sin": ["seen"], "lʊk": ["look"], "teɪk": ["take"],
  "tʊk": ["took"], "ɡɛt": ["get"], "ɡɑt": ["got"], "meɪk": ["make"],
  "meɪd": ["made"], "noʊz": ["knows", "nose"], "nu": ["new", "knew"],
  "θɪŋk": ["think"], "θɔt": ["thought"], "seɪ": ["say"], "sɛd": ["said"],
  "tɛl": ["tell"], "toʊld": ["told"], "æsk": ["ask"], "wɝk": ["work"],
  "wɑnt": ["want"], "nid": ["need"], "fil": ["feel"], "fɛlt": ["felt"],
  "traɪ": ["try"], "liv": ["leave", "live"], "kɔl": ["call"], "kip": ["keep"],
  "lɛt": ["let"], "bɪɡɪn": ["begin"], "sim": ["seem"], "hɛlp": ["help"],
  "tɔk": ["talk"], "tɝn": ["turn"], "stɑrt": ["start"], "ʃoʊ": ["show"],
  "hɝd": ["heard"], "pleɪ": ["play"], "rʌn": ["run"], "muv": ["move"],
  "laɪk": ["like"], "bɪliv": ["believe"], "hoʊld": ["hold"], "brɪŋ": ["bring"],
  "hæpən": ["happen"], "raɪt": ["write", "right"], "sɪt": ["sit"],
  "stænd": ["stand"], "luz": ["lose"], "peɪ": ["pay"], "mit": ["meet", "meat"],
  "lɝn": ["learn"], "tʃeɪndʒ": ["change"], "lid": ["lead"], "wɑtʃ": ["watch"],
  "fɑloʊ": ["follow"], "stɑp": ["stop"], "spik": ["speak"], "rid": ["read"],
  "rɛd": ["read", "red"], "spɛnd": ["spend"], "ɡroʊ": ["grow"], "oʊpən": ["open"],
  "wɔk": ["walk"], "wɪn": ["win"], "titʃ": ["teach"], "rɪmɛmbɚ": ["remember"],
  "lʌv": ["love"], "baɪt": ["bite"], "it": ["eat"], "eɪt": ["ate", "eight"],
  "drɪŋk": ["drink"], "slip": ["sleep"], "taɪm": ["time"], "jɪr": ["year"],
  "pipəl": ["people"], "weɪ": ["way"], "deɪ": ["day"], "mæn": ["man"],
  "mɛn": ["men"], "wʊmən": ["woman"], "wɪmɪn": ["women"], "tʃaɪld": ["child"],
  "tʃɪldrən": ["children"], "wɝld": ["world"], "laɪf": ["life"], "hænd": ["hand"],
  "pɑrt": ["part"], "pleɪs": ["place"], "keɪs": ["case"], "wik": ["week", "weak"],
  "sɪstəm": ["system"], "proʊɡræm": ["program"], "kwɛstʃən": ["question"],
  "nʌmbɚ": ["number"], "naɪt": ["night", "knight"], "pɔɪnt": ["point"],
  "hoʊm": ["home"], "wɔtɚ": ["water"], "rum": ["room"], "mʌðɚ": ["mother"],
  "fɑðɚ": ["father"], "mʌni": ["money"], "stɔri": ["story"], "fækt": ["fact"],
  "mʌnθ": ["month"], "lɑt": ["lot"], "stʌdi": ["study"], "bʊk": ["book"],
  "dʒɑb": ["job"], "wɝd": ["word"], "bɪznəs": ["business"], "ɪʃu": ["issue"],
  "saɪd": ["side"], "kaɪnd": ["kind"], "hɛd": ["head"], "haʊs": ["house"],
  "frɛnd": ["friend"], "aɪdiə": ["idea"], "bɑdi": ["body"], "fæmɪli": ["family"],
  "neɪm": ["name"], "ɡʊd": ["good"], "bæd": ["bad"], "ɡreɪt": ["great"],
  "smɔl": ["small"], "bɪɡ": ["big"], "lɑrdʒ": ["large"], "lɔŋ": ["long"],
  "ʃɔrt": ["short"], "haɪ": ["hi", "high"], "loʊ": ["low"], "oʊld": ["old"],
  "jʌŋ": ["young"], "fɝst": ["first"], "læst": ["last"], "nɛkst": ["next"],
  "ɝli": ["early"], "leɪt": ["late"], "hɑrd": ["hard"], "izi": ["easy"],
  "klɪr": ["clear"], "ʃʊr": ["sure"], "tru": ["true"], "fɔls": ["false"],
  "hæpi": ["happy"], "sæd": ["sad"], "fæst": ["fast"], "sloʊ": ["slow"],
  "hɑt": ["hot"], "koʊld": ["cold"], "wɔrm": ["warm"], "kul": ["cool"],
  "laɪt": ["light"], "dɑrk": ["dark"], "blæk": ["black"], "waɪt": ["white"],
  "blu": ["blue", "blew"], "ɡrin": ["green"], "jɛloʊ": ["yellow"],
  "wʌn": ["one", "won"], "θri": ["three"], "faɪv": ["five"], "sɪks": ["six"],
  "sɛvən": ["seven"], "naɪn": ["nine"], "tɛn": ["ten"], "hʌndrəd": ["hundred"],
  "θaʊzənd": ["thousand"], "həloʊ": ["hello"], "θæŋks": ["thanks"],
  "pliz": ["please"], "sɑri": ["sorry"], "oʊkeɪ": ["okay"], "kɔrd": ["chord", "cord"],
  "ki": ["key"], "kibɔrd": ["keyboard"], "saʊnd": ["sound"], "vɔɪs": ["voice"],
  "spitʃ": ["speech"], "læŋɡwɪdʒ": ["language"], "ɪŋɡlɪʃ": ["English"],
  "fʌn": ["fun"], "tɛst": ["test"], "məʃin": ["machine"], "kəmpjutɚ": ["computer"],
  "foʊn": ["phone"], "skrin": ["screen"], "tɛkst": ["text"], "bʌtən": ["button"],
  "fɪŋɡɚ": ["finger"], "θʌm": ["thumb"], "breɪn": ["brain"], "maɪnd": ["mind"],
  "hɑrt": ["heart"], "mjuzɪk": ["music"], "sɔŋ": ["song"], "peɪdʒ": ["page"],
  "tʃæptɚ": ["chapter"], "kæt": ["cat"], "dɔɡ": ["dog"], "bɝd": ["bird"],
  "fɪʃ": ["fish"], "tri": ["tree"], "sʌn": ["sun", "son"], "mun": ["moon"],
  "stɑr": ["star"], "skaɪ": ["sky"], "reɪn": ["rain"], "snoʊ": ["snow"],
  "wɪnd": ["wind"], "faɪɚ": ["fire"], "ɝθ": ["earth"], "fud": ["food"],
  "brɛd": ["bread"], "kɔfi": ["coffee"], "ti": ["tea"], "mɪlk": ["milk"],
  "æpəl": ["apple"], "kɑr": ["car"], "bʌs": ["bus"], "treɪn": ["train"],
  "pleɪn": ["plane", "plain"], "roʊd": ["road", "rode"], "strit": ["street"],
  "sɪti": ["city"], "taʊn": ["town"], "kʌntri": ["country"], "stɔr": ["store"],
  "skul": ["school"], "hɑspɪtəl": ["hospital"], "tʃɝtʃ": ["church"],
  "pɑrk": ["park"], "dɔr": ["door"], "wɪndoʊ": ["window"], "teɪbəl": ["table"],
  "tʃɛr": ["chair"], "bɛd": ["bed"], "klɑk": ["clock"], "pɛn": ["pen"],
  "peɪpɚ": ["paper"], "bæɡ": ["bag"], "bɑks": ["box"], "kʌp": ["cup"],
  "ɡlæs": ["glass"], "naɪf": ["knife"], "spun": ["spoon"], "fɔrk": ["fork"],
  "ʃɝt": ["shirt"], "ʃu": ["shoe"], "hæt": ["hat"], "koʊt": ["coat"]
};

let customLex = {};
try { customLex = JSON.parse(localStorage.getItem("ipa_stick_custom") || "{}"); } catch(e) {}
function saveCustom() {
  try { localStorage.setItem("ipa_stick_custom", JSON.stringify(customLex)); } catch(e) {}
}

let ipaTokens = [];
let currentWordPhonemes = [];
let heldKeys = new Set();
let stickyFirstKey = null;
let activeLegendTab = "all";

const ipaBox = document.getElementById("ipaBox");
const engBox = document.getElementById("engBox");
const suggStrip = document.getElementById("suggStrip");
const chordPreview = document.getElementById("chordPreview");
const curWordTag = document.getElementById("curWordTag");
const statusTag = document.getElementById("statusTag");
const leftState = document.getElementById("leftState");
const rightState = document.getElementById("rightState");

function normalizeChord(keysArr) {
  const uniq = Array.from(new Set(keysArr)).sort((a, b) => a - b);
  if (uniq.length === 1) return String(uniq[0]);
  if (uniq.length === 2) return `${uniq[0]}-${uniq[1]}`;
  if (uniq.length >= 3) return uniq.join("-");
  return "";
}

function score(w, prev) { const k = w.toLowerCase(); return (STATS.bi[prev + "|" + k] || 0) * 4 + (STATS.uni[k] || 0); }
function rankWords(list, prev) { return list.map((w, i) => [w, i]).sort((a, b) => score(b[0], prev) - score(a[0], prev) || a[1] - b[1]).map(x => x[0]); }
function getAllMatches(ipaStr, prev = ctxPrev) {
  if (!ipaStr) return [];
  const c = (customLex[ipaStr] || []).slice();
  const b = (BASE_LEXICON[ipaStr] || []).filter(w => !c.includes(w));
  return [...rankWords(c, prev), ...rankWords(b, prev)];
}

function phoneticFallback(ipaStr) {
  if (!ipaStr) return "";
  const syms = Object.values(CHORD_MAP)
    .filter(x => x && x.ipa)
    .map(x => x.ipa)
    .sort((a, b) => b.length - a.length);
  let out = "", i = 0;
  while (i < ipaStr.length) {
    let matched = false;
    for (const s of syms) {
      if (ipaStr.startsWith(s, i)) {
        const entry = CHORD_MAP[IPA_TO_CHORD[s]];
        out += entry ? entry.fallback : s;
        i += s.length;
        matched = true;
        break;
      }
    }
    if (!matched) { out += ipaStr[i]; i++; }
  }
  return out;
}

function translateWord(ipaStr, capitalize = false, prev = ctxPrev) {
  if (!ipaStr) return "";
  const matches = getAllMatches(ipaStr, prev);
  let word = matches.length ? matches[0] : `[${phoneticFallback(ipaStr)}]`;
  if (capitalize && word.length > 0) {
    if (word.startsWith("[")) word = "[" + word.charAt(1).toUpperCase() + word.slice(2);
    else word = word.charAt(0).toUpperCase() + word.slice(1);
  }
  return word;
}

function renderAll() {
  const curIpa = currentWordPhonemes.join("");
  curWordTag.textContent = "Current IPA: " + (curIpa || "—");

  let ipaDisplay = "";
  ipaTokens.forEach(tok => {
    if (tok.type === "word") ipaDisplay += tok.ipa;
    else ipaDisplay += tok.val;
  });
  ipaDisplay += curIpa;
  ipaBox.value = ipaDisplay;

  let engDisplay = "";
  let sentenceStart = true, prevW = "";
  ipaTokens.forEach(tok => {
    if (tok.type === "word") {
      const chosen = tok.chosen || translateWord(tok.ipa, sentenceStart, prevW);
      prevW = chosen.toLowerCase();
      engDisplay += sentenceStart ? (chosen.charAt(0).toUpperCase() + chosen.slice(1)) : chosen;
      sentenceStart = false;
    } else {
      engDisplay += tok.val;
      if (/[.!?\n]/.test(tok.val)) sentenceStart = true;
    }
  });
  if (curIpa) {
    engDisplay += translateWord(curIpa, sentenceStart, prevW);
  }
  engBox.value = engDisplay;

  ctxPrev = prevW;
  renderSuggestions(curIpa, sentenceStart);
}

function renderSuggestions(curIpa, sentenceStart) {
  suggStrip.innerHTML = '<span style="font-size:12px;color:var(--muted)">Suggestions:</span>';
  if (!curIpa) {
    const lastWordIdx = [...ipaTokens].map((t, i) => t.type === "word" ? i : -1).filter(i => i >= 0).pop();
    if (lastWordIdx !== undefined) {
      const lastTok = ipaTokens[lastWordIdx];
      const alts = getAllMatches(lastTok.ipa);
      if (alts.length > 1) {
        suggStrip.innerHTML += `<span style="font-size:12px;color:var(--muted)">Homophones for /${lastTok.ipa}/:</span>`;
        alts.forEach(w => {
          const btn = document.createElement("button");
          btn.className = "chip" + ((lastTok.chosen || alts[0]) === w ? " best" : "");
          btn.textContent = w;
          btn.onclick = () => { lastTok.chosen = w; noteWord(w, lastTok.ipa); renderAll(); };
          suggStrip.appendChild(btn);
        });
        return;
      }
    }
    suggStrip.innerHTML += '<span style="font-size:12px;color:var(--muted)">Flick Left & Right sticks (↑ ↓ ← →) or tap center caps (L● / R●)...</span>';
    return;
  }

  const exact = getAllMatches(curIpa);
  const allEntries = { ...BASE_LEXICON };
  Object.entries(customLex).forEach(([k, v]) => {
    allEntries[k] = [...v, ...(allEntries[k] || [])];
  });

  const prefixMatches = [];
  Object.entries(allEntries).forEach(([ipaKey, words]) => {
    if (ipaKey !== curIpa && ipaKey.startsWith(curIpa)) {
      words.forEach(w => {
        if (!exact.includes(w) && !prefixMatches.some(p => p.w === w)) {
          prefixMatches.push({ w, ipa: ipaKey });
        }
      });
    }
  });

  exact.forEach((w, idx) => {
    const btn = document.createElement("button");
    btn.className = "chip" + (idx === 0 ? " best" : "");
    btn.innerHTML = `${sentenceStart ? w.charAt(0).toUpperCase() + w.slice(1) : w} <small>/${curIpa}/</small>`;
    btn.onclick = () => commitWord(w);
    suggStrip.appendChild(btn);
  });

  prefixMatches.sort((a, b) => score(b.w, ctxPrev) - score(a.w, ctxPrev));
  prefixMatches.slice(0, 7).forEach(item => {
    const btn = document.createElement("button");
    btn.className = "chip";
    btn.innerHTML = `${sentenceStart ? item.w.charAt(0).toUpperCase() + item.w.slice(1) : item.w} <small>/${item.ipa}/</small>`;
    btn.onclick = () => {
      currentWordPhonemes = [item.ipa];
      commitWord(item.w);
    };
    suggStrip.appendChild(btn);
  });

  if (!exact.length && !prefixMatches.length) {
    const fb = phoneticFallback(curIpa);
    const btn = document.createElement("button");
    btn.className = "chip";
    btn.innerHTML = `[${fb}] <small>phonetic fallback · click "+ Word" to teach</small>`;
    btn.onclick = () => commitWord(`[${fb}]`);
    suggStrip.appendChild(btn);
  }
}

function triggerChordEntry(entry) {
  if (!entry) return;
  strokeLog.push(performance.now());
  if (entry.ipa) {
    if (typeof onPracticePhoneme === "function" && onPracticePhoneme(entry.ipa)) return;
    currentWordPhonemes.push(entry.ipa);
    renderAll();
  } else if (entry.action) {
    if (entry.action === "space") commitWord(null, " ");
    else if (entry.action === "bksp") backspace();
    else if (entry.action === "period") commitWord(null, ". ");
    else if (entry.action === "enter") commitWord(null, "\n");
    else if (entry.action === "comma") commitWord(null, ", ");
    else if (entry.action === "qmark") commitWord(null, "? ");
  }
}

function insertPhoneme(ipa) {
  if (typeof onPracticePhoneme === "function" && onPracticePhoneme(ipa)) return;
  currentWordPhonemes.push(ipa);
  renderAll();
}

function commitWord(explicitWord = null, trailing = " ") {
  const curIpa = currentWordPhonemes.join("");
  if (curIpa && !explicitWord && document.getElementById("smartOn").checked && !getAllMatches(curIpa, prevWordText()).length) {
    const cm = completions(curIpa); if (cm.length) explicitWord = cm[0].w;
  }
  if (curIpa) {
    const fw = explicitWord || translateWord(curIpa, false, prevWordText());
    noteWord(fw, curIpa);
    ipaTokens.push({ type: "word", ipa: curIpa, chosen: explicitWord });
    logChars(fw.length + 1);
    currentWordPhonemes = [];
    if (typeof onPracticeWordCommitted === "function") onPracticeWordCommitted(fw, curIpa);
  }
  if (trailing) {
    ipaTokens.push({ type: "sep", val: trailing });
  }
  renderAll();
}

function backspace() {
  if (currentWordPhonemes.length > 0) {
    currentWordPhonemes.pop();
    renderAll();
    return;
  }
  if (ipaTokens.length > 0) {
    const last = ipaTokens.pop();
    if (last.type === "word") {
      const syms = Object.values(CHORD_MAP)
        .filter(x => x && x.ipa)
        .map(x => x.ipa)
        .sort((a, b) => b.length - a.length);
      let s = last.ipa, i = 0;
      while (i < s.length) {
        let hit = false;
        for (const sym of syms) {
          if (s.startsWith(sym, i)) { currentWordPhonemes.push(sym); i += sym.length; hit = true; break; }
        }
        if (!hit) { currentWordPhonemes.push(s[i]); i++; }
      }
      if (currentWordPhonemes.length > 0) currentWordPhonemes.pop();
    }
    renderAll();
  }
}

// Press/Release helpers shared by touch joysticks & keyboard
let winMs = 60, pend = new Set(), winTimer = null;
const strokeLog = [], charLog = [];
const same = (x, y) => x.length === y.length && x.every(v => y.includes(v));
function vib() { try { navigator.vibrate && navigator.vibrate(5); } catch (e) {} }
function resolve(arr) {
  arr = [...new Set(arr)].sort((x, y) => x - y);
  if (!arr.length) return;
  if (arr.length >= 3 && WORD_MAP[arr.join("-")]) { insertWord(WORD_MAP[arr.join("-")]); vib(); return; }
  if (arr.length === 1) { const en = CHORD_MAP[String(arr[0])]; if (en) { triggerChordEntry(en); vib(); } return; }
  for (let i = 0; i < arr.length; i++) for (let j = i + 1; j < arr.length; j++) {
    const en = CHORD_MAP[arr[i] + "-" + arr[j]];
    if (en) { triggerChordEntry(en); vib(); resolve(arr.filter((_, k) => k !== i && k !== j)); return; }
  }
  arr.forEach(x => resolve([x]));
}
function fireNow() { clearTimeout(winTimer); winTimer = null; const a = [...pend]; pend.clear(); resolve(a); }
const stickOf = id => (id <= 5 ? 0 : 1);
function pressMany(ids, late) {
  ids.forEach(id => { heldKeys.add(id); pend.add(id); });
  updateVisuals();
  const a = [...pend];
  const early = !late && (a.length >= 3 || (a.length === 2 && stickOf(a[0]) !== stickOf(a[1])));
  if (early) fireNow(); else if (!winTimer) winTimer = setTimeout(fireNow, winMs);
}
function pressInput(id) {
  if (document.getElementById("stickyMode").checked) { handleStickyFlick(id); return; }
  if (heldKeys.has(id)) return;
  pressMany([id], true);
}
function releaseInput(id) { heldKeys.delete(id); updateVisuals(); }

// Map screen pointer delta into app-local delta when 90° forced rotation is active
function mapDelta(rawDx, rawDy) {
  if (document.body.classList.contains("rot-90")) {
    return { dx: rawDy, dy: -rawDx };
  }
  return { dx: rawDx, dy: rawDy };
}

// Build Interactive Analog-Style Virtual Joystick Pod
function buildJoystick(side, arenaId) {
  const arena = document.getElementById(arenaId);
  const items = STICK_DEFS[side];
  const byDir = {};
  items.forEach(it => { byDir[it.dir] = it; });

  ["n", "e", "s", "w"].forEach(dir => {
    const it = byDir[dir];
    const badge = document.createElement("div");
    badge.className = `dir-badge dir-${dir}`;
    badge.dataset.id = it.id;
    badge.innerHTML = `<span class="num">${it.codeLbl}</span><span class="sym">${it.sym}</span><span class="hint">${it.hint}</span>`;
    badge.addEventListener("pointerdown", e => {
      e.stopPropagation();
      e.preventDefault();
      badge.setPointerCapture(e.pointerId);
      pressInput(it.id);
    });
    const endBadge = e => {
      if (badge.hasPointerCapture && badge.hasPointerCapture(e.pointerId)) {
        badge.releasePointerCapture(e.pointerId);
      }
      releaseInput(it.id);
    };
    badge.addEventListener("pointerup", endBadge);
    badge.addEventListener("pointercancel", endBadge);
    arena.appendChild(badge);
  });

  const centerItem = byDir["c"];
  const cap = document.createElement("div");
  cap.className = "thumb-cap";
  cap.dataset.id = centerItem.id;
  cap.innerHTML = `<span class="num">${centerItem.codeLbl}</span><span class="sym">${centerItem.sym}</span><span class="hint">${centerItem.hint}</span>`;
  arena.appendChild(cap);

  let activePointer = null, originX = 0, originY = 0, curIds = [], armed = true, cand = null, settle = null, tapOK = false;
  const DEADZONE = 15, MAX_TRAVEL = 36, SETTLE = 22;
  function idsAt(dx, dy) {
    const dist = Math.hypot(dx, dy);
    if (dist < DEADZONE) return [];
    const ax = Math.abs(dx), ay = Math.abs(dy);
    const h = dx > 0 ? byDir.e.id : byDir.w.id, v = dy > 0 ? byDir.s.id : byDir.n.id;
    if (document.getElementById("diagOn").checked && dist >= DEADZONE + 8 && Math.min(ax, ay) > 0.55 * Math.max(ax, ay)) return [h, v];
    return ax > ay ? [h] : [v];
  }
  function clearHeld() { curIds.forEach(x => heldKeys.delete(x)); curIds = []; updateVisuals(); }
  function emit(ids) {
    armed = false; tapOK = false; cand = null;
    if (document.getElementById("stickyMode").checked) { ids.forEach(handleStickyFlick); curIds = ids.slice(); return; }
    curIds = ids.slice();
    pressMany(ids);
  }
  function onMove(ids) {
    if (!ids.length) { clearTimeout(settle); cand = null; if (curIds.length) clearHeld(); armed = true; return; }
    tapOK = false;
    if (!armed) return;
    if (cand && same(cand, ids)) return;
    cand = ids; clearTimeout(settle);
    settle = setTimeout(() => { if (cand && activePointer !== null) emit(cand); }, SETTLE);
  }

  const pod = arena.closest(".stick-pod");
  pod.addEventListener("pointerdown", e => {
    if (activePointer !== null || e.target.closest("button")) return;
    const fl = document.getElementById("floatOn").checked;
    if (!fl && !arena.contains(e.target)) return;
    e.preventDefault();
    pod.setPointerCapture(e.pointerId);
    activePointer = e.pointerId;
    arena.style.transform = "";
    const rect = arena.getBoundingClientRect(), pr = pod.getBoundingClientRect();
    const rot = document.body.classList.contains("rot-90");
    const r = (rot ? rect.height : rect.width) / 2;
    if (fl) {
      originX = e.clientX; originY = e.clientY;
      const cx = Math.min(Math.max(e.clientX, pr.left + r), pr.right - r);
      const cy = Math.min(Math.max(e.clientY, pr.top + r), pr.bottom - r);
      const off = mapDelta(cx - (rect.left + rect.width / 2), cy - (rect.top + rect.height / 2));
      arena.style.transform = `translate(${off.dx.toFixed(0)}px, ${off.dy.toFixed(0)}px)`;
    } else {
      originX = rect.left + rect.width / 2;
      originY = rect.top + rect.height / 2;
    }
    armed = true; cand = null; tapOK = true;
    handleStickMove(e.clientX, e.clientY);
  });

  function handleStickMove(cx, cy) {
    const { dx, dy } = mapDelta(cx - originX, cy - originY);
    const dist = Math.hypot(dx, dy);
    const clamped = Math.min(dist, MAX_TRAVEL), angle = Math.atan2(dy, dx);
    const tx = dist > 2 ? Math.cos(angle) * clamped : 0, ty = dist > 2 ? Math.sin(angle) * clamped : 0;
    cap.style.transform = `translate(${tx.toFixed(1)}px, ${ty.toFixed(1)}px)`;
    onMove(idsAt(dx, dy));
  }

  pod.addEventListener("pointermove", e => {
    if (e.pointerId !== activePointer) return;
    e.preventDefault();
    handleStickMove(e.clientX, e.clientY);
  });

  function endStick(e) {
    if (e.pointerId !== activePointer) return;
    if (pod.hasPointerCapture && pod.hasPointerCapture(e.pointerId)) pod.releasePointerCapture(e.pointerId);
    activePointer = null;
    cap.style.transform = "translate(0px, 0px)";
    arena.style.transform = "";
    clearTimeout(settle);
    if (armed && cand) emit(cand);
    else if (armed && tapOK) emit([centerItem.id]);
    clearHeld();
    cand = null; tapOK = false; armed = true;
  }

  pod.addEventListener("pointerup", endStick);
  pod.addEventListener("pointercancel", endStick);
}

buildJoystick("left", "leftArena");
buildJoystick("right", "rightArena");

let stickyTimer = null;
function handleStickyFlick(id) {
  clearTimeout(stickyTimer);
  if (stickyFirstKey === null) {
    stickyFirstKey = id;
    updateVisuals();
    stickyTimer = setTimeout(() => {
      if (stickyFirstKey !== null) {
        const entry = CHORD_MAP[String(stickyFirstKey)];
        if (entry) triggerChordEntry(entry);
        stickyFirstKey = null;
        updateVisuals();
      }
    }, 420);
  } else if (stickyFirstKey === id) {
    const entry = CHORD_MAP[String(id)];
    if (entry) triggerChordEntry(entry);
    stickyFirstKey = null;
    updateVisuals();
  } else {
    const code = normalizeChord([stickyFirstKey, id]);
    if (code && CHORD_MAP[code]) triggerChordEntry(CHORD_MAP[code]);
    stickyFirstKey = null;
    updateVisuals();
  }
}

function updateVisuals() {
  const activeSet = stickyFirstKey !== null ? new Set([stickyFirstKey]) : heldKeys;
  document.querySelectorAll("[data-id]").forEach(el => {
    el.classList.toggle("held", activeSet.has(+el.dataset.id));
  });

  const lActive = Array.from(activeSet).filter(n => n <= 5).map(n => ID_TO_STICK_LBL[n]);
  const rActive = Array.from(activeSet).filter(n => n > 5).map(n => ID_TO_STICK_LBL[n]);
  leftState.textContent = lActive.length ? lActive.join("+") : "—";
  rightState.textContent = rActive.length ? rActive.join("+") : "—";

  const code = normalizeChord(Array.from(activeSet));
  if (code && WORD_MAP[code]) {
    chordPreview.textContent = `${formatStickChord(code)}: "${WORD_MAP[code]}"`;
  } else if (code && CHORD_MAP[code]) {
    const m = CHORD_MAP[code];
    const disp = formatStickChord(code);
    chordPreview.textContent = m.ipa
      ? `${disp}: /${m.ipa}/ (${m.ex})`
      : `${disp}: [${m.ex}]`;
  } else {
    chordPreview.textContent = "Chord: —";
  }
}

// Physical Keyboard Support
const KEY_MAP = {
  "1": 1, "w": 1,
  "2": 2, "d": 2,
  "3": 3, "s": 3,
  "4": 4, "a": 4,
  "5": 5, "q": 5, "e": 5,
  "6": 6, "i": 6,
  "7": 7, "l": 7,
  "8": 8, "k": 8,
  "9": 9, "j": 9,
  "0": 10, "o": 10, "u": 10
};

const physHeld = new Set();
window.addEventListener("keydown", e => {
  if (document.getElementById("customDlg").open) return;
  if (document.activeElement === engBox) return;
  const k = e.key.toLowerCase();
  if (KEY_MAP[k] !== undefined) {
    e.preventDefault();
    const id = KEY_MAP[k];
    if (physHeld.has(id)) return;
    physHeld.add(id);
    pressInput(id);
  } else if (e.key === " ") {
    e.preventDefault();
    commitWord(null, " ");
  } else if (e.key === "Backspace") {
    e.preventDefault();
    backspace();
  } else if (e.key === "Enter") {
    e.preventDefault();
    commitWord(null, "\n");
  } else if (e.key === ".") {
    e.preventDefault();
    commitWord(null, ". ");
  }
});

window.addEventListener("keyup", e => {
  const k = e.key.toLowerCase();
  if (KEY_MAP[k] !== undefined) {
    const id = KEY_MAP[k];
    physHeld.delete(id);
    releaseInput(id);
  }
});

// Action buttons
document.getElementById("actBksp").onclick = backspace;
document.getElementById("actSpace").onclick = () => commitWord(null, " ");
document.getElementById("actPeriod").onclick = () => commitWord(null, ". ");
document.getElementById("actEnter").onclick = () => commitWord(null, "\n");

document.getElementById("btnClear").onclick = () => {
  ipaTokens = []; currentWordPhonemes = []; renderAll();
};
document.getElementById("btnCopy").onclick = () => {
  navigator.clipboard?.writeText(engBox.value);
  statusTag.textContent = "Copied US English to clipboard!";
  setTimeout(() => statusTag.textContent = "Ready (v4: Practice + Themes + Fullscreen + 90° Rotate)", 2000);
};

// Legend population & filter tabs
const legGrid = document.getElementById("legGrid");
function renderLegend() {
  legGrid.innerHTML = "";
  Object.entries(CHORD_MAP).forEach(([code, info]) => {
    if (!info || activeLegendTab === "words") return;
    if (activeLegendTab === "singles" && info.kind !== "single") return;
    if (activeLegendTab === "pairs" && info.kind !== "pair") return;
    if (activeLegendTab === "actions" && info.kind !== "action") return;

    const item = document.createElement("div");
    item.className = "leg-item";
    const dispCode = formatStickChord(code);
    if (info.ipa) {
      item.innerHTML = `<span>${dispCode}</span><b>/${info.ipa}/</b><span>${info.ex}</span>`;
      item.title = `${dispCode} → /${info.ipa}/ as in "${info.ex}" (Click to insert)`;
      item.onclick = () => insertPhoneme(info.ipa);
    } else {
      item.innerHTML = `<span>${dispCode}</span><b style="color:var(--action-accent);font-size:11.5px">${info.ex}</b>`;
      item.title = `Action chord ${dispCode}: ${info.ex} (Click to run)`;
      item.onclick = () => triggerChordEntry(info);
    }
    legGrid.appendChild(item);
  });
  if (activeLegendTab === "words") Object.entries(WORD_MAP).forEach(([code, w]) => {
    const item = document.createElement("div");
    item.className = "leg-item";
    item.innerHTML = `<span>${formatStickChord(code)}</span><b>${w}</b>`;
    item.title = `${formatStickChord(code)} → "${w}" + space (click to insert)`;
    item.onclick = () => insertWord(w);
    legGrid.appendChild(item);
  });
}

document.querySelectorAll(".leg-tab").forEach(tab => {
  tab.onclick = () => {
    document.querySelectorAll(".leg-tab").forEach(t => t.classList.remove("active"));
    tab.classList.add("active");
    activeLegendTab = tab.dataset.tab;
    renderLegend();
  };
});

const legendEl = document.getElementById("chordLegend");
const closeLegBtn = document.getElementById("closeLegend");
document.getElementById("btnLegend").onclick = () => {
  legendEl.classList.toggle("open");
  closeLegBtn.style.display = legendEl.classList.contains("open") ? "inline-block" : "none";
};
closeLegBtn.onclick = () => {
  legendEl.classList.remove("open");
  closeLegBtn.style.display = "none";
};

// Custom Word Modal
const dlg = document.getElementById("customDlg");
document.getElementById("btnCustom").onclick = () => {
  document.getElementById("custIpa").value = currentWordPhonemes.join("");
  document.getElementById("custEng").value = "";
  dlg.showModal();
};
document.getElementById("custCancel").onclick = () => dlg.close();
document.getElementById("custSave").onclick = () => {
  const ipa = document.getElementById("custIpa").value.trim();
  const eng = document.getElementById("custEng").value.trim();
  if (!ipa || !eng) return;
  if (!customLex[ipa]) customLex[ipa] = [];
  if (!customLex[ipa].includes(eng)) customLex[ipa].unshift(eng);
  saveCustom(); REV = null;
  dlg.close();
  statusTag.textContent = `Learned: /${ipa}/ → ${eng}`;
  renderAll();
};

// ---- v3: learning, word chords ----
let STATS = { uni: {}, bi: {}, ipa: {} }, ctxPrev = "", REV = null, stT = null;
try { const j = JSON.parse(localStorage.getItem("ipa_v3_stats") || "null"); if (j && j.uni) STATS = { uni: j.uni, bi: j.bi || {}, ipa: j.ipa || {} }; } catch (e) {}
function saveStats() { clearTimeout(stT); stT = setTimeout(() => { try { localStorage.setItem("ipa_v3_stats", JSON.stringify(STATS)); } catch (e) {} }, 800); }
function prevWordText() {
  for (let i = ipaTokens.length - 1; i >= 0; i--) {
    const t = ipaTokens[i];
    if (t.type === "word") return (t.chosen || translateWord(t.ipa, false, "")).toLowerCase();
    if (/[.!?\n]/.test(t.val)) return "";
  }
  return "";
}
function noteWord(w, ipa) {
  const k = String(w).toLowerCase();
  if (!k || !/^[a-z']+$/.test(k)) return;
  const p = prevWordText();
  STATS.uni[k] = (STATS.uni[k] || 0) + 1;
  if (p) STATS.bi[p + "|" + k] = (STATS.bi[p + "|" + k] || 0) + 1;
  if (ipa) STATS.ipa[k] = ipa;
  saveStats();
}
function completions(cur) {
  const out = [], seen = new Set(), pv = prevWordText();
  const add = (ipa, ws) => { if (ipa !== cur && ipa.startsWith(cur)) ws.forEach(w => { if (!seen.has(w)) { seen.add(w); out.push({ w, ipa }); } }); };
  Object.entries(customLex).forEach(([i, w]) => add(i, w));
  Object.entries(BASE_LEXICON).forEach(([i, w]) => add(i, w));
  return out.sort((a, b) => score(b.w, pv) - score(a.w, pv) || a.ipa.length - b.ipa.length);
}
function ipaOf(w) {
  if (!REV) { REV = {}; const add = (ipa, ws) => ws.forEach(x => { const k = x.toLowerCase(); if (!REV[k]) REV[k] = ipa; }); Object.entries(customLex).forEach(([i, ws]) => add(i, ws)); Object.entries(BASE_LEXICON).forEach(([i, ws]) => add(i, ws)); }
  const k = w.toLowerCase(); return REV[k] || STATS.ipa[k] || "";
}
function insertWord(w) {
  if (currentWordPhonemes.length) commitWord(null, " ");
  noteWord(w, ipaOf(w));
  ipaTokens.push({ type: "word", ipa: ipaOf(w), chosen: w });
  ipaTokens.push({ type: "sep", val: " " });
  strokeLog.push(performance.now()); logChars(w.length + 1);
  if (typeof onPracticeWordCommitted === "function") onPracticeWordCommitted(w, ipaOf(w));
  renderAll();
}
function wordSlots() {
  const LD = [[1, 2], [2, 3], [3, 4], [1, 4]], RD = [[6, 7], [7, 8], [8, 9], [6, 9]], o = [];
  LD.forEach(d => [6, 7, 8, 9].forEach(r => o.push([...d, r].join("-"))));
  RD.forEach(d => [1, 2, 3, 4].forEach(l => o.push([l, ...d].join("-"))));
  LD.forEach(d => o.push([...d, 10].join("-")));
  RD.forEach(d => o.push([5, ...d].join("-")));
  LD.forEach(a => RD.forEach(b => o.push([...a, ...b].join("-"))));
  return o;
}
const DEFAULT_ORDER = "the of and to a in is it you that he was for on are with as I his they be at have this from or had by but what all were we when your can there an which she do how their if up about out then them so some her him not no now just only very more most again also still well here why who where my me us our yes".split(" ");
function defaultWords() {
  const slots = wordSlots(), m = {}, used = new Set(); let i = 0;
  const put = w => { if (i < slots.length && !used.has(w.toLowerCase()) && ipaOf(w)) { used.add(w.toLowerCase()); m[slots[i++]] = w; } };
  DEFAULT_ORDER.forEach(put);
  Object.values(BASE_LEXICON).forEach(ws => put(ws[0]));
  return m;
}
let WORD_MAP = defaultWords();
try { const j = JSON.parse(localStorage.getItem("ipa_v3_words") || "null"); if (j && typeof j === "object" && Object.keys(j).length) WORD_MAP = j; } catch (e) {}
function saveWords() { try { localStorage.setItem("ipa_v3_words", JSON.stringify(WORD_MAP)); } catch (e) {} }
document.getElementById("btnOpt").onclick = () => {
  if (!confirm("Reassign the 56 word chords by how often YOU use each word? Your chord memory for words will change.")) return;
  const cand = new Map();
  DEFAULT_ORDER.forEach((w, i) => cand.set(w.toLowerCase(), { w, s: 200 - i }));
  Object.keys(STATS.uni).forEach(k => { if (!cand.has(k) && ipaOf(k)) cand.set(k, { w: k, s: 0 }); });
  cand.forEach((c, k) => { c.s += (STATS.uni[k] || 0) * 20; });
  const top = [...cand.values()].filter(c => ipaOf(c.w)).sort((a, b) => b.s - a.s).slice(0, 56), slots = wordSlots();
  WORD_MAP = {}; top.forEach((c, i) => { WORD_MAP[slots[i]] = c.w; });
  saveWords(); renderLegend(); statusTag.textContent = "Word chords re-ranked from your usage";
};
document.getElementById("btnReset").onclick = () => {
  if (!confirm("Forget all learned word usage and reset word chords to the defaults?")) return;
  STATS = { uni: {}, bi: {}, ipa: {} }; saveStats(); WORD_MAP = defaultWords(); saveWords(); renderLegend(); renderAll();
};
const deckEl = document.getElementById("stickDeck"), floatEl = document.getElementById("floatOn");
const syncFloat = () => deckEl.classList.toggle("float", floatEl.checked);
floatEl.onchange = syncFloat; syncFloat();

// ---- v2: speed meter, chord-window setting, gamepad ----
function logChars(n) { charLog.push([performance.now(), n]); }
setInterval(() => {
  const now = performance.now(), cut = now - 20000;
  while (strokeLog.length && strokeLog[0] < cut) strokeLog.shift();
  while (charLog.length && charLog[0][0] < cut) charLog.shift();
  const t0 = Math.min(strokeLog.length ? strokeLog[0] : now, charLog.length ? charLog[0][0] : now);
  const el = Math.max(5000, Math.min(20000, now - t0)) / 1000;
  const wpm = charLog.reduce((a, c) => a + c[1], 0) / 5 * (60 / el);
  const sps = strokeLog.filter(t => t > now - 5000).length / 5;
  document.getElementById("speedPill").textContent = Math.round(wpm) + " wpm · " + sps.toFixed(1) + "/s";
}, 500);
document.getElementById("winSel").onchange = e => { winMs = +e.target.value; try { localStorage.setItem("ipa_v2_win", winMs); } catch (_) {} };
try { const w = +localStorage.getItem("ipa_v2_win"); if (w) { winMs = w; document.getElementById("winSel").value = String(w); } } catch (_) {}

// Gamepad loop
const padPill = document.getElementById("padPill");
const padSide = [{ ids: [1, 2, 3, 4], c: 5, ax: [0, 1], b: 10 }, { ids: [6, 7, 8, 9], c: 10, ax: [2, 3], b: 11 }].map(o => ({ ...o, armed: true, cand: null, n: 0, cur: [], click: false }));
const padBtn = { 4: "bksp", 5: "space", 6: "period", 7: "comma", 12: "qmark", 13: "enter" }, padPrev = {};
function padLoop() {
  let pads = [];
  try { pads = navigator.getGamepads ? navigator.getGamepads() : []; }
  catch (e) { padPill.textContent = "🎮 blocked"; return; } // previews can forbid gamepads; stop polling
  const gp = [...pads].find(p => p && p.connected);
  if (gp) {
    padPill.textContent = "🎮 " + gp.id.slice(0, 16);
    padSide.forEach(s => {
      const x = gp.axes[s.ax[0]] || 0, y = gp.axes[s.ax[1]] || 0;
      let ids = [];
      if (Math.hypot(x, y) > 0.55) {
        const ax = Math.abs(x), ay = Math.abs(y), h = x > 0 ? s.ids[1] : s.ids[3], v = y > 0 ? s.ids[2] : s.ids[0];
        ids = (document.getElementById("diagOn").checked && Math.min(ax, ay) > 0.55 * Math.max(ax, ay)) ? [h, v] : (ax > ay ? [h] : [v]);
      }
      if (!ids.length) { s.armed = true; s.n = 0; s.cand = null; s.cur.forEach(i => heldKeys.delete(i)); s.cur = []; }
      else if (s.armed) {
        if (s.cand && same(s.cand, ids)) s.n++; else { s.cand = ids; s.n = 1; }
        if (s.n >= 2) { s.armed = false; s.cur = ids; pressMany(ids, true); }
      }
      const cb = !!(gp.buttons[s.b] && gp.buttons[s.b].pressed);
      if (cb && !s.click) pressMany([s.c], true);
      if (!cb && s.click) releaseInput(s.c);
      s.click = cb;
    });
    for (const b in padBtn) {
      const p = !!(gp.buttons[b] && gp.buttons[b].pressed);
      if (p && !padPrev[b]) { triggerChordEntry({ action: padBtn[b] }); vib(); }
      padPrev[b] = p;
    }
  } else padPill.textContent = "🎮 none";
  requestAnimationFrame(padLoop);
}
requestAnimationFrame(padLoop);

// =========================================================================
// v4 FEATURES:
// 1. Color Theme Switcher (persisted)
// 2. Forced Full Screen Mode (with Screen Orientation lock attempt & fallback)
// 3. Forced 90° App Rotation (CSS transform + touch coordinate remapping)
// 4. Timed Practice Mode (Singles, Pairs, Whole-Word Chords, Sentences)
// =========================================================================

// 1. Color Themes
const themeSel = document.getElementById("themeSel");
function applyTheme(t) {
  document.body.setAttribute("data-theme", t);
  themeSel.value = t;
  try { localStorage.setItem("ipa_v4_theme", t); } catch (e) {}
}
themeSel.onchange = e => applyTheme(e.target.value);
try {
  const savedTheme = localStorage.getItem("ipa_v4_theme");
  if (savedTheme) applyTheme(savedTheme);
} catch (e) {}

// 2. Forced Full Screen Mode
const btnFull = document.getElementById("btnFull");
function isFullscreenActive() {
  return !!(document.fullscreenElement || document.webkitFullscreenElement || document.msFullscreenElement);
}
function syncFullscreenBtn() {
  const active = isFullscreenActive();
  btnFull.classList.toggle("active-toggle", active);
  btnFull.textContent = active ? "⛶ Exit Full" : "⛶ Full Screen";
}
async function toggleFullscreen() {
  try {
    if (!isFullscreenActive()) {
      const el = document.documentElement;
      if (el.requestFullscreen) await el.requestFullscreen({ navigationUI: "hide" });
      else if (el.webkitRequestFullscreen) await el.webkitRequestFullscreen();
      else if (el.msRequestFullscreen) await el.msRequestFullscreen();
      // Attempt native landscape lock if supported by the device/browser
      if (screen.orientation && screen.orientation.lock) {
        try { await screen.orientation.lock("landscape"); } catch (_) {}
      }
    } else {
      if (document.exitFullscreen) await document.exitFullscreen();
      else if (document.webkitExitFullscreen) await document.webkitExitFullscreen();
      else if (document.msExitFullscreen) await document.msExitFullscreen();
      if (screen.orientation && screen.orientation.unlock) {
        try { screen.orientation.unlock(); } catch (_) {}
      }
    }
  } catch (err) {
    statusTag.textContent = "Fullscreen blocked by browser frame — try opening standalone or Rotate 90°";
  }
  syncFullscreenBtn();
}
btnFull.onclick = toggleFullscreen;
document.addEventListener("fullscreenchange", syncFullscreenBtn);
document.addEventListener("webkitfullscreenchange", syncFullscreenBtn);

// 3. Forced 90° App Rotation for Stubborn Devices
const btnRotate = document.getElementById("btnRotate");
function setForcedRotation(enabled) {
  document.body.classList.toggle("rot-90", enabled);
  btnRotate.classList.toggle("active-toggle", enabled);
  btnRotate.textContent = enabled ? "↻ Unrotate 0°" : "↻ Rotate 90°";
  try { localStorage.setItem("ipa_v4_rot90", enabled ? "1" : "0"); } catch (e) {}
}
btnRotate.onclick = () => {
  const next = !document.body.classList.contains("rot-90");
  setForcedRotation(next);
  statusTag.textContent = next
    ? "Forced 90° rotation active (touch coordinates remapped)"
    : "Returned to standard 0° orientation";
};
try {
  if (localStorage.getItem("ipa_v4_rot90") === "1") setForcedRotation(true);
} catch (e) {}

// 4. Timed Practice Mode
const practiceBar = document.getElementById("practiceBar");
const btnPractice = document.getElementById("btnPractice");
const pracCat = document.getElementById("pracCat");
const pracDur = document.getElementById("pracDur");
const pracPrompt = document.getElementById("pracPrompt");
const pracHint = document.getElementById("pracHint");
const pracTimeEl = document.getElementById("pracTime");
const pracWpmEl = document.getElementById("pracWpm");
const pracHitsEl = document.getElementById("pracHits");
const pracAccEl = document.getElementById("pracAcc");
const pracBestEl = document.getElementById("pracBest");

const PRACTICE_SENTENCES = [
  "the quick brown fox",
  "we can make a good plan",
  "she said you will come home soon",
  "this is my new chord keyboard",
  "they want to read a great book",
  "how do you feel about that idea",
  "I think we should go out now",
  "please tell me where to look",
  "our friend came by with coffee",
  "time will show what is true",
  "he took his dog to the park",
  "just write one word at a time"
];

let pracState = {
  active: false,
  cat: "sentences",
  dur: 60,
  rem: 60,
  timer: null,
  startTime: 0,
  hits: 0,
  misses: 0,
  chars: 0,
  items: [], // Array of { label, ipa, chord, type: 'phoneme'|'word' }
  idx: 0
};

function getBestKey() {
  return `ipa_v4_best_${pracCat.value}_${pracDur.value}`;
}
function loadPracBest() {
  try {
    pracBestEl.textContent = localStorage.getItem(getBestKey()) || "0";
  } catch (e) { pracBestEl.textContent = "0"; }
}
function savePracBest(val) {
  try {
    const prev = +(localStorage.getItem(getBestKey()) || "0");
    if (val > prev) {
      localStorage.setItem(getBestKey(), String(val));
      pracBestEl.textContent = String(val);
    }
  } catch (e) {}
}

function segmentIpa(ipaStr) {
  const syms = Object.values(CHORD_MAP)
    .filter(x => x && x.ipa)
    .map(x => x.ipa)
    .sort((a, b) => b.length - a.length);
  const out = [];
  let i = 0;
  while (i < ipaStr.length) {
    let hit = false;
    for (const s of syms) {
      if (ipaStr.startsWith(s, i)) { out.push(s); i += s.length; hit = true; break; }
    }
    if (!hit) { out.push(ipaStr[i]); i++; }
  }
  return out;
}

function spellIpaChords(ipaStr) {
  return segmentIpa(ipaStr).map(s => {
    const code = IPA_TO_CHORD[s];
    return code ? `/${s}/ (${formatStickChord(code)})` : `/${s}/`;
  }).join(" → ");
}

function buildPracticeQueue() {
  const cat = pracCat.value;
  if (cat === "singles") {
    const pool = Object.entries(CHORD_MAP)
      .filter(([, v]) => v && v.kind === "single" && v.ipa)
      .map(([code, v]) => ({ label: `/${v.ipa}/`, sub: v.ex, ipa: v.ipa, chord: formatStickChord(code), type: "phoneme" }));
    return shuffle(pool);
  }
  if (cat === "pairs") {
    const pool = Object.entries(CHORD_MAP)
      .filter(([, v]) => v && v.kind === "pair" && v.ipa)
      .map(([code, v]) => ({ label: `/${v.ipa}/`, sub: v.ex, ipa: v.ipa, chord: formatStickChord(code), type: "phoneme" }));
    return shuffle(pool);
  }
  if (cat === "wordchords") {
    const pool = Object.entries(WORD_MAP).map(([code, w]) => ({
      label: w,
      ipa: ipaOf(w),
      chord: formatStickChord(code),
      type: "wordchord"
    }));
    return shuffle(pool).slice(0, 14);
  }
  // sentences
  const sent = PRACTICE_SENTENCES[Math.floor(Math.random() * PRACTICE_SENTENCES.length)];
  const revWordChord = {};
  Object.entries(WORD_MAP).forEach(([code, w]) => { revWordChord[w.toLowerCase()] = formatStickChord(code); });
  return sent.split(" ").map(w => {
    const ipa = ipaOf(w);
    return {
      label: w,
      ipa,
      chord: revWordChord[w.toLowerCase()] || "",
      type: "word"
    };
  });
}

function shuffle(arr) {
  const a = arr.slice();
  for (let i = a.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [a[i], a[j]] = [a[j], a[i]];
  }
  return a;
}

function updatePracticeUI() {
  const dur = +pracDur.value;
  pracTimeEl.textContent = dur === 0 ? "∞" : `${pracState.rem}s`;
  pracHitsEl.textContent = String(pracState.hits);
  const total = pracState.hits + pracState.misses;
  const acc = total ? Math.round((pracState.hits / total) * 100) : 100;
  pracAccEl.textContent = `${acc}%`;

  const elapsedMin = Math.max(1, (performance.now() - pracState.startTime) / 1000) / 60;
  const wpm = pracState.active ? Math.round((pracState.chars / 5) / elapsedMin) : 0;
  pracWpmEl.textContent = String(wpm);

  if (!pracState.items.length) return;
  pracPrompt.innerHTML = pracState.items.map((it, i) => {
    const cls = i < pracState.idx ? "prac-word done" : (i === pracState.idx ? "prac-word curr" : "prac-word");
    const extra = it.sub ? ` <small style="opacity:0.75">(${it.sub})</small>` : "";
    return `<span class="${cls}">${it.label}${extra}</span>`;
  }).join(" ");

  const cur = pracState.items[pracState.idx];
  if (!cur) return;
  if (cur.type === "phoneme") {
    pracHint.innerHTML = `Target phoneme: <code>${cur.label}</code> (${cur.sub}) → Chord: <code>${cur.chord}</code>`;
  } else if (cur.type === "wordchord") {
    pracHint.innerHTML = `Whole-word chord for <b>"${cur.label}"</b> → Flick simultaneously: <code>${cur.chord}</code>`;
  } else {
    const shortcut = cur.chord ? ` · Whole-word shortcut: <code>${cur.chord}</code>` : "";
    pracHint.innerHTML = `Target word: <b>"${cur.label}"</b> → IPA <code>/${cur.ipa}/</code>: <code>${spellIpaChords(cur.ipa)}</code>${shortcut}`;
  }
}

function finishPracticeRound() {
  clearInterval(pracState.timer);
  pracState.timer = null;
  pracState.active = false;
  const durSec = +pracDur.value || Math.max(1, Math.round((performance.now() - pracState.startTime) / 1000));
  const wpm = Math.round((pracState.chars / 5) / (durSec / 60));
  const total = pracState.hits + pracState.misses;
  const acc = total ? Math.round((pracState.hits / total) * 100) : 100;
  const scoreVal = pracCat.value === "sentences" || pracCat.value === "wordchords" ? wpm : pracState.hits;
  savePracBest(scoreVal);
  pracWpmEl.textContent = String(wpm);
  pracPrompt.innerHTML = `🏁 <b>Time's up!</b> Speed: <b>${wpm} WPM</b> · Hits: <b>${pracState.hits}</b> · Accuracy: <b>${acc}%</b> — Click <b>Start</b> to go again.`;
  pracHint.textContent = "Great work! Adjust drill category or duration anytime.";
}

function startPractice() {
  clearInterval(pracState.timer);
  ipaTokens = [];
  currentWordPhonemes = [];
  renderAll();

  const dur = +pracDur.value;
  pracState = {
    active: true,
    cat: pracCat.value,
    dur,
    rem: dur,
    timer: null,
    startTime: performance.now(),
    hits: 0,
    misses: 0,
    chars: 0,
    items: buildPracticeQueue(),
    idx: 0
  };
  loadPracBest();
  updatePracticeUI();

  if (dur > 0) {
    pracState.timer = setInterval(() => {
      pracState.rem--;
      if (pracState.rem <= 0) {
        pracState.rem = 0;
        updatePracticeUI();
        finishPracticeRound();
      } else {
        updatePracticeUI();
      }
    }, 1000);
  }
}

function advancePracticeItem(charCount) {
  pracState.hits++;
  pracState.chars += charCount;
  pracState.idx++;
  if (pracState.idx >= pracState.items.length) {
    pracState.items = buildPracticeQueue();
    pracState.idx = 0;
  }
  updatePracticeUI();
}

function onPracticePhoneme(ipa) {
  if (!pracState.active) return false;
  const cur = pracState.items[pracState.idx];
  if (!cur || cur.type !== "phoneme") return false;
  if (ipa === cur.ipa) {
    ipaTokens.push({ type: "word", ipa, chosen: ipa });
    ipaTokens.push({ type: "sep", val: " " });
    renderAll();
    advancePracticeItem(2);
  } else {
    pracState.misses++;
    statusTag.textContent = `Practice: got /${ipa}/, expected ${cur.label} (${cur.chord})`;
    updatePracticeUI();
  }
  return true;
}

function onPracticeWordCommitted(word, ipa) {
  if (!pracState.active) return;
  const cur = pracState.items[pracState.idx];
  if (!cur || cur.type === "phoneme") return;
  const target = cur.label.toLowerCase();
  const typed = String(word).toLowerCase();
  const alts = getAllMatches(cur.ipa).map(w => w.toLowerCase());
  if (typed === target || (cur.ipa && ipa === cur.ipa) || alts.includes(typed)) {
    advancePracticeItem(cur.label.length + 1);
  } else {
    pracState.misses++;
    statusTag.textContent = `Practice: got "${word}", expected "${cur.label}"`;
    updatePracticeUI();
  }
}

btnPractice.onclick = () => {
  const opening = !practiceBar.classList.contains("open");
  practiceBar.classList.toggle("open", opening);
  btnPractice.classList.toggle("active-toggle", opening);
  if (opening) {
    loadPracBest();
    if (!pracState.active) startPractice();
  } else {
    clearInterval(pracState.timer);
    pracState.active = false;
  }
};
document.getElementById("pracClose").onclick = () => {
  practiceBar.classList.remove("open");
  btnPractice.classList.remove("active-toggle");
  clearInterval(pracState.timer);
  pracState.active = false;
};
document.getElementById("pracStart").onclick = startPractice;
document.getElementById("pracSkip").onclick = () => {
  if (!pracState.active) return;
  currentWordPhonemes = [];
  renderAll();
  pracState.idx++;
  if (pracState.idx >= pracState.items.length) {
    pracState.items = buildPracticeQueue();
    pracState.idx = 0;
  }
  updatePracticeUI();
};
pracCat.onchange = () => { loadPracBest(); if (pracState.active) startPractice(); };
pracDur.onchange = () => { loadPracBest(); if (pracState.active) startPractice(); };


// Landscape layout (works for real rotation and the forced 90° mode)
function syncLandscape() {
  const a = document.activeElement;
  if (a && /^(TEXTAREA|INPUT)$/.test(a.tagName) && !a.readOnly && a.type !== "checkbox") return; // on-screen keyboard resize
  const rot = document.body.classList.contains("rot-90");
  const w = rot ? innerHeight : innerWidth, h = rot ? innerWidth : innerHeight;
  document.body.classList.toggle("land", w > h);
  document.body.classList.toggle("short", h < 500);
}
addEventListener("resize", syncLandscape);
addEventListener("orientationchange", () => setTimeout(syncLandscape, 250));
new MutationObserver(() => { if (document.body.classList.contains("rot-90") !== lastRot) { lastRot = !lastRot; syncLandscape(); } })
  .observe(document.body, { attributes: true, attributeFilter: ["class"] });
let lastRot = document.body.classList.contains("rot-90");
syncLandscape();

renderLegend();
renderAll();
</script>
</body>
</html>
