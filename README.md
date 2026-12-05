<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>سين جيم – لعبة مسابقات</title>
<link href="https://fonts.googleapis.com/css2?family=Tajawal:wght@400;500;800&display=swap" rel="stylesheet">
<style>
:root{--bg:#0d1220;--card:#161d2f;--c2:#1d2640;--line:#2a3452;--gold:#f2b632;--amb:#e8892b;--tx:#e9ecf4;--mut:#8b93a8;--ok:#3ecf8e;--bad:#ef5b5b;color-scheme:dark;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{margin:0;background:radial-gradient(1200px 600px at 50% -10%,#1b2542 0,var(--bg) 60%) fixed,var(--bg);color:var(--tx);font-family:'Tajawal',Tahoma,'Segoe UI',sans-serif;min-height:100vh}
button,input,select{font:inherit;color:inherit}button{cursor:pointer;border:0}
:focus-visible{outline:2px solid var(--gold);outline-offset:2px}
.top{display:flex;justify-content:space-between;align-items:center;gap:10px;padding:10px 14px;border-bottom:1px solid var(--gold);background:var(--card)}.top b{color:var(--gold);font-size:20px;font-weight:800}.top span{color:var(--mut);font-size:13px}
.wrap{max-width:1100px;margin:0 auto;padding:14px 12px 40px}
.btn{background:linear-gradient(180deg,var(--gold),var(--amb));color:#1a1204;font-weight:800;padding:12px 26px;border-radius:12px;font-size:17px}
.btn:disabled{opacity:.4;cursor:not-allowed}
.ghost{background:var(--c2);border:1px solid var(--line);color:var(--tx);padding:9px 14px;border-radius:10px;font-weight:500}
.ghost:hover:not(:disabled){border-color:var(--gold)}.ghost:disabled{opacity:.35;cursor:not-allowed;text-decoration:line-through}
.ghost.sel{background:var(--gold);color:#1a1204;border-color:var(--gold);font-weight:800}
.danger{color:var(--bad)}
.home{min-height:80vh;display:flex;flex-direction:column;align-items:center;justify-content:center;text-align:center;gap:18px}
.home h1{font-size:clamp(54px,16vw,120px);font-weight:800;margin:0;line-height:1;color:var(--gold);text-shadow:0 0 40px rgba(242,182,50,.35)}
.home p{color:var(--mut);margin:0;font-size:18px}.home small button{background:none;color:var(--mut);text-decoration:underline;font-size:14px}
h2{font-size:28px;margin:6px 0 4px;color:var(--gold);text-align:center}
.sub{color:var(--mut);text-align:center;margin:0 0 10px}
.count{position:sticky;top:0;z-index:5;background:var(--card);border:1px solid var(--line);border-radius:12px;padding:10px;text-align:center;margin:10px 0;font-weight:500}
.cats{display:grid;grid-template-columns:repeat(3,1fr);gap:10px}
.cat{position:relative;background:var(--card);border:1px solid var(--line);border-radius:14px;padding:14px 8px 10px;text-align:center;display:flex;flex-direction:column;gap:5px;align-items:center;transition:border-color .15s}
.cat .ic{font-size:clamp(26px,7vw,38px)}.cat b{font-size:clamp(14px,3.6vw,18px)}.cat .d{color:var(--mut);font-size:clamp(11px,2.8vw,13px)}
.bd{display:flex;gap:5px;flex-wrap:wrap;justify-content:center;margin-top:4px}.bd i{font-style:normal;background:var(--c2);border-radius:6px;padding:1px 8px;font-size:12px;color:var(--mut)}
.cat.on{border-color:var(--gold);background:var(--c2);box-shadow:0 0 0 1px var(--gold) inset}
.cat.on::after{content:'✓';position:absolute;top:6px;inset-inline-start:6px;width:20px;height:20px;border-radius:50%;background:var(--gold);color:#1a1204;font-size:13px;font-weight:800;line-height:20px}
.tn{background:var(--card);border:1px solid var(--line);border-radius:16px;padding:16px;margin-top:20px;text-align:center}
.tn div{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin:12px 0 16px}
.tn input,.ad input,.ad select,.pin input{background:var(--bg);border:1px solid var(--line);border-radius:10px;padding:11px;min-width:0;width:100%}
.tn input{text-align:center;font-weight:800;font-size:17px}
.bar{display:flex;justify-content:center;gap:10px;margin-top:16px;flex-wrap:wrap}
.score{display:grid;grid-template-columns:1fr auto 1fr;gap:8px;align-items:center;margin-bottom:12px}
.team{background:var(--card);border:1px solid var(--line);border-radius:14px;padding:8px;text-align:center}
.team b{display:block;font-size:clamp(14px,4vw,19px)}.pt{font-size:clamp(28px,8vw,40px);font-weight:800;color:var(--gold);line-height:1.2}
.vs{background:var(--c2);border:1px solid var(--gold);color:var(--gold);border-radius:50%;width:38px;height:38px;display:grid;place-items:center;font-weight:800;font-size:13px}
.board{display:grid;grid-template-columns:repeat(3,1fr);gap:8px}
.gc{background:var(--card);border:1px solid var(--line);border-radius:12px;padding:8px 5px;display:flex;gap:4px;align-items:stretch}
.vc{flex:1;display:flex;flex-direction:column;gap:6px;justify-content:center}
.mid{flex:1.3;display:flex;flex-direction:column;align-items:center;justify-content:center;text-align:center;font-size:clamp(11px,3vw,14px);font-weight:800;gap:4px}.mid i{font-style:normal;font-size:clamp(20px,6vw,30px)}
.tile{background:var(--c2);color:var(--gold);font-weight:800;font-size:clamp(12px,3.4vw,19px);padding:9px 0;border-radius:8px;border:1px solid var(--line)}
.tile:hover:not(:disabled){border-color:var(--gold)}.tile:disabled{opacity:.2;cursor:default;text-decoration:line-through}
.qs{display:grid;grid-template-columns:1fr 2.2fr 1fr;gap:8px;align-items:start}
.tp{background:var(--card);border:1px solid var(--line);border-top:3px solid var(--gold);border-radius:14px;padding:10px 6px;text-align:center;display:flex;flex-direction:column;gap:6px}
.tp h4{margin:6px 0 0;font-size:13px;color:var(--mut)}.hb{font-size:clamp(10px,2.6vw,13px);padding:7px 3px}
.qc{background:var(--card);border:1px solid var(--line);border-radius:14px;padding:14px 10px;text-align:center;animation:pop .2s ease-out}
@keyframes pop{from{transform:scale(.96);opacity:0}to{transform:none;opacity:1}}
.tag{display:inline-block;background:var(--gold);color:#1a1204;font-weight:800;border-radius:8px;padding:2px 12px}
.tm{display:inline-block;margin-inline-start:6px;color:var(--mut);font-variant-numeric:tabular-nums}
.q{font-size:clamp(17px,4.6vw,28px);font-weight:800;line-height:1.7;margin:12px 0;background:var(--c2);border-radius:12px;padding:12px 8px}
.qc img{max-width:100%;max-height:170px;border-radius:10px;background:#fff;border:1px solid var(--line);margin-top:8px}
.ch{display:grid;grid-template-columns:1fr 1fr;gap:6px;margin:8px 0}
.ch div{background:var(--c2);border:1px solid var(--line);border-radius:10px;padding:10px 4px;font-weight:500;font-size:clamp(13px,3.4vw,17px)}
.ch .gone{opacity:.12}.ch .right{border-color:var(--ok);color:var(--ok);font-weight:800}
.call{color:var(--gold);font-weight:800;margin:6px 0}
.ans{font-size:clamp(20px,5vw,28px);font-weight:800;color:var(--ok);margin:8px 0}
.aw{display:flex;gap:6px;justify-content:center;flex-wrap:wrap;margin:8px 0}
.who{border-top:1px solid var(--line);margin-top:10px;padding-top:10px}
.winner{font-size:clamp(34px,9vw,64px);font-weight:800;color:var(--gold);margin:20px 0 6px;text-align:center}
.fin{display:flex;gap:12px;justify-content:center;margin:14px 0 20px}.fin .team{min-width:140px}
.toast{position:fixed;bottom:18px;inset-inline:12px;margin:auto;max-width:360px;background:var(--gold);color:#1a1204;font-weight:800;text-align:center;padding:10px;border-radius:12px;z-index:30}
.ad .blk{background:var(--card);border:1px solid var(--line);border-radius:14px;padding:12px;margin-bottom:12px}
.ad .hd{display:grid;grid-template-columns:60px 1fr 1fr auto;gap:6px;margin-bottom:8px}
.ad .row{display:flex;flex-wrap:wrap;gap:6px;border-top:1px solid var(--line);padding:8px 0;align-items:center}
.ad .row input{flex:1 1 120px;padding:8px}.ad .row select{width:80px;padding:8px}
.thumb{width:30px;height:30px;object-fit:cover;border-radius:6px;background:#fff;vertical-align:middle}
.pin{max-width:300px;margin:12vh auto;text-align:center;display:flex;flex-direction:column;gap:12px}
.pin input{text-align:center;font-size:22px;letter-spacing:6px}.err{color:var(--bad);min-height:20px}
@media(prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}}
</style>
</head>
<body>
<header class="top"><b>سين جيم</b><span>تحدّى أصحابك والعب بالفريق</span></header>
<div class="wrap" id="app"></div>
<script>
const E=s=>String(s==null?'':s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const svg=s=>'data:image/svg+xml,'+encodeURIComponent('<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 90 60">'+s+'</svg>');
const H=(a,b,c)=>svg(`<rect width="90" height="20" fill="${a}"/><rect y="20" width="90" height="20" fill="${b}"/><rect y="40" width="90" height="20" fill="${c}"/>`);
const V=(a,b,c)=>svg(`<rect width="30" height="60" fill="${a}"/><rect x="30" width="30" height="60" fill="${b}"/><rect x="60" width="30" height="60" fill="${c}"/>`);
const FL=[svg('<rect width="90" height="60" fill="#fff"/><circle cx="45" cy="30" r="17" fill="#bc002d"/>'),svg('<rect width="90" height="60" fill="#d52b1e"/><path d="M40 14h10v12h12v10H50v12H40V36H28V26h12z" fill="#fff"/>'),V('#009246','#fff','#ce2b37'),V('#0055a4','#fff','#ef4135'),H('#000','#dd0000','#ffce00'),svg('<rect width="90" height="30" fill="#fff"/><rect y="30" width="90" height="30" fill="#dc143c"/>')];
const P=a=>a.map(([n,d,i,df,qs])=>({n,d,i,df,qs:qs.map(s=>{const f=s.split('|');return Object.assign({v:+f[0],q:f[1],a:f[2],w:f.slice(3,6)},f[6]?{img:FL[+f[6]-1]}:{})})}));
const FQ='أي دولة يمثلها هذا العلم؟';
const DEF=P([
['جغرافيا','مدن وأنهار ودول','🌍','متوسط',['200|ما عاصمة اليابان؟|طوكيو|بكين|سيول|بانكوك','200|في أي قارة تقع مصر؟|إفريقيا|آسيا|أوروبا|أمريكا الجنوبية','400|ما أطول نهر في إفريقيا؟|النيل|الكونغو|النيجر|الزامبيزي','400|ما عاصمة أستراليا؟|كانبيرا|سيدني|ملبورن|بيرث','600|ما أصغر دولة في العالم مساحةً؟|الفاتيكان|موناكو|سان مارينو|ليختنشتاين','600|ما أعمق بحيرة في العالم؟|بايكال|فيكتوريا|تنجانيقا|سوبيريور']],
['علوم','الجسم والكون والطبيعة','🔬','متوسط',['200|ما الكوكب المعروف بالأحمر؟|المريخ|الزهرة|المشتري|عطارد','200|ما الغاز الذي يحتاجه الإنسان للتنفس؟|الأكسجين|النيتروجين|الهيليوم|الهيدروجين','400|ما الرمز الكيميائي للذهب؟|Au|Ag|Fe|Go','400|ما أكبر عضو في جسم الإنسان؟|الجلد|الكبد|الرئة|القلب','600|كم عدد عظام جسم الإنسان البالغ؟|206|186|226|256','600|ما أسرع حيوان بري؟|الفهد|الأسد|الحصان|الغزال']],
['تاريخ','أحداث وشخصيات','🏛️','صعب',['200|من فتح القسطنطينية؟|محمد الفاتح|صلاح الدين|طارق بن زياد|هارون الرشيد','200|من أول خليفة للمسلمين؟|أبو بكر الصديق|عمر بن الخطاب|عثمان بن عفان|علي بن أبي طالب','400|في أي عام بدأت الحرب العالمية الأولى؟|1914|1939|1905|1918','400|من هزم الصليبيين في معركة حطين؟|صلاح الدين الأيوبي|بيبرس|قطز|نور الدين','600|من مؤسس الدولة الأموية؟|معاوية بن أبي سفيان|عبد الملك بن مروان|الوليد بن عبد الملك|يزيد بن معاوية','600|في أي عام سقطت غرناطة؟|1492|1453|1258|1517']],
['رياضة','كرة القدم وغيرها','⚽','متنوع',['200|كم لاعبًا لكل فريق داخل الملعب في كرة القدم؟|11|9|10|12','200|أي دولة استضافت كأس العالم 2022؟|قطر|روسيا|البرازيل|فرنسا','400|في أي بلد نشأت رياضة الجودو؟|اليابان|الصين|كوريا|تايلاند','400|ما الرياضة التي تُلعب في ويمبلدون؟|التنس|الجولف|الكريكت|الرجبي','600|في أي عام أقيمت أول أولمبياد حديثة؟|1896|1900|1888|1912','600|كم كيلومترًا تقريبًا طول سباق الماراثون؟|42|21|35|50']],
['ألغاز','فكّر خارج الصندوق','🧩','متوسط',['200|شيء كلما أخذت منه كبر، فما هو؟|الحفرة|الجبل|الظل|البحر','200|له عين ولا يرى، فما هو؟|الإبرة|السمكة|الباب|الكاميرا','400|أمشي بلا أرجل وأبكي بلا عيون، فمن أنا؟|السحاب|النهر|الساعة|الشمعة','400|ما الشيء الذي يكتب ولا يقرأ؟|القلم|الكتاب|الحاسوب|الورقة','600|ما الشيء الذي كلما جفّ ابتلّ؟|المنشفة|الصابون|الشمس|المطر','600|ما الذي له مفاتيح ولا يفتح قفلًا؟|لوحة المفاتيح|الباب|الخزنة|السيارة']],
['من الصورة','اكتشف من خلال الصورة','🖼️','سهل',['200|'+FQ+'|اليابان|الصين|كوريا|تايلاند|1','200|'+FQ+'|سويسرا|النمسا|الدنمارك|السويد|2','400|'+FQ+'|إيطاليا|المكسيك|إيرلندا|المجر|3','400|'+FQ+'|فرنسا|هولندا|روسيا|لوكسمبورغ|4','600|'+FQ+'|ألمانيا|بلجيكا|رومانيا|أرمينيا|5','600|'+FQ+'|بولندا|إندونيسيا|موناكو|النمسا|6']]
]);
let data,pin='58204713';
try{const r=localStorage.getItem('qz2_data');if(r)data=JSON.parse(r);const p=localStorage.getItem('qz2_pin');if(p)pin=p}catch(e){}
if(!Array.isArray(data)||!data.length)data=JSON.parse(JSON.stringify(DEF));
const save=()=>{try{localStorage.setItem('qz2_data',JSON.stringify(data))}catch(e){}};
const HL=['📞 اتصال بصديق','✂️ احذف إجابتين','🔄 تبديل السؤال'];
const $=id=>document.getElementById(id);
const mk=()=>[{n:'',s:0,h:[0,0,0]},{n:'',s:0,h:[0,0,0]}];
let S={scr:'home',sel:[],t:mk(),used:{},cur:null,rev:false,ch:null,hid:[],win:null,tm:0,call:0},iv=null;
const nm=i=>S.t[i].n.trim()||['الفريق الأول','الفريق الثاني'][i];
function stop(){clearInterval(iv);iv=null}
function go(s){stop();S.scr=s;S.cur=null;draw()}
function newGame(){S.sel=[];S.used={};S.t=mk();go('cats')}
function tog(i){const k=S.sel.indexOf(i);k<0?S.sel.push(i):S.sel.splice(k,1);const y=scrollY;draw();scrollTo(0,y)}
function start(){if(S.sel.length){S.used={};S.t.forEach(t=>{t.s=0;t.h=[0,0,0]});go('board')}}
function pick(c,q){if(S.used[c+'-'+q])return;S.cur={c,q};S.rev=false;S.ch=null;S.hid=[];S.win=null;S.tm=0;S.call=0;S.scr='q';draw();stop();iv=setInterval(tick,1000)}
function tick(){if(!S.rev){S.tm++;const e=$('tm');if(e)e.textContent=fmt(S.tm)}if(S.call>0){S.call--;const c=$('cl');if(c)c.textContent=S.call}}
const fmt=s=>String(Math.floor(s/60)).padStart(2,'0')+':'+String(s%60).padStart(2,'0');
const Q=()=>data[S.cur.c].qs[S.cur.q];
function showCh(){const q=Q();S.ch=[q.a,...q.w].map(x=>[Math.random(),x]).sort((a,b)=>a[0]-b[0]).map(x=>x[1]);draw()}
function showAns(){S.rev=true;S.call=0;stop();draw()}
function leave(){go('board')}
function back(){if(S.win==null)return;const q=Q();if(S.win>=0)S.t[S.win].s+=q.v;S.used[S.cur.c+'-'+S.cur.q]=1;const left=S.sel.some(ci=>data[ci].qs.some((_,qi)=>!S.used[ci+'-'+qi]));left?go('board'):go('end')}
function toast(m){const e=document.createElement('div');e.className='toast';e.textContent=m;document.body.appendChild(e);setTimeout(()=>e.remove(),2500)}
function help(t,k){const h=S.t[t].h;if(h[k]||S.rev)return;const q=Q();
 if(k===0){S.call=30;toast('اتصال بصديق: ٣٠ ثانية')}
 if(k===1){if(!S.ch)showCh();const w=S.ch.map((x,i)=>i).filter(i=>S.ch[i]!==q.a).sort(()=>Math.random()-.5).slice(0,2);S.hid=w}
 if(k===2){const alt=data[S.cur.c].qs.findIndex((x,i)=>i!==S.cur.q&&x.v===q.v&&!S.used[S.cur.c+'-'+i]);if(alt<0){toast('لا يوجد سؤال بديل بنفس القيمة');return}S.cur.q=alt;S.ch=null;S.hid=[]}
 h[k]=1;draw()}
function boardHtml(){return `<div class="score">${[0,1].map(i=>`<div class="team"><b>${E(nm(i))}</b><div class="pt">${S.t[i].s}</div></div>${i?'':'<div class="vs">ضد</div>'}`).join('')}</div><div class="board">${S.sel.map(ci=>{const c=data[ci],g={200:[],400:[],600:[]};c.qs.forEach((q,qi)=>{(g[q.v]=g[q.v]||[]).push(qi)});const n=Math.max(...Object.values(g).map(x=>x.length),1);
 const cols=[...Array(n)].map((_,k)=>`<div class="vc">${Object.keys(g).sort((a,b)=>a-b).map(v=>{const qi=g[v][k];return qi==null?'':`<button class="tile" ${S.used[ci+'-'+qi]?'disabled':''} onclick="pick(${ci},${qi})">${v}</button>`}).join('')}</div>`);
 cols.splice(1,0,`<div class="mid"><i>${E(c.i)}</i>${E(c.n)}</div>`);return `<div class="gc">${cols.join('')}</div>`}).join('')}</div><div class="bar"><button class="ghost" onclick="go('end')">إنهاء اللعبة</button></div>`}
function qHtml(){const c=data[S.cur.c],q=Q();
 const tp=i=>`<div class="tp"><b>${E(nm(i))}</b><div class="pt">${S.t[i].s}</div><h4>المساعدات</h4>${HL.map((h,k)=>`<button class="ghost hb" ${S.t[i].h[k]||S.rev?'disabled':''} onclick="help(${i},${k})">${h}</button>`).join('')}</div>`;
 const ch=S.ch?`<div class="ch">${S.ch.map((x,i)=>`<div class="${S.hid.includes(i)?'gone':''} ${S.rev&&x===q.a?'right':''}">${E(x)}</div>`).join('')}</div>`:'';
 const mid=`<div class="qc"><span class="tag">${q.v}</span><span class="tm" id="tm">${fmt(S.tm)}</span><div style="color:var(--mut);margin-top:4px">${E(c.n)}</div><div class="q">${E(q.q)}</div>${q.img?`<img src="${q.img}" alt="">`:''}${S.call?`<div class="call">اتصال بصديق: <span id="cl">${S.call}</span></div>`:''}${ch}`+
 (S.rev?`<div class="ans">${E(q.a)}</div><div class="who"><b>من أجاب على السؤال بشكل صحيح؟</b><div class="aw">${[0,1].map(i=>`<button class="ghost ${S.win===i?'sel':''}" onclick="S.win=${i};draw()">${E(nm(i))}</button>`).join('')}<button class="ghost ${S.win===-1?'sel':''}" onclick="S.win=-1;draw()">لا أحد</button></div><button class="btn" ${S.win==null?'disabled':''} onclick="back()">العودة للوحة اللعب</button></div>`:
 `<div class="aw">${S.ch?'':'<button class="ghost" onclick="showCh()">إظهار الاختيارات</button>'}<button class="ghost" onclick="showAns()">إظهار الإجابة</button><button class="ghost" onclick="leave()">رجوع</button></div>`)+`</div>`;
 return `<div class="qs">${tp(0)}${mid}${tp(1)}</div>`}
function adminHtml(){return `<div class="ad"><div class="bar" style="justify-content:space-between;margin:0 0 12px"><h2 style="margin:0">إدارة الفئات والأسئلة</h2><div class="bar" style="margin:0"><button class="ghost" onclick="chPin()">تغيير الرمز</button><button class="ghost danger" onclick="resetAll()">استعادة الافتراضي</button><button class="btn" onclick="go('home')">خروج</button></div></div>`+data.map((c,ci)=>`<div class="blk"><div class="hd"><input value="${E(c.i)}" onchange="upd(${ci},'i',this.value)" aria-label="أيقونة"><input value="${E(c.n)}" onchange="upd(${ci},'n',this.value)" aria-label="اسم الفئة"><input value="${E(c.d)}" onchange="upd(${ci},'d',this.value)" aria-label="وصف الفئة"><button class="ghost danger" onclick="delC(${ci})">حذف الفئة</button></div>`+c.qs.map((q,qi)=>`<div class="row"><select onchange="updQ(${ci},${qi},'v',+this.value,1)">${[200,400,600].map(v=>`<option ${v===q.v?'selected':''}>${v}</option>`).join('')}</select><input style="flex:3 1 200px" value="${E(q.q)}" placeholder="السؤال" onchange="updQ(${ci},${qi},'q',this.value)"><input value="${E(q.a)}" placeholder="الإجابة الصحيحة" onchange="updQ(${ci},${qi},'a',this.value)">${[0,1,2].map(k=>`<input value="${E(q.w[k]||'')}" placeholder="خاطئة ${k+1}" onchange="updW(${ci},${qi},${k},this.value)">`).join('')}<label class="ghost" style="cursor:pointer;padding:5px 8px">${q.img?`<img class="thumb" src="${q.img}" alt="">`:'🖼️'}<input type="file" accept="image/*" hidden onchange="imgUp(${ci},${qi},this)"></label>${q.img?`<button class="ghost" onclick="updQ(${ci},${qi},'img','',1)">✕</button>`:''}<button class="ghost danger" onclick="delQ(${ci},${qi})">حذف</button></div>`).join('')+`<button class="ghost" onclick="addQ(${ci})">+ إضافة سؤال</button></div>`).join('')+`<button class="btn" onclick="addC()">+ فئة جديدة</button></div>`}
function draw(){const a=$('app');
 if(S.scr==='home')a.innerHTML=`<div class="home"><h1>سين جيم</h1><p>لعبة مسابقات لفريقين على جهاز واحد</p><button class="btn" onclick="newGame()">لعبة جديدة</button><small><button onclick="go('pin')">لوحة الأدمن</button></small></div>`;
 else if(S.scr==='cats')a.innerHTML=`<h2>اختر الفئات</h2><p class="sub">اختر الفئات التي تريد اللعب بها</p><div class="count">${S.sel.length} فئة محددة</div><div class="cats">${data.map((c,i)=>`<button class="cat ${S.sel.includes(i)?'on':''}" onclick="tog(${i})"><span class="ic">${E(c.i)}</span><b>${E(c.n)}</b><span class="d">${E(c.d)}</span><span class="bd"><i>${c.qs.length} سؤال</i><i>${E(c.df||'متوسط')}</i></span></button>`).join('')}</div><div class="tn"><h2>أسماء الفرق</h2><div><input value="${E(S.t[0].n)}" placeholder="الفريق الأول" oninput="S.t[0].n=this.value" aria-label="اسم الفريق الأول"><input value="${E(S.t[1].n)}" placeholder="الفريق الثاني" oninput="S.t[1].n=this.value" aria-label="اسم الفريق الثاني"></div><button class="btn" ${S.sel.length?'':'disabled'} onclick="start()">ابدأ اللعب</button></div><div class="bar"><button class="ghost" onclick="go('home')">رجوع</button></div>`;
 else if(S.scr==='board')a.innerHTML=boardHtml();
 else if(S.scr==='q')a.innerHTML=qHtml();
 else if(S.scr==='end'){const [x,y]=S.t;const w=x.s===y.s?'تعادل!':'فاز '+nm(x.s>y.s?0:1);a.innerHTML=`<div class="winner">${E(w)}</div><div class="fin"><div class="team"><b>${E(nm(0))}</b><div class="pt">${x.s}</div></div><div class="team"><b>${E(nm(1))}</b><div class="pt">${y.s}</div></div></div><div class="bar"><button class="btn" onclick="newGame()">لعبة جديدة</button><button class="ghost" onclick="go('home')">الرئيسية</button></div>`}
 else if(S.scr==='pin')a.innerHTML=`<div class="pin"><h2>لوحة الأدمن</h2><input id="pi" type="password" inputmode="numeric" placeholder="الرمز" onkeydown="if(event.key==='Enter')login()"><div class="err" id="er"></div><button class="btn" onclick="login()">دخول</button><button class="ghost" onclick="go('home')">رجوع</button></div>`;
 else if(S.scr==='np')a.innerHTML=`<div class="pin"><h2>رمز جديد</h2><input id="np" type="password" inputmode="numeric" placeholder="4 أرقام أو أكثر"><button class="btn" onclick="setPin()">حفظ</button><button class="ghost" onclick="go('admin')">رجوع</button></div>`;
 else if(S.scr==='admin')a.innerHTML=adminHtml()}
function login(){if($('pi').value===pin)go('admin');else $('er').textContent='الرمز غير صحيح، حاول مرة أخرى'}
function upd(c,k,v){data[c][k]=v;save()}
function updQ(c,q,k,v,r){if(v==='')delete data[c].qs[q][k];else data[c].qs[q][k]=v;save();if(r)draw()}
function updW(c,q,k,v){data[c].qs[q].w[k]=v;save()}
function addQ(c){data[c].qs.push({v:200,q:'',a:'',w:['','','']});save();draw()}
function delQ(c,q){data[c].qs.splice(q,1);save();draw()}
function addC(){data.push({n:'فئة جديدة',d:'وصف قصير',i:'⭐',df:'متوسط',qs:[{v:200,q:'',a:'',w:['','','']}]});save();draw()}
let pend='';
function confirmed(m){if(pend===m){pend='';return true}pend=m;setTimeout(()=>{pend=''},3000);toast(m+' اضغط مرة ثانية للتأكيد');return false}
function delC(c){if(confirmed('حذف الفئة؟')){data.splice(c,1);if(!data.length)data=JSON.parse(JSON.stringify(DEF));save();draw()}}
function resetAll(){if(confirmed('استعادة البيانات الافتراضية؟')){data=JSON.parse(JSON.stringify(DEF));save();draw()}}
function chPin(){go('np')}
function setPin(){const v=$('np').value.trim();if(v.length<4)return;pin=v;try{localStorage.setItem('qz2_pin',v)}catch(e){}go('admin')}
function imgUp(c,q,inp){const f=inp.files[0];if(!f)return;const r=new FileReader();r.onload=()=>{const im=new Image();im.onload=()=>{const k=Math.min(1,600/Math.max(im.width,im.height));const cv=document.createElement('canvas');cv.width=im.width*k;cv.height=im.height*k;cv.getContext('2d').drawImage(im,0,0,cv.width,cv.height);updQ(c,q,'img',cv.toDataURL('image/jpeg',.8),1)};im.src=r.result};r.readAsDataURL(f)}
[...document.body.childNodes].forEach(n=>{if(n.id!=='app'&&n.nodeName!=='SCRIPT'&&n.nodeName!=='HEADER')n.remove()});
draw();
</script>
</body>
</html>
