# PORTFOLIO
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Tanuj Shambharkar — Portfolio</title>
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=DM+Serif+Display:ital@0;1&family=Space+Mono:ital,wght@0,400;0,700;1,400&display=swap" rel="stylesheet">

<style>
  :root {
    --ink: #0d0d0d;
    --paper: #f5f0e8;
    --accent: #ff3e00;
    --electric: #00e5ff;
    --muted: #b8b0a0;
    --card-bg: #1a1a1a;
  }

  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  html { scroll-behavior: smooth; }

  body {
    background-color: var(--paper);
    color: var(--ink);
    font-family: 'Space Mono', monospace;
    overflow-x: hidden;
    cursor: crosshair;
  }

  /* === NOISE TEXTURE OVERLAY === */
  body::before {
    content: '';
    position: fixed;
    inset: 0;
    background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.85' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='0.04'/%3E%3C/svg%3E");
    pointer-events: none;
    z-index: 9999;
    opacity: 0.4;
  }

  /* === NAV === */
  nav {
    position: sticky;
    top: 0;
    z-index: 100;
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 14px 48px;
    background: var(--ink);
    border-bottom: 3px solid var(--accent);
  }

  .nav-logo {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 1.6rem;
    color: var(--paper);
    letter-spacing: 3px;
  }

  .nav-links { display: flex; gap: 32px; }

  .nav-links a {
    color: var(--muted);
    text-decoration: none;
    font-size: 0.7rem;
    letter-spacing: 2px;
    text-transform: uppercase;
    transition: color 0.2s;
  }

  .nav-links a:hover { color: var(--accent); }

  /* === HERO === */
  #intro {
    min-height: 100vh;
    display: grid;
    grid-template-columns: 1fr 1fr;
    position: relative;
    overflow: hidden;
  }

  .hero-left {
    background: var(--ink);
    padding: 80px 60px;
    display: flex;
    flex-direction: column;
    justify-content: center;
    position: relative;
  }

  .hero-left::after {
    content: '';
    position: absolute;
    right: -2px;
    top: 0; bottom: 0;
    width: 4px;
    background: var(--accent);
  }

  .hero-tag {
    font-size: 0.65rem;
    letter-spacing: 4px;
    color: var(--accent);
    text-transform: uppercase;
    margin-bottom: 24px;
  }

  .hero-name {
    font-family: 'Bebas Neue', sans-serif;
    font-size: clamp(5rem, 10vw, 9rem);
    line-height: 0.9;
    color: var(--paper);
    margin-bottom: 30px;
  }

  .hero-name span {
    display: block;
    color: var(--electric);
    font-size: clamp(3rem, 6vw, 5.5rem);
  }

  .hero-desc {
    color: var(--muted);
    font-size: 0.8rem;
    line-height: 1.9;
    max-width: 380px;
    font-family: 'DM Serif Display', serif;
    font-style: italic;
    font-size: 1.05rem;
  }

  .hero-right {
    background: var(--paper);
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 60px;
    position: relative;
  }

  .hero-badge {
    position: absolute;
    top: 60px; right: 60px;
    width: 110px; height: 110px;
    border-radius: 50%;
    border: 2px solid var(--ink);
    display: flex;
    align-items: center;
    justify-content: center;
    text-align: center;
    font-size: 0.55rem;
    letter-spacing: 1px;
    line-height: 1.6;
    font-weight: 700;
    text-transform: uppercase;
    animation: spin 20s linear infinite;
  }

  @keyframes spin {
    to { transform: rotate(360deg); }
  }

  .avatar-wrap {
    width: 320px; height: 400px;
    background: var(--card-bg);
    border: 3px solid var(--ink);
    border-radius: 4px;
    display: flex;
    align-items: center;
    justify-content: center;
    position: relative;
    box-shadow: 10px 10px 0 var(--ink);
    overflow: hidden;
  }

  .avatar-wrap::before {
    content: 'T';
    font-family: 'Bebas Neue', sans-serif;
    font-size: 14rem;
    color: var(--accent);
    opacity: 0.15;
    line-height: 1;
  }

  .avatar-label {
    position: absolute;
    bottom: 16px; left: 0; right: 0;
    text-align: center;
    font-size: 0.65rem;
    letter-spacing: 3px;
    text-transform: uppercase;
    color: var(--muted);
  }

  .hero-stat-strip {
    position: absolute;
    bottom: 0; left: 0; right: 0;
    background: var(--accent);
    padding: 10px 60px;
    display: flex;
    gap: 60px;
  }

  .stat { text-align: center; }
  .stat-num {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 1.8rem;
    color: var(--ink);
  }
  .stat-label {
    font-size: 0.55rem;
    letter-spacing: 2px;
    text-transform: uppercase;
    color: var(--ink);
    opacity: 0.7;
  }

  /* === SECTIONS === */
  .section-wrapper {
    max-width: 1200px;
    margin: 0 auto;
    padding: 80px 48px;
  }

  .section-header {
    display: flex;
    align-items: baseline;
    gap: 20px;
    margin-bottom: 48px;
  }

  .section-num {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 5rem;
    color: var(--accent);
    line-height: 1;
    opacity: 0.3;
  }

  .section-title {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 3.5rem;
    letter-spacing: 3px;
    line-height: 1;
    border-bottom: 4px solid var(--ink);
    padding-bottom: 6px;
  }

  /* === ABOUT SECTION === */
  #about { background: var(--paper); }

  .about-grid {
    display: grid;
    grid-template-columns: 1.4fr 1fr;
    gap: 60px;
    align-items: start;
  }

  .about-text {
    font-family: 'DM Serif Display', serif;
    font-size: 1.25rem;
    line-height: 1.85;
    color: #333;
  }

  .about-text em {
    color: var(--accent);
    font-style: normal;
  }

  .hobbies-box {
    background: var(--ink);
    padding: 40px;
    border-radius: 4px;
  }

  .hobbies-title {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 1.4rem;
    letter-spacing: 4px;
    color: var(--electric);
    margin-bottom: 24px;
  }

  .hobby-item {
    display: flex;
    align-items: center;
    gap: 16px;
    padding: 12px 0;
    border-bottom: 1px solid rgba(255,255,255,0.08);
    font-size: 0.8rem;
    letter-spacing: 1px;
    color: var(--muted);
    transition: color 0.2s;
  }

  .hobby-item:last-child { border-bottom: none; }
  .hobby-item:hover { color: var(--paper); }
  .hobby-emoji { font-size: 1.2rem; }

  /* === SKILLS SECTION === */
  #skills { background: var(--ink); }

  #skills .section-title { color: var(--paper); border-bottom-color: var(--accent); }

  .skills-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 24px;
  }

  .skill-card {
    border: 1px solid rgba(255,255,255,0.1);
    padding: 32px;
    position: relative;
    overflow: hidden;
    transition: border-color 0.3s;
  }

  .skill-card::before {
    content: '';
    position: absolute;
    top: 0; left: 0;
    width: 4px; height: 100%;
    background: var(--accent);
    transform: scaleY(0);
    transition: transform 0.3s;
    transform-origin: bottom;
  }

  .skill-card:hover::before { transform: scaleY(1); }
  .skill-card:hover { border-color: var(--accent); }

  .skill-icon {
    font-size: 2rem;
    margin-bottom: 16px;
    display: block;
  }

  .skill-name {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 1.5rem;
    letter-spacing: 2px;
    color: var(--paper);
    margin-bottom: 8px;
  }

  .skill-desc {
    font-size: 0.7rem;
    color: var(--muted);
    line-height: 1.7;
    letter-spacing: 0.5px;
  }

  .skill-bar-wrap {
    margin-top: 20px;
    height: 3px;
    background: rgba(255,255,255,0.1);
    border-radius: 2px;
    overflow: hidden;
  }

  .skill-bar {
    height: 100%;
    background: var(--accent);
    border-radius: 2px;
    animation: grow 1.5s ease forwards;
    width: 0;
  }

  @keyframes grow {
    to { width: var(--w); }
  }

  /* === ACHIEVEMENTS === */
  #achievements { background: var(--paper); }

  .ach-list {
    display: flex;
    flex-direction: column;
    gap: 20px;
  }

  .ach-item {
    display: grid;
    grid-template-columns: 56px 1fr;
    gap: 24px;
    align-items: center;
    padding: 24px 32px;
    border: 2px solid var(--ink);
    position: relative;
    transition: transform 0.2s, box-shadow 0.2s;
  }

  .ach-item:hover {
    transform: translate(-4px, -4px);
    box-shadow: 8px 8px 0 var(--ink);
  }

  .ach-emoji {
    font-size: 2rem;
    text-align: center;
  }

  .ach-text {
    font-family: 'DM Serif Display', serif;
    font-size: 1.1rem;
    line-height: 1.5;
  }

  /* === PROJECTS === */
  #projects { background: var(--card-bg); }

  #projects .section-title { color: var(--paper); border-bottom-color: var(--electric); }
  #projects .section-num { color: var(--electric); }

  .projects-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 24px;
  }

  .project-card {
    background: var(--paper);
    padding: 40px 32px;
    position: relative;
    overflow: hidden;
    transition: transform 0.3s;
  }

  .project-card::after {
    content: '';
    position: absolute;
    bottom: 0; left: 0; right: 0;
    height: 4px;
    background: var(--electric);
    transform: scaleX(0);
    transition: transform 0.3s;
    transform-origin: left;
  }

  .project-card:hover::after { transform: scaleX(1); }
  .project-card:hover { transform: translateY(-8px); }

  .project-num {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 4rem;
    color: var(--ink);
    opacity: 0.08;
    line-height: 1;
    margin-bottom: -10px;
  }

  .project-name {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 1.6rem;
    letter-spacing: 2px;
    color: var(--ink);
    margin-bottom: 12px;
  }

  .project-desc {
    font-size: 0.75rem;
    color: #555;
    line-height: 1.8;
  }

  .project-tag {
    display: inline-block;
    margin-top: 20px;
    padding: 4px 12px;
    background: var(--ink);
    color: var(--paper);
    font-size: 0.6rem;
    letter-spacing: 2px;
    text-transform: uppercase;
  }

  /* === CONTACT === */
  #contact { background: var(--accent); }

  #contact .section-title { color: var(--ink); border-bottom-color: var(--ink); }
  #contact .section-num { color: var(--ink); opacity: 0.2; }

  .contact-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 60px;
    align-items: center;
  }

  .contact-intro {
    font-family: 'Bebas Neue', sans-serif;
    font-size: clamp(2.5rem, 5vw, 4rem);
    line-height: 1;
    color: var(--ink);
  }

  .contact-items { display: flex; flex-direction: column; gap: 20px; }

  .contact-item {
    display: flex;
    align-items: center;
    gap: 16px;
    padding: 20px 24px;
    background: var(--ink);
    color: var(--paper);
    transition: transform 0.2s;
  }

  .contact-item:hover { transform: translateX(8px); }

  .contact-icon { font-size: 1.4rem; }
  .contact-detail { font-size: 0.8rem; letter-spacing: 1px; }

  /* === FOOTER === */
  footer {
    background: var(--ink);
    padding: 32px 48px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    border-top: 3px solid var(--accent);
  }

  .footer-name {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 1.4rem;
    letter-spacing: 4px;
    color: var(--paper);
  }

  .footer-copy {
    font-size: 0.65rem;
    color: var(--muted);
    letter-spacing: 2px;
  }

  .footer-dot {
    width: 10px; height: 10px;
    border-radius: 50%;
    background: var(--accent);
    animation: pulse 2s infinite;
  }

  @keyframes pulse {
    0%, 100% { opacity: 1; transform: scale(1); }
    50% { opacity: 0.4; transform: scale(0.6); }
  }

  /* === SCROLL ANIMATIONS === */
  .reveal {
    opacity: 0;
    transform: translateY(40px);
    transition: opacity 0.7s ease, transform 0.7s ease;
  }

  .reveal.visible {
    opacity: 1;
    transform: none;
  }

  /* === RESPONSIVE === */
  @media (max-width: 900px) {
    #intro { grid-template-columns: 1fr; }
    .hero-right { display: none; }
    .about-grid, .contact-grid { grid-template-columns: 1fr; }
    .projects-grid { grid-template-columns: 1fr; }
    .skills-grid { grid-template-columns: 1fr; }
    nav { padding: 14px 24px; }
    .section-wrapper { padding: 60px 24px; }
  }
