function showHome(scrollTo) {
  document.getElementById("app").innerHTML = `
    <section class="hero lux">
      <div class="orb orb1"></div>
      <div class="orb orb2"></div>
      <div class="orb orb3"></div>
      <span class="badge glow-badge">منصة تدريب عملية في الأمن السيبراني</span>
      <h1 class="gold-title">اكتشف مستواك في الأمن السيبراني</h1>
      <p class="hero-text">أسئلة اختيار من متعدد وتحديات تشفير متدرجة الصعوبة، تنتهي بتقرير يوضح نقاط قوتك وما تحتاج إلى تطويره.</p>
      <div class="hero-actions">
        <button class="btn-main lux-btn" onclick="showHome('test')">ابدأ الاختبار الآن</button>
        <button class="btn-ghost" onclick="showHome('features')">استكشف المحتوى</button>
      </div>
      <div class="stats lux-stats">
        <div><b>4</b><span>مستويات</span></div>
        <div><b>200</b><span>سؤال اختيار</span></div>
        <div><b>100</b><span>تحدي تشفير</span></div>
      </div>
      <div class="shield-wrap">
        <div class="shield lux-shield">
          <svg width="52" height="52" viewBox="0 0 24 24" fill="none" stroke="#ffd27a" stroke-width="1.6">
            <path d="M12 2l8 3v6c0 5-3.5 9-8 11-4.5-2-8-6-8-11V5l8-3z"/>
            <path d="M9 12l2 2 4-4" stroke="#58d6ff"/>
          </svg>
        </div>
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
