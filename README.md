<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>HUELLITA.DATA — Clinica Veterinaria</title>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800;900&family=Playfair+Display:wght@700;900&display=swap" rel="stylesheet">
<style>
  :root {
    --rojo: #c0152a;
    --rojo-dark: #96101f;
    --rojo-light: #e8192f;
    --azul: #0b1f4e;
    --azul-medio: #142a66;
    --azul-claro: #1a3580;
    --blanco: #ffffff;
    --gris-claro: #f5f6fa;
    --gris: #e8eaf2;
    --gris-texto: #6b7280;
    --sombra: 0 4px 24px rgba(11,31,78,0.10);
    --sombra-hover: 0 12px 40px rgba(11,31,78,0.18);
  }
  * { margin:0; padding:0; box-sizing:border-box; }
  html { scroll-behavior:smooth; }
  body { font-family:'Inter',sans-serif; background:var(--blanco); color:var(--azul); overflow-x:hidden; }

  /* NAV */
  nav { position:fixed; top:0; left:0; right:0; z-index:1000; background:var(--azul); display:flex; align-items:center; justify-content:space-between; padding:0 3rem; height:64px; box-shadow:0 2px 16px rgba(0,0,0,0.25); }
  .nav-logo { font-family:'Playfair Display',serif; font-size:1.3rem; font-weight:900; color:var(--blanco); letter-spacing:2px; text-transform:uppercase; }
  .nav-logo span { color:var(--rojo); }
  .nav-links { display:flex; gap:2px; align-items:center; list-style:none; }
  .nav-links a { color:rgba(255,255,255,0.7); text-decoration:none; font-size:0.68rem; font-weight:600; padding:6px 10px; border-radius:4px; transition:all 0.2s; text-transform:uppercase; letter-spacing:0.8px; }
  .nav-links a:hover { color:white; background:rgba(255,255,255,0.08); }
  .nav-cta { background:var(--rojo)!important; color:white!important; border-radius:4px!important; padding:8px 16px!important; font-weight:700!important; }
  .nav-cta:hover { background:var(--rojo-light)!important; }

  /* HERO */
  #inicio { min-height:100vh; padding-top:64px; background:var(--azul); display:flex; align-items:center; position:relative; overflow:hidden; }
  .hero-line { position:absolute; top:0; left:0; right:0; height:4px; background:var(--rojo); z-index:2; }
  .hero-grid-bg { position:absolute; inset:0; background-image:linear-gradient(rgba(255,255,255,0.03) 1px,transparent 1px),linear-gradient(90deg,rgba(255,255,255,0.03) 1px,transparent 1px); background-size:60px 60px; }
  .hero-img-bg { position:absolute; inset:0; background:url('https://images.unsplash.com/photo-1581888227599-779811939961?w=1400&q=80') center/cover no-repeat; opacity:0.13; }
  .hero-inner { max-width:1200px; margin:0 auto; padding:0 3rem; display:grid; grid-template-columns:1fr 1fr; gap:4rem; align-items:center; position:relative; z-index:1; width:100%; }
  .hero-eyebrow { display:flex; align-items:center; gap:12px; margin-bottom:1.5rem; }
  .hero-eyebrow .line { width:40px; height:2px; background:var(--rojo); }
  .hero-eyebrow span { color:var(--rojo); font-size:0.7rem; font-weight:700; text-transform:uppercase; letter-spacing:2px; }
  .hero-title { font-family:'Playfair Display',serif; font-size:clamp(2.4rem,5vw,4rem); font-weight:900; color:white; line-height:1.08; margin-bottom:1.5rem; }
  .hero-title .accent { color:var(--rojo); }
  .hero-title .light { font-weight:700; color:rgba(255,255,255,0.6); display:block; font-size:0.5em; letter-spacing:4px; text-transform:uppercase; font-family:'Inter',sans-serif; margin-bottom:0.3rem; }
  .hero-desc { color:rgba(255,255,255,0.55); font-size:1rem; line-height:1.8; margin-bottom:2.5rem; max-width:440px; font-weight:300; }
  .hero-btns { display:flex; gap:1rem; flex-wrap:wrap; }
  .btn-primary { background:var(--rojo); color:white; padding:14px 30px; border-radius:4px; font-size:0.78rem; font-weight:700; text-decoration:none; transition:all 0.3s; text-transform:uppercase; letter-spacing:1px; border:none; cursor:pointer; font-family:'Inter',sans-serif; display:inline-block; }
  .btn-primary:hover { background:var(--rojo-light); transform:translateY(-2px); box-shadow:0 8px 24px rgba(192,21,42,0.4); }
  .btn-outline { background:transparent; color:white; padding:14px 30px; border-radius:4px; font-size:0.78rem; font-weight:700; border:1px solid rgba(255,255,255,0.3); text-decoration:none; transition:all 0.3s; text-transform:uppercase; letter-spacing:1px; display:inline-block; }
  .btn-outline:hover { border-color:white; background:rgba(255,255,255,0.07); }
  .hero-stats { display:grid; grid-template-columns:repeat(3,1fr); gap:0; margin-top:3rem; border-top:1px solid rgba(255,255,255,0.1); padding-top:2rem; }
  .hstat { text-align:center; border-right:1px solid rgba(255,255,255,0.1); padding:0 1rem; }
  .hstat:last-child { border-right:none; }
  .hstat-num { font-family:'Playfair Display',serif; font-size:2.2rem; font-weight:900; color:white; }
  .hstat-lbl { color:rgba(255,255,255,0.4); font-size:0.65rem; text-transform:uppercase; letter-spacing:1.5px; margin-top:2px; }

  /* HERO DERECHA — imagen real */
  .hero-right { position:relative; z-index:1; }
  .hero-photo { border-radius:8px; overflow:hidden; height:420px; position:relative; }
  .hero-photo img { width:100%; height:100%; object-fit:cover; display:block; }
  .hero-photo-badge { position:absolute; bottom:1.5rem; left:1.5rem; right:1.5rem; background:rgba(11,31,78,0.92); border-radius:4px; padding:1rem 1.3rem; display:flex; align-items:center; gap:1rem; }
  .hpb-dot { width:10px; height:10px; border-radius:50%; background:#22c55e; flex-shrink:0; }
  .hpb-text h4 { font-size:0.78rem; font-weight:700; color:white; text-transform:uppercase; letter-spacing:0.8px; }
  .hpb-text p { font-size:0.68rem; color:rgba(255,255,255,0.5); }
  .hero-photo-tag { position:absolute; top:1.5rem; right:1.5rem; background:var(--rojo); color:white; font-size:0.62rem; font-weight:700; text-transform:uppercase; letter-spacing:1px; padding:5px 12px; border-radius:3px; }

  /* UTILS */
  section { padding:6rem 3rem; }
  .container { max-width:1200px; margin:0 auto; }
  .section-eyebrow { display:flex; align-items:center; gap:12px; margin-bottom:1rem; }
  .section-eyebrow .line { width:32px; height:2px; background:var(--rojo); }
  .section-eyebrow span { color:var(--rojo); font-size:0.65rem; font-weight:700; text-transform:uppercase; letter-spacing:2px; }
  .section-title { font-family:'Playfair Display',serif; font-size:clamp(1.8rem,3.5vw,2.6rem); font-weight:900; color:var(--azul); line-height:1.15; margin-bottom:1rem; }
  .section-title.w { color:white; }
  .section-desc { color:var(--gris-texto); font-size:0.93rem; max-width:520px; line-height:1.8; }
  .section-desc.w { color:rgba(255,255,255,0.55); }
  .divider { width:48px; height:3px; background:var(--rojo); margin:1.5rem 0; }
  .tag-libre { display:inline-block; background:var(--rojo); color:white; border-radius:3px; padding:2px 8px; font-size:0.58rem; font-weight:700; text-transform:uppercase; letter-spacing:1px; margin-left:5px; vertical-align:middle; }

  /* SERVICIOS */
  #servicios { background:var(--gris-claro); }
  .sgrid { display:grid; grid-template-columns:repeat(auto-fit,minmax(220px,1fr)); gap:1px; margin-top:3rem; background:var(--gris); border:1px solid var(--gris); }
  .sc { background:white; padding:2.5rem 2rem; transition:all 0.3s; cursor:pointer; position:relative; overflow:hidden; }
  .sc::after { content:''; position:absolute; bottom:0; left:0; right:0; height:3px; background:var(--rojo); transform:scaleX(0); transition:transform 0.3s; transform-origin:left; }
  .sc:hover::after { transform:scaleX(1); }
  .sc:hover { background:var(--azul); }
  .sc:hover .sc-num,.sc:hover h3,.sc:hover p { color:rgba(255,255,255,0.9); }
  .sc:hover p { color:rgba(255,255,255,0.5)!important; }
  .sc-num { font-family:'Playfair Display',serif; font-size:3rem; font-weight:900; color:var(--gris); line-height:1; margin-bottom:1rem; transition:color 0.3s; }
  .sc h3 { font-size:0.85rem; font-weight:700; color:var(--azul); margin-bottom:0.5rem; text-transform:uppercase; letter-spacing:0.8px; transition:color 0.3s; }
  .sc p { font-size:0.78rem; color:var(--gris-texto); line-height:1.6; transition:color 0.3s; }

  /* CITAS */
  #citas { background:var(--azul); }
  .citas-inner { display:grid; grid-template-columns:1fr 1.2fr; gap:5rem; align-items:center; }
  .cfeat { display:flex; gap:1rem; margin-bottom:1.5rem; }
  .cfeat-dot { width:8px; height:8px; border-radius:50%; background:var(--rojo); flex-shrink:0; margin-top:5px; }
  .cfeat h4 { font-size:0.82rem; font-weight:700; color:white; margin-bottom:3px; text-transform:uppercase; letter-spacing:0.5px; }
  .cfeat p { font-size:0.78rem; color:rgba(255,255,255,0.5); line-height:1.6; }
  .cform { background:white; border-radius:4px; padding:2.5rem; }
  .cform-title { font-size:0.72rem; font-weight:700; color:var(--azul); text-transform:uppercase; letter-spacing:2px; margin-bottom:2rem; padding-bottom:1rem; border-bottom:2px solid var(--gris-claro); }
  .frow { display:grid; grid-template-columns:1fr 1fr; gap:1rem; }
  .fg { display:flex; flex-direction:column; gap:5px; margin-bottom:1rem; }
  .fg label { font-size:0.65rem; font-weight:700; color:var(--gris-texto); text-transform:uppercase; letter-spacing:1px; }
  .fg input,.fg select,.fg textarea { padding:11px 14px; border:1px solid var(--gris); border-radius:4px; font-family:'Inter',sans-serif; font-size:0.88rem; color:var(--azul); outline:none; transition:border-color 0.2s; background:white; width:100%; }
  .fg input:focus,.fg select:focus { border-color:var(--rojo); }
  .fg textarea { resize:vertical; min-height:80px; }
  .btn-f { width:100%; padding:14px; background:var(--rojo); color:white; border:none; border-radius:4px; font-size:0.75rem; font-weight:700; cursor:pointer; transition:all 0.3s; font-family:'Inter',sans-serif; text-transform:uppercase; letter-spacing:1px; }
  .btn-f:hover { background:var(--rojo-light); }

  /* DOCTORES */
  #doctores { background:white; }
  .doctores-intro { display:grid; grid-template-columns:1fr 1fr; gap:4rem; align-items:center; margin-bottom:3rem; }
  .doctor-hero-img { border-radius:8px; overflow:hidden; height:300px; }
  .doctor-hero-img img { width:100%; height:100%; object-fit:cover; display:block; }
  .dgrid { display:grid; grid-template-columns:repeat(auto-fit,minmax(240px,1fr)); gap:2rem; }
  .dc { border:1px solid var(--gris); border-radius:4px; overflow:hidden; transition:all 0.3s; }
  .dc:hover { box-shadow:var(--sombra-hover); transform:translateY(-4px); }
  .dc-img { height:180px; overflow:hidden; position:relative; }
  .dc-img img { width:100%; height:100%; object-fit:cover; display:block; transition:transform 0.4s; }
  .dc:hover .dc-img img { transform:scale(1.05); }
  .dc-img-overlay { position:absolute; top:0; left:0; right:0; height:3px; background:var(--rojo); }
  .dc-body { padding:1.5rem; }
  .dc-code { font-size:0.62rem; font-weight:700; color:var(--rojo); text-transform:uppercase; letter-spacing:2px; margin-bottom:0.6rem; }
  .dc h3 { font-size:0.97rem; font-weight:700; color:var(--azul); margin-bottom:2px; }
  .esp { font-size:0.7rem; color:var(--rojo); font-weight:600; text-transform:uppercase; letter-spacing:1px; margin-bottom:0.7rem; }
  .dc p { font-size:0.78rem; color:var(--gris-texto); line-height:1.6; margin-bottom:1rem; }
  .dc-status { display:inline-flex; align-items:center; gap:6px; font-size:0.65rem; font-weight:700; color:var(--azul); text-transform:uppercase; letter-spacing:1px; }
  .status-dot { width:6px; height:6px; border-radius:50%; background:#22c55e; }
  .status-dot.orange { background:#f59e0b; }

  /* HISTORIA */
  #historia { background:var(--gris-claro); }
  .hinn { display:grid; grid-template-columns:1fr 1fr; gap:5rem; align-items:center; }
  .hvisual { position:relative; }
  .hvis-main { border-radius:8px; overflow:hidden; height:420px; position:relative; }
  .hvis-main img { width:100%; height:100%; object-fit:cover; display:block; }
  .hvis-main-overlay { position:absolute; inset:0; background:linear-gradient(to top,rgba(11,31,78,0.85) 0%,transparent 60%); }
  .hvis-bottom { position:absolute; bottom:0; left:0; right:0; padding:2rem; }
  .hvis-tag { font-size:0.62rem; font-weight:700; color:var(--rojo); text-transform:uppercase; letter-spacing:2px; margin-bottom:0.3rem; }
  .hvis-label { font-size:1.1rem; font-weight:700; color:white; }
  .hvis-accent { position:absolute; top:2rem; right:-1rem; width:80px; height:80px; background:var(--rojo); border-radius:4px; z-index:1; display:flex; align-items:center; justify-content:center; }
  .hvis-year { font-family:'Playfair Display',serif; font-size:1rem; font-weight:900; color:white; text-align:center; line-height:1.3; }
  .tl { margin-top:2rem; }
  .tli { display:flex; gap:1.5rem; margin-bottom:2rem; padding-bottom:2rem; border-bottom:1px solid var(--gris); }
  .tli:last-child { border-bottom:none; margin-bottom:0; }
  .tl-year { font-family:'Playfair Display',serif; font-size:1rem; font-weight:900; color:var(--rojo); min-width:50px; padding-top:2px; }
  .tli h4 { font-size:0.82rem; font-weight:700; color:var(--azul); margin-bottom:4px; text-transform:uppercase; letter-spacing:0.5px; }
  .tli p { font-size:0.78rem; color:var(--gris-texto); line-height:1.6; }

  /* ADOPTAR */
  #adoptar { background:white; }
  .agrid { display:grid; grid-template-columns:repeat(auto-fit,minmax(200px,1fr)); gap:1.5rem; margin-top:3rem; }
  .acard { border:1px solid var(--gris); border-radius:4px; overflow:hidden; transition:all 0.3s; }
  .acard:hover { box-shadow:var(--sombra-hover); transform:translateY(-4px); }
  .aimg { height:160px; overflow:hidden; position:relative; }
  .aimg img { width:100%; height:100%; object-fit:cover; display:block; transition:transform 0.4s; }
  .acard:hover .aimg img { transform:scale(1.06); }
  .atag-img { position:absolute; top:0.8rem; left:0.8rem; background:var(--rojo); color:white; font-size:0.58rem; font-weight:700; text-transform:uppercase; letter-spacing:1px; padding:3px 9px; border-radius:2px; }
  .ainf { padding:1.3rem; }
  .ainf h3 { font-size:0.93rem; font-weight:700; color:var(--azul); margin-bottom:3px; }
  .ainf p { font-size:0.73rem; color:var(--gris-texto); margin-bottom:1rem; line-height:1.5; }
  .alink { display:block; text-align:center; background:var(--azul); color:white; padding:9px; border-radius:3px; font-size:0.68rem; font-weight:700; text-decoration:none; text-transform:uppercase; letter-spacing:1px; transition:background 0.2s; }
  .alink:hover { background:var(--rojo); }

  /* VOLUNTARIO */
  #voluntario { background:var(--azul); }
  .vinn { display:grid; grid-template-columns:1fr 1fr; gap:5rem; align-items:center; }
  .vlst { margin-top:2rem; }
  .vi { display:flex; gap:1.5rem; margin-bottom:1.5rem; padding-bottom:1.5rem; border-bottom:1px solid rgba(255,255,255,0.08); }
  .vi:last-child { border-bottom:none; }
  .vi-num { font-family:'Playfair Display',serif; font-size:1.8rem; font-weight:900; color:var(--rojo); min-width:40px; line-height:1; }
  .vi h4 { font-size:0.8rem; font-weight:700; color:white; margin-bottom:4px; text-transform:uppercase; letter-spacing:0.8px; }
  .vi p { font-size:0.76rem; color:rgba(255,255,255,0.5); line-height:1.6; }
  .vol-img { border-radius:8px; overflow:hidden; height:380px; }
  .vol-img img { width:100%; height:100%; object-fit:cover; display:block; }
  .vform { background:rgba(255,255,255,0.05); border:1px solid rgba(255,255,255,0.1); border-radius:4px; padding:2.5rem; }
  .vform-title { font-size:0.68rem; font-weight:700; color:rgba(255,255,255,0.5); text-transform:uppercase; letter-spacing:2px; margin-bottom:2rem; padding-bottom:1rem; border-bottom:1px solid rgba(255,255,255,0.1); }
  .vform input,.vform select { width:100%; padding:12px 14px; border:1px solid rgba(255,255,255,0.15); border-radius:4px; background:rgba(255,255,255,0.07); color:white; font-family:'Inter',sans-serif; font-size:0.88rem; outline:none; margin-bottom:1rem; transition:border-color 0.2s; }
  .vform input::placeholder { color:rgba(255,255,255,0.3); }
  .vform input:focus { border-color:var(--rojo); }
  .vform select option { background:var(--azul-medio); }
  .btn-v { width:100%; padding:13px; background:var(--rojo); color:white; border:none; border-radius:4px; font-weight:700; font-size:0.72rem; cursor:pointer; transition:all 0.2s; font-family:'Inter',sans-serif; text-transform:uppercase; letter-spacing:1px; }
  .btn-v:hover { background:var(--rojo-light); }

  /* ENCONTRAR */
  #encontrar { background:var(--gris-claro); }
  .einn { display:grid; grid-template-columns:1fr 1fr; gap:5rem; align-items:start; }
  .e-img { border-radius:8px; overflow:hidden; height:320px; margin-top:2rem; }
  .e-img img { width:100%; height:100%; object-fit:cover; display:block; }
  .eform { background:white; border-radius:4px; padding:2.5rem; border:1px solid var(--gris); }
  .eform-title { font-size:0.68rem; font-weight:700; color:var(--azul); text-transform:uppercase; letter-spacing:2px; margin-bottom:2rem; padding-bottom:1rem; border-bottom:2px solid var(--gris-claro); }
  .eform label { display:block; font-size:0.65rem; font-weight:700; color:var(--gris-texto); text-transform:uppercase; letter-spacing:1px; margin-bottom:5px; }
  .eform input,.eform select,.eform textarea { width:100%; padding:11px 14px; border:1px solid var(--gris); border-radius:4px; font-family:'Inter',sans-serif; font-size:0.88rem; color:var(--azul); outline:none; transition:border-color 0.2s; margin-bottom:1rem; background:white; }
  .eform input:focus { border-color:var(--rojo); }
  .eform textarea { resize:vertical; min-height:80px; }
  .btn-e { width:100%; padding:13px; background:var(--azul); color:white; border:none; border-radius:4px; font-weight:700; font-size:0.72rem; cursor:pointer; transition:all 0.3s; font-family:'Inter',sans-serif; text-transform:uppercase; letter-spacing:1px; }
  .btn-e:hover { background:var(--rojo); }

  /* SUBIR */
  #subir { background:white; }
  .sinn { display:grid; grid-template-columns:1fr 1fr; gap:5rem; align-items:start; }
  .s-img { border-radius:8px; overflow:hidden; height:320px; margin-top:2rem; }
  .s-img img { width:100%; height:100%; object-fit:cover; display:block; }
  .sform { background:var(--gris-claro); border-radius:4px; padding:2.5rem; border:1px solid var(--gris); }
  .sform-title { font-size:0.68rem; font-weight:700; color:var(--azul); text-transform:uppercase; letter-spacing:2px; margin-bottom:2rem; padding-bottom:1rem; border-bottom:2px solid var(--gris); }
  .sform label { display:block; font-size:0.65rem; font-weight:700; color:var(--gris-texto); text-transform:uppercase; letter-spacing:1px; margin-bottom:5px; }
  .sform input,.sform select,.sform textarea { width:100%; padding:11px 14px; border:1px solid var(--gris); border-radius:4px; font-family:'Inter',sans-serif; font-size:0.88rem; color:var(--azul); outline:none; margin-bottom:1rem; background:white; transition:border-color 0.2s; }
  .sform input:focus { border-color:var(--rojo); }
  .sform textarea { resize:vertical; min-height:80px; }
  .uarea { border:2px dashed var(--gris); border-radius:4px; padding:2.5rem; text-align:center; cursor:pointer; margin-bottom:1rem; transition:all 0.2s; background:white; }
  .uarea:hover { border-color:var(--rojo); }
  .uarea h4 { font-size:0.78rem; font-weight:700; color:var(--azul); margin-bottom:0.3rem; text-transform:uppercase; letter-spacing:1px; }
  .uarea p { font-size:0.72rem; color:var(--gris-texto); }
  .btn-s { width:100%; padding:13px; background:var(--rojo); color:white; border:none; border-radius:4px; font-weight:700; font-size:0.72rem; cursor:pointer; transition:all 0.3s; font-family:'Inter',sans-serif; text-transform:uppercase; letter-spacing:1px; }
  .btn-s:hover { background:var(--rojo-light); }

  /* FECHAS */
  #fechas { background:var(--azul); }
  .fgrid { display:grid; grid-template-columns:repeat(auto-fit,minmax(280px,1fr)); gap:1px; margin-top:3rem; }
  .fcard { background:rgba(255,255,255,0.04); border:1px solid rgba(255,255,255,0.08); padding:2.5rem; transition:all 0.3s; }
  .fcard:hover { background:rgba(192,21,42,0.1); border-color:rgba(192,21,42,0.3); }
  .fcard-type { font-size:0.6rem; font-weight:700; color:var(--rojo); text-transform:uppercase; letter-spacing:2px; margin-bottom:1rem; }
  .fcard h3 { font-size:1rem; font-weight:700; color:white; margin-bottom:0.5rem; }
  .fcard p { font-size:0.78rem; color:rgba(255,255,255,0.45); line-height:1.6; margin-bottom:1.5rem; }
  .flst { list-style:none; }
  .flst li { font-size:0.76rem; color:rgba(255,255,255,0.65); padding:8px 0; border-bottom:1px solid rgba(255,255,255,0.06); display:flex; justify-content:space-between; }
  .flst li span { color:white; font-weight:600; }
  .tag-g { display:inline-block; background:var(--rojo); color:white; font-size:0.58rem; font-weight:700; text-transform:uppercase; letter-spacing:1px; padding:3px 10px; border-radius:2px; margin-top:1.2rem; }

  /* GRUPO */
  #grupo { background:var(--gris-claro); }
  .ginn { display:grid; grid-template-columns:1fr 1fr; gap:5rem; align-items:center; }
  .gvis { border-radius:8px; overflow:hidden; height:400px; position:relative; }
  .gvis img { width:100%; height:100%; object-fit:cover; display:block; }
  .gvis-badge { position:absolute; bottom:1.5rem; left:1.5rem; right:1.5rem; background:rgba(11,31,78,0.92); border-radius:4px; padding:1.2rem 1.5rem; display:flex; align-items:center; justify-content:space-between; }
  .gvis-badge h4 { font-size:0.78rem; font-weight:700; color:white; text-transform:uppercase; letter-spacing:0.8px; }
  .gvis-badge span { font-size:0.68rem; color:rgba(255,255,255,0.55); }
  .gfeats { margin-top:2rem; display:grid; gap:1px; background:var(--gris); }
  .gft { background:white; padding:1.5rem 1.8rem; display:flex; gap:1.5rem; align-items:flex-start; transition:all 0.2s; }
  .gft:hover { background:var(--azul); }
  .gft:hover h4,.gft:hover p { color:rgba(255,255,255,0.9)!important; }
  .gft-num { font-family:'Playfair Display',serif; font-size:1.5rem; font-weight:900; color:var(--rojo); min-width:30px; }
  .gft h4 { font-size:0.8rem; font-weight:700; color:var(--azul); margin-bottom:3px; text-transform:uppercase; letter-spacing:0.5px; transition:color 0.2s; }
  .gft p { font-size:0.74rem; color:var(--gris-texto); line-height:1.5; transition:color 0.2s; }

  /* TIENDA */
  #tienda { background:white; }
  .tgrid { display:grid; grid-template-columns:repeat(auto-fit,minmax(190px,1fr)); gap:1.5rem; margin-top:3rem; }
  .tcard { border:1px solid var(--gris); border-radius:4px; overflow:hidden; transition:all 0.3s; }
  .tcard:hover { box-shadow:var(--sombra-hover); transform:translateY(-4px); }
  .timg { height:140px; overflow:hidden; }
  .timg img { width:100%; height:100%; object-fit:cover; display:block; transition:transform 0.4s; }
  .tcard:hover .timg img { transform:scale(1.06); }
  .tinf { padding:1.3rem; }
  .tcat { font-size:0.58rem; font-weight:700; color:var(--rojo); text-transform:uppercase; letter-spacing:1.5px; margin-bottom:4px; }
  .tinf h3 { font-size:0.9rem; font-weight:700; color:var(--azul); margin-bottom:0.5rem; }
  .tprc { font-family:'Playfair Display',serif; font-size:1.1rem; font-weight:900; color:var(--azul); margin-bottom:0.8rem; }
  .tbtn { display:block; text-align:center; background:var(--azul); color:white; padding:9px; border-radius:3px; font-size:0.65rem; font-weight:700; text-transform:uppercase; letter-spacing:1px; border:none; cursor:pointer; font-family:'Inter',sans-serif; transition:background 0.2s; width:100%; }
  .tbtn:hover { background:var(--rojo); }

  /* PERFIL */
  #perfil { background:var(--gris-claro); }
  .pinn { display:grid; grid-template-columns:260px 1fr; gap:2.5rem; margin-top:3rem; }
  .psb { background:white; border-radius:4px; padding:2rem; border:1px solid var(--gris); height:fit-content; }
  .pav { width:80px; height:80px; border-radius:4px; overflow:hidden; margin-bottom:1.2rem; }
  .pav img { width:100%; height:100%; object-fit:cover; display:block; }
  .psb h3 { font-size:0.93rem; font-weight:700; color:var(--azul); margin-bottom:3px; }
  .psb p { color:var(--gris-texto); font-size:0.73rem; margin-bottom:1.5rem; }
  .pnav a { display:block; padding:9px 12px; border-radius:3px; color:var(--gris-texto); text-decoration:none; font-size:0.72rem; font-weight:600; margin-bottom:2px; transition:all 0.2s; text-transform:uppercase; letter-spacing:0.5px; }
  .pnav a:hover,.pnav a.act { background:var(--azul); color:white; }
  .pmain { display:grid; gap:1.5rem; }
  .pcard { background:white; border-radius:4px; padding:2rem; border:1px solid var(--gris); }
  .pcard h4 { font-size:0.68rem; font-weight:700; color:var(--azul); margin-bottom:1.2rem; text-transform:uppercase; letter-spacing:1.5px; padding-bottom:0.8rem; border-bottom:2px solid var(--gris-claro); }
  .pcard p { color:var(--gris-texto); font-size:0.82rem; line-height:1.7; }
  .minis { display:flex; gap:1rem; flex-wrap:wrap; }
  .mini { border:1px solid var(--gris); border-radius:4px; overflow:hidden; width:90px; }
  .mini-img { height:65px; overflow:hidden; }
  .mini-img img { width:100%; height:100%; object-fit:cover; display:block; }
  .mini p { font-size:0.65rem; font-weight:700; color:var(--azul); text-transform:uppercase; text-align:center; padding:5px; }

  /* FOOTER */
  footer { background:#070e22; padding:4rem 3rem 2rem; }
  .footer-inner { max-width:1200px; margin:0 auto; }
  .footer-top { display:grid; grid-template-columns:1.5fr 1fr 1fr 1fr; gap:3rem; margin-bottom:3rem; }
  .flogo { font-family:'Playfair Display',serif; font-size:1.2rem; font-weight:900; color:white; letter-spacing:2px; text-transform:uppercase; margin-bottom:0.8rem; }
  .flogo span { color:var(--rojo); }
  .fdesc { color:rgba(255,255,255,0.35); font-size:0.76rem; line-height:1.8; font-weight:300; }
  .fcol h5 { font-size:0.62rem; font-weight:700; color:rgba(255,255,255,0.5); text-transform:uppercase; letter-spacing:2px; margin-bottom:1.2rem; }
  .fcol a { display:block; color:rgba(255,255,255,0.4); text-decoration:none; font-size:0.76rem; margin-bottom:0.7rem; transition:color 0.2s; }
  .fcol a:hover { color:white; }
  .footer-bottom { display:flex; align-items:center; justify-content:space-between; padding-top:2rem; border-top:1px solid rgba(255,255,255,0.07); }
  .footer-bottom small { color:rgba(255,255,255,0.2); font-size:0.68rem; }
  .red-line { width:32px; height:2px; background:var(--rojo); }

  /* TOAST */
  .toast { position:fixed; bottom:2rem; right:2rem; z-index:9999; background:var(--azul); color:white; padding:14px 24px; border-radius:4px; font-weight:700; font-size:0.75rem; text-transform:uppercase; letter-spacing:1px; border-left:3px solid var(--rojo); box-shadow:var(--sombra-hover); transform:translateY(100px); opacity:0; transition:all 0.4s; }
  .toast.show { transform:translateY(0); opacity:1; }

  @media(max-width:900px){
    .nav-links{display:none;}
    nav{padding:0 1.5rem;}
    .hero-inner,.citas-inner,.hinn,.vinn,.einn,.sinn,.ginn,.pinn,.again,.doctores-intro,.footer-top{grid-template-columns:1fr;}
    section{padding:4rem 1.5rem;}
    .frow{grid-template-columns:1fr;}
    .hero-photo{height:280px;}
    .hvis-accent{display:none;}
  }
</style>

<style>
/* MODAL LOGIN */
.modal-overlay { display:none; position:fixed; inset:0; background:rgba(7,14,34,0.85); z-index:5000; align-items:center; justify-content:center; }
.modal-overlay.show { display:flex; }
.mbox { background:white; border-radius:6px; width:100%; max-width:420px; overflow:hidden; box-shadow:0 24px 80px rgba(0,0,0,0.35); }
.mbox-header { background:var(--azul); padding:2rem 2.2rem 1.5rem; }
.mbox-header h3 { font-family:'Playfair Display',serif; font-size:1.4rem; font-weight:900; color:white; margin-bottom:3px; }
.mbox-header p { font-size:0.72rem; color:rgba(255,255,255,0.5); }
.mbox-body { padding:2rem 2.2rem; }
.mbox-tabs { display:flex; gap:0; margin-bottom:1.8rem; border:1px solid var(--gris); border-radius:4px; overflow:hidden; }
.mtab { flex:1; padding:9px; text-align:center; font-size:0.68rem; font-weight:700; text-transform:uppercase; letter-spacing:1px; cursor:pointer; border:none; background:white; color:var(--gris-texto); font-family:'Inter',sans-serif; transition:all 0.2s; }
.mtab.active { background:var(--azul); color:white; }
.mfield { display:flex; flex-direction:column; gap:5px; margin-bottom:1rem; }
.mfield label { font-size:0.63rem; font-weight:700; color:var(--gris-texto); text-transform:uppercase; letter-spacing:1px; }
.mfield input { padding:11px 14px; border:1px solid var(--gris); border-radius:4px; font-family:'Inter',sans-serif; font-size:0.88rem; color:var(--azul); outline:none; transition:border-color 0.2s; }
.mfield input:focus { border-color:var(--rojo); }
.mbtn { width:100%; padding:13px; background:var(--rojo); color:white; border:none; border-radius:4px; font-weight:700; font-size:0.75rem; cursor:pointer; font-family:'Inter',sans-serif; text-transform:uppercase; letter-spacing:1px; margin-top:0.5rem; transition:background 0.2s; }
.mbtn:hover { background:var(--rojo-light); }
.mclose { position:absolute; top:1.2rem; right:1.2rem; background:rgba(255,255,255,0.15); border:none; color:white; width:30px; height:30px; border-radius:50%; cursor:pointer; font-size:1rem; display:flex; align-items:center; justify-content:center; }

/* ADOPCION DETALLE */
#adopcion-detalle { display:none; background:var(--gris-claro); }
.again { display:grid; grid-template-columns:repeat(auto-fit,minmax(200px,1fr)); gap:1.5rem; margin-top:2.5rem; }

/* COMUNIDAD PORTAL */
#comunidad-portal { display:none; background:var(--gris-claro); }
.ev-grid { display:grid; grid-template-columns:repeat(auto-fit,minmax(300px,1fr)); gap:1.5rem; margin-top:2rem; }
.ev-card { background:white; border-radius:4px; padding:1.8rem; border:1px solid var(--gris); border-left:4px solid var(--rojo); }
.ev-fecha { font-size:0.62rem; font-weight:700; color:var(--rojo); text-transform:uppercase; letter-spacing:1.5px; margin-bottom:0.4rem; }
.ev-card h4 { font-size:0.92rem; font-weight:700; color:var(--azul); margin-bottom:0.4rem; }
.ev-card p { font-size:0.78rem; color:var(--gris-texto); line-height:1.6; }
.ev-tag { display:inline-block; margin-top:0.8rem; background:var(--azul); color:white; font-size:0.58rem; font-weight:700; text-transform:uppercase; letter-spacing:1px; padding:3px 10px; border-radius:2px; }

/* VOLUNTARIO FORM DETALLADO */
#vol-form-detallado { display:none; background:var(--azul); }

/* NAV SESION */
.nav-sesion-btn { background:var(--rojo)!important; color:white!important; border-radius:4px!important; padding:7px 15px!important; font-weight:700!important; cursor:pointer; border:none!important; font-family:'Inter',sans-serif; font-size:0.68rem; text-transform:uppercase; letter-spacing:0.8px; }
.nav-sesion-btn:hover { background:var(--rojo-light)!important; }
.nav-user-chip { display:flex; align-items:center; gap:8px; background:rgba(255,255,255,0.1); border-radius:4px; padding:5px 12px; }
.nav-user-chip span { font-size:0.68rem; font-weight:700; color:white; text-transform:uppercase; letter-spacing:0.5px; }
.nav-user-chip button { background:none; border:none; color:rgba(255,255,255,0.5); font-size:0.65rem; cursor:pointer; font-family:'Inter',sans-serif; font-weight:700; text-transform:uppercase; }
</style>
</head>
<body>

<div class="toast" id="t">Solicitud enviada correctamente</div>

<!-- MODAL LOGIN / REGISTRO -->
<div class="modal-overlay" id="modal-login">
  <div class="mbox" style="position:relative">
    <div class="mbox-header">
      <button class="mclose" onclick="cerrarLogin()">&#x2715;</button>
      <h3>HUELLITA<span style="color:var(--rojo)">.DATA</span></h3>
      <p>Accede o crea una cuenta para continuar</p>
    </div>
    <div class="mbox-body">
      <div class="mbox-tabs">
        <button class="mtab active" id="tab-login" onclick="switchTab('login')">Iniciar sesion</button>
        <button class="mtab" id="tab-reg" onclick="switchTab('registro')">Registrarse</button>
      </div>
      <!-- LOGIN -->
      <div id="panel-login">
        <div class="mfield"><label>Correo electronico</label><input type="email" id="l-email" placeholder="tu@correo.com"></div>
        <div class="mfield"><label>Contrasena</label><input type="password" id="l-pass" placeholder="••••••••"></div>
        <button class="mbtn" onclick="iniciarSesion()">Entrar</button>
        <p style="text-align:center;font-size:0.7rem;color:var(--gris-texto);margin-top:1rem">¿No tienes cuenta? <a href="#" onclick="switchTab('registro');return false" style="color:var(--rojo);font-weight:700">Registrate aqui</a></p>
      </div>
      <!-- REGISTRO -->
      <div id="panel-registro" style="display:none">
        <div style="display:grid;grid-template-columns:1fr 1fr;gap:0.8rem">
          <div class="mfield"><label>Nombre</label><input type="text" id="r-nombre" placeholder="Tu nombre"></div>
          <div class="mfield"><label>Apellido</label><input type="text" id="r-apellido" placeholder="Tu apellido"></div>
        </div>
        <div class="mfield"><label>Telefono / WhatsApp</label><input type="text" id="r-tel" placeholder="246 000 0000"></div>
        <div class="mfield"><label>Correo electronico</label><input type="email" id="r-email" placeholder="tu@correo.com"></div>
        <div class="mfield"><label>Contrasena</label><input type="password" id="r-pass" placeholder="Minimo 8 caracteres"></div>
        <button class="mbtn" onclick="registrarUsuario()">Crear cuenta</button>
      </div>
    </div>
  </div>
</div>

<!-- NAV -->
<nav>
  <div class="nav-logo">HUELLITA<span>.DATA</span></div>
  <ul class="nav-links">
    <li><a href="#servicios">Servicios</a></li>
    <li><a href="#citas">Citas</a></li>
    <li><a href="#doctores">Doctores</a></li>
    <li><a href="#historia">Historia</a></li>
    <li><a href="#adoptar">Adoptar</a></li>
    <li><a href="#voluntario">Voluntario</a></li>
    <li><a href="#encontrar">Buscar</a></li>
    <li><a href="#fechas">Fechas</a></li>
    <li><a href="#grupo">Comunidad</a></li>
    <li><a href="#tienda">Tienda</a></li>
    <li id="nav-auth-zone">
      <button class="nav-sesion-btn" onclick="abrirLogin()">Iniciar sesion</button>
    </li>
  </ul>
</nav>

<!-- HERO -->
<section id="inicio">
  <div class="hero-line"></div>
  <div class="hero-grid-bg"></div>
  <div class="hero-img-bg"></div>
  <div class="hero-inner">
    <div class="hero-left">
      <div class="hero-eyebrow"><div class="line"></div><span>Clinica Veterinaria</span></div>
      <h1 class="hero-title">
        <span class="light">Bienestar Animal</span>
        <span class="accent">HUELLITA</span>.DATA
      </h1>
      <p class="hero-desc">Plataforma digital integral para el cuidado, seguimiento y bienestar de sus mascotas. Tecnologia al servicio de la vida animal.</p>
      <div class="hero-btns">
        <a href="#citas" class="btn-primary">Agendar Cita</a>
        <a href="#adoptar" class="btn-outline">Ver Adopciones</a>
      </div>
      <div class="hero-stats">
        <div class="hstat"><div class="hstat-num">500+</div><div class="hstat-lbl">Mascotas atendidas</div></div>
        <div class="hstat"><div class="hstat-num">12</div><div class="hstat-lbl">Especialistas</div></div>
        <div class="hstat"><div class="hstat-num">80+</div><div class="hstat-lbl">Adoptados</div></div>
      </div>
    </div>
    <div class="hero-right">
      <div class="hero-photo">
        <img src="https://images.unsplash.com/photo-1559190394-df5a28aab5c5?w=700&q=80" alt="Veterinaria atendiendo a un perro">
        <div class="hero-photo-tag">Atencion Profesional</div>
        <div class="hero-photo-badge">
          <div class="hpb-dot"></div>
          <div class="hpb-text">
            <h4>Doctores disponibles ahora</h4>
            <p>Consultas disponibles hoy — Sin lista de espera</p>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- SERVICIOS -->
<section id="servicios">
  <div class="container">
    <div class="section-eyebrow"><div class="line"></div><span>Servicios Clinicos</span></div>
    <h2 class="section-title">Atencion veterinaria integral</h2>
    <div class="sgrid">
      <div class="sc"><div class="sc-num">01</div><h3>Consulta General</h3><p>Revision completa y diagnostico clinico preciso con seguimiento personalizado.</p></div>
      <div class="sc"><div class="sc-num">02</div><h3>Vacunacion <span class="tag-libre">Gratis</span></h3><p>Programa de inmunizacion con fechas especiales de vacunacion sin costo.</p></div>
      <div class="sc"><div class="sc-num">03</div><h3>Esterilizacion <span class="tag-libre">Gratis</span></h3><p>Campanas periodicas de esterilizacion gratuitas con cita previa.</p></div>
      <div class="sc"><div class="sc-num">04</div><h3>Bano y Estetica</h3><p>Limpieza profesional y acondicionamiento estetico especializado por raza.</p></div>
      <div class="sc"><div class="sc-num">05</div><h3>Salud Dental</h3><p>Limpieza bucal y tratamiento dental especializado para la salud oral.</p></div>
      <div class="sc"><div class="sc-num">06</div><h3>Laboratorio</h3><p>Analisis clinicos con tecnologia avanzada y resultados en tiempo reducido.</p></div>
      <div class="sc"><div class="sc-num">07</div><h3>Urgencias 24h</h3><p>Atencion de emergencias disponible las 24 horas del dia, los 7 dias.</p></div>
      <div class="sc"><div class="sc-num">08</div><h3>Hotel Mascota</h3><p>Hospedaje supervisado y seguro durante sus ausencias o viajes.</p></div>
    </div>
  </div>
</section>

<!-- CITAS -->
<section id="citas">
  <div class="container">
    <div class="citas-inner">
      <div>
        <div class="section-eyebrow"><div class="line"></div><span>Citas en Linea</span></div>
        <h2 class="section-title w">Agenda su cita de forma rapida y sencilla</h2>
        <div style="margin-top:2rem">
          <div class="cfeat"><div class="cfeat-dot"></div><div><h4>Sin tiempos de espera</h4><p>Reserve su cita y llegue a su hora exacta sin formarse.</p></div></div>
          <div class="cfeat"><div class="cfeat-dot"></div><div><h4>Confirmacion inmediata</h4><p>Reciba confirmacion al instante por mensaje o correo.</p></div></div>
          <div class="cfeat"><div class="cfeat-dot"></div><div><h4>Historial clinico digital</h4><p>Acceda al expediente medico completo de su mascota.</p></div></div>
        </div>
      </div>
      <div class="cform">
        <div class="cform-title">Formulario de Cita</div>
        <div class="frow">
          <div class="fg"><label>Nombre del propietario</label><input type="text" id="cita-nombre" placeholder="Nombre completo"></div>
          <div class="fg"><label>Telefono</label><input type="text" id="cita-tel" placeholder="246 000 0000"></div>
        </div>
        <div class="frow">
          <div class="fg"><label>Nombre de la mascota</label><input type="text" id="cita-mascota" placeholder="Nombre"></div>
          <div class="fg"><label>Especie</label><select id="cita-especie"><option>Perro</option><option>Gato</option><option>Conejo</option><option>Ave</option><option>Reptil</option><option>Otro</option></select></div>
        </div>
        <div class="frow">
          <div class="fg"><label>Servicio requerido</label><select id="cita-servicio"><option>Consulta General</option><option>Vacunacion (Gratis)</option><option>Esterilizacion (Gratis)</option><option>Bano y Estetica</option><option>Salud Dental</option><option>Laboratorio</option><option>Urgencia</option></select></div>
          <div class="fg"><label>Fecha</label><input type="date" id="cita-fecha"></div>
        </div>
        <div class="fg"><label>Observaciones</label><textarea id="cita-obs" placeholder="Informacion adicional relevante sobre su mascota..."></textarea></div>
        <button class="btn-f" onclick="enviarCita()">Confirmar Cita</button>
      </div>
    </div>
  </div>
</section>

<!-- DOCTORES -->
<section id="doctores">
  <div class="container">
    <div class="doctores-intro">
      <div>
        <div class="section-eyebrow"><div class="line"></div><span>Equipo Medico</span></div>
        <h2 class="section-title">Especialistas certificados</h2>
        <p class="section-desc">Profesionales con formacion academica de alto nivel y anos de experiencia en medicina veterinaria.</p>
      </div>
      <div class="doctor-hero-img">
        <img src="https://images.unsplash.com/photo-1606425271394-c3ca9aa1fc06?w=700&q=80" alt="Equipo de veterinarios">
      </div>
    </div>
    <div class="dgrid">
      <div class="dc"><div class="dc-img"><img src="https://images.unsplash.com/photo-1612349317150-e413f6a5b16d?w=400&q=80" alt="Dra. Maria Lopez"><div class="dc-img-overlay"></div></div><div class="dc-body"><div class="dc-code">MVZ — 001</div><h3>Dra. Maria Lopez</h3><div class="esp">Medicina General</div><p>8 anos de experiencia en clinica veterinaria, cirugia menor y medicina preventiva.</p><div class="dc-status"><div class="status-dot"></div>Disponible hoy</div></div></div>
      <div class="dc"><div class="dc-img"><img src="https://images.unsplash.com/photo-1559839734-2b71ea197ec2?w=400&q=80" alt="Dr. Carlos Ruiz"><div class="dc-img-overlay"></div></div><div class="dc-body"><div class="dc-code">MVZ — 002</div><h3>Dr. Carlos Ruiz</h3><div class="esp">Felinos y Exoticos</div><p>Especialista en medicina felina y animales exoticos de todas las especies.</p><div class="dc-status"><div class="status-dot"></div>Disponible hoy</div></div></div>
      <div class="dc"><div class="dc-img"><img src="https://images.unsplash.com/photo-1551884831-bbf3cdc6469e?w=400&q=80" alt="Dra. Ana Torres"><div class="dc-img-overlay"></div></div><div class="dc-body"><div class="dc-code">MVZ — 003</div><h3>Dra. Ana Torres</h3><div class="esp">Aves y Reptiles</div><p>Formacion especializada en medicina aviar, herpetologia y pequenos mamiferos.</p><div class="dc-status"><div class="status-dot orange"></div>Disponible manana</div></div></div>
      <div class="dc"><div class="dc-img"><img src="https://images.unsplash.com/photo-1582750433449-648ed127bb54?w=400&q=80" alt="Dr. Luis Perez"><div class="dc-img-overlay"></div></div><div class="dc-body"><div class="dc-code">MVZ — 004</div><h3>Dr. Luis Perez</h3><div class="esp">Laboratorio Clinico</div><p>Diagnostico avanzado, analisis clinicos e interpretacion de imagenologia.</p><div class="dc-status"><div class="status-dot"></div>Disponible hoy</div></div></div>
    </div>
  </div>
</section>

<!-- HISTORIA -->
<section id="historia">
  <div class="container">
    <div class="hinn">
      <div class="hvisual">
        <div class="hvis-main">
          <img src="https://images.unsplash.com/photo-1450778869180-41d0601e046e?w=700&q=80" alt="Historia de la clinica">
          <div class="hvis-main-overlay"></div>
          <div class="hvis-bottom"><div class="hvis-tag">Fundada en</div><div class="hvis-label">Tlaxcala, Mexico — 2018</div></div>
        </div>
        <div class="hvis-accent"><div class="hvis-year">Desde<br>2018</div></div>
      </div>
      <div>
        <div class="section-eyebrow"><div class="line"></div><span>Nuestra Historia</span></div>
        <h2 class="section-title">Una clinica construida con proposito</h2>
        <p class="section-desc">Nacimos de la conviccion de que cada animal merece atencion medica de calidad, sin importar su condicion.</p>
        <div class="divider"></div>
        <div class="tl">
          <div class="tli"><div class="tl-year">2018</div><div><h4>Fundacion</h4><p>Apertura con dos especialistas y la vision de transformar la medicina veterinaria en Tlaxcala.</p></div></div>
          <div class="tli"><div class="tl-year">2020</div><div><h4>Primera campana gratuita</h4><p>Lanzamiento del programa comunitario de esterilizacion y vacunacion sin costo.</p></div></div>
          <div class="tli"><div class="tl-year">2022</div><div><h4>Comunidad digital</h4><p>Creacion de la red de propietarios HUELLITA.DATA con recursos y eventos en linea.</p></div></div>
          <div class="tli"><div class="tl-year">2024</div><div><h4>Plataforma integral</h4><p>Lanzamiento de la plataforma web con citas, tienda, adopciones y expediente digital.</p></div></div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ADOPTAR -->
<section id="adoptar">
  <div class="container">
    <div class="section-eyebrow"><div class="line"></div><span>Programa de Adopcion</span></div>
    <h2 class="section-title">Cada mascota merece un hogar</h2>
    <p class="section-desc">Nuestro programa conecta mascotas en espera con familias responsables y comprometidas. Haz clic en cualquier mascota para ver mas opciones.</p>
    <div class="agrid">
      <div class="acard" onclick="verAdopciones()" style="cursor:pointer"><div class="aimg"><img src="https://images.unsplash.com/photo-1543466835-00a7907e9de1?w=400&q=80" alt="Luna"><div class="atag-img">Hembra</div></div><div class="ainf"><h3>Luna</h3><p>Labrador / 2 anos / Sociable y energetica. Vacunada y desparasitada.</p><div class="alink">Ver mas y adoptar</div></div></div>
      <div class="acard" onclick="verAdopciones()" style="cursor:pointer"><div class="aimg"><img src="https://images.unsplash.com/photo-1514888286974-6c03e2ca1dba?w=400&q=80" alt="Michi"><div class="atag-img">Macho</div></div><div class="ainf"><h3>Michi</h3><p>Mestizo / 1 ano / Tranquilo y adaptable. Esterilizado y con cartilla.</p><div class="alink">Ver mas y adoptar</div></div></div>
      <div class="acard" onclick="verAdopciones()" style="cursor:pointer"><div class="aimg"><img src="https://images.unsplash.com/photo-1585110396000-c9ffd4e4b308?w=400&q=80" alt="Bunny"><div class="atag-img">Hembra</div></div><div class="ainf"><h3>Bunny</h3><p>Conejo / 8 meses / Activa y curiosa. Revision veterinaria completa.</p><div class="alink">Ver mas y adoptar</div></div></div>
      <div class="acard" onclick="verAdopciones()" style="cursor:pointer"><div class="aimg"><img src="https://images.unsplash.com/photo-1587300003388-59208cc962cb?w=400&q=80" alt="Rocky"><div class="atag-img">Macho</div></div><div class="ainf"><h3>Rocky</h3><p>Chihuahua mix / 3 anos / Leal y protector. Apto para familia.</p><div class="alink">Ver mas y adoptar</div></div></div>
      <div class="acard" onclick="verAdopciones()" style="cursor:pointer"><div class="aimg"><img src="https://images.unsplash.com/photo-1548802673-380ab8ebc7b7?w=400&q=80" alt="Nala"><div class="atag-img">Hembra</div></div><div class="ainf"><h3>Nala</h3><p>Siamesa / 4 meses / Carinosa y juguetona. Vacunas al dia.</p><div class="alink">Ver mas y adoptar</div></div></div>
    </div>
  </div>
</section>

<!-- ADOPCION DETALLE (EXPANDIDO) -->
<section id="adopcion-detalle">
  <div class="container">
    <div style="display:flex;align-items:center;justify-content:space-between;flex-wrap:wrap;gap:1rem;margin-bottom:0.5rem">
      <div>
        <div class="section-eyebrow"><div class="line"></div><span>Todas las mascotas disponibles</span></div>
        <h2 class="section-title">Encuentra a tu nuevo companero</h2>
        <p class="section-desc">Tenemos mas de 20 mascotas esperando un hogar. Cada una ha pasado por revision veterinaria completa.</p>
      </div>
      <button onclick="cerrarAdopciones()" style="padding:10px 20px;background:var(--azul);color:white;border:none;border-radius:4px;font-weight:700;font-size:0.72rem;cursor:pointer;font-family:'Inter',sans-serif;text-transform:uppercase;letter-spacing:1px">Cerrar ↑</button>
    </div>
    <div class="again">
      <div class="acard"><div class="aimg"><img src="https://images.unsplash.com/photo-1543466835-00a7907e9de1?w=400&q=80" alt="Luna"><div class="atag-img">Hembra</div></div><div class="ainf"><h3>Luna</h3><p>Labrador / 2 anos / Vacunada</p><button class="alink" onclick="solicitarAdopcion(this,'Luna')" style="border:none;cursor:pointer;width:100%">Solicitar adopcion</button></div></div>
      <div class="acard"><div class="aimg"><img src="https://images.unsplash.com/photo-1514888286974-6c03e2ca1dba?w=400&q=80" alt="Michi"><div class="atag-img">Macho</div></div><div class="ainf"><h3>Michi</h3><p>Gato mestizo / 1 ano / Esterilizado</p><button class="alink" onclick="solicitarAdopcion(this,'Michi')" style="border:none;cursor:pointer;width:100%">Solicitar adopcion</button></div></div>
      <div class="acard"><div class="aimg"><img src="https://images.unsplash.com/photo-1585110396000-c9ffd4e4b308?w=400&q=80" alt="Bunny"><div class="atag-img">Hembra</div></div><div class="ainf"><h3>Bunny</h3><p>Conejo / 8 meses / Activa</p><button class="alink" onclick="solicitarAdopcion(this,'Bunny')" style="border:none;cursor:pointer;width:100%">Solicitar adopcion</button></div></div>
      <div class="acard"><div class="aimg"><img src="https://images.unsplash.com/photo-1587300003388-59208cc962cb?w=400&q=80" alt="Rocky"><div class="atag-img">Macho</div></div><div class="ainf"><h3>Rocky</h3><p>Chihuahua mix / 3 anos / Leal</p><button class="alink" onclick="solicitarAdopcion(this,'Rocky')" style="border:none;cursor:pointer;width:100%">Solicitar adopcion</button></div></div>
      <div class="acard"><div class="aimg"><img src="https://images.unsplash.com/photo-1548802673-380ab8ebc7b7?w=400&q=80" alt="Nala"><div class="atag-img">Hembra</div></div><div class="ainf"><h3>Nala</h3><p>Siamesa / 4 meses / Juguetona</p><button class="alink" onclick="solicitarAdopcion(this,'Nala')" style="border:none;cursor:pointer;width:100%">Solicitar adopcion</button></div></div>
      <div class="acard"><div class="aimg"><img src="https://images.unsplash.com/photo-1548199973-03cce0bbc87b?w=400&q=80" alt="Max"><div class="atag-img">Macho</div></div><div class="ainf"><h3>Max</h3><p>Pastor aleman / 4 anos / Entrenado</p><button class="alink" onclick="solicitarAdopcion(this,'Max')" style="border:none;cursor:pointer;width:100%">Solicitar adopcion</button></div></div>
      <div class="acard"><div class="aimg"><img src="https://images.unsplash.com/photo-1517849845537-4d257902454a?w=400&q=80" alt="Toby"><div class="atag-img">Macho</div></div><div class="ainf"><h3>Toby</h3><p>Beagle / 2 anos / Amigable con ninos</p><button class="alink" onclick="solicitarAdopcion(this,'Toby')" style="border:none;cursor:pointer;width:100%">Solicitar adopcion</button></div></div>
      <div class="acard"><div class="aimg"><img src="https://images.unsplash.com/photo-1573865526739-10659fec3564?w=400&q=80" alt="Perla"><div class="atag-img">Hembra</div></div><div class="ainf"><h3>Perla</h3><p>Gata angora / 3 anos / Tranquila</p><button class="alink" onclick="solicitarAdopcion(this,'Perla')" style="border:none;cursor:pointer;width:100%">Solicitar adopcion</button></div></div>
      <div class="acard"><div class="aimg"><img src="https://images.unsplash.com/photo-1552053831-71594a27632d?w=400&q=80" alt="Coco"><div class="atag-img">Macho</div></div><div class="ainf"><h3>Coco</h3><p>Golden Retriever / 1 ano / Energetico</p><button class="alink" onclick="solicitarAdopcion(this,'Coco')" style="border:none;cursor:pointer;width:100%">Solicitar adopcion</button></div></div>
      <div class="acard"><div class="aimg"><img src="https://images.unsplash.com/photo-1587300003388-59208cc962cb?w=400&q=80" alt="Lola"><div class="atag-img">Hembra</div></div><div class="ainf"><h3>Lola</h3><p>Poodle / 5 anos / Educada</p><button class="alink" onclick="solicitarAdopcion(this,'Lola')" style="border:none;cursor:pointer;width:100%">Solicitar adopcion</button></div></div>
    </div>
  </div>
</section>

<!-- VOLUNTARIO -->
<section id="voluntario">
  <div class="container">
    <div class="vinn">
      <div>
        <div class="section-eyebrow"><div class="line"></div><span>Voluntariado</span></div>
        <h2 class="section-title w">Forme parte de nuestra red de apoyo</h2>
        <p class="section-desc w">Su contribucion marca la diferencia en la vida de cada animal que atendemos.</p>
        <div class="vol-img" style="margin-top:2rem;border-radius:8px;overflow:hidden;height:260px">
          <img src="https://images.unsplash.com/photo-1601758125946-6ec2ef64daf8?w=700&q=80" alt="Voluntarios con mascotas" style="width:100%;height:100%;object-fit:cover;display:block">
        </div>
      </div>
      <div>
        <div class="vlst" style="margin-bottom:2rem">
          <div class="vi"><div class="vi-num">01</div><div><h4>Apoyo clinico</h4><p>Asistencia al equipo medico durante consultas y procedimientos de rutina.</p></div></div>
          <div class="vi"><div class="vi-num">02</div><div><h4>Difusion y comunicacion</h4><p>Promocion de adopciones y campanas en redes sociales y comunidades.</p></div></div>
          <div class="vi"><div class="vi-num">03</div><div><h4>Transporte y logistica</h4><p>Traslado de animales a citas medicas, campanas y eventos.</p></div></div>
          <div class="vi"><div class="vi-num">04</div><div><h4>Hogar temporal</h4><p>Acogida temporal de mascotas en proceso de adopcion o recuperacion.</p></div></div>
        </div>
        <div class="vform">
          <div class="vform-title">Registro de Voluntario — Requiere cuenta activa</div>
          <button class="btn-v" onclick="irVoluntariado()">Registrarme como voluntario</button>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- VOLUNTARIO FORM DETALLADO (aparece tras login) -->
<section id="vol-form-detallado">
  <div class="container">
    <div style="display:flex;align-items:center;justify-content:space-between;flex-wrap:wrap;gap:1rem;margin-bottom:2rem">
      <div>
        <div class="section-eyebrow"><div class="line"></div><span>Voluntariado — Registro Completo</span></div>
        <h2 class="section-title w">Bienvenido, <span id="vol-nombre-usuario">voluntario</span></h2>
        <p class="section-desc w">Complete el formulario para unirse al equipo de voluntarios de HUELLITA.DATA.</p>
      </div>
      <button onclick="cerrarVoluntariado()" style="padding:10px 20px;background:rgba(255,255,255,0.15);color:white;border:none;border-radius:4px;font-weight:700;font-size:0.72rem;cursor:pointer;font-family:'Inter',sans-serif;text-transform:uppercase;letter-spacing:1px">Cerrar ↑</button>
    </div>
    <div style="display:grid;grid-template-columns:1fr 1fr;gap:3rem;align-items:start">
      <div class="vform">
        <div class="vform-title">Informacion personal</div>
        <input type="text" id="vol-tel" placeholder="Telefono / WhatsApp">
        <input type="text" id="vol-edad" placeholder="Edad">
        <input type="text" id="vol-ocupacion" placeholder="Ocupacion o profesion">
        <input type="text" id="vol-colonia" placeholder="Colonia o municipio">
        <select id="vol-area"><option value="">Area de interes</option><option>Apoyo clinico</option><option>Difusion y comunicacion</option><option>Transporte y logistica</option><option>Hogar temporal</option><option>Disponible para cualquier area</option></select>
        <input type="text" id="vol-dias" placeholder="Dias disponibles (Ej: Sabados y domingos)">
        <input type="text" id="vol-horas" placeholder="Horas disponibles por semana">
      </div>
      <div class="vform">
        <div class="vform-title">Experiencia y motivacion</div>
        <input type="text" id="vol-mascotas" placeholder="Tienes mascotas en casa?">
        <input type="text" id="vol-experiencia" placeholder="Experiencia previa con animales (opcional)">
        <input type="text" id="vol-habilidades" placeholder="Habilidades especiales (ej: veterinaria, fotografia...)">
        <input type="text" id="vol-transporte" placeholder="Cuentas con vehiculo propio? (Si / No)">
        <input type="text" id="vol-motivacion" placeholder="Por que quieres ser voluntario?">
        <input type="text" id="vol-emergencia" placeholder="Nombre y telefono de contacto de emergencia">
        <button class="btn-v" onclick="enviarVoluntariado()">Enviar registro completo</button>
      </div>
    </div>
  </div>
</section>

<!-- ENCONTRAR -->
<section id="encontrar">
  <div class="container">
    <div class="einn">
      <div>
        <div class="section-eyebrow"><div class="line"></div><span>Mascotas Perdidas</span></div>
        <h2 class="section-title">Ayuda a reencontrar una mascota</h2>
        <p class="section-desc">Si ha perdido a su mascota, publique su reporte aqui. Nuestra comunidad le ayudara a traves de nuestra red de contactos y difusion activa.</p>
        <div class="e-img">
          <img src="https://images.unsplash.com/photo-1530281700549-e82e7bf110d6?w=700&q=80" alt="Mascota perdida">
        </div>
      </div>
      <div class="eform">
        <div class="eform-title">Reporte de Mascota Perdida</div>
        <div style="display:grid;grid-template-columns:1fr 1fr;gap:1rem">
          <div><label>Nombre de la mascota</label><input type="text" id="p-nombre" placeholder="Nombre"></div>
          <div><label>Especie</label><select id="p-especie"><option>Perro</option><option>Gato</option><option>Conejo</option><option>Otro</option></select></div>
        </div>
        <div style="display:grid;grid-template-columns:1fr 1fr;gap:1rem">
          <div><label>Color / descripcion</label><input type="text" id="p-color" placeholder="Ej: cafe con manchas"></div>
          <div><label>Fecha de extravio</label><input type="date" id="p-fecha"></div>
        </div>
        <label>Zona o colonia</label>
        <input type="text" id="p-zona" placeholder="Ej: Centro, San Marcos...">
        <label>Descripcion adicional</label>
        <textarea id="p-desc" placeholder="Senales particulares, collar, microchip..."></textarea>
        <label>Telefono de contacto</label>
        <input type="text" id="p-tel" placeholder="Numero donde puedan localizarle">
        <button class="btn-e" onclick="publicarReporte()">Publicar Reporte</button>
      </div>
    </div>
  </div>
</section>

<!-- SUBIR MASCOTA -->
<section id="subir">
  <div class="container">
    <div class="sinn">
      <div>
        <div class="section-eyebrow"><div class="line"></div><span>Publicar Mascota</span></div>
        <h2 class="section-title">Registre una mascota en adopcion</h2>
        <p class="section-desc">Si conoce a una mascota que necesita un nuevo hogar, publiquela en nuestra plataforma. El equipo revisara la informacion antes de incorporarla al listado oficial.</p>
        <div class="s-img">
          <img src="https://images.unsplash.com/photo-1415369629372-26f2fe60c467?w=700&q=80" alt="Mascota en adopcion">
        </div>
      </div>
      <div class="sform">
        <div class="sform-title">Formulario de Registro</div>
        <label>Nombre de la mascota</label>
        <input type="text" id="sub-nombre" placeholder="Nombre">
        <div style="display:grid;grid-template-columns:1fr 1fr;gap:1rem">
          <div><label>Especie</label><select id="sub-especie" style="width:100%;padding:11px 14px;border:1px solid var(--gris);border-radius:4px;font-family:'Inter',sans-serif;font-size:.88rem;background:white;color:var(--azul);margin-bottom:1rem;outline:none"><option>Perro</option><option>Gato</option><option>Conejo</option><option>Ave</option><option>Otro</option></select></div>
          <div><label>Sexo</label><select id="sub-sexo" style="width:100%;padding:11px 14px;border:1px solid var(--gris);border-radius:4px;font-family:'Inter',sans-serif;font-size:.88rem;background:white;color:var(--azul);margin-bottom:1rem;outline:none"><option>Hembra</option><option>Macho</option></select></div>
        </div>
        <label>Edad aproximada</label>
        <input type="text" id="sub-edad" placeholder="Ej: 2 anos, 4 meses">
        <label>Descripcion</label>
        <textarea id="sub-desc" placeholder="Personalidad, condicion de salud, historial veterinario conocido..."></textarea>
        <label>Telefono de contacto</label>
        <input type="text" id="sub-tel" placeholder="Para coordinar la entrega">
        <label>Fotografia de la mascota</label>
        <div class="uarea" onclick="T('Seleccione una imagen en formato JPG o PNG')">
          <h4>Subir fotografia</h4>
          <p>Haga clic aqui para seleccionar un archivo de imagen</p>
        </div>
        <button class="btn-s" onclick="enviarSubir()">Enviar Registro</button>
      </div>
    </div>
  </div>
</section>

<!-- FECHAS -->
<section id="fechas">
  <div class="container">
    <div class="section-eyebrow"><div class="line"></div><span>Campanas Gratuitas</span></div>
    <h2 class="section-title w">Fechas de atencion sin costo</h2>
    <p class="section-desc w">Servicio medico gratuito para la comunidad. Consulte las proximas fechas y reserve su lugar.</p>
    <div class="fgrid">
      <div class="fcard"><div class="fcard-type">Esterilizacion</div><h3>Campana de Esterilizacion Gratuita</h3><p>Servicio sin costo para perros y gatos. Cita previa obligatoria. Cupo limitado por fecha.</p><ul class="flst"><li>Sabado 24 de mayo <span>09:00 — 14:00</span></li><li>Sabado 7 de junio <span>09:00 — 14:00</span></li><li>Sabado 21 de junio <span>09:00 — 14:00</span></li><li>Sabado 5 de julio <span>09:00 — 14:00</span></li></ul><span class="tag-g">Sin costo</span></div>
      <div class="fcard"><div class="fcard-type">Vacunacion</div><h3>Jornada de Vacunacion Gratuita</h3><p>Vacunas esenciales sin costo. Presente cartilla de vacunacion. Sin cita previa necesaria.</p><ul class="flst"><li>Domingo 25 de mayo <span>10:00 — 15:00</span></li><li>Domingo 8 de junio <span>10:00 — 15:00</span></li><li>Domingo 22 de junio <span>10:00 — 15:00</span></li><li>Domingo 6 de julio <span>10:00 — 15:00</span></li></ul><span class="tag-g">Sin costo</span></div>
      <div class="fcard"><div class="fcard-type">Comunidad</div><h3>Grupo de Socializacion Semanal</h3><p>Encuentros semanales de socializacion para mascotas. Acceso libre para propietarios registrados.</p><ul class="flst"><li>Todos los domingos <span>11:00 — 13:00</span></li><li>Parque Central Tlaxcala <span>Acceso libre</span></li><li>Correa obligatoria <span>Reglamento</span></li><li>Vacunacion al dia <span>Requerido</span></li></ul><span class="tag-g">Sin costo</span></div>
    </div>
  </div>
</section>

<!-- GRUPO -->
<section id="grupo">
  <div class="container">
    <div class="ginn">
      <div>
        <div class="section-eyebrow"><div class="line"></div><span>Comunidad</span></div>
        <h2 class="section-title">Grupo de propietarios HUELLITA.DATA</h2>
        <p class="section-desc">Una comunidad activa de propietarios comprometidos con el bienestar de sus mascotas y el apoyo mutuo entre familias.</p>
        <div class="gfeats">
          <div class="gft"><div class="gft-num">01</div><div><h4>Socializacion semanal gratuita</h4><p>Sesiones presenciales sin costo en entorno controlado y seguro.</p></div></div>
          <div class="gft"><div class="gft-num">02</div><div><h4>Talleres y capacitacion</h4><p>Sesiones sobre alimentacion, conducta, primeros auxilios y cuidado preventivo.</p></div></div>
          <div class="gft"><div class="gft-num">03</div><div><h4>Red de comunicacion</h4><p>Canal oficial para campanas, alertas de mascotas perdidas y actualizaciones clinicas.</p></div></div>
          <div class="gft"><div class="gft-num">04</div><div><h4>Reconocimientos mensuales</h4><p>Programa de reconocimiento para propietarios y mascotas destacados.</p></div></div>
        </div>
      </div>
      <div class="gvis">
        <img src="https://images.unsplash.com/photo-1548199973-03cce0bbc87b?w=700&q=80" alt="Grupo de mascotas en el parque">
        <div class="gvis-badge">
          <div><h4>Grupo Comunitario</h4><span>Acceso gratuito para miembros registrados</span></div>
          <button class="btn-primary" style="white-space:nowrap;font-size:0.68rem;padding:10px 18px" onclick="unirseGrupo()">Unirse</button>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- PORTAL COMUNIDAD (aparece tras login) -->
<section id="comunidad-portal">
  <div class="container">
    <div style="display:flex;align-items:center;justify-content:space-between;flex-wrap:wrap;gap:1rem;margin-bottom:1rem">
      <div>
        <div class="section-eyebrow"><div class="line"></div><span>Portal Comunitario</span></div>
        <h2 class="section-title">Bienvenido al grupo, <span id="com-nombre-usuario">miembro</span></h2>
        <p class="section-desc">Eventos proximos, fechas de campanas y todo lo que pasa en la comunidad HUELLITA.DATA.</p>
      </div>
      <button onclick="cerrarComunidad()" style="padding:10px 20px;background:var(--azul);color:white;border:none;border-radius:4px;font-weight:700;font-size:0.72rem;cursor:pointer;font-family:'Inter',sans-serif;text-transform:uppercase;letter-spacing:1px">Cerrar ↑</button>
    </div>
    <div class="ev-grid">
      <div class="ev-card"><div class="ev-fecha">Domingo 25 de mayo · 10:00 h</div><h4>Jornada de Vacunacion Gratuita</h4><p>Vacunas esenciales sin costo. Parque Central Tlaxcala. Sin cita previa. Trae la cartilla de vacunacion de tu mascota.</p><span class="ev-tag">Gratis</span></div>
      <div class="ev-card"><div class="ev-fecha">Sabado 24 de mayo · 09:00 h</div><h4>Campana de Esterilizacion</h4><p>Cupo limitado. Clinica HUELLITA.DATA. Requiere cita previa. Perros y gatos sin costo. Llama para apartar lugar.</p><span class="ev-tag">Gratis · Cita previa</span></div>
      <div class="ev-card"><div class="ev-fecha">Todos los domingos · 11:00 h</div><h4>Socializacion Semanal</h4><p>Encuentro de mascotas en el Parque Central de Tlaxcala. Ambiente seguro, correa obligatoria. Vacunacion al dia requerida.</p><span class="ev-tag">Semanal</span></div>
      <div class="ev-card"><div class="ev-fecha">Sabado 7 de junio · 10:00 h</div><h4>Taller: Primeros Auxilios para Mascotas</h4><p>Aprende a responder ante emergencias con tu mascota. Impartido por el Dr. Carlos Ruiz. Cupo de 20 personas.</p><span class="ev-tag">Registro requerido</span></div>
      <div class="ev-card"><div class="ev-fecha">Domingo 15 de junio · 09:00 h</div><h4>Feria de Adopcion Comunitaria</h4><p>Mas de 30 mascotas en busca de hogar. Visita, conoce y si conectas, inicia el proceso de adopcion ese mismo dia.</p><span class="ev-tag">Entrada libre</span></div>
      <div class="ev-card"><div class="ev-fecha">Sabado 21 de junio · 11:00 h</div><h4>Charla: Nutricion Canina y Felina</h4><p>La Dra. Maria Lopez explicara los mitos y verdades sobre la alimentacion de perros y gatos. Entrada libre para miembros.</p><span class="ev-tag">Solo miembros</span></div>
    </div>
    <div style="margin-top:2rem;padding:1.5rem;background:white;border-radius:4px;border:1px solid var(--gris)">
      <div style="font-size:0.68rem;font-weight:700;color:var(--azul);text-transform:uppercase;letter-spacing:1.5px;margin-bottom:0.8rem">¿Quieres proponer un evento o actividad?</div>
      <div style="display:flex;gap:1rem;flex-wrap:wrap">
        <input type="text" id="com-propuesta" placeholder="Describe brevemente tu idea de evento..." style="flex:1;min-width:200px;padding:11px 14px;border:1px solid var(--gris);border-radius:4px;font-family:'Inter',sans-serif;font-size:0.88rem;color:var(--azul);outline:none">
        <button onclick="enviarPropuesta()" style="padding:11px 22px;background:var(--rojo);color:white;border:none;border-radius:4px;font-weight:700;font-size:0.72rem;cursor:pointer;font-family:'Inter',sans-serif;text-transform:uppercase;letter-spacing:1px;white-space:nowrap">Enviar propuesta</button>
      </div>
    </div>
  </div>
</section>

<!-- TIENDA -->
<section id="tienda">
  <div class="container">
    <div class="section-eyebrow"><div class="line"></div><span>Tienda en Linea</span></div>
    <h2 class="section-title">Productos para su mascota</h2>
    <p class="section-desc">Articulos seleccionados por nuestro equipo veterinario para garantizar calidad y bienestar.</p>
    <div style="display:flex;gap:1rem;margin-top:2.5rem;flex-wrap:wrap;align-items:center;justify-content:space-between">
      <div style="position:relative;flex:1;min-width:220px">
        <input id="tienda-search" type="text" placeholder="Buscar producto..." oninput="filtrarTienda()" style="width:100%;padding:11px 16px 11px 40px;border:1px solid var(--gris);border-radius:4px;font-family:'Inter',sans-serif;font-size:0.88rem;color:var(--azul);outline:none;transition:border-color 0.2s">
        <div style="position:absolute;left:13px;top:50%;transform:translateY(-50%);font-size:0.8rem;color:var(--gris-texto)">&#9906;</div>
      </div>
      <div style="display:flex;gap:6px;flex-wrap:wrap">
        <button class="filtro-btn active" onclick="filtrarCategoria('Todos',this)">Todos</button>
        <button class="filtro-btn" onclick="filtrarCategoria('Alimentacion',this)">Alimentacion</button>
        <button class="filtro-btn" onclick="filtrarCategoria('Recreacion',this)">Recreacion</button>
        <button class="filtro-btn" onclick="filtrarCategoria('Descanso',this)">Descanso</button>
        <button class="filtro-btn" onclick="filtrarCategoria('Higiene',this)">Higiene</button>
        <button class="filtro-btn" onclick="filtrarCategoria('Salud',this)">Salud</button>
      </div>
      <button onclick="abrirCarrito()" style="position:relative;padding:11px 20px;background:var(--azul);color:white;border:none;border-radius:4px;font-family:'Inter',sans-serif;font-size:0.78rem;font-weight:700;cursor:pointer;text-transform:uppercase;letter-spacing:1px;white-space:nowrap">
        Ver carrito
        <span id="carrito-count" style="position:absolute;top:-6px;right:-6px;background:var(--rojo);color:white;border-radius:50%;width:20px;height:20px;font-size:0.6rem;font-weight:900;display:flex;align-items:center;justify-content:center">0</span>
      </button>
    </div>
    <div id="tienda-grid" class="tgrid" style="margin-top:1.5rem">
      <div class="tcard" data-cat="Alimentacion" data-nombre="Galletas Naturales"><div class="timg"><img src="https://images.unsplash.com/photo-1582798358481-d199fb7347bb?w=400&q=80" alt="Snacks"></div><div class="tinf"><div class="tcat">Alimentacion</div><h3>Galletas Naturales</h3><div style="font-size:0.72rem;color:var(--gris-texto);margin-bottom:6px;line-height:1.5">Snacks 100% naturales sin conservadores. Ideales como premio diario.</div><div style="display:flex;gap:2px;margin-bottom:6px">⭐⭐⭐⭐⭐ <span style="font-size:0.65rem;color:var(--gris-texto);margin-left:4px">(48 resenas)</span></div><div style="font-size:0.68rem;color:#16a34a;font-weight:700;margin-bottom:6px">Stock: 42 unidades</div><div class="tprc">$85.00</div><button class="tbtn" onclick="agregarCarrito('Galletas Naturales',85,'Alimentacion')">Agregar al carrito</button></div></div>
      <div class="tcard" data-cat="Alimentacion" data-nombre="Croquetas Premium"><div class="timg"><img src="https://images.unsplash.com/photo-1601758174114-e711c0cbaa69?w=400&q=80" alt="Croquetas"></div><div class="tinf"><div class="tcat">Alimentacion</div><h3>Croquetas Premium</h3><div style="font-size:0.72rem;color:var(--gris-texto);margin-bottom:6px;line-height:1.5">Formula balanceada con proteinas, vitaminas y minerales esenciales.</div><div style="display:flex;gap:2px;margin-bottom:6px">⭐⭐⭐⭐⭐ <span style="font-size:0.65rem;color:var(--gris-texto);margin-left:4px">(92 resenas)</span></div><div style="font-size:0.68rem;color:#16a34a;font-weight:700;margin-bottom:6px">Stock: 18 unidades</div><div class="tprc">$320.00</div><button class="tbtn" onclick="agregarCarrito('Croquetas Premium',320,'Alimentacion')">Agregar al carrito</button></div></div>
      <div class="tcard" data-cat="Recreacion" data-nombre="Set de Juguetes"><div class="timg"><img src="https://images.unsplash.com/photo-1535930891776-0c2dfb7fda1a?w=400&q=80" alt="Juguetes"></div><div class="tinf"><div class="tcat">Recreacion</div><h3>Set de Juguetes</h3><div style="font-size:0.72rem;color:var(--gris-texto);margin-bottom:6px;line-height:1.5">Set de 5 juguetes interactivos de diferentes texturas. Estimula mente y cuerpo.</div><div style="display:flex;gap:2px;margin-bottom:6px">⭐⭐⭐⭐ <span style="font-size:0.65rem;color:var(--gris-texto);margin-left:4px">(31 resenas)</span></div><div style="font-size:0.68rem;color:#16a34a;font-weight:700;margin-bottom:6px">Stock: 30 unidades</div><div class="tprc">$150.00</div><button class="tbtn" onclick="agregarCarrito('Set de Juguetes',150,'Recreacion')">Agregar al carrito</button></div></div>
      <div class="tcard" data-cat="Descanso" data-nombre="Cama Ortopedica L"><div class="timg"><img src="https://images.unsplash.com/photo-1591946614720-90a587da4a36?w=400&q=80" alt="Cama"></div><div class="tinf"><div class="tcat">Descanso</div><h3>Cama Ortopedica L</h3><div style="font-size:0.72rem;color:var(--gris-texto);margin-bottom:6px;line-height:1.5">Cama con espuma de memoria para proteger articulaciones. Funda lavable.</div><div style="display:flex;gap:2px;margin-bottom:6px">⭐⭐⭐⭐⭐ <span style="font-size:0.65rem;color:var(--gris-texto);margin-left:4px">(17 resenas)</span></div><div style="font-size:0.68rem;color:#f59e0b;font-weight:700;margin-bottom:6px">Stock: 7 unidades — Pocas</div><div class="tprc">$450.00</div><button class="tbtn" onclick="agregarCarrito('Cama Ortopedica L',450,'Descanso')">Agregar al carrito</button></div></div>
      <div class="tcard" data-cat="Higiene" data-nombre="Kit de Grooming"><div class="timg"><img src="https://images.unsplash.com/photo-1516734212186-a967f81ad0d7?w=400&q=80" alt="Grooming"></div><div class="tinf"><div class="tcat">Higiene</div><h3>Kit de Grooming</h3><div style="font-size:0.72rem;color:var(--gris-texto);margin-bottom:6px;line-height:1.5">Incluye cepillo, cortaunas, peine y shampoo natural. Todo en casa.</div><div style="display:flex;gap:2px;margin-bottom:6px">⭐⭐⭐⭐ <span style="font-size:0.65rem;color:var(--gris-texto);margin-left:4px">(25 resenas)</span></div><div style="font-size:0.68rem;color:#16a34a;font-weight:700;margin-bottom:6px">Stock: 15 unidades</div><div class="tprc">$280.00</div><button class="tbtn" onclick="agregarCarrito('Kit de Grooming',280,'Higiene')">Agregar al carrito</button></div></div>
      <div class="tcard" data-cat="Salud" data-nombre="Suplemento Canino"><div class="timg"><img src="https://images.unsplash.com/photo-1587300003388-59208cc962cb?w=400&q=80" alt="Vitaminas"></div><div class="tinf"><div class="tcat">Salud</div><h3>Suplemento Canino</h3><div style="font-size:0.72rem;color:var(--gris-texto);margin-bottom:6px;line-height:1.5">Vitaminas A, D, E y Omega 3. Fortalece sistema inmune, piel y pelaje.</div><div style="display:flex;gap:2px;margin-bottom:6px">⭐⭐⭐⭐⭐ <span style="font-size:0.65rem;color:var(--gris-texto);margin-left:4px">(63 resenas)</span></div><div style="font-size:0.68rem;color:#dc2626;font-weight:700;margin-bottom:6px">Stock: 4 unidades — Ultimas</div><div class="tprc">$195.00</div><button class="tbtn" onclick="agregarCarrito('Suplemento Canino',195,'Salud')">Agregar al carrito</button></div></div>
    </div>
    <div id="no-resultados" style="display:none;text-align:center;padding:3rem;color:var(--gris-texto);font-size:0.9rem">No se encontraron productos con ese filtro.</div>
  </div>
</section>

<!-- MODAL CARRITO -->
<div id="modal-carrito" style="display:none;position:fixed;inset:0;background:rgba(11,31,78,0.8);z-index:4000;align-items:flex-start;justify-content:flex-end">
  <div style="background:white;height:100%;width:100%;max-width:420px;display:flex;flex-direction:column;box-shadow:-8px 0 40px rgba(0,0,0,0.2)">
    <div style="background:var(--azul);padding:1.3rem 1.8rem;display:flex;align-items:center;justify-content:space-between;flex-shrink:0">
      <div><div style="font-size:0.62rem;font-weight:700;color:rgba(255,255,255,0.5);text-transform:uppercase;letter-spacing:2px;margin-bottom:2px">Mi carrito</div><div style="font-family:'Playfair Display',serif;font-size:1.1rem;font-weight:900;color:white">Resumen de compra</div></div>
      <button onclick="cerrarCarrito()" style="background:rgba(255,255,255,0.1);border:none;color:white;width:32px;height:32px;border-radius:50%;cursor:pointer;font-size:1.1rem;display:flex;align-items:center;justify-content:center">&#x2715;</button>
    </div>
    <div id="carrito-items" style="flex:1;overflow-y:auto;padding:1.5rem"></div>
    <div style="border-top:2px solid var(--gris-claro);padding:1.5rem;flex-shrink:0">
      <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:1.2rem">
        <span style="font-size:0.72rem;font-weight:700;color:var(--gris-texto);text-transform:uppercase;letter-spacing:1px">Total a pagar</span>
        <span id="carrito-total" style="font-family:'Playfair Display',serif;font-size:1.5rem;font-weight:900;color:var(--azul)">$0.00</span>
      </div>
      <div style="margin-bottom:1.2rem">
        <div style="font-size:0.65rem;font-weight:700;color:var(--azul);text-transform:uppercase;letter-spacing:1px;margin-bottom:0.8rem">Metodo de pago</div>
        <div style="display:grid;grid-template-columns:1fr 1fr 1fr;gap:6px">
          <label style="cursor:pointer"><input type="radio" name="pago" value="tarjeta" style="display:none" onchange="selPago(this)"><div class="pago-opt" style="border:2px solid var(--gris);border-radius:6px;padding:10px 6px;text-align:center;transition:all 0.2s"><div style="font-size:1.2rem">&#x1F4B3;</div><div style="font-size:0.6rem;font-weight:700;color:var(--azul);text-transform:uppercase;letter-spacing:0.5px;margin-top:3px">Tarjeta</div></div></label>
          <label style="cursor:pointer"><input type="radio" name="pago" value="transferencia" style="display:none" onchange="selPago(this)"><div class="pago-opt" style="border:2px solid var(--gris);border-radius:6px;padding:10px 6px;text-align:center;transition:all 0.2s"><div style="font-size:1.2rem">&#x1F3E6;</div><div style="font-size:0.6rem;font-weight:700;color:var(--azul);text-transform:uppercase;letter-spacing:0.5px;margin-top:3px">Transferencia</div></div></label>
          <label style="cursor:pointer"><input type="radio" name="pago" value="efectivo" style="display:none" onchange="selPago(this)"><div class="pago-opt" style="border:2px solid var(--gris);border-radius:6px;padding:10px 6px;text-align:center;transition:all 0.2s"><div style="font-size:1.2rem">&#x1F4B5;</div><div style="font-size:0.6rem;font-weight:700;color:var(--azul);text-transform:uppercase;letter-spacing:0.5px;margin-top:3px">Efectivo</div></div></label>
        </div>
      </div>
      <div id="datos-tarjeta" style="display:none;margin-bottom:1rem"><input type="text" placeholder="Numero de tarjeta" maxlength="19" oninput="fmtCard(this)" style="width:100%;padding:10px 14px;border:1px solid var(--gris);border-radius:4px;font-family:'Inter',sans-serif;font-size:0.85rem;color:var(--azul);outline:none;margin-bottom:8px"><div style="display:grid;grid-template-columns:1fr 1fr;gap:8px"><input type="text" placeholder="MM/AA" maxlength="5" style="padding:10px 14px;border:1px solid var(--gris);border-radius:4px;font-family:'Inter',sans-serif;font-size:0.85rem;color:var(--azul);outline:none"><input type="text" placeholder="CVV" maxlength="3" style="padding:10px 14px;border:1px solid var(--gris);border-radius:4px;font-family:'Inter',sans-serif;font-size:0.85rem;color:var(--azul);outline:none"></div></div>
      <div id="datos-transferencia" style="display:none;margin-bottom:1rem;background:var(--gris-claro);border-radius:6px;padding:1rem"><div style="font-size:0.65rem;font-weight:700;color:var(--azul);text-transform:uppercase;letter-spacing:1px;margin-bottom:0.6rem">Datos bancarios</div><div style="font-size:0.78rem;color:var(--azul);line-height:1.8">Banco: <strong>Santander</strong><br>Cuenta: <strong>6551 1413 847</strong><br>CLABE: <strong>0148 3065 5114 1384 79</strong><br>Beneficiario: <strong>HUELLITA.DATA</strong></div></div>
      <div id="datos-efectivo" style="display:none;margin-bottom:1rem;background:var(--gris-claro);border-radius:6px;padding:1rem"><div style="font-size:0.65rem;font-weight:700;color:var(--azul);text-transform:uppercase;letter-spacing:1px;margin-bottom:0.6rem">Pago en sucursal</div><div style="font-size:0.78rem;color:var(--azul);line-height:1.8">Presente su pedido en recepcion y pague en efectivo al recoger su producto.</div></div>
      <button onclick="finalizarCompra()" style="width:100%;padding:14px;background:var(--rojo);color:white;border:none;border-radius:4px;font-weight:700;font-size:0.78rem;cursor:pointer;text-transform:uppercase;letter-spacing:1px;font-family:'Inter',sans-serif;transition:background 0.2s">Confirmar pedido</button>
    </div>
  </div>
</div>

<!-- FOOTER -->
<footer>
  <div class="footer-inner">
    <div class="footer-top">
      <div>
        <div class="flogo">HUELLITA<span>.DATA</span></div>
        <p class="fdesc">Clinica veterinaria comprometida con el bienestar animal y la innovacion en medicina veterinaria. Tlaxcala, Mexico.</p>
      </div>
      <div class="fcol"><h5>Servicios</h5><a href="#servicios">Consulta General</a><a href="#servicios">Vacunacion</a><a href="#servicios">Esterilizacion</a><a href="#servicios">Laboratorio</a><a href="#servicios">Urgencias</a></div>
      <div class="fcol"><h5>Comunidad</h5><a href="#adoptar">Adopciones</a><a href="#voluntario">Voluntariado</a><a href="#encontrar">Mascotas perdidas</a><a href="#grupo">Grupo de socializacion</a><a href="#fechas">Campanas gratuitas</a></div>
      <div class="fcol"><h5>Clinica</h5><a href="#doctores">Equipo medico</a><a href="#historia">Nuestra historia</a><a href="#tienda">Tienda</a><a href="#citas">Agendar Cita</a><a href="#" onclick="abrirLogin();return false">Iniciar sesion</a></div>
    </div>
    <div class="footer-bottom">
      <small>© 2026 HUELLITA.DATA — Clinica Veterinaria. Todos los derechos reservados. ExpoCiencias Tlaxcala 2026.</small>
      <div class="red-line"></div>
    </div>
  </div>
</footer>

<style>
  .filtro-btn { padding:8px 16px;border:1px solid var(--gris);border-radius:4px;background:white;color:var(--gris-texto);font-family:'Inter',sans-serif;font-size:0.7rem;font-weight:700;text-transform:uppercase;letter-spacing:0.8px;cursor:pointer;transition:all 0.2s; }
  .filtro-btn:hover { border-color:var(--azul);color:var(--azul); }
  .filtro-btn.active { background:var(--azul);color:white;border-color:var(--azul); }
  .pago-opt.selected { border-color:var(--rojo)!important;background:rgba(192,21,42,0.05); }
</style>

<script>
// ======= ESTADO =======
let usuarioActual = null;
let pedidoLoginPara = null;
let carrito = [];

// ======= TOAST =======
function T(msg) {
  const el = document.getElementById('t');
  el.textContent = msg;
  el.classList.add('show');
  setTimeout(() => el.classList.remove('show'), 3500);
}

// ======= MODAL LOGIN =======
function abrirLogin(para) {
  pedidoLoginPara = para || null;
  document.getElementById('modal-login').classList.add('show');
}
function cerrarLogin() {
  document.getElementById('modal-login').classList.remove('show');
}
function switchTab(tab) {
  document.getElementById('tab-login').classList.toggle('active', tab==='login');
  document.getElementById('tab-reg').classList.toggle('active', tab==='registro');
  document.getElementById('panel-login').style.display = tab==='login' ? 'block' : 'none';
  document.getElementById('panel-registro').style.display = tab==='registro' ? 'block' : 'none';
}

function iniciarSesion() {
  const email = document.getElementById('l-email').value.trim();
  const pass = document.getElementById('l-pass').value.trim();
  if(!email || !pass) { T('Por favor completa todos los campos'); return; }
  const nombre = email.split('@')[0].replace(/[^a-zA-Z]/g,' ').trim() || 'Usuario';
  usuarioActual = { nombre: nombre.charAt(0).toUpperCase() + nombre.slice(1), email };
  cerrarLogin();
  actualizarNavUsuario();
  T('Sesion iniciada correctamente. Bienvenido, ' + usuarioActual.nombre);
  if(pedidoLoginPara === 'voluntariado') mostrarVoluntariado();
  else if(pedidoLoginPara === 'comunidad') mostrarComunidad();
  else if(pedidoLoginPara === 'adopcion') document.getElementById('adopcion-detalle').scrollIntoView({behavior:'smooth'});
  pedidoLoginPara = null;
}

function registrarUsuario() {
  const n = document.getElementById('r-nombre').value.trim();
  const a = document.getElementById('r-apellido').value.trim();
  const t = document.getElementById('r-tel').value.trim();
  const e = document.getElementById('r-email').value.trim();
  const p = document.getElementById('r-pass').value.trim();
  if(!n||!a||!t||!e||!p) { T('Por favor completa todos los campos'); return; }
  usuarioActual = { nombre: n + ' ' + a, email: e };
  cerrarLogin();
  actualizarNavUsuario();
  T('Cuenta creada correctamente. Bienvenido, ' + n);
  if(pedidoLoginPara === 'voluntariado') mostrarVoluntariado();
  else if(pedidoLoginPara === 'comunidad') mostrarComunidad();
  else if(pedidoLoginPara === 'adopcion') document.getElementById('adopcion-detalle').scrollIntoView({behavior:'smooth'});
  pedidoLoginPara = null;
}

function cerrarSesion() {
  usuarioActual = null;
  actualizarNavUsuario();
  document.getElementById('vol-form-detallado').style.display = 'none';
  document.getElementById('comunidad-portal').style.display = 'none';
  T('Sesion cerrada correctamente');
}

function actualizarNavUsuario() {
  const zona = document.getElementById('nav-auth-zone');
  if(usuarioActual) {
    zona.innerHTML = '<div class="nav-user-chip"><span>' + usuarioActual.nombre.split(' ')[0] + '</span><button onclick="cerrarSesion()">Salir</button></div>';
  } else {
    zona.innerHTML = '<button class="nav-sesion-btn" onclick="abrirLogin()">Iniciar sesion</button>';
  }
}

// ======= CITAS =======
function enviarCita() {
  const n = document.getElementById('cita-nombre').value.trim();
  const t = document.getElementById('cita-tel').value.trim();
  const m = document.getElementById('cita-mascota').value.trim();
  if(!n||!t||!m) { T('Por favor completa nombre, telefono y mascota'); return; }
  T('¡Cita agendada! Te contactaremos pronto para confirmar.');
  document.getElementById('cita-nombre').value='';
  document.getElementById('cita-tel').value='';
  document.getElementById('cita-mascota').value='';
  document.getElementById('cita-obs').value='';
}

// ======= ADOPCIONES =======
function verAdopciones() {
  const det = document.getElementById('adopcion-detalle');
  det.style.display = 'block';
  setTimeout(() => det.scrollIntoView({behavior:'smooth'}), 50);
}
function cerrarAdopciones() {
  document.getElementById('adopcion-detalle').style.display = 'none';
  document.getElementById('adoptar').scrollIntoView({behavior:'smooth'});
}
function solicitarAdopcion(btn, nombre) {
  if(!usuarioActual) {
    pedidoLoginPara = 'adopcion';
    abrirLogin('adopcion');
    T('Inicia sesion para solicitar adopcion');
    return;
  }
  btn.textContent = '✓ Solicitud enviada';
  btn.style.background = '#22c55e';
  btn.disabled = true;
  T('Tu solicitud de adopcion para ' + nombre + ' fue enviada. Te contactaremos pronto.');
}

// ======= VOLUNTARIADO =======
function irVoluntariado() {
  if(!usuarioActual) {
    pedidoLoginPara = 'voluntariado';
    abrirLogin('voluntariado');
    return;
  }
  mostrarVoluntariado();
}
function mostrarVoluntariado() {
  document.getElementById('vol-nombre-usuario').textContent = usuarioActual.nombre;
  const sec = document.getElementById('vol-form-detallado');
  sec.style.display = 'block';
  setTimeout(() => sec.scrollIntoView({behavior:'smooth'}), 50);
}
function cerrarVoluntariado() {
  document.getElementById('vol-form-detallado').style.display = 'none';
  document.getElementById('voluntario').scrollIntoView({behavior:'smooth'});
}
function enviarVoluntariado() {
  const tel = document.getElementById('vol-tel').value.trim();
  const area = document.getElementById('vol-area').value;
  if(!tel||!area) { T('Por favor completa al menos telefono y area de interes'); return; }
  T('¡Gracias ' + usuarioActual.nombre + '! Tu registro como voluntario fue enviado. Te contactaremos pronto.');
  cerrarVoluntariado();
}

// ======= MASCOTAS PERDIDAS =======
function publicarReporte() {
  const n = document.getElementById('p-nombre').value.trim();
  const t = document.getElementById('p-tel').value.trim();
  const z = document.getElementById('p-zona').value.trim();
  if(!n||!t||!z) { T('Por favor completa nombre, zona y telefono de contacto'); return; }
  T('Reporte publicado correctamente. La comunidad ya puede verlo y ayudarte.');
  document.getElementById('p-nombre').value='';
  document.getElementById('p-tel').value='';
  document.getElementById('p-zona').value='';
  document.getElementById('p-desc').value='';
}

// ======= SUBIR MASCOTA =======
function enviarSubir() {
  const n = document.getElementById('sub-nombre').value.trim();
  const t = document.getElementById('sub-tel').value.trim();
  if(!n||!t) { T('Por favor completa el nombre y telefono de contacto'); return; }
  T('Mascota registrada correctamente. El equipo revisara la informacion pronto.');
  document.getElementById('sub-nombre').value='';
  document.getElementById('sub-tel').value='';
  document.getElementById('sub-edad').value='';
  document.getElementById('sub-desc').value='';
}

// ======= GRUPO COMUNIDAD =======
function unirseGrupo() {
  if(!usuarioActual) {
    pedidoLoginPara = 'comunidad';
    abrirLogin('comunidad');
    return;
  }
  mostrarComunidad();
}
function mostrarComunidad() {
  document.getElementById('com-nombre-usuario').textContent = usuarioActual.nombre;
  const sec = document.getElementById('comunidad-portal');
  sec.style.display = 'block';
  setTimeout(() => sec.scrollIntoView({behavior:'smooth'}), 50);
}
function cerrarComunidad() {
  document.getElementById('comunidad-portal').style.display = 'none';
  document.getElementById('grupo').scrollIntoView({behavior:'smooth'});
}
function enviarPropuesta() {
  const p = document.getElementById('com-propuesta').value.trim();
  if(!p) { T('Escribe tu propuesta de evento'); return; }
  T('Propuesta enviada. El equipo la revisara. ¡Gracias por participar!');
  document.getElementById('com-propuesta').value='';
}

// ======= TIENDA =======
function agregarCarrito(nombre, precio, cat) {
  const idx = carrito.findIndex(p => p.nombre === nombre);
  if(idx >= 0) carrito[idx].qty++;
  else carrito.push({nombre, precio, cat, qty:1});
  actualizarContador();
  T(nombre + ' agregado al carrito');
}
function actualizarContador() {
  const total = carrito.reduce((a,p) => a+p.qty, 0);
  document.getElementById('carrito-count').textContent = total;
}
function abrirCarrito() {
  renderCarrito();
  document.getElementById('modal-carrito').style.display = 'flex';
}
function cerrarCarrito() {
  document.getElementById('modal-carrito').style.display = 'none';
}
function renderCarrito() {
  const cont = document.getElementById('carrito-items');
  if(carrito.length === 0) {
    cont.innerHTML = '<div style="text-align:center;padding:3rem;color:var(--gris-texto)"><div style="font-size:2.5rem;margin-bottom:1rem">&#x1F6D2;</div><div style="font-size:0.88rem;font-weight:700;color:var(--azul)">Tu carrito esta vacio</div><div style="font-size:0.78rem;margin-top:0.4rem">Agrega productos desde la tienda</div></div>';
    document.getElementById('carrito-total').textContent = '$0.00';
    return;
  }
  cont.innerHTML = carrito.map((p,i) => `
    <div style="display:flex;align-items:center;gap:1rem;padding:1rem 0;border-bottom:1px solid var(--gris-claro)">
      <div style="flex:1"><div style="font-weight:700;font-size:0.88rem;color:var(--azul)">${p.nombre}</div><div style="font-size:0.72rem;color:var(--gris-texto);margin-top:2px">${p.cat}</div></div>
      <div style="display:flex;align-items:center;gap:8px">
        <button onclick="cambiarQty(${i},-1)" style="width:26px;height:26px;border:1px solid var(--gris);border-radius:4px;background:white;cursor:pointer;font-weight:900;font-size:1rem;color:var(--azul)">-</button>
        <span style="font-weight:700;font-size:0.88rem;color:var(--azul);min-width:20px;text-align:center">${p.qty}</span>
        <button onclick="cambiarQty(${i},1)" style="width:26px;height:26px;border:1px solid var(--gris);border-radius:4px;background:white;cursor:pointer;font-weight:900;font-size:1rem;color:var(--azul)">+</button>
      </div>
      <div style="font-family:'Playfair Display',serif;font-weight:900;color:var(--azul);font-size:0.95rem;min-width:70px;text-align:right">$${(p.precio*p.qty).toFixed(2)}</div>
      <button onclick="eliminarItem(${i})" style="background:none;border:none;color:#ccc;cursor:pointer;font-size:1rem;padding:2px">&#x2715;</button>
    </div>
  `).join('');
  const total = carrito.reduce((a,p) => a + p.precio*p.qty, 0);
  document.getElementById('carrito-total').textContent = '$' + total.toFixed(2);
}
function cambiarQty(i, delta) {
  carrito[i].qty += delta;
  if(carrito[i].qty <= 0) carrito.splice(i,1);
  actualizarContador();
  renderCarrito();
}
function eliminarItem(i) {
  carrito.splice(i,1);
  actualizarContador();
  renderCarrito();
}
function selPago(el) {
  document.querySelectorAll('.pago-opt').forEach(d => d.classList.remove('selected'));
  el.nextElementSibling.classList.add('selected');
  document.getElementById('datos-tarjeta').style.display = el.value==='tarjeta' ? 'block' : 'none';
  document.getElementById('datos-transferencia').style.display = el.value==='transferencia' ? 'block' : 'none';
  document.getElementById('datos-efectivo').style.display = el.value==='efectivo' ? 'block' : 'none';
}
function fmtCard(el) {
  let v = el.value.replace(/\D/g,'').substring(0,16);
  el.value = v.replace(/(.{4})/g,'$1 ').trim();
}
function finalizarCompra() {
  if(carrito.length === 0) { T('Agrega productos al carrito primero'); return; }
  const metodo = document.querySelector('input[name="pago"]:checked');
  if(!metodo) { T('Selecciona un metodo de pago'); return; }
  carrito = [];
  actualizarContador();
  cerrarCarrito();
  T('Pedido confirmado correctamente. Gracias por su compra.');
}
function filtrarCategoria(cat, btn) {
  document.querySelectorAll('.filtro-btn').forEach(b => b.classList.remove('active'));
  btn.classList.add('active');
  document.querySelectorAll('.tcard').forEach(c => {
    c.style.display = (cat==='Todos' || c.dataset.cat===cat) ? 'block' : 'none';
  });
  verificarResultados();
}
function filtrarTienda() {
  const q = document.getElementById('tienda-search').value.toLowerCase();
  document.querySelectorAll('.tcard').forEach(c => {
    c.style.display = c.dataset.nombre.toLowerCase().includes(q) ? 'block' : 'none';
  });
  verificarResultados();
}
function verificarResultados() {
  const visibles = [...document.querySelectorAll('.tcard')].filter(c => c.style.display !== 'none');
  document.getElementById('no-resultados').style.display = visibles.length === 0 ? 'block' : 'none';
}

// Cerrar modal con clic fuera
document.getElementById('modal-login').addEventListener('click', function(e) {
  if(e.target === this) cerrarLogin();
});
document.getElementById('modal-carrito').addEventListener('click', function(e) {
  if(e.target === this) cerrarCarrito();
});
</script>
</body>
</html>
