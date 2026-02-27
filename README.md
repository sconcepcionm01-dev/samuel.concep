<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Samuel Security Shield</title>
  <!-- Translated to English -->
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
      --accent: #ff6b2b;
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

    /* ── GRID OVERLAY ── */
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

    /* ── NAV ── */
    nav {
      position: fixed;
      top: 0; left: 0; right: 0;
      z-index: 100;
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 18px 60px;
      background: rgba(6,8,16,0.85);
      backdrop-filter: blur(12px);
      border-bottom: 1px solid rgba(0,198,255,0.12);
    }

    .logo {
      display: flex;
      align-items: center;
      gap: 14px;
      text-decoration: none;
    }

    .logo-shield {
      width: 42px;
      height: 42px;
      flex-shrink: 0;
    }

    .logo-text {
      font-family: 'Bebas Neue', sans-serif;
      font-size: 22px;
      letter-spacing: 3px;
      color: var(--white);
      line-height: 1;
    }

    .logo-text span {
      display: block;
      font-size: 11px;
      font-family: 'Share Tech Mono', monospace;
      letter-spacing: 5px;
      color: var(--electric);
      margin-top: 3px;
    }

    .nav-links {
      display: flex;
      gap: 40px;
      list-style: none;
    }

    .nav-links a {
      color: var(--gray);
      text-decoration: none;
      font-weight: 600;
      letter-spacing: 2px;
      font-size: 13px;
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
      background: var(--electric);
      color: var(--black) !important;
      padding: 9px 24px;
      font-weight: 700 !important;
      letter-spacing: 2px;
      clip-path: polygon(8px 0%, 100% 0%, calc(100% - 8px) 100%, 0% 100%);
      transition: background .2s, transform .2s !important;
    }

    .nav-cta:hover { background: var(--cyan) !important; transform: translateY(-1px); }
    .nav-cta::after { display: none !important; }

    /* ── HERO ── */
    #hero {
      min-height: 100vh;
      display: flex;
      align-items: center;
      padding: 140px 60px 100px;
      position: relative;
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

    .hero-content {
      position: relative;
      z-index: 2;
      max-width: 700px;
    }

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

    .hero-tag::before {
      content: '';
      width: 30px; height: 1px;
      background: var(--electric);
    }

    h1 {
      font-family: 'Bebas Neue', sans-serif;
      font-size: clamp(64px, 9vw, 110px);
      line-height: 0.9;
      letter-spacing: 2px;
      margin-bottom: 28px;
    }

    h1 .highlight {
      color: var(--electric);
      display: block;
    }

    .hero-desc {
      font-size: 18px;
      color: var(--gray);
      max-width: 520px;
      margin-bottom: 48px;
      font-weight: 400;
      line-height: 1.7;
    }

    .btn-group {
      display: flex;
      gap: 18px;
      flex-wrap: wrap;
    }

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

    .hero-visual {
      position: absolute;
      right: 60px;
      top: 50%;
      transform: translateY(-50%);
      width: min(480px, 42vw);
      aspect-ratio: 1;
      z-index: 1;
    }

    /* Shield SVG animation */
    .shield-main {
      width: 100%;
      height: 100%;
      animation: shieldPulse 4s ease-in-out infinite;
    }

    @keyframes shieldPulse {
      0%, 100% { filter: drop-shadow(0 0 20px rgba(0,198,255,0.3)); }
      50% { filter: drop-shadow(0 0 50px rgba(0,198,255,0.7)); }
    }

    .ring {
      animation: rotateSlow 20s linear infinite;
      transform-origin: center;
    }
    .ring2 { animation: rotateSlow 14s linear infinite reverse; }

    @keyframes rotateSlow {
      from { transform: rotate(0deg); }
      to { transform: rotate(360deg); }
    }

    /* ── STATS ── */
    #stats {
      padding: 80px 60px;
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

    .stat-item {}

    .stat-number {
      font-family: 'Bebas Neue', sans-serif;
      font-size: 56px;
      color: var(--electric);
      letter-spacing: 2px;
      line-height: 1;
    }

    .stat-label {
      font-size: 13px;
      letter-spacing: 3px;
      text-transform: uppercase;
      color: var(--gray);
      margin-top: 6px;
      font-weight: 500;
    }

    /* ── SERVICES ── */
    #services {
      padding: 120px 60px;
      position: relative;
      z-index: 1;
    }

    .section-header {
      margin-bottom: 70px;
    }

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
      font-size: clamp(42px, 6vw, 72px);
      letter-spacing: 2px;
      line-height: 1;
      max-width: 600px;
    }

    h2 em {
      font-style: normal;
      color: var(--electric);
    }

    .services-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 2px;
    }

    .service-card {
      background: rgba(10,15,30,0.8);
      border: 1px solid rgba(0,198,255,0.08);
      padding: 48px 40px;
      position: relative;
      overflow: hidden;
      transition: border-color .3s, background .3s;
      cursor: default;
    }

    .service-card::before {
      content: '';
      position: absolute;
      top: 0; left: 0;
      width: 3px;
      height: 0;
      background: var(--electric);
      transition: height .4s ease;
    }

    .service-card:hover {
      border-color: rgba(0,198,255,0.25);
      background: rgba(13,71,161,0.12);
    }

    .service-card:hover::before { height: 100%; }

    .service-icon {
      width: 54px;
      height: 54px;
      background: rgba(0,198,255,0.07);
      border: 1px solid rgba(0,198,255,0.2);
      display: flex;
      align-items: center;
      justify-content: center;
      margin-bottom: 28px;
      font-size: 24px;
      clip-path: polygon(6px 0%, 100% 0%, calc(100% - 6px) 100%, 0% 100%);
    }

    .service-title {
      font-family: 'Bebas Neue', sans-serif;
      font-size: 26px;
      letter-spacing: 2px;
      margin-bottom: 14px;
    }

    .service-desc {
      color: var(--gray);
      font-size: 15px;
      line-height: 1.7;
      font-weight: 400;
    }

    .service-num {
      position: absolute;
      top: 28px; right: 36px;
      font-family: 'Share Tech Mono', monospace;
      font-size: 11px;
      color: rgba(0,198,255,0.2);
      letter-spacing: 2px;
    }

    /* ── WHY US ── */
    #why {
      padding: 120px 60px;
      background: rgba(13,71,161,0.06);
      border-top: 1px solid rgba(0,198,255,0.08);
      position: relative;
      z-index: 1;
    }

    .why-inner {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 100px;
      align-items: center;
    }

    .why-list {
      list-style: none;
      display: flex;
      flex-direction: column;
      gap: 28px;
      margin-top: 40px;
    }

    .why-item {
      display: flex;
      gap: 20px;
      align-items: flex-start;
    }

    .why-icon {
      width: 44px;
      height: 44px;
      flex-shrink: 0;
      background: rgba(0,198,255,0.07);
      border: 1px solid rgba(0,198,255,0.2);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 18px;
      margin-top: 2px;
    }

    .why-item-title {
      font-family: 'Bebas Neue', sans-serif;
      font-size: 20px;
      letter-spacing: 2px;
      color: var(--white);
      margin-bottom: 6px;
    }

    .why-item-desc {
      color: var(--gray);
      font-size: 14px;
      line-height: 1.65;
    }

    .why-visual {
      position: relative;
    }

    .why-card {
      background: rgba(10,15,30,0.9);
      border: 1px solid rgba(0,198,255,0.12);
      padding: 50px;
      position: relative;
      z-index: 1;
    }

    .why-card::after {
      content: '';
      position: absolute;
      inset: 10px;
      border: 1px solid rgba(0,198,255,0.06);
      pointer-events: none;
    }

    .cert-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 20px;
      margin-top: 36px;
    }

    .cert-item {
      background: rgba(0,198,255,0.04);
      border: 1px solid rgba(0,198,255,0.1);
      padding: 20px;
      text-align: center;
    }

    .cert-item .cert-val {
      font-family: 'Bebas Neue', sans-serif;
      font-size: 38px;
      color: var(--electric);
      letter-spacing: 2px;
      line-height: 1;
    }

    .cert-item .cert-label {
      font-size: 11px;
      letter-spacing: 3px;
      text-transform: uppercase;
      color: var(--gray);
      margin-top: 6px;
    }

    /* ── TESTIMONIALS ── */
    #testimonials {
      padding: 120px 60px;
      position: relative;
      z-index: 1;
    }

    .testimonials-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 24px;
      margin-top: 60px;
    }

    .testimonial-card {
      background: rgba(10,15,30,0.8);
      border: 1px solid rgba(0,198,255,0.08);
      padding: 40px 36px;
      position: relative;
    }

    .quote-mark {
      font-family: 'Bebas Neue', sans-serif;
      font-size: 80px;
      line-height: 0.7;
      color: rgba(0,198,255,0.15);
      margin-bottom: 20px;
    }

    .testimonial-text {
      color: var(--gray);
      font-size: 15px;
      line-height: 1.7;
      margin-bottom: 30px;
      font-weight: 400;
    }

    .testimonial-author {
      display: flex;
      align-items: center;
      gap: 14px;
      border-top: 1px solid rgba(0,198,255,0.1);
      padding-top: 22px;
    }

    .author-avatar {
      width: 42px; height: 42px;
      background: rgba(13,71,161,0.4);
      border: 1px solid rgba(0,198,255,0.3);
      display: flex;
      align-items: center;
      justify-content: center;
      font-family: 'Bebas Neue', sans-serif;
      font-size: 18px;
      color: var(--electric);
      clip-path: polygon(5px 0%, 100% 0%, calc(100% - 5px) 100%, 0% 100%);
    }

    .author-name {
      font-weight: 700;
      font-size: 15px;
      letter-spacing: 1px;
    }

    .author-role {
      font-size: 12px;
      color: var(--gray);
      letter-spacing: 2px;
      text-transform: uppercase;
    }

    /* ── CTA ── */
    #cta {
      padding: 120px 60px;
      background: linear-gradient(135deg, rgba(13,71,161,0.25) 0%, rgba(0,198,255,0.05) 100%);
      border-top: 1px solid rgba(0,198,255,0.12);
      text-align: center;
      position: relative;
      z-index: 1;
      overflow: hidden;
    }

    #cta::before {
      content: '';
      position: absolute;
      top: 50%; left: 50%;
      transform: translate(-50%,-50%);
      width: 600px; height: 600px;
      background: radial-gradient(circle, rgba(0,198,255,0.06) 0%, transparent 70%);
      pointer-events: none;
    }

    #cta h2 { margin: 0 auto 20px; max-width: 700px; }

    #cta p {
      color: var(--gray);
      font-size: 18px;
      max-width: 500px;
      margin: 0 auto 48px;
    }

    /* ── FOOTER ── */
    footer {
      background: rgba(3,5,12,0.95);
      border-top: 1px solid rgba(0,198,255,0.1);
      padding: 70px 60px 40px;
      position: relative;
      z-index: 1;
    }

    .footer-grid {
      display: grid;
      grid-template-columns: 2fr 1fr 1fr 1fr;
      gap: 60px;
      margin-bottom: 60px;
    }

    .footer-brand .logo-text { font-size: 20px; }

    .footer-desc {
      color: var(--gray);
      font-size: 14px;
      line-height: 1.7;
      margin-top: 18px;
      max-width: 280px;
    }

    .footer-title {
      font-family: 'Bebas Neue', sans-serif;
      font-size: 16px;
      letter-spacing: 3px;
      color: var(--electric);
      margin-bottom: 20px;
    }

    .footer-links {
      list-style: none;
      display: flex;
      flex-direction: column;
      gap: 10px;
    }

    .footer-links a {
      color: var(--gray);
      text-decoration: none;
      font-size: 14px;
      font-weight: 500;
      letter-spacing: 1px;
      transition: color .2s;
    }

    .footer-links a:hover { color: var(--electric); }

    .footer-bottom {
      border-top: 1px solid rgba(255,255,255,0.06);
      padding-top: 30px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .footer-copy {
      color: var(--gray);
      font-size: 13px;
      letter-spacing: 1px;
    }

    .footer-mono {
      font-family: 'Share Tech Mono', monospace;
      font-size: 11px;
      color: rgba(0,198,255,0.4);
      letter-spacing: 3px;
    }

    /* ── ANIMATIONS ── */
    .fade-up {
      opacity: 0;
      transform: translateY(30px);
      transition: opacity .7s ease, transform .7s ease;
    }
    .fade-up.visible {
      opacity: 1;
      transform: translateY(0);
    }

    @media (max-width: 1100px) {
      nav { padding: 16px 30px; }
      .nav-links { display: none; }
      #hero { padding: 120px 30px 80px; }
      .hero-visual { display: none; }
      #stats { padding: 60px 30px; }
      .stats-grid { grid-template-columns: repeat(2,1fr); }
      #services { padding: 80px 30px; }
      .services-grid { grid-template-columns: 1fr; }
      #why { padding: 80px 30px; }
      .why-inner { grid-template-columns: 1fr; gap: 50px; }
      #testimonials { padding: 80px 30px; }
      .testimonials-grid { grid-template-columns: 1fr; }
      #cta { padding: 80px 30px; }
      footer { padding: 60px 30px 30px; }
      .footer-grid { grid-template-columns: 1fr 1fr; gap: 40px; }
    }
  </style>
</head>
<body>

  <!-- NAV -->
  <nav>
    <a href="#" class="logo">
      <svg class="logo-shield" viewBox="0 0 48 54" fill="none">
        <path d="M24 2L4 11V27C4 38.6 13 49.4 24 52C35 49.4 44 38.6 44 27V11L24 2Z"
          fill="rgba(0,198,255,0.1)" stroke="#00c6ff" stroke-width="1.5"/>
        <path d="M24 8L10 15.5V27C10 35.5 16.5 43.4 24 46C31.5 43.4 38 35.5 38 27V15.5L24 8Z"
          fill="rgba(0,198,255,0.07)" stroke="rgba(0,198,255,0.4)" stroke-width="1"/>
        <path d="M18 26l4 4 8-9" stroke="#00c6ff" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"/>
      </svg>
      <div class="logo-text">
        Samuel Security Shield
        <span>PROTECTION CORP</span>
      </div>
    </a>
    <ul class="nav-links">
      <li><a href="#services">Services</a></li>
      <li><a href="#why">About Us</a></li>
      <li><a href="#testimonials">Clients</a></li>
      <li><a href="#cta" class="nav-cta">Contact Us</a></li>
    </ul>
  </nav>

  <!-- HERO -->
  <section id="hero">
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
        <a href="#cta" class="btn-primary">Request a Consultation</a>
        <a href="#services" class="btn-outline">View Services</a>
      </div>
    </div>

    <!-- Hero Visual -->
    <div class="hero-visual">
      <svg class="shield-main" viewBox="0 0 400 400" fill="none" xmlns="http://www.w3.org/2000/svg">
        <!-- Rings -->
        <g class="ring">
          <circle cx="200" cy="200" r="170" stroke="rgba(0,198,255,0.12)" stroke-width="1" stroke-dasharray="8 6"/>
        </g>
        <g class="ring2">
          <circle cx="200" cy="200" r="145" stroke="rgba(0,198,255,0.08)" stroke-width="1" stroke-dasharray="4 8"/>
        </g>
        <!-- Hex marks -->
        <circle cx="200" cy="30" r="4" fill="rgba(0,198,255,0.5)"/>
        <circle cx="200" cy="370" r="4" fill="rgba(0,198,255,0.5)"/>
        <circle cx="30" cy="200" r="4" fill="rgba(0,198,255,0.5)"/>
        <circle cx="370" cy="200" r="4" fill="rgba(0,198,255,0.5)"/>

        <!-- Shield body -->
        <path d="M200 70 L310 115 L310 205 C310 270 260 320 200 338 C140 320 90 270 90 205 L90 115 Z"
          fill="rgba(0,198,255,0.05)" stroke="rgba(0,198,255,0.5)" stroke-width="1.5"/>
        <path d="M200 92 L292 130 L292 205 C292 258 248 302 200 318 C152 302 108 258 108 205 L108 130 Z"
          fill="rgba(13,71,161,0.15)" stroke="rgba(0,198,255,0.25)" stroke-width="1"/>

        <!-- Check mark -->
        <path d="M162 204 L185 228 L238 172"
          stroke="#00c6ff" stroke-width="5" stroke-linecap="round" stroke-linejoin="round"/>

        <!-- Glow center -->
        <circle cx="200" cy="200" r="55" fill="rgba(0,198,255,0.04)"/>
        <circle cx="200" cy="200" r="2" fill="#00c6ff"/>
      </svg>
    </div>
  </section>

  <!-- STATS -->
  <section id="stats">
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
  </section>

  <!-- SERVICES -->
  <section id="services">
    <div class="section-header fade-up">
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
        <div class="service-desc">Vulnerability assessments, security audits, and customized contingency plans tailored to the specific needs of each organization.</div>
      </div>
    </div>
  </section>

  <!-- WHY US -->
  <section id="why">
    <div class="why-inner">
      <div class="fade-up">
        <div class="section-tag">// Why Choose Us</div>
        <h2>LEADERS IN <em>COMPREHENSIVE</em> PROTECTION</h2>
        <ul class="why-list">
          <li class="why-item">
            <div class="why-icon">⚡</div>
            <div>
              <div class="why-item-title">Ultra-Fast Response</div>
              <div class="why-item-desc">Average incident response time of under 3 minutes. Reaction teams deployed across the entire region, around the clock.</div>
            </div>
          </li>
          <li class="why-item">
            <div class="why-icon">🎯</div>
            <div>
              <div class="why-item-title">Certified Elite Personnel</div>
              <div class="why-item-desc">All our operatives hold international certifications and undergo continuous training in the latest security tactics and technologies.</div>
            </div>
          </li>
          <li class="why-item">
            <div class="why-icon">🔧</div>
            <div>
              <div class="why-item-title">Proprietary Technology</div>
              <div class="why-item-desc">Our exclusive SSS-Core management platform uses predictive AI, real-time reporting, and a centralized client dashboard.</div>
            </div>
          </li>
          <li class="why-item">
            <div class="why-icon">✅</div>
            <div>
              <div class="why-item-title">Service Guarantee</div>
              <div class="why-item-desc">Contracts with guaranteed performance clauses. If we miss agreed SLAs, automatic compensation applies — no questions asked.</div>
            </div>
          </li>
        </ul>
      </div>
      <div class="why-visual fade-up" style="transition-delay:.2s">
        <div class="why-card">
          <div class="section-tag">// Certifications & Data</div>
          <div class="cert-grid">
            <div class="cert-item">
              <div class="cert-val">ISO</div>
              <div class="cert-label">27001 Certified</div>
            </div>
            <div class="cert-item">
              <div class="cert-val">A+</div>
              <div class="cert-label">Risk Rating</div>
            </div>
            <div class="cert-item">
              <div class="cert-val">350</div>
              <div class="cert-label">Active Operatives</div>
            </div>
            <div class="cert-item">
              <div class="cert-val">12</div>
              <div class="cert-label">Cities Covered</div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- TESTIMONIALS -->
  <section id="testimonials">
    <div class="section-header fade-up">
      <div class="section-tag">// Testimonials</div>
      <h2>WHAT OUR <em>CLIENTS</em> SAY</h2>
    </div>
    <div class="testimonials-grid">
      <div class="testimonial-card fade-up">
        <div class="quote-mark">"</div>
        <div class="testimonial-text">Samuel Security Shield completely transformed our security culture. They implemented a system that lets us sleep at night. Their emergency response is simply unmatched.</div>
        <div class="testimonial-author">
          <div class="author-avatar">MR</div>
          <div>
            <div class="author-name">Michael Rogers</div>
            <div class="author-role">CEO · Nortexx Industries</div>
          </div>
        </div>
      </div>
      <div class="testimonial-card fade-up" style="transition-delay:.1s">
        <div class="quote-mark">"</div>
        <div class="testimonial-text">We've worked with them for 5 years and the difference in security is enormous. Their cybersecurity team stopped an attack that would have cost us millions. Total professionalism.</div>
        <div class="testimonial-author">
          <div class="author-avatar">AL</div>
          <div>
            <div class="author-name">Amanda Lynch</div>
            <div class="author-role">IT Director · Meridian Bank</div>
          </div>
        </div>
      </div>
      <div class="testimonial-card fade-up" style="transition-delay:.2s">
        <div class="quote-mark">"</div>
        <div class="testimonial-text">For our large-scale events, SSS is our only choice. They coordinate everything seamlessly and handle every situation with absolute discretion and efficiency.</div>
        <div class="testimonial-author">
          <div class="author-avatar">CP</div>
          <div>
            <div class="author-name">Chris Parker</div>
            <div class="author-role">Organizer · Elite Events Group</div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- CTA -->
  <section id="cta">
    <div class="section-tag fade-up">// Get In Touch</div>
    <h2 class="fade-up" style="transition-delay:.1s">READY TO <em>PROTECT</em> WHAT MATTERS MOST</h2>
    <p class="fade-up" style="transition-delay:.2s">Speak with one of our specialists and receive a no-cost security assessment tailored to your needs.</p>
    <div class="fade-up" style="transition-delay:.3s">
      <a href="mailto:contact@samuelsecurityshield.com" class="btn-primary">Schedule a Free Consultation</a>
    </div>
  </section>

  <!-- FOOTER -->
  <footer>
    <div class="footer-grid">
      <div class="footer-brand">
        <a href="#" class="logo" style="text-decoration:none">
          <svg width="38" height="38" viewBox="0 0 48 54" fill="none">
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
        <div class="footer-title">Services</div>
        <ul class="footer-links">
          <li><a href="#">Physical Security</a></li>
          <li><a href="#">CCTV Monitoring</a></li>
          <li><a href="#">Cybersecurity</a></li>
          <li><a href="#">Access Control</a></li>
          <li><a href="#">Risk Consulting</a></li>
        </ul>
      </div>
      <div>
        <div class="footer-title">Company</div>
        <ul class="footer-links">
          <li><a href="#">About Us</a></li>
          <li><a href="#">Our Team</a></li>
          <li><a href="#">Success Stories</a></li>
          <li><a href="#">Blog</a></li>
          <li><a href="#">Careers</a></li>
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
      <div class="footer-mono">SISTEMA ACTIVO // SSS-v2.5</div>
    </div>
  </footer>

  <script>
    // Intersection Observer for fade-up
    const observer = new IntersectionObserver((entries) => {
      entries.forEach(e => {
        if (e.isIntersecting) {
          e.target.classList.add('visible');
        }
      });
    }, { threshold: 0.12 });

    document.querySelectorAll('.fade-up').forEach(el => observer.observe(el));

    // Animated counters
    function animateCounter(el, target, suffix) {
      let start = 0;
      const duration = 1800;
      const step = timestamp => {
        if (!start) start = timestamp;
        const progress = Math.min((timestamp - start) / duration, 1);
        const eased = 1 - Math.pow(1 - progress, 3);
        const current = Math.floor(eased * parseFloat(target));
        el.textContent = (suffix === '%' || suffix === '/7') ? target : current + (suffix || '');
        if (progress < 1) requestAnimationFrame(step);
        else el.textContent = target + (suffix || '');
      };
      requestAnimationFrame(step);
    }

    const statsObserver = new IntersectionObserver((entries) => {
      entries.forEach(e => {
        if (e.isIntersecting) {
          const nums = e.target.querySelectorAll('.stat-number');
          nums.forEach(n => {
            const text = n.textContent;
            if (text.includes('%')) animateCounter(n, text.replace('%',''), '%');
            else if (text.includes('+')) animateCounter(n, text.replace('+',''), '+');
            else if (text.includes('/')) animateCounter(n, text, '');
          });
          statsObserver.unobserve(e.target);
        }
      });
    }, { threshold: 0.3 });

    const statsSection = document.getElementById('stats');
    if (statsSection) statsObserver.observe(statsSection);

    // Smooth nav hide/show
    let lastScroll = 0;
    const nav = document.querySelector('nav');
    window.addEventListener('scroll', () => {
      const current = window.scrollY;
      if (current > lastScroll && current > 80) {
        nav.style.transform = 'translateY(-100%)';
      } else {
        nav.style.transform = 'translateY(0)';
      }
      lastScroll = current;
    }, { passive: true });
    nav.style.transition = 'transform .35s ease';
  </script>
</body>
</html>
