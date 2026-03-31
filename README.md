<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Brazza | Premium Portuguese & Mozambican Dining</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,500;0,600;0,700;1,400&family=Cormorant+Garamond:ital,wght@0,300;0,400;0,500;1,400&family=Montserrat:wght@300;400;500;600&display=swap" rel="stylesheet">
<style>
  :root {
    --white: #FFFFFF;
    --off-white: #FAFAFA;
    --blue-deep: #0A1E3D;
    --orange: #E8721A;
    --text-dark: #111111;
    --text-mid: #555555;
    --text-light: #888888;
    --border-light: rgba(0,0,0,0.08);
    --border-strong: rgba(0,0,0,0.15);
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }
  html { scroll-behavior: smooth; }
  body {
    font-family: 'Montserrat', sans-serif;
    background: var(--white);
    color: var(--text-dark);
    overflow-x: hidden;
    line-height: 1.6;
  }

  /* ========== NAVBAR ========== */
  nav {
    position: fixed; top: 0; left: 0; right: 0; z-index: 1000;
    background: rgba(255, 255, 255, 0.98);
    backdrop-filter: blur(10px);
    display: flex; align-items: center; justify-content: space-between;
    padding: 0 5vw;
    height: 90px;
    border-bottom: 1px solid var(--border-light);
    transition: all 0.3s ease;
  }
  .nav-logo img {
    height: 45px;
    width: auto;
    object-fit: contain;
  }
  .nav-links {
    display: flex; gap: 32px; align-items: center;
    list-style: none;
  }
  .nav-links a {
    color: var(--text-dark);
    text-decoration: none;
    font-size: 0.75rem;
    font-weight: 500;
    letter-spacing: 2px;
    text-transform: uppercase;
    transition: color 0.3s;
  }
  .nav-links a:hover { color: var(--orange); }
  .nav-cta {
    border: 1px solid var(--text-dark);
    padding: 12px 24px !important;
    transition: all 0.3s ease !important;
  }
  .nav-cta:hover {
    background: var(--blue-deep) !important;
    color: var(--white) !important;
    border-color: var(--blue-deep);
  }
  .hamburger {
    display: none; flex-direction: column; gap: 6px; cursor: pointer;
  }
  .hamburger span {
    width: 30px; height: 1px; background: var(--text-dark); display: block;
  }
  .mobile-nav {
    display: none; position: fixed; top: 90px; left: 0; right: 0;
    background: var(--white); z-index: 999; padding: 20px 5vw;
    border-bottom: 1px solid var(--border-light); flex-direction: column; gap: 15px;
    box-shadow: 0 10px 30px rgba(0,0,0,0.05);
  }
  .mobile-nav.open { display: flex; }
  .mobile-nav a {
    color: var(--text-dark); text-decoration: none; font-size: 0.85rem;
    font-weight: 500; letter-spacing: 2px; text-transform: uppercase;
    padding: 10px 0; border-bottom: 1px solid var(--border-light);
  }

  /* ========== HERO ========== */
  #hero {
    height: 100vh; min-height: 700px; position: relative;
    display: flex; align-items: center; justify-content: center;
    background: var(--off-white); border-bottom: 1px solid var(--border-light);
  }
  .hero-content {
    text-align: center; padding: 0 20px; z-index: 2; max-width: 800px;
    animation: fadeUp 1s ease both;
  }
  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(30px); }
    to { opacity: 1; transform: translateY(0); }
  }
  .hero-eyebrow {
    font-size: 0.75rem; font-weight: 500; letter-spacing: 6px;
    text-transform: uppercase; color: var(--text-mid); margin-bottom: 30px;
  }
  .hero-logo-img {
    height: clamp(70px, 12vw, 140px); width: auto; margin-bottom: 20px;
  }
  .hero-sub {
    font-family: 'Cormorant Garamond', serif; font-style: italic;
    font-size: 1.5rem; color: var(--text-mid); letter-spacing: 1px; margin-bottom: 50px;
  }
  .hero-btns { display: flex; gap: 20px; justify-content: center; flex-wrap: wrap; }
  .btn-primary, .btn-outline {
    padding: 16px 40px; font-family: 'Montserrat', sans-serif; font-weight: 500;
    font-size: 0.75rem; letter-spacing: 2.5px; text-transform: uppercase;
    text-decoration: none; transition: all 0.3s ease; border-radius: 0;
  }
  .btn-primary { background: var(--blue-deep); color: var(--white); border: 1px solid var(--blue-deep); }
  .btn-primary:hover { background: transparent; color: var(--blue-deep); }
  .btn-outline { background: transparent; color: var(--text-dark); border: 1px solid var(--border-strong); }
  .btn-outline:hover { border-color: var(--orange); color: var(--orange); }

  /* ========== SECTION HEADERS ========== */
  .section-header { text-align: center; margin-bottom: 80px; }
  .section-label {
    font-size: 0.7rem; font-weight: 500; letter-spacing: 5px;
    text-transform: uppercase; color: var(--orange); margin-bottom: 16px; display: block;
  }
  .section-title {
    font-family: 'Playfair Display', serif; font-size: clamp(2.5rem, 4vw, 3.5rem);
    font-weight: 400; color: var(--text-dark); line-height: 1.2;
  }

  /* ========== MENU SECTION ========== */
  #menu { background: var(--white); padding: 120px 0; }
  .menu-nav {
    display: flex; flex-wrap: wrap; justify-content: center; gap: 12px;
    margin-bottom: 80px; padding: 20px 5vw; position: sticky; top: 90px;
    background: rgba(255,255,255,0.95); backdrop-filter: blur(10px);
    z-index: 100; border-bottom: 1px solid var(--border-light);
  }
  .menu-tab {
    background: transparent; border: none; padding: 10px 0; margin: 0 15px;
    font-family: 'Montserrat', sans-serif; font-size: 0.75rem; font-weight: 500;
    letter-spacing: 2px; text-transform: uppercase; color: var(--text-light);
    cursor: pointer; transition: all 0.3s; position: relative;
  }
  .menu-tab::after {
    content: ''; position: absolute; bottom: 0; left: 0; right: 0;
    height: 1px; background: var(--orange); transform: scaleX(0); transition: transform 0.3s ease;
  }
  .menu-tab:hover, .menu-tab.active { color: var(--text-dark); }
  .menu-tab.active::after { transform: scaleX(1); }
  
  .menu-section { padding: 0 5vw; display: none; max-width: 1200px; margin: 0 auto; }
  .menu-section.active { display: block; animation: fadeIn 0.5s ease; }
  @keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }
  
  .menu-section-title {
    font-family: 'Playfair Display', serif; font-size: 2.2rem;
    font-weight: 400; color: var(--text-dark); margin-bottom: 10px; text-align: center;
  }
  .menu-section-note {
    font-family: 'Cormorant Garamond', serif; font-style: italic;
    font-size: 1.1rem; color: var(--text-mid); text-align: center; margin-bottom: 50px;
  }
  .menu-grid {
    display: grid; grid-template-columns: repeat(auto-fill, minmax(320px, 1fr)); gap: 40px;
  }
  .menu-grid-wide { grid-template-columns: repeat(auto-fill, minmax(350px, 1fr)); }
  
  .menu-item {
    background: var(--white); border: 1px solid var(--border-light);
    padding: 30px; transition: all 0.4s ease; display: flex; flex-direction: column;
  }
  .menu-item:hover { border-color: var(--border-strong); transform: translateY(-5px); }
  .menu-img-wrap {
    width: 100%; height: 180px; background: var(--off-white);
    margin-bottom: 24px; display: flex; align-items: center; justify-content: center;
  }
  .menu-img-placeholder {
    font-family: 'Playfair Display', serif; font-size: 1.5rem; color: rgba(0,0,0,0.05); font-style: italic; font-weight: 300; letter-spacing: 2px;
  }
  .menu-item-name {
    font-family: 'Playfair Display', serif; font-weight: 500; font-size: 1.25rem;
    color: var(--text-dark); margin-bottom: 10px; letter-spacing: 0.5px;
  }
  .menu-item-desc {
    font-size: 0.85rem; color: var(--text-mid); line-height: 1.8; margin-bottom: 24px; flex-grow: 1;
  }
  .menu-item-footer {
    display: flex; align-items: center; justify-content: space-between;
    border-top: 1px solid var(--border-light); padding-top: 20px;
  }
  .menu-price {
    font-weight: 400; font-size: 1.1rem; color: var(--text-dark); font-family: 'Playfair Display', serif;
  }
  .menu-item-tag {
    font-size: 0.65rem; font-weight: 500; letter-spacing: 1.5px;
    text-transform: uppercase; color: var(--orange);
  }

  /* Steak Cuts Table */
  .cuts-table { width: 100%; border-collapse: collapse; margin: 16px 0 24px; font-size: 0.85rem; }
  .cuts-table th {
    background: var(--off-white); color: var(--text-dark); font-size: 0.7rem;
    font-weight: 600; letter-spacing: 1.5px; text-transform: uppercase;
    padding: 12px; text-align: left; border-bottom: 1px solid var(--border-strong);
  }
  .cuts-table td { padding: 12px; border-bottom: 1px solid var(--border-light); color: var(--text-mid); }
  .cuts-table .price-cell { color: var(--text-dark); font-family: 'Playfair Display', serif; }
  .menu-price-note { font-size: 0.75rem; color: var(--text-light); font-style: italic; font-family: 'Cormorant Garamond', serif; }

  /* ========== ABOUT SECTION ========== */
  #about {
    background: var(--off-white); padding: 120px 5vw; text-align: center;
    border-top: 1px solid var(--border-light); border-bottom: 1px solid var(--border-light);
  }
  .about-inner { max-width: 800px; margin: 0 auto; }
  .about-inner p {
    font-family: 'Cormorant Garamond', serif; font-size: 1.4rem; line-height: 1.8; color: var(--text-mid); margin-bottom: 30px;
  }
  .placeholder-note { font-family: 'Montserrat', sans-serif !important; font-size: 0.75rem !important; letter-spacing: 2px; text-transform: uppercase; color: var(--text-light) !important; font-style: normal !important; }

  /* ========== DELIVERY SECTION ========== */
  #delivery { padding: 120px 5vw; background: var(--white); }
  .delivery-card {
    background: var(--off-white); border: 1px solid var(--border-light);
    padding: 60px; max-width: 900px; margin: 0 auto; display: flex; align-items: center; gap: 50px;
  }
  .delivery-info h3 { font-family: 'Playfair Display', serif; font-size: 2rem; font-weight: 400; color: var(--text-dark); margin-bottom: 16px; }
  .delivery-info p { color: var(--text-mid); font-size: 0.9rem; line-height: 1.8; margin-bottom: 30px; }
  .uber-btn {
    display: inline-block; background: #06C167; color: white; text-decoration: none;
    padding: 16px 36px; font-weight: 600; font-size: 0.8rem; letter-spacing: 2px;
    text-transform: uppercase; transition: all 0.3s;
  }
  .uber-btn:hover { background: #05a855; transform: translateY(-2px); box-shadow: 0 10px 20px rgba(6,193,103,0.2); }

  /* ========== CONTACT SECTION ========== */
  #contact {
    background: var(--off-white); padding: 120px 5vw; border-top: 1px solid var(--border-light);
  }
  .contact-grid {
    display: grid; grid-template-columns: 1fr 1fr; gap: 40px; max-width: 1100px; margin: 0 auto; align-items: start;
  }
  .map-wrap { height: 100%; min-height: 420px; border: 1px solid var(--border-light); background: var(--white); }
  .map-wrap iframe { width: 100%; height: 100%; border: none; display: block; }
  
  .contact-form-wrap {
    background: var(--white); border: 1px solid var(--border-light); padding: 40px;
  }
  .contact-form-wrap h3 { font-family: 'Playfair Display', serif; font-size: 1.6rem; color: var(--text-dark); margin-bottom: 8px; }
  .contact-form-wrap p { font-size: 0.85rem; color: var(--text-mid); margin-bottom: 28px; }
  
  .form-group { margin-bottom: 24px; text-align: left; }
  .form-row { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; }
  .form-group label {
    display: block; font-size: 0.7rem; font-weight: 500; letter-spacing: 2px;
    text-transform: uppercase; color: var(--text-mid); margin-bottom: 10px;
  }
  .form-group input, .form-group textarea {
    width: 100%; padding: 16px; border: 1px solid var(--border-strong);
    background: transparent; font-family: 'Montserrat', sans-serif; font-size: 0.9rem;
    outline: none; transition: border-color 0.3s; color: var(--text-dark);
  }
  .form-group input:focus, .form-group textarea:focus { border-color: var(--blue-deep); }
  .form-submit {
    width: 100%; background: var(--blue-deep); color: var(--white); border: 1px solid var(--blue-deep);
    padding: 18px; font-family: 'Montserrat', sans-serif; font-weight: 500;
    letter-spacing: 2px; text-transform: uppercase; cursor: pointer; transition: all 0.3s; margin-top: 10px;
  }
  .form-submit:hover { background: var(--white); color: var(--blue-deep); }
  .form-success { display: none; background: #FAFAFA; border: 1px solid var(--border-strong); padding: 16px; font-size: 0.85rem; margin-top: 16px; text-align: center; }

  .contact-info-strip {
    display: grid; grid-template-columns: repeat(3, 1fr); gap: 20px; max-width: 1100px; margin: 40px auto 0;
  }
  .contact-info-card {
    background: var(--white); border: 1px solid var(--border-light); padding: 30px 20px; text-align: center;
  }
  .contact-info-text h4 { font-size: 0.7rem; font-weight: 600; letter-spacing: 2px; text-transform: uppercase; color: var(--text-dark); margin-bottom: 10px; }
  .contact-info-text p { color: var(--text-mid); font-size: 0.85rem; line-height: 1.6; }

  /* ========== FOOTER ========== */
  footer { background: var(--blue-deep); padding: 80px 5vw 40px; color: rgba(255,255,255,0.7); }
  .footer-inner { max-width: 1200px; margin: 0 auto; text-align: center; }
  .footer-logo img {
    height: 60px; margin-bottom: 16px;
    filter: brightness(0) invert(1);
  }
  .footer-tagline { font-family: 'Cormorant Garamond', serif; font-style: italic; font-size: 1.1rem; color: rgba(255,255,255,0.5); }
  .footer-links { display: flex; justify-content: center; gap: 40px; margin: 40px 0; flex-wrap: wrap; }
  .footer-links a { color: rgba(255,255,255,0.7); text-decoration: none; font-size: 0.75rem; letter-spacing: 2px; text-transform: uppercase; transition: color 0.3s; }
  .footer-links a:hover { color: var(--white); }
  .footer-bottom { border-top: 1px solid rgba(255,255,255,0.1); padding-top: 40px; font-size: 0.8rem; color: rgba(255,255,255,0.4); display: flex; justify-content: space-between; flex-wrap: wrap; gap: 20px; }

  /* RESPONSIVE */
  @media (max-width: 900px) {
    .nav-links { display: none; }
    .hamburger { display: flex; }
    .delivery-card { flex-direction: column; text-align: center; padding: 40px 20px; }
    .contact-grid, .contact-info-strip { grid-template-columns: 1fr; }
    .footer-bottom { flex-direction: column; text-align: center; justify-content: center; }
  }
</style>
</head>
<body>

<nav id="navbar"> <a href="#hero" class="nav-logo" style="text-decoration: none; position: relative; padding-bottom: 4px;">
  <span style="font-family: 'Playfair Display', serif; font-weight: 700; font-size: 2rem; color: #0A1E3D; letter-spacing: 4px; text-transform: uppercase;">
    BRAZZA
  </span>
  <div style="position: absolute; bottom: 0; left: 0; width: 40px; height: 3px; background: #FF6200; border-radius: 2px;"></div>
</a>
    <ul class="nav-links">
    <li><a href="#menu">Menu</a></li>
    <li><a href="#about">About</a></li>
    <li><a href="#delivery">Delivery</a></li>
    <li><a href="#contact">Contact</a></li>
    <li><a href="#contact" class="nav-cta">Reserve</a></li>
  </ul>
  <div class="hamburger" onclick="toggleMobileNav()">
    <span></span><span></span><span></span>
  </div>
</nav>

<div class="mobile-nav" id="mobileNav">
  <a href="#menu" onclick="closeMobileNav()">Menu</a>
  <a href="#about" onclick="closeMobileNav()">About</a>
  <a href="#delivery" onclick="closeMobileNav()">Delivery</a>
  <a href="#contact" onclick="closeMobileNav()">Contact & Reserve</a>
</div>

<section id="hero" style="padding: 80px 20px; background-color: #fdfdfd;">
  <div class="hero-content" style="text-align: center; max-width: 800px; margin: 0 auto; display: flex; flex-direction: column; align-items: center;">
    
    <p class="hero-eyebrow" style="font-size: 0.8rem; letter-spacing: 8px; color: #555555; margin-bottom: 40px; text-transform: uppercase;">
      Portugal • Brazil • Mozambique • Angola
    </p>
    
    <a href="#hero" class="nav-logo" style="display: inline-block; text-decoration: none; border: 2px solid #FF6200; padding: 15px 30px; background: #FFFFFF; transition: transform 0.3s ease;">
      <span style="font-family: 'Playfair Display', serif; font-weight: 700; font-size: 1.8rem; color: #0A1E3D; letter-spacing: 5px; text-transform: uppercase;">
        BRAZZA
      </span>
    </a>

    <p class="hero-sub" style="font-family: 'Cormorant Garamond', serif; font-style: italic; font-size: 1.6rem; color: #555555; margin-top: 30px; margin-bottom: 50px;">
      Fired with tradition. Grilled with passion.
    </p>
    
    <div class="hero-btns" style="display: flex; gap: 20px; justify-content: center;">
      <a href="#menu" class="btn-primary" style="background: #0A1E3D; color: #FFFFFF; border: 1px solid #0A1E3D; padding: 16px 40px; font-weight: 600; font-size: 0.75rem; letter-spacing: 2px; text-transform: uppercase; text-decoration: none; transition: 0.3s;">
        Explore the Menu
      </a>
      <a href="#contact" class="btn-outline" style="background: transparent; color: #111111; border: 1px solid rgba(0,0,0,0.3); padding: 16px 40px; font-weight: 600; font-size: 0.75rem; letter-spacing: 2px; text-transform: uppercase; text-decoration: none; transition: 0.3s;">
        Make a Reservation
      </a>
    </div>

  </div>
</section>
<section id="menu">
  <div class="section-header">
    <span class="section-label">Our Offerings</span>
    <h2 class="section-title">The Brazza Menu</h2>
  </div>

  <div class="menu-nav">
    <button class="menu-tab active" onclick="showMenu('starters', this)">Starters</button>
    <button class="menu-tab" onclick="showMenu('salads', this)">Salads</button>
    <button class="menu-tab" onclick="showMenu('platters', this)">Platters</button>
    <button class="menu-tab" onclick="showMenu('espetadas', this)">Espetadas</button>
    <button class="menu-tab" onclick="showMenu('pasta', this)">Pasta</button>
    <button class="menu-tab" onclick="showMenu('chicken', this)">Chicken</button>
    <button class="menu-tab" onclick="showMenu('fish', this)">Fish</button>
    <button class="menu-tab" onclick="showMenu('meat', this)">Meat</button>
    <button class="menu-tab" onclick="showMenu('desserts', this)">Desserts</button>
  </div>

  <div id="ms-starters" class="menu-section active">
    <h2 class="menu-section-title">Starters</h2>
    <p class="menu-section-note">All starters are served with freshly baked bread.</p>
    <div class="menu-grid">
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Starter Platter</div>
        <p class="menu-item-desc">Any 4 starters & crispy milho frito (pap cubes).</p>
        <div class="menu-item-footer">
          <span class="menu-price">R375</span>
          <span class="menu-item-tag">Sharing</span>
        </div>
      </div>
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Trinchado</div>
        <p class="menu-item-desc">Braised beef or chicken in our BRAZA-style sauce.</p>
        <div class="menu-item-footer"><span class="menu-price">R110</span></div>
      </div>
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Chourico</div>
        <p class="menu-item-desc">Traditional Portuguese sausage flambèd with aquadente.</p>
        <div class="menu-item-footer"><span class="menu-price">Full R129 / Half R99</span></div>
      </div>
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Calamari</div>
        <p class="menu-item-desc">Plain-grilled, topped with a choice of lemon butter, garlic butter or piri-piri sauce.</p>
        <div class="menu-item-footer"><span class="menu-price">R110</span></div>
      </div>
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Sardines</div>
        <p class="menu-item-desc">Sardines grilled or fried with coarse salt, topped with grilled peppers & onions.</p>
        <div class="menu-item-footer"><span class="menu-price">R99</span></div>
      </div>
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Mussels</div>
        <p class="menu-item-desc">Half-shell mussels paired with a creamy garlic & wine sauce.</p>
        <div class="menu-item-footer"><span class="menu-price">R105</span></div>
      </div>
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Chicken Livers</div>
        <p class="menu-item-desc">Plain-grilled, topped with piri-piri sauce.</p>
        <div class="menu-item-footer"><span class="menu-price">R95</span></div>
      </div>
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Two Prawn Rissoles</div>
        <p class="menu-item-desc">A Portuguese pastry filled with a spicy prawn filling.</p>
        <div class="menu-item-footer"><span class="menu-price">R115</span></div>
      </div>
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Calamari Frito</div>
        <p class="menu-item-desc">Deep-fried calamari strips topped with lemon butter or garlic butter.</p>
        <div class="menu-item-footer">
          <span class="menu-price">R110</span>
          <span class="menu-item-tag">Deep Fried</span>
        </div>
      </div>
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Halloumi Cheese</div>
        <p class="menu-item-desc">Deep-fried or grilled halloumi strips finished with a lemon wedge.</p>
        <div class="menu-item-footer">
          <span class="menu-price">R89</span>
          <span class="menu-item-tag">Vegetarian</span>
        </div>
      </div>
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Prawn Al Forno</div>
        <p class="menu-item-desc">Prawn meat baked in spicy creamy garlic sauce.</p>
        <div class="menu-item-footer">
          <span class="menu-price">R139</span>
          <span class="menu-item-tag">Chef's Pick</span>
        </div>
      </div>
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Snails</div>
        <p class="menu-item-desc">In a creamy oregano & garlic sauce.</p>
        <div class="menu-item-footer"><span class="menu-price">R125</span></div>
      </div>
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Giblets</div>
        <p class="menu-item-desc">Tender chicken giblets sautéed in our BRAZA-style sauce.</p>
        <div class="menu-item-footer"><span class="menu-price">R95</span></div>
      </div>
    </div>
  </div>

  <div id="ms-salads" class="menu-section">
    <h2 class="menu-section-title">Salads</h2>
    <div class="menu-grid">
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Braza Table Salad</div>
        <p class="menu-item-desc">Feta, olives, tomatoes, green peppers, onions, cucumbers & lettuce topped with our famous house dressing.</p>
        <div class="menu-item-footer">
          <span class="menu-price">R149</span>
          <span class="menu-item-tag">Vegetarian</span>
        </div>
      </div>
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Chouriço & Feta Salad</div>
        <p class="menu-item-desc">Sliced chouriço & feta with carrots, tomatoes, green peppers, onions, cucumbers & lettuce topped with our famous house dressing.</p>
        <div class="menu-item-footer"><span class="menu-price">R189</span></div>
      </div>
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Chicken & Halloumi Salad</div>
        <p class="menu-item-desc">Strips of grilled chicken & halloumi with carrots, olives, tomatoes, green peppers, onions, cucumbers, lettuce & fresh mint leaves topped with our famous house dressing.</p>
        <div class="menu-item-footer"><span class="menu-price">R189</span></div>
      </div>
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Prawn & Calamari Salad</div>
        <p class="menu-item-desc">2 queen prawns, grilled calamari tubes with carrots, olives, tomatoes, green peppers, onions, cucumbers, lettuce & topped with our famous house dressing.</p>
        <div class="menu-item-footer">
          <span class="menu-price">R210</span>
          <span class="menu-item-tag">Seafood</span>
        </div>
      </div>
    </div>
  </div>

  <div id="ms-platters" class="menu-section">
    <h2 class="menu-section-title">Platters</h2>
    <p class="menu-section-note">All platters served with roasted vegetables & a choice of one side: Fresh potato wedges, rice, crispy milho frito (pap cubes) or side salad.</p>
    <div class="menu-grid menu-grid-wide">
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Portuguese Platter</div>
        <p class="menu-item-desc">Mussels, calamari, beef espetada & 10 BRAZA prawns.</p>
        <div class="menu-item-footer">
          <span class="menu-price">R535</span>
          <span class="menu-item-tag">Sharing</span>
        </div>
      </div>
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Moçambique Platter</div>
        <p class="menu-item-desc">Full piri-piri chicken & 10 BRAZA prawns.</p>
        <div class="menu-item-footer">
          <span class="menu-price">R469</span>
          <span class="menu-item-tag">Popular</span>
        </div>
      </div>
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Ponto Platter</div>
        <p class="menu-item-desc">Calamari, quarter piri-piri chicken, half pork or beef ribs & 5 BRAZA prawns.</p>
        <div class="menu-item-footer"><span class="menu-price">R410</span></div>
      </div>
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Madeira Platter</div>
        <p class="menu-item-desc">10 Queen prawns, BRAZA house chicken, beef espetada, calamari & mussels.</p>
        <div class="menu-item-footer">
          <span class="menu-price">R759</span>
          <span class="menu-item-tag">Premium</span>
        </div>
      </div>
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Rio Platter</div>
        <p class="menu-item-desc">Full piri-piri chicken & half pork or beef ribs.</p>
        <div class="menu-item-footer"><span class="menu-price">R495</span></div>
      </div>
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Beira Platter</div>
        <p class="menu-item-desc">Full Pork or beef ribs & 10 BRAZA prawns.</p>
        <div class="menu-item-footer"><span class="menu-price">R620</span></div>
      </div>
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Vegetarian Platter</div>
        <p class="menu-item-desc">Fried halloumi strips, rice, fresh potato wedges, crispy milho frito and roasted vegetables.</p>
        <div class="menu-item-footer">
          <span class="menu-price">R165</span>
          <span class="menu-item-tag">Vegetarian</span>
        </div>
      </div>
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">King of Seafood</div>
        <p class="menu-item-desc">10 Queen prawns, baby kingklip, calamari & mussels.</p>
        <div class="menu-item-footer">
          <span class="menu-price">R825</span>
          <span class="menu-item-tag">Seafood</span>
        </div>
      </div>
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Luanda Platter</div>
        <p class="menu-item-desc">Beef ribs, full chicken, pork chops or lamb chops, beef espetada & oxtail.</p>
        <div class="menu-item-footer">
          <span class="menu-price">R1,595</span>
          <span class="menu-item-tag">Large Group</span>
        </div>
      </div>
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Familia Platter</div>
        <p class="menu-item-desc">Beef or pork ribs, House chicken, Beef Espetada, Whole Baby Kingklip, 10 Queen prawns, calamari & mussels.</p>
        <div class="menu-item-footer">
          <span class="menu-price">R1,550</span>
          <span class="menu-item-tag">Family Feast</span>
        </div>
      </div>
    </div>
  </div>

  <div id="ms-espetadas" class="menu-section">
    <h2 class="menu-section-title">Espetadas</h2>
    <p class="menu-section-note">Served with roasted vegetables & a choice of one side.</p>
    <div class="menu-grid">
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Beef Espetada</div>
        <p class="menu-item-desc">Tender cubed rump on the skewer.</p>
        <div class="menu-item-footer"><span class="menu-price">R235</span></div>
      </div>
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Braza Espetada</div>
        <p class="menu-item-desc">Tender cubed rump, chicken breast & chouriço.</p>
        <div class="menu-item-footer">
          <span class="menu-price">R235</span>
          <span class="menu-item-tag">Signature</span>
        </div>
      </div>
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Flying Rump Espetada</div>
        <p class="menu-item-desc">Tender cubed rump & chicken breast.</p>
        <div class="menu-item-footer"><span class="menu-price">R219</span></div>
      </div>
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Chicken Espetada</div>
        <p class="menu-item-desc">Tasty cubed chicken breast. Choice of basting: Mild Piri-piri, Hot Piri-piri, Lemon & Herb.</p>
        <div class="menu-item-footer"><span class="menu-price">R210</span></div>
      </div>
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Chouriço Espetada</div>
        <p class="menu-item-desc">Tasty cubed rump & chouriço.</p>
        <div class="menu-item-footer"><span class="menu-price">R245</span></div>
      </div>
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Prawn & Chicken Espetada</div>
        <p class="menu-item-desc">3 Prawns & cubed chicken breast. Choice of basting: Mild Piri-piri, Hot Piri-piri, Lemon & Herb.</p>
        <div class="menu-item-footer">
          <span class="menu-price">R255</span>
          <span class="menu-item-tag">Popular</span>
        </div>
      </div>
    </div>
  </div>

  <div id="ms-pasta" class="menu-section">
    <h2 class="menu-section-title">Pasta</h2>
    <div class="menu-grid">
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Vegetarian Lasagne</div>
        <p class="menu-item-desc">Layers of vegetables and pasta oven baked with Mozzarella.</p>
        <div class="menu-item-footer">
          <span class="menu-price">R199</span>
          <span class="menu-item-tag">Vegetarian</span>
        </div>
      </div>
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Chicken & Chourico Rigatoni</div>
        <p class="menu-item-desc">Sautéed in creamy penne Napolitana sauce.</p>
        <div class="menu-item-footer"><span class="menu-price">R210</span></div>
      </div>
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Penne Pesto</div>
        <p class="menu-item-desc">Basil, garlic, olive oil, pinenuts and parmesan cheese & cherry tomatoes.</p>
        <div class="menu-item-footer">
          <span class="menu-price">R169</span>
          <span class="menu-item-tag">Vegetarian</span>
        </div>
      </div>
    </div>
    <p class="menu-section-note" style="margin-top: 20px;"><strong>Additions:</strong> Feta (+R35) · Chicken (+R45) · Beef (+R75)</p>
  </div>

  <div id="ms-chicken" class="menu-section">
    <h2 class="menu-section-title">Chicken</h2>
    <p class="menu-section-note">Served with roasted vegetables & a choice of one side.</p>
    <div class="menu-grid">
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Chicken Piri-Piri</div>
        <p class="menu-item-desc">Marinated & grilled in authentic Moçambique style. Choice of basting: Mild, Hot, Lemon & Herb.</p>
        <div class="menu-item-footer">
          <span class="menu-price">Full R255 / Half R155</span>
          <span class="menu-item-tag">Signature</span>
        </div>
      </div>
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Chicken Espetada</div>
        <p class="menu-item-desc">Tasty cubed chicken breast. Choice of basting: Mild Piri-piri, Hot Piri-piri, Lemon & Herb.</p>
        <div class="menu-item-footer"><span class="menu-price">R195</span></div>
      </div>
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Braza House Chicken</div>
        <p class="menu-item-desc">Grilled chicken fillets in a creamy BRAZA sauce with mushrooms.</p>
        <div class="menu-item-footer"><span class="menu-price">Fillet 300g R185 / Ladies 200g R165</span></div>
      </div>
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Chicken Trinchado</div>
        <p class="menu-item-desc">Chicken pieces sautéed in our spicy Portuguese sauce & finished with fresh potato wedges.</p>
        <div class="menu-item-footer"><span class="menu-price">R155</span></div>
      </div>
    </div>
  </div>

  <div id="ms-fish" class="menu-section">
    <h2 class="menu-section-title">Fish & Seafood</h2>
    <p class="menu-section-note">Served with roasted vegetables & a choice of one side.</p>
    <div class="menu-grid">
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Braza Grilled Prawns</div>
        <p class="menu-item-desc">Prawns grilled the Moçambican way.</p>
        <div class="menu-item-footer"><span class="menu-price">8×King R489 · 10×Queen R365 · 10×BRAZA R259</span></div>
      </div>
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Braza House Prawns</div>
        <p class="menu-item-desc">Prawns grilled in a creamy house sauce.</p>
        <div class="menu-item-footer"><span class="menu-price">8×King R499 · 10×Queen R399 · 10×BRAZA R279</span></div>
      </div>
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Catch of the Day</div>
        <p class="menu-item-desc">Grilled fish topped with a choice of lemon butter, garlic butter or piri-piri.</p>
        <div class="menu-item-footer"><span class="menu-price">R235</span></div>
      </div>
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Calamari</div>
        <p class="menu-item-desc">Grilled tubes topped with a choice of lemon butter, garlic butter or piri-piri.</p>
        <div class="menu-item-footer"><span class="menu-price">R215</span></div>
      </div>
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Calamari Frito</div>
        <p class="menu-item-desc">Deep fried calamari strips topped with lemon butter or garlic butter.</p>
        <div class="menu-item-footer">
          <span class="menu-price">R215</span>
          <span class="menu-item-tag">Deep Fried</span>
        </div>
      </div>
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Sardines</div>
        <p class="menu-item-desc">Sardines grilled or fried with coarse salt, topped with grilled peppers & onions.</p>
        <div class="menu-item-footer"><span class="menu-price">R195</span></div>
      </div>
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Soles</div>
        <p class="menu-item-desc">Grilled East Coast sole topped with a choice of lemon butter, garlic butter or piri-piri.</p>
        <div class="menu-item-footer"><span class="menu-price">SQ</span></div>
      </div>
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Whole Baby Kingklip</div>
        <p class="menu-item-desc">Famous baby kingklip served on the bone topped with lemon butter, garlic butter or piri-piri.</p>
        <div class="menu-item-footer">
          <span class="menu-price">SQ</span>
          <span class="menu-item-tag">Chef's Pick</span>
        </div>
      </div>
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Seared Salmon</div>
        <p class="menu-item-desc">Salmon pan seared with sesame seeds and soya sauce.</p>
        <div class="menu-item-footer"><span class="menu-price">SQ</span></div>
      </div>
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Prawn & Calamari Curry</div>
        <p class="menu-item-desc">6 Queen Prawns and Calamari simmered in a fragrant red curry & coconut milk served with rice.</p>
        <div class="menu-item-footer">
          <span class="menu-price">R325</span>
          <span class="menu-item-tag">Curry</span>
        </div>
      </div>
    </div>
  </div>

  <div id="ms-meat" class="menu-section">
    <h2 class="menu-section-title">Meat</h2>
    <p class="menu-section-note">Served with roasted vegetables & a choice of one side.</p>
    <div class="menu-grid">
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Spare Ribs (Pork)</div>
        <p class="menu-item-desc">Grilled Pork loin ribs with BRAZA basting.</p>
        <div class="menu-item-footer"><span class="menu-price">Full 650g R350 / Half 325g R259</span></div>
      </div>
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Beef Ribs</div>
        <p class="menu-item-desc">Grilled beef ribs with BRAZA basting.</p>
        <div class="menu-item-footer"><span class="menu-price">Full 1kg R399 / Half 500g R299</span></div>
      </div>
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Portuguese Steak</div>
        <p class="menu-item-desc">Matured beef steak topped with our BRAZA-style sauce & a fried egg.</p>
        <div class="menu-item-footer">
          <span class="menu-price">200g R229 / 300g R269</span>
          <span class="menu-item-tag">Classic</span>
        </div>
      </div>

      <div class="menu-item" style="grid-column: 1 / -1; max-width: 600px; margin: 0 auto;">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Braza Steak Cuts</div>
        <p class="menu-item-desc">Matured beef steak grilled the BRAZA way.</p>
        <table class="cuts-table">
          <tr><th>Cut</th><th>200g</th><th>300g</th></tr>
          <tr><td>Fillet</td><td class="price-cell">R245</td><td class="price-cell">R320</td></tr>
          <tr><td>Sirloin</td><td class="price-cell">R219</td><td class="price-cell">R239</td></tr>
          <tr><td>Rump</td><td class="price-cell">R219</td><td class="price-cell">R239</td></tr>
          <tr><td>T-bone 600g</td><td class="price-cell" colspan="2">R295</td></tr>
          <tr><td>Wing Rib 700g</td><td class="price-cell" colspan="2">R495</td></tr>
        </table>
        <div class="menu-item-footer">
          <span class="menu-price-note">Add a sauce +R39: Garlic · Pepper · BRAZA House · Portuguese · Mushroom</span>
        </div>
      </div>

      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Lamb Picanha</div>
        <p class="menu-item-desc">300g Lamb Rump flambèd with aquadente.</p>
        <div class="menu-item-footer"><span class="menu-price">SQ</span></div>
      </div>
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Lamb Cutlets</div>
        <p class="menu-item-desc">3 Loin Cutlets grilled the Braza way.</p>
        <div class="menu-item-footer"><span class="menu-price">SQ</span></div>
      </div>
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Pork Chops</div>
        <p class="menu-item-desc">2 Pork loin chops grilled with coriander seeds & garlic.</p>
        <div class="menu-item-footer"><span class="menu-price">R199</span></div>
      </div>
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Pork Tomahawk</div>
        <p class="menu-item-desc">500g Pork loin steak grilled with coriander seeds & garlic.</p>
        <div class="menu-item-footer"><span class="menu-price">R269</span></div>
      </div>
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Prego Steak Roll</div>
        <p class="menu-item-desc">Crispy roll with a mature scotch fillet in wine sauce, finished with fresh potato wedges.</p>
        <div class="menu-item-footer"><span class="menu-price">R145</span></div>
      </div>
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Saucy Burger</div>
        <p class="menu-item-desc">200g Beef patty, topped with choice of garlic, pepper or mushroom sauce, finished with fresh potato wedges.</p>
        <div class="menu-item-footer"><span class="menu-price">R185</span></div>
      </div>
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Dagwood Burger</div>
        <p class="menu-item-desc">200g Beef patty, chouriço, halloumi & egg with all the trimmings finished with fresh potato wedges.</p>
        <div class="menu-item-footer">
          <span class="menu-price">R199</span>
          <span class="menu-item-tag">Stack</span>
        </div>
      </div>
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Trinchado Main</div>
        <p class="menu-item-desc">Braised beef pieces sautéed in our spicy Portuguese sauce & finished with fresh potato wedges.</p>
        <div class="menu-item-footer"><span class="menu-price">R165</span></div>
      </div>
    </div>
  </div>

  <div id="ms-desserts" class="menu-section">
    <h2 class="menu-section-title">Desserts</h2>
    <div class="menu-grid">
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Chocolate Brownie</div>
        <p class="menu-item-desc">Rich and decadent chocolate brownie.</p>
        <div class="menu-item-footer"><span class="menu-price">R105</span></div>
      </div>
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Creme Caramel</div>
        <p class="menu-item-desc">Classic silky smooth caramel custard.</p>
        <div class="menu-item-footer"><span class="menu-price">R69</span></div>
      </div>
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Baked Cheese Cake</div>
        <p class="menu-item-desc">Creamy baked New York style cheesecake.</p>
        <div class="menu-item-footer"><span class="menu-price">R125</span></div>
      </div>
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Chocolate Ganache</div>
        <p class="menu-item-desc">Indulgent dark chocolate ganache dessert.</p>
        <div class="menu-item-footer"><span class="menu-price">R125</span></div>
      </div>
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Malva Pudding</div>
        <p class="menu-item-desc">South African classic sweet and sticky baked pudding.</p>
        <div class="menu-item-footer">
          <span class="menu-price">R98</span>
          <span class="menu-item-tag">SA Favourite</span>
        </div>
      </div>
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Braza Kisses</div>
        <p class="menu-item-desc">Our signature sweet treat — a Brazza exclusive.</p>
        <div class="menu-item-footer">
          <span class="menu-price">R79</span>
          <span class="menu-item-tag">Signature</span>
        </div>
      </div>
      <div class="menu-item">
        <div class="menu-img-wrap"><div class="menu-img-placeholder">Brazza</div></div>
        <div class="menu-item-name">Ice Cream & Chocolate Sauce</div>
        <p class="menu-item-desc">Classic vanilla ice cream drizzled with rich chocolate sauce.</p>
        <div class="menu-item-footer"><span class="menu-price">R59</span></div>
      </div>
    </div>
  </div>

</section>

</section>
<section id="delivery" style="padding: 100px 20px; background-color: #F9F9F9; text-align: center;">
  <div style="max-width: 800px; margin: 0 auto;">
    <span style="letter-spacing: 5px; font-size: 0.7rem; color: #FF6200; text-transform: uppercase; font-weight: 700;">Order From Home</span>
    <h2 style="font-family: 'Playfair Display', serif; font-size: 2.5rem; color: #0A1E3D; margin-top: 10px;">The Brazza Experience, Delivered.</h2>
    <p style="font-family: 'Cormorant Garamond', serif; font-style: italic; font-size: 1.4rem; color: #555555; margin-bottom: 40px;">
      Authentic Lusophone flavors, prepared with fire and delivered with care.
    </p>
    
    <div style="display: inline-block; border: 1px solid #E0E0E0; padding: 40px; background: #FFFFFF; transition: 0.4s ease-in-out;" onmouseover="this.style.borderColor='#FF6200'" onmouseout="this.style.borderColor='#E0E0E0'">
      <h3 style="font-family: 'Playfair Display', serif; margin-bottom: 15px;">Exclusive Partnership with Uber Eats</h3>
      <p style="color: #666; max-width: 500px; line-height: 1.6; font-size: 0.9rem; margin-bottom: 30px;">
        Enjoy our signature grilled specialties in the comfort of your own home. Fast, reliable, and packaged to preserve the heat of the grill.
      </p>
      <a href="https://www.ubereats.com/za/search?q=Brazza" target="_blank" style="text-decoration: none; color: #FFFFFF; background: #0A1E3D; padding: 15px 40px; font-size: 0.7rem; letter-spacing: 2px; text-transform: uppercase; font-weight: 600; display: inline-block;">
        Order Now via Uber Eats →
      </a>
    </div>
  </div>
</section>

</section>
<script>
  function submitForm() {
    // Basic validation check
    const name = document.getElementById('fname').value;
    const email = document.getElementById('femail').value;

    if (name === "" || email === "") {
      alert("Please enter your name and email.");
      return;
    }

    // Simulate sending (you would usually use fetch/ajax here)
    const successBox = document.getElementById('formSuccess');
    successBox.style.display = "block";
    
    // Clear the form
    document.getElementById('fname').value = "";
    document.getElementById('lname').value = "";
    document.getElementById('femail').value = "";
    document.getElementById('fmessage').value = "";

    console.log("Form submitted successfully!");
  }
</script>

<section id="contact" style="padding: 120px 20px; background-color: #FFFFFF; font-family: 'Inter', sans-serif;">
  <div style="max-width: 900px; margin: 0 auto; display: grid; grid-template-columns: 1fr 1fr; gap: 80px;">

    <div style="display: flex; flex-direction: column; justify-content: flex-start; padding-top: 10px;">
      <h2 style="font-family: 'Playfair Display', serif; font-size: 2.2rem; color: #111111; margin-bottom: 40px; font-weight: 400;">
        Get in Touch
      </h2>
      
      <div style="margin-bottom: 40px;">
        <span style="font-size: 0.65rem; color: #999999; text-transform: uppercase; letter-spacing: 2px; display: block; margin-bottom: 10px;">Location</span>
        <p style="font-size: 1rem; color: #222222; line-height: 1.8; margin: 0;">
          Shop 24, The Emporium<br>
          Emperors Palace, 64 Jones Rd<br>
          Kempton Park, 1469
        </p>
        <a href="https://maps.google.com/?q=Emperors+Palace+64+Jones+Rd+Kempton+Park" target="_blank" style="display: inline-block; margin-top: 15px; font-size: 0.75rem; color: #FF6200; text-decoration: none; letter-spacing: 1px; text-transform: uppercase; font-weight: 600;">
          View on Map →
        </a>
      </div>

      <div>
        <span style="font-size: 0.65rem; color: #999999; text-transform: uppercase; letter-spacing: 2px; display: block; margin-bottom: 10px;">Reservations & Inquiries</span>
        <p style="font-size: 1rem; color: #222222; line-height: 1.8; margin: 0;">
          T: 011 928 1132<br>
          E: adminbrazza@gmail.com
        </p>
      </div>
    </div>

    <div>
      <form action="https://formsubmit.co/adminbrazza@gmail.com" method="POST" style="display: flex; flex-direction: column; gap: 30px;">
        
        <input type="hidden" name="_captcha" value="false">
        
        <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 30px;">
          <input type="text" name="First Name" placeholder="First Name" required style="width: 100%; border: none; border-bottom: 1px solid #E0E0E0; padding: 10px 0; font-size: 0.9rem; background: transparent; outline: none; transition: border-color 0.3s; color: #111;" onfocus="this.style.borderColor='#111'" onblur="this.style.borderColor='#E0E0E0'">
          
          <input type="text" name="Last Name" placeholder="Last Name" required style="width: 100%; border: none; border-bottom: 1px solid #E0E0E0; padding: 10px 0; font-size: 0.9rem; background: transparent; outline: none; transition: border-color 0.3s; color: #111;" onfocus="this.style.borderColor='#111'" onblur="this.style.borderColor='#E0E0E0'">
        </div>

        <input type="email" name="Email" placeholder="Email Address" required style="width: 100%; border: none; border-bottom: 1px solid #E0E0E0; padding: 10px 0; font-size: 0.9rem; background: transparent; outline: none; transition: border-color 0.3s; color: #111;" onfocus="this.style.borderColor='#111'" onblur="this.style.borderColor='#E0E0E0'">
        
        <textarea name="Message" placeholder="Message" rows="3" required style="width: 100%; border: none; border-bottom: 1px solid #E0E0E0; padding: 10px 0; font-size: 0.9rem; background: transparent; outline: none; resize: none; transition: border-color 0.3s; color: #111;" onfocus="this.style.borderColor='#111'" onblur="this.style.borderColor='#E0E0E0'"></textarea>

        <button type="submit" style="align-self: flex-start; margin-top: 10px; background: transparent; color: #111111; border: 1px solid #111111; padding: 16px 45px; font-size: 0.75rem; letter-spacing: 2px; text-transform: uppercase; cursor: pointer; transition: all 0.3s ease;" onmouseover="this.style.background='#111111'; this.style.color='#FFFFFF';" onmouseout="this.style.background='transparent'; this.style.color='#111111';">
          Send
        </button>
      </form>
    </div>

  </div>
</section>

<footer style="background-color: #FFFFFF; padding: 80px 20px 40px; border-top: 1px solid #EEEEEE; font-family: 'Inter', sans-serif;">
  <div class="footer-inner" style="max-width: 1100px; margin: 0 auto;">
    
    <div class="footer-top" style="display: flex; flex-direction: column; align-items: center; text-align: center; margin-bottom: 60px;">
      
      <div class="footer-logo-text" style="border: 1px solid #FF6200; padding: 8px 24px; margin-bottom: 20px;">
        <span style="font-family: 'Playfair Display', serif; font-weight: 700; font-size: 1.4rem; color: #0A1E3D; letter-spacing: 4px; text-transform: uppercase;">
          BRAZZA
        </span>
      </div>
      
      <div class="footer-tagline" style="font-family: 'Cormorant Garamond', serif; font-style: italic; font-size: 1.2rem; color: #777777; letter-spacing: 1px;">
        Fired with tradition <span style="color: #FF6200; margin: 0 10px;">•</span> Grilled with passion
      </div>

      <div class="footer-links" style="display: flex; gap: 40px; margin-top: 40px;">
        <a href="#menu" style="text-decoration: none; color: #0A1E3D; font-size: 0.75rem; font-weight: 600; letter-spacing: 2px; text-transform: uppercase; transition: color 0.3s;">Menu</a>
        <a href="#about" style="text-decoration: none; color: #0A1E3D; font-size: 0.75rem; font-weight: 600; letter-spacing: 2px; text-transform: uppercase; transition: color 0.3s;">About</a>
        <a href="#delivery" style="text-decoration: none; color: #0A1E3D; font-size: 0.75rem; font-weight: 600; letter-spacing: 2px; text-transform: uppercase; transition: color 0.3s;">Delivery</a>
        <a href="#contact" style="text-decoration: none; color: #0A1E3D; font-size: 0.75rem; font-weight: 600; letter-spacing: 2px; text-transform: uppercase; transition: color 0.3s;">Contact</a>
      </div>
    </div>

    <hr style="border: 0; border-top: 1px solid #F0F0F0; margin-bottom: 40px;">

    <div class="footer-bottom" style="display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 20px;">
      <p style="font-size: 0.8rem; color: #999999; margin: 0;">
        © 2026 Brazza Restaurant. All rights reserved.
      </p>
      
      <p style="font-size: 0.8rem; color: #555555; margin: 0; font-weight: 500; letter-spacing: 0.5px;">
        <span style="color: #FF6200;"> </span> Emperors Palace • Kempton Park • Gauteng
      </p>
    </div>
    
  </div>
</footer>
<script>
  function showMenu(id, btn) {
    document.querySelectorAll('.menu-section').forEach(s => s.classList.remove('active'));
    document.querySelectorAll('.menu-tab').forEach(t => t.classList.remove('active'));
    document.getElementById('ms-' + id).classList.add('active');
    btn.classList.add('active');
    document.querySelector('.menu-nav').scrollIntoView({ behavior: 'smooth', block: 'start' });
  }

  function toggleMobileNav() {
    document.getElementById('mobileNav').classList.toggle('open');
  }
  function closeMobileNav() {
    document.getElementById('mobileNav').classList.remove('open');
  }

  function submitForm() {
    const fname = document.getElementById('fname').value.trim();
    const email = document.getElementById('femail').value.trim();
    const msg = document.getElementById('fmessage').value.trim();
    
    if (!fname || !email || !msg) {
      alert('Please fill in your name, email and message.');
      return;
    }
    
    document.getElementById('formSuccess').style.display = 'block';
    const btn = document.querySelector('.form-submit');
    btn.disabled = true;
    btn.style.opacity = '0.6';
    btn.innerText = 'Sent!';
  }

  window.addEventListener('scroll', () => {
    const nav = document.getElementById('navbar');
    if (window.scrollY > 60) {
      nav.style.boxShadow = '0 4px 30px rgba(0,0,0,0.05)';
    } else {
      nav.style.boxShadow = 'none';
    }
  });
</script>
</body>
</html>
