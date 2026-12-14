# html-portfolio

<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#050914">
<title>BOULAROUAH | Portfolio</title>

<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap" rel="stylesheet">

<style>
:root {
  --bg:#050914;
  --panel:#0b1528;
  --blue:#168bff;
  --cyan:#00e5ff;
  --white:#eef7ff;
  --muted:#91a5bd;
}

* {
  margin:0;
  padding:0;
  box-sizing:border-box;
  scroll-behavior:smooth;
}

body {
  background:var(--bg);
  color:var(--white);
  font-family:Inter,sans-serif;
  overflow-x:hidden;
}

#particles {
  position:fixed;
  inset:0;
  width:100%;
  height:100%;
  z-index:-1;
  pointer-events:none;
}

a {text-decoration:none;color:inherit}

header {
  position:fixed;
  top:0;
  width:100%;
  z-index:100;
  background:#050914dd;
  backdrop-filter:blur(15px);
  border-bottom:1px solid #168bff25;
}

nav {
  max-width:1150px;
  margin:auto;
  padding:20px 25px;
  display:flex;
  align-items:center;
  justify-content:space-between;
}

.logo {
  font-size:22px;
  font-weight:900;
  letter-spacing:2px;
}

.logo span {color:var(--cyan)}

.nav-links {
  display:flex;
  list-style:none;
  gap:30px;
}

.nav-links a {
  font-size:13px;
  color:var(--muted);
  transition:.3s;
}

.nav-links a:hover {color:var(--cyan)}

.menu-btn {
  display:none;
  border:0;
  color:white;
  background:none;
  font-size:25px;
  cursor:pointer;
}

section {
  max-width:1150px;
  margin:auto;
  padding:110px 25px;
}

.hero {
  min-height:100vh;
  display:flex;
  align-items:center;
  justify-content:space-between;
  gap:45px;
}

.hero-content {max-width:650px}

.tag {
  display:inline-block;
  padding:10px 17px;
  border:1px solid #168bff65;
  color:var(--cyan);
  border-radius:30px;
  font-size:11px;
  letter-spacing:2px;
  background:#168bff12;
  margin-bottom:30px;
}

.hero h1 {
  font-size:clamp(48px,7vw,85px);
  line-height:1.04;
  letter-spacing:-5px;
  font-weight:900;
}

