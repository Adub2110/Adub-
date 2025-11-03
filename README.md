# Creating a multi-page clean construction website for "Unseen Builders Group" with placeholder images and contact form

import os

# define files structure
files_content = {
    "/mnt/data/index.html": """<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Unseen Builders Group</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <header class="site-header">
    <div class="container">
      <h1 class="brand">Unseen Builders Group</h1>
      <nav class="nav">
        <a href="index.html">Home</a>
        <a href="services.html">Services</a>
        <a href="projects.html">Projects</a>
        <a href="about.html">About</a>
        <a href="contact.html">Contact</a>
      </nav>
    </div>
  </header>

  <main>
    <section class="hero">
      <div class="container">
        <h2>Your Trusted Construction Partner in Wisconsin</h2>
        <p>From remodeling to flooring, we deliver top-quality construction services with integrity and precision.</p>
        <a class="cta" href="contact.html">Get in Touch</a>
      </div>
    </section>

    <section class="intro container">
      <h3>What We Do</h3>
      <p>We provide professional construction services across Wisconsin, specializing in remodeling, cabinets, drywall, painting, flooring, and more.</p>
    </section>

    <section class="featured container">
      <h3>Featured Projects</h3>
      <div class="grid">
        <div class="card">
          <img src="placeholder1.jpg" alt="Project 1">
          <h4>Project 1</h4>
        </div>
        <div class="card">
          <img src="placeholder2.jpg" alt="Project 2">
          <h4>Project 2</h4>
        </div>
        <div class="card">
          <img src="placeholder3.jpg" alt="Project 3">
          <h4>Project 3</h4>
        </div>
      </div>
      <a class="btn" href="projects.html">View All Projects</a>
    </section>
  </main>

  <footer class="site-footer">
    <div class="container">
      <p>&copy; <span id="year"></span> Unseen Builders Group — Wisconsin</p>
    </div>
  </footer>

  <script>
    document.getElementById('year').textContent = new Date().getFullYear();
  </script>
</body>
</html>
""",
    "/mnt/data/services.html": """<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Services - Unseen Builders Group</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <header class="site-header">
    <div class="container">
      <h1 class="brand">Unseen Builders Group</h1>
      <nav class="nav">
        <a href="index.html">Home</a>
        <a href="services.html">Services</a>
        <a href="projects.html">Projects</a>
        <a href="about.html">About</a>
        <a href="contact.html">Contact</a>
      </nav>
    </div>
  </header>

  <main>
    <section class="container services">
      <h2>Our Services</h2>
      <ul>
        <li>Remodeling & Renovation</li>
        <li>Cabinet Installation</li>
        <li>Drywall & Painting</li>
        <li>Flooring & Tile Work</li>
        <li>Custom Projects</li>
        <li>Home Additions</li>
      </ul>
      <p>We focus on quality workmanship, timely delivery, and complete customer satisfaction.</p>
    </section>
  </main>

  <footer class="site-footer">
    <div class="container">
      <p>&copy; <span id="year"></span> Unseen Builders Group — Wisconsin</p>
    </div>
  </footer>

  <script>
    document.getElementById('year').textContent = new Date().getFullYear();
  </script>
</body>
</html>
""",
    "/mnt/data/projects.html": """<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Projects - Unseen Builders Group</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <header class="site-header">
    <div class="container">
      <h1 class="brand">Unseen Builders Group</h1>
      <nav class="nav">
        <a href="index.html">Home</a>
        <a href="services.html">Services</a>
        <a href="projects.html">Projects</a>
        <a href="about.html">About</a>
        <a href="contact.html">Contact</a>
      </nav>
    </div>
  </header>

  <main>
    <section class="container projects">
      <h2>Our Projects</h2>
      <div class="grid">
        <div class="card">
          <img src="placeholder1.jpg" alt="Project 1">
          <h4>Project 1</h4>
        </div>
        <div class="card">
          <img src="placeholder2.jpg" alt="Project 2">
          <h4>Project 2</h4>
        </div>
        <div class="card">
          <img src="placeholder3.jpg" alt="Project 3">
          <h4>Project 3</h4>
        </div>
        <div class="card">
          <img src="placeholder4.jpg" alt="Project 4">
          <h4>Project 4</h4>
        </div>
      </div>
    </section>
  </main>

  <footer class="site-footer">
    <div class="container">
      <p>&copy; <span id="year"></span> Unseen Builders Group — Wisconsin</p>
    </div>
  </footer>

  <script>
    document.getElementById('year').textContent = new Date().getFullYear();
  </script>
</body>
</html>
""",
    "/mnt/data/about.html": """<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>About - Unseen Builders Group</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <header class="site-header">
    <div class="container">
      <h1 class="brand">Unseen Builders Group</h1>
      <nav class="nav">
        <a href="index.html">Home</a>
        <a href="services.html">Services</a>
        <a href="projects.html">Projects</a>
        <a href="about.html">About</a>
        <a href="contact.html">Contact</a>
      </nav>
    </div>
  </header>

  <main>
    <section class="container about">
      <h2>About Us</h2>
      <p>Unseen Builders Group is a professional construction company based in Wisconsin. We specialize in residential and commercial projects, delivering high-quality workmanship and excellent customer service.</p>
      <p>Our mission is to transform spaces and exceed client expectations with every project.</p>
    </section>
  </main>

  <footer class="site-footer">
    <div class="container">
      <p>&copy; <span id="year"></span> Unseen Builders Group — Wisconsin</p>
    </div>
  </footer>

  <script>
    document.getElementById('year').textContent = new Date().getFullYear();
  </script>
</body>
</html>
""",
    "/mnt/data/contact.html": """<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Contact - Unseen Builders Group</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <header class="site-header">
    <div class="container">
      <h1 class="brand">Unseen Builders Group</h1>
      <nav class="nav">
        <a href="index.html">Home</a>
        <a href="services.html">Services</a>
        <a href="projects.html">Projects</a>
        <a href="about.html">About</a>
        <a href="contact.html">Contact</a>
      </nav>
    </div>
  </header>

  <main>
    <section class="container contact">
      <h2>Contact Us</h2>
      <p>Have a project or question? Reach out to us!</p>
      <ul>
        <li>Email: <a href="mailto:unseenbuildersgroup@gmail.com">unseenbuildersgroup@gmail.com</a></li>
        <li>Phone: (123) 456-7890</li>
        <li>Location: Wisconsin</li>
      </ul>
      <form action="mailto:unseenbuildersgroup@gmail.com" method="post" enctype="text/plain">
        <label for="name">Name:</label>
        <input type="text" id="name" name="name" required>

        <label for="email">Email:</label>
        <input type="email" id="email" name="email" required>

        <label for="message">Message:</label>
        <textarea id="message" name="message" rows="5" required></textarea>

        <button type="submit">Send</button>
      </form>
    </section>
  </main>

  <footer class="site-footer">
    <div class="container">
      <p>&copy; <span id="year"></span> Unseen Builders Group — Wisconsin</p>
    </div>
  </footer>

  <script>
    document.getElementById('year').textContent = new Date().getFullYear();
  </script>
</body>
</html>
""",
    "/mnt/data/styles.css": """/* styles.css - clean professional layout */
:root{
  --max-width:1100px;
  --accent:#1e90ff;
  --muted:#6b7280;
  --bg:#f7f8fa;
  --card:#ffffff;
  --radius:10px;
  font-family: Inter, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
}
*{box-sizing:border-box}
body{
  margin:0;
  background:var(--bg);
  color:#111827;
  line-height:1.45;
}
.container{
  max-width:var(--max-width);
  margin:0 auto;
  padding:1rem;
}
.site-header{
  background:linear-gradient(90deg, rgba(30,144,255,0.08), rgba(30,144,255,0.03));
  border-bottom:1px solid rgba(0,0,0,0.04);
}
.site-header .container{
  display:flex;
  align-items:center;
  justify-content:space-between;
  gap:1rem;
}
.brand{
  margin:0;
  font-size:1.25rem;
  letter-spacing:0.2px;
}
.nav a{
  text-decoration:none;
  color:var(--muted);
  margin-left:0.75rem;
  font-weight:600;
}
.hero{
  padding:3.5rem 1rem;
  text-align:center;
  background: var(--card);
  margin:1rem;
  border-radius:var(--radius);
  box-shadow:0 6px 20px rgba(16,24,40,0.06);
}
.hero h2{margin:0 0 0.5rem 0}
.cta{
  display:inline-block;
  margin-top:1rem;
  padding:0.6rem 1rem;
  background:var(--accent);
  color:white;
  text-decoration:none;
  border-radius:8px;
  font-weight:700;
}
.grid{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(200px,1fr));
  gap:1rem;
}
.card{
  background:var(--card);
  padding:1rem;
  border-radius:12px;
  box-shadow:0 6px 18px rgba(16,24,40,0.04);
  text-align:center;
}
.card img{
  width:100%;
  border-radius:8px;
  margin-bottom:0.5rem;
}
.btn{
  display:inline-block;
  margin-top:0.5rem;
  text-decoration:none;
  color:var(--accent);
  font-weight:700;
}
.about, .services, .projects, .contact, .intro, .featured{
  background:transparent;
  padding:1rem;
  margin:1rem;
  border-radius:8px;
}
.site-footer{
  padding:1rem 0;
  text-align:center;
  color:var(--muted);
  font-size:0.95rem;
  margin-top:2rem;
}
form{
  display:flex;
  flex-direction:column;
  gap:0.5rem;
  margin-top:1rem;
}
input, textarea{
  padding:0.5rem;
  border-radius:6px;
  border:1px solid #ccc;
  font-size:1rem;
}
button{
  padding:0.6rem 1rem;
  background:var(--accent);
  color:white;
  border:none;
  border-radius:6px;
  cursor:pointer;
  font-weight:700;
}
@media (max-width:700px){
  .site-header .container{flex-direction:column;align-items:flex-start}
  .nav{margin-top:0.5rem}
}"""
}

# Write all files
for path, content in files_content.items():
    with open(path, 'w', encoding='utf-8') as f:
        f.write(content)

# list files
file_list = list(files_content.keys())
out = "Created multi-page Unseen Builders Group website files:\n\n"
for f in file_list:
    out += f"- {os.path.basename(f)} — sandbox:{f}\n"
out
