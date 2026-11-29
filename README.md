<div id="quizScreen" class="quiz-screen" style="display:none;">
  <div class="quiz-card glass">
    <div class="quiz-top">
      <span id="qCounter">1 / 50</span>
      <span id="qCategory" class="cat-level lvl-easy"></span>
      <span id="qTimer" class="timer" style="display:none;">00:00</span>
    </div>
    <div class="progress"><span id="qProgress"></span></div>
    <h3 id="qText"></h3>
    <div id="qBody"></div>
    <div id="qFeedback" class="feedback" style="display:none;"></div>
    <div class="quiz-actions">
      <button id="qHint" class="btn-ghost" style="display:none;">تلميح</button>
      <button id="qNext" class="btn-main" disabled>التالي</button>
    </div>
  </div>
</div>

<div id="resultScreen" class="quiz-screen" style="display:none;">
  <div class="quiz-card glass" id="resultBox"></div>
</div>
.quiz-screen { position: fixed; inset: 0; background: rgba(6,9,19,.96); z-index: 999; display: flex; align-items: center; justify-content: center; padding: 20px; overflow-y: auto; }
.quiz-card { width: 100%; max-width: 720px; padding: 32px; border-radius: 22px; }
.quiz-top { display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 10px; margin-bottom: 14px; font-family: 'Fira Code', monospace; color: #94a3b8; }
.progress { height: 8px; border-radius: 8px; background: rgba(255,255,255,.06); overflow: hidden; margin-bottom: 24px; }
.progress span { display: block; height: 100%; width: 0; background: linear-gradient(90deg, var(--neon), var(--emerald)); box-shadow: 0 0 12px var(--neon); transition: width .4s; }
.quiz-card h3 { font-size: 1.25rem; line-height: 1.8; margin-bottom: 20px; }
.opt { display: block; width: 100%; text-align: right; padding: 14px 18px; margin-bottom: 12px; border-radius: 12px; background: rgba(255,255,255,.04); border: 1px solid var(--glass-border); color: #e2e8f0; font-family: inherit; font-size: 1rem; cursor: pointer; transition: .25s; }
.opt:hover { border-color: var(--neon); }
.opt.correct { border-color: var(--emerald); background: rgba(16,185,129,.15); }
.opt.wrong { border-color: #ef4444; background: rgba(239,68,68,.12); }
.cipher-input { width: 100%; padding: 16px; border-radius: 12px; background: #030610; color: var(--neon); border: 1px solid var(--neon); font-family: 'Fira Code', monospace; font-size: 1.1rem; direction: ltr; text-align: center; }
.feedback { margin-top: 18px; padding: 16px; border-radius: 12px; line-height: 1.8; border-right: 4px solid var(--neon); background: rgba(0,240,255,.06); }
.quiz-actions { display: flex; justify-content: space-between; gap: 12px; margin-top: 24px; }
.btn-main { padding: 12px 28px; border-radius: 12px; border: none; font-family: inherit; font-weight: 700; color: var(--bg); background: linear-gradient(135deg, var(--neon), var(--emerald)); cursor: pointer; }
.btn-main:disabled { opacity: .4; cursor: not-allowed; }
.btn-ghost { padding: 12px 22px; border-radius: 12px; border: 1px solid var(--gold); color: var(--gold); background: transparent; font-family: inherit; cursor: pointer; }
.timer { color: var(--gold); }
 const ALL_QUESTIONS = [
  ...(typeof QUESTIONS_EASY !== 'undefined' ? QUESTIONS_EASY : []),
  ...(typeof QUESTIONS_EASY_BATCH2 !== 'undefined' ? QUESTIONS_EASY_BATCH2 : []),
  ...(typeof QUESTIONS_EASY_BATCH3 !== 'undefined' ? QUESTIONS_EASY_BATCH3 : []),
  ...(typeof QUESTIONS_MEDIUM !== 'undefined' ? QUESTIONS_MEDIUM : []),
  ...(typeof QUESTIONS_HARD !== 'undefined' ? QUESTIONS_HARD : [])
];

let quiz = { list: [], i: 0, score: 0, wrong: [], hintsUsed: 0, timerId: null, seconds: 0, timed: false, answered: false };

function startQuiz(level, category = null, timed = false) {
  let list = ALL_QUESTIONS.filter(q => q.level === level && (!category || q.category === category));
  list = list.sort(() => Math.random() - 0.5);
  Object.assign(quiz, { list, i: 0, score: 0, wrong: [], hintsUsed: 0, seconds: 0, timed, answered: false });
  document.getElementById('quizScreen').style.display = 'flex';
  document.getElementById('resultScreen').style.display = 'none';
  document.getElementById('qTimer').style.display = timed ? 'inline' : 'none';
  clearInterval(quiz.timerId);
  if (timed) quiz.timerId = setInterval(() => {
    quiz.seconds++;
    const m = String(Math.floor(quiz.seconds / 60)).padStart(2, '0');
    const s = String(quiz.seconds % 60).padStart(2, '0');
    document.getElementById('qTimer').textContent = `${m}:${s}`;
  }, 1000);
  renderQuestion();
}

function renderQuestion() {
  const total = quiz.list.length;
  if (quiz.i >= total) return showResults();
  const q = quiz.list[quiz.i];
  quiz.answered = false;
  document.getElementById('qCounter').textContent = `${quiz.i + 1} / ${total}`;
  document.getElementById('qCategory').textContent = q.category;
  document.getElementById('qProgress').style.width = `${(quiz.i / total) * 100}%`;
  document.getElementById('qText').textContent = q.q;
  document.getElementById('qFeedback').style.display = 'none';
  document.getElementById('qNext').disabled = true;
  const hintBtn = document.getElementById('qHint');
  hintBtn.style.display = q.type === 'cipher' ? 'inline-block' : 'none';
  hintBtn.onclick = () => {
    quiz.hintsUsed++;
    const fb = document.getElementById('qFeedback');
    fb.style.display = 'block';
    fb.textContent = 'تلميح: ' + q.hint;
  };
  const body = document.getElementById('qBody');
  if (q.type === 'mcq') {
    body.innerHTML = q.options.map((o, idx) => `<button class="opt" data-idx="${idx}">${o}</button>`).join('');
    body.querySelectorAll('.opt').forEach(b => b.onclick = () => answerMCQ(+b.dataset.idx));
  } else {
    body.innerHTML = `<input id="cipherIn" class="cipher-input" autocomplete="off" placeholder="اكتب الإجابة هنا"/>`;
    const inp = document.getElementById('cipherIn');
    inp.focus();
    inp.onkeydown = e => { if (e.key === 'Enter' && !quiz.answered) answerCipher(inp.value); };
  }
}

function answerMCQ(idx) {
  if (quiz.answered) return;
  quiz.answered = true;
  const q = quiz.list[quiz.i];
  const btns = document.querySelectorAll('.opt');
  btns[q.answer].classList.add('correct');
  if (idx !== q.answer) { btns[idx].classList.add('wrong'); quiz.wrong.push({ q, given: q.options[idx] }); }
  else quiz.score++;
  finishAnswer(idx === q.answer, q.explanation);
}

function answerCipher(value) {
  if (quiz.answered) return;
  quiz.answered = true;
  const q = quiz.list[quiz.i];
  const ok = value.trim().toLowerCase() === String(q.answer).toLowerCase();
  if (ok) quiz.score++; else quiz.wrong.push({ q, given: value.trim() || '—' });
  document.getElementById('cipherIn').style.borderColor = ok ? 'var(--emerald)' : '#ef4444';
  finishAnswer(ok, (ok ? 'إجابة صحيحة. ' : `الإجابة الصحيحة: ${q.answer}. `) + q.explanation);
}

function finishAnswer(ok, text) {
  const fb = document.getElementById('qFeedback');
  fb.style.display = 'block';
  fb.style.borderRightColor = ok ? 'var(--emerald)' : '#ef4444';
  fb.textContent = text;
  document.getElementById('qNext').disabled = false;
}

document.getElementById('qNext').onclick = () => { quiz.i++; renderQuestion(); };

function rank(pct) {
  if (pct >= 90) return { name: 'خبير', color: 'var(--gold)' };
  if (pct >= 70) return { name: 'متقدم', color: 'var(--emerald)' };
  if (pct >= 50) return { name: 'متوسط', color: 'var(--neon)' };
  return { name: 'مبتدئ', color: '#94a3b8' };
}

function showResults() {
  clearInterval(quiz.timerId);
  document.getElementById('quizScreen').style.display = 'none';
  const total = quiz.list.length;
  const pct = total ? Math.round((quiz.score / total) * 100) : 0;
  const r = rank(pct);
  const review = quiz.wrong.map(w => `<li style="margin-bottom:12px;"><b>${w.q.q}</b><br>إجابتك: ${w.given}<br>${w.q.explanation}</li>`).join('');
  document.getElementById('resultBox').innerHTML = `
    <h2 class="section-title">النتيجة</h2>
    <p>الدرجة: <b>${quiz.score} / ${total}</b> (${pct}%)</p>
    <p>الرتبة الأمنية: <b style="color:${r.color}">${r.name}</b></p>
    <p>التلميحات المستخدمة: ${quiz.hintsUsed}${quiz.timed ? ` | الوقت: ${document.getElementById('qTimer').textContent}` : ''}</p>
    <h4 style="margin:20px 0 10px;">مراجعة الأخطاء</h4>
    <ul style="padding-right:18px;">${review || '<li>لا توجد أخطاء، أحسنت.</li>'}</ul>
    <div class="quiz-actions">
      <button class="btn-ghost" onclick="window.print()">طباعة الشهادة</button>
      <button class="btn-main" onclick="document.getElementById('resultScreen').style.display='none'">إغلاق</button>
    </div>`;
  document.getElementById('resultScreen').style.display = 'flex';
}
const QUESTIONS_EASY = [
  { id: "E1", level: "easy", category: "أمان الحساب والجوال", type: "mcq", q: "ما أفضل طريقة لحماية حسابك عند تسجيل الدخول؟", options: ["كلمة مرور قصيرة وسهلة التذكر", "تفعيل التحقق بخطوتين", "مشاركة كلمة المرور مع الأصدقاء", "حفظ كلمة المرور في ورقة مكشوفة"], answer: 1, explanation: "التحقق بخطوتين يضيف طبقة حماية ثانية، فحتى لو سُرقت كلمة المرور لا يستطيع المهاجم الدخول دون الرمز الثاني." },
  { id: "E2", level: "easy", category: "أساسيات كلمات المرور", type: "mcq", q: "أي كلمة مرور هي الأقوى؟", options: ["123456", "ahmed1990", "Tr!8vQ#2pLm", "password"], answer: 2, explanation: "كلمة المرور القوية طويلة وتجمع بين الأحرف الكبيرة والصغيرة والأرقام والرموز، وليست مرتبطة بمعلومات شخصية." },
  { id: "E3", level: "easy", category: "كشف التصيد", type: "mcq", q: "وصلتك رسالة نصية: \"تم تعليق حسابك، اضغط الرابط لتفعيله\". ما التصرف الصحيح؟", options: ["الضغط على الرابط بسرعة", "الرد بالبيانات المطلوبة", "عدم الضغط والتواصل مع الجهة عبر قنواتها الرسمية", "تحويل الرسالة لأصدقائك"], answer: 2, explanation: "هذا أسلوب تصيد شائع يستعجلك لتقع في الفخ. تحقق دائماً من الجهة عبر تطبيقها أو موقعها الرسمي." },
  { id: "E4", level: "easy", category: "أمان الحساب والجوال", type: "mcq", q: "اتصل شخص يدّعي أنه من الدعم الفني ويطلب رمز التحقق (OTP). ماذا تفعل؟", options: ["أعطيه الرمز لأنه من الدعم", "أعطيه الرمز جزئياً فقط", "لا أشارك الرمز مع أحد أبداً", "أرسله عبر الرسائل"], answer: 2, explanation: "رمز التحقق سري ولا تطلبه أي جهة رسمية منك. مشاركته تعني تسليم حسابك للمحتال." },
  { id: "E5", level: "easy", category: "أساسيات كلمات المرور", type: "mcq", q: "ما خطر استخدام نفس كلمة المرور في عدة مواقع؟", options: ["لا يوجد خطر", "تسريب موقع واحد يعرّض كل الحسابات للاختراق", "تتحسن سرعة الإنترنت", "تُحذف الحسابات تلقائياً"], answer: 1, explanation: "عند تسريب كلمة المرور من موقع واحد، يجرّب المهاجمون نفس البيانات على بقية المواقع." },
  { id: "E6", level: "easy", category: "فك الشفرات", type: "cipher", q: "فك التشفير (Base64): cGFzc3dvcmQ=", answer: "password", hint: "Base64 ترميز يحوّل النص إلى أحرف إنجليزية وأرقام، وفكّه يعيد النص الأصلي.", explanation: "Base64 ليس تشفيراً حقيقياً، بل ترميز يمكن عكسه بسهولة. لذلك لا تعتمد عليه لحماية البيانات." },
  { id: "E7", level: "easy", category: "فك الشفرات", type: "cipher", q: "فك التشفير (Base64): cGhpc2hpbmc=", answer: "phishing", hint: "الكلمة تصف محاولة خداع المستخدم للحصول على بياناته عبر رسائل مزيفة.", explanation: "الكلمة هي phishing، أي التصيد الاحتيالي، ومعناها الخداع للحصول على بيانات حساسة." },
  { id: "E8", level: "easy", category: "فك الشفرات", type: "cipher", q: "فك التشفير (Base64): c2VjdXJpdHk=", answer: "security", hint: "المقصود الأمان أو الحماية.", explanation: "الكلمة هي security، ومعناها الأمن السيبراني أو الحماية." },
  { id: "E9", level: "easy", category: "فك الشفرات", type: "cipher", q: "فك تشفير قيصر بإزاحة 3 للخلف: KHOOR", answer: "HELLO", hint: "كل حرف أمامه ثلاثة أحرف في الأبجدية الإنجليزية. فكّه بإرجاع كل حرف ثلاث خطوات.", explanation: "تشفير قيصر يستبدل كل حرف بحرف يبعد عنه عدداً ثابتاً. إزاحة 3 تحوّل HELLO إلى KHOOR." },
  { id: "E10", level: "easy", category: "فك الشفرات", type: "cipher", q: "فك التشفير بقلب النص للخلف: TNUOCCA", answer: "ACCOUNT", hint: "اقرأ الكلمة من آخرها إلى أولها.", explanation: "القلب العكسي ليس تشفيراً قوياً، فالكلمة الأصلية هي ACCOUNT وتعني الحساب." }
];
const QUESTIONS_EASY_BATCH3 = [
  { id: "E31", level: "easy", category: "تشفير Base64", type: "cipher", q: "فك التشفير (Base64): bmV0d29yaw==", answer: "network", hint: "مجموعة أجهزة مترابطة تتبادل البيانات.", explanation: "الكلمة هي network، وفك Base64 يعيد النص الأصلي دون مفتاح." },
  { id: "E32", level: "easy", category: "تشفير Base64", type: "cipher", q: "فك التشفير (Base64): bWFsd2FyZQ==", answer: "malware", hint: "برنامج خبيث مصمم لإلحاق الضرر بالجهاز أو سرقة بياناته.", explanation: "الكلمة هي malware، وتشمل الفيروسات وأحصنة طروادة وبرامج الفدية." },
  { id: "E33", level: "easy", category: "تشفير Base64", type: "cipher", q: "فك التشفير (Base64): ZmlyZXdhbGw=", answer: "firewall", hint: "جدار حماية يتحكم في حركة البيانات الواردة والصادرة.", explanation: "الكلمة هي firewall، وهي من أهم أدوات حماية الشبكات." },
  { id: "E34", level: "easy", category: "تشفير Base64", type: "cipher", q: "فك التشفير (Base64): YmFja3Vw", answer: "backup", hint: "نسخة احتياطية من بياناتك.", explanation: "الكلمة هي backup، ويفضل حفظها في مكان منفصل عن الجهاز الأصلي." },
  { id: "E35", level: "easy", category: "تشفير Base64", type: "cipher", q: "فك التشفير (Base64): dmlydXM=", answer: "virus", hint: "برنامج خبيث ينتشر بنسخ نفسه بعد إصابة الملفات.", explanation: "الكلمة هي virus، ومصدر العدوى غالباً ملف أو رابط غير موثوق." },
  { id: "E36", level: "easy", category: "الإزاحة وعكس النص", type: "cipher", q: "فك تشفير قيصر بإزاحة 1 للخلف: QBTTXPSE", answer: "PASSWORD", hint: "ارجع كل حرف خطوة واحدة إلى الخلف في الأبجدية.", explanation: "الكلمة الأصلية هي PASSWORD، وإزاحة واحدة لا تحمي شيئاً لأنها تُكسر بمحاولة واحدة." },
  { id: "E37", level: "easy", category: "الإزاحة وعكس النص", type: "cipher", q: "فك تشفير قيصر بإزاحة 3 للخلف: SKLVKLQJ", answer: "PHISHING", hint: "ارجع كل حرف ثلاث خطوات إلى الخلف.", explanation: "الكلمة هي PHISHING، ومعناها التصيد الاحتيالي." },
  { id: "E38", level: "easy", category: "الإزاحة وعكس النص", type: "cipher", q: "فك تشفير قيصر بإزاحة 2 للخلف: UGETGV", answer: "SECRET", hint: "ارجع كل حرف خطوتين إلى الخلف.", explanation: "الكلمة هي SECRET، وتوضح أن الإزاحة البسيطة لا تحفظ الأسرار." },
  { id: "E39", level: "easy", category: "الإزاحة وعكس النص", type: "cipher", q: "فك التشفير بقلب النص للخلف: NIGOL", answer: "LOGIN", hint: "اقرأ الكلمة من آخرها إلى أولها.", explanation: "الكلمة هي LOGIN، ويمكن كسر القلب العكسي بمجرد النظر إليه." },
  { id: "E40", level: "easy", category: "الإزاحة وعكس النص", type: "cipher", q: "فك التشفير بقلب النص للخلف: ETADPU", answer: "UPDATE", hint: "اقرأ الكلمة من آخرها إلى أولها.", explanation: "الكلمة هي UPDATE، وتذكّر أن التحديث يسد الثغرات." },
  { id: "E41", level: "easy", category: "أمان الحساب والجوال", type: "mcq", q: "لاحظت نشاطاً غريباً في حسابك. ما أفضل إجراء؟", options: ["تجاهله", "تغيير كلمة المرور وتفعيل التحقق بخطوتين فوراً", "حذف الحساب", "إرسال كلمة المرور لصديق"], answer: 1, explanation: "تغيير كلمة المرور وتفعيل التحقق بخطوتين يقطع وصول المهاجم إلى الحساب." },
  { id: "E42", level: "easy", category: "أساسيات كلمات المرور", type: "mcq", q: "أي كلمة مرور هي الأفضل حسب مبدأ العبارة الطويلة؟", options: ["abc", "1111", "mySunnyCoffee!Morning2026", "qwerty"], answer: 2, explanation: "العبارة الطويلة الفريدة يصعب تخمينها بالقوة الغاشمة، وهي أقوى من كلمات قصيرة مألوفة." },
  { id: "E43", level: "easy", category: "أمان الحساب والجوال", type: "mcq", q: "ما وظيفة رمز الاستعادة (Recovery Code)؟", options: ["يزيد سرعة الإنترنت", "يشارك مع الأصدقاء", "يساعدك على استعادة الوصول إلى حسابك إذا فقدت وسيلة التحقق", "يحذف الحساب"], answer: 2, explanation: "رمز الاستعادة طريقة احتياطية للدخول، ويجب حفظه في مكان آمن وعدم مشاركته." },
  { id: "E44", level: "easy", category: "أساسيات كلمات المرور", type: "mcq", q: "لماذا لا يُنصح بتعديل كلمة مرور قديمة بتغيير رقم بسيط مثل Pass1 إلى Pass2؟", options: ["لأنها تصبح أطول", "لأن المهاجمين يجربون هذه الأنماط بسهولة", "لأنها تُحذف تلقائياً", "لا يوجد سبب"], answer: 1, explanation: "المهاجمون يجربون الأنماط الشائعة والتعديلات البسيطة على كلمات المرور المسربة." },
  { id: "E45", level: "easy", category: "أمان الحساب والجوال", type: "mcq", q: "ما الإعداد الأفضل لصلاحيات التطبيقات على الهاتف؟", options: ["منح كل الصلاحيات", "تثبيت تطبيقات من مصادر مجهولة", "تعطيل قفل الشاشة", "تقييد الصلاحيات للضروري فقط"], answer: 3, explanation: "تقييد الصلاحيات يقلل ما يمكن للتطبيق الوصول إليه إذا تعرّض للاختراق." },
  { id: "E46", level: "easy", category: "كشف التصيّد", type: "mcq", q: "وصلتك رسالة من بنكك تطلب تحديث بياناتك عبر رابط. ما الإجراء الصحيح؟", options: ["الضغط على الرابط", "الرد بالبيانات المطلوبة", "فتح تطبيق البنك أو الاتصال بالرقم الرسمي للتحقق", "إعادة توجيهها للآخرين"], answer: 2, explanation: "البنوك لا تطلب تحديث البيانات عبر روابط في الرسائل، والتحقق عبر القنوات الرسمية هو الحل." },
  { id: "E47", level: "easy", category: "كشف التصيّد", type: "mcq", q: "ما أوضح مؤشر للتصيد في رسالة بريد إلكتروني؟", options: ["شعار الشركة", "تحية باسمك", "طلب عاجل يهدد بإغلاق الحساب إن لم تتصرف فوراً", "اسم المرسل"], answer: 2, explanation: "الاستعجال والتهديد وسيلتان شائعتان لدفعك إلى التصرف دون تفكير." },
  { id: "E48", level: "easy", category: "كشف التصيّد", type: "mcq", q: "ما الغرض من التحقق من الرابط قبل فتحه؟", options: ["معرفة الوجهة الحقيقية وتجنب مواقع التصيد", "تسريع التحميل", "تغيير لغة الموقع", "لا فائدة منه"], answer: 0, explanation: "الروابط المختصرة أو المزيفة قد تحوّلك إلى موقع مختلف تماماً عمّا يظهر." },
  { id: "E49", level: "easy", category: "أمان الحساب والجوال", type: "mcq", q: "ما أفضل طريقة لإنهاء الجلسة على جهاز عام؟", options: ["إغلاق المتصفح فقط", "تسجيل الخروج صراحةً ثم مسح بيانات الجلسة إن لزم", "تركه مفتوحاً", "تغيير صورة الحساب"], answer: 1, explanation: "إغلاق النافذة قد لا ينهي الجلسة، لذلك يجب تسجيل الخروج صراحةً." },
  { id: "E50", level: "easy", category: "أساسيات كلمات المرور", type: "mcq", q: "ما المقصود بالمصادقة متعددة العوامل (MFA)؟", options: ["كلمة مرور واحدة طويلة", "تشفير الشبكة", "نسخ احتياطي للبيانات", "استخدام أكثر من وسيلة تحقق مستقلة لإثبات الهوية"], answer: 3, explanation: "تجمع المصادقة متعددة العوامل بين شيء تعرفه (كلمة المرور) وشيء تملكه (الهاتف أو مفتاح الأمان)." }
];
const QUESTIONS_MEDIUM = [
  { id: "M1", level: "medium", category: "الهندسة الاجتماعية", type: "mcq", q: "اتصل شخص يدّعي أنه موظف في قسم تقنية المعلومات ويطلب منك كلمة المرور بحجة \"الصيانة العاجلة\". ما الوصف الأدق لهذا الأسلوب؟", options: ["ثغرة في البرمجيات", "هندسة اجتماعية تستغل الثقة والاستعجال", "هجوم حجب الخدمة", "برنامج فدية"], answer: 1, explanation: "المهاجم لا يكسر النظام، بل يخدع الإنسان. الاستعجال والادعاء بالسلطة من أهم أدوات الهندسة الاجتماعية." },
  { id: "M2", level: "medium", category: "خصوصية المتصفح والشبكات الافتراضية", type: "mcq", q: "ما الذي يكشفه موقعك الجغرافي التقريبي للمواقع التي تزورها غالباً؟", options: ["لا شيء", "عنوان IP الخاص بك", "كلمة المرور", "رقم بطاقتك"], answer: 1, explanation: "عنوان IP يكشف تقريباً المنطقة والمزوّد، ولذلك تُستخدم الشبكات الافتراضية (VPN) لإخفائه جزئياً." },
  { id: "M3", level: "medium", category: "أمن المدفوعات", type: "mcq", q: "ما أفضل ممارسة عند الدفع الإلكتروني من متجر جديد لا تعرفه؟", options: ["إدخال البيانات بسرعة", "التحقق من وجود HTTPS وسمعة المتجر ومراجعاته", "مشاركة بطاقتك عبر الرسائل", "الدفع بالتحويل لشخص غير معروف"], answer: 1, explanation: "التحقق من الاتصال الآمن وسمعة المتجر يقلل احتمال الوقوع في متجر وهمي." },
  { id: "M4", level: "medium", category: "الهندسة الاجتماعية", type: "mcq", q: "ما أفضل رد على طلب صداقة مجهول يطلب منك معلومات شخصية بعد أيام من التواصل؟", options: ["إرسال كل المعلومات", "عدم مشاركة المعلومات الحساسة والتحقق من الهوية", "إعطاؤه صورة للتعارف", "قبول أي طلب"], answer: 1, explanation: "بناء الثقة التدريجي ثم طلب المعلومات من أساليب الاحتيال العاطفي والهندسة الاجتماعية." },
  { id: "M5", level: "medium", category: "خصوصية المتصفح والشبكات الافتراضية", type: "mcq", q: "متى تكون الشبكة العامة المجانية أكثر خطراً؟", options: ["عند تصفح موقع مشفر", "عند إدخال بيانات حساسة دون حماية إضافية مثل VPN", "عند قراءة الأخبار فقط", "عند تحديث النظام"], answer: 1, explanation: "الشبكات العامة قد يتنصت عليها مهاجم في نفس الشبكة، لذلك يُنصح بالحماية الإضافية عند إدخال البيانات الحساسة." },
  { id: "M6", level: "medium", category: "تشفير قيصر", type: "cipher", q: "فك تشفير قيصر بإزاحة 5 للخلف: XJHZWJ", answer: "SECURE", hint: "ارجع كل حرف خمس خطوات إلى الخلف في الأبجدية الإنجليزية.", explanation: "الكلمة الأصلية هي SECURE، وإزاحة قيصر تُكسر بسهولة بتجربة جميع الإزاحات الممكنة." },
  { id: "M7", level: "medium", category: "تشفير قيصر", type: "cipher", q: "فك تشفير قيصر بإزاحة 4 للخلف: EPIVX", answer: "ALERT", hint: "كل حرف أمامه أربعة أحرف في الأصل، فارجع أربع خطوات.", explanation: "الكلمة هي ALERT، ومعناها تنبيه، وهي مثال على أن الإزاحة الثابتة لا توفر حماية حقيقية." },
  { id: "M8", level: "medium", category: "الست عشري والثنائي", type: "cipher", q: "فك الترميز الست عشري (Hex): 48656C6C6F", answer: "HELLO", hint: "حوّل كل زوج من الأرقام الست عشرية إلى حرف بجدول ASCII.", explanation: "القيم 48 و65 و6C و6C و6F تمثل الأحرف H وE وL وL وO." },
  { id: "M9", level: "medium", category: "الست عشري والثنائي", type: "cipher", q: "فك الترميز الثنائي (Binary): 01001100 01001111 01000011 01001011", answer: "LOCK", hint: "كل مجموعة من 8 بتات تمثل حرفاً واحداً في ASCII.", explanation: "المجموعات تمثل الأحرف L وO وC وK، والكلمة هي LOCK، أي قفل." },
  { id: "M10", level: "medium", category: "الست عشري والثنائي", type: "cipher", q: "فك الترميز الست عشري (Hex): 4C4F47494E", answer: "LOGIN", hint: "القيم تمثل أحرف كلمة شائعة في أنظمة تسجيل الدخول.", explanation: "القيم 4C و4F و47 و49 و4E تمثل الكلمة LOGIN، وترميز Hex ليس تشفيراً ولا يحمي البيانات." }
];
const QUESTIONS_MEDIUM_BATCH2 = [
  { id: "M11", level: "medium", category: "أمن المدفوعات", type: "mcq", q: "ما هو رمز CVV المطبوع على البطاقة البنكية؟", options: ["رقم حسابك البنكي", "رمز أمان من 3 أرقام يُستخدم للتحقق من البطاقة عند الدفع عبر الإنترنت", "كلمة المرور لتطبيق البنك", "رقم الهوية الوطنية"], answer: 1, explanation: "رمز CVV يثبت أن من يدفع يملك البطاقة فعلياً، لذلك لا يجب مشاركته مع أي جهة أو رسالة." },
  { id: "M12", level: "medium", category: "الهندسة الاجتماعية", type: "mcq", q: "شخص يعرض عليك خدمة \"مجانية\" مقابل أن تزوده بكلمة المرور المؤقتة التي وصلتك، ما التصنيف الأدق؟", options: ["عرض تسويقي مشروع", "مقايضة احتيالية (Quid Pro Quo)", "تحديث أمني رسمي", "خطأ تقني عابر"], answer: 1, explanation: "أسلوب Quid Pro Quo يقدم منفعة وهمية مقابل معلومة حساسة، والمؤسسات الموثوقة لا تطلب كلمات المرور أو رموز التحقق." },
  { id: "M13", level: "medium", category: "خصوصية المتصفح والشبكات الافتراضية", type: "mcq", q: "ما الحقيقة حول وضع التصفح الخاص (Incognito)؟", options: ["يخفي النشاط تماماً عن مزود الإنترنت وصاحب الشبكة", "يمنع حفظ السجل وملفات تعريف الارتباط محلياً فقط", "يشفّر كل الملفات المحملة", "يحمي الجهاز من الفيروسات"], answer: 1, explanation: "وضع التصفح الخاص يحذف السجل والكوكيز محلياً فقط، لكنه لا يخفي النشاط عن مزود الخدمة أو الشبكة أو المواقع نفسها." },
  { id: "M14", level: "medium", category: "أمن المدفوعات", type: "mcq", q: "وصلتك رسالة تقول: \"أدخل رمز التحقق OTP لإلغاء عملية مشبوهة\". ما الإجراء الصحيح؟", options: ["إدخال الرمز فوراً", "تجاهل الرسالة والاتصال بالبنك عبر الرقم الرسمي المطبوع على البطاقة", "إرسال الرمز للدعم عبر الرسائل", "الرد على الرسالة بالرمز"], answer: 1, explanation: "رمز OTP سري بالكامل، والتواصل الرسمي يكون عبر القنوات المعتمدة، لا عبر رابط أو رسالة مستعجلة." },
  { id: "M15", level: "medium", category: "الهندسة الاجتماعية", type: "mcq", q: "تركت فلاشة USB مجهولة في موقف السيارات، وكُتب عليها \"رواتب 2026\". ما اسم هذا الأسلوب؟", options: ["الطُعم (Baiting)", "التنصت (Sniffing)", "حقن SQL", "الاستنساخ (Cloning)"], answer: 0, explanation: "أسلوب الطعم يعتمد على فضول الضحية لتشغيل جهاز أو برنامج خبيث، ولذلك لا تُوصل أي وسائط مجهولة بجهازك." },
  { id: "M16", level: "medium", category: "تشفير قيصر", type: "cipher", q: "فك تشفير قيصر بإزاحة 3 للخلف: FBEHU", answer: "CYBER", hint: "ارجع كل حرف ثلاث خطوات إلى الوراء في الأبجدية.", explanation: "الكلمة الأصلية هي CYBER، وهي إزاحة بسيطة يمكن كسرها بسرعة." },
  { id: "M17", level: "medium", category: "تشفير قيصر", type: "cipher", q: "فك تشفير قيصر بإزاحة 7 للخلف: WOPZO", answer: "PHISH", hint: "الحرف W يعود إلى P عند الرجوع 7 خطوات.", explanation: "الكلمة هي PHISH، وهي مصطلح يعني محاولة الاحتيال عبر الرسائل المزيفة." },
  { id: "M18", level: "medium", category: "الست عشري والثنائي", type: "cipher", q: "فك الترميز الست عشري (Hex): 4E45545741524B", answer: "NETWORK", hint: "كل زوج من الأرقام يمثل حرفاً في جدول ASCII.", explanation: "القيم تمثل الكلمة NETWORK، والترميز Hex وحده لا يُعد حماية للبيانات." },
  { id: "M19", level: "medium", category: "الست عشري والثنائي", type: "cipher", q: "فك الترميز الثنائي (Binary): 01010000 01001000 01001001 01010011 01001000", answer: "PHISH", hint: "كل مجموعة من 8 بتات تمثل حرفاً واحداً.", explanation: "المجموعات تمثل الأحرف P وH وI وS وH، وتكرار الترميز الثنائي لا يحمي المحتوى." },
  { id: "M20", level: "medium", category: "الست عشري والثنائي", type: "cipher", q: "فك الترميز الست عشري (Hex): 4241434B444F4F52", answer: "BACKDOOR", hint: "الكلمة تصف مدخلاً خفياً يتجاوز إجراءات الحماية المعتادة.", explanation: "القيم تمثل الكلمة BACKDOOR، والباب الخلفي ثغرة مت
const QUESTIONS_MEDIUM_BATCH3 = [
  { id: "M21", level: "medium", category: "الهندسة الاجتماعية", type: "mcq", q: "يتصل شخص مدعياً أنه محقق من جهة حكومية، ويختلق قصة لطلب بيانات موظفين محددين. ما اسم هذا الأسلوب؟", options: ["انتحال الذريعة (Pretexting)", "حقن SQL", "تسميم DNS", "هجوم القوة الغاشمة"], answer: 0, explanation: "انتحال الذريعة يقوم على اختلاق سيناريو موثوق لاستدراج المعلومات، ويُواجه بالتحقق من الهوية عبر قنوات رسمية." },
  { id: "M22", level: "medium", category: "خصوصية المتصفح والشبكات الافتراضية", type: "mcq", q: "ما الذي يعنيه ظهور القفل وبروتوكول HTTPS في شريط المتصفح؟", options: ["الموقع موثوق وآمن من الاحتيال بالتأكيد", "الاتصال بين المتصفح والخادم مشفّر، لكن لا يضمن نزاهة الموقع نفسه", "الجهاز خالٍ من البرمجيات الخبيثة", "الموقع مملوك لشركة كبرى"], answer: 1, explanation: "HTTPS يحمي قناة الاتصال من التنصت، لكن المواقع الاحتيالية يمكن أن تملك شهادة HTTPS أيضاً." },
  { id: "M23", level: "medium", category: "أمن المدفوعات", type: "mcq", q: "أي خيار يقلل المخاطر عند الاشتراك في خدمة إلكترونية جديدة؟", options: ["ربط البطاقة الرئيسية بحد مفتوح", "استخدام بطاقة افتراضية بحد إنفاق محدد", "مشاركة بيانات البطاقة مع الأصدقاء", "حفظ البيانات في ملف نصي مفتوح"], answer: 1, explanation: "البطاقة الافتراضية أو المؤقتة تحد من الضرر إذا تسرّبت بياناتها، لأن الحد المالي والصلاحية محدودان." },
  { id: "M24", level: "medium", category: "الهندسة الاجتماعية", type: "mcq", q: "شخص يتبعك لدخول مبنى مؤمّن بعد موظف دون أن يعرّف بنفسه. ما اسم هذا الأسلوب؟", options: ["التتبع خلف المصرح له (Tailgating)", "الاستنساخ (Cloning)", "التنصت (Sniffing)", "حجب الخدمة (DoS)"], answer: 0, explanation: "يستغل المهاجم أدب المجاملة وعدم الرغبة في إحراج الآخرين، ولذلك تُعد مراقبة الدخول جزءاً من الأمن." },
  { id: "M25", level: "medium", category: "خصوصية المتصفح والشبكات الافتراضية", type: "mcq", q: "ما الحقيقة حول استخدام الشبكة الافتراضية (VPN)؟", options: ["تجعلك مجهولاً تماماً على الإنترنت", "تنقل الثقة من مزود الإنترنت إلى مزود الـVPN، ولا تُغني عن الحذر", "تحمي من التصيّد الاحتيالي", "تمنع تتبع ملفات تعريف الارتباط دائماً"], answer: 1, explanation: "الـVPN يشفّر الاتصال ويخفي IP جزئياً، لكنه لا يحمي من الحسابات المخترقة أو الرسائل الاحتيالية، ويتطلب ثقة بمزوده." },
  { id: "M26", level: "medium", category: "تشفير قيصر", type: "cipher", q: "فك تشفير قيصر بإزاحة 2 للخلف: PGZWU", answer: "NEXUS", hint: "ارجع كل حرف خطوتين إلى الوراء.", explanation: "الكلمة هي NEXUS، وتوضح أن الإزاحة الصغيرة تكسرها أي أداة تجرب الإزاحات كلها." },
  { id: "M27", level: "medium", category: "تشفير قيصر", type: "cipher", q: "فك تشفير قيصر بإزاحة 9 للخلف: JMVRW", answer: "ADMIN", hint: "الحرف J يعود إلى A عند الرجوع 9 خطوات.", explanation: "الكلمة هي ADMIN، وهي اسم حساب شائع تستهدفه الهجمات، ولذلك يجب تغيير الأسماء الافتراضية." },
  { id: "M28", level: "medium", category: "الست عشري والثنائي", type: "cipher", q: "فك الترميز الست عشري (Hex): 4D414C57415245", answer: "MALWARE", hint: "كل زوج من الأرقام الست عشرية يمثل حرفاً.", explanation: "القيم تمثل الكلمة MALWARE، أي البرمجيات الخبيثة بشكل عام." },
  { id: "M29", level: "medium", category: "الست عشري والثنائي", type: "cipher", q: "فك الترميز الثنائي (Binary): 01000101 01001110 01000011 01010010 01011001 01010000 01010100", answer: "ENCRYPT", hint: "كل مجموعة من 8 بتات تمثل حرفاً واحداً في ASCII.", explanation: "الكلمة هي ENCRYPT، أي التشفير، والفرق أن التشفير الحقيقي يحتاج مفتاحاً بينما الترميز لا يحمي شيئاً." },
  { id: "M30", level: "medium", category: "الست عشري والثنائي", type: "cipher", q: "فك الترميز الست عشري (Hex): 4649524557414C4C", answer: "FIREWALL", hint: "أداة تفصل بين شبكة موثوقة وأخرى غير موثوقة.", explanation: "القيم تمثل الكلمة FIREWALL، وهي أداة تصفية الحركة بين الشبكات، لكن ترميز Hex لا يُعد جداراً ناري." }
];
const QUESTIONS_MEDIUM_BATCH4 = [
  { id: "M31", level: "medium", category: "تشفير قيصر", type: "cipher", q: "فك تشفير قيصر بإزاحة 3 للخلف: VHUYHU", answer: "SERVER", hint: "ارجع كل حرف ثلاث خطوات إلى الوراء.", explanation: "الكلمة هي SERVER، أي الخادم، وهو هدف متكرر للهجمات، لذلك تُحمى خدماته بتحديثات وجدار ناري." },
  { id: "M32", level: "medium", category: "تشفير قيصر", type: "cipher", q: "فك تشفير قيصر بإزاحة 5 للخلف: QTLNS", answer: "LOGIN", hint: "الحرف Q يعود إلى L عند الرجوع 5 خطوات.", explanation: "الكلمة هي LOGIN، وهي صفحة تسجيل الدخول التي يستهدفها التصيّد، فتحقق دائماً من النطاق قبل إدخال بياناتك." },
  { id: "M33", level: "medium", category: "الست عشري والثنائي", type: "cipher", q: "فك الترميز الست عشري (Hex): 50415353574F5244", answer: "PASSWORD", hint: "كل زوج من الأرقام الست عشرية يمثل حرفاً.", explanation: "القيم تمثل الكلمة PASSWORD، وتذكير بأن ترميز Hex لا يحمي كلمة المرور، فهو مجرد تمثيل نصي." },
  { id: "M34", level: "medium", category: "الست عشري والثنائي", type: "cipher", q: "فك الترميز الثنائي (Binary): 01010000 01001000 01001001 01010011 01001000 01001001 01001110 01000111", answer: "PHISHING", hint: "كل مجموعة من 8 بتات تمثل حرفاً في ASCII.", explanation: "الكلمة هي PHISHING، أي التصيّد الاحتيالي، وهو أكثر وسائل الاختراق انتشاراً لأنه يستهدف الإنسان لا النظام." },
  { id: "M35", level: "medium", category: "الست عشري والثنائي", type: "cipher", q: "فك الترميز الست عشري (Hex): 5041544348", answer: "PATCH", hint: "كلمة قصيرة تعني تحديثاً لإصلاح ثغرة.", explanation: "القيم تمثل الكلمة PATCH، أي الرقعة الأمنية، وتطبيقها فور صدورها من أهم وسائل الوقاية من الثغرات." },
  { id: "M36", level: "medium", category: "تشفير قيصر", type: "cipher", q: "فك تشفير قيصر بإزاحة 4 للخلف: GCFIV", answer: "CYBER", hint: "الحرف G يعود إلى C عند الرجوع 4 خطوات.", explanation: "الكلمة هي CYBER، وتوضح أن تشفير قيصر يُكسر بسهولة بتجربة الإزاحات الـ25 الممكنة." },
  { id: "M37", level: "medium", category: "أمن المدفوعات", type: "mcq", q: "اتصل بك شخص يدّعي أنه من البنك ويطلب رمز التحقق لمرة واحدة (OTP) لإلغاء عملية وهمية. ماذا تفعل؟", options: ["أعطيه الرمز لإيقاف العملية", "أنهي المكالمة وأتواصل مع البنك عبر الرقم الرسمي المطبوع على البطاقة", "أرسل الرمز في رسالة نصية", "أشاركه مع الشخص حتى يتحقق من الحساب"], answer: 1, explanation: "رمز OTP يعمل كمفتاح تأكيد، ولا يطلبه أي موظف بنك أبداً، والتحقق عبر قناة رسمية هو الحل الآمن." },
  { id: "M38", level: "medium", category: "خصوصية المتصفح والشبكات الافتراضية", type: "mcq", q: "ما الذي يفعله وضع التصفح الخاص (Private/Incognito) في المتصفح؟", options: ["يخفي نشاطك عن مزود الإنترنت وصاحب الموقع", "يمنع تسجيل السجل والكوكيز محلياً على الجهاز فقط", "يحمي الجهاز من الفيروسات", "يشفّر كل الملفات المحفوظة"], answer: 1, explanation: "الوضع الخاص يمنع حفظ السجل والكوكيز محلياً، لكنه لا يخفي نشاطك عن مزود الإنترنت أو المواقع التي تزورها." },
  { id: "M39", level: "medium", category: "الهندسة الاجتماعية", type: "mcq", q: "رسالة تقول: «سيُغلق حسابك خلال ساعة ما لم تؤكد بياناتك فوراً». ما الأسلوب المستخدم؟", options: ["الإلحاح والضغط الزمني", "التشفير المتماثل", "تحليل الحزم", "تحديث البرمجيات"], answer: 0, explanation: "الإلحاح والتهديد بالعواقب يدفعان الضحية لاتخاذ قرار متسرع دون تفكير، وهذه علامة تحذير واضحة." },
  { id: "M40", level: "medium", category: "خصوصية المتصفح والشبكات الافتراضية", type: "mcq", q: "عند الاتصال بشبكة Wi-Fi عامة في مقهى، ما أفضل إجراء لحماية بياناتك؟", options: ["الاتصال مباشرة وإدخال كلمات المرور", "استخدام شبكة افتراضية موثوقة أو بيانات الهاتف الم
const QUESTIONS_MEDIUM_BATCH5 = [
  { id: "M41", level: "medium", category: "أمن المدفوعات", type: "mcq", q: "أي ممارسة تعد خطأً أمنياً عند حفظ بيانات الدفع في موقع إلكتروني؟", options: ["استخدام بوابة دفع معتمدة تدعم PCI DSS", "تخزين رمز التحقق CVV مع رقم البطاقة", "تفعيل التنبيهات الفورية للمعاملات", "تشفير قاعدة البيانات"], answer: 1, explanation: "معايير PCI DSS تمنع تخزين رمز CVV بعد التفويض، لأن تسريبه مع رقم البطاقة يسهل الاحتيال." },
  { id: "M42", level: "medium", category: "الهندسة الاجتماعية", type: "mcq", q: "شخص يعرض عليك مساعدة تقنية مجانية مقابل أن تكشف كلمة المرور له. ما اسم هذا الأسلوب؟", options: ["المقايضة (Quid Pro Quo)", "الاستنساخ (Cloning)", "حجب الخدمة (DoS)", "التنصت (Sniffing)"], answer: 0, explanation: "أسلوب المقايضة يقدم منفعة وهمية مقابل معلومة حساسة، ولذلك لا تُقدَّم كلمات المرور لأي جهة مهما كان عرضها." },
  { id: "M43", level: "medium", category: "خصوصية المتصفح والشبكات الافتراضية", type: "mcq", q: "ما وظيفة ملفات تعريف الارتباط من طرف ثالث (Third-party Cookies) في الغالب؟", options: ["تسريع تحميل الصفحات فقط", "تتبع نشاطك عبر عدة مواقع لبناء ملف تعريف عنك", "حماية الحساب من الاختراق", "تشفير كلمة المرور محلياً"], answer: 1, explanation: "تُستخدم هذه الكوكيز في التتبع الإعلاني بين المواقع، ويمكن تقليلها من إعدادات الخصوصية في المتصفح." },
  { id: "M44", level: "medium", category: "خصوصية المتصفح والشبكات الافتراضية", type: "mcq", q: "ما المقصود بميزة «مفتاح الإيقاف» (Kill Switch) في تطبيق VPN؟", options: ["إغلاق التطبيق عند انتهاء الاشتراك", "قطع اتصال الجهاز بالإنترنت تلقائياً إذا انقطع نفق الـVPN", "حذف سجل الاستخدام", "تغيير كلمة مرور الـVPN"], answer: 1, explanation: "هذه الميزة تمنع تسريب بياناتك عبر الاتصال المكشوف عند انقطاع الـVPN بشكل مفاجئ." },
  { id: "M45", level: "medium", category: "الهندسة الاجتماعية", type: "mcq", q: "تُركت فلاشة USB مكتوباً عليها «رواتب 2026» في موقف الشركة. ما اسم هذا الأسلوب؟", options: ["الطُعم (Baiting)", "التتبع خلف المصرح له (Tailgating)", "انتحال الذريعة (Pretexting)", "القوة الغاشمة (Brute Force)"], answer: 0, explanation: "الطُعم يستغل الفضول لدفع الضحية لتشغيل جهاز خبيث، ولذلك لا تُوصل أجهزة مجهولة المصدر بالأجهزة الشخصية أو المؤسسية." },
  { id: "M46", level: "medium", category: "تشفير قيصر", type: "cipher", q: "فك تشفير قيصر بإزاحة 6 للخلف: ZUQKT", answer: "TOKEN", hint: "الحرف Z يعود إلى T عند الرجوع 6 خطوات.", explanation: "الكلمة هي TOKEN، أي الرمز المميز المستخدم في تسجيل الدخول، ويجب عدم مشاركته أبداً." },
  { id: "M47", level: "medium", category: "تشفير قيصر", type: "cipher", q: "فك تشفير قيصر بإزاحة 7 للخلف: OHJR", answer: "HACK", hint: "الحرف O يعود إلى H عند الرجوع 7 خطوات.", explanation: "الكلمة هي HACK، وتوضح أن الإزاحات المعروفة لا تمنح أي حماية حقيقية للمعلومات." },
  { id: "M48", level: "medium", category: "الست عشري والثنائي", type: "cipher", q: "فك الترميز الست عشري (Hex): 4E4554574F524B", answer: "NETWORK", hint: "كل زوج من الأرقام الست عشرية يمثل حرفاً.", explanation: "القيم تمثل الكلمة NETWORK، أي الشبكة، وهي الأساس الذي تُبنى عليه سياسات الحماية والتجزئة." },
  { id: "M49", level: "medium", category: "الست عشري والثنائي", type: "cipher", q: "فك الترميز الست عشري (Hex): 5345435552495459", answer: "SECURITY", hint: "الكلمة تعني الأمن وتتكون من 8 حروف.", explanation: "القيم تمثل الكلمة SECURITY، وتذكّر بأن الترميز ليس تشفيراً، فأي شخص يستطيع فكه بسهولة." },
  { id: "M50", level: "medium", category: "الست عشري والثنائي", type: "cipher", q: "فك الترميز الثنائي (Binary): 01010011 01010000 01000001 01001101", answer: "SPAM", hint: "رسائل غير مرغوب فيها تصل غالباً إلى صندوق البريد.", explanation: "الكلمة هي SPAM، أي الرسائل المزعجة، وهي غالباً وسيلة لنشر الروابط الاحتيالية والبرمجيات الخبيثة." }
];
const QUESTIONS_HARD_BATCH1 = [
  { id: "H1", level: "hard", category: "أمن الشبكات", type: "mcq", q: "ما الميزة الأساسية للجدار الناري ذي الحالة (Stateful Firewall)؟", options: ["فحص حزم البيانات بمعزل عن سياق الاتصال", "تتبع حالة كل اتصال والسماح فقط بالردود المرتبطة بطلب سابق", "تشفير كل الحزم الصادرة", "حجب جميع المنافذ دون استثناء"], answer: 1, explanation: "الجدار الناري ذو الحالة يحتفظ بجدول للاتصالات النشطة، فيسمح بالرد على طلب بدأته أنت ويرفض الحزم غير المرتبطة بأي اتصال قائم." },
  { id: "H2", level: "hard", category: "أمن الشبكات", type: "mcq", q: "ما المنفذ الافتراضي لبروتوكول SSH؟", options: ["21", "23", "22", "443"], answer: 2, explanation: "SSH يعمل افتراضياً على المنفذ 22، ومن الممارسات الجيدة تغيير المنفذ أو تقييد الوصول إليه بقائمة مصرح بها." },
  { id: "H3", level: "hard", category: "أمن الشبكات", type: "mcq", q: "أي هجوم يربط عنوان MAC الخاص بالمهاجم بعنوان IP لجهاز آخر داخل الشبكة المحلية؟", options: ["ARP Spoofing", "SQL Injection", "Clickjacking", "Buffer Overflow"], answer: 0, explanation: "انتحال ARP يسمح باعتراض حركة المرور داخل الشبكة المحلية، ويمكن التخفيف منه بالجداول الثابتة وتفتيش ARP الديناميكي." },
  { id: "H4", level: "hard", category: "أمن الشبكات", type: "mcq", q: "ما الهدف الأساسي من تقسيم الشبكة إلى شبكات افتراضية VLAN؟", options: ["زيادة سرعة الإنترنت للمستخدم", "عزل أقسام الشبكة وتقليل انتشار الحركة الجانبية للمهاجم", "إلغاء الحاجة إلى كلمات المرور", "تحويل الشبكة اللاسلكية إلى سلكية"], answer: 1, explanation: "تقسيم الشبكة يحد من قدرة المهاجم على التنقل بين الأجهزة بعد اختراق جهاز واحد، وهذا ما يسمى تقليل الحركة الجانبية." },
  { id: "H5", level: "hard", category: "أمن الشبكات", type: "mcq", q: "ما مبدأ «الرفض الافتراضي» (Default Deny) في سياسات الجدار الناري؟", options: ["السماح بكل شيء ثم حجب ما هو مشبوه", "حجب كل حركة مرور ما لم تُسمح صراحةً بقاعدة واضحة", "السماح لكل المنافذ المعروفة فقط", "تعطيل الجدار الناري أثناء الصيانة"], answer: 1, explanation: "هذا المبدأ يعتمد على الحظر أولاً ثم السماح بالاستثناءات المحددة، مما يقلل مساحة الهجوم بشكل كبير." },
  { id: "H6", level: "hard", category: "أمن الشبكات", type: "cipher", q: "فك ترميز Base64 للنص التالي: U1NI", answer: "SSH", hint: "الترميز Base64 يحول كل 4 رموز إلى 3 بايتات، والنص يمثل بروتوكولاً للوصول الآمن.", explanation: "الناتج SSH، وهو بروتوكول الاتصال الآمن عن بُعد، ويُفضل دائماً استخدامه بدلاً من Telnet غير المشفر." },
  { id: "H7", level: "hard", category: "أمن الشبكات", type: "cipher", q: "فك الترميز الست عشري (Hex) للنص التالي: 504F5254", answer: "PORT", hint: "كل زوج من الأرقام الست عشرية يمثل حرفاً واحداً.", explanation: "الناتج PORT أي المنفذ، وهو نقطة الدخول التي تحتاج إلى مراقبة وتقييد دائم." },
  { id: "H8", level: "hard", category: "أمن الشبكات", type: "cipher", q: "خطوتان متتاليتان: فك ترميز Hex للنص 44454E59 ثم اعكس الناتج. ما الكلمة النهائية؟", answer: "YNED", hint: "أولاً حوّل Hex إلى كلمة من أربعة أحرف، ثم اقرأها من آخرها.", explanation: "فك Hex يعطي DENY أي الرفض، وعكسها يعطي YNED. هذا النمط يُستخدم لإخفاء المعلومات في الأنظمة البسيطة، والترميز ليس حماية حقيقية." },
  { id: "H9", level: "hard", category: "أمن الشبكات", type: "cipher", q: "فك ترميز Base64 للنص التالي: QVVESVQ=", answer: "AUDIT", hint: "الكلمة تعني التدقيق، وهي عملية مراجعة السجلات والأنشطة.", explanation: "الناتج AUDIT، أي التدقيق، وسجلات التدقيق من أهم أدوات كشف الاختراقات بعد وقوعها." },
  { id: "H10", level: "hard", category: "أمن الشبكات", type: "cipher", q: "فك تشفير قيصر بإزاحة 3 للخلف ثم اعكس الناتج: WKDW", answer: "HAHT", hint: "أولاً أعد كل حرف 3 خطوات للخلف، ثم اقرأ الكلمة من النهاية.", explanation: "فك قيصر يعطي THAT، وعكسها يعطي HAHT. تذكّر أن الخطوات المتعددة لا تضيف أماناً إذا كان المفتاح معروفاً." }
];
const QUESTIONS_HARD_BATCH1_FIX = {
  id: "H10", level: "hard", category: "أمن الشبكات", type: "cipher",
  q: "فك تشفير قيصر بإزاحة 3 للخلف ثم اعكس الناتج: WKDW",
  answer: "TAHT",
  hint: "أولاً أعد كل حرف 3 خطوات للخلف، ثم اقرأ الكلمة من النهاية.",
  explanation: "فك قيصر يعطي THAT، وعكسها يعطي TAHT. تذكّر أن الخطوات المتعددة لا تضيف أماناً إذا كان المفتاح معروفاً."
};

const QUESTIONS_HARD_BATCH2 = [
  { id: "H11", level: "hard", category: "الثغرات الشائعة", type: "mcq", q: "ما الوسيلة الأكثر فعالية للوقاية من حقن SQL (SQL Injection)؟", options: ["إخفاء رسائل الخطأ فقط", "استخدام الاستعلامات المُعاملة (Parameterized Queries)", "تقييد طول كلمة المرور", "تعطيل ملفات تعريف الارتباط"], answer: 1, explanation: "الاستعلامات المُعاملة تفصل الكود عن البيانات المدخلة، فلا يُفسَّر المُدخل كأمر SQL مهما كان محتواه." },
  { id: "H12", level: "hard", category: "الثغرات الشائعة", type: "mcq", q: "ما الذي يحدث في هجوم XSS المخزّن (Stored XSS)؟", options: ["يُسرق المفتاح الخاص للخادم", "يُحقن برنامج نصي خبيث يُخزَّن في الخادم ويُنفَّذ في متصفحات الزوار", "يُعطَّل الموقع بإرسال طلبات كثيفة", "تُغيَّر كلمة مرور قاعدة البيانات"], answer: 1, explanation: "الكود الخبيث يبقى في الصفحات أو قاعدة البيانات ويُنفَّذ مع كل زائر، ولذلك يُعد أخطر من XSS المنعكس." },
  { id: "H13", level: "hard", category: "الثغرات الشائعة", type: "mcq", q: "ما الهدف من رمز CSRF Token في النماذج الإلكترونية؟", options: ["تسريع تحميل النموذج", "التأكد من أن الطلب صادر من الموقع نفسه وليس من موقع خارجي", "تشفير البيانات المرسلة", "تسجيل عنوان IP المستخدم"], answer: 1, explanation: "الرمز العشوائي يمنع المواقع الخارجية من تنفيذ طلبات باسم المستخدم المسجل دون علمه." },
  { id: "H14", level: "hard", category: "الثغرات الشائعة", type: "mcq", q: "ما المقصود بثغرة IDOR (Insecure Direct Object Reference)؟", options: ["تسريب كلمات المرور المشفرة", "الوصول إلى بيانات مستخدم آخر بتغيير معرّف في الرابط دون التحقق من الصلاحية", "تعطيل الجدار الناري عن بُعد", "تعديل شهادة SSL"], answer: 1, explanation: "إذا كان الخادم يثق بالمعرّف المرسل دون التحقق من ملكية المورد، يستطيع المهاجم تغيير الرقم والوصول إلى بيانات غيره." },
  { id: "H15", level: "hard", category: "الثغرات الشائعة", type: "mcq", q: "لماذا تُعد بيانات الاعتماد الافتراضية (Default Credentials) خطراً كبيراً؟", options: ["لأنها تبطئ الجهاز", "لأنها معروفة للمهاجمين ويمكن استغلالها في البحث الآلي عن الأجهزة المكشوفة", "لأنها تتطلب تشفيراً معقداً", "لأنها تُلغي الحاجة إلى التحديثات"], answer: 1, explanation: "أجهزة الشبكة وكاميرات المراقبة كثيراً ما تأتي بكلمات مرور معروفة، ويجب تغييرها فور التركيب." },
  { id: "H16", level: "hard", category: "الثغرات الشائعة", type: "cipher", q: "فك ترميز Base64 للنص التالي: Q1NSRg==", answer: "CSRF", hint: "الثغرة تستغل ثقة المتصفح بجلسة المستخدم المسجل.", explanation: "الناتج CSRF، وهي ثغرة تزوير الطلبات عبر المواقع، وتُمنع برموز التحقق وسمات ملفات الارتباط المقيّدة." },
  { id: "H17", level: "hard", category: "الثغرات الشائعة", type: "cipher", q: "فك الترميز الست عشري (Hex) للنص التالي: 53514C", answer: "SQL", hint: "لغة تُستخدم للتعامل مع قواعد البيانات.", explanation: "الناتج SQL، وهي لغة الاستعلام التي تُستغل في هجمات الحقن إذا لم تُعالج المدخلات بشكل صحيح." },
  { id: "H18", level: "hard", category: "الثغرات الشائعة", type: "cipher", q: "فك تشفير قيصر بإزاحة 5 للخلف: MJQQT", answer: "HELLO", hint: "كلمة ترحيب شائعة بالإنجليزية.", explanation: "الكلمة HELLO، وتذكّر أن التشفير بالإزاحة الثابتة يُكسر بسهولة بتجربة الإزاحات الممكنة كلها." },
  { id: "H19", level: "hard", category: "الثغرات الشائعة", type: "cipher", q: "خطوتان متتاليتان: فك ترميز Hex للنص 49444F52 ثم اعكس الناتج. ما الكلمة النهائية؟", answer: "RODI", hint: "الناتج الأول هو اختصار لثغرة تتعلق بالمراجع المباشرة للكائنات.", explanation: "فك Hex يعطي IDOR، وعكسها يعطي RODI. هذا التمرين يوضح أن الترميز المتكرر لا يحمي البيانات." },
  { id: "H20", level: "hard", category: "الثغرات الشائعة", type: "cipher", q: "فك ترميز Base64 للنص التالي: V0FG", answer: "WAF", hint: "جدار حماية يعمل على مستوى تطبيقات الويب.", explanation: "الناتج WAF، أي جدار حماية تطبيقات الويب، وهو طبقة دفاعية إضافية وليس بديلاً عن إصلاح الثغرة نفسها." }
];
const QUESTIONS_HARD_BATCH3 = [
  { id: "H21", level: "hard", category: "التشفير المتقدم والمفاتيح", type: "mcq", q: "ما الفرق الجوهري بين التشفير المتماثل (Symmetric) وغير المتماثل (Asymmetric)؟", options: ["المتماثل أبطأ دائماً", "المتماثل يستخدم مفتاحاً واحداً للتشفير وفك التشفير، وغير المتماثل يستخدم زوجاً من المفتاح العام والخاص", "غير المتماثل لا يحتاج إلى مفاتيح", "المتماثل يُستخدم فقط في البريد الإلكتروني"], answer: 1, explanation: "التشفير المتماثل سريع لتشفير كميات كبيرة، أما غير المتماثل فيحل مشكلة تبادل المفاتيح بأمان عبر قناة غير موثوقة." },
  { id: "H22", level: "hard", category: "التشفير المتقدم والمفاتيح", type: "mcq", q: "لماذا لا يُنصح بتخزين كلمات المرور باستخدام MD5 أو SHA-1 مباشرة؟", options: ["لأنها تنتج مخرجات طويلة جداً", "لأنها سريعة جداً، مما يسهل تجربة مليارات الكلمات على وحدات معالجة الرسوميات", "لأنها غير متاحة في معظم لغات البرمجة", "لأنها تحذف الأحرف الخاصة"], answer: 1, explanation: "الخوارزميات المخصصة لكلمات المرور مثل bcrypt وArgon2 مصممة لتكون بطيئة عمداً، مع استخدام ملح (Salt) فريد لكل مستخدم." },
  { id: "H23", level: "hard", category: "التشفير المتقدم والمفاتيح", type: "mcq", q: "ما الغاية من إضافة الملح (Salt) إلى كلمة المرور قبل تجزئتها؟", options: ["زيادة طول كلمة المرور للمستخدم", "منع استخدام جداول قوس قزح المحسوبة مسبقاً، وجعل التجزئات المتطابقة مختلفة لكل مستخدم", "تشفير الاتصال بالخادم", "تسريع عملية تسجيل الدخول"], answer: 1, explanation: "الملح العشوائي يجعل كل تجزئة فريدة، فلا يفيد المهاجم جدول تجزئات جاهز ولا يكشف أن كلمتين متطابقتين لمستخدمين مختلفين." },
  { id: "H24", level: "hard", category: "التشفير المتقدم والمفاتيح", type: "mcq", q: "ما أهم ما توفره بروتوكولات TLS لحركة المرور على الإنترنت؟", options: ["حذف سجلات الدخول تلقائياً", "السرية وسلامة البيانات والتحقق من هوية الطرف الآخر", "زيادة سرعة التحميل فقط", "منع الإعلانات"], answer: 1, explanation: "TLS يوفّر ثلاثة عناصر أساسية: التشفير للسرية، ورموز التحقق للسلامة، والشهادات الرقمية لإثبات هوية الخادم." },
  { id: "H25", level: "hard", category: "التشفير المتقدم والمفاتيح", type: "mcq", q: "ما المقصود بالسرية التامة للمفتاح المؤقت (Perfect Forward Secrecy)؟", options: ["عدم استخدام أي مفتاح على الإطلاق", "إذا سُرب المفتاح الخاص للخادم لاحقاً، لا تُكشف الجلسات السابقة لأن كل جلسة استخدمت مفاتيح مؤقتة مستقلة", "تغيير كلمة المرور كل يوم", "حفظ المفاتيح في ملف نصي"], answer: 1, explanation: "خوارزميات تبادل المفاتيح المؤقتة مثل ECDHE تحمي الجلسات السابقة حتى لو تسرب المفتاح الدائم لاحقاً." },
  { id: "H26", level: "hard", category: "التشفير المتقدم والمفاتيح", type: "cipher", q: "فك ترميز Base64 للنص التالي: QUVT", answer: "AES", hint: "خوارزمية تشفير متماثل قياسية تُستخدم على نطاق واسع.", explanation: "الناتج AES، وهي خوارزمية تشفير متماثل معتمدة عالمياً، ويُفضّل استخدام أوضاع آمنة مثل GCM." },
  { id: "H27", level: "hard", category: "التشفير المتقدم والمفاتيح", type: "cipher", q: "فك الترميز الست عشري (Hex) للنص التالي: 525341", answer: "RSA", hint: "خوارزمية غير متماثلة سُميت باسم مطوريها الثلاثة.", explanation: "الناتج RSA، وهي من أشهر خوارزميات المفتاح العام، وتُستخدم غالباً لتبادل المفاتيح والتوقيعات الرقمية." },
  { id: "H28", level: "hard", category: "التشفير المتقدم والمفاتيح", type: "cipher", q: "فك تشفير قيصر بإزاحة 3 للخلف: NHB", answer: "KEY", hint: "هذا المصطلح هو الأساس الذي يُحفظ بعناية في أي نظام تشفير.", explanation: "الناتج KEY، والإزاحة الثابتة ضعيفة جداً، والمفتاح يجب أن يبقى سرياً ومولَّداً عشوائياً بطول كافٍ." },
  { id: "H29", level: "hard", category: "التشفير المتقدم والمفاتيح", type: "cipher", q: "خطوتان متتاليتان: فك ترميز Hex للنص 4D4435 ثم اعكس الناتج. ما الكلمة النهائية؟", answer: "5DM", hint: "الخطوة الأولى تعطي اسم خوارزمية تجزئة قديمة.", explanation: "فك Hex يعطي MD5، وعكسها يعطي 5DM. MD5 لم تعد آمنة للتجزئات الأمنية بسبب إمكانية التصادم." },
  { id: "H30", level: "hard", category: "التشفير المتقدم والمفاتيح", type: "cipher", q: "فك ترميز Base64 للنص التالي: RUND", answer: "ECC", hint: "نوع من التشفير غير المتماثل يعتمد على منحنيات رياضية.", explanation: "الناتج ECC، أي تشفير المنحنيات الإهليلجية، ويوفر أماناً قوياً بمفاتيح أقصر مقارنة بـ RSA." }
];
const QUESTIONS_HARD_BATCH4 = [
  { id: "H31", level: "hard", category: "الاستجابة للحوادث", type: "mcq", q: "ما المرحلة الأولى في دورة الاستجابة للحوادث وفق إطار NIST؟", options: ["الاحتواء", "التحضير", "القضاء على التهديد", "التعافي"], answer: 1, explanation: "مرحلة التحضير تشمل وضع السياسات وفرق الاستجابة وأدوات المراقبة قبل وقوع أي حادث، وهي أساس نجاح باقي المراحل." },
  { id: "H32", level: "hard", category: "الاستجابة للحوادث", type: "mcq", q: "عند اكتشاف جهاز مصاب ببرمجية خبيثة، ما الإجراء الصحيح في مرحلة الاحتواء؟", options: ["إعادة تشغيله فوراً لإيقاف البرمجية", "عزله عن الشبكة مع الحفاظ على حالته لتحليل الأدلة", "حذف الملفات المشبوهة كلها", "إرسال الجهاز إلى الشركة المصنعة"], answer: 1, explanation: "العزل يمنع انتشار الضرر، بينما الحفاظ على الحالة يسمح بجمع الأدلة. إعادة التشغيل قد تمحو الذاكرة المؤقتة وآثار البرمجية." },
  { id: "H33", level: "hard", category: "الاستجابة للحوادث", type: "mcq", q: "ما الغرض من سلسلة الحيازة (Chain of Custody) في التحقيق الرقمي؟", options: ["تسريع استعادة الملفات", "توثيق من تعامل مع الدليل ومتى، لضمان سلامته وقبوله", "تشفير الأدلة بالكامل", "تحديد سرعة الإنترنت"], answer: 1, explanation: "توثيق كل مرحلة من جمع الدليل وتخزينه ونقله يحمي نزاهته أمام المحاكم والجهات التنظيمية." },
  { id: "H34", level: "hard", category: "الاستجابة للحوادث", type: "mcq", q: "موظف نقر على رابط تصيد وأدخل كلمة مروره. ما أول خطوة مناسبة؟", options: ["تجاهل الأمر إذا لم تظهر أي علامة واضحة", "إبلاغ فريق الأمن فوراً، وتغيير كلمة المرور، وإنهاء الجلسات النشطة", "إرسال الرابط لزملائه للتحذير", "انتظار انتهاء الدوام"], answer: 1, explanation: "الإبلاغ السريع وتغيير بيانات الاعتماد وإنهاء الجلسات يقلل نافذة الاستغلال بشكل كبير." },
  { id: "H35", level: "hard", category: "الاستجابة للحوادث", type: "mcq", q: "عند الإصابة ببرمجية الفدية (Ransomware)، ما الموقف الأكثر حكمة تجاه دفع الفدية؟", options: ["الدفع فوراً لاستعادة البيانات", "عدم الاعتماد على الدفع كحل مضمون، والتحقق من النسخ الاحتياطية وإشراك الجهات المختصة", "محاولة التفاوض دون إبلاغ أحد", "دفع الفدية بالعملات الرقمية دون توثيق"], answer: 1, explanation: "الدفع لا يضمن استعادة البيانات ويشجع الهجمات المستقبلية، والنسخ الاحتياطية المعزولة هي الخيار الأساسي للتعافي." },
  { id: "H36", level: "hard", category: "الاستجابة للحوادث", type: "cipher", q: "فك ترميز Base64 للنص التالي: U09D", answer: "SOC", hint: "اختصار لمركز يراقب الأمن على مدار الساعة.", explanation: "الناتج SOC، وهو مركز العمليات الأمنية الذي يرصد التنبيهات ويدير الحوادث." },
  { id: "H37", level: "hard", category: "الاستجابة للحوادث", type: "cipher", q: "فك الترميز الست عشري (Hex) للنص التالي: 44464952", answer: "DFIR", hint: "اختصار يجمع بين التحقيق الرقمي والاستجابة للحوادث.", explanation: "الناتج DFIR، أي التحقيق الجنائي الرقمي والاستجابة للحوادث، وهو تخصص يجمع جمع الأدلة مع إدارة الحادث." },
  { id: "H38", level: "hard", category: "الاستجابة للحوادث", type: "cipher", q: "فك تشفير قيصر بإزاحة 2 للخلف: NQI", answer: "LOG", hint: "سجلات النظام التي تُحلَّل لاكتشاف الأنشطة المشبوهة.", explanation: "الناتج LOG، والسجلات هي المصدر الأهم للتحقيق، ويجب تأمينها ومنع التعديل عليها." },
  { id: "H39", level: "hard", category: "الاستجابة للحوادث", type: "cipher", q: "خطوتان متتاليتان: فك ترميز Hex للنص 4C4F47 ثم اعكس الناتج. ما الكلمة النهائية؟", answer: "GOL", hint: "الخطوة الأولى تعطي كلمة تُستخدم لوصف سجلات الأحداث.", explanation: "فك Hex يعطي LOG، وعكسها يعطي GOL. الترميز المتكرر لا يُعد حماية، لكنه يختبر قدرتك على تتبع الخطوات." },
  { id: "H40", level: "hard", category: "الاستجابة للحوادث", type: "cipher", q: "فك ترميز Base64 للنص التالي: SU9D", answer: "IOC", hint: "دليل رقمي يشير إلى احتمال وجود اختراق، مثل عنوان IP خبيث أو تجزئة ملف.", explanation: "الناتج IOC، أي مؤشرات الاختراق، وتُستخدم لمطابقة الأنظمة مع التهديدات المعروفة وتسريع الكشف." }
];
const QUESTIONS_HARD_BATCH5 = [
  { id: "H41", level: "hard", category: "فك التشفير متعدد المراحل", type: "mcq", q: "عند مواجهة نص مشفر بعدة طبقات، ما الخطوة المنهجية الأولى؟", options: ["تخمين المفتاح مباشرة من الطول", "تحديد نوع الترميز أو التشفير في كل طبقة قبل فكه", "تجاهل الأحرف غير المعروفة", "إعادة كتابة النص بحروف كبيرة"], answer: 1, explanation: "التعرف على نوع كل طبقة (Base64 أو Hex أو إزاحة) يقلل التخمين ويحدد ترتيب الفك الصحيح." },
  { id: "H42", level: "hard", category: "فك التشفير متعدد المراحل", type: "mcq", q: "ما الفرق الجوهري بين الترميز (Encoding) والتشفير (Encryption)؟", options: ["لا يوجد فرق عملي بينهما", "الترميز تحويل معلن لا يحتاج مفتاحاً للفك، أما التشفير فيتطلب مفتاحاً سرياً", "التشفير أسرع من الترميز دائماً", "الترميز يستخدم فقط للصور"], answer: 1, explanation: "Base64 و Hex ترميز عام يمكن عكسه بمعرفة الخوارزمية، بينما التشفير الحقيقي يعتمد على سر لا يعرفه إلا المرخّص له." },
  { id: "H43", level: "hard", category: "فك التشفير متعدد المراحل", type: "mcq", q: "ما خاصية خوارزمية ROT13؟", options: ["تحتاج مفتاحاً طوله 256 بت", "تطبيقها مرتين يعيد النص الأصلي، لأنها إزاحة 13 في أبجدية من 26 حرفاً", "لا يمكن فكها إطلاقاً", "تحوّل الأرقام فقط"], answer: 1, explanation: "إزاحة 13 تعكس نفسها، فالتطبيق الثاني يعيد الإزاحة 13 مرة أخرى ليعود الحرف إلى موضعه الأصلي." },
  { id: "H44", level: "hard", category: "فك التشفير متعدد المراحل", type: "mcq", q: "في تشفير XOR، إذا شُفّر نص بمفتاح ثم أُعيد XOR بالمفتاح نفسه، ماذا يحدث؟", options: ["يتلف النص نهائياً", "يُستعاد النص الأصلي", "يتضاعف طوله", "يتحول إلى Hex تلقائياً"], answer: 1, explanation: "XOR عملية متماثلة: (A XOR K) XOR K = A، ولهذا تُستخدم في كثير من خوارزميات التشفير المبسطة." },
  { id: "H45", level: "hard", category: "فك التشفير متعدد المراحل", type: "mcq", q: "لماذا لا يمكن عكس دالة التجزئة (Hash) مثل SHA-256 لاستخراج النص الأصلي؟", options: ["لأنها تستخدم مفتاحاً عشوائياً يُحذف", "لأنها أحادية الاتجاه، فالمخرجات لا تكشف المدخلات مباشرة", "لأنها تعمل فقط على الملفات الكبيرة", "لأن طولها ثابت دائماً"], answer: 1, explanation: "التجزئة مصممة أحادية الاتجاه، ولذلك تُستخدم لتخزين كلمات المرور بصيغة آمنة، مع أن طولها الثابت لا يمنع احتمال تكرار المخرجات نظرياً." },
  { id: "H46", level: "hard", category: "فك التشفير متعدد المراحل", type: "cipher", q: "فك ترميز Base64 للنص التالي: RkxBRw==", answer: "FLAG", hint: "كلمة شائعة في مسابقات التحدي الأمني، تعني علامة أو راية.", explanation: "الناتج FLAG، وهي الكلمة التي تُخفى غالباً في تحديات CTF للتحقق من إتمام المرحلة." },
  { id: "H47", level: "hard", category: "فك التشفير متعدد المراحل", type: "cipher", q: "فك الترميز الست عشري (Hex) للنص التالي: 48454C50", answer: "HELP", hint: "كلمة تعني المساعدة أو الدعم.", explanation: "الناتج HELP، ويوضح أن الترميز الست عشري يخفي نصاً مقروءاً لا يُعد تشفيراً حقيقياً." },
  { id: "H48", level: "hard", category: "فك التشفير متعدد المراحل", type: "cipher", q: "فك تشفير ROT13 للنص التالي: PBQR", answer: "CODE", hint: "كلمة تعني الشيفرة أو المصدر البرمجي.", explanation: "الناتج CODE، ومن هنا تظهر أهمية عدم اعتبار ROT13 حماية، لأنه يُفك بسهولة شديدة." },
  { id: "H49", level: "hard", category: "فك التشفير متعدد المراحل", type: "cipher", q: "فك تشفير قيصر بإزاحة 3 للخلف للنص التالي: FDVH", answer: "CASE", hint: "كلمة بالإنجليزية تعني حالة أو قضية، وتُستخدم في سياق التحقيقات.", explanation: "الناتج CASE، وإزاحة 3 هي الإزاحة الأصلية لقيصر، ومع ذلك لا تصمد أمام التحليل الإحصائي البسيط." },
  { id: "H50", level: "hard", category: "فك التشفير متعدد المراحل", type: "cipher", q: "خطوتان متتاليتان: فك ترميز Base64 للنص U0VD، ثم اعكس الناتج. ما الكلمة النهائية؟", answer: "CES", hint: "الخطوة الأولى تعطي اختصاراً مرتبطاً بالأمن، والعكس يقلب ترتيب حروفه.", explanation: "فك Base64 يعطي SEC، وعكسه يعطي CES. تتبع الخطوات بالترتيب الصحيح هو جوهر فك التشفير متعدد المراحل." }
];
const SECURITY_TOOLS = {
  passwordStrength(password) {
    const checks = {
      length: password.length >= 12,
      lower: /[a-z]/.test(password),
      upper: /[A-Z]/.test(password),
      digit: /\d/.test(password),
      symbol: /[^A-Za-z0-9]/.test(password),
      noRepeat: !/(.)\1{2,}/.test(password),
      noSequence: !/(012|123|234|345|456|567|678|789|abc|bcd|cde|xyz)/i.test(password)
    };
    const commonWords = ["password", "123456", "qwerty", "admin", "letmein", "welcome", "iloveyou", "كلمةالسر", "123456789"];
    const isCommon = commonWords.some(w => password.toLowerCase().includes(w));

    let score = 0;
    if (password.length >= 8) score += 10;
    if (password.length >= 12) score += 15;
    if (password.length >= 16) score += 15;
    if (checks.lower) score += 10;
    if (checks.upper) score += 10;
    if (checks.digit) score += 10;
    if (checks.symbol) score += 15;
    if (checks.noRepeat) score += 7;
    if (checks.noSequence) score += 8;
    if (isCommon) score -= 40;
    score = Math.max(0, Math.min(100, score));

    let rank;
    if (score < 40) rank = "ضعيفة جداً";
    else if (score < 60) rank = "ضعيفة";
    else if (score < 80) rank = "متوسطة";
    else rank = "قوية";

    const tips = [];
    if (!checks.length) tips.push("استخدم 12 حرفاً على الأقل، ويفضل 16 فأكثر.");
    if (!checks.upper || !checks.lower) tips.push("امزج الأحرف الكبيرة والصغيرة.");
    if (!checks.digit) tips.push("أضف أرقاماً.");
    if (!checks.symbol) tips.push("أضف رموزاً خاصة مثل ! @ # $.");
    if (!checks.noRepeat) tips.push("تجنب تكرار الحرف نفسه ثلاث مرات أو أكثر.");
    if (!checks.noSequence) tips.push("تجنب التسلسلات المتوقعة مثل 123 أو abc.");
    if (isCommon) tips.push("كلمتك تحتوي على عبارة شائعة جداً ويسهل تخمينها.");
    tips.push("استخدم مدير كلمات مرور لتوليد كلمات فريدة لكل حساب.");

    return { score, rank, checks, tips };
  },

  analyzeLink(rawUrl) {
    const findings = [];
    let url;
    try {
      url = new URL(rawUrl.trim());
    } catch {
      return { valid: false, risk: "غير معروف", findings: ["الرابط غير صالح أو لا يحتوي على بروتوكول مثل https://"] };
    }

    let risk = 0;
    if (url.protocol !== "https:") { risk += 2; findings.push("الاتصال غير مشفّر (ليس HTTPS)."); }
    if (/^\d{1,3}(\.\d{1,3}){3}$/.test(url.hostname)) { risk += 3; findings.push("الرابط يستخدم عنوان IP مباشرة بدلاً من اسم نطاق."); }
    if (url.hostname.includes("xn--")) { risk += 3; findings.push("النطاق يحتوي على Punycode وقد يحاكي موقعاً معروفاً."); }
    if (rawUrl.includes("@")) { risk += 3; findings.push("الرابط يحتوي على @ وقد يُخفي الوجهة الحقيقية."); }
    if (url.hostname.split(".").length > 4) { risk += 2; findings.push("عدد النطاقات الفرعية كبير بشكل غير معتاد."); }
    if (/\.(zip|mov|top|xyz|click|tk|gq)$/i.test(url.hostname)) { risk += 2; findings.push("امتداد النطاق يُستخدم كثيراً في الحملات الاحتيالية."); }
    if (/(login|verify|secure|update|account|bank|wallet)/i.test(url.hostname + url.pathname)) { risk += 2; findings.push("الرابط يحتوي كلمات توحي بالتحقق أو الدفع، فتحقق من الجهة المرسلة."); }
    if (rawUrl.length > 100) { risk += 1; findings.push("الرابط طويل جداً، وهذا قد يخفي الوجهة الحقيقية."); }

    let level = risk >= 5 ? "مرتفع" : risk >= 2 ? "متوسط" : "منخفض";
    if (findings.length === 0) findings.push("لم يظهر مؤشر واضح، لكن يبقى التحقق من المصدر ضرورياً.");
    return { valid: true, risk: level, findings };
  }
};

const SECURITY_CHECKLISTS = [
  { title: "حماية الحساب والهاتف", items: [
    "فعّل المصادقة متعددة العوامل على البريد والحسابات المالية.",
    "حدّث نظام الهاتف والتطبيقات بانتظام.",
    "فعّل قفل الشاشة ببصمة أو رمز طويل.",
    "راجع الأجهزة المرتبطة بحساباتك وأزل ما لا تعرفه."
  ]},
  { title: "كلمات المرور", items: [
    "استخدم كلمة مرور فريدة لكل حساب.",
    "استخدم مدير كلمات مرور موثوقاً.",
    "لا تشارك كلمات المرور حتى مع الدعم الفني.",
    "غيّر كلمة المرور فوراً عند الاشتباه بتسريبها."
  ]},
  { title: "الحماية من التصيد", items: [
    "تحقق من عنوان المرسل الكامل لا من الاسم فقط.",
    "لا تدخل بياناتك عبر روابط في رسائل غير متوقعة.",
    "اكتب عنوان الموقع بنفسك بدلاً من النقر على الرابط.",
    "أبلغ عن الرسائل المشبوهة لفريق الأمن أو الجهة المعنية."
  ]},
  { title: "الخصوصية والشبكات", items: [
    "تجنب الشبكات العامة المفتوحة للمهام الحساسة، أو استخدم VPN موثوقاً.",
    "راجع أذونات التطبيقات للموقع والكاميرا والميكروفون.",
    "فعّل جدار الحماية في نظام التشغيل.",
    "احذر من الشحن عبر منافذ عامة مجهولة المصدر."
  ]},
  { title: "النسخ الاحتياطي والاستجابة", items: [
    "احتفظ بنسخ احتياطية منتظمة معزولة عن الشبكة الرئيسية.",
    "اختبر استعادة النسخ الاحتياطية دورياً.",
    "حدد جهة تتواصل معها فوراً عند وقوع حادث.",
    "وثّق أي نشاط مشبوه قبل محاولة حذفه."
  ]}
];

const RECOMMENDED_TOOLS = [
  { name: "Bitwarden", category: "إدارة كلمات المرور", note: "مدير مفتوح المصدر يدعم المزامنة المشفرة." },
  { name: "Have I Been Pwned", category: "فحص التسريبات", note: "يتيح معرفة إن كان بريدك قد ظهر في تسريبات معروفة." },
  { name: "Signal", category: "المراسلة الآمنة", note: "تشفير من طرف إلى طرف مع حد
<!-- ===== أنماط الأدوات الإضافية ===== -->
<style>
  .tools-section { padding: 60px 5%; max-width: 1200px; margin: 0 auto; }
  .tools-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 20px; }
  .tool-card {
    background: rgba(255,255,255,0.04); backdrop-filter: blur(14px);
    border: 1px solid rgba(0,240,255,0.18); border-radius: 16px;
    padding: 24px; cursor: pointer; transition: .3s; color: #e2e8f0;
  }
  .tool-card:hover { border-color: #00f0ff; box-shadow: 0 0 22px rgba(0,240,255,.25); transform: translateY(-4px); }
  .tool-card h3 { color: #00f0ff; margin: 0 0 8px; font-family: 'Cairo', sans-serif; }
  .tool-card p { margin: 0; font-size: 14px; opacity: .8; }

  .modal-overlay {
    position: fixed; inset: 0; background: rgba(6,9,19,.85); backdrop-filter: blur(6px);
    display: none; align-items: center; justify-content: center; z-index: 1000; padding: 16px;
  }
  .modal-overlay.open { display: flex; }
  .modal-box {
    width: 100%; max-width: 560px; max-height: 90vh; overflow-y: auto;
    background: rgba(12,18,34,.95); border: 1px solid rgba(0,240,255,.35);
    border-radius: 20px; padding: 28px; color: #e2e8f0; position: relative;
    box-shadow: 0 0 40px rgba(0,240,255,.2);
  }
  .modal-close {
    position: absolute; top: 12px; left: 14px; background: none; border: none;
    color: #f59e0b; font-size: 24px; cursor: pointer;
  }
  .modal-box h2 { color: #00f0ff; margin-top: 0; font-family: 'Cairo', sans-serif; }
  .tool-input {
    width: 100%; padding: 12px; border-radius: 10px; border: 1px solid rgba(16,185,129,.4);
    background: #060913; color: #e2e8f0; font-family: monospace; font-size: 15px; box-sizing: border-box;
    direction: ltr; text-align: left;
  }
  .tool-btn {
    margin-top: 12px; padding: 10px 20px; border-radius: 10px; border: none;
    background: linear-gradient(90deg,#00f0ff,#10b981); color: #060913; font-weight: 700; cursor: pointer;
  }
  .meter { height: 12px; border-radius: 8px; background: #1e293b; overflow: hidden; margin: 14px 0; }
  .meter-fill { height: 100%; width: 0; transition: width .4s, background .4s; }
  .result-badge {
    display: inline-block; padding: 4px 12px; border-radius: 999px;
    background: rgba(245,158,11,.15); color: #f59e0b; border: 1px solid #f59e0b; font-size: 13px;
  }
  .tool-list { list-style: none; padding: 0; margin: 12px 0 0; }
  .tool-list li { padding: 8px 0; border-bottom: 1px solid rgba(255,255,255,.06); font-size: 14px; }
  .tool-list li::before { content: "✓ "; color: #10b981; }
  .check-group h4 { color: #10b981; margin: 16px 0 6px; }
  @media (max-width: 600px) { .modal-box { padding: 20px; } }
</style>

<!-- ===== قسم الأدوات ===== -->
<section class="tools-section" id="tools">
  <h2 style="color:#00f0ff; font-family:'Cairo',sans-serif;">الأدوات التفاعلية</h2>
  <div class="tools-grid">
    <div class="tool-card" onclick="openModal('pwModal')"><h3>مدقق كلمة المرور</h3><p>قيّم قوة كلمتك محلياً في المتصفح دون إرسالها لأي خادم.</p></div>
    <div class="tool-card" onclick="openModal('linkModal')"><h3>محلل الروابط</h3><p>فحص مؤشرات الخطر في الرابط قبل فتحه.</p></div>
    <div class="tool-card" onclick="openModal('checkModal')"><h3>قوائم الحماية</h3><p>خطوات عملية لحماية الحسابات والشبكات والبيانات.</p></div>
    <div class="tool-card" onclick="openModal('toolsModal')"><h3>الأدوات الموصى بها</h3><p>برامج موثوقة للخصوصية والتشفير والأمن.</p></div>
  </div>
</section>

<!-- نافذة مدقق كلمة المرور -->
<div class="modal-overlay" id="pwModal">
  <div class="modal-box">
    <button class="modal-close" onclick="closeModal('pwModal')">×</button>
    <h2>مدقق كلمة المرور</h2>
    <input type="password" class="tool-input" id="pwInput" placeholder="اكتب كلمة المرور" oninput="runPasswordCheck()">
    <div class="meter"><div class="meter-fill" id="pwMeter"></div></div>
    <p>التقييم: <span class="result-badge" id="pwRank">—</span> <span id="pwScore"></span></p>
    <ul class="tool-list" id="pwTips"></ul>
  </div>
</div>

<!-- نافذة محلل الروابط -->
<div class="modal-overlay" id="linkModal">
  <div class="modal-box">
    <button class="modal-close" onclick="closeModal('linkModal')">×</button>
    <h2>محلل الروابط</h2>
    <input type="text" class="tool-input" id="linkInput" placeholder="https://example.com">
    <button class="tool-btn" onclick="runLinkCheck()">تحليل الرابط</button>
    <p style="margin-top:16px;">مستوى الخطر: <span class="result-badge" id="linkRisk">—</span></p>
    <ul class="tool-list" id="linkFindings"></ul>
    <p style="font-size:12px; opacity:.6; margin-top:14px;">هذا التحليل إرشادي، ولا يغني عن التحقق من المصدر.</p>
  </div>
</div>

<!-- نافذة قوائم الحماية -->
<div class="modal-overlay" id="checkModal">
  <div class="modal-box">
    <button class="modal-close" onclick="closeModal('checkModal')">×</button>
    <h2>قوائم الحماية</h2>
    <div id="checklistContainer"></div>
  </div>
</div>

<!-- نافذة الأدوات الموصى بها -->
<div class="modal-overlay" id="toolsModal">
  <div class="modal-box">
    <button class="modal-close" onclick="closeModal('toolsModal')">×</button>
    <h2>الأدوات الموصى بها</h2>
    <ul class="tool-list" id="recommendedList"></ul>
  </div>
</div>

<script>
  function openModal(id) { document.getElementById(id).classList.add('open'); }
  function closeModal(id) { document.getElementById(id).classList.remove('open'); }

  document.querySelectorAll('.modal-overlay').forEach(overlay => {
    overlay.addEventListener('click', e => { if (e.target === overlay) overlay.classList.remove('open'); });
  });

  function runPasswordCheck() {
    const pw = document.getElementById('pwInput').value;
    const meter = document.getElementById('pwMeter');
    const tipsEl = document.getElementById('pwTips');
    if (!pw) {
      meter.style.width = '0'; document.getElementById('pwRank').textContent = '—';
      document.getElementById('pwScore').textContent = ''; tipsEl.innerHTML = ''; return;
    }
    const r = SECURITY_TOOLS.passwordStrength(pw);
    const colors = { 'ضعيفة جداً': '#ef4444', 'ضعيفة': '#f97316', 'متوسطة': '#f59e0b', 'قوية': '#10b981' };
    meter.style.width = r.score + '%';
    meter.style.background = colors[r.rank];
    document.getElementById('pwRank').textContent = r.rank;
    document.getElementById('pwScore').textContent = `(${r.score}/100)`;
    tipsEl.innerHTML = r.tips.map(t => `<li>${t}</li>`).join('');
  }

  function runLinkCheck() {
    const raw = document.getElementById('linkInput').value;
    const r = SECURITY_TOOLS.analyzeLink(raw);
    document.getElementById('linkRisk').textContent = r.risk;
    document.getElementById('linkFindings').innerHTML = r.findings.map(f => `<li>${f}</li>`).join('');
  }

  // بناء قوائم الحماية والأدوات الموصى بها
  document.getElementById('checklistContainer').innerHTML = SECURITY_CHECKLISTS.map(group => `
    <div class="check-group"><h4>${group.title}</h4>
      <ul class="tool-list">${group.items.map(i => `<li>${i}</li>`).join('')}</ul>
    </div>`).join('');

  document.getElementById('recommendedList').innerHTML = RECOMMENDED_TOOLS.map(t =>
    `<li><strong style="color:#00f0ff;">${t.name}</strong> — ${t.category}<br><span style="opacity:.75;">${t.note}</span></li>`
  ).join('');
</script>
<!-- ===== أنماط الشهادة ===== -->
<style>
  @media print {
    body * { visibility: hidden; }
    #certPrintArea, #certPrintArea * { visibility: visible; }
    #certPrintArea { position: absolute; inset: 0; margin: auto; }
  }
  #certPrintArea {
    width: 100%; max-width: 760px; margin: 0 auto; padding: 48px;
    background: #060913; color: #e2e8f0; border: 3px double #f59e0b;
    border-radius: 18px; text-align: center; font-family: 'Cairo', sans-serif; box-sizing: border-box;
  }
  #certPrintArea h1 { color: #00f0ff; font-size: 30px; margin: 0 0 6px; }
  #certPrintArea .cert-name { color: #f59e0b; font-size: 30px; font-weight: 700; margin: 18px 0; }
  #certPrintArea .cert-rank { display: inline-block; padding: 8px 22px; border-radius: 999px;
    border: 1px solid #10b981; color: #10b981; margin-top: 10px; }
  #certPrintArea .cert-meta { margin-top: 22px; font-size: 15px; opacity: .85; }
  #certPrintArea .cert-id { font-family: monospace; font-size: 12px; opacity: .5; margin-top: 24px; direction: ltr; }
  .cert-actions { display: flex; gap: 12px; justify-content: center; flex-wrap: wrap; margin-top: 18px; }
  .cert-actions button { padding: 10px 20px; border-radius: 10px; border: none; font-weight: 700; cursor: pointer;
    background: linear-gradient(90deg,#00f0ff,#10b981); color: #060913; }
  .cert-actions button.ghost { background: transparent; color: #00f0ff; border: 1px solid #00f0ff; }
</style>

<!-- ===== منطقة الشهادة ===== -->
<div class="modal-overlay" id="certModal">
  <div class="modal-box" style="max-width:820px;">
    <button class="modal-close" onclick="closeModal('certModal')">×</button>
    <div id="certPrintArea"></div>
    <div class="cert-actions">
      <button onclick="window.print()">طباعة / حفظ PDF</button>
      <button class="ghost" onclick="closeModal('certModal')">إغلاق</button>
    </div>
  </div>
</div>

<script>
  const RESULTS_STORAGE_KEY = 'shield_cyber_results_v1';

  const RANK_RULES = [
    { min: 90, label: 'خبير' },
    { min: 70, label: 'متقدم' },
    { min: 45, label: 'متوسط' },
    { min: 0,  label: 'مبتدئ' }
  ];

  function getRank(percent) {
    return RANK_RULES.find(r => percent >= r.min).label;
  }

  function generateCertId() {
    const rand = crypto.getRandomValues(new Uint32Array(2));
    return 'SC-' + Date.now().toString(36).toUpperCase() + '-' + rand[0].toString(36).toUpperCase().slice(0, 6);
  }

  // حفظ النتيجة محلياً في المتصفح فقط
  function saveResult(entry) {
    const list = JSON.parse(localStorage.getItem(RESULTS_STORAGE_KEY) || '[]');
    list.unshift(entry);
    localStorage.setItem(RESULTS_STORAGE_KEY, JSON.stringify(list.slice(0, 20)));
  }

  function getSavedResults() {
    return JSON.parse(localStorage.getItem(RESULTS_STORAGE_KEY) || '[]');
  }

  // استدعِ هذه الدالة من محرك الاختبار عند انتهائه
  function openCertificate({ name, level, score, total }) {
    const percent = Math.round((score / total) * 100);
    const rank = getRank(percent);
    const certId = generateCertId();
    const date = new Date().toLocaleDateString('ar-EG', { year: 'numeric', month: 'long', day: 'numeric' });

    document.getElementById('certPrintArea').innerHTML = `
      <h1>شهادة إتمام مِقياس السايبر</h1>
      <p>تشهد المنصة بأن</p>
      <div class="cert-name">${escapeHtml(name || 'المتدرب')}</div>
      <p>قد أتم التقييم الأمني بنجاح، بنتيجة <strong>${score} من ${total}</strong> (${percent}%)</p>
      <div class="cert-rank">الرتبة: ${rank}</div>
      <div class="cert-meta">المستوى: ${escapeHtml(level || 'عام')} &nbsp;|&nbsp; التاريخ: ${date}</div>
      <div class="cert-id">Certificate ID: ${certId}</div>`;

    saveResult({ certId, name, level, score, total, percent, rank, date: new Date().toISOString() });
    openModal('certModal');
  }

  function escapeHtml(str) {
    return String(str).replace(/[&<>"']/g, c => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[c]));
  }
</script>
<!-- ===== أنماط السجل والموسوعة ===== -->
<style>
  .enc-toolbar { display: grid; grid-template-columns: 1fr auto auto; gap: 10px; margin-bottom: 18px; }
  .enc-toolbar input, .enc-toolbar select {
    background: rgba(255,255,255,.04); border: 1px solid rgba(0,240,255,.25); color: #e2e8f0;
    border-radius: 10px; padding: 10px 14px; font-family: 'Cairo', sans-serif; outline: none;
  }
  .enc-toolbar input:focus, .enc-toolbar select:focus { border-color: #00f0ff; box-shadow: 0 0 12px rgba(0,240,255,.25); }
  .enc-list { display: grid; gap: 12px; }
  .enc-item {
    background: rgba(255,255,255,.03); backdrop-filter: blur(12px); border: 1px solid rgba(0,240,255,.15);
    border-radius: 14px; padding: 16px 18px;
  }
  .enc-item .enc-meta { display: flex; gap: 8px; flex-wrap: wrap; margin-bottom: 8px; }
  .enc-tag { font-size: 12px; padding: 3px 10px; border-radius: 999px; border: 1px solid #00f0ff; color: #00f0ff; }
  .enc-tag.gold { border-color: #f59e0b; color: #f59e0b; }
  .enc-tag.green { border-color: #10b981; color: #10b981; }
  .enc-item .enc-q { font-weight: 700; color: #f1f5f9; margin-bottom: 8px; }
  .enc-item .enc-a { color: #10b981; font-size: 14px; }
  .enc-item .enc-x { color: #94a3b8; font-size: 14px; margin-top: 6px; line-height: 1.7; }
  .enc-item.hidden-ans .enc-a, .enc-item.hidden-ans .enc-x { display: none; }
  .enc-reveal { margin-top: 8px; background: none; border: none; color: #00f0ff; cursor: pointer; font-family: inherit; }
  .hist-table { width: 100%; border-collapse: collapse; font-size: 14px; }
  .hist-table th, .hist-table td { padding: 10px; border-bottom: 1px solid rgba(255,255,255,.06); text-align: center; }
  .hist-table th { color: #00f0ff; font-weight: 700; }
  .enc-empty { text-align: center; color: #64748b; padding: 30px; }
  @media (max-width: 640px) { .enc-toolbar { grid-template-columns: 1fr; } }
</style>

<!-- ===== سجل النتائج ===== -->
<section id="historySection" class="glass-section" style="padding:24px;">
  <h2 style="color:#00f0ff;">سجل نتائجي</h2>
  <div style="overflow-x:auto;">
    <table class="hist-table">
      <thead>
        <tr><th>التاريخ</th><th>المستوى</th><th>النتيجة</th><th>النسبة</th><th>الرتبة</th><th>الشهادة</th></tr>
      </thead>
      <tbody id="historyBody"></tbody>
    </table>
  </div>
  <div id="historyEmpty" class="enc-empty" style="display:none;">لا توجد نتائج محفوظة بعد.</div>
  <button onclick="clearHistory()" style="margin-top:14px;background:none;border:1px solid #ef4444;color:#ef4444;border-radius:10px;padding:8px 16px;cursor:pointer;font-family:inherit;">مسح السجل</button>
</section>

<!-- ===== موسوعة الأسئلة ===== -->
<section id="encyclopediaSection" class="glass-section" style="padding:24px; margin-top:24px;">
  <h2 style="color:#00f0ff;">موسوعة الأسئلة</h2>
  <div class="enc-toolbar">
    <input type="search" id="encSearch" placeholder="ابحث في الأسئلة أو الشروحات..." oninput="renderEncyclopedia()">
    <select id="encLevel" onchange="renderEncyclopedia()">
      <option value="all">كل المستويات</option>
      <option value="easy">سهل</option>
      <option value="medium">متوسط</option>
      <option value="hard">صعب</option>
    </select>
    <select id="encType" onchange="renderEncyclopedia()">
      <option value="all">كل الأنواع</option>
      <option value="mcq">اختيار من متعدد</option>
      <option value="cipher">تشفير وفك</option>
    </select>
  </div>
  <p id="encCount" style="color:#94a3b8;font-size:14px;margin-bottom:12px;"></p>
  <div id="encList" class="enc-list"></div>
</section>

<script>
  const LEVEL_LABELS = { easy: 'سهل', medium: 'متوسط', hard: 'صعب' };
  const TYPE_LABELS  = { mcq: 'اختيار من متعدد', cipher: 'تشفير وفك' };

  // توحيد شكل السؤال مهما كانت صيغته في المصفوفات
  function normalizeQ(q, i) {
    return {
      id: q.id || ('Q' + (i + 1)),
      level: (q.level || '').toLowerCase(),
      category: q.category || '',
      type: q.type || (q.options ? 'mcq' : 'cipher'),
      question: q.q || q.question || '',
      answer: Array.isArray(q.answer) ? q.answer.join(' / ') : String(q.answer ?? ''),
      explanation: q.explanation || q.exp || ''
    };
  }

  function getAllNormalized() {
    const src = typeof ALL_QUESTIONS !== 'undefined' ? ALL_QUESTIONS : [];
    return src.map(normalizeQ);
  }

  // ===== السجل =====
  function renderHistory() {
    const rows = getSavedResults();
    const body = document.getElementById('historyBody');
    const empty = document.getElementById('historyEmpty');
    body.innerHTML = rows.map(r => {
      const date = new Date(r.date).toLocaleDateString('ar-EG');
      const rankColor = r.percent >= 70 ? '#f59e0b' : r.percent >= 45 ? '#00f0ff' : '#94a3b8';
      return `<tr>
        <td>${date}</td>
        <td>${escapeHtml(LEVEL_LABELS[r.level] || r.level || 'عام')}</td>
        <td>${r.score} / ${r.total}</td>
        <td>${r.percent}%</td>
        <td style="color:${rankColor};font-weight:700;">${r.rank}</td>
        <td style="font-family:monospace;font-size:12px;direction:ltr;">${escapeHtml(r.certId)}</td>
      </tr>`;
    }).join('');
    empty.style.display = rows.length ? 'none' : 'block';
  }

  function clearHistory() {
    if (!confirm('هل تريد مسح كل النتائج المحفوظة في هذا المتصفح؟')) return;
    localStorage.removeItem(RESULTS_STORAGE_KEY);
    renderHistory();
  }

  // ===== الموسوعة =====
  function renderEncyclopedia() {
    const term = document.getElementById('encSearch').value.trim().toLowerCase();
    const lvl = document.getElementById('encLevel').value;
    const typ = document.getElementById('encType').value;

    const filtered = getAllNormalized().filter(q => {
      if (lvl !== 'all' && q.level !== lvl) return false;
      if (typ !== 'all' && q.type !== typ) return false;
      if (term) {
        const hay = (q.question + ' ' + q.answer + ' ' + q.explanation + ' ' + q.category).toLowerCase();
        if (!hay.includes(term)) return false;
      }
      return true;
    });

    document.getElementById('encCount').textContent = `عدد النتائج: ${filtered.length}`;
    const list = document.getElementById('encList');

    if (!filtered.length) {
      list.innerHTML = '<div class="enc-empty">لا توجد أسئلة تطابق البحث.</div>';
      return;
    }

    list.innerHTML = filtered.map(q => `
      <div class="enc-item hidden-ans">
        <div class="enc-meta">
          <span class="enc-tag">${escapeHtml(LEVEL_LABELS[q.level] || q.level)}</span>
          <span class="enc-tag gold">${escapeHtml(q.category)}</span>
          <span class="enc-tag green">${escapeHtml(TYPE_LABELS[q.type] || q.type)}</span>
        </div>
        <div class="enc-q">${highlight(escapeHtml(q.question), term)}</div>
        <div class="enc-a"><strong>الإجابة:</strong> ${escapeHtml(q.answer)}</div>
        <div class="enc-x">${escapeHtml(q.explanation)}</div>
        <button class="enc-reveal" onclick="this.parentElement.classList.toggle('hidden-ans');this.textContent=this.parentElement.classList.contains('hidden-ans')?'إظهار الإجابة':'إخفاء الإجابة'">إظهار الإجابة</button>
      </div>`).join('');
  }

  function highlight(text, term) {
    if (!term) return text;
    const safe = term.replace(/[.*+?^${}()|[\]\\]/g, '\\$&');
    return text.replace(new RegExp(`(${safe})`, 'gi'), '<mark style="background:#f59e0b33;color:#f59e0b;border-radius:4px;">$1</mark>');
  }

  document.addEventListener('DOMContentLoaded', () => {
    renderHistory();
    renderEncyclopedia();
  });
</script>
<!-- ===== أنماط التنقل المتجاوب ===== -->
<style>
  .nav-wrap {
    position: sticky; top: 0; z-index: 1000; backdrop-filter: blur(16px);
    background: rgba(6,9,19,.82); border-bottom: 1px solid rgba(0,240,255,.15);
  }
  .nav-inner {
    max-width: 1200px; margin: 0 auto; padding: 14px 20px;
    display: flex; align-items: center; justify-content: space-between; gap: 16px;
  }
  .nav-brand { color: #00f0ff; font-weight: 800; font-size: 20px; text-decoration: none; text-shadow: 0 0 12px rgba(0,240,255,.5); }
  .nav-links { display: flex; gap: 6px; list-style: none; margin: 0; padding: 0; }
  .nav-links a {
    color: #cbd5e1; text-decoration: none; padding: 8px 14px; border-radius: 10px; font-size: 15px;
    transition: color .2s, background .2s;
  }
  .nav-links a:hover, .nav-links a.active { color: #00f0ff; background: rgba(0,240,255,.08); }
  .nav-toggle {
    display: none; background: none; border: 1px solid rgba(0,240,255,.4); color: #00f0ff;
    border-radius: 10px; padding: 6px 12px; font-size: 20px; cursor: pointer;
  }
  .nav-badge {
    font-size: 12px; padding: 4px 10px; border-radius: 999px;
    border: 1px solid #f59e0b; color: #f59e0b; white-space: nowrap;
  }

  @media (max-width: 860px) {
    .nav-toggle { display: inline-block; }
    .nav-links {
      position: absolute; top: 100%; right: 0; left: 0; flex-direction: column; gap: 4px;
      background: rgba(6,9,19,.97); padding: 12px 20px 18px; border-bottom: 1px solid rgba(0,240,255,.2);
      display: none;
    }
    .nav-links.open { display: flex; }
    .nav-links a { display: block; padding: 12px; }
    .nav-badge { display: none; }
  }
</style>

<!-- ===== شريط التنقل ===== -->
<header class="nav-wrap">
  <div class="nav-inner">
    <a href="#top" class="nav-brand">مِقياس السايبر</a>
    <span class="nav-badge">Dark Cyber Luxury</span>
    <button class="nav-toggle" id="navToggle" aria-label="القائمة" aria-expanded="false">☰</button>
    <ul class="nav-links" id="navLinks">
      <li><a href="#categories">الفئات</a></li>
      <li><a href="#quiz">الاختبار</a></li>
      <li><a href="#tools">الأدوات</a></li>
      <li><a href="#encyclopediaSection">الموسوعة</a></li>
      <li><a href="#historySection">سجلي</a></li>
    </ul>
  </div>
</header>

<script>
  // ===== التنقل المتجاوب =====
  (function initNav() {
    const toggle = document.getElementById('navToggle');
    const links = document.getElementById('navLinks');

    toggle.addEventListener('click', () => {
      const open = links.classList.toggle('open');
      toggle.setAttribute('aria-expanded', String(open));
    });

    // إغلاق القائمة بعد اختيار رابط
    links.querySelectorAll('a').forEach(a => a.addEventListener('click', () => {
      links.classList.remove('open');
      toggle.setAttribute('aria-expanded', 'false');
    }));

    // تمييز القسم الظاهر حالياً
    const sections = [...links.querySelectorAll('a')]
      .map(a => document.querySelector(a.getAttribute('href')))
      .filter(Boolean);
    const io = new IntersectionObserver(entries => {
      entries.forEach(e => {
        if (!e.isIntersecting) return;
        links.querySelectorAll('a').forEach(a =>
          a.classList.toggle('active', a.getAttribute('href') === '#' + e.target.id));
      });
    }, { rootMargin: '-40% 0px -55% 0px' });
    sections.forEach(s => io.observe(s));
  })();

  // ===== سكربت التحقق من البيانات =====
  // يعمل في وحدة التحكم (Console) ويطبع أي خلل في الأسئلة والفئات
  function validateQuestionBank() {
    const LEVELS = ['easy', 'medium', 'hard'];
    const CATEGORIES = {
      easy:   ['أمن الحسابات والهاتف', 'أساسيات كلمات المرور', 'كشف التصيّد', 'تشفير Base64', 'الإزاحة وعكس النص'],
      medium: ['الهندسة الاجتماعية', 'خصوصية المتصفح والشبكات الافتراضية', 'أمن المدفوعات', 'تشفير قيصر', 'الست عشري والثنائي'],
      hard:   ['أمن الشبكات', 'الثغرات الشائعة', 'التشفير المتقدم والمفاتيح', 'الاستجابة للحوادث', 'فك التشفير متعدد المراحل']
    };
    const problems = [];
    const counts = {};
    const bank = typeof ALL_QUESTIONS !== 'undefined' ? ALL_QUESTIONS : [];

    if (!bank.length) { console.error('ALL_QUESTIONS فارغة أو غير معرّفة'); return; }

    bank.forEach((raw, i) => {
      const q = typeof normalizeQ === 'function' ? normalizeQ(raw, i) : raw;
      const tag = q.id || ('#' + (i + 1));
      if (!LEVELS.includes(q.level)) problems.push(`${tag}: مستوى غير معروف "${q.level}"`);
      if (!(CATEGORIES[q.level] || []).includes(q.category)) problems.push(`${tag}: فئة غير مطابقة "${q.category}"`);
      if (!q.question) problems.push(`${tag}: نص السؤال فارغ`);
      if (!q.answer) problems.push(`${tag}: الإجابة فارغة`);
      if (!q.explanation) problems.push(`${tag}: الشرح فارغ`);
      if (q.type === 'mcq' && !Array.isArray(raw.options)) problems.push(`${tag}: سؤال الاختيار من متعدد بلا خيارات`);
      const key = q.level + '|' + q.category;
      counts[key] = (counts[key] || 0) + 1;
    });

    // كل فئة يجب أن تحتوي 10 أسئلة (5 اختيار + 5 فك تشفير في الغالب)
    LEVELS.forEach(l => CATEGORIES[l].forEach(c => {
      const n = counts[l + '|' + c] || 0;
      if (n !== 10) problems.push(`الفئة "${c}" (${l}) تحتوي ${n} سؤالاً بدلاً من 10`);
    }));

    console.log(`إجمالي الأسئلة: ${bank.length} (المتوقع 150)`);
    if (problems.length) {
      console.warn(`تم العثور على ${problems.length} مشكلة:`);
      problems.forEach(p => console.warn(' - ' + p));
    } else {
      console.log('✔ قاعدة البيانات سليمة');
    }
    return problems;
  }

  // شغّل التحقق تلقائياً عند التطوير فقط عبر إضافة ?debug إلى الرابط
  if (location.search.includes('debug')) {
    window.addEventListener('load', validateQuestionBank);
  }
</script>
<div id="quizScreen" class="quiz-screen" style="display:none;">
  <div class="quiz-card glass">
    <div class="quiz-top">
      <span id="qCounter">1 / 50</span>
      <span id="qCategory" class="cat-level lvl-easy"></span>
      <span id="qTimer" class="timer" style="display:none;">00:00</span>
    </div>
    <div class="progress"><span id="qProgress"></span></div>
    <h3 id="qText"></h3>
    <div id="qBody"></div>
    <div id="qFeedback" class="feedback" style="display:none;"></div>
    <div class="quiz-actions">
      <button id="qHint" class="btn-ghost" style="display:none;">تلميح</button>
      <button id="qNext" class="btn-main" disabled>التالي</button>
    </div>
  </div>
</div>

<div id="resultScreen" class="quiz-screen" style="display:none;">
  <div class="quiz-card glass" id="resultBox"></div>
</div>

