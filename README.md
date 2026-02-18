# PORTFOLIO
BROTHER PORTFOLIO WEBSITE
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Portfolio | Umer</title>
    <link
        href="https://fonts.googleapis.com/css2?family=Outfit:wght@300;400;500;600;700;800&family=Space+Mono:wght@400;700&display=swap"
        rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --bg-primary: #0a0a0f;
            --bg-secondary: #12121a;
            --bg-tertiary: #1a1a25;
            --accent-primary: #00d4ff;
            --accent-secondary: #7b2cbf;
            --accent-gradient: linear-gradient(135deg, #00d4ff 0%, #7b2cbf 100%);
            --text-primary: #ffffff;
            --text-secondary: #a0a0b0;
            --text-muted: #606070;
            --card-bg: rgba(255, 255, 255, 0.03);
            --card-border: rgba(255, 255, 255, 0.08);
            --glow-cyan: 0 0 40px rgba(0, 212, 255, 0.3);
            --glow-purple: 0 0 40px rgba(123, 44, 191, 0.3);
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            font-family: 'Outfit', sans-serif;
            background: var(--bg-primary);
            color: var(--text-primary);
            overflow-x: hidden;
            cursor: default;
        }

        /* Custom Cursor */
        .cursor {
            width: 20px;
            height: 20px;
            border: 2px solid var(--accent-primary);
            border-radius: 50%;
            position: fixed;
            pointer-events: none;
            z-index: 9999;
            transition: transform 0.1s ease;
            mix-blend-mode: difference;
        }

        .cursor-dot {
            width: 6px;
            height: 6px;
            background: var(--accent-primary);
            border-radius: 50%;
            position: fixed;
            pointer-events: none;
            z-index: 9999;
        }

        /* Animated Background */
        .bg-canvas {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: 0;
        }

        .grid-overlay {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-image:
                linear-gradient(rgba(255, 255, 255, 0.02) 1px, transparent 1px),
                linear-gradient(90deg, rgba(255, 255, 255, 0.02) 1px, transparent 1px);
            background-size: 60px 60px;
            z-index: 1;
            animation: gridMove 20s linear infinite;
        }

        @keyframes gridMove {
            0% {
                transform: translate(0, 0);
            }

            100% {
                transform: translate(60px, 60px);
            }
        }

        /* Navigation */
        nav {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            padding: 25px 60px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            z-index: 1000;
            background: rgba(10, 10, 15, 0.8);
            backdrop-filter: blur(20px);
            border-bottom: 1px solid var(--card-border);
        }

        .logo {
            font-size: 1.6rem;
            font-weight: 800;
            background: var(--accent-gradient);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            letter-spacing: -0.5px;
        }

        .nav-links {
            display: flex;
            gap: 40px;
            list-style: none;
        }

        .nav-links a {
            text-decoration: none;
            color: var(--text-secondary);
            font-weight: 500;
            font-size: 0.95rem;
            position: relative;
            transition: all 0.3s ease;
            letter-spacing: 0.5px;
        }

        .nav-links a::before {
            content: '';
            position: absolute;
            bottom: -8px;
            left: 0;
            width: 0;
            height: 2px;
            background: var(--accent-gradient);
            transition: width 0.3s ease;
        }

        .nav-links a:hover {
            color: var(--text-primary);
        }

        .nav-links a:hover::before {
            width: 100%;
        }

        /* Hero Section */
        .hero {
            min-height: 100vh;
            display: flex;
            align-items: center;
            padding: 120px 60px;
            position: relative;
            z-index: 2;
        }

        .hero-content {
            max-width: 1200px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: 1.2fr 1fr;
            gap: 80px;
            align-items: center;
        }

        .hero-text {
            position: relative;
        }

        .hero-text .greeting {
            font-family: 'Space Mono', monospace;
            font-size: 1rem;
            color: var(--accent-primary);
            margin-bottom: 20px;
            opacity: 0;
            animation: fadeInUp 0.8s ease forwards;
            animation-delay: 0.2s;
        }

        .hero-text h1 {
            font-size: 4.5rem;
            font-weight: 800;
            line-height: 1.1;
            margin-bottom: 25px;
            letter-spacing: -2px;
        }

        .hero-text h1 .name {
            background: var(--accent-gradient);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .hero-text h1 .title-line {
            display: block;
            font-size: 3rem;
            font-weight: 600;
            color: var(--text-secondary);
            margin-top: 10px;
        }

        .hero-text p {
            font-size: 1.15rem;
            color: var(--text-muted);
            line-height: 1.8;
            max-width: 550px;
            margin-bottom: 40px;
            opacity: 0;
            animation: fadeInUp 0.8s ease forwards;
            animation-delay: 0.4s;
        }

        .hero-buttons {
            display: flex;
            gap: 20px;
            opacity: 0;
            animation: fadeInUp 0.8s ease forwards;
            animation-delay: 0.6s;
        }

        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }

            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .btn {
            padding: 16px 36px;
            border-radius: 8px;
            font-weight: 600;
            font-size: 0.95rem;
            text-decoration: none;
            transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
            cursor: pointer;
            border: none;
            position: relative;
            overflow: hidden;
        }

        .btn-primary {
            background: var(--accent-gradient);
            color: var(--bg-primary);
            box-shadow: var(--glow-cyan);
        }

        .btn-primary:hover {
            transform: translateY(-3px) scale(1.02);
            box-shadow: 0 0 60px rgba(0, 212, 255, 0.5);
        }

        .btn-secondary {
            background: transparent;
            color: var(--text-primary);
            border: 2px solid var(--card-border);
        }

        .btn-secondary:hover {
            border-color: var(--accent-primary);
            background: rgba(0, 212, 255, 0.1);
            transform: translateY(-3px);
        }

        /* Hero Visual */
        .hero-visual {
            position: relative;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        .profile-container {
            position: relative;
            width: 380px;
            height: 380px;
        }

        .profile-ring {
            position: absolute;
            width: 100%;
            height: 100%;
            border-radius: 30px;
            border: 2px solid transparent;
            background: var(--accent-gradient);
            -webkit-mask: linear-gradient(#fff 0 0) padding-box, linear-gradient(#fff 0 0);
            -webkit-mask-composite: xor;
            mask-composite: exclude;
            animation: ringRotate 10s linear infinite;
        }

        @keyframes ringRotate {
            0% {
                transform: rotate(0deg);
            }

            100% {
                transform: rotate(360deg);
            }
        }

        .profile-frame {
            width: 100%;
            height: 100%;
            border-radius: 30px;
            background: var(--bg-tertiary);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 10rem;
            position: relative;
            overflow: hidden;
            box-shadow: var(--glow-cyan), var(--glow-purple);
        }

        .profile-frame::before {
            content: '';
            position: absolute;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: conic-gradient(from 0deg, transparent, var(--accent-primary), transparent, var(--accent-secondary), transparent);
            animation: shine 4s linear infinite;
            opacity: 0.5;
        }

        @keyframes shine {
            0% {
                transform: rotate(0deg);
            }

            100% {
                transform: rotate(360deg);
            }
        }

        .floating-elements {
            position: absolute;
            width: 100%;
            height: 100%;
            pointer-events: none;
        }

        .float-item {
            position: absolute;
            padding: 12px 20px;
            background: var(--card-bg);
            border: 1px solid var(--card-border);
            border-radius: 12px;
            font-size: 1.5rem;
            animation: float 3s ease-in-out infinite;
            backdrop-filter: blur(10px);
        }

        .float-item:nth-child(1) {
            top: 10%;
            left: -60px;
            animation-delay: 0s;
        }

        .float-item:nth-child(2) {
            top: 50%;
            right: -70px;
            animation-delay: 0.5s;
        }

        .float-item:nth-child(3) {
            bottom: 10%;
            left: -40px;
            animation-delay: 1s;
        }

        @keyframes float {

            0%,
            100% {
                transform: translateY(0);
            }

            50% {
                transform: translateY(-15px);
            }
        }

        /* Section Styles */
        section {
            padding: 120px 60px;
            position: relative;
            z-index: 2;
        }

        .section-header {
            text-align: center;
            margin-bottom: 80px;
        }

        .section-header h2 {
            font-size: 3rem;
            font-weight: 700;
            margin-bottom: 20px;
            letter-spacing: -1px;
        }

        .section-header h2 span {
            background: var(--accent-gradient);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .section-header p {
            color: var(--text-muted);
            font-size: 1.1rem;
            max-width: 600px;
            margin: 0 auto;
        }

        .section-line {
            width: 60px;
            height: 4px;
            background: var(--accent-gradient);
            margin: 25px auto 0;
            border-radius: 2px;
        }

        /* Skills Section */
        .skills {
            background: var(--bg-secondary);
        }

        .skills-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
            max-width: 1200px;
            margin: 0 auto;
        }

        .skill-card {
            background: var(--card-bg);
            border: 1px solid var(--card-border);
            padding: 40px 35px;
            border-radius: 20px;
            transition: all 0.4s ease;
            position: relative;
            overflow: hidden;
        }

        .skill-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 3px;
            background: var(--accent-gradient);
            transform: scaleX(0);
            transform-origin: left;
            transition: transform 0.4s ease;
        }

        .skill-card:hover {
            transform: translateY(-10px);
            background: rgba(255, 255, 255, 0.05);
            border-color: rgba(0, 212, 255, 0.3);
        }

        .skill-card:hover::before {
            transform: scaleX(1);
        }

        .skill-icon {
            font-size: 2.8rem;
            margin-bottom: 25px;
            display: block;
        }

        .skill-card h3 {
            font-size: 1.4rem;
            margin-bottom: 15px;
            font-weight: 600;
        }

        .skill-card p {
            color: var(--text-muted);
            line-height: 1.7;
            font-size: 0.95rem;
        }

        .skill-level {
            margin-top: 20px;
            height: 6px;
            background: var(--bg-primary);
            border-radius: 3px;
            overflow: hidden;
        }

        .skill-progress {
            height: 100%;
            background: var(--accent-gradient);
            border-radius: 3px;
            width: 0;
            transition: width 1s ease;
        }

        /* Projects Section */
        .projects-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
            gap: 35px;
            max-width: 1200px;
            margin: 0 auto;
        }

        .project-card {
            background: var(--card-bg);
            border: 1px solid var(--card-border);
            border-radius: 24px;
            overflow: hidden;
            transition: all 0.4s ease;
        }

        .project-card:hover {
            transform: translateY(-15px);
            border-color: rgba(123, 44, 191, 0.5);
            box-shadow: 0 25px 60px rgba(0, 0, 0, 0.4);
        }

        .project-image {
            height: 240px;
            background: linear-gradient(135deg, var(--bg-tertiary) 0%, var(--bg-primary) 100%);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 5rem;
            position: relative;
            overflow: hidden;
        }

        .project-image::after {
            content: '';
            position: absolute;
            width: 200%;
            height: 200%;
            background: conic-gradient(from 180deg, transparent, rgba(0, 212, 255, 0.1), transparent);
            animation: rotate 8s linear infinite;
        }

        @keyframes rotate {
            0% {
                transform: rotate(0deg);
            }

            100% {
                transform: rotate(360deg);
            }
        }

        .project-content {
            padding: 35px;
        }

        .project-content h3 {
            font-size: 1.5rem;
            margin-bottom: 12px;
            font-weight: 600;
        }

        .project-content p {
            color: var(--text-muted);
            line-height: 1.7;
            margin-bottom: 20px;
            font-size: 0.95rem;
        }

        .project-tags {
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
            margin-bottom: 25px;
        }

        .tag {
            padding: 8px 16px;
            background: rgba(0, 212, 255, 0.1);
            color: var(--accent-primary);
            border-radius: 8px;
            font-size: 0.8rem;
            font-weight: 500;
            border: 1px solid rgba(0, 212, 255, 0.2);
        }

        .project-link {
            color: var(--accent-primary);
            text-decoration: none;
            font-weight: 600;
            display: inline-flex;
            align-items: center;
            gap: 8px;
            transition: gap 0.3s ease;
        }

        .project-link:hover {
            gap: 15px;
        }

        /* Stats Section */
        .stats {
            background: var(--bg-secondary);
        }

        .stats-grid {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 30px;
            max-width: 1000px;
            margin: 0 auto;
        }

        .stat-item {
            text-align: center;
            padding: 40px 20px;
            background: var(--card-bg);
            border: 1px solid var(--card-border);
            border-radius: 20px;
            transition: all 0.3s ease;
        }

        .stat-item:hover {
            transform: translateY(-5px);
            border-color: var(--accent-primary);
        }

        .stat-number {
            font-size: 3.5rem;
            font-weight: 800;
            background: var(--accent-gradient);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            line-height: 1;
        }

        .stat-label {
            color: var(--text-muted);
            margin-top: 10px;
            font-size: 1rem;
        }

        /* Contact Section */
        .contact {
            background: linear-gradient(180deg, var(--bg-primary) 0%, var(--bg-secondary) 100%);
        }

        .contact-container {
            max-width: 700px;
            margin: 0 auto;
            text-align: center;
        }

        .contact-card {
            background: var(--card-bg);
            border: 1px solid var(--card-border);
            padding: 60px 50px;
            border-radius: 30px;
            position: relative;
            overflow: hidden;
        }

        .contact-card::before {
            content: '';
            position: absolute;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: radial-gradient(circle, rgba(0, 212, 255, 0.1) 0%, transparent 50%);
            animation: pulse 4s ease-in-out infinite;
        }

        @keyframes pulse {

            0%,
            100% {
                transform: scale(1);
                opacity: 0.5;
            }

            50% {
                transform: scale(1.1);
                opacity: 0.8;
            }
        }

        .contact-card h3 {
            font-size: 2rem;
            margin-bottom: 20px;
            position: relative;
        }

        .contact-card p {
            color: var(--text-muted);
            margin-bottom: 35px;
            line-height: 1.8;
            position: relative;
        }

        .social-links {
            display: flex;
            justify-content: center;
            gap: 18px;
            margin-bottom: 35px;
            position: relative;
        }

        .social-link {
            width: 55px;
            height: 55px;
            border-radius: 14px;
            background: var(--bg-primary);
            border: 1px solid var(--card-border);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.4rem;
            text-decoration: none;
            transition: all 0.3s ease;
            color: var(--text-secondary);
        }

        .social-link:hover {
            background: var(--accent-gradient);
            border-color: transparent;
            color: var(--bg-primary);
            transform: translateY(-5px) scale(1.1);
        }

        .email-btn {
            display: inline-flex;
            align-items: center;
            gap: 12px;
            padding: 18px 45px;
            background: var(--accent-gradient);
            color: var(--bg-primary);
            text-decoration: none;
            border-radius: 12px;
            font-weight: 700;
            font-size: 1.05rem;
            box-shadow: var(--glow-cyan);
            transition: all 0.3s ease;
            position: relative;
        }

        .email-btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 0 50px rgba(0, 212, 255, 0.6);
        }

        /* Footer */
        footer {
            background: var(--bg-tertiary);
            padding: 40px 60px;
            text-align: center;
            position: relative;
            z-index: 2;
            border-top: 1px solid var(--card-border);
        }

        footer p {
            color: var(--text-muted);
            font-size: 0.95rem;
        }

        footer span {
            color: var(--accent-primary);
        }

        /* Scroll Animations */
        .reveal {
            opacity: 0;
            transform: translateY(40px);
            transition: all 0.8s cubic-bezier(0.5, 0, 0, 1);
        }

        .reveal.active {
            opacity: 1;
            transform: translateY(0);
        }

        /* Responsive */
        @media (max-width: 1024px) {
            .hero-content {
                grid-template-columns: 1fr;
                text-align: center;
            }

            .hero-text h1 {
                font-size: 3.5rem;
            }

            .hero-text p {
                max-width: 100%;
            }

            .hero-buttons {
                justify-content: center;
            }

            .profile-container {
                width: 300px;
                height: 300px;
            }

            .stats-grid {
                grid-template-columns: repeat(2, 1fr);
            }
        }

        @media (max-width: 768px) {
            nav {
                padding: 20px 30px;
            }

            .nav-links {
                display: none;
            }

            .hero {
                padding: 100px 30px;
            }

            .hero-text h1 {
                font-size: 2.8rem;
            }

            .hero-text h1 .title-line {
                font-size: 2rem;
            }

            section {
                padding: 80px 30px;
            }

            .section-header h2 {
                font-size: 2.2rem;
            }

            .projects-grid {
                grid-template-columns: 1fr;
            }

            .stats-grid {
                grid-template-columns: 1fr 1fr;
                gap: 20px;
            }
        }
    </style>
