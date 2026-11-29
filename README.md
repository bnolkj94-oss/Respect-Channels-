<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>قيّم مستواك في الأمن السيبراني</title>
<style>
  * { box-sizing: border-box; margin: 0; font-family: Tahoma, Arial, sans-serif; }
  body { background: #05080d; color: #e6edf3; min-height: 100vh; }

  nav { display: flex; justify-content: space-between; align-items: center; padding: 10px 14px; border-bottom: 1px solid #13202b; font-size: 12px; color: #8b949e; }
  nav .brand { color: #58d6ff; font-weight: bold; }
  nav .links span { margin-left: 12px; cursor: pointer; }
  nav .links span:hover, nav .links .active { color: #58d6ff; }

  .hero { text-align: center; padding: 40px 20px 20px; }
  .badge { display: inline-block; border: 1px solid #14535e; color: #58d6ff; padding: 5px 12px; border-radius: 16px; font-size: 11px; background: #07171c; }
  .hero h1 { font-size: 26px; line-height: 1.7; margin: 20px auto 10px; max-width: 320px; background: linear-gradient(180deg, #ffd27a, #e0a33a); -webkit-background-clip: text; background-clip: text; color: transparent; }
  .hero p { color: #8b949e; font-size: 13px; line-height: 1.8; max-width: 300px; margin: 0 auto 22px; }
  .btn-main { background: linear-gradient(90deg, #14b8a6, #0ea5b7); color: #03121a; border: none; padding: 11px 22px; border-radius: 8px; font-weight: bold; cursor: pointer; font-size: 14px; }

  .shield-wrap { display: flex; justify-content: center; margin: 30px 0 20px; }
  .shield { width: 110px; height: 110px; border-radius: 50%; display: flex; align-items: center; justify-content: center; background: radial-gradient(circle, #0c2a33, #05080d 70%); box-shadow: 0 0 40px rgba(20,184,166,.45), inset 0 0 25px rgba(20,184,166,.25); border: 1px solid #14535e; }

  .section { padding: 20px 16px 50px; max-width: 420px; margin: auto; }
  .section h2 { text-align: center; color: #58d6ff; font-size: 17px; margin-bottom: 6px; }
  .section .sub { text-align: center; color: #8b949e; font-size: 12px; margin-bottom: 18px; }
  .cards { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }
  .card { background: #0b1118; border: 1px solid #1c2c38; border-radius: 12px; padding: 14px; }
  .card:hover { border-color: #14b8a6; box-shadow: 0 0 14px rgba(20,184,166,.2); }
  .card-head { display: flex; align-items: center; gap: 8px; font-weight: bold; font-size: 14px; margin-bottom: 10px; }
  .dot { width: 10px; height: 10px; border-radius: 50%; }
  .tag { display: block; width: 100%; padding: 8px; border-radius: 6px; color: #fff; font-size: 12px; margin-bottom: 6px; cursor: pointer; border: none; }
  .tag.mcq { background: #3b5bdb; }
  .tag.cipher { background: #7c3aed; }

  .quiz { max-width: 420px; margin: 24px auto; padding: 0 16px 40px; }
  .quiz-card { background: #0b1118; border: 1px solid #1c2c38; border-radius: 12px; padding: 20px; }
  .meta { display: flex; justify-content: space-between; font-size: 12px; color: #8b949e; }
  .progress { height: 5px; background: #13202b; border-radius: 4px; overflow: hidden; margin: 10px 0 14px; }
  .bar { height: 100%; background: linear-gradient(90deg, #14b8a6, #58d6ff); width: 0%; transition: width .3s; }
  .question { font-size: 14px; line-height: 1.7; margin: 12px 0; white-space: pre-wrap; direction: ltr; text-align: left; background: #05080d; padding: 12px; border-radius: 8px; border: 1px solid #1c2c38; word-break: break-all; }
  .options button { display: block; width: 100%; margin-bottom: 8px; background: #0f1a24; color: #e6edf3; border: 1px solid #1c2c38; border-radius: 8px; padding: 10px; text-align: right; cursor: pointer; font-size: 13px; }
  .options button:hover:not(:disabled) { border-color: #14b8a6; }
  .options button.correct { background: #0f3d2e; border-color: #3fb950; }
  .options button.wrong { background: #3d1517; border-color: #f85149; }
  input[type=text] { width: 100%; padding: 10px; font-size: 14px; background: #05080d; color: #e6edf3; border: 1px solid #1c2c38; border-radius: 8px; direction: ltr; }
  .btn-next { width: 100%; margin-top: 12px; background: linear-gradient(90deg, #14b8a6, #0ea5b7); color: #03121a; border: none; padding: 10px; border-radius: 8px; font-weight: bold; cursor: pointer; }
  .check { width: 100%; margin-top: 10px; background: #13202b; color: #58d6ff; border: 1px solid #14535e; padding: 10px; border-radius: 8px; cursor: pointer; }
  .feedback { margin-top: 12px; padding: 10px; border-radius: 8px; min-height: 18px; font-size: 13px; }
  .ok { background: #0f2a20; color: #3fb950; }
  .no { background: #2d1417; color: #f85149; }
  .hint { color: #8b949e; font-size: 12px; margin-top: 8px; }
  .result { text-align: center; }
  .score { font-size: 36px; color: #58d6ff; font-weight: bold; margin: 8px 0; }
  .back { background: none; border: none; color: #8b949e; cursor: pointer; margin-bottom: 8px; font-size: 13px; }
</style>
</head>
<body>

<nav>
  <span class="brand">Respect-Channels</span>
  <div class="links">
    <span class="active" onclick="showHome()">الرئيسية</span>
    <span onclick="showHome('test')">اختبار المعرفة</span>
  </div>
</nav>

<div id="app"></div>

<script>
/* ================= بنك أسئلة الاختيار من متعدد (أمثلة، أضف حتى 25 لكل مستوى) ================= */
const MCQ = {
  easy: [
    { q: "ما معنى كلمة Phishing؟", options: ["اختراق الشبكات اللاسلكية", "محاولة خداع المستخدم للحصول على بياناته", "تشفير الملفات", "فحص الثغرات"], answer: 1 },
    { q: "ما وظيفة جدار الحماية (Firewall)؟", options: ["تسريع الإنترنت", "تصفية حركة المرور وفق قواعد أمنية", "حفظ النسخ الاحتياطية", "تحرير الصور"], answer: 1 },
    { q: "أي كلمة مرور هي الأقوى؟", options: ["123456", "password", "Tr!9vQ#2mZ", "qwerty"], answer: 2 },
    { q: "ما البرمجية التي تطلب فدية لفك تشفير الملفات؟", options: ["Ransomware", "Spyware", "Adware", "Worm"], answer: 0 },
  ],
  medium: [
    { q: "ما الفرق بين التشفير المتماثل وغير المتماثل؟", options: ["لا فرق", "المتماثل مفتاح واحد، وغير المتماثل مفتاحان عام وخاص", "المتماثل أبطأ دائماً", "غير المتماثل بلا مفاتيح"], answer: 1 },
    { q: "ما الهجوم الذي يغرق الخادم بطلبات كثيرة؟", options: ["SQL Injection", "XSS", "DDoS", "Brute Force"], answer: 2 },
    { q: "ما الغرض من Salt في تخزين كلمات المرور؟", options: ["زيادة حجم الهاش", "منع هجمات Rainbow Tables", "تسريع تسجيل الدخول", "ضغط كلمة المرور"], answer: 1 },
    { q: "أي منفذ يستخدمه HTTPS افتراضياً؟", options: ["80", "21", "443", "25"], answer: 2 },
  ],
  hard: [
    { q: "ما الذي يجعل مفتاح XOR قصيراً ومتكرراً ضعيفاً؟", options: ["أنه يبطئ العملية", "أن التكرار يسمح بالتحليل الإحصائي واستنتاج المفتاح", "أنه يحتاج إنترنت", "أنه غير مدعوم"], answer: 1 },
    { q: "ما الفرق بين Authentication وAuthorization؟", options: ["لا فرق", "الأولى تتحقق من الهوية والثانية تحدد الصلاحيات", "الأولى للشبكات والثانية للتشفير", "الثانية تسبق الأولى دائماً"], answer: 1 },
    { q: "ما الذي يجعل هجوم Padding Oracle ممكناً؟", options: ["رسائل خطأ مختلفة عن حشو غير صالح في CBC", "استخدام مفاتيح طويلة", "تعطيل التشفير", "استخدام HTTP"], answer: 0 },
    { q: "ما معنى مبدأ Least Privilege؟", options: ["منح أعلى الصلاحيات للجميع", "منح الحد الأدنى من الصلاحيات اللازمة فقط", "منع الدخول نهائياً", "مشاركة كلمة المرور"], answer: 1 },
  ],
  vhard: [
    { q: "لماذا يُعد تشفير Vigenère بمفتاح قصير ضعيفاً على النصوص الطويلة؟", options: ["لأنه بطيء", "لأن تحليل تكرار الحروف يكشف المفتاح", "لأنه غير رياضي", "لأنه يحتاج إنترنت"], answer: 1 },
    { q: "ما الذي يجعل تقنية Zero Trust مختلفة؟", options: ["الثقة بالشبكة الداخلية تلقائياً", "التحقق من كل طلب بغض النظر عن موقعه", "استخدام كلمة مرور واحدة", "إلغاء التشفير"], answer: 1 },
    { q: "ما هدف هجوم Race Condition؟", options: ["استغلال فارق زمني بين التحقق والتنفيذ", "تسريع الخادم", "فك تشفير HTTPS", "تعطيل الطابعة"], answer: 0 },
    { q: "ما الفرق بين Hashing والتشفير؟", options: ["لا فرق", "الهاش اتجاه واحد لا يمكن عكسه، والتشفير يمكن فكه بالمفتاح", "الهاش يمكن عكسه دائماً", "التشفير لا يستخدم مفاتيح"], answer: 1 },
  ],
};

/* ================= أدوات التشفير ================= */
const ALPHA = "ABCDEFGHIJKLMNOPQRSTUVWXYZ";
const rand = (n) => Math.floor(Math.random() * n);
const pick = (arr) => arr[rand(arr.length)];
const randomKey = (len) => Array.from({ length: len }, () => ALPHA[rand(26)]).join("");

function caesar(text, shift) {
  return text.replace(/[A-Z]/g, c => ALPHA[(ALPHA.indexOf(c) + shift + 26) % 26]);
}
function vigenere(text, key) {
  let k = 0;
  return text.replace(/[A-Z]/g, c => {
    const s = ALPHA.indexOf(key[k++ % key.length]);
    return ALPHA[(ALPHA.indexOf(c) + s) % 26];
  });
}
function xorHex(text, key) {
  let out = "";
  for (let i = 0; i < text.length; i++) {
    out += (text.charCodeAt(i) ^ key.charCodeAt(i % key.length)).toString(16).padStart(2, "0");
  }
  return out;
}

/* ================= مولّد تحديات التشفير ================= */
const WORDS = {
  easy:  ["HACK", "CYBER", "SHIELD", "LOGIN", "CODE", "VIRUS", "CLOUD", "ALERT"],
  medium:["PHISHING", "MALWARE", "FIREWALL", "ENCRYPT", "BOTNET"],
  hard:  ["PASSWORD", "NETWORK", "SECURITY", "DATABASE", "PROTOCOL"],
  vhard: ["VULNERABILITY", "AUTHENTICATION", "SOCIALENGINEERING", "PRIVILEGEESCALATION"],
};

function makeCipher(level) {
  const word = pick(WORDS[level]);
  if (level === "easy") {
    const t = rand(3);
    if (t === 0) { const s = 1 + rand(5); return { type: "قيصر", cipher: caesar(word, s), answer: word, hint: `إزاحة ${s} إلى الأمام` }; }
    if (t === 1) return { type: "عكس النص", cipher: word.split("").reverse().join(""), answer: word, hint: "اقرأ النص من النهاية" };
    return { type: "Base64", cipher: btoa(word), answer: word, hint: "ترميز Base64" };
  }
  if (level === "medium") {
    const t = rand(3);
    if (t === 0) { const s = 3 + rand(8); return { type: "قيصر", cipher: caesar(word, s), answer: word, hint: "إزاحة بين 3 و10" }; }
    if (t === 1) { const k = randomKey(3); return { type: "فيجنير", cipher: vigenere(word, k), answer: word, hint: "المفتاح من 3 أحرف" }; }
    return { type: "Base64", cipher: btoa(word), answer: word, hint: "ترميز Base64" };
  }
  if (level === "hard") {
    const t = rand(3);
    if (t === 0) { const k = randomKey(5); return { type: "فيجنير", cipher: vigenere(word, k), answer: word, hint: "المفتاح من 5 أحرف" }; }
    if (t === 1) { const k = String.fromCharCode(65 + rand(26)); return { type: "XOR (بايت واحد)", cipher: xorHex(word, k), answer: word, hint: "الترميز سداسي عشري، والمفتاح حرف واحد" }; }
    const r = word.split("").reverse().join("");
    return { type: "عكس النص ثم Base64", cipher: btoa(r), answer: word, hint: "فك Base64 ثم اعكس النص" };
  }
  // صعب جداً: مرحلتان
  if (rand(2) === 0) {
    const k = randomKey(6);
    return { type: "فيجنير ثم Base64", cipher: btoa(vigenere(word, k)), answer: word, hint: "فك Base64 أولاً، ثم حلّل Vigenère بمفتاح مجهول من 6 أحرف" };
  }
  const k = randomKey(4), shift = 2 + rand(20);
  return { type: "قيصر ثم XOR", cipher: xorHex(caesar(word, shift), k), answer: word, hint: "الترميز سداسي عشري، والمفتاح من 4 أحرف، والإزاحة بين 2 و21" };
}

/* ================= منطق الاختبار ================= */
const LEVEL_NAMES = { easy: "سهل", medium: "متوسط", hard: "صعب", vhard: "صعب جداً" };
let state = {};

function startQuiz(level, mode) {
  const mcq = mode === "cipher" ? [] : [...MCQ[level]].sort(() => Math.random() - 0.5).slice(0, 25);
  const ciphers = mode === "mcq" ? [] : Array.from({ length: 25 }, () => makeCipher(level));
  state = { level, mode, mcq, ciphers, index: 0, score: 0, total: mcq.length + ciphers.length };
  renderQuestion();
}

function renderQuestion() {
  const { index, total, level, mcq, ciphers } = state;
  const isMcq = index < mcq.length;
  const pct = Math.round((index / total) * 100);
  let body;
  if (isMcq) {
    const q = mcq[index];
    body = `<div class="question">${q.q}</div>
      <div class="options">${q.options.map((o, i) => `<button onclick="answerMcq(${i})">${o}</button>`).join("")}</div>`;
  } else {
    const c = ciphers[index - mcq.length];
    body = `<p style="color:#8b949e;font-size:12px">نوع التشفير: ${c.type}</p>
      <div class="question">${c.cipher}</div>
      <input type="text" id="ans" placeholder="اكتب النص الأصلي بالإنجليزية" autocomplete="off" onkeydown="if(event.key==='Enter') answerCipher()">
      <button class="check" onclick="answerCipher()">تحقق</button>
      <div class="hint">تلميح: ${c.hint}</div>`;
  }
  document.getElementById("app").innerHTML = `
    <div class="quiz">
      <button class="back" onclick="showHome('test')">← الرجوع للمستويات</button>
      <div class="quiz-card">
        <div class="meta"><span>المستوى: ${LEVEL_NAMES[level]}</span><span>${index + 1} / ${total}</span></div>
        <div class="progress"><div class="bar" style="width:${pct}%"></div></div>
        <p style="color:#58d6ff;font-size:12px">${isMcq ? "اختيار من متعدد" : "تحدي تشفير"}</p>
        ${body}
        <div class="feedback" id="fb"></div>
        <button class="btn-next" id="nextBtn" style="display:none" onclick="nextQuestion()">التالي</button>
      </div>
    </div>`;
}

function answerMcq(choice) {
  const q = state.mcq[state.index];
  const buttons = document.querySelectorAll(".options button");
  buttons.forEach(b => b.disabled = true);
  buttons[q.answer].classList.add("correct");
  const fb = document.getElementById("fb");
  if (choice === q.answer) { state.score++; fb.className = "feedback ok"; fb.textContent = "إجابة صحيحة ✔"; }
  else { buttons[choice].classList.add("wrong"); fb.className = "feedback no"; fb.textContent = "إجابة خاطئة ✘"; }
  document.getElementById("nextBtn").style.display = "block";
}

function answerCipher() {
  const input = document.getElementById("ans");
  if (input.disabled) return;
  const c = state.ciphers[state.index - state.mcq.length];
  const fb = document.getElementById("fb");
  input.disabled = true;
  if (input.value.trim().toUpperCase() === c.answer) { state.score++; fb.className = "feedback ok"; fb.textContent = "صحيح ✔"; }
  else { fb.className = "feedback no"; fb.textContent = `خطأ ✘ الإجابة: ${c.answer}`; }
  document.getElementById("nextBtn").style.display = "block";
}

function nextQuestion() {
  state.index++;
  if (state.index >= state.total) return showResult();
  renderQuestion();
}

function showResult() {
  const { score, total, level } = state;
  const pct = Math.round((score / total) * 100);
  document.getElementById("app").innerHTML = `
    <div class="quiz"><div class="quiz-card result">
      <h2 style="color:#58d6ff;font-size:17px">انتهى الاختبار</h2>
      <p style="color:#8b949e;font-size:13px">المستوى: ${LEVEL_NAMES[level]}</p>
      <div class="score">${score} / ${total}</div>
      <p style="font-size:13px">النسبة: ${pct}%</p>
      <button class="btn-next" onclick="showHome('test')">اختيار مستوى آخر</button>
    </div></div>`;
}

/* ================= الصفحة الرئيسية ================= */
function showHome(scrollTo) {
  document.getElementById("app").innerHTML = `
    <div class="hero">
      <span class="badge">اختبار المعرفة السيبرانية</span>
      <h1>قيّم مستواك في الأمن السيبراني... واكتشف مدى جاهزيتك لمواجهة التهديدات الرقمية</h1>
      <p>اختبر معلوماتك بأسئلة اختيار من متعدد وتحديات تشفير حقيقية، واعرف مستواك الفعلي.</p>
      <button class="btn-main" onclick="showHome('test')">ابدأ الاختبار الآن</button>
      <div class="shield-wrap">
        <div class="shield">
          <svg width="48" height="48" viewBox="0 0 24 24" fill="none" stroke="#58d6ff" stroke-width="1.8">
            <path d="M12 2l8 3v6c0 5-3.5 9-8 11-4.5-2-8-6-8-11V5l8-3z"/>
            <path d="M9 12l2 2 4-4" stroke="#14b8a6"/>
          </svg>
        </div>
      </div>
    </div>
    <div class="section" id="test">
      <h2>اختبر معرفتك واعرف مستواك الحقيقي</h2>
      <p class="sub">اختر المستوى ثم نوع التحدي</p>
      <div class="cards">
        <div class="card">
          <div class="card-head"><span class="dot" style="background:#3fb950"></span>سهل</div>
          <button class="tag mcq" onclick="startQuiz('easy','mcq')">25 سؤال اختيار</button>
          <button class="tag cipher" onclick="startQuiz('easy','cipher')">25 تحدي تشفير</button>
        </div>
        <div class="card">
          <div class="card-head"><span class="dot" style="background:#a371f7"></span>متوسط</div>
          <button class="tag mcq" onclick="startQuiz('medium','mcq')">25 سؤال اختيار</button>
          <button class="tag cipher" onclick="startQuiz('medium','cipher')">25 تحدي تشفير</button>
        </div>
        <div class="card">
          <div class="card-head"><span class="dot" style="background:#e3b341"></span>صعب</div>
          <button class="tag mcq" onclick="startQuiz('hard','mcq')">25 سؤال اختيار</button>
          <button class="tag cipher" onclick="startQuiz('hard','cipher')">25 تحدي تشفير</button>
        </div>
        <div class="card">
          <div class="card-head"><span class="dot" style="background:#f85149"></span>صعب جداً</div>
          <button class="tag mcq" onclick="startQuiz('vhard','mcq')">25 سؤال اختيار</button>
          <button class="tag cipher" onclick="startQuiz('vhard','cipher')">25 تحدي تشفير</button>
        </div>
      </div>
    </div>`;
  if (scrollTo) setTimeout(() => document.getElementById(scrollTo)?.scrollIntoView({ behavior: "smooth" }), 50);
}

showHome();
</script>
</body>
</html>
