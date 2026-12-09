<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Zion Rehabilitation Center</title>

  <!-- Fonts & Icons -->
  <link href="https://fonts.googleapis.com/css2?family=Libertinus+Sans:wght@700&display=swap" rel="stylesheet" />
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css" />

  <style>
    :root{
      --bg:#000;
      --panel:#111;
      --muted:#999;
      --text:#f0f4f8;
      --brand:#c2ff00;
      --brand-dk:#b7f200;
      --accent:#27ae60;
      --shadow:0 6px 15px rgba(0,0,0,.4);
      --radius:12px;
      --radius-sm:8px;
      --maxw:1000px;
    }

    *{box-sizing:border-box}
    body{
      margin:0;
      font-family:'Libertinus Sans',sans-serif;
      background:var(--bg);
      color:var(--text);
    }

    /* HEADER */
    .site-header{
      position:relative;
      background:#000;
      padding:18px 16px 10px;
      text-align:center;
    }
    .logo{
      position:absolute;
      left:16px;
      top:12px;
      width:120px;
    }
    .site-nav{
      display:flex;
      justify-content:center;
      gap:18px;
      margin-top:10px;
      flex-wrap:wrap;
    }
    .site-nav a{
      color:#fff;
      text-decoration:none;
      padding:8px 10px;
      border-radius:6px;
    }
    .site-nav a:hover{
      background:var(--brand);
      color:#000;
    }

    /* HERO */
    .hero{
      display:flex;
      height:420px;
      overflow:hidden;
      margin:18px auto;
      max-width:1500px;
    }
    .hero img{
      width:25%;
      object-fit:cover;
    }

    /* SERVICES */
    #services{
      max-width:var(--maxw);
      margin:auto;
      padding:40px 12px;
    }
    .service-cards{
      display:grid;
      grid-template-columns:repeat(3,1fr);
      gap:18px;
    }
    .card{
      background:#111;
      border-radius:10px;
      overflow:hidden;
      box-shadow:var(--shadow);
    }
    .card img{
      height:200px;
      object-fit:cover;
      width:100%;
    }
    .card h3{
      color:var(--brand);
      margin:12px;
    }
    .card p{
      margin:0 12px 12px;
      font-size:14px;
    }

    /* FOOTER */
    .custom-footer{
      background:#0e0e0e;
      padding:40px 16px;
      color:#aaa;
    }
    .footer-bottom{
      text-align:center;
      margin-top:20px;
      font-size:13px;
    }

    @media(max-width:900px){
      .service-cards{grid-template-columns:repeat(2,1fr)}
    }
    @media(max-width:600px){
      .service-cards{grid-template-columns:1fr}
      .hero img{width:100%}
    }
  </style>
</head>

<body>

<header class="site-header">
  <img src="your-image-url.jpg" class="logo" alt="Zion Logo">
  <h1>Zion Rehabilitation Center</h1>
  <nav class="site-nav">
    <a href="#services">Services</a>
    <a href="#gallery">Gallery</a>
    <a href="#videos">Videos</a>
    <a href="#donate">Donate</a>
  </nav>
</header>

<section class="hero">
  <img src="image 33.jpg">
  <img src="image 11.png">
  <img src="image 17.png">
  <img src="image 32.jpg">
</section>

<section id="services">
  <h2>Our Services</h2>
  <div class="service-cards">
    <div class="card">
      <img src="image 10.jpg">
      <h3>Physical Therapy</h3>
      <p>Restoring strength, movement, and independence.</p>
    </div>
    <div class="card">
      <img src="image 11.png">
      <h3>Occupational Therapy</h3>
      <p>Helping you regain daily life skills.</p>
    </div>
    <div class="card">
      <img src="image 12.jpg">
      <h3>Speech Therapy</h3>
      <p>Improving communication and swallowing abilities.</p>
    </div>
  </div>
</section>

<footer class="custom-footer">
  <div class="footer-bottom">
    © 2025 Zion Rehabilitation Center. All Rights Reserved.
  </div>
</footer>

</body>
</html>
