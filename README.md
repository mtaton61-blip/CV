<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Maxime Taton — Marketing Manager</title>
<meta name="description" content="Maxime Taton — Marketing strategist. From Burgundy to Paris, from Paris to Dubai." />

<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,500;0,600;0,700;1,300;1,400&family=Inter:wght@300;400;500;600&family=Playfair+Display:ital,wght@0,400;0,500;0,600;0,700;1,400&display=swap" rel="stylesheet">

<style>
  :root{
    --burgundy-deep:#3d0a0f;
    --burgundy:#5c1a20;
    --burgundy-wine:#722f37;
    --burgundy-soft:#8a3a42;
    --gold:#c9a96e;
    --gold-light:#e5c88e;
    --gold-muted:#a38653;
    --ivory:#f5ede1;
    --ivory-warm:#ede3d3;
    --noir:#0d0606;
    --noir-velours:#1a1012;
    --stroke:rgba(201,169,110,.25);
    --stroke-strong:rgba(201,169,110,.55);
  }
  *{margin:0;padding:0;box-sizing:border-box}
  html{scroll-behavior:smooth}
  body{font-family:'Inter', sans-serif;background:var(--noir);color:var(--ivory);overflow-x:hidden;line-height:1.6;font-weight:300}
  ::selection{background:var(--burgundy);color:var(--gold-light)}
  .mono-label{font-family:'Inter', sans-serif;text-transform:uppercase;letter-spacing:.32em;font-size:.72rem;font-weight:500;color:var(--gold)}
  .grain{position:fixed;inset:0;pointer-events:none;z-index:100;opacity:.06;mix-blend-mode:overlay;background-image:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='200' height='200'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='.9' numOctaves='2'/%3E%3C/filter%3E%3Crect width='200' height='200' filter='url(%23n)' opacity='.8'/%3E%3C/svg%3E")}
  nav{position:fixed;top:0;left:0;right:0;z-index:50;padding:1.8rem 3.5rem;display:flex;justify-content:space-between;align-items:center;transition:all .6s cubic-bezier(.4,0,.2,1);backdrop-filter:blur(0px)}
  nav.scrolled{background:rgba(13,6,6,.82);backdrop-filter:blur(16px);padding:1.1rem 3.5rem;border-bottom:1px solid var(--stroke)}
  .logo{font-family:'Playfair Display', serif;font-size:1.35rem;font-weight:500;letter-spacing:.15em;color:var(--ivory)}
  .logo span{color:var(--gold)}
  .nav-links{display:flex;gap:2.8rem;list-style:none}
  .nav-links a{color:var(--ivory);text-decoration:none;font-size:.78rem;letter-spacing:.25em;text-transform:uppercase;font-weight:400;position:relative;transition:color .3s}
  .nav-links a:hover{color:var(--gold)}
  .nav-links a::after{content:'';position:absolute;bottom:-6px;left:0;right:0;height:1px;background:var(--gold);transform:scaleX(0);transform-origin:right;transition:transform .4s cubic-bezier(.4,0,.2,1)}
  .nav-links a:hover::after{transform:scaleX(1);transform-origin:left}
  .hero{position:relative;height:100vh;min-height:720px;display:flex;align-items:center;justify-content:center;overflow:hidden}
  .hero-video{position:absolute;inset:0;width:100%;height:100%;object-fit:cover;z-index:0;filter:brightness(.35) contrast(1.05) saturate(.85)}
  .hero-overlay{position:absolute;inset:0;z-index:1;background:radial-gradient(ellipse at center, transparent 0%, rgba(13,6,6,.55) 70%, var(--noir) 100%),linear-gradient(180deg, rgba(61,10,15,.25) 0%, transparent 40%, rgba(13,6,6,.75) 100%)}
  .hero-content{position:relative;z-index:2;text-align:center;padding:0 2rem;max-width:1100px}
  .hero-kicker{display:inline-flex;align-items:center;gap:1rem;margin-bottom:2.5rem;opacity:0;animation:fadeUp 1.2s .3s forwards}
  .hero-kicker .line{width:60px;height:1px;background:var(--gold)}
  .hero-kicker span{font-size:.68rem;letter-spacing:.45em;text-transform:uppercase;color:var(--gold);font-weight:500}
  .hero h1{font-family:'Playfair Display', serif;font-weight:400;font-size:clamp(2.8rem, 7vw, 6.5rem);line-height:1.05;letter-spacing:-.01em;color:var(--ivory);margin-bottom:2rem;opacity:0;animation:fadeUp 1.4s .6s forwards}
  .hero h1 em{font-family:'Cormorant Garamond', serif;font-style:italic;color:var(--gold-light);font-weight:300}
  .hero-quote{font-family:'Cormorant Garamond', serif;font-size:clamp(1.15rem, 1.8vw, 1.55rem);font-weight:300;font-style:italic;color:var(--ivory-warm);max-width:780px;margin:0 auto;line-height:1.5;opacity:0;animation:fadeUp 1.4s .9s forwards}
  .hero-quote::before,.hero-quote::after{content:'—';color:var(--gold);margin:0 1rem;font-style:normal}
  .hero-scroll{position:absolute;bottom:3rem;left:50%;transform:translateX(-50%);z-index:2;display:flex;flex-direction:column;align-items:center;gap:1rem;opacity:0;animation:fadeIn 1s 2s forwards}
  .hero-scroll .mono-label{font-size:.62rem;letter-spacing:.4em}
  .scroll-line{width:1px;height:50px;background:linear-gradient(180deg, var(--gold), transparent);position:relative;overflow:hidden}
  .scroll-line::after{content:'';position:absolute;top:0;left:0;right:0;height:15px;background:var(--gold);animation:scrollDown 2.2s infinite}
  @keyframes fadeUp{from{opacity:0;transform:translateY(30px)}to{opacity:1;transform:translateY(0)}}
  @keyframes fadeIn{from{opacity:0}to{opacity:1}}
  @keyframes scrollDown{0%{top:-15px}100%{top:50px}}
  section{position:relative;padding:9rem 3.5rem}
  .container{max-width:1280px;margin:0 auto}
  .section-header{text-align:center;margin-bottom:6rem}
  .section-header .mono-label{display:block;margin-bottom:1.5rem}
  .section-header h2{font-family:'Playfair Display', serif;font-weight:400;font-size:clamp(2.2rem, 4.5vw, 3.8rem);color:var(--ivory);line-height:1.15;letter-spacing:-.005em}
  .section-header h2 em{font-family:'Cormorant Garamond', serif;font-style:italic;color:var(--gold-light);font-weight:300;position:relative;display:inline-block}
  .section-header h2 em::after{
    content:'';position:absolute;top:0;left:-100%;width:100%;height:100%;
    background:linear-gradient(90deg, transparent 0%, rgba(229,200,142,.3) 50%, transparent 100%);
    animation:shimmer 4s infinite;
    animation-delay:2s;
    pointer-events:none;
  }
  @keyframes shimmer{
    0%{left:-100%}
    40%,100%{left:200%}
  }
  .section-header .divider{width:40px;height:1px;background:var(--gold);margin:2rem auto 0}
  .about{background:linear-gradient(180deg, var(--noir) 0%, var(--noir-velours) 100%);position:relative;overflow:hidden}
  .about::before{content:'';position:absolute;top:0;left:0;right:0;height:1px;background:linear-gradient(90deg, transparent, var(--stroke-strong), transparent);z-index:3}

  /* Video background - About */
  .section-video{
    position:absolute;inset:0;width:100%;height:100%;
    object-fit:cover;z-index:0;
    filter:brightness(.22) contrast(1.1) saturate(.75) hue-rotate(-8deg);
    opacity:.55;
    background:
      radial-gradient(ellipse at 30% 40%, rgba(92,26,32,.5) 0%, transparent 50%),
      radial-gradient(ellipse at 70% 60%, rgba(61,10,15,.6) 0%, transparent 55%),
      var(--noir-velours);
  }
  .about .section-video-overlay{
    position:absolute;inset:0;z-index:1;
    background:
      radial-gradient(ellipse at center, transparent 0%, rgba(26,16,18,.7) 60%, var(--noir-velours) 100%),
      linear-gradient(180deg, var(--noir) 0%, transparent 15%, transparent 85%, var(--noir-velours) 100%);
  }
  .about .container{position:relative;z-index:2}

  /* Ornamental gold corners (luxury detail) */
  .ornament-corner{
    position:absolute;width:80px;height:80px;
    pointer-events:none;z-index:3;opacity:.4;
  }
  .ornament-corner.tl{top:40px;left:40px;border-top:1px solid var(--gold);border-left:1px solid var(--gold)}
  .ornament-corner.tr{top:40px;right:40px;border-top:1px solid var(--gold);border-right:1px solid var(--gold)}
  .ornament-corner.bl{bottom:40px;left:40px;border-bottom:1px solid var(--gold);border-left:1px solid var(--gold)}
  .ornament-corner.br{bottom:40px;right:40px;border-bottom:1px solid var(--gold);border-right:1px solid var(--gold)}
  @media (max-width:900px){.ornament-corner{width:40px;height:40px}
    .ornament-corner.tl,.ornament-corner.tr{top:20px}
    .ornament-corner.bl,.ornament-corner.br{bottom:20px}
    .ornament-corner.tl,.ornament-corner.bl{left:20px}
    .ornament-corner.tr,.ornament-corner.br{right:20px}}
  .about-intro{font-family:'Cormorant Garamond', serif;font-size:clamp(1.4rem, 2.2vw, 1.9rem);font-weight:300;line-height:1.7;color:var(--ivory-warm);max-width:900px;margin:0 auto 6rem;text-align:center}
  .about-intro em{color:var(--gold-light);font-style:italic}
  .timeline{position:relative;max-width:1000px;margin:0 auto}
  .timeline::before{content:'';position:absolute;top:40px;bottom:40px;left:50%;transform:translateX(-50%);width:1px;background:linear-gradient(180deg, transparent, var(--gold) 10%, var(--gold) 90%, transparent)}
  .chapter{position:relative;margin-bottom:7rem;display:grid;grid-template-columns:1fr auto 1fr;gap:3rem;align-items:center}
  .chapter:last-child{margin-bottom:0}
  .chapter-marker{width:16px;height:16px;border-radius:50%;background:var(--burgundy);border:2px solid var(--gold);box-shadow:0 0 0 6px var(--noir-velours), 0 0 20px rgba(201,169,110,.4);position:relative;z-index:2}
  .chapter-content{padding:2rem 0}
  .chapter-content.left{text-align:right}
  .chapter-content .place{font-family:'Playfair Display', serif;font-size:1.7rem;color:var(--gold);margin-bottom:.4rem;font-weight:500;letter-spacing:.02em}
  .chapter-content .years{font-size:.72rem;letter-spacing:.4em;text-transform:uppercase;color:var(--burgundy-soft);margin-bottom:1.5rem;font-weight:500}
  .chapter-content h3{font-family:'Playfair Display', serif;font-size:1.5rem;font-weight:500;color:var(--ivory);margin-bottom:1rem;line-height:1.3}
  .chapter-content p{font-family:'Cormorant Garamond', serif;font-size:1.15rem;line-height:1.65;color:var(--ivory-warm);font-weight:400}
  .chapter-side-empty{opacity:0}
  .experiences{background:var(--noir-velours);position:relative}
  .experiences::before{content:'';position:absolute;top:0;left:0;right:0;height:1px;background:linear-gradient(90deg, transparent, var(--stroke-strong), transparent)}
  .exp-item{display:grid;grid-template-columns:1fr 3fr;gap:5rem;padding:4.5rem 0;border-bottom:1px solid var(--stroke);transition:all .5s}
  .exp-item:last-child{border-bottom:none}
  .exp-item:hover{background:rgba(92,26,32,.05)}
  .exp-item:hover .exp-number{color:var(--gold-light);transform:translateX(8px)}
  .exp-left{position:sticky;top:120px;align-self:flex-start}
  .exp-number{font-family:'Cormorant Garamond', serif;font-style:italic;font-size:1rem;color:var(--gold);margin-bottom:1.2rem;letter-spacing:.15em;transition:all .4s}
  .exp-date{font-size:.72rem;letter-spacing:.3em;text-transform:uppercase;color:var(--burgundy-soft);font-weight:500;margin-bottom:1rem}
  .exp-company{font-family:'Playfair Display', serif;font-size:1.3rem;color:var(--gold-light);font-weight:500;letter-spacing:.02em}
  .exp-right h3{font-family:'Playfair Display', serif;font-size:clamp(1.6rem, 2.8vw, 2.3rem);font-weight:500;color:var(--ivory);margin-bottom:.5rem;line-height:1.2;letter-spacing:-.01em}
  .exp-right .tagline{font-family:'Cormorant Garamond', serif;font-style:italic;font-size:1.25rem;color:var(--gold);margin-bottom:2.5rem;font-weight:400}
  .exp-achievements{list-style:none}
  .exp-achievements li{padding:1.2rem 0 1.2rem 2.5rem;position:relative;border-bottom:1px solid rgba(201,169,110,.08);font-size:.95rem;line-height:1.7;color:var(--ivory-warm);font-weight:300}
  .exp-achievements li:last-child{border-bottom:none}
  .exp-achievements li::before{content:'';position:absolute;left:0;top:1.55rem;width:18px;height:1px;background:var(--gold)}
  .exp-achievements li strong{display:block;color:var(--gold-light);font-family:'Playfair Display', serif;font-weight:500;font-size:1rem;margin-bottom:.4rem;letter-spacing:.01em}
  .skills{background:linear-gradient(180deg, var(--noir-velours) 0%, var(--noir) 100%)}
  .skills-grid{display:grid;grid-template-columns:repeat(2, 1fr);gap:4rem;max-width:1100px;margin:0 auto}
  .skill-column{padding:3rem;background:linear-gradient(145deg, rgba(92,26,32,.15), rgba(26,16,18,.3));border:1px solid var(--stroke);position:relative;transition:all .5s}
  .skill-column:hover{border-color:var(--stroke-strong);transform:translateY(-4px);box-shadow:0 30px 60px -20px rgba(0,0,0,.5)}
  .skill-column::before{content:'';position:absolute;top:0;left:0;width:30px;height:1px;background:var(--gold)}
  .skill-column::after{content:'';position:absolute;top:0;left:0;width:1px;height:30px;background:var(--gold)}
  .skill-column h3{font-family:'Playfair Display', serif;font-size:1.6rem;color:var(--ivory);font-weight:500;margin-bottom:.5rem}
  .skill-column .sub{font-family:'Cormorant Garamond', serif;font-style:italic;color:var(--gold);margin-bottom:2.5rem;font-size:1.05rem}
  .skill-list{list-style:none}
  .skill-list li{padding:.95rem 0;border-bottom:1px solid rgba(201,169,110,.1);font-size:.92rem;color:var(--ivory-warm);letter-spacing:.02em;font-weight:300;display:flex;align-items:center;gap:1rem}
  .skill-list li:last-child{border-bottom:none}
  .skill-list li::before{content:'';width:4px;height:4px;background:var(--gold);border-radius:50%;flex-shrink:0}
  .languages-row{display:flex;justify-content:center;gap:3rem;margin-top:5rem;flex-wrap:wrap}
  .lang-pill{padding:1.5rem 2.5rem;border:1px solid var(--stroke);text-align:center;min-width:180px;transition:all .4s}
  .lang-pill:hover{border-color:var(--gold);background:rgba(92,26,32,.15)}
  .lang-pill .lang-name{font-family:'Playfair Display', serif;font-size:1.2rem;color:var(--gold-light);margin-bottom:.4rem;font-weight:500}
  .lang-pill .lang-level{font-size:.72rem;letter-spacing:.3em;text-transform:uppercase;color:var(--ivory-warm);font-weight:300}
  .education{background:var(--noir);position:relative}
  .education::before{content:'';position:absolute;top:0;left:0;right:0;height:1px;background:linear-gradient(90deg, transparent, var(--stroke-strong), transparent)}
  .edu-grid{display:grid;grid-template-columns:repeat(2, 1fr);gap:3rem;max-width:1100px;margin:0 auto}
  .edu-card{padding:3rem 2.5rem;border-top:1px solid var(--gold);position:relative;background:linear-gradient(180deg, rgba(92,26,32,.08), transparent);transition:all .5s}
  .edu-card:hover{background:linear-gradient(180deg, rgba(92,26,32,.15), transparent);transform:translateY(-4px)}
  .edu-card .edu-date{font-size:.72rem;letter-spacing:.35em;text-transform:uppercase;color:var(--gold);margin-bottom:1rem;font-weight:500}
  .edu-card h3{font-family:'Playfair Display', serif;font-size:1.35rem;color:var(--ivory);font-weight:500;margin-bottom:.8rem;line-height:1.3}
  .edu-card .edu-school{font-family:'Cormorant Garamond', serif;font-style:italic;font-size:1.15rem;color:var(--gold-light);margin-bottom:1rem}
  .edu-card .edu-detail{font-size:.88rem;color:var(--ivory-warm);font-weight:300;line-height:1.6}

  /* Portfolio link inside MSc edu-card */
  .edu-card.featured{
    position:relative;
    background:linear-gradient(180deg, rgba(92,26,32,.2), rgba(92,26,32,.04));
  }
  .edu-card.featured::after{
    content:'';position:absolute;top:0;right:0;
    width:1px;height:30px;background:var(--gold);
  }
  .portfolio-badge{
    display:inline-block;margin-bottom:1rem;
    padding:.35rem .9rem;
    background:var(--gold);color:var(--noir);
    font-size:.58rem;letter-spacing:.35em;text-transform:uppercase;
    font-weight:600;
  }
  .portfolio-link{
    display:inline-flex;align-items:center;gap:.7rem;
    margin-top:1.5rem;padding:.9rem 1.5rem;
    border:1px solid var(--gold);
    color:var(--gold-light);text-decoration:none;
    font-size:.68rem;letter-spacing:.3em;text-transform:uppercase;
    font-weight:500;
    transition:all .4s cubic-bezier(.4,0,.2,1);
    position:relative;overflow:hidden;
  }
  .portfolio-link::before{
    content:'';position:absolute;inset:0;
    background:var(--gold);
    transform:translateX(-101%);
    transition:transform .4s cubic-bezier(.4,0,.2,1);
    z-index:-1;
  }
  .portfolio-link:hover{color:var(--noir)}
  .portfolio-link:hover::before{transform:translateX(0)}
  .portfolio-link svg{width:12px;height:12px;transition:transform .4s}
  .portfolio-link:hover svg{transform:translate(3px,-3px)}
  .portfolio-intro{
    font-family:'Cormorant Garamond', serif;
    font-style:italic;font-size:1rem;color:var(--gold);
    margin-top:1rem;margin-bottom:-.5rem;
    letter-spacing:.02em;
  }
  .why{background:radial-gradient(ellipse at top, rgba(92,26,32,.35) 0%, transparent 60%),var(--noir);position:relative}
  .why::before{content:'';position:absolute;top:0;left:0;right:0;height:1px;background:linear-gradient(90deg, transparent, var(--stroke-strong), transparent)}
  .why-grid{display:grid;grid-template-columns:1fr 1fr;gap:5rem;align-items:start;max-width:1200px;margin:0 auto}
  .why-col h3{font-family:'Playfair Display', serif;font-size:2.2rem;font-weight:400;color:var(--gold-light);margin-bottom:2rem;line-height:1.2;letter-spacing:-.01em}
  .why-col h3 em{font-family:'Cormorant Garamond', serif;font-style:italic;color:var(--gold);font-weight:300}
  .why-col p{font-family:'Cormorant Garamond', serif;font-size:1.2rem;line-height:1.75;color:var(--ivory-warm);font-weight:400;margin-bottom:1.5rem}
  .why-col p:last-child{margin-bottom:0}
  .why-col .accent{color:var(--gold-light);font-style:italic}
  .contact{
    background:linear-gradient(180deg, var(--noir) 0%, var(--burgundy-deep) 150%);
    text-align:center;padding:10rem 3.5rem;position:relative;overflow:hidden
  }
  .contact::before{content:'';position:absolute;top:0;left:0;right:0;height:1px;background:linear-gradient(90deg, transparent, var(--gold), transparent);z-index:3}
  .contact .section-video{
    filter:brightness(.18) contrast(1.15) saturate(1.1);
    opacity:.45;
  }
  .contact .section-video-overlay{
    position:absolute;inset:0;z-index:1;
    background:
      radial-gradient(ellipse at center top, rgba(92,26,32,.4) 0%, transparent 50%),
      radial-gradient(ellipse at center bottom, rgba(61,10,15,.85) 0%, transparent 70%),
      linear-gradient(180deg, rgba(13,6,6,.7) 0%, rgba(13,6,6,.55) 50%, rgba(61,10,15,.9) 100%);
  }
  .contact .container{position:relative;z-index:2}

  /* Animated glow behind contact title */
  .contact-glow{
    position:absolute;top:50%;left:50%;
    transform:translate(-50%,-50%);
    width:600px;height:600px;
    background:radial-gradient(circle, rgba(201,169,110,.08) 0%, transparent 60%);
    z-index:0;
    animation:pulseGlow 6s ease-in-out infinite;
    pointer-events:none;
  }
  @keyframes pulseGlow{
    0%,100%{opacity:.5;transform:translate(-50%,-50%) scale(1)}
    50%{opacity:.9;transform:translate(-50%,-50%) scale(1.15)}
  }
  .contact-ornament{font-family:'Cormorant Garamond', serif;font-style:italic;color:var(--gold);font-size:2.5rem;margin-bottom:2rem;opacity:.6}
  .contact h2{font-family:'Playfair Display', serif;font-size:clamp(2.5rem, 5vw, 4.2rem);font-weight:400;color:var(--ivory);line-height:1.1;margin-bottom:2rem;letter-spacing:-.01em}
  .contact h2 em{font-family:'Cormorant Garamond', serif;font-style:italic;color:var(--gold-light);font-weight:300}
  .contact-subtitle{font-family:'Cormorant Garamond', serif;font-size:1.3rem;color:var(--ivory-warm);font-weight:300;max-width:600px;margin:0 auto 4rem;line-height:1.6;font-style:italic}
  .cta-group{display:flex;gap:1.5rem;justify-content:center;flex-wrap:wrap;margin-bottom:5rem}
  .btn{display:inline-flex;align-items:center;gap:.8rem;padding:1.2rem 2.8rem;font-family:'Inter', sans-serif;font-size:.72rem;letter-spacing:.35em;text-transform:uppercase;font-weight:500;text-decoration:none;transition:all .4s cubic-bezier(.4,0,.2,1);position:relative;overflow:hidden;cursor:pointer}
  .btn-primary{background:var(--gold);color:var(--noir);border:1px solid var(--gold)}
  .btn-primary:hover{background:var(--gold-light);border-color:var(--gold-light);transform:translateY(-2px);box-shadow:0 15px 30px -10px rgba(201,169,110,.4)}
  .btn-outline{background:transparent;color:var(--gold-light);border:1px solid var(--gold)}
  .btn-outline:hover{background:var(--gold);color:var(--noir);transform:translateY(-2px)}
  .btn svg{width:14px;height:14px}
  .contact-details{display:flex;justify-content:center;gap:4rem;flex-wrap:wrap;padding-top:4rem;border-top:1px solid var(--stroke);max-width:900px;margin:0 auto}
  .contact-item{text-align:center}
  .contact-item .mono-label{display:block;margin-bottom:.6rem;color:var(--burgundy-soft)}
  .contact-item a,.contact-item span{font-family:'Playfair Display', serif;font-size:1.15rem;color:var(--ivory);text-decoration:none;transition:color .3s}
  .contact-item a:hover{color:var(--gold)}
  footer{background:var(--noir);padding:3rem 3.5rem;border-top:1px solid var(--stroke);display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:1.5rem}
  footer .logo{font-size:1.1rem}
  footer p{font-size:.72rem;letter-spacing:.2em;text-transform:uppercase;color:var(--burgundy-soft);font-weight:400}
  .reveal{opacity:0;transform:translateY(40px);transition:opacity 1s, transform 1s}
  .reveal.in{opacity:1;transform:translateY(0)}
  @media (max-width: 900px){
    nav{padding:1.2rem 1.5rem}
    nav.scrolled{padding:1rem 1.5rem}
    .nav-links{display:none}
    section{padding:6rem 1.5rem}
    .timeline::before{left:20px}
    .chapter{grid-template-columns:auto 1fr;gap:1.5rem}
    .chapter-marker{margin-left:12px}
    .chapter-content.left{text-align:left;order:2}
    .chapter-side-empty{display:none}
    .chapter-content{padding:0}
    .exp-item{grid-template-columns:1fr;gap:2rem;padding:3rem 0}
    .exp-left{position:static}
    .skills-grid,.edu-grid,.why-grid{grid-template-columns:1fr;gap:2rem}
    .contact-details{gap:2rem;flex-direction:column}
    .cta-group{flex-direction:column;align-items:stretch}
    .btn{justify-content:center}
  }
</style>
</head>
<body>

<div class="grain"></div>

<nav id="nav">
  <div class="logo">M<span>.</span>TATON</div>
  <ul class="nav-links">
    <li><a href="#about">Journey</a></li>
    <li><a href="#experiences">Experience</a></li>
    <li><a href="#skills">Skills</a></li>
    <li><a href="#education">Education</a></li>
    <li><a href="#why">Ambition</a></li>
    <li><a href="#contact">Contact</a></li>
  </ul>
</nav>

<section class="hero">
  <video class="hero-video" autoplay muted loop playsinline poster="">
    <source src="https://cdn.coverr.co/videos/coverr-empty-streets-in-paris-0571/1080p.mp4" type="video/mp4">
  </video>
  <div class="hero-overlay"></div>
  <div class="hero-content">
    <div class="hero-kicker">
      <span class="line"></span>
      <span>Maxime Taton · Marketing</span>
      <span class="line"></span>
    </div>
    <h1>Forged by discipline,<br/><em>driven by ambition.</em></h1>
    <p class="hero-quote">Forged by military discipline, driven by entrepreneurial ambition, focused on marketing excellence.</p>
  </div>
  <div class="hero-scroll">
    <span class="mono-label">Scroll</span>
    <div class="scroll-line"></div>
  </div>
</section>

<section class="about" id="about">
  <video class="section-video" autoplay muted loop playsinline>
    <source src="https://cdn.coverr.co/videos/coverr-sunset-in-a-vineyard-2633/1080p.mp4" type="video/mp4">
  </video>
  <div class="section-video-overlay"></div>
  <div class="ornament-corner tl"></div>
  <div class="ornament-corner tr"></div>
  <div class="ornament-corner bl"></div>
  <div class="ornament-corner br"></div>
  <div class="container">
    <div class="section-header reveal">
      <span class="mono-label">Chapter I · The Journey</span>
      <h2>An itinerary <em>of excellence</em></h2>
      <div class="divider"></div>
    </div>

    <p class="about-intro reveal">
      From the land of grand crus to the barracks of Paris, from military service to entrepreneurship — every step has forged a <em>rare discipline</em>, an <em>operational rigor</em> and a <em>strategic vision</em> today placed at the service of brands.
    </p>

    <div class="timeline">

      <div class="chapter reveal">
        <div class="chapter-content left">
          <div class="place">Burgundy</div>
          <div class="years">The origins</div>
          <h3>Where the roots run deep</h3>
          <p>Raised in the heart of Burgundy — a region where excellence is a heritage, where patience, craft and the respect of work well done are second nature. Core values forged where the pursuit of quality is a way of life.</p>
        </div>
        <div class="chapter-marker"></div>
        <div class="chapter-side-empty"></div>
      </div>

      <div class="chapter reveal">
        <div class="chapter-side-empty"></div>
        <div class="chapter-marker"></div>
        <div class="chapter-content">
          <div class="place">Paris</div>
          <div class="years">2018 — 2023 · The commitment</div>
          <h3>The school of discipline</h3>
          <p>Five years within the Paris Fire Brigade (BSPP). Team leader, operations coordinator, mentor. An environment where every decision commits lives — and where one learns precision, composure and a deep sense of collective purpose.</p>
        </div>
      </div>

      <div class="chapter reveal">
        <div class="chapter-content left">
          <div class="place">Paris</div>
          <div class="years">2024 — 2026 · The transformation</div>
          <h3>The entrepreneur &amp; the strategist</h3>
          <p>Founded a premium hospitality micro-business while pursuing a Master's in Marketing &amp; Brand Strategy. In parallel: Marketing Manager within the Carrefour Group, leading national offer strategy and product innovation.</p>
        </div>
        <div class="chapter-marker"></div>
        <div class="chapter-side-empty"></div>
      </div>

      <div class="chapter reveal">
        <div class="chapter-side-empty"></div>
        <div class="chapter-marker"></div>
        <div class="chapter-content">
          <div class="place">Dubai</div>
          <div class="years">October 2026 · The horizon</div>
          <h3>The new ambition</h3>
          <p>To join one of the most demanding business hubs in the world and put my skills at the service of an ambitious brand. Immediate availability from October 2026, full international mobility, total commitment.</p>
        </div>
      </div>

    </div>
  </div>
</section>

<section class="experiences" id="experiences">
  <div class="container">
    <div class="section-header reveal">
      <span class="mono-label">Chapter II · The Experience</span>
      <h2>Three worlds, <em>one standard</em></h2>
      <div class="divider"></div>
    </div>

    <article class="exp-item reveal">
      <div class="exp-left">
        <div class="exp-number">— 01</div>
        <div class="exp-date">Aug 2024 — Present</div>
        <div class="exp-company">Promocash<br/>Carrefour Group</div>
      </div>
      <div class="exp-right">
        <h3>Marketing Manager<br/>National Offer Strategy &amp; Development</h3>
        <p class="tagline">Driving national commercial strategies &amp; product performance.</p>
        <ul class="exp-achievements">
          <li><strong>Offer Strategy &amp; Innovation</strong>Integrated product innovations and optimized the National Core Assortment (+2,500 products / +€800M/year), ensuring full alignment with market trends.</li>
          <li><strong>Performance Analysis</strong>Analyzed sales data via Salesforce, MicroStrategy and Visual Studio. Tracked average basket size and store performance, detecting product gaps through variance analysis.</li>
          <li><strong>Campaign Management</strong>Coordinated national promotional operations, oversaw creative design and validated communication materials (print proofs) to ensure brand compliance.</li>
          <li><strong>Trade Negotiation</strong>Negotiated promotional mechanics and financial terms (invoice discounts, NIP, commercial cooperation/ACC) with a portfolio of 30+ key suppliers including Lactalis, Charal, Savencia.</li>
          <li><strong>Cross-Functional Coordination</strong>Collaborated closely with Pricing teams (margin verification, price positioning) and Supply Chain (GTIN-14, case packs, inventory, availability) to maximize service level and OTIF performance.</li>
          <li><strong>Market Intelligence</strong>Developed and optimized a self-updating tracker to analyze market trends and KPIs (sales, margin, stock availability, innovation impact) — Pareto analysis, error detection, file rationalization.</li>
        </ul>
      </div>
    </article>

    <article class="exp-item reveal">
      <div class="exp-left">
        <div class="exp-number">— 02</div>
        <div class="exp-date">Feb 2024 — Apr 2025</div>
        <div class="exp-company">Premium Hospitality<br/>Services</div>
      </div>
      <div class="exp-right">
        <h3>Founder<br/>Premium Hospitality Services</h3>
        <p class="tagline">Entrepreneurship, service excellence &amp; uncompromising standards.</p>
        <ul class="exp-achievements">
          <li><strong>Business Development</strong>Founded a micro-business specialized in premium catering and hospitality. Managed active prospecting, client retention and contract negotiation.</li>
          <li><strong>Service Excellence</strong>Oversaw high-end service delivery at prestigious events and venues: Stade de France, luxury restaurants (LVMH, Cyril Lignac...).</li>
          <li><strong>Team Supervision</strong>Managed temporary staff, enforcing professionalism and rigor in demanding high-pressure environments.</li>
        </ul>
      </div>
    </article>

    <article class="exp-item reveal">
      <div class="exp-left">
        <div class="exp-number">— 03</div>
        <div class="exp-date">Sept 2018 — Oct 2023</div>
        <div class="exp-company">Paris Fire Brigade<br/>(BSPP)</div>
      </div>
      <div class="exp-right">
        <h3>Team Leader<br/>&amp; Operations Coordinator</h3>
        <p class="tagline">Discipline, procedure compliance &amp; absolute reliability.</p>
        <ul class="exp-achievements">
          <li><strong>Operational Discipline</strong>Executed emergency protocols with precision in high-pressure environments. Demonstrated the ability to make fast, safe decisions to protect people and property (8,000 interventions/year at the rescue center).</li>
          <li><strong>Process Optimization (HR &amp; Admin)</strong>Managed administrative tracking for the company: personnel files (+300 people), military monitoring. Automated medical appointment and sick leave tracking (+10% time savings).</li>
          <li><strong>Strategic Planning Support</strong>Deputy at the Prevention Bureau: managed hydraulic infrastructure tracking (+100 hydrants), updated operational documents (Establishment Plans: embassies, Parc des Princes, racetracks...).</li>
          <li><strong>Mentorship &amp; Transmission</strong>Trained and mentored new recruits, transmitting the values of cohesion, discipline and dedication to public service.</li>
        </ul>
      </div>
    </article>

  </div>
</section>

<section class="skills" id="skills">
  <div class="container">
    <div class="section-header reveal">
      <span class="mono-label">Chapter III · The Craft</span>
      <h2>Skills <em>&amp; tools</em></h2>
      <div class="divider"></div>
    </div>

    <div class="skills-grid">
      <div class="skill-column reveal">
        <h3>Soft Skills</h3>
        <p class="sub">The human signature</p>
        <ul class="skill-list">
          <li>Adaptability</li>
          <li>Decision-making</li>
          <li>Stress management</li>
          <li>Problem solving</li>
          <li>Team player &amp; leadership</li>
          <li>Advanced AI prompting</li>
        </ul>
      </div>

      <div class="skill-column reveal">
        <h3>Professional Tools</h3>
        <p class="sub">The operational arsenal</p>
        <ul class="skill-list">
          <li>Salesforce</li>
          <li>MicroStrategy · Visual Studio</li>
          <li>Microsoft Office Suite (Excel, Word, PowerPoint, Outlook)</li>
          <li>Google Workspace (Docs, Sheets, Gmail…)</li>
          <li>AI: Gemini, ChatGPT, Grok, Mistral</li>
          <li>Canva</li>
        </ul>
      </div>
    </div>

    <div class="languages-row reveal">
      <div class="lang-pill">
        <div class="lang-name">French</div>
        <div class="lang-level">Native</div>
      </div>
      <div class="lang-pill">
        <div class="lang-name">English</div>
        <div class="lang-level">B2 — Professional</div>
      </div>
    </div>
  </div>
</section>

<section class="education" id="education">
  <div class="container">
    <div class="section-header reveal">
      <span class="mono-label">Chapter IV · Education</span>
      <h2>Education <em>&amp; certifications</em></h2>
      <div class="divider"></div>
    </div>

    <div class="edu-grid">
      <div class="edu-card featured reveal">
        <div class="portfolio-badge">Featured</div>
        <div class="edu-date">July 2026</div>
        <h3>Master of Science (MSc)<br/>Marketing, Communication &amp; Brand Strategy</h3>
        <div class="edu-school">Omnes Education</div>
        <div class="edu-detail">M1 annual average: 16.25 / 20</div>
        <div class="portfolio-intro">— Selected academic projects available below</div>
        <a href="https://1drv.ms/f/c/b784602b700f2d5b/IgBGx50rPzZyQJE5KLIb9s5vAUMUgIk9a_-GXLwfvgaLVKc?e=X07c0j" target="_blank" rel="noopener" class="portfolio-link">
          View Portfolio
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M7 17L17 7M17 7H8M17 7v9"/></svg>
        </a>
      </div>

      <div class="edu-card reveal">
        <div class="edu-date">June 2024</div>
        <h3>Bachelor in Business Development<br/>&amp; Marketing</h3>
        <div class="edu-school">École Supérieure de Gestion</div>
        <div class="edu-detail">Fundamentals of marketing, business development and corporate strategy.</div>
      </div>

      <div class="edu-card reveal">
        <div class="edu-date">July 2025</div>
        <h3>Certificate<br/>Operations &amp; Supply Chain · Retail &amp; Customer Experience</h3>
        <div class="edu-school">LVMH</div>
        <div class="edu-detail">Certification awarded by the global luxury reference.</div>
      </div>

      <div class="edu-card reveal">
        <div class="edu-date">August 2025</div>
        <h3>Certificate<br/>Structuring Data &amp; Exploring GenAI Tools</h3>
        <div class="edu-school">DataScientest</div>
        <div class="edu-detail">Data structuring and generative AI tools.</div>
      </div>
    </div>
  </div>
</section>

<section class="why" id="why">
  <div class="container">
    <div class="section-header reveal">
      <span class="mono-label">Chapter V · Ambition</span>
      <h2>Why Dubai? <em>Why me?</em></h2>
      <div class="divider"></div>
    </div>

    <div class="why-grid">
      <div class="why-col reveal">
        <h3><em>Why</em> Dubai</h3>
        <p>Dubai is no longer a destination — it is a field of ambition. A place where the world's most demanding brands compete in boldness, where innovation meets excellence, and where every project becomes a manifesto.</p>
        <p>What I'm seeking here is not a role: it is a <span class="accent">professional adventure worthy of my commitment</span>, in an environment where rigor, creativity and sense of service find their fullest expression.</p>
      </div>

      <div class="why-col reveal">
        <h3><em>Why</em> me</h3>
        <p>Because I bring a rare combination: the <span class="accent">discipline of a former military officer</span>, the agility of an <span class="accent">entrepreneur</span>, and the analytical vision of a <span class="accent">data-literate marketing strategist</span>.</p>
        <p>Because I do not shy away from any challenge, because I understand both numbers and brands, and because I commit for the long term — with the will to inscribe my work in a trajectory of lasting value.</p>
      </div>
    </div>
  </div>
</section>

<section class="contact" id="contact">
  <video class="section-video" autoplay muted loop playsinline>
    <source src="https://cdn.coverr.co/videos/coverr-dubai-cityscape-at-night-5749/1080p.mp4" type="video/mp4">
  </video>
  <div class="section-video-overlay"></div>
  <div class="contact-glow"></div>
  <div class="ornament-corner tl"></div>
  <div class="ornament-corner tr"></div>
  <div class="ornament-corner bl"></div>
  <div class="ornament-corner br"></div>
  <div class="container">
    <div class="contact-ornament reveal">※</div>
    <h2 class="reveal">Let's write<br/><em>the next chapter.</em></h2>
    <p class="contact-subtitle reveal">
      Available from October 2026 — open to opportunities in marketing, brand strategy or brand development.
    </p>

    <div class="cta-group reveal">
      <a href="CV_Maxime_TATON.pdf" download class="btn btn-primary">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" y1="15" x2="12" y2="3"/></svg>
        Download CV
      </a>
      <a href="mailto:mtaton71100@hotmail.com" class="btn btn-outline">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"/><polyline points="22,6 12,13 2,6"/></svg>
        Get in Touch
      </a>
      <a href="https://www.linkedin.com/in/maxime-taton-5b0765289" target="_blank" rel="noopener" class="btn btn-outline">
        <svg viewBox="0 0 24 24" fill="currentColor"><path d="M20.5 2h-17A1.5 1.5 0 002 3.5v17A1.5 1.5 0 003.5 22h17a1.5 1.5 0 001.5-1.5v-17A1.5 1.5 0 0020.5 2zM8 19H5v-9h3zM6.5 8.25A1.75 1.75 0 118.3 6.5a1.78 1.78 0 01-1.8 1.75zM19 19h-3v-4.74c0-1.42-.6-1.93-1.38-1.93A1.74 1.74 0 0013 14.19a.66.66 0 000 .14V19h-3v-9h2.9v1.3a3.11 3.11 0 012.7-1.4c1.55 0 3.36.86 3.36 3.66z"/></svg>
        LinkedIn
      </a>
    </div>

    <div class="contact-details reveal">
      <div class="contact-item">
        <span class="mono-label">Phone</span>
        <a href="tel:+33666834164">+33 6 66 83 41 64</a>
      </div>
      <div class="contact-item">
        <span class="mono-label">Email</span>
        <a href="mailto:mtaton71100@hotmail.com">mtaton71100@hotmail.com</a>
      </div>
      <div class="contact-item">
        <span class="mono-label">Availability</span>
        <span>October 2026 — Dubai &amp; International</span>
      </div>
    </div>
  </div>
</section>

<footer>
  <div class="logo">M<span style="color:var(--gold)">.</span>TATON</div>
  <p>© 2026 — Maxime Taton · All rights reserved</p>
</footer>

<script>
  const nav = document.getElementById('nav');
  window.addEventListener('scroll', () => {
    nav.classList.toggle('scrolled', window.scrollY > 50);
  });

  const io = new IntersectionObserver((entries) => {
    entries.forEach(e => {
      if (e.isIntersecting) {
        e.target.classList.add('in');
        io.unobserve(e.target);
      }
    });
  }, { threshold: 0.12, rootMargin: '0px 0px -80px 0px' });
  document.querySelectorAll('.reveal').forEach(el => io.observe(el));

  document.querySelectorAll('a[href^="#"]').forEach(a => {
    a.addEventListener('click', (e) => {
      const id = a.getAttribute('href');
      if (id.length > 1) {
        const target = document.querySelector(id);
        if (target) {
          e.preventDefault();
          const top = target.getBoundingClientRect().top + window.scrollY - 60;
          window.scrollTo({ top, behavior: 'smooth' });
        }
      }
    });
  });
</script>

</body>
</html>