</style>
</head>
<body>

<!-- NAV -->
<nav>
  <span class="nav-logo">T.SH</span>
  <div class="nav-links">
    <a href="#intro">Home</a>
    <a href="#about">About</a>
    <a href="#skills">Skills</a>
    <a href="#projects">Projects</a>
    <a href="#contact">Contact</a>
  </div>
</nav>

<!-- HERO -->
<section id="intro">
  <div class="hero-left">
    <p class="hero-tag">// Portfolio 2026</p>
    <h1 class="hero-name">
      TANUJ
      <span>SHAMBHARKAR</span>
    </h1>
    <p class="hero-desc">
      A curious student with a passion for technology, design, and building things that actually work.
    </p>
  </div>
  <div class="hero-right">
    <div class="hero-badge">Student · Developer · Designer · Creator</div>
    <div class="avatar-wrap">
      <span class="avatar-label">// Future Developer</span>
    </div>
    <div class="hero-stat-strip">
      <div class="stat">
        <div class="stat-num">3</div>
        <div class="stat-label">Projects</div>
      </div>
      <div class="stat">
        <div class="stat-num">4</div>
        <div class="stat-label">Skills</div>
      </div>
      <div class="stat">
        <div class="stat-num">5</div>
        <div class="stat-label">Hobbies</div>
      </div>
    </div>
  </div>
