<!doctype html>
<html lang="ar" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>قياس سايبر</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=IBM+Plex+Sans+Arabic:wght@400;600;700&display=swap');
:root{--bg:#090812;--panel:#151323;--line:#ffffff20;--muted:#aaa6bc;--cyan:#48e8ff;--purple:#a855f7;--pink:#ff4ecb}
*{box-sizing:border-box}body{margin:0;background:radial-gradient(ellipse at 15% 0%,#572c8840,transparent 40%),radial-gradient(ellipse at 90% 40%,#008ba62b,transparent 35%),var(--bg);color:#f8f7ff;font-family:"IBM Plex Sans Arabic",sans-serif}
.container{width:min(1000px,calc(100% - 32px));margin:auto}
header{border-bottom:1px solid var(--line);background:#090812d9;position:sticky;top:0;backdrop-filter:blur(14px)}
nav{height:68px;display:flex;align-items:center;justify-content:space-between}
.brand{font-size:20px;font-weight:700}.logo{display:inline-grid;place-items:center;width:36px;height:36px;margin-left:8px;border-radius:12px;background:linear-gradient(135deg,var(--purple),var(--cyan))}
nav a{color:var(--muted);text-decoration:none;margin-right:18px}
.hero{text-align:center;padding:65px 0 35px}.badge{color:#baf8ff;border:1px solid #48e8ff50;border-radius:30px;padding:7px 13px;font-size:13px}
h1{font-size:clamp(38px,7vw,64px);line-height:1.2;margin:20px 0 10px}.grad{color:transparent;background:linear-gradient(90deg,var(--cyan),#b775ff,var(--pink));background-clip:text}
p{color:var(--muted);line-height:1.8}.levels{display:grid;grid-template-columns:repeat(3,1fr);gap:16px;padding:20px 0 55px}
.card,.box{background:#151323dc;border:1px solid var(--line);border-radius:18px;padding:22px}
.card{transition:.2s}.card:hover{transform:translateY(-4px);border-color:#a855f766}.card h2{margin:8px 0}.card p{min-height:54px;font-size:14px}
button{font:inherit;cursor:pointer}.btn{border:0;border-radius:11px;padding:12px 16px;color:white;background:linear-gradient(100deg,#8744e6,#398eea);font-weight:600}
.btn:hover{filter:brightness(1.12)}.btn.alt{background:#ffffff0c;border:1px solid var(--line)}
.card button{width:100%;margin-top:9px}.hidden{display:none!important}
.box{max-width:760px;margin:20px auto 70px}.top{display:flex;justify-content:space-between;color:var(--muted);font-size:14px}
.track{height:6px;background:#ffffff15;border-radius:9px;margin:18px 0;overflow:hidden}.bar{height:100%;width:0;background:linear-gradient(90deg,var(--cyan),var(--purple),var(--pink))}
.q{font-size:20px;line-height:1.7;margin:18px 0}.answers{display:grid;gap:10px}.answer{color:white;text-align:right;padding:13px;border:1px solid var(--line);border-radius:11px;background:#ffffff09}
.answer:hover:not(:disabled){border-color:var(--cyan)}.answer:disabled{opacity:.8}.good{border-color:#55e5a5!important;background:#55e5a51a!important}.bad{border-color:#ff6688!important;background:#ff66881a!important}
.feedback{min-height:28px;margin-top:12px;color:var(--muted)}.row{display:flex;justify-content:space-between;align-items:center;margin-top:16px;gap:10px}
input{width:100%;padding:13px;border-radius:10px;background:#ffffff09;border:1px solid var(--line);color:white;font:inherit;margin:12px 0}
.cipher{direction:ltr;text-align:center;font:700 22px monospace;letter-spacing:2px;color:#a2f5ff;background:#080811;padding:18px;border-radius:12px;word-break:break-word}
.result{text-align:center;padding:20px}.score{font-size:48px;color:var(--cyan);font-weight:bold}
footer{text-align:center;border-top:1px solid var(--line);padding:22px;color:var(--muted);font-size:13px}
@media(max-width:720px){.levels{grid-template-columns:1fr}.hero{padding-top:48px}nav a{font-size:13px;margin-right:8px}}
</style>
</head>
<body>
<header><nav class="container">
  <div class="brand"><span class="logo">⌘</span>قياس سايبر</div>
  <div><a href="#levels">المستويات</a><a href="#about">عن الموقع</a></div>
</nav></header>

<main class="container">
  <div class="hero">
    <span class="badge">منصة تحديات الأمن الرقمي</span>
    <h1>اختبر معرفتك<br><span class="grad">وارفع مستوى حمايتك</span></h1>
    <p>ثلاثة مستويات، اختبارات أمن سيبراني، وألغاز تشفير تفاعلية.</p>
  </div>

  <section id="levels" class="levels"></section>
  <section id="game" class="box hidden">
    <div class="top"><span id="title"></span><span id="count"></span></div>
    <div class="track"><div id="bar" class="bar"></div></div>
    <div id="content"></div>
    <div class="row">
      <button class="btn alt" onclick="back()">المستويات</button>
      <button class="btn" id="next" disabled onclick="next()">التالي</button>
    </div>
  </section>
  <section id="about" style="text-align:center;padding-bottom:55px">
    <h2>تعلّم بالتحدي</h2>
    <p>التحديات تعليمية ومحلية داخل الصفحة، ولا تستهدف مواقع أو أنظمة حقيقية.</p>
  </section>
</main>
<footer>قياس سايبر — تعلّم، اختبر، وطوّر وعيك الرقمي</footer>

<script>
const levels=[
 {id:"easy",name:"سهل",icon:"🟢",desc:"أساسيات الحسابات والخصوصية والتصيد."},
 {id:"medium",name:"متوسط",icon:"🟣",desc:"مفاهيم التشفير والشبكات والاستجابة."},
 {id:"hard",name:"صعب جدًا",icon:"🔴",desc:"تحليل أمني متقدم وتحدٍ ختامي."}
];

const baseQuestions=[
["ما أفضل طريقة لحماية حساب مهم؟",["كلمة مرور فريدة مع مصادقة متعددة العوامل","إعادة استخدام كلمة المرور","مشاركة كلمة المرور","تعطيل قفل الشاشة"],0],
["وصلتك رسالة تطلب كلمة المرور عبر رابط. ماذا تفعل؟",["أدخلها بسرعة","أتحقق من الجهة عبر قناة رسمية","أرسلها للمرسل","أعيد توجيه الرسالة"],1],
["ما فائدة تحديث النظام؟",["إصلاح أخطاء وثغرات وتحسينات","زيادة الإعلانات","إيقاف النسخ الاحتياطي","حذف الحساب"],0],
["ما التصرف الآمن مع مرفق غير متوقع؟",["فتحه فورًا","التحقق من المرسل قبل فتحه","إرساله للجميع","تعطيل الحماية"],1],
["ما المقصود بالمصادقة متعددة العوامل؟",["أكثر من خطوة للتحقق من الهوية","تسجيل الدخول مرتين بكلمة السر نفسها","تغيير اسم الحساب","تثبيت تطبيقين"],0],
["ما خطر إعادة استخدام كلمة المرور؟",["تسرب حساب قد يعرّض حسابات أخرى للخطر","إبطاء الشاشة","منع التحديثات","لا خطر"],0],
["ما فائدة النسخ الاحتياطي؟",["استعادة البيانات عند فقدها أو تعطلها","إلغاء كلمة المرور","إيقاف الإنترنت","تغيير البريد"],0],
["ما التصرف الأنسب عند وصول رمز تحقق لم تطلبه؟",["مشاركته مع المتصل","عدم مشاركته ومراجعة أمان الحساب","نشره","إرساله بالبريد"],1],
["هل HTTPS يثبت أن الموقع موثوق بالكامل؟",["نعم دائمًا","لا؛ يشير إلى اتصال مشفر ولا يضمن صدق الموقع","نعم إذا كان مجانيًا","لا علاقة له بالاتصال"],1],
["ما فائدة قفل الشاشة؟",["تقليل الوصول غير المصرح به للجهاز","زيادة سرعة الشبكة","حذف الملفات","تقوية الإشارة"],0],
["ما التصرف الأفضل على جهاز عام؟",["حفظ كلمة المرور","تسجيل الخروج وعدم حفظ بيانات الدخول","ترك الحساب مفتوحًا","تعطيل القفل"],1],
["ماذا يعني مبدأ أقل صلاحية؟",["منح الصلاحيات اللازمة فقط","منح الجميع صلاحية المدير","منع كل الموظفين","استخدام كلمة مرور واحدة"],0],
["ما المقصود بالتصيد؟",["خداع المستخدم للحصول على معلومات أو دفعه لتصرف غير آمن","نسخ الملفات احتياطيًا","تحديث النظام","قفل الشاشة"],0],
["أي مصدر أفضل لتنزيل تطبيق؟",["متجر رسمي أو موقع المطور الرسمي","رابط مجهول","نافذة منبثقة","ملف من مرسل مجهول"],0],
["ما وظيفة التجزئة المشفرة؟",["إنتاج بصمة للتحقق من سلامة البيانات","استعادة النص الأصلي دائمًا","إخفاء عنوان الموقع","تسريع الإنترنت"],0],
["ما الفرق بين التشفير والتجزئة؟",["التشفير قابل للفك بمفتاح والتجزئة أحادية الاتجاه عادة","لا فرق","التجزئة تحتاج متصفحًا","التشفير بلا مفاتيح"],0],
["لماذا يستخدم الملح عند تخزين كلمات المرور؟",["تقليل فاعلية جداول التجزئة الجاهزة","جعل كلمة المرور أقصر","فك التشفير","إرسالها بالبريد"],0],
["ما فائدة تقسيم الشبكة؟",["تقليل نطاق الوصول بين أجزاء الشبكة","مضاعفة سرعة كل جهاز","إلغاء المصادقة","تشفير الملفات تلقائيًا"],0],
["ما وظيفة نظام كشف التسلل؟",["رصد أنماط نشاط مريبة","ضمان عدم وقوع أي حادث","إنشاء كلمات مرور","إدارة الرواتب"],0],
["ما الغرض من إدارة التصحيحات؟",["تطبيق إصلاحات وتقليل التعرض للمشكلات المعروفة","إضافة حسابات مجهولة","تعطيل السجلات","تغيير أسماء الملفات"],0],
["ما فائدة التوقيع الرقمي؟",["التحقق من المصدر وسلامة البيانات","إخفاء البيانات عن المرسل","ضغط الملفات","إلغاء المفاتيح"],0],
["ما المقصود بسطح الهجوم؟",["المواضع والواجهات التي قد تتعرض لمحاولة وصول أو إساءة استخدام","سرعة الإنترنت","قائمة الموظفين","حجم الشاشة"],0],
["لماذا تُراجع سجلات الدخول؟",["رصد نشاط غير معتاد والتحقيق في الأحداث","تغيير تصميم الموقع","توليد كلمات مرور","إيقاف النسخ الاحتياطي"],0],
["ما الغرض من الاستجابة للحوادث؟",["الاكتشاف والاحتواء والتعافي والتعلم","تجاهل التنبيهات","حذف السجلات","إيقاف التحديثات"],0],
["لماذا تُختبر النسخ الاحتياطية؟",["للتأكد من إمكانية استعادة البيانات","لحذف البيانات","لزيادة التخزين","لإلغاء التشفير"],0]
];

const phrases=[
"SECURITY STARTS WITH YOU","TRUST BUT VERIFY","UPDATE YOUR SYSTEM","PROTECT EVERY ACCOUNT","THINK BEFORE CLICKING",
"KEEP SECRETS PRIVATE","VERIFY THE SENDER","BACKUP YOUR DATA","USE UNIQUE PASSWORDS","REPORT SUSPICIOUS ACTIVITY",
"CHECK EVERY LINK","LOCK YOUR DEVICE","SECURE BY DESIGN","LIMIT ACCESS RIGHTS","REVIEW YOUR SETTINGS",
"DEFENSE IN DEPTH","VERIFY THEN PROCEED","KNOW YOUR DIGITAL RISK","PATCHES MATTER","SAFETY IS A HABIT",
"IDENTITY NEEDS PROOF","KEEP YOUR KEYS SAFE","PREPARE FOR INCIDENTS","LEARN AND IMPROVE","SECURITY REQUIRES PRACTICE"
];
const alphabet="ABCDEFGHIJKLMNOPQRSTUVWXYZ";
let selectedLevel,selectedMode,items,index,score,locked;

function shiftText(text,n){
 return text.replace(/[A-Z]/g,c=>alphabet[(alphabet.indexOf(c)+n)%26]);
}
function makeQuestions(level){
 return baseQuestions.map((q,i)=>{
   let options=q[1].slice(),correct=q[2];
   if(level==="medium"&&i%2){options=[options[1],options[0],options[3],options[2]];correct=1-correct;}
   if(level==="hard"&&i%3===0){options=[options[2],options[3],options[0],options[1]];correct=(correct+2)%4;}
   return {q:q[0],options,correct};
 });
}
function makeCiphers(level){
 const shift=level==="easy"?3:level==="medium"?7:11;
 return phrases.map((phrase,i)=>{
   let encrypted=shiftText(phrase,shift);
   if(level==="hard"&&i%2===1) encrypted=encrypted.split("").reverse().join("");
   return {encrypted,answer:phrase,shift,reverse:level==="hard"&&i%2===1};
 });
}
function renderLevels(){
 document.getElementById("levels").innerHTML=levels.map(l=>`
 <article class="card">
   <div style="font-size:28px">${l.icon}</div><h2>${l.name}</h2><p>${l.desc}</p>
   <button class="btn" onclick="start('${l.id}','quiz')">25 سؤال اختيار</button>
   <button class="btn alt" onclick="start('${l.id}','cipher')">25 تحدي تشفير</button>
 </article>`).join("");
}
function start(level,mode){
 selectedLevel=level;selectedMode=mode;index=0;score=0;locked=false;
 items=mode==="quiz"?makeQuestions(level):makeCiphers(level);
 document.getElementById("levels").classList.add("hidden");
 document.getElementById("about").classList.add("hidden");
 document.getElementById("game").classList.remove("hidden");
 document.getElementById("title").textContent=
   levels.find(x=>x.id===level).name+" — "+(mode==="quiz"?"اختبار اختيار":"تحدي تشفير");
 show();
 document.getElementById("game").scrollIntoView({behavior:"smooth"});
}
function show(){
 locked=false;document.getElementById("next").disabled=true;
 document.getElementById("count").textContent=`${index+1} من 25`;
 document.getElementById("bar").style.width=`${index/25*100}%`;
 const content=document.getElementById("content");
 if(selectedMode==="quiz"){
   const item=items[index];
   content.innerHTML=`<div class="q">${item.q}</div><div class="answers">
   ${item.options.map((o,i)=>`<button class="answer" onclick="choose(${i})">${o}</button>`).join("")}
   </div><div class="feedback" id="feedback"></div>`;
 }else{
   const c=items[index];
   let hint=`فك تشفير قيصر؛ مقدار الإزاحة ${c.shift} أحرف.`;
   if(c.reverse)hint+=" النص معكوس أيضًا.";
   content.innerHTML=`<p>${hint}</p><div class="cipher">${c.encrypted}</div>
   <input id="cipherAnswer" placeholder="اكتب الحل باللغة الإنجليزية" autocomplete="off">
   <button class="btn" onclick="checkCipher()">تحقق من الحل</button>
   <div class="feedback" id="feedback"></div>`;
 }
}
function choose(n){
 if(locked)return;locked=true;
 const item=items[index],buttons=document.querySelectorAll(".answer");
 buttons.forEach((b,i)=>{b.disabled=true;if(i===item.correct)b.classList.add("good");});
 const f=document.getElementById("feedback");
 if(n===item.correct){score++;f.textContent="إجابة صحيحة.";f.style.color="#66eab0";}
 else{buttons[n].classList.add("bad");f.textContent="إجابة غير صحيحة. راجع الإجابة المظللة.";}
 document.getElementById("next").disabled=false;
}
function checkCipher(){
 if(locked)return;
 const answer=document.getElementById("cipherAnswer").value.trim().toUpperCase().replace(/\s+/g," ");
 const f=document.getElementById("feedback");
 if(answer===items[index].answer){
   locked=true;score++;f.textContent="صحيح، تم فك التشفير.";f.style.color="#66eab0";
   document.getElementById("next").disabled=false;
 }else{f.textContent="الإجابة غير صحيحة، جرّب مرة أخرى.";}
}
function next(){
 if(!locked)return;
 index++;
 if(index<25){show();return;}
 document.getElementById("bar").style.width="100%";
 document.getElementById("count").textContent="اكتمل التحدي";
 document.getElementById("content").innerHTML=`<div class="result">
   <div class="score">${score} / 25</div><h2>انتهى التحدي</h2>
   <p>نتيجتك: ${Math.round(score/25*100)}٪</p>
   <button class="btn" onclick="back()">العودة للمستويات</button>
 </div>`;
 document.getElementById("next").disabled=true;
}
function back(){
 document.getElementById("game").classList.add("hidden");
 document.getElementById("levels").classList.remove("hidden");
 document.getElementById("about").classList.remove("hidden");
 document.getElementById("levels").scrollIntoView({behavior:"smooth"});
}
renderLevels();
</script>
</body>
</html>
