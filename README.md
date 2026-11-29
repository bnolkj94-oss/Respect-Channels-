function showHome(scrollTo) {
  document.getElementById("app").innerHTML = `
    <section class="hero lux">
      <div class="orb orb1"></div>
      <div class="orb orb2"></div>
      <div class="orb orb3"></div>
      <span class="badge glow-badge">منصة تدريب عملية في الأمن السيبراني</span>
      <h1 class="gold-title">مقياس سايبر</h1>
      <h2 class="sub-title">قيّم مستواك في الأمن السيبراني</h2>
      <p class="hero-text">أسئلة اختيار من متعدد وتحديات تشفير متدرجة الصعوبة، تنتهي بتقرير يوضح نقاط قوتك وما تحتاج إلى تطويره.</p>
      <div class="hero-actions">
        <button class="btn-main lux-btn" onclick="showHome('test')">ابدأ الاختبار</button>
        <button class="btn-ghost" onclick="showHome('features')">ماذا ستتعلم؟</button>
      </div>
      <div class="stats lux-stats">
        <div><b>4</b><span>مستويات</span></div>
        <div><b>200</b><span>سؤال اختيار</span></div>
        <div><b>100</b><span>تحدي تشفير</span></div>
      </div>
    </section>

    <section class="section" id="test">
      <h2 class="section-title">اختر مستواك</h2>
      <p class="sub">كل مستوى يضم 25 سؤال اختيار و25 تحدي تشفير</p>
      <div class="cards">
        ${CARDS.map(c => `
        <div class="card glass" style="--accent:${c.color}">
          <div class="card-head"><span class="dot" style="background:${c.color}"></span>${c.name}</div>
          <p class="card-desc">${c.desc}</p>
          <div class="count">اختيار من متعدد: <b>25</b></div>
          <div class="count">تحدي تشفير: <b>25</b></div>
          <button class="tag lux-btn" onclick="startQuiz('${c.key}')">ابدأ المستوى</button>
        </div>`).join("")}
      </div>
    </section>

    <section class="section" id="features">
      <h2 class="section-title">ماذا ستتعلم؟</h2>
      <div class="features">
        <div class="feature glass"><b>المفاهيم الأساسية</b><span>الفيروسات والتصيد وأدوات الحماية اليومية.</span></div>
        <div class="feature glass"><b>التشفير العملي</b><span>فك شيفرات قيصر وفيجنير وBase64 وXOR.</span></div>
        <div class="feature glass"><b>الهجمات المتقدمة</b><span>حقن الأوامر وطرق الثغرات وأساليب الهندسة الاجتماعية.</span></div>
      </div>
    </section>`;
  if (scrollTo) setTimeout(() => document.getElementById(scrollTo)?.scrollIntoView({ behavior: "smooth" }), 50);
}