</section>

<!-- ABOUT -->
<div id="about">
  <div class="section-wrapper">
    <div class="section-header reveal">
      <span class="section-num">01</span>
      <h2 class="section-title">ABOUT ME</h2>
    </div>
    <div class="about-grid">
      <p class="about-text reveal">
        I'm currently learning <em>web development</em> and <em>Python</em>, always pushing myself to explore new ideas in tech. I believe the best way to learn is by <em>building</em> — so I dive headfirst into projects that challenge me. Whether it's designing a clean UI or debugging a chatbot, I'm in my element when I'm creating something new.
      </p>
      <div class="hobbies-box reveal">
        <p class="hobbies-title">// WHAT I DO</p>
        <div class="hobby-item"><span class="hobby-emoji">🎮</span> Gaming</div>
        <div class="hobby-item"><span class="hobby-emoji">🎨</span> Designing</div>
        <div class="hobby-item"><span class="hobby-emoji">💻</span> Coding</div>
        <div class="hobby-item"><span class="hobby-emoji">🏀</span> Basketball</div>
        <div class="hobby-item"><span class="hobby-emoji">♟️</span> Chess</div>
      </div>
    </div>
  </div>
</div>

<!-- SKILLS -->
<div id="skills">
  <div class="section-wrapper">
    <div class="section-header reveal">
      <span class="section-num">02</span>
      <h2 class="section-title">SKILLS</h2>
    </div>
    <div class="skills-grid">
      <div class="skill-card reveal">
        <span class="skill-icon">🌐</span>
        <p class="skill-name">HTML & Web Dev</p>
        <p class="skill-desc">Building structured, semantic web pages with a clean design sensibility.</p>
        <div class="skill-bar-wrap"><div class="skill-bar" style="--w: 80%"></div></div>
      </div>
      <div class="skill-card reveal">
        <span class="skill-icon">🐍</span>
        <p class="skill-name">Python</p>
        <p class="skill-desc">Writing scripts, logic-driven programs, and experimental bots.</p>
        <div class="skill-bar-wrap"><div class="skill-bar" style="--w: 65%"></div></div>
      </div>
      <div class="skill-card reveal">
        <span class="skill-icon">✏️</span>
        <p class="skill-name">Creative Design</p>
        <p class="skill-desc">Crafting visuals and layouts that are bold, functional, and memorable.</p>
        <div class="skill-bar-wrap"><div class="skill-bar" style="--w: 75%"></div></div>
      </div>
      <div class="skill-card reveal">
        <span class="skill-icon">🧩</span>
        <p class="skill-name">Problem Solving</p>
        <p class="skill-desc">Breaking down complex challenges into clean, logical solutions.</p>
        <div class="skill-bar-wrap"><div class="skill-bar" style="--w: 85%"></div></div>
      </div>
    </div>
  </div>
