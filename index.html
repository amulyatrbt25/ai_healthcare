<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>AI Health Risk Assessment</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700;800&family=Nunito:wght@400;600;700&display=swap" rel="stylesheet">
  <!-- EmailJS SDK for sending real emails from the browser -->
  <!-- EmailJS called via fetch API directly - no SDK needed -->
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    :root {
      --green:   #2ECC71;
      --teal:    #1ABC9C;
      --blue:    #3498DB;
      --purple:  #9B59B6;
      --orange:  #E67E22;
      --red:     #E74C3C;
      --dark:    #1a1a2e;
      --dark2:   #16213e;
      --card:    #0f3460;
      --white:   #ffffff;
      --text:    #e0e6f0;
      --muted:   #8899aa;
      --radius:  14px;
      --shadow:  0 8px 32px rgba(0,0,0,0.35);
    }

    html { scroll-behavior: smooth; }

    body {
      font-family: 'Nunito', sans-serif;
      background: var(--dark);
      color: var(--text);
      min-height: 100vh;
      line-height: 1.6;
    }

    .page {
      display: none;
      min-height: 100vh;
      background: linear-gradient(135deg, #1a1a2e 0%, #16213e 40%, #0f3460 100%);
    }
    .page.active { display: block; }

    /* ── Navbar ── */
    .navbar {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 18px 48px;
      background: rgba(255,255,255,0.04);
      backdrop-filter: blur(10px);
      border-bottom: 1px solid rgba(255,255,255,0.07);
      position: sticky; top: 0; z-index: 100;
    }
    .nav-logo {
      font-family: 'Poppins', sans-serif;
      font-weight: 800; font-size: 1.25rem;
      color: var(--white);
      display: flex; align-items: center; gap: 10px;
      cursor: pointer;
    }
    .nav-logo span { color: var(--green); }
    .nav-badge {
      background: linear-gradient(90deg, var(--green), var(--teal));
      color: var(--dark); font-size: 0.72rem;
      font-weight: 700; padding: 3px 10px;
      border-radius: 20px; letter-spacing: 0.5px;
    }

    /* ── Buttons ── */
    .btn {
      display: inline-flex; align-items: center; gap: 8px;
      padding: 14px 32px; border: none; border-radius: 50px;
      font-family: 'Poppins', sans-serif; font-size: 0.95rem;
      font-weight: 700; cursor: pointer; text-decoration: none;
      transition: all 0.3s ease;
    }
    .btn-primary {
      background: linear-gradient(135deg, var(--green), var(--teal));
      color: var(--dark);
      box-shadow: 0 4px 20px rgba(46,204,113,0.4);
    }
    .btn-primary:hover { transform: translateY(-3px); box-shadow: 0 8px 28px rgba(46,204,113,0.55); }
    .btn-secondary {
      background: rgba(255,255,255,0.08); color: var(--white);
      border: 1.5px solid rgba(255,255,255,0.18);
    }
    .btn-secondary:hover { background: rgba(255,255,255,0.14); transform: translateY(-2px); }

    /* ─────────── HOME PAGE ─────────── */
    .hero {
      display: flex; flex-direction: column; align-items: center;
      justify-content: center; text-align: center;
      padding: 90px 24px 60px; position: relative; overflow: hidden;
    }
    .hero::before {
      content: ''; position: absolute;
      width: 600px; height: 600px;
      background: radial-gradient(circle, rgba(46,204,113,0.12) 0%, transparent 70%);
      top: -100px; left: 50%; transform: translateX(-50%);
      pointer-events: none;
    }
    .hero-icon { font-size: 4.5rem; margin-bottom: 20px; animation: pulse 2.5s ease-in-out infinite; }
    @keyframes pulse { 0%,100%{transform:scale(1)} 50%{transform:scale(1.08)} }
    .hero h1 {
      font-family: 'Poppins', sans-serif;
      font-size: clamp(1.8rem, 4vw, 3.2rem); font-weight: 800;
      color: var(--white); line-height: 1.2; max-width: 780px; margin-bottom: 18px;
    }
    .hero h1 .highlight {
      background: linear-gradient(90deg, var(--green), var(--teal), var(--blue));
      -webkit-background-clip: text; -webkit-text-fill-color: transparent; background-clip: text;
    }
    .hero p { font-size: 1.1rem; color: var(--muted); max-width: 580px; margin-bottom: 36px; }

    .features {
      display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 20px; max-width: 1100px; margin: 0 auto 60px; padding: 0 24px;
    }
    .feature-card {
      background: rgba(255,255,255,0.04); border: 1px solid rgba(255,255,255,0.08);
      border-radius: var(--radius); padding: 28px 22px; text-align: center;
      transition: transform 0.25s, border-color 0.25s;
    }
    .feature-card:hover { transform: translateY(-5px); border-color: rgba(46,204,113,0.35); }
    .feature-card .icon { font-size: 2.4rem; margin-bottom: 14px; }
    .feature-card h3 { font-family: 'Poppins', sans-serif; font-size: 1.05rem; font-weight: 700; color: var(--white); margin-bottom: 8px; }
    .feature-card p  { font-size: 0.88rem; color: var(--muted); }

    .section-title { text-align: center; margin-bottom: 40px; padding: 0 24px; }
    .section-title h2 { font-family: 'Poppins', sans-serif; font-size: 1.8rem; font-weight: 700; color: var(--white); margin-bottom: 8px; }
    .section-title p  { color: var(--muted); font-size: 0.95rem; }

    .steps {
      display: flex; justify-content: center; gap: 24px;
      flex-wrap: wrap; max-width: 900px; margin: 0 auto 60px; padding: 0 24px;
    }
    .step {
      display: flex; align-items: flex-start; gap: 16px;
      background: rgba(255,255,255,0.04); border: 1px solid rgba(255,255,255,0.07);
      border-radius: var(--radius); padding: 22px 20px; max-width: 260px;
    }
    .step-num {
      background: linear-gradient(135deg, var(--green), var(--teal));
      color: var(--dark); font-family: 'Poppins', sans-serif;
      font-weight: 800; font-size: 1.1rem;
      width: 40px; height: 40px; border-radius: 50%;
      display: flex; align-items: center; justify-content: center; flex-shrink: 0;
    }
    .step-text h4 { font-family: 'Poppins', sans-serif; font-weight: 700; color: var(--white); margin-bottom: 4px; font-size: 0.95rem; }
    .step-text p  { font-size: 0.83rem; color: var(--muted); }

    /* ─────────── FORM PAGE ─────────── */
    .form-page { padding: 40px 24px 80px; }
    .form-container {
      max-width: 860px; margin: 0 auto;
      background: rgba(255,255,255,0.03);
      border: 1px solid rgba(255,255,255,0.08);
      border-radius: 20px; padding: 40px 44px;
    }
    .form-header { text-align: center; margin-bottom: 36px; }
    .form-header h2 { font-family: 'Poppins', sans-serif; font-size: 1.9rem; font-weight: 700; color: var(--white); margin-bottom: 8px; }
    .form-header p  { color: var(--muted); font-size: 0.95rem; }

    .progress-bar-wrap { background: rgba(255,255,255,0.08); border-radius: 10px; height: 8px; margin: 0 0 36px; overflow: hidden; }
    .progress-bar-fill { height: 100%; background: linear-gradient(90deg, var(--green), var(--teal)); border-radius: 10px; transition: width 0.4s ease; }

    .form-section { margin-bottom: 32px; padding-bottom: 28px; border-bottom: 1px solid rgba(255,255,255,0.07); }
    .form-section:last-of-type { border-bottom: none; }

    .section-label {
      display: flex; align-items: center; gap: 10px;
      font-family: 'Poppins', sans-serif; font-weight: 700; font-size: 1rem;
      color: var(--green); margin-bottom: 20px;
      text-transform: uppercase; letter-spacing: 0.8px;
    }
    .section-label span { font-size: 1.4rem; }

    .form-row { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 18px; }
    .form-group { display: flex; flex-direction: column; gap: 6px; }
    .form-group label { font-size: 0.85rem; font-weight: 600; color: var(--text); letter-spacing: 0.3px; }
    .form-group input, .form-group select {
      background: rgba(255,255,255,0.06);
      border: 1.5px solid rgba(255,255,255,0.12);
      border-radius: 10px; color: var(--white);
      font-family: 'Nunito', sans-serif; font-size: 0.95rem;
      padding: 11px 14px; transition: border-color 0.25s, box-shadow 0.25s;
      outline: none; -webkit-appearance: none;
    }
    .form-group input::placeholder { color: var(--muted); }
    .form-group input:focus, .form-group select:focus {
      border-color: var(--green); box-shadow: 0 0 0 3px rgba(46,204,113,0.18);
    }
    .form-group select option { background: var(--dark2); color: var(--white); }
    .form-hint { font-size: 0.75rem; color: var(--muted); margin-top: 1px; }
    .form-actions { display: flex; justify-content: center; gap: 16px; margin-top: 36px; flex-wrap: wrap; }

    /* ─────────── REMINDER SECTION ─────────── */
    .reminder-box {
      background: linear-gradient(135deg, rgba(52,152,219,0.12), rgba(46,204,113,0.08));
      border: 1px solid rgba(52,152,219,0.3);
      border-radius: 16px; padding: 28px 32px; margin-bottom: 32px;
    }
    .reminder-box .reminder-title {
      font-family: 'Poppins', sans-serif; font-weight: 700; font-size: 1rem;
      color: var(--blue); display: flex; align-items: center; gap: 10px;
      margin-bottom: 6px; text-transform: uppercase; letter-spacing: 0.8px;
    }
    .reminder-box .reminder-desc { font-size: 0.85rem; color: var(--muted); margin-bottom: 20px; }

    .reminder-tabs {
      display: flex; gap: 10px; margin-bottom: 20px; flex-wrap: wrap;
    }
    .rtab {
      padding: 8px 22px; border-radius: 50px; font-family: 'Poppins', sans-serif;
      font-weight: 600; font-size: 0.85rem; cursor: pointer;
      border: 1.5px solid rgba(255,255,255,0.15);
      background: rgba(255,255,255,0.05); color: var(--muted);
      transition: all 0.2s;
    }
    .rtab.active { background: var(--blue); color: var(--white); border-color: var(--blue); }

    .rtab-panel { display: none; }
    .rtab-panel.active { display: block; }

    .reminder-freq {
      display: flex; gap: 10px; flex-wrap: wrap; margin-top: 14px;
    }
    .freq-btn {
      padding: 7px 18px; border-radius: 50px;
      border: 1.5px solid rgba(255,255,255,0.15);
      background: rgba(255,255,255,0.05); color: var(--muted);
      font-family: 'Poppins', sans-serif; font-weight: 600; font-size: 0.8rem;
      cursor: pointer; transition: all 0.2s;
    }
    .freq-btn.selected { background: rgba(46,204,113,0.2); color: var(--green); border-color: var(--green); }

    .reminder-notice {
      margin-top: 16px; padding: 12px 16px;
      background: rgba(52,152,219,0.1); border-radius: 10px;
      border-left: 3px solid var(--blue);
      font-size: 0.82rem; color: var(--muted); line-height: 1.6;
    }
    .reminder-notice strong { color: var(--blue); }

    /* ─────────── RESULT PAGE ─────────── */
    .result-page { padding: 40px 24px 80px; }
    .result-container { max-width: 920px; margin: 0 auto; }
    .result-header { text-align: center; margin-bottom: 36px; }
    .result-header h2 { font-family: 'Poppins', sans-serif; font-size: 2rem; font-weight: 800; color: var(--white); margin-bottom: 8px; }
    .result-header p { color: var(--muted); }

    .summary-cards {
      display: grid; grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
      gap: 18px; margin-bottom: 28px;
    }
    .s-card {
      background: rgba(255,255,255,0.04); border: 1px solid rgba(255,255,255,0.09);
      border-radius: var(--radius); padding: 22px 16px; text-align: center;
      transition: transform 0.2s;
    }
    .s-card:hover { transform: translateY(-3px); }
    .s-card .s-icon  { font-size: 2rem; margin-bottom: 10px; }
    .s-card .s-label { font-size: 0.78rem; color: var(--muted); text-transform: uppercase; letter-spacing: 0.6px; margin-bottom: 6px; }
    .s-card .s-value { font-family: 'Poppins', sans-serif; font-size: 1.7rem; font-weight: 800; color: var(--white); }
    .s-card .s-sub   { font-size: 0.78rem; color: var(--muted); margin-top: 3px; }

    .risk-section {
      background: rgba(255,255,255,0.03); border: 1px solid rgba(255,255,255,0.08);
      border-radius: 18px; padding: 36px 40px; margin-bottom: 24px; text-align: center;
    }
    .risk-section h3 {
      font-family: 'Poppins', sans-serif; font-size: 1.05rem; font-weight: 700;
      color: var(--muted); text-transform: uppercase; letter-spacing: 1px; margin-bottom: 20px;
    }
    .gauge-wrap { position: relative; display: inline-block; margin-bottom: 20px; }
    .gauge-svg  { width: 220px; height: 130px; }
    .gauge-score {
      position: absolute; bottom: 10px; left: 50%; transform: translateX(-50%);
      font-family: 'Poppins', sans-serif; font-size: 2.8rem; font-weight: 800;
      color: var(--white); white-space: nowrap;
    }
    .gauge-score span { font-size: 1.1rem; color: var(--muted); vertical-align: middle; }
    .risk-badge {
      display: inline-block; padding: 8px 28px; border-radius: 50px;
      font-family: 'Poppins', sans-serif; font-weight: 700; font-size: 1.1rem; letter-spacing: 0.5px;
    }
    .risk-low       { background:rgba(46,204,113,0.18);  color:#2ECC71; border:1.5px solid #2ECC71; }
    .risk-mild      { background:rgba(241,196,15,0.18);  color:#F1C40F; border:1.5px solid #F1C40F; }
    .risk-moderate  { background:rgba(230,126,34,0.18);  color:#E67E22; border:1.5px solid #E67E22; }
    .risk-high      { background:rgba(231,76,60,0.18);   color:#E74C3C; border:1.5px solid #E74C3C; }
    .risk-very-high { background:rgba(155,89,182,0.18);  color:#9B59B6; border:1.5px solid #9B59B6; }

    .breakdown-section, .suggestions-section {
      background: rgba(255,255,255,0.03); border: 1px solid rgba(255,255,255,0.08);
      border-radius: 18px; padding: 30px 36px; margin-bottom: 24px;
    }
    .breakdown-section h3, .suggestions-section h3 {
      font-family: 'Poppins', sans-serif; font-size: 1rem; font-weight: 700;
      color: var(--muted); text-transform: uppercase; letter-spacing: 1px; margin-bottom: 22px;
    }
    .factor-row { display: flex; align-items: center; gap: 14px; margin-bottom: 14px; }
    .factor-label { width: 150px; font-size: 0.85rem; color: var(--text); flex-shrink: 0; font-weight: 600; }
    .factor-bar-bg { flex: 1; background: rgba(255,255,255,0.07); border-radius: 8px; height: 10px; overflow: hidden; }
    .factor-bar-fill { height: 100%; border-radius: 8px; transition: width 1s ease; }
    .factor-pts { font-family: 'Poppins', sans-serif; font-size: 0.88rem; font-weight: 700; color: var(--white); width: 40px; text-align: right; }

    .suggestion-item {
      display: flex; align-items: flex-start; gap: 14px;
      padding: 14px 16px; background: rgba(255,255,255,0.03);
      border-radius: 10px; margin-bottom: 12px;
      border-left: 3px solid var(--green); transition: background 0.2s;
    }
    .suggestion-item:hover { background: rgba(255,255,255,0.06); }
    .sug-icon { font-size: 1.5rem; flex-shrink: 0; }
    .sug-text p { font-size: 0.9rem; color: var(--text); }
    .sug-text strong { color: var(--white); }

    .result-actions { display: flex; justify-content: center; gap: 16px; flex-wrap: wrap; }

    /* ─────────── REMINDER SUMMARY (result page) ─────────── */
    .reminder-summary-card {
      background: linear-gradient(135deg, rgba(52,152,219,0.1), rgba(46,204,113,0.06));
      border: 1px solid rgba(52,152,219,0.25);
      border-radius: 18px; padding: 28px 36px; margin-bottom: 24px;
    }
    .reminder-summary-card h3 {
      font-family: 'Poppins', sans-serif; font-size: 1rem; font-weight: 700;
      color: var(--blue); text-transform: uppercase; letter-spacing: 1px; margin-bottom: 16px;
    }
    .reminder-summary-card p { font-size: 0.9rem; color: var(--text); margin-bottom: 6px; }
    .reminder-summary-card .tag {
      display: inline-block; padding: 4px 14px; border-radius: 20px;
      font-size: 0.78rem; font-weight: 700; margin: 4px 4px 0 0;
    }
    .tag-email { background: rgba(52,152,219,0.2); color: var(--blue); border: 1px solid var(--blue); }

    .tag-none  { background: rgba(255,255,255,0.08); color: var(--muted); border: 1px solid rgba(255,255,255,0.15); }

    /* ─────────── MODAL / TOAST ─────────── */
    .toast {
      position: fixed; bottom: 30px; left: 50%; transform: translateX(-50%) translateY(80px);
      background: rgba(30,40,60,0.97); border: 1px solid rgba(255,255,255,0.12);
      border-radius: 12px; padding: 14px 28px;
      font-family: 'Poppins', sans-serif; font-size: 0.9rem; font-weight: 600;
      color: var(--white); box-shadow: 0 8px 30px rgba(0,0,0,0.4);
      transition: transform 0.4s ease, opacity 0.4s ease;
      opacity: 0; z-index: 999; text-align: center;
    }
    .toast.show { transform: translateX(-50%) translateY(0); opacity: 1; }

    footer {
      text-align: center; padding: 28px;
      border-top: 1px solid rgba(255,255,255,0.07);
      color: var(--muted); font-size: 0.85rem;
    }
    footer strong { color: var(--green); }
    .disclaimer {
      text-align: center; padding: 16px; font-size: 0.78rem; color: var(--muted); margin-top: 10px;
    }


    /* ─────────── RISK SCORE EXPLANATION ─────────── */
    .risk-explain-section {
      background: rgba(255,255,255,0.03);
      border: 1px solid rgba(255,255,255,0.08);
      border-radius: var(--radius); padding: 28px 30px;
      margin-bottom: 24px;
    }
    .risk-explain-section h3 {
      font-family: 'Poppins', sans-serif; font-size: 1rem;
      font-weight: 700; color: var(--white); margin-bottom: 20px;
      display: flex; align-items: center; gap: 10px;
    }

    /* Score hero row */
    .re-hero {
      display: flex; align-items: center; gap: 24px;
      background: rgba(255,255,255,0.04); border-radius: 14px;
      padding: 20px 24px; margin-bottom: 24px; flex-wrap: wrap;
    }
    .re-score-circle {
      width: 90px; height: 90px; border-radius: 50%;
      display: flex; flex-direction: column;
      align-items: center; justify-content: center;
      font-family: 'Poppins', sans-serif; flex-shrink: 0;
      border: 4px solid; position: relative;
    }
    .re-score-circle .re-num {
      font-size: 1.8rem; font-weight: 800; line-height: 1;
    }
    .re-score-circle .re-denom {
      font-size: 0.7rem; color: var(--muted); font-weight: 600;
    }
    .re-hero-text h4 {
      font-family: 'Poppins', sans-serif; font-size: 1.05rem;
      font-weight: 700; margin-bottom: 6px;
    }
    .re-hero-text p {
      font-size: 0.88rem; color: var(--muted); line-height: 1.6;
      max-width: 480px;
    }

    /* Risk bands */
    .re-bands { margin-bottom: 24px; }
    .re-bands-title {
      font-size: 0.8rem; font-weight: 700; color: var(--muted);
      text-transform: uppercase; letter-spacing: 0.6px; margin-bottom: 12px;
    }
    .re-band-row {
      display: flex; align-items: center; gap: 12px;
      padding: 10px 14px; border-radius: 10px; margin-bottom: 6px;
      border: 1px solid rgba(255,255,255,0.06);
      transition: background 0.2s;
    }
    .re-band-row.active-band {
      border-color: rgba(255,255,255,0.2);
      background: rgba(255,255,255,0.07);
    }
    .re-band-dot {
      width: 12px; height: 12px; border-radius: 50%; flex-shrink: 0;
    }
    .re-band-label {
      font-family: 'Poppins', sans-serif; font-size: 0.82rem;
      font-weight: 700; width: 80px; flex-shrink: 0;
    }
    .re-band-range {
      font-size: 0.78rem; color: var(--muted); width: 70px; flex-shrink: 0;
    }
    .re-band-desc { font-size: 0.8rem; color: var(--text); line-height: 1.4; }
    .re-band-you {
      margin-left: auto; font-size: 0.72rem; font-weight: 700;
      background: rgba(255,255,255,0.1); border-radius: 20px;
      padding: 3px 10px; white-space: nowrap; flex-shrink: 0;
    }

    /* Contributing factors grid */
    .re-factors-title {
      font-size: 0.8rem; font-weight: 700; color: var(--muted);
      text-transform: uppercase; letter-spacing: 0.6px; margin-bottom: 12px;
    }
    .re-factors-grid {
      display: grid; grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
      gap: 10px; margin-bottom: 24px;
    }
    .re-factor-card {
      background: rgba(255,255,255,0.04); border-radius: 12px;
      padding: 14px 16px; border: 1px solid rgba(255,255,255,0.07);
      transition: transform 0.2s, border-color 0.2s;
    }
    .re-factor-card:hover { transform: translateY(-2px); border-color: rgba(255,255,255,0.15); }
    .re-factor-card .rfc-top {
      display: flex; justify-content: space-between; align-items: center;
      margin-bottom: 8px;
    }
    .re-factor-card .rfc-name {
      font-size: 0.8rem; font-weight: 700; color: var(--text);
    }
    .re-factor-card .rfc-pts {
      font-family: 'Poppins', sans-serif; font-size: 0.78rem;
      font-weight: 700; color: var(--muted);
    }
    .re-factor-card .rfc-bar-bg {
      height: 5px; background: rgba(255,255,255,0.08);
      border-radius: 10px; overflow: hidden;
    }
    .re-factor-card .rfc-bar-fill {
      height: 100%; border-radius: 10px; transition: width 0.8s ease;
    }
    .re-factor-card .rfc-impact {
      font-size: 0.72rem; color: var(--muted); margin-top: 6px;
    }

    /* What score means */
    .re-what-box {
      border-radius: 14px; padding: 18px 20px;
      border-left: 4px solid;
    }
    .re-what-box h4 {
      font-family: 'Poppins', sans-serif; font-size: 0.9rem;
      font-weight: 700; margin-bottom: 10px;
    }
    .re-what-box ul {
      list-style: none; padding: 0; margin: 0;
    }
    .re-what-box ul li {
      font-size: 0.85rem; color: var(--text); padding: 5px 0;
      display: flex; align-items: flex-start; gap: 8px; line-height: 1.5;
    }
    .re-what-box ul li span.bullet { flex-shrink: 0; }

    @media (max-width: 640px) {
      .re-hero { flex-direction: column; align-items: flex-start; gap: 16px; }
      .re-factors-grid { grid-template-columns: 1fr 1fr; }
      .re-band-desc { display: none; }
    }
    /* ─────────── CONTACT PAGE ─────────── */
    .btn-nav-contact {
      background: rgba(52,152,219,0.15);
      border: 1.5px solid rgba(52,152,219,0.4);
      color: var(--blue);
      font-family: 'Poppins', sans-serif; font-size: 0.82rem;
      font-weight: 700; padding: 7px 18px; border-radius: 50px;
      cursor: pointer; transition: all 0.2s;
    }
    .btn-nav-contact:hover { background: rgba(52,152,219,0.28); transform: translateY(-1px); }

    .contact-page { padding: 50px 24px 90px; }
    .contact-container { max-width: 820px; margin: 0 auto; }

    .contact-hero {
      text-align: center; margin-bottom: 48px;
      position: relative;
    }
    .contact-hero::before {
      content: ''; position: absolute;
      width: 480px; height: 480px;
      background: radial-gradient(circle, rgba(52,152,219,0.1) 0%, transparent 70%);
      top: -60px; left: 50%; transform: translateX(-50%);
      pointer-events: none;
    }
    .contact-hero-icon { font-size: 3.8rem; margin-bottom: 16px; }
    .contact-hero h2 {
      font-family: 'Poppins', sans-serif; font-size: clamp(1.6rem,3.5vw,2.4rem);
      font-weight: 800; color: var(--white); margin-bottom: 12px; line-height: 1.2;
    }
    .contact-hero h2 .c-highlight {
      background: linear-gradient(90deg, var(--blue), var(--teal));
      -webkit-background-clip: text; -webkit-text-fill-color: transparent; background-clip: text;
    }
    .contact-hero p { color: var(--muted); font-size: 1rem; max-width: 520px; margin: 0 auto; }

    .contact-info-row {
      display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 16px; margin-bottom: 36px;
    }
    .contact-info-card {
      background: rgba(255,255,255,0.04); border: 1px solid rgba(255,255,255,0.08);
      border-radius: var(--radius); padding: 20px 18px; text-align: center;
      transition: transform 0.22s, border-color 0.22s;
    }
    .contact-info-card:hover { transform: translateY(-4px); border-color: rgba(52,152,219,0.35); }
    .contact-info-card .ci-icon { font-size: 2rem; margin-bottom: 10px; }
    .contact-info-card .ci-label {
      font-family: 'Poppins', sans-serif; font-size: 0.78rem;
      font-weight: 700; color: var(--muted); text-transform: uppercase;
      letter-spacing: 0.6px; margin-bottom: 5px;
    }
    .contact-info-card .ci-val { font-size: 0.9rem; color: var(--text); font-weight: 600; }

    .contact-form-card {
      background: rgba(255,255,255,0.03); border: 1px solid rgba(255,255,255,0.08);
      border-radius: 20px; padding: 40px 44px;
    }
    .contact-form-card .cf-header { margin-bottom: 28px; }
    .contact-form-card .cf-header h3 {
      font-family: 'Poppins', sans-serif; font-size: 1.25rem;
      font-weight: 700; color: var(--white); margin-bottom: 6px;
    }
    .contact-form-card .cf-header p { font-size: 0.88rem; color: var(--muted); }

    .cf-row { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 18px; margin-bottom: 18px; }
    .cf-group { display: flex; flex-direction: column; gap: 6px; }
    .cf-group label { font-size: 0.85rem; font-weight: 600; color: var(--text); letter-spacing: 0.3px; }
    .cf-group input,
    .cf-group select,
    .cf-group textarea {
      background: rgba(255,255,255,0.06);
      border: 1.5px solid rgba(255,255,255,0.12);
      border-radius: 10px; color: var(--white);
      font-family: 'Nunito', sans-serif; font-size: 0.95rem;
      padding: 11px 14px; transition: border-color 0.25s, box-shadow 0.25s;
      outline: none; -webkit-appearance: none; resize: vertical;
    }
    .cf-group input::placeholder,
    .cf-group textarea::placeholder { color: var(--muted); }
    .cf-group input:focus,
    .cf-group select:focus,
    .cf-group textarea:focus {
      border-color: var(--blue); box-shadow: 0 0 0 3px rgba(52,152,219,0.18);
    }
    .cf-group input.cf-error,
    .cf-group select.cf-error,
    .cf-group textarea.cf-error { border-color: var(--red); }
    .cf-group select option { background: var(--dark2); color: var(--white); }
    .cf-group textarea { min-height: 120px; }

    .cf-char-count {
      font-size: 0.73rem; color: var(--muted);
      text-align: right; margin-top: 3px;
    }

    .cf-actions { display: flex; justify-content: flex-end; gap: 14px; margin-top: 28px; flex-wrap: wrap; }

    .cf-status {
      margin-top: 18px; padding: 14px 18px; border-radius: 12px;
      font-family: 'Poppins', sans-serif; font-size: 0.88rem; font-weight: 600;
      display: none; align-items: center; gap: 10px;
    }
    .cf-status.success {
      display: flex;
      background: rgba(46,204,113,0.12); border: 1px solid rgba(46,204,113,0.35);
      color: var(--green);
    }
    .cf-status.error {
      display: flex;
      background: rgba(231,76,60,0.12); border: 1px solid rgba(231,76,60,0.35);
      color: var(--red);
    }
    .cf-status .cf-status-icon { font-size: 1.3rem; flex-shrink: 0; }

    .cf-sending-overlay {
      display: none; align-items: center; justify-content: center;
      gap: 12px; margin-top: 18px;
      font-family: 'Poppins', sans-serif; font-size: 0.88rem;
      color: var(--muted);
    }
    .cf-sending-overlay.active { display: flex; }
    .cf-spinner {
      width: 20px; height: 20px;
      border: 2.5px solid rgba(52,152,219,0.25);
      border-top-color: var(--blue);
      border-radius: 50%;
      animation: spin 0.8s linear infinite;
    }
    @keyframes spin { to { transform: rotate(360deg); } }

    .contact-privacy {
      margin-top: 24px; padding: 14px 18px;
      background: rgba(255,255,255,0.03); border-radius: 10px;
      border-left: 3px solid rgba(46,204,113,0.4);
      font-size: 0.8rem; color: var(--muted); line-height: 1.6;
    }
    .contact-privacy strong { color: var(--green); }

    @media (max-width: 640px) {
      .contact-form-card { padding: 26px 18px; }
      .cf-actions { justify-content: center; }
    }

    @media (max-width: 640px) {
      .navbar { padding: 14px 20px; }
      .form-container { padding: 28px 20px; }
      .risk-section, .breakdown-section, .suggestions-section, .reminder-summary-card { padding: 22px 18px; }
      .factor-label { width: 110px; font-size: 0.78rem; }
    }
  </style>
</head>
<body>

<!-- ═══════════════════════════════════════
     PAGE 1: HOME
════════════════════════════════════════ -->
<div id="page-home" class="page active">
  <nav class="navbar">
    <div class="nav-logo" onclick="showPage('home')">🩺 Health<span>AI</span></div>
    <div style="display:flex;align-items:center;gap:14px;">
      <button class="btn-nav-contact" onclick="showPage('contact')">💬 Contact</button>
      <span class="nav-badge">Mini Project</span>
    </div>
  </nav>

  <section class="hero">
    <div class="hero-icon">🧬</div>
    <h1>AI-Inspired<br/><span class="highlight">Personal Health Risk</span><br/>Assessment System</h1>
    <p>Answer 15 quick questions about your lifestyle and vitals. Get your BMI, personalised risk score, and actionable health tips — instantly.</p>
    <div style="display:flex;gap:14px;flex-wrap:wrap;justify-content:center;">
      <button class="btn btn-primary" onclick="showPage('form')">🚀 Start Assessment</button>
      <a href="#how-home" class="btn btn-secondary">Learn How It Works</a>
    </div>
  </section>

  <div class="section-title">
    <h2>What We Analyse</h2>
    <p>12 risk factors combined to give you a complete health picture</p>
  </div>
  <div class="features">
    <div class="feature-card"><div class="icon">⚖️</div><h3>BMI Calculation</h3><p>Instant Body Mass Index using your height and weight</p></div>
    <div class="feature-card"><div class="icon">🏃</div><h3>Activity Level</h3><p>Daily step count and exercise frequency analysis</p></div>
    <div class="feature-card"><div class="icon">😴</div><h3>Sleep Quality</h3><p>Sleep hours vs optimal range for your age group</p></div>
    <div class="feature-card"><div class="icon">💧</div><h3>Hydration</h3><p>Water intake adequacy check for your body weight</p></div>
    <div class="feature-card"><div class="icon">❤️</div><h3>Heart Rate</h3><p>Resting heart rate compared to healthy benchmarks</p></div>
    <div class="feature-card"><div class="icon">🧬</div><h3>Family History</h3><p>Inherited risk from diabetes, heart disease, or cancer</p></div>
    <div class="feature-card"><div class="icon">🚬</div><h3>Smoking & Alcohol</h3><p>Lifestyle habits that impact long-term health risk</p></div>
    <div class="feature-card"><div class="icon">🧠</div><h3>Stress & Screens</h3><p>Mental load and screen-time effects on wellbeing</p></div>
  </div>

  <section id="how-home">
    <div class="section-title"><h2>How It Works</h2><p>Three simple steps to your health risk report</p></div>
    <div class="steps">
      <div class="step"><div class="step-num">1</div><div class="step-text"><h4>Fill the Form</h4><p>Enter your basic details, lifestyle habits, and vitals in under 3 minutes.</p></div></div>
      <div class="step"><div class="step-num">2</div><div class="step-text"><h4>Set Reminders</h4><p>Enter your email so HealthAI can send you personalised daily health reminders.</p></div></div>
      <div class="step"><div class="step-num">3</div><div class="step-text"><h4>Get Your Report</h4><p>See your BMI, risk level, factor breakdown, and personalised suggestions.</p></div></div>
    </div>
  </section>

  <div style="text-align:center;padding:20px 24px 60px;">
    <button class="btn btn-primary" onclick="showPage('form')" style="font-size:1.1rem;padding:17px 44px;">✅ Take the Free Assessment</button>
    <br/><br/>
    <button class="btn btn-secondary" onclick="showPage('contact')" style="font-size:0.95rem;">💬 Contact / Feedback</button>
  </div>

  <footer><p>🎓 College Mini-Project &nbsp;|&nbsp; <strong>AI-Inspired Health Risk Assessment</strong> &nbsp;|&nbsp; For educational purposes only</p><p style="margin-top:6px;">Not a substitute for professional medical advice.</p></footer>
</div>


<!-- ═══════════════════════════════════════
     PAGE 2: FORM
════════════════════════════════════════ -->
<div id="page-form" class="page">
  <nav class="navbar">
    <div class="nav-logo" onclick="showPage('home')">🩺 Health<span>AI</span></div>
    <span class="nav-badge">Step 1 of 2</span>
  </nav>

  <main class="form-page">
    <div class="form-container">
      <div class="form-header">
        <h2>📋 Your Health Profile</h2>
        <p>Fill in all fields accurately for the best result. All data stays in your browser.</p>
      </div>
      <div class="progress-bar-wrap"><div class="progress-bar-fill" id="progressBar" style="width:0%"></div></div>

      <!-- Personal Info -->
      <div class="form-section">
        <div class="section-label"><span>👤</span> Personal Information</div>
        <div class="form-row">
          <div class="form-group"><label>Full Name</label><input type="text" id="name" placeholder="e.g. Arjun Kumar" maxlength="50"/></div>
          <div class="form-group"><label>Age (years)</label><input type="number" id="age" placeholder="18 – 100" min="1" max="120"/></div>
          <div class="form-group"><label>Gender</label>
            <select id="gender">
              <option value="">— Select —</option>
              <option value="male">Male</option>
              <option value="female">Female</option>
              <option value="other">Other / Prefer not to say</option>
            </select>
          </div>
        </div>
      </div>

      <!-- Body -->
      <div class="form-section">
        <div class="section-label"><span>📏</span> Body Measurements</div>
        <div class="form-row">
          <div class="form-group"><label>Height (cm)</label><input type="number" id="height" placeholder="e.g. 170" min="50" max="250"/><span class="form-hint">Enter in centimetres</span></div>
          <div class="form-group"><label>Weight (kg)</label><input type="number" id="weight" placeholder="e.g. 65" min="10" max="300"/><span class="form-hint">Enter in kilograms</span></div>
        </div>
      </div>

      <!-- Lifestyle -->
      <div class="form-section">
        <div class="section-label"><span>🏃</span> Lifestyle Habits</div>
        <div class="form-row">
          <div class="form-group"><label>Physical Activity Level</label>
            <select id="activity">
              <option value="">— Select —</option>
              <option value="sedentary">Sedentary (little or no exercise)</option>
              <option value="light">Lightly active (1–3 days/week)</option>
              <option value="moderate">Moderately active (3–5 days/week)</option>
              <option value="active">Very active (6–7 days/week)</option>
              <option value="athlete">Athlete / intense daily training</option>
            </select>
          </div>
          <div class="form-group"><label>Sleep (hours/night)</label><input type="number" id="sleep" placeholder="e.g. 7" min="0" max="24" step="0.5"/><span class="form-hint">Average over the past month</span></div>
          <div class="form-group"><label>Water Intake (litres/day)</label><input type="number" id="water" placeholder="e.g. 2.5" min="0" max="20" step="0.5"/></div>
          <div class="form-group"><label>Screen Time (hours/day)</label><input type="number" id="screentime" placeholder="e.g. 6" min="0" max="24" step="0.5"/><span class="form-hint">Phone + laptop + TV combined</span></div>
        </div>
      </div>

      <!-- Health Habits -->
      <div class="form-section">
        <div class="section-label"><span>🚬</span> Health Habits</div>
        <div class="form-row">
          <div class="form-group"><label>Smoking Status</label>
            <select id="smoking">
              <option value="">— Select —</option>
              <option value="never">Never smoked</option>
              <option value="ex">Ex-smoker (quit &gt; 1 year ago)</option>
              <option value="occasional">Occasional smoker</option>
              <option value="daily">Daily smoker</option>
              <option value="heavy">Heavy smoker (&gt;10 cigarettes/day)</option>
            </select>
          </div>
          <div class="form-group"><label>Alcohol Consumption</label>
            <select id="alcohol">
              <option value="">— Select —</option>
              <option value="none">None</option>
              <option value="occasional">Occasional (social)</option>
              <option value="moderate">Moderate (1–2 drinks/day)</option>
              <option value="heavy">Heavy (3+ drinks/day)</option>
            </select>
          </div>
          <div class="form-group"><label>Stress Level (1–10)</label><input type="number" id="stress" placeholder="1=calm, 10=extreme" min="1" max="10"/><span class="form-hint">Your average perceived daily stress</span></div>
        </div>
      </div>

      <!-- Vitals -->
      <div class="form-section">
        <div class="section-label"><span>❤️</span> Vitals</div>
        <div class="form-row">
          <div class="form-group"><label>Resting Heart Rate (bpm)</label><input type="number" id="heartrate" placeholder="e.g. 72" min="30" max="200"/><span class="form-hint">Measure after 5 min of rest</span></div>
          <div class="form-group"><label>Daily Step Count</label><input type="number" id="steps" placeholder="e.g. 8000" min="0" max="100000" step="100"/><span class="form-hint">Average steps per day</span></div>
        </div>
      </div>

      <!-- Family History -->
      <div class="form-section">
        <div class="section-label"><span>🧬</span> Family History</div>
        <div class="form-row">
          <div class="form-group"><label>Known Family Medical History</label>
            <select id="familyhistory">
              <option value="">— Select —</option>
              <option value="none">None known</option>
              <option value="diabetes">Diabetes (Type 1 or 2)</option>
              <option value="heart">Heart disease / stroke</option>
              <option value="cancer">Cancer (any type)</option>
              <option value="hypertension">Hypertension</option>
              <option value="multiple">Multiple conditions</option>
            </select>
            <span class="form-hint">First-degree relatives (parents, siblings)</span>
          </div>
        </div>
      </div>

      <!-- ─── REMINDER SECTION ─── -->
      <div class="reminder-box">
        <div class="reminder-title"><span>🔔</span> Health Reminders (Optional)</div>
        <div class="reminder-desc">Get personalised daily health tips sent to your email based on your specific risk factors.</div>

        <!-- Channel tabs -->
        <div class="reminder-tabs">
          <button class="rtab active" onclick="switchTab('none')">No Reminder</button>
          <button class="rtab" onclick="switchTab('email')">📧 Email Reminders</button>
        </div>

        <!-- No reminder -->
        <div class="rtab-panel active" id="panel-none">
          <p style="font-size:0.85rem;color:var(--muted);">You can always retake the assessment anytime from the home page.</p>
        </div>

        <!-- Email -->
        <div class="rtab-panel" id="panel-email">
          <div class="form-row" style="max-width:480px;">
            <div class="form-group">
              <label>Your Email Address</label>
              <input type="email" id="reminderEmail" placeholder="you@example.com"/>
            </div>
          </div>
          <div class="reminder-freq">
            <span style="font-size:0.82rem;color:var(--muted);align-self:center;">Frequency:</span>
            <button class="freq-btn selected" onclick="selectFreq(this,'daily')">Daily</button>
            <button class="freq-btn" onclick="selectFreq(this,'weekly')">Weekly</button>
            <button class="freq-btn" onclick="selectFreq(this,'monthly')">Monthly</button>
          </div>
          <div class="reminder-notice">
            <strong>📌 Email reminders are active!</strong> A confirmation email will be sent to your address when you submit. Powered by <strong>EmailJS</strong> — no backend required.
          </div>
        </div>




      </div>
      <!-- end reminder box -->

      <div class="form-actions">
        <button class="btn btn-secondary" onclick="showPage('home')">← Back</button>
        <button class="btn btn-primary" onclick="submitForm()">Calculate My Risk Score →</button>
      </div>
      <p id="formError" style="color:#E74C3C;text-align:center;margin-top:16px;font-weight:600;display:none;">⚠️ Please fill in all required fields before continuing.</p>
    </div>
  </main>

  <footer><p>🎓 College Mini-Project &nbsp;|&nbsp; <strong>AI-Inspired Health Risk Assessment</strong></p></footer>
</div>


<!-- ═══════════════════════════════════════
     PAGE 3: RESULT
════════════════════════════════════════ -->
<div id="page-result" class="page">
  <nav class="navbar">
    <div class="nav-logo" onclick="showPage('home')">🩺 Health<span>AI</span></div>
    <span class="nav-badge">Your Report</span>
  </nav>

  <main class="result-page">
    <div class="result-container">
      <div class="result-header">
        <h2>📊 Your Health Risk Report</h2>
        <p id="welcomeText">Loading your personalised results…</p>
      </div>

      <div class="summary-cards">
        <div class="s-card"><div class="s-icon">📏</div><div class="s-label">BMI</div><div class="s-value" id="bmiValue">–</div><div class="s-sub" id="bmiCat">–</div></div>
        <div class="s-card"><div class="s-icon">🎂</div><div class="s-label">Age</div><div class="s-value" id="ageValue">–</div><div class="s-sub">years old</div></div>
        <div class="s-card"><div class="s-icon">⚖️</div><div class="s-label">Weight</div><div class="s-value" id="weightValue">–</div><div class="s-sub">kg</div></div>
        <div class="s-card"><div class="s-icon">❤️</div><div class="s-label">Heart Rate</div><div class="s-value" id="hrValue">–</div><div class="s-sub">bpm</div></div>
      </div>

      <div class="risk-section">
        <h3>Overall Risk Score</h3>
        <div class="gauge-wrap">
          <svg class="gauge-svg" viewBox="0 0 220 130" xmlns="http://www.w3.org/2000/svg">
            <path d="M20,120 A90,90 0 0,1 200,120" fill="none" stroke="rgba(255,255,255,0.1)" stroke-width="18" stroke-linecap="round"/>
            <path id="gaugeFill" d="M20,120 A90,90 0 0,1 200,120" fill="none" stroke="#2ECC71" stroke-width="18" stroke-linecap="round" stroke-dasharray="0 283"/>
            <text x="12"  y="128" fill="#888" font-size="11">0</text>
            <text x="100" y="24"  fill="#888" font-size="11" text-anchor="middle">50</text>
            <text x="196" y="128" fill="#888" font-size="11">100</text>
          </svg>
          <div class="gauge-score" id="gaugeScore">0<span>/100</span></div>
        </div>
        <br/>
        <span class="risk-badge" id="riskBadge">–</span>
      </div>

      <!-- Reminder summary card -->
      <div class="reminder-summary-card" id="reminderSummaryCard" style="display:none;">
        <h3>🔔 Reminder Settings</h3>
        <div id="reminderSummaryContent"></div>
      </div>

      <!-- ── ELABORATE RISK SCORE EXPLANATION ── -->
      <div class="risk-explain-section" id="riskExplainSection">
        <h3>🔬 Understanding Your Risk Score</h3>

        <!-- Score hero -->
        <div class="re-hero">
          <div class="re-score-circle" id="reScoreCircle">
            <span class="re-num" id="reScoreNum">–</span>
            <span class="re-denom">/100</span>
          </div>
          <div class="re-hero-text">
            <h4 id="reScoreHeadline">Your Risk Level</h4>
            <p id="reScoreDesc">Your score is calculated from 8 key health parameters including BMI, lifestyle habits, sleep, stress, and family history. Each factor contributes a weighted score reflecting its impact on long-term health.</p>
          </div>
        </div>

        <!-- Risk bands -->
        <div class="re-bands">
          <div class="re-bands-title">📊 Risk Score Bands — Where You Stand</div>
          <div class="re-band-row" id="band-low">
            <div class="re-band-dot" style="background:#2ECC71;"></div>
            <div class="re-band-label" style="color:#2ECC71;">Low</div>
            <div class="re-band-range">0 – 20</div>
            <div class="re-band-desc">Excellent health indicators. Keep up your current lifestyle and schedule annual check-ups.</div>
          </div>
          <div class="re-band-row" id="band-mild">
            <div class="re-band-dot" style="background:#F1C40F;"></div>
            <div class="re-band-label" style="color:#F1C40F;">Mild</div>
            <div class="re-band-range">21 – 40</div>
            <div class="re-band-desc">Minor areas to improve. Small lifestyle changes now can prevent larger issues later.</div>
          </div>
          <div class="re-band-row" id="band-moderate">
            <div class="re-band-dot" style="background:#E67E22;"></div>
            <div class="re-band-label" style="color:#E67E22;">Moderate</div>
            <div class="re-band-range">41 – 60</div>
            <div class="re-band-desc">Multiple risk factors present. A doctor visit and lifestyle changes are strongly advised.</div>
          </div>
          <div class="re-band-row" id="band-high">
            <div class="re-band-dot" style="background:#E74C3C;"></div>
            <div class="re-band-label" style="color:#E74C3C;">High</div>
            <div class="re-band-range">61 – 80</div>
            <div class="re-band-desc">Significant health risks identified. Medical consultation and immediate lifestyle changes recommended.</div>
          </div>
          <div class="re-band-row" id="band-veryhigh">
            <div class="re-band-dot" style="background:#9B59B6;"></div>
            <div class="re-band-label" style="color:#9B59B6;">Very High</div>
            <div class="re-band-range">81 – 100</div>
            <div class="re-band-desc">Critical risk level. Please consult a healthcare professional as soon as possible.</div>
          </div>
        </div>

        <!-- Contributing factors -->
        <div class="re-factors-title">⚙️ How Your Score Was Calculated — Factor Contributions</div>
        <div class="re-factors-grid" id="reFactorsGrid"></div>

        <!-- What it means for YOU -->
        <div class="re-what-box" id="reWhatBox">
          <h4 id="reWhatTitle">What This Means For You</h4>
          <ul id="reWhatList"></ul>
        </div>
      </div>

      <div class="breakdown-section">
        <h3>📈 Factor Breakdown</h3>
        <div id="factorList"></div>
      </div>

      <div class="suggestions-section">
        <h3>💡 Personalised Suggestions</h3>
        <div id="suggestionList"></div>
      </div>

      <div class="result-actions">
        <button class="btn btn-secondary" onclick="showPage('form')">🔄 Retake Assessment</button>
        <button class="btn btn-primary" onclick="showPage('home')">🏠 Back to Home</button>
        <button class="btn btn-secondary" onclick="safePrint()">🖨️ Print Report</button>
        <button class="btn btn-secondary" onclick="showPage('contact')">💬 Share Feedback</button>
      </div>

      <div class="disclaimer">⚠️ This report is generated by an educational scoring algorithm and is <strong>not</strong> a medical diagnosis. Please consult a qualified healthcare professional for personalised advice.</div>
    </div>
  </main>
  <footer><p>🎓 College Mini-Project &nbsp;|&nbsp; <strong>AI-Inspired Health Risk Assessment</strong></p></footer>
</div>

<!-- ═══════════════════════════════════════
     PAGE 4: CONTACT / FEEDBACK
════════════════════════════════════════ -->
<div id="page-contact" class="page">
  <nav class="navbar">
    <div class="nav-logo" onclick="showPage('home')">🩺 Health<span>AI</span></div>
    <div style="display:flex;align-items:center;gap:14px;">
      <button class="btn-nav-contact" onclick="showPage('home')" style="color:var(--green);border-color:rgba(46,204,113,0.4);background:rgba(46,204,113,0.1);">🏠 Home</button>
      <span class="nav-badge">Contact</span>
    </div>
  </nav>

  <main class="contact-page">
    <div class="contact-container">

      <!-- Hero -->
      <div class="contact-hero">
        <div class="contact-hero-icon">💬</div>
        <h2>We'd Love to <span class="c-highlight">Hear From You</span></h2>
        <p>Have a question about your results, found a bug, or want to share feedback? Fill out the form below and we'll get back to you.</p>
      </div>

      <!-- Info cards -->
      <div class="contact-info-row">
        <div class="contact-info-card">
          <div class="ci-icon">📧</div>
          <div class="ci-label">Email</div>
          <div class="ci-val">healthai@college.edu</div>
        </div>
        <div class="contact-info-card">
          <div class="ci-icon">🏫</div>
          <div class="ci-label">Project</div>
          <div class="ci-val">Mini-Project, CSE Dept.</div>
        </div>
        <div class="contact-info-card">
          <div class="ci-icon">⏱️</div>
          <div class="ci-label">Response Time</div>
          <div class="ci-val">Within 24–48 hours</div>
        </div>
      </div>

      <!-- Contact Form Card -->
      <div class="contact-form-card">
        <div class="cf-header">
          <h3>📝 Send Us a Message</h3>
          <p>All fields are required. Your message goes directly to our team.</p>
        </div>

        <!-- Row 1: Name + Email -->
        <div class="cf-row">
          <div class="cf-group">
            <label for="cf_name">Full Name</label>
            <input type="text" id="cf_name" placeholder="e.g. Arjun Kumar" maxlength="60"/>
          </div>
          <div class="cf-group">
            <label for="cf_email">Email Address</label>
            <input type="email" id="cf_email" placeholder="you@example.com"/>
          </div>
        </div>

        <!-- Row 2: Age + Gender -->
        <div class="cf-row">
          <div class="cf-group">
            <label for="cf_age">Age</label>
            <input type="number" id="cf_age" placeholder="e.g. 22" min="1" max="120"/>
          </div>
          <div class="cf-group">
            <label for="cf_gender">Gender</label>
            <select id="cf_gender">
              <option value="">— Select —</option>
              <option value="Male">Male</option>
              <option value="Female">Female</option>
              <option value="Other">Other / Prefer not to say</option>
            </select>
          </div>
        </div>

        <!-- Row 3: Health Concern / Risk Type -->
        <div class="cf-row" style="grid-template-columns:1fr;">
          <div class="cf-group">
            <label for="cf_risk_type">Health Concern / Risk Type</label>
            <select id="cf_risk_type">
              <option value="">— Select a topic —</option>
              <option value="General Feedback">💬 General Feedback</option>
              <option value="BMI / Weight">⚖️ BMI / Weight Concern</option>
              <option value="Cardiovascular Risk">❤️ Cardiovascular Risk</option>
              <option value="Diabetes Risk">🩸 Diabetes Risk</option>
              <option value="Mental Health / Stress">🧠 Mental Health / Stress</option>
              <option value="Sleep Issues">😴 Sleep Issues</option>
              <option value="Physical Activity">🏃 Physical Activity</option>
              <option value="Nutrition / Hydration">💧 Nutrition / Hydration</option>
              <option value="Smoking / Alcohol">🚬 Smoking / Alcohol Concern</option>
              <option value="Family History / Genetics">🧬 Family History / Genetics</option>
              <option value="Bug / Technical Issue">🐛 Bug / Technical Issue</option>
              <option value="Other">📌 Other</option>
            </select>
          </div>
        </div>

        <!-- Row 4: Message -->
        <div class="cf-row" style="grid-template-columns:1fr;">
          <div class="cf-group">
            <label for="cf_message">Message</label>
            <textarea id="cf_message" placeholder="Describe your concern, question, or feedback in detail…" maxlength="1000" oninput="updateCharCount(this)"></textarea>
            <div class="cf-char-count"><span id="cf_char_count">0</span> / 1000 characters</div>
          </div>
        </div>

        <!-- Actions -->
        <div class="cf-actions">
          <button class="btn btn-secondary" onclick="clearContactForm()">🗑️ Clear</button>
          <button class="btn btn-primary" id="cf_submit_btn" onclick="submitContactForm()">📤 Send Message</button>
        </div>

        <!-- Sending spinner -->
        <div class="cf-sending-overlay" id="cf_sending">
          <div class="cf-spinner"></div>
          <span>Sending your message…</span>
        </div>

        <!-- Status messages -->
        <div class="cf-status success" id="cf_success">
          <span class="cf-status-icon">✅</span>
          <span>Message sent successfully! We'll get back to you within 24–48 hours.</span>
        </div>
        <div class="cf-status error" id="cf_error">
          <span class="cf-status-icon">⚠️</span>
          <span id="cf_error_text">Something went wrong. Please try again or check your EmailJS config.</span>
        </div>

        <!-- Privacy note -->
        <div class="contact-privacy">
          <strong>🔒 Privacy:</strong> Your information is used only to respond to your message. We do not store or share your data with third parties. This form is powered by <strong>EmailJS</strong> — no backend server required.
        </div>
      </div>

    </div>
  </main>

  <footer><p>🎓 College Mini-Project &nbsp;|&nbsp; <strong>AI-Inspired Health Risk Assessment</strong> &nbsp;|&nbsp; For educational purposes only</p></footer>
</div>

<!-- Toast -->
<div class="toast" id="toast"></div>

<script>
/* ═══════════════════════════════════════
   PAGE NAVIGATION
════════════════════════════════════════ */
function showPage(name) {
  document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
  document.getElementById('page-' + name).classList.add('active');
  window.scrollTo({ top: 0, behavior: 'smooth' });
  if (name === 'result') renderResults();
}

/* ═══════════════════════════════════════
   REMINDER TABS
════════════════════════════════════════ */
let activeTab = 'none';

function switchTab(name) {
  activeTab = name;
  document.querySelectorAll('.rtab').forEach((t, i) => {
    t.classList.toggle('active', ['none','email','sms','both'][i] === name);
  });
  document.querySelectorAll('.rtab-panel').forEach(p => p.classList.remove('active'));
  document.getElementById('panel-' + name).classList.add('active');
  // reset freq selection in new panel
  document.querySelectorAll('#panel-' + name + ' .freq-btn').forEach((b, i) => {
    b.classList.toggle('selected', i === 0);
  });
}

function selectFreq(el, freq) {
  el.closest('.reminder-freq').querySelectorAll('.freq-btn').forEach(b => b.classList.remove('selected'));
  el.classList.add('selected');
}

function getSelectedFreq(panelId) {
  const sel = document.querySelector('#' + panelId + ' .freq-btn.selected');
  return sel ? sel.textContent.trim() : 'Daily';
}

/* ═══════════════════════════════════════
   PROGRESS BAR
════════════════════════════════════════ */
const FIELDS = ['name','age','gender','height','weight','activity','sleep',
                'water','screentime','smoking','alcohol','stress',
                'heartrate','steps','familyhistory'];

document.addEventListener('input',  updateProgress);
document.addEventListener('change', updateProgress);

function updateProgress() {
  const bar = document.getElementById('progressBar');
  if (!bar) return;
  const filled = FIELDS.filter(id => {
    const el = document.getElementById(id);
    return el && el.value.trim() !== '';
  }).length;
  bar.style.width = (filled / FIELDS.length * 100) + '%';
}

/* ═══════════════════════════════════════
   FORM SUBMIT
════════════════════════════════════════ */
function submitForm() {
  const data = {};
  let allFilled = true;

  FIELDS.forEach(id => {
    const el = document.getElementById(id);
    if (!el) return;
    const val = el.value.trim();
    if (val === '') { allFilled = false; el.style.borderColor = '#E74C3C'; }
    else            { el.style.borderColor = ''; }
    data[id] = val;
  });

  const errEl = document.getElementById('formError');
  if (!allFilled) {
    errEl.style.display = 'block';
    window.scrollTo({ top: 0, behavior: 'smooth' });
    return;
  }
  errEl.style.display = 'none';

  // Gather reminder prefs
  const reminder = { channel: activeTab };
  if (activeTab === 'email') {
    reminder.email = document.getElementById('reminderEmail').value.trim();
    reminder.freq  = getSelectedFreq('panel-email');
  }

  sessionStorage.setItem('healthData',  JSON.stringify(data));
  sessionStorage.setItem('reminderData', JSON.stringify(reminder));

  // Send real email if email channel selected
  if (reminder.channel === 'email' && reminder.email) {
    const { score, bmi } = computeRisk(data);
    const level = riskLevel(score);
    sendReminderEmail(reminder.email, data.name, level, score, reminder.freq, bmi);
  }

  showPage('result');
}

/* ═══════════════════════════════════════
   RISK SCORING ENGINE
════════════════════════════════════════ */
function calcBMI(weight, h_cm) { const h = h_cm/100; return weight/(h*h); }
function bmiCategory(bmi) {
  if (bmi < 18.5) return 'Underweight';
  if (bmi < 25.0) return 'Normal weight';
  if (bmi < 30.0) return 'Overweight';
  if (bmi < 35.0) return 'Obese Class I';
  if (bmi < 40.0) return 'Obese Class II';
  return 'Obese Class III';
}

function computeRisk(d) {
  const factors = [];
  function add(name, pts, max) { factors.push({ name, pts: Math.min(pts, max), max }); }

  const age=+d.age, height=+d.height, weight=+d.weight, sleep=+d.sleep,
        water=+d.water, stress=+d.stress, screen=+d.screentime,
        hr=+d.heartrate, steps=+d.steps;

  const bmi = calcBMI(weight, height);
  let bmiPts = bmi<18.5?10:bmi<25?0:bmi<30?6:bmi<35?12:bmi<40?15:18;
  add('BMI', bmiPts, 18);

  let agePts = age<30?0:age<40?2:age<50?4:age<60?6:age<70?8:10;
  add('Age', agePts, 10);

  add('Physical Activity', {athlete:0,active:2,moderate:4,light:7,sedentary:10}[d.activity]??5, 10);

  let sleepPts = (sleep>=7&&sleep<=9)?0:(sleep>=6&&sleep<7)?3:(sleep>9&&sleep<=10)?2:(sleep>=5&&sleep<6)?5:8;
  add('Sleep Duration', sleepPts, 8);

  let waterPts = water>=2.5?0:water>=2?2:water>=1.5?4:water>=1?6:7;
  add('Water Intake', waterPts, 7);

  add('Smoking', {never:0,ex:3,occasional:7,daily:12,heavy:15}[d.smoking]??0, 15);
  add('Alcohol',  {none:0,occasional:2,moderate:5,heavy:10}[d.alcohol]??0,  10);
  add('Stress Level', Math.round((stress/10)*8), 8);

  let screenPts = screen<=2?0:screen<=4?2:screen<=6?4:6;
  add('Screen Time', screenPts, 6);

  let hrPts = (hr>=60&&hr<=80)?0:(hr>=50&&hr<60)?2:(hr>80&&hr<=90)?3:(hr>90&&hr<=100)?5:hr>100?8:4;
  add('Heart Rate', hrPts, 8);

  let stepPts = steps>=10000?0:steps>=7500?2:steps>=5000?4:steps>=2500?6:7;
  add('Daily Steps', stepPts, 7);

  add('Family History', {none:0,hypertension:3,diabetes:4,heart:6,cancer:5,multiple:8}[d.familyhistory]??0, 8);

  const rawTotal = factors.reduce((s,f)=>s+f.pts,0);
  const maxTotal = factors.reduce((s,f)=>s+f.max,0);
  const score    = Math.round((rawTotal/maxTotal)*100);
  return { score, bmi: parseFloat(bmi.toFixed(1)), factors };
}

function riskLevel(s) {
  return s<=20?'Low':s<=40?'Mild':s<=60?'Moderate':s<=80?'High':'Very High';
}
function riskClass(l) {
  return {Low:'risk-low',Mild:'risk-mild',Moderate:'risk-moderate',High:'risk-high','Very High':'risk-very-high'}[l]||'';
}
function gaugeColor(s) {
  return s<=20?'#2ECC71':s<=40?'#F1C40F':s<=60?'#E67E22':s<=80?'#E74C3C':'#9B59B6';
}
function barColor(r) {
  return r<0.3?'#2ECC71':r<0.5?'#F1C40F':r<0.7?'#E67E22':'#E74C3C';
}

/* ═══════════════════════════════════════
   SUGGESTIONS ENGINE
════════════════════════════════════════ */
function buildSuggestions(d, score, bmi) {
  const tips = [];
  const b=+bmi, sleep=+d.sleep, water=+d.water, stress=+d.stress,
        screen=+d.screentime, hr=+d.heartrate, steps=+d.steps;

  if (b<18.5) tips.push({icon:'🥗',title:'Increase calorie intake',text:'Your BMI is below normal. Consider a nutrient-rich diet with healthy fats, proteins, and whole grains.'});
  else if (b>=25) tips.push({icon:'🏋️',title:'Work toward a healthy weight',text:'Your BMI is above normal. Aim for 150 min of moderate exercise per week with a balanced diet.'});
  if (sleep<7) tips.push({icon:'😴',title:'Prioritise 7–9 hours of sleep',text:'Chronic under-sleep raises cortisol and weakens immunity. Set a consistent bedtime and limit screens before bed.'});
  else if (sleep>9) tips.push({icon:'⏰',title:'Check for oversleeping causes',text:'Sleeping more than 9 hours regularly may signal thyroid issues or depression. Talk to your doctor if you feel unrested.'});
  if (water<2.5) tips.push({icon:'💧',title:'Drink more water daily',text:'Aim for at least 2–3 litres per day. Keep a 1-litre bottle on your desk to build the habit.'});
  if (d.smoking!=='never') tips.push({icon:'🚭',title:'Consider quitting smoking',text:'Even cutting down significantly lowers your cardiovascular and cancer risk. Reach out to a cessation program.'});
  if (d.alcohol==='heavy') tips.push({icon:'🍷',title:'Reduce alcohol consumption',text:'Aim for no more than 1 standard drink per day and 2 alcohol-free days per week.'});
  if (stress>=7) tips.push({icon:'🧘',title:'Manage high stress levels',text:'Try 10 min of daily mindfulness, yoga, or deep-breathing exercises.'});
  if (screen>6) tips.push({icon:'📵',title:'Cut back on screen time',text:'Use the 20-20-20 rule: every 20 min, look 20 ft away for 20 sec.'});
  if (hr>90) tips.push({icon:'❤️',title:'Lower your resting heart rate',text:'Regular aerobic exercise and stress management can help. Consult a doctor if persistently elevated.'});
  if (steps<7500) tips.push({icon:'👟',title:'Walk more every day',text:'Start with a 20-min walk after meals; build toward 10,000 steps.'});
  if (d.familyhistory!=='none') tips.push({icon:'🧬',title:'Get regular health screenings',text:'Schedule annual check-ups and discuss a personal screening plan with your doctor.'});
  if (score<=20) tips.push({icon:'🌟',title:'Keep up the great work!',text:'Your overall risk is low. Stay up to date with vaccinations and yearly preventive screenings.'});
  else if (score<=40) tips.push({icon:'📅',title:'Schedule a routine check-up',text:'A routine visit to your GP for blood pressure, cholesterol, and glucose tests can help catch anything early.'});
  return tips;
}

/* ═══════════════════════════════════════
   RESULT RENDERER
════════════════════════════════════════ */
function renderResults() {
  const raw = sessionStorage.getItem('healthData');
  const rem = sessionStorage.getItem('reminderData');
  if (!raw) { document.getElementById('welcomeText').textContent = 'No data found. Please complete the form first.'; return; }

  const d = JSON.parse(raw);
  const { score, bmi, factors } = computeRisk(d);
  const level = riskLevel(score);

  document.getElementById('welcomeText').textContent = `Hello ${d.name} 👋 — here is your personalised health risk report.`;
  document.getElementById('bmiValue').textContent    = bmi;
  document.getElementById('bmiCat').textContent      = bmiCategory(+bmi);
  document.getElementById('ageValue').textContent    = d.age;
  document.getElementById('weightValue').textContent = d.weight;
  document.getElementById('hrValue').textContent     = d.heartrate;

  const fill = Math.round((score/100)*283);
  const gf   = document.getElementById('gaugeFill');
  gf.setAttribute('stroke-dasharray', `${fill} 283`);
  gf.setAttribute('stroke', gaugeColor(score));

  const scoreEl = document.getElementById('gaugeScore');
  let cur = 0;
  const tick = setInterval(() => {
    cur = Math.min(cur+2, score);
    scoreEl.innerHTML = `${cur}<span>/100</span>`;
    if (cur >= score) clearInterval(tick);
  }, 20);

  const badge = document.getElementById('riskBadge');
  badge.textContent = level + ' Risk';
  badge.className   = 'risk-badge ' + riskClass(level);

  // Factor bars
  const fl = document.getElementById('factorList');
  fl.innerHTML = '';
  factors.forEach(f => {
    const ratio = f.max>0 ? f.pts/f.max : 0;
    fl.innerHTML += `
      <div class="factor-row">
        <div class="factor-label">${f.name}</div>
        <div class="factor-bar-bg"><div class="factor-bar-fill" style="width:0%;background:${barColor(ratio)};" data-target="${Math.round(ratio*100)}"></div></div>
        <div class="factor-pts">${f.pts}/${f.max}</div>
      </div>`;
  });
  setTimeout(() => {
    document.querySelectorAll('.factor-bar-fill').forEach(el => { el.style.width = el.dataset.target + '%'; });
  }, 100);

  // Suggestions
  const sl = document.getElementById('suggestionList');
  sl.innerHTML = '';
  buildSuggestions(d, score, bmi).forEach(t => {
    sl.innerHTML += `
      <div class="suggestion-item">
        <div class="sug-icon">${t.icon}</div>
        <div class="sug-text"><strong>${t.title}</strong><p>${t.text}</p></div>
      </div>`;
  });

  // ── Populate Risk Explanation Section ──
  (function() {
    const circle = document.getElementById('reScoreCircle');
    const color  = gaugeColor(score);
    circle.style.borderColor = color;
    circle.style.color       = color;
    document.getElementById('reScoreNum').textContent = score;

    // Headline + description per level
    const headlines = {
      'Low':      '🌟 You are in great health!',
      'Mild':     '👍 Minor risks — easy to improve',
      'Moderate': '⚠️ Moderate risks — action needed',
      'High':     '🚨 High risk — please take action',
      'Very High':'🆘 Critical — see a doctor soon'
    };
    const descs = {
      Low:        "Your lifestyle and health indicators are in excellent shape. Your score of " + score + "/100 places you in the safest category. Focus on maintaining your current habits.",
      Mild:       "Your score of " + score + "/100 indicates a few areas needing attention. Targeted improvements in 1-2 areas can significantly lower your risk within weeks.",
      Moderate:   "Your score of " + score + "/100 reflects several risk factors working together. A combination of diet, exercise, and sleep improvements can move you to a lower band.",
      High:       "Your score of " + score + "/100 indicates significant health risks. We strongly recommend consulting a doctor and making immediate lifestyle changes.",
      "Very High":"Your score of " + score + "/100 places you in the critical category. Multiple high-impact risk factors detected. Please consult a healthcare professional as soon as possible."
    };
    document.getElementById('reScoreHeadline').textContent = headlines[level] || level;
    document.getElementById('reScoreDesc').textContent     = descs[level]    || '';

    // Highlight active band
    const bandMap = { 'Low':'band-low','Mild':'band-mild','Moderate':'band-moderate','High':'band-high','Very High':'band-veryhigh' };
    const activeId = bandMap[level];
    if (activeId) {
      const el = document.getElementById(activeId);
      if (el) {
        el.classList.add('active-band');
        el.innerHTML += '<span class="re-band-you">← You are here</span>';
      }
    }

    // Factor contribution cards
    const grid = document.getElementById('reFactorsGrid');
    grid.innerHTML = '';
    const impactLabel = r => r >= 0.7 ? '🔴 High impact' : r >= 0.4 ? '🟠 Medium impact' : '🟢 Low impact';
    factors.forEach(f => {
      const ratio = f.max > 0 ? f.pts / f.max : 0;
      const pct   = Math.round(ratio * 100);
      const clr   = barColor(ratio);
      grid.innerHTML += `
        <div class="re-factor-card">
          <div class="rfc-top">
            <span class="rfc-name">${f.name}</span>
            <span class="rfc-pts">${f.pts}/${f.max}</span>
          </div>
          <div class="rfc-bar-bg">
            <div class="rfc-bar-fill" style="width:0%;background:${clr};" data-pct="${pct}"></div>
          </div>
          <div class="rfc-impact">${impactLabel(ratio)} &nbsp;·&nbsp; ${pct}% of max</div>
        </div>`;
    });
    setTimeout(() => {
      document.querySelectorAll('.rfc-bar-fill').forEach(el => {
        el.style.width = el.dataset.pct + '%';
      });
    }, 150);

    // What it means box
    const whatColors = {
      'Low':      {bg:'rgba(46,204,113,0.08)',border:'#2ECC71',text:'#2ECC71'},
      'Mild':     {bg:'rgba(241,196,15,0.08)', border:'#F1C40F',text:'#F1C40F'},
      'Moderate': {bg:'rgba(230,126,34,0.08)', border:'#E67E22',text:'#E67E22'},
      'High':     {bg:'rgba(231,76,60,0.08)',  border:'#E74C3C',text:'#E74C3C'},
      'Very High':{bg:'rgba(155,89,182,0.08)', border:'#9B59B6',text:'#9B59B6'}
    };
    const wc = whatColors[level] || whatColors['Moderate'];
    const box = document.getElementById('reWhatBox');
    box.style.background   = wc.bg;
    box.style.borderColor  = wc.border;
    document.getElementById('reWhatTitle').style.color = wc.text;

    const whatItems = {
      'Low': [
        '✅ Your BMI, sleep, and activity levels are within healthy ranges.',
        '✅ Low or no smoking/alcohol factors detected.',
        '✅ Stress and screen time are well managed.',
        '📅 Schedule an annual health check-up to stay on track.',
        '💪 Consider increasing physical activity intensity for even better cardiovascular health.'
      ],
      'Mild': [
        '🔍 One or two lifestyle factors are slightly above ideal ranges.',
        '💧 Small improvements in hydration, sleep, or activity can lower your score by 10–15 points.',
        '📅 A routine GP visit for blood pressure and cholesterol check is recommended.',
        '🥗 Focus on diet quality and reducing processed food intake.',
        '😴 Ensure you are getting 7–9 hours of quality sleep consistently.'
      ],
      'Moderate': [
        '⚠️ Multiple lifestyle factors are contributing to elevated risk.',
        '🚭 If you smoke or drink heavily, reducing these will have the biggest impact on your score.',
        '🏃 Aim for at least 150 minutes of moderate exercise per week.',
        '🧘 Your stress level may be affecting sleep quality and heart health.',
        "🩺 Book a medical appointment for blood tests including HbA1c, lipid panel, and BP check.",
        '💧 Increasing water intake to 2.5–3L daily can improve energy and kidney function.'
      ],
      'High': [
        '🚨 Several high-impact risk factors are present simultaneously.',
        '🩺 Immediate medical consultation is strongly recommended.',
        '🚭 Smoking and/or heavy alcohol consumption are significantly elevating your risk — cessation support is available.',
        '⚖️ Your BMI may be contributing to cardiovascular and metabolic risk.',
        '😴 Chronic sleep deprivation at this risk level increases stroke and heart attack risk.',
        '🧠 High stress combined with other factors can lead to burnout and hypertension.',
        '🏃 Even a 20-minute daily walk can start improving your cardiovascular risk profile.'
      ],
      'Very High': [
        '🆘 Your risk score indicates critical health concerns requiring urgent attention.',
        '🩺 Please see a doctor or visit a health centre as soon as possible.',
        '🚭 If you smoke heavily and drink heavily, these are your two most urgent changes to make.',
        '📋 Request a full health panel: ECG, HbA1c, lipid profile, kidney function, and liver enzymes.',
        '🧬 With your family history, genetic predispositions may be amplifying lifestyle risks.',
        '🥗 A registered dietitian can help design a personalised meal plan for your risk profile.',
        '🧘 Mental health support may also be beneficial given your stress levels.'
      ]
    };
    const items = whatItems[level] || whatItems['Moderate'];
    const list  = document.getElementById('reWhatList');
    list.innerHTML = items.map(i => `<li><span class="bullet">${i.substring(0,2)}</span>${i.substring(2)}</li>`).join('');
  })();

  // Reminder summary
  if (rem) {
    const r = JSON.parse(rem);
    const card = document.getElementById('reminderSummaryCard');
    const content = document.getElementById('reminderSummaryContent');
    if (r.channel !== 'none') {
      card.style.display = 'block';
      let html = '<p style="margin-bottom:10px;">';
      html += `<span class="tag tag-email">📧 Email</span>`;
      html += `<span class="tag tag-none">⏱ ${r.freq}</span>`;
      html += '</p>';

      if (r.email) html += `<p>📧 <strong>${r.email}</strong></p>`;
      if (r.phone) html += `<p>📱 <strong>${r.phone}</strong></p>`;

      html += `<p style="margin-top:12px;font-size:0.82rem;color:var(--muted);">`;
      if (r.channel === 'email')
        html += `✅ Personalised health reminders have been sent to <strong>${r.email}</strong>.`;
      html += `</p>`;
      content.innerHTML = html;
    } else {
      card.style.display = 'none';
    }
  }
}

/* ═══════════════════════════════════════
   EMAILJS CONFIGURATION
   ─────────────────────────────────────
   Steps to activate:
   1. Sign up free at https://www.emailjs.com
   2. Create a service (Gmail) → copy Service ID below
   3. Create an email template → copy Template ID below
      Template variables to use: {{to_email}}, {{to_name}},
      {{risk_level}}, {{risk_score}}, {{freq}}, {{bmi}}
   4. Go to Account → Public Key → copy it below
════════════════════════════════════════ */
const EMAILJS_PUBLIC_KEY  = 'PBfTl-4dlnN41-Z8b';
const EMAILJS_SERVICE_ID  = 'service_ai_healthcare';
const EMAILJS_TEMPLATE_ID = 'template_ai_healthcare';

/* EmailJS via fetch — no SDK, no tracking prevention issues */
async function emailjsSend(serviceId, templateId, templateParams) {
  const response = await fetch('https://api.emailjs.com/api/v1.0/email/send', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      service_id:   serviceId,
      template_id:  templateId,
      user_id:      EMAILJS_PUBLIC_KEY,
      template_params: templateParams
    })
  });
  if (!response.ok) {
    const text = await response.text();
    throw new Error(text || response.status);
  }
  return response;
}
console.log('EmailJS fetch mode ready ✅');

/* ═══════════════════════════════════════
   SMART PERSONALISED REMINDER BUILDER
   Generates specific daily tips based on
   the user's actual health input values
════════════════════════════════════════ */
function buildPersonalisedReminders(data, bmi) {
  const tips = [];

  // 💧 Water intake
  const water = parseFloat(data.water) || 0;
  if (water < 2) {
    tips.push({
      icon: '💧',
      title: 'Drink More Water Today',
      tip: `You reported only ${water}L of water daily. Aim for at least 2.5–3L. Start your morning with 2 glasses before breakfast and keep a bottle at your desk.`
    });
  }

  // 🚬 Smoking
  if (data.smoking === 'daily' || data.smoking === 'heavy') {
    tips.push({
      icon: '🚭',
      title: 'Quit Smoking — Your Life Depends On It',
      tip: 'Every cigarette you smoke reduces your life by 11 minutes. Try the 5D method: Delay, Deep breathe, Drink water, Do something else, Discuss with someone. Call iQuitline: 1800-112-356.'
    });
  } else if (data.smoking === 'occasional') {
    tips.push({
      icon: '🚬',
      title: 'Cut Down on Smoking',
      tip: 'Even occasional smoking harms your lungs and heart. Try to go one more day without a cigarette. Replace the urge with a 5-minute walk or chewing gum.'
    });
  }

  // 🍷 Alcohol
  if (data.alcohol === 'heavy') {
    tips.push({
      icon: '🍷',
      title: 'Reduce Alcohol — Your Liver Needs a Break',
      tip: 'Heavy drinking damages your liver, heart, and brain. Set a limit of 1 drink today and plan 2 alcohol-free days this week. Replace evening drinks with herbal tea or sparkling water.'
    });
  } else if (data.alcohol === 'moderate') {
    tips.push({
      icon: '🥂',
      title: 'Moderate Your Alcohol Intake',
      tip: 'Try to have at least 3–4 alcohol-free days per week. When socialising, alternate alcoholic drinks with water.'
    });
  }

  // 😴 Sleep
  const sleep = parseFloat(data.sleep) || 7;
  if (sleep < 6) {
    tips.push({
      icon: '😴',
      title: 'You Need More Sleep Tonight',
      tip: `You are only getting ${sleep} hours. Adults need 7–9 hours. Set a fixed bedtime tonight, avoid screens 1 hour before bed, and keep your room cool and dark.`
    });
  } else if (sleep > 9) {
    tips.push({
      icon: '⏰',
      title: 'Too Much Sleep Can Be Harmful',
      tip: `Sleeping ${sleep} hours may signal depression or other issues. Aim for 7–8 hours with a consistent wake-up time even on weekends.`
    });
  }

  // 🏃 Physical Activity
  if (data.activity === 'sedentary') {
    tips.push({
      icon: '🏃',
      title: 'Move Your Body Today — Even 10 Minutes Helps',
      tip: 'You reported little to no exercise. Start small: take a 10-minute walk after each meal. Over time, aim for 30 minutes of moderate activity 5 days a week.'
    });
  } else if (data.activity === 'light') {
    tips.push({
      icon: '🚶',
      title: 'Increase Your Activity Level',
      tip: 'Try adding one more activity session this week — a brisk 20-minute walk, cycling, or a home workout video counts!'
    });
  }

  // ⚖️ BMI
  if (bmi > 27.5) {
    tips.push({
      icon: '⚖️',
      title: 'Healthy Weight = Healthy Heart',
      tip: `Your BMI is ${bmi.toFixed(1)}. Focus on portion control today — use a smaller plate, avoid fried food, and drink water before meals to feel fuller.`
    });
  } else if (bmi < 18.5) {
    tips.push({
      icon: '🥗',
      title: 'Nourish Your Body — You Need More Calories',
      tip: `Your BMI is ${bmi.toFixed(1)} (underweight). Add healthy calorie-dense foods: nuts, avocado, whole milk, eggs, and bananas. Eat 5 small meals a day.`
    });
  }

  // 🧠 Stress
  const stress = parseInt(data.stress) || 0;
  if (stress >= 7) {
    tips.push({
      icon: '🧘',
      title: 'Your Stress Level is High — Breathe',
      tip: `You rated your stress at ${stress}/10. Try the 4-7-8 breathing technique right now: inhale for 4 seconds, hold for 7, exhale for 8. Do this 4 times. Also consider a 10-minute walk outside.`
    });
  }

  // 📱 Screen time
  const screen = parseFloat(data.screentime) || 0;
  if (screen > 6) {
    tips.push({
      icon: '📱',
      title: 'Give Your Eyes a Rest',
      tip: `${screen} hours of screen time is straining your eyes and disrupting sleep. Use the 20-20-20 rule: every 20 minutes, look at something 20 feet away for 20 seconds.`
    });
  }

  // Default tip if no specific issues
  if (tips.length === 0) {
    tips.push({
      icon: '✅',
      title: 'Keep Up the Great Work!',
      tip: 'Your health indicators look good. Stay consistent with your healthy habits, stay hydrated, and get your annual health check-up done.'
    });
  }

  return tips;
}

function buildEmailBody(toName, tips, riskLevel, riskScore, freq) {
  const today = new Date().toLocaleDateString('en-IN', { weekday:'long', year:'numeric', month:'long', day:'numeric' });
  
  let tipsText = '';
  tips.forEach((t, i) => {
    tipsText += `${i+1}. ${t.icon} ${t.title}\n   ${t.tip}\n\n`;
  });

  return `Hi ${toName},

📅 Your HealthAI Daily Health Reminder — ${today}

Based on your health assessment (Risk Score: ${riskScore}/100 | ${riskLevel} Risk), here are your personalised reminders for today:

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
YOUR PERSONALISED TIPS FOR TODAY
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

${tipsText}━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
💪 Remember: Small daily changes create big long-term results.
📌 Reminder frequency: ${freq}

Stay healthy,
— HealthAI Team

⚠️ This is for educational purposes only. Always consult a qualified healthcare professional for medical advice.`;
}

function sendReminderEmail(toEmail, toName, riskLvl, riskScore, freq, bmi) {
  if (EMAILJS_PUBLIC_KEY === 'YOUR_PUBLIC_KEY') {
    showToast('⚠️ Email not sent: EmailJS keys not configured yet.');
    return;
  }

  // Get full user data for personalised tips
  const storedData = sessionStorage.getItem('healthData');
  const data = storedData ? JSON.parse(storedData) : {};

  // Build personalised tips based on user's actual values
  const tips = buildPersonalisedReminders(data, bmi);
  const emailBody = buildEmailBody(toName, tips, riskLvl, riskScore, freq);

  // Build tips summary for subject line
  const topIssue = tips[0] ? tips[0].title : 'Your Daily Health Tips';

  const templateParams = {
    to_email:    toEmail,
    to_name:     toName,
    risk_level:  riskLvl,
    risk_score:  riskScore,
    freq:        freq,
    bmi:         bmi.toFixed(1),
    tips_count:  tips.length,
    top_issue:   topIssue,
    email_body:  emailBody,
    reply_to:    toEmail
  };

  emailjsSend(EMAILJS_SERVICE_ID, EMAILJS_TEMPLATE_ID, templateParams)
    .then(function() {
      console.log('Smart reminder email sent OK ✅');
      showToast('📧 Personalised health reminders sent to ' + toEmail + '!');
    })
    .catch(function(err) {
      console.error('Reminder email error:', err.message);
      showToast('⚠️ Email error: ' + err.message);
    });
}


/* ═══════════════════════════════════════
   CONTACT / FEEDBACK FORM
   ─────────────────────────────────────
   EmailJS Template variables needed:
     {{from_name}}   – sender's full name
     {{from_email}}  – sender's email (set as Reply-To)
     {{age}}         – sender's age
     {{gender}}      – sender's gender
     {{risk_type}}   – selected health concern / risk type
     {{message}}     – the message body
   ─────────────────────────────────────
   Uses the SAME keys already defined above:
     EMAILJS_PUBLIC_KEY, EMAILJS_SERVICE_ID
   Uses a SEPARATE template ID for the contact form:
════════════════════════════════════════ */
const CONTACT_TEMPLATE_ID = 'template_7tafjnz';

/* ── Character counter ── */
function updateCharCount(el) {
  document.getElementById('cf_char_count').textContent = el.value.length;
}

/* ── Field validation helpers ── */
function cfMark(id, isError) {
  const el = document.getElementById(id);
  if (!el) return;
  if (isError) el.classList.add('cf-error');
  else         el.classList.remove('cf-error');
}

function validateContactForm() {
  const name     = document.getElementById('cf_name').value.trim();
  const email    = document.getElementById('cf_email').value.trim();
  const age      = document.getElementById('cf_age').value.trim();
  const gender   = document.getElementById('cf_gender').value;
  const riskType = document.getElementById('cf_risk_type').value;
  const message  = document.getElementById('cf_message').value.trim();

  let valid = true;
  const errors = [];

  cfMark('cf_name',      !name);
  cfMark('cf_email',     !email || !/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email));
  cfMark('cf_age',       !age || +age < 1 || +age > 120);
  cfMark('cf_gender',    !gender);
  cfMark('cf_risk_type', !riskType);
  cfMark('cf_message',   !message || message.length < 10);

  if (!name)                                          { valid = false; errors.push('Full name is required.'); }
  if (!email || !/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)) { valid = false; errors.push('A valid email is required.'); }
  if (!age || +age < 1 || +age > 120)                { valid = false; errors.push('Please enter a valid age (1–120).'); }
  if (!gender)                                        { valid = false; errors.push('Please select a gender.'); }
  if (!riskType)                                      { valid = false; errors.push('Please select a health concern / risk type.'); }
  if (!message || message.length < 10)                { valid = false; errors.push('Message must be at least 10 characters.'); }

  return { valid, errors };
}

/* ── Reset form ── */
function clearContactForm() {
  ['cf_name','cf_email','cf_age','cf_gender','cf_risk_type','cf_message'].forEach(id => {
    const el = document.getElementById(id);
    if (el) { el.value = ''; el.classList.remove('cf-error'); }
  });
  document.getElementById('cf_char_count').textContent = '0';
  document.getElementById('cf_success').style.display = 'none';
  document.getElementById('cf_error').style.display   = 'none';
}

/* ── Show / hide UI states ── */
function cfSetSending(on) {
  const spinner = document.getElementById('cf_sending');
  const btn     = document.getElementById('cf_submit_btn');
  spinner.classList.toggle('active', on);
  btn.disabled = on;
  btn.textContent = on ? '⏳ Sending…' : '📤 Send Message';
}

/* ── Main submit function ── */
function submitContactForm() {
  // Hide old statuses
  document.getElementById('cf_success').style.display = 'none';
  document.getElementById('cf_error').style.display   = 'none';

  const { valid, errors } = validateContactForm();
  if (!valid) {
    const errEl = document.getElementById('cf_error_text');
    errEl.textContent = errors[0];
    document.getElementById('cf_error').style.display = 'flex';
    // scroll to first red field
    const firstBad = document.querySelector('.cf-error');
    if (firstBad) firstBad.scrollIntoView({ behavior: 'smooth', block: 'center' });
    return;
  }

  // Check EmailJS config
  if (EMAILJS_PUBLIC_KEY === 'YOUR_PUBLIC_KEY' || CONTACT_TEMPLATE_ID === 'YOUR_CONTACT_TEMPLATE_ID') {
    const errEl = document.getElementById('cf_error_text');
    errEl.textContent = '⚙️ EmailJS is not configured yet. Fill in EMAILJS_PUBLIC_KEY, EMAILJS_SERVICE_ID, and CONTACT_TEMPLATE_ID at the top of the script.';
    document.getElementById('cf_error').style.display = 'flex';
    return;
  }

  const templateParams = {
    from_name:  document.getElementById('cf_name').value.trim(),
    from_email: document.getElementById('cf_email').value.trim(),
    age:        document.getElementById('cf_age').value.trim(),
    gender:     document.getElementById('cf_gender').value,
    risk_type:  document.getElementById('cf_risk_type').value,
    message:    document.getElementById('cf_message').value.trim(),
    reply_to:   document.getElementById('cf_email').value.trim()
  };

  cfSetSending(true);

  emailjsSend(EMAILJS_SERVICE_ID, CONTACT_TEMPLATE_ID, templateParams)
    .then(function() {
      cfSetSending(false);
      console.log('Contact email sent OK ✅');
      document.getElementById('cf_success').style.display = 'flex';
      document.getElementById('cf_success').scrollIntoView({ behavior: 'smooth', block: 'center' });
      setTimeout(clearContactForm, 6000);
    })
    .catch(function(err) {
      cfSetSending(false);
      const errEl = document.getElementById('cf_error_text');
      errEl.textContent = 'Email error: ' + err.message + '. Double-check your Service ID, Template ID, and Public Key.';
      document.getElementById('cf_error').style.display = 'flex';
      console.error('Contact email error:', err.message);
    });
}

function safePrint() {
  // Open print in new tab to avoid sandboxing issues
  const w = window.open('', '_blank');
  if (w) {
    w.document.write(document.documentElement.outerHTML);
    w.document.close();
    w.focus();
    setTimeout(() => w.print(), 500);
  } else {
    window.print();
  }
}

function printReport() {
  // Clone page content into a new printable window
  const printWin = window.open('', '_blank', 'width=900,height=700');
  const resultPage = document.getElementById('page-result').innerHTML;
  printWin.document.write(`<!DOCTYPE html>
<html>
<head>
  <title>HealthAI Report</title>
  <style>
    body { font-family: Arial, sans-serif; padding: 30px; color: #000; background: #fff; }
    .result-actions, .reminder-summary-card, nav, footer { display: none !important; }
    h3 { color: #1a1a2e; margin-top: 20px; }
    .gauge-wrap, .risk-badge { display: none; }
    .factor-row { display: flex; gap: 10px; margin: 6px 0; }
    .suggestion-item { margin: 10px 0; padding: 10px; border: 1px solid #ddd; border-radius: 8px; }
    .re-band-row { padding: 8px; border: 1px solid #eee; margin: 4px 0; border-radius: 6px; }
    .active-band { background: #f0f0f0 !important; font-weight: bold; }
    @media print { body { margin: 0; } }
  </style>
</head>
<body>
  <h1>🩺 HealthAI Health Risk Report</h1>
  ${resultPage}
</body>
</html>`);
  printWin.document.close();
  setTimeout(() => { printWin.focus(); printWin.print(); }, 600);
}

function showToast(msg) {
  const t = document.getElementById('toast');
  t.textContent = msg;
  t.classList.add('show');
  setTimeout(() => t.classList.remove('show'), 3000);
}

/* ═══════════════════════════════════════
   DOMCONTENTLOADED — expose all functions
   to window so inline onclick= attributes
   can always find them (fixes ReferenceError)
════════════════════════════════════════ */
document.addEventListener('DOMContentLoaded', function () {
  window.showPage          = showPage;
  window.switchTab         = switchTab;
  window.selectFreq        = selectFreq;
  window.submitForm        = submitForm;
  window.submitContactForm = submitContactForm;
  window.clearContactForm  = clearContactForm;
  window.updateCharCount   = updateCharCount;

  updateProgress();
});
</script>
</body>
</html>