</head>

<body>
    <!-- Custom Cursor -->
    <div class="cursor"></div>
    <div class="cursor-dot"></div>

    <!-- Animated Background -->
    <canvas class="bg-canvas" id="canvas"></canvas>
    <div class="grid-overlay"></div>

    <!-- Navigation -->
    <nav>
        <a href="#" class="logo">UMER</a>
        <ul class="nav-links">
            <li><a href="#home">Home</a></li>
            <li><a href="#skills">Skills</a></li>
            <li><a href="#projects">Projects</a></li>
            <li><a href="#stats">Stats</a></li>
            <li><a href="#contact">Contact</a></li>
        </ul>
    </nav>

    <!-- Hero Section -->
    <section class="hero" id="home">
        <div class="hero-content">
            <div class="hero-text">
                <p class="greeting">
                    <Hello World />
                </p>
                <h1>
                    Hi, I'm <span class="name">Umer</span>
                    <span class="title-line">ARCHITECTURE</span>
                </h1>
                <p>“Where imagination meets structure, architecture is born.”

                    “Turning empty spaces into meaningful experiences.”

                    “An architect sees poetry in walls and rhythm in lines.”.</p>
                <div class="hero-buttons">
                    <a href="#projects" class="btn btn-primary">View My Work</a>
                    <a href="#contact" class="btn btn-secondary">Get In Touch</a>
                </div>
            </div>
            <div class="hero-visual">
                <div class="profile-container">
                    <div class="profile-ring"></div>
                    <div class="profile-frame">👨‍💻</div>
                    <div class="floating-elements">
                        <div class="float-item">⚡</div>
                        <div class="float-item">💡</div>
                        <div class="float-item">🎯</div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Skills Section -->
    <section class="skills" id="skills">
        <div class="section-header reveal">
            <h2>My <span>Skills</span></h2>
            <p>Technologies and tools I use to bring ideas to life</p>
            <div class="section-line"></div>
        </div>
        <div class="skills-grid">
            <div class="skill-card reveal">
                <span class="skill-icon">🖥️</span>
                <h3>ARCHITECTURE</h3>
                <p>Building responsive, interactive interfaces using modern frameworks and cutting-edge technologies.
                    2D Floor Plan Drafting

                    Basic AutoCAD Drawing

                    Space Planning

                    Furniture Layout Planning

                    Site Plan Understanding

                    Basic 3D Visualization Concepts

                    Architectural Presentation Sheets

                    PDF to CAD Conversion (basic)

                    Hand Sketch to Digital Plan
                </p>
                <div class="skill-level">
                    <div class="skill-progress" data-progress="90%"></div>
                </div>
            </div>
            <div class="skill-card reveal">
                <span class="skill-icon">⚙️</span>
                <h3>AMAZON MANAGER</h3>
                <p>Product Research (Manual Methods)

                    Keyword Research (basic)

                    Competitor Analysis

                    Product Listing Creation

                    Listing Optimization (Title, Bullet Points, Description)

                    Basic SEO for Amazon

                    Image Upload & Variations Setup

                    Order Management

                    Customer Message Handling</p>
                <div class="skill-level">
                    <div class="skill-progress" data-progress="85%"></div>
                </div>
            </div>
            <div class="skill-card reveal">
                <span class="skill-icon">📱</span>
                <h3>TYPING&DATA ENTRY</h3>
                <p>Accurate and efficient data entry and typing skills for various business applications.</p>
                <div class="skill-level">
                    <div class="skill-progress" data-progress="80%"></div>
                </div>
            </div>
            <div class="skill-card reveal">
                <span class="skill-icon">🗄️</span>
                <h3>Database Design</h3>
                <p>Designing efficient, scalable database architectures for data-intensive applications.</p>
                <div class="skill-level">
                    <div class="skill-progress" data-progress="85%"></div>
                </div>
            </div>
            <div class="skill-card reveal">
                <span class="skill-icon">☁️</span>
                <h3>Canva Designing

                    Social Media Posts

                    Simple Logo Edits

                    Amazon Product Image Editing (basic)

                    Presentation Slides Design</h3>
                <p>Deploying and managing applications on cloud platforms with scalability in mind.</p>
                <div class="skill-level">
                    <div class="skill-progress" data-progress="75%"></div>
                </div>
            </div>
            <div class="skill-card reveal">
                <span class="skill-icon">🔒</span>
                <h3>Security</h3>
                <p>Implementing best practices to ensure application security and data protection.</p>
                <div class="skill-level">
                    <div class="skill-progress" data-progress="80%"></div>
                </div>
            </div>
        </div>
    </section>

    <!-- Projects Section -->
    <section class="projects" id="projects">
        <div class="section-header reveal">
            <h2>Featured <span>Projects</span></h2>
            <p>Some of the projects I've worked on</p>
            <div class="section-line"></div>
        </div>
        <div class="projects-grid">
            <div class="project-card reveal">
                <div class="project-image">🚀</div>
                <div class="project-content">
                    <h3>Project One</h3>
                    <p>.</p>
                    <div class="project-tags">
                        <span class="tag">Project 1 — 2D Floor Plan Design

                            Title: Modern 5 Marla House Plan
                            Description:
                            Designed a functional residential floor plan including bedrooms, kitchen, lounge and
                            ventilation planning. Focused on space utilization and comfort.

                            Tools: AutoCAD (basic), Manual Planning
                            Work Included:

                            Room layout planning

                            Furniture placement

                            Door & window positioning</span>
                        <span class="tag"></span>
                        <span class="tag"></span>
                    </div>
                    <a href="#" class="https://www.pinterest.com/pin/1113303971649659162/">View Project →</a>
                </div>
            </div>
            <div class="project-card reveal">
                <div class="project-image">🎯</div>
                <div class="project-content">
                    <h3>Project Two</h3>
                    <p>An innovative task management platform with collaborative features and intuitive interface.</p>
                    <div class="project-tags">
                        <span class="tag">Title: Winning Product Research for Kitchen Category
                            Description:
                            Researched profitable product using manual methods and analyzed competition, demand and
                            pricing strategy.

                            Work Included:

                            Demand analysis

                            Competitor comparison

                            Price evaluation</span>
                        <span class="tag"></span>
                        <span class="tag"></span>
                    </div>
                    <a href="#" class="https://i.pinimg.com/1200x/9b/35/15/9b35158fac6b358b1693fe2554df2d78.jpg">View Project →</a>
                </div>
            </div>
            <div class="project-card reveal">
                <div class="project-image">💎</div>
                <div class="project-content">
                    <h3></h3>
                    <p>A comprehensive e-commerce solution with payment integration and inventory management.</p>
                    <div class="project-tags">
                        <span class="tag">Title: Small Apartment Space Optimization
                            Description:
                            Optimized a compact apartment by arranging furniture for maximum movement space and comfort.

                            Work Included:

                            Space management

                            Circulation path planning

                            Living & bedroom arrangement</span>
                        <span class="tag"></span>
                        <span class="tag"></span>
                    </div>
                    <a href="#" class="https://i.pinimg.com/1200x/78/31/f4/7831f403997a3645096824f7018c29a5.jpg">View Project →</a>
                </div>
            </div>
        </div>
    </section>

    <!-- Stats Section -->
    <section class="stats" id="stats">
        <div class="section-header reveal">
            <h2>My <span>Journey</span></h2>
            <p>Numbers that tell my story</p>
            <div class="section-line"></div>
        </div>
        <div class="stats-grid">
            <div class="stat-item reveal">
                <div class="stat-number" data-target="3">0</div>
                <div class="stat-label">Years Experience</div>
            </div>
            <div class="stat-item reveal">
                <div class="stat-number" data-target="50">0</div>
                <div class="stat-label">Projects Completed</div>
            </div>
            <div class="stat-item reveal">
                <div class="stat-number" data-target="30">0</div>
                <div class="stat-label">Happy Clients</div>
            </div>
            <div class="stat-item reveal">
                <div class="stat-number" data-target="10">0</div>
                <div class="stat-label">Awards Won</div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section class="contact" id="contact">
        <div class="section-header reveal">
            <h2>Get In <span>Touch</span></h2>
            <p>Let's create something amazing together</p>
            <div class="section-line"></div>
        </div>
        <div class="contact-container">
            <div class="contact-card reveal">
                <h3>Let's Connect!</h3>
                <p>I'm always excited to discuss new projects, creative ideas, or opportunities to be part of your
                    vision. Feel free to reach out!</p>
                <div class="social-links">
                    <a href="#" class="03260646252" title="Whatsapp">🐙</a>
                    <a href="#" class="social-link" title="LinkedIn">💼</a>
                    <a href="#" class="https://www.facebook.com/budgetbuy7" title="Facebook">🐦</a>
                    <a href="#" class="https://www.instagram.com/budget_buy7?igsh=OXdzYXFwYm40cDE0" title="Instagram">📸</a>
                </div>
                <a href="mailto:amazonwork060@gmail.com" class="email-btn">
                    📧 Send Message
                </a>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <p>© 2026 <span>Umer</span>. All rights reserved. Built with passion and code.</p>
    </footer>

    <script>
        // Custom Cursor
        const cursor = document.querySelector('.cursor');
        const cursorDot = document.querySelector('.cursor-dot');

        document.addEventListener('mousemove', (e) => {
            cursor.style.left = e.clientX - 10 + 'px';
            cursor.style.top = e.clientY - 10 + 'px';
            cursorDot.style.left = e.clientX - 3 + 'px';
            cursorDot.style.top = e.clientY - 3 + 'px';
        });

        // Canvas Particle Animation
        const canvas = document.getElementById('canvas');
        const ctx = canvas.getContext('2d');

        let particles = [];

        function resizeCanvas() {
            canvas.width = window.innerWidth;
            canvas.height = window.innerHeight;
        }

        resizeCanvas();
        window.addEventListener('resize', resizeCanvas);

        class Particle {
            constructor() {
                this.x = Math.random() * canvas.width;
                this.y = Math.random() * canvas.height;
                this.size = Math.random() * 2 + 1;
                this.speedX = Math.random() * 1 - 0.5;
                this.speedY = Math.random() * 1 - 0.5;
                this.color = Math.random() > 0.5 ? '#00d4ff' : '#7b2cbf';
                this.opacity = Math.random() * 0.5 + 0.1;
            }

            update() {
                this.x += this.speedX;
                this.y += this.speedY;

                if (this.x < 0 || this.x > canvas.width) this.speedX *= -1;
                if (this.y < 0 || this.y > canvas.height) this.speedY *= -1;
            }

            draw() {
                ctx.beginPath();
                ctx.arc(this.x, this.y, this.size, 0, Math.PI * 2);
                ctx.fillStyle = this.color;
                ctx.globalAlpha = this.opacity;
                ctx.fill();
            }
        }

        function initParticles() {
            particles = [];
            const numParticles = Math.floor((canvas.width * canvas.height) / 15000);
            for (let i = 0; i < numParticles; i++) {
                particles.push(new Particle());
            }
        }

        function connectParticles() {
            for (let i = 0; i < particles.length; i++) {
                for (let j = i + 1; j < particles.length; j++) {
                    const dx = particles[i].x - particles[j].x;
                    const dy = particles[i].y - particles[j].y;
                    const distance = Math.sqrt(dx * dx + dy * dy);

                    if (distance < 150) {
                        ctx.beginPath();
                        ctx.strokeStyle = '#00d4ff';
                        ctx.globalAlpha = 0.1 * (1 - distance / 150);
                        ctx.lineWidth = 1;
                        ctx.moveTo(particles[i].x, particles[i].y);
                        ctx.lineTo(particles[j].x, particles[j].y);
                        ctx.stroke();
                    }
                }
            }
        }

        function animateParticles() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);

            particles.forEach(particle => {
                particle.update();
                particle.draw();
            });

            connectParticles();
            requestAnimationFrame(animateParticles);
        }

        initParticles();
        animateParticles();

        // Scroll Reveal Animation
        const revealElements = document.querySelectorAll('.reveal');

        const revealObserver = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.classList.add('active');

                    // Animate skill progress bars
                    if (entry.target.classList.contains('skill-card')) {
                        const progress = entry.target.querySelector('.skill-progress');
                        if (progress) {
                            setTimeout(() => {
                                progress.style.width = progress.dataset.progress;
                            }, 300);
                        }
                    }
                }
            });
        }, { threshold: 0.1 });

        revealElements.forEach(el => revealObserver.observe(el));

        // Counter Animation
        const counterElements = document.querySelectorAll('.stat-number');

        const counterObserver = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    const target = parseInt(entry.target.dataset.target);
                    const duration = 2000;
                    const increment = target / (duration / 16);
                    let current = 0;

                    const updateCounter = () => {
                        current += increment;
                        if (current < target) {
                            entry.target.textContent = Math.floor(current) + '+';
                            requestAnimationFrame(updateCounter);
                        } else {
                            entry.target.textContent = target + '+';
                        }
                    };

                    updateCounter();
                    counterObserver.unobserve(entry.target);
                }
            });
        }, { threshold: 0.5 });

        counterElements.forEach(el => counterObserver.observe(el));

        // Navbar scroll effect
        window.addEventListener('scroll', () => {
            const nav = document.querySelector('nav');
            if (window.scrollY > 50) {
                nav.style.background = 'rgba(10, 10, 15, 0.95)';
                nav.style.boxShadow = '0 2px 30px rgba(0, 0, 0, 0.3)';
            } else {
                nav.style.background = 'rgba(10, 10, 15, 0.8)';
                nav.style.boxShadow = 'none';
            }
        });

        // Smooth scroll
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({ behavior: 'smooth' });
                }
            });
        });
    </script>
</body>

</html>
