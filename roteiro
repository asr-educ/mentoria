<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<title>Roteiro da Mentoria — Julho a Outubro 2026</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<style>
  :root{
    --purple:#6F4FF2;
    --purple-soft:#EFEBFF;
    --blue:#2E8BFF;
    --blue-soft:#E9F3FF;
    --pink:#F65CA8;
    --pink-soft:#FEEBF4;
    --orange:#FF9B3F;
    --orange-soft:#FFF1E2;
    --bg:#F5F6FA;
    --ink:#1C1B2E;
    --ink-soft:#63637A;
    --ink-faint:#9A9AB0;
    --white:#FFFFFF;
    --line:#E6E7F0;
    --radius-lg:28px;
    --radius-md:20px;
    --radius-sm:12px;
    --shadow-lg: 0 30px 70px -30px rgba(28,27,46,0.22);
    --shadow-sm: 0 10px 30px -14px rgba(28,27,46,0.14);
    --font-display: 'Poppins','Segoe UI',-apple-system,BlinkMacSystemFont,sans-serif;
    --font-body: 'Inter','Segoe UI',-apple-system,BlinkMacSystemFont,sans-serif;
  }

  *{ margin:0; padding:0; box-sizing:border-box; }

  html,body{
    background:#DCDFEC;
    font-family:var(--font-body);
    color:var(--ink);
  }

  .deck{
    display:flex;
    flex-direction:column;
    align-items:center;
    gap:40px;
    padding:40px 0 80px;
  }

  .slide{
    position:relative;
    width:1280px;
    height:720px;
    background:var(--white);
    border-radius:32px;
    overflow:hidden;
    box-shadow: var(--shadow-lg);
    padding:64px 76px;
    display:flex;
    flex-direction:column;
  }

  .slide::before{
    content:"";
    position:absolute;
    inset:0;
    background-image: radial-gradient(circle, rgba(28,27,46,0.045) 1px, transparent 1px);
    background-size: 22px 22px;
    -webkit-mask-image: linear-gradient(to bottom, black, transparent 40%);
    mask-image: linear-gradient(to bottom, black, transparent 40%);
    pointer-events:none;
    opacity:.6;
  }

  /* ---------- brand bar ---------- */
  .brandbar{
    display:flex;
    align-items:center;
    justify-content:space-between;
    position:relative;
    z-index:2;
  }
  .brand{
    display:flex;
    align-items:center;
    gap:10px;
    font-family:var(--font-display);
    font-weight:600;
    font-size:13px;
    letter-spacing:.14em;
    text-transform:uppercase;
    color:var(--ink-soft);
  }
  .brand .dot{
    width:9px; height:9px; border-radius:50%;
    background:linear-gradient(135deg,var(--purple),var(--pink));
    box-shadow:0 0 0 4px var(--purple-soft);
  }
  .pageno{
    font-size:12px;
    letter-spacing:.08em;
    color:var(--ink-faint);
    font-variant-numeric: tabular-nums;
  }

  .content{ position:relative; z-index:2; flex:1; display:flex; flex-direction:column; }

  .eyebrow{
    display:inline-flex;
    align-items:center;
    gap:8px;
    font-family:var(--font-display);
    font-weight:600;
    font-size:12.5px;
    letter-spacing:.16em;
    text-transform:uppercase;
    padding:8px 16px;
    border-radius:999px;
    width:fit-content;
  }

  h1.title{
    font-family:var(--font-display);
    font-weight:700;
    font-size:52px;
    line-height:1.08;
    letter-spacing:-0.02em;
    color:var(--ink);
    margin-top:18px;
  }
  h2.subtitle{
    font-family:var(--font-display);
    font-weight:500;
    font-size:22px;
    color:var(--ink-soft);
    margin-top:10px;
  }
  p.lede{
    font-size:17px;
    line-height:1.65;
    color:var(--ink-soft);
    max-width:640px;
    margin-top:22px;
  }

  .month-purple  { color:var(--purple); background:var(--purple-soft); }
  .month-blue    { color:var(--blue);   background:var(--blue-soft); }
  .month-pink    { color:var(--pink);   background:var(--pink-soft); }
  .month-orange  { color:var(--orange); background:var(--orange-soft); }

  /* ============ SLIDE 1 — CAPA ============ */
  .cover{ display:flex; align-items:center; height:100%; gap:70px; }
  .cover-text{ flex:1.05; }
  .cover-text .kicker{
    font-family:var(--font-display);
    font-weight:600;
    font-size:13px;
    letter-spacing:.2em;
    text-transform:uppercase;
    color:var(--purple);
    margin-top:10px;
  }
  .cover-text h1{
    font-family:var(--font-display);
    font-weight:700;
    font-size:64px;
    line-height:1.04;
    letter-spacing:-0.02em;
    margin-top:16px;
    background:linear-gradient(120deg,var(--ink) 45%, var(--purple) 100%);
    -webkit-background-clip:text; background-clip:text; color:transparent;
  }
  .cover-text .range{
    font-family:var(--font-display);
    font-weight:500;
    font-size:24px;
    color:var(--ink-soft);
    margin-top:14px;
  }
  .cover-text .range b{ color:var(--purple); font-weight:600; }
  .cover-text p.lede{ margin-top:26px; font-size:18px; }

  .cover-badges{ display:flex; gap:10px; margin-top:34px; }
  .badge{
    font-family:var(--font-display);
    font-size:12.5px; font-weight:600;
    padding:9px 15px; border-radius:999px;
    display:flex; align-items:center; gap:7px;
  }

  .cover-art{ flex:0.95; position:relative; height:520px; }
  .orb{ position:absolute; border-radius:50%; filter:blur(0px); }
  .orb-1{ width:300px; height:300px; top:10px; left:60px; background:radial-gradient(circle at 30% 30%, #8f74ff, var(--purple)); opacity:.92;}
  .orb-2{ width:220px; height:220px; top:210px; left:200px; background:radial-gradient(circle at 35% 30%, #62b1ff, var(--blue)); opacity:.85; mix-blend-mode:multiply;}
  .orb-3{ width:170px; height:170px; top:60px; left:250px; background:radial-gradient(circle at 35% 30%, #ff8fc7, var(--pink)); opacity:.8; mix-blend-mode:multiply;}
  .cover-art svg{ position:absolute; }

  /* ============ NAV DOTS (month progress) ============ */
  .month-progress{ display:flex; gap:8px; align-items:center; margin-top:auto; padding-top:20px;}
  .month-progress .seg{ height:6px; width:52px; border-radius:4px; background:var(--line); }
  .month-progress .seg.on{ background:linear-gradient(90deg,var(--purple),var(--pink)); }

  /* ============ SLIDE 2 — TIMELINE ============ */
  .timeline-wrap{ flex:1; display:flex; flex-direction:column; justify-content:center; }
  .timeline{ position:relative; display:flex; justify-content:space-between; margin-top:40px; padding:0 10px;}
  .timeline::before{
    content:"";
    position:absolute; left:60px; right:60px; top:44px; height:3px;
    background:linear-gradient(90deg,var(--purple),var(--blue),var(--pink),var(--orange));
    border-radius:3px;
  }
  .tl-item{ position:relative; width:23%; display:flex; flex-direction:column; align-items:center; text-align:center;}
  .tl-icon{
    width:88px; height:88px; border-radius:26px;
    display:flex; align-items:center; justify-content:center;
    box-shadow:var(--shadow-sm);
    z-index:2; background:var(--white); border:2px solid var(--line);
  }
  .tl-item .tl-month{
    font-family:var(--font-display); font-weight:700; font-size:20px;
    margin-top:22px; color:var(--ink);
  }
  .tl-item .tl-theme{
    font-size:14.5px; color:var(--ink-soft); margin-top:6px; max-width:210px; line-height:1.5;
  }
  .tl-num{
    font-family:var(--font-display); font-weight:700; font-size:12px; letter-spacing:.1em;
    color:var(--ink-faint); margin-top:14px; text-transform:uppercase;
  }

  /* ============ CARD GRID (slide 3, prep) ============ */
  .cardgrid{ display:grid; grid-template-columns:repeat(4,1fr); gap:20px; margin-top:30px; flex:1; }
  .card{
    background:var(--bg);
    border-radius:var(--radius-md);
    padding:26px 22px;
    display:flex; flex-direction:column;
    border:1px solid var(--line);
  }
  .card .cicon{
    width:46px; height:46px; border-radius:14px;
    display:flex; align-items:center; justify-content:center; margin-bottom:16px;
  }
  .card h3{ font-family:var(--font-display); font-size:17px; font-weight:600; margin-bottom:6px;}
  .card .step-tag{ font-size:11.5px; font-weight:700; letter-spacing:.1em; text-transform:uppercase; color:var(--ink-faint); margin-bottom:8px;}
  .card ul{ list-style:none; margin-top:8px; display:flex; flex-direction:column; gap:7px; }
  .card ul li{ font-size:13.6px; color:var(--ink-soft); line-height:1.4; padding-left:16px; position:relative;}
  .card ul li::before{ content:""; position:absolute; left:0; top:6px; width:5px; height:5px; border-radius:50%; background:var(--purple);}

  .deliver-box{
    margin-top:24px;
    background:linear-gradient(120deg,var(--purple),var(--blue));
    border-radius:var(--radius-md);
    padding:22px 30px;
    display:flex; align-items:center; gap:20px;
    color:white;
  }
  .deliver-box .db-date{
    font-family:var(--font-display); font-weight:700; font-size:22px; white-space:nowrap;
  }
  .deliver-box .db-sep{ width:1px; height:32px; background:rgba(255,255,255,.35);}
  .deliver-box .db-text{ font-size:14.5px; opacity:.95; line-height:1.4;}
  .deliver-box .db-text b{ font-weight:600; }

  /* ============ ENCONTRO SLIDES (4-7) ============ */
  .meeting-head{ display:flex; align-items:flex-start; justify-content:space-between; }
  .meeting-head .mh-left .eyebrow{ margin-top:0;}
  .meeting-head h1.title{ font-size:48px; }
  .meeting-head .theme{ font-family:var(--font-display); font-weight:600; font-size:20px; margin-top:8px;}
  .meeting-num{
    font-family:var(--font-display); font-weight:700; font-size:78px; line-height:1;
    color:var(--line); letter-spacing:-.02em;
  }

  .blocks{ display:grid; grid-template-columns:1.25fr 0.85fr 1fr; gap:20px; margin-top:32px; flex:1; }
  .block{
    border-radius:var(--radius-md);
    padding:26px 26px;
    border:1px solid var(--line);
    background:var(--bg);
    display:flex; flex-direction:column;
  }
  .block .b-label{
    font-family:var(--font-display); font-weight:700; font-size:12px; letter-spacing:.1em; text-transform:uppercase;
    display:flex; align-items:center; gap:8px; margin-bottom:14px;
  }
  .block ul{ list-style:none; display:flex; flex-direction:column; gap:10px; }
  .block ul li{ font-size:14.5px; color:var(--ink); line-height:1.4; padding-left:18px; position:relative;}
  .block ul li::before{ content:""; position:absolute; left:0; top:7px; width:6px; height:6px; border-radius:50%; }
  .block.objective{ display:flex; align-items:center; justify-content:center; text-align:center; }
  .block.objective p{ font-family:var(--font-display); font-weight:600; font-size:19px; line-height:1.4; }

  .quote-strip{
    margin-top:22px;
    display:flex; align-items:center; gap:16px;
    padding:18px 26px;
    border-radius:var(--radius-sm);
    background:var(--bg);
  }
  .quote-strip svg{ flex-shrink:0; }
  .quote-strip p{ font-family:var(--font-display); font-style:italic; font-weight:500; font-size:16px; color:var(--ink); }

  /* ============ SLIDE 8 — TABELA ============ */
  .sched-table{ margin-top:30px; flex:1; display:flex; flex-direction:column; gap:12px; }
  .sched-row{
    display:grid; grid-template-columns:170px 1fr 1fr;
    align-items:center;
    background:var(--bg);
    border-radius:var(--radius-sm);
    padding:20px 26px;
    border:1px solid var(--line);
    gap:20px;
  }
  .sched-row.head{ background:transparent; border:none; padding:0 26px; }
  .sched-row.head span{ font-family:var(--font-display); font-weight:700; font-size:11.5px; letter-spacing:.12em; text-transform:uppercase; color:var(--ink-faint);}
  .sched-date{ display:flex; align-items:center; gap:10px; font-family:var(--font-display); font-weight:700; font-size:15px;}
  .sched-date .sq{ width:10px; height:10px; border-radius:3px; flex-shrink:0;}
  .sched-theme{ font-size:14.5px; font-weight:600; color:var(--ink);}
  .sched-deliv{ font-size:14px; color:var(--ink-soft);}

  /* ============ SLIDE FINAL ============ */
  .final-wrap{ flex:1; display:flex; align-items:center; gap:60px; }
  .final-text{ flex:1; }
  .final-text h1{ font-family:var(--font-display); font-weight:700; font-size:42px; line-height:1.2; letter-spacing:-.01em;}
  .final-text p.lede{ margin-top:20px; font-size:16.5px; max-width:100%; }
  .final-highlight{
    margin-top:28px;
    padding:22px 26px;
    border-radius:var(--radius-md);
    background:var(--bg);
    display:flex; gap:16px; align-items:flex-start;
  }
  .final-highlight p{ font-size:15px; line-height:1.55; color:var(--ink);}
  .final-highlight p b{ color:var(--purple); }
  .final-art{ flex:0.7; height:460px; position:relative; }

  .checklist{ display:grid; grid-template-columns:1fr 1fr; gap:12px 22px; margin-top:26px; }
  .checklist .ci{ display:flex; align-items:center; gap:10px; font-size:14px; color:var(--ink); }
  .checklist .ci svg{ flex-shrink:0; }

  /* -------- print -------- */
  @media print{
    html,body{ background:white; }
    .deck{ padding:0; gap:0; }
    .slide{
      width:297mm; height:210mm;
      border-radius:0; box-shadow:none;
      page-break-after:always;
      padding:16mm 18mm;
    }
  }
</style>
</head>
<body>
<div class="deck">

  <!-- ============ SLIDE 1 — CAPA ============ -->
  <section class="slide" id="s1">
    <div class="brandbar">
      <div class="brand"><span class="dot"></span> PM Women Network · Programa de Mentoria</div>
      <div class="pageno">01 / 09</div>
    </div>
    <div class="cover">
      <div class="cover-text">
        <div class="kicker">Roteiro da Mentoria</div>
        <h1>Sua próxima<br>jornada começa<br>agora.</h1>
        <div class="range">Julho <span style="color:var(--ink-faint)">→</span> <b>Outubro 2026</b></div>
        <p class="lede">Uma jornada estruturada para fortalecer seu autoconhecimento, desenvolver sua carreira e transformar objetivos em ações concretas.</p>
        <div class="cover-badges">
          <div class="badge month-purple">Autoconhecimento</div>
          <div class="badge month-blue">Carreira</div>
          <div class="badge month-pink">Ação</div>
          <div class="badge month-orange">Evolução</div>
        </div>
      </div>
      <div class="cover-art">
        <div class="orb orb-1"></div>
        <div class="orb orb-2"></div>
        <div class="orb orb-3"></div>
        <svg width="440" height="480" viewBox="0 0 440 480" style="top:10px; left:0;">
          <!-- ascending path representing growth -->
          <path d="M 60 420 L 150 340 L 230 380 L 320 240 L 400 150" stroke="white" stroke-width="4" fill="none" stroke-linecap="round" stroke-linejoin="round" opacity="0.95"/>
          <circle cx="60" cy="420" r="8" fill="white"/>
          <circle cx="150" cy="340" r="8" fill="white"/>
          <circle cx="230" cy="380" r="8" fill="white"/>
          <circle cx="320" cy="240" r="8" fill="white"/>
          <circle cx="400" cy="150" r="10" fill="white"/>
          <!-- compass / spark icon at the top -->
          <g transform="translate(378,108)">
            <circle cx="22" cy="22" r="22" fill="white"/>
            <path d="M22 10 L26 20 L36 22 L26 24 L22 34 L18 24 L8 22 L18 20 Z" fill="#6F4FF2"/>
          </g>
          <!-- small tech glyphs -->
          <g transform="translate(96,120)" opacity="0.9" fill="none" stroke="white" stroke-width="3" stroke-linecap="round" stroke-linejoin="round">
            <rect x="0" y="0" width="46" height="34" rx="8"/>
            <path d="M12 12 L6 17 L12 22"/>
            <path d="M34 12 L40 17 L34 22"/>
          </g>
        </svg>
      </div>
    </div>
  </section>

  <!-- ============ SLIDE 2 — NOSSA JORNADA (timeline) ============ -->
  <section class="slide" id="s2">
    <div class="brandbar">
      <div class="brand"><span class="dot"></span> PM Women Network · Programa de Mentoria</div>
      <div class="pageno">02 / 09</div>
    </div>
    <div class="content">
      <div class="eyebrow month-purple">Visão geral</div>
      <h1 class="title">Nossa Jornada</h1>
      <h2 class="subtitle">Quatro etapas, um propósito: transformar reflexão em direção profissional.</h2>

      <div class="timeline-wrap">
        <div class="timeline">
          <div class="tl-item">
            <div class="tl-num">Etapa 01</div>
            <div class="tl-icon" style="border-color:var(--purple);">
              <svg width="34" height="34" viewBox="0 0 24 24" fill="none" stroke="#6F4FF2" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="9"/><path d="M12 8.5 L13.6 11 L16.5 11.6 L14.3 13.6 L14.9 16.5 L12 15 L9.1 16.5 L9.7 13.6 L7.5 11.6 L10.4 11 Z"/></svg>
            </div>
            <div class="tl-month">Julho</div>
            <div class="tl-theme">Propósito Profissional</div>
          </div>
          <div class="tl-item">
            <div class="tl-num">Etapa 02</div>
            <div class="tl-icon" style="border-color:var(--blue);">
              <svg width="34" height="34" viewBox="0 0 24 24" fill="none" stroke="#2E8BFF" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="3"/><circle cx="12" cy="12" r="8"/><path d="M12 4v2M12 18v2M4 12h2M18 12h2"/></svg>
            </div>
            <div class="tl-month">Agosto</div>
            <div class="tl-theme">Objetivos de Carreira</div>
          </div>
          <div class="tl-item">
            <div class="tl-num">Etapa 03</div>
            <div class="tl-icon" style="border-color:var(--pink);">
              <svg width="34" height="34" viewBox="0 0 24 24" fill="none" stroke="#F65CA8" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M12 3 L14.5 8.5 L20.5 9 L16 13 L17.3 19 L12 16 L6.7 19 L8 13 L3.5 9 L9.5 8.5 Z"/></svg>
            </div>
            <div class="tl-month">Setembro</div>
            <div class="tl-theme">Plano de Ação</div>
          </div>
          <div class="tl-item">
            <div class="tl-num">Etapa 04</div>
            <div class="tl-icon" style="border-color:var(--orange);">
              <svg width="34" height="34" viewBox="0 0 24 24" fill="none" stroke="#FF9B3F" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M5 21 V4 a1 1 0 0 1 1-1 h10.5 L20 6.5 V21"/><path d="M9 8h5M9 12h5"/><path d="M5 21 L11 17 L17 21"/></svg>
            </div>
            <div class="tl-month">Outubro</div>
            <div class="tl-theme">Encerramento &amp; Portfólio</div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ============ SLIDE 3 — PREPARAÇÃO ============ -->
  <section class="slide" id="s3">
    <div class="brandbar">
      <div class="brand"><span class="dot"></span> PM Women Network · Programa de Mentoria</div>
      <div class="pageno">03 / 09</div>
    </div>
    <div class="content">
      <div class="eyebrow month-purple">Antes do primeiro encontro</div>
      <h1 class="title" style="font-size:44px;">Preparação</h1>
      <p class="lede" style="max-width:760px;">Antes do nosso encontro de julho, você realizará um registro individual sobre os aprendizados das primeiras etapas da mentoria.</p>

      <div class="cardgrid">
        <div class="card">
          <div class="cicon month-purple"><svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="#6F4FF2" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="8" r="4"/><path d="M4 21c0-4 3.6-6.5 8-6.5s8 2.5 8 6.5"/></svg></div>
          <div class="step-tag">Etapa 1</div>
          <h3>Apresentação e Metas</h3>
          <ul>
            <li>Expectativas</li>
            <li>Objetivos</li>
            <li>Mudanças desde o início da mentoria</li>
          </ul>
        </div>
        <div class="card">
          <div class="cicon month-blue"><svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="#2E8BFF" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M9 18h6M10 21h4"/><path d="M12 3a6 6 0 0 0-4 10.5c.6.6 1 1.4 1 2.5h6c0-1.1.4-1.9 1-2.5A6 6 0 0 0 12 3Z"/></svg></div>
          <div class="step-tag">Etapa 2</div>
          <h3>Autoconhecimento</h3>
          <ul>
            <li>Pontos fortes</li>
            <li>Desafios</li>
            <li>Autorregulação</li>
            <li>Principais aprendizados</li>
          </ul>
        </div>
        <div class="card">
          <div class="cicon month-pink"><svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="#F65CA8" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M12 2v4M12 18v4M4.9 4.9l2.8 2.8M16.3 16.3l2.8 2.8M2 12h4M18 12h4M4.9 19.1l2.8-2.8M16.3 7.7l2.8-2.8"/><circle cx="12" cy="12" r="3.5"/></svg></div>
          <div class="step-tag">Etapa 3</div>
          <h3>Interesses e Habilidades</h3>
          <ul>
            <li>Áreas da tecnologia de interesse</li>
            <li>Habilidades técnicas</li>
            <li>Habilidades comportamentais</li>
            <li>Inspirações profissionais</li>
          </ul>
        </div>
        <div class="card">
          <div class="cicon month-orange"><svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="#FF9B3F" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M12 2 3 7l9 5 9-5-9-5Z"/><path d="M3 12l9 5 9-5M3 17l9 5 9-5"/></svg></div>
          <div class="step-tag">Etapa 4</div>
          <h3>Marca Pessoal</h3>
          <ul>
            <li>Posicionamento profissional</li>
            <li>LinkedIn</li>
            <li>Comunicação</li>
            <li>Imagem que deseja transmitir</li>
          </ul>
        </div>
      </div>

      <div class="deliver-box">
        <div class="db-date">Até 18 de julho</div>
        <div class="db-sep"></div>
        <div class="db-text"><b>Entrega:</b> documento com as reflexões das Etapas 1 a 4.</div>
      </div>
    </div>
  </section>

  <!-- ============ SLIDE 4 — ENCONTRO 1 ============ -->
  <section class="slide" id="s4">
    <div class="brandbar">
      <div class="brand"><span class="dot"></span> PM Women Network · Programa de Mentoria</div>
      <div class="pageno">04 / 09</div>
    </div>
    <div class="content">
      <div class="meeting-head">
        <div class="mh-left">
          <div class="eyebrow month-purple">Encontro 1 · Julho</div>
          <h1 class="title">Propósito Profissional</h1>
        </div>
        <div class="meeting-num">01</div>
      </div>

      <div class="blocks">
        <div class="block" style="border-top:4px solid var(--purple);">
          <div class="b-label" style="color:var(--purple);"><svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="#6F4FF2" stroke-width="2" stroke-linecap="round"><path d="M4 19V5M4 5l6 4-6 4"/><path d="M14 19V9M14 9l6 4-6 4"/></svg> O que vamos trabalhar</div>
          <ul>
            <li style="padding-left:18px;"><span style="position:absolute;left:0;top:7px;width:6px;height:6px;border-radius:50%;background:var(--purple);"></span>Golden Circle</li>
            <li><span style="position:absolute;left:0;top:7px;width:6px;height:6px;border-radius:50%;background:var(--purple);"></span>Ikigai</li>
            <li><span style="position:absolute;left:0;top:7px;width:6px;height:6px;border-radius:50%;background:var(--purple);"></span>Gestão do Tempo</li>
          </ul>
        </div>
        <div class="block objective" style="border-top:4px solid var(--purple); background:var(--purple-soft);">
          <p>Conectar quem você é com onde deseja chegar.</p>
        </div>
        <div class="block" style="border-top:4px solid var(--purple);">
          <div class="b-label" style="color:var(--purple);"><svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="#6F4FF2" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M20 6 9 17l-5-5"/></svg> Entrega</div>
          <ul>
            <li><span style="position:absolute;left:0;top:7px;width:6px;height:6px;border-radius:50%;background:var(--purple);"></span>Golden Circle</li>
            <li><span style="position:absolute;left:0;top:7px;width:6px;height:6px;border-radius:50%;background:var(--purple);"></span>Ikigai</li>
            <li><span style="position:absolute;left:0;top:7px;width:6px;height:6px;border-radius:50%;background:var(--purple);"></span>3 prioridades para os próximos meses</li>
          </ul>
        </div>
      </div>

      <div class="quote-strip">
        <svg width="26" height="26" viewBox="0 0 24 24" fill="#6F4FF2"><path d="M9.5 8.5C7 8.5 5 10.5 5 13s2 4.5 4.5 4.5c.4 0 .8 0 1-.1-.5 1.8-2 3-4 3.4v1.7c3.6-.5 6-3.2 6-7.5 0-3.4-1.8-6.5-3-6.5Zm9 0c-2.5 0-4.5 2-4.5 4.5s2 4.5 4.5 4.5c.4 0 .8 0 1-.1-.5 1.8-2 3-4 3.4v1.7c3.6-.5 6-3.2 6-7.5 0-3.4-1.8-6.5-3-6.5Z"/></svg>
        <p>"Não buscamos respostas perfeitas, mas clareza para dar o próximo passo."</p>
      </div>
    </div>
  </section>

  <!-- ============ SLIDE 5 — ENCONTRO 2 ============ -->
  <section class="slide" id="s5">
    <div class="brandbar">
      <div class="brand"><span class="dot"></span> PM Women Network · Programa de Mentoria</div>
      <div class="pageno">05 / 09</div>
    </div>
    <div class="content">
      <div class="meeting-head">
        <div class="mh-left">
          <div class="eyebrow month-blue">Encontro 2 · Agosto</div>
          <h1 class="title">Objetivos de Carreira</h1>
        </div>
        <div class="meeting-num">02</div>
      </div>

      <div class="blocks">
        <div class="block" style="border-top:4px solid var(--blue);">
          <div class="b-label" style="color:var(--blue);"><svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="#2E8BFF" stroke-width="2" stroke-linecap="round"><path d="M4 19V5M4 5l6 4-6 4"/><path d="M14 19V9M14 9l6 4-6 4"/></svg> Vamos desenvolver</div>
          <ul>
            <li><span style="position:absolute;left:0;top:7px;width:6px;height:6px;border-radius:50%;background:var(--blue);"></span>Objetivo SMART-E</li>
            <li><span style="position:absolute;left:0;top:7px;width:6px;height:6px;border-radius:50%;background:var(--blue);"></span>Competências técnicas</li>
            <li><span style="position:absolute;left:0;top:7px;width:6px;height:6px;border-radius:50%;background:var(--blue);"></span>Competências comportamentais</li>
            <li><span style="position:absolute;left:0;top:7px;width:6px;height:6px;border-radius:50%;background:var(--blue);"></span>Comunicação Assertiva</li>
          </ul>
        </div>
        <div class="block objective" style="border-top:4px solid var(--blue); background:var(--blue-soft);">
          <p>Transformar sonhos em metas claras.</p>
        </div>
        <div class="block" style="border-top:4px solid var(--blue);">
          <div class="b-label" style="color:var(--blue);"><svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="#2E8BFF" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M20 6 9 17l-5-5"/></svg> Entrega</div>
          <p style="font-size:13.6px; color:var(--ink-soft); margin-bottom:8px;">Plano de Desenvolvimento contendo:</p>
          <ul>
            <li><span style="position:absolute;left:0;top:7px;width:6px;height:6px;border-radius:50%;background:var(--blue);"></span>Objetivo SMART-E</li>
            <li><span style="position:absolute;left:0;top:7px;width:6px;height:6px;border-radius:50%;background:var(--blue);"></span>Competências prioritárias</li>
            <li><span style="position:absolute;left:0;top:7px;width:6px;height:6px;border-radius:50%;background:var(--blue);"></span>Plano de estudos</li>
          </ul>
        </div>
      </div>
    </div>
  </section>

  <!-- ============ SLIDE 6 — ENCONTRO 3 ============ -->
  <section class="slide" id="s6">
    <div class="brandbar">
      <div class="brand"><span class="dot"></span> PM Women Network · Programa de Mentoria</div>
      <div class="pageno">06 / 09</div>
    </div>
    <div class="content">
      <div class="meeting-head">
        <div class="mh-left">
          <div class="eyebrow month-pink">Encontro 3 · Setembro</div>
          <h1 class="title">Plano de Ação</h1>
        </div>
        <div class="meeting-num">03</div>
      </div>

      <div class="blocks">
        <div class="block" style="border-top:4px solid var(--pink);">
          <div class="b-label" style="color:var(--pink);"><svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="#F65CA8" stroke-width="2" stroke-linecap="round"><path d="M4 19V5M4 5l6 4-6 4"/><path d="M14 19V9M14 9l6 4-6 4"/></svg> Vamos trabalhar</div>
          <ul>
            <li><span style="position:absolute;left:0;top:7px;width:6px;height:6px;border-radius:50%;background:var(--pink);"></span>Oportunidades de estágio</li>
            <li><span style="position:absolute;left:0;top:7px;width:6px;height:6px;border-radius:50%;background:var(--pink);"></span>Networking</li>
            <li><span style="position:absolute;left:0;top:7px;width:6px;height:6px;border-radius:50%;background:var(--pink);"></span>GitHub</li>
            <li><span style="position:absolute;left:0;top:7px;width:6px;height:6px;border-radius:50%;background:var(--pink);"></span>LinkedIn</li>
            <li><span style="position:absolute;left:0;top:7px;width:6px;height:6px;border-radius:50%;background:var(--pink);"></span>Organização da rotina</li>
            <li><span style="position:absolute;left:0;top:7px;width:6px;height:6px;border-radius:50%;background:var(--pink);"></span>Estratégia de carreira</li>
          </ul>
        </div>
        <div class="block objective" style="border-top:4px solid var(--pink); background:var(--pink-soft);">
          <p>Transformar planejamento em ação.</p>
        </div>
        <div class="block" style="border-top:4px solid var(--pink);">
          <div class="b-label" style="color:var(--pink);"><svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="#F65CA8" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M20 6 9 17l-5-5"/></svg> Entrega</div>
          <ul>
            <li><span style="position:absolute;left:0;top:7px;width:6px;height:6px;border-radius:50%;background:var(--pink);"></span>Plano de ação para os próximos 90 dias</li>
          </ul>
        </div>
      </div>
    </div>
  </section>

  <!-- ============ SLIDE 7 — ENCONTRO FINAL ============ -->
  <section class="slide" id="s7">
    <div class="brandbar">
      <div class="brand"><span class="dot"></span> PM Women Network · Programa de Mentoria</div>
      <div class="pageno">07 / 09</div>
    </div>
    <div class="content">
      <div class="meeting-head">
        <div class="mh-left">
          <div class="eyebrow month-orange">Encontro Final · Outubro</div>
          <h1 class="title">Encerramento</h1>
        </div>
        <div class="meeting-num">04</div>
      </div>

      <div class="blocks" style="grid-template-columns:1fr 1.4fr;">
        <div class="block" style="border-top:4px solid var(--orange);">
          <div class="b-label" style="color:var(--orange);"><svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="#FF9B3F" stroke-width="2" stroke-linecap="round"><path d="M4 19V5M4 5l6 4-6 4"/><path d="M14 19V9M14 9l6 4-6 4"/></svg> Vamos conversar sobre</div>
          <ul>
            <li><span style="position:absolute;left:0;top:7px;width:6px;height:6px;border-radius:50%;background:var(--orange);"></span>Evolução</li>
            <li><span style="position:absolute;left:0;top:7px;width:6px;height:6px;border-radius:50%;background:var(--orange);"></span>Aprendizados</li>
            <li><span style="position:absolute;left:0;top:7px;width:6px;height:6px;border-radius:50%;background:var(--orange);"></span>Próximos passos</li>
            <li><span style="position:absolute;left:0;top:7px;width:6px;height:6px;border-radius:50%;background:var(--orange);"></span>Feedback</li>
          </ul>
        </div>
        <div class="block" style="border-top:4px solid var(--orange); background:var(--orange-soft);">
          <div class="b-label" style="color:var(--orange);">Entrega final · Portfólio da Mentoria</div>
          <div class="checklist">
            <div class="ci"><svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="#FF9B3F" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"><path d="M20 6 9 17l-5-5"/></svg>Registro das Etapas 1 a 4</div>
            <div class="ci"><svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="#FF9B3F" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"><path d="M20 6 9 17l-5-5"/></svg>Golden Circle</div>
            <div class="ci"><svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="#FF9B3F" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"><path d="M20 6 9 17l-5-5"/></svg>Ikigai</div>
            <div class="ci"><svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="#FF9B3F" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"><path d="M20 6 9 17l-5-5"/></svg>Objetivo SMART-E</div>
            <div class="ci"><svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="#FF9B3F" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"><path d="M20 6 9 17l-5-5"/></svg>Plano de Desenvolvimento</div>
            <div class="ci"><svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="#FF9B3F" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"><path d="M20 6 9 17l-5-5"/></svg>Plano de Ação</div>
            <div class="ci"><svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="#FF9B3F" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"><path d="M20 6 9 17l-5-5"/></svg>Reflexão Final</div>
          </div>
        </div>
      </div>

      <div class="quote-strip" style="background:var(--orange-soft);">
        <svg width="26" height="26" viewBox="0 0 24 24" fill="#FF9B3F"><path d="M9.5 8.5C7 8.5 5 10.5 5 13s2 4.5 4.5 4.5c.4 0 .8 0 1-.1-.5 1.8-2 3-4 3.4v1.7c3.6-.5 6-3.2 6-7.5 0-3.4-1.8-6.5-3-6.5Zm9 0c-2.5 0-4.5 2-4.5 4.5s2 4.5 4.5 4.5c.4 0 .8 0 1-.1-.5 1.8-2 3-4 3.4v1.7c3.6-.5 6-3.2 6-7.5 0-3.4-1.8-6.5-3-6.5Z"/></svg>
        <p>"O sucesso não acontece apenas quando alcançamos um objetivo, mas quando nos tornamos a pessoa capaz de conquistá-lo."</p>
      </div>
    </div>
  </section>

  <!-- ============ SLIDE 8 — CRONOGRAMA ============ -->
  <section class="slide" id="s8">
    <div class="brandbar">
      <div class="brand"><span class="dot"></span> PM Women Network · Programa de Mentoria</div>
      <div class="pageno">08 / 09</div>
    </div>
    <div class="content">
      <div class="eyebrow month-purple">Referência rápida</div>
      <h1 class="title" style="font-size:44px;">Visão Geral do Cronograma</h1>

      <div class="sched-table">
        <div class="sched-row head">
          <span>Data</span><span>Tema</span><span>Entrega</span>
        </div>
        <div class="sched-row">
          <div class="sched-date"><span class="sq" style="background:var(--purple);"></span>Até 18/07</div>
          <div class="sched-theme">Registro das Etapas 1 a 4</div>
          <div class="sched-deliv">Documento de Reflexões</div>
        </div>
        <div class="sched-row">
          <div class="sched-date"><span class="sq" style="background:var(--purple);"></span>20/07</div>
          <div class="sched-theme">Propósito (Golden Circle + Ikigai + Gestão do Tempo)</div>
          <div class="sched-deliv">Golden Circle + Ikigai + Prioridades</div>
        </div>
        <div class="sched-row">
          <div class="sched-date"><span class="sq" style="background:var(--blue);"></span>Agosto</div>
          <div class="sched-theme">Objetivos de Carreira</div>
          <div class="sched-deliv">Plano de Desenvolvimento</div>
        </div>
        <div class="sched-row">
          <div class="sched-date"><span class="sq" style="background:var(--pink);"></span>Setembro</div>
          <div class="sched-theme">Plano de Ação</div>
          <div class="sched-deliv">Plano de 90 dias</div>
        </div>
        <div class="sched-row">
          <div class="sched-date"><span class="sq" style="background:var(--orange);"></span>Até 10/10</div>
          <div class="sched-theme">Encerramento</div>
          <div class="sched-deliv">Portfólio Final</div>
        </div>
      </div>
    </div>
  </section>

  <!-- ============ SLIDE FINAL ============ -->
  <section class="slide" id="s9">
    <div class="brandbar">
      <div class="brand"><span class="dot"></span> PM Women Network · Programa de Mentoria</div>
      <div class="pageno">09 / 09</div>
    </div>
    <div class="final-wrap">
      <div class="final-text">
        <div class="eyebrow month-pink">Para você</div>
        <h1>Estou feliz por acompanhar sua jornada.</h1>
        <p class="lede">Esta mentoria é um espaço para experimentar, refletir, aprender e crescer. Mais do que cumprir etapas, nosso objetivo é construir uma trajetória profissional alinhada aos seus valores, interesses e propósito. Cada encontro será uma oportunidade para transformar ideias em ações e desenvolver a profissional que você deseja se tornar.</p>
        <div class="final-highlight">
          <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="#6F4FF2" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" style="flex-shrink:0; margin-top:2px;"><path d="M13 2 3 14h7l-1 8 11-14h-7l1-6Z"/></svg>
          <p><b>Lembre-se:</b> o progresso acontece um passo de cada vez. O importante não é fazer tudo de uma vez, mas seguir avançando com consistência.</p>
        </div>
      </div>
      <div class="final-art">
        <svg width="380" height="440" viewBox="0 0 380 440">
          <circle cx="190" cy="220" r="150" fill="var(--purple-soft)"/>
          <circle cx="230" cy="150" r="70" fill="var(--pink-soft)"/>
          <path d="M 90 300 L 160 240 L 210 270 L 280 170" stroke="#6F4FF2" stroke-width="4" fill="none" stroke-linecap="round" stroke-linejoin="round"/>
          <circle cx="90" cy="300" r="7" fill="#6F4FF2"/>
          <circle cx="160" cy="240" r="7" fill="#2E8BFF"/>
          <circle cx="210" cy="270" r="7" fill="#F65CA8"/>
          <circle cx="280" cy="170" r="9" fill="#FF9B3F"/>
          <g transform="translate(255,130)">
            <circle cx="25" cy="25" r="25" fill="white" stroke="#FF9B3F" stroke-width="2"/>
            <path d="M17 25 L23 31 L34 18" stroke="#FF9B3F" stroke-width="3" fill="none" stroke-linecap="round" stroke-linejoin="round"/>
          </g>
        </svg>
      </div>
    </div>
  </section>

</div>
</body>
</html>
