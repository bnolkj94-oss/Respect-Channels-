<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>اختبار الأمن السيبراني</title>
<style>
  * { box-sizing: border-box; font-family: Tahoma, Arial, sans-serif; }
  body { margin: 0; background: #0d1117; color: #e6edf3; min-height: 100vh; display: flex; align-items: center; justify-content: center; padding: 16px; }
  .card { background: #161b22; border: 1px solid #30363d; border-radius: 14px; padding: 28px; width: 100%; max-width: 640px; box-shadow: 0 8px 30px rgba(0,0,0,.4); }
  h1 { color: #58a6ff; font-size: 1.4em; text-align: center; margin-top: 0; }
  .levels { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }
  button { background: #21262d; color: #e6edf3; border: 1px solid #30363d; border-radius: 10px; padding: 14px; font-size: 1em; cursor: pointer; transition: .2s; }
  button:hover { border-color: #58a6ff; background: #1f2a37; }
  .hard-btn { border-color: #d29922; }
  .vhard-btn { border-color: #f85149; }
  .primary { background: #238636; border-color: #238636; width: 100%; margin-top: 16px; }
  .primary:hover { background: #2ea043; }
  .progress { height: 8px; background: #21262d; border-radius: 4px; overflow: hidden; margin: 12px 0; }
  .bar { height: 100%; background: #58a6ff; width: 0%; transition: width .3s; }
  .meta { display: flex; justify-content: space-between; font-size: .9em; color: #8b949e; }
  .question { font-size: 1.15em; line-height: 1.8; margin: 18px 0; white-space: pre-wrap; direction: ltr; text-align: left; background: #0d1117; padding: 14px; border-radius: 10px; border: 1px solid #30363d; }
  .options button { display: block; width: 100%; margin-bottom: 10px; text-align: right; }
  .options button.correct { background: #238636; border-color: #238636; }
  .options button.wrong { background: #da3633; border-color: #da3633; }
  input[type=text] { width: 100%; padding: 12px; font-size: 1.05em; background: #0d1117; color: #e6edf3; border: 1px solid #30363d; border-radius: 10px; direction: ltr; }
  .feedback { margin-top: 14px; padding: 12px; border-radius: 10px; min-height: 20px; }
  .ok { background: #12261e; color: #3fb950; }
  .no { background: #2d1417; color: #f85149; }
  .hint { color: #8b949e; font-size: .9em; margin-top: 8px; }
  .result { text-align: center; }
  .score { font-size: 3em; color: #58a6ff; font-weight: bold; }
</style>
</head>
<body>
<div class="card" id="app"></div>

<script>
/* ================= بنك أسئلة الاختيار من متعدد ================= */
const MCQ = {
  easy: [
    { q: "ما معنى كلمة Phishing؟", options: ["اختراق الشبكات اللاسلكية", "محاولة خداع المستخدم للحصول على بياناته", "تشفير الملفات", "فحص الثغرات"], answer: 1 },
    { q: "ما وظيفة جدار الحماية (Firewall)؟", options: ["تسريع الإنترنت", "تصفية حركة المرور وفق قواعد أمنية", "حفظ النسخ الاحتياطية", "تحرير الصور"], answer: 1 },
    { q: "أي كلمة مرور هي الأقوى؟", options: ["123456", "password", "Tr!9vQ#2mZ", "qwerty"], answer: 2 },
    { q: "ما هو البرمجيات الخبيثة التي تطلب فدية لفك تشفير الملفات؟", options: ["Ransomware", "Spyware", "Adware", "Worm"], answer: 0 },
  ],
  medium: [
    { q: "ما الفرق بين التشفير المتماثل والتشفير غير المتماثل؟", options: ["لا يوجد فرق", "المتماثل يستخدم مفتاحاً واحداً، وغير المتماثل مفتاحين عام وخاص", "المتماثل أبطأ دائماً", "غير المتماثل لا يستخدم مفاتيح"], answer: 1 },
    { q: "ما الهجوم الذي يعتمد على إغراق الخادم بطلبات كثيرة؟", options: ["SQL Injection", "XSS", "DDoS", "Brute Force"], answer: 2 },
    { q: "ما الغرض من استخدام Salt في تخزين كلمات المرور؟", options: ["زيادة حجم الهاش", "منع هجمات القوائم المسبقة الحساب (Rainbow Tables)", "تسريع تسجيل الدخول", "ضغط كلمة المرور"], answer: 1 },
    { q: "أي منفذ يستخدمه بروتوكول HTTPS افتراضياً؟", options: ["80", "21", "443", "25"], answer: 2 },
  ],
  hard: [
    { q: "ما الذي يميز هجوم Man-in-the-Middle؟", options: ["تعطيل الخادم", "اعتراض الاتصال بين طرفين وتعديله أو قراءته", "حذف السجلات", "تعديل BIOS"], answer: 1 },
    { q: "ما مزية Perfect Forward Secrecy في TLS؟", options: ["ضغط البيانات", "حماية الجلسات السابقة إذا تم كشف المفتاح الخاص لاحقاً", "تسريع المصادقة", "إلغاء الشهادات"], answer: 1 },
    { q: "ما الثغرة التي تسمح بتنفيذ أوامر نظام عبر مدخلات غير مفلترة؟", options: ["Command Injection", "Clickjacking", "CSRF", "Session Fixation"], answer: 0 },
    { q: "في تحليل السجلات، ما الدلالة الأقوى على هجوم Brute Force؟", options: ["عمليات دخول فاشلة متكررة من عنوان IP واحد خلال فترة قصيرة", "تحديث النظام", "زيادة مساحة القرص", "تغيير الخلفية"], answer: 0 },
  ],
  vhard: [
    { q: "لماذا يُعد استخدام مفتاح XOR قصير ومتكرر على بيانات طويلة ضعيفاً أمنياً؟", options: ["لأنه يبطئ العملية", "لأن أنماط التكرار تسمح بالتحليل الإحصائي واستنتاج المفتاح", "لأنه يحتاج إلى إنترنت", "لأنه غير مدعوم"], answer: 1 },
    { q: "ما الفرق بين Authentication وAuthorization؟", options: ["لا فرق", "الأولى تتحقق من الهوية والثانية تحدد الصلاحيات", "الأولى للشبكات والثانية للتشفير", "الثانية تسبق الأولى دائماً"], answer: 1 },
    { q: "ما الذي يجعل هجوم Padding Oracle ممكناً؟", options: ["كشف رسائل خطأ مختلفة عن حشو غير صالح في تشفير CBC", "استخدام مفاتيح طويلة", "تعطيل التشفير", "استخدام HTTP"], answer: 0 },
    { q: "ما الذي يعنيه مبدأ Least Privilege؟", options: ["منح كل مستخدم أعلى الصلاحيات", "منح المستخدم الحد الأدنى من الصلاحيات اللازمة لعمله فقط", "منع الدخول نهائياً", "مشاركة كلمة المرور"], answer: 1 },
  ],
};

/* ================= أدوات التشفير ================= */
const ALPHA = "ABCDEFGHIJKLMNOPQRSTUVWXYZ";
const rand = (n) => Math.floor(Math.random() * n);
const pick = (arr) => arr[rand(arr.length)];

function caesar(text, shift) {
  return text.replace(/[A-Z]/g, c => ALPHA[(ALPHA.indexOf(c) + shift + 26) % 26]);
}
function vigenere(text, key, decrypt = false) {
  let k = 0;
  return text.replace(/[A-Z]/g, c => {
    const s = ALPHA.indexOf(key[k++ % key.length]) * (decrypt ? -1 : 1);
    return ALPHA[(ALPHA.indexOf(c) + s + 26) % 26];
  });
}
function xorHex(text, key) {
  let out = "";
  for (let i = 0; i < text.length; i++) {
    out += (text.charCodeAt(i) ^ key.charCodeAt(i % key.length)).toString(16).padStart(2, "0");
  }
  return out;
}
const randomKey = (len) => Array.from({ length: len }, () => ALPHA[rand(26)]).join("");

/* ================= مولّد تحديات التشفير حسب المستوى ================= */
const WORDS = {
  easy:  ["HACK", "CYBER", "SHIELD", "LOGIN", "CODE", "VIRUS", "CLOUD", "ALERT"],
  medium:["PHISHING", "MALWARE", "FIREWALL", "ENCRYPT", "BOTNET"],
  hard:  ["RANSOMWARE", "BACKDOOR", "KEYLOGGER", "HASHING", "SANDBOX"],
  vhard: ["VULNERABILITY", "AUTHENTICATION", "SOCIALENGINEERING", "PRIVILEGEESCALATION"],
};

function makeCipherChallenge(level) {
  const word = pick(WORDS[level]);
  let cipher, answer, type, hint;

  if (level === "easy") {
    const t = rand(3);
    if (t === 0) { const s = 1 + rand(5); type = "قيصر"; cipher = caesar(word, s); answer = word; hint = `الإزاحة ${s} إلى الأمام`; }
    else if (t === 1) { type = "عكس النص"; cipher = word.split("").reverse().join(""); answer = word; hint = "اقرأ النص من النهاية"; }
    else { type = "Base64"; cipher = btoa(word); answer = word; hint = "ترميز Base64"; }
  }
  else if (level === "medium") {
    const t = rand(3);
    if (t === 0) { const s = 3 + rand(8); type = "قيصر"; cipher = caesar(word, s); answer = word; hint = `إزاحة بين 3 و10`; }
    else if (t === 1) { const k = randomKey(3); type = "فيجنير"; cipher = vigenere(word, k); answer = word; hint = `المفتاح من 3 أحرف`; }
    else { type = "Base64"; cipher = btoa(word); answer = word; hint = "ترميز Base64"; }
  }
  else if (level === "hard") {
    const t = rand(3);
    if (t === 0) { const k = randomKey(5); type = "فيجنير"; cipher = vigenere(word, k); answer = word; hint = "المفتاح من 5 أحرف"; }
    else if (t === 1) { const k = String.fromCharCode(65 + rand(26)); type = "XOR (بايت واحد)"; cipher = xorHex(word, k); answer = word; hint = "الترميز سداسي عشري، المفتاح حرف واحد"; }
    else { type = "Base64 فوق عكس النص"; cipher = btoa(word.split("").reverse().join("")); answer = word; hint = "فك Base64 ثم اعكس النص"; }
  }
  else { // vhard: متعدد المراحل
    const t = rand(2);
    const phrase = word;
    if (t === 0) {
      const k = randomKey(6);
      type = "فيجنير ثم Base64 (مرحلتان)";
      cipher = btoa(vigenere(phrase, k));
      answer = phrase;
      hint = "فك Base64 أولاً، ثم استخدم مفتاح فيجنير المكوّن من 6 أحرف (غير معلوم) - حاول تحليل النص";
    } else {
      const k = randomKey(4);
      const shift = 2 + rand(20);
      type = "قيصر ثم XOR (مرحلتان)";
      cipher = xorHex(caesar(phrase, shift), k);
      answer = phrase;
      hint = `الترميز سداسي عشري. المفتاح من 4 أحرف، وقيمة الإزاحة من 2 إلى 21`;
    }
  }
  return { type, cipher, answer, hint };
}

/* ================= الحالة وواجهة الاختبار ================= */
const LEVEL_NAMES = { easy: "سهل", medium: "متوسط", hard: "صعب", vhard: "صعب جداً" };
let state = {};

function startQuiz(level) {
  const pool = [...MCQ[level]].sort(() => Math.random() - 0.5).slice(0, 25);
  const ciphers = Array.from({ length: 25 }, () => makeCipherChallenge(level));
  state = { level, mcq: pool, ciphers, index: 0, score: 0, total: pool.length + ciphers.length };
  renderQuestion();
}

function renderQuestion() {
  const app = document.getElementById("app");
  const { index, total, level, mcq, ciphers, score } = state;
  const pct = Math.round((index / total) * 100);
  const isMcq = index < mcq.length;

  let body = "";
  if (isMcq) {
    const q = mcq[index];
    body = `
      <div class="question">${q.q}</div>
      <div class="options">
        ${q.options.map((o, i) => `<button onclick="answerMcq(${i})">${o}</button>`).join("")}
      </div>
      <div class="feedback" id="fb"></div>`;
  } else {
    const c = ciphers[index - mcq.length];
    body = `
      <p style="color:#8b949e">نوع التشفير: ${c.type}</p>
      <div class="question">${c.cipher}</div>
      <input type="text" id="ans" placeholder="اكتب النص الأصلي بالإنجليزية" autocomplete="off"
             onkeydown="if(event.key==='Enter') answerCipher()">
      <button class="primary" onclick="answerCipher()">تحقق</button>
      <div class="hint">تلميح: ${c.hint}</div>
      <div class="feedback" id="fb"></div>`;
  }

  app.innerHTML = `
    <h1>المستوى: ${LEVEL_NAMES[level]}</h1>
    <div class="meta"><span>السؤال ${index + 1} من ${total}</span><span>النتيجة: ${score}</span></div>
    <div class="progress"><div class="bar" style="width:${pct}%"></div></div>
    <p style="color:#8b949e">${isMcq ? "اختيار من متعدد" : "تحدي تشفير"}</p>
    ${body}
    <button class="primary" id="nextBtn" style="display:none" onclick="nextQuestion()">التالي</button>`;
}

function answerMcq(choice) {
  const q = state.mcq[state.index];
  const buttons = document.querySelectorAll(".options button");
  buttons.forEach(b => b.disabled = true);
  buttons[q.answer].classList.add("correct");
  const fb = document.getElementById("fb");
  if (choice === q.answer) {
    state.score++;
    fb.className = "feedback ok"; fb.textContent = "إجابة صحيحة ✔";
  } else {
    buttons[choice].classList.add("wrong");
    fb.className = "feedback no"; fb.textContent = "إجابة خاطئة ✘";
  }
  document.getElementById("nextBtn").style.display = "block";
}

function answerCipher() {
  const input = document.getElementById("ans");
  if (input.disabled) return;
  const c = state.ciphers[state.index - state.mcq.length];
  const guess = input.value.trim().toUpperCase();
  const fb = document.getElementById("fb");
  input.disabled = true;
  if (guess === c.answer) {
    state.score++;
    fb.className = "feedback ok"; fb.textContent = "صحيح ✔";
  } else {
    fb.className = "feedback no"; fb.textContent = `خطأ ✘ الإجابة الصحيحة: ${c.answer}`;
  }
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
    <div class="result">
      <h1>انتهى الاختبار</h1>
      <p>المستوى: ${LEVEL_NAMES[level]}</p>
      <div class="score">${score} / ${total}</div>
      <p>النسبة: ${pct}%</p>
      <button class="primary" onclick="showMenu()">اختيار مستوى آخر</button>
    </div>`;
}

function showMenu() {
  document.getElementById("app").innerHTML = `
    <h1>اختبار الأمن السيبراني</h1>
    <p style="text-align:center;color:#8b949e">اختر المستوى للبدء</p>
    <div class="levels">
      <button onclick="startQuiz('easy')">سهل</button>
      <button onclick="startQuiz('medium')">متوسط</button>
      <button class="hard-btn" onclick="startQuiz('hard')">صعب</button>
      <button class="vhard-btn" onclick="startQuiz('vhard')">صعب جداً</button>
    </div>`;
}

showMenu();
</script>
</body>
</html>
