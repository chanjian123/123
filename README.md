
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Foshan Gerixi Electronics Co., Ltd</title>

<style>
body{
  margin:0;
  background:#07110f;
  color:white;
  font-family:Arial, sans-serif;
}

.header{
  padding:22px 8%;
  display:flex;
  justify-content:space-between;
  align-items:center;
  background:rgba(0,0,0,0.55);
}

.logo{
  font-size:22px;
  font-weight:bold;
}

.nav a{
  color:white;
  text-decoration:none;
  margin-left:28px;
  font-size:15px;
}

.hero{
  min-height:620px;
  padding:80px 8%;
  background:linear-gradient(120deg,rgba(0,0,0,.75),rgba(0,0,0,.25)),
  url('solar-bg.jpg') center/cover;
  display:flex;
  align-items:center;
}

.hero-content{
  max-width:760px;
}

.hero h1{
  font-size:58px;
  line-height:1.15;
  margin-bottom:25px;
}

.hero p{
  font-size:21px;
  line-height:1.8;
  color:#d6d6d6;
}

.btn{
  display:inline-block;
  margin-top:35px;
  padding:15px 36px;
  background:#18c77a;
  color:white;
  text-decoration:none;
  border-radius:50px;
  font-weight:bold;
}

.section{
  padding:80px 8%;
}

.section h2{
  font-size:38px;
  margin-bottom:20px;
}

.section-desc{
  color:#b8b8b8;
  font-size:18px;
  max-width:850px;
  line-height:1.8;
}

.grid{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(260px,1fr));
  gap:24px;
  margin-top:40px;
}

.card{
  background:#101d1a;
  border:1px solid rgba(255,255,255,.08);
  border-radius:24px;
  padding:30px;
}

.card img{
  width:100%;
  border-radius:18px;
  margin-bottom:20px;
}

.card h3{
  font-size:24px;
  margin-bottom:12px;
}

.card p{
  color:#b8b8b8;
  line-height:1.7;
}

.market{
  background:#0d1715;
}

.badges{
  display:flex;
  flex-wrap:wrap;
  gap:14px;
  margin-top:30px;
}

.badge{
  padding:12px 22px;
  border-radius:50px;
  background:rgba(24,199,122,.15);
  border:1px solid rgba(24,199,122,.35);
  color:#8dffc4;
}

.footer{
  padding:45px 8%;
  background:#030706;
  color:#aaa;
  text-align:center;
}

@media(max-width:768px){
  .header{
    flex-direction:column;
    gap:15px;
  }

  .nav a{
    margin:0 10px;
  }

  .hero h1{
    font-size:38px;
  }

  .hero p{
    font-size:17px;
  }
}
</style>
</head>

<body>

<div class="header">
  <div class="logo">Foshan Gerixi Electronics Co., Ltd</div>
  <div class="nav">
    <a href="#products">Products</a>
    <a href="#about">About</a>
    <a href="#markets">Markets</a>
    <a href="#contact">Contact</a>
  </div>
</div>

<div class="hero">
  <div class="hero-content">
    <h1>Reliable Solar Power Solutions for Global Markets</h1>
    <p>
      Foshan Gerixi Electronics Co., Ltd specializes in solar charge controllers
      and inverters, providing stable and practical energy solutions for customers
      across Southeast Asia, the Middle East and Africa.
    </p>
    <a class="btn" href="#contact">Contact Us</a>
  </div>
</div>

<div class="section" id="products">
  <h2>Our Products</h2>
  <p class="section-desc">
    We focus on solar power electronic products designed for off-grid,
    residential, commercial and regional energy applications.
  </p>

  <div class="grid">
    <div class="card">
      <img src="controller.jpg">
      <h3>Solar Charge Controllers</h3>
      <p>
        Designed to manage solar panel charging, protect batteries,
        and improve system stability for solar energy projects.
      </p>
    </div>

    <div class="card">
      <img src="inverter.jpg">
      <h3>Solar Inverters</h3>
      <p>
        Converts DC power into AC power for household, commercial and
        off-grid power supply applications.
      </p>
    </div>

    <div class="card">
      <img src="solar-system.jpg">
      <h3>Solar Power Solutions</h3>
      <p>
        Suitable for solar energy systems, backup power, rural electricity
        supply and overseas energy projects.
      </p>
    </div>
  </div>
</div>

<div class="section" id="about">
  <h2>About Gerixi</h2>
  <p class="section-desc">
    Foshan Gerixi Electronics Co., Ltd is committed to the solar power electronics
    industry, focusing on product practicality, stable quality and international
    market cooperation. Our products serve customers in multiple overseas regions
    and support distributors, project contractors and energy solution partners.
  </p>
</div>

<div class="section market" id="markets">
  <h2>Global Market Coverage</h2>
  <p class="section-desc">
    Gerixi has actively expanded into overseas markets and built business
    connections in Southeast Asia, the Middle East, Africa and other emerging
    solar energy regions.
  </p>

  <div class="badges">
    <div class="badge">Southeast Asia</div>
    <div class="badge">Middle East</div>
    <div class="badge">Africa</div>
    <div class="badge">Off-grid Projects</div>
    <div class="badge">Distributor Cooperation</div>
  </div>
</div>

<div class="section" id="contact">
  <h2>Contact Us</h2>
  <p class="section-desc">
    For product inquiry, cooperation, quotation or distribution opportunities,
    please contact Foshan Gerixi Electronics Co., Ltd.
  </p>

  <a class="btn" href="mailto:sales@example.com">Send Inquiry</a>
</div>

<div class="footer">
  © 2026 Foshan Gerixi Electronics Co., Ltd. All Rights Reserved.
</div>

</body>
</html>
