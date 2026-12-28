<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
<meta name="format-detection" content="telephone=no">
<title>飞机大作战</title>
<style>
  * { margin:0; padding:0; box-sizing:border-box; user-select:none; -webkit-tap-highlight-color:transparent; }
  html, body { width:100%; height:100%; overflow:hidden; background:#0a0f1e;
    font-family: system-ui, -apple-system, 'PingFang SC', 'Microsoft YaHei', sans-serif; }
  body { display:flex; flex-direction:column; align-items:center; justify-content:center; }
  #wrap { position:relative; width:100%; max-width:420px; padding:8px; }
  canvas { display:block; width:100%; height:auto; border-radius:16px;
    background: radial-gradient(circle at 50% 30%, #1b253b, #0b0f17);
    box-shadow: 0 0 0 2px #3e4b66, 0 10px 25px #000;
    touch-action:none; }
  .hud { display:flex; justify-content:space-between; align-items:center;
    margin-top:10px; padding:0 6px; color:#b7e1fa; font-weight:700; }
  .score { background:#1e2a3a; padding:6px 16px; border-radius:40px;
    border:1px solid #3e5f7a; font-size:1.2rem; color:#f0fcb0; }
  .btn { background:#29384b; border:none; border-radius:40px; padding:6px 18px;
    color:#ddf2ff; font-weight:700; font-size:1rem; border:1px solid #4e6e8c;
    box-shadow: 0 5px 0 #0c111c; transition: .07s; }
  .btn:active { transform:translateY(4px); box-shadow:0 1px 0 #0c111c; }
  .tip { color:#6996b9; font-size:.75rem; text-align:center; margin-top:6px; opacity:.8; }
  .overlay { position:absolute; inset:0; display:none; align-items:center; justify-content:center;
    flex-direction:column; background:rgba(5,8,16,.82); border-radius:16px; color:#fff; }
  .overlay.show { display:flex; }
  .overlay h1 { font-size:2rem; color:#ff6b6b; text-shadow:0 0 20px #ff0000; margin-bottom:10px; }
  .overlay p { color:#ccc; margin-bottom:18px; }
  .overlay button { background:#3ccf7e; color:#082010; border:none; border-radius:40px;
    padding:12px 36px; font-size:1.1rem; font-weight:800; box-shadow:0 6px 0 #1a7a44; }
  .overlay button:active { transform:translateY(4px); box-shadow:0 2px 0 #1a7a44; }
</style>
</head>
<body>
<div id="wrap">
  <canvas id="cv" width="360" height="600"></canvas>
  <div class="hud">
    <div class="score">💥 <span id="score">0</span></div>
    <button class="btn" id="restart">↺ 重启</button>
  </div>
  <div class="tip">👆 触摸/拖动控制飞机 · 自动开火</div>
  <div class="overlay" id="overlay">
    <h1>GAME OVER</h1>
    <p>你的得分：<span id="finalScore">0</span></p>
    <button id="again">再来一局</button>
  </div>
</div>

<script>
(function(){
  const cv = document.getElementById('cv');
  const ctx = cv.getContext('2d');
  const CW = 360, CH = 600;
  const scoreEl = document.getElementById('score');
  const overlay = document.getElementById('overlay');
  const finalScoreEl = document.getElementById('finalScore');

  let active = true, score = 0;
  let bullets = [], enemies = [], particles = [];
  let bulletCd = 0, spawnCd = 0;

  const player = { x: CW/2-16, y: CH-100, w:32, h:32, tx:CW/2-16, ty:CH-100, hp:3, inv:0 };

  function reset(){
    active = true; score = 0; scoreEl.textContent = 0;
    bullets = []; enemies = []; particles = [];
    bulletCd = 0; spawnCd = 0;
    player.x = CW/2-16; player.y = CH-100;
    player.tx = CW/2-16; player.ty = CH-100;
    player.hp = 3; player.inv = 0;
    overlay.classList.remove('show');
  }

  function spawnEnemy(){
    const w = 30, h = 30;
    const x = Math.random()*(CW - w*2) + w;
    enemies.push({ x:x-w/2, y:-h, w, h, vy: 2.2 + Math.random()*1.2 });
  }

  function boom(cx, cy, n=12){
    for(let i=0;i<n;i++){
      const a = Math.random()*Math.PI*2, s = 1+Math.random()*5;
      particles.push({ x:cx, y:cy, vx:Math.cos(a)*s, vy:Math.sin(a)*s,
        life:1, size:2+Math.random()*5,
        color:`hsl(${20+Math.random()*40},100%,65%)` });
    }
  }

  function hit(a,b){
    return a.x < b.x+b.w && a.x+a.w > b.x && a.y < b.y+b.h && a.y+a.h > b.y;
  }

  function update(){
    if(!active) return;

    // 玩家平滑跟随
    player.x += (player.tx - player.x) * 0.35;
    player.y += (player.ty - player.y) * 0.35;
    player.x = Math.min(Math.max(player.x,0), CW-player.w);
    player.y = Math.min(Math.max(player.y,0), CH-player.h);
    if(player.inv>0) player.inv--;

    // 自动开火
    if(bulletCd <= 0){
      bullets.push({ x: player.x+player.w/2-4, y: player.y-8, w:8, h:16, vy:-8 });
      bulletCd = 10;
    } else bulletCd--;

    // 子弹移动
    for(let i=bullets.length-1;i>=0;i--){
      const b = bullets[i]; b.y += b.vy;
      if(b.y+b.h < 0) bullets.splice(i,1);
    }

    // 敌人生成
    spawnCd++;
    if(spawnCd >= 28){ spawnCd = 0; spawnEnemy(); }

    // 敌人移动
    for(let i=enemies.length-1;i>=0;i--){
      const e = enemies[i]; e.y += e.vy;
      if(e.y > CH+30) enemies.splice(i,1);
    }

    // 子弹打敌人
    for(let i=bullets.length-1;i>=0;i--){
      const b = bullets[i]; let used = false;
      for(let j=enemies.length-1;j>=0;j--){
        const e = enemies[j];
        if(hit({x:b.x,y:b.y,w:b.w,h:b.h}, e)){
          boom(e.x+e.w/2, e.y+e.h/2, 12);
          enemies.splice(j,1);
          used = true; score += 10; scoreEl.textContent = score;
          break;
        }
      }
      if(used) bullets.splice(i,1);
    }

    // 玩家撞敌人
    if(player.inv <= 0){
      for(let i=enemies.length-1;i>=0;i--){
        const e = enemies[i];
        if(hit({x:player.x,y:player.y,w:player.w,h:player.h}, e)){
          player.hp--; player.inv = 40;
          boom(player.x+player.w/2, player.y+player.h/2, 18);
          enemies.splice(i,1);
          if(player.hp <= 0){
            active = false;
            boom(player.x+player.w/2, player.y+player.h/2, 35);
            finalScoreEl.textContent = score;
            overlay.classList.add('show');
          }
          break;
        }
      }
    }

    // 粒子
    for(let i=particles.length-1;i>=0;i--){
      const p = particles[i];
      p.x += p.vx; p.y += p.vy; p.life -= 0.02;
      if(p.life <= 0) particles.splice(i,1);
    }
  }

  function draw(){
    ctx.clearRect(0,0,CW,CH);

    // 星空
    for(let i=0;i<50;i++){
      const sx = (i*37)%CW;
      const sy = (i*73 + Date.now()*0.01)%CH;
      ctx.beginPath();
      ctx.arc(sx, sy, 1+(i%3), 0, Math.PI*2);
      ctx.fillStyle = `rgba(255,240,200,${0.25+Math.sin(Date.now()*0.001+i)*0.1})`;
      ctx.fill();
    }

    // 子弹
    ctx.shadowColor = '#ffd966'; ctx.shadowBlur = 12;
    ctx.fillStyle = '#f0e68c';
    for(const b of bullets){ ctx.fillRect(b.x,b.y,b.w,b.h); }

    // 敌人
    ctx.shadowColor = '#ff4d4d'; ctx.shadowBlur = 12;
    for(const e of enemies){
      ctx.fillStyle = '#c02b2b';
      ctx.beginPath();
      ctx.ellipse(e.x+e.w/2, e.y+e.h/2, e.w/2, e.h/2, 0, 0, Math.PI*2);
      ctx.fill();
      ctx.fillStyle = '#a01a1a';
      ctx.beginPath();
      ctx.moveTo(e.x+e.w/2, e.y+e.h/2-4);
      ctx.lineTo(e.x-2, e.y+e.h/2+6);
      ctx.lineTo(e.x+10, e.y+e.h/2+8);
      ctx.fill();
      ctx.beginPath();
      ctx.moveTo(e.x+e.w/2, e.y+e.h/2-4);
      ctx.lineTo(e.x+e.w+2, e.y+e.h/2+6);
      ctx.lineTo(e.x+e.w-10, e.y+e.h/2+8);
      ctx.fill();
    }

    // 玩家
    ctx.shadowColor = '#8effb2'; ctx.shadowBlur = 16;
    ctx.fillStyle = '#3ccf7e';
    ctx.beginPath();
    ctx.ellipse(player.x+player.w/2, player.y+player.h/2, player.w/2, player.h/2, 0, 0, Math.PI*2);
    ctx.fill();
    ctx.fillStyle = '#2aa85a';
    ctx.beginPath();
    ctx.moveTo(player.x+player.w/2, player.y+player.h/2-6);
    ctx.lineTo(player.x-4, player.y+player.h/2+12);
    ctx.lineTo(player.x+10, player.y+player.h/2+12);
    ctx.fill();
    ctx.beginPath();
    ctx.moveTo(player.x+player.w/2, player.y+player.h/2-6);
    ctx.lineTo(player.x+player.w+4, player.y+player.h/2+12);
    ctx.lineTo(player.x+player.w-10, player.y+player.h/2+12);
    ctx.fill();
    ctx.fillStyle = '#b3ffd9';
    ctx.beginPath();
    ctx.arc(player.x+player.w/2, player.y+player.h/2-4, 5, 0, Math.PI*2);
    ctx.fill();

    // 无敌闪烁
    if(player.inv > 0 && Math.floor(Date.now()/100)%2 === 0){
      ctx.globalAlpha = 0.5; ctx.fillStyle = '#fff';
      ctx.beginPath();
      ctx.ellipse(player.x+player.w/2, player.y+player.h/2, player.w/2, player.h/2, 0, 0, Math.PI*2);
      ctx.fill();
      ctx.globalAlpha = 1;
    }

    // 粒子
    for(const p of particles){
      ctx.shadowBlur = 12; ctx.shadowColor = p.color;
      ctx.fillStyle = p.color; ctx.globalAlpha = p.life;
      ctx.beginPath(); ctx.arc(p.x,p.y,p.size,0,Math.PI*2); ctx.fill();
    }
    ctx.globalAlpha = 1; ctx.shadowBlur = 0;

    // 生命值
    ctx.font = 'bold 20px system-ui';
    ctx.shadowBlur = 10; ctx.shadowColor = '#ff0000';
    for(let i=0;i<player.hp;i++){
      ctx.fillText('❤️', 12 + i*28, 46);
    }
    ctx.shadowBlur = 0;
  }

  function loop(){ update(); draw(); requestAnimationFrame(loop); }

  // 触摸控制
  function touchMove(e){
    e.preventDefault();
    if(!active) return;
    const rect = cv.getBoundingClientRect();
    const t = e.touches[0]; if(!t) return;
    const sx = CW / rect.width, sy = CH / rect.height;
    let cx = (t.clientX - rect.left) * sx;
    let cy = (t.clientY - rect.top) * sy;
    cx = Math.min(Math.max(cx,0), CW);
    cy = Math.min(Math.max(cy,0), CH);
    player.tx = Math.min(Math.max(cx - player.w/2, 0), CW - player.w);
    player.ty = Math.min(Math.max(cy - player.h/2, 0), CH - player.h);
  }
  cv.addEventListener('touchstart', touchMove, {passive:false});
  cv.addEventListener('touchmove', touchMove, {passive:false});
  cv.addEventListener('touchend', e=>e.preventDefault(), {passive:false});

  // 鼠标（调试用）
  cv.addEventListener('mousemove', e=>{
    if(!active) return;
    const rect = cv.getBoundingClientRect();
    const sx = CW/rect.width, sy = CH/rect.height;
    player.tx = Math.min(Math.max((e.clientX-rect.left)*sx - player.w/2, 0), CW-player.w);
    player.ty = Math.min(Math.max((e.clientY-rect.top)*sy - player.h/2, 0), CH-player.h);
  });

  document.getElementById('restart').addEventListener('click', reset);
  document.getElementById('again').addEventListener('click', reset);

  reset();
  loop();
})();
</script>
</body>
</html>
