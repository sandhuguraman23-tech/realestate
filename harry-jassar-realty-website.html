<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Harry Jassar | REALTOR® — Surrey &amp; Fraser Valley Real Estate</title>
<meta name="description" content="Harry Jassar, REALTOR® serving Surrey and the Fraser Valley. Search active listings, book a consultation, or get a free home valuation.">

<!--
  ============================================================
  BUILD NOTES FOR HARRY (read me before launch)
  ============================================================
  This is a fully designed, front-end template. Three pieces need
  a real backend/vendor before this goes live as a working site:

  1. IDX / MLS FEED — The "Browse Active Listings" section below
     uses placeholder listings (see the LISTINGS array in the
     <script> at the bottom). To show real, live MLS data you need
     an IDX provider (e.g. IDX Broker, Real Geeks, iHomefinder, or
     your board's RETS/DDF feed via Realtor.ca) and to swap the
     LISTINGS array for a fetch() call to that provider's API.
     This requires an active MLS/board membership and IDX license.

  2. HOME VALUATION TOOL — The form currently just shows a
     confirmation message. To return a real estimate you'd connect
     it to an AVM (automated valuation model) API or route
     submissions into your CRM for manual follow-up.

  3. LEAD FORMS — "Book a Consultation" and the valuation form
     post nowhere yet. Wire the form actions to your CRM, a
     service like Formspree, or a serverless function, and add
     reCAPTCHA before launch.

  Everything else (layout, copy, testimonials, neighborhood
  guides, blog teasers) is placeholder content built to be swapped
  for Harry's real photos, reviews, and sold listings.
  ============================================================
-->

<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Newsreader:ital,opsz,wght@0,6..72,400;0,6..72,500;0,6..72,600;1,6..72,400;1,6..72,500&family=Inter:wght@400;500;600;700&family=IBM+Plex+Mono:wght@400;500&display=swap" rel="stylesheet">

<style>
  :root{
    --navy:#0E2A3B;
    --navy-2:#123349;
    --gold:#B8925A;
    --gold-light:#D9B98A;
    --sage:#6B7A5E;
    --stone:#F6F3EC;
    --stone-2:#EFEAE0;
    --ink:#16232A;
    --ink-soft:#4B5A61;
    --line:#DCD5C6;
    --white:#FFFFFF;
    --radius:2px;
    --maxw:1180px;
    --shadow:0 12px 32px rgba(14,42,59,0.10);
  }

  *{box-sizing:border-box;}
  html{scroll-behavior:smooth;}
  body{
    margin:0;
    font-family:'Inter',sans-serif;
    color:var(--ink);
    background:var(--stone);
    -webkit-font-smoothing:antialiased;
    line-height:1.55;
  }
  h1,h2,h3,h4{
    font-family:'Newsreader',serif;
    font-weight:500;
    margin:0 0 .4em;
    color:var(--navy);
    letter-spacing:-0.01em;
  }
  p{margin:0 0 1em;}
  a{color:inherit;text-decoration:none;}
  img{max-width:100%;display:block;}
  button{font-family:inherit;cursor:pointer;}
  .mono{font-family:'IBM Plex Mono',monospace;}
  .wrap{max-width:var(--maxw);margin:0 auto;padding:0 20px;}
  .eyebrow{
    font-family:'IBM Plex Mono',monospace;
    font-size:.72rem;
    letter-spacing:.14em;
    text-transform:uppercase;
    color:var(--gold);
    display:flex;
    align-items:center;
    gap:.6em;
    margin-bottom:.9em;
  }
  .eyebrow::before{content:'';width:22px;height:1px;background:var(--gold);display:inline-block;}
  .btn{
    display:inline-flex;align-items:center;justify-content:center;gap:.5em;
    padding:.95em 1.6em;
    border-radius:var(--radius);
    font-size:.92rem;font-weight:600;
    border:1px solid transparent;
    transition:transform .18s ease, background .18s ease, color .18s ease, border-color .18s ease;
    white-space:nowrap;
  }
  .btn:focus-visible{outline:2px solid var(--gold);outline-offset:3px;}
  .btn-primary{background:var(--gold);color:var(--navy);}
  .btn-primary:hover{background:var(--gold-light);transform:translateY(-1px);}
  .btn-outline{background:transparent;border-color:rgba(255,255,255,.4);color:var(--white);}
  .btn-outline:hover{border-color:var(--white);background:rgba(255,255,255,.08);}
  .btn-dark{background:var(--navy);color:var(--stone);}
  .btn-dark:hover{background:var(--navy-2);transform:translateY(-1px);}
  .btn-ghost{background:transparent;border-color:var(--line);color:var(--navy);}
  .btn-ghost:hover{border-color:var(--navy);}
  .btn-block{width:100%;}

  /* contour signature motif */
  .contour-rule{
    width:100%;height:34px;
    background-repeat:repeat-x;background-size:340px 34px;
    opacity:.5;
  }
  .skip-link{
    position:absolute;left:-999px;top:auto;
    background:var(--navy);color:#fff;padding:12px 18px;z-index:999;
  }
  .skip-link:focus{left:12px;top:12px;}

  /* ===== HEADER ===== */
  header{
    position:sticky;top:0;z-index:50;
    background:rgba(246,243,236,.92);
    backdrop-filter:blur(8px);
    border-bottom:1px solid var(--line);
  }
  .header-inner{
    display:flex;align-items:center;justify-content:space-between;
    padding:16px 20px;max-width:var(--maxw);margin:0 auto;
  }
  .brand{display:flex;flex-direction:column;line-height:1;}
  .brand-name{font-family:'Newsreader',serif;font-size:1.25rem;color:var(--navy);letter-spacing:.01em;}
  .brand-tag{font-family:'IBM Plex Mono',monospace;font-size:.62rem;letter-spacing:.16em;color:var(--gold);margin-top:4px;text-transform:uppercase;}
  nav.primary-nav{display:none;gap:28px;font-size:.9rem;font-weight:500;color:var(--ink-soft);}
  nav.primary-nav a:hover{color:var(--navy);}
  .header-actions{display:flex;align-items:center;gap:12px;}
  .call-chip{
    display:none;align-items:center;gap:.5em;
    font-family:'IBM Plex Mono',monospace;font-size:.85rem;color:var(--navy);
  }
  .call-chip svg{width:15px;height:15px;stroke:var(--gold);}
  .menu-btn{
    display:flex;background:none;border:1px solid var(--line);border-radius:var(--radius);
    padding:9px 11px;
  }
  .menu-btn svg{width:18px;height:18px;}

  #mobileNav{
    display:none;flex-direction:column;gap:2px;
    background:var(--white);border-bottom:1px solid var(--line);
  }
  #mobileNav.open{display:flex;}
  #mobileNav a{padding:14px 20px;border-top:1px solid var(--line);font-weight:500;}

  @media(min-width:900px){
    nav.primary-nav{display:flex;}
    .call-chip{display:flex;}
    .menu-btn{display:none;}
  }

  /* ===== HERO ===== */
  .hero{
    position:relative;overflow:hidden;
    background:radial-gradient(120% 140% at 15% 0%, var(--navy-2) 0%, var(--navy) 55%, #081a26 100%);
    color:var(--white);
    padding:64px 0 0;
  }
  .hero-contours{
    position:absolute;inset:0;pointer-events:none;opacity:.35;
    background-image:
      radial-gradient(ellipse 60% 40% at 30% 30%, transparent 38%, rgba(184,146,90,.16) 39%, transparent 40%),
      radial-gradient(ellipse 60% 40% at 30% 30%, transparent 46%, rgba(184,146,90,.13) 47%, transparent 48%),
      radial-gradient(ellipse 60% 40% at 30% 30%, transparent 54%, rgba(184,146,90,.10) 55%, transparent 56%),
      radial-gradient(ellipse 60% 40% at 30% 30%, transparent 62%, rgba(184,146,90,.08) 63%, transparent 64%),
      radial-gradient(ellipse 60% 40% at 78% 68%, transparent 30%, rgba(107,122,94,.18) 31%, transparent 32%),
      radial-gradient(ellipse 60% 40% at 78% 68%, transparent 40%, rgba(107,122,94,.13) 41%, transparent 42%),
      radial-gradient(ellipse 60% 40% at 78% 68%, transparent 50%, rgba(107,122,94,.10) 51%, transparent 52%);
  }
  .hero-inner{position:relative;max-width:var(--maxw);margin:0 auto;padding:0 20px 56px;}
  .hero-eyebrow{
    font-family:'IBM Plex Mono',monospace;font-size:.72rem;letter-spacing:.16em;text-transform:uppercase;
    color:var(--gold-light);display:flex;align-items:center;gap:.6em;margin-bottom:22px;
  }
  .hero-eyebrow::before{content:'';width:22px;height:1px;background:var(--gold-light);}
  .hero h1{
    color:var(--white);
    font-size:clamp(2.2rem,7vw,3.6rem);
    font-weight:500;
    line-height:1.06;
    max-width:14ch;
    margin-bottom:22px;
  }
  .hero h1 em{font-style:italic;color:var(--gold-light);}
  .hero-sub{
    color:rgba(246,243,236,.82);
    font-size:1.05rem;max-width:46ch;margin-bottom:30px;
  }
  .hero-ctas{display:flex;flex-wrap:wrap;gap:14px;margin-bottom:44px;}

  .search-card{
    background:var(--white);
    border-radius:6px;
    padding:22px;
    box-shadow:0 24px 60px rgba(0,0,0,.28);
  }
  .search-card-label{
    font-family:'IBM Plex Mono',monospace;font-size:.68rem;letter-spacing:.12em;text-transform:uppercase;
    color:var(--ink-soft);margin-bottom:14px;display:block;
  }
  .search-grid{display:grid;grid-template-columns:1fr;gap:12px;}
  .field{display:flex;flex-direction:column;gap:6px;}
  .field label{font-size:.72rem;color:var(--ink-soft);font-weight:600;}
  .field select,.field input{
    border:1px solid var(--line);border-radius:var(--radius);
    padding:12px 12px;font-size:.92rem;font-family:inherit;background:var(--stone);color:var(--ink);
  }
  .field select:focus-visible,.field input:focus-visible{outline:2px solid var(--gold);outline-offset:1px;}
  @media(min-width:720px){
    .search-grid{grid-template-columns:1.3fr 1fr 1fr auto;align-items:end;}
  }

  .hero-stats{
    display:grid;grid-template-columns:repeat(3,1fr);
    border-top:1px solid rgba(255,255,255,.16);
    margin-top:44px;padding-top:26px;
  }
  .stat b{
    display:block;font-family:'Newsreader',serif;font-size:1.8rem;color:var(--gold-light);font-weight:500;
  }
  .stat span{font-size:.74rem;color:rgba(246,243,236,.68);font-family:'IBM Plex Mono',monospace;letter-spacing:.04em;}

  /* ===== SECTION SHELL ===== */
  section{padding:72px 0;}
  .section-head{max-width:640px;margin-bottom:40px;}
  .section-head h2{font-size:clamp(1.6rem,4vw,2.3rem);}
  .section-head p{color:var(--ink-soft);font-size:1rem;}
  .divider{
    height:1px;background:var(--line);border:none;margin:0;
  }

  /* ===== LISTINGS ===== */
  .listings{background:var(--stone);}
  .filter-bar{
    display:flex;flex-wrap:wrap;gap:10px;margin-bottom:30px;
    padding:16px;background:var(--white);border:1px solid var(--line);border-radius:6px;
  }
  .filter-bar select{
    border:1px solid var(--line);background:var(--stone);border-radius:var(--radius);
    padding:9px 10px;font-size:.85rem;font-family:inherit;
  }
  .filter-bar .count{margin-left:auto;font-family:'IBM Plex Mono',monospace;font-size:.78rem;color:var(--ink-soft);align-self:center;}

  .listing-grid{display:grid;grid-template-columns:1fr;gap:22px;}
  @media(min-width:680px){.listing-grid{grid-template-columns:1fr 1fr;}}
  @media(min-width:1020px){.listing-grid{grid-template-columns:repeat(3,1fr);}}

  .card{
    background:var(--white);border:1px solid var(--line);border-radius:6px;overflow:hidden;
    transition:box-shadow .2s ease, transform .2s ease;
  }
  .card:hover{box-shadow:var(--shadow);transform:translateY(-2px);}
  .card-media{position:relative;aspect-ratio:4/3;overflow:hidden;background:var(--stone-2);}
  .card-media img{width:100%;height:100%;object-fit:cover;}
  .card-tag{
    position:absolute;top:12px;left:12px;
    background:var(--navy);color:var(--stone);
    font-family:'IBM Plex Mono',monospace;font-size:.66rem;letter-spacing:.08em;text-transform:uppercase;
    padding:5px 10px;border-radius:3px;
  }
  .card-tag.sold{background:var(--sage);}
  .fav-btn{
    position:absolute;top:10px;right:10px;width:34px;height:34px;border-radius:50%;
    background:rgba(255,255,255,.9);border:none;display:flex;align-items:center;justify-content:center;
  }
  .fav-btn svg{width:16px;height:16px;fill:none;stroke:var(--navy);stroke-width:1.8;}
  .fav-btn.active svg{fill:var(--gold);stroke:var(--gold);}
  .card-body{padding:18px;}
  .card-price{font-family:'Newsreader',serif;font-size:1.35rem;color:var(--navy);margin-bottom:2px;}
  .card-addr{font-size:.88rem;color:var(--ink-soft);margin-bottom:12px;}
  .card-meta{display:flex;gap:14px;font-family:'IBM Plex Mono',monospace;font-size:.76rem;color:var(--ink-soft);border-top:1px solid var(--line);padding-top:12px;}

  .listing-cta{text-align:center;margin-top:34px;}

  /* ===== LEAD SECTION ===== */
  .lead-section{
    background:var(--navy);color:var(--stone);
  }
  .lead-grid{display:grid;grid-template-columns:1fr;gap:40px;}
  @media(min-width:900px){.lead-grid{grid-template-columns:1fr 1fr;}}
  .lead-copy h2{color:var(--white);}
  .lead-copy p{color:rgba(246,243,236,.75);}
  .lead-points{list-style:none;margin:24px 0 0;padding:0;display:flex;flex-direction:column;gap:14px;}
  .lead-points li{display:flex;gap:12px;align-items:flex-start;font-size:.94rem;color:rgba(246,243,236,.88);}
  .lead-points svg{width:18px;height:18px;flex-shrink:0;margin-top:2px;stroke:var(--gold-light);}

  .valuation-card{background:var(--white);color:var(--ink);border-radius:6px;padding:26px;}
  .valuation-card h3{margin-bottom:6px;}
  .valuation-card .sub{color:var(--ink-soft);font-size:.9rem;margin-bottom:20px;}
  .form-grid{display:grid;gap:12px;}
  .form-note{font-size:.74rem;color:var(--ink-soft);margin-top:12px;}
  #valuationResult{
    display:none;margin-top:16px;padding:14px;border-radius:4px;
    background:var(--stone);border:1px solid var(--line);font-size:.9rem;
  }
  #valuationResult.show{display:block;}

  /* ===== SOCIAL PROOF ===== */
  .testimonial-strip{display:grid;grid-template-columns:1fr;gap:20px;}
  @media(min-width:800px){.testimonial-strip{grid-template-columns:repeat(3,1fr);}}
  .t-card{background:var(--white);border:1px solid var(--line);border-radius:6px;padding:24px;}
  .stars{color:var(--gold);letter-spacing:2px;margin-bottom:12px;font-size:.9rem;}
  .t-quote{font-family:'Newsreader',serif;font-style:italic;font-size:1.05rem;color:var(--navy);margin-bottom:16px;}
  .t-name{font-size:.85rem;font-weight:600;}
  .t-loc{font-size:.78rem;color:var(--ink-soft);font-family:'IBM Plex Mono',monospace;}

  /* ===== AGENT BIO ===== */
  .bio-section{background:var(--stone-2);}
  .bio-grid{display:grid;grid-template-columns:1fr;gap:36px;align-items:center;}
  @media(min-width:860px){.bio-grid{grid-template-columns:340px 1fr;}}
  .bio-photo-wrap{
    position:relative;border-radius:6px;overflow:hidden;
    box-shadow:var(--shadow);aspect-ratio:4/5;background:var(--navy);
  }
  .bio-photo-wrap img{width:100%;height:100%;object-fit:cover;}
  .bio-badge{
    position:absolute;bottom:14px;left:14px;background:var(--white);
    padding:9px 13px;border-radius:4px;font-family:'IBM Plex Mono',monospace;font-size:.7rem;letter-spacing:.06em;
    box-shadow:0 6px 18px rgba(0,0,0,.15);
  }
  .bio-copy .cred-row{display:flex;flex-wrap:wrap;gap:10px;margin:18px 0 20px;}
  .cred-pill{
    border:1px solid var(--line);border-radius:20px;padding:6px 14px;font-size:.78rem;
    font-family:'IBM Plex Mono',monospace;color:var(--navy);background:var(--white);
  }

  /* ===== NEIGHBORHOODS ===== */
  .hood-grid{display:grid;grid-template-columns:1fr;gap:22px;}
  @media(min-width:680px){.hood-grid{grid-template-columns:1fr 1fr;}}
  .hood-card{
    border:1px solid var(--line);border-radius:6px;overflow:hidden;background:var(--white);
    display:flex;flex-direction:column;
  }
  .hood-media{aspect-ratio:16/9;background:var(--stone-2);overflow:hidden;}
  .hood-media img{width:100%;height:100%;object-fit:cover;}
  .hood-body{padding:20px;}
  .hood-stats{display:flex;gap:18px;margin-top:14px;padding-top:14px;border-top:1px solid var(--line);}
  .hood-stats div b{display:block;font-family:'Newsreader',serif;color:var(--navy);font-size:1.15rem;}
  .hood-stats div span{font-size:.68rem;color:var(--ink-soft);font-family:'IBM Plex Mono',monospace;text-transform:uppercase;}

  /* ===== BLOG ===== */
  .blog-section{background:var(--stone-2);}
  .blog-grid{display:grid;grid-template-columns:1fr;gap:22px;}
  @media(min-width:800px){.blog-grid{grid-template-columns:repeat(3,1fr);}}
  .blog-card{background:var(--white);border:1px solid var(--line);border-radius:6px;overflow:hidden;}
  .blog-media{aspect-ratio:16/10;background:var(--stone-2);}
  .blog-media img{width:100%;height:100%;object-fit:cover;}
  .blog-body{padding:18px;}
  .blog-cat{font-family:'IBM Plex Mono',monospace;font-size:.68rem;color:var(--gold);text-transform:uppercase;letter-spacing:.08em;}
  .blog-title{font-family:'Newsreader',serif;font-size:1.15rem;color:var(--navy);margin:8px 0 6px;}
  .blog-date{font-size:.78rem;color:var(--ink-soft);}

  /* ===== FINAL CTA ===== */
  .final-cta{
    background:var(--navy);color:var(--white);text-align:center;
    background-image:radial-gradient(ellipse 70% 100% at 50% 0%, rgba(184,146,90,.14), transparent 60%);
  }
  .final-cta h2{color:var(--white);max-width:20ch;margin:0 auto 14px;}
  .final-cta p{color:rgba(246,243,236,.75);max-width:46ch;margin:0 auto 30px;}
  .final-cta .hero-ctas{justify-content:center;margin-bottom:0;}

  /* ===== FOOTER ===== */
  footer{background:#081A26;color:rgba(246,243,236,.75);padding:56px 0 26px;}
  .footer-grid{display:grid;grid-template-columns:1fr;gap:34px;margin-bottom:40px;}
  @media(min-width:800px){.footer-grid{grid-template-columns:1.4fr 1fr 1fr 1fr;}}
  .footer-brand .brand-name{color:var(--white);}
  .footer-col h4{color:var(--white);font-family:'IBM Plex Mono',monospace;font-size:.72rem;letter-spacing:.1em;text-transform:uppercase;font-weight:500;margin-bottom:14px;}
  .footer-col ul{list-style:none;margin:0;padding:0;display:flex;flex-direction:column;gap:10px;font-size:.88rem;}
  .footer-col a:hover{color:var(--white);}
  .footer-contact li{display:flex;gap:10px;align-items:flex-start;}
  .footer-contact svg{width:15px;height:15px;stroke:var(--gold-light);flex-shrink:0;margin-top:3px;}
  .social-row{display:flex;gap:10px;margin-top:6px;}
  .social-row a{
    width:36px;height:36px;border:1px solid rgba(255,255,255,.18);border-radius:50%;
    display:flex;align-items:center;justify-content:center;
  }
  .social-row a:hover{border-color:var(--gold-light);}
  .social-row svg{width:16px;height:16px;stroke:var(--stone);}
  .footer-bottom{
    border-top:1px solid rgba(255,255,255,.12);padding-top:22px;
    display:flex;flex-wrap:wrap;gap:12px;justify-content:space-between;font-size:.76rem;color:rgba(246,243,236,.5);
  }

  /* ===== MOBILE STICKY CTA BAR ===== */
  .mobile-cta-bar{
    position:fixed;bottom:0;left:0;right:0;z-index:60;
    display:flex;background:var(--navy);border-top:1px solid rgba(255,255,255,.12);
    box-shadow:0 -6px 20px rgba(0,0,0,.18);
  }
  .mobile-cta-bar a{
    flex:1;display:flex;flex-direction:column;align-items:center;gap:3px;
    padding:10px 6px 12px;color:var(--stone);font-size:.66rem;font-weight:600;
    font-family:'IBM Plex Mono',monospace;letter-spacing:.03em;
    border-right:1px solid rgba(255,255,255,.08);
  }
  .mobile-cta-bar a:last-child{border-right:none;}
  .mobile-cta-bar a.primary{background:var(--gold);color:var(--navy);}
  .mobile-cta-bar svg{width:18px;height:18px;stroke:currentColor;fill:none;}
  body{padding-bottom:64px;}
  @media(min-width:900px){
    .mobile-cta-bar{display:none;}
    body{padding-bottom:0;}
  }

  @media (prefers-reduced-motion: reduce){
    html{scroll-behavior:auto;}
    .card,.btn{transition:none;}
  }
</style>
</head>
<body>

<a href="#main" class="skip-link">Skip to main content</a>

<!-- ================= HEADER ================= -->
<header>
  <div class="header-inner">
    <a href="#top" class="brand" aria-label="Harry Jassar home">
      <span class="brand-name">Harry Jassar</span>
      <span class="brand-tag">REALTOR® · Fraser Valley</span>
    </a>
    <nav class="primary-nav" aria-label="Primary">
      <a href="#listings">Listings</a>
      <a href="#neighborhoods">Neighborhoods</a>
      <a href="#about">About</a>
      <a href="#blog">Blog</a>
      <a href="#contact">Contact</a>
    </nav>
    <div class="header-actions">
      <a class="call-chip" href="tel:+17787982611" aria-label="Call Harry Jassar">
        <svg viewBox="0 0 24 24" fill="none" stroke-width="1.8"><path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72c.127.96.362 1.903.7 2.81a2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45c.907.338 1.85.573 2.81.7A2 2 0 0 1 22 16.92z"/></svg>
        778-798-2611
      </a>
      <a href="#contact" class="btn btn-dark" style="display:none" id="headerCta">Book a Consultation</a>
      <button class="menu-btn" id="menuBtn" aria-expanded="false" aria-controls="mobileNav" aria-label="Open menu">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M3 6h18M3 12h18M3 18h18"/></svg>
      </button>
    </div>
  </div>
  <nav id="mobileNav" aria-label="Mobile">
    <a href="#listings">Listings</a>
    <a href="#neighborhoods">Neighborhoods</a>
    <a href="#about">About</a>
    <a href="#blog">Blog</a>
    <a href="#contact">Contact</a>
    <a href="tel:+17787982611">Call 778-798-2611</a>
  </nav>
</header>

<main id="main">

<!-- ================= HERO ================= -->
<section class="hero" id="top">
  <div class="hero-contours" aria-hidden="true"></div>
  <div class="hero-inner">
    <p class="hero-eyebrow">Surrey · Cloverdale · Langley · Fraser Valley</p>
    <h1>Helping Fraser Valley families find homes <em>built to last.</em></h1>
    <p class="hero-sub">Harry Jassar is a local REALTOR® who treats every purchase and sale like it's his own family's — clear numbers, straight answers, and a plan for every step from offer to keys.</p>
    <div class="hero-ctas">
      <a href="#listings" class="btn btn-primary">Browse Active Listings</a>
      <a href="#contact" class="btn btn-outline">Book a Free Consultation</a>
    </div>

    <form class="search-card" id="heroSearchForm">
      <span class="search-card-label">Find your next home</span>
      <div class="search-grid">
        <div class="field">
          <label for="heroCity">Neighborhood or city</label>
          <input type="text" id="heroCity" placeholder="e.g. Cloverdale, Surrey">
        </div>
        <div class="field">
          <label for="heroType">Property type</label>
          <select id="heroType">
            <option value="">Any type</option>
            <option>Detached House</option>
            <option>Townhouse</option>
            <option>Condo</option>
            <option>New Construction</option>
          </select>
        </div>
        <div class="field">
          <label for="heroPrice">Max price</label>
          <select id="heroPrice">
            <option value="">No max</option>
            <option value="800000">$800,000</option>
            <option value="1200000">$1,200,000</option>
            <option value="1600000">$1,600,000</option>
            <option value="2200000">$2,200,000+</option>
          </select>
        </div>
        <button type="submit" class="btn btn-primary">Search</button>
      </div>
    </form>

    <div class="hero-stats">
      <div class="stat"><b id="statListings">—</b><span>Active Listings</span></div>
      <div class="stat"><b>11 yrs</b><span>Serving the Valley</span></div>
      <div class="stat"><b>4.9★</b><span>Average Client Rating</span></div>
    </div>
  </div>
</section>

<!-- ================= LISTINGS / IDX ================= -->
<section class="listings" id="listings">
  <div class="wrap">
    <div class="section-head">
      <p class="eyebrow">Live Listings</p>
      <h2>Browse active homes across the Valley</h2>
      <p>Search connects to Harry's MLS® feed — filter by price, neighborhood, and type, and save the ones you love. <span style="font-size:.82rem;">(Demo data shown below — see build notes in the page source for connecting a real IDX/MLS feed.)</span></p>
    </div>

    <div class="filter-bar">
      <select id="fPrice" aria-label="Filter by price">
        <option value="">All prices</option>
        <option value="1000000">Under $1.0M</option>
        <option value="1500000">Under $1.5M</option>
        <option value="2000000">Under $2.0M</option>
      </select>
      <select id="fType" aria-label="Filter by property type">
        <option value="">All types</option>
        <option>Detached House</option>
        <option>Townhouse</option>
        <option>Condo</option>
      </select>
      <select id="fBeds" aria-label="Filter by bedrooms">
        <option value="">Any beds</option>
        <option value="2">2+ beds</option>
        <option value="3">3+ beds</option>
        <option value="4">4+ beds</option>
      </select>
      <select id="fSort" aria-label="Sort listings">
        <option value="new">Newest</option>
        <option value="low">Price: Low to High</option>
        <option value="high">Price: High to Low</option>
      </select>
      <span class="count" id="resultCount"></span>
    </div>

    <div class="listing-grid" id="listingGrid"></div>

    <div class="listing-cta">
      <a href="#contact" class="btn btn-ghost">See More Listings — Ask Harry</a>
    </div>
  </div>
</section>

<hr class="divider">

<!-- ================= LEAD CAPTURE ================= -->
<section class="lead-section" id="valuation">
  <div class="wrap lead-grid">
    <div class="lead-copy">
      <p class="eyebrow" style="color:var(--gold-light)">Thinking of Selling</p>
      <h2>What's your home worth in today's market?</h2>
      <p>Get a free, no-obligation estimate based on recent Fraser Valley sales — plus a short call to walk through pricing strategy if you're ready to list.</p>
      <ul class="lead-points">
        <li><svg viewBox="0 0 24 24" fill="none" stroke-width="1.8"><path d="M20 6L9 17l-5-5"/></svg> Estimate based on live comparable sales</li>
        <li><svg viewBox="0 0 24 24" fill="none" stroke-width="1.8"><path d="M20 6L9 17l-5-5"/></svg> No obligation, no pressure — ever</li>
        <li><svg viewBox="0 0 24 24" fill="none" stroke-width="1.8"><path d="M20 6L9 17l-5-5"/></svg> Direct follow-up from Harry within 24 hours</li>
      </ul>
    </div>

    <div class="valuation-card">
      <h3>Request a Home Valuation</h3>
      <p class="sub">Enter your address — Harry will follow up personally.</p>
      <form class="form-grid" id="valuationForm">
        <div class="field">
          <label for="valAddress">Property address</label>
          <input type="text" id="valAddress" required placeholder="123 Example Street, Surrey, BC">
        </div>
        <div class="field">
          <label for="valName">Full name</label>
          <input type="text" id="valName" required placeholder="Jane Smith">
        </div>
        <div class="field">
          <label for="valContact">Email or phone</label>
          <input type="text" id="valContact" required placeholder="jane@email.com">
        </div>
        <button type="submit" class="btn btn-primary btn-block">Get My Free Estimate</button>
        <p class="form-note">By submitting, you agree to be contacted by Harry Jassar regarding your inquiry. Your information is never sold or shared.</p>
      </form>
      <div id="valuationResult" role="status"></div>
    </div>
  </div>
</section>

<!-- ================= SOCIAL PROOF ================= -->
<section id="testimonials">
  <div class="wrap">
    <div class="section-head">
      <p class="eyebrow">Client Stories</p>
      <h2>What buyers &amp; sellers say</h2>
    </div>
    <div class="testimonial-strip">
      <div class="t-card">
        <div class="stars">★★★★★</div>
        <p class="t-quote">"Harry walked us through every offer and never once made us feel rushed. We closed under budget in a neighborhood we thought was out of reach."</p>
        <p class="t-name">Preet &amp; Simran D.</p>
        <p class="t-loc">Buyers · Cloverdale, BC</p>
      </div>
      <div class="t-card">
        <div class="stars">★★★★★</div>
        <p class="t-quote">"Sold our townhouse in nine days over asking. Harry's pricing strategy and staging advice made all the difference."</p>
        <p class="t-name">Michael T.</p>
        <p class="t-loc">Seller · Fleetwood, Surrey</p>
      </div>
      <div class="t-card">
        <div class="stars">★★★★★</div>
        <p class="t-quote">"As first-time buyers we had a hundred questions. Harry answered every one, patiently, and found us a home that actually fit our budget."</p>
        <p class="t-name">Amrit K.</p>
        <p class="t-loc">Buyer · Langley, BC</p>
      </div>
    </div>
  </div>
</section>

<hr class="divider">

<!-- ================= AGENT BIO ================= -->
<section class="bio-section" id="about">
  <div class="wrap bio-grid">
    <div class="bio-photo-wrap">
      <img src="https://ugc.production.linktr.ee/UWbVpcUS1WPyQRfEL5Dk_Q2EQY5n0qWD8PcuU" alt="Portrait of Harry Jassar, REALTOR®">
      <span class="bio-badge">REALTOR® · Fraser Valley Real Estate Board</span>
    </div>
    <div class="bio-copy">
      <p class="eyebrow">About Harry</p>
      <h2>Local roots. Straight answers. No pressure.</h2>
      <p>Harry Jassar was raised in the Fraser Valley and has spent his career helping neighbours — first-time buyers, growing families, and downsizing sellers — make one of the biggest decisions of their lives with confidence. He believes real estate should be explained plainly, priced honestly, and negotiated hard on your behalf.</p>
      <p>Outside the office, Harry's usually at a local community event or coaching youth sports — ask him about it when you meet.</p>
      <div class="cred-row">
        <span class="cred-pill">Licensed REALTOR®</span>
        <span class="cred-pill">Fraser Valley Real Estate Board</span>
        <span class="cred-pill">Buyer &amp; Seller Representation</span>
        <span class="cred-pill">Multilingual: English · Punjabi</span>
      </div>
      <a href="#contact" class="btn btn-dark">Meet Harry — Book a Call</a>
    </div>
  </div>
</section>

<!-- ================= NEIGHBORHOODS ================= -->
<section id="neighborhoods">
  <div class="wrap">
    <div class="section-head">
      <p class="eyebrow">Local Expertise</p>
      <h2>Fraser Valley neighborhood guides</h2>
      <p>Every area has its own rhythm — schools, commutes, and price trends. Here's Harry's local read on a few of his most active markets.</p>
    </div>
    <div class="hood-grid" id="hoodGrid"></div>
  </div>
</section>

<hr class="divider">

<!-- ================= BLOG ================= -->
<section class="blog-section" id="blog">
  <div class="wrap">
    <div class="section-head">
      <p class="eyebrow">From The Blog</p>
      <h2>Market reports &amp; buying/selling tips</h2>
    </div>
    <div class="blog-grid" id="blogGrid"></div>
  </div>
</section>

<!-- ================= FINAL CTA ================= -->
<section class="final-cta">
  <div class="wrap">
    <h2>Ready to talk about your next move?</h2>
    <p>Whether you're buying your first home or listing the one you've outgrown, a 15-minute call is the easiest place to start.</p>
    <div class="hero-ctas">
      <a href="tel:+17787982611" class="btn btn-primary">Call 778-798-2611</a>
      <a href="#contact" class="btn btn-outline">Schedule a Tour</a>
    </div>
  </div>
</section>

</main>

<!-- ================= CONTACT / FOOTER ================= -->
<footer id="contact">
  <div class="wrap">
    <div class="footer-grid">
      <div class="footer-col footer-brand">
        <span class="brand-name" style="font-size:1.3rem;">Harry Jassar</span>
        <p style="margin:10px 0 16px;font-size:.9rem;color:rgba(246,243,236,.65);max-width:32ch;">REALTOR® helping buyers and sellers across Surrey and the Fraser Valley, BC.</p>
        <div class="social-row">
          <a href="https://www.instagram.com/harry.jassar_/" aria-label="Instagram" target="_blank" rel="noopener">
            <svg viewBox="0 0 24 24" fill="none" stroke-width="1.6"><rect x="2" y="2" width="20" height="20" rx="5"/><circle cx="12" cy="12" r="4"/><circle cx="17.5" cy="6.5" r="1"/></svg>
          </a>
          <a href="http://www.tiktok.com/@harry.jassar_" aria-label="TikTok" target="_blank" rel="noopener">
            <svg viewBox="0 0 24 24" fill="none" stroke-width="1.6"><path d="M9 12a4 4 0 1 0 4 4V4a5 5 0 0 0 5 5"/></svg>
          </a>
          <a href="https://www.facebook.com/harkirat.singh.7771" aria-label="Facebook" target="_blank" rel="noopener">
            <svg viewBox="0 0 24 24" fill="none" stroke-width="1.6"><path d="M18 2h-3a5 5 0 0 0-5 5v3H7v4h3v8h4v-8h3l1-4h-4V7a1 1 0 0 1 1-1h3z"/></svg>
          </a>
        </div>
      </div>
      <div class="footer-col">
        <h4>Explore</h4>
        <ul>
          <li><a href="#listings">Active Listings</a></li>
          <li><a href="#neighborhoods">Neighborhoods</a></li>
          <li><a href="#about">About Harry</a></li>
          <li><a href="#blog">Blog</a></li>
        </ul>
      </div>
      <div class="footer-col">
        <h4>Get Started</h4>
        <ul>
          <li><a href="#valuation">Free Home Valuation</a></li>
          <li><a href="#" id="footerConsultLink">Book a Consultation</a></li>
          <li><a href="tel:+17787982611">Schedule a Tour</a></li>
        </ul>
      </div>
      <div class="footer-col">
        <h4>Contact</h4>
        <ul class="footer-contact">
          <li>
            <svg viewBox="0 0 24 24" fill="none" stroke-width="1.8"><path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72c.127.96.362 1.903.7 2.81a2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45c.907.338 1.85.573 2.81.7A2 2 0 0 1 22 16.92z"/></svg>
            <a href="tel:+17787982611">778-798-2611</a>
          </li>
          <li>
            <svg viewBox="0 0 24 24" fill="none" stroke-width="1.8"><path d="M4 4h16v16H4z"/><path d="m4 6 8 7 8-7"/></svg>
            <a href="#" id="footerEmailLink">Email Harry</a>
          </li>
          <li>
            <svg viewBox="0 0 24 24" fill="none" stroke-width="1.8"><path d="M21 10c0 6-9 12-9 12s-9-6-9-12a9 9 0 0 1 18 0z"/><circle cx="12" cy="10" r="3"/></svg>
            <span>Serving Surrey &amp; the Fraser Valley, BC</span>
          </li>
        </ul>
      </div>
    </div>
    <div class="footer-bottom">
      <span>© <span id="year"></span> Harry Jassar, REALTOR®. All rights reserved.</span>
      <span>This site is designed to be WCAG-friendly and works with screen readers.</span>
      <span>Not intended to solicit properties already listed. Independently owned and operated.</span>
    </div>
  </div>
</footer>

<!-- ================= MOBILE STICKY CTA ================= -->
<nav class="mobile-cta-bar" aria-label="Quick actions">
  <a href="tel:+17787982611">
    <svg viewBox="0 0 24 24"><path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72c.127.96.362 1.903.7 2.81a2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45c.907.338 1.85.573 2.81.7A2 2 0 0 1 22 16.92z"/></svg>
    Call
  </a>
  <a href="sms:+17787982611">
    <svg viewBox="0 0 24 24"><path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"/></svg>
    Text
  </a>
  <a href="#listings">
    <svg viewBox="0 0 24 24"><circle cx="11" cy="11" r="7"/><path d="m21 21-4.3-4.3"/></svg>
    Search
  </a>
  <a href="#contact" class="primary">
    <svg viewBox="0 0 24 24"><rect x="3" y="4" width="18" height="18" rx="2"/><path d="M16 2v4M8 2v4M3 10h18"/></svg>
    Book
  </a>
</nav>

<script>
document.getElementById('year').textContent = new Date().getFullYear();

/* mobile nav toggle */
const menuBtn = document.getElementById('menuBtn');
const mobileNav = document.getElementById('mobileNav');
menuBtn.addEventListener('click', () => {
  const open = mobileNav.classList.toggle('open');
  menuBtn.setAttribute('aria-expanded', open);
});
mobileNav.querySelectorAll('a').forEach(a => a.addEventListener('click', () => {
  mobileNav.classList.remove('open');
  menuBtn.setAttribute('aria-expanded', false);
}));

/* -------- placeholder MLS-style listing data --------
   Replace this array with a fetch() to your IDX/MLS provider's API. */
const LISTINGS = [
  {id:'F2688401', price:1128000, addr:'14522 62A Avenue, Surrey', type:'Detached House', beds:4, baths:3, sqft:2340, status:'active', img:'https://picsum.photos/seed/harry1/800/600'},
  {id:'F2688522', price:689000, addr:'308 - 19940 Fraser Hwy, Langley', type:'Condo', beds:2, baths:2, sqft:920, status:'active', img:'https://picsum.photos/seed/harry2/800/600'},
  {id:'F2688733', price:949900, addr:'22 - 7333 Heather St, Cloverdale', type:'Townhouse', beds:3, baths:3, sqft:1540, status:'active', img:'https://picsum.photos/seed/harry3/800/600'},
  {id:'F2688801', price:1675000, addr:'9016 161A Street, Fleetwood', type:'Detached House', beds:5, baths:4, sqft:3120, status:'active', img:'https://picsum.photos/seed/harry4/800/600'},
  {id:'F2688902', price:1249000, addr:'6 - 5900 Ferry Rd, Ladner', type:'Townhouse', beds:3, baths:2, sqft:1680, status:'new', img:'https://picsum.photos/seed/harry5/800/600'},
  {id:'F2689010', price:759000, addr:'112 - 13733 107A Ave, Whalley', type:'Condo', beds:2, baths:1, sqft:780, status:'active', img:'https://picsum.photos/seed/harry6/800/600'},
  {id:'F2687190', price:1385000, addr:'17845 60 Ave, Cloverdale', type:'Detached House', beds:4, baths:3, sqft:2610, status:'sold', img:'https://picsum.photos/seed/harry7/800/600'},
  {id:'F2686044', price:865000, addr:'44 - 8888 216 St, Walnut Grove', type:'Townhouse', beds:3, baths:2, sqft:1420, status:'sold', img:'https://picsum.photos/seed/harry8/800/600'},
  {id:'F2689155', price:2185000, addr:'3311 148 St, South Surrey', type:'Detached House', beds:5, baths:5, sqft:3980, status:'new', img:'https://picsum.photos/seed/harry9/800/600'},
];

const favorites = new Set(JSON.parse(localStorage.getItem('hj_favorites') || '[]'));

function currency(n){
  return '$' + n.toLocaleString('en-CA');
}

function renderListings(){
  const price = document.getElementById('fPrice').value;
  const type = document.getElementById('fType').value;
  const beds = document.getElementById('fBeds').value;
  const sort = document.getElementById('fSort').value;

  let items = LISTINGS.filter(l => {
    if(price && l.price > Number(price)) return false;
    if(type && l.type !== type) return false;
    if(beds && l.beds < Number(beds)) return false;
    return true;
  });

  if(sort === 'low') items.sort((a,b)=>a.price-b.price);
  else if(sort === 'high') items.sort((a,b)=>b.price-a.price);
  else items.sort((a,b)=> (b.status==='new') - (a.status==='new'));

  document.getElementById('resultCount').textContent = items.length + ' homes';
  document.getElementById('statListings').textContent = LISTINGS.filter(l=>l.status!=='sold').length;

  const grid = document.getElementById('listingGrid');
  grid.innerHTML = items.map(l => `
    <article class="card">
      <div class="card-media">
        <img src="${l.img}" alt="Exterior photo of home at ${l.addr}" loading="lazy">
        <span class="card-tag ${l.status==='sold'?'sold':''}">${l.status==='sold' ? 'Sold' : l.status==='new' ? 'New' : 'Active'}</span>
        <button class="fav-btn ${favorites.has(l.id)?'active':''}" data-id="${l.id}" aria-label="Save listing ${l.id} to favorites" aria-pressed="${favorites.has(l.id)}">
          <svg viewBox="0 0 24 24"><path d="M20.8 4.6a5.5 5.5 0 0 0-7.8 0L12 5.6l-1-1a5.5 5.5 0 0 0-7.8 7.8l1 1L12 21l7.8-7.8 1-1a5.5 5.5 0 0 0 0-7.6z"/></svg>
        </button>
      </div>
      <div class="card-body">
        <p class="card-price mono">${currency(l.price)}</p>
        <p class="card-addr">${l.addr}</p>
        <div class="card-meta">
          <span>${l.beds} bd</span><span>${l.baths} ba</span><span>${l.sqft.toLocaleString()} sqft</span><span>MLS® ${l.id}</span>
        </div>
      </div>
    </article>
  `).join('');

  grid.querySelectorAll('.fav-btn').forEach(btn => {
    btn.addEventListener('click', () => {
      const id = btn.dataset.id;
      if(favorites.has(id)){ favorites.delete(id); btn.classList.remove('active'); btn.setAttribute('aria-pressed','false'); }
      else { favorites.add(id); btn.classList.add('active'); btn.setAttribute('aria-pressed','true'); }
      localStorage.setItem('hj_favorites', JSON.stringify([...favorites]));
    });
  });
}
['fPrice','fType','fBeds','fSort'].forEach(id => document.getElementById(id).addEventListener('change', renderListings));
renderListings();

document.getElementById('heroSearchForm').addEventListener('submit', e => {
  e.preventDefault();
  document.getElementById('listings').scrollIntoView({behavior:'smooth'});
  const t = document.getElementById('heroType').value;
  const p = document.getElementById('heroPrice').value;
  if(t) document.getElementById('fType').value = t;
  if(p) document.getElementById('fPrice').value = p;
  renderListings();
});

/* valuation form */
document.getElementById('valuationForm').addEventListener('submit', e => {
  e.preventDefault();
  const box = document.getElementById('valuationResult');
  box.classList.add('show');
  box.textContent = "Thanks — Harry will text or email your estimate within one business day. This demo doesn't send real data anywhere yet; connect this form to your CRM before launch.";
});

/* neighborhood guides */
const HOODS = [
  {name:'Cloverdale', img:'https://picsum.photos/seed/hjhood1/700/420', blurb:'Small-town feel with fast-growing new construction. Popular with young families for its schools and the Cloverdale Rodeo Fairgrounds.', avg:'$1.05M', dom:'14'},
  {name:'Fleetwood, Surrey', img:'https://picsum.photos/seed/hjhood2/700/420', blurb:'A mix of established detached homes and new SkyTrain-adjacent development along Fraser Hwy. Strong long-term appreciation.', avg:'$1.32M', dom:'11'},
  {name:'Walnut Grove, Langley', img:'https://picsum.photos/seed/hjhood3/700/420', blurb:'Family-oriented with top-rated elementary schools and easy access to the Fraser Hwy commuter corridor.', avg:'$980K', dom:'16'},
  {name:'South Surrey', img:'https://picsum.photos/seed/hjhood4/700/420', blurb:'Premium detached inventory near the ocean and White Rock. A steady favourite for move-up buyers.', avg:'$1.98M', dom:'22'},
];
document.getElementById('hoodGrid').innerHTML = HOODS.map(h => `
  <article class="hood-card">
    <div class="hood-media"><img src="${h.img}" alt="${h.name} neighborhood streetscape" loading="lazy"></div>
    <div class="hood-body">
      <h3 style="font-size:1.2rem;">${h.name}</h3>
      <p style="font-size:.92rem;color:var(--ink-soft);">${h.blurb}</p>
      <div class="hood-stats">
        <div><b>${h.avg}</b><span>Avg. Sale Price</span></div>
        <div><b>${h.dom} days</b><span>Avg. Days on Market</span></div>
      </div>
    </div>
  </article>
`).join('');

/* blog teasers */
const POSTS = [
  {cat:'Market Report', title:'Fraser Valley Market Snapshot — Q3 2026', date:'Aug 3, 2026', img:'https://picsum.photos/seed/hjblog1/700/440'},
  {cat:'Buying Tips', title:'5 Questions to Ask Before Waiving a Subject-to-Financing Clause', date:'Jul 21, 2026', img:'https://picsum.photos/seed/hjblog2/700/440'},
  {cat:'Selling Tips', title:'What Actually Adds Value Before You List (and What Doesn\\'t)', date:'Jul 6, 2026', img:'https://picsum.photos/seed/hjblog3/700/440'},
];
document.getElementById('blogGrid').innerHTML = POSTS.map(p => `
  <article class="blog-card">
    <div class="blog-media"><img src="${p.img}" alt="" loading="lazy"></div>
    <div class="blog-body">
      <span class="blog-cat">${p.cat}</span>
      <h3 class="blog-title">${p.title}</h3>
      <span class="blog-date mono">${p.date}</span>
    </div>
  </article>
`).join('');

/* email obfuscation-lite for footer link (avoid plain-text scraping) */
const emailLink = document.getElementById('footerEmailLink');
const user = 'hello', domain = 'harryjassarrealty.com';
emailLink.href = 'mailto:' + user + '@' + domain;

document.getElementById('footerConsultLink').addEventListener('click', e => {
  e.preventDefault();
  window.location.href = 'mailto:' + user + '@' + domain + '?subject=Consultation%20Request';
});
</script>

</body>
</html>
