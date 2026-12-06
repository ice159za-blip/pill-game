<!DOCTYPE html>
<html lang="th">
<head>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@400;500;600;700&family=Mali:wght@400;500;600;700&display=swap" rel="stylesheet">
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover, maximum-scale=1, user-scalable=no">
<title>Pill & Chill · Pill Sort</title>
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="mobile-web-app-capable" content="yes">

<style>
/* ===== ตัวแปรสี: แก้ที่นี่ที่เดียว สีทั้งหน้าเปลี่ยนตาม ===== */
:root{--bg:#e9f0f3;--ink:#1f2f36;--soft:#5f747d;--card:#ffffff;--line:#c3d2d8;--accent:#0f9bb0;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
html{scroll-padding-top:env(safe-area-inset-top,0px);background:#dbe7ec}
*{box-sizing:border-box}
/* พื้นหลังหน้าเว็บ: เส้นตารางจาง ๆ เหมือนกระดาษแลป */
body{touch-action:manipulation;-webkit-user-select:none;user-select:none;-webkit-touch-callout:none;-webkit-tap-highlight-color:transparent;margin:0;color:var(--ink);font-family:'Fredoka','Mali',system-ui,sans-serif;display:flex;flex-direction:column;align-items:center;gap:14px;padding:18px 14px 28px;
background:linear-gradient(rgba(15,155,176,.07) 1px,transparent 1px) 0 0/28px 28px,linear-gradient(90deg,rgba(15,155,176,.07) 1px,transparent 1px) 0 0/28px 28px,linear-gradient(#eef4f6,#d9e6eb) fixed}
h1{margin:0;font-size:1.5rem;font-weight:700;display:flex;align-items:baseline;gap:10px}
h1 small{font-family:'Fredoka',sans-serif;font-size:.75rem;font-weight:600;color:var(--accent);border:1px solid var(--accent);padding:1px 8px;border-radius:6px;letter-spacing:.08em}
.bar{width:100%;max-width:900px;display:flex;flex-wrap:wrap;gap:10px;align-items:center;justify-content:space-between;padding:10px 14px;border-radius:12px;background:var(--card);border:1px solid var(--line);border-left:5px solid var(--accent);box-shadow:0 4px 14px rgba(30,60,75,.1)}
.stat{display:flex;align-items:center;gap:14px;font-size:.95rem;color:var(--soft)}
.lvl{padding:3px 12px;border-radius:6px;background:rgba(15,155,176,.12);color:#0b7384;font-weight:700;font-size:.85rem}
.lvl b{color:#0b7384}
.count b{font-family:ui-monospace,Menlo,Consolas,monospace;font-size:1.7rem;font-weight:700;color:var(--ink)}
.count small{font-size:.9rem;color:var(--soft)}
/* แถบความคืบหน้าแบบมีลายเฉียง */
.prog{width:100%;max-width:900px;height:8px;border-radius:99px;background:#cddde3;overflow:hidden;margin-top:-4px}
.prog i{display:block;height:100%;width:0;border-radius:99px;background:repeating-linear-gradient(45deg,#0f9bb0 0 8px,#2cc0a8 8px 16px);transition:width .35s}
.wrap{position:relative;width:100%;max-width:900px}
/* กรอบจอเหมือนเครื่องมือแลป */
canvas{width:100%;height:auto;display:block;touch-action:none;cursor:grab;border-radius:14px;border:6px solid #2b3a42;box-shadow:0 14px 34px rgba(30,60,75,.35)}
button{font:inherit;padding:8px 14px;border-radius:8px;border:1px solid var(--line);background:var(--card);color:var(--ink);cursor:pointer;transition:transform .12s,border-color .15s}
button:hover{border-color:var(--accent);transform:translateY(-1px)}button:active{transform:scale(.96)}
button:focus-visible{outline:2px solid var(--accent);outline-offset:2px}
#rs,#nx{background:var(--accent);border-color:transparent;color:#fff;font-weight:600}
label{display:none}
#rotL,#rotR{position:fixed;bottom:calc(22px + env(safe-area-inset-bottom,0px));width:72px;height:72px;padding:0;border-radius:50%;font-size:2rem;display:grid;place-items:center;z-index:20;touch-action:none;background:var(--card);border:2px solid var(--accent);color:var(--accent);box-shadow:0 8px 20px rgba(30,60,75,.3)}
#rotL{left:22px}#rotR{right:22px}
#rotL:active,#rotR:active{background:var(--accent);color:#fff}
@media (hover:hover) and (pointer:fine){#rotL,#rotR{display:none}}
body{overscroll-behavior:none}
#done{position:absolute;inset:0;display:none;align-items:center;justify-content:center;background:rgba(233,240,243,.7);backdrop-filter:blur(5px);border-radius:14px}
#done.on{display:flex}
#done div{background:var(--card);padding:22px 28px;border-radius:12px;text-align:center;display:flex;flex-direction:column;gap:10px;align-items:center;border:1px solid var(--line);border-top:5px solid var(--accent);box-shadow:0 18px 44px rgba(30,60,75,.3);animation:pop .4s cubic-bezier(.2,1.4,.4,1)}
#done h2{margin:0;font-size:1.5rem;color:var(--ink)}#done p{margin:0;color:var(--soft)}
@keyframes pop{from{transform:scale(.85);opacity:0}}
#intro{position:absolute;left:50%;bottom:6%;transform:translateX(-50%);padding:8px 18px;border-radius:8px;background:var(--card);border:1px solid var(--line);color:var(--ink);font-size:.9rem;pointer-events:none;transition:opacity .4s;white-space:nowrap;box-shadow:0 4px 12px rgba(30,60,75,.2)}
#intro.off{opacity:0}
.hint{max-width:900px;text-align:center;line-height:1.6;font-size:.85rem;color:var(--soft);margin:0}
@media (max-width:640px){h1{font-size:1.25rem}.count b{font-size:1.4rem}}
/* หน้าเมนูเริ่มเกม */
#menu{position:fixed;inset:0;z-index:50;display:none;align-items:center;justify-content:center;background:radial-gradient(900px 600px at 50% 20%,#f6fbfc,#c9dbe2 75%);overflow:hidden;padding:20px}
#menu.on{display:flex}
.mbox{position:relative;z-index:2;display:flex;flex-direction:column;gap:12px;align-items:center;text-align:center;width:min(340px,100%)}
.mlogo{font-size:4rem;animation:fl 3s ease-in-out infinite}
.mbox h2{margin:0;font-size:2.1rem;color:var(--ink)}.mbox p{margin:0 0 10px;color:var(--soft);font-family:'Fredoka',sans-serif;letter-spacing:.08em}
.mbox button{width:100%;padding:14px 18px;font-size:1.05rem;border-radius:12px}
.mbox button:disabled{opacity:.4;cursor:default;transform:none}
#mNew{background:var(--accent);border-color:transparent;color:#fff;font-weight:700}
.mbox small{opacity:.7}
.fp{position:absolute;width:46px;height:18px;border-radius:99px;opacity:.55;animation:fl 5s ease-in-out infinite}
.f1{left:12%;top:18%;background:#4fb6d6;rotate:30deg}.f2{right:14%;top:26%;background:#e5566f;animation-delay:-1s;rotate:-40deg}.f3{left:18%;bottom:20%;background:#a97fd1;animation-delay:-2s;rotate:70deg}.f4{right:20%;bottom:16%;background:#f0c04a;animation-delay:-3s}.f5{left:8%;top:55%;width:22px;height:22px;background:#4fae7c;animation-delay:-1.5s}
@keyframes fl{50%{translate:0 -12px}}
#toast{position:absolute;top:12px;left:50%;transform:translate(-50%,-20px);opacity:0;padding:8px 16px;border-radius:8px;background:#26343a;color:#fff;transition:.3s;pointer-events:none;z-index:5}
#toast.on{opacity:1;transform:translate(-50%,0)}
h1{font-size:1.7rem;text-shadow:0 2px 0 #fff,0 4px 8px rgba(15,155,176,.25)}
.bar{border-radius:20px}
button{border-radius:999px;font-weight:500}
.lvl{border-radius:999px}
.hint{font-size:.9rem}
  #rotL{display:none}
  #rotR{width:88px;height:88px;font-size:2.6rem;right:24px}
  #rotL,#rotR{display:none !important}

#dial{position:fixed;left:24px;bottom:calc(24px + env(safe-area-inset-bottom,0px));width:116px;height:116px;border-radius:50%;z-index:20;touch-action:none;cursor:grab;
background:radial-gradient(circle,#fff 0 62%,transparent 63%),repeating-conic-gradient(rgba(15,155,176,.75) 0 1.5deg,transparent 1.5deg 15deg),#e8f1f4;
border:3px solid var(--accent);box-shadow:0 8px 22px rgba(30,60,75,.35)}
#dial::after{content:"";position:absolute;left:50%;top:50%;width:12px;height:12px;margin:-6px;border-radius:50%;background:var(--accent)}
#dneedle{position:absolute;left:50%;top:50%;width:14px;height:48px;margin:-48px 0 0 -7px;transform-origin:50% 100%;
background:linear-gradient(90deg,#8a9ca6,#fff,#7f929c);clip-path:polygon(50% 0,100% 28%,100% 100%,0 100%,0 28%)}
#dtxt{position:absolute;left:0;right:0;bottom:14px;text-align:center;font-size:.8rem;font-weight:600;color:var(--soft);pointer-events:none}
#dial.hot{box-shadow:0 0 0 7px rgba(15,155,176,.35),0 8px 22px rgba(30,60,75,.35)}
</style>

</head>
<body>
<h1><span class="logo">💊</span> Pill & Chill <small>Pill Sort</small></h1>
<div class="bar">
  <span class="stat"><span class="lvl">ด่าน <b id="lv">1</b></span><span class="count"><b id="cnt">0</b><small>/<span id="tot">0</span></small></span></span>
  <span class="stat" id="tm"></span>
  <span style="display:flex;gap:12px;flex-wrap:wrap;align-items:center">
    <label><input type="checkbox" id="swc"> จับเวลา</label>
    <label><input type="checkbox" id="snd" checked> เสียง</label>
    <button id="rotL" aria-label="หมุนไม้ซ้าย">⟲</button><button id="rotR" aria-label="หมุนไม้ขวา">⟳</button>
    <button id="tilt">✏️ Tilt: off</button>
    <button id="sv">💾 Save</button><button id="mn">☰ Menu</button> <button id="rs">Restart Level</button>
  </span>
</div>
<div class="prog"><i id="pg"></i></div>
<div class="wrap">
  <canvas id="c" width="1800" height="1200" aria-label="โต๊ะเรียงเม็ดยา"></canvas>
  <div id="toast"></div>
  <div id="intro">Press and hold then drag the paddle to start</div>
  <div id="done"><div><h2>Congratulations 🎉</h2><p id="dmsg"></p><button id="nx">Next</button></div></div>
</div>
<p class="hint">กดค้างไว้แล้วลากไม้เพื่อแยกเม็ดยาลงในถาดที่มีสีตรงกัน / เลื่อนไม้ไปวางบนแป้นหมุน (มุมซ้ายล่าง) แล้วหมุนเป็นวงกลมเพื่อหมุนไม้ หรือใช้ล้อเมาส์ / Tilt: สำหรับหมุนปากกาปรับองศา</p>

<div id="menu"><div class="mbox"><div class="mlogo">💊</div><h2>Pill & Chill</h2><p>Pill Sort · Relaxing Game</p>
<button id="mNew">▶ New Game</button><button id="mCont">↻ Continue <small id="mInfo"></small></button><button id="mClose" style="display:none">Back to Game</button></div>
<i class="fp f1"></i><i class="fp f2"></i><i class="fp f3"></i><i class="fp f4"></i><i class="fp f5"></i></div>

<div id="dial"><div id="dneedle"></div><span id="dtxt">0°</span></div>
<div id="dbg" style="display:none;position:fixed;right:8px;;bottom:8px;font:12px monospace;color:#5f747d;z-index:30"></div>
<script src="https://cdnjs.cloudflare.com/ajax/libs/matter-js/0.19.0/matter.min.js"></script>
<script>
const {Engine,World,Bodies,Body,Events}=Matter;
const W=900,H=600,cv=document.getElementById('c'),ctx=cv.getContext('2d');
const COL={red:'#e5566f',blue:'#4fb6d6',yellow:'#f0c04a',green:'#4fae7c',purple:'#a97fd1'},DC={red:'#d8567f',blue:'#2fb6c9',yellow:'#c9873d',green:'#3f9a63',purple:'#8f6fd0'},ZC=['#2fb6c9','#d8567f','#3f9a63','#c9873d','#b9b9a6'];
const LEVELS=[
 {key:'color',colors:['red','blue','yellow'],shapes:['capsule','mini'],n:8},
 {key:'color',colors:['red','blue','yellow','green'],shapes:['capsule','round','mini'],n:9},
 {key:'shape',colors:['red','blue','yellow','green','purple'],shapes:['capsule','round','oval','long','disc'],n:9},
 {key:'color',colors:['red','blue','yellow','green','purple'],shapes:['capsule','round','oval','long','disc','mini'],n:12}
];
const SZ={capsule:[38,16],long:[40,11],oval:[28,17],round:[22,22],disc:[24,24],mini:[12,12]};
let lvl=0,engine,pills=[],zones=[],spat,ptr={x:0,y:0,down:false},ang=-1.45,started=0,t0=0,elapsed=0,okFrames=0,finished=false,wasDown=false,AC=null,lastTap=0,carry=0,playing=false;
const $=id=>document.getElementById(id);
let best={};try{best=JSON.parse(localStorage.getItem('pillbest')||'{}')}catch(e){}

function rand(a,b){return a+Math.random()*(b-a)}
function keyOf(p){return LEVELS[lvl].key==='color'?p.color:p.shape}
const GR=Array.from({length:140},()=>[rand(0,W),rand(0,H),rand(.4,1.3)]);

function build(sv){
  const L=LEVELS[lvl];finished=false;okFrames=0;started=0;elapsed=0;$('done').classList.remove('on');$('intro').classList.remove('off');carry=sv?(sv.el||0):0;
  engine=Engine.create({gravity:{x:0,y:0},positionIterations:10,velocityIterations:8});pills=[];zones=[];
  const o={isStatic:true,friction:0,restitution:.2},t=80;
  World.add(engine.world,[Bodies.rectangle(W/2,-t/2,W+200,t,o),Bodies.rectangle(W/2,H+t/2,W+200,t,o),Bodies.rectangle(-t/2,H/2,t,H+200,o),Bodies.rectangle(W+t/2,H/2,t,H+200,o)]);
  const keys=L.key==='color'?L.colors:L.shapes;
  const ORD=[[114,100],[786,100],[450,96],[114,500],[786,500]];
  keys.forEach((k,i)=>zones.push({key:k,x:ORD[i][0],y:ORD[i][1],w:172,h:128,n:0,i}));
  const list=[];
  if(sv)sv.pills.forEach(q=>list.push({color:q.c,shape:q.s,sv:q}));
  else if(L.key==='color')L.colors.forEach(c=>{for(let i=0;i<L.n;i++)list.push({color:c,shape:L.shapes[i%L.shapes.length]})});
  else L.shapes.forEach(sh=>{for(let i=0;i<L.n;i++)list.push({color:L.colors[Math.floor(Math.random()*L.colors.length)],shape:sh})});
  list.forEach(p=>{
    const [w,h]=SZ[p.shape],x=p.sv?p.sv.x:rand(240,W-240),y=p.sv?p.sv.y:rand(185,H-130),opt={frictionAir:.07,friction:.15,restitution:.35,density:.002,angle:p.sv?p.sv.a:rand(0,6.28)};
    p.body=['round','disc','mini'].includes(p.shape)?Bodies.circle(x,y,w/2,opt):Bodies.rectangle(x,y,w,h,{...opt,chamfer:{radius:h/2-1}});
    p.ok=false;pills.push(p);World.add(engine.world,p.body);
    if(p.sv&&p.sv.ok){Body.setStatic(p.body,true);p.body.collisionFilter.mask=0;p.ok=true;p.tx=p.sv.tx;p.ty=p.sv.ty}
  });
  if(sv)zones.forEach((z,i)=>z.n=sv.zn[i]||0);
  spat=Body.create({parts:[Bodies.rectangle(0,-70,14,120,{chamfer:{radius:[7,7,0,0]}}),Bodies.rectangle(0,35,8,90)],frictionAir:0,friction:.05,restitution:0});
  Body.setMass(spat,40);Body.setInertia(spat,Infinity);World.add(engine.world,spat);
  Events.on(engine,'collisionStart',e=>{
    if(!$('snd').checked)return;const now=performance.now();
    e.pairs.forEach(pr=>{const v=Math.hypot(pr.bodyA.velocity.x-pr.bodyB.velocity.x,pr.bodyA.velocity.y-pr.bodyB.velocity.y);
      if(v>1.1&&now-lastTap>35){lastTap=now;tone(520+Math.random()*380,.04,.05+Math.min(v,6)*.01,'triangle')}});
  });
  $('lv').textContent=lvl+1;$('tot').textContent=pills.length;$('cnt').textContent=0;
}

function tone(f,d,g,type){
  if(!AC)return;const o=AC.createOscillator(),a=AC.createGain();o.type=type||'sine';o.frequency.value=f;
  a.gain.setValueAtTime(g,AC.currentTime);a.gain.exponentialRampToValueAtTime(.0001,AC.currentTime+d);
  o.connect(a);a.connect(AC.destination);o.start();o.stop(AC.currentTime+d);
}
function chime(){if(!$('snd').checked)return;tone(880,.25,.09);setTimeout(()=>tone(1318,.35,.07),70)}
function pos(e){const r=cv.getBoundingClientRect();return{x:(e.clientX-r.left)*W/r.width,y:(e.clientY-r.top)*H/r.height}}
const pts=new Map();
let tAz=null,tiltOn=false;const TILT=1;   // ถ้าหมุนผิดทาง เปลี่ยน 1 เป็น -1

let pl=null;   // มุมล่าสุดของปากกาบนลูกบิด
function upd(){
  const a=[...pts.values()],p=a.find(q=>q.t==='pen')||a[0];   // Apple Pencil มาก่อนนิ้ว
  ptr.down=!!p;if(p){ptr.x=p.x;ptr.y=p.y;ptr.t=p.t}
  // ปากกาเลื่อนเข้าไปบนลูกบิด: หยุดปาด แล้ววนปากกาเพื่อหมุนไม้
  let hot=false;
  if(p&&p.t==='pen'){
    const r=dial.getBoundingClientRect(),dx=p.cx-(r.left+r.width/2),dy=p.cy-(r.top+r.height/2);
    if(Math.hypot(dx,dy)<r.width/2+10){
      hot=true;ptr.down=false;const a2=Math.atan2(dy,dx);
      if(pl!==null){let d=a2-pl;while(d>Math.PI)d-=2*Math.PI;while(d<-Math.PI)d+=2*Math.PI;ang+=d}
      pl=a2;
    }else pl=null;
  }else pl=null;
  dial.classList.toggle('hot',hot);
  // โหมดเอียงปากกา (ถ้าไม่ได้ใช้ ลบบล็อกนี้ได้)
  if(tiltOn&&p&&p.t==='pen'&&p.az!==undefined&&p.al<1.15){
    if(tAz===null)tAz=p.az;
    else{let d=p.az-tAz;while(d>Math.PI)d-=2*Math.PI;while(d<-Math.PI)d+=2*Math.PI;
      if(Math.abs(d)>.02){ang+=d*TILT;tAz=p.az}}
  }else tAz=null;
  $('dbg').textContent='pointers: '+a.map(q=>q.t).join(',')+' | az: '+(p&&p.az!==undefined?Math.round(p.az*57.3)+'°':'n/a');
}

cv.addEventListener('pointerdown',e=>{
  e.preventDefault();
  if(!AC){try{AC=new (window.AudioContext||window.webkitAudioContext)()}catch(x){}}
  if(AC&&AC.state==='suspended')AC.resume();
  cv.setPointerCapture(e.pointerId);pts.set(e.pointerId,{...pos(e),cx:e.clientX,cy:e.clientY,t:e.pointerType,az:e.azimuthAngle,al:e.altitudeAngle});upd();
  if(!started){started=1;t0=performance.now()-carry*1000;$('intro').classList.add('off')}
});
cv.addEventListener('pointermove',e=>{if(pts.has(e.pointerId)){pts.set(e.pointerId,{...pos(e),cx:e.clientX,cy:e.clientY,t:e.pointerType,az:e.azimuthAngle,al:e.altitudeAngle});upd()}});
['pointerup','pointercancel'].forEach(n=>cv.addEventListener(n,e=>{pts.delete(e.pointerId);upd()}));

function step(){
  $('dneedle').style.transform='rotate('+ang+'rad)';
  $('dtxt').textContent=Math.round(((ang*180/Math.PI)%360+360)%360)+'°';
  if(rotDir)ang+=rotDir*.06;   // ยิ่งเลขมาก หมุนยิ่งเร็ว
  for(let i=0;i<3;i++){
    if(ptr.down){
      const c=spat.position,OFF=ptr.t==='pen'?42:75,tx=ptr.x+Math.sin(ang)*OFF,ty=ptr.y-Math.cos(ang)*OFF;let dx=(tx-c.x)*.5,dy=(ty-c.y)*.5;
      if(!wasDown){Body.setPosition(spat,{x:tx,y:ty});dx=dy=0;wasDown=true}
      const d=Math.hypot(dx,dy),m=9;if(d>m){dx*=m/d;dy*=m/d}
      Body.setAngle(spat,ang);Body.setAngularVelocity(spat,0);Body.setVelocity(spat,{x:dx,y:dy});
      Body.setPosition(spat,{x:c.x+dx,y:c.y+dy});
    }else{Body.setPosition(spat,{x:-400,y:-400});Body.setVelocity(spat,{x:0,y:0});wasDown=false}
    Engine.update(engine,1000/180);
  }
  let n=0;
  pills.forEach(p=>{
    const z=zones.find(z=>z.key===keyOf(p)),b=p.body;
    if(!p.ok){
      const inside=Math.abs(b.position.x-z.x)<z.w/2-14&&Math.abs(b.position.y-z.y)<z.h/2-14;
      if(inside&&z.n<20){const i=z.n++,cw=40,ch=22,cols=4;
        p.tx=z.x-cols*cw/2+(i%cols+.5)*cw;p.ty=z.y-z.h/2+22+Math.floor(i/cols)*ch;
        Body.setStatic(b,true);b.collisionFilter.mask=0;p.ok=true;chime()}
    }
    if(p.ok){n++;const a=b.angle,ta=Math.round(a/Math.PI)*Math.PI;
      Body.setPosition(b,{x:b.position.x+(p.tx-b.position.x)*.2,y:b.position.y+(p.ty-b.position.y)*.2});Body.setAngle(b,a+(ta-a)*.2)}
  });
  $('cnt').textContent=n;$('pg').style.width=(n/pills.length*100)+'%';
  if(n===pills.length&&!finished){if(++okFrames>40)finish()}else okFrames=0;
  if(started&&!finished)elapsed=(performance.now()-t0)/1000;
  $('tm').textContent=$('swc').checked&&started?'⏱ '+elapsed.toFixed(1)+' วิ'+(best[lvl]?' · ดีที่สุด '+best[lvl].toFixed(1):''):'';
}

function finish(){
  finished=true;let msg='Well done!';
  if($('swc').checked&&started){msg='Time taken: '+elapsed.toFixed(1)+' seconds';
    if(!best[lvl]||elapsed<best[lvl]){best[lvl]=elapsed;msg+=' (New best!)';try{localStorage.setItem('pillbest',JSON.stringify(best))}catch(e){}}}
  $('dmsg').textContent=msg;$('nx').textContent=lvl<LEVELS.length-1?'Next Level':'Play Again';$('done').classList.add('on');
  if($('snd').checked&&AC)[784,988,1175,1568].forEach((f,i)=>setTimeout(()=>tone(f,.4,.08),i*110));
}

function rr(x,y,w,h,r){r=Math.min(r,w/2,h/2);ctx.beginPath();ctx.moveTo(x+r,y);ctx.arcTo(x+w,y,x+w,y+h,r);ctx.arcTo(x+w,y+h,x,y+h,r);ctx.arcTo(x,y+h,x,y,r);ctx.arcTo(x,y,x+w,y,r);ctx.closePath()}
function drawPill(c,sh,x,y,a,al){
  const [w,h]=SZ[sh],circ=w===h,cap=sh==='capsule'||sh==='long';ctx.save();ctx.translate(x,y);ctx.rotate(a);ctx.globalAlpha=al||1;
  ctx.shadowColor='rgba(20,40,50,.4)';ctx.shadowBlur=7;ctx.shadowOffsetX=-4;ctx.shadowOffsetY=-6;
  if(circ){ctx.beginPath();ctx.arc(0,0,w/2,0,7)}else rr(-w/2,-h/2,w,h,h/2);
  ctx.fillStyle=c;ctx.fill();ctx.shadowColor='transparent';
  ctx.save();ctx.clip();ctx.rotate(-a);const r=Math.max(w,h)/2,g=ctx.createLinearGradient(-r,-r,r,r);
  g.addColorStop(0,'rgba(0,0,0,.34)');g.addColorStop(.55,'rgba(0,0,0,0)');g.addColorStop(1,'rgba(255,255,255,.4)');
  ctx.fillStyle=g;ctx.fillRect(-r-2,-r-2,2*r+4,2*r+4);ctx.restore();
  ctx.strokeStyle='rgba(0,0,0,.22)';ctx.lineWidth=1;ctx.beginPath();
  if(cap){ctx.moveTo(0,-h/2+1);ctx.lineTo(0,h/2-1)}
  if(sh==='round'||sh==='oval'){ctx.moveTo(-w/2+3,0);ctx.lineTo(w/2-3,0)}
  if(sh==='disc'){ctx.arc(0,0,w/2-4,0,7);ctx.moveTo(-w/2+4,0);ctx.lineTo(w/2-4,0)}
  ctx.stroke();ctx.restore();
}
function drawer(z){
  const c=LEVELS[lvl].key==='shape'?ZC[z.i]:DC[z.key],x=z.x-z.w/2,y=z.y-z.h/2;
  // ขอบถาดสแตนเลส + เงาตกทางซ้ายบน
  ctx.save();ctx.shadowColor='rgba(20,40,50,.4)';ctx.shadowBlur=18;ctx.shadowOffsetX=-6;ctx.shadowOffsetY=-8;
  rr(x-6,y-6,z.w+12,z.h+12,12);ctx.fillStyle='#b4c1c8';ctx.fill();ctx.restore();
  rr(x-6,y-6,z.w+12,z.h+12,12);ctx.strokeStyle='#f6fafb';ctx.lineWidth=1.5;ctx.stroke();
  // เทปสีติดขอบบน บอกว่าถาดนี้รับยาสีไหน
  ctx.fillStyle=c;ctx.fillRect(x+10,y-5,z.w-20,4);
  // พื้นถาดสีขาว ทับด้วยสีจาง ๆ ของถาด
  rr(x,y,z.w,z.h,8);ctx.fillStyle='#f7fbfc';ctx.fill();
  ctx.save();rr(x,y,z.w,z.h,8);ctx.clip();
  ctx.globalAlpha=.14;ctx.fillStyle=c;ctx.fillRect(x,y,z.w,z.h);ctx.globalAlpha=1;
  ctx.fillStyle='rgba(20,40,50,.16)';ctx.fillRect(x,y,z.w,9);ctx.fillRect(x,y,9,z.h); // เงาด้านในผนังถาด
  ctx.restore();
  // ด่านเรียงตามรูปทรง: แสดงไอคอนรูปทรงจาง ๆ
  if(LEVELS[lvl].key==='shape')drawPill('#9fb0b8',z.key,x+z.w-24,y+z.h-24,0,.35);
}
function drawSpat(){
  const s=spat.position;ctx.save();ctx.translate(s.x,s.y);ctx.rotate(spat.angle);
  // เงาตกไปทางซ้ายบน (แสงมาจากขวาล่าง)
  ctx.shadowColor='rgba(20,40,50,.45)';ctx.shadowBlur=14;ctx.shadowOffsetX=-8;ctx.shadowOffsetY=-10;
  // สีโลหะ: ไล่จากเทาเข้ม ขาวเงา เทาเข้ม ตามความกว้าง
  const m=ctx.createLinearGradient(-7,0,7,0);
  m.addColorStop(0,'#8a9ca6');m.addColorStop(.4,'#f6fafb');m.addColorStop(1,'#7f929c');
  ctx.fillStyle=m;
  // ด้าม (ก้านเรียว)
  ctx.fillRect(-4,28,8,91);
  // ใบ: ปลายแหลมเหมือนใบไม้
  ctx.beginPath();
  ctx.moveTo(0,-91.5);
  ctx.bezierCurveTo(5,-78,7,-60,7,-40);
  ctx.lineTo(7,24);ctx.lineTo(4,28.5);ctx.lineTo(-4,28.5);ctx.lineTo(-7,24);ctx.lineTo(-7,-40);
  ctx.bezierCurveTo(-7,-60,-5,-78,0,-91.5);
  ctx.closePath();ctx.fill();
  ctx.shadowColor='transparent';
  // สันกลางใบ + แสงสะท้อน
  ctx.strokeStyle='rgba(60,80,90,.35)';ctx.lineWidth=1;
  ctx.beginPath();ctx.moveTo(0,-80);ctx.lineTo(0,24);ctx.stroke();
  ctx.strokeStyle='rgba(255,255,255,.75)';ctx.lineWidth=1.5;
  ctx.beginPath();ctx.moveTo(-3.5,-55);ctx.lineTo(-3.5,20);ctx.stroke();
  // แถบสีที่ด้าม
  ctx.fillStyle='#0f9bb0';ctx.fillRect(-4.5,40,9,5);
  // ลายขีดกันลื่นช่วงปลายด้าม
  ctx.strokeStyle='rgba(60,80,90,.55)';ctx.lineWidth=1;
  for(let y=78;y<118;y+=5){ctx.beginPath();ctx.moveTo(-4,y);ctx.lineTo(4,y);ctx.stroke()}
  ctx.restore();
}
function draw(){
  ctx.setTransform(2,0,0,2,0,0);
  // พื้นโต๊ะ: ไล่สีเทาฟ้าเหมือนพื้นผิวอีพ็อกซี่
  const g=ctx.createLinearGradient(0,0,W,H);g.addColorStop(0,'#e6eef1');g.addColorStop(1,'#cddbe0');ctx.fillStyle=g;ctx.fillRect(0,0,W,H);
  // เส้นกระเบื้อง ทุก 60 px
  ctx.strokeStyle='rgba(90,120,135,.16)';ctx.lineWidth=1;
  for(let i=60;i<W;i+=60){ctx.beginPath();ctx.moveTo(i,0);ctx.lineTo(i,H);ctx.stroke()}
  for(let i=60;i<H;i+=60){ctx.beginPath();ctx.moveTo(0,i);ctx.lineTo(W,i);ctx.stroke()}
  // แสงสะท้อนเฉียง
  ctx.fillStyle='rgba(255,255,255,.3)';ctx.beginPath();ctx.moveTo(0,0);ctx.lineTo(380,0);ctx.lineTo(120,H);ctx.lineTo(0,H);ctx.fill();
  // ขีดไม้บรรทัดที่ขอบบนและขอบซ้าย
  ctx.strokeStyle='rgba(60,85,95,.5)';ctx.lineWidth=1.5;
  for(let i=0;i<=W;i+=10){const l=i%50?5:11;ctx.beginPath();ctx.moveTo(i,0);ctx.lineTo(i,l);ctx.stroke()}
  for(let i=0;i<=H;i+=10){const l=i%50?5:11;ctx.beginPath();ctx.moveTo(0,i);ctx.lineTo(l,i);ctx.stroke()}
  // ขอบโต๊ะสีเข้ม
  ctx.strokeStyle='#26343a';ctx.lineWidth=10;ctx.strokeRect(0,0,W,H);
  zones.forEach(drawer);
  [true,false].forEach(f=>pills.forEach(p=>{if(!!p.ok===f)drawPill(COL[p.color],p.shape,p.body.position.x,p.body.position.y,p.body.angle)}));
  if(ptr.down)drawSpat();
}
let lastT=0;
function loop(t){requestAnimationFrame(loop);if(t-lastT<15)return;lastT=t;step();draw()}

const SK='pillsave';
function getSave(){try{return JSON.parse(localStorage.getItem(SK))}catch(e){return null}}
function toast(t){const e=$('toast');e.textContent=t;e.classList.add('on');clearTimeout(toast.t);toast.t=setTimeout(()=>e.classList.remove('on'),1600)}
function save(){
  const d={lvl,el:elapsed,zn:zones.map(z=>z.n),pills:pills.map(p=>({c:p.color,s:p.shape,x:p.body.position.x,y:p.body.position.y,a:p.body.angle,ok:p.ok,tx:p.tx,ty:p.ty}))};
  try{localStorage.setItem(SK,JSON.stringify(d));toast('Game saved ✓')}catch(e){toast('Failed to save game')}
}
function openMenu(){const s=getSave();$('mCont').disabled=!s;$('mInfo').textContent=s?'(State '+(s.lvl+1)+')':'(No save available)';$('mClose').style.display=playing?'':'none';$('menu').classList.add('on')}
$('rs').onclick=()=>build();
$('mNew').onclick=()=>{lvl=0;build();playing=true;$('menu').classList.remove('on')};
$('mCont').onclick=()=>{const s=getSave();if(!s)return;lvl=s.lvl;build(s);playing=true;$('menu').classList.remove('on')};
$('mClose').onclick=()=>$('menu').classList.remove('on');
$('sv').onclick=save;$('mn').onclick=openMenu;
let rotDir=0;
function holdBtn(id,d){
  const b=$(id);
  b.addEventListener('pointerdown',e=>{e.preventDefault();rotDir=d});
  ['pointerup','pointercancel','pointerleave'].forEach(n=>b.addEventListener(n,()=>{rotDir=0}));
}
let dir=1;
$('rotR').addEventListener('pointerdown',e=>{e.preventDefault();rotDir=dir});
['pointerup','pointercancel','pointerleave'].forEach(n=>$('rotR').addEventListener(n,()=>{if(rotDir){rotDir=0;dir=-dir}}));
addEventListener('keydown',e=>{const k=e.key.toLowerCase();if(k==='q')ang-=.15;if(k==='e')ang+=.15;if(k==='r')ang+=Math.PI/2});
cv.addEventListener('wheel',e=>{e.preventDefault();ang+=Math.sign(e.deltaY)*.12},{passive:false});
$('nx').onclick=()=>{lvl=(lvl+1)%LEVELS.length;build()};
const dial=$('dial');let dl=null;
function dAng(e){const r=dial.getBoundingClientRect();return Math.atan2(e.clientY-(r.top+r.height/2),e.clientX-(r.left+r.width/2))}
dial.addEventListener('pointerdown',e=>{e.preventDefault();dial.setPointerCapture(e.pointerId);dl=dAng(e)});
dial.addEventListener('pointermove',e=>{
  if(dl===null)return;const a=dAng(e);let d=a-dl;
  while(d>Math.PI)d-=2*Math.PI;while(d<-Math.PI)d+=2*Math.PI;
  ang+=d;dl=a;                       // เอานิ้ววนไปทางไหน ไม้หมุนตามไปทางนั้น
});
['pointerup','pointercancel'].forEach(n=>dial.addEventListener(n,()=>{dl=null}));
$('tilt').onclick=()=>{tiltOn=!tiltOn;tAz=null;$('tilt').textContent='✏️ Tilt: '+(tiltOn?'on':'off');toast(tiltOn?'เอียงปากกาเพื่อหมุนไม้':'ปิดการหมุนด้วยการเอียง')};
build();loop();openMenu();
</script>
</body>
</html>
