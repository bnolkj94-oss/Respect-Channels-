<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>درع السيبر | مِقياس الأمان الرقمي</title>
  <meta name="description" content="منصة عربية تفاعلية لتقييم مستواك في الأمن السيبراني">
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;900&family=Tajawal:wght@400;500;700;800&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg: #060913;
      --bg-2: #0b1020;
      --cyan: #00f0ff;
      --emerald: #10b981;
      --gold: #f59e0b;
      --danger: #ef4444;
      --text: #e6f1ff;
      --muted: #8892b0;
      --glass: rgba(255, 255, 255, 0.04);
      --glass-strong: rgba(255, 255, 255, 0.08);
      --border: rgba(0, 240, 255, 0.18);
      --radius: 18px;
      --shadow: 0 20px 60px rgba(0, 0, 0, 0.55);
      --ease: cubic-bezier(.22, .61, .36, 1);
    }

    * { margin: 0; padding: 0; box-sizing: border-box; }
    html { scroll-behavior: smooth; }
    body {
      font-family: 'Tajawal', 'Cairo', sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.8;
      overflow-x: hidden;
      min-height: 100vh;
    }
    body::before {
      content: "";
      position: fixed; inset: 0;
      background-image:
        linear-gradient(rgba(0, 240, 255, 0.035) 1px, transparent 1px),
        linear-gradient(90deg, rgba(0, 240, 255, 0.035) 1px, transparent 1px);
      background-size: 48px 48px;
      pointer-events: none; z-index: -2;
    }
    body::after {
      content: "";
      position: fixed;
      width: 700px; height: 700px;
      top: -250px; right: -200px;
      background: radial-gradient(circle, rgba(0, 240, 255, 0.18), transparent 65%);
      filter: blur(40px);
      pointer-events: none; z-index: -1;
    }

    h1, h2, h3, h4 { font-family: 'Cairo', sans-serif; font-weight: 800; line-height: 1.4; }
    a { color: inherit; text-decoration: none; }
    .container { width: min(1180px, 92%); margin: 0 auto; }
    section { padding: 110px 0 70px; position: relative; }
    .hidden { display: none !important; }

    .section-title { text-align: center; margin-bottom: 50px; }
    .section-title .eyebrow {
      display: inline-block;
      color: var(--cyan);
      font-size: .9rem;
      letter-spacing: 1px;
      padding: 6px 16px;
      border: 1px solid var(--border);
      border-radius: 999px;
      background: rgba(0, 240, 255, 0.06);
      margin-bottom: 14px;
    }
    .section-title h2 { font-size: clamp(1.8rem, 3vw, 2.6rem); }
    .section-title p { color: var(--muted); margin-top: 10px; }

    .glass {
      background: linear-gradient(145deg, var(--glass-strong), var(--glass));
      backdrop-filter: blur(16px) saturate(140%);
      -webkit-backdrop-filter: blur(16px) saturate(140%);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      box-shadow: var(--shadow);
    }

    .gradient-text {
      background: linear-gradient(90deg, var(--cyan), var(--emerald), var(--gold));
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
      background-size: 200% auto;
      animation: shimmer 6s linear infinite;
    }
    @keyframes shimmer { to { background-position: 200% center; } }

    /* ===== NAVBAR ===== */
    .navbar {
      position: fixed; top: 0; inset-inline: 0;
      z-index: 1000;
      padding: 14px 0;
      transition: all .35s var(--ease);
    }
    .navbar.scrolled {
      padding: 8px 0;
      background: rgba(6, 9, 19, 0.85);
      backdrop-filter: blur(18px);
      -webkit-backdrop-filter: blur(18px);
      border-bottom: 1px solid var(--border);
      box-shadow: 0 10px 40px rgba(0, 0, 0, 0.4);
    }
    .nav-inner { display: flex; align-items: center; justify-content: space-between; gap: 20px; position: relative; }
    .logo { display: flex; align-items: center; gap: 12px; font-family: 'Cairo', sans-serif; font-weight: 900; font-size: 1.3rem; }
    .logo-icon {
      width: 44px; height: 44px;
      display: grid; place-items: center;
      border-radius: 14px;
      background: linear-gradient(135deg, rgba(0,240,255,.25), rgba(16,185,129,.2));
      border: 1px solid var(--border);
      box-shadow: 0 0 25px rgba(0, 240, 255, 0.35);
    }
    .logo-icon svg { width: 24px; height: 24px; stroke: var(--cyan); fill: none; stroke-width: 2; }
    .nav-links { display: flex; gap: 6px; list-style: none; }
    .nav-links a {
      padding: 8px 14px;
      border-radius: 10px;
      font-weight: 600;
      color: var(--muted);
      transition: all .3s var(--ease);
    }
    .nav-links a:hover, .nav-links a.active { color: var(--cyan); background: rgba(0, 240, 255, 0.07); }
    .menu-toggle {
      display: none;
      background: none;
      border: 1px solid var(--border);
      color: var(--cyan);
      width: 44px; height: 44px;
      border-radius: 12px;
      cursor: pointer;
      font-size: 1.3rem;
    }

    /* ===== BUTTONS ===== */
    .btn {
      display: inline-flex; align-items: center; justify-content: center; gap: 8px;
      padding: 13px 28px;
      border-radius: 14px;
      border: 1px solid transparent;
      font-family: 'Cairo', sans-serif; font-weight: 700; font-size: 1rem;
      cursor: pointer;
      transition: all .3s var(--ease);
      color: var(--bg);
      background: linear-gradient(135deg, var(--cyan), var(--emerald));
      box-shadow: 0 8px 30px rgba(0, 240, 255, 0.25);
    }
    .btn:hover:not(:disabled) { transform: translateY(-3px); box-shadow: 0 14px 40px rgba(0, 240, 255, 0.4); }
    .btn:disabled { opacity: .45; cursor: not-allowed; }
    .btn-outline {
      background: transparent; color: var(--cyan); border-color: var(--border); box-shadow: none;
    }
    .btn-outline:hover:not(:disabled) { background: rgba(0, 240, 255, 0.08); }
    .btn-gold { background: linear-gradient(135deg, var(--gold), #fbbf24); box-shadow: 0 8px 30px rgba(245, 158, 11, 0.25); }
    .btn-ghost { background: var(--glass); color: var(--text); border-color: rgba(255,255,255,.1); box-shadow: none; }
    .btn-ghost:hover:not(:disabled) { border-color: var(--gold); color: var(--gold); }

    /* ===== HERO ===== */
    .hero { min-height: 100vh; display: flex; align-items: center; padding-top: 140px; }
    .hero-grid { display: grid; grid-template-columns: 1.2fr .8fr; gap: 50px; align-items: center; }
    .hero-badge {
      display: inline-flex; align-items: center; gap: 10px;
      padding: 8px 18px; border-radius: 999px;
      background: rgba(16, 185, 129, 0.1);
      border: 1px solid rgba(16, 185, 129, 0.35);
      color: var(--emerald); font-weight: 600; font-size: .95rem;
      margin-bottom: 22px;
    }
    .pulse-dot {
      width: 9px; height: 9px; border-radius: 50%;
      background: var(--emerald);
      animation: pulse 1.8s infinite;
    }
    @keyframes pulse {
      0% { box-shadow: 0 0 0 0 rgba(16,185,129,.7); }
      70% { box-shadow: 0 0 0 12px rgba(16,185,129,0); }
      100% { box-shadow: 0 0 0 0 rgba(16,185,129,0); }
    }
    .hero h1 { font-size: clamp(2.2rem, 4.8vw, 3.8rem); margin-bottom: 22px; }
    .hero p.lead { color: var(--muted); font-size: 1.2rem; max-width: 620px; margin-bottom: 36px; }
    .hero-actions { display: flex; gap: 14px; flex-wrap: wrap; }
    .hero-visual { position: relative; display: grid; place-items: center; min-height: 380px; }
    .shield-orb {
      width: 300px; height: 300px; border-radius: 50%;
      display: grid; place-items: center;
      background: radial-gradient(circle at 30% 30%, rgba(0,240,255,.2), rgba(6,9,19,.9) 70%);
      border: 1px solid var(--border);
      box-shadow: 0 0 80px rgba(0, 240, 255, 0.25), inset 0 0 60px rgba(0, 240, 255, 0.1);
      animation: float 6s ease-in-out infinite;
    }
    .shield-orb svg { width: 150px; height: 150px; stroke: var(--cyan); fill: rgba(0,240,255,.08); stroke-width: 1.4; filter: drop-shadow(0 0 18px rgba(0,240,255,.6)); }
    .ring {
      position: absolute; border-radius: 50%;
      border: 1px dashed rgba(245, 158, 11, 0.4);
      animation: spin 25s linear infinite;
    }
    .ring.r1 { width: 380px; height: 380px; }
    .ring.r2 { width: 440px; height: 440px; border-color: rgba(16,185,129,.25); animation-duration: 40s; animation-direction: reverse; }
    @keyframes spin { to { transform: rotate(360deg); } }
    @keyframes float { 0%,100% { transform: translateY(0); } 50% { transform: translateY(-14px); } }

    .stats { margin-top: 70px; display: grid; grid-template-columns: repeat(3, 1fr); gap: 20px; }
    .stat { padding: 28px; text-align: center; transition: all .35s var(--ease); }
    .stat:hover { transform: translateY(-6px); border-color: var(--gold); }
    .stat .num { font-family: 'Cairo', sans-serif; font-size: 2.8rem; font-weight: 900; color: var(--gold); text-shadow: 0 0 25px rgba(245,158,11,.35); }
    .stat .label { color: var(--muted); font-weight: 600; }

    /* ===== LEVELS ===== */
    .levels-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 24px; }
    .level-card {
      padding: 36px 28px;
      position: relative;
      transition: all .35s var(--ease);
      cursor: pointer;
    }
    .level-card:hover {
      transform: translateY(-10px);
      border-color: var(--accent);
      box-shadow: 0 25px 60px rgba(0,0,0,.6), 0 0 40px rgba(255,255,255,.04);
    }
    .level-card[data-level="easy"] { --accent: var(--emerald); }
    .level-card[data-level="medium"] { --accent: var(--cyan); }
    .level-card[data-level="hard"] { --accent: var(--gold); }
    .level-icon {
      width: 64px; height: 64px; border-radius: 18px;
      display: grid; place-items: center;
      background: rgba(255,255,255,.04);
      border: 1px solid var(--accent);
      margin-bottom: 22px;
    }
    .level-icon svg { width: 30px; height: 30px; stroke: var(--accent); fill: none; stroke-width: 2; }
    .level-card h3 { font-size: 1.5rem; color: var(--accent); margin-bottom: 6px; }
    .level-card .subtitle { color: var(--text); font-weight: 600; margin-bottom: 14px; }
    .level-card p { color: var(--muted); margin-bottom: 20px; }
    .level-meta { display: flex; justify-content: space-between; align-items: center; margin-bottom: 14px; font-size: .95rem; }
    .level-meta .count { color: var(--accent); font-weight: 700; }
    .progress-mini { height: 6px; border-radius: 99px; background: rgba(255,255,255,.07); overflow: hidden; margin-bottom: 22px; }
    .progress-mini span { display: block; height: 100%; width: 0; background: var(--accent); box-shadow: 0 0 12px var(--accent); transition: width 1s ease; border-radius: 99px; }
    .level-card .btn {
      width: 100%;
      background: transparent;
      color: var(--accent);
      border: 1px solid var(--accent);
      box-shadow: none;
    }
    .level-card .btn:hover:not(:disabled) { background: rgba(255,255,255,.05); }

    .options-bar {
      margin-top: 40px;
      display: flex; justify-content: center; align-items: center; gap: 24px; flex-wrap: wrap;
      padding: 18px 26px;
    }
    .options-bar label { display: flex; align-items: center; gap: 10px; cursor: pointer; font-weight: 600; }
    .options-bar input[type="checkbox"] { width: 20px; height: 20px; accent-color: var(--emerald); cursor: pointer; }

    /* ===== QUIZ ===== */
    .quiz-wrapper { max-width: 880px; margin: 0 auto; padding: 36px; }
    .quiz-header { display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 16px; margin-bottom: 22px; }
    .quiz-level-tag {
      padding: 6px 16px; border-radius: 999px; font-weight: 700;
      background: rgba(0,240,255,.08); border: 1px solid var(--border); color: var(--cyan);
    }
    .question-counter { font-family: 'Cairo', sans-serif; font-weight: 800; font-size: 1.1rem; color: var(--gold); }
    .timer-box {
      display: flex; align-items: center; justify-content: center; gap: 10px;
      min-width: 150px;
      font-family: 'Cairo', sans-serif; font-weight: 800; font-size: 1.2rem;
      padding: 8px 16px; border-radius: 14px;
      background: rgba(255,255,255,.05); border: 1px solid rgba(255,255,255,.1);
    }
    .timer-box.warning { color: var(--danger); border-color: rgba(239,68,68,.5); animation: blink 1s infinite; }
    @keyframes blink { 50% { opacity: .55; } }

    .progress-track {
      height: 12px; border-radius: 99px;
      background: rgba(255,255,255,.06);
      border: 1px solid rgba(255,255,255,.05);
      overflow: hidden; margin-bottom: 34px;
    }
    .progress-fill {
      height: 100%; width: 0%;
      background: linear-gradient(90deg, var(--cyan), var(--emerald));
      border-radius: 99px;
      box-shadow: 0 0 18px rgba(0,240,255,.7), 0 0 35px rgba(16,185,129,.4);
      transition: width .6s var(--ease);
      position: relative; overflow: hidden;
    }
    .progress-fill::after {
      content: ""; position: absolute; inset: 0;
      background: linear-gradient(90deg, transparent, rgba(255,255,255,.45), transparent);
      transform: translateX(-100%);
      animation: sweep 2.2s infinite;
    }
    @keyframes sweep { to { transform: translateX(100%); } }

    .question-card { padding: 32px; margin-bottom: 26px; }
    .question-meta { display: flex; gap: 10px; align-items: center; margin-bottom: 16px; flex-wrap: wrap; }
    .chip { padding: 4px 12px; border-radius: 999px; font-size: .85rem; font-weight: 700; background: rgba(255,255,255,.06); color: var(--muted); }
    .chip.easy { color: var(--emerald); background: rgba(16,185,129,.1); }
    .chip.medium { color: var(--cyan); background: rgba(0,240,255,.1); }
    .chip.hard { color: var(--gold); background: rgba(245,158,11,.1); }
    .question-text { font-family: 'Cairo', sans-serif; font-size: clamp(1.2rem, 2.4vw, 1.5rem); font-weight: 700; line-height: 1.7; }

    .options { display: grid; gap: 14px; margin-top: 24px; }
    .option {
      position: relative;
      display: flex; align-items: center; gap: 16px;
      padding: 18px 20px;
      border-radius: 16px;
      background: rgba(255,255,255,.03);
      border: 1px solid rgba(255,255,255,.08);
      cursor: pointer;
      transition: all .3s var(--ease);
      font-size: 1.08rem;
      text-align: right;
      color: var(--text);
      font-family: 'Tajawal', sans-serif;
      width: 100%;
      overflow: hidden;
    }
    .option::before {
      content: ""; position: absolute; inset: 0;
      background: linear-gradient(90deg, rgba(0,240,255,.12), transparent);
      transform: translateX(100%);
      transition: transform .45s ease;
    }
    .option:hover:not(:disabled) { border-color: var(--cyan); transform: translateX(-6px); box-shadow: 0 10px 30px rgba(0,240,255,.15); }
    .option:hover:not(:disabled)::before { transform: translateX(0); }
    .option:disabled { cursor: default; }
    .option-key {
      width: 38px; height: 38px; flex-shrink: 0;
      display: grid; place-items: center;
      border-radius: 12px;
      background: rgba(0,240,255,.08);
      border: 1px solid var(--border);
      font-family: 'Cairo', sans-serif; font-weight: 800; color: var(--cyan);
      position: relative; z-index: 1;
    }
    .option-text { position: relative; z-index: 1; }
    .option.correct { border-color: var(--emerald) !important; background: rgba(16,185,129,.12) !important; box-shadow: 0 0 25px rgba(16,185,129,.3); }
    .option.correct .option-key { background: var(--emerald); color: var(--bg); border-color: var(--emerald); }
    .option.wrong { border-color: var(--danger) !important; background: rgba(239,68,68,.1) !important; animation: shake .4s; }
    .option.wrong .option-key { background: var(--danger); color: #fff; border-color: var(--danger); }
    @keyframes shake { 20%,60% { transform: translateX(-6px); } 40%,80% { transform: translateX(6px); } }

    .feedback {
      margin-top: 24px; padding: 24px 26px;
      border-radius: var(--radius);
      border-right: 4px solid var(--emerald);
      background: linear-gradient(135deg, rgba(16,185,129,.1), rgba(255,255,255,.02));
      animation: fadeUp .5s ease;
    }
    .feedback.wrong { border-right-color: var(--danger); background: linear-gradient(135deg, rgba(239,68,68,.1), rgba(255,255,255,.02)); }
    .feedback h4 { font-size: 1.15rem; margin-bottom: 10px; }
    .feedback.ok h4 { color: var(--emerald); }
    .feedback.wrong h4 { color: var(--danger); }
    .feedback p { margin-bottom: 8px; }
    .feedback .benefit { color: var(--gold); font-weight: 600; }
    @keyframes fadeUp { from { opacity: 0; transform: translateY(14px); } to { opacity: 1; transform: none; } }

    .quiz-actions { display: flex; justify-content: space-between; align-items: center; gap: 14px; flex-wrap: wrap; margin-top: 30px; }
    .quiz-actions .group { display: flex; gap: 12px; flex-wrap: wrap; }
    .pause-note { color: var(--muted); font-size: .9rem; margin-top: 12px; text-align: center; }

    /* ===== RESULTS ===== */
    .results-wrapper { max-width: 960px; margin: 0 auto; padding: 40px; }
    .score-hero { display: flex; gap: 40px; align-items: center; flex-wrap: wrap; justify-content: center; }
    .score-ring { position: relative; width: 220px; height: 220px; }
    .score-ring svg { width: 100%; height: 100%; transform: rotate(-90deg); }
    .score-ring .track { stroke: rgba(255,255,255,.07); }
    .score-ring .bar {
      stroke: url(#grad);
      stroke-linecap: round;
      transition: stroke-dashoffset 1.6s var(--ease);
      filter: drop-shadow(0 0 10px rgba(0,240,255,.6));
    }
    .score-center { position: absolute; inset: 0; display: grid; place-content: center; text-align: center; }
    .score-center .pct { font-family: 'Cairo', sans-serif; font-size: 3rem; font-weight: 900; color: var(--gold); }
    .score-center small { color: var(--muted); }
    .rank-box { flex: 1; min-width: 260px; }
    .rank-badge {
      display: inline-flex; align-items: center; gap: 10px;
      padding: 10px 22px; border-radius: 999px;
      background: linear-gradient(135deg, rgba(245,158,11,.2), rgba(245,158,11,.05));
      border: 1px solid rgba(245,158,11,.5);
      color: var(--gold); font-family: 'Cairo', sans-serif; font-weight: 800; font-size: 1.2rem;
      margin-bottom: 16px;
      box-shadow: 0 0 30px rgba(245,158,11,.25);
    }
    .result-stats { display: grid; grid-template-columns: repeat(3, 1fr); gap: 14px; margin-top: 22px; }
    .result-stats div { padding: 16px; text-align: center; border-radius: 14px; background: rgba(255,255,255,.04); border: 1px solid rgba(255,255,255,.06); }
    .result-stats b { display: block; font-family: 'Cairo', sans-serif; font-size: 1.6rem; }
    .result-stats span { color: var(--muted); font-size: .9rem; }
    .results-actions { display: flex; gap: 12px; flex-wrap: wrap; justify-content: center; margin-top: 30px; }

    .review-list { margin-top: 36px; display: grid; gap: 14px; }
    .review-item { padding: 20px 22px; border-radius: 16px; background: rgba(255,255,255,.03); border: 1px solid rgba(239,68,68,.25); }
    .review-item h4 { font-size: 1.05rem; margin-bottom: 10px; }
    .review-item .wrong-line { color: var(--danger); }
    .review-item .right-line { color: var(--emerald); }
    .review-item p { color: var(--muted); margin-top: 6px; }

    /* ===== CERTIFICATE ===== */
    .cert-form { margin-top: 36px; display: flex; gap: 14px; flex-wrap: wrap; justify-content: center; }
    .cert-form input {
      flex: 1; min-width: 240px;
      padding: 14px 20px; border-radius: 14px;
      background: rgba(255,255,255,.04); border: 1px solid var(--border);
      color: var(--text); font-family: 'Tajawal', sans-serif; font-size: 1.1rem; outline: none;
      transition: all .3s var(--ease);
    }
    .cert-form input:focus { border-color: var(--gold); box-shadow: 0 0 22px rgba(245,158,11,.25); }

    .certificate {
      margin: 40px auto 0;
      max-width: 860px;
      aspect-ratio: 1.414 / 1;
      position: relative;
      padding: 50px 60px;
      text-align: center;
      background:
        radial-gradient(circle at top right, rgba(0,240,255,.12), transparent 40%),
        radial-gradient(circle at bottom left, rgba(245,158,11,.12), transparent 40%),
        linear-gradient(160deg, #0b1224, #060913 70%);
      border: 2px solid var(--gold);
      border-radius: 14px;
      box-shadow: 0 0 60px rgba(245,158,11,.2), inset 0 0 40px rgba(0,0,0,.6);
      display: flex; flex-direction: column; justify-content: space-between;
      color: var(--text);
    }
    .certificate::before {
      content: ""; position: absolute; inset: 14px;
      border: 1px solid rgba(0,240,255,.35); border-radius: 10px; pointer-events: none;
    }
    .cert-top small { color: var(--cyan); letter-spacing: 3px; font-weight: 700; }
    .cert-top h2 { font-size: clamp(1.4rem, 3vw, 2.2rem); margin-top: 6px; }
    .cert-title { font-family: 'Cairo', sans-serif; font-weight: 900; font-size: clamp(1.5rem, 3.4vw, 2.6rem); color: var(--gold); margin: 10px 0; }
    .cert-name { font-family: 'Cairo', sans-serif; font-weight: 900; font-size: clamp(1.6rem, 4vw, 3rem); margin: 8px 0; text-shadow: 0 0 18px rgba(0,240,255,.4); word-break: break-word; }
    .cert-desc { color: var(--muted); font-size: 1.05rem; }
    .cert-bottom { display: flex; justify-content: space-around; align-items: flex-end; gap: 20px; }
    .cert-bottom div { font-size: .95rem; color: var(--muted); }
    .cert-bottom b { display: block; color: var(--text); font-family: 'Cairo', sans-serif; font-size: 1.1rem; }
    .cert-seal {
      width: 90px; height: 90px; border-radius: 50%;
      display: grid; place-items: center;
      background: radial-gradient(circle, var(--gold), #8a5a00);
      color: #1a1204; font-family: 'Cairo', sans-serif; font-weight: 900; font-size: .8rem;
      box-shadow: 0 0 25px rgba(245,158,11,.5);
    }

    /* ===== ENCYCLOPEDIA ===== */
    .enc-tools { display: flex; gap: 14px; flex-wrap: wrap; margin-bottom: 30px; align-items: center; justify-content: space-between; }
    .search-box { position: relative; flex: 1; min-width: 260px; }
    .search-box input {
      width: 100%; padding: 15px 50px 15px 20px; border-radius: 14px;
      background: rgba(255,255,255,.04); border: 1px solid var(--border);
      color: var(--text); font-family: 'Tajawal', sans-serif; font-size: 1.05rem; outline: none;
      transition: all .3s var(--ease);
    }
    .search-box input:focus { border-color: var(--cyan); box-shadow: 0 0 25px rgba(0,240,255,.2); }
    .search-box span { position: absolute; top: 50%; right: 18px; transform: translateY(-50%); color: var(--cyan); }
    .filters { display: flex; gap: 8px; flex-wrap: wrap; }
    .filter-btn {
      padding: 10px 18px; border-radius: 12px; cursor: pointer;
      background: rgba(255,255,255,.04); border: 1px solid rgba(255,255,255,.1);
      color: var(--muted); font-family: 'Cairo', sans-serif; font-weight: 700; transition: all .3s var(--ease);
    }
    .filter-btn.active, .filter-btn:hover { color: var(--cyan); border-color: var(--cyan); background: rgba(0,240,255,.08); }
    .enc-list { display: grid; gap: 14px; }
    .enc-item { overflow: hidden; }
    .enc-head {
      width: 100%; display: flex; justify-content: space-between; align-items: center; gap: 14px;
      padding: 20px 24px; background: none; border: none; color: var(--text); cursor: pointer;
      font-family: 'Cairo', sans-serif; font-size: 1.05rem; font-weight: 700; text-align: right;
    }
    .enc-head:hover { color: var(--cyan); }
    .enc-body { max-height: 0; overflow: hidden; transition: max-height .5s ease; padding: 0 24px; color: var(--muted); }
    .enc-item.open .enc-body { max-height: 600px; padding: 0 24px 24px; }
    .enc-body .ans { color: var(--emerald); font-weight: 700; margin-bottom: 8px; }
    .enc-body .benefit { color: var(--gold); margin-top: 8px; }
    .arrow { transition: transform .3s; color: var(--cyan); }
    .enc-item.open .arrow { transform: rotate(180deg); }
    .empty-msg { text-align: center; color: var(--muted); padding: 40px; }

    /* ===== TIPS & ABOUT ===== */
    .tips-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 22px; }
    .tip-card { padding: 30px; transition: all .35s var(--ease); }
    .tip-card:hover { transform: translateY(-8px); border-color: var(--emerald); }
    .tip-card .n { font-family: 'Cairo', sans-serif; font-size: 2.2rem; font-weight: 900; color: rgba(16,185,129,.35); }
    .tip-card h3 { font-size: 1.2rem; margin: 8px 0 10px; color: var(--emerald); }
    .tip-card p { color: var(--muted); }
    .about-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 26px; }
    .about-card { padding: 34px; }
    .about-card h3 { color: var(--gold); margin-bottom: 12px; font-size: 1.3rem; }
    .about-card p, .about-card li { color: var(--muted); }
    .about-card ul { padding-right: 20px; margin-top: 8px; }
    .about-card li { margin-bottom: 6px; }

    footer { padding: 40px 0; border-top: 1px solid var(--border); text-align: center; color: var(--muted); background: rgba(6,9,19,.6); }
    footer .gradient-text { font-family: 'Cairo', sans-serif; font-weight: 900; font-size: 1.2rem; }

    .toast {
      position: fixed; bottom: 28px; left: 50%;
      transform: translateX(-50%) translateY(140px);
      padding: 14px 26px; border-radius: 14px;
      background: rgba(11,16,32,.95);
      border: 1px solid var(--cyan); color: var(--text);
      z-index: 2000;
      transition: transform .4s var(--ease);
      box-shadow: 0 0 30px rgba(0,240,255,.25);
    }
    .toast.show { transform: translateX(-50%) translateY(0); }

    .reveal { opacity: 0; transform: translateY(40px); transition: opacity .8s ease, transform .8s ease; }
    .reveal.visible { opacity: 1; transform: none; }

    /* ===== RESPONSIVE ===== */
    @media (max-width: 960px) {
      .hero-grid { grid-template-columns: 1fr; text-align: center; }
      .hero-actions { justify-content: center; }
      .hero p.lead { margin-inline: auto; }
      .hero-visual { min-height: 320px; }
      .levels-grid, .tips-grid, .about-grid { grid-template-columns: 1fr; }
      .stats { grid-template-columns: 1fr; }
      .menu-toggle { display: inline-grid; place-items: center; }
      .nav-links {
        position: absolute; top: 100%; inset-inline: 0; margin-top: 10px;
        flex-direction: column; padding: 14px;
        background: rgba(6,9,19,.97); border: 1px solid var(--border); border-radius: 16px;
        display: none;
      }
      .nav-links.open { display: flex; }
      .certificate { aspect-ratio: auto; padding: 40px 26px; }
    }
    @media (max-width: 600px) {
      section { padding: 100px 0 50px; }
      .quiz-wrapper, .results-wrapper { padding: 22px; }
      .result-stats { grid-template-columns: 1fr; }
      .cert-bottom { flex-direction: column; }
      .option { font-size: 1rem; padding: 15px; }
    }

    /* ===== PRINT (شهادة PDF) ===== */
    @media print {
      body { background: #fff; }
      body::before, body::after, .navbar, footer, section:not(#certificate-section), .toast { display: none !important; }
      #certificate-section { display: block !important; padding: 0 !important; }
      .certificate { box-shadow: none; background: #fff; color: #000; border-color: #b45309; }
      .certificate .cert-title, .cert-top small, .cert-top h2, .cert-name, .cert-desc, .cert-bottom div, .cert-bottom b { color: #000 !important; text-shadow: none; }
      .cert-form, .cert-actions, .section-title { display: none !important; }
    }
  </style>
</head>
<body>

  <!-- ===== NAVBAR ===== -->
  <nav class="navbar" id="navbar">
    <div class="container nav-inner">
      <a href="#home" class="logo">
        <span class="logo-icon">
          <svg viewBox="0 0 24 24"><path d="M12 2l8 4v6c0 5-3.5 9-8 10-4.5-1-8-5-8-10V6l8-4z"/></svg>
        </span>
        <span class="gradient-text">درع السيبر</span>
      </a>
      <ul class="nav-links" id="navLinks">
        <li><a href="#home" class="active">الرئيسية</a></li>
        <li><a href="#levels">اختبر مستواك</a></li>
        <li><a href="#encyclopedia">موسوعة الأسئلة</a></li>
        <li><a href="#tips">نصائح الحماية</a></li>
        <li><a href="#about">عن المنصة</a></li>
      </ul>
      <button class="menu-toggle" id="menuToggle" aria-label="القائمة">☰</button>
    </div>
  </nav>

  <!-- ===== HERO ===== -->
  <section id="home" class="hero">
    <div class="container hero-grid">
      <div class="reveal visible">
        <span class="hero-badge"><span class="pulse-dot"></span> منصة تقييم سيبراني عربية</span>
        <h1>
          <span class="gradient-text">قيّم مستواك في الأمن السيبراني.. واكتشف مدى جاهزيتك لمواجهة التهديدات الرقمية</span>
        </h1>
        <p class="lead">اختبارات تفاعلية بثلاثة مستويات، مع شرح فوري لكل إجابة، وشهادة تقييم تحمل اسمك وتُحفظ بصيغة PDF.</p>
        <div class="hero-actions">
          <a href="#levels" class="btn">ابدأ الاختبار الآن</a>
          <a href="#encyclopedia" class="btn btn-outline">تصفح الموسوعة</a>
        </div>
      </div>
      <div class="hero-visual">
        <div class="ring r1"></div>
        <div class="ring r2"></div>
        <div class="shield-orb">
          <svg viewBox="0 0 24 24"><path d="M12 2l8 4v6c0 5-3.5 9-8 10-4.5-1-8-5-8-10V6l8-4z"/><path d="M9 12l2 2 4-4"/></svg>
        </div>
      </div>
    </div>
    <div class="container stats">
      <div class="glass stat reveal">
        <div class="num" data-target="300">0</div>
        <div class="label">سؤال تخصصي (الهدف الإجمالي)</div>
      </div>
      <div class="glass stat reveal">
        <div class="num" data-target="3">0</div>
        <div class="label">مستويات احترافية</div>
      </div>
      <div class="glass stat reveal">
        <div class="num" data-target="1">0</div>
        <div class="label">شهادة تقييم فورية</div>
      </div>
    </div>
  </section>

  <!-- ===== LEVELS ===== -->
  <section id="levels">
    <div class="container">
      <div class="section-title reveal">
        <span class="eyebrow">اختر مسارك</span>
        <h2>ثلاثة مسارات مستقلة</h2>
        <p>كل مستوى يحتوي على 100 سؤال، واختيارك لا يؤثر على المستويات الأخرى.</p>
      </div>
      <div class="levels-grid">
        <div class="glass level-card reveal" data-level="easy">
          <div class="level-icon">
            <svg viewBox="0 0 24 24"><path d="M12 3l8 3v6c0 5-3.5 8-8 9-4.5-1-8-4-8-9V6l8-3z"/></svg>
          </div>
          <h3>المستوى السهل</h3>
          <div class="subtitle">أساسيات الحماية والوعي الرقمي</div>
          <p>مناسب للمستخدمين الجدد: حماية الحسابات والهواتف وكلمات المرور.</p>
          <div class="level-meta"><span>الأسئلة المتاحة</span><span class="count" data-count="easy">0 / 100</span></div>
          <div class="progress-mini"><span data-bar="easy"></span></div>
          <button class="btn" data-start="easy">ابدأ المستوى السهل</button>
        </div>
        <div class="glass level-card reveal" data-level="medium">
          <div class="level-icon">
            <svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="9"/><path d="M12 7v5l3 2"/></svg>
          </div>
          <h3>المستوى المتوسط</h3>
          <div class="subtitle">تحليل التهديدات والتصيد والخصوصية</div>
          <p>موجه للمتقدمين وأصحاب المشاريع والتجارة الإلكترونية.</p>
          <div class="level-meta"><span>الأسئلة المتاحة</span><span class="count" data-count="medium">0 / 100</span></div>
          <div class="progress-mini"><span data-bar="medium"></span></div>
          <button class="btn" data-start="medium">ابدأ المستوى المتوسط</button>
        </div>
        <div class="glass level-card reveal" data-level="hard">
          <div class="level-icon">
            <svg viewBox="0 0 24 24"><rect x="5" y="11" width="14" height="10" rx="2"/><path d="M8 11V7a4 4 0 018 0v4"/></svg>
          </div>
          <h3>المستوى الصعب</h3>
          <div class="subtitle">الاختراق الأخلاقي والشبكات والتشفير</div>
          <p>للمتخصصين والمهتمين بالجانب التقني العميق.</p>
          <div class="level-meta"><span>الأسئلة المتاحة</span><span class="count" data-count="hard">0 / 100</span></div>
          <div class="progress-mini"><span data-bar="hard"></span></div>
          <button class="btn" data-start="hard">ابدأ المستوى الصعب</button>
        </div>
      </div>
      <div class="glass options-bar reveal">
        <label><input type="checkbox" id="trainingMode"> وضع التدريب (بدون مؤقت)</label>
        <label><input type="checkbox" id="showTimer" checked> تفعيل المؤقت (30 ثانية لكل سؤال)</label>
      </div>
    </div>
  </section>

  <!-- ===== QUIZ ===== -->
  <section id="quiz" class="hidden">
    <div class="container">
      <div class="glass quiz-wrapper">
        <div class="quiz-header">
          <span class="quiz-level-tag" id="quizLevelTag">المستوى</span>
          <span class="question-counter" id="questionCounter">1 / 1</span>
          <div class="timer-box" id="timerBox">
            <span>⏱</span><span id="timerText">30</span><span>ثانية</span>
          </div>
        </div>
        <div class="progress-track"><div class="progress-fill" id="progressFill"></div></div>

        <div class="glass question-card">
          <div class="question-meta">
            <span class="chip" id="qLevelChip">سهل</span>
            <span class="chip" id="qIdChip">#1</span>
          </div>
          <div class="question-text" id="questionText"></div>
          <div class="options" id="optionsBox"></div>
          <div class="feedback hidden" id="feedbackBox"></div>
        </div>

        <div class="quiz-actions">
          <div class="group">
            <button class="btn btn-ghost" id="pauseBtn">إيقاف مؤقت</button>
            <button class="btn btn-ghost" id="skipBtn">تخطي</button>
          </div>
          <div class="group">
            <button class="btn btn-outline" id="finishBtn">إنهاء وعرض النتيجة</button>
            <button class="btn" id="nextBtn" disabled>السؤال التالي</button>
          </div>
        </div>
        <p class="pause-note">اختصارات لوحة المفاتيح: 1 إلى 4 لاختيار الإجابة، و Enter للانتقال للسؤال التالي.</p>
      </div>
    </div>
  </section>

  <!-- ===== RESULTS ===== -->
  <section id="results" class="hidden">
    <div class="container">
      <div class="glass results-wrapper">
        <div class="score-hero">
          <div class="score-ring">
            <svg viewBox="0 0 200 200">
              <defs>
                <linearGradient id="grad" x1="0%" y1="0%" x2="100%" y2="0%">
                  <stop offset="0%" stop-color="#00f0ff"/>
                  <stop offset="100%" stop-color="#10b981"/>
                </linearGradient>
              </defs>
              <circle class="track" cx="100" cy="100" r="88" fill="none" stroke-width="14"/>
              <circle class="bar" id="scoreBar" cx="100" cy="100" r="88" fill="none" stroke-width="14"
                stroke-dasharray="552.92" stroke-dashoffset="552.92"/>
            </svg>
            <div class="score-center">
              <div class="pct" id="scorePct">0%</div>
              <small id="scoreRaw">0 من 0</small>
            </div>
          </div>
          <div class="rank-box">
            <div class="rank-badge" id="rankBadge">مستكشف رقمي</div>
            <h3 id="resultTitle">نتيجتك النهائية</h3>
            <p id="resultLevel" style="color:var(--muted)"></p>
            <div class="result-stats">
              <div><b id="statCorrect" style="color:var(--emerald)">0</b><span>إجابات صحيحة</span></div>
              <div><b id="statWrong" style="color:var(--danger)">0</b><span>إجابات خاطئة</span></div>
              <div><b id="statSkipped" style="color:var(--gold)">0</b><span>أسئلة متخطاة</span></div>
            </div>
          </div>
        </div>
        <div class="results-actions">
          <button class="btn btn-outline" id="reviewBtn">مراجعة الأخطاء</button>
          <button class="btn btn-gold" id="certBtn">إنشاء الشهادة</button>
          <button class="btn btn-ghost" id="retryBtn">إعادة الاختبار</button>
        </div>
        <div class="review-list hidden" id="reviewList"></div>
      </div>
    </div

