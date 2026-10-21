* Welcome to the tetris-game wiki!
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>俄罗斯方块</title>
<style>
* { box-sizing: border-box; }
body {
  margin: 0; background: #101827; color: white;
  font-family: system-ui, sans-serif; text-align: center;
  padding: 16px 8px; user-select: none;
}
h1 { margin: 4px 0 12px; font-size: 27px; }
.info {
  display: flex; justify-content: center; gap: 28px;
  margin: 10px auto; font-size: 17px;
}
.info b { color: #55e6c1; }
canvas {
  display: block; width: min(92vw, 300px); height: auto;
  margin: 12px auto; background: #080e19;
  border: 2px solid #38465d; border-radius: 5px;
}
button {
  background: #26364f; color: white; border: 1px solid #536985;
  border-radius: 12px; padding: 13px 17px; font-size: 18px;
  touch-action: manipulation; cursor: pointer;
}
button:active { background: #436080; }
.controls {
  display: grid; grid-template-columns: repeat(3, 72px);
  justify-content: center; gap: 9px; margin: 14px auto;
}
.controls button { padding: 15px 0; font-size: 23px; }
.actions { display:flex; justify-content:center; gap:10px; margin: 12px; }
.tip { color: #b8c6d9; font-size: 13px; line-height: 1.8; }
</style>
</head>
<body>
<h1>🧱 俄罗斯方块</h1>

<div class="info">
  <span>得分：<b id="score">0</b></span>
  <span>消行：<b id="lines">0</b></span>
</div>

<canvas id="game" width="300" height="600"></canvas>

<div class="actions">
  <button id="start">开始 / 重开</button>
  <button id="pause">暂停</button>
</div>

<div class="controls">
  <button data-action="rotate">↻</button>
  <button data-action="up">⬆</button>
  <button data-action="drop">⤓</button>
  <button data-action="left">⬅</button>
  <button data-action="down">⬇</button>
  <button data-action="right">➡</button>
</div>

<p class="tip">
  键盘：← → 移动，↑ 旋转，↓ 加速，空格直接落下<br>
  P 暂停，R 重新开始。手机可点击上方按钮。
</p>

<script>
const canvas = document.getElementById("game");
const ctx = canvas.getContext("2d");
const COLS = 10, ROWS = 20, SIZE = 30;

const shapes = [
  { color:"#38d9f5", matrix:[[1,1,1,1]] },
  { color:"#f9d65c", matrix:[[1,1],[1,1]] },
  { color:"#b18cff", matrix:[[0,1,0],[1,1,1]] },
  { color:"#5b9dff", matrix:[[1,0,0],[1,1,1]] },
  { color:"#ffad5a", matrix:[[0,0,1],[1,1,1]] },
  { color:"#65e58b", matrix:[[0,1,1],[1,1,0]] },
  { color:"#ff6e87", matrix:[[1,1,0],[0,1,1]] }
];

let board, piece, score, lines, running, paused, gameOver;
let lastTime = 0, dropCounter = 0;

function emptyBoard() {
  return Array.from({length:ROWS}, () => Array(COLS).fill(0));
}

function newPiece() {
  const s = shapes[Math.floor(Math.random() * shapes.length)];
  piece = {
    matrix: s.matrix.map(row => row.slice()),
    color: s.color,
    x: Math.floor((COLS - s.matrix[0].length) / 2),
    y: 0
  };
  if (collides(piece.matrix, piece.x, piece.y)) {
    running = false;
    gameOver = true;
  }
}

function collides(matrix, x, y) {
  for (let r=0; r<matrix.length; r++) {
    for (let c=0; c<matrix[r].length; c++) {
      if (!matrix[r][c]) continue;
      const nx=x+c, ny=y+r;
      if (nx<0 || nx>=COLS || ny>=ROWS) return true;
      if (ny>=0 && board[ny][nx]) return true;
    }
  }
  return false;
}

function merge() {
  piece.matrix.forEach((row,r) => row.forEach((v,c) => {
    if (v && piece.y+r>=0) {
      board[piece.y+r][piece.x+c] = piece.color;
    }
  }));

  let cleared = 0;
  for (let r=ROWS-1; r>=0; r--) {
    if (board[r].every(cell => cell !== 0)) {
      board.splice(r,1);
      board.unshift(Array(COLS).fill(0));
      cleared++;
      r++;
    }
  }
  if (cleared) {
    const points = [0,100,300,500,800];
    score += points[cleared] || cleared*200;
    lines += cleared;
    document.getElementById("score").textContent = score;
    document.getElementById("lines").textContent = lines;
  }
  newPiece();
}

function move(dx,dy) {
  if (!running || paused || gameOver) return;
  if (!collides(piece.matrix, piece.x+dx, piece.y+dy)) {
    piece.x += dx;
    piece.y += dy;
    return true;
  }
  if (dy > 0) merge();
  return false;
}

function rotate() {
  if (!running || paused || gameOver) return;
  const m = piece.matrix;
  const rotated = m[0].map((_,i) =>
    m.map(row => row[i]).reverse()
  );
  for (const offset of [0,-1,1,-2,2]) {
    if (!collides(rotated,piece.x+offset,piece.y)) {
      piece.matrix = rotated;
      piece.x += offset;
      return;
    }
  }
}

function hardDrop() {
  if (!running || paused || gameOver) return;
  while (!collides(piece.matrix,piece.x,piece.y+1)) {
    piece.y++;
    score += 2;
  }
  document.getElementById("score").textContent = score;
  merge();
  draw();
}

function drawCell(x,y,color) {
  ctx.fillStyle = color;
  ctx.fillRect(x*SIZE+1,y*SIZE+1,SIZE-2,SIZE-2);
  ctx.fillStyle = "rgba(255,255,255,.18)";
  ctx.fillRect(x*SIZE+3,y*SIZE+3,SIZE-6,3);
}

function draw() {
  ctx.fillStyle="#080e19";
  ctx.fillRect(0,0,canvas.width,canvas.height);

  ctx.strokeStyle="#172437";
  ctx.lineWidth=1;
  for(let x=0;x<=COLS;x++){
    ctx.beginPath();ctx.moveTo(x*SIZE,0);
    ctx.lineTo(x*SIZE,canvas.height);ctx.stroke();
  }
  for(let y=0;y<=ROWS;y++){
    ctx.beginPath();ctx.moveTo(0,y*SIZE);
    ctx.lineTo(canvas.width,y*SIZE);ctx.stroke();
  }

  board.forEach((row,y)=>row.forEach((v,x)=>{
    if(v) drawCell(x,y,v);
  }));

  if(piece){
    piece.matrix.forEach((row,r)=>row.forEach((v,c)=>{
      if(v && piece.y+r>=0) drawCell(piece.x+c,piece.y+r,piece.color);
    }));
  }

  if(paused || gameOver || !running){
    ctx.fillStyle="rgba(0,0,0,.72)";
    ctx.fillRect(0,0,canvas.width,canvas.height);
    ctx.textAlign="center";
    ctx.fillStyle="#ffffff";
    ctx.font="bold 27px sans-serif";
    ctx.fillText(gameOver?"游戏结束":paused?"已暂停":"准备开始",150,270);
    ctx.font="16px sans-serif";
    ctx.fillStyle="#55e6c1";
    ctx.fillText(gameOver?"点击开始重新挑战":"点击开始按钮",150,310);
  }
}

function startGame() {
  board=emptyBoard();
  score=0; lines=0;
  running=true; paused=false; gameOver=false;
  dropCounter=0; lastTime=performance.now();
  document.getElementById("score").textContent=0;
  document.getElementById("lines").textContent=0;
  newPiece();
  draw();
}

function update(time=0) {
  const delta = time-lastTime;
  lastTime=time;
  if(running && !paused && !gameOver){
    dropCounter+=delta;
    const speed=Math.max(100,700-lines*20);
    if(dropCounter>speed){
      move(0,1);
      dropCounter=0;
    }
  }
  draw();
  requestAnimationFrame(update);
}

function act(action) {
  if(action==="start"){startGame();return;}
  if(action==="pause"){
    if(running && !gameOver) paused=!paused;
    draw();return;
  }
  if(!running || paused || gameOver) return;
  if(action==="left") move(-1,0);
  if(action==="right") move(1,0);
  if(action==="down") {move(0,1);score+=1;
    document.getElementById("score").textContent=score;}
  if(action==="up" || action==="rotate") rotate();
  if(action==="drop") hardDrop();
  draw();
}

document.getElementById("start").addEventListener("click",()=>act("start"));
document.getElementById("pause").addEventListener("click",()=>act("pause"));

document.querySelectorAll("[data-action]").forEach(btn=>{
  btn.addEventListener("click",()=>act(btn.dataset.action));
});

document.addEventListener("keydown",e=>{
  const keys={
    ArrowLeft:"left",ArrowRight:"right",ArrowDown:"down",
    ArrowUp:"rotate"," ":"drop",p:"pause",P:"pause",
    r:"start",R:"start"
  };
  if(keys[e.key]){
    e.preventDefault();
    act(keys[e.key]);
  }
});

let repeatTimer;
document.querySelectorAll('[data-action="left"],[data-action="right"],[data-action="down"]')
.forEach(btn=>{
  btn.addEventListener("pointerdown",()=>{
    clearInterval(repeatTimer);
    const action=btn.dataset.action;
    repeatTimer=setInterval(()=>act(action),110);
  });
  ["pointerup","pointercancel","pointerleave"].forEach(evt=>
    btn.addEventListener(evt,()=>clearInterval(repeatTimer))
  );
});

startGame();
requestAnimationFrame(update);
</script>
</body>
</html>