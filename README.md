# Abdulrahman_Mohammed
https://git.example.org/code/git
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>عبدالرحمن محمد | Content Creator</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Cairo:wght@300;400;600;700;900&family=Playfair+Display:ital@1&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #080808;
    --bg2: #0f0f0f;
    --bg3: #141414;
    --gold: #c9a84c;
    --gold2: #e8c97a;
    --gold-dim: rgba(201,168,76,0.15);
    --white: #f5f0e8;
    --gray: #888;
    --gray2: #444;
    --red: #e05c3a;
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  html { scroll-behavior: smooth; }

  body {
    background: var(--bg);
    color: var(--white);
    font-family: 'Cairo', sans-serif;
    overflow-x: hidden;
    cursor: none;
  }

  /* Custom Cursor */
  .cursor {
    width: 10px; height: 10px;
    background: var(--gold);
    border-radius: 50%;
    position: fixed;
    pointer-events: none;
    z-index: 9999;
    transform: translate(-50%, -50%);
    transition: width 0.2s, height 0.2s, opacity 0.2s;
  }
  .cursor-follower {
    width: 36px; height: 36px;
    border: 1px solid rgba(201,168,76,0.4);
    border-radius: 50%;
    position: fixed;
    pointer-events: none;
    z-index: 9998;
    transform: translate(-50%, -50%);
    transition: all 0.12s ease;
  }
  body:hover .cursor { opacity: 1; }

  /* Noise texture overlay */
  body::before {
    content: '';
    position: fixed;
    inset: 0;
    background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)' opacity='0.04'/%3E%3C/svg%3E");
    pointer-events: none;
    z-index: 1;
    opacity: 0.4;
  }

  /* ─── NAV ─── */
  nav {
    position: fixed; top: 0; left: 0; right: 0;
    z-index: 100;
    display: flex; align-items: center; justify-content: space-between;
    padding: 22px 60px;
    background: linear-gradient(to bottom, rgba(8,8,8,0.95), transparent);
    backdrop-filter: blur(0px);
    transition: all 0.4s;
  }
  nav.scrolled {
    background: rgba(8,8,8,0.97);
    backdrop-filter: blur(20px);
    padding: 14px 60px;
    border-bottom: 1px solid rgba(201,168,76,0.1);
  }
  .nav-logo {
    font-size: 1.1rem;
    font-weight: 700;
    color: var(--gold);
    letter-spacing: 0.05em;
  }
  .nav-links { display: flex; gap: 36px; list-style: none; }
  .nav-links a {
    color: var(--gray);
    text-decoration: none;
    font-size: 0.88rem;
    font-weight: 600;
    letter-spacing: 0.08em;
    transition: color 0.3s;
    position: relative;
  }
  .nav-links a::after {
    content: '';
    position: absolute;
    bottom: -4px; right: 0;
    width: 0; height: 1px;
    background: var(--gold);
    transition: width 0.3s;
  }
  .nav-links a:hover { color: var(--gold); }
  .nav-links a:hover::after { width: 100%; }

  /* ─── HERO ─── */
  #hero {
    min-height: 100vh;
    display: flex; align-items: center;
    padding: 0 60px;
    position: relative;
    overflow: hidden;
  }

  .hero-bg-text {
    position: absolute;
    top: 50%; left: 50%;
    transform: translate(-50%, -50%);
    font-size: clamp(120px, 20vw, 220px);
    font-weight: 900;
    color: transparent;
    -webkit-text-stroke: 1px rgba(201,168,76,0.06);
    white-space: nowrap;
    pointer-events: none;
    letter-spacing: -0.02em;
    z-index: 0;
  }

  .hero-line {
    position: absolute;
    right: 0; top: 0; bottom: 0;
    width: 1px;
    background: linear-gradient(to bottom, transparent, var(--gold), transparent);
    right: 40%;
    opacity: 0.15;
  }

  .hero-content {
    position: relative; z-index: 2;
    max-width: 700px;
  }

  .hero-tag {
    display: inline-flex; align-items: center; gap: 10px;
    font-size: 0.78rem;
    font-weight: 700;
    color: var(--gold);
    letter-spacing: 0.2em;
    text-transform: uppercase;
    margin-bottom: 28px;
    opacity: 0;
    animation: fadeUp 0.8s 0.2s forwards;
  }
  .hero-tag::before {
    content: '';
    width: 32px; height: 1px;
    background: var(--gold);
  }

  .hero-name {
    font-size: clamp(48px, 7vw, 88px);
    font-weight: 900;
    line-height: 1.05;
    color: var(--white);
    opacity: 0;
    animation: fadeUp 0.8s 0.4s forwards;
  }
  .hero-name span { color: var(--gold); }

  .hero-title {
    font-size: clamp(14px, 2vw, 18px);
    color: var(--gray);
    font-weight: 400;
    margin-top: 16px;
    letter-spacing: 0.05em;
    opacity: 0;
    animation: fadeUp 0.8s 0.6s forwards;
  }

  .hero-desc {
    margin-top: 28px;
    font-size: 1rem;
    color: rgba(245,240,232,0.65);
    line-height: 1.85;
    max-width: 520px;
    opacity: 0;
    animation: fadeUp 0.8s 0.8s forwards;
  }

  .hero-actions {
    margin-top: 44px;
    display: flex; gap: 20px; align-items: center;
    opacity: 0;
    animation: fadeUp 0.8s 1s forwards;
  }

  .btn-gold {
    display: inline-flex; align-items: center; gap: 10px;
    padding: 14px 34px;
    background: var(--gold);
    color: #080808;
    font-family: 'Cairo', sans-serif;
    font-size: 0.9rem;
    font-weight: 700;
    border: none;
    cursor: none;
    text-decoration: none;
    transition: all 0.3s;
    letter-spacing: 0.05em;
  }
  .btn-gold:hover {
    background: var(--gold2);
    transform: translateY(-2px);
    box-shadow: 0 12px 40px rgba(201,168,76,0.3);
  }

  .btn-outline {
    display: inline-flex; align-items: center; gap: 10px;
    padding: 14px 34px;
    background: transparent;
    color: var(--white);
    font-family: 'Cairo', sans-serif;
    font-size: 0.9rem;
    font-weight: 600;
    border: 1px solid rgba(245,240,232,0.2);
    text-decoration: none;
    transition: all 0.3s;
    letter-spacing: 0.05em;
  }
  .btn-outline:hover {
    border-color: var(--gold);
    color: var(--gold);
  }

  .hero-scroll {
    position: absolute;
    bottom: 40px; left: 60px;
    display: flex; align-items: center; gap: 12px;
    font-size: 0.75rem;
    color: var(--gray);
    letter-spacing: 0.15em;
    opacity: 0;
    animation: fadeUp 0.8s 1.4s forwards;
  }
  .scroll-line {
    width: 40px; height: 1px;
    background: var(--gray2);
    position: relative;
    overflow: hidden;
  }
  .scroll-line::after {
    content: '';
    position: absolute;
    top: 0; right: -100%;
    width: 100%; height: 100%;
    background: var(--gold);
    animation: scrollAnim 2s 1.5s infinite;
  }

  .hero-stats {
    position: absolute;
    left: 60px; top: 50%;
    transform: translateY(-50%);
    display: flex; flex-direction: column; gap: 32px;
    opacity: 0;
    animation: fadeUp 0.8s 1.2s forwards;
  }
  .stat-item { text-align: center; }
  .stat-num {
    font-size: 2rem;
    font-weight: 900;
    color: var(--gold);
    line-height: 1;
  }
  .stat-label {
    font-size: 0.72rem;
    color: var(--gray);
    letter-spacing: 0.1em;
    margin-top: 4px;
  }
  .stat-divider {
    width: 1px; height: 24px;
    background: var(--gray2);
    margin: 0 auto;
  }

  /* ─── SECTION SHARED ─── */
  section {
    padding: 100px 60px;
    position: relative;
    z-index: 2;
  }

  .section-label {
    display: inline-flex; align-items: center; gap: 10px;
    font-size: 0.72rem;
    font-weight: 700;
    color: var(--gold);
    letter-spacing: 0.25em;
    text-transform: uppercase;
    margin-bottom: 16px;
  }
  .section-label::before {
    content: '';
    width: 24px; height: 1px;
    background: var(--gold);
  }

  .section-title {
    font-size: clamp(32px, 4.5vw, 56px);
    font-weight: 900;
    line-height: 1.1;
    color: var(--white);
    margin-bottom: 16px;
  }
  .section-title span { color: var(--gold); }

  .section-sub {
    font-size: 1rem;
    color: rgba(245,240,232,0.5);
    max-width: 500px;
    line-height: 1.8;
  }

  /* ─── ABOUT ─── */
  #about {
    background: var(--bg2);
    border-top: 1px solid rgba(255,255,255,0.04);
  }
  .about-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 80px;
    align-items: center;
    margin-top: 60px;
  }
  .about-visual {
    position: relative;
    height: 420px;
  }
  .about-card-main {
    position: absolute;
    inset: 0;
    background: linear-gradient(135deg, var(--bg3), #1a1a1a);
    border: 1px solid rgba(201,168,76,0.15);
    display: flex; align-items: center; justify-content: center;
    overflow: hidden;
  }
  .about-card-main::before {
    content: 'AM';
    font-size: 160px;
    font-weight: 900;
    color: transparent;
    -webkit-text-stroke: 1px rgba(201,168,76,0.1);
  }
  .about-badge {
    position: absolute;
    bottom: -20px; left: -20px;
    background: var(--gold);
    color: #080808;
    padding: 20px 26px;
    font-weight: 900;
    font-size: 0.85rem;
    letter-spacing: 0.05em;
    z-index: 2;
  }
  .about-corner {
    position: absolute;
    top: -16px; right: -16px;
    width: 80px; height: 80px;
    border-top: 2px solid var(--gold);
    border-right: 2px solid var(--gold);
  }

  .about-text h3 {
    font-size: 1.5rem;
    font-weight: 700;
    color: var(--white);
    margin-bottom: 20px;
  }
  .about-text p {
    color: rgba(245,240,232,0.6);
    line-height: 2;
    font-size: 0.97rem;
    margin-bottom: 18px;
  }

  .skills-list {
    display: flex; flex-wrap: wrap; gap: 10px;
    margin-top: 28px;
  }
  .skill-tag {
    padding: 8px 18px;
    border: 1px solid rgba(201,168,76,0.25);
    color: var(--gold);
    font-size: 0.8rem;
    font-weight: 600;
    letter-spacing: 0.05em;
    transition: all 0.3s;
  }
  .skill-tag:hover {
    background: var(--gold-dim);
    border-color: var(--gold);
  }

  /* ─── SERVICES ─── */
  #services { background: var(--bg); }

  .services-header {
    display: flex; justify-content: space-between; align-items: flex-end;
    margin-bottom: 60px;
  }

  .services-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 2px;
  }

  .service-card {
    background: var(--bg2);
    padding: 44px 36px;
    position: relative;
    overflow: hidden;
    transition: all 0.4s;
    border: 1px solid transparent;
    cursor: none;
  }
  .service-card::before {
    content: '';
    position: absolute;
    bottom: 0; right: 0;
    width: 0; height: 2px;
    background: var(--gold);
    transition: width 0.4s;
  }
  .service-card:hover {
    background: var(--bg3);
    border-color: rgba(201,168,76,0.1);
    transform: translateY(-4px);
  }
  .service-card:hover::before { width: 100%; }

  .service-num {
    font-size: 0.72rem;
    font-weight: 700;
    color: var(--gold);
    letter-spacing: 0.2em;
    margin-bottom: 24px;
    opacity: 0.6;
  }
  .service-icon {
    font-size: 2rem;
    margin-bottom: 20px;
    display: block;
  }
  .service-name {
    font-size: 1.15rem;
    font-weight: 700;
    color: var(--white);
    margin-bottom: 14px;
  }
  .service-desc {
    font-size: 0.88rem;
    color: var(--gray);
    line-height: 1.85;
  }
  .service-arrow {
    position: absolute;
    bottom: 28px; left: 36px;
    font-size: 1.2rem;
    color: var(--gold);
    opacity: 0;
    transform: translateX(-10px);
    transition: all 0.3s;
  }
  .service-card:hover .service-arrow {
    opacity: 1;
    transform: translateX(0);
  }

  /* ─── WORK ─── */
  #work {
    background: var(--bg2);
    border-top: 1px solid rgba(255,255,255,0.04);
  }

  .work-filter {
    display: flex; gap: 4px; margin: 44px 0 44px;
  }
  .filter-btn {
    padding: 9px 22px;
    background: transparent;
    border: 1px solid var(--gray2);
    color: var(--gray);
    font-family: 'Cairo', sans-serif;
    font-size: 0.8rem;
    font-weight: 600;
    cursor: none;
    transition: all 0.3s;
    letter-spacing: 0.05em;
  }
  .filter-btn.active, .filter-btn:hover {
    background: var(--gold);
    border-color: var(--gold);
    color: #080808;
  }

  .work-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 2px;
  }

  .work-card {
    position: relative;
    overflow: hidden;
    aspect-ratio: 4/3;
    cursor: none;
  }

  .work-card-bg {
    width: 100%; height: 100%;
    display: flex; align-items: center; justify-content: center;
    font-size: 3rem;
    transition: transform 0.5s ease;
  }
  .work-card:hover .work-card-bg { transform: scale(1.06); }

  .work-overlay {
    position: absolute;
    inset: 0;
    background: linear-gradient(to top, rgba(8,8,8,0.95) 40%, transparent);
    padding: 28px;
    display: flex; flex-direction: column; justify-content: flex-end;
    opacity: 0;
    transition: opacity 0.4s;
  }
  .work-card:hover .work-overlay { opacity: 1; }

  .work-cat {
    font-size: 0.7rem;
    font-weight: 700;
    color: var(--gold);
    letter-spacing: 0.2em;
    margin-bottom: 8px;
  }
  .work-title {
    font-size: 1.05rem;
    font-weight: 700;
    color: var(--white);
  }
  .work-type {
    font-size: 0.8rem;
    color: var(--gray);
    margin-top: 6px;
  }

  .c1 { background: linear-gradient(135deg, #1a1a2e, #16213e); }
  .c2 { background: linear-gradient(135deg, #1a0a0a, #2d1515); }
  .c3 { background: linear-gradient(135deg, #0a1a0a, #152d15); }
  .c4 { background: linear-gradient(135deg, #1a150a, #2d2315); }
  .c5 { background: linear-gradient(135deg, #0f0f1a, #1a1a2d); }
  .c6 { background: linear-gradient(135deg, #1a0a15, #2d1525); }

  /* ─── TESTIMONIALS ─── */
  #testimonials { background: var(--bg); }

  .testimonials-track {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 2px;
    margin-top: 60px;
  }

  .testimonial-card {
    background: var(--bg2);
    padding: 40px 36px;
    border: 1px solid transparent;
    transition: all 0.4s;
    position: relative;
  }
  .testimonial-card:hover {
    border-color: rgba(201,168,76,0.15);
    transform: translateY(-4px);
  }
  .testimonial-card::before {
    content: '"';
    position: absolute;
    top: 20px; right: 28px;
    font-size: 5rem;
    color: rgba(201,168,76,0.08);
    font-family: 'Playfair Display', serif;
    font-style: italic;
    line-height: 1;
  }

  .test-stars {
    display: flex; gap: 4px; margin-bottom: 20px;
  }
  .star { color: var(--gold); font-size: 0.85rem; }

  .test-text {
    font-size: 0.92rem;
    color: rgba(245,240,232,0.7);
    line-height: 1.9;
    margin-bottom: 28px;
  }

  .test-author {
    display: flex; align-items: center; gap: 14px;
  }
  .test-avatar {
    width: 44px; height: 44px;
    background: var(--gold-dim);
    border: 1px solid rgba(201,168,76,0.3);
    display: flex; align-items: center; justify-content: center;
    font-size: 1.1rem;
    font-weight: 900;
    color: var(--gold);
    flex-shrink: 0;
  }
  .test-name {
    font-size: 0.9rem;
    font-weight: 700;
    color: var(--white);
  }
  .test-company {
    font-size: 0.78rem;
    color: var(--gold);
    margin-top: 3px;
  }

  /* ─── CONTACT ─── */
  #contact {
    background: var(--bg2);
    border-top: 1px solid rgba(255,255,255,0.04);
  }

  .contact-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 80px;
    margin-top: 60px;
  }

  .contact-info h3 {
    font-size: 1.4rem;
    font-weight: 700;
    color: var(--white);
    margin-bottom: 20px;
  }
  .contact-info p {
    color: rgba(245,240,232,0.55);
    line-height: 2;
    font-size: 0.97rem;
    margin-bottom: 36px;
  }

  .contact-links { display: flex; flex-direction: column; gap: 16px; }
  .contact-link {
    display: flex; align-items: center; gap: 16px;
    padding: 16px 20px;
    background: var(--bg3);
    border: 1px solid rgba(255,255,255,0.05);
    text-decoration: none;
    transition: all 0.3s;
  }
  .contact-link:hover {
    border-color: rgba(201,168,76,0.3);
    background: var(--gold-dim);
  }
  .contact-link-icon { font-size: 1.2rem; }
  .contact-link-text { color: var(--white); font-size: 0.9rem; font-weight: 600; }
  .contact-link-sub { color: var(--gray); font-size: 0.78rem; }

  .contact-form { display: flex; flex-direction: column; gap: 16px; }

  .form-group { display: flex; flex-direction: column; gap: 8px; }
  .form-label { font-size: 0.78rem; font-weight: 700; color: var(--gold); letter-spacing: 0.1em; }

  .form-input, .form-textarea {
    background: var(--bg3);
    border: 1px solid rgba(255,255,255,0.08);
    color: var(--white);
    font-family: 'Cairo', sans-serif;
    font-size: 0.92rem;
    padding: 14px 18px;
    outline: none;
    transition: border-color 0.3s;
    width: 100%;
    resize: none;
  }
  .form-input:focus, .form-textarea:focus {
    border-color: rgba(201,168,76,0.4);
  }
  .form-input::placeholder, .form-textarea::placeholder { color: var(--gray2); }
  .form-textarea { min-height: 120px; }

  /* ─── FOOTER ─── */
  footer {
    background: var(--bg);
    border-top: 1px solid rgba(255,255,255,0.06);
    padding: 40px 60px;
    display: flex; justify-content: space-between; align-items: center;
    position: relative; z-index: 2;
  }
  .footer-logo { font-size: 1rem; font-weight: 700; color: var(--gold); }
  .footer-copy { font-size: 0.78rem; color: var(--gray); }
  .footer-social { display: flex; gap: 16px; }
  .social-btn {
    width: 38px; height: 38px;
    border: 1px solid var(--gray2);
    display: flex; align-items: center; justify-content: center;
    color: var(--gray);
    text-decoration: none;
    font-size: 0.85rem;
    font-weight: 700;
    transition: all 0.3s;
  }
  .social-btn:hover { border-color: var(--gold); color: var(--gold); }

  /* ─── DIVIDER ─── */
  .gold-divider {
    height: 1px;
    background: linear-gradient(to left, transparent, var(--gold), transparent);
    opacity: 0.2;
    margin: 0 60px;
  }

  /* ─── MARQUEE ─── */
  .marquee-section {
    overflow: hidden;
    border-top: 1px solid rgba(255,255,255,0.04);
    border-bottom: 1px solid rgba(255,255,255,0.04);
    padding: 20px 0;
    background: var(--bg);
    position: relative; z-index: 2;
  }
  .marquee-track {
    display: flex; gap: 60px;
    animation: marquee 20s linear infinite;
    width: max-content;
  }
  .marquee-item {
    font-size: 0.78rem;
    font-weight: 700;
    color: var(--gray2);
    letter-spacing: 0.2em;
    text-transform: uppercase;
    white-space: nowrap;
    display: flex; align-items: center; gap: 20px;
  }
  .marquee-dot { color: var(--gold); font-size: 1.2rem; }

  /* ─── ANIMATIONS ─── */
  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(30px); }
    to { opacity: 1; transform: translateY(0); }
  }
  @keyframes scrollAnim {
    0% { right: -100%; }
    100% { right: 100%; }
  }
  @keyframes marquee {
    0% { transform: translateX(0); }
    100% { transform: translateX(-50%); }
  }

  .reveal {
    opacity: 0;
    transform: translateY(40px);
    transition: opacity 0.7s ease, transform 0.7s ease;
  }
  .reveal.visible {
    opacity: 1;
    transform: translateY(0);
  }
  .reveal-delay-1 { transition-delay: 0.1s; }
  .reveal-delay-2 { transition-delay: 0.2s; }
  .reveal-delay-3 { transition-delay: 0.3s; }
  .reveal-delay-4 { transition-delay: 0.4s; }
  .reveal-delay-5 { transition-delay: 0.5s; }

  /* ─── RESPONSIVE ─── */
  @media (max-width: 1024px) {
    nav { padding: 18px 30px; }
    section { padding: 70px 30px; }
    .hero-stats { display: none; }
    .hero-content { max-width: 100%; }
    #hero { padding: 100px 30px 80px; }
    .about-grid { grid-template-columns: 1fr; gap: 40px; }
    .about-visual { height: 260px; }
    .services-grid { grid-template-columns: 1fr 1fr; }
    .work-grid { grid-template-columns: 1fr 1fr; }
    .testimonials-track { grid-template-columns: 1fr; }
    .contact-grid { grid-template-columns: 1fr; gap: 40px; }
    .nav-links { display: none; }
    footer { flex-direction: column; gap: 16px; text-align: center; padding: 30px; }
  }
  @media (max-width: 600px) {
    .services-grid { grid-template-columns: 1fr; }
    .work-grid { grid-template-columns: 1fr; }
    .hero-name { font-size: 44p
