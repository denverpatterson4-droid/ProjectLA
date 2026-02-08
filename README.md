<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Your Site Name</title>
  <style>
    /* GLOBAL STYLES */
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: #f8f8f8;
      color: #333;
    }
    a {
      text-decoration: none;
      color: inherit;
    }

    /* NAVIGATION */
    nav {
      background: #111;
      padding: 10px 20px;
      position: sticky;
      top: 0;
      z-index: 100;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }
    nav .logo {
      color: #fff;
      font-size: 24px;
      font-weight: bold;
    }
    nav .links a {
      margin-left: 15px;
      color: #fff;
      font-size: 16px;
    }

    /* HERO SECTION */
    #hero {
      background: url('hero-image.jpg') center/cover no-repeat;
      height: 70vh;
      display: flex;
      justify-content: center;
      align-items: center;
      text-align: center;
      color: white;
      padding: 0 20px;
    }
    #hero h1 {
      font-size: 48px;
      margin-bottom: 10px;
    }
    #hero p {
      font-size: 20px;
      margin-bottom: 20px;
    }
    .btn {
      padding: 12px 25px;
      background: #007bff;
      color: white;
      font-weight: bold;
      border-radius: 5px;
      transition: 0.3s;
    }
    .btn:hover {
      background: #0056cc;
    }

    /* SECTIONS */
    section {
      padding: 60px 20px;
    }
    .section-title {
      font-size: 28px;
      text-align: center;
      margin-bottom: 20px;
    }
    .features {
      display: flex;
      flex-wrap: wrap;
      gap: 20px;
      justify-content: center;
    }
    .feature {
      background: white;
      border-radius: 6px;
      padding: 20px;
      width: 280px;
      box-shadow: 0 2px 6px rgba(0,0,0,0.1);
      text-align: center;
    }
    .feature h3 {
      margin-bottom: 10px;
      font-size: 20px;
    }

    /* FOOTER */
    footer {
      background: #111;
      color: #ccc;
      text-align: center;
      padding: 15px;
      font-size: 14px;
    }

    /* RESPONSIVE */
    @media(max-width: 600px) {
      #hero h1 { font-size: 36px; }
      #hero p { font-size: 18px; }
    }
  </style>
</head>

<body>

  <!-- NAVIGATION -->
  <nav>
    <div class="logo">Your Logo</div>
    <div class="links">
      <a href="#about">About</a>
      <a href="#features">Features</a>
      <a href="#contact">Contact</a>
    </div>
  </nav>

  <!-- HERO -->
  <section id="hero">
    <div>
      <h1>Welcome to Your Site</h1>
      <p>Put your main message or slogan here</p>
      <a href="#about" class="btn">Learn More</a>
    </div>
  </section>

  <!-- ABOUT -->
  <section id="about">
    <h2 class="section-title">About Us</h2>
    <p style="max-width: 700px; margin: auto; text-align: center;">
      This is where you describe your site, what it offers, and why people should care. Edit this text!
    </p>
  </section>

  <!-- FEATURES -->
  <section id="features" style="background: #fff;">
    <h2 class="section-title">Features</h2>
    <div class="features">
      <div class="feature">
        <h3>Feature Title 1</h3>
        <p>Short feature description here.</p>
      </div>
      <div class="feature">
        <h3>Feature Title 2</h3>
        <p>Short feature description here.</p>
      </div>
      <div class="feature">
        <h3>Feature Title 3</h3>
        <p>Short feature description here.</p>
      </div>
    </div>
  </section>

  <!-- CONTACT -->
  <section id="contact">
    <h2 class="section-title">Get in Touch</h2>
    <p style="text-align:center;">Email: yourname@example.com</p>
  </section>

  <!-- FOOTER -->
  <footer>
    &copy; 2026 YourSiteName. All rights reserved.
  </footer>

</body>
</html>