</div>

<!-- ACHIEVEMENTS -->
<div id="achievements">
  <div class="section-wrapper">
    <div class="section-header reveal">
      <span class="section-num">03</span>
      <h2 class="section-title">ACHIEVEMENTS</h2>
    </div>
    <div class="ach-list">
      <div class="ach-item reveal">
        <span class="ach-emoji">🏆</span>
        <p class="ach-text">Completed multiple school-level projects spanning web and Python development</p>
      </div>
      <div class="ach-item reveal">
        <span class="ach-emoji">📜</span>
        <p class="ach-text">Participated and represented in school sports meet</p>
      </div>
      <div class="ach-item reveal">
        <span class="ach-emoji">🎯</span>
        <p class="ach-text">Designed and built a personal portfolio website from scratch</p>
      </div>
    </div>
  </div>
</div>

<!-- PROJECTS -->
<div id="projects">
  <div class="section-wrapper">
    <div class="section-header reveal">
      <span class="section-num">04</span>
      <h2 class="section-title">PROJECTS</h2>
    </div>
    <div class="projects-grid">
      <div class="project-card reveal">
        <p class="project-num">01</p>
        <h3 class="project-name">Food Ordering Website</h3>
        <p class="project-desc">A basic HTML food ordering interface — clean layout, real-world thinking, first steps into product design.</p>
        <span class="project-tag">HTML</span>
      </div>
      <div class="project-card reveal">
        <p class="project-num">02</p>
        <h3 class="project-name">Python Chatbot</h3>
        <p class="project-desc">A conversational chatbot built with if-else logic in Python — simple but a solid intro to program flow and user interaction.</p>
        <span class="project-tag">Python</span>
      </div>
      <div class="project-card reveal">
        <p class="project-num">03</p>
        <h3 class="project-name">Portfolio Website</h3>
        <p class="project-desc">This very portfolio — designed and coded to showcase personality, skills, and a creative eye all in one place.</p>
        <span class="project-tag">HTML + CSS</span>
      </div>
    </div>
  </div>
