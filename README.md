<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>قيّم مستواك في الأمن السيبراني</title>
<style>
  * { box-sizing: border-box; margin: 0; font-family: Tahoma, Arial, sans-serif; }
  body {
    color: #e6edf3; min-height: 100vh;
    background: linear-gradient(-45deg, #05080d, #0b1020, #071a1a, #120a1f);
    background-size: 400% 400%;
    animation: bgShift 16s ease infinite;
  }
  @keyframes bgShift { 0% { background-position: 0% 50%; } 50% { background-position: 100% 50%; } 100% { background-position: 0% 50%; } }
  @keyframes hueShift { 0% { filter: hue-rotate(0deg); } 100% { filter: hue-rotate(360deg); } }
  @keyframes gradMove { 0% { background-position: 0% 50%; } 100% { background-position: 200% 50%; } }
  @keyframes pulse { 0%,100% { box-shadow: 0 0 30px rgba(20,184,166,.5); } 50% { box-shadow: 0 0 60px rgba(88,166,255,.7); } }

  nav { display: flex; justify-content: space-between; align-items: center; padding: 10px 14px; border-bottom: 1px solid rgba(88,214,255,.15); font-size: 12px; color: #8b949e; backdrop-filter: blur(6px); }
  nav .brand { color: #58d6ff; font-weight: bold; }
  nav .links span { margin-left: 12px; cursor: pointer; }
  nav .links span:hover { color: #58d6ff; }

  .hero { text-align: center; padding: 40px 20px 20px; }
  .badge { display: inline-block; border: 1px solid #14535e; color: #58d6ff; padding: 5px 12px; border-radius: 16px; font-size: 11px; background: rgba(7,23,28,.8); }
  .hero h1 {
    font-size: 26px; line-height: 1.7; margin: 20px auto 10px; max-width: 330px;
    background: linear-gradient(90deg, #ffd27a, #ff8a5b, #f5c542, #ffd27a);
    background-size: 300% 100%; -webkit-background-clip: text; background-clip: text; color: transparent;
    animation: gradMove 6s linear infinite;
  }
  .hero p { color: #8b949e; font-size: 13px; line-height: 1.8; max-width: 300px; margin: 0 auto 22px; }
  .btn-main {
    background: linear-gradient(90deg, #14b8a6, #0ea5b7, #58a6ff, #14b8a6); background-size: 300% 100%;
    animation: gradMove 5s linear infinite; color: #03121a; border: none; padding: 11px 22px; border-radius: 8px; font-weight: bold; cursor: pointer; font-size: 14px;
  }

  .shield-wrap { display: flex; justify-content: center; margin: 30px 0 20px; }
  .shield {
    width: 110px; height: 110px; border-radius: 50%; display: flex; align-items: center; justify-content: center;
    background: radial-gradient(circle, #0c2a33, #05080d 70%); border: 1px solid #14535e;
    animation: pulse 4s ease-in-out infinite, hueShift 10s linear infinite;
  }

  .section { padding: 20px 16px 50px; max-width: 460px; margin: auto; }
  .section h2 { text-align: center; color: #58d6ff; font-size: 17px; margin-bottom: 6px; }
  .section .sub { text-align: center; color: #8b949e; font-size: 12px; margin-bottom: 18px; }
  .cards { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }
  .card {
    position: relative; background: #0b1118; border-radius: 12px; padding: 14px; border: 1px solid transparent;
    background-image: linear-gradient(#0b1118, #0b1118), linear-gradient(90deg, #14b8a6, #58a6ff, #a371f7, #f85149, #14b8a6);
    background-origin: border-box; background-clip: padding-box, border-box; background-size: 100% 100%, 300% 100%;
    animation: gradMove 8s linear infinite;
  }
  .card-head { display: flex; align-items: center; gap: 8px; font-weight: bold; font-size: 14px; margin-bottom: 8px; }
  .dot { width: 10px; height: 10px; border-radius: 50%; animation: hueShift 6s linear infinite; }
  .count { font-size: 12px; color: #8b949e; margin-bottom: 4px; }
  .count b { color: #58d6ff; }
  .tag {
    display: block; width: 100%; margin-top: 10px; padding: 9px; border-radius: 8px; color: #fff; font-size: 12px; font-weight: bold;
    cursor: pointer; border: none; background: linear-gradient(90deg, #3b5bdb, #7c3aed, #3b5bdb); background-size: 200% 100%; animation: gradMove 4s linear infinite;
  }

  .quiz { max-width: 420px; margin: 24px auto; padding: 0 16px 40px; }
  .quiz-card { background: rgba(11,17,24,.95); border: 1px solid #1c2c38; border-radius: 12px; padding: 20px; }
  .meta { display: flex; justify-content: space-between; font-size: 12px; color: #8b949e; }
  .progress { height: 5px; background: #13202b; border-radius: 4px; overflow: hidden; margin: 10px 0 14px; }
  .bar { height: 100%; background: linear-gradient(90deg, #14b8a6, #58d6ff, #a371f7); width: 0%; transition: width .3s; }
  .question { font-size: 14px; line-height: 1.7; margin: 12px 0; white-space: pre-wrap; direction: ltr; text-align: left; background: #05080d; padding: 12px; border-radius: 8px; border: 1px solid #1c2c38; word-break: break-all; }
  .options button { display: block; width: 100%; margin-bottom: 8px; background: #0f1a24; color: #e6edf3; border: 1px solid #1c2c38; border-radius: 8px; padding: 10px; text-align: right; cursor: pointer; font-size: 13px; }
  .options button:hover:not(:disabled) { border-color: #14b8a6; }
  .options button.correct { background: #0f3d2e; border-color: #3fb950; }
  .options button.wrong { background: #3d1517; border-color: #f85149; }
  input[type=text] { width: 100%; padding: 10px; font-size: 14px; background: #05080d; color: #e6edf3; border: 1px solid #1c2c38; border-radius: 8px; direction: ltr; }
  .btn-next { width: 100%; margin-top: 12px; background: linear-gradient(90deg, #14b8a6, #58a6ff, #14b8a6); background-size: 200% 100%; animation: gradMove 4s linear infinite; color: #03121a; border: none; padding: 10px; border-radius: 8px; font-weight: bold; cursor: pointer; }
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
    <span onclick="showHome()">الرئيسية</span>
    <span onclick="showHome('test')">اختبار المعرفة</span>
  </div>
</nav>

<div id="app"></div>

<script>
/* ================= بنك المفاهيم: 25 مفهوماً لكل مستوى ================= */
const FACTS = {
  easy: [
    ["Phishing", "محاولة خداع المستخدم لكشف بياناته عبر رسائل أو مواقع مزيفة"],
    ["Firewall", "نظام يصفّي حركة المرور وفق قواعد أمنية محددة"],
    ["Ransomware", "برمجية تشفر الملفات وتطلب فدية لفكها"],
    ["Spyware", "برمجية تتجسس على المستخدم وتجمع معلوماته خفية"],
    ["Virus", "برمجية تلحق نفسها بملفات أخرى وتنتشر عند تشغيلها"],
    ["Worm", "برمجية تنتشر بين الأجهزة دون الحاجة إلى ملف مضيف"],
    ["Trojan", "برمجية تتخفى في شكل برنامج مفيد"],
    ["Two-Factor Authentication", "التحقق بعاملين مختلفين، مثل كلمة المرور ورمز يصل إلى الهاتف"],
    ["VPN", "شبكة افتراضية تشفّر الاتصال وتخفي عنوان IP الحقيقي"],
    ["Backup", "نسخة احتياطية من البيانات لاستعادتها عند الفقد"],
    ["Password Manager", "أداة تخزن كلمات المرور بشكل مشفر"],
    ["Social Engineering", "التلاعب بالبشر لا بالتقنية للحصول على معلومات"],
    ["Antivirus", "برنامج يكشف البرمجيات الخبيثة ويزيلها"],
    ["Software Update", "تحديث يسد الثغرات المعروفة في البرنامج"],
    ["HTTPS", "نسخة آمنة من HTTP تستخدم التشفير لحماية البيانات"],
    ["Spam", "رسائل غير مرغوب فيها ترسل بكميات كبيرة"],
    ["Botnet", "شبكة أجهزة مصابة يتحكم بها المهاجم عن بُعد"],
    ["Keylogger", "برمجية تسجل ضغطات المفاتيح على الجهاز"],
    ["Adware", "برمجية تعرض إعلانات مزعجة دون موافقة المستخدم"],
    ["Vulnerability", "ضعف في النظام أو البرنامج يمكن استغلاله"],
    ["Exploit", "كود يستغل ثغرة معينة للوصول إلى النظام"],
    ["Encryption", "تحويل البيانات إلى شكل غير مقروء باستخدام مفتاح"],
    ["Hashing", "تحويل البيانات إلى قيمة ثابتة الطول لا يمكن عكسها"],
    ["Public Wi-Fi", "الشبكات العامة قد تسمح باعتراض البيانات إن لم تكن مشفرة"],
    ["Bluetooth Pairing", "ربط جهازين لاسلكياً، ويجب تعطيله عند عدم الحاجة إليه"],
  ],
  medium: [
    ["SQL Injection", "حقن أوامر SQL في مدخلات التطبيق للتلاعب بقاعدة البيانات"],
    ["XSS", "حقن كود نصي في صفحة ويب ينفذ في متصفح المستخدم الآخر"],
    ["CSRF", "إجبار متصفح المستخدم المسجل على تنفيذ طلب لم يقصده"],
    ["DDoS", "إغراق الخادم بطلبات كثيرة من مصادر متعددة لتعطيله"],
    ["Brute Force", "تجربة كل الاحتمالات الممكنة لكلمة المرور حتى تنجح"],
    ["Dictionary Attack", "تجربة قائمة كلمات مرور شائعة بدلاً من كل الاحتمالات"],
    ["Man-in-the-Middle", "اعتراض الاتصال بين طرفين وقراءة أو تعديل الرسائل"],
    ["Rainbow Table", "جدول مُعد مسبقاً يربط الهاشات بكلمات المرور الأصلية"],
    ["Salt", "قيمة عشوائية تضاف لكلمة المرور قبل الهاش لمنع الجداول المسبقة"],
    ["Symmetric Encryption", "تشفير يستخدم مفتاحاً واحداً للتشفير وفك التشفير"],
    ["Asymmetric Encryption", "تشفير يستخدم مفتاحاً عاماً وآخر خاصاً"],
    ["Digital Signature", "توقيع رقمي يثبت هوية المرسل وسلامة الرسالة"],
    ["Certificate Authority", "جهة موثوقة تصدر شهادات تثبت هوية المواقع"],
    ["Zero-day", "ثغرة غير معروفة للمطور ولم يصدر لها إصلاح بعد"],
    ["Privilege Escalation", "رفع صلاحيات الحساب من مستوى منخفض إلى مستوى أعلى"],
    ["Lateral Movement", "انتقال المهاجم بين أجهزة الشبكة بعد اختراق الأولى"],
    ["Port Scanning", "فحص المنافذ المفتوحة على الجهاز لمعرفة الخدمات النشطة"],
    ["SIEM", "نظام يجمع السجلات ويحللها لرصد التهديدات"],
    ["IDS", "نظام يراقب الشبكة ويُنبه عند اكتشاف نشاط مشبوه"],
    ["IPS", "نظام يراقب الشبكة ويحجب النشاط المشبوه تلقائياً"],
    ["DMZ", "منطقة شبكية وسيطة تحمي الشبكة الداخلية من الإنترنت"],
    ["Sandboxing", "تشغيل الملف في بيئة معزولة لمراقبة سلوكه قبل السماح به"],
    ["Honeypot", "نظام وهمي مصمم لجذب المهاجمين ومراقبتهم"],
    ["Penetration Testing", "اختبار مصرح به لمحاكاة هجوم حقيقي وكشف الثغرات"],
    ["Vulnerability Scanner", "أداة تفحص الأنظمة بحثاً عن ثغرات معروفة"],
    ["Patch Management", "عملية منظمة لتطبيق التحديثات الأمنية على الأنظمة"],
  ],
  hard: [
    ["Authentication", "التحقق من هوية المستخدم أو الجهاز"],
    ["Authorization", "تحديد الصلاحيات التي يُسمح للمستخدم بها بعد التحقق من هويته"],
    ["Least Privilege", "منح المستخدم الحد الأدنى من الصلاحيات اللازمة لعمله فقط"],
    ["Race Condition", "خلل يحدث عندما يستغل المهاجم الفارق الزمني بين التحقق والتنفيذ"],
    ["Buffer Overflow", "كتابة بيانات تتجاوز حجم الذاكرة المخصص فتتلف مناطق مجاورة"],
    ["Path Traversal", "الوصول إلى ملفات خارج المجلد المسموح عبر رموز مثل ../"],
    ["Command Injection", "تنفيذ أوامر نظام عبر مدخلات لم تُعقم بشكل صحيح"],
    ["Hash Collision", "حالة يُنتج فيها مدخلان مختلفان القيمة نفسها من الهاش"],
    ["HMAC", "رمز تحقق من السلامة يُنشأ بهاش مع مفتاح سري"],
    ["Replay Attack", "إعادة إرسال رسالة سابقة صحيحة لتنفيذ الإجراء مرة أخرى"],
    ["Nonce", "قيمة تُستخدم مرة واحدة لمنع إعادة الاستخدام في البروتوكولات"],
    ["Forward Secrecy", "خاصية تحمي الجلسات السابقة حتى لو سُرّب المفتاح الدائم لاحقاً"],
    ["Diffie-Hellman", "بروتوكول يتيح لطرفين الاتفاق على مفتاح مشترك عبر قناة غير آمنة"],
    ["PBKDF2", "دالة تُطيل حساب كلمة المرور لصعوبة تخمينها"],
    ["Side-Channel Attack", "استنتاج المفتاح من معلومات جانبية مثل زمن التنفيذ أو استهلاك الطاقة"],
    ["Supply Chain Attack", "اختراق مورد برمجيات لإدخال كود خبيث إلى منتجاته"],
    ["Typosquatting", "تسجيل نطاق يشبه اسم موقع معروف بخطأ إملائي لخداع الزوار"],
    ["Clickjacking", "إخفاء زر حقيقي تحت واجهة مزيفة لدفع المستخدم إلى النقر"],
    ["SSRF", "جعل الخادم يُرسل طلبات إلى مواقع داخلية لا يحق للمهاجم الوصول إليها"],
    ["Insecure Deserialization", "استغلال إعادة بناء الكائنات من بيانات غير موثوقة لتنفيذ كود"],
    ["Timing Attack", "استنتاج معلومات سرية من فروق زمن الاستجابة"],
    ["Mutual TLS", "تحقق متبادل من الشهادات بين العميل والخادم"],
    ["Confused Deputy", "طرف موثوق يُخدع لاستخدام صلاحياته لصالح مهاجم"],
    ["Key Stretching", "تقنية تطيل تكلفة حساب المفتاح لمقاومة التخمين"],
    ["Secure Enclave", "معالج معزول داخل الجهاز يحمي المفاتيح والبيانات الحساسة"],
  ],
  vhard: [
    ["Zero Trust", "عدم الثقة بأي طلب تلقائياً والتحقق منه مهما كان مصدره"],
    ["Advanced Persistent Threat", "هجوم طويل ومتخفٍ يهدف إلى البقاء داخل الشبكة لفترة طويلة"],
    ["Living off the Land", "استخدام أدوات النظام الشرعية لتنفيذ الهجوم دون برمجيات ظاهرة"],
    ["Fileless Malware", "برمجية تعمل في الذاكرة دون أن تترك ملفاً على القرص"],
    ["Rootkit", "برمجية تخفي وجودها وأنشطتها عن أدوات الكشف"],
    ["Kerberoasting", "طلب تذاكر الخدمة في Active Directory وكسرها خارج الشبكة"],
    ["Pass-the-Hash", "استخدام هاش كلمة المرور للمصادقة دون معرفة كلمة المرور نفسها"],
    ["Golden Ticket", "تزوير تذكرة Kerberos للحصول على صلاحيات مطلقة في النطاق"],
    ["Command and Control", "قناة يتواصل بها المهاجم مع الأجهزة المخترقة ويصدر إليها الأوامر"],
    ["Data Exfiltration", "نقل البيانات المسروقة خارج الشبكة المستهدفة"],
    ["Steganography", "إخفاء رسالة داخل ملف عادي مثل صورة دون لفت الانتباه"],
    ["Homomorphic Encryption", "تشفير يسمح بإجراء حسابات على البيانات المشفرة دون فكها"],
    ["Post-Quantum Cryptography", "خوارزميات مصممة لمقاومة هجمات الحواسيب الكمية"],
    ["Certificate Pinning", "تثبيت شهادة موقع محدد داخل التطبيق لمنع الشهادات المزيفة"],
    ["Use-After-Free", "خلل يحدث عند استخدام مؤشر لذاكرة سبق تحريرها"],
    ["Return-Oriented Programming", "تجميع مقاطع كود موجودة مسبقاً لتنفيذ عمليات خبيثة"],
    ["Heap Spray", "تعبئة الذاكرة بكود متكرر لتسهيل تنفيذ كود خبيث"],
    ["Watering Hole Attack", "اختراق موقع يزوره الضحايا المستهدفون لنشر البرمجيات الخبيثة"],
    ["Business Email Compromise", "اختراق بريد أو انتحال هوية للاحتيال على تحويلات مالية"],
    ["Double Extortion", "سرقة البيانات وتشفيرها معاً للضغط بالابتزاز مرتين"],
    ["Canary Token", "ملف أو رابط وهمي ينبه صاحبه عند فتحه أو الوصول إليه"],
    ["Threat Hunting", "البحث الاستباقي عن تهديدات متخفية داخل الشبكة"],
    ["Eavesdropping", "التنصت على الاتصالات دون علم أطرافها"],
    ["Downgrade Attack", "إجبار الاتصال على استخدام بروتوكول أضعف لكسره"],
    ["Cache Poisoning", "تزوير سجلات مخبأة لتوجيه المستخدمين إلى وجهة خاطئة"],
  ],
};

/* ================= أدوات التشفير ================= */
const ALPHA = "ABCDEFGHIJKLMNOPQRSTUVWXYZ";
const rand = (n) => Math.floor(Math.random() * n);
const pick = (arr) => arr[rand(arr.length)];
const shuffle = (arr) => [...arr].sort(() => Math.random() - 0.5);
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
  easy:  ["HACK", "CYBER", "SHIELD", "LOGIN", "CODE", "VIRUS", "CLOUD", "ALERT", "BACKUP", "SECURE"],
  medium:["PHISHING", "MALWARE", "FIREWALL", "ENCRYPT", "BOTNET", "PASSWORD", "NETWORK"],
  hard:  ["SECURITY", "DATABASE", "PROTOCOL", "KEYBOARD", "ACCESS", "SESSION"],
  vhard: ["VULNERABILITY", "AUTHENTICATION", "SOCIALENGINEERING", "PRIVILEGEESCALATION", "EXPLOITATION"],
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
    return { type: "عكس النص ثم Base64", cipher: btoa(word.split("").reverse().join("")), answer: word, hint: "فك Base64 ثم اعكس النص" };
  }
  // صعب جداً: مرحلتان
  if (rand(2) === 0) {
    const k = randomKey(6);
    return { type: "فيجنير ثم Base64", cipher: btoa(vigenere(word, k)), answer: word, hint: "فك Base64 أولاً، ثم حلّل Vigenère بمفتاح مجهول من 6 أحرف" };
  }
  const k = randomKey(4), shift = 2 + rand(20);
  return { type: "قيصر ثم XOR", cipher: xorHex(caesar(word, shift), k), answer: word, hint: "الترميز سداسي عشري، والمفتاح من 4 أحرف، والإزاحة بين 2 و21" };
}

/* ================= توليد أسئلة الاختيار من المفاهيم ================= */
function makeMcq(level) {
  const facts = FACTS[level];
  const [term, def] = pick(facts);
  const distractors = shuffle(facts.filter(f => f[1] !== def)).slice(0, 3).map(f => f[1]);
  const options = shuffle([def, ...distractors]);
  const templates = [
    t => `ما المقصود بمصطلح ${t}؟`,
    t => `أي تعريف يصف ${t} بشكل صحيح؟`,
    t => `اختر التعريف الصحيح لـ ${t}:`,
  ];
  return { q: pick(templates)(term), options, answer: options.indexOf(def) };
}

/* ================= منطق الاختبار ================= */
const LEVEL_NAMES = { easy: "سهل", medium: "متوسط", hard: "صعب", vhard: "صعب جداً" };
let state = {};

function startQuiz(level) {
  const mcq = Array.from({ length: 25 }, () => makeMcq(level));
  const ciphers = Array.from({ length: 25 }, () => makeCipher(level));
  state = { level, mcq, ciphers, index: 0, score: 0, total: 50 };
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
const CARDS = [
  { key: "easy", name: "سهل", color: "#3fb950" },
  { key: "medium", name: "متوسط", color: "#a371f7" },
  { key: "hard", name: "صعب", color: "#e3b341" },
  { key: "vhard", name: "صعب جداً", color: "#f85149" },
];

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
      <p class="sub">كل مستوى يحتوي على 50 سؤالاً: 25 اختيار من متعدد و25 تحدي تشفير</p>
      <div class="cards">
        ${CARDS.map(c => `
        <div class="card">
          <div class="card-head"><span class="dot" style="background:${c.color}"></span>${c.name}</div>
          <div class="count">اختيار من متعدد: <b>25</b></div>
          <div class="count">تحدي تشفير: <b>25</b></div>
          <div class="count">المجموع: <b>50</b></div>
          <button class="tag" onclick="startQuiz('${c.key}')">ابدأ المستوى</button>
        </div>`).join("")}
      </div>
    </div>`;
  if (scrollTo) setTimeout(() => document.getElementById(scrollTo)?.scrollIntoView({ behavior: "smooth" }), 50);
}

showHome();
</script>
</body>
</html>