.gradient {
  background:linear-gradient(90deg,#168bff,#00e5ff);
  background-clip:text;
  -webkit-background-clip:text;
  color:transparent;
}

.hero p {
  color:var(--muted);
  line-height:1.9;
  margin:25px 0 30px;
  max-width:550px;
  font-size:15px;
}

.buttons {
  display:flex;
  gap:15px;
  flex-wrap:wrap;
}

.btn {
  padding:15px 24px;
  border-radius:9px;
  font-size:13px;
  font-weight:700;
  display:inline-block;
  transition:.3s;
}

.primary {
  background:linear-gradient(90deg,#087cff,#00bce8);
  color:white;
  box-shadow:0 0 25px #168bff50;
}

.secondary {
  border:1px solid #168bff70;
}

.btn:hover {
  transform:translateY(-5px);
  box-shadow:0 0 30px #00bfff65;
}

.profile {
  width:300px;
  height:300px;
  flex-shrink:0;
  border-radius:50%;
  border:2px solid var(--cyan);
  box-shadow:0 0 35px #168bff70, inset 0 0 30px #168bff30;
  display:flex;
  align-items:center;
  justify-content:center;
  position:relative;
  animation:float 4s ease-in-out infinite;
  background:radial-gradient(circle,#123b64,#07101f 70%);
}

.profile img {
  width:100%;
  height:100%;
  object-fit:cover;
  border-radius:50%;
}

.profile-placeholder {
  font-size:75px;
  font-weight:900;
  color:var(--cyan);
}

@keyframes float {
  0%,100% {transform:translateY(0)}
  50% {transform:translateY(-15px)}
}

.section-title {
  font-size:38px;
  font-weight:900;
  margin-bottom:15px;
}

.subtitle {
  color:var(--muted);
  margin-bottom:40px;
  line-height:1.8;
}

.grid {
  display:grid;
  grid-template-columns:repeat(2,1fr);
  gap:20px;
}

.card {
  padding:30px;
  border:1px solid #168bff25;
  background:linear-gradient(145deg,#0d1b32,#080f1d);
  border-radius:16px;
  transition:.3s;
  transform-style:preserve-3d;
}

.card:hover {
  border-color:var(--cyan);
  box-shadow:0 10px 40px #168bff20;
  transform:translateY(-7px);
}

.card h3 {margin-bottom:15px}

.card p {
  color:var(--muted);
  line-height:1.9;
  font-size:14px;
}

.skills {
  display:grid;
  grid-template-columns:repeat(4,1fr);
  gap:15px;
}

.skill {
  background:var(--panel);
  border:1px solid #168bff25;
  padding:25px 10px;
  border-radius:13px;
  text-align:center;
  transition:.3s;
}

.skill:hover {
  border-color:var(--cyan);
  box-shadow:0 0 20px #168bff30;
  transform:translateY(-5px);
}

.skill span {
  font-size:32px;
  display:block;
  margin-bottom:12px;
}

.skill h3 {font-size:13px}

.project-icon {
  height:170px;
  border-radius:12px;
  background:linear-gradient(135deg,#075985,#0b1528,#172554);
  display:flex;
  align-items:center;
  justify-content:center;
  font-size:55px;
  margin-bottom:22px;
}

.project a {
  display:inline-block;
  margin-top:20px;
  color:var(--cyan);
  font-size:13px;
  font-weight:700;
}

.cv {
  margin-top:20px;
  display:inline-block;
  border:1px solid var(--cyan);
  color:var(--cyan);
}

.contact {
  text-align:center;
  padding:65px 25px;
  background:linear-gradient(135deg,#087cff20,#00e5ff10);
  border:1px solid #168bff45;
  border-radius:20px;
}

.contact p {
  color:var(--muted);
  margin:20px auto 30px;
  line-height:1.8;
  max-width:500px;
}

footer {
  padding:30px;
  text-align:center;
  color:var(--muted);
  border-top:1px solid #168bff25;
  font-size:12px;
}

footer span {color:var(--cyan)}

.reveal {
  opacity:0;
  transform:translateY(30px);
  transition:.8s;
}

.reveal.visible {
  opacity:1;
  transform:translateY(0);
}

#cursor {
  position:fixed;
  width:12px;
  height:12px;
  background:var(--cyan);
  border-radius:50%;
  pointer-events:none;
  z-index:999;
  box-shadow:0 0 15px var(--cyan);
  display:none;
}

@media(pointer:fine) {
  #cursor {display:block}
  body {cursor:none}
  a,button {cursor:none}
}

@media(max-width:800px) {
  .hero {
    flex-direction:column-reverse;
    text-align:center;
    padding-top:130px;
  }

  .hero-content {display:flex;flex-direction:column;align-items:center}

  .profile {width:210px;height:210px}

  .nav-links {
    display:none;
    position:absolute;
    top:65px;
    left:0;
    width:100%;
    background:#091326;
    padding:25px;
    flex-direction:column;
  }

  .nav-links.active {display:flex}
  .menu-btn {display:block}
  .skills {grid-template-columns:repeat(2,1fr)}
  .grid {grid-template-columns:1fr}
  .hero h1 {letter-spacing:-3px}
  .section-title {font-size:30px}
}
</style>
</head>

<body>

<canvas id="particles"></canvas>
<div id="cursor"></div>

<header>
<nav>
  <a class="logo" href="#home">BOULA<span>ROUAH.</span></a>
  <button class="menu-btn" id="menuBtn" aria-label="Menu">☰</button>

  <ul class="nav-links" id="navLinks">
    <li><a href="#home">Accueil</a></li>
    <li><a href="#about">À propos</a></li>
    <li><a href="#skills">Compétences</a></li>
    <li><a href="#projects">Projets</a></li>
    <li><a href="#contact">Contact</a></li>
  </ul>
</nav>
</header>

<main>

<section class="hero" id="home">

  <div class="hero-content">
    <div class="tag">✦ ÉTUDIANT • FUTURE GENERATION</div>

    <h1>HELLO,<br>MOI C'EST<br><span class="gradient">BOULAROUAH.</span></h1>

    <p>
      Bienvenue dans mon univers numérique.
      Je suis étudiant, passionné par la technologie,
      l'innovation et la créativité.
      Chaque jour est une nouvelle occasion
      d'apprendre et de progresser.
    </p>

    <div class="buttons">
      <a href="#projects" class="btn primary">Mes projets ↗</a>
      <a href="#contact" class="btn secondary">Me contacter</a>
    </div>

    <a href="cv.pdf" download class="btn cv">📄 Télécharger mon CV</a>
  </div>

  <div class="profile">
    <!-- Place ta photo dans le dossier sous le nom profile.jpg -->
    <img src="profile.jpg" alt="Photo de BOULAROUAH"
      onerror="this.style.display='none';this.nextElementSibling.style.display='block'">
    <span class="profile-placeholder" style="display:none">B.</span>
  </div>

</section>

<section id="about">
  <div class="reveal">
    <h2 class="section-title">À propos de <span class="gradient">moi.</span></h2>
    <p class="subtitle">Un étudiant ambitieux, curieux et motivé.</p>
  </div>

  <div class="grid reveal">
    <div class="card">
      <h3>🚀 Mon parcours</h3>
      <p>
        Je suis étudiant et je développe mes connaissances
        dans différents domaines. J'aime découvrir,
        apprendre et relever de nouveaux défis.
      </p>
    </div>

    <div class="card">
      <h3>🎯 Mes ambitions</h3>
      <p>
        Mon objectif est de développer mes compétences,
        acquérir de l'expérience et construire
        un avenir dans le monde du numérique.
      </p>
    </div>
  </div>
</section>

<section id="skills">
  <div class="reveal">
    <h2 class="section-title">Mes <span class="gradient">compétences.</span></h2>
    <p class="subtitle">Mes domaines d'intérêt et d'apprentissage.</p>
  </div>

  <div class="skills reveal">
    <div class="skill"><span>💻</span><h3>Informatique</h3></div>
    <div class="skill"><span>🌐</span><h3>Web</h3></div>
    <div class="skill"><span>🎨</span><h3>Créativité</h3></div>
    <div class="skill"><span>🧠</span><h3>Innovation</h3></div>
  </div>
</section>

<section id="projects">
  <div class="reveal">
    <h2 class="section-title">Mes <span class="gradient">projets.</span></h2>
    <p class="subtitle">Mes réalisations et mes expériences.</p>
  </div>

  <div class="grid reveal">
    <div class="card">
      <div class="project-icon">🌌</div>
      <h3>Projet 01</h3>
      <p>Présente ici ton premier projet et explique ton travail.</p>
      <a href="#">Découvrir le projet ↗</a>
    </div>

    <div class="card">
      <div class="project-icon">⚡</div>
      <h3>Projet 02</h3>
      <p>Ajoute une deuxième réalisation et ses technologies.</p>
      <a href="#">Découvrir le projet ↗</a>
    </div>
  </div>
</section>

<section id="contact">
  <div class="contact reveal">
    <h2 class="section-title">On reste en <span class="gradient">contact ?</span></h2>
    <p>
      Une idée, une opportunité ou un projet ?
      Je serais ravi d'échanger avec toi.
    </p>
    <a href="mailto:tonemail@example.com" class="btn primary">
      M'envoyer un message ↗
    </a>
  </div>
</section>

</main>

<footer>
  © 2026 <span>BOULAROUAH</span> — Tous droits réservés.
</footer>

<script>
// MENU MOBILE
const menuBtn = document.getElementById("menuBtn");
const navLinks = document.getElementById("navLinks");

menuBtn.addEventListener("click", () => {
  navLinks.classList.toggle("active");
});

document.querySelectorAll(".nav-links a").forEach(link => {
  link.addEventListener("click", () => navLinks.classList.remove("active"));
});

// ANIMATIONS AU SCROLL
const observer = new IntersectionObserver(entries => {
  entries.forEach(entry => {
    if(entry.isIntersecting) {
      entry.target.classList.add("visible");
      observer.unobserve(entry.target);
    }
  });
}, {threshold:0.12});

document.querySelectorAll(".reveal").forEach(el => observer.observe(el));

// CURSEUR PERSONNALISÉ
const cursor = document.getElementById("cursor");

document.addEventListener("mousemove", e => {
  cursor.style.left = e.clientX + "px";
  cursor.style.top = e.clientY + "px";
});

// PARTICULES ANIMÉES
const canvas = document.getElementById("particles");
const ctx = canvas.getContext("2d");

let particles = [];

function resize() {
  const dpr = Math.min(window.devicePixelRatio || 1, 2);
  canvas.width = window.innerWidth * dpr;
  canvas.height = window.innerHeight * dpr;
  canvas.style.width = window.innerWidth + "px";
  canvas.style.height = window.innerHeight + "px";
  ctx.setTransform(dpr,0,0,dpr,0,0);
}

function createParticles() {
  particles = [];
  const count = Math.min(90, Math.floor(window.innerWidth / 13));

  for(let i=0;i<count;i++) {
    particles.push({
      x:Math.random()*window.innerWidth,
      y:Math.random()*window.innerHeight,
      size:Math.random()*2+0.5,
      speed:Math.random()*0.5+0.15
    });
  }
}

function animate() {
  ctx.clearRect(0,0,window.innerWidth,window.innerHeight);

  particles.forEach(p => {
    p.y -= p.speed;

    if(p.y < 0) {
      p.y = window.innerHeight;
      p.x = Math.random()*window.innerWidth;
    }

    ctx.beginPath();
    ctx.arc(p.x,p.y,p.size,0,Math.PI*2);
    ctx.fillStyle = "#168bff";
    ctx.shadowBlur = 12;
    ctx.shadowColor = "#00e5ff";
    ctx.fill();
  });

  ctx.shadowBlur = 0;
  requestAnimationFrame(animate);
}

resize();
createParticles();
animate();

window.addEventListener("resize", () => {
  resize();
  createParticles();
});
</script>

</body>
</html>