</div>

<!-- CONTACT -->
<div id="contact">
  <div class="section-wrapper">
    <div class="section-header reveal">
      <span class="section-num">05</span>
      <h2 class="section-title">CONTACT</h2>
    </div>
    <div class="contact-grid">
      <p class="contact-intro reveal">LET'S BUILD SOMETHING TOGETHER.</p>
      <div class="contact-items">
        <div class="contact-item reveal">
          <span class="contact-icon">📍</span>
          <span class="contact-detail">Pune, Maharashtra, India</span>
        </div>
        <div class="contact-item reveal">
          <span class="contact-icon">📧</span>
          <span class="contact-detail">tanujshambharkar09@email.com</span>
        </div>
        <div class="contact-item reveal">
          <span class="contact-icon">📞</span>
          <span class="contact-detail">+91 9579593294</span>
        </div>
      </div>
    </div>
  </div>
</div>

<!-- FOOTER -->
<footer>
  <span class="footer-name">TANUJ SHAMBHARKAR</span>
  <div class="footer-dot"></div>
  <span class="footer-copy">© 2026 — ALL RIGHTS RESERVED</span>
</footer>

<script>
  // Scroll reveal
  const observer = new IntersectionObserver((entries) => {
    entries.forEach((e, i) => {
      if (e.isIntersecting) {
        setTimeout(() => e.target.classList.add('visible'), i * 80);
      }
    });
  }, { threshold: 0.1 });

  document.querySelectorAll('.reveal').forEach(el => observer.observe(el));

  // Skill bar trigger on scroll
  const barObserver = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.style.animationPlayState = 'running';
      }
    });
  }, { threshold: 0.5 });

  document.querySelectorAll('.skill-bar').forEach(bar => {
    bar.style.animationPlayState = 'paused';
    barObserver.observe(bar);
  });
</script>

</body>
</html>
