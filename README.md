<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>حِصن | حماية رقمية بسيطة للجميع</title>
  <meta name="description" content="أدوات أمنية مجانية تعمل داخل متصفحك: فاحص ومولّد كلمات المرور وغيرها، بدون إرسال بياناتك لأي خادم.">
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;800&display=swap" rel="stylesheet">
  <style>
    body { font-family: 'Cairo', sans-serif; }
    .bar { transition: width .4s ease, background-color .4s ease; }
  </style>
</head>
<body class="bg-slate-950 text-slate-100 min-h-screen">

  <!-- الترويسة -->
  <header class="border-b border-slate-800">
    <nav class="max-w-5xl mx-auto flex items-center justify-between p-4">
      <a href="#" class="text-2xl font-extrabold text-emerald-400">حِصن 🛡️</a>
      <ul class="hidden md:flex gap-6 text-sm text-slate-300">
        <li><a href="#password" class="hover:text-emerald-400">كلمات المرور</a></li>
        <li><a href="#tools" class="hover:text-emerald-400">الأدوات</a></li>
        <li><a href="#privacy" class="hover:text-emerald-400">الخصوصية</a></li>
      </ul>
    </nav>
  </header>

  <main class="max-w-5xl mx-auto px-4">

    <!-- القسم التعريفي -->
    <section class="text-center py-16">
      <h1 class="text-3xl md:text-5xl font-extrabold leading-tight">
        حماية رقمية بسيطة <span class="text-emerald-400">للجميع</span>
      </h1>
      <p class="mt-4 text-slate-400 max-w-2xl mx-auto">
        أدوات أمنية مجانية تساعدك على حماية حساباتك وبياناتك، بلغة واضحة وبدون تعقيد تقني.
      </p>
      <a href="#password" class="inline-block mt-8 bg-emerald-500 hover:bg-emerald-400 text-slate-950 font-bold px-6 py-3 rounded-xl">
        ابدأ بفحص كلمة مرورك
      </a>
    </section>

    <!-- فاحص ومولّد كلمات المرور -->
    <section id="password" class="bg-slate-900 border border-slate-800 rounded-2xl p-6 md:p-8 mb-12">
      <h2 class="text-2xl font-bold mb-2">🔐 فاحص كلمات المرور</h2>
      <p class="text-slate-400 text-sm mb-6">
        اكتب كلمة المرور لمعرفة قوتها. لا يتم إرسالها لأي مكان، وتبقى داخل متصفحك فقط.
      </p>

      <div class="relative">
        <input id="pwd" type="password" autocomplete="off" placeholder="اكتب كلمة المرور هنا"
          class="w-full bg-slate-950 border border-slate-700 rounded-xl px-4 py-3 pl-20 focus:outline-none focus:border-emerald-500 text-lg">
        <button id="toggle" type="button"
          class="absolute left-2 top-1/2 -translate-y-1/2 text-sm bg-slate-800 hover:bg-slate-700 px-3 py-1.5 rounded-lg">
          إظهار
        </button>
      </div>

      <!-- شريط القوة -->
      <div class="mt-5">
        <div class="flex justify-between text-sm mb-2">
          <span>مستوى القوة:</span>
          <span id="level" class="font-bold">—</span>
        </div>
        <div class="h-3 bg-slate-800 rounded-full overflow-hidden">
          <div id="bar" class="bar h-full w-0 bg-red-500"></div>
        </div>
      </div>

      <!-- النتائج -->
      <div class="grid md:grid-cols-2 gap-4 mt-6">
        <div class="bg-slate-950 border border-slate-800 rounded-xl p-4">
          <p class="text-slate-400 text-sm">التقدير: وقت كسرها بتخمين عشوائي</p>
          <p id="crack" class="text-xl font-bold text-amber-400 mt-1">—</p>
          <p class="text-xs text-slate-500 mt-2">
            تقدير تقريبي يفترض مهاجماً يجرب 10 مليار تخمين في الثانية، وهي سرعة كبيرة تُستخدم في كسر كلمات المرور المسربة.
          </p>
        </div>
        <div class="bg-slate-950 border border-slate-800 rounded-xl p-4">
          <p class="text-slate-400 text-sm mb-2">معايير كلمة مرور قوية:</p>
          <ul id="checks" class="text-sm space-y-1"></ul>
        </div>
      </div>
      <p id="warn" class="hidden mt-4 text-amber-400 text-sm"></p>

      <!-- المولّد -->
      <div class="mt-10 pt-8 border-t border-slate-800">
        <h3 class="text-xl font-bold mb-4">⚡ مولّد كلمات مرور قوية</h3>

        <label class="block text-sm mb-2">
          الطول: <span id="lenLabel" class="font-bold text-emerald-400">20</span> حرفاً
        </label>
        <input id="len" type="range" min="8" max="64" value="20" class="w-full accent-emerald-500 mb-4">

        <div class="grid grid-cols-2 md:grid-cols-4 gap-3 text-sm mb-5">
          <label class="flex items-center gap-2"><input type="checkbox" id="useUpper" checked class="accent-emerald-500"> أحرف كبيرة</label>
          <label class="flex items-center gap-2"><input type="checkbox" id="useLower" checked class="accent-emerald-500"> أحرف صغيرة</label>
          <label class="flex items-center gap-2"><input type="checkbox" id="useDigits" checked class="accent-emerald-500"> أرقام</label>
          <label class="flex items-center gap-2"><input type="checkbox" id="useSymbols" checked class="accent-emerald-500"> رموز</label>
        </div>

        <div class="flex flex-col md:flex-row gap-3">
          <input id="output" readonly
            class="flex-1 bg-slate-950 border border-slate-700 rounded-xl px-4 py-3 font-mono text-emerald-300 text-lg" placeholder="اضغط توليد">
          <button id="gen" class="bg-emerald-500 hover:bg-emerald-400 text-slate-950 font-bold px-5 py-3 rounded-xl">توليد</button>
          <button id="copy" class="bg-slate-800 hover:bg-slate-700 px-5 py-3 rounded-xl">نسخ</button>
        </div>
        <p id="copyMsg" class="text-emerald-400 text-sm mt-2 h-5"></p>
      </div>
    </section>

    <!-- الأدوات القادمة -->
    <section id="tools" class="mb-12">
      <h2 class="text-2xl font-bold mb-6">أدوات أخرى</h2>
      <div class="grid md:grid-cols-3 gap-4">
        <div class="bg-slate-900 border border-slate-800 rounded-2xl p-5">
          <h3 class="font-bold mb-2">🔗 فاحص الروابط المشبوهة</h3>
          <p class="text-slate-400 text-sm">قريباً: تحقق من أي رابط قبل فتحه.</p>
        </div>
        <div class="bg-slate-900 border border-slate-800 rounded-2xl p-5">
          <h3 class="font-bold mb-2">✅ قوائم التحقق الأمنية</h3>
          <p class="text-slate-400 text-sm">قريباً: خطوات تأمين الحسابات والهاتف والمتجر.</p>
        </div>
        <div class="bg-slate-900 border border-slate-800 rounded-2xl p-5">
          <h3 class="font-bold mb-2">🧰 الأدوات الموصى بها</h3>
          <p class="text-slate-400 text-sm">قريباً: مقارنة برامج الحماية ومديري كلمات المرور.</p>
        </div>
      </div>
    </section>
  </main>

  <footer id="privacy" class="border-t border-slate-800 text-center text-slate-500 text-sm p-6">
    كل الأدوات تعمل داخل متصفحك. لا نرسل ولا نخزن كلمات مرورك أو بياناتك على أي خادم.
  </footer>

