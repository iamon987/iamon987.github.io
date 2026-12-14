[iamon987.html](https://github.com/user-attachments/files/36342200/iamon987.html)
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
<title>noel.js · Merry Christmas</title>
<style>
  :root{
    --pink:#ff9ed2;
    --pink-soft:#ffc7e4;
    --code-dim:#b98dab;
    --code-key:#ff7ac6;
    --code-fn:#ffd7ec;
    --code-str:#ffb0da;
    --code-com:#8a6a88;
  }
  *{box-sizing:border-box;}
  html,body{height:100%;margin:0;overflow:hidden;background:#050106;}
  body{
    font-family:'Noto Sans SC','PingFang SC','Microsoft YaHei',system-ui,sans-serif;
    background:
      radial-gradient(120% 80% at 50% 78%, rgba(110,16,84,.20) 0%, rgba(36,0,28,.09) 45%, rgba(0,0,0,0) 72%),
      radial-gradient(90% 60% at 50% 8%, rgba(70,16,72,.16) 0%, rgba(0,0,0,0) 70%),
      #050106;
    -webkit-tap-highlight-color:transparent;
    user-select:none;
  }
  #scene{position:fixed;inset:0;width:100%;height:100%;display:block;}
  .vignette{position:fixed;inset:0;pointer-events:none;
    background:radial-gradient(115% 85% at 50% 50%, rgba(0,0,0,0) 55%, rgba(0,0,0,.55) 100%);}

  /* ===== 代码面板 ===== */
  .code{
    position:fixed;left:3.6vw;top:20vh;width:min(30vw,380px);
    font-family:"SFMono-Regular",ui-monospace,Menlo,Consolas,"Courier New",monospace;
    font-size:13px;line-height:1.62;letter-spacing:.1px;
    color:var(--code-dim);pointer-events:none;z-index:3;
  }
  .code .file{
    font-size:13px;color:#f3dcea;letter-spacing:.4px;margin-bottom:6px;
    text-shadow:0 0 12px rgba(255,140,210,.55);
  }
  .code .rule{height:1px;background:linear-gradient(90deg,rgba(255,150,215,.75),rgba(255,150,215,.05));margin-bottom:9px;}
  .code .ln{display:flex;align-items:baseline;min-height:1.62em;transition:opacity .35s ease;}
  .code .ln .num{
    flex:0 0 20px;text-align:right;margin-right:10px;
    color:rgba(190,140,175,.45);font-size:12px;
  }
  .code .ln .body{flex:1 1 auto;white-space:pre-wrap;word-break:break-word;}
  .code .ln.empty .body::after{content:"\00a0";}
  .t-key{color:var(--code-key);}
  .t-var{color:#f6e6f2;}
  .t-fn{color:var(--code-fn);}
  .t-op{color:#e4c6dc;}
  .t-str{color:var(--code-str);}
  .t-com{color:var(--code-com);font-style:italic;}
  .cursor{
    display:inline-block;width:6px;height:1em;translate:0 2px;
    background:rgba(255,170,220,.85);animation:blink 1.05s steps(1) infinite;
  }
  @keyframes blink{0%,49%{opacity:1}50%,100%{opacity:0}}

  /* ===== 祝福文字 ===== */
  .greet{
    position:fixed;right:6vw;top:26vh;text-align:left;z-index:3;
    opacity:0;transform:translateY(10px);
    transition:opacity 1.6s ease,transform 1.6s ease;pointer-events:none;
  }
  .greet.on{opacity:1;transform:translateY(0);pointer-events:auto;}
  .greet h1{
    margin:0 0 14px;font-weight:400;
    font-family:'Great Vibes','Snell Roundhand','Segoe Script',cursive;
    font-size:clamp(34px,4.4vw,54px);line-height:1.05;
    color:#ffd9ee;
    text-shadow:0 0 18px rgba(255,120,200,.55),0 0 46px rgba(255,90,180,.35);
  }
  .greet .to{
    margin:0 0 16px;font-size:15px;letter-spacing:1px;color:#ffd0e8;
    text-shadow:0 0 14px rgba(255,130,200,.45);
  }
  .greet .to #toName{
    border-bottom:1px dashed rgba(255,160,215,.45);
    padding:0 2px 1px;outline:none;cursor:text;
    transition:background .25s ease,border-color .25s ease;
  }
  .greet .to #toName:hover,.greet .to #toName:focus{
    background:rgba(255,140,205,.12);border-color:rgba(255,180,225,.9);
  }
  .greet .msg{
    margin:0;font-size:13.5px;line-height:2.05;letter-spacing:.6px;
    font-family:'Noto Serif SC','Songti SC',serif;
    color:rgba(255,220,238,.9);
    text-shadow:0 0 16px rgba(255,110,190,.32);
  }

  .hint{
    position:fixed;left:0;right:0;bottom:max(2.2vh,14px);
    text-align:center;font-size:11.5px;letter-spacing:1.2px;
    color:rgba(235,180,215,.42);z-index:3;pointer-events:none;
    transition:opacity .8s ease;
  }

  .scrim{position:fixed;left:0;right:0;bottom:0;height:38vh;pointer-events:none;z-index:2;display:none;
    background:linear-gradient(180deg,rgba(5,1,6,0) 0%,rgba(5,1,6,.72) 42%,rgba(5,1,6,.95) 100%);}

  @media (max-width:820px){
    .scrim{display:block;}
    .code{left:5vw;top:3.6vh;width:72vw;font-size:8.6px;line-height:1.58;opacity:.9;}
    .code .file{font-size:9.4px;margin-bottom:4px;}
    .code .rule{margin-bottom:6px;}
    .code .ln .num{flex-basis:13px;margin-right:5px;font-size:8.2px;}
    .greet{right:auto;left:0;width:100%;top:auto;bottom:6vh;padding:0 9vw;text-align:center;}
    .greet h1{font-size:clamp(26px,8.4vw,38px);margin-bottom:10px;}
    .greet .to{font-size:13px;margin-bottom:10px;}
    .greet .msg{font-size:11.8px;line-height:1.9;}
    .hint{font-size:10px;bottom:max(1.4vh,8px);}
  }
</style>
</head>
<body>
<canvas id="scene"></canvas>
<div class="vignette"></div>
<div class="scrim"></div>

<!-- ===== 代码面板 ===== -->
<div class="code" id="code">
  <div class="file">noel.js</div>
  <div class="rule"></div>
  <div id="codeLines"></div>
</div>

<!-- ===== 祝福 ===== -->
<div class="greet" id="greet">
  <h1>Merry Christmas</h1>
  <p class="to">TO: <span id="toName" contenteditable="true" spellcheck="false">宝贝</span></p>
  <p class="msg">圣诞快乐！<br>但愿这个冬天，爱与好运同在，<br>在无法预料的未来里，<br>我们平安就好。</p>
</div>

<div class="hint" id="hint">点空白处重播</div>

<script>
(function(){
  'use strict';

  var cv = document.getElementById('scene');
  var ctx = cv.getContext('2d');
  var W = 0, H = 0, DPR = 1;

  /* ---------- 代码行数据 ---------- */
  var CODE = [
    {n:1, parts:[['t-com','// Christmas Eve']]},
    {n:2, parts:[['t-key','const '],['t-var','tree'],['t-op',' = '],['t-key','new '],['t-fn','Pine'],['t-op','();']]},
    {n:3, parts:[]},
    {n:4, parts:[['t-key','const '],['t-var','light'],['t-op',' = '],['t-fn','gift.open'],['t-op','();']]},
    {n:5, parts:[['t-key','await '],['t-fn','light.spiral'],['t-op','();']]},
    {n:6, parts:[['t-key','const '],['t-var','dust'],['t-op',' = '],['t-fn','light.scatter'],['t-op','();']]},
    {n:7, parts:[['t-key','await '],['t-fn','dust.gather'],['t-op','();']]},
    {n:8, parts:[]},
    {n:9, parts:[['t-fn','tree.formFrom'],['t-op','(dust);']]},
    {n:10, parts:[]},
    {n:11, parts:[['t-key','await '],['t-fn','dust.trace'],['t-op','(ribbon);']]},
    {n:12, parts:[['t-var','tree.tip'],['t-op',' = '],['t-fn','heart'],['t-op','(dust);']]},
    {n:13, parts:[['t-fn','write'],['t-op','("'],['t-str','Merry Christmas'],['t-op','");']]}
  ];

  var linesHost = document.getElementById('codeLines');
  var lineObjs = CODE.map(function(item, idx){
    var ln = document.createElement('div');
    ln.className = 'ln' + (item.parts.length ? '' : ' empty');
    var num = document.createElement('span');
    num.className = 'num';
    num.textContent = item.n;
    var body = document.createElement('span');
    body.className = 'body';
    ln.appendChild(num);
    ln.appendChild(body);
    linesHost.appendChild(ln);

    var parts = item.parts.map(function(p){
      var s = document.createElement('span');
      s.className = p[0];
      s.textContent = '';
      body.appendChild(s);
      return {el:s, text:p[1]};
    });
    var total = item.parts.reduce(function(a,p){return a + p[1].length;}, 0);
    return {el:ln, body:body, parts:parts, total:total, shown:-1, idx:idx};
  });
  var cursorEl = document.createElement('span');
  cursorEl.className = 'cursor';

  function setLineState(lo, count, isActive){
    if (lo.shown === count && !isActive) return;
    lo.shown = count;
    var left = count;
    for (var i=0;i<lo.parts.length;i++){
      var p = lo.parts[i];
      var take = Math.max(0, Math.min(p.text.length, left));
      left -= take;
      var t = p.text.slice(0, take);
      if (p.el.textContent !== t) p.el.textContent = t;
    }
    if (isActive && cursorEl.parentNode !== lo.body) lo.body.appendChild(cursorEl);
  }

  function renderCode(budget){
    var acc = 0;
    var active = null;
    for (var i=0;i<lineObjs.length;i++){
      var lo = lineObjs[i];
      var need = lo.total;
      if (budget >= acc + need){
        setLineState(lo, need, false);
        acc += need;
      } else {
        setLineState(lo, Math.max(0, budget - acc), true);
        active = lo;
        acc = budget;
        // 后面的行清空
        for (var j=i+1;j<lineObjs.length;j++) setLineState(lineObjs[j], 0, false);
        break;
      }
    }
    if (!active){
      var last = lineObjs[lineObjs.length-1];
      if (cursorEl.parentNode !== last.body) last.body.appendChild(cursorEl);
    }
  }
  function resetCode(){
    for (var i=0;i<lineObjs.length;i++) setLineState(lineObjs[i], 0, false);
    lineObjs[0].body.appendChild(cursorEl);
  }

  /* ---------- 场景参数 ---------- */
  var G = {};
  var particles = [];
  var snow = [];
  var ribbonPts = [];
  var heartPts = [];

  function rand(a,b){ return a + Math.random()*(b-a); }
  function clamp(v,a,b){ return v<a?a:(v>b?b:v); }
  function easeOutCubic(x){ x = clamp(x,0,1); return 1 - Math.pow(1-x,3); }
  function easeInOutQuad(x){ x = clamp(x,0,1); return x<0.5 ? 2*x*x : 1-Math.pow(-2*x+2,2)/2; }

  function treeRadiusAt(h){
    // h: 距底面高度
    var f = clamp(h / G.treeH, 0, 1);
    var r = G.R * Math.pow(1 - f, 0.70);
    var tiers = 9;
    var tf = ((f * tiers) % 1);
    r *= 0.78 + 0.22 * Math.pow(tf, 0.5);
    r *= 1 + 0.16 * Math.pow(f, 4);
    return r;
  }

  function build(){
    if (W < 820){
      G.treeH = Math.max(220, Math.min(H*0.44, W*1.0));
      G.baseY = H*0.74;
      G.cx = W*0.5;
    } else {
      G.treeH = Math.max(240, Math.min(H*0.62, W*1.05));
      G.baseY = H*0.85;
      G.cx = W*0.5 + Math.min(W*0.02, 30);
    }
    G.R = G.treeH*0.40;

    var N = Math.round(clamp(W*H/40, 5200, 26000));
    particles = new Array(N);
    for (var i=0;i<N;i++){
      // 高度：偏底部密集
      var f = Math.pow(Math.random(), 1.55);      // 0=底部 1=顶部
      var h = f * G.treeH;
      var rMax = treeRadiusAt(h);
      var shell = Math.random() < 0.78 ? rand(0.86, 1.0) : rand(0.1, 0.86);
      var rr = rMax * shell;
      var a = Math.random()*Math.PI*2;
      var zs = Math.sin(a)*rr;
      var depth = (zs / G.R + 1) / 2;              // 0 后 1 前
      var tx = G.cx + Math.cos(a)*rr;
      var lowFade = h < G.treeH*0.09 ? 0.35 + 0.65*(h/(G.treeH*0.09)) : 1;
      var ty = G.baseY - h + zs*0.045 + (h < G.treeH*0.09 ? rand(-7,7) : 0);
      var hue = rand(300, 334);
      var light = 60 + depth*20 + rand(-5,6);
      var sat = 72 + rand(0,24);
      var white = Math.random() < 0.13 ? 1 : 0;
      var col = white ? 'rgb(255,'+Math.round(240+rand(0,15))+',253)'
                      : hsl(hue, sat, light);
      particles[i] = {
        tx: tx, ty: ty,
        sx: G.cx + rand(-0.55,0.55)*W,
        sy: G.baseY - rand(-0.10,0.95)*G.treeH,
        delay: rand(0.95, 2.55),
        dur: rand(1.3, 2.2),
        size: Math.random() < 0.06 ? rand(1.6,2.6) : rand(0.7,1.35),
        col: col,
        alpha: (0.35 + depth*0.55 + rand(0,0.15)) * lowFade,
        phase: Math.random()*Math.PI*2,
        speed: rand(0.6, 2.1)
      };
    }

    // 丝带（螺旋）
    ribbonPts = [];
    var turns = 4.8, M = 900;
    for (var k=0;k<M;k++){
      var s = k/(M-1);
      var h = G.treeH*(0.10 + 0.85*s);
      var rr = treeRadiusAt(h)*0.99;
      var ang = s*Math.PI*2*turns + 0.6;
      ribbonPts.push({
        x: G.cx + Math.cos(ang)*rr,
        y: G.baseY - h + Math.sin(ang)*rr*0.05,
        s: s
      });
    }

    // 心形（树顶）
    heartPts = [];
    var hs = G.treeH*0.085;
    var hy = G.baseY - G.treeH - hs*0.30;
    for (var q=0;q<260;q++){
      var ang2 = Math.random()*Math.PI*2;
      var k2 = 0.80 + 0.20*Math.random();
      var hx = 16*Math.pow(Math.sin(ang2),3);
      var hyy = 13*Math.cos(ang2) - 5*Math.cos(2*ang2) - 2*Math.cos(3*ang2) - Math.cos(4*ang2);
      heartPts.push({
        x: G.cx + hx*hs/16*k2,
        y: hy - hyy*hs/16*k2,
        phase: Math.random()*Math.PI*2
      });
    }

    // 雪
    snow = [];
    var SN = Math.round(clamp(W*H/4200, 90, 320));
    for (var s2=0;s2<SN;s2++){
      snow.push({
        x: Math.random()*W, y: Math.random()*H,
        r: rand(0.5,1.7), vy: rand(4,16), vx: rand(-5,5),
        phase: Math.random()*Math.PI*2, a: rand(0.15,0.6)
      });
    }

    // 离屏光晕画布
    bloom.width = Math.max(1, Math.round(W*0.34));
    bloom.height = Math.max(1, Math.round(H*0.34));
  }

  function hsl(h,s,l){
    h = ((h%360)+360)%360; s = clamp(s,0,100); l = clamp(l,0,100);
    return 'hsl(' + h.toFixed(0) + ',' + s.toFixed(0) + '%,' + l.toFixed(0) + '%)';
  }

  /* ---------- 绘制 ---------- */
  var bloom = document.createElement('canvas');
  var bctx = bloom.getContext('2d');

  function drawGroundGlow(t){
    var on = easeOutCubic((t-2.6)/3.0);
    if (on <= 0) return;
    var rw = G.R*2.35, rh = G.R*0.72;
    var g = ctx.createRadialGradient(G.cx, G.baseY + G.R*0.10, 0, G.cx, G.baseY + G.R*0.10, rw);
    g.addColorStop(0, 'rgba(255,110,195,' + (0.20*on).toFixed(3) + ')');
    g.addColorStop(0.42, 'rgba(200,60,160,' + (0.09*on).toFixed(3) + ')');
    g.addColorStop(1, 'rgba(120,10,90,0)');
    ctx.save();
    ctx.translate(G.cx, G.baseY + G.R*0.10);
    ctx.scale(1, rh/rw);
    ctx.translate(-G.cx, -(G.baseY + G.R*0.10));
    ctx.fillStyle = g;
    ctx.beginPath();
    ctx.arc(G.cx, G.baseY + G.R*0.10, rw, 0, Math.PI*2);
    ctx.fill();
    ctx.restore();
  }

  function drawParticles(t){
    ctx.globalCompositeOperation = 'lighter';
    for (var i=0;i<particles.length;i++){
      var p = particles[i];
      var k = easeOutCubic((t - p.delay)/p.dur);
      var x, y;
      if (k <= 0){
        x = p.sx + Math.sin(t*0.55 + p.phase)*10;
        y = p.sy + Math.cos(t*0.42 + p.phase)*8;
      } else if (k >= 1){
        // 微呼吸
        x = p.tx + Math.sin(t*0.7 + p.phase)*0.6;
        y = p.ty + Math.cos(t*0.6 + p.phase)*0.6;
      } else {
        x = p.sx + (p.tx - p.sx)*k;
        y = p.sy + (p.ty - p.sy)*k;
        x += Math.sin(t*1.6 + p.phase)*6*(1-k);
        y += Math.cos(t*1.3 + p.phase)*6*(1-k);
      }
      var tw = 0.62 + 0.38*Math.sin(t*p.speed + p.phase);
      var a = p.alpha * (k <= 0 ? 0.55 : 1) * tw;
      if (a <= 0.02) continue;
      ctx.globalAlpha = a > 1 ? 1 : a;
      ctx.fillStyle = p.col;
      ctx.fillRect(x, y, p.size, p.size);
    }
    ctx.globalAlpha = 1;
  }

  function drawRibbon(t){
    var prog = easeInOutQuad((t - 3.1)/2.6);
    if (prog <= 0) return;
    var n = Math.floor(ribbonPts.length * prog);
    ctx.globalCompositeOperation = 'lighter';
    for (var i=0;i<n;i++){
      var p = ribbonPts[i];
      var fade = 1 - Math.pow(i/ribbonPts.length, 3)*0.35;
      var tw = 0.75 + 0.25*Math.sin(t*3.4 + i*0.35);
      ctx.globalAlpha = 0.34*fade*tw;
      ctx.fillStyle = 'rgba(255,140,210,1)';
      ctx.fillRect(p.x-0.6, p.y-0.6, 2.2, 2.2);
      ctx.globalAlpha = 0.12*fade*tw;
      ctx.fillStyle = 'rgba(255,235,250,1)';
      ctx.fillRect(p.x-2.0, p.y-2.0, 5.0, 5.0);
    }
    ctx.globalAlpha = 1;
  }

  function drawHeart(t){
    var prog = easeOutCubic((t - 5.0)/1.2);
    if (prog <= 0) return;
    ctx.globalCompositeOperation = 'lighter';
    for (var i=0;i<heartPts.length;i++){
      var p = heartPts[i];
      var tw = 0.7 + 0.3*Math.sin(t*4.2 + p.phase);
      ctx.globalAlpha = prog * (0.55 + 0.4*tw);
      ctx.fillStyle = i%4===0 ? 'rgba(255,240,250,1)' : 'rgba(255,140,205,1)';
      var s = 1.2 + (i%5===0 ? 1.2 : 0);
      ctx.fillRect(p.x - s/2, p.y - s/2, s, s);
    }
    ctx.globalAlpha = 1;
  }

  function drawGift(t){
    var prog = easeOutCubic((t - 4.4)/1.1);
    if (prog <= 0) return;
    var gx = G.cx, gy = G.baseY + G.R*0.10;
    var bw = G.treeH*0.078*prog, bh = bw*0.74;
    ctx.save();
    ctx.globalCompositeOperation = 'lighter';
    // 光晕
    var g = ctx.createRadialGradient(gx, gy, 0, gx, gy, bw*3.2);
    g.addColorStop(0,'rgba(255,150,210,'+(0.30*prog).toFixed(3)+')');
    g.addColorStop(1,'rgba(255,150,210,0)');
    ctx.fillStyle = g;
    ctx.beginPath(); ctx.arc(gx, gy, bw*3.2, 0, Math.PI*2); ctx.fill();
    // 盒体
    ctx.globalAlpha = 0.26*prog;
    ctx.fillStyle = 'rgba(255,190,230,1)';
    ctx.fillRect(gx-bw/2, gy-bh, bw, bh);
    ctx.globalAlpha = 0.55*prog;
    ctx.fillStyle = 'rgba(255,255,255,.9)';
    ctx.fillRect(gx-bw*0.06, gy-bh, bw*0.12, bh);
    ctx.fillRect(gx-bw/2, gy-bh*0.56, bw, bh*0.10);
    // 蝴蝶结
    ctx.strokeStyle = 'rgba(255,235,248,.95)';
    ctx.lineWidth = Math.max(1, bw*0.05);
    ctx.beginPath();
    ctx.ellipse(gx-bw*0.16, gy-bh*1.06, bw*0.16, bw*0.11, -0.5, 0, Math.PI*2);
    ctx.ellipse(gx+bw*0.16, gy-bh*1.06, bw*0.16, bw*0.11, 0.5, 0, Math.PI*2);
    ctx.stroke();
    ctx.restore();
    ctx.globalAlpha = 1;
  }

  function drawSnow(t, dt){
    ctx.globalCompositeOperation = 'lighter';
    for (var i=0;i<snow.length;i++){
      var s = snow[i];
      s.y += s.vy*dt;
      s.x += Math.sin(t*0.5 + s.phase)*6*dt + s.vx*dt;
      if (s.y > H+4){ s.y = -4; s.x = Math.random()*W; }
      if (s.x < -6) s.x = W+4;
      if (s.x > W+6) s.x = -4;
      var tw = 0.55 + 0.45*Math.sin(t*1.6 + s.phase);
      ctx.globalAlpha = s.a*tw;
      ctx.fillStyle = 'rgba(255,225,245,1)';
      ctx.fillRect(s.x, s.y, s.r, s.r);
    }
    ctx.globalAlpha = 1;
  }

  function drawBloom(){
    if (!bctx.filter) { /* 不支持 filter 就跳过光晕 */ }
    bctx.setTransform(1,0,0,1,0,0);
    bctx.clearRect(0,0,bloom.width,bloom.height);
    bctx.filter = 'blur(3px)';
    bctx.drawImage(cv, 0, 0, bloom.width, bloom.height);
    bctx.filter = 'none';
    ctx.setTransform(DPR,0,0,DPR,0,0);
    ctx.globalCompositeOperation = 'lighter';
    ctx.globalAlpha = 0.55;
    ctx.drawImage(bloom, 0, 0, W, H);
    ctx.globalAlpha = 1;
    ctx.globalCompositeOperation = 'source-over';
  }

  /* ---------- 主循环 ---------- */
  var t0 = performance.now();
  var lastTs = t0;
  var codeStart = 2.9;
  var typingOn = false;
  var greetEl = document.getElementById('greet');

  function reset(){
    t0 = performance.now();
    lastTs = t0;
    typingOn = false;
    resetCode();
    greetEl.classList.remove('on');
  }

  function loop(ts){
    var t = (ts - t0)/1000;
    var dt = Math.min(0.05, (ts - lastTs)/1000);
    lastTs = ts;

    ctx.setTransform(DPR,0,0,DPR,0,0);
    ctx.clearRect(0,0,W,H);

    drawGroundGlow(t);
    drawParticles(t);
    drawRibbon(t);
    drawGift(t);
    drawHeart(t);
    drawSnow(t, dt);
    drawBloom();

    // 代码打字
    if (t > codeStart){
      if (!typingOn){ typingOn = true; }
      var charsPerSec = 34;
      var budget = Math.max(0, (t - codeStart) * charsPerSec);
      renderCode(budget);
    }
    if (t > 5.6 && !greetEl.classList.contains('on')) greetEl.classList.add('on');

    requestAnimationFrame(loop);
  }

  /* ---------- 尺寸 ---------- */
  var resizeTimer = null;
  function applySize(){
    W = window.innerWidth;
    H = window.innerHeight;
    DPR = Math.min(window.devicePixelRatio || 1, 2);
    cv.width = Math.round(W*DPR);
    cv.height = Math.round(H*DPR);
    cv.style.width = W + 'px';
    cv.style.height = H + 'px';
    ctx.setTransform(DPR,0,0,DPR,0,0);
    build();
  }
  function onResize(){
    clearTimeout(resizeTimer);
    resizeTimer = setTimeout(function(){
      applySize();
      reset();
    }, 220);
  }

  /* ---------- 交互 ---------- */
  document.addEventListener('click', function(e){
    if (e.target && (e.target.id === 'toName' || e.target.closest && e.target.closest('#toName'))) return;
    if (e.target && e.target.tagName === 'A') return;
    if (e.target && e.target.getAttribute && e.target.getAttribute('contenteditable') === 'true') return;
    reset();
  });
  // 改名后回车结束编辑
  document.getElementById('toName').addEventListener('keydown', function(e){
    if (e.key === 'Enter'){ e.preventDefault(); this.blur(); }
  });

  applySize();
  resetCode();
  requestAnimationFrame(function(ts){
    t0 = ts; lastTs = ts;
    requestAnimationFrame(loop);
  });
  window.addEventListener('resize', onResize);
  window.addEventListener('orientationchange', onResize);
})();
</script>
</body>
</html>
