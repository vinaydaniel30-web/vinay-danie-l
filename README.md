# vinay-danie-l<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Snake — Simple Game</title>
<style>
  :root{
    --bg:#0f1720;
    --panel:#0b1220;
    --accent:#22c55e;
    --muted:#94a3b8;
    --danger:#ef4444;
  }
  *{box-sizing:border-box;font-family:Inter,ui-sans-serif,system-ui,Arial;}
  body{
    margin:0;
    background:linear-gradient(180deg,var(--bg),#071023 120%);
    color:#e6eef8;
    display:flex;
    align-items:center;
    justify-content:center;
    height:100vh;
  }
  .wrap{
    width:min(900px,96vw);
    display:grid;
    grid-template-columns: 1fr 280px;
    gap:18px;
    align-items:start;
  }
  .game-card{
    background:linear-gradient(180deg,#071322 40%, #07101a);
    border-radius:12px;
    padding:16px;
    box-shadow: 0 8px 30px rgba(2,6,23,.6);
    display:flex;
    flex-direction:column;
    align-items:center;
  }
  canvas{
    background:#06121b;
    border-radius:8px;
    max-width:100%;
    image-rendering:pixelated;
    box-shadow: inset 0 0 0 2px rgba(255,255,255,0.02);
  }
  .hud{
    width:100%;
    display:flex;
    gap:8px;
    justify-content:space-between;
    margin-top:12px;
  }
  .hud .chip{
    background:rgba(255,255,255,0.03);
    padding:8px 12px;
    border-radius:8px;
    color:var(--muted);
    font-size:14px;
  }
  .panel{
    background:linear-gradient(180deg,#07121a,#041019);
    padding:14px;
    border-radius:12px;
    color:var(--muted);
    display:flex;
    flex-direction:column;
    gap:12px;
    min-width:240px;
  }
  h1{font-size:18px;margin:0 0 4px 0;color:#dff7e6}
  p.small{margin:0;font-size:13px;color:var(--muted)}
  .controls{display:flex;gap:8px;flex-wrap:wrap;}
  button{
    background:linear-gradient(180deg,#123 0%, #012 100%);
    border:1px solid rgba(255,255,255,0.06);
    color:#dff7e6;
    padding:8px 10px;border-radius:8px;
    cursor:pointer;font-size:14px;
  }
  button.alt{background:linear-gradient(180deg,#0b2 0%, #084 100%);border:none}
  .danger{background:linear-gradient(180deg,#7b1111,#5b0a0a);border:none}
  .touch-row{display:flex;gap:8px;justify-content:center;padding-top:8px}
  .touch-btn{
    width:56px;height:56px;border-radius:10px;background:#053040;border:1px solid rgba(255,255,255,0.03);
    display:flex;align-items:center;justify-content:center;font-size:20px;color:#bdebd0;
    user-select:none;
  }
  footer.small{font-size:12px;color:var(--muted);text-align:center;margin-top:8px}
  @media (max-width:780px){
    .wrap{grid-template-columns: 1fr; padding:12px; gap:12px;}
    .panel{order:2}
  }
</style>
</head>
<body>
  <div class="wrap">
    <div class="game-card">
      <canvas id="game" width="480" height="480"></canvas>
      <div class="hud">
        <div class="chip" id="score">Score: 0</div>
        <div class="chip" id="speed">Speed: 6</div>
        <div class="chip" id="status">Status: Ready</div>
      </div>

      <div class="touch-row" id="touch-controls" style="display:none;">
        <div class="touch-btn" data-dir="up">↑</div>
      </div>
      <div class="touch-row" id="touch-controls-2" style="display:none;">
        <div class="touch-btn" data-dir="left">←</div>
        <div class="touch-btn" data-dir="down">↓</div>
        <div class="touch-btn" data-dir="right">→</div>
      </div>

      <footer class="small">Use arrow keys or swipe / on-screen buttons on mobile. Press Space to pause.</footer>
    </div>

    <div class="panel">
      <div>
        <h1>Snake</h1>
        <p class="small">Classic snake game made with canvas. Eat apples to grow, avoid hitting walls or yourself.</p>
      </div>

      <div>
        <div style="display:flex;gap:8px;align-items:center">
          <label class="small" style="min-width:80px">Grid size</label>
          <select id="gridSize">
            <option value="16">16 × 16</option>
            <option value="20" selected>20 × 20</option>
            <option value="24">24 × 24</option>
            <option value="30">30 × 30</option>
          </select>
        </div>
      </div>

      <div style="display:flex;gap:8px">
        <button id="startBtn" class="alt">Start / Restart</button>
        <button id="pauseBtn">Pause</button>
        <button id="speedUp" title="Increase speed">+ Speed</button>
        <button id="speedDown" title="Decrease speed">- Speed</button>
      </div>

      <div style="display:flex;gap:8px;flex-direction:column">
        <div style="display:flex;justify-content:space-between">
          <span class="small">Current length:</span><span id="length" class="small">1</span>
        </div>
        <div style="display:flex;justify-content:space-between">
          <span class="small">Best score:</span><span id="best" class="small">0</span>
        </div>
      </div>

      <div>
        <p class="small"><strong>Tips:</strong> Don't reverse direction instantly. Touch controls appear automatically on small screens.</p>
      </div>
    </div>
  </div>

<script>
(() => {
  const canvas = document.getElementById('game');
  const ctx = canvas.getContext('2d', { alpha: false });
  let grid = 20;
  let tileSize = canvas.width / grid;
  let snake = [{x:10,y:10}];
  let dir = {x:0,y:0};
  let nextDir = {x:0,y:0};
  let apple = {x:15,y:15};
  let score = 0;
  let speed = 6; // ticks per second
  let running = false;
  let paused = false;
  let lastTick = 0;
  let best = Number(localStorage.getItem('snake_best') || 0);

  // DOM
  const scoreEl = document.getElementById('score');
  const speedEl = document.getElementById('speed');
  const statusEl = document.getElementById('status');
  const lengthEl = document.getElementById('length');
  const bestEl = document.getElementById('best');
  const startBtn = document.getElementById('startBtn');
  const pauseBtn = document.getElementById('pauseBtn');
  const speedUp = document.getElementById('speedUp');
  const speedDown = document.getElementById('speedDown');
  const gridSelect = document.getElementById('gridSize');

  function reset() {
    grid = Number(gridSelect.value);
    tileSize = canvas.width / grid;
    snake = [{x: Math.floor(grid/2), y: Math.floor(grid/2)}];
    dir = {x:0,y:0};
    nextDir = {x:0,y:0};
    placeApple();
    score = 0;
    running = true;
    paused = false;
    statusEl.textContent = 'Status: Playing';
    lengthEl.textContent = snake.length;
    scoreEl.textContent = 'Score: ' + score;
    speedEl.textContent = 'Speed: ' + speed;
  }

  function placeApple(){
    // simple retry loop to avoid placing on the snake
    do {
      apple.x = Math.floor(Math.random() * grid);
      apple.y = Math.floor(Math.random() * grid);
    } while (snake.some(s => s.x === apple.x && s.y === apple.y));
  }

  function gameOver(){
    running = false;
    statusEl.textContent = 'Status: Game Over';
    best = Math.max(best, score);
    bestEl.textContent = best;
    localStorage.setItem('snake_best', best);
  }

  function tick(){
    if (!running || paused) return;
    // update direction (prevent reversing)
    if ((nextDir.x !== -dir.x || nextDir.y !== -dir.y) || dir.x===0 && dir.y===0) dir = nextDir;

    if (dir.x === 0 && dir.y === 0) return; // not moving yet

    const head = { x: snake[0].x + dir.x, y: snake[0].y + dir.y };

    // wall collision
    if (head.x < 0 || head.x >= grid || head.y < 0 || head.y >= grid) {
      gameOver();
      return;
    }

    // self collision
    if (snake.some(s => s.x === head.x && s.y === head.y)) {
      gameOver();
      return;
    }

    snake.unshift(head);

    // apple?
    if (head.x === apple.x && head.y === apple.y){
      score += 10;
      placeApple();
      // small speed increase every few apples
      if (score % 50 === 0) speed = Math.min(20, speed + 1);
    } else {
      snake.pop();
    }

    scoreEl.textContent = 'Score: ' + score;
    lengthEl.textContent = snake.length;
    speedEl.textContent = 'Speed: ' + speed;
  }

  function draw(){
    // background
    ctx.fillStyle = '#06121b';
    ctx.fillRect(0,0,canvas.width,canvas.height);

    // grid (subtle)
    ctx.strokeStyle = 'rgba(255,255,255,0.02)';
    ctx.lineWidth = 1;
    for(let i=0;i<=grid;i++){
      const p = i * tileSize;
      ctx.beginPath();
      ctx.moveTo(p,0); ctx.lineTo(p,canvas.height); ctx.stroke();
      ctx.beginPath();
      ctx.moveTo(0,p); ctx.lineTo(canvas.width,p); ctx.stroke();
    }

    // apple
    ctx.fillStyle = '#ff3b3b';
    roundRect(ctx, apple.x * tileSize + tileSize*0.1, apple.y * tileSize + tileSize*0.1, tileSize*0.8, tileSize*0.8, 6);
    ctx.fill();

    // snake body
    for(let i=snake.length-1;i>=0;i--){
      const s = snake[i];
      if (i === 0){
        // head
        ctx.fillStyle = '#b6ffd2';
        roundRect(ctx, s.x * tileSize + 1, s.y * tileSize + 1, tileSize-2, tileSize-2, 6);
        ctx.fill();
      } else {
        // body gradient
        const t = i / Math.max(1, snake.length-1);
        ctx.fillStyle = lerpColor('#2ee08a', '#0bb073', t);
        roundRect(ctx, s.x * tileSize + 2, s.y * tileSize + 2, tileSize-4, tileSize-4, 5);
        ctx.fill();
      }
    }

    // if not started show hint
    if (!running){
      ctx.fillStyle = 'rgba(0,0,0,0.6)';
      ctx.fillRect(0,0,canvas.width,canvas.height);
      ctx.fillStyle = '#dff7e6';
      ctx.font = '20px Inter, Arial';
      ctx.textAlign = 'center';
      ctx.fillText('Press Start (or Arrow keys) to play', canvas.width/2, canvas.height/2);
    } else if (paused){
      ctx.fillStyle = 'rgba(0,0,0,0.4)';
      ctx.fillRect(0,0,canvas.width,canvas.height);
      ctx.fillStyle = '#fff';
      ctx.font = '28px Inter, Arial';
      ctx.textAlign = 'center';
      ctx.fillText('Paused', canvas.width/2, canvas.height/2);
    }
  }

  // helpers
  function roundRect(ctx,x,y,w,h,r){
    ctx.beginPath();
    ctx.moveTo(x+r,y);
    ctx.arcTo(x+w,y,x+w,y+h,r);
    ctx.arcTo(x+w,y+h,x,y+h,r);
    ctx.arcTo(x,y+h,x,y,r);
    ctx.arcTo(x,y,x+w,y,r);
    ctx.closePath();
  }

  function lerpColor(a,b,t){
    // a,b hex strings like #rrggbb
    const pa = hexToRgb(a);
    const pb = hexToRgb(b);
    const r = Math.round(pa.r + (pb.r - pa.r) * t);
    const g = Math.round(pa.g + (pb.g - pa.g) * t);
    const bl = Math.round(pa.b + (pb.b - pa.b) * t);
    return `rgb(${r},${g},${bl})`;
  }
  function hexToRgb(hex){
    hex = hex.replace('#','');
    if (hex.length === 3) hex = hex.split('').map(c=>c+c).join('');
    return { r: parseInt(hex.slice(0,2),16), g: parseInt(hex.slice(2,4),16), b: parseInt(hex.slice(4,6),16) };
  }

  // game loop using requestAnimationFrame but ticking by speed
  function loop(ts){
    if (!lastTick) lastTick = ts;
    const secondsPerTick = 1 / speed;
    if (!paused && running && (ts - lastTick) / 1000 >= secondsPerTick){
      tick();
      lastTick = ts;
    }
    draw();
    requestAnimationFrame(loop);
  }

  // input
  window.addEventListener('keydown', (e) => {
    if (e.key === ' '){
      // toggle pause
      if (!running) return;
      paused = !paused;
      statusEl.textContent = paused ? 'Status: Paused' : 'Status: Playing';
      return;
    }
    const keyMap = {
      ArrowUp: {x:0,y:-1},
      ArrowDown: {x:0,y:1},
      ArrowLeft: {x:-1,y:0},
      ArrowRight: {x:1,y:0},
      w: {x:0,y:-1}, s:{x:0,y:1}, a:{x:-1,y:0}, d:{x:1,y:0}
    };
    const k = e.key;
    if (keyMap[k]){
      nextDir = keyMap[k];
      if (!running) {
        // start moving automatically
        running = true;
        statusEl.textContent = 'Status: Playing';
      }
      e.preventDefault();
    }
  });

  // touch buttons
  const touchRow = document.getElementById('touch-controls');
  const touchRow2 = document.getElementById('touch-controls-2');
  function showTouchControlsIfMobile(){
    if ('ontouchstart' in window || navigator.maxTouchPoints > 0){
      touchRow.style.display = 'flex';
      touchRow2.style.display = 'flex';
      const btns = document.querySelectorAll('.touch-btn');
      btns.forEach(b => {
        b.addEventListener('touchstart', (ev) => {
          ev.preventDefault();
          const d = b.getAttribute('data-dir');
          applyDirShort(d);
        });
        b.addEventListener('mousedown', (ev) => {
          ev.preventDefault();
          const d = b.getAttribute('data-dir');
          applyDirShort(d);
        });
      });
      // create the up/left/down/right elements
      touchRow.innerHTML = '<div class="touch-btn" data-dir="up">↑</div>';
      touchRow2.innerHTML = '<div class="touch-btn" data-dir="left">←</div><div class="touch-btn" data-dir="down">↓</div><div class="touch-btn" data-dir="right">→</div>';
      // rebind
      const btns2 = document.querySelectorAll('.touch-btn');
      btns2.forEach(b => {
        b.addEventListener('touchstart', (ev)=>{ev.preventDefault();applyDirShort(b.dataset.dir);});
        b.addEventListener('mousedown', (ev)=>{ev.preventDefault();applyDirShort(b.dataset.dir);});
      });
    }
  }

  function applyDirShort(d){
    const map = { up:{x:0,y:-1}, down:{x:0,y:1}, left:{x:-1,y:0}, right:{x:1,y:0} };
    nextDir = map[d];
    running = true;
    statusEl.textContent = 'Status: Playing';
  }

  // mouse swipe for desktop / touch swipe for mobile
  let startX=0, startY=0;
  canvas.addEventListener('pointerdown', (e)=>{
    startX = e.clientX; startY = e.clientY;
  });
  canvas.addEventListener('pointerup', (e)=>{
    const dx = e.clientX - startX;
    const dy = e.clientY - startY;
    if (Math.abs(dx) < 10 && Math.abs(dy) < 10) return;
    if (Math.abs(dx) > Math.abs(dy)){
      nextDir = dx > 0 ? {x:1,y:0} : {x:-1,y:0};
    } else {
      nextDir = dy > 0 ? {x:0,y:1} : {x:0,y:-1};
    }
    running = true;
    statusEl.textContent = 'Status: Playing';
  });

  // buttons
  startBtn.addEventListener('click', () => { reset(); });
  pauseBtn.addEventListener('click', () => {
    if (!running) return;
    paused = !paused;
    statusEl.textContent = paused ? 'Status: Paused' : 'Status: Playing';
  });
  speedUp.addEventListener('click', () => { speed = Math.min(20, speed + 1); speedEl.textContent = 'Speed: ' + speed; });
  speedDown.addEventListener('click', () => { speed = Math.max(2, speed - 1); speedEl.textContent = 'Speed: ' + speed; });
  gridSelect.addEventListener('change', () => { reset(); });

  // initial
  bestEl.textContent = best;
  speedEl.textContent = 'Speed: ' + speed;
  statusEl.textContent = 'Status: Ready';
  showTouchControlsIfMobile();
  requestAnimationFrame(loop);

  // seed one-time
  reset();

})();
</script>
</body>
</html>
