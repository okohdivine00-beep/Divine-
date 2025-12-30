<!DOCTYPE html><html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>My Website</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: Arial, sans-serif; }
    body { background: #f5f7fb; color: #222; line-height: 1.6; }
    header { background: linear-gradient(135deg, #4f46e5, #6366f1); color: white; padding: 3rem 1.5rem; text-align: center; }
    header h1 { font-size: 2.5rem; margin-bottom: 0.5rem; }
    header p { font-size: 1.1rem; opacity: 0.95; }nav { background: white; box-shadow: 0 2px 8px rgba(0,0,0,0.05); }
nav ul { display: flex; justify-content: center; list-style: none; }
nav li { margin: 0.8rem 1.2rem; }
nav a { text-decoration: none; color: #333; font-weight: 600; }
nav a:hover { color: #4f46e5; }

section { padding: 3rem 1.5rem; max-width: 1000px; margin: auto; }
section h2 { font-size: 2rem; margin-bottom: 1rem; color: #4f46e5; }

.cards { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 1.5rem; }
.card { background: white; padding: 1.5rem; border-radius: 12px; box-shadow: 0 6px 20px rgba(0,0,0,0.08); }
.card h3 { margin-bottom: 0.5rem; }

footer { background: #111827; color: #e5e7eb; text-align: center; padding: 1.5rem; margin-top: 3rem; }

button { background: #4f46e5; color: white; border: none; padding: 0.7rem 1.4rem; border-radius: 8px; cursor: pointer; font-size: 1rem; }
button:hover { background: #4338ca; }

@media (max-width: 600px) {
  header h1 { font-size: 2rem; }
}

  </style>
</head>
<body>  <header>
    <h1>Welcome to My Website</h1>
    <p>A clean, modern website built just for you</p>
    <button onclick="document.getElementById('about').scrollIntoView({behavior:'smooth'})">Get Started</button>
  </header>  <nav>
    <ul>
      <li><a href="#about">About</a></li>
      <li><a href="#services">Services</a></li>
      <li><a href="#contact">Contact</a></li>
    </ul>
  </nav>  <section id="about">
    <h2>About</h2>
    <p>This is a starter website you can customize for a personal brand, business, portfolio, or blog. The layout is responsive and works on phones, tablets, and computers.</p>
  </section>  <section id="services">
    <h2>What I Offer</h2>
    <div class="cards">
      <div class="card">
        <h3>Service One</h3>
        <p>Describe your first service or feature here.</p>
      </div>
      <div class="card">
        <h3>Service Two</h3>
        <p>Describe your second service or feature here.</p>
      </div>
      <div class="card">
        <h3>Service Three</h3>
        <p>Describe your third service or feature here.</p>
      </div>
    </div>
  </section>  <section id="contact">
    <h2>Contact</h2>
    <p>You can put your email, phone number, or social media links here.</p>
  </section>  <footer>
    <p>© 2025 My Website. All rights reserved.</p>
  </footer></body>
</html>
