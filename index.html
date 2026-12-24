<!DOCTYPE html>
<html lang="en"><head><meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>Rohan M Y — Built to Explore</title>
<link href="https://fonts.googleapis.com/css2?family=Archivo+Black&family=DM+Mono&family=Manrope:wght@400;700&display=swap" rel="stylesheet">
<style>
*{box-sizing:border-box;margin:0}html,body{height:100%;overflow:hidden}
body{background:radial-gradient(circle at 50% 45%,#2a1b63,#0b0824 70%);color:#f4f1ff;font:16px/1.6 Manrope,sans-serif}
h1,h2,h3{font-family:'Archivo Black',sans-serif;font-weight:400;line-height:1}
button,a{font:13px 'DM Mono',monospace;color:inherit;cursor:pointer}
canvas{position:fixed;inset:0}
#space{position:relative;height:100%;display:grid;place-items:center}
#core{text-align:center;pointer-events:none}h1{font-size:clamp(34px,9vmin,92px)}
#core p{font:12px 'DM Mono',monospace;margin-top:10px;color:#7df9e9}
.ring{position:absolute;width:min(78vw,78vh);aspect-ratio:1;border:1px dashed #ffffff33;border-radius:50%}
.world{position:absolute;left:calc(50% + var(--x)*min(39vw,39vh));top:calc(50% + var(--y)*min(39vw,39vh));translate:-50% -50%;width:clamp(76px,17vmin,128px);aspect-ratio:1;border-radius:50%;border:0;color:#0b0824;font-weight:700;background:var(--c);box-shadow:0 0 40px var(--c);transition:scale .3s;animation:bob 5s ease-in-out infinite alternate}
.world:hover,.world:focus-visible{scale:1.15;outline:2px solid #fff;outline-offset:5px}
@keyframes bob{to{transform:translateY(-12px)}}
#room{position:fixed;inset:0;z-index:2;background:var(--c);color:#0b0824;clip-path:circle(0 at var(--ox) var(--oy));visibility:hidden;transition:clip-path .7s cubic-bezier(.7,0,.2,1),visibility .7s;display:flex;flex-direction:column;padding:max(18px,env(safe-area-inset-top)) 6vw max(18px,env(safe-area-inset-bottom))}
#room.open{clip-path:circle(150% at var(--ox) var(--oy));visibility:visible}
nav{display:flex;justify-content:space-between}
nav button,.pick button,.card a{background:none;border:2px solid #0b0824;border-radius:99px;padding:9px 16px;text-decoration:none}
#stage{flex:1;min-height:0;overflow:auto;display:flex;flex-direction:column;justify-content:safe center;gap:18px;max-width:900px;width:100%;margin:auto}
h2{font-size:clamp(34px,8vmin,84px)}
.pick{display:flex;flex-wrap:wrap;gap:8px}.pick button[aria-pressed=true]{background:#0b0824;color:#fff}
.art+.card{margin-top:14px}.card{background:#0b0824;color:#fff;border-radius:28px;padding:clamp(20px,4vmin,40px);transition:transform .15s;animation:rise .5s}
.card h3{font-size:clamp(22px,4vmin,36px);margin-bottom:12px;color:var(--c)}.card a{border-color:#fff;display:inline-block;margin:10px 8px 0 0}
@keyframes rise{from{opacity:0;translate:0 24px}}
.shots{display:flex;gap:12px;overflow-x:auto;scroll-snap-type:x mandatory}
.shots button{flex:0 0 min(70%,260px);height:min(34vh,300px);border:0;border-radius:20px;scroll-snap-align:start;background:center/cover;color:#fff;display:flex;align-items:end;padding:14px;text-align:left}
dialog{width:100%;max-width:100%;height:100%;max-height:100%;border:0;background:#05030f;color:#fff}
#big{height:85%;background:center/contain no-repeat}dialog button{background:none;border:1px solid #fff5;border-radius:99px;padding:10px 20px;display:block;margin:12px auto}
#load{position:fixed;inset:0;z-index:5;background:#0b0824;display:grid;place-items:center;animation:go .8s 2.2s forwards;font:clamp(28px,7vw,64px) 'Archivo Black',sans-serif}
@keyframes go{to{clip-path:inset(50% 0);visibility:hidden}}
@media(prefers-reduced-motion:reduce){*{animation-delay:0s!important;animation-duration:.01s!important;animation-iteration-count:1!important;transition:none!important}#load{animation-delay:0s}}
#room{background:radial-gradient(circle at 80% 15%,#fff9,transparent 40%),var(--c)}
h2 span{display:inline-block;white-space:pre;animation:drop .6s cubic-bezier(.2,1.6,.4,1) both}
@keyframes drop{from{opacity:0;transform:translateY(-.8em) rotate(12deg)}}
.art{width:100%;max-height:30vh;flex-shrink:0;background:#0b0824;border-radius:28px;fill:none;stroke:var(--c);stroke-width:3;font:13px 'DM Mono',monospace}
.art text{fill:#fff;stroke:none;text-anchor:middle}
.spin{transform-box:fill-box;transform-origin:center;animation:turn var(--t,8s) linear infinite}.rev{animation-direction:reverse}
@keyframes turn{to{rotate:360deg}}
.wave{transform-box:fill-box;transform-origin:center;animation:wave 2s ease-out infinite}
@keyframes wave{from{scale:.2}to{scale:1.4;opacity:0}}
.dim{opacity:.2;transition:opacity .4s}.lit{opacity:1;filter:drop-shadow(0 0 6px var(--c))}
.shots{padding:24px 10px}.shots button{border:10px solid #fff;border-bottom-width:34px;border-radius:4px;rotate:-4deg;transition:rotate .3s,scale .3s;box-shadow:0 12px 24px #0006;animation:rise .5s both}
.shots button:nth-child(even){rotate:4deg}.shots button:hover,.shots button:focus-visible{rotate:0deg;scale:1.06}
@media(max-width:560px){.world{font-size:11px;width:84px;padding:2px}}
#load span{display:inline-block;animation:slam .7s cubic-bezier(.2,1.5,.4,1) both}#load span:nth-child(2){animation-delay:.3s;color:#7df9e9}#load span:nth-child(3){animation-delay:.6s;color:#ff8266}
#load i{display:block;height:4px;margin-top:18px;background:linear-gradient(90deg,#7df9e9,#c6ff5e,#ff7ab6);animation:fill 1.8s both}
@keyframes slam{from{opacity:0;scale:3;filter:blur(12px)}}@keyframes fill{from{width:0}}
h1 b{display:inline-block;font-weight:400;background:linear-gradient(#fff 30%,#7df9e9,#ff7ab6);-webkit-background-clip:text;background-clip:text;color:transparent;animation:fly .9s calc(2.3s + var(--i)*.09s) cubic-bezier(.2,1.6,.4,1) both}
@keyframes fly{from{opacity:0;translate:0 60px;rotate:40deg;scale:.2}}
.sun{position:absolute;width:46vmin;height:46vmin;border-radius:50%;background:radial-gradient(#ff7ab655,#7df9e922 45%,transparent 70%);animation:breathe 4s ease-in-out infinite alternate;pointer-events:none}
@keyframes breathe{to{scale:1.25}}
.ring{animation:turn 60s linear infinite;pointer-events:none}.ring.two{width:min(54vw,54vh);border:2px solid transparent;border-top-color:#7df9e9;border-bottom-color:#ff7ab6;animation-duration:12s;animation-direction:reverse}
.star{position:absolute;top:8%;left:80%;width:120px;height:2px;background:linear-gradient(90deg,#fff,transparent);rotate:-30deg;opacity:0;animation:shoot 7s 3s infinite}.s2{top:55%;left:45%;animation-delay:6.5s}
@keyframes shoot{0%{opacity:1;translate:0 0}12%,100%{opacity:0;translate:-45vw 26vw}}
.world{animation:pop .8s cubic-bezier(.2,1.7,.4,1) calc(3s + var(--n)*.12s) backwards,bob 5s ease-in-out calc(4s + var(--n)*.3s) infinite alternate}
@keyframes pop{from{opacity:0;scale:0}}
#core{transition:translate .2s;position:relative}
@media(max-height:500px){#tour{bottom:auto!important;top:10px;right:10px}}
#room::after{content:attr(data-w);position:absolute;left:0;bottom:-2vmin;white-space:nowrap;font:18vmin 'Archivo Black',sans-serif;color:transparent;-webkit-text-stroke:2px #0b082433;pointer-events:none;animation:drift 14s ease-in-out infinite alternate}
@keyframes drift{to{translate:-12vw 0}}
#room nav,#stage{position:relative;z-index:1}
.float{position:absolute;bottom:-60px;font-style:normal;color:#0b082455;pointer-events:none;animation:rise-up linear infinite}
@keyframes rise-up{to{translate:0 -115vh;rotate:360deg}}
.card{animation:flip .7s cubic-bezier(.2,1.3,.4,1);box-shadow:0 18px 40px #0b082466}
@keyframes flip{from{opacity:0;transform:perspective(900px) rotateY(75deg) scale(.85)}}
.art{animation:zoom .6s ease-out;box-shadow:inset 0 0 40px #ffffff22,0 0 34px #0b082488}
@keyframes zoom{from{opacity:0;scale:.8}}
@media(prefers-reduced-motion:reduce){.float{display:none}}
.sim{flex-shrink:0;box-shadow:0 0 0 4px var(--hit)}.sim input{width:100%;accent-color:var(--hit);height:32px}.read{font:clamp(18px,3.5vmin,28px) 'DM Mono',monospace;color:var(--hit)}
.pad{width:100%;max-height:34vh;touch-action:none;cursor:crosshair;border:1px dashed #fff5;border-radius:16px}
.sky{position:relative;height:150px;border-radius:16px;overflow:hidden;transition:background .5s}.sky i{position:absolute;width:30px;height:30px;border-radius:50%;box-shadow:0 0 24px currentColor}
.sim .pick button{border-color:#fff}.sim .pick button[aria-pressed=true]{background:var(--c)!important;color:#0b0824!important}
textarea{width:100%;border-radius:12px;padding:12px;font:15px Manrope,sans-serif}
#room[data-w=Journey] .art,#room[data-w=Leader] .art,#room[data-w="Say hello"] .art{display:none}
.shots button{flex-basis:min(78%,340px);height:min(48vh,440px)}
.reactor g{cursor:pointer}.reactor path{stroke:#fff3;stroke-width:3;stroke-dasharray:6 8}.reactor circle{fill:#1c1540;stroke:#ff7ab6;stroke-width:3;transition:.4s}.reactor text{fill:#fff;text-anchor:middle;font:11px 'DM Mono',monospace}
.reactor g.on path{stroke:#c6ff5e;animation:flow .6s linear infinite}.reactor g.on circle{fill:#5b2a6e;filter:drop-shadow(0 0 8px #ff7ab6)}@keyframes flow{to{stroke-dashoffset:-28}}
.reactor.full{filter:drop-shadow(0 0 12px #ff7ab6)}.reactor.full .heart{fill:#ff7ab6;animation:breathe .8s infinite alternate;transform-box:fill-box;transform-origin:center}
.plane{display:inline-block;opacity:0;font-size:28px}
#room{color:#f4f1ff;background:radial-gradient(circle at 50% 50%,color-mix(in srgb,var(--c) 22%,#0b0824),#04030c 75%)}
#room::after,.float{display:none}
h2{color:#fff;text-shadow:0 0 30px var(--c),0 0 4px #000}
nav button,.pick button,.card a{border-color:var(--c)}.pick button{background:#04030caa}.pick button[aria-pressed=true]{background:var(--c);color:#04030c}
.card{background:#0b0824a6;backdrop-filter:blur(7px);border:1px solid color-mix(in srgb,var(--c) 55%,transparent)}
.art{background:#0b082480}
body>canvas:not(.warp){display:none}.ring,.sun,.star{display:none}
#space{overflow:hidden}#space>canvas{display:block}#core{z-index:1}h1 b{filter:drop-shadow(0 0 14px #8a5cff)}
.world{background:radial-gradient(circle at 32% 28%,#fff,var(--c) 38%,color-mix(in srgb,var(--c) 35%,#000) 100%);box-shadow:0 0 45px var(--c),inset -10px -12px 24px #0007}
#tour{z-index:3}
</style></head><body>
<div id="load"><div><span>Built</span> <span>to</span> <span>explore</span><i></i></div></div>
<canvas></canvas>
<main id="space"><div class="sun"></div><div class="ring"></div><div class="ring two"></div><i class="star"></i><i class="star s2"></i><div id="core"><h1 aria-label="Rohan M Y"><b aria-hidden="true" style="--i:0">R</b><b aria-hidden="true" style="--i:1">O</b><b aria-hidden="true" style="--i:2">H</b><b aria-hidden="true" style="--i:3">A</b><b aria-hidden="true" style="--i:4">N</b><br><b aria-hidden="true" style="--i:6">M</b><b aria-hidden="true" style="--i:7"> </b><b aria-hidden="true" style="--i:8">Y</b></h1><p id="role">Robotics &amp; AI</p><p>Tap a planet to explore</p></div></main>
<section id="room" aria-live="polite"><nav><button id="home">Back to orbit</button><button id="next">Next planet</button></nav><div id="stage"></div></section>
<dialog><div id="big"></div><button>Close photo</button></dialog>
<script>
// Animations always play, even when the device setting asks for reduced motion
const realMM=window.matchMedia.bind(window);window.matchMedia=q=>q.includes('reduced-motion')?{matches:false}:realMM(q);
for(const sh of document.styleSheets){try{for(let i=sh.cssRules.length-1;i>=0;i--)if(sh.cssRules[i].media&&sh.cssRules[i].media.mediaText.includes('reduced-motion'))sh.deleteRule(i)}catch(e){}}
const $=s=>document.querySelector(s),stage=$('#stage'),room=$('#room');
// ADD YOUR PHOTOS: ['Category','photos/file.jpg']
const photos=[['Sandhya: sunrise & sunset',''],['Chandra-Tara: moon & stars',''],['Vana-Pushpa: trees & flowers',''],['Megha-Akasha: clouds & skies',''],['Varsha-Pratibimba: rain & reflections',''],['Yatra-Vastu: travel & architecture',''],['Sukshma: small details','']];
const tones=['#ff9966,#59306b','#2b3a67,#05060f','#5a9367,#10261c','#6fa8e0,#31456e','#64808e,#17232b','#c9a27e,#3b3040','#8a9a46,#26331a'];
// [planet, colour, heading, tabs: [label, title, text]]
const W=[
['Engineer','#7df9e9','Robotics meets mechanics.',[['Robotics & AI','Machines that think','Exploring how intelligent systems can solve real-world problems.'],['Mechanical','Things that move','Mechanical engineering gives ideas a body: design, motion and structure.'],['Toolkit','Still growing','Embedded systems, ESP32 and sensors, project development, teamwork.']]],
['Smart glasses','#c6ff5e','AI Smart Glasses',[['1. Sense','Distance','A VL53L0X sensor and ESP32 detect nearby obstacles.'],['2. See','Camera','An ESP32-CAM captures what is ahead.'],['3. Think','Phone AI','A smartphone recognises objects.'],['4. Speak','Audio feedback','The wearer hears what is nearby. A concept to support visually impaired people.']]],
['Journey','#ffb454','Past, present, future.',[['Past','It started with “how?”','I began with curiosity: how does an idea turn into something that moves, senses and helps? That question led me towards engineering.'],['Present','Learning by building','I study Robotics and AI. I’m working on AI smart glasses for visually impaired people, and leading RAISME ANVAYA as President.'],['Future','Machines that help people','I want to grow into an engineer who builds intelligent machines that are useful in everyday life. Next step: develop and test my smart glasses further.']]],
['Leader','#ff7ab6','RAISME ANVAYA',[['My role','President','Leading a student club for the Robotics and AI community.'],['What we do','Bringing students together','Technical, academic, cultural and sports activities.']]],
['Unfiltered Hours','#ff8266','Unfiltered Hours',null],
['Say hello','#b9a4ff','Let’s make ideas happen.',[['Contact','Find me','Students, mentors and builders are welcome.<br><a href="mailto:rohanmy820@gmail.com">Email</a><a href="https://www.linkedin.com/in/rohanmy">LinkedIn</a><a href="https://github.com/rohanmy01">GitHub</a><a href="https://www.instagram.com/rohanmy_01/">Instagram</a>']]]];
let now=0;
function pills(labels,fn){const d=document.createElement('div');d.className='pick';labels.forEach((t,i)=>{const b=document.createElement('button');b.textContent=t;b.onclick=()=>{[...d.children].forEach(c=>c.setAttribute('aria-pressed',c===b));fn(i)};d.append(b)});return d}
const many=(n,f)=>Array.from({length:n},(_,i)=>f(i)).join('');
const lit=(i,j)=>`class="${i===j?'lit':'dim'}"`;
const gear=(x,r,t,rev)=>`<g class="spin ${rev}" style="--t:${t}s"><circle cx="${x}" cy="80" r="${r}" stroke-width="12" stroke-dasharray="${r*.393}"/><circle cx="${x}" cy="80" r="${r-12}"/><path d="M${x-r+12} 80h${2*r-24}M${x} ${92-r}v${2*r-24}"/></g>`;
const ART=[
j=>gear(140,55,[9,4,2][j],'')+gear(245,38,[6,3,1.4][j],'rev'),
j=>[`<circle class="wave" cx="200" cy="80" r="60"/><circle class="wave" cx="200" cy="80" r="35"/><circle cx="200" cy="80" r="7"/>`,`<rect x="120" y="45" width="70" height="55" rx="20"/><rect x="210" y="45" width="70" height="55" rx="20"/><path d="M190 65q10-10 20 0"/><circle class="wave" cx="245" cy="72" r="22"/>`,`<rect x="125" y="30" width="150" height="100" stroke-dasharray="20 12"/><text x="200" y="85">obstacle ahead?</text>`,many(15,i=>`<path class="wave" style="animation-delay:${i/10}s" d="M${95+i*15} ${55+i%3*8}V${105-i%3*8}"/>`)][j],
j=>`<path d="M40 125Q200 120 360 30" stroke-dasharray="6 8"/>`+[[40,125],[200,100],[360,30]].map((c,i)=>`<g ${lit(i,j)}><circle class="wave" cx="${c[0]}" cy="${c[1]}" r="22"/><circle cx="${c[0]}" cy="${c[1]}" r="11"/></g>`).join('')+`<text x="200" y="40">${['where it began','where I am','where I’m going'][j]}</text>`,
j=>['Technical','Academic','Cultural','Sports'].map((t,i)=>{const x=[65,335,65,335][i],y=[35,35,125,125][i];return `<path class="${j?'lit':'dim'}" d="M200 80L${x} ${y}"/><circle cx="${x}" cy="${y}" r="7"/><text x="${x}" y="${y+24}">${t}</text>`}).join('')+`<circle class="wave" cx="200" cy="80" r="40"/><text x="200" y="85">ANVAYA</text>`,
null,
j=>many(3,i=>`<circle class="wave" style="animation-delay:${i*.6}s" cx="200" cy="80" r="65"/>`)+'<text x="200" y="85">say hello</text>'];
// Planet entry: particles fly in from all sides, spell the name, then burst apart
function warp(word,colour){document.querySelectorAll('.warp').forEach(e=>e.remove());
const c=document.createElement('canvas');c.className='warp';c.style.cssText='position:fixed;inset:0;z-index:3;pointer-events:none';const w=c.width=innerWidth,h=c.height=innerHeight;document.body.append(c);const g=c.getContext('2d');
g.font=`${Math.min(w*1.5/word.length,h*.22)}px 'Archivo Black',Arial Black,sans-serif`;g.textAlign='center';g.textBaseline='middle';g.fillText(word,w/2,h/2);
const d=g.getImageData(0,0,w,h).data,step=w<700?4:5,p=[];for(let y=0;y<h;y+=step)for(let x=0;x<w;x+=step)if(d[(y*w+x)*4+3]>128){const a=Math.random()*6.283,R=Math.max(w,h)*(.5+Math.random()*.6);p.push({x,y,sx:w/2+Math.cos(a)*R,sy:h/2+Math.sin(a)*R,d:Math.random()*.25,a})}
const t0=performance.now();(function f(now){if(!c.isConnected)return;const t=(now-t0)/1000;if(t>2.3){c.remove();return}g.clearRect(0,0,w,h);
g.globalAlpha=t<1.6?1:Math.max(0,1-(t-1.6)/.7);g.fillStyle='#0b0824';g.fillRect(0,0,w,h);
p.forEach((q,i)=>{const e=1-Math.pow(1-Math.max(0,Math.min(1,(t-q.d)/.9)),3),sw=(1-e)*2.5,dx=(q.sx-q.x)*(1-e),dy=(q.sy-q.y)*(1-e),out=t>1.5?Math.pow(t-1.5,2)*900:0;
g.fillStyle=i%4?colour:'#fff';g.fillRect(q.x+dx*Math.cos(sw)-dy*Math.sin(sw)+Math.cos(q.a)*out,q.y+dx*Math.sin(sw)+dy*Math.cos(sw)+Math.sin(q.a)*out,step-1.5,step-1.5)});requestAnimationFrame(f)})(t0)}
function enter(i){now=(i+W.length)%W.length;const[,c,h,tabs]=W[now];room.style.setProperty('--c',c);stage.innerHTML=`<h2 aria-label="${h}">${h.split(' ').map((w,n)=>`<span aria-hidden="true" style="animation-delay:${n*90}ms">${w}</span>`).join(' ')}</h2>`;const body=document.createElement('div');let p;
if(tabs){p=pills(tabs.map(t=>t[0]),j=>body.innerHTML=`<svg class="art" viewBox="0 0 400 160" aria-hidden="true">${ART[now](j)}</svg><div class="card"><h3>${tabs[j][1]}</h3><p>${tabs[j][2]}</p></div>`)}
else{const cats=photos.map(x=>x[0]);p=pills(['All',...new Set(cats)],j=>{const name=p.children[j].textContent;body.className='shots';body.replaceChildren(...photos.filter(x=>!j||x[0]===name).map(x=>{const b=document.createElement('button');const bg=x[1]?`url("${x[1]}")`:`linear-gradient(160deg,${tones[cats.indexOf(x[0])%7]})`;b.style.backgroundImage=bg;b.textContent=x[0];b.onclick=()=>{$('#big').style.backgroundImage=bg;$('dialog').showModal()};return b}))})}
stage.append(p,body);p.children[0].click();room.classList.add('open');warp(W[now][0],W[now][1]);
playground();
if(now===1){const m=document.createElement('div');m.className='card sim';m.innerHTML='<h3>Try it: move the obstacle closer</h3><input type="range" min="10" max="200" value="150" aria-label="Obstacle distance in centimetres"><p class="read" aria-live="polite"></p><small>Speaks by itself when close. Simulation, not live sensor data.</small>';stage.append(m);
const r=m.querySelector('input'),out=m.querySelector('.read');let last=2;
const say=t=>{if(window.speechSynthesis){speechSynthesis.cancel();speechSynthesis.speak(new SpeechSynthesisUtterance(t))}};
r.onpointerdown=()=>window.speechSynthesis&&speechSynthesis.speak(new SpeechSynthesisUtterance(''));
r.oninput=()=>{const d=+r.value,k=d<50?0:d<120?1:2,level=['Stop! Obstacle very close','Obstacle ahead','Path clear'][k];out.textContent=level+', '+d+' centimetres';m.style.setProperty('--hit',['#ff5470','#ffb454','#c6ff5e'][k]);if(k<last)say(out.textContent);last=k};r.oninput();r.onchange=()=>{if(last<2)say(out.textContent)}}
// World atmosphere: giant outlined name and drifting symbols
room.dataset.w=W[now][0];room.querySelectorAll('.float').forEach(e=>e.remove());
const sym=[['⚙','⬡'],['◉','◎'],['▲','✦'],['★','●'],['☾','✦','☁'],['✉','◌']][now];
for(let i=0;i<16;i++){const f=document.createElement('i');f.className='float';f.setAttribute('aria-hidden','true');f.textContent=sym[i%sym.length]+'\uFE0E';f.style.cssText=`left:${Math.random()*96}%;font-size:${14+Math.random()*34}px;animation-duration:${7+Math.random()*9}s;animation-delay:-${Math.random()*14}s`;room.append(f)}}
const close=()=>{room.classList.remove('open');window.speechSynthesis&&speechSynthesis.cancel()};
W.forEach((w,i)=>{const b=document.createElement('button'),a=i/W.length*6.283-1.571;b.className='world';b.textContent=w[0];b.style.cssText=`--x:${Math.cos(a)};--y:${Math.sin(a)};--c:${w[1]};--n:${i}`;b.onclick=()=>{const r=b.getBoundingClientRect();room.style.setProperty('--ox',r.x+r.width/2+'px');room.style.setProperty('--oy',r.y+r.height/2+'px');enter(i)};$('#space').append(b)});
$('#home').onclick=close;$('#next').onclick=()=>enter(now+1);$('dialog button').onclick=()=>$('dialog').close();
onkeydown=e=>{if($('dialog').open||!room.classList.contains('open')||e.target.matches('input,textarea'))return;if(e.key==='Escape')close();if(e.key==='ArrowRight')enter(now+1);if(e.key==='ArrowLeft')enter(now-1)};
stage.onpointermove=e=>{const k=e.target.closest('.card');if(k&&!matchMedia('(prefers-reduced-motion:reduce)').matches){const r=k.getBoundingClientRect();k.style.transform=`perspective(800px) rotateY(${((e.clientX-r.x)/r.width-.5)*8}deg) rotateX(${(.5-(e.clientY-r.y)/r.height)*8}deg)`}};
// Rotating identity line and parallax name
const roles=['Robotics & AI','Mechanical Engineering','Smart glasses builder','President, RAISME ANVAYA','Unfiltered Hours'];let r=0;
setInterval(()=>{const e=$('#role');e.textContent=roles[++r%roles.length];e.animate([{opacity:0,transform:'translateY(12px)'},{opacity:1,transform:'none'}],400)},2200);
addEventListener('pointermove',e=>{if(!matchMedia('(prefers-reduced-motion:reduce)').matches)$('#core').style.translate=`${(e.clientX/innerWidth-.5)*24}px ${(e.clientY/innerHeight-.5)*24}px`});
// Planet preview: the sun takes its colour and the line under the name describes it
const tease=['Where machines meet minds','Sense, see, think, speak','Past, present, future','Leading RAISME ANVAYA','Skies, rain and small wonders','Let’s build together'];
document.querySelectorAll('.world').forEach((b,i)=>{const on=()=>{$('#role').textContent=tease[i];$('.sun').style.background=`radial-gradient(${W[i][1]}99,${W[i][1]}22 45%,transparent 70%)`},off=()=>$('.sun').style.background='';b.addEventListener('pointerenter',on);b.addEventListener('focus',on);b.addEventListener('pointerleave',off);b.addEventListener('blur',off)});
// Sensor pulse: a tap on empty space scans outward, pushes the network and detects the nearest planet
let ping;
$('#load').onclick=()=>$('#load').remove();
addEventListener('pointerdown',e=>{if(matchMedia('(prefers-reduced-motion:reduce)').matches||room.classList.contains('open')||$('dialog').open||e.target.closest('button,#load'))return;
ping={x:e.clientX,y:e.clientY,t:performance.now()};
const found=[...document.querySelectorAll('.world')].map(b=>{const r=b.getBoundingClientRect();return{b,d:Math.hypot(r.x+r.width/2-e.clientX,r.y+r.height/2-e.clientY)}}).sort((a,z)=>a.d-z.d);
found.forEach((f,i)=>setTimeout(()=>{f.b.animate([{filter:'brightness(2)',transform:'scale(1.3)'},{filter:'none',transform:'none'}],500);if(!i)$('#role').textContent='Detected: '+f.b.textContent},f.d/.7))});
// Auto tour: any tap or key press stops it
const go=document.createElement('button');go.id='tour';go.textContent='▶ Take the tour';
go.style.cssText='position:absolute;bottom:calc(16px + env(safe-area-inset-bottom));background:#0b0824;border:1px solid #7df9e9;border-radius:99px;padding:10px 20px';
$('#space').append(go);let tour;
const stop=()=>{clearInterval(tour);tour=0};
go.onclick=()=>{stop();let i=0;const step=()=>{if(i===W.length){stop();close();return}room.style.setProperty('--ox','50%');room.style.setProperty('--oy','50%');enter(i++)};step();tour=setInterval(step,6000)};
addEventListener('pointerdown',e=>{if(e.target!==go)stop()});addEventListener('keydown',e=>{if(e.target!==go)stop()});
// Touch screens have no hover, so preview the planets one by one
if(matchMedia('(hover:none)').matches&&!matchMedia('(prefers-reduced-motion:reduce)').matches){let n=0;setInterval(()=>{if(room.classList.contains('open'))return;const b=document.querySelectorAll('.world')[n++%W.length];b.animate([{transform:'none'},{transform:'scale(1.18)'},{transform:'none'}],900)},2600)}
// Swipe between tabs inside a planet
let sx=0,sy=0;stage.addEventListener('touchstart',e=>{sx=e.touches[0].clientX;sy=e.touches[0].clientY},{passive:true});
stage.addEventListener('touchend',e=>{if(e.target.closest('.shots,.pick,.sim,a'))return;const dx=e.changedTouches[0].clientX-sx,dy=e.changedTouches[0].clientY-sy;if(Math.abs(dx)<60||Math.abs(dx)<Math.abs(dy))return;const t=[...stage.querySelector('.pick').children],i=t.findIndex(b=>b.getAttribute('aria-pressed')==='true');t[(i+(dx<0?1:-1)+t.length)%t.length].click()});
// One hands-on feature per planet
function playground(){if(now===1||now===4)return;const m=document.createElement('div');m.className='card sim';const q=x=>m.querySelector(x),h=(t,x)=>m.innerHTML=`<h3>${t}</h3>${x}`;stage.append(m);
if(now===0){h('Robot workshop: deliver the gears','<svg class="pad" viewBox="0 0 400 200" aria-label="Robot arm game"><rect x="20" y="150" width="70" height="40" rx="8" fill="none" stroke="#c6ff5e" stroke-width="3" stroke-dasharray="6 5"/><text x="55" y="175" fill="#fff" text-anchor="middle">BIN</text><text class="part" font-size="30" fill="#ffb454" text-anchor="middle">⚙\uFE0E</text><path fill="none" stroke="#7df9e9" stroke-width="13" stroke-linecap="round" stroke-linejoin="round"/><circle class="j" r="9" fill="#fff"/><circle class="tip" r="11" fill="#c6ff5e"/></svg><p class="read">Move the claw to the gear, then to the bin.</p>');
const v=q('svg'),set=(e,o)=>{for(const k in o)q(e).setAttribute(k,o[k])};let held=false,score=0,g;
const spawn=()=>{g={x:240+Math.random()*120,y:80+Math.random()*80};set('.part',{x:g.x,y:g.y+10})};
const aim=(x,y)=>{const dx=x-200,dy=Math.min(y-190,0),d=Math.max(1,Math.min(199,Math.hypot(dx,dy))),b=Math.atan2(dy,dx),a=b-Math.acos(d/200),ex=200+100*Math.cos(a),ey=190+100*Math.sin(a),tx=200+d*Math.cos(b),ty=190+d*Math.sin(b);set('path',{d:`M200 190L${ex} ${ey}L${tx} ${ty}`});set('.j',{cx:ex,cy:ey});set('.tip',{cx:tx,cy:ty});
if(!held&&Math.hypot(tx-g.x,ty-g.y)<20)held=true;if(held){set('.part',{x:tx,y:ty+10});if(tx<95&&ty>140){held=false;q('.read').textContent='✅ Gears delivered: '+ ++score;spawn()}}};
spawn();aim(200,40);v.onpointermove=v.onpointerdown=e=>{const p=new DOMPoint(e.clientX,e.clientY).matrixTransform(v.getScreenCTM().inverse());aim(p.x,p.y)}}
if(now===2){h('Fly through time','<svg class="pad" viewBox="0 0 400 170"><path d="M25 145C130 150 150 40 220 80S330 70 375 25" fill="none" stroke="#fff4" stroke-width="3" stroke-dasharray="4 8"/><path class="trail" d="M25 145C130 150 150 40 220 80S330 70 375 25" fill="none" stroke="#ffb454" stroke-width="5"/><text class="ship" font-size="30" text-anchor="middle">🚀</text></svg><input type="range" min="0" max="100" step="any" value="0" aria-label="Travel from past to future"><a role="button" tabindex="0">▶ Fly the journey</a>');
const r=q('input'),p=q('.trail'),L=p.getTotalLength();let cur=0,to=0,was=0,run=0;p.style.strokeDasharray=L;
const paint=()=>{const P=p.getPointAtLength(L*cur/100);p.style.strokeDashoffset=L*(1-cur/100);q('.ship').setAttribute('x',P.x);q('.ship').setAttribute('y',P.y+10);const j=cur<33?0:cur<67?1:2;if(j!==was){was=j;stage.querySelector('.pick').children[j].click()}};
const glide=()=>{cur+=(to-cur)*.08;paint();run=m.isConnected&&Math.abs(to-cur)>.1?requestAnimationFrame(glide):0};
const move=()=>{if(!run)glide()};r.oninput=()=>{to=+r.value;move()};q('a').onclick=()=>{cur=0;to=100;r.value=100;move()};q('a').onkeydown=e=>{if(e.key==='Enter')q('a').onclick()};paint()}
if(now===3){const A=[['Technical',60,45],['Academic',340,45],['Cultural',60,165],['Sports',340,165]];
h('Power up ANVAYA','<svg class="pad reactor" viewBox="0 0 400 210">'+A.map(([t,x,y])=>`<g role="button" tabindex="0" aria-label="${t}"><path d="M200 105L${x} ${y}"/><circle cx="${x}" cy="${y}" r="30"/><text x="${x}" y="${y+4}">${t}</text></g>`).join('')+'<circle class="heart" cx="200" cy="105" r="34"/><text class="pct" x="200" y="110">0%</text></svg><p class="read" aria-live="polite">Tap all four to power the club.</p>');
const gs=[...m.querySelectorAll('g')];gs.forEach(b=>{b.onclick=()=>{b.classList.add('on');const n=m.querySelectorAll('g.on').length;q('.pct').textContent=n*25+'%';q('.heart').style.r=34+n*5+'px';if(n===4){q('.reactor').classList.add('full');q('.read').textContent='✨ ANVAYA is fully powered'}};b.onkeydown=e=>{if(e.key==='Enter')b.onclick()}})}
if(now===5){h('Launch a message','<div class="pick">'+['🤝 Collaborate','🎓 Mentor me','🎤 Invite to an event'].map(t=>`<button>${t}</button>`).join('')+'</div><textarea rows="3" aria-label="Your message" placeholder="Hi Rohan, ..."></textarea><a>🚀 Launch message</a><span class="plane">✈️</span>');
const a=q('a'),t=q('textarea'),set=()=>a.href='mailto:rohanmy820@gmail.com?subject=Hello%20from%20your%20portfolio&body='+encodeURIComponent(t.value);
const text=['Hi Rohan, I would like to build something with you. ','Hi Rohan, I can guide you with ','Hi Rohan, we would like to invite you to '];
m.querySelectorAll('button').forEach((b,i)=>b.onclick=()=>{t.value='';let k=0;clearInterval(t.typing);t.typing=setInterval(()=>{t.value=text[i].slice(0,++k);set();if(k>=text[i].length)clearInterval(t.typing)},18)});
t.oninput=()=>{clearInterval(t.typing);set()};set();a.onclick=()=>q('.plane').animate([{opacity:1,transform:'none'},{opacity:0,transform:'translate(60vw,-50vh) rotate(-20deg) scale(2)'}],900)}}
// Photos load by themselves from the photos folder on GitHub. File names start with: sunrise, sunset, moon, star, tree, flower, cloud, sky, rain, travel, building, small
const base=[...photos],keys=['sunrise|sunset','moon|star','tree|forest|flower','cloud|sky','rain|reflect','travel|building','small'];
fetch('https://api.github.com/repos/rohanmy01/Rohan-M-Y/contents/photos').then(r=>r.ok?r.json():[]).then(files=>{
const found=files.filter(f=>/\.(jpe?g|png|webp|gif)$/i.test(f.name)).map(f=>{const i=keys.findIndex(k=>new RegExp('^('+k+')','i').test(f.name));return[base[i<0?6:i][0],'photos/'+encodeURIComponent(f.name)]});
if(!found.length)return;
photos.splice(0,photos.length,...base.flatMap(b=>{const mine=found.filter(x=>x[0]===b[0]).reverse();return mine.length?mine:[b]}));
if(room.classList.contains('open')&&now===4)enter(4)}).catch(()=>{});
// 3D dot portrait: shows only when me.png or me.jpg is in the repository
(function portrait(names){if(!names.length)return;const img=new Image();img.onerror=()=>portrait(names.slice(1));img.onload=()=>{
const W2=innerWidth<700?120:170,H2=Math.round(W2*img.height/img.width),mk=(a,b)=>{const c=document.createElement('canvas');c.width=a;c.height=b;return c};
const x=mk(W2,H2).getContext('2d');x.drawImage(img,0,0,W2,H2);const px=x.getImageData(0,0,W2,H2).data,cut=px[3]<20;
const sm=mk(W2>>4,H2>>4);sm.getContext('2d').drawImage(x.canvas,0,0,sm.width,sm.height);const bx=mk(W2,H2).getContext('2d');bx.drawImage(sm,0,0,W2,H2);const soft=bx.getImageData(0,0,W2,H2).data;
const tx=mk(600,150).getContext('2d');tx.font='130px Archivo Black,Arial Black,sans-serif';tx.textAlign='center';tx.textBaseline='middle';tx.fillText('ROHAN',300,80);const td=tx.getImageData(0,0,600,150).data,word=[];for(let j=0;j<150;j+=2)for(let i=0;i<600;i+=2)if(td[(j*600+i)*4+3]>128)word.push([(i-300)*W2/600,(j-75)*W2/600]);
const lum=k=>(px[k]*.3+px[k+1]*.59+px[k+2]*.11)/255,raw=[];
for(let j=0;j<H2;j++)for(let i=0;i<W2;i++){const k=(j*W2+i)*4,u=i/W2-.5,v=j/H2-.5;if(px[k+3]<100||(!cut&&u*u*4+v*v*3>.9))continue;const edge=Math.min(1,(Math.abs(lum(k)-lum(k+4))+Math.abs(lum(k)-lum(k+W2*4)||0))*3),a=cut?soft[k+3]/255:1;raw.push({i,j,l:lum(k),edge,a})}
[...raw].sort((a,b)=>a.l-b.l).forEach((d,n)=>d.q=n/raw.length);
const data=new Float32Array(raw.length*12);raw.forEach((d,n)=>{const t=word[n%word.length],rim=Math.max(0,1-d.a)*.9;data.set([d.i-W2/2,d.j-H2/2,(d.a*.06+d.q*.02)*W2,Math.min(1,d.q*.8+d.edge*.45+rim),t[0],t[1],Math.random(),Math.random(),...[0,1,2].map(c=>px[(d.j*W2+d.i)*4+c]/255),d.edge],n*12)});
const box=document.createElement('div');box.style.cssText='position:fixed;inset:0;z-index:4;background:radial-gradient(ellipse at 50% 45%,#1d1545,#05030c 72%);overflow:hidden';
box.innerHTML='<b style="position:absolute;top:13%;width:100%;text-align:center;font:400 15vw Archivo Black,sans-serif;color:#ffffff1f;transition:color .9s">ROHAN</b><img alt="Rohan M Y" style="position:absolute;opacity:0;transition:opacity 1.1s;pointer-events:none"><canvas style="position:absolute;inset:0;width:100%;height:100%;touch-action:none"></canvas><div style="position:absolute;bottom:calc(20px + env(safe-area-inset-bottom));width:100%;display:flex;gap:8px;justify-content:center;flex-wrap:wrap"><button>Morph</button><button>Enter my world</button><button>↻ Replay</button></div>';
box.querySelectorAll('button').forEach(b=>b.style.cssText='background:#0b0824cc;border:1px solid #ff8266;border-radius:99px;padding:12px 20px');
const gear=(x,y,r,d,dir)=>`<g transform="translate(${x} ${y})"><g><circle r="${r}" stroke-width="14" stroke-dasharray="${r*.262}"/><circle r="${r-16}"/><path d="M${16-r} 0H${r-16}M0 ${16-r}V${r-16}"/><animateTransform attributeName="transform" type="rotate" from="0" to="${dir*360}" dur="${d}s" repeatCount="indefinite"/></g></g>`;
const sky=document.createElement('div');sky.style.cssText='position:absolute;inset:0;pointer-events:none';
sky.innerHTML=Array.from({length:70},()=>`<i style="position:absolute;left:${Math.random()*100}%;top:${Math.random()*70}%;width:2px;height:2px;border-radius:50%;background:#fff"></i>`).join('')+'<i style="position:absolute;right:9%;top:6%;width:11vmin;height:11vmin;border-radius:50%;box-shadow:-2.6vmin 1.6vmin 0 0 #f4f1d0;filter:drop-shadow(0 0 14px #f4f1d0)"></i><svg width="100%" height="100%" viewBox="0 0 1000 600" preserveAspectRatio="xMidYMid slice" fill="none" stroke="#7df9e9" stroke-width="3" opacity=".22">'+gear(70,520,110,30,1)+gear(215,575,60,16,-1)+gear(945,470,90,24,-1)+'<path stroke-dasharray="14 10" d="M0 300H130L180 350H300M1000 230H860L810 180H720M1000 360H880L840 400H730"><animate attributeName="stroke-dashoffset" from="48" to="0" dur="1.5s" repeatCount="indefinite"/></path></svg>';
box.prepend(sky);sky.querySelectorAll('i').forEach((d,i)=>d.animate([{opacity:.2},{opacity:1}],{duration:900+i*37%1600,iterations:Infinity,direction:'alternate'}));
let wi=0;setInterval(()=>{if(!box.isConnected)return;big.textContent=['ROHAN','EXPLORE','ROBOTICS'][++wi%3];big.animate([{opacity:0,transform:'translateY(30px)'},{opacity:1,transform:'none'}],700)},2600);
const cv=box.querySelector('canvas'),photo=box.querySelector('img'),big=box.querySelector('b'),[morph,enterB,replay]=box.querySelectorAll('button'),gl=cv.getContext('webgl',{premultipliedAlpha:false});if(!gl)return;photo.src=img.src;
const sh=(t,s)=>{const o=gl.createShader(t);gl.shaderSource(o,s);gl.compileShader(o);return o},pr=gl.createProgram();
gl.attachShader(pr,sh(35633,`attribute vec4 a,b,col;uniform vec2 res,ptr,tap;uniform float k,t,p,m,f,yaw,pit,age;varying vec3 c;varying float al;
void main(){float e=clamp(p*1.8-b.z*.8,0.,1.);e=1.-pow(1.-e,3.);
float g=b.w*6.283,R=max(res.x,res.y)/k*(.55+fract(b.z*7.31)*.8);vec3 s=vec3(cos(g)*R,sin(g)*R,(fract(b.w*13.7)-.5)*700.);
vec3 q=mix(a.xyz,vec3(b.xy,0.),m);q=mix(s,q,e);
float sw=(1.-e)*(1.-e)*3.5,cs=cos(sw),sn=sin(sw);q.xy=mat2(cs,sn,-sn,cs)*q.xy;
float cy=cos(yaw),sy=sin(yaw),cx=cos(pit),sx=sin(pit);q.xz=vec2(q.x*cy+q.z*sy,q.z*cy-q.x*sy);q.yz=vec2(q.y*cx-q.z*sx,q.z*cx+q.y*sx);
float per=900./(900.-q.z);vec2 S=res*.5+q.xy*per*k;
vec2 d=S-ptr;float r=length(d),push=smoothstep(110.,0.,r);S+=d/max(r,1.)*push*(30.+b.w*50.);
vec2 d2=S-tap;float r2=length(d2),w=smoothstep(60.,0.,abs(r2-age*900.))*max(0.,1.-age);S+=d2/max(r2,1.)*w*45.;
gl_Position=vec4(S.x/res.x*2.-1.,1.-S.y/res.y*2.,0.,1.);gl_PointSize=max(1.5,k*1.18*per*(1.+push+w+(1.-e)*1.2));
vec3 real=clamp(pow(col.rgb,vec3(.78))*1.12,.07,1.);vec3 fly=mix(vec3(1.,.35,.05),vec3(.35,.95,1.),step(.6,b.z));c=mix(fly,real,smoothstep(.65,1.,e));c+=vec3(.5,.2,0.)*max(0.,a.w-.75)*(1.-col.a);c=mix(c,vec3(1.,.75,.4),m);
float scan=smoothstep(14.,0.,abs(S.y-mod(t*190.,res.y+300.)+150.));c=mix(c,vec3(.45,1.,.95),max(scan*.2,w));al=1.-f;}`));
gl.attachShader(pr,sh(35632,`precision mediump float;varying vec3 c;varying float al;void main(){float r=length(gl_PointCoord-.5);if(r>.5)discard;gl_FragColor=vec4(c,al*smoothstep(.5,.38,r));}`));
gl.linkProgram(pr);gl.useProgram(pr);gl.bindBuffer(34962,gl.createBuffer());gl.bufferData(34962,data,35044);
['a','b','col'].forEach((n,i)=>{const l=gl.getAttribLocation(pr,n);gl.enableVertexAttribArray(l);gl.vertexAttribPointer(l,4,5126,false,48,i*16)});
gl.enable(3042);gl.blendFunc(770,771);const U={};'res ptr tap k t p m f yaw pit age'.split(' ').forEach(n=>U[n]=gl.getUniformLocation(pr,n));
let on=0,goal=0,m=0,f=0,t0=0,X=-999,Y=-999,tx0=0,ty0=0,tt=-9999,yaw=0,pit=0;const still=matchMedia('(prefers-reduced-motion:reduce)').matches;
const set=v=>{on=v;photo.style.opacity=v;big.style.color=v?'#ff3b30':'#ffffff1f'};
morph.onclick=()=>{set(0);goal=1-goal;if(!goal)t0=performance.now()-4200};enterB.onclick=()=>box.remove();replay.onclick=()=>{set(0);goal=m=f=0;t0=performance.now()};
cv.onpointermove=e=>{X=e.clientX;Y=e.clientY};cv.onpointerdown=e=>{X=tx0=e.clientX;Y=ty0=e.clientY;tt=performance.now()};cv.onpointerup=cv.onpointerleave=e=>{if(e.pointerType!=='mouse'||e.type==='pointerleave')X=Y=-999};
function draw(now){if(!box.isConnected)return;const w=innerWidth,h=innerHeight,r=Math.min(2,devicePixelRatio);if(cv.width!==Math.round(w*r)){cv.width=Math.round(w*r);cv.height=Math.round(h*r)}
const k=Math.min(w*.94/W2,h*.74/H2);photo.style.cssText+=`;width:${W2*k}px;height:${H2*k}px;left:${(w-W2*k)/2}px;top:${(h-H2*k)/2}px`;
const ready=!goal&&now-t0>(still?0:5600);if(ready!==!!on)set(ready?1:0);const calm=on||goal;m+=(goal-m)*.06;f+=(on-f)*.05;yaw+=((calm?0:(X<0?Math.sin(now/1700)*.22:(X/w-.5)*.8))-yaw)*.06;pit+=((calm||X<0?0:(Y/h-.5)*.4)-pit)*.06;
gl.viewport(0,0,cv.width,cv.height);gl.clear(16384);gl.uniform2f(U.res,w*r,h*r);gl.uniform2f(U.ptr,X<0?-9999:X*r,Y*r);gl.uniform2f(U.tap,tx0*r,ty0*r);
const V={k:k*r,t:still?0:now/1000,p:still?1:Math.max(0,Math.min(1,(now-t0)/5000)),m,f,yaw:still?0:yaw,pit,age:(now-tt)/1000};for(const n in V)gl.uniform1f(U[n],V[n]);
gl.drawArrays(0,0,raw.length);requestAnimationFrame(draw)}
const show=()=>{set(0);goal=m=f=0;t0=performance.now()+($('#load')?2200:0);document.body.append(box);requestAnimationFrame(draw)};
const again=document.createElement('button');again.textContent='◉ Meet me';again.style.cssText='position:absolute;top:calc(14px + env(safe-area-inset-top));left:14px;background:#0b0824;border:1px solid #ff8266;border-radius:99px;padding:9px 16px';again.onclick=show;$('#space').append(again);show()};img.src=names[0]})(['me.png','me.jpg']);
// A living 3D world behind every planet
(function worlds(){const c=document.createElement('canvas');c.style.cssText='position:absolute;inset:0;width:100%;height:100%;pointer-events:none;z-index:0';room.prepend(c);const g=c.getContext('2d');
const R=(a=1)=>(Math.random()-.5)*2*a,N=n=>Array.from({length:n},(_,i)=>i),seed=N(700).map(()=>[R(),R(),R(),Math.random()]);
let mx=0,my=0;addEventListener('pointermove',e=>{mx=e.clientX/innerWidth-.5;my=e.clientY/innerHeight-.5});
const sphere=(i,n,r)=>{const y=1-2*(i+.5)/n,q=Math.sqrt(1-y*y),a=i*2.39996;return[Math.cos(a)*q*r,y*r,Math.sin(a)*q*r]};
(function draw(ms){requestAnimationFrame(draw);if(!room.classList.contains('open'))return;const t=ms/1000,w=c.width=innerWidth,h=c.height=innerHeight,S=Math.min(w,h)*.5,col=W[now][1];
const ay=(now===2?0:now===1?Math.sin(t*.4)*.5:t*.25)+mx*1.2,ax=(now===1?.55:.25)+my*.8;
const P=([x,y,z])=>{const X=x*Math.cos(ay)+z*Math.sin(ay),Z=z*Math.cos(ay)-x*Math.sin(ay),Y=y*Math.cos(ax)-Z*Math.sin(ax),q=3/(3-(Z*Math.cos(ax)+y*Math.sin(ax)));return[w/2+X*q*S,h/2+Y*q*S,Math.max(.1,q)]};
const dot=(p,r,f=col)=>{const[x,y,q]=P(p);g.fillStyle=f;g.fillRect(x,y,r*q,r*q)};
const line=(a,b,f=col,lw=1)=>{const A=P(a),B=P(b);g.strokeStyle=f;g.lineWidth=lw;g.beginPath();g.moveTo(A[0],A[1]);g.lineTo(B[0],B[1]);g.stroke()};
g.globalCompositeOperation='lighter';g.globalAlpha=.75;
if(now===0){[[1.25,18,1,0],[.8,12,-1.5,1],[.45,8,2.6,2]].forEach(([r,teeth,v,axis])=>{const pt=k=>{const a=k/(teeth*4)*6.283+t*v*.5,rr=r*(k%4<2?1.13:1),u=Math.cos(a)*rr,s=Math.sin(a)*rr;return axis===0?[u,s,0]:axis===1?[u,0,s]:[0,u,s]};N(teeth*4).forEach(k=>{line(pt(k),pt(k+1),col,2);if(k%8===0)line([0,0,0],pt(k))})})}
if(now===1){const scan=(t*.55)%2.2;N(19).forEach(i=>{const u=(i-9)/6;line([u,.7,-1.5],[u,.7,1.5],'#c6ff5e33');line([-1.5,.7,u],[1.5,.7,u],'#c6ff5e33')});
[[-.8,-.3],[.7,.4],[.2,-.9]].forEach(([ox,oz])=>{const d=Math.hypot(ox,oz),hit=Math.abs(d-scan)<.25,f=hit?'#ff5470':col;seed.slice(0,110).forEach(p=>dot([ox+p[0]*.17,.7-p[3]*.7,oz+p[2]*.17],hit?4:2,f))});
N(90).forEach(i=>line([Math.cos(i/90*6.283)*scan,.7,Math.sin(i/90*6.283)*scan],[Math.cos((i+1)/90*6.283)*scan,.7,Math.sin((i+1)/90*6.283)*scan],col,3))}
if(now===2){seed.forEach((p,i)=>{const z=((p[3]+t*.22)%1),f=z*z*3,x=w/2+p[0]*w*.12*(1+f*3)+mx*60*f,y=h/2+p[1]*h*.12*(1+f*3)+my*60*f;g.strokeStyle=i%3?col:'#fff';g.lineWidth=z*3;g.beginPath();g.moveTo(x,y);g.lineTo(x+(x-w/2)*z*.22,y+(y-h/2)*z*.22);g.stroke()})}
if(now===3){const pts=N(90).map(i=>sphere(i,90,1.2+Math.sin(t*2+i)*.04));pts.forEach((p,i)=>{dot(p,5,i%9?col:'#fff');pts.slice(i+1).forEach(o=>{if(Math.hypot(p[0]-o[0],p[1]-o[1],p[2]-o[2])<.5)line(p,o,col+'66')})});const k=Math.floor(t*14)%90;line([0,0,0],pts[k],'#fff',2)}
if(now===4){[['#7df9e9',0],['#ff7ab6',2],['#ffb454',4]].forEach(([f,o])=>N(70).forEach(i=>{const x=i/69*w,y=h*.3+o*h*.05+Math.sin(i*.14+t+o)*h*.09+Math.sin(i*.05-t*.7)*h*.07,gr=g.createLinearGradient(0,y,0,y+h*.25);gr.addColorStop(0,f+'55');gr.addColorStop(1,f+'00');g.fillStyle=gr;g.fillRect(x,y,w/69+1,h*.25)}));
seed.slice(0,260).forEach(p=>{const x=(p[0]*.5+.5)*w,y=((p[3]+t*.25)%1)*h;g.fillStyle='#cfe8ff';g.fillRect(x+mx*40,y,1.2,10+p[2]*6)})}
if(now===5){N(520).forEach(i=>dot(sphere(i,520,1.1),2));N(7).forEach(k=>{const A=sphere(k*67+9,520,1.1),B=sphere(k*41+260,520,1.1),arc=u=>{const v=A.map((a,j)=>a+(B[j]-a)*u),l=Math.hypot(...v)||1,r=1.1+Math.sin(u*3.14)*.5;return v.map(a=>a/l*r)};N(24).forEach(i=>line(arc(i/24),arc((i+1)/24),'#ffffff55'));const u=(t*.4+k/7)%1;dot(arc(u),7,'#fff')})}
g.globalAlpha=1;g.globalCompositeOperation='source-over'})(0)})();
// Home screen: a 3D galaxy with truly orbiting planets. Drag to spin it.
(function galaxy(){const c=document.createElement('canvas');c.style.cssText='position:absolute;inset:0;width:100%;height:100%;pointer-events:none';const space=$('#space');space.prepend(c);const g=c.getContext('2d');
const still=matchMedia('(prefers-reduced-motion:reduce)').matches,planets=()=>[...space.querySelectorAll('.world')];
const stars=Array.from({length:2200},(_,i)=>{const r=Math.pow(Math.random(),.65),arm=i%4*1.571;return{r,a:arm+r*5.5+(Math.random()-.5)*.8,z:(Math.random()-.5)*.14*(1-r),s:Math.random()*2+.5,h:i%7}});
let spin=0,vel=.0016,down=null,hover=null,burst=null,comets=[];
space.style.touchAction='none';
space.addEventListener('pointerdown',e=>{down=e.clientX;burst={x:e.clientX,y:e.clientY,t:performance.now()}});addEventListener('pointerup',()=>down=null);addEventListener('pointercancel',()=>down=null);
addEventListener('pointermove',e=>{if(down!==null){const d=e.clientX-down;down=e.clientX;spin+=d*.006;vel=d*.0004||vel}});
planets().forEach((b,i)=>{b.addEventListener('pointerenter',()=>hover=i);b.addEventListener('pointerleave',()=>hover=null);b.addEventListener('focus',()=>hover=i);b.addEventListener('blur',()=>hover=null)});
(function draw(ms){requestAnimationFrame(draw);if(room.classList.contains('open')||document.querySelector('img[alt="Rohan M Y"]'))return;
const t=ms/1000,w=innerWidth,h=innerHeight,cx=w/2,cy=h/2,rx=Math.min(w*.39,560),ry=h*.32,D=Math.max(w,h)*.62;if(c.width!==w||c.height!==h){c.width=w;c.height=h}
if(hover===null&&down===null&&!still){spin+=vel;vel+=(.0016-vel)*.02}
g.clearRect(0,0,w,h);g.globalCompositeOperation='lighter';
const cols=['#7df9e9','#c6ff5e','#ffb454','#ff7ab6','#ff8266','#b9a4ff','#ffffff'],tint=hover===null?null:W[hover][1];
stars.forEach(p=>{const a=p.a+(still?0:t*.09*(1.3-p.r))+spin*.3,x=cx+Math.cos(a)*p.r*D,y=cy+Math.sin(a)*p.r*D*.48+p.z*D;g.globalAlpha=.25+.55*(1-p.r);g.fillStyle=tint&&p.h<4?tint:cols[p.h];g.fillRect(x,y,p.s,p.s)});
const glow=g.createRadialGradient(cx,cy,0,cx,cy,Math.min(w,h)*.34);glow.addColorStop(0,(tint||'#8a5cff')+'aa');glow.addColorStop(1,'#00000000');g.globalAlpha=.55;g.fillStyle=glow;g.fillRect(0,0,w,h);
g.lineWidth=2;for(let k=0;k<4;k++){g.globalAlpha=.5-k*.09;g.strokeStyle=cols[(k*2)%6];g.beginPath();const R=Math.min(w,h)*(.17+k*.022),s0=t*(k%2?-.8:1.1)+k;g.ellipse(cx,cy,R*1.35,R*.62,Math.sin(t*.3+k)*.35,s0,s0+4.2);g.stroke()}
planets().forEach((b,i)=>{const a=i/6*6.283+spin-1.571,depth=(Math.sin(a)+1)/2,size=Math.max(66,Math.min(w,h)*.14)*(.72+.45*depth),x=cx+Math.cos(a)*rx,y=cy+Math.sin(a)*ry,col=W[i][1];
Object.assign(b.style,{left:x+'px',top:y+'px',width:Math.min(size,132)+'px',zIndex:depth>.5?2:1,fontSize:w<560?'11px':'13px'});
for(let k=1;k<28;k++){const q=a-k*.028;g.globalAlpha=(1-k/28)*.7;g.fillStyle=col;g.beginPath();g.arc(cx+Math.cos(q)*rx,cy+Math.sin(q)*ry,size*.11*(1-k/28),0,6.283);g.fill()}
g.globalAlpha=.8;g.strokeStyle=col;g.lineWidth=1.5;g.beginPath();g.ellipse(x,y,size*.8,size*.24,-.35+i*.2,0,6.283);g.stroke();
const m=t*(1.6+i*.2);g.fillStyle='#fff';g.beginPath();g.arc(x+Math.cos(m)*size*.8*Math.cos(-.35+i*.2)-Math.sin(m)*size*.24*Math.sin(-.35+i*.2),y+Math.cos(m)*size*.8*Math.sin(-.35+i*.2)+Math.sin(m)*size*.24*Math.cos(-.35+i*.2),3.5,0,6.283);g.fill();
g.globalAlpha=hover===i?.95:.14;g.strokeStyle=col;g.lineWidth=hover===i?3:1;g.beginPath();g.moveTo(cx,cy);for(let k=1;k<=16;k++){const u=k/16,j=hover===i&&k<16?(Math.random()-.5)*16:0;g.lineTo(cx+(x-cx)*u+j,cy+(y-cy)*u+j)}g.stroke();
const u=(t*.5+i/6)%1;g.globalAlpha=.9;g.fillStyle=col;g.fillRect(cx+(x-cx)*u-2,cy+(y-cy)*u-2,4,4)});
if(!still&&Math.random()<.025)comets.push({x:Math.random()*w,y:-20,vx:-6-Math.random()*5,vy:4+Math.random()*4,l:1});
comets=comets.filter(m=>m.l>0);comets.forEach(m=>{m.x+=m.vx;m.y+=m.vy;m.l-=.012;const gr=g.createLinearGradient(m.x,m.y,m.x-m.vx*14,m.y-m.vy*14);gr.addColorStop(0,'#fff');gr.addColorStop(1,'#ffffff00');g.globalAlpha=m.l;g.strokeStyle=gr;g.lineWidth=2;g.beginPath();g.moveTo(m.x,m.y);g.lineTo(m.x-m.vx*14,m.y-m.vy*14);g.stroke()});
if(burst){const R=(performance.now()-burst.t)*.8;g.strokeStyle='#7df9e9';for(let k=0;k<3;k++){g.globalAlpha=Math.max(0,1-R/700)/(k+1);g.beginPath();g.arc(burst.x,burst.y,Math.max(0,R-k*40),0,6.283);g.stroke()}if(R>800)burst=null}
g.globalAlpha=1;g.globalCompositeOperation='source-over'})(0)})();
// Particle network that reaches for the pointer
const cv=$('canvas'),g=cv.getContext('2d'),m={x:-999,y:-999};
const size=()=>{cv.width=innerWidth;cv.height=innerHeight};size();onresize=size;onpointermove=e=>{m.x=e.clientX;m.y=e.clientY};
const dots=Array.from({length:60},()=>({x:Math.random()*innerWidth,y:Math.random()*innerHeight,u:Math.random()-.5,v:Math.random()-.5}));
const still=matchMedia('(prefers-reduced-motion:reduce)').matches;
(function draw(){g.clearRect(0,0,cv.width,cv.height);if(ping){const R=(performance.now()-ping.t)*.7;[0,45,90].forEach((o,k)=>{if(R>o){g.strokeStyle=`rgba(125,249,233,${Math.max(0,1-R/900)/(k+1)})`;g.lineWidth=3;g.beginPath();g.arc(ping.x,ping.y,R-o,0,6.283);g.stroke()}});g.lineWidth=1;dots.forEach(d=>{const x=d.x-ping.x,y=d.y-ping.y,l=Math.hypot(x,y)||1;if(Math.abs(l-R)<30){d.x+=x/l*7;d.y+=y/l*7}});if(R>Math.max(900,Math.hypot(cv.width,cv.height)))ping=null}g.fillStyle='#fff8';dots.forEach((d,i)=>{d.x=(d.x+d.u*.5+cv.width)%cv.width;d.y=(d.y+d.v*.5+cv.height)%cv.height;g.fillRect(d.x,d.y,2,2);[m,...dots.slice(i+1)].forEach(o=>{const l=Math.hypot(d.x-o.x,d.y-o.y);if(l<110){g.strokeStyle=`rgba(125,249,233,${(1-l/110)*.4})`;g.beginPath();g.moveTo(d.x,d.y);g.lineTo(o.x,o.y);g.stroke()}})});if(!still)requestAnimationFrame(draw)})();
</script></body></html>