<script>
  /* ========= أدوات مساعدة ========= */
  const COMMON = ['123456','password','qwerty','111111','abc123','admin','letmein','123123','iloveyou','password1'];

  // اختيار رقم عشوائي آمن بدون انحياز
  function randInt(n) {
    const limit = Math.floor(0x100000000 / n) * n;
    const buf = new Uint32Array(1);
    let r;
    do { crypto.getRandomValues(buf); r = buf[0]; } while (r >= limit);
    return r % n;
  }

  // تنسيق الوقت بالعربية
  function formatTime(sec) {
    if (!isFinite(sec) || sec > 3e16) return 'أكثر من مليار سنة';
    if (sec < 1) return 'أقل من ثانية';
    if (sec < 60) return Math.round(sec) + ' ثانية';
    if (sec < 3600) return Math.round(sec / 60) + ' دقيقة';
    if (sec < 86400) return Math.round(sec / 3600) + ' ساعة';
    if (sec < 31536000) return Math.round(sec / 86400) + ' يوم';
    const years = sec / 31536000;
    if (years < 1e9) return Math.round(years).toLocaleString('ar') + ' سنة';
    return 'أكثر من مليار سنة';
  }

  /* ========= تحليل كلمة المرور ========= */
  const pwd = document.getElementById('pwd');

  function analyze(pw) {
    const checks = [
      { ok: pw.length >= 12, text: 'طولها 12 حرفاً على الأقل' },
      { ok: /[a-z]/.test(pw), text: 'تحتوي على حروف صغيرة' },
      { ok: /[A-Z]/.test(pw), text: 'تحتوي على حروف كبيرة' },
      { ok: /\d/.test(pw), text: 'تحتوي على أرقام' },
      { ok: /[^A-Za-z0-9]/.test(pw), text: 'تحتوي على رموز' }
    ];

    // حجم مجموعة الأحرف المستخدمة
    let poolSize = 0;
    if (/[a-z]/.test(pw)) poolSize += 26;
    if (/[A-Z]/.test(pw)) poolSize += 26;
    if (/\d/.test(pw))    poolSize += 10;
    if (/[^A-Za-z0-9]/.test(pw)) poolSize += 32;

    let entropy = pw.length && poolSize ? pw.length * Math.log2(poolSize) : 0;

    // عقوبة الأنماط الشائعة والتكرار
    const isCommon = COMMON.includes(pw.toLowerCase());
    const hasRepeat = /(.)\1{2,}/.test(pw);
    const hasSeq = /(012|123|234|345|456|567|678|789|abc|bcd|cde|qwe|asd)/i.test(pw);
    if (hasRepeat || hasSeq) entropy *= 0.7;

    // 10 مليار تخمين في الثانية
    const seconds = isCommon ? 0 : Math.pow(2, entropy - 1) / 1e10;

    let level, color;
    if (!pw)                 { level = '—';          color = 'bg-slate-700'; }
    else if (isCommon)       { level = 'ضعيفة جداً'; color = 'bg-red-600'; }
    else if (entropy < 28)   { level = 'ضعيفة جداً'; color = 'bg-red-500'; }
    else if (entropy < 36)   { level = 'ضعيفة';      color = 'bg-orange-500'; }
    else if (entropy < 60)   { level = 'متوسطة';     color = 'bg-yellow-400'; }
    else if (entropy < 80)   { level = 'قوية';       color = 'bg-emerald-400'; }
    else                     { level = 'قوية جداً';  color = 'bg-emerald-600'; }

    const width = pw ? Math.min(entropy, 100) : 0;
    return { checks, level, color, width, seconds, isCommon, hasRepeat, hasSeq };
  }

  function renderAnalysis() {
    const pw = pwd.value;
    const r = analyze(pw);

    document.getElementById('level').textContent = r.level;
    const bar = document.getElementById('bar');
    bar.style.width = r.width + '%';
    bar.className = 'bar h-full ' + r.color;

    document.getElementById('crack').textContent = pw ? formatTime(r.seconds) : '—';

    document.getElementById('checks').innerHTML = r.checks.map(c =>
      `<li class="${c.ok ? 'text-emerald-400' : 'text-slate-500'}">${c.ok ? '✔' : '✖'} ${c.text}</li>`
    ).join('');

    const warn = document.getElementById('warn');
    let msg = '';
    if (r.isCommon) msg = '⚠️ هذه كلمة مرور شائعة جداً، ويجربها المهاجمون في المحاولة الأولى. غيّرها فوراً.';
    else if (r.hasRepeat || r.hasSeq) msg = '⚠️ تحتوي على تكرار أو تسلسل متوقع (مثل 111 أو 123)، وهذا يُضعفها.';
    warn.textContent = msg;
    warn.classList.toggle('hidden', !msg);
  }

  pwd.addEventListener('input', renderAnalysis);

  document.getElementById('toggle').addEventListener('click', e => {
    const show = pwd.type === 'password';
    pwd.type = show ? 'text' : 'password';
    e.target.textContent = show ? 'إخفاء' : 'إظهار';
  });

  /* ========= مولّد كلمات المرور ========= */
  const SETS = {
    upper: 'ABCDEFGHIJKLMNOPQRSTUVWXYZ',
    lower: 'abcdefghijklmnopqrstuvwxyz',
    digits: '0123456789',
    symbols: '!@#$%^&*()-_=+[]{};:,.?'
  };

  function generate() {
    const len = +document.getElementById('len').value;
    const picked = [];
    if (document.getElementById('useUpper').checked)   picked.push(SETS.upper);
    if (document.getElementById('useLower').checked)   picked.push(SETS.lower);
    if (document.getElementById('useDigits').checked)  picked.push(SETS.digits);
    if (document.getElementById('useSymbols').checked) picked.push(SETS.symbols);
    if (!picked.length) picked.push(SETS.lower, SETS.digits); // احتياط

    const all = picked.join('');
    const out = [];

    // ضمان وجود حرف من كل مجموعة مختارة
    picked.forEach(set => out.push(set[randInt(set.length)]));
    // ملء باقي الطول
    while (out.length < len) out.push(all[randInt(all.length)]);

    // خلط Fisher-Yates
    for (let i = out.length - 1; i > 0; i--) {
      const j = randInt(i + 1);
      [out[i], out[j]] = [out[j], out[i]];
    }
    return out.join('');
  }

  const lenInput = document.getElementById('len');
  const output = document.getElementById('output');

  lenInput.addEventListener('input', () => {
    document.getElementById('lenLabel').textContent = lenInput.value;
  });

  document.getElementById('gen').addEventListener('click', () => {
    output.value = generate();
    document.getElementById('copyMsg').textContent = '';
  });

  // نسخ مع احتياط للمتصفحات القديمة
  document.getElementById('copy').addEventListener('click', async () => {
    if (!output.value) return;
    const msg = document.getElementById('copyMsg');
    try {
      await navigator.clipboard.writeText(output.value);
      msg.textContent = '✔ تم النسخ إلى الحافظة';
    } catch {
      output.select();
      document.execCommand('copy');
      msg.textContent = '✔ تم النسخ';
    }
    setTimeout(() => msg.textContent = '', 2500);
  });

  // توليد أولي تلقائي عند فتح الصفحة
  output.value = generate();
</script>
</body>
</html>
