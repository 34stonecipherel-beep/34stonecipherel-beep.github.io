<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MATH BRAWLER '89</title>
<style>
  @import url('https://googleapis.com');

  * { box-sizing: border-box; margin: 0; padding: 0; }

  body {
    background-color: #0d0d15;
    color: #fff;
    font-family: 'Press Start 2P', monospace;
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 100vh;
    overflow: hidden;
  }

  #arcade-cabinet {
    width: 100%;
    max-width: 720px;
    background: #161625;
    border: 6px solid #4a4a6a;
    border-radius: 12px;
    padding: 20px;
    box-shadow: 0 0 40px rgba(0, 255, 204, 0.2), inset 0 0 20px rgba(0,0,0,0.8);
    position: relative;
  }

  /* Retro CRT scanline effect */
  #arcade-cabinet::after {
    content: " ";
    display: block;
    position: absolute;
    top: 0; left: 0; bottom: 0; right: 0;
    background: linear-gradient(rgba(18, 16, 16, 0) 50%, rgba(0, 0, 0, 0.25) 50%);
    background-size: 100% 4px;
    z-index: 10;
    pointer-events: none;
  }

  header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    border-bottom: 4px solid #33334d;
    padding-bottom: 12px;
    margin-bottom: 16px;
    font-size: 12px;
    color: #ffcc00;
  }

  #stage-banner {
    text-align: center;
    background: #252540;
    padding: 8px;
    border: 2px solid #00ffcc;
    color: #00ffcc;
    font-size: 11px;
    margin-bottom: 16px;
  }

  .arena {
    display: flex;
    justify-content: space-between;
    align-items: flex-end;
    background: linear-gradient(180deg, #1b1b3a 0%, #2a1b3d 65%, #11111a 65%, #11111a 100%);
    border: 4px solid #33334d;
    padding: 20px;
    height: 220px;
    margin-bottom: 16px;
    position: relative;
  }

  .fighter {
    width: 42%;
    text-align: center;
  }

  .fighter-name {
    font-size: 11px;
    margin-bottom: 8px;
    text-transform: uppercase;
  }

  .hp-bar-bg {
    width: 100%;
    height: 16px;
    background: #330000;
    border: 3px solid #fff;
    margin-bottom: 14px;
  }

  .hp-bar-fill {
    height: 100%;
    background: #00ff66;
    width: 100%;
    transition: width 0.3s ease;
  }

  .hp-bar-fill.enemy { background: #ff3366; }

  .sprite {
    font-size: 54px;
    display: inline-block;
    transition: transform 0.15s;
  }

  .shake { animation: shake 0.3s; }
  .attack-right { transform: translateX(40px); }
  .attack-left { transform: translateX(-40px); }

  @keyframes shake {
    0%, 100% { transform: translateX(0); }
    25% { transform: translateX(-8px); }
    75% { transform: translateX(8px); }
  }

  #timer-box {
    position: absolute;
    top: 12px;
    left: 50%;
    transform: translateX(-50%);
    background: #000;
    border: 3px solid #ffcc00;
    padding: 6px 12px;
    font-size: 14px;
    color: #ffcc00;
  }

  #battle-log {
    background: #000;
    border: 3px solid #4a4a6a;
    padding: 12px;
    font-size: 11px;
    line-height: 1.6;
    min-height: 58px;
    margin-bottom: 16px;
    color: #e0e0e0;
  }

  #question-area {
    background: #222238;
    border: 4px solid #ffcc00;
    padding: 16px;
    text-align: center;
  }

  #problem-text {
    font-size: 20px;
    color: #fff;
    margin-bottom: 16px;
    letter-spacing: 2px;
  }

  #answer-form {
    display: flex;
    justify-content: center;
    gap: 10px;
  }

  input[type="number"] {
    font-family: 'Press Start 2P', monospace;
    font-size: 16px;
    padding: 10px;
    width: 160px;
    text-align: center;
    background: #0d0d15;
    color: #00ffcc;
    border: 3px solid #00ffcc;
    outline: none;
  }

  button {
    font-family: 'Press Start 2P', monospace;
    font-size: 12px;
    padding: 12px 16px;
    background: #ff3366;
    color: #fff;
    border: 3px solid #fff;
    cursor: pointer;
    text-transform: uppercase;
  }

  button:hover { background: #ff5588; }
  button:active { transform: translateY(2px); }

  .hidden { display: none !important; }

  #overlay-screen {
    text-align: center;
    padding: 30px 10px;
  }

  #overlay-screen h1 {
    font-size: 24px;
    color: #00ffcc;
    margin-bottom: 16px;
    line-height: 1.4;
  }

  #overlay-screen p {
    font-size: 11px;
    line-height: 1.8;
    color: #ccc;
    margin-bottom: 24px;
  }
</style>
</head>
<body>

