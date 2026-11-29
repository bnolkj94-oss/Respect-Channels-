<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>برا السالفة</title>
<style>
  :root {
    --bg: #0b0d1a;
    --card: #161a2e;
    --neon1: #00f0ff;
    --neon2: #ff2e88;
    --neon3: #b6ff3b;
    --text: #f0f4ff;
  }
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body {
    font-family: "Tajawal", "Segoe UI", Tahoma, sans-serif;
    background: radial-gradient(circle at top, #1b1f3d 0%, var(--bg) 70%);
    color: var(--text);
    min-height: 100vh;
    display: flex;
    justify-content: center;
    padding: 16px;
  }
  .app { width: 100%; max-width: 480px; }
  h1 {
    text-align: center;
    font-size: 2.2rem;
    color: var(--neon1);
    text-shadow: 0 0 12px var(--neon1), 0 0 30px var(--neon1);
    margin: 12px 0 20px;
  }
  .screen { display: none; animation: fade .4s ease; }
  .screen.active { display: block; }
  @keyframes fade { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: none; } }

  .panel {
    background: var(--card);
    border: 1px solid rgba(0,240,255,.3);
    border-radius: 18px;
    padding: 18px;
    margin-bottom: 16px;
    box-shadow: 0 0 20px rgba(0,240,255,.1);
  }
  label { display: block; margin: 10px 0 6px; color: var(--neon3); font-weight: bold; }
  input[type=text], select, textarea {
    width: 100%;
    padding: 14px;
    font-size: 1.1rem;
    border-radius: 12px;
    border: 1px solid rgba(255,255,255,.2);
    background: #0d1020;
    color: var(--text);
    font-family: inherit;
  }
  .names-list { display: flex; flex-direction: column; gap: 8px; }
  .cats { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; }
  .cat-item {
    display: flex; align-items: center; gap: 8px;
    background: #0d1020; padding: 12px; border-radius: 12px;
    border: 1px solid rgba(255,255,255,.15); cursor: pointer;
  }
  .cat-item input { width: 20px; height: 20px; accent-color: var(--neon2); }

  .btn {
    display: block; width: 100%;
    padding: 18px;
    font-size: 1.3rem; font-weight: bold;
    border: none; border-radius: 16px;
    background: linear-gradient(135deg, var(--neon2), #a020f0);
    color: #fff; cursor: pointer;
    box-shadow: 0 0 18px rgba(255,46,136,.6);
    margin-top: 12px;
    transition: transform .1s;
  }
  .btn:active { transform: scale(.97); }
  .btn.alt { background: linear-gradient(135deg, var(--neon1), #0070ff); box-shadow: 0 0 18px rgba(0,240,255,.5); color: #001; }
  .btn.green { background: linear-gradient(135deg, var(--neon3), #15c200); box-shadow: 0 0 18px rgba(182,255,59,.5); color: #012; }
  .btn:disabled { opacity: .4; }

  .big-card {
    height: 320px;
    display: flex; flex-direction: column; align-items: center; justify-content: center;
    border-radius: 24px;
    background: linear-gradient(145deg, #1f2550, #0d1020);
    border: 2px solid var(--neon1);
    box-shadow: 0 0 30px var(--neon1);
    font-size: 2rem; text-align: center; padding: 20px;
    cursor: pointer;
    transition: transform .5s;
  }
  .big-card.flip { animation: flip .6s ease; }
  @keyframes flip { 0% { transform: rotateY(90deg); } 100% { transform: rotateY(0); } }
  .word { font-size: 2.4rem; color: var(--neon3); text-shadow: 0 0 12px var(--neon3); margin-top: 10px; }
  .spy-text { color: var(--neon2); text-shadow: 0 0 14px var(--neon2); }

  .timer {
    font-size: 4.5rem; text-align: center; font-weight: bold;
    color: var(--neon1); text-shadow: 0 0 18px var(--neon1);
    font-variant-numeric: tabular-nums;
  }
  .timer.warn { color: var(--neon2); text-shadow: 0 0 18px var(--neon2); animation: pulse 1s infinite; }
  @keyframes pulse { 50% { transform: scale(1.08); } }

  .vote-btn {
    display: block; width: 100%; padding: 16px; margin: 8px 0;
    font-size: 1.2rem; border-radius: 14px;
    background: #0d1020; color: var(--text);
    border: 1px solid rgba(0,240,255,.4); cursor: pointer;
  }
  .vote-btn.sel { background: var(--neon2); border-color: var(--neon2); color: #fff; box-shadow: 0 0 14px var(--neon2); }

  .score-row {
    display: flex; justify-content: space-between; padding: 12px 14px;
    border-bottom: 1px solid rgba(255,255,255,.08); font-size: 1.1rem;
  }
  .score-row b { color: var(--neon3); }

  .result-title { text-align: center; font-size: 2rem; margin: 10px 0; }
  .win-spy { color: var(--neon2); text-shadow: 0 0 18px var(--neon2); }
  .win-team { color: var(--neon3); text-shadow: 0 0 18px var(--neon3); }

  .confetti { position: fixed; top: -10px; width: 10px; height: 14px; animation: drop linear forwards; pointer-events: none; z-index: 99; }
  @keyframes drop { to { transform: translateY(110vh) rotate(720deg); } }

  .guess-opt { margin: 8px 0; }
  .hint { color: #9aa3c7; font-size: .95rem; text-align: center; margin-top: 8px; }
</style>
</head>
<body>
<div class="app">
  <h1>برا السالفة</h1>

  <!-- الإعدادات -->
  <div id="setup" class="screen active">
    <div class="panel">
      <label>أسماء اللاعبين (من 3 إلى 12)</label>
      <div class="names-list" id="namesList"></div>
      <button class="btn alt" style="padding:12px;font-size:1rem" onclick="addPlayer()">+ إضافة لاعب</button>
    </div>

    <div class="panel">
      <label>عدد الجواسيس</label>
      <select id="spyCount">
        <option value="1">جاسوس واحد</option>
        <option value="2">جاسوسان</option>
      </select>

      <label>الفئات (اختر واحدة أو أكثر)</label>
      <div class="cats" id="catsBox"></div>

      <label>مدة النقاش</label>
      <select id="timerMin">
        <option value="3">3 دقائق</option>
        <option value="5">5 دقائق</option>
      </select>
    </div>

    <button class="btn" onclick="startGame()">ابدأ اللعبة</button>
    <div class="panel" style="margin-top:16px">
      <label>لوحة النقاط</label>
      <div id="scoreboardSetup"></div>
      <button class="btn alt" style="padding:10px;font-size:.95rem" onclick="resetScores()">تصفير النقاط</button>
    </div>
  </div>

  <!-- كشف الأدوار -->
  <div id="reveal" class="screen">
    <div class="panel" id="revealHint" style="text-align:center"></div>
    <div class="big-card" id="bigCard" onclick="revealCard()">
      <div>اضغط لكشف دورك</div>
    </div>
    <button class="btn green" id="nextRevealBtn" style="display:none" onclick="nextReveal()">التالي</button>
  </div>

  <!-- النقاش -->
  <div id="discuss" class="screen">
    <div class="panel">
      <div class="timer" id="timerDisplay">03:00</div>
      <div class="hint">اسألوا بعض أسئلة غير مباشرة، والجاسوس يحاول يتخفى</div>
    </div>
    <button class="btn" onclick="goVote()">ابدأ التصويت</button>
  </div>

  <!-- التصويت -->
  <div id="vote" class="screen">
    <div class="panel">
      <label style="text-align:center">مين تبون تطردون؟</label>
      <div id="voteList"></div>
    </div>
    <button class="btn" id="confirmVoteBtn" onclick="confirmVote()" disabled>تأكيد الطرد</button>
  </div>

  <!-- تخمين الجاسوس -->
  <div id="guess" class="screen">
    <div class="panel" style="text-align:center">
      <h2 style="color:var(--neon2)">انكشف الجاسوس!</h2>
      <p class="hint">فرصة أخيرة: اختار الكلمة الصحيحة</p>
    </div>
    <div id="guessOptions"></div>
  </div>

  <!-- النتيجة -->
  <div id="result" class="screen">
    <div class="panel" id="resultBox"></div>
    <div class="panel">
      <label style="text-align:center">لوحة النقاط</label>
      <div id="scoreboard"></div>
    </div>
    <button class="btn" onclick="playAgain()">جولة جديدة</button>
  </div>
</div>

<script>
// ================= البيانات =================
const CATEGORIES = {
  "أكلات": ["كبسة","مندي","شاورما","بيتزا","برغر","مكرونة","سمبوسة","مطبق","هريس","جريش"],
  "أماكن": ["المطار","المستشفى","الشاطئ","السوق","المكتبة","الحديقة","المسجد","السينما","الملعب","البنك"],
  "حيوانات": ["الزرافة","البطريق","الأسد","الفيل","القرد","الدلفين","الجمل","الأرنب","النمر","الببغاء"],
  "مسلسلات": ["باب الحارة","الاختيار","طاش ما طاش","ملوك الجد","سيلفر ستون","ستranger things","فريندز","بريكنج باد","لعبة الحبار","لصوص المال"],
  "دول": ["مصر","اليابان","البرازيل","كندا","المغرب","تركيا","الأردن","إيطاليا","الهند","النرويج"],
  "ألعاب فيديو": ["ماين كرافت","فورتنايت","ببجي","ماريو","فيفا","قراند","كول أوف ديوتي","لول","تيتريس","سونيك"],
  "مهن": ["طبيب","مهندس","طيار","معلم","شرطي","ممرض","طباخ","نجار","محامي","رسام"]
};

const STORAGE_KEY = "braa_scores";
let players = [];
let scores = JSON.parse(localStorage.getItem(STORAGE_KEY) || "{}");
let game = null;
let timerInterval = null;
let secondsLeft = 0;
let audioCtx = null;

// ================= الإعداد =================
function initSetup() {
  const names = ["", "", ""];
  players = names;
  renderNames();

  const box = document.getElementById("catsBox");
  box.innerHTML = Object.keys(CATEGORIES).map((c, i) =>
    `<label class="cat-item"><input type="checkbox" value="${c}" ${i < 2 ? "checked" : ""}> ${c}</label>`
  ).join("");
  renderScoreboardSetup();
}

function renderNames() {
  const list = document.getElementById("namesList");
  list.innerHTML = players.map((p, i) =>
    `<input type="text" placeholder="اللاعب ${i+1}" value="${p}" oninput="players[${i}]=this.value" maxlength="15">`
  ).join("");
}

function addPlayer() {
  if (players.length >= 12) return alert("الحد الأقصى 12 لاعب");
  players.push("");
  renderNames();
}

function getSelectedCategories() {
  return [...document.querySelectorAll("#catsBox input:checked")].map(c => c.value);
}

function startGame() {
  const names = players.map(p => p.trim()).filter(p => p);
  if (names.length < 3) return alert("لازم 3 لاعبين على الأقل");
  if (names.length > 12) return alert("الحد الأقصى 12 لاعب");
  const cats = getSelectedCategories();
  if (cats.length === 0) return alert("اختر فئة واحدة على الأقل");

  const spyCount = parseInt(document.getElementById("spyCount").value);
  if (spyCount >= names.length) return alert("عدد الجواسيس لازم يكون أقل من عدد اللاعبين");

  // اختيار الكلمة
  const cat = cats[Math.floor(Math.random() * cats.length)];
  const word = CATEGORIES[cat][Math.floor(Math.random() * CATEGORIES[cat].length)];

  // اختيار الجواسيس عشوائياً
  const shuffled = [...names].sort(() => Math.random() - 0.5);
  const spies = shuffled.slice(0, spyCount);

  game = {
    names,
    spies,
    cat,
    word,
    catOptions: CATEGORIES[cat],
    revealIndex: 0,
    cardRevealed: false,
    voted: null,
    timerMin: parseInt(document.getElementById("timerMin").value)
  };

  // حساب الكلمات المخمنة
  game.revealOrder = [...names];
  showScreen("reveal");
  renderReveal();
}

// ================= كشف الأدوار =================
function renderReveal() {
  const player = game.revealOrder[game.revealIndex];
  document.getElementById("revealHint").innerHTML =
    `<p>مرر الجوال إلى:</p><h2 style="color:var(--neon1);margin-top:8px">${player}</h2>`;
  game.cardRevealed = false;
  const card = document.getElementById("bigCard");
  card.innerHTML = "<div>اضغط لكشف دورك</div>";
  card.classList.remove("flip");
  document.getElementById("nextRevealBtn").style.display = "none";
}

function revealCard() {
  if (game.cardRevealed) return;
  game.cardRevealed = true;
  const player = game.revealOrder[game.revealIndex];
  const card = document.getElementById("bigCard");
  card.classList.add("flip");
  if (game.spies.includes(player)) {
    card.innerHTML = `<div class="spy-text">أنت الجاسوس!</div><div class="hint">حاول تتخفى وتعرف الكلمة</div>`;
  } else {
    card.innerHTML = `<div>الفئة: ${game.cat}</div><div class="word">${game.word}</div>`;
  }
  document.getElementById("nextRevealBtn").style.display = "block";
  beep(600, .08);
}

function nextReveal() {
  game.revealIndex++;
  if (game.revealIndex >= game.revealOrder.length) {
    startDiscussion();
  } else {
    renderReveal();
  }
}

// ================= النقاش والمؤقت =================
function startDiscussion() {
  showScreen("discuss");
  secondsLeft = game.timerMin * 60;
  updateTimerDisplay();
  clearInterval(timerInterval);
  timerInterval = setInterval(() => {
    secondsLeft--;
    updateTimerDisplay();
    if (secondsLeft <= 10 && secondsLeft > 0) beep(900, .05);
    if (secondsLeft <= 0) {
      clearInterval(timerInterval);
      alarm();
      goVote();
    }
  }, 1000);
}

function updateTimerDisplay() {
  const m = String(Math.floor(secondsLeft / 60)).padStart(2, "0");
  const s = String(secondsLeft % 60).padStart(2, "0");
  const el = document.getElementById("timerDisplay");
  el.textContent = `${m}:${s}`;
  el.classList.toggle("warn", secondsLeft <= 10);
}

function goVote() {
  clearInterval(timerInterval);
  game.voted = null;
  showScreen("vote");
  const list = document.getElementById("voteList");
  list.innerHTML = game.names.map(n =>
    `<button class="vote-btn" onclick="selectVote(this, '${n.replace(/'/g, "\\'")}')">${n}</button>`
  ).join("");
  document.getElementById("confirmVoteBtn").disabled = true;
}

function selectVote(btn, name) {
  document.querySelectorAll(".vote-btn").forEach(b => b.classList.remove("sel"));
  btn.classList.add("sel");
  game.voted = name;
  document.getElementById("confirmVoteBtn").disabled = false;
}

function confirmVote() {
  const votedName = game.voted;
  if (game.spies.includes(votedName)) {
    // جاسوس انكشف: فرصة التخمين
    showGuess(votedName);
  } else {
    // بريء انطرد: الجاسوس يفوز مباشرة
    const spyNames = game.spies.join(" و ");
    endGame("spy", `طردتم بريء! الجاسوس هو ${spyNames}`, game.spies);
  }
}

// ================= تخمين الكلمة =================
function showGuess(spyName) {
  showScreen("guess");
  // نختار 3 كلمات خاطئة من نفس الفئة + الصحيحة
  const wrong = game.catOptions.filter(w => w !== game.word)
    .sort(() => Math.random() - 0.5).slice(0, 3);
  const options = [game.word, ...wrong].sort(() => Math.random() - 0.5);
  document.getElementById("guessOptions").innerHTML =
    `<p class="hint" style="margin-bottom:10px">${spyName} اختار الكلمة:</p>` +
    options.map(o => `<button class="vote-btn guess-opt" onclick="checkGuess('${o}', '${spyName.replace(/'/g, "\\'")}')">${o}</button>`).join("");
}

function checkGuess(choice, spyName) {
  if (choice === game.word) {
    endGame("spy", `${spyName} خمّن الكلمة الصحيحة! الجاسوس فاز`, game.spies);
  } else {
    endGame("team", `${spyName} خمّن غلط! الكلمة كانت: ${game.word}`, game.spies);
  }
}

// ================= النهاية والنقاط =================
function endGame(winner, message, spies) {
  clearInterval(timerInterval);
  if (winner === "spy") {
    spies.forEach(s => addScore(s, 1));
  } else {
    game.names.filter(n => !spies.includes(n)).forEach(n => addScore(n, 1));
  }
  saveScores();

  showScreen("result");
  const cls = winner === "spy" ? "win-spy" : "win-team";
  const title = winner === "spy" ? "🕵️ فاز الجاسوس!" : "🎉 فاز الفريق!";
  document.getElementById("resultBox").innerHTML =
    `<div class="result-title ${cls}">${title}</div>
     <p style="text-align:center;font-size:1.1rem;margin-top:8px">${message}</p>
     <p class="hint">الكلمة كانت: <b style="color:var(--neon3)">${game.word}</b></p>
     <p class="hint">الجواسيس: ${spies.join("، ")}</p>`;
  renderScoreboard();
  celebrate();
}

function addScore(name, pts) {
  scores[name] = (scores[name] || 0) + pts;
}

function saveScores() {
  localStorage.setItem(STORAGE_KEY, JSON.stringify(scores));
}

function renderScoreboard() {
  const sorted = Object.entries(scores).sort((a, b) => b[1] - a[1]);
  document.getElementById("scoreboard").innerHTML = sorted.length
    ? sorted.map(([n, p]) => `<div class="score-row"><span>${n}</span><b>${p}</b></div>`).join("")
    : `<p class="hint">ما فيه نقاط بعد</p>`;
}

function renderScoreboardSetup() {
  const sorted = Object.entries(scores).sort((a, b) => b[1] - a[1]);
  document.getElementById("scoreboardSetup").innerHTML = sorted.length
    ? sorted.map(([n, p]) => `<div class="score-row"><span>${n}</span><b>${p}</b></div>`).join("")
    : `<p class="hint">ما فيه نقاط بعد</p>`;
}

function resetScores() {
  if (!confirm("تبي تصفر كل النقاط؟")) return;
  scores = {};
  saveScores();
  renderScoreboardSetup();
}

function playAgain() {
  showScreen("setup");
  renderScoreboardSetup();
}

// ================= الأصوات والتأثيرات =================
function getAudio() {
  if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
  return audioCtx;
}

function beep(freq, duration) {
  try {
    const ctx = getAudio();
    const osc = ctx.createOscillator();
    const gain = ctx.createGain();
    osc.frequency.value = freq;
    osc.connect(gain);
    gain.connect(ctx.destination);
    gain.gain.value = 0.15;
    osc.start();
    osc.stop(ctx.currentTime + duration);
  } catch (e) {}
}

function alarm() {
  for (let i = 0; i < 4; i++) setTimeout(() => beep(1200, .3), i * 400);
}

function celebrate() {
  const colors = ["#00f0ff", "#ff2e88", "#b6ff3b", "#ffd700"];
  for (let i = 0; i < 80; i++) {
    const c = document.createElement("div");
    c.className = "confetti";
    c.style.left = Math.random() * 100 + "vw";
    c.style.background = colors[Math.floor(Math.random() * colors.length)];
    c.style.animationDuration = (2 + Math.random() * 2) + "s";
    document.body.appendChild(c);
    setTimeout(() => c.remove(), 4500);
  }
}

// ================= التنقل =================
function showScreen(id) {
  document.querySelectorAll(".screen").forEach(s => s.classList.remove("active"));
  document.getElementById(id).classList.add("active");
  window.scrollTo(0, 0);
}

initSetup();
</script>
</body>
</html>
