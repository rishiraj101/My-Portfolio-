# My-Portfolio-
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Rishi Raj | Personal Portfolio</title>
    <style>
        /* Custom Properties & Reset */
        :root {
            --bg-main: #0f172a;
            --bg-card: #1e293b;
            --accent: #38bdf8;
            --text-main: #f8fafc;
            --text-muted: #94a3b8;
            --nav-bg: rgba(15, 23, 42, 0.9);
            --transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            scroll-behavior: smooth;
            font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
        }

        body {
            background-color: var(--bg-main);
            color: var(--text-main);
            line-height: 1.6;
            overflow-x: hidden;
        }

        /* Navigation Bar */
        header {
            position: fixed;
            top: 0;
            width: 100%;
            background-color: var(--nav-bg);
            backdrop-filter: blur(12px);
            z-index: 1000;
            border-bottom: 1px solid rgba(255, 255, 255, 0.05);
        }

        .nav-container {
            max-width: 1200px;
            margin: 0 auto;
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 1.2rem 2rem;
        }

        .logo {
            font-size: 1.5rem;
            font-weight: 700;
            color: var(--text-main);
            text-decoration: none;
            letter-spacing: -0.5px;
        }

        .logo span {
            color: var(--accent);
        }

        nav ul {
            display: flex;
            list-style: none;
            gap: 2rem;
        }

        nav a {
            color: var(--text-muted);
            text-decoration: none;
            font-weight: 500;
            transition: var(--transition);
        }

        nav a:hover, nav a.active {
            color: var(--accent);
        }

        /* Main Section Wrapper */
        section {
            max-width: 1200px;
            margin: 0 auto;
            padding: 8rem 2rem 4rem 2rem;
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
        }

        .section-title {
            font-size: 2.2rem;
            margin-bottom: 3rem;
            position: relative;
            display: inline-block;
        }

        .section-title::after {
            content: '';
            position: absolute;
            left: 0;
            bottom: -8px;
            width: 50px;
            height: 4px;
            background-color: var(--accent);
            border-radius: 2px;
        }

        /* Hero Section */
        .hero-container {
            display: grid;
            grid-template-columns: 3fr 2fr;
            gap: 2rem;
            align-items: center;
        }

        #hero {
            align-items: flex-start;
            text-align: left;
        }

        .hero-badge {
            background-color: rgba(56, 189, 248, 0.1);
            color: var(--accent);
            padding: 0.5rem 1rem;
            border-radius: 50px;
            font-size: 0.9rem;
            font-weight: 600;
            margin-bottom: 1.5rem;
            display: inline-block;
            animation: fadeIn 1s ease;
        }

        #hero h1 {
            font-size: 3.5rem;
            line-height: 1.2;
            margin-bottom: 1rem;
            font-weight: 800;
        }

        #hero p {
            font-size: 1.2rem;
            color: var(--text-muted);
            max-width: 600px;
            margin-bottom: 2.5rem;
        }

        .profile-img-container {
            display: flex;
            justify-content: center;
            align-items: center;
        }

        .profile-img {
            width: 280px;
            height: 280px;
            border-radius: 50%;
            object-fit: cover;
            border: 4px solid var(--accent);
            box-shadow: 0 0 25px rgba(56, 189, 248, 0.2);
        }

        .cta-group {
            display: flex;
            flex-wrap: wrap;
            gap: 1rem;
        }

        .btn {
            display: inline-block;
            padding: 0.8rem 2rem;
            border-radius: 8px;
            font-weight: 600;
            text-decoration: none;
            transition: var(--transition);
            cursor: pointer;
            text-align: center;
        }

        .btn-primary {
            background-color: var(--accent);
            color: #0f172a;
        }

        .btn-primary:hover {
            box-shadow: 0 0 20px rgba(56, 189, 248, 0.4);
            transform: translateY(-2px);
        }

        .btn-secondary {
            border: 2px solid var(--text-muted);
            color: var(--text-main);
        }

        .btn-secondary:hover {
            border-color: var(--text-main);
            background-color: rgba(255, 255, 255, 0.05);
            transform: translateY(-2px);
        }

        /* About & Skills Section */
        .about-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 4rem;
            align-items: start;
        }

        .about-text p {
            color: var(--text-muted);
            margin-bottom: 1.5rem;
        }

        .skills-container {
            display: flex;
            flex-wrap: wrap;
            gap: 0.8rem;
            margin-top: 1rem;
        }

        .skill-tag {
            background-color: var(--bg-card);
            border: 1px solid rgba(255, 255, 255, 0.05);
            padding: 0.6rem 1.2rem;
            border-radius: 6px;
            font-size: 0.95rem;
            font-weight: 500;
            transition: var(--transition);
        }

        .skill-tag:hover {
            border-color: var(--accent);
            color: var(--accent);
            transform: translateY(-3px);
        }

        /* Projects Section */
        .projects-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
            gap: 2rem;
        }

        .project-card {
            background-color: var(--bg-card);
            border-radius: 12px;
            overflow: hidden;
            border: 1px solid rgba(255, 255, 255, 0.05);
            transition: var(--transition);
            display: flex;
            flex-direction: column;
        }

        .project-card:hover {
            transform: translateY(-6px);
            border-color: rgba(56, 189, 248, 0.2);
            box-shadow: 0 10px 30px rgba(0,0,0,0.3);
        }

        .project-info {
            padding: 2rem;
            display: flex;
            flex-direction: column;
            flex-grow: 1;
        }

        .project-title {
            font-size: 1.4rem;
            margin-bottom: 0.75rem;
        }

        .project-desc {
            color: var(--text-muted);
            font-size: 0.95rem;
            margin-bottom: 1.5rem;
            flex-grow: 1;
        }

        .project-tech {
            display: flex;
            gap: 0.5rem;
            flex-wrap: wrap;
            margin-bottom: 1.5rem;
        }

        .project-tech span {
            font-size: 0.8rem;
            background: rgba(255, 255, 255, 0.05);
            padding: 0.2rem 0.6rem;
            border-radius: 4px;
            color: var(--accent);
        }

        .project-link {
            color: var(--text-main);
            text-decoration: none;
            font-weight: 600;
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
            font-size: 0.95rem;
        }

        .project-link:hover {
            color: var(--accent);
        }

        /* Contact Section */
        .contact-wrapper {
            max-width: 600px;
            width: 100%;
            margin: 0 auto;
        }

        .contact-form {
            background-color: var(--bg-card);
            padding: 2.5rem;
            border-radius: 16px;
            border: 1px solid rgba(255, 255, 255, 0.05);
        }

        .form-group {
            margin-bottom: 1.5rem;
        }

        .form-group label {
            display: block;
            margin-bottom: 0.5rem;
            font-size: 0.9rem;
            color: var(--text-muted);
        }

        .form-group input, .form-group textarea {
            width: 100%;
            padding: 0.8rem 1rem;
            background-color: var(--bg-main);
            border: 1px solid rgba(255, 255, 255, 0.1);
            border-radius: 8px;
            color: var(--text-main);
            outline: none;
            font-size: 1rem;
            transition: var(--transition);
        }

        .form-group input:focus, .form-group textarea:focus {
            border-color: var(--accent);
            box-shadow: 0 0 8px rgba(56, 189, 248, 0.15);
        }

        /* Footer */
        footer {
            border-top: 1px solid rgba(255, 255, 255, 0.05);
            padding: 2rem;
            text-align: center;
            color: var(--text-muted);
            font-size: 0.9rem;
        }

        /* Simple Animations */
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }

        /* Responsive Layout Optimization */
        @media (max-width: 768px) {
            .hero-container { grid-template-columns: 1fr; text-align: center; }
            #hero { align-items: center; }
            #hero h1 { font-size: 2.5rem; }
            .profile-img { width: 200px; height: 200px; order: -1; }
            .about-grid { grid-template-columns: 1fr; gap: 2rem; }
            nav ul { justify-content: center; padding-top: 0.5rem; gap: 1.2rem; }
            .nav-container { flex-direction: column; gap: 0.5rem; padding: 1rem; }
            section { padding: 6rem 1.5rem; }
        }
    </style>
