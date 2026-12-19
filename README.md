from pathlib import Path

html = r'''<!DOCTYPE html>
<html lang="my">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#fff0f6">
<title>A Little Surprise For You 💗</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=Nunito:wght@400;600;700;800;900&family=Noto+Sans+Myanmar:wght@400;500;600;700;800&display=swap');
:root{--pink:#ff4f91;--deep:#a33b79;--ink:#38243b;--muted:#806b83;--glass:rgba(255,255,255,.78)}
*{box-sizing:border-box}body{margin:0;min-height:100vh;padding:18px;display:grid;place-items:center;color:var(--ink);font-family:'Nunito','Noto Sans Myanmar',sans-serif;background:radial-gradient(circle at 10% 10%,#ffd1e3 0,transparent 34%),radial-gradient(circle at 90% 85%,#d9d4ff 0,transparent 38%),linear-gradient(145deg,#fff3f7,#f0f1ff);overflow-x:hidden}
#particles{position:fixed;inset:0;pointer-events:none;overflow:hidden;z-index:0}.particle{position:absolute;bottom:-35px;animation:rise linear forwards;opacity:.8}@keyframes rise{to{transform:translateY(-115vh) rotate(35deg);opacity:0}}
.app{position:relative;z-index:1;width:min(100%,440px);padding:20px;border:1px solid #fff;border-radius:32px;background:var(--glass);backdrop-filter:blur(18px);box-shadow:0 25px 80px #8d4d7a24}
.top{display:flex;align-items:center;gap:12px;margin-bottom:18px}.progress{display:flex;gap:6px;flex:1}.seg{height:6px;border-radius:99px;flex:1;background:#f4cddd}.seg.on{background:linear-gradient(90deg,#ff4f91,#b68bff)}.sound{border:1px solid #f3c8dc;background:white;border-radius:99px;padding:7px 11px;color:var(--deep);font-weight:800}
.screen{display:none;animation:enter .45s ease}.screen.active{display:block}@keyframes enter{from{opacity:0;transform:translateY(12px)}to{opacity:1;transform:none}}
.art{width:142px;height:142px;margin:8px auto 18px;border-radius:34px;background:linear-gradient(145deg,#fff,#ffe8f2);display:grid;place-items:center;font-size:76px;box-shadow:0 15px 35px #ed76aa24;animation:bob 2.8s ease-in-out infinite}@keyframes bob{50%{transform:translateY(-7px) rotate(2deg)}}
h1,h2{text-align:center;line-height:1.5;margin:8px 0 10px;font-size:1.32rem}p{line-height:1.85}.sub{text-align:center;color:var(--muted);font-size:.94rem;margin:0 0 18px}
.primary{display:block;width:100%;border:0;border-radius:18px;padding:15px 18px;margin-top:16px;color:white;font-weight:900;font-size:1rem;background:linear-gradient(120deg,#ff4f91,#bd78e8);box-shadow:0 12px 25px #ff5c9b45;cursor:pointer}.primary:active,.option:active{transform:scale(.98)}
.options{display:grid;gap:10px}.option{width:100%;display:flex;align-items:center;gap:12px;text-align:left;border:1.5px solid #f4c9dd;background:#fff;border-radius:18px;padding:12px;color:var(--ink);font:inherit;cursor:pointer;transition:.2s}.emoji{width:44px;height:44px;border-radius:14px;background:#fff0f6;display:grid;place-items:center;font-size:1.45rem;flex-shrink:0}.option strong{display:block}.option small{color:var(--muted)}.option.bad{background:#fff0f1;border-color:#ff8297;animation:shake .3s}.option.good{background:#fff0f7;border-color:#ff4f91}@keyframes shake{25%{transform:translateX(-5px)}75%{transform:translateX(5px)}}
.feedback{min-height:28px;text-align:center;color:var(--pink);font-weight:800;margin-top:12px}
.elements{display:grid;grid-template-columns:1fr 1fr;gap:12px;margin:18px 0}.element{padding:17px 10px;text-align:center;color:#fff;border-radius:22px;background:linear-gradient(145deg,#9871e8,#f16eaa);box-shadow:0 12px 26px #a66de833;transform:scale(.85);opacity:0;transition:.6s}.element.show{transform:scale(1);opacity:1}.element b{display:block;font-size:2.5rem}.element small{opacity:.9}.formula{text-align:center;font-size:1.7rem;font-weight:900;color:#c34f91;margin:12px}.meter{background:#fff;border:1px solid #f4c9dd;border-radius:18px;padding:13px;margin:14px 0}.meterhead{display:flex;justify-content:space-between;color:var(--deep);font-size:.85rem;font-weight:900;margin-bottom:8px}.track{height:10px;background:#ffe3ef;border-radius:99px;overflow:hidden}.fill{height:100%;width:0;background:linear-gradient(90deg,#ff4f91,#a77aff);transition:width 1.2s}
.letter{background:#fff;border:1px solid #f5cddd;border-radius:22px;padding:19px;line-height:2;font-size:.98rem;min-height:170px}.hearts{text-align:center;font-size:1.45rem;letter-spacing:8px;margin-bottom:12px}.glow{text-align:center;color:#e74791;font-weight:900;margin-top:12px;opacity:0;transition:.5s}.datechoices{display:grid;grid-template-columns:1fr 1fr;gap:9px;margin-top:14px}.date{border:1.5px solid #f1c7dc;border-radius:16px;background:#fff;padding:12px 8px;font:inherit;font-weight:800;color:var(--ink);cursor:pointer}.date.selected{background:#ff4f91;color:#fff;border-color:#ff4f91}.note{text-align:center;min-height:28px;color:var(--deep);font-size:.85rem;margin-top:12px}
@media(max-width:360px){body{padding:10px}.app{padding:16px}.art{width:120px;height:120px;font-size:64px}}
</style>
</head>
<body>
<div id="particles"></div>
<main class="app">
 <div class="top"><div class="progress" id="progress"><i class="seg on"></i><i class="seg"></i><i class="seg"></i><i class="seg"></i><i class="seg"></i><i class="seg"></i></div><button class="sound" id="sound">🔊 Sound</button></div>
 <section class="screen active">
  <div class="art">🧸💗</div><h1>ဟေး... မမအတွက်<br>Surprise လေးရှိတယ် ✨</h1><p class="sub">ခဏလေးပဲ အချိန်ပေးပါနော်။ မောင် ပြစရာလေးရှိတယ်။</p><button class="primary" data-next>စလိုက်ရအောင် 💌</button>
 </section>
 <section class="screen">
  <div class="art">🍯</div><h2>ကမ္ဘာပေါ်မှာ အချိုဆုံးက ဘာလဲ?</h2><p class="sub">အဖြေမှန်ရင် နောက်တစ်ဆင့် ပွင့်လာမယ်နော် 🤭</p>
  <div class="options">
   <button class="option" data-correct="false"><span class="emoji">🍫</span><span><strong>Chocolate</strong><small>ချောကလက်</small></span></button>
   <button class="option" data-correct="false"><span class="emoji">🍯</span><span><strong>Honey</strong><small>ပျားရည်</small></span></button>
   <button class="option" data-correct="true"><span class="emoji">🥰</span><span><strong>မမရဲ့ အပြုံး</strong><small>ဒါပေါ့... အဲ့ဒါပဲ</small></span></button>
  </div><div class="feedback" id="feedback"></div>
 </section>
 <section class="screen">
  <div class="art">🙈</div><h2>ဟုတ်တယ်လေ... မမပဲ 💗</h2><p class="sub">မမရဲ့ အပြုံးလေးတစ်ချက်နဲ့တင် မောင့်နေ့တစ်နေ့လုံး လှသွားတယ်။ ဒီထက်ပိုပြီး ပြောစရာလေးရှိသေးတယ်နော်...</p><button class="primary" data-next>နောက်တစ်ခု ကြည့်မယ် →</button>
 </section>
 <section class="screen">
  <h2>ဓာတုဗေဒနဲ့ ပြောရရင်... 🧪</h2><p class="sub">ဒီ element နှစ်ခု ပေါင်းလိုက်ရင် ဘာဖြစ်သွားမလဲ?</p>
  <div class="elements"><div class="element" id="cu"><small>29 · Copper</small><b>Cu</b><small>ကြေးနီ</small></div><div class="element" id="te"><small>52 · Tellurium</small><b>Te</b><small>တယ်လူရီယမ်</small></div></div>
  <div class="formula">Cu + Te = CuTe 💞</div>
  <div class="meter"><div class="meterhead"><span>Sweetness Level</span><span id="pct">0%</span></div><div class="track"><div class="fill" id="fill"></div></div></div>
  <p class="sub">အဲ့ဒါကြောင့် မမက Cute ဖြစ်နေတာပေါ့။ အဖြေက ရှင်းနေပြီနော် 😚</p><button class="primary" data-next>နောက်ဆုံး Surprise →</button>
 </section>
 <section class="screen">
  <div class="hearts">💗 🤍 💙</div><h2>မမရေ... စကားလေးတစ်ခွန်း</h2>
  <div class="letter"><div id="typed"></div><div class="glow" id="glow">အရမ်းချစ်တယ်နော် မမ 🫐</div></div>
  <p class="sub" style="margin-top:14px">မမ ပြုံးနေရင် မောင်လည်း ပျော်တယ်။ ဒီစာလေးက မမအတွက် သီးသန့်ပါ။</p><button class="primary" data-next>မမကို မေးစရာရှိသေးတယ် 🥺</button>
 </section>
 <section class="screen">
  <div class="art">🌷💌</div><h2>မောင်နဲ့ Date လေး သွားမလား? 🥺</h2><p class="sub">မမကြိုက်တာလေး ရွေးပေးနော်။</p>
  <div class="datechoices"><button class="date selected" data-plan="Bubble Tea 🧋">🧋 Bubble Tea</button><button class="date" data-plan="Ice Cream 🍨">🍨 Ice Cream</button><button class="date" data-plan="Photo Walk 📸">📸 Photo Walk</button><button class="date" data-plan="Dinner 🍝">🍝 Dinner</button></div>
  <button class="primary" id="yes">ဟုတ်ကဲ့... သွားမယ် 💗</button><div class="note" id="reply"></div><button class="primary" id="copy" style="background:linear-gradient(120deg,#9275df,#ba8be9);box-shadow:none">Reply စာလေး Copy ယူမယ် ✨</button>
 </section>
</main>
<script>
const screens=[...document.querySelectorAll('.screen')],segs=[...document.querySelectorAll('.seg')];let step=0,plan='Bubble Tea 🧋',soundOn=true,typed=false,accepted=false;
function chime(f=590){if(!soundOn)return;try{let c=new(window.AudioContext||window.webkitAudioContext)(),o=c.createOscillator(),g=c.createGain();o.type='sine';o.frequency.value=f;g.gain.setValueAtTime(.045,c.currentTime);g.gain.exponentialRampToValueAtTime(.001,c.currentTime+.18);o.connect(g);g.connect(c.destination);o.start();o.stop(c.currentTime+.18)}catch(e){}}
function sparks(n=18){let icons=['💗','✨','🌸','🫧','💞'];for(let i=0;i<n;i++){let e=document.createElement('span');e.className='particle';e.textContent=icons[i%icons.length];e.style.left=Math.random()*100+'vw';e.style.fontSize=(15+Math.random()*18)+'px';e.style.animationDuration=(3+Math.random()*3)+'s';document.getElementById('particles').append(e);setTimeout(()=>e.remove(),6200)}}
function go(n){step=n;screens.forEach((s,i)=>s.classList.toggle('active',i===n));segs.forEach((s,i)=>s.classList.toggle('on',i<=n));chime(520+n*65);if(n===3){setTimeout(()=>document.getElementById('cu').classList.add('show'),100);setTimeout(()=>document.getElementById('te').classList.add('show'),280);setTimeout(()=>{document.getElementById('fill').style.width='100%';document.getElementById('pct').textContent='100% ∞'},450)}if(n===4&&!typed){typed=true;let t='မမရေ... မမနဲ့ စကားပြောရတဲ့အချိန်တိုင်း မောင့်အတွက် အမှတ်တရလေးတွေ ဖြစ်နေတယ်။ မမကို ပျော်စေချင်တယ်၊ အမြဲပြုံးနေတာလေး မြင်ချင်တယ်။';let i=0,el=document.getElementById('typed');let timer=setInterval(()=>{el.textContent+=t[i++];if(i>=t.length){clearInterval(timer);document.getElementById('glow').style.opacity=1}},42)}if(n===5)sparks(15)}
document.querySelectorAll('[data-next]').forEach(b=>b.addEventListener('click',()=>go(step+1)));
document.querySelectorAll('.option').forEach(b=>b.addEventListener('click',()=>{if(b.dataset.correct==='true'){b.classList.add('good');document.getElementById('feedback').textContent='မှန်တယ်! မမက အချိုဆုံးပဲ ✨';sparks(12);setTimeout(()=>go(2),850)}else{b.classList.add('bad');document.getElementById('feedback').textContent='ဟင့်အင်း... ထပ်စဉ်းစားကြည့်ဦး 🙈';chime(260);setTimeout(()=>b.classList.remove('bad'),400)}}));
document.querySelectorAll('.date').forEach(b=>b.addEventListener('click',()=>{document.querySelectorAll('.date').forEach(x=>x.classList.remove('selected'));b.classList.add('selected');plan=b.dataset.plan;chime(680)}));
document.getElementById('yes').addEventListener('click',()=>{accepted=true;document.getElementById('reply').textContent='Yayyy! မောင် အရမ်းပျော်သွားပြီ 🥹💗 '+plan+' သွားကြမယ်နော်!';sparks(45);chime(800)});
document.getElementById('copy').addEventListener('click',async()=>{let msg=accepted?'မောင်နဲ့ Date လေး သွားမယ်နော် 💗 '+plan:'Cu + Te = CuTe ပါနော် 🥰 မောင်နဲ့ '+plan+' အတူသွားကြမယ်';try{await navigator.clipboard.writeText(msg);document.getElementById('reply').textContent='Copy ယူပြီးပါပြီ 💌 မမဆီ ပို့လိုက်တော့နော်!'}catch(e){document.getElementById('reply').textContent=msg}sparks(12)});
document.getElementById('sound').addEventListener('click',e=>{soundOn=!soundOn;e.currentTarget.textContent=soundOn?'🔊 Sound':'🔇 Muted';if(soundOn)chime()});
setInterval(()=>{if(Math.random()>.45)sparks(1)},2400);
</script>
</body></html>'''

path = Path("/mnt/data/cute_surprise_website.html")
path.write_text(html, encoding="utf-8")
print(f"Created: {path} ({path.stat().st_size:,} bytes)")
