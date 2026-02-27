<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Samuel Security Shield</title>
  <link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Rajdhani:wght@300;400;500;600;700&family=Share+Tech+Mono&display=swap" rel="stylesheet" />
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    :root {
      --black: #060810;
      --navy: #0a0f1e;
      --blue: #0d47a1;
      --electric: #00c6ff;
      --cyan: #00fff0;
      --white: #e8edf5;
      --gray: #8a9ab5;
    }

    html { scroll-behavior: smooth; }

    body {
      background: var(--black);
      color: var(--white);
      font-family: 'Rajdhani', sans-serif;
      font-size: 17px;
      line-height: 1.6;
      overflow-x: hidden;
    }

    body::before {
      content: '';
      position: fixed;
      inset: 0;
      background-image:
        linear-gradient(rgba(0,198,255,0.03) 1px, transparent 1px),
        linear-gradient(90deg, rgba(0,198,255,0.03) 1px, transparent 1px);
      background-size: 60px 60px;
      pointer-events: none;
      z-index: 0;
    }

    /* NAV */
    nav {
      position: fixed;
      top: 0; left: 0; right: 0;
      z-index: 100;
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 16px 60px;
      background: rgba(6,8,16,0.92);
      backdrop-filter: blur(14px);
      border-bottom: 1px solid rgba(0,198,255,0.12);
      transition: transform .35s ease;
    }

    .logo {
      display: flex;
      align-items: center;
      gap: 13px;
      text-decoration: none;
    }

    .logo-text {
      font-family: 'Bebas Neue', sans-serif;
      font-size: 20px;
      letter-spacing: 3px;
      color: var(--white);
      line-height: 1;
    }

    .logo-text span {
      display: block;
      font-size: 10px;
      font-family: 'Share Tech Mono', monospace;
      letter-spacing: 5px;
      color: var(--electric);
      margin-top: 3px;
    }

    .nav-links {
      display: flex;
      gap: 32px;
      list-style: none;
      align-items: center;
    }

    .nav-links a {
      color: var(--gray);
      text-decoration: none;
      font-weight: 600;
      letter-spacing: 2px;
      font-size: 12px;
      text-transform: uppercase;
      transition: color .25s;
      position: relative;
    }

    .nav-links a::after {
      content: '';
      position: absolute;
      bottom: -4px; left: 0;
      width: 0; height: 1px;
      background: var(--electric);
      transition: width .3s;
    }

    .nav-links a:hover { color: var(--electric); }
    .nav-links a:hover::after { width: 100%; }

    .nav-cta {
      background: var(--electric) !important;
      color: var(--black) !important;
      padding: 9px 22px;
      font-weight: 700 !important;
      clip-path: polygon(8px 0%, 100% 0%, calc(100% - 8px) 100%, 0% 100%);
    }
    .nav-cta::after { display: none !important; }
    .nav-cta:hover { background: var(--cyan) !important; }

    /* SHARED */
    section { position: relative; z-index: 1; }

    .section-tag {
      font-family: 'Share Tech Mono', monospace;
      font-size: 11px;
      letter-spacing: 5px;
      color: var(--electric);
      text-transform: uppercase;
      margin-bottom: 14px;
    }

    h2 {
      font-family: 'Bebas Neue', sans-serif;
      font-size: clamp(40px, 5.5vw, 68px);
      letter-spacing: 2px;
      line-height: 1;
    }

    h2 em { font-style: normal; color: var(--electric); }

    .btn-primary {
      background: var(--electric);
      color: var(--black);
      padding: 15px 38px;
      font-family: 'Rajdhani', sans-serif;
      font-weight: 700;
      font-size: 15px;
      letter-spacing: 3px;
      text-transform: uppercase;
      border: none;
      cursor: pointer;
      clip-path: polygon(12px 0%, 100% 0%, calc(100% - 12px) 100%, 0% 100%);
      transition: background .2s, transform .2s, box-shadow .2s;
      text-decoration: none;
      display: inline-block;
    }

    .btn-primary:hover {
      background: var(--cyan);
      transform: translateY(-2px);
      box-shadow: 0 0 30px rgba(0,198,255,0.4);
    }

    .btn-outline {
      background: transparent;
      color: var(--white);
      padding: 15px 38px;
      font-family: 'Rajdhani', sans-serif;
      font-weight: 700;
      font-size: 15px;
      letter-spacing: 3px;
      text-transform: uppercase;
      border: 1px solid rgba(255,255,255,0.2);
      cursor: pointer;
      clip-path: polygon(12px 0%, 100% 0%, calc(100% - 12px) 100%, 0% 100%);
      transition: border-color .2s, color .2s;
      text-decoration: none;
      display: inline-block;
    }

    .btn-outline:hover { border-color: var(--electric); color: var(--electric); }

    .fade-up {
      opacity: 0;
      transform: translateY(30px);
      transition: opacity .7s ease, transform .7s ease;
    }
    .fade-up.visible { opacity: 1; transform: translateY(0); }

    /* HOME */
    #home {
      min-height: 100vh;
      display: flex;
      align-items: center;
      padding: 140px 60px 100px;
      overflow: hidden;
    }

    .hero-bg {
      position: absolute;
      inset: 0;
      background:
        radial-gradient(ellipse 70% 60% at 75% 50%, rgba(13,71,161,0.35) 0%, transparent 70%),
        radial-gradient(ellipse 40% 40% at 80% 20%, rgba(0,198,255,0.1) 0%, transparent 60%);
      pointer-events: none;
    }

    .hero-content { position: relative; z-index: 2; max-width: 700px; }

    .hero-tag {
      font-family: 'Share Tech Mono', monospace;
      font-size: 12px;
      letter-spacing: 5px;
      color: var(--electric);
      text-transform: uppercase;
      margin-bottom: 24px;
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .hero-tag::before { content: ''; width: 30px; height: 1px; background: var(--electric); }

    h1 {
      font-family: 'Bebas Neue', sans-serif;
      font-size: clamp(64px, 9vw, 110px);
      line-height: 0.9;
      letter-spacing: 2px;
      margin-bottom: 28px;
    }

    h1 .highlight { color: var(--electric); display: block; }

    .hero-desc {
      font-size: 18px;
      color: var(--gray);
      max-width: 520px;
      margin-bottom: 48px;
      font-weight: 400;
      line-height: 1.7;
    }

    .btn-group { display: flex; gap: 18px; flex-wrap: wrap; }

    .hero-visual {
      position: absolute;
      right: 60px;
      top: 50%;
      transform: translateY(-50%);
      width: min(480px, 42vw);
      aspect-ratio: 1;
      z-index: 1;
    }

    .shield-main { width: 100%; height: 100%; animation: shieldPulse 4s ease-in-out infinite; }

    @keyframes shieldPulse {
      0%, 100% { filter: drop-shadow(0 0 20px rgba(0,198,255,0.3)); }
      50% { filter: drop-shadow(0 0 50px rgba(0,198,255,0.7)); }
    }

    .ring { animation: rotateSlow 20s linear infinite; transform-origin: center; }
    .ring2 { animation: rotateSlow 14s linear infinite reverse; }

    @keyframes rotateSlow { from { transform: rotate(0deg); } to { transform: rotate(360deg); } }

    /* STATS BAR */
    .stats-bar {
      padding: 60px;
      background: rgba(13,71,161,0.08);
      border-top: 1px solid rgba(0,198,255,0.1);
      border-bottom: 1px solid rgba(0,198,255,0.1);
      position: relative;
      z-index: 1;
    }

    .stats-grid {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 40px;
      text-align: center;
    }

    .stat-number {
      font-family: 'Bebas Neue', sans-serif;
      font-size: 52px;
      color: var(--electric);
      letter-spacing: 2px;
      line-height: 1;
    }

    .stat-label {
      font-size: 12px;
      letter-spacing: 3px;
      text-transform: uppercase;
      color: var(--gray);
      margin-top: 6px;
      font-weight: 500;
    }

    /* ABOUT */
    #about { padding: 120px 60px; }

    .about-inner {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 100px;
      align-items: center;
    }

    .about-text p {
      color: var(--gray);
      font-size: 16px;
      line-height: 1.8;
      margin-bottom: 20px;
      font-weight: 400;
    }

    .about-values { list-style: none; display: flex; flex-direction: column; gap: 20px; margin-top: 36px; }

    .about-val { display: flex; gap: 16px; align-items: flex-start; }

    .val-icon {
      width: 42px; height: 42px; flex-shrink: 0;
      background: rgba(0,198,255,0.07);
      border: 1px solid rgba(0,198,255,0.2);
      display: flex; align-items: center; justify-content: center;
      font-size: 17px;
      clip-path: polygon(6px 0%, 100% 0%, calc(100% - 6px) 100%, 0% 100%);
    }

    .val-title { font-family: 'Bebas Neue', sans-serif; font-size: 18px; letter-spacing: 2px; margin-bottom: 4px; }
    .val-desc { color: var(--gray); font-size: 14px; line-height: 1.6; }

    .about-card {
      background: rgba(10,15,30,0.9);
      border: 1px solid rgba(0,198,255,0.12);
      padding: 50px 46px;
      position: relative;
    }

    .about-card::after {
      content: ''; position: absolute; inset: 10px;
      border: 1px solid rgba(0,198,255,0.05); pointer-events: none;
    }

    .cert-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; margin-top: 28px; }

    .cert-item {
      background: rgba(0,198,255,0.04);
      border: 1px solid rgba(0,198,255,0.1);
      padding: 18px;
      text-align: center;
    }

    .cert-val { font-family: 'Bebas Neue', sans-serif; font-size: 34px; color: var(--electric); letter-spacing: 2px; line-height: 1; }
    .cert-label { font-size: 11px; letter-spacing: 3px; text-transform: uppercase; color: var(--gray); margin-top: 6px; }

    /* SERVICES */
    #services {
      padding: 120px 60px;
      background: rgba(13,71,161,0.05);
      border-top: 1px solid rgba(0,198,255,0.08);
    }

    .services-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 2px; }

    .service-card {
      background: rgba(10,15,30,0.8);
      border: 1px solid rgba(0,198,255,0.08);
      padding: 44px 38px;
      position: relative;
      overflow: hidden;
      transition: border-color .3s, background .3s;
    }

    .service-card::before {
      content: ''; position: absolute; top: 0; left: 0;
      width: 3px; height: 0; background: var(--electric);
      transition: height .4s ease;
    }

    .service-card:hover { border-color: rgba(0,198,255,0.25); background: rgba(13,71,161,0.12); }
    .service-card:hover::before { height: 100%; }

    .service-icon {
      width: 50px; height: 50px;
      background: rgba(0,198,255,0.07);
      border: 1px solid rgba(0,198,255,0.2);
      display: flex; align-items: center; justify-content: center;
      margin-bottom: 24px; font-size: 22px;
      clip-path: polygon(6px 0%, 100% 0%, calc(100% - 6px) 100%, 0% 100%);
    }

    .service-title { font-family: 'Bebas Neue', sans-serif; font-size: 24px; letter-spacing: 2px; margin-bottom: 12px; }
    .service-desc { color: var(--gray); font-size: 14px; line-height: 1.7; }

    .service-num {
      position: absolute; top: 24px; right: 32px;
      font-family: 'Share Tech Mono', monospace;
      font-size: 11px; color: rgba(0,198,255,0.18); letter-spacing: 2px;
    }

    /* PRICES */
    #prices { padding: 120px 60px; }

    .prices-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 24px; margin-top: 64px; }

    .price-card {
      background: rgba(10,15,30,0.85);
      border: 1px solid rgba(0,198,255,0.1);
      padding: 48px 40px;
      position: relative;
      transition: border-color .3s, transform .3s;
    }

    .price-card:hover { border-color: rgba(0,198,255,0.35); transform: translateY(-4px); }

    .price-card.featured {
      border-color: rgba(0,198,255,0.4);
      background: rgba(13,71,161,0.15);
    }

    .price-card.featured::before {
      content: 'MOST POPULAR';
      position: absolute; top: -1px; left: 50%;
      transform: translateX(-50%);
      background: var(--electric); color: var(--black);
      font-family: 'Share Tech Mono', monospace;
      font-size: 10px; letter-spacing: 3px;
      padding: 5px 18px;
      clip-path: polygon(6px 0%, 100% 0%, calc(100% - 6px) 100%, 0% 100%);
      white-space: nowrap;
    }

    .price-tier { font-family: 'Share Tech Mono', monospace; font-size: 11px; letter-spacing: 4px; color: var(--electric); margin-bottom: 12px; }
    .price-name { font-family: 'Bebas Neue', sans-serif; font-size: 30px; letter-spacing: 2px; margin-bottom: 20px; }

    .price-amount { display: flex; align-items: baseline; gap: 4px; margin-bottom: 4px; }
    .price-currency { font-family: 'Bebas Neue', sans-serif; font-size: 22px; color: var(--electric); }
    .price-number { font-family: 'Bebas Neue', sans-serif; font-size: 60px; line-height: 1; color: var(--white); letter-spacing: 2px; }
    .price-period { font-size: 13px; color: var(--gray); letter-spacing: 2px; }

    .price-desc {
      color: var(--gray); font-size: 14px; margin-bottom: 28px; line-height: 1.6;
      padding-top: 16px; margin-top: 16px;
      border-top: 1px solid rgba(0,198,255,0.1);
    }

    .price-features { list-style: none; display: flex; flex-direction: column; gap: 11px; margin-bottom: 34px; }

    .price-features li {
      display: flex; align-items: center; gap: 12px;
      font-size: 14px; font-weight: 500; color: var(--white);
    }

    .price-features li::before { content: '✓'; font-family: 'Share Tech Mono', monospace; color: var(--electric); font-size: 12px; flex-shrink: 0; }
    .price-features li.off { color: var(--gray); }
    .price-features li.off::before { content: '—'; color: rgba(0,198,255,0.22); }

    .price-cta {
      width: 100%; display: block; text-align: center;
      padding: 14px; font-family: 'Rajdhani', sans-serif;
      font-weight: 700; font-size: 14px; letter-spacing: 3px;
      text-transform: uppercase; text-decoration: none;
      border: 1px solid rgba(0,198,255,0.3); color: var(--electric);
      transition: background .2s, color .2s, border-color .2s;
      clip-path: polygon(10px 0%, 100% 0%, calc(100% - 10px) 100%, 0% 100%);
    }

    .price-cta:hover, .price-card.featured .price-cta {
      background: var(--electric); color: var(--black); border-color: var(--electric);
    }

    /* CONTACT */
    #contact {
      padding: 120px 60px;
      background: rgba(13,71,161,0.05);
      border-top: 1px solid rgba(0,198,255,0.08);
    }

    .contact-inner { display: grid; grid-template-columns: 1fr 1.4fr; gap: 80px; align-items: start; }

    .contact-info { display: flex; flex-direction: column; gap: 28px; margin-top: 36px; }

    .contact-item { display: flex; gap: 18px; align-items: flex-start; }

    .contact-icon {
      width: 44px; height: 44px; flex-shrink: 0;
      background: rgba(0,198,255,0.07);
      border: 1px solid rgba(0,198,255,0.2);
      display: flex; align-items: center; justify-content: center;
      font-size: 17px;
      clip-path: polygon(6px 0%, 100% 0%, calc(100% - 6px) 100%, 0% 100%);
    }

    .contact-item-title { font-family: 'Bebas Neue', sans-serif; font-size: 17px; letter-spacing: 2px; margin-bottom: 4px; }
    .contact-item-val { color: var(--gray); font-size: 14px; line-height: 1.6; }

    .contact-form {
      background: rgba(10,15,30,0.85);
      border: 1px solid rgba(0,198,255,0.1);
      padding: 48px;
    }

    .form-row { display: grid; grid-template-columns: 1fr 1fr; gap: 18px; }

    .form-group { display: flex; flex-direction: column; gap: 8px; margin-bottom: 18px; }

    .form-group label {
      font-family: 'Share Tech Mono', monospace;
      font-size: 11px; letter-spacing: 3px;
      color: var(--electric); text-transform: uppercase;
    }

    .form-group input,
    .form-group select,
    .form-group textarea {
      background: rgba(0,198,255,0.04);
      border: 1px solid rgba(0,198,255,0.15);
      color: var(--white);
      padding: 13px 17px;
      font-family: 'Rajdhani', sans-serif;
      font-size: 15px; font-weight: 500;
      outline: none;
      transition: border-color .2s, background .2s;
      clip-path: polygon(8px 0%, 100% 0%, calc(100% - 8px) 100%, 0% 100%);
    }

    .form-group select option { background: #0a0f1e; }

    .form-group input:focus,
    .form-group select:focus,
    .form-group textarea:focus {
      border-color: var(--electric);
      background: rgba(0,198,255,0.07);
    }

    .form-group textarea { resize: vertical; min-height: 110px; }

    .form-submit { width: 100%; margin-top: 8px; clip-path: polygon(12px 0%, 100% 0%, calc(100% - 12px) 100%, 0% 100%); }

    /* FAQ */
    #faq { padding: 120px 60px; }

    .faq-container { max-width: 860px; margin: 60px auto 0; }

    .faq-item {
      border: 1px solid rgba(0,198,255,0.1);
      margin-bottom: 8px;
      overflow: hidden;
      transition: border-color .3s;
    }

    .faq-item.open { border-color: rgba(0,198,255,0.3); }

    .faq-question {
      width: 100%; background: rgba(10,15,30,0.8);
      border: none; padding: 22px 30px;
      display: flex; justify-content: space-between; align-items: center;
      cursor: pointer; text-align: left; gap: 20px;
      transition: background .2s;
    }

    .faq-question:hover, .faq-item.open .faq-question { background: rgba(13,71,161,0.12); }

    .faq-q-text { font-family: 'Rajdhani', sans-serif; font-weight: 700; font-size: 17px; letter-spacing: 1px; color: var(--white); }

    .faq-icon {
      width: 28px; height: 28px; flex-shrink: 0;
      background: rgba(0,198,255,0.08);
      border: 1px solid rgba(0,198,255,0.2);
      display: flex; align-items: center; justify-content: center;
      font-family: 'Bebas Neue', sans-serif; font-size: 20px;
      color: var(--electric);
      transition: transform .3s, background .2s;
    }

    .faq-item.open .faq-icon { transform: rotate(45deg); background: rgba(0,198,255,0.15); }

    .faq-answer { max-height: 0; overflow: hidden; transition: max-height .4s ease; }
    .faq-item.open .faq-answer { max-height: 500px; }

    .faq-answer-inner {
      padding: 20px 30px 26px;
      color: var(--gray); font-size: 15px; line-height: 1.8; font-weight: 400;
      border-top: 1px solid rgba(0,198,255,0.07);
    }

    /* FOOTER */
    footer {
      background: rgba(3,5,12,0.97);
      border-top: 1px solid rgba(0,198,255,0.1);
      padding: 70px 60px 36px;
      position: relative; z-index: 1;
    }

    .footer-grid { display: grid; grid-template-columns: 2fr 1fr 1fr 1fr; gap: 60px; margin-bottom: 60px; }

    .footer-desc { color: var(--gray); font-size: 14px; line-height: 1.7; margin-top: 18px; max-width: 280px; }

    .footer-title { font-family: 'Bebas Neue', sans-serif; font-size: 16px; letter-spacing: 3px; color: var(--electric); margin-bottom: 20px; }

    .footer-links { list-style: none; display: flex; flex-direction: column; gap: 10px; }

    .footer-links a { color: var(--gray); text-decoration: none; font-size: 14px; font-weight: 500; letter-spacing: 1px; transition: color .2s; }
    .footer-links a:hover { color: var(--electric); }

    .footer-bottom {
      border-top: 1px solid rgba(255,255,255,0.06);
      padding-top: 28px; display: flex; justify-content: space-between; align-items: center;
    }

    .footer-copy { color: var(--gray); font-size: 13px; letter-spacing: 1px; }
    .footer-mono { font-family: 'Share Tech Mono', monospace; font-size: 11px; color: rgba(0,198,255,0.35); letter-spacing: 3px; }

    /* RESPONSIVE */
    @media (max-width: 1100px) {
      nav { padding: 14px 24px; }
      .nav-links { display: none; }
      #home { padding: 120px 24px 80px; }
      .stats-bar { padding: 50px 24px; }
      .stats-grid { grid-template-columns: repeat(2,1fr); }
      #about, #services, #prices, #contact, #faq { padding: 80px 24px; }
      .hero-visual { display: none; }
      .about-inner, .contact-inner { grid-template-columns: 1fr; gap: 50px; }
      .services-grid, .prices-grid { grid-template-columns: 1fr; }
      .form-row { grid-template-columns: 1fr; }
      footer { padding: 50px 24px 28px; }
      .footer-grid { grid-template-columns: 1fr 1fr; gap: 36px; }
    }
  </style>
</head>
<body>

<!-- NAV -->
<nav id="main-nav">
  <a href="#home" class="logo">
    <svg width="40" height="40" viewBox="0 0 48 54" fill="none">
      <path d="M24 2L4 11V27C4 38.6 13 49.4 24 52C35 49.4 44 38.6 44 27V11L24 2Z"
        fill="rgba(0,198,255,0.1)" stroke="#00c6ff" stroke-width="1.5"/>
      <path d="M24 8L10 15.5V27C10 35.5 16.5 43.4 24 46C31.5 43.4 38 35.5 38 27V15.5L24 8Z"
        fill="rgba(0,198,255,0.07)" stroke="rgba(0,198,255,0.3)" stroke-width="1"/>
      <path d="M18 26l4 4 8-9" stroke="#00c6ff" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"/>
    </svg>
    <div class="logo-text">
      Samuel Security Shield
      <span>PROTECTION CORP</span>
    </div>
  </a>
  <ul class="nav-links">
    <li><a href="#home">Home</a></li>
    <li><a href="#about">About Us</a></li>
    <li><a href="#services">Services</a></li>
    <li><a href="#prices">Prices</a></li>
    <li><a href="#faq">FAQ</a></li>
    <li><a href="#contact" class="nav-cta">Contact</a></li>
  </ul>
</nav>

<!-- ════════════════════ HOME ════════════════════ -->
<section id="home">
  <div class="hero-bg"></div>
  <div class="hero-content">
    <div class="hero-tag">Elite-Level Security</div>
    <h1>
      PROTECTION<br>
      <span class="highlight">WITHOUT</span>
      COMPROMISE
    </h1>
    <p class="hero-desc">
      Samuel Security Shield delivers comprehensive security solutions for businesses, institutions, and individuals. Cutting-edge technology backed by certified experts who never sleep.
    </p>
    <div class="btn-group">
      <a href="#contact" class="btn-primary">Request a Consultation</a>
      <a href="#services" class="btn-outline">View Services</a>
    </div>
  </div>
  <div class="hero-visual">
    <svg class="shield-main" viewBox="0 0 400 400" fill="none">
      <g class="ring">
        <circle cx="200" cy="200" r="170" stroke="rgba(0,198,255,0.12)" stroke-width="1" stroke-dasharray="8 6"/>
      </g>
      <g class="ring2">
        <circle cx="200" cy="200" r="145" stroke="rgba(0,198,255,0.08)" stroke-width="1" stroke-dasharray="4 8"/>
      </g>
      <circle cx="200" cy="30" r="4" fill="rgba(0,198,255,0.5)"/>
      <circle cx="200" cy="370" r="4" fill="rgba(0,198,255,0.5)"/>
      <circle cx="30" cy="200" r="4" fill="rgba(0,198,255,0.5)"/>
      <circle cx="370" cy="200" r="4" fill="rgba(0,198,255,0.5)"/>
      <path d="M200 70 L310 115 L310 205 C310 270 260 320 200 338 C140 320 90 270 90 205 L90 115 Z"
        fill="rgba(0,198,255,0.05)" stroke="rgba(0,198,255,0.5)" stroke-width="1.5"/>
      <path d="M200 92 L292 130 L292 205 C292 258 248 302 200 318 C152 302 108 258 108 205 L108 130 Z"
        fill="rgba(13,71,161,0.15)" stroke="rgba(0,198,255,0.25)" stroke-width="1"/>
      <path d="M162 204 L185 228 L238 172" stroke="#00c6ff" stroke-width="5" stroke-linecap="round" stroke-linejoin="round"/>
      <circle cx="200" cy="200" r="55" fill="rgba(0,198,255,0.04)"/>
    </svg>
  </div>
</section>

<!-- Stats Bar -->
<div class="stats-bar">
  <div class="stats-grid">
    <div class="stat-item fade-up">
      <div class="stat-number">15+</div>
      <div class="stat-label">Years of Experience</div>
    </div>
    <div class="stat-item fade-up" style="transition-delay:.1s">
      <div class="stat-number">500+</div>
      <div class="stat-label">Clients Protected</div>
    </div>
    <div class="stat-item fade-up" style="transition-delay:.2s">
      <div class="stat-number">99.8%</div>
      <div class="stat-label">Success Rate</div>
    </div>
    <div class="stat-item fade-up" style="transition-delay:.3s">
      <div class="stat-number">24/7</div>
      <div class="stat-label">Continuous Monitoring</div>
    </div>
  </div>
</div>

<!-- ════════════════════ ABOUT US ════════════════════ -->
<section id="about">
  <div class="about-inner">
    <div class="fade-up">
      <div class="section-tag">// About Us</div>
      <h2>WHO WE <em>ARE</em></h2>
      <div class="about-text" style="margin-top:28px">
        <p>Founded in 2009, Samuel Security Shield has grown into one of the most trusted names in comprehensive security. We protect what matters most — your people, your assets, and your future.</p>
        <p>Our team of over 350 certified security professionals operates across 12 cities, combining military-grade training with cutting-edge technology to deliver solutions that simply cannot fail.</p>
        <p>We don't just respond to threats. We anticipate them.</p>
      </div>
      <ul class="about-values">
        <li class="about-val">
          <div class="val-icon">⚡</div>
          <div>
            <div class="val-title">Rapid Response</div>
            <div class="val-desc">Average incident response under 3 minutes with region-wide coverage.</div>
          </div>
        </li>
        <li class="about-val">
          <div class="val-icon">🎯</div>
          <div>
            <div class="val-title">Elite Personnel</div>
            <div class="val-desc">Internationally certified operatives with continuous tactical training.</div>
          </div>
        </li>
        <li class="about-val">
          <div class="val-icon">🔧</div>
          <div>
            <div class="val-title">Proprietary Technology</div>
            <div class="val-desc">SSS-Core AI platform with real-time reporting and predictive analytics.</div>
          </div>
        </li>
      </ul>
    </div>
    <div class="fade-up" style="transition-delay:.2s">
      <div class="about-card">
        <div class="section-tag">// Certifications & Numbers</div>
        <div class="cert-grid">
          <div class="cert-item"><div class="cert-val">ISO</div><div class="cert-label">27001 Certified</div></div>
          <div class="cert-item"><div class="cert-val">A+</div><div class="cert-label">Risk Rating</div></div>
          <div class="cert-item"><div class="cert-val">350</div><div class="cert-label">Active Operatives</div></div>
          <div class="cert-item"><div class="cert-val">12</div><div class="cert-label">Cities Covered</div></div>
          <div class="cert-item"><div class="cert-val">500+</div><div class="cert-label">Clients Protected</div></div>
          <div class="cert-item"><div class="cert-val">15yr</div><div class="cert-label">In Operation</div></div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ════════════════════ SERVICES ════════════════════ -->
<section id="services">
  <div style="margin-bottom:60px" class="fade-up">
    <div class="section-tag">// Our Services</div>
    <h2>TOTAL <em>SECURITY</em> SOLUTIONS</h2>
  </div>
  <div class="services-grid">
    <div class="service-card fade-up">
      <span class="service-num">01</span>
      <div class="service-icon">🛡️</div>
      <div class="service-title">Physical Security</div>
      <div class="service-desc">Highly trained personnel for the protection of facilities, events, and executives. Certified guards available 24/7 with immediate response protocols.</div>
    </div>
    <div class="service-card fade-up" style="transition-delay:.1s">
      <span class="service-num">02</span>
      <div class="service-icon">📡</div>
      <div class="service-title">Monitoring & CCTV</div>
      <div class="service-desc">Next-generation video surveillance systems with artificial intelligence for intruder detection, facial analysis, and real-time alerts.</div>
    </div>
    <div class="service-card fade-up" style="transition-delay:.2s">
      <span class="service-num">03</span>
      <div class="service-icon">🔐</div>
      <div class="service-title">Cybersecurity</div>
      <div class="service-desc">Digital infrastructure protection against cyber threats, DDoS attacks, phishing, and vulnerabilities across corporate networks.</div>
    </div>
    <div class="service-card fade-up" style="transition-delay:.3s">
      <span class="service-num">04</span>
      <div class="service-icon">🚨</div>
      <div class="service-title">Alarms & Control</div>
      <div class="service-desc">Installation and management of smart alarm systems with automatic response, IoT integration, and centralized control panels.</div>
    </div>
    <div class="service-card fade-up" style="transition-delay:.4s">
      <span class="service-num">05</span>
      <div class="service-icon">🏢</div>
      <div class="service-title">Access Control</div>
      <div class="service-desc">Biometric and smart card solutions for access management in corporate buildings, factories, and critical facilities.</div>
    </div>
    <div class="service-card fade-up" style="transition-delay:.5s">
      <span class="service-num">06</span>
      <div class="service-icon">📋</div>
      <div class="service-title">Risk Consulting</div>
      <div class="service-desc">Vulnerability assessments, security audits, and customized contingency plans tailored to each organization's specific needs.</div>
    </div>
  </div>
</section>

<!-- ════════════════════ PRICES ════════════════════ -->
<section id="prices">
  <div style="text-align:center" class="fade-up">
    <div class="section-tag">// Pricing Plans</div>
    <h2>TRANSPARENT <em>PRICING</em></h2>
    <p style="color:var(--gray);font-size:16px;margin-top:16px;max-width:520px;margin-left:auto;margin-right:auto;font-weight:400;">Choose the protection level that fits your needs. All plans include 24/7 support and our service guarantee.</p>
  </div>
  <div class="prices-grid">

    <div class="price-card fade-up">
      <div class="price-tier">// Starter</div>
      <div class="price-name">Shield Basic</div>
      <div class="price-amount">
        <span class="price-currency">$</span>
        <span class="price-number">299</span>
      </div>
      <div class="price-period">/ month</div>
      <div class="price-desc">Ideal for small businesses and residential properties looking for reliable entry-level security coverage.</div>
      <ul class="price-features">
        <li>1 Security Guard (8h/day)</li>
        <li>Basic CCTV Monitoring</li>
        <li>Alarm System Installation</li>
        <li>Email Incident Reports</li>
        <li>Emergency Hotline Access</li>
        <li class="off">Cybersecurity Module</li>
        <li class="off">Biometric Access Control</li>
        <li class="off">Dedicated Account Manager</li>
      </ul>
      <a href="#contact" class="price-cta">Get Started</a>
    </div>

    <div class="price-card featured fade-up" style="transition-delay:.15s">
      <div class="price-tier">// Professional</div>
      <div class="price-name">Shield Pro</div>
      <div class="price-amount">
        <span class="price-currency">$</span>
        <span class="price-number">749</span>
      </div>
      <div class="price-period">/ month</div>
      <div class="price-desc">Our most popular plan. Full-coverage security for mid-size companies, warehouses, and multi-site operations.</div>
      <ul class="price-features">
        <li>3 Security Guards (24h)</li>
        <li>AI-Powered CCTV Network</li>
        <li>Smart Alarm System</li>
        <li>Real-Time Dashboard Access</li>
        <li>Emergency Rapid Response</li>
        <li>Cybersecurity Module</li>
        <li>Biometric Access Control</li>
        <li class="off">Dedicated Account Manager</li>
      </ul>
      <a href="#contact" class="price-cta">Get Started</a>
    </div>

    <div class="price-card fade-up" style="transition-delay:.3s">
      <div class="price-tier">// Enterprise</div>
      <div class="price-name">Shield Elite</div>
      <div class="price-amount">
        <span class="price-currency">$</span>
        <span class="price-number">1,999</span>
      </div>
      <div class="price-period">/ month</div>
      <div class="price-desc">Full-spectrum protection for large corporations, government facilities, and critical infrastructure environments.</div>
      <ul class="price-features">
        <li>Unlimited Security Personnel</li>
        <li>Military-Grade CCTV Network</li>
        <li>Integrated Alarm + IoT Hub</li>
        <li>Live Monitoring Command Center</li>
        <li>&lt;3 Min Emergency Response</li>
        <li>Advanced Cybersecurity Suite</li>
        <li>Multi-Site Access Control</li>
        <li>Dedicated Account Manager</li>
      </ul>
      <a href="#contact" class="price-cta">Contact for Quote</a>
    </div>

  </div>
  <p class="fade-up" style="text-align:center;color:var(--gray);font-size:13px;margin-top:28px;letter-spacing:1px;font-weight:400;">All prices in USD. Custom enterprise quotes available. No hidden fees.</p>
</section>

<!-- ════════════════════ CONTACT ════════════════════ -->
<section id="contact">
  <div class="contact-inner">
    <div class="fade-up">
      <div class="section-tag">// Get In Touch</div>
      <h2>LET'S <em>TALK</em> SECURITY</h2>
      <p style="color:var(--gray);font-size:15px;line-height:1.7;margin-top:18px;max-width:380px;font-weight:400;">
        Ready to protect what matters most? Reach out and receive a free, no-obligation security assessment within 24 hours.
      </p>
      <div class="contact-info">
        <div class="contact-item">
          <div class="contact-icon">📞</div>
          <div>
            <div class="contact-item-title">Phone</div>
            <div class="contact-item-val">+1 (800) SSS-0001<br>Available 24/7 for emergencies</div>
          </div>
        </div>
        <div class="contact-item">
          <div class="contact-icon">✉️</div>
          <div>
            <div class="contact-item-title">Email</div>
            <div class="contact-item-val">info@samuelsss.com<br>contact@samuelsss.com</div>
          </div>
        </div>
        <div class="contact-item">
          <div class="contact-icon">📍</div>
          <div>
            <div class="contact-item-title">Headquarters</div>
            <div class="contact-item-val">1 Security Avenue, Suite 400<br>New York, NY 10001</div>
          </div>
        </div>
        <div class="contact-item">
          <div class="contact-icon">🕐</div>
          <div>
            <div class="contact-item-title">Office Hours</div>
            <div class="contact-item-val">Mon–Fri: 8:00 AM – 7:00 PM<br>Emergency line: 24/7</div>
          </div>
        </div>
      </div>
    </div>

    <div class="fade-up" style="transition-delay:.2s">
      <div class="contact-form">
        <div class="section-tag">// Send a Message</div>
        <br>
        <div class="form-row">
          <div class="form-group">
            <label>First Name</label>
            <input type="text" placeholder="John" />
          </div>
          <div class="form-group">
            <label>Last Name</label>
            <input type="text" placeholder="Doe" />
          </div>
        </div>
        <div class="form-row">
          <div class="form-group">
            <label>Email</label>
            <input type="email" placeholder="john@company.com" />
          </div>
          <div class="form-group">
            <label>Phone</label>
            <input type="tel" placeholder="+1 (555) 000-0000" />
          </div>
        </div>
        <div class="form-group">
          <label>Service of Interest</label>
          <select>
            <option value="">Select a service...</option>
            <option>Physical Security</option>
            <option>Monitoring & CCTV</option>
            <option>Cybersecurity</option>
            <option>Alarms & Control</option>
            <option>Access Control</option>
            <option>Risk Consulting</option>
            <option>Custom / Enterprise</option>
          </select>
        </div>
        <div class="form-group">
          <label>Message</label>
          <textarea placeholder="Tell us about your security needs..."></textarea>
        </div>
        <button class="btn-primary form-submit">Send Message →</button>
      </div>
    </div>
  </div>
</section>

<!-- ════════════════════ FAQ ════════════════════ -->
<section id="faq">
  <div style="text-align:center" class="fade-up">
    <div class="section-tag">// FAQ</div>
    <h2>FREQUENTLY ASKED <em>QUESTIONS</em></h2>
    <p style="color:var(--gray);font-size:16px;margin-top:16px;max-width:520px;margin-left:auto;margin-right:auto;font-weight:400;">Everything you need to know about our services, plans, and operations.</p>
  </div>
  <div class="faq-container">

    <div class="faq-item fade-up">
      <button class="faq-question">
        <span class="faq-q-text">What areas do you currently serve?</span>
        <span class="faq-icon">+</span>
      </button>
      <div class="faq-answer">
        <div class="faq-answer-inner">We currently operate in 12 major cities across the United States, with regional offices in New York, Los Angeles, Chicago, Houston, Miami, and seven additional metropolitan areas. We also provide remote cybersecurity and monitoring services nationwide. Contact us to confirm coverage in your specific location.</div>
      </div>
    </div>

    <div class="faq-item fade-up" style="transition-delay:.05s">
      <button class="faq-question">
        <span class="faq-q-text">How quickly can you deploy a security team?</span>
        <span class="faq-icon">+</span>
      </button>
      <div class="faq-answer">
        <div class="faq-answer-inner">For existing clients on Shield Pro and Shield Elite plans, our average emergency response time is under 3 minutes within covered zones. For new deployments, we can typically have a security team on-site within 24–48 hours of contract signing, depending on scope and location.</div>
      </div>
    </div>

    <div class="faq-item fade-up" style="transition-delay:.1s">
      <button class="faq-question">
        <span class="faq-q-text">Are your security guards armed?</span>
        <span class="faq-icon">+</span>
      </button>
      <div class="faq-answer">
        <div class="faq-answer-inner">We offer both armed and unarmed security personnel depending on your needs and jurisdiction requirements. All armed guards hold valid state licenses and undergo extensive background checks, psychological evaluations, and annual retraining. We work closely with clients to determine the appropriate level of security presence.</div>
      </div>
    </div>

    <div class="faq-item fade-up" style="transition-delay:.15s">
      <button class="faq-question">
        <span class="faq-q-text">Can I customize my security plan?</span>
        <span class="faq-icon">+</span>
      </button>
      <div class="faq-answer">
        <div class="faq-answer-inner">Absolutely. While our three standard plans cover the most common security needs, every client is unique. Our Shield Elite plan is fully customizable, and we can build bespoke packages for any tier. Contact our team to schedule a free consultation and we'll design a solution around your exact requirements and budget.</div>
      </div>
    </div>

    <div class="faq-item fade-up" style="transition-delay:.2s">
      <button class="faq-question">
        <span class="faq-q-text">What does your cybersecurity service include?</span>
        <span class="faq-icon">+</span>
      </button>
      <div class="faq-answer">
        <div class="faq-answer-inner">Our cybersecurity module covers network vulnerability assessments, 24/7 threat monitoring, firewall configuration and management, phishing simulations and employee training, incident response planning, and compliance support (SOC 2, HIPAA, PCI-DSS). The advanced suite in Shield Elite also includes penetration testing and a dedicated SOC analyst.</div>
      </div>
    </div>

    <div class="faq-item fade-up" style="transition-delay:.25s">
      <button class="faq-question">
        <span class="faq-q-text">What is your cancellation policy?</span>
        <span class="faq-icon">+</span>
      </button>
      <div class="faq-answer">
        <div class="faq-answer-inner">Our standard contracts are month-to-month with a 30-day written notice period for cancellation. Annual contracts offer discounted rates and include a 30-day money-back guarantee. We believe in earning your business every month — if we're not meeting your expectations, we want to know so we can make it right.</div>
      </div>
    </div>

    <div class="faq-item fade-up" style="transition-delay:.3s">
      <button class="faq-question">
        <span class="faq-q-text">Do you offer free security assessments?</span>
        <span class="faq-icon">+</span>
      </button>
      <div class="faq-answer">
        <div class="faq-answer-inner">Yes. We offer a complimentary on-site or remote security assessment for all prospective clients. One of our certified consultants will evaluate your vulnerabilities, recommend solutions, and provide a detailed report — with no obligation to purchase. Use the contact form above or call us to schedule yours today.</div>
      </div>
    </div>

  </div>
</section>

<!-- FOOTER -->
<footer>
  <div class="footer-grid">
    <div>
      <a href="#home" class="logo" style="text-decoration:none">
        <svg width="36" height="36" viewBox="0 0 48 54" fill="none">
          <path d="M24 2L4 11V27C4 38.6 13 49.4 24 52C35 49.4 44 38.6 44 27V11L24 2Z"
            fill="rgba(0,198,255,0.1)" stroke="#00c6ff" stroke-width="1.5"/>
          <path d="M18 26l4 4 8-9" stroke="#00c6ff" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"/>
        </svg>
        <div class="logo-text">
          Samuel Security Shield
          <span>PROTECTION CORP</span>
        </div>
      </a>
      <p class="footer-desc">Protecting what matters most since 2009. Comprehensive security solutions for a world that never sleeps.</p>
    </div>
    <div>
      <div class="footer-title">Navigation</div>
      <ul class="footer-links">
        <li><a href="#home">Home</a></li>
        <li><a href="#about">About Us</a></li>
        <li><a href="#services">Services</a></li>
        <li><a href="#prices">Prices</a></li>
        <li><a href="#faq">FAQ</a></li>
        <li><a href="#contact">Contact</a></li>
      </ul>
    </div>
    <div>
      <div class="footer-title">Services</div>
      <ul class="footer-links">
        <li><a href="#services">Physical Security</a></li>
        <li><a href="#services">CCTV Monitoring</a></li>
        <li><a href="#services">Cybersecurity</a></li>
        <li><a href="#services">Access Control</a></li>
        <li><a href="#services">Risk Consulting</a></li>
      </ul>
    </div>
    <div>
      <div class="footer-title">Contact</div>
      <ul class="footer-links">
        <li><a href="#">+1 (800) SSS-0001</a></li>
        <li><a href="#">info@samuelsss.com</a></li>
        <li><a href="#">1 Security Ave, New York</a></li>
        <li><a href="#">24/7 Emergency Line</a></li>
      </ul>
    </div>
  </div>
  <div class="footer-bottom">
    <div class="footer-copy">© 2025 Samuel Security Shield. All rights reserved.</div>
    <div class="footer-mono">SYSTEM ACTIVE // SSS-v2.5</div>
  </div>
</footer>

<script>
  // Scroll fade-in
  const observer = new IntersectionObserver(
    entries => entries.forEach(e => { if (e.isIntersecting) e.target.classList.add('visible'); }),
    { threshold: 0.1 }
  );
  document.querySelectorAll('.fade-up').forEach(el => observer.observe(el));

  // Nav hide/show
  let lastScroll = 0;
  const nav = document.getElementById('main-nav');
  window.addEventListener('scroll', () => {
    const cur = window.scrollY;
    nav.style.transform = (cur > lastScroll && cur > 80) ? 'translateY(-100%)' : 'translateY(0)';
    lastScroll = cur;
  }, { passive: true });

  // FAQ accordion
  document.querySelectorAll('.faq-question').forEach(btn => {
    btn.addEventListener('click', () => {
      const item = btn.closest('.faq-item');
      const isOpen = item.classList.contains('open');
      document.querySelectorAll('.faq-item.open').forEach(i => i.classList.remove('open'));
      if (!isOpen) item.classList.add('open');
    });
  });

  // Stat counters
  const statsObs = new IntersectionObserver(entries => {
    entries.forEach(e => {
      if (!e.isIntersecting) return;
      e.target.querySelectorAll('.stat-number').forEach(n => {
        const t = n.textContent;
        if (t.includes('%') || t.includes('/')) return;
        const num = parseFloat(t.replace(/[^0-9.]/g, ''));
        const suffix = t.replace(/[0-9.,]/g, '');
        let start = null;
        const step = ts => {
          if (!start) start = ts;
          const prog = Math.min((ts - start) / 1800, 1);
          const ease = 1 - Math.pow(1 - prog, 3);
          n.textContent = Math.floor(ease * num) + suffix;
          if (prog < 1) requestAnimationFrame(step);
          else n.textContent = t;
        };
        requestAnimationFrame(step);
      });
      statsObs.unobserve(e.target);
    });
  }, { threshold: 0.3 });

  const statsBar = document.querySelector('.stats-bar');
  if (statsBar) statsObs.observe(statsBar);
</script>
</body>
</html>
