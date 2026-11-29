<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<!-- Важные мета-теги для iPhone: масштаб и учёт "чёлки" -->
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<title>Сапёр</title>
<style>
  :root { --cell: 34px; }
  * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
  html, body { height: 100%; margin: 0; overscroll-behavior: none; }
  body {
    font-family: -apple-system, "Segoe UI", sans-serif;
    background: linear-gradient(180deg, #4a7ebb 0%, #2c5a94 100%);
    display: flex; align-items: center; justify-content: center;
    padding: env(safe-area-inset-top) env(safe-area-inset-right) env(safe-area-inset-bottom) env(safe-area-inset-left);
    touch-action: manipulation; /* убирает двойной тап-зум */
  }
  .window {
    background: #f0f0f0; border: 1px solid #3b6ea5; border-radius: 10px;
    box-shadow: 0 8px 30px rgba(0,0,0,.5);
    max-width: 100vw; max-height: 100vh; overflow: hidden;
    display: flex; flex-direction: column;
    user-select: none; -webkit-user-select: none;
  }
  .titlebar {
    height: 34px; flex: none;
    background: linear-gradient(180deg,#dcecfb,#a3c7ec);
    display: flex; align-items: center; padding: 0 10px;
    font-size: 14px; color: #1e3c5f; border-bottom: 1px solid #8bb2d9;
  }
  .titlebar .btns { margin-left: auto; display: flex; gap: 4px; }
  .tbtn { width: 34px; height: 22px; text-align: center; line-height: 20px;
    background: linear-gradient(180deg,#f7fbff,#d9e8f7);
    border: 1px solid #7da2c7; border-radius: 4px; font-size: 12px; }
  .tbtn.close { background: linear-gradient(180deg,#f5b3ab,#d96a5c); color:#fff; }

  .menubar { display: flex; background: #e8eef5; border-bottom: 1px solid #c6d3e0;
    font-size: 15px; position: relative; z-index: 20; flex: none; }
  .menu { position: relative; }
  .menu > span { display: block; padding: 10px 16px; }
  .menu.open > span { background: #cde3f7; }
  .dropdown { display: none; position: absolute; top: 100%; left: 0;
    background: #f5f5f5; border: 1px solid #97a5b4;
    box-shadow: 3px 3px 8px rgba(0,0,0,.3); min-width: 220px; }
  .menu.open .dropdown { display: block; }
  .dropdown div { padding: 12px 18px; white-space: nowrap; }
  .dropdown div:active { background: #cde3f7; }
  .dropdown hr { border: none; border-top: 1px solid #d0d7de; margin: 2px 4px; }

  .game-area { padding: 8px; overflow: auto; -webkit-overflow-scrolling: touch; }
  .panel { border: 2px solid; border-color: #808080 #fff #fff #808080;
    background: #c0c0c0; padding: 6px; width: max-content; margin: 0 auto; }
  .top-row { display: flex; justify-content: space-between; align-items: center;
    border: 2px solid; border-color: #808080 #fff #fff #808080;
    padding: 4px 6px; margin-bottom: 6px; }
  .led { background: #000; color: #f00; font-family: monospace;
    font-size: 22px; font-weight: bold; padding: 2px 6px; min-width: 56px; text-align: center; }
  #smiley { width: 40px; height: 40px; font-size: 22px; line-height: 36px; text-align: center;
    background: #c0c0c0; border: 3px solid; border-color: #fff #808080 #808080 #fff; }
  #smiley:active { border-color: #808080 #fff #fff #808080; }

  #board { display: grid; border: 3px solid; border-color: #808080 #fff #fff #808080;
    width: max-content; touch-action: manipulation; }
  .cell {
    width: var(--cell); height: var(--cell);
    background: #c0c0c0; border: 3px solid; border-color: #fff #808080 #808080 #fff;
    font-weight: bold; font-size: 18px; line-height: calc(var(--cell) - 6px);
    text-align: center;
  }
  .cell.open { border: 1px solid #9a9a9a; border-width: 1px 0 0 1px;
    line-height: calc(var(--cell) - 1px); }
  .cell.mine-hit { background: #f00; }
  .n1{color:#0000ff}.n2{color:#008000}.n3{color:#ff0000}.n4{color:#000080}
  .n5{color:#800000}.n6{color:#008080}.n7{color:#000000}.n8{color:#808080}

  /* Панель управления для пальца */
  .controls { flex: none; display: flex; gap: 8px; padding: 8px;
    background: #e8eef5; border-top: 1px solid #c6d3e0; }
  .controls button {
    flex: 1; padding: 14px; font-size: 16px; border-radius: 8px;
    border: 1px solid #7da2c7; background: linear-gradient(180deg,#f2f8fd,#dbeafc);
    color: #1e3c5f; font-weight: 600;
  }
  .controls button.active { background: linear-gradient(180deg,#ffe9a8,#ffd34d); border-color:#c79a2a; }
  .controls button:active { transform: scale(.97); }

  .overlay { display:none; position: fixed; inset: 0; background: rgba(0,0,0,.4);
    align-items: center; justify-content: center; z-index: 100; padding: 20px; }
  .dialog { background:#f0f0f0; border-radius:12px; max-width: 400px; width: 100%;
    box-shadow: 0 8px 30px rgba(0,0,0,.5); overflow: hidden; }
  .dialog .content { padding: 16px 20px; line-height: 1.6; font-size: 15px; }
  .dialog .ok { display:block; width: calc(100% - 40px); margin: 0 auto 16px; padding: 12px;
    background: linear-gradient(180deg,#f2f8fd,#dbeafc); border:1px solid #7da2c7;
    border-radius:8px; font-size:16px; font-weight:600; }
</style>
</head>
<body>

<div class="window">
  <div class="titlebar">
    💣 Сапёр
    <div class="btns"><div class="tbtn">─</div><div class="tbtn close">✕</div></div>
  </div>

  <div class="menubar" id="menubar">
    <div class="menu" id="menuGame">
      <span>Игра</span>
      <div class="dropdown">
        <div onclick="newGame()">Новая игра</div>
        <hr>
        <div onclick="setLevel('beginner')" id="opt-beginner">Новичок</div>
        <div onclick="setLevel('intermediate')" id="opt-intermediate">Любитель</div>
        <div onclick="setLevel('expert')" id="opt-expert">Профессионал</div>
        <hr>
        <div onclick="showStats()">Статистика…</div>
      </div>
    </div>
    <div class="menu" id="menuHelp">
      <span>Справка</span>
      <div class="dropdown">
        <div onclick="showHelp()">Просмотреть справку</div>
        <hr>
        <div onclick="alert('Сапёр\nВерсия 1.0 (iPhone Edition)')">О программе…</div>
      </div>
    </div>
  </div>

  <div class="game-area">
    <div class="panel">
      <div class="top-row">
        <div class="led" id="mineCount">010</div>
        <div id="smiley" onclick="newGame()">🙂</div>
        <div class="led" id="timer">000</div>
      </div>
      <div id="board"></div>
    </div>
  </div>

  <div class="controls">
    <button id="modeOpen" class="active" onclick="setMode('open')">⛏ Открыть</button>
    <button id="modeFlag" onclick="setMode('flag')">🚩 Флажок</button>
  </div>
</div>

<div class="overlay" id="helpOverlay">
  <div class="dialog">
    <div class="titlebar">❓ Справка — Сапёр</div>
    <div class="content">
      <b>Цель:</b> открыть все клетки без мин.<br><br>
      • В режиме <b>«Открыть»</b> тап открывает клетку.<br>
      • В режиме <b>«Флажок»</b> тап ставит/снимает 🚩.<br>
      • <b>Долгое нажатие</b> всегда ставит флажок.<br>
      • Число = сколько мин вокруг клетки.<br>
      • Первый клик всегда безопасен.<br>
      • Тап по смайлику — новая игра.
    </div>
    <button class="ok" onclick="hideHelp()">OK</button>
  </div>
</div>

<script>
const LEVELS = {
  beginner:     { rows: 9,  cols: 9,  mines: 10 },
  intermediate: { rows: 16, cols: 16, mines: 40 },
  expert:       { rows: 16, cols: 30, mines: 99 }
};
let level = 'beginner', mode = 'open';
let rows, cols, mines, grid, opened, flagged, mineSet;
let firstClick, gameOver, timerVal, timerId, openedCount;
let wins = 0, losses = 0;
let pressTimer = null, longPressed = false;

const boardEl = document.getElementById('board');
const smiley = document.getElementById('smiley');

function setMode(m) {
  mode = m;
  document.getElementById('modeOpen').classList.toggle('active', m === 'open');
  document.getElementById('modeFlag').classList.toggle('active', m === 'flag');
}

function setLevel(l) {
  level = l;
  const names = {beginner:'Новичок',intermediate:'Любитель',expert:'Профессионал'};
  for (const k in LEVELS)
    document.getElementById('opt-' + k).textContent = names[k] + (k === l ? '  ✔' : '');
  newGame();
}

function newGame() {
  ({rows, cols, mines} = LEVELS[level]);
  // Подгоняем размер клеток под ширину экрана iPhone
  const avail = Math.min(window.innerWidth - 40, 560);
  const size = Math.max(22, Math.min(34, Math.floor(avail / cols)));
  document.documentElement.style.setProperty('--cell', size + 'px');

  grid = Array.from({length: rows}, () => Array(cols).fill(0));
  opened = Array.from({length: rows}, () => Array(cols).fill(false));
  flagged = Array.from({length: rows}, () => Array(cols).fill(false));
  mineSet = new Set();
  firstClick = true; gameOver = false; openedCount = 0;
  clearInterval(timerId); timerVal = 0;
  document.getElementById('timer').textContent = '000';
  updateMineCount();
  smiley.textContent = '🙂';
  boardEl.style.gridTemplateColumns = `repeat(${cols}, var(--cell))`;
  boardEl.innerHTML = '';
  for (let r = 0; r < rows; r++)
    for (let c = 0; c < cols; c++) {
      const d = document.createElement('div');
      d.className = 'cell';
      d.dataset.r = r; d.dataset.c = c;
      // Тач-события вместо мыши
      d.addEventListener('touchstart', onTouchStart, {passive: true});
      d.addEventListener('touchend', onTouchEnd);
      d.addEventListener('touchmove', onTouchMove, {passive: true});
      // Для проверки на компьютере мышью тоже оставим:
      d.addEventListener('click', () => { if (!('ontouchstart' in window)) handleTap(r, c); });
      d.addEventListener('contextmenu', e => { e.preventDefault(); toggleFlag(r, c); });
      boardEl.appendChild(d);
    }
}

function cellEl(r, c) { return boardEl.children[r * cols + c]; }

/* --- Обработка касаний и долгого нажатия --- */
function onTouchStart(e) {
  longPressed = false;
  const r = +this.dataset.r, c = +this.dataset.c;
  pressTimer = setTimeout(() => {
    longPressed = true;
    toggleFlag(r, c);
    if (navigator.vibrate) navigator.vibrate(30);
  }, 400);
}
function onTouchMove() { clearTimeout(pressTimer); }
function onTouchEnd(e) {
  e.preventDefault(); // блокируем "фантомный" клик после тача
  clearTimeout(pressTimer);
  if (longPressed) return;
  const r = +this.dataset.r, c = +this.dataset.c;
  handleTap(r, c);
}

function handleTap(r, c) {
  if (mode === 'flag') toggleFlag(r, c);
  else openCell(r, c);
}

function toggleFlag(r, c) {
  if (gameOver || opened[r][c]) return;
  flagged[r][c] = !flagged[r][c];
  cellEl(r, c).textContent = flagged[r][c] ? '🚩' : '';
  updateMineCount();
}

function openCell(r, c) {
  if (gameOver || flagged[r][c] || opened[r][c]) return;
  if (firstClick) {
    firstClick = false;
    placeMines(r, c);
    timerId = setInterval(() => {
      timerVal = Math.min(999, timerVal + 1);
      document.getElementById('timer').textContent = String(timerVal).padStart(3, '0');
    }, 1000);
  }
  if (grid[r][c] === -1) { lose(r, c); return; }
  floodOpen(r, c);
  checkWin();
}

function placeMines(sr, sc) {
  while (mineSet.size < mines) {
    const r = Math.floor(Math.random() * rows);
    const c = Math.floor(Math.random() * cols);
    if (Math.abs(r - sr) <= 1 && Math.abs(c - sc) <= 1) continue;
    const key = r * cols + c;
    if (!mineSet.has(key)) mineSet.add(key);
  }
  for (const key of mineSet) {
    const r = Math.floor(key / cols), c = key % cols;
    grid[r][c] = -1;
  }
  for (let r = 0; r < rows; r++)
    for (let c = 0; c < cols; c++) {
      if (grid[r][c] === -1) continue;
      let n = 0;
      eachNeighbor(r, c, (rr, cc) => { if (grid[rr][cc] === -1) n++; });
      grid[r][c] = n;
    }
}

function eachNeighbor(r, c, fn) {
  for (let dr = -1; dr <= 1; dr++)
    for (let dc = -1; dc <= 1; dc++) {
      if (!dr && !dc) continue;
      const rr = r + dr, cc = c + dc;
      if (rr >= 0 && rr < rows && cc >= 0 && cc < cols) fn(rr, cc);
    }
}

function floodOpen(r, c) {
  const stack = [[r, c]];
  while (stack.length) {
    const [rr, cc] = stack.pop();
    if (opened[rr][cc] || flagged[rr][cc]) continue;
    opened[rr][cc] = true; openedCount++;
    const el = cellEl(rr, cc);
    el.classList.add('open');
    const v = grid[rr][cc];
    if (v > 0) { el.textContent = v; el.classList.add('n' + v); }
    else eachNeighbor(rr, cc, (a, b) => { if (!opened[a][b]) stack.push([a, b]); });
  }
}

function updateMineCount() {
  let f = 0;
  flagged.forEach(row => row.forEach(v => { if (v) f++; }));
  const n = mines - f;
  document.getElementById('mineCount').textContent =
    (n < 0 ? '-' : '') + String(Math.abs(n)).padStart(3, '0');
}

function lose(hr, hc) {
  gameOver = true; clearInterval(timerId);
  smiley.textContent = '😵'; losses++;
  for (const key of mineSet) {
    const r = Math.floor(key / cols), c = key % cols;
    if (!flagged[r][c]) {
      const el = cellEl(r, c);
      el.classList.add('open'); el.textContent = '💣';
    }
  }
  for (let r = 0; r < rows; r++)
    for (let c = 0; c < cols; c++)
      if (flagged[r][c] && grid[r][c] !== -1) cellEl(r, c).textContent = '❌';
  cellEl(hr, hc).classList.add('mine-hit');
  if (navigator.vibrate) navigator.vibrate([60, 40, 60]);
}

function checkWin() {
  if (openedCount === rows * cols - mines) {
    gameOver = true; clearInterval(timerId);
    smiley.textContent = '😎'; wins++;
    for (const key of mineSet) {
      const r = Math.floor(key / cols), c = key % cols;
      if (!flagged[r][c]) { flagged[r][c] = true; cellEl(r, c).textContent = '🚩'; }
    }
    updateMineCount();
    if (navigator.vibrate) navigator.vibrate(80);
  }
}

/* Меню и справка */
document.querySelectorAll('.menu > span').forEach(s => {
  s.addEventListener('click', e => {
    e.stopPropagation();
    const m = s.parentElement;
    const wasOpen = m.classList.contains('open');
    document.querySelectorAll('.menu').forEach(x => x.classList.remove('open'));
    if (!wasOpen) m.classList.add('open');
  });
});
document.addEventListener('click', () =>
  document.querySelectorAll('.menu').forEach(x => x.classList.remove('open')));

function showHelp(){ document.getElementById('helpOverlay').style.display = 'flex'; }
function hideHelp(){ document.getElementById('helpOverlay').style.display = 'none'; }
function showStats(){ alert('Статистика:\nПобед: ' + wins + '\nПоражений: ' + losses); }

document.addEventListener('contextmenu', e => e.preventDefault());
document.addEventListener('gesturestart', e => e.preventDefault()); // запрет pinch-zoom в Safari
window.addEventListener('resize', () => { /* пересчёт размера при повороте */ 
  const avail = Math.min(window.innerWidth - 40, 560);
  const size = Math.max(22, Math.min(34, Math.floor(avail / cols)));
  document.documentElement.style.setProperty('--cell', size + 'px');
});

setLevel('beginner');
</script>
</body>
</html>
