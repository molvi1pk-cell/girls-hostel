<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Rosehaven — VIP Girls Hostel</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,500;0,600;0,700;1,500&family=Inter:wght@400;500;600;700&family=Cormorant+Garamond:ital@1&display=swap" rel="stylesheet">
<style>
  :root{
    --cream:#FBF4EF;
    --plum:#37242F;
    --plum-soft:#5B4252;
    --terracotta:#E2785C;
    --gold:#C99B4A;
    --sage:#9CAE8C;
    --line: rgba(55,36,47,0.12);
    --max: 1180px;
  }

  *{margin:0;padding:0;box-sizing:border-box;}

  html{scroll-behavior:smooth;}

  body{
    font-family:'Inter', sans-serif;
    background:var(--cream);
    color:var(--plum);
    line-height:1.6;
    -webkit-font-smoothing:antialiased;
  }

  h1,h2,h3,h4{
    font-family:'Playfair Display', serif;
    font-weight:600;
    letter-spacing:-0.01em;
  }

  a{text-decoration:none;color:inherit;}

  .wrap{max-width:var(--max);margin:0 auto;padding:0 32px;}

  /* ===== Nav ===== */
  header{
    position:sticky;top:0;z-index:100;
    background:rgba(251,244,239,0.85);
    backdrop-filter:blur(10px);
    border-bottom:1px solid var(--line);
  }
  nav{
    display:flex;align-items:center;justify-content:space-between;
    padding:20px 32px;max-width:var(--max);margin:0 auto;
  }
  .logo{
    font-family:'Playfair Display', serif;
    font-size:1.5rem;font-weight:700;
    display:flex;align-items:center;gap:8px;
  }
  .logo .key{
    width:26px;height:26px;
    background:var(--terracotta);
    border-radius:50% 50% 50% 4px;
    position:relative;
    flex-shrink:0;
  }
  .logo .key::after{
    content:'';position:absolute;
    width:8px;height:8px;border-radius:50%;
    background:var(--cream);
    top:50%;left:50%;transform:translate(-50%,-50%);
  }
  .nav-links{display:flex;gap:36px;font-size:0.95rem;font-weight:500;}
  .nav-links a{
    position:relative;padding-bottom:4px;
    transition:color .2s;
  }
  .nav-links a::after{
    content:'';position:absolute;left:0;bottom:0;
    width:0;height:2px;background:var(--terracotta);
    transition:width .25s;
  }
  .nav-links a:hover::after{width:100%;}
  .nav-cta{
    background:var(--plum);color:var(--cream);
    padding:10px 22px;border-radius:999px;
    font-size:0.9rem;font-weight:600;
    transition:background .2s, transform .2s;
  }
  .nav-cta:hover{background:var(--terracotta); transform:translateY(-1px);}
  .menu-toggle{display:none;}

  /* ===== Hero ===== */
  .hero{
    padding:90px 0 80px;
    position:relative;
    overflow:hidden;
  }
  .hero-grid{
    display:grid;
    grid-template-columns:1.1fr 0.9fr;
    gap:60px;
    align-items:center;
  }
  .eyebrow{
    display:inline-flex;align-items:center;gap:10px;
    font-size:0.8rem;letter-spacing:0.18em;text-transform:uppercase;
    color:var(--terracotta);font-weight:700;margin-bottom:18px;
  }
  .eyebrow::before{content:'';width:28px;height:1px;background:var(--terracotta);}
  .hero h1{
    font-size:clamp(2.6rem, 5.2vw, 4.4rem);
    line-height:1.08;
    margin-bottom:24px;
  }
  .hero h1 em{
    font-style:italic;color:var(--terracotta);
    font-family:'Cormorant Garamond', serif;
    font-weight:500;
  }
  .hero p{
    font-size:1.1rem;color:var(--plum-soft);
    max-width:480px;margin-bottom:34px;
  }
  .hero-actions{display:flex;gap:16px;align-items:center;flex-wrap:wrap;}
  .btn-primary{
    background:var(--plum);color:var(--cream);
    padding:16px 32px;border-radius:999px;
    font-weight:600;font-size:0.95rem;
    transition:background .25s, transform .25s, box-shadow .25s;
    box-shadow:0 8px 24px -10px rgba(55,36,47,0.4);
  }
  .btn-primary:hover{background:var(--terracotta); transform:translateY(-2px); box-shadow:0 12px 28px -8px rgba(226,120,92,0.45);}
  .btn-secondary{
    border:1.5px solid var(--plum);
    padding:15px 30px;border-radius:999px;
    font-weight:600;font-size:0.95rem;
    transition:all .25s;
  }
  .btn-secondary:hover{background:var(--plum);color:var(--cream);}

  .hero-stats{
    display:flex;gap:36px;margin-top:48px;
    padding-top:32px;border-top:1px solid var(--line);
  }
  .hero-stats div{display:flex;flex-direction:column;}
  .hero-stats strong{font-family:'Playfair Display',serif;font-size:1.9rem;color:var(--plum);}
  .hero-stats span{font-size:0.8rem;color:var(--plum-soft);text-transform:uppercase;letter-spacing:0.06em;}

  /* Hero visual: keytag stack */
  .hero-visual{
    position:relative;
    display:flex;align-items:center;justify-content:center;
    height:520px;
  }
  .keytag{
    width:280px;
    background:white;
    border-radius:20px;
    box-shadow:0 30px 60px -25px rgba(55,36,47,0.35);
    padding:28px;
    position:absolute;
    border:1px solid var(--line);
  }
  .keytag.main{
    z-index:3; transform:rotate(-3deg);
    background:linear-gradient(155deg, #fff 0%, #FFF1EA 100%);
  }
  .keytag.behind1{
    z-index:2; transform:translate(60px,60px) rotate(7deg);
    opacity:0.9; background:linear-gradient(155deg,#fff 0%,#F0F4EC 100%);
  }
  .keytag.behind2{
    z-index:1; transform:translate(-50px,90px) rotate(-9deg);
    opacity:0.75; background:#fff;
  }
  .keytag-hole{
    width:18px;height:18px;border-radius:50%;
    border:3px solid var(--line);
    margin-bottom:18px;
  }
  .keytag h4{font-size:1.1rem;margin-bottom:4px;}
  .keytag .room-no{
    font-family:'Playfair Display',serif;
    font-size:2.4rem;color:var(--terracotta);
    margin:6px 0;
  }
  .keytag .room-meta{font-size:0.82rem;color:var(--plum-soft);}
  .keytag .price-tag{
    display:inline-block;margin-top:14px;
    background:var(--plum);color:var(--cream);
    font-size:0.78rem;font-weight:600;
    padding:6px 14px;border-radius:999px;
  }

  /* ===== Section heads ===== */
  .section{padding:90px 0;}
  .section-head{
    text-align:center;max-width:640px;margin:0 auto 56px;
  }
  .section-head .eyebrow{justify-content:center;}
  .section-head .eyebrow::before, .section-head .eyebrow::after{content:'';width:28px;height:1px;background:var(--terracotta);}
  .section-head .eyebrow{gap:10px;}
  .section-head h2{font-size:clamp(2rem,3.6vw,2.8rem);}
  .section-head p{color:var(--plum-soft);margin-top:14px;font-size:1.05rem;}

  .alt-bg{background:#F4E9E2;}

  /* ===== Facilities ===== */
  .facilities-grid{
    display:grid;grid-template-columns:repeat(3,1fr);gap:24px;
  }
  .facility-card{
    background:white;border:1px solid var(--line);
    border-radius:18px;padding:32px 28px;
    transition:transform .3s, box-shadow .3s, border-color .3s;
  }
  .facility-card:hover{
    transform:translateY(-6px);
    box-shadow:0 20px 40px -22px rgba(55,36,47,0.3);
    border-color:transparent;
  }
  .facility-icon{
    width:52px;height:52px;border-radius:14px;
    display:flex;align-items:center;justify-content:center;
    background:#F8E9E2;margin-bottom:20px;
    font-size:1.5rem;
  }
  .facility-card h3{font-size:1.18rem;margin-bottom:8px;}
  .facility-card p{color:var(--plum-soft);font-size:0.93rem;}

  /* ===== Unique features (signature) ===== */
  .features-section{
    background:var(--plum);
    color:var(--cream);
    border-radius:32px;
    margin:0 auto;
    padding:80px 0;
    position:relative;
    overflow:hidden;
  }
  .features-section .section-head h2{color:var(--cream);}
  .features-section .section-head p{color:#D7C7CE;}
  .features-section .eyebrow{color:var(--gold);}
  .features-section .eyebrow::before, .features-section .eyebrow::after{background:var(--gold);}

  .features-row{
    display:flex;gap:0;overflow-x:auto;
    padding:0 32px 16px;
    scrollbar-width:none;
  }
  .features-row::-webkit-scrollbar{display:none;}
  .feature-tile{
    flex:0 0 300px;
    border-right:1px solid rgba(251,244,239,0.12);
    padding:0 36px;
  }
  .feature-tile:first-child{padding-left:0;}
  .feature-tile .num{
    font-family:'Cormorant Garamond',serif;font-style:italic;
    font-size:3.4rem;color:var(--gold);line-height:1;margin-bottom:18px;
    opacity:0.85;
  }
  .feature-tile h3{font-size:1.2rem;margin-bottom:10px;color:var(--cream);}
  .feature-tile p{color:#D7C7CE;font-size:0.92rem;}

  /* ===== Rooms / Pricing ===== */
  .rooms-grid{
    display:grid;grid-template-columns:repeat(3,1fr);gap:28px;
  }
  .room-card{
    background:white;border-radius:22px;
    border:1px solid var(--line);
    overflow:hidden;
    display:flex;flex-direction:column;
    transition:transform .3s, box-shadow .3s;
    position:relative;
  }
  .room-card:hover{transform:translateY(-8px); box-shadow:0 24px 50px -24px rgba(55,36,47,0.35);}
  .room-card.popular{border:2px solid var(--terracotta);}
  .popular-badge{
    position:absolute;top:22px;right:-32px;
    background:var(--terracotta);color:white;
    padding:6px 40px;font-size:0.72rem;font-weight:700;
    letter-spacing:0.1em;text-transform:uppercase;
    transform:rotate(45deg);
  }
  .room-header{
    padding:34px 30px 24px;
    border-bottom:1px solid var(--line);
  }
  .room-header .room-type{
    font-size:0.78rem;text-transform:uppercase;letter-spacing:0.14em;
    color:var(--terracotta);font-weight:700;margin-bottom:10px;
  }
  .room-header h3{font-size:1.5rem;margin-bottom:14px;}
  .room-price{
    display:flex;align-items:baseline;gap:6px;
  }
  .room-price .amount{
    font-family:'Playfair Display',serif;font-size:2.6rem;color:var(--plum);
  }
  .room-price .period{color:var(--plum-soft);font-size:0.9rem;}
  .room-body{padding:26px 30px 32px;flex:1;display:flex;flex-direction:column;}
  .room-body ul{list-style:none;margin-bottom:28px;flex:1;}
  .room-body li{
    display:flex;align-items:center;gap:10px;
    font-size:0.92rem;color:var(--plum-soft);
    padding:7px 0;
  }
  .room-body li .check{
    width:18px;height:18px;border-radius:50%;
    background:#F2E4DD;color:var(--terracotta);
    display:flex;align-items:center;justify-content:center;
    font-size:0.7rem;flex-shrink:0;font-weight:700;
  }
  .room-cta{
    text-align:center;padding:13px;border-radius:999px;
    border:1.5px solid var(--plum);font-weight:600;font-size:0.92rem;
    transition:all .25s;
  }
  .room-card.popular .room-cta{background:var(--plum);color:var(--cream);}
  .room-cta:hover{background:var(--terracotta);color:white;border-color:var(--terracotta);}

  .price-note{
    text-align:center;color:var(--plum-soft);font-size:0.88rem;
    margin-top:32px;
  }

  /* ===== Gallery / Life ===== */
  .gallery-grid{
    display:grid;
    grid-template-columns:repeat(4,1fr);
    grid-template-rows:repeat(2,160px);
    gap:16px;
  }
  .gallery-grid div{
    border-radius:16px;
    display:flex;align-items:flex-end;
    padding:18px;color:white;font-size:0.85rem;font-weight:600;
    font-family:'Playfair Display',serif;
  }
  .g1{grid-column:span 2;grid-row:span 2;background:linear-gradient(160deg,#E2785C,#C99B4A);}
  .g2{background:linear-gradient(160deg,#9CAE8C,#5B4252);}
  .g3{background:linear-gradient(160deg,#37242F,#5B4252);}
  .g4{grid-column:span 2;background:linear-gradient(160deg,#C99B4A,#E2785C);}

  /* ===== Location / contact ===== */
  .contact-grid{
    display:grid;grid-template-columns:1fr 1fr;gap:60px;align-items:center;
  }
  .contact-info h2{font-size:clamp(2rem,3.6vw,2.6rem);margin-bottom:18px;}
  .contact-info p{color:var(--plum-soft);margin-bottom:28px;}
  .contact-list{list-style:none;margin-bottom:32px;}
  .contact-list li{
    display:flex;gap:14px;align-items:flex-start;
    padding:12px 0;border-bottom:1px solid var(--line);
    font-size:0.95rem;
  }
  .contact-list .ico{
    width:36px;height:36px;border-radius:10px;background:#F2E4DD;
    display:flex;align-items:center;justify-content:center;flex-shrink:0;
  }
  .contact-list strong{display:block;font-size:0.95rem;}
  .contact-list span{color:var(--plum-soft);font-size:0.85rem;}

  .map-card{
    height:100%;min-height:380px;border-radius:22px;
    background:linear-gradient(155deg,#F4E9E2,#E2C9BE);
    display:flex;align-items:center;justify-content:center;
    position:relative;overflow:hidden;border:1px solid var(--line);
  }
  .map-card .pin{
    width:46px;height:46px;border-radius:50% 50% 50% 4px;
    background:var(--terracotta);transform:rotate(-45deg);
    box-shadow:0 10px 30px -8px rgba(226,120,92,0.6);
    display:flex;align-items:center;justify-content:center;
  }
  .map-card .pin::after{content:'';width:16px;height:16px;border-radius:50%;background:white;transform:rotate(45deg);}
  .map-card::before{
    content:'';position:absolute;inset:0;
    background-image: radial-gradient(circle, rgba(55,36,47,0.06) 1px, transparent 1px);
    background-size:24px 24px;
  }

  /* ===== Footer ===== */
  footer{
    background:var(--plum);color:#D7C7CE;
    padding:64px 0 32px;margin-top:40px;
  }
  .footer-grid{
    display:grid;grid-template-columns:1.4fr 1fr 1fr 1fr;gap:40px;
    margin-bottom:48px;
  }
  .footer-grid .logo{color:var(--cream);}
  .footer-grid p{font-size:0.9rem;margin-top:14px;color:#B9A4AE;max-width:280px;}
  .footer-col h4{color:var(--cream);font-size:0.95rem;margin-bottom:16px;font-family:'Inter',sans-serif;font-weight:600;}
  .footer-col ul{list-style:none;}
  .footer-col li{margin-bottom:10px;font-size:0.9rem;}
  .footer-col a:hover{color:var(--gold);}
  .footer-bottom{
    border-top:1px solid rgba(251,244,239,0.12);
    padding-top:24px;text-align:center;font-size:0.82rem;color:#9A8590;
  }

  /* ===== Responsive ===== */
  @media (max-width:980px){
    .hero-grid{grid-template-columns:1fr;}
    .hero-visual{height:380px;margin-top:20px;}
    .facilities-grid{grid-template-columns:repeat(2,1fr);}
    .rooms-grid{grid-template-columns:1fr;max-width:420px;margin:0 auto;}
    .contact-grid{grid-template-columns:1fr;}
    .gallery-grid{grid-template-columns:repeat(2,1fr);grid-template-rows:repeat(3,140px);}
    .g1,.g4{grid-column:span 2;}
    .g4{grid-row:span 1;}
    .footer-grid{grid-template-columns:1fr 1fr;}
  }
  @media (max-width:680px){
    .nav-links{display:none;}
    .facilities-grid{grid-template-columns:1fr;}
    .hero-stats{flex-wrap:wrap;gap:24px;}
    .footer-grid{grid-template-columns:1fr;}
    .features-row{flex-direction:column;padding:0 24px;}
    .feature-tile{flex:none;border-right:none;border-bottom:1px solid rgba(251,244,239,0.12);padding:28px 0;}
    .feature-tile:first-child{padding-top:0;}
  }
</style>
</head>
<body>

<header>
  <nav class="wrap">
    <div class="logo"><span class="key"></span> Rosehaven</div>
    <div class="nav-links">
      <a href="#facilities">Facilities</a>
      <a href="#features">Why Us</a>
      <a href="#rooms">Rooms &amp; Rent</a>
      <a href="#life">Hostel Life</a>
      <a href="#contact">Visit Us</a>
    </div>
    <a href="#contact" class="nav-cta">Book a Tour</a>
  </nav>
</header>

<section class="hero">
  <div class="wrap hero-grid">
    <div>
      <div class="eyebrow">VIP Girls Hostel · City Centre</div>
      <h1>A safe, stylish<br>home for the<br><em>women shaping</em> this city.</h1>
      <p>Rosehaven is a premium residence for students and working women — secure, fully furnished, and minutes from offices, campuses, and metro stations.</p>
      <div class="hero-actions">
        <a href="#rooms" class="btn-primary">View Rent &amp; Rooms</a>
        <a href="#contact" class="btn-secondary">Schedule a Visit</a>
      </div>
      <div class="hero-stats">
        <div><strong>24/7</strong><span>Security &amp; CCTV</span></div>
        <div><strong>3</strong><span>Meals Daily</span></div>
        <div><strong>5 min</strong><span>To Metro Station</span></div>
        <div><strong>60+</strong><span>Happy Residents</span></div>
      </div>
    </div>
    <div class="hero-visual">
      <div class="keytag behind2">
        <div class="keytag-hole"></div>
        <h4>Shared Room</h4>
        <div class="room-no">B-12</div>
        <div class="room-meta">4-bed · Garden view</div>
        <div class="price-tag">Rs 18,000 / mo</div>
      </div>
      <div class="keytag behind1">
        <div class="keytag-hole"></div>
        <h4>Twin Room</h4>
        <div class="room-no">A-07</div>
        <div class="room-meta">2-bed · Attached bath</div>
        <div class="price-tag">Rs 25,000 / mo</div>
      </div>
      <div class="keytag main">
        <div class="keytag-hole"></div>
        <h4>Private Suite</h4>
        <div class="room-no">P-03</div>
        <div class="room-meta">Single · Balcony · AC</div>
        <div class="price-tag">Rs 35,000 / mo</div>
      </div>
    </div>
  </div>
</section>

<section class="section alt-bg" id="facilities">
  <div class="wrap">
    <div class="section-head">
      <div class="eyebrow">What's Included</div>
      <h2>Facilities built for everyday life</h2>
      <p>Everything a resident needs, designed around routines that start before sunrise and end after late shifts.</p>
    </div>
    <div class="facilities-grid">
      <div class="facility-card">
        <div class="facility-icon">🛏️</div>
        <h3>Fully Furnished Rooms</h3>
        <p>Bed, wardrobe, study desk, and storage in every room — move in with just your bags.</p>
      </div>
      <div class="facility-card">
        <div class="facility-icon">🍽️</div>
        <h3>Home-Style Meals</h3>
        <p>Breakfast, lunch, and dinner prepared fresh daily, with weekly menus and dietary options.</p>
      </div>
      <div class="facility-card">
        <div class="facility-icon">📶</div>
        <h3>High-Speed Wi-Fi</h3>
        <p>Reliable fibre internet throughout the building — ideal for classes, calls, and deadlines.</p>
      </div>
      <div class="facility-card">
        <div class="facility-icon">🧺</div>
        <h3>Laundry Service</h3>
        <p>Twice-weekly washing and ironing included, with same-day express options available.</p>
      </div>
      <div class="facility-card">
        <div class="facility-icon">🔐</div>
        <h3>24/7 Security</h3>
        <p>Biometric entry, CCTV-monitored corridors, and on-site female warden round the clock.</p>
      </div>
      <div class="facility-card">
        <div class="facility-icon">❄️</div>
        <h3>AC &amp; Power Backup</h3>
        <p>Climate-controlled rooms with uninterrupted power, even during city-wide outages.</p>
      </div>
      <div class="facility-card">
        <div class="facility-icon">🚿</div>
        <h3>Housekeeping</h3>
        <p>Daily cleaning of rooms and common areas, plus hot water available around the clock.</p>
      </div>
      <div class="facility-card">
        <div class="facility-icon">📚</div>
        <h3>Study &amp; Lounge Areas</h3>
        <p>Quiet reading rooms and a shared lounge for unwinding, with a curated bookshelf.</p>
      </div>
      <div class="facility-card">
        <div class="facility-icon">🚗</div>
        <h3>Pickup &amp; Drop</h3>
        <p>Scheduled shuttle service to nearby campuses, offices, and the metro station.</p>
      </div>
    </div>
  </div>
</section>

<section class="section" id="features">
  <div class="wrap">
    <div class="features-section">
      <div class="section-head">
        <div class="eyebrow">The Rosehaven Difference</div>
        <h2>Not just a hostel — a community</h2>
        <p>Small details that set Rosehaven apart from typical city hostels.</p>
      </div>
      <div class="features-row">
        <div class="feature-tile">
          <div class="num">I</div>
          <h3>All-Female Staff &amp; Wardens</h3>
          <p>From the front desk to housekeeping, every team member is a woman — built on comfort and trust.</p>
        </div>
        <div class="feature-tile">
          <div class="num">II</div>
          <h3>Verified Visitor Policy</h3>
          <p>Guests are received only in a monitored lobby lounge, never inside residential floors.</p>
        </div>
        <div class="feature-tile">
          <div class="num">III</div>
          <h3>Skill &amp; Wellness Sessions</h3>
          <p>Weekly yoga, resume workshops, and language classes hosted free for residents.</p>
        </div>
        <div class="feature-tile">
          <div class="num">IV</div>
          <h3>Smart Entry App</h3>
          <p>Track meal menus, request maintenance, and unlock your floor — all from one app.</p>
        </div>
        <div class="feature-tile">
          <div class="num">V</div>
          <h3>Flexible Stay Terms</h3>
          <p>Monthly, semester, or short-term corporate stays with no hidden lock-in periods.</p>
        </div>
      </div>
    </div>
  </div>
</section>

<section class="section alt-bg" id="rooms">
  <div class="wrap">
    <div class="section-head">
      <div class="eyebrow">Rent Plans</div>
      <h2>Simple pricing, no surprises</h2>
      <p>All plans include meals, utilities, Wi-Fi, laundry, and security — pick the privacy level that suits you.</p>
    </div>
    <div class="rooms-grid">
      <div class="room-card">
        <div class="room-header">
          <div class="room-type">Shared Room</div>
          <h3>4-Bed Dormitory</h3>
          <div class="room-price"><span class="amount">18,000</span><span class="period">PKR / month</span></div>
        </div>
        <div class="room-body">
          <ul>
            <li><span class="check">✓</span> Shared bathroom (2 per floor)</li>
            <li><span class="check">✓</span> Personal locker &amp; study desk</li>
            <li><span class="check">✓</span> 3 meals + 2 snacks daily</li>
            <li><span class="check">✓</span> Wi-Fi &amp; laundry included</li>
            <li><span class="check">✓</span> Access to lounge &amp; rooftop</li>
          </ul>
          <a href="#contact" class="room-cta">Reserve Bed</a>
        </div>
      </div>
      <div class="room-card popular">
        <div class="popular-badge">Most Booked</div>
        <div class="room-header">
          <div class="room-type">Twin Room</div>
          <h3>2-Bed Private</h3>
          <div class="room-price"><span class="amount">25,000</span><span class="period">PKR / month</span></div>
        </div>
        <div class="room-body">
          <ul>
            <li><span class="check">✓</span> Attached bathroom</li>
            <li><span class="check">✓</span> Split AC unit</li>
            <li><span class="check">✓</span> 3 meals + 2 snacks daily</li>
            <li><span class="check">✓</span> Wi-Fi, laundry &amp; housekeeping</li>
            <li><span class="check">✓</span> Priority shuttle scheduling</li>
            <li><span class="check">✓</span> Weekly wellness sessions</li>
          </ul>
          <a href="#contact" class="room-cta">Reserve Room</a>
        </div>
      </div>
      <div class="room-card">
        <div class="room-header">
          <div class="room-type">Private Suite</div>
          <h3>Single + Balcony</h3>
          <div class="room-price"><span class="amount">35,000</span><span class="period">PKR / month</span></div>
        </div>
        <div class="room-body">
          <ul>
            <li><span class="check">✓</span> Fully private bathroom</li>
            <li><span class="check">✓</span> Private balcony &amp; AC</li>
            <li><span class="check">✓</span> 3 meals + 2 snacks daily</li>
            <li><span class="check">✓</span> Smart-lock entry &amp; mini fridge</li>
            <li><span class="check">✓</span> Daily housekeeping</li>
            <li><span class="check">✓</span> Dedicated study nook</li>
          </ul>
          <a href="#contact" class="room-cta">Reserve Suite</a>
        </div>
      </div>
    </div>
    <p class="price-note">Security deposit: one month's rent (refundable). Discounts available for semester &amp; annual bookings.</p>
  </div>
</section>

<section class="section" id="life">
  <div class="wrap">
    <div class="section-head">
      <div class="eyebrow">A Glimpse Inside</div>
      <h2>Life at Rosehaven</h2>
      <p>From quiet study mornings to rooftop evenings with friends.</p>
    </div>
    <div class="gallery-grid">
      <div class="g1">Rooftop Lounge</div>
      <div class="g2">Study Room</div>
      <div class="g3">Shared Kitchen</div>
      <div class="g4">Private Suites</div>
    </div>
  </div>
</section>

<section class="section alt-bg" id="contact">
  <div class="wrap contact-grid">
    <div class="contact-info">
      <div class="eyebrow">Visit Us</div>
      <h2>Come see your future room</h2>
      <p>Book a free tour any day of the week. Our team will walk you through rooms, meal plans, and house rules.</p>
      <ul class="contact-list">
        <li>
          <div class="ico">📍</div>
          <div><strong>Address</strong><span>Block C, Gulberg III, Lahore — near Metro Bus Station</span></div>
        </li>
        <li>
          <div class="ico">📞</div>
          <div><strong>Phone &amp; WhatsApp</strong><span>+92 300 1234567</span></div>
        </li>
        <li>
          <div class="ico">✉️</div>
          <div><strong>Email</strong><span>stay@rosehavenhostel.pk</span></div>
        </li>
        <li>
          <div class="ico">🕒</div>
          <div><strong>Tour Hours</strong><span>Mon–Sun, 9:00 AM – 7:00 PM</span></div>
        </li>
      </ul>
      <a href="#" class="btn-primary">Book a Free Tour</a>
    </div>
    <div class="map-card"><div class="pin"></div></div>
  </div>
</section>

<footer>
  <div class="wrap">
    <div class="footer-grid">
      <div>
        <div class="logo"><span class="key"></span> Rosehaven</div>
        <p>A VIP girls hostel offering safe, comfortable, and affordable living for students and working women in the heart of the city.</p>
      </div>
      <div class="footer-col">
        <h4>Explore</h4>
        <ul>
          <li><a href="#facilities">Facilities</a></li>
          <li><a href="#features">Why Us</a></li>
          <li><a href="#rooms">Rooms &amp; Rent</a></li>
          <li><a href="#life">Hostel Life</a></li>
        </ul>
      </div>
      <div class="footer-col">
        <h4>Policies</h4>
        <ul>
          <li><a href="#">House Rules</a></li>
          <li><a href="#">Visitor Policy</a></li>
          <li><a href="#">Refund Policy</a></li>
          <li><a href="#">Privacy</a></li>
        </ul>
      </div>
      <div class="footer-col">
        <h4>Contact</h4>
        <ul>
          <li>+92 300 1234567</li>
          <li>stay@rosehavenhostel.pk</li>
          <li>Block C, Gulberg III, Lahore</li>
        </ul>
      </div>
    </div>
    <div class="footer-bottom">© 2026 Rosehaven Girls Hostel. All rights reserved.</div>
  </div>
</footer>

</body>
</html>
