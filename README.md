<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>حِصن | حماية رقمية بسيطة للجميع</title>
  <meta name="description" content="أدوات مجانية للأمن السيبراني والخصوصية الرقمية، مع بنك أسئلة واختبار لمعرفة مستواك.">
  <script src="https://cdn.tailwindcss.com"></script>
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;900&display=swap" rel="stylesheet">
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: { cairo: ['Cairo', 'sans-serif'] },
          colors: {
            emerald: { DEFAULT: '#10B981' },
            slateDark: '#0F172A',
            amber: { DEFAULT: '#F59E0B' }
          }
        }
      }
    }
  </script>
  <style>
    body { font-family: 'Cairo', sans-serif; background: #0F172A; color: #e2e8f0; }
    .glass { background: rgba(30, 41, 59, 0.55); backdrop-filter: blur(12px); border: 1px solid rgba(255,255,255,0.08); }
    .gold-text { background: linear-gradient(90deg, #10B981, #F59E0B); -webkit-background-clip: text; background-clip: text; color: transparent; }
    .btn-gold { background: linear-gradient(90deg, #10B981, #059669); transition: transform .2s, box-shadow .2s; }
    .btn-gold:hover { transform: translateY(-2px); box-shadow: 0 10px 25px -5px rgba(16,185,129,.45); }
    .card-lift { transition: transform .25s, border-color .25s; }
    .card-lift:hover { transform: translateY(-6px); border-color: rgba(245,158,11,.5); }
    .hero-glow { background: radial-gradient(circle at 50% 0%, rgba(16,185,129,.25), transparent 60%); }
    details summary { cursor: pointer; list-style: none; }
    details summary::-webkit-details-marker { display: none; }
  </style>
</head>
<body class="antialiased">

<header class="sticky top-0 z-50 glass">
  <nav class="max-w-6xl mx-auto px-5 py-4 flex items-center justify-between">
    <a href="#home" class="text-2xl font-black gold-text">حِصن</a>
    <ul class="hidden md:flex gap-6 text-sm font-semibold">
      <li><a href="#home" class="hover:text-amber transition">الرئيسية</a></li>
      <li><a href="#tools" class="hover:text-amber transition">الأدوات</a></li>
      <li><a href="#bank" class="hover:text-amber transition">بنك الأسئلة</a></li>
      <li><a href="#quiz" class="hover:text-amber transition">اختبر مستواك</a></li>
      <li><a href="#recommended" class="hover:text-amber transition">الأدوات الموصى بها</a></li>
    </ul>
    <a href="#quiz" class="btn-gold text-white text-sm font-bold px-4 py-2 rounded-xl">ابدأ الاختبار</a>
  </nav>
</header>

<main>
  <section id="home" class="hero-glow py-24 px-5 text-center">
    <p class="text-emerald font-bold mb-3">حماية رقمية بسيطة للجميع</p>
    <h1 class="text-4xl md:text-6xl font-black leading-tight mb-6">
      احمِ حسابك وبياناتك<br><span class="gold-text">خطوة بخطوة</span>
    </h1>
    <p class="max-w-2xl mx-auto text-slate-300 mb-10 leading-relaxed">
      أدوات مجانية تعمل داخل متصفحك بالكامل، لا نرسل ولا نخزن أي بيانات تدخلها. تعلّم، واختبر معرفتك، وطبّق ما تتعلمه.
    </p>
    <div class="flex flex-wrap justify-center gap-4">
      <a href="#quiz" class="btn-gold text-white font-bold px-8 py-3 rounded-xl">اختبر مستواك</a>
      <a href="#tools" class="glass font-bold px-8 py-3 rounded-xl hover:border-amber transition">استكشف الأدوات</a>
    </div>
  </section>

  <section id="tools" class="max-w-6xl mx-auto px-5 py-16">
    <h2 class="text-3xl font-black text-center mb-2">الأدوات</h2>
    <p class="text-center text-slate-400 mb-10">كلها تعمل محلياً في متصفحك</p>
    <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-6">
      <a href="tools/password.html" class="glass card-lift rounded-2xl p-6">
        <div class="text-3xl mb-3">🔐</div>
        <h3 class="font-bold text-lg mb-2">فاحص كلمات المرور</h3>
        <p class="text-sm text-slate-400">قوة كلمة المرور ووقت كسرها التقديري، مع مولّد كلمات قوية.</p>
      </a>
      <a href="tools/link-checker.html" class="glass card-lift rounded-2xl p-6">
        <div class="text-3xl mb-3">🔗</div>
        <h3 class="font-bold text-lg mb-2">محلل الروابط</h3>
        <p class="text-sm text-slate-400">اكتشف علامات التصيد الاحتيالي قبل أن تضغط الرابط.</p>
      </a>
      <a href="tools/checklists.html" class="glass card-lift rounded-2xl p-6">
        <div class="text-3xl mb-3">✅</div>
        <h3 class="font-bold text-lg mb-2">قوائم الحماية</h3>
        <p class="text-sm text-slate-400">تحقق من حساباتك وهاتفك ومتجرك الإلكتروني خطوة خطوة.</p>
      </a>
      <a href="tools/recommended.html" class="glass card-lift rounded-2xl p-6">
        <div class="text-3xl mb-3">⭐</div>
        <h3 class="font-bold text-lg mb-2">أدوات موصى بها</h3>
        <p class="text-sm text-slate-400">برامج وخدمات مختارة لحماية أفضل، مع روابط إحالة.</p>
      </a>
    </div>
  </section>

  <section id="bank" class="max-w-4xl mx-auto px-5 py-16">
    <h2 class="text-3xl font-black text-center mb-2">بنك أسئلة الأمن السيبراني</h2>
    <p class="text-center text-slate-400 mb-8">اضغط على السؤال لعرض إجابته</p>
    <input id="bankSearch" type="search" placeholder="ابحث في الأسئلة..."
      class="w-full glass rounded-xl px-5 py-3 mb-6 outline-none focus:border-amber">
    <div id="bankList" class="space-y-3"></div>
  </section>

  <section id="quiz" class="max-w-3xl mx-auto px-5 py-16">
    <h2 class="text-3xl font-black text-center mb-2">اختبر مستواك</h2>
    <p class="text-center text-slate-400 mb-8">اختر المستوى وأجب عن الأسئلة، وفي النهاية ستعرف الأسئلة التي أخطأت فيها مع الشرح</p>

    <div class="flex justify-center gap-3 mb-8">
      <button data-level="easy" class="level-btn glass px-6 py-2 rounded-xl font-bold hover:border-amber">سهل</button>
      <button data-level="medium" class="level-btn glass px-6 py-2 rounded-xl font-bold hover:border-amber">متوسط</button>
      <button data-level="hard" class="level-btn glass px-6 py-2 rounded-xl font-bold hover:border-amber">صعب</button>
    </div>

    <div id="quizBox" class="glass rounded-2xl p-6 md:p-8 hidden">
      <div class="flex justify-between text-sm text-slate-400 mb-4">
        <span id="qCounter"></span>
        <span id="qScore"></span>
      </div>
      <div class="w-full h-2 bg-slate-700 rounded-full mb-6">
        <div id="qProgress" class="h-2 rounded-full bg-emerald transition-all" style="width:0%"></div>
      </div>
      <h3 id="qText" class="text-xl font-bold mb-6 leading-relaxed"></h3>
      <div id="qOptions" class="space-y-3"></div>
      <p id="qFeedback" class="mt-5 text-sm hidden"></p>
      <button id="nextBtn" class="btn-gold text-white font-bold px-6 py-3 rounded-xl mt-6 hidden">السؤال التالي</button>
    </div>

    <div id="resultBox" class="glass rounded-2xl p-6 md:p-8 hidden"></div>
  </section>

  <section id="recommended" class="max-w-6xl mx-auto px-5 py-16 text-center">
    <h2 class="text-3xl font-black mb-4">الأدوات الموصى بها</h2>
    <p class="text-slate-400 mb-6">قائمة مختارة من برامج وخدمات الحماية، قريباً مع روابط الإحالة.</p>
    <a href="tools/recommended.html" class="btn-gold text-white font-bold px-6 py-3 rounded-xl">عرض القائمة</a>
  </section>
</main>

<footer class="border-t border-white/10 py-8 text-center text-sm text-slate-500">
  <p>حِصن © 2026 | لا نجمع ولا نخزن بياناتك. الأدوات تعمل داخل متصفحك فقط.</p>
  <p class="mt-2">المعلومات للتثقيف العام، وليست بديلاً عن مختص أمن معلومات.</p>
</footer>

<script>
const bankData = [
  { cat: "كلمات المرور", q: "لماذا لا يُنصح بإعادة استخدام كلمة المرور نفسها؟", a: "لأنه إذا تسربت في موقع واحد، تصبح بقية حساباتك معرضة للاختراق عبر ما يُسمى هجوم إعادة التعبئة (Credential Stuffing)." },
  { cat: "كلمات المرور", q: "ما فائدة المصادقة الثنائية (2FA)؟", a: "تضيف طبقة ثانية بعد كلمة المرور، مثل رمز يصل إلى هاتفك، فيبقى الحساب محمياً حتى لو عُرفت كلمة المرور." },
  { cat: "التصيد", q: "ما أهم علامة على رسالة تصيد احتيالي؟", a: "الإلحاح المبالغ فيه مثل (سيُغلق حسابك خلال ساعة)، مع طلب معلومات حساسة أو روابط غير متوقعة." },
  { cat: "التصيد", q: "كيف تتحقق من رابط مشبوه قبل فتحه؟", a: "مرّر المؤشر فوقه لترى العنوان الحقيقي، وتأكد من اسم النطاق بدقة، وابحث عن الموقع الرسمي بنفسك بدل الضغط على الرابط." },
  { cat: "الخصوصية", q: "لماذا يجب تحديث الجهاز والتطبيقات بانتظام؟", a: "لأن التحديثات تسد الثغرات الأمنية التي يستغلها المهاجمون، وغالباً تكون التحديثات الأمنية مجانية." },
  { cat: "الخصوصية", q: "ما خطورة مشاركة الموقع الجغرافي مع كل التطبيقات؟", a: "قد تُجمع بياناتك وتُستخدم للتتبع أو الإعلانات، لذلك امنح الإذن فقط للتطبيقات التي تحتاجه فعلاً." },
  { cat: "التسوق", q: "كيف تعرف أن متجراً إلكترونياً موثوق؟", a: "تحقق من رابط HTTPS وبيانات التواصل الحقيقية، وتقييمات مستقلة، وتجنب الأسعار المبالغ فيها جداً." },
  { cat: "الشبكات", q: "لماذا تكون شبكات Wi-Fi العامة خطرة؟", a: "لأن أي شخص على نفس الشبكة قد يحاول اعتراض البيانات غير المشفرة، لذلك استخدم VPN أو تجنب إدخال بيانات حساسة." }
];

function renderBank(filter = "") {
  const list = document.getElementById("bankList");
  const f = filter.trim();
  const items = bankData.filter(x => !f || x.q.includes(f) || x.cat.includes(f));
  list.innerHTML = items.map(x => `
    <details class="glass rounded-xl p-5">
      <summary class="flex justify-between items-center gap-4 font-bold">
        <span>${x.q}</span>
        <span class="text-xs text-amber whitespace-nowrap">${x.cat}</span>
      </summary>
      <p class="mt-4 text-slate-300 leading-relaxed">${x.a}</p>
    </details>`).join("") || `<p class="text-center text-slate-500">لا توجد نتائج</p>`;
}
document.getElementById("bankSearch").addEventListener("input", e => renderBank(e.target.value));
renderBank();

const quizData = {
  easy: [
    { q: "ما أفضل طريقة لتخزين كلمات المرور؟", o: ["ملف نصي على سطح المكتب", "مدير كلمات مرور", "ورقة بجانب الجهاز", "كلمة واحدة لكل الحسابات"], a: 1, e: "مدير كلمات المرور يشفّر البيانات ويولّد كلمات قوية ويحفظها عنك." },
    { q: "أي كلمة مرور أقوى؟", o: ["123456", "password", "Tz#9mQ!4pL", "ahmad1990"], a: 2, e: "الكلمة الطويلة المختلطة من حروف وأرقام ورموز أصعب في الكسر بكثير." },
    { q: "ماذا تفعل إذا وصلك إشعار دخول غير معروف؟", o: ["أتجاهله", "أغيّر كلمة المرور وأفعّل المصادقة الثنائية", "أرد على الرسالة", "أشارك الرمز مع الدعم"], a: 1, e: "تغيير كلمة المرور وتفعيل 2FA يمنع المهاجم من الاستمرار." },
    { q: "ما فائدة تحديث نظام التشغيل؟", o: ["تغيير الشكل فقط", "سد الثغرات الأمنية", "زيادة سرعة الإنترنت", "حذف الملفات القديمة"], a: 1, e: "التحديثات الأمنية تسد ثغرات يستغلها المهاجمون." },
    { q: "ما الذي لا يجب أن تشاركه أبداً؟", o: ["اسم بلدك", "رمز التحقق المؤقت OTP", "لون سيارتك", "هوايتك المفضلة"], a: 1, e: "رمز التحقق لا تشاركه مع أي شخص، حتى لو قال إنه من الدعم الفني." },
    { q: "الرابط الذي يبدأ بـ https يعني:", o: ["الموقع مضمون 100%", "الاتصال مشفر بينك وبين الموقع", "الموقع رسمي", "لا يمكن اختراقه"], a: 1, e: "HTTPS يشفّر الاتصال، لكنه لا يضمن أن الموقع نفسه ليس احتيالياً." },
    { q: "ما أفضل ما تفعله عند استخدام Wi-Fi عام؟", o: ["إدخال بيانات البنك", "استخدام VPN وتجنب المعاملات الحساسة", "مشاركة الشبكة مع الآخرين", "تعطيل الجدار الناري"], a: 1, e: "الشبكات العامة قد تُعترض فيها البيانات، والـ VPN يشفّر حركتك." },
    { q: "ما الهدف من النسخ الاحتياطي؟", o: ["تسريع الجهاز", "استعادة بياناتك عند الفقد أو الفدية", "زيادة المساحة", "تغيير الملفات"], a: 1, e: "النسخ الاحتياطي ينقذك من فقد البيانات أو هجمات الفدية." },
    { q: "ما الإجراء الصحيح عند نسيان جهازك في مكان عام؟", o: ["لا شيء", "تغيير كلمات المرور وتسجيل الخروج من الحسابات عن بعد", "انتظار أن يعود", "نشر الخبر"], a: 1, e: "بسرعة سجّل الخروج عن بعد وغيّر كلمات المرور حتى لا يصل أحد لحساباتك." },
    { q: "أي تصرف يزيد أمان حسابك؟", o: ["استخدام نفس الكلمة في كل مكان", "تفعيل المصادقة الثنائية", "مشاركة كلمة المرور مع الأصدقاء", "حفظها في صورة عامة"], a: 1, e: "المصادقة الثنائية تضيف حماية حتى لو عُرفت كلمة المرور." }
  ],
  medium: [
    { q: "ما الفرق بين التشفير المتماثل وغير المتماثل؟", o: ["لا فرق", "المتماثل يستخدم مفتاحاً واحداً، وغير المتماثل زوج مفاتيح عام وخاص", "غير المتماثل أسرع دائماً", "المتماثل لا يُستخدم اليوم"], a: 1, e: "التشفير المتماثل سريع لكن يحتاج مشاركة المفتاح بأمان، أما غير المتماثل فيحل هذه المشكلة." },
    { q: "ما هو هجوم الرجل في المنتصف (MitM)؟", o: ["هجوم يعطّل الموقع", "اعتراض الاتصال بين طرفين دون علمهما", "تخمين كلمات المرور", "نسخ الملفات"], a: 1, e: "المهاجم يتوسط الاتصال ويقرأ أو يعدّل البيانات، لذلك يُنصح بالتحقق من الشهادات وتجنب الشبكات غير الموثوقة." },
    { q: "ما الغرض من ملح (Salt) عند تخزين كلمات المرور؟", o: ["تسريع التحقق", "جعل كل تجزئة (Hash) فريدة حتى لو تطابقت كلمات المرور", "تشفير الاتصال", "إخفاء اسم المستخدم"], a: 1, e: "الملح يمنع استخدام جداول التخمين المسبق (Rainbow Tables) ويجعل كسر كل كلمة مرور منفصلاً." },
    { q: "ما هو الهجوم الذي يستغل ثقة المستخدم بمكالمة تبدو من البنك؟", o: ["التصيد الصوتي (Vishing)", "حجب الخدمة", "حقن SQL", "برمجيات التجسس"], a: 0, e: "التصيد الصوتي يستخدم الهاتف لانتزاع معلومات أو رموز، والبنوك الحقيقية لا تطلب رمز التحقق أبداً." },
    { q: "ما أفضل إعداد لحماية صورك من التتبع عند رفعها على الإنترنت؟", o: ["نشرها بدقة عالية", "إزالة البيانات الوصفية (EXIF) التي تحتوي الموقع", "تغيير حجم الصورة فقط", "وضع علامة مائية"], a: 1, e: "صور الهاتف قد تحمل إحداثيات الموقع والوقت وطراز الجهاز، وإزالتها تقلل التتبع." }
  ],
  hard: [
    { q: "ما الذي يميز هجوم حقن SQL الناجح؟", o: ["إدخال مدخلات لم تُعالج فتغيّر استعلام قاعدة البيانات", "إرسال طلبات كثيرة لتعطيل الخادم", "سرقة شهادة SSL", "تعديل ملفات الجهاز"], a: 0, e: "الحل الدفاعي هو استخدام الاستعلامات المُعدّة (Prepared Statements) والتحقق من المدخلات." },
    { q: "ما معنى هجوم تجاوز المسار (Path Traversal)؟", o: ["الوصول لملفات خارج المجلد المسموح به عبر رموز مثل ../", "زيادة سرعة الخادم", "تشفير الروابط", "إعادة توجيه البريد"], a: 0, e: "الدفاع يكون بتنظيف أسماء الملفات والتحقق من المسار النهائي قبل فتحه." },
    { q: "ما الفرق الجوهري بين الثغرة الصفرية (Zero-day) وغيرها؟", o: ["لا يعرف المطوّر عنها ولا يوجد لها تحديث بعد", "تعني أن الجهاز جديد", "تعني أنها بلا تأثير", "تصيب فقط أنظمة قديمة"], a: 0, e: "لأنها غير معروفة للمطوّر، يصعب الدفاع المباشر، لذلك تُهم التقليل من الامتيازات وتقسيم الشبكة." },
    { q: "في مبدأ الامتياز الأقل (Least Privilege)، ما المقصود؟", o: ["منح المستخدم أعلى الصلاحيات دائماً", "منح كل حساب الحد الأدنى من الصلاحيات الضرورية للعمل", "تعطيل الصلاحيات", "مشاركة حساب المدير"], a: 1, e: "هذا المبدأ يقلل الضرر إذا تم اختراق حساب معين." },
    { q: "ما الهدف من تقنية Content Security Policy (CSP)؟", o: ["تسريع الصفحة", "تحديد المصادر المسموح بتحميل السكربتات منها، للتقليل من هجمات XSS", "تشفير قاعدة البيانات", "حماية كلمات المرور"], a: 1, e: "سياسة CSP تقلل خطر تنفيذ سكربت خبيث مزروع في الصفحة." }
  ]
};

let currentLevel = null, qIndex = 0, score = 0, wrong = [], answered = false;

document.querySelectorAll(".level-btn").forEach(btn => {
  btn.addEventListener("click", () => startQuiz(btn.dataset.level));
});

function startQuiz(level) {
  const qs = quizData[level];
  document.getElementById("resultBox").classList.add("hidden");
  currentLevel = level; qIndex = 0; score = 0; wrong = [];
  document.getElementById("quizBox").classList.remove("hidden");
  showQuestion();
}

function showQuestion() {
  const qs = quizData[currentLevel];
  const item = qs[qIndex];
  answered = false;
  document.getElementById("qCounter").textContent = `السؤال ${qIndex + 1} من ${qs.length}`;
  document.getElementById("qScore").textContent = `الصحيح: ${score}`;
  document.getElementById("qProgress").style.width = `${(qIndex / qs.length) * 100}%`;
  document.getElementById("qText").textContent = item.q;
  document.getElementById("qFeedback").classList.add("hidden");
  document.getElementById("nextBtn").classList.add("hidden");
  document.getElementById("qOptions").innerHTML = item.o.map((opt, i) =>
    `<button data-i="${i}" class="opt w-full text-right glass rounded-xl px-5 py-3 hover:border-amber transition">${opt}</button>`
  ).join("");
  document.querySelectorAll(".opt").forEach(b => b.addEventListener("click", () => pick(+b.dataset.i)));
}

function pick(i) {
  if (answered) return;
  answered = true;
  const item = quizData[currentLevel][qIndex];
  const btns = document.querySelectorAll(".opt");
  btns[item.a].classList.add("border-emerald", "bg-emerald/20");
  if (i === item.a) {
    score++;
  } else {
    btns[i].classList.add("border-red-500");
    wrong.push({ q: item.q, yours: item.o[i], correct: item.o[item.a], e: item.e });
  }
  const fb = document.getElementById("qFeedback");
  fb.classList.remove("hidden");
  fb.innerHTML = i === item.a
    ? `<span class="text-emerald font-bold">إجابة صحيحة.</span> ${item.e}`
    : `<span class="text-red-400 font-bold">إجابة خاطئة.</span> ${item.e}`;
  document.getElementById("nextBtn").classList.remove("hidden");
  document.getElementById("qScore").textContent = `الصحيح: ${score}`;
}

document.getElementById("nextBtn").addEventListener("click", () => {
  qIndex++;
  if (qIndex < quizData[currentLevel].length) showQuestion();
  else showResult();
});

function showResult() {
  const total = quizData[currentLevel].length;
  const pct = Math.round((score / total) * 100);
  const label = pct >= 80 ? "متقدم" : pct >= 50 ? "متوسط" : "مبتدئ";
  const levelName = { easy: "السهل", medium: "المتوسط", hard: "الصعب" }[currentLevel];
  document.getElementById("quizBox").classList.add("hidden");
  document.getElementById("qProgress").style.width = "100%";
  const r = document.getElementById("resultBox");
  r.classList.remove("hidden");
  r.innerHTML = `
    <div class="text-center mb-6">
      <p class="text-slate-400 mb-2">نتيجتك في مستوى ${levelName}</p>
      <p class="text-5xl font-black gold-text">${score} / ${total}</p>
      <p class="mt-3 text-lg font-bold">مستواك: <span class="text-amber">${label}</span></p>
    </div>
    ${wrong.length ? `
      <h4 class="font-bold text-lg mb-4 border-t border-white/10 pt-6">الأسئلة التي أخطأت فيها</h4>
      <div class="space-y-4">
        ${wrong.map(w => `
          <div class="bg-slate-800/60 rounded-xl p-4">
            <p class="font-bold mb-2">${w.q}</p>
            <p class="text-sm text-red-400">إجابتك: ${w.yours}</p>
            <p class="text-sm text-emerald">الإجابة الصحيحة: ${w.correct}</p>
            <p class="text-sm text-slate-300 mt-2">${w.e}</p>
          </div>`).join("")}
      </div>` : `<p class="text-center text-emerald font-bold">أحسنت، لم تخطئ في أي سؤال!</p>`}
    <div class="text-center mt-8">
      <button onclick="startQuiz(currentLevel)" class="btn-gold text-white font-bold px-6 py-3 rounded-xl">أعد الاختبار</button>
    </div>`;
}
</script>
</body>
</html>

