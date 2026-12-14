DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="Portfolio of Harikaran J, Electronics and Communication Engineering student.">
  <title>Harikaran J | ECE Portfolio</title>
  <style>
    :root{--bg:#080d18;--panel:#111a2b;--panel2:#0d1524;--text:#edf3ff;--muted:#a5b2c8;--accent:#53b7ff;--accent2:#8b7cff;--line:rgba(255,255,255,.10)}
    *{box-sizing:border-box;margin:0;padding:0;scroll-behavior:smooth}
    body{font-family:Inter,Segoe UI,Arial,sans-serif;background:radial-gradient(circle at 80% 0%,#172747 0,transparent 30%),var(--bg);color:var(--text);line-height:1.65}
    a{color:inherit;text-decoration:none}.container{width:min(1100px,90%);margin:auto}
    header{position:sticky;top:0;z-index:10;background:rgba(8,13,24,.88);backdrop-filter:blur(14px);border-bottom:1px solid var(--line)}
    nav{min-height:72px;display:flex;align-items:center;justify-content:space-between;gap:20px}
    .logo{font-weight:800;font-size:1.15rem;letter-spacing:.5px}.logo span{color:var(--accent)}
    .navlinks{display:flex;gap:22px;list-style:none;color:var(--muted);font-size:.92rem}.navlinks a:hover{color:var(--accent)}
    .menu{display:none;background:none;color:var(--text);border:1px solid var(--line);padding:7px 11px;border-radius:9px;font-size:1.1rem}
    section{padding:88px 0;scroll-margin-top:70px}.hero{min-height:calc(100vh - 72px);display:grid;grid-template-columns:1.35fr .8fr;align-items:center;gap:50px;padding-top:65px}
    .eyebrow{color:var(--accent);font-weight:700;letter-spacing:2px;text-transform:uppercase;font-size:.78rem}
    h1{font-size:clamp(2.8rem,6vw,5rem);line-height:1.08;margin:14px 0}.gradient{background:linear-gradient(90deg,var(--accent),var(--accent2));-webkit-background-clip:text;background-clip:text;color:transparent}
    .hero p,.section-intro{color:var(--muted);max-width:650px}.actions{display:flex;gap:14px;flex-wrap:wrap;margin-top:28px}
    .btn{display:inline-flex;align-items:center;justify-content:center;padding:11px 18px;border-radius:10px;font-weight:700;border:1px solid var(--line);transition:.2s}
    .btn.primary{background:linear-gradient(100deg,#168bd5,#665ce8);border:0}.btn:hover{transform:translateY(-2px)}
    .portrait-wrap{justify-self:center;position:relative}.portrait{width:min(300px,70vw);aspect-ratio:1;border-radius:28px;border:1px solid rgba(83,183,255,.45);background:linear-gradient(145deg,#182943,#101827);display:flex;align-items:center;justify-content:center;overflow:hidden;box-shadow:0 25px 80px rgba(30,130,220,.18)}
    .portrait img{width:100%;height:100%;object-fit:cover}.portrait .placeholder{text-align:center;color:var(--muted);padding:25px}.portrait .placeholder strong{display:block;color:var(--text);font-size:1.2rem;margin-bottom:7px}
    .tag{display:inline-block;margin:7px 6px 0 0;padding:6px 11px;border-radius:30px;background:rgba(83,183,255,.10);border:1px solid rgba(83,183,255,.2);color:#b9e3ff;font-size:.82rem}
    .section-title{font-size:clamp(1.9rem,4vw,2.6rem);margin-bottom:10px}.section-intro{margin-bottom:30px}
    .grid{display:grid;grid-template-columns:repeat(2,1fr);gap:18px}.card{background:linear-gradient(145deg,var(--panel),var(--panel2));border:1px solid var(--line);border-radius:16px;padding:23px}
    .card h3{margin-bottom:8px}.card p,.card li{color:var(--muted)}.card ul{padding-left:20px;margin-top:8px}
    .skills{display:flex;flex-wrap:wrap;gap:10px}.skill{padding:10px 14px;background:var(--panel);border:1px solid var(--line);border-radius:10px;color:#d8e8ff}
    .timeline{border-left:2px solid rgba(83,183,255,.45);padding-left:22px;margin-left:8px}.timeline .card{margin-bottom:16px}
    .meta{color:var(--accent);font-size:.85rem;font-weight:700;margin-bottom:5px}
    .contact-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:14px}.contact-item{background:var(--panel);border:1px solid var(--line);padding:16px;border-radius:12px}
    .contact-item small{display:block;color:var(--muted)}footer{padding:28px 0;border-top:1px solid var(--line);color:var(--muted);text-align:center;font-size:.9rem}
    .note{font-size:.85rem;color:var(--muted);margin-top:15px}.top{position:fixed;right:20px;bottom:20px;background:#168bd5;color:white;border:0;border-radius:50%;width:42px;height:42px;cursor:pointer;display:none}
    @media(max-width:760px){.hero{grid-template-columns:1fr;text-align:center;padding-top:55px}.hero p{margin:auto}.actions{justify-content:center}.portrait-wrap{grid-row:1}.grid,.contact-grid{grid-template-columns:1fr}.navlinks{display:none;position:absolute;top:72px;left:0;right:0;background:#0b1322;padding:20px;flex-direction:column;border-bottom:1px solid var(--line)}.navlinks.open{display:flex}.menu{display:block}.hero{min-height:auto}section{padding:65px 0}}
  </style>
</head>
<body>
<header>
  <nav class="container">
    <a class="logo" href="#home">HARIKARAN<span>.</span></a>
    <button class="menu" id="menuBtn" aria-label="Open navigation">☰</button>
    <ul class="navlinks" id="navlinks">
      <li><a href="#about">About</a></li><li><a href="#skills">Skills</a></li><li><a href="#education">Education</a></li><li><a href="#experience">Internship</a></li><li><a href="#projects">Projects</a></li><li><a href="#contact">Contact</a></li>
    </ul>
  </nav>
</header>

<main>
  <section class="container hero" id="home">
    <div>
      <div class="eyebrow">Electronics & Communication Engineering</div>
      <h1>Hi, I'm <span class="gradient">Harikaran J</span></h1>
      <h2 style="font-size:1.25rem;font-weight:600;margin-bottom:14px">ECE Student | Embedded Systems | IoT | VLSI</h2>
      <p>I am an Electronics and Communication Engineering student at SIMATS University, interested in electronics, embedded technologies, and practical engineering solutions. I enjoy learning new technologies and turning ideas into working projects.</p>
      <div class="actions"><a class="btn primary" href="#projects">Explore My Projects</a><a class="btn" href="#contact">Contact Me</a></div>
      <div style="margin-top:22px"><span class="tag">C</span><span class="tag">Java</span><span class="tag">Embedded Systems</span><span class="tag">IoT</span><span class="tag">VLSI Design</span></div>
    </div>
    <div class="portrait-wrap">
      <div class="portrait">
        <img src="profile.jpg" alt="Harikaran J profile photo" onerror="this.style.display='none';this.nextElementSibling.style.display='block'">
        <div class="placeholder" style="display:none"><strong>Add your photo</strong>Place your image in this folder and name it <b>profile.jpg</b>.</div>
      </div>
    </div>
  </section>

  <section id="about" style="background:rgba(255,255,255,.018)">
    <div class="container">
      <div class="eyebrow">Get to know me</div><h2 class="section-title">About Me</h2>
      <p class="section-intro">I am pursuing a B.E. in Electronics and Communication Engineering. I have a foundation in programming and electronics, and I am eager to strengthen my technical skills through hands-on projects, teamwork, and continuous learning.</p>
      <div class="grid">
        <article class="card"><h3>Career Objective</h3><p>To begin my career in a challenging engineering role where I can apply my knowledge of electronics, programming, and embedded systems while continuing to learn and contribute to real-world projects.</p></article>
        <article class="card"><h3>Interests</h3><p>Embedded systems, Internet of Things, VLSI design, electronics projects, and technology-based problem solving.</p></article>
      </div>
    </div>
  </section>

  <section id="skills"><div class="container">
    <div class="eyebrow">What I work with</div><h2 class="section-title">Technical Skills</h2><p class="section-intro">A selection of my current technical skills and areas of interest.</p>
    <div class="skills"><span class="skill">C Programming</span><span class="skill">Java</span><span class="skill">VLSI Design</span><span class="skill">Embedded Systems</span><span class="skill">Internet of Things (IoT)</span><span class="skill">PLC Programming</span><span class="skill">Electronics Fundamentals</span></div>
  </div></section>

  <section id="education" style="background:rgba(255,255,255,.018)"><div class="container">
    <div class="eyebrow">Academic background</div><h2 class="section-title">Education</h2>
    <div class="timeline">
      <article class="card"><div class="meta">2023 – 2027 (expected)</div><h3>B.E. – Electronics and Communication Engineering</h3><p>SIMATS University</p><p>CGPA: 8.1 (as last provided)</p></article>
      <article class="card"><div class="meta">Higher Secondary Education</div><h3>Class 12</h3><p>Percentage: 72% (as last provided)</p></article>
      <article class="card"><div class="meta">Secondary Education</div><h3>Class 10</h3><p>All subjects passed.</p></article>
    </div>
  </div></section>

  <section id="experience"><div class="container">
    <div class="eyebrow">Practical learning</div><h2 class="section-title">Internship Experience</h2>
    <article class="card"><div class="meta">Internship</div><h3>RK Automation Solutions</h3><p>Gained exposure to PLC programming and VLSI design through internship learning and practical activities.</p><p class="note">Add your internship dates, specific tools, and responsibilities to make this section more detailed.</p></article>
    <article class="card" style="margin-top:16px"><h3>Certifications & Achievements</h3><p>Completed an NPTEL course. Add the course title and certificate link when available.</p></article>
  </div></section>

  <section id="projects" style="background:rgba(255,255,255,.018)"><div class="container">
    <div class="eyebrow">Things I've worked on</div><h2 class="section-title">Featured Project</h2>
    <article class="card">
      <div class="meta">Academic / Capstone Project</div><h3>Development of FormulaVault: A Compact Formula Memory Device</h3>
      <p>FormulaVault is a compact electronic device concept designed to store and display useful academic formulas in an accessible format. It aims to help students quickly refer to important formulas across subjects.</p>
      <ul><li>Designed around the idea of a portable formula reference device.</li><li>Organizes formulas into subject-based categories.</li><li>Focuses on simple navigation and quick access to stored information.</li></ul>
      <p class="note">Add your actual controller, display, buttons, storage method, photos, and project status before publishing.</p>
    </article>
  </div></section>

  <section id="contact"><div class="container">
    <div class="eyebrow">Let's connect</div><h2 class="section-title">Contact Me</h2><p class="section-intro">I am open to learning opportunities, internships, and entry-level engineering opportunities.</p>
    <div class="contact-grid">
      <div class="contact-item"><small>Email</small><strong>your-email@example.com</strong></div>
      <div class="contact-item"><small>Location</small><strong>Tiruvannamalai, Tamil Nadu, India</strong></div>
      <div class="contact-item"><small>LinkedIn</small><strong>Add your LinkedIn profile URL</strong></div>
      <div class="contact-item"><small>GitHub</small><strong>Add your GitHub profile URL</strong></div>
    </div>
    <p class="note">Replace the sample email and profile details with your real contact links before sharing this portfolio.</p>
  </div></section>
</main>
<footer><div class="container">© <span id="year"></span> Harikaran J. Designed with HTML, CSS & JavaScript.</div></footer>
<button class="top" id="topBtn" aria-label="Back to top">↑</button>
<script>
  const menuBtn=document.getElementById('menuBtn');
  const navlinks=document.getElementById('navlinks');
  menuBtn.addEventListener('click',()=>navlinks.classList.toggle('open'));
  navlinks.querySelectorAll('a').forEach(link=>link.addEventListener('click',()=>navlinks.classList.remove('open')));
  document.getElementById('year').textContent=new Date().getFullYear();
  const topBtn=document.getElementById('topBtn');
  window.addEventListener('scroll',()=>{topBtn.style.display=window.scrollY>400?'block':'none'});
  topBtn.addEventListener('click',()=>window.scrollTo({top:0,behavior:'smooth'}));
</script>
</body>
</html>
