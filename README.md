<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>COLOR DICE</title>
  <link href="https://fonts.googleapis.com/css2?family=Luckiest+Guy&display=swap" rel="stylesheet">
  <style>
    *, *::before, *::after { box-sizing: border-box; }

    body {
      font-family: Arial, sans-serif;
      text-align: center;
      background-color: #a5ceff;
      color: black;
      padding: 16px;
      margin: 0;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
    }

    .wrapper {
      width: min(20cm, 96vw);
      background-color: #5ba7ff;
      border: 5px solid white;
      border-radius: 20px;
      padding: 20px 20px 18px;
      display: flex;
      flex-direction: column;
      align-items: center;
      position: relative;
    }

    .title {
      font-family: 'Luckiest Guy', cursive;
      font-size: 38px;
      color: white;
      text-shadow: 3px 3px 0px rgba(0,0,0,0.18);
      margin-bottom: 16px;
      letter-spacing: 2px;
    }

    .dropdown-container {
      display: flex;
      gap: 20px;
      margin-bottom: 20px;
    }

    select {
      font-family: 'Luckiest Guy', cursive;
      font-size: 24px;
      padding: 10px 20px;
      border: 3px solid #0088ff;
      border-radius: 6px;
      background-color: white;
      color: #0088ff;
      cursor: pointer;
      width: 220px;
    }

    .dice-result {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 10px;
      padding: 10px;
    }

    .color-block {
      width: 75px;
      height: 75px;
      border-radius: 12px;
      border: 9px solid #fff;
      position: relative;
      background-color: #e0e0e0;
      box-shadow: 4px 4px 10px rgba(0,0,0,0.25), -4px -4px 10px rgba(255,255,255,0.8);
      transition: background-color 0.2s ease-in-out;
      animation: shake-dice 0.2s infinite;
    }

    .dot {
      width: 14px;
      height: 14px;
      background-color: white;
      border-radius: 50%;
      position: absolute;
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%);
      box-shadow: 0 0 6px white;
    }

    /* BET MODE */
    #betMode { display: none; flex-direction: column; align-items: center; width: 100%; }

    .bet-arena {
      display: flex;
      align-items: stretch;
      width: 100%;
      margin-bottom: 14px;
    }

    .player-side {
      flex: 1;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 10px;
      padding: 14px 10px 16px;
      border-radius: 14px;
      background: rgba(255,255,255,0.10);
    }
    .player-side.p1 { border: 3px solid rgba(255,100,100,0.5); }
    .player-side.p2 { border: 3px solid rgba(100,200,100,0.5); }
    .player-side.winner-glow.p1 { box-shadow: 0 0 0 4px rgba(255,80,80,0.7), 0 0 30px rgba(255,80,80,0.4); border-color: rgba(255,80,80,0.9); }
    .player-side.winner-glow.p2 { box-shadow: 0 0 0 4px rgba(60,220,60,0.7), 0 0 30px rgba(60,220,60,0.4); border-color: rgba(60,220,60,0.9); }
    .player-side.loser-dim { opacity: 0.45; }

    .vs-divider {
      width: 42px;
      flex-shrink: 0;
      display: flex;
      align-items: center;
      justify-content: center;
      font-family: 'Luckiest Guy', cursive;
      font-size: 22px;
      color: rgba(255,255,255,0.5);
    }

    .player-label {
      font-family: 'Luckiest Guy', cursive;
      font-size: 15px;
      color: rgba(255,255,255,0.7);
      letter-spacing: 1px;
    }

    .color-select-grid {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
      justify-content: center;
    }

    .color-btn {
      width: 34px;
      height: 34px;
      border-radius: 8px;
      border: 3px solid transparent;
      cursor: pointer;
      transition: transform 0.12s, border-color 0.12s, box-shadow 0.12s;
      position: relative;
    }
    .color-btn:hover { transform: scale(1.15); }
    .color-btn.chosen {
      border-color: white;
      box-shadow: 0 0 0 2px rgba(0,0,0,0.25), 0 0 12px rgba(255,255,255,0.6);
      transform: scale(1.12);
    }
    .color-btn.blocked { opacity: 0.2; pointer-events: none; }

    .chosen-label {
      font-family: 'Luckiest Guy', cursive;
      font-size: 13px;
      color: white;
      min-height: 18px;
    }

    .bet-dice {
      width: 80px;
      height: 80px;
      border-radius: 14px;
      border: 9px solid #fff;
      position: relative;
      background-color: #e0e0e0;
      box-shadow: 4px 4px 10px rgba(0,0,0,0.25), -4px -4px 10px rgba(255,255,255,0.8);
      transition: background-color 0.2s ease-in-out;
    }

    .result-banner {
      font-family: 'Luckiest Guy', cursive;
      font-size: 26px;
      color: white;
      text-shadow: 2px 2px 0 rgba(0,0,0,0.2);
      min-height: 38px;
      letter-spacing: 1px;
    }

    button.roll-btn {
      background: linear-gradient(to bottom, #ffeb3b, #ffc107);
      color: white;
      font-family: 'Luckiest Guy', cursive;
      font-size: 28px;
      font-weight: bold;
      border: 3px solid white;
      border-radius: 6px;
      padding: 10px 80px;
      cursor: pointer;
      box-shadow: 0 6px 8px rgba(0,0,0,0.2), 0 -3px 6px rgba(255,255,255,0.6);
      margin-top: 10px;
      -webkit-text-stroke: 0.2px #ca8a00;
      transition: transform 0.2s, box-shadow 0.2s;
    }
    button.roll-btn:hover { transform: scale(1.05); }
    button.roll-btn:active { transform: scale(0.98); }
    button.roll-btn:disabled { opacity: 0.5; cursor: default; transform: none !important; }

    .color-container {
      background-color: #2d98ff;
      border-radius: 6px;
      padding: 10px 20px;
      margin-top: 20px;
      width: 100%;
    }
    .color-info { color: white; font-weight: bold; }

    @keyframes shake-dice {
      0%, 100% { transform: translate(0,0); }
      25%  { transform: translate(-3px, 3px); }
      50%  { transform: translate(3px,-3px); }
      75%  { transform: translate(-3px,-3px); }
    }
    @keyframes press-button {
      0% { transform: scale(1); }
      50% { transform: scale(0.92); }
      100% { transform: scale(1); }
    }
    .pressed { animation: press-button 0.2s ease-in-out; }

    /* MUTE — inside wrapper, top-left */
    .mute-button {
      background-color: #5ca7ff !important;
      background-image: none !important;
      border: none;
      cursor: pointer;
      position: absolute;
      top: 3px;
      left: 10px;
      outline: none;
      padding: 6px;
      display: flex;
      justify-content: center;
      align-items: center;
      border-radius: 8px;
      width: 60px;
      height: 60px;
      box-shadow: none !important;
      transition: none !important;
    }

    /* ════════════════════════════════════
       HIDDEN PANELS — fixed, outside wrapper
       Both COLORS and MANIP are discrete
       corner buttons only the operator sees
    ════════════════════════════════════ */

    /* shared ghost button style */
    .ghost-btn {
      position: fixed;
      z-index: 400;
      background: rgba(0,0,0,0.08) !important;
      background-image: none !important;
      border: 1px solid rgba(255,255,255,0.15) !important;
      border-radius: 8px !important;
      color: rgba(255,255,255,0.4) !important;
      font-family: 'Luckiest Guy', cursive !important;
      font-size: 10px !important;
      letter-spacing: 0.1em !important;
      padding: 5px 9px !important;
      cursor: pointer;
      box-shadow: none !important;
      -webkit-text-stroke: 0 !important;
      opacity: 0.35;
      transition: opacity 0.15s !important;
      line-height: 1.4;
    }
    .ghost-btn:hover { opacity: 0.9 !important; transform: none !important; background: rgba(0,0,0,0.2) !important; }

    /* COLORS toggle — top-right corner */
    #colorToggleBtn { top: 10px; right: 10px; }

    /* MANIP toggle — bottom-right corner */
    #manipToggleBtn { bottom: 10px; right: 10px; border-radius: 50% !important; width: 34px; height: 34px; padding: 0 !important; font-size: 13px !important; display: flex; align-items: center; justify-content: center; }

    /* shared floating panel style */
    .float-panel {
      position: fixed;
      z-index: 400;
      display: none;
      flex-direction: column;
      gap: 5px;
      background: rgba(255,255,255,0.97);
      border: 1px solid rgba(0,136,255,0.2);
      border-radius: 12px;
      padding: 10px 12px;
      box-shadow: 0 6px 24px rgba(0,0,80,0.14);
      min-width: 140px;
    }
    .float-panel.open { display: flex; }

    /* COLORS panel — below top-right btn */
    #colorPanel { top: 44px; right: 10px; }

    .panel-title {
      font-family: 'Luckiest Guy', cursive;
      font-size: 10px;
      color: #bbb;
      text-align: center;
      letter-spacing: 0.1em;
      margin-bottom: 2px;
      border-bottom: 1px solid #eee;
      padding-bottom: 4px;
    }

    .color-pill { display: flex; align-items: center; gap: 7px; cursor: pointer; padding: 3px 5px; border-radius: 6px; transition: background 0.12s; user-select: none; }
    .color-pill:hover { background: #f0f6ff; }
    .color-pill.excluded { opacity: 0.3; }
    .cpill-swatch { width: 13px; height: 13px; border-radius: 3px; border: 1px solid rgba(0,0,0,0.1); flex-shrink: 0; }
    .cpill-label { font-family: 'Luckiest Guy', cursive; font-size: 11px; color: #444; }
    .color-pill.excluded .cpill-check { display: none; }
    .cpill-check { font-size: 11px; color: #0088ff; margin-left: auto; }

    /* MANIP panel — above bottom-right btn */
    #manipPanel {
      bottom: 54px;
      right: 10px;
      background: #0f172a;
      border-color: rgba(255,255,255,0.07);
      min-width: 210px;
    }

    .manip-heading { font-size: 9px; letter-spacing: 0.14em; text-transform: uppercase; color: rgba(255,255,255,0.3); border-bottom: 1px solid rgba(255,255,255,0.06); padding-bottom: 5px; margin-bottom: 2px; font-family: 'Courier New', monospace; }
    .manip-sec { font-size: 8px; letter-spacing: 0.1em; color: rgba(255,255,255,0.22); text-transform: uppercase; margin-bottom: 3px; margin-top: 4px; font-family: 'Courier New', monospace; }
    .manip-colors { display: flex; flex-wrap: wrap; gap: 4px; }

    .mc-pill { display: flex; align-items: center; gap: 4px; padding: 3px 7px 3px 5px; border-radius: 20px; background: rgba(255,255,255,0.06); border: 1px solid rgba(255,255,255,0.1); cursor: pointer; transition: background 0.12s; user-select: none; }
    .mc-pill:hover { background: rgba(255,255,255,0.13); }
    .mc-pill.off { opacity: 0.25; }
    .mc-swatch { width: 9px; height: 9px; border-radius: 3px; flex-shrink: 0; }
    .mc-label { font-size: 9px; color: rgba(255,255,255,0.7); letter-spacing: 0.05em; font-family: 'Courier New', monospace; }
    .mc-check { font-size: 8px; color: #60a5fa; margin-left: 1px; }
    .mc-pill.off .mc-check { display: none; }

    /* MANIP: dice slots for normal mode */
    .manip-dice-row { display: flex; gap: 5px; flex-wrap: wrap; }
    .md-slot { position: relative; width: 32px; height: 32px; border-radius: 6px; border: 1.5px solid rgba(255,255,255,0.12); background: rgba(255,255,255,0.05); display: flex; align-items: center; justify-content: center; cursor: pointer; transition: border-color 0.15s, background 0.15s; flex-shrink: 0; overflow: hidden; }
    .md-slot.locked { border-color: rgba(250,204,21,0.7); background: rgba(250,204,21,0.08); }
    .slot-color { width: 18px; height: 18px; border-radius: 3px; }
    .lock-indicator { position: absolute; bottom: 1px; right: 2px; font-size: 7px; color: rgba(250,204,21,0.85); display: none; }
    .md-slot.locked .lock-indicator { display: block; }

    /* force color picker for last slot (normal) */
    .slot-picker-row { display: flex; gap: 4px; flex-wrap: wrap; }
    .slot-color-opt { width: 13px; height: 13px; border-radius: 3px; cursor: pointer; border: 1.5px solid transparent; transition: border-color 0.1s, transform 0.1s; }
    .slot-color-opt:hover { transform: scale(1.3); }
    .slot-color-opt.selected { border-color: white; }

    /* MANIP: bet forced colors */
    .manip-bet-row { display: flex; gap: 6px; }
    .manip-bet-col { flex: 1; display: flex; flex-direction: column; gap: 4px; }
    .manip-bet-p { font-size: 8px; color: rgba(255,255,255,0.35); font-family: 'Courier New', monospace; letter-spacing: 0.05em; }
    .forced-colors { display: flex; gap: 3px; flex-wrap: wrap; }
    .fc-opt { width: 13px; height: 13px; border-radius: 3px; cursor: pointer; border: 1.5px solid transparent; transition: border-color 0.1s, transform 0.1s; }
    .fc-opt:hover { transform: scale(1.3); }
    .fc-opt.selected { border-color: white; }

    .manip-apply-btn {
      background: linear-gradient(135deg,#1d4ed8,#2563eb) !important;
      border: none !important;
      border-radius: 7px !important;
      color: white !important;
      font-family: 'Courier New', monospace !important;
      font-size: 9px !important;
      font-weight: bold !important;
      letter-spacing: 0.1em !important;
      padding: 7px 0 !important;
      width: 100% !important;
      cursor: pointer;
      -webkit-text-stroke: 0 !important;
      box-shadow: none !important;
      margin-top: 4px;
      transition: opacity 0.15s !important;
    }
    .manip-apply-btn:hover { opacity: 0.8 !important; transform: none !important; }

    .manip-note { font-size: 7.5px; color: rgba(255,255,255,0.15); text-align: center; font-family: 'Courier New', monospace; letter-spacing: 0.05em; }
  </style>
</head>
<body>
  <div class="wrapper">

    <button class="mute-button" onclick="toggleMute()" title="Toggle sound">
      <svg viewBox="0 0 24 24" width="36" height="36" fill="none" stroke="white" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
        <polygon points="11 5 6 9 2 9 2 15 6 15 11 19 11 5"/>
        <path id="soundWaves" d="M15.54 8.46a5 5 0 0 1 0 7.07M19.07 4.93a10 10 0 0 1 0 14.14"/>
        <g id="muteX" style="display:none">
          <line x1="23" y1="9" x2="17" y2="15"/>
          <line x1="17" y1="9" x2="23" y2="15"/>
        </g>
      </svg>
    </button>

    <div class="title">COLOR DICE</div>

    <div class="dropdown-container">
      <select id="numDice" onchange="onNumDiceChange()">
        <option value="1">1 Dice</option>
        <option value="2">2 Dice</option>
        <option value="3">3 Dice</option>
        <option value="4">4 Dice</option>
        <option value="5">5 Dice</option>
        <option value="6">6 Dice</option>
      </select>
      <select id="modeSelect" onchange="onModeChange()">
        <option value="color">Color Dice</option>
        <option value="bet">Bet (Two People)</option>
      </select>
    </div>

    <!-- NORMAL MODE -->
    <div id="normalMode" style="width:100%;display:flex;flex-direction:column;align-items:center;">
      <div id="result" class="dice-result"></div>
      <button class="roll-btn" id="rollButton">ROLL AGAIN !</button>
      <div class="color-container">
        <div class="color-info">
          Possible colors:
          <span style="color:red;font-weight:bold;">Red</span>,
          <span style="color:orange;font-weight:bold;">Orange</span>,
          <span style="color:gold;font-weight:bold;">Yellow</span>,
          <span style="color:green;font-weight:bold;">Green</span>,
          <span style="color:blue;font-weight:bold;">Blue</span>, and
          <span style="color:purple;font-weight:bold;">Purple</span>.
        </div>
      </div>
    </div>

    <!-- BET MODE -->
    <div id="betMode">
      <div class="bet-arena">
        <div class="player-side p1" id="side1">
          <div class="player-label">PLAYER 1</div>
          <div class="color-select-grid" id="colorGrid1"></div>
          <div class="chosen-label" id="chosenLabel1">Pick a color</div>
          <div style="display:flex;justify-content:center;margin-top:4px;">
            <div class="bet-dice" id="betDice1"><div class="dot"></div></div>
          </div>
        </div>
        <div class="vs-divider">VS</div>
        <div class="player-side p2" id="side2">
          <div class="player-label">PLAYER 2</div>
          <div class="color-select-grid" id="colorGrid2"></div>
          <div class="chosen-label" id="chosenLabel2">Pick a color</div>
          <div style="display:flex;justify-content:center;margin-top:4px;">
            <div class="bet-dice" id="betDice2"><div class="dot"></div></div>
          </div>
        </div>
      </div>
      <div class="result-banner" id="betBanner">&nbsp;</div>
      <button class="roll-btn" id="betRollBtn" onclick="betRoll()">ROLL !</button>
      <div class="color-container">
        <div class="color-info">Each player picks a color — whoever's die lands on their color wins!</div>
      </div>
    </div>
  </div>

  <!-- ══ COLORS toggle — fixed top-right, outside wrapper ══ -->
  <button class="ghost-btn" id="colorToggleBtn" onclick="toggleColorPanel()">COLORS</button>

  <div class="float-panel" id="colorPanel">
    <div class="panel-title">BLOCK COLOR</div>
    <div class="color-pill" id="pill-red" onclick="toggleColor('red')"><div class="cpill-swatch" style="background:red"></div><span class="cpill-label" style="color:red">RED</span><span class="cpill-check">&#10004;</span></div>
    <div class="color-pill" id="pill-orange" onclick="toggleColor('orange')"><div class="cpill-swatch" style="background:orange"></div><span class="cpill-label" style="color:orange">ORANGE</span><span class="cpill-check">&#10004;</span></div>
    <div class="color-pill" id="pill-gold" onclick="toggleColor('gold')"><div class="cpill-swatch" style="background:gold"></div><span class="cpill-label" style="color:goldenrod">YELLOW</span><span class="cpill-check">&#10004;</span></div>
    <div class="color-pill" id="pill-green" onclick="toggleColor('green')"><div class="cpill-swatch" style="background:green"></div><span class="cpill-label" style="color:green">GREEN</span><span class="cpill-check">&#10004;</span></div>
    <div class="color-pill" id="pill-blue" onclick="toggleColor('blue')"><div class="cpill-swatch" style="background:#2471a3"></div><span class="cpill-label" style="color:#2471a3">BLUE</span><span class="cpill-check">&#10004;</span></div>
    <div class="color-pill" id="pill-purple" onclick="toggleColor('purple')"><div class="cpill-swatch" style="background:purple"></div><span class="cpill-label" style="color:purple">PURPLE</span><span class="cpill-check">&#10004;</span></div>
  </div>

  <!-- ══ MANIP toggle — fixed bottom-right, outside wrapper ══ -->
  <button class="ghost-btn" id="manipToggleBtn" onclick="toggleManipPanel()">&#9670;</button>

  <div class="float-panel" id="manipPanel">
    <div class="manip-heading">Dice Manipulation</div>

    <div class="manip-sec">Allowed colors</div>
    <div class="manip-colors" id="manipColors"></div>

    <!-- Normal mode extras -->
    <div id="normalManipExtras">
      <div class="manip-sec">Lock dice — last always re-rolls</div>
      <div class="manip-dice-row" id="manipDiceRow"></div>
      <div id="lastSlotPicker" style="display:none;margin-top:4px;">
        <div class="manip-sec">Force last die color</div>
        <div class="slot-picker-row" id="lastSlotColors"></div>
      </div>
    </div>

    <!-- Bet mode extras -->
    <div id="betManipExtras" style="display:none;">
      <div class="manip-sec">Force die color per player</div>
      <div class="manip-bet-row">
        <div class="manip-bet-col">
          <div class="manip-bet-p">PLAYER 1</div>
          <div class="forced-colors" id="forceP1"></div>
        </div>
        <div class="manip-bet-col">
          <div class="manip-bet-p">PLAYER 2</div>
          <div class="forced-colors" id="forceP2"></div>
        </div>
      </div>
    </div>

    <button class="manip-apply-btn" onclick="manipRoll()">APPLY + ROLL</button>
    <div class="manip-note">Hidden from players. Changes affect next roll.</div>
  </div>

  <script>
    const validColors  = ["red","orange","gold","green","blue","purple"];
    const colorLabels  = ["Red","Orange","Yellow","Green","Blue","Purple"];
    const swatchColors = ["red","orange","gold","green","#2471a3","purple"];

    let numDice       = 1;
    let excludedColors = [];    // from COLORS panel
    let manipExcluded  = [];    // from MANIP panel
    let currentMode    = "color";
    let betChoice      = [null, null];
    let betRolling     = false;
    let currentColors  = [];

    // manip extras - normal
    let lockedSlots    = [];
    let forcedLastColor = null;

    // manip extras - bet
    let forcedBet      = [null, null]; // forced colors for p1, p2

    /* ── HELPERS ── */
    function availableColors() {
      const all = [...new Set([...excludedColors, ...manipExcluded])];
      const c = validColors.filter(x => !all.includes(x));
      return c.length ? c : ["gold"];
    }
    function randomColor() {
      const a = availableColors();
      return a[Math.floor(Math.random() * a.length)];
    }

    /* ── MODE ── */
    function onModeChange() {
      currentMode = document.getElementById("modeSelect").value;
      const isNormal = currentMode === "color";
      document.getElementById("normalMode").style.display = isNormal ? "flex" : "none";
      document.getElementById("betMode").style.display    = isNormal ? "none"  : "flex";
      document.getElementById("numDice").style.display    = isNormal ? ""      : "none";
      document.getElementById("normalManipExtras").style.display = isNormal ? "" : "none";
      document.getElementById("betManipExtras").style.display    = isNormal ? "none" : "";
      if (!isNormal) { initBetMode(); buildBetForceColors(); }
      else           { rebuildManipSlots(); }
    }

    function onNumDiceChange() {
      numDice = parseInt(document.getElementById("numDice").value);
      lockedSlots = lockedSlots.slice(0, numDice);
      while (lockedSlots.length < numDice) lockedSlots.push(false);
      currentColors = currentColors.slice(0, numDice);
      while (currentColors.length < numDice) currentColors.push(randomColor());
      rebuildManipSlots();
    }

    /* ── NORMAL ROLL ── */
    function rollDice() {
      playRollSound();
      const resultDiv = document.getElementById("result");
      resultDiv.innerHTML = "";

      for (let i = 0; i < numDice; i++) {
        const block = document.createElement("div");
        block.className = "color-block";
        const dot = document.createElement("div"); dot.className = "dot";
        block.appendChild(dot);
        resultDiv.appendChild(block);

        let fc;
        if (i < numDice - 1 && lockedSlots[i] && currentColors[i]) {
          fc = currentColors[i];
          block.style.animation = "none";
          block.style.backgroundColor = fc;
          currentColors[i] = fc;
          syncSlotColors();
        } else if (i === numDice - 1 && forcedLastColor && availableColors().includes(forcedLastColor)) {
          fc = forcedLastColor;
          const idx = i;
          setTimeout(() => { block.style.animation = "none"; }, 1500);
          setTimeout(() => { block.style.backgroundColor = "#eaf5ff"; }, 1550);
          setTimeout(() => { block.style.backgroundColor = fc; currentColors[idx] = fc; syncSlotColors(); }, 1800);
        } else {
          fc = randomColor();
          const idx = i;
          setTimeout(() => { block.style.animation = "none"; }, 1500);
          setTimeout(() => { block.style.backgroundColor = "#eaf5ff"; }, 1550);
          setTimeout(() => { block.style.backgroundColor = fc; currentColors[idx] = fc; syncSlotColors(); }, 1800);
        }
      }
    }

    document.getElementById("rollButton").addEventListener("click", function () {
      this.classList.remove("pressed"); void this.offsetWidth; this.classList.add("pressed");
      rollDice();
    });

    /* ── BET ROLL ── */
    function initBetMode() {
      betChoice = [null, null];
      document.getElementById("betBanner").innerHTML = "&nbsp;";
      ["side1","side2"].forEach(id => document.getElementById(id).classList.remove("winner-glow","loser-dim"));
      const avail = availableColors();
      [1,2].forEach(p => {
        const grid = document.getElementById("colorGrid" + p);
        grid.innerHTML = "";
        avail.forEach(c => {
          const ci = validColors.indexOf(c);
          const btn = document.createElement("div");
          btn.className = "color-btn";
          btn.style.background = swatchColors[ci];
          btn.title = colorLabels[ci];
          btn.dataset.color = c;
          btn.onclick = () => pickColor(p, c);
          grid.appendChild(btn);
        });
        document.getElementById("chosenLabel" + p).textContent = "Pick a color";
        const d = document.getElementById("betDice" + p);
        d.style.animation = ""; d.style.backgroundColor = "#e0e0e0";
      });
    }

    function pickColor(player, color) {
      const other = player === 1 ? 2 : 1;
      if (betChoice[other - 1] === color) return;
      betChoice[player - 1] = color;
      const ci = validColors.indexOf(color);
      document.getElementById("chosenLabel" + player).textContent = colorLabels[ci].toUpperCase();
      document.getElementById("colorGrid" + player).querySelectorAll(".color-btn").forEach(b => {
        b.classList.toggle("chosen", b.dataset.color === color);
      });
      document.getElementById("colorGrid" + other).querySelectorAll(".color-btn").forEach(b => {
        b.classList.toggle("blocked", b.dataset.color === color);
      });
    }

    function betRoll() {
      if (betRolling) return;
      if (!betChoice[0] || !betChoice[1]) {
        document.getElementById("betBanner").textContent = "Both players must pick a color!";
        return;
      }
      betRolling = true;
      document.getElementById("betBanner").innerHTML = "&nbsp;";
      document.getElementById("side1").classList.remove("winner-glow","loser-dim");
      document.getElementById("side2").classList.remove("winner-glow","loser-dim");
      document.getElementById("betRollBtn").disabled = true;
      playRollSound();

      const avail = availableColors();

      // apply forced colors if set and available
      const fc1 = (forcedBet[0] && avail.includes(forcedBet[0]))
        ? forcedBet[0]
        : avail[Math.floor(Math.random() * avail.length)];
      const fc2 = (forcedBet[1] && avail.includes(forcedBet[1]))
        ? forcedBet[1]
        : avail[Math.floor(Math.random() * avail.length)];

      [1,2].forEach(p => {
        const d = document.getElementById("betDice" + p);
        d.style.animation = ""; d.style.backgroundColor = "#e0e0e0";
        void d.offsetWidth;
        d.style.animation = "shake-dice 0.2s infinite";
      });

      setTimeout(() => {
        document.getElementById("betDice1").style.animation = "none";
        document.getElementById("betDice2").style.animation = "none";
      }, 1500);
      setTimeout(() => {
        document.getElementById("betDice1").style.backgroundColor = "#eaf5ff";
        document.getElementById("betDice2").style.backgroundColor = "#eaf5ff";
      }, 1550);
      setTimeout(() => {
        document.getElementById("betDice1").style.backgroundColor = fc1;
        document.getElementById("betDice2").style.backgroundColor = fc2;

        const p1w = fc1 === betChoice[0];
        const p2w = fc2 === betChoice[1];

        let banner;
        if (p1w && !p2w) {
          banner = "PLAYER 1 WINS!";
          document.getElementById("side1").classList.add("winner-glow");
          document.getElementById("side2").classList.add("loser-dim");
        } else if (p2w && !p1w) {
          banner = "PLAYER 2 WINS!";
          document.getElementById("side2").classList.add("winner-glow");
          document.getElementById("side1").classList.add("loser-dim");
        } else {
          banner = "NO WINNER — ROLL AGAIN!";
        }
        document.getElementById("betBanner").textContent = banner;
        betRolling = false;
        document.getElementById("betRollBtn").disabled = false;
      }, 1800);
    }

    /* ── COLORS PANEL ── */
    function toggleColorPanel() {
      document.getElementById("colorPanel").classList.toggle("open");
      document.getElementById("manipPanel").classList.remove("open");
    }

    function toggleColor(color) {
      const idx = excludedColors.indexOf(color);
      const pill = document.getElementById("pill-" + color);
      if (idx === -1) {
        if (availableColors().length <= 1) return;
        excludedColors.push(color); pill.classList.add("excluded");
      } else {
        excludedColors.splice(idx, 1); pill.classList.remove("excluded");
      }
      if (currentMode === "bet") { initBetMode(); buildBetForceColors(); }
      else rebuildManipSlots();
    }

    /* ── MANIP PANEL ── */
    function toggleManipPanel() {
      document.getElementById("manipPanel").classList.toggle("open");
      document.getElementById("colorPanel").classList.remove("open");
    }

    function buildManipColors() {
      const container = document.getElementById("manipColors");
      container.innerHTML = "";
      validColors.forEach((c, i) => {
        const pill = document.createElement("div");
        pill.className = "mc-pill" + (manipExcluded.includes(c) ? " off" : "");
        pill.id = "mc-pill-" + c;
        pill.innerHTML = `<div class="mc-swatch" style="background:${swatchColors[i]}"></div><span class="mc-label">${colorLabels[i].toUpperCase()}</span><span class="mc-check">&#10004;</span>`;
        pill.addEventListener("click", () => {
          const j = manipExcluded.indexOf(c);
          if (j === -1) {
            if (availableColors().length <= 1) return;
            manipExcluded.push(c); pill.classList.add("off");
          } else {
            manipExcluded.splice(j,1); pill.classList.remove("off");
          }
          if (currentMode === "bet") buildBetForceColors();
          else updateLastSlotPicker();
        });
        container.appendChild(pill);
      });
    }

    /* normal mode — slot locks */
    function rebuildManipSlots() {
      const row = document.getElementById("manipDiceRow");
      row.innerHTML = "";
      for (let i = 0; i < numDice; i++) {
        const slot = document.createElement("div");
        slot.className = "md-slot" + (lockedSlots[i] && i < numDice - 1 ? " locked" : "");
        slot.id = "md-slot-" + i;

        const cc = document.createElement("div");
        cc.className = "slot-color";
        cc.style.background = currentColors[i] || "#555";

        const li = document.createElement("div");
        li.className = "lock-indicator";
        li.textContent = "🔒";

        if (i === numDice - 1) {
          slot.style.borderColor = "rgba(96,165,250,0.5)";
          slot.style.background  = "rgba(96,165,250,0.06)";
          slot.title = "Always re-rolls";
          cc.style.opacity = "0.4";
          const plus = document.createElement("span");
          plus.style.cssText = "position:absolute;font-size:14px;color:rgba(96,165,250,0.7);font-family:monospace;";
          plus.textContent = "+";
          slot.appendChild(plus);
        } else {
          const idx = i;
          slot.title = "Click to lock/unlock";
          slot.addEventListener("click", () => {
            lockedSlots[idx] = !lockedSlots[idx];
            slot.classList.toggle("locked", lockedSlots[idx]);
          });
        }
        slot.appendChild(cc);
        slot.appendChild(li);
        row.appendChild(slot);
      }
      updateLastSlotPicker();
    }

    function syncSlotColors() {
      for (let i = 0; i < numDice; i++) {
        const cc = document.querySelector(`#md-slot-${i} .slot-color`);
        if (cc && currentColors[i]) cc.style.background = currentColors[i];
      }
    }

    function updateLastSlotPicker() {
      const picker = document.getElementById("lastSlotPicker");
      const container = document.getElementById("lastSlotColors");
      picker.style.display = numDice > 0 ? "" : "none";
      container.innerHTML = "";

      const avail = availableColors();

      const rand = document.createElement("div");
      rand.className = "slot-color-opt" + (forcedLastColor === null ? " selected" : "");
      rand.style.background = "linear-gradient(135deg,red,orange,gold,green,#2471a3,purple)";
      rand.title = "Random";
      rand.onclick = () => { forcedLastColor = null; updateLastSlotPicker(); };
      container.appendChild(rand);

      validColors.forEach((c, i) => {
        if (!avail.includes(c)) return;
        const opt = document.createElement("div");
        opt.className = "slot-color-opt" + (forcedLastColor === c ? " selected" : "");
        opt.style.background = swatchColors[i];
        opt.title = colorLabels[i];
        opt.onclick = () => { forcedLastColor = c; updateLastSlotPicker(); };
        container.appendChild(opt);
      });
    }

    /* bet mode — force colors per player */
    function buildBetForceColors() {
      const avail = availableColors();
      [1,2].forEach(p => {
        const container = document.getElementById("forceP" + p);
        container.innerHTML = "";

        // random option
        const rand = document.createElement("div");
        rand.className = "fc-opt" + (forcedBet[p-1] === null ? " selected" : "");
        rand.style.background = "linear-gradient(135deg,red,orange,gold,green,#2471a3,purple)";
        rand.title = "Random";
        rand.onclick = () => { forcedBet[p-1] = null; buildBetForceColors(); };
        container.appendChild(rand);

        validColors.forEach((c, i) => {
          if (!avail.includes(c)) return;
          const opt = document.createElement("div");
          opt.className = "fc-opt" + (forcedBet[p-1] === c ? " selected" : "");
          opt.style.background = swatchColors[i];
          opt.title = colorLabels[i];
          opt.onclick = () => { forcedBet[p-1] = c; buildBetForceColors(); };
          container.appendChild(opt);
        });
      });
    }

    function manipRoll() {
      document.getElementById("manipPanel").classList.remove("open");
      if (currentMode === "color") rollDice();
      else betRoll();
    }

    /* ── CLOSE PANELS ON OUTSIDE CLICK ── */
    document.addEventListener("click", function(e) {
      const cp = document.getElementById("colorPanel");
      const ct = document.getElementById("colorToggleBtn");
      if (!cp.contains(e.target) && !ct.contains(e.target)) cp.classList.remove("open");

      const mp = document.getElementById("manipPanel");
      const mt = document.getElementById("manipToggleBtn");
      if (!mp.contains(e.target) && !mt.contains(e.target)) mp.classList.remove("open");
    });

    /* ── SOUND ── */
    let isMuted = false;
    let rollSound = null;
    try { rollSound = new Audio('https://www.color-dice.com/roll-sound.mp3'); } catch(e) {}

    function toggleMute() {
      isMuted = !isMuted;
      document.getElementById("soundWaves").style.display = isMuted ? "none" : "block";
      document.getElementById("muteX").style.display = isMuted ? "block" : "none";
    }
    function playRollSound() {
      if (!isMuted && rollSound) { try { rollSound.currentTime = 0; rollSound.play(); } catch(e) {} }
    }

    /* ── INIT ── */
    window.onload = () => {
      numDice = 1;
      lockedSlots = [false];
      currentColors = [randomColor()];
      buildManipColors();
      rebuildManipSlots();
      buildBetForceColors();
      rollDice();
    };
  </script>
</body>
</html>
