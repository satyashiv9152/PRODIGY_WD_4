<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Satyam Gupta | Portfolio</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:'Poppins',sans-serif;
    scroll-behavior:smooth;
}

body{
    background:#0f172a;
    color:#fff;
}

nav{
    position:fixed;
    width:100%;
    top:0;
    display:flex;
    justify-content:space-between;
    align-items:center;
    padding:20px 8%;
    background:rgba(15,23,42,.95);
    z-index:1000;
}

.logo{
    font-size:28px;
    font-weight:700;
    color:#38BDF8;
}

nav ul{
    display:flex;
    gap:25px;
    list-style:none;
}

nav a{
    color:white;
    text-decoration:none;
    transition:.3s;
}

nav a:hover{
    color:#38BDF8;
}

section{
    padding:100px 8%;
}

.hero{
    min-height:100vh;
    display:flex;
    justify-content:space-between;
    align-items:center;
    gap:50px;
}

.hero img{
    width:320px;
    height:320px;
    object-fit:cover;
    border-radius:50%;
    border:5px solid #38BDF8;
    box-shadow:0 0 30px rgba(56,189,248,.5);
}

.hero h1{
    font-size:4rem;
}

.hero span{
    color:#38BDF8;
}

.hero p{
    margin:20px 0;
    color:#cbd5e1;
    line-height:1.8;
}

.typing{
    font-size:1.5rem;
    color:#38BDF8;
    margin-top:10px;
}

.buttons{
    display:flex;
    gap:15px;
    flex-wrap:wrap;
}

.btn{
    text-decoration:none;
    background:#38BDF8;
    color:black;
    padding:12px 25px;
    border-radius:30px;
    font-weight:600;
    transition:.3s;
}

.btn:hover{
    transform:translateY(-5px);
}

.title{
    text-align:center;
    color:#38BDF8;
    margin-bottom:40px;
}

.grid{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
    gap:20px;
}

.card{
    background:#1e293b;
    padding:25px;
    border-radius:15px;
    transition:.3s;
}

.card:hover{
    transform:translateY(-10px);
}

footer{
    text-align:center;
    padding:30px;
    background:#020617;
    color:#94a3b8;
}

#topBtn{
    position:fixed;
    right:20px;
    bottom:20px;
    border:none;
    background:#38BDF8;
    color:black;
    width:50px;
    height:50px;
    border-radius:50%;
    cursor:pointer;
    display:none;
    font-size:20px;
}

@media(max-width:900px){
    .hero{
        flex-direction:column-reverse;
        text-align:center;
    }

    nav{
        flex-direction:column;
        gap:15px;
    }

    nav ul{
        flex-wrap:wrap;
        justify-content:center;
    }

    .hero h1{
        font-size:2.5rem;
    }

    .hero img{
        width:250px;
        height:250px;
    }

    .buttons{
        justify-content:center;
    }
}
</style>
</head>
<body>

<nav>
    <div class="logo">Satyam.</div>

    <ul>
        <li><a href="#about">About</a></li>
        <li><a href="#skills">Skills</a></li>
        <li><a href="#projects">Projects</a></li>
        <li><a href="#contact">Contact</a></li>
    </ul>
</nav>

<section class="hero">
    <div>
        <h1>Hi, I'm <span>Satyam Gupta</span></h1>
        <div class="typing" id="typing"></div>

        <p>
            I am a passionate Frontend Developer and BCA (IBM) student at
            United University. I build responsive, modern, and user-friendly
            web applications using HTML, CSS, and JavaScript.
        </p>

        <div class="buttons">
            <a href="https://github.com/satyashiv9152" class="btn" target="_blank">GitHub</a>

            <a href="https://www.linkedin.com/in/satyam-gupta-98139a323"
            class="btn" target="_blank">LinkedIn</a>

            <a href="mailto:satyag9936321@gmail.com"
            class="btn">Email</a>
        </div>
    </div>

    <img src="satyam.jpg.jpeg" alt="Satyam Gupta">
</section>

<section id="about">
    <h2 class="title">About Me</h2>

    <div class="card">
        <p>
            I am a Frontend Developer and BCA (IBM) student at United University.
            I love creating beautiful and interactive websites. I continuously
            improve my skills through internships, projects, and hands-on learning.
        </p>
    </div>
</section>

<section id="skills">
    <h2 class="title">Technical Skills</h2>

    <div class="grid">
        <div class="card">HTML5</div>
        <div class="card">CSS3</div>
        <div class="card">JavaScript</div>
        <div class="card">React.js</div>
        <div class="card">Tailwind CSS</div>
        <div class="card">Bootstrap</div>
        <div class="card">Git & GitHub</div>
        <div class="card">REST APIs</div>
    </div>
</section>

<section>
    <h2 class="title">Tools & Technologies</h2>

    <div class="grid">
        <div class="card">VS Code</div>
        <div class="card">Git</div>
        <div class="card">Chrome DevTools</div>
        <div class="card">Figma</div>
        <div class="card">Postman</div>
    </div>
</section>

<section>
    <h2 class="title">Achievements</h2>

    <div class="grid">
        <div class="card">Prodigy InfoTech Intern</div>
        <div class="card">5+ Projects Completed</div>
        <div class="card">Active GitHub Contributor</div>
        <div class="card">Continuous Learner</div>
    </div>
</section>

<section>
    <h2 class="title">Education</h2>

    <div class="card">
        <h3>BCA (IBM)</h3>
        <p>United University</p>
        <p>2024 - 2027</p>
    </div>
</section>

<section id="projects">
    <h2 class="title">Projects</h2>

    <div class="grid">
        <div class="card">Responsive Landing Page</div>
        <div class="card">Stopwatch Web Application</div>
        <div class="card">Tic-Tac-Toe Game</div>
        <div class="card">Weather App</div>
        <div class="card">College Website</div>
    </div>
</section>

<section id="contact">
    <h2 class="title">Contact Me</h2>

    <div class="card">
        <p><strong>Email:</strong> satyag9936321@gmail.com</p>
        <p><strong>Location:</strong> Prayagraj, Uttar Pradesh</p>
        <p><strong>GitHub:</strong> github.com/satyashiv9152</p>
        <p><strong>LinkedIn:</strong> linkedin.com/in/satyam-gupta-98139a323</p>
    </div>
</section>

<footer>
    © 2026 Satyam Gupta | Frontend Developer
</footer>

<button id="topBtn">↑</button>

<script>
const roles = [
    "Frontend Developer",
    "Web Developer",
    "React Enthusiast"
];

let i = 0;

setInterval(() => {
    document.getElementById("typing").innerText = roles[i];
    i = (i + 1) % roles.length;
},1500);

const topBtn = document.getElementById("topBtn");

window.onscroll = () => {
    topBtn.style.display =
        window.scrollY > 300 ? "block" : "none";
};

topBtn.onclick = () => {
    window.scrollTo({
        top:0,
        behavior:"smooth"
    });
};
</script>

</body>
</html>