<div id="arcade-cabinet">
  <header>
    <div>SCORE: <span id="score">0000</span></div>
    <div>MATH BRAWLER '89</div>
    <div>STREAK: <span id="streak">0</span>x</div>
  </header>

  <div id="overlay-screen">
    <h1>MATH BRAWLER '89</h1>
    <p>DEFEAT 4 MATH MASTERS ACROSS 4 RETRO STAGES.<br>SOLVE FAST FOR CRITICAL DAMAGE!</p>
    <button id="start-btn">INSERT COIN / START</button>
  </div>

  <div id="game-screen" class="hidden">
    <div id="stage-banner">STAGE 1: NEON DOJO — ADDITION & SUBTRACTION</div>

    <div class="arena">
      <div id="timer-box">15</div>

      <div class="fighter">
        <div class="fighter-name" style="color:#00ffcc;">YOU</div>
        <div class="hp-bar-bg"><div id="player-hp" class="hp-bar-fill"></div></div>
        <div id="player-sprite" class="sprite">🥷</div>
      </div>

      <div class="fighter">
        <div id="enemy-name" class="fighter-name" style="color:#ff3366;">PLUS PUNK</div>
        <div class="hp-bar-bg"><div id="enemy-hp" class="hp-bar-fill enemy"></div></div>
        <div id="enemy-sprite" class="sprite">🤖</div>
      </div>
    </div>

    <div id="battle-log">A wild challenger appears! Solve the equation to strike!</div>

    <div id="question-area">
      <div id="problem-text">12 + 8 = ?</div>
      <form id="answer-form">
        <input type="number" id="answer-input" placeholder="?" autocomplete="off" required>
        <button type="submit">ATTACK!</button>
      </form>
    </div>
  </div>
</div>

<script>
  // --- RETRO 8-BIT SOUND SYNTHESIZER ---
  const audioCtx = new (window.AudioContext || window.webkitAudioContext)();
  function playTone(freq, type, duration) {
    if (audioCtx.state === 'suspended') audioCtx.resume();
    const osc = audioCtx.createOscillator();
    const gain = audioCtx.createGain();
    osc.type = type;
    osc.frequency.setValueAtTime(freq, audioCtx.currentTime);
    gain.gain.setValueAtTime(0.1, audioCtx.currentTime);
    gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + duration);
    osc.connect(gain);
    gain.connect(audioCtx.destination);
    osc.start();
    osc.stop(audioCtx.currentTime + duration);
  }

  function sfxHit() { playTone(520, 'square', 0.1); setTimeout(() => playTone(780, 'square', 0.15), 80); }
  function sfxHurt() { playTone(160, 'sawtooth', 0.25); }
  function sfxWin() { [440, 554, 659, 880].forEach((f, i) => setTimeout(() => playTone(f, 'square', 0.15), i * 100)); }

  // --- STAGES & OPPONENTS ---
  const STAGES = [
    {
      banner: "STAGE 1: NEON ARCADE — ADDITION & SUBTRACTION",
      enemyName: "PLUS PUNK",
      sprite: "👾",
      enemyHp: 60,
      timeLimit: 15,
      genProblem: () => {
        const a = Math.floor(Math.random() * 35) + 10;
        const b = Math.floor(Math.random() * 25) + 5;
        return Math.random() > 0.5
          ? { text: `${a} + ${b} = ?`, ans: a + b }
          : { text: `${a + b} - ${b} = ?`, ans: a };
      }
    },
    {
      banner: "STAGE 2: CYBER SUBWAY — MULTIPLICATION",
      enemyName: "TIMES TYRANT",
      sprite: "🦾",
      enemyHp: 80,
      timeLimit: 14,
      genProblem: () => {
        const a = Math.floor(Math.random() * 11) + 2;
        const b = Math.floor(Math.random() * 11) + 2;
        return { text: `${a} × ${b} = ?`, ans: a * b };
      }
    },
    {
      banner: "STAGE 3: LASER ROOFTOP — DIVISION & MIXED",
      enemyName: "DIVIDE DEMON",
      sprite: "👹",
      enemyHp: 100,
      timeLimit: 14,
      genProblem: () => {
        const b = Math.floor(Math.random() * 10) + 2;
        const ans = Math.floor(Math.random() * 11) + 2;
        const a = b * ans;
        if (Math.random() > 0.4) {
          return { text: `${a} ÷ ${b} = ?`, ans: ans };
        } else {
          const c = Math.floor(Math.random() * 15) + 5;
          return { text: `(${b} × ${ans}) + ${c} = ?`, ans: a + c };
        }
      }
    },
    {
      banner: "FINAL STAGE: VOID CITADEL — ALGEBRA BOSS",
      enemyName: "OMEGA X",
      sprite: "🧙‍♂️",
      enemyHp: 130,
      timeLimit: 16,
      genProblem: () => {
        const x = Math.floor(Math.random() * 12) + 2;
        const m = Math.floor(Math.random() * 6) + 2;
        const b = Math.floor(Math.random() * 15) + 1;
        const total = m * x + b;
        return { text: `SOLVE X: ${m}x + ${b} = ${total}`, ans: x };
      }
    }
  ];

  // --- GAME STATE ---
  let stageIdx = 0;
  let playerHp = 100;
  let maxEnemyHp = 60;
  let enemyHp = 60;
  let score = 0;
  let streak = 0;
  let currentProblem = null;
  let timer = 15;
  let timerInterval = null;

  // --- DOM ELEMENTS ---
  const overlay = document.getElementById('overlay-screen');
  const gameScreen = document.getElementById('game-screen');
  const startBtn = document.getElementById('start-btn');
  const stageBanner = document.getElementById('stage-banner');
  const enemyNameEl = document.getElementById('enemy-name');
  const enemySpriteEl = document.getElementById('enemy-sprite');
  const playerSpriteEl = document.getElementById('player-sprite');
  const playerHpBar = document.getElementById('player-hp');
  const enemyHpBar = document.getElementById('enemy-hp');
  const timerBox = document.getElementById('timer-box');
  const battleLog = document.getElementById('battle-log');
  const problemText = document.getElementById('problem-text');
  const answerForm = document.getElementById('answer-form');
  const answerInput = document.getElementById('answer-input');
  const scoreEl = document.getElementById('score');
  const streakEl = document.getElementById('streak');

  startBtn.addEventListener('click', startGame);

