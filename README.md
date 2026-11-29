<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>اختبر معرفتك بالأمن السيبراني</title>
<style>
  * { box-sizing: border-box; margin: 0; font-family: Tahoma, Arial, sans-serif; }
  body { background: #05080d; color: #e6edf3; min-height: 100vh; }

  /* الشريط العلوي */
  nav { display: flex; justify-content: space-between; align-items: center; padding: 14px 20px; border-bottom: 1px solid #13202b; font-size: .85em; color: #8b949e; }
  nav .brand { color: #58d6ff; font-weight: bold; }
  nav .links span { margin-left: 16px; cursor: pointer; }
  nav .links span:hover, nav .links .active { color: #58d6ff; }

  /* الواجهة الرئيسية */
  .hero { text-align: center; padding: 60px 20px 30px; }
  .badge { display: inline-block; border: 1px solid #14535e; color: #58d6ff; padding: 6px 14px; border-radius: 20px; font-size: .8em; background: #07171c; }
  .hero h1 { font-size: 2.1em; line-height: 1.6; margin: 24px 0 10px; background: linear-gradient(180deg, #ffd27a, #e0a33a); -webkit-background-clip: text; background-clip: text; color: transparent; }
  .hero p { color: #8b949e; line-height: 1.8; max-width: 460px; margin: 0 auto 26px; }
  .btn-main { background: linear-gradient(90deg, #14b8a6, #0ea5b7); color: #03121a; border: none; padding: 13px 26px; border-radius: 10px; font-weight: bold; cursor: pointer; font-size: 1em; }
  .btn-main:hover { filter: brightness(1.1); }

  /* الدرع المتوهج */
  .shield-wrap { display: flex; justify-content: center; margin: 30px 0 10px; }
  .shield { width: 130px; height: 130px; border-radius: 50%; display: flex; align-items: center; justify-content: center; background: radial-gradient(circle, #0c2a33, #05080d 70%); box-shadow: 0 0 40px rgba(20,184,166,.45), inset 0 0 25px rgba(20,184,166,.25); border: 1px solid #14535e; }

  /* قسم الاختبار */
  .section { padding: 30px 20px 50px; max-width: 900px; margin: auto; }
  .section h2 { text-align: center; color: #58d6ff; font-size: 1.4em; margin-bottom: 6px; }
  .section .sub { text-align: center; color: #8b949e; font-size: .9em; margin-bottom: 26px; }
  .cards { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 16px; }
  .card { background: #0b1118; border: 1px solid #1c2c38; border-radius: 14px; padding: 22px; transition: .2s; }
  .card:hover { border-color: #14b8a6; box-shadow: 0 0 18px rgba(20,184,166,.2); }
  .card-head { display: flex; align-items: center; gap: 10px; font-size: 1.15em; font-weight: bold; margin-bottom: 8px; }
  .dot { width: 12px; height: 12px; border-radius: 50%; }
  .card p { color: #8b949e; font-size: .9em; line-height: 1.7; margin-bottom: 16px; min-height: 48px; }
  .tag { display: block; text-align: center; padding: 10px; border-radius: 8px; color: #fff; font-size: .85em; margin-bottom: 8px; cursor: pointer; border: none; width: 100%; }
  .tag.mcq { background: #3b5bdb; }
  .tag.cipher { background: #7c3aed; }
  .tag:hover { filter: brightness(1.15); }

  /* واجهة الاختبار */
  .quiz { max-width: 640px; margin: 30px auto; padding: 0 16px 40px; }
  .quiz-card { background: #0b1118; border: 1px solid #1c2c38; border-radius: 14px; padding: 26px; }
  .meta { display: flex; justify-content: space-between; font-size: .9em; color: #8b949e; }
  .progress { height: 6px; background: #13202b; border-radius: 4px; overflow: hidden; margin: 12px 0 18px; }
  .bar { height: 100%; background: linear-gradient(90deg, #14b8a6, #58d6ff); width: 0%; transition: width .3s; }
  .question { font-size: 1.1em; line-height: 1.8; margin: 16px 0; white-space: pre-wrap; direction: ltr; text-align: left; background: #05080d; padding: 14px; border-radius: 10px; border: 1px solid #1c2c38; }
  .options button { display: block; width: 100%; margin-bottom: 10px; background: #0f1a24; color: #e6edf3; border: 1px solid #1c2c38; border-radius: 10px; padding: 12px; text-align: right; cursor: pointer; font-size: .95em; }
  .options button:hover:not(:disabled) { border-color: #14b8a6; }
  .options button.correct { background: #0f3d2e; border-color: #3fb950; }
  .options button.wrong { background: #3d1517; border-color: #f85149; }
  input[type=text] { width: 100%; padding: 12px; font-size: 1.05em; background: #05080d; color: #e6edf3; border: 1px solid #1c2c38; border-radius: 10px; direction: ltr; }
  .btn-next { width: 100%; margin-top: 14px; background: linear-gradient(90deg, #14b8a6, #0ea5b7); color: #03121a; border: none; padding: 12px; border-radius: 10px; font-weight: bold; cursor: pointer; }
  .check { width: 100%; margin-top: 12px; background: #13202b; color: #58d6ff; border: 1px solid #14535e; padding: 12px; border-radius: 10px; cursor: pointer; }
  .feedback { margin-top: 14px; padding: 12px; border-radius: 10px; min-height: 20px; }
  .ok { background: #0f2a20; color: #3fb950; }
  .no { background: #2d1417; color: #f85149; }
  .hint { color: #8b949e; font-size: .9em; margin-top: 10px; }
  .result { text-align: center; }
  .score { font-size: 3em; color: #58d6ff; font-weight: bold; margin: 10px 0; }
  .back { background: none; border: none; color: #8b949e; cursor: pointer; margin-bottom: 10px; }
</style>
</head>
<body>

<nav>
  <span class="brand">Cyber Level</span>
  <div class="links">
    <span class="active" onclick="showHome()">الرئيسية</span>
    <span onclick="showHome('test')">اختبار الأمن</span>
  </div>
</nav>

<div id="app"></div>

<script>
/* ================= بنك أسئلة الاختيار من متعدد ================= */
const MCQ = {
  easy: [
    { q: "ما معنى كلمة Phishing؟", options: ["اختراق الشبكات اللاسلكية", "محاولة خداع المستخدم للحصول على بياناته", "تشفير الملفات", "فحص الثغرات"], answer: 1 },
    { q: "ما وظيفة جدار الحماية (Firewall)؟", options: ["تسريع الإنترنت", "تصفية حركة المرور وفق قواعد أمنية", "حفظ النسخ الاحتياطية", "تحرير الصور"], answer: 1 },
    { q: "أي كلمة مرور هي الأقوى؟", options: ["123456", "password", "Tr!9vQ#2mZ", "qwerty"], answer: 2 },
    { q: "ما البرمجية الخبيثة التي تطلب فدية لفك تشفير الملفات؟", options: ["Ransomware", "Spyware", "Adware", "Worm"], answer: 0 },
  ],
  medium: [
    { q: "ما الفرق بين التشفير المتماثل وغير المتماثل؟", options: ["لا يوجد فرق", "المتماثل يستخدم مفتاحاً واحداً، وغير المتماثل مفتاحين عام وخاص", "المتماثل أبطأ دائماً", "غير المتماثل لا يستخدم مفاتيح"], answer: 1 },
    { q: "ما الهجوم الذي يعتمد على إغراق الخادم بطلبات كثيرة؟", options: ["SQL Injection", "XSS", "DDoS", "Brute Force"], answer: 2 },
    { q: "ما الغرض من استخدام Salt في تخزين كلمات المرور؟", options: ["زيادة حجم الهاش", "منع هجمات Rainbow Tables", "تسريع تسجيل الدخول", "ضغط كلمة المرور"], answer: 1 },
    { q: "أي منفذ يستخدمه HTTPS افتراضياً؟", options: ["80", "21", "443", "25"], answer: 2 },
  ],
  vhard: [
    { q: "لماذا يُعد مفتاح XOR قصير ومتكرر على بيانات طويلة ضعيفاً؟", options: ["لأنه يبطئ العملية", "لأن أنماط التكرار تسمح بالتحليل الإحصائي واستنتاج المفتاح", "لأنه يحتاج إلى إنترنت", "لأنه غير مدعوم"], answer: 1 },
    { q: "ما الفرق بين Authentication وAuthorization؟", options: ["لا فرق", "الأولى تتحقق من الهوية والثانية تحدد الصلاحيات", "الأولى للشبكات والثانية للتشفير", "الثانية تسبق الأولى دائماً"], answer: 1 },
    { q: "ما الذي يجعل هجوم Padding Oracle ممكناً؟", options: ["رسائل خطأ مختلفة عن حشو غير صالح في تشفير CBC", "استخدام مفاتيح طويلة", "تعطيل التشفير", "استخدام HTTP"], answer: 0 },
    { q: "ما معنى مبدأ Least Privilege؟", options: ["منح كل مستخدم أعلى الصلاحيات", "منح المستخدم الحد الأدنى من الصلاحيات اللازمة فقط", "منع الدخول نهائياً", "مشاركة كلمة المرور"], answer: 1 },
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
  // صعب جداً: مرحلتان
  if (rand(2) === 0) {
    const k = randomKey(6);
    return { type: "فيجنير ثم Base64", cipher: btoa(vigenere(word, k)), answer: word, hint: "فك Base64 أولاً، ثم حلّل Vigenère بمفتاح مجهول من 6 أحرف" };
  }
  const k = randomKey(4), shift = 2 + rand(20);
  return { type: "قيصر ثم XOR", cipher: xorHex(caesar(word, shift), k), answer: word, hint: "الترميز سداسي عشري، والمفتاح من 4 أحرف، والإزاحة بين 2 و21" };
}

/* ================= منطق الاختبار ================= */
const LEVEL_NAMES = { easy: "سهل", medium: "متوسط", vhard: "صعب جداً" };
let state = {};

function startQuiz(level) {
  const mcq = [...MCQ[level]].sort(() => Math.random() - 0.5).slice(0, 25);
  const ciphers = Array.from({ length: 25 }, () => makeCipher(level));
  state = { level, mcq, ciphers, index: 0, score: 0, total: mcq.length + ciphers.length };
  renderQuestion();
}

function renderQuestion() {
  const { index, total, level, mcq, ciphers, score } = state;
  const isMcq = index < mcq.length;
  const pct = Math.round((index / total) * 100);
  let body;
  if (isMcq) {
    const q = mcq[index];
    body = `<div class="question">${q.q}</div>
      <div class="options">${q.options.map((o, i) => `<button onclick="answerMcq(${i})">${o}</button>`).join("")}</div>`;
  } else {
    const c = ciphers[index - mcq.length];
    body = `<p style="color:#8b949e">نوع التشفير: ${c.type}</p>
      <div class="question">${c.cipher}</div>
      <input type="text" id="ans" placeholder="اكتب النص الأصلي بالإنجليزية" autocomplete="off" onkeydown="if(event.key==='Enter') answerCipher()">
      <button class="check" onclick="answerCipher()">تحقق</button>
      <div class="hint">تلميح: ${c.hint}</div>`;
  }
  document.getElementById("app").innerHTML = `
    <div class="quiz">
      <button class="back" onclick="showHome('test')">← الرجوع للمستويات</button>
      <div class="quiz-card">
        <div class="meta"><span>المستوى: ${LEVEL_NAMES[level]}</span><span>السؤال ${index + 1} من ${total}</span></div>
        <div class="progress"><div class="bar" style="width:${pct}%"></div></div>
        <p style="color:#58d6ff;font-size:.9em">${isMcq ? "اختيار من متعدد" : "تحدي تشفير"}</p>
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
      <h2 style="color:#58d6ff">انتهى الاختبار</h2>
      <p style="color:#8b949e">المستوى: ${LEVEL_NAMES[level]}</p>
      <div class="score">${score} / ${total}</div>
      <p>النسبة: ${pct}%</p>
      <button class="btn-next" onclick="showHome('test')">اختيار مستوى آخر</button>
    </div></div>`;
}

/* ================= الصفحات الرئيسية ================= */
function showHome(scrollTo) {
  document.getElementById("app").innerHTML = `
    <div class="hero">
      <span class="badge">اختبار المعرفة السيبرانية</span>
      <h1>قيّم مستواك في الأمن السيبراني... واكتشف مدى جاهزيتك لمواجهة التهديدات الرقمية</h1>
      <p>اختبر معلوماتك بأسئلة اختيار من متعدد وتحديات تشفير حقيقية، وتعرف على مستواك الفعلي.</p>
      <button class="btn-main" onclick="showHome('test')">ابدأ الاختبار الآن</button>
      <div class="shield-wrap">
        <div class="shield">
          <svg width="60" height="60" viewBox="0 0 24 24" fill="none" stroke="#58d6ff" stroke-width="1.8">
            <path d="M12 2l8 3v6c0 5-3.5 9-8 11-4.5-2-8-6-8-11V5l8-3z"/>
            <path d="M9 12l2 2 4-4" stroke="#14b8a6"/>
          </svg>
        </div>
      </div>
    </div>
    <div class="section" id="test">
      <h2>اختبر معرفتك واعرف مستواك الحقيقي</h2>
      <p class="sub">اختر المستوى ثم اختر نوع التحدي</p>
      <div class="cards">
        <div class="card">
          <div class="card-head"><span class="dot" style="background:#3fb950"></span>سهل</div>
          <p>أساسيات الأمن السيبراني والتشفير البسيط للمبتدئين.</p>
          <button class="tag mcq" onclick="startQuiz('easy')">25 سؤال اختيار</button>
          <button class="tag cipher" onclick="startQuiz('easy')">25 تحدي تشفير</button>
        </div>
        <div class="card">
          <div class="card-head"><span class="dot" style="background:#a371f7"></span>متوسط</div>
          <p>أنواع الهجمات وتشفير Vigenère وعلم التشفير الأساسي.</p>
          <button class="tag mcq" onclick="startQuiz('medium')">25 سؤال اختيار</button>
          <button class="tag cipher" onclick="startQuiz('medium')">25 تحدي تشفير</button>
        </div>
        <div class="card">
          <div class="card-head"><span class="dot" style="background:#f85149"></span>صعب جداً</div>
          <p>تحليل متقدم وتشفير متعدد المراحل لمحترفي الأمن.</p>
          <button class="tag mcq" onclick="startQuiz('vhard')">25 سؤال اختيار</button>
          <button class="tag cipher" onclick="startQuiz('vhard')">25 تحدي تشفير</button>
        </div>
      </div>
    </div>`;
  if (scrollTo) setTimeout(() => document.getElementById(scrollTo)?.scrollIntoView({ behavior: "smooth" }), 50);
}

showHome();
</script>
</body>
</html>
