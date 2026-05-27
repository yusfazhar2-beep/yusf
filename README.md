<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Youssef Website</title>

<style>
/* ====== BASIC STYLE ====== */
*{
  margin:0;
  padding:0;
  box-sizing:border-box;
  font-family:Arial, sans-serif;
}

body{
  background:#0f172a;
  color:white;
  transition:0.3s;
}

/* LIGHT MODE */
body.light{
  background:#f1f5f9;
  color:#111;
}

header{
  display:flex;
  justify-content:space-between;
  align-items:center;
  padding:20px;
  background:#1e293b;
}

body.light header{
  background:#e2e8f0;
}

.logo{
  font-size:22px;
  font-weight:bold;
  color:#38bdf8;
}

nav a{
  margin:0 10px;
  text-decoration:none;
  color:inherit;
}

button{
  padding:8px 12px;
  border:none;
  cursor:pointer;
  border-radius:6px;
  background:#38bdf8;
  color:black;
  font-weight:bold;
}

/* HERO */
.hero{
  text-align:center;
  padding:80px 20px;
}

.hero h1{
  font-size:40px;
}

.hero span{
  color:#38bdf8;
}

/* SECTIONS */
section{
  padding:60px 20px;
  text-align:center;
}

.card{
  background:#1e293b;
  padding:20px;
  margin:10px;
  border-radius:10px;
  display:inline-block;
  width:250px;
}

body.light .card{
  background:#e2e8f0;
}

/* CONTACT */
input, textarea{
  width:80%;
  padding:10px;
  margin:10px 0;
  border:none;
  border-radius:5px;
}

footer{
  text-align:center;
  padding:20px;
  background:#1e293b;
}
</style>
</head>

<body>

<header>
  <div class="logo">Youssef Web</div>

  <nav>
    <a href="#home">Home</a>
    <a href="#about">About</a>
    <a href="#projects">Projects</a>
    <a href="#contact">Contact</a>
  </nav>

  <button onclick="toggleMode()">🌙 Mode</button>
</header>

<!-- HERO -->
<section id="home" class="hero">
  <h1>Hello, I'm <span>Youssef</span></h1>
  <p>Welcome to my modern website 🚀</p>
</section>

<!-- ABOUT -->
<section id="about">
  <h2>About Me</h2>
  <p>I am learning web development and building cool projects.</p>
</section>

<!-- PROJECTS -->
<section id="projects">
  <h2>My Projects</h2>

  <div class="card">🔥 HTML Website</div>
  <div class="card">🎮 Game Project</div>
  <div class="card">📱 Mobile UI</div>
</section>

<!-- CONTACT -->
<section id="contact">
  <h2>Contact Me</h2>

  <input type="text" id="name" placeholder="Your Name"><br>
  <textarea id="msg" placeholder="Your Message"></textarea><br>

  <button onclick="sendMessage()">Send</button>
</section>

<footer>
  © 2026 Youssef Website | All Rights Reserved
</footer>

<script>
// DARK MODE
function toggleMode(){
  document.body.classList.toggle("light");
}

// CONTACT FORM
function sendMessage(){
  let name = document.getElementById("name").value;
  let msg = document.getElementById("msg").value;

  if(name === "" || msg === ""){
    alert("Please fill all fields!");
  } else {
    alert("Thanks " + name + "! Message sent 👍");
  }
}
</script>

</body>
</html>