</head>
<body>

    <header>
        <div class="nav-container">
            <a href="#hero" class="logo">Rishi<span>Raj</span></a>
            <nav>
                <ul>
                    <li><a href="#hero" class="nav-link active">Home</a></li>
                    <li><a href="#about" class="nav-link">About</a></li>
                    <li><a href="#projects" class="nav-link">Projects</a></li>
                    <li><a href="#contact" class="nav-link">Contact</a></li>
                </ul>
            </nav>
        </div>
    </header>

    <section id="hero">
        <div class="hero-container">
            <div>
                <div class="hero-badge">BCA Student & Web Developer</div>
                <h1>Hi, I'm Rishi Raj.<br>I build digital experiences.</h1>
                <p>Motivated BCA student seeking an entry-level opportunity in a growth-oriented organization where I can apply my programming and web development skills.</p>
                <div class="cta-group">
                    <a href="#projects" class="btn btn-primary">View My Work</a>
                    <a href="Rishi Raj  (1).pdf" download="Rishi_Raj_Resume.pdf" class="btn btn-secondary">Download Resume</a>
                </div>
            </div>
            <div class="profile-img-container">
                <img src="1000003978.png.jpeg" alt="Rishi Raj" class="profile-img">
            </div>
        </div>
    </section>

    <section id="about">
        <h2 class="section-title">About Me</h2>
        <div class="about-grid">
            <div class="about-text">
                <p>Hello! I am a full-stack developer based in Gorakhpur, Uttar Pradesh. Currently pursuing my Bachelor of Computer Applications (BCA), I love exploring logical structures and structural system development.</p>
                <p>My academic foundation includes a strong performance tracking score of 7.27 SGPA, keeping me dedicated to clean engineering practices and quick adaptation steps.</p>
                <div class="cta-group" style="margin-top: 1.5rem;">
                    <a href="https://share.google/qSDVyxRhIA3j092JP" target="_blank" class="btn btn-secondary">GitHub Profile</a>
                    <a href="https://www.linkedin.com/in/rishi-raj-2492a9248" target="_blank" class="btn btn-secondary">LinkedIn</a>
                </div>
            </div>
            <div>
                <h3 style="margin-bottom: 1rem;">Technical Core & Key Skills</h3>
                <div class="skills-container">
                    <div class="skill-tag">HTML5 / CSS3</div>
                    <div class="skill-tag">JavaScript </div>
                    <div class="skill-tag">C / C++</div>
                    <div class="skill-tag">Java (Basic)</div>
                    <div class="skill-tag">MySQL Database</div>
                     <div class="skill-tag">Python</div>
                    <div class="skill-tag">Problem Solving</div>
                    <div class="skill-tag">Quick Learning</div>
                    <div class="skill-tag">Teamwork & Collaboration</div>
                    <div class="skill-tag">Time Management</div>
                </div>
            </div>
        </div>
    </section>

    <section id="projects">
        <h2 class="section-title">Academic Projects</h2>
        <div class="projects-grid">
            <div class="project-card">
                <div class="project-info">
                    <h3 class="project-title">Books Library Management System</h3>
                    <p class="project-desc">A structured application architecture optimized to maintain classic catalogs, manage user records, tracks book distribution, and store log entries accurately.</p>
                    <div class="project-tech">
                        <span>C++ / Java</span>
                        <span>MySQL</span>
                    </div>
                    <a href="https://share.google/qSDVyxRhIA3j092JP" target="_blank" class="project-link">View Repository &rarr;</a>
                </div>
            </div>
            <div class="project-card">
                <div class="project-info">
                    <h3 class="project-title">Personal Portfolio Website</h3>
                    <p class="project-desc">A responsive and modular portfolio utility featuring advanced modern style sheets, smooth event listeners, layout optimization, and direct routing integrations.</p>
                    <div class="project-tech">
                        <span>HTML5</span>
                        <span>CSS3</span>
                        <span>JavaScript</span>
                    </div>
                    <a href="#hero" class="project-link">Live View &rarr;</a>
                </div>
            </div>
        </div>
    </section>

    <section id="contact">
        <h2 class="section-title">Connect With Me</h2>
        <div class="contact-wrapper">
            <form class="contact-form" onsubmit="handleContactSubmit(event)">
                <div class="form-group">
                    <label for="name">Your Name</label>
                    <input type="text" id="name" required placeholder="Name">
                </div>
                <div class="form-group">
                    <label for="email">Your Email</label>
                    <input type="email" id="email" required placeholder="email@example.com">
                </div>
                <div class="form-group">
                    <label for="message">Message</label>
                    <textarea id="message" rows="5" required placeholder="Let's build something awesome together..."></textarea>
                </div>
                <button type="submit" class="btn btn-primary" style="width: 100%;">Send Message</button>
            </form>
        </div>
    </section>

    <footer>
        <p>&copy; 2026 Rishi Raj. Padri Bazar, Gorakhpur, UP.</p>
    </footer>

    <script>
        function handleContactSubmit(event) {
            event.preventDefault();
            alert('Thank you for reaching out, Rishi Raj will get back to you soon!');
            event.target.reset();
        }

        const sections = document.querySelectorAll('section');
        const navLinks = document.querySelectorAll('.nav-link');

        window.addEventListener('scroll', () => {
            let currentSectionId = '';
            
            sections.forEach(section => {
                const sectionTop = section.offsetTop;
                const sectionHeight = section.clientHeight;
                if (pageYOffset >= (sectionTop - sectionHeight / 3)) {
                    currentSectionId = section.getAttribute('id');
                }
            });

            navLinks.forEach(link => {
                link.classList.remove('active');
                if (link.getAttribute('href').includes(currentSectionId)) {
                    link.classList.add('active');
                }
            });
        });
    </script>
</body>
</html>
