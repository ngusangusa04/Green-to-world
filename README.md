
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>EcoGuardian | Protecting Our Planet</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700;800&family=Raleway:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/animate.css/4.1.1/animate.min.css">
    <style>
        /* ===== CSS RESET & BASE STYLES ===== */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --primary-green: #2ecc71;
            --dark-green: #27ae60;
            --light-green: #d5f4e6;
            --ocean-blue: #3498db;
            --earth-brown: #8b4513;
            --sun-yellow: #f1c40f;
            --danger-red: #e74c3c;
            --dark-text: #2c3e50;
            --light-text: #ecf0f1;
            --section-bg: #f9f9f9;
            --shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
            --transition: all 0.3s ease;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            font-family: 'Poppins', sans-serif;
            line-height: 1.6;
            color: var(--dark-text);
            background-color: #fff;
            overflow-x: hidden;
        }

        h1, h2, h3, h4, h5 {
            font-family: 'Raleway', sans-serif;
            font-weight: 700;
            line-height: 1.2;
            margin-bottom: 1rem;
        }

        a {
            text-decoration: none;
            color: inherit;
        }

        ul {
            list-style: none;
        }

        img {
            max-width: 100%;
            height: auto;
        }

        .container {
            width: 100%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        .section {
            padding: 80px 0;
        }

        .section-title {
            text-align: center;
            font-size: 2.5rem;
            margin-bottom: 3rem;
            position: relative;
            color: var(--dark-green);
        }

        .section-title:after {
            content: '';
            position: absolute;
            bottom: -10px;
            left: 50%;
            transform: translateX(-50%);
            width: 80px;
            height: 4px;
            background: var(--primary-green);
            border-radius: 2px;
        }

        .btn {
            display: inline-block;
            padding: 12px 30px;
            background: var(--primary-green);
            color: white;
            border-radius: 50px;
            font-weight: 600;
            border: none;
            cursor: pointer;
            transition: var(--transition);
            text-transform: uppercase;
            letter-spacing: 1px;
            font-size: 0.9rem;
        }

        .btn:hover {
            background: var(--dark-green);
            transform: translateY(-3px);
            box-shadow: 0 10px 20px rgba(46, 204, 113, 0.3);
        }

        .btn-secondary {
            background: transparent;
            border: 2px solid var(--primary-green);
            color: var(--primary-green);
        }

        .btn-secondary:hover {
            background: var(--primary-green);
            color: white;
        }

        /* ===== HEADER & NAVIGATION ===== */
        header {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            z-index: 1000;
            padding: 20px 0;
            transition: var(--transition);
            background: rgba(255, 255, 255, 0.95);
            box-shadow: 0 5px 20px rgba(0, 0, 0, 0.05);
        }

        header.scrolled {
            padding: 15px 0;
            background: rgba(255, 255, 255, 0.98);
            box-shadow: 0 5px 20px rgba(0, 0, 0, 0.1);
        }

        .navbar {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 10px;
            font-size: 1.8rem;
            font-weight: 800;
            color: var(--dark-green);
        }

        .logo i {
            color: var(--primary-green);
        }

        .nav-links {
            display: flex;
            gap: 30px;
        }

        .nav-links a {
            font-weight: 600;
            position: relative;
            padding: 5px 0;
        }

        .nav-links a:after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 0;
            width: 0;
            height: 2px;
            background: var(--primary-green);
            transition: var(--transition);
        }

        .nav-links a:hover:after {
            width: 100%;
        }

        .mobile-menu-btn {
            display: none;
            font-size: 1.5rem;
            cursor: pointer;
            color: var(--dark-green);
        }

        /* ===== HERO SECTION ===== */
        .hero {
            height: 100vh;
            background: linear-gradient(rgba(0, 0, 0, 0.7), rgba(0, 0, 0, 0.7)), 
                        url('https://images.unsplash.com/photo-1611273426858-450d8e3c9fce?ixlib=rb-4.0.3&auto=format&fit=crop&w=2070&q=80');
            background-size: cover;
            background-position: center;
            background-attachment: fixed;
            display: flex;
            align-items: center;
            text-align: center;
            color: white;
            position: relative;
            overflow: hidden;
        }

        .hero-content {
            max-width: 800px;
            margin: 0 auto;
            padding: 0 20px;
        }

        .hero h1 {
            font-size: 3.5rem;
            margin-bottom: 20px;
            color: white;
            text-shadow: 2px 2px 10px rgba(0, 0, 0, 0.5);
        }

        .hero p {
            font-size: 1.2rem;
            margin-bottom: 30px;
            opacity: 0.9;
        }

        .hero-btns {
            display: flex;
            gap: 20px;
            justify-content: center;
            flex-wrap: wrap;
        }

        .earth-animation {
            position: absolute;
            bottom: -100px;
            left: 50%;
            transform: translateX(-50%);
            width: 300px;
            height: 300px;
            background: url('https://images.unsplash.com/photo-1614730321146-b6fa6a46bcb4?ixlib=rb-4.0.3&auto=format&fit=crop&w=1000&q=80');
            background-size: cover;
            border-radius: 50%;
            box-shadow: 0 0 100px rgba(46, 204, 113, 0.5);
            animation: rotateEarth 50s linear infinite;
        }

        @keyframes rotateEarth {
            0% { transform: translateX(-50%) rotate(0deg); }
            100% { transform: translateX(-50%) rotate(360deg); }
        }

        /* ===== PROBLEMS SECTION ===== */
        .problems-section {
            background: var(--section-bg);
        }

        .problems-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
            margin-top: 50px;
        }

        .problem-card {
            background: white;
            border-radius: 15px;
            overflow: hidden;
            box-shadow: var(--shadow);
            transition: var(--transition);
            position: relative;
        }

        .problem-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.15);
        }

        .problem-img {
            height: 200px;
            width: 100%;
            object-fit: cover;
        }

        .problem-content {
            padding: 25px;
        }

        .problem-content h3 {
            color: var(--danger-red);
            font-size: 1.5rem;
            margin-bottom: 10px;
        }

        .problem-stats {
            display: flex;
            justify-content: space-between;
            margin-top: 20px;
            padding-top: 20px;
            border-top: 1px solid #eee;
        }

        .stat {
            text-align: center;
        }

        .stat-value {
            font-size: 1.8rem;
            font-weight: 700;
            color: var(--danger-red);
        }

        .stat-label {
            font-size: 0.8rem;
            color: #666;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        /* ===== CAUSES SECTION ===== */
        .causes-timeline {
            position: relative;
            max-width: 800px;
            margin: 50px auto 0;
        }

        .causes-timeline:before {
            content: '';
            position: absolute;
            left: 50%;
            top: 0;
            bottom: 0;
            width: 4px;
            background: var(--primary-green);
            transform: translateX(-50%);
        }

        .timeline-item {
            margin-bottom: 50px;
            position: relative;
            width: 50%;
            padding-right: 40px;
        }

        .timeline-item:nth-child(even) {
            margin-left: 50%;
            padding-right: 0;
            padding-left: 40px;
        }

        .timeline-content {
            background: white;
            padding: 25px;
            border-radius: 10px;
            box-shadow: var(--shadow);
            position: relative;
        }

        .timeline-content:after {
            content: '';
            position: absolute;
            top: 20px;
            width: 20px;
            height: 20px;
            background: white;
            transform: rotate(45deg);
        }

        .timeline-item:nth-child(odd) .timeline-content:after {
            right: -10px;
        }

        .timeline-item:nth-child(even) .timeline-content:after {
            left: -10px;
        }

        .timeline-icon {
            position: absolute;
            top: 20px;
            width: 50px;
            height: 50px;
            background: var(--primary-green);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 1.5rem;
        }

        .timeline-item:nth-child(odd) .timeline-icon {
            right: -25px;
        }

        .timeline-item:nth-child(even) .timeline-icon {
            left: -25px;
        }

        /* ===== SOLUTIONS SECTION ===== */
        .solutions-section {
            background: linear-gradient(135deg, var(--light-green) 0%, #e8f6f3 100%);
        }

        .solutions-tabs {
            max-width: 800px;
            margin: 0 auto;
        }

        .tab-buttons {
            display: flex;
            justify-content: center;
            gap: 10px;
            margin-bottom: 40px;
            flex-wrap: wrap;
        }

        .tab-btn {
            padding: 12px 25px;
            background: white;
            border: none;
            border-radius: 50px;
            font-weight: 600;
            cursor: pointer;
            transition: var(--transition);
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.05);
        }

        .tab-btn.active {
            background: var(--primary-green);
            color: white;
        }

        .tab-content {
            background: white;
            border-radius: 15px;
            padding: 40px;
            box-shadow: var(--shadow);
            display: none;
        }

        .tab-content.active {
            display: block;
            animation: fadeIn 0.5s ease;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .solution-item {
            display: flex;
            align-items: center;
            gap: 20px;
            margin-bottom: 25px;
            padding-bottom: 25px;
            border-bottom: 1px solid #eee;
        }

        .solution-item:last-child {
            margin-bottom: 0;
            padding-bottom: 0;
            border-bottom: none;
        }

        .solution-icon {
            width: 60px;
            height: 60px;
            background: var(--light-green);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.5rem;
            color: var(--dark-green);
            flex-shrink: 0;
        }

        /* ===== GALLERY SECTION ===== */
        .gallery-section {
            background: var(--section-bg);
        }

        .gallery-filter {
            display: flex;
            justify-content: center;
            gap: 15px;
            margin-bottom: 40px;
            flex-wrap: wrap;
        }

        .filter-btn {
            padding: 8px 20px;
            background: white;
            border: 2px solid #ddd;
            border-radius: 50px;
            font-weight: 600;
            cursor: pointer;
            transition: var(--transition);
        }

        .filter-btn.active {
            background: var(--primary-green);
            color: white;
            border-color: var(--primary-green);
        }

        .gallery-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
            gap: 20px;
            margin-top: 30px;
        }

        .gallery-item {
            position: relative;
            border-radius: 10px;
            overflow: hidden;
            height: 250px;
            cursor: pointer;
        }

        .gallery-item img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: var(--transition);
        }

        .gallery-item:hover img {
            transform: scale(1.1);
        }

        .gallery-overlay {
            position: absolute;
            bottom: 0;
            left: 0;
            right: 0;
            background: linear-gradient(transparent, rgba(0, 0, 0, 0.8));
            color: white;
            padding: 20px;
            transform: translateY(100%);
            transition: var(--transition);
        }

        .gallery-item:hover .gallery-overlay {
            transform: translateY(0);
        }

        /* ===== VIDEO SECTION ===== */
        .video-section {
            background: linear-gradient(135deg, #1a2980 0%, #26d0ce 100%);
            color: white;
            text-align: center;
        }

        .video-section .section-title {
            color: white;
        }

        .video-section .section-title:after {
            background: white;
        }

        .video-container {
            max-width: 900px;
            margin: 0 auto;
            position: relative;
            border-radius: 15px;
            overflow: hidden;
            box-shadow: 0 20px 50px rgba(0, 0, 0, 0.3);
        }

        .video-placeholder {
            position: relative;
            width: 100%;
            height: 500px;
            background: #000;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
        }

        .video-placeholder i {
            font-size: 4rem;
            color: white;
            opacity: 0.8;
            transition: var(--transition);
        }

        .video-placeholder:hover i {
            opacity: 1;
            transform: scale(1.1);
        }

        .video-placeholder:after {
            content: 'Click to Play Documentary';
            position: absolute;
            bottom: 30px;
            left: 0;
            right: 0;
            color: white;
            font-size: 1.2rem;
            font-weight: 600;
        }

        /* ===== ACTION SECTION ===== */
        .action-cards {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 30px;
            margin-top: 50px;
        }

        .action-card {
            background: white;
            border-radius: 15px;
            padding: 40px 30px;
            text-align: center;
            box-shadow: var(--shadow);
            transition: var(--transition);
            position: relative;
            overflow: hidden;
        }

        .action-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.15);
        }

        .action-card:before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 5px;
            background: var(--primary-green);
        }

        .action-icon {
            width: 80px;
            height: 80px;
            background: var(--light-green);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 0 auto 20px;
            font-size: 2rem;
            color: var(--dark-green);
        }

        /* ===== FOOTER ===== */
        footer {
            background: var(--dark-text);
            color: white;
            padding: 70px 0 20px;
        }

        .footer-content {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 40px;
            margin-bottom: 40px;
        }

        .footer-column h3 {
            color: white;
            margin-bottom: 25px;
            font-size: 1.3rem;
            position: relative;
            padding-bottom: 10px;
        }

        .footer-column h3:after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 0;
            width: 40px;
            height: 3px;
            background: var(--primary-green);
        }

        .footer-links li {
            margin-bottom: 12px;
        }

        .footer-links a {
            color: #bbb;
            transition: var(--transition);
        }

        .footer-links a:hover {
            color: var(--primary-green);
            padding-left: 5px;
        }

        .social-icons {
            display: flex;
            gap: 15px;
            margin-top: 20px;
        }

        .social-icons a {
            width: 40px;
            height: 40px;
            background: rgba(255, 255, 255, 0.1);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: var(--transition);
        }

        .social-icons a:hover {
            background: var(--primary-green);
            transform: translateY(-3px);
        }

        .newsletter-form {
            display: flex;
            margin-top: 20px;
        }

        .newsletter-form input {
            flex: 1;
            padding: 12px 15px;
            border: none;
            border-radius: 50px 0 0 50px;
            background: rgba(255, 255, 255, 0.1);
            color: white;
        }

        .newsletter-form input::placeholder {
            color: #bbb;
        }

        .newsletter-form button {
            background: var(--primary-green);
            color: white;
            border: none;
            padding: 0 25px;
            border-radius: 0 50px 50px 0;
            cursor: pointer;
            transition: var(--transition);
        }

        .newsletter-form button:hover {
            background: var(--dark-green);
        }

        .footer-bottom {
            text-align: center;
            padding-top: 30px;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
            color: #bbb;
            font-size: 0.9rem;
        }

        /* ===== RESPONSIVE DESIGN ===== */
        @media (max-width: 992px) {
            .hero h1 {
                font-size: 2.8rem;
            }
            
            .section-title {
                font-size: 2.2rem;
            }
        }

        @media (max-width: 768px) {
            .mobile-menu-btn {
                display: block;
            }
            
            .nav-links {
                position: fixed;
                top: 80px;
                left: 0;
                width: 100%;
                background: white;
                flex-direction: column;
                padding: 20px;
                box-shadow: 0 10px 20px rgba(0, 0, 0, 0.1);
                transform: translateY(-100%);
                opacity: 0;
                transition: var(--transition);
                z-index: 999;
            }
            
            .nav-links.active {
                transform: translateY(0);
                opacity: 1;
            }
            
            .hero h1 {
                font-size: 2.3rem;
            }
            
            .section {
                padding: 60px 0;
            }
            
            .causes-timeline:before {
                left: 30px;
            }
            
            .timeline-item {
                width: 100%;
                padding-right: 0;
                padding-left: 80px;
            }
            
            .timeline-item:nth-child(even) {
                margin-left: 0;
                padding-left: 80px;
            }
            
            .timeline-item:nth-child(odd) .timeline-icon {
                left: 15px;
                right: auto;
            }
            
            .timeline-item:nth-child(even) .timeline-icon {
                left: 15px;
            }
            
            .timeline-item:nth-child(odd) .timeline-content:after {
                left: -10px;
                right: auto;
            }
        }

        @media (max-width: 576px) {
            .hero h1 {
                font-size: 2rem;
            }
            
            .section-title {
                font-size: 1.8rem;
            }
            
            .hero-btns {
                flex-direction: column;
                align-items: center;
            }
            
            .tab-buttons {
                flex-direction: column;
                align-items: center;
            }
            
            .tab-btn {
                width: 100%;
                max-width: 300px;
            }
        }
    </style>
</head>
<body>
    <!-- Header & Navigation -->
    <header id="header">
        <div class="container">
            <nav class="navbar">
                <a href="#" class="logo">
                    <i class="fas fa-seedling"></i>
                    EcoGuardian
                </a>
                
                <div class="mobile-menu-btn" id="mobileMenuBtn">
                    <i class="fas fa-bars"></i>
                </div>
                
                <ul class="nav-links" id="navLinks">
                    <li><a href="#home">Home</a></li>
                    <li><a href="#problems">Problems</a></li>
                    <li><a href="#causes">Causes</a></li>
                    <li><a href="#solutions">Solutions</a></li>
                    <li><a href="#gallery">Gallery</a></li>
                    <li><a href="#action">Take Action</a></li>
                    <li><a href="#contact">Contact</a></li>
                </ul>
            </nav>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="hero" id="home">
        <div class="hero-content animate__animated animate__fadeIn">
            <h1 class="animate__animated animate__fadeInUp">Our Planet Needs Your Help</h1>
            <p class="animate__animated animate__fadeInUp animate__delay-1s">Climate change, pollution, deforestation - our Earth is facing unprecedented challenges. But together, we can make a difference.</p>
            <div class="hero-btns animate__animated animate__fadeInUp animate__delay-2s">
                <a href="#problems" class="btn">Learn the Problems</a>
                <a href="#solutions" class="btn btn-secondary">See Solutions</a>
            </div>
        </div>
        <div class="earth-animation"></div>
    </section>

    <!-- Problems Section -->
    <section class="section problems-section" id="problems">
        <div class="container">
            <h2 class="section-title">Critical Environmental Problems</h2>
            <p style="text-align: center; max-width: 800px; margin: 0 auto 30px; font-size: 1.1rem;">Our planet is facing multiple environmental crises that threaten ecosystems and human civilization.</p>
            
            <div class="problems-grid">
                <div class="problem-card">
                    <img src="https://images.unsplash.com/photo-1611273426858-450d8e3c9fce?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80" alt="Climate Change" class="problem-img">
                    <div class="problem-content">
                        <h3><i class="fas fa-temperature-high"></i> Climate Change</h3>
                        <p>Global temperatures are rising at an unprecedented rate, causing extreme weather, melting ice caps, and rising sea levels that threaten coastal communities worldwide.</p>
                        <div class="problem-stats">
                            <div class="stat">
                                <div class="stat-value">1.2°C</div>
                                <div class="stat-label">Temp Rise</div>
                            </div>
                            <div class="stat">
                                <div class="stat-value">400+ ppm</div>
                                <div class="stat-label">CO2 Levels</div>
                            </div>
                            <div class="stat">
                                <div class="stat-value">3.2mm/yr</div>
                                <div class="stat-label">Sea Rise</div>
                            </div>
                        </div>
                    </div>
                </div>
                
                <div class="problem-card">
                    <img src="https://images.unsplash.com/photo-1621451537084-482c73073a0f?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80" alt="Deforestation" class="problem-img">
                    <div class="problem-content">
                        <h3><i class="fas fa-tree"></i> Deforestation</h3>
                        <p>Every minute, we lose 40 football fields of forests. Deforestation destroys habitats, reduces biodiversity, and eliminates crucial carbon sinks that regulate our climate.</p>
                        <div class="problem-stats">
                            <div class="stat">
                                <div class="stat-value">10M</div>
                                <div class="stat-label">Acres Lost/Year</div>
                            </div>
                            <div class="stat">
                                <div class="stat-value">80%</div>
                                <div class="stat-label">Species at Risk</div>
                            </div>
                            <div class="stat">
                                <div class="stat-value">15%</div>
                                <div class="stat-label">CO2 Emissions</div>
                            </div>
                        </div>
                    </div>
                </div>
                
                <div class="problem-card">
                    <img src="https://images.unsplash.com/photo-1588615419957-03a5d93c8d88?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80" alt="Plastic Pollution" class="problem-img">
                    <div class="problem-content">
                        <h3><i class="fas fa-trash"></i> Plastic Pollution</h3>
                        <p>8 million tons of plastic enter our oceans annually, harming marine life and entering our food chain. Microplastics are now found in 90% of bottled water.</p>
                        <div class="problem-stats">
                            <div class="stat">
                                <div class="stat-value">8M</div>
                                <div class="stat-label">Tons/Year</div>
                            </div>
                            <div class="stat">
                                <div class="stat-value">700</div>
                                <div class="stat-label">Species Affected</div>
                            </div>
                            <div class="stat">
                                <div class="stat-value">500 yrs</div>
                                <div class="stat-label">Decomposition</div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Causes Section -->
    <section class="section" id="causes">
        <div class="container">
            <h2 class="section-title">Root Causes of Environmental Crisis</h2>
            
            <div class="causes-timeline">
                <div class="timeline-item">
                    <div class="timeline-icon">
                        <i class="fas fa-industry"></i>
                    </div>
                    <div class="timeline-content">
                        <h3>Industrial Revolution</h3>
                        <p>The shift to fossil fuel-based energy systems initiated massive CO2 emissions. Factories, transportation, and energy production became primary pollution sources.</p>
                    </div>
                </div>
                
                <div class="timeline-item">
                    <div class="timeline-icon">
                        <i class="fas fa-car"></i>
                    </div>
                    <div class="timeline-content">
                        <h3>Transportation Boom</h3>
                        <p>With over 1.4 billion vehicles worldwide, transportation accounts for 24% of global CO2 emissions. Air travel adds significantly to the carbon footprint.</p>
                    </div>
                </div>
                
                <div class="timeline-item">
                    <div class="timeline-icon">
                        <i class="fas fa-shopping-cart"></i>
                    </div>
                    <div class="timeline-content">
                        <h3>Consumer Culture</h3>
                        <p>Fast fashion, single-use plastics, and planned obsolescence create massive waste. The average American generates 4.5 pounds of trash daily.</p>
                    </div>
                </div>
                
                <div class="timeline-item">
                    <div class="timeline-icon">
                        <i class="fas fa-hamburger"></i>
                    </div>
                    <div class="timeline-content">
                        <h3>Industrial Agriculture</h3>
                        <p>Livestock farming produces 14.5% of global greenhouse gases. Deforestation for agriculture destroys ecosystems and reduces biodiversity.</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Solutions Section -->
    <section class="section solutions-section" id="solutions">
        <div class="container">
            <h2 class="section-title">Solutions & Preventive Measures</h2>
            
            <div class="solutions-tabs">
                <div class="tab-buttons">
                    <button class="tab-btn active" data-tab="renewable">Renewable Energy</button>
                    <button class="tab-btn" data-tab="conservation">Conservation</button>
                    <button class="tab-btn" data-tab="waste">Waste Management</button>
                    <button class="tab-btn" data-tab="policy">Policy Changes</button>
                </div>
                
                <div class="tab-content active" id="renewable-tab">
                    <div class="solution-item">
                        <div class="solution-icon">
                            <i class="fas fa-solar-panel"></i>
                        </div>
                        <div>
                            <h3>Solar Power Expansion</h3>
                            <p>Solar energy is now cheaper than fossil fuels in most countries. Installing solar panels on just 1% of Earth's surface could power the entire world.</p>
                        </div>
                    </div>
                    
                    <div class="solution-item">
                        <div class="solution-icon">
                            <i class="fas fa-wind"></i>
                        </div>
                        <div>
                            <h3>Wind Energy</h3>
                            <p>Offshore wind farms can generate massive amounts of clean energy. A single large turbine can power 600 homes for a year.</p>
                        </div>
                    </div>
                    
                    <div class="solution-item">
                        <div class="solution-icon">
                            <i class="fas fa-car-battery"></i>
                        </div>
                        <div>
                            <h3>Electric Transportation</h3>
                            <p>Transition to electric vehicles and improve public transportation. EVs produce 50% less emissions over their lifetime compared to gasoline cars.</p>
                        </div>
                    </div>
                </div>
                
                <div class="tab-content" id="conservation-tab">
                    <div class="solution-item">
                        <div class="solution-icon">
                            <i class="fas fa-tree"></i>
                        </div>
                        <div>
                            <h3>Reforestation Projects</h3>
                            <p>Planting trees is one of the most effective ways to combat climate change. A single tree can absorb up to 48 pounds of CO2 per year.</p>
                        </div>
                    </div>
                    
                    <div class="solution-item">
                        <div class="solution-icon">
                            <i class="fas fa-tint"></i>
                        </div>
                        <div>
                            <h3>Water Conservation</h3>
                            <p>Fix leaks, install low-flow fixtures, and collect rainwater. Agriculture accounts for 70% of global freshwater use - efficient irrigation is crucial.</p>
                        </div>
                    </div>
                    
                    <div class="solution-item">
                        <div class="solution-icon">
                            <i class="fas fa-leaf"></i>
                        </div>
                        <div>
                            <h3>Sustainable Agriculture</h3>
                            <p>Regenerative farming practices, crop rotation, and reduced pesticide use can restore soil health and sequester carbon.</p>
                        </div>
                    </div>
                </div>
                
                <div class="tab-content" id="waste-tab">
                    <div class="solution-item">
                        <div class="solution-icon">
                            <i class="fas fa-recycle"></i>
                        </div>
                        <div>
                            <h3>Circular Economy</h3>
                            <p>Redesign products for reuse and recycling. Only 9% of all plastic ever produced has been recycled - we need to do better.</p>
                        </div>
                    </div>
                    
                    <div class="solution-item">
                        <div class="solution-icon">
                            <i class="fas fa-ban"></i>
                        </div>
                        <div>
                            <h3>Plastic Bans</h3>
                            <p>Over 60 countries have implemented full or partial bans on single-use plastics. Alternatives like biodegradable materials are emerging.</p>
                        </div>
                    </div>
                    
                    <div class="solution-item">
                        <div class="solution-icon">
                            <i class="fas fa-compost"></i>
                        </div>
                        <div>
                            <h3>Composting</h3>
                            <p>Food waste in landfills produces methane, a potent greenhouse gas. Composting can reduce this by 50% while creating nutrient-rich soil.</p>
                        </div>
                    </div>
                </div>
                
                <div class="tab-content" id="policy-tab">
                    <div class="solution-item">
                        <div class="solution-icon">
                            <i class="fas fa-balance-scale"></i>
                        </div>
                        <div>
                            <h3>Carbon Pricing</h3>
                            <p>Putting a price on carbon emissions encourages companies to reduce their footprint. 40 countries have implemented carbon pricing systems.</p>
                        </div>
                    </div>
                    
                    <div class="solution-item">
                        <div class="solution-icon">
                            <i class="fas fa-handshake"></i>
                        </div>
                        <div>
                            <h3>International Agreements</h3>
                            <p>The Paris Agreement aims to limit global warming to 1.5°C. 196 countries have signed, committing to national climate action plans.</p>
                        </div>
                    </div>
                    
                    <div class="solution-item">
                        <div class="solution-icon">
                            <i class="fas fa-graduation-cap"></i>
                        </div>
                        <div>
                            <h3>Environmental Education</h3>
                            <p>Teaching sustainability in schools creates informed citizens who make better environmental choices throughout their lives.</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Gallery Section -->
    <section class="section gallery-section" id="gallery">
        <div class="container">
            <h2 class="section-title">Environmental Impact Gallery</h2>
            
            <div class="gallery-filter">
                <button class="filter-btn active" data-filter="all">All</button>
                <button class="filter-btn" data-filter="nature">Nature</button>
                <button class="filter-btn" data-filter="pollution">Pollution</button>
                <button class="filter-btn" data-filter="solutions">Solutions</button>
                <button class="filter-btn" data-filter="wildlife">Wildlife</button>
            </div>
            
            <div class="gallery-grid">
                <div class="gallery-item" data-category="nature">
                    <img src="https://images.unsplash.com/photo-1501854140801-50d01698950b?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80" alt="Beautiful Forest">
                    <div class="gallery-overlay">
                        <h4>Pristine Forest</h4>
                        <p>Healthy ecosystems are vital for biodiversity</p>
                    </div>
                </div>
                
                <div class="gallery-item" data-category="pollution">
                    <img src="https://images.unsplash.com/photo-1588615419957-03a5d93c8d88?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80" alt="Ocean Pollution">
                    <div class="gallery-overlay">
                        <h4>Plastic Ocean</h4>
                        <p>Marine life threatened by plastic waste</p>
                    </div>
                </div>
                
                <div class="gallery-item" data-category="solutions">
                    <img src="https://images.unsplash.com/photo-1466611653911-95081537e5b7?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80" alt="Solar Farm">
                    <div class="gallery-overlay">
                        <h4>Solar Energy</h4>
                        <p>Renewable energy solutions for a clean future</p>
                    </div>
                </div>
                
                <div class="gallery-item" data-category="wildlife">
                    <img src="https://images.unsplash.com/photo-1546182990-dffeafbe841d?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80" alt="Polar Bear">
                    <div class="gallery-overlay">
                        <h4>Threatened Species</h4>
                        <p>Climate change affects Arctic wildlife</p>
                    </div>
                </div>
                
                <div class="gallery-item" data-category="nature">
                    <img src="https://images.unsplash.com/photo-1518837695005-2083093ee35b?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80" alt="Coral Reef">
                    <div class="gallery-overlay">
                        <h4>Coral Reefs</h4>
                        <p>Vital marine ecosystems at risk from warming oceans</p>
                    </div>
                </div>
                
                <div class="gallery-item" data-category="solutions">
                    <img src="https://images.unsplash.com/photo-1599305445671-ac291c95aaa9?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80" alt="Wind Turbines">
                    <div class="gallery-overlay">
                        <h4>Wind Power</h4>
                        <p>Clean energy generation</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Video Section -->
    <section class="section video-section" id="video">
        <div class="container">
            <h2 class="section-title">Our Planet's Story</h2>
            <p style="text-align: center; max-width: 700px; margin: 0 auto 40px; font-size: 1.1rem; opacity: 0.9;">Watch this powerful documentary about Earth's environmental challenges and the solutions within our reach.</p>
            
            <div class="video-container">
                <div class="video-placeholder" id="videoPlaceholder">
                    <i class="fas fa-play"></i>
                </div>
                <!-- In a real implementation, you would embed a YouTube/Vimeo video here -->
                <iframe id="environmentVideo" width="100%" height="500" src="" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen style="display: none;"></iframe>
            </div>
        </div>
    </section>

    <!-- Take Action Section -->
    <section class="section" id="action">
        <div class="container">
            <h2 class="section-title">Take Action Today</h2>
            <p style="text-align: center; max-width: 800px; margin: 0 auto 50px; font-size: 1.1rem;">Every individual action counts. Here's how you can make a difference starting right now.</p>
            
            <div class="action-cards">
                <div class="action-card">
                    <div class="action-icon">
                        <i class="fas fa-home"></i>
                    </div>
                    <h3>Reduce Home Energy</h3>
                    <p>Switch to LED bulbs, unplug devices when not in use, use smart thermostats, and improve home insulation.</p>
                    <a href="#" class="btn" style="margin-top: 20px;">Learn More</a>
                </div>
                
                <div class="action-card">
                    <div class="action-icon">
                        <i class="fas fa-utensils"></i>
                    </div>
                    <h3>Eat Sustainably</h3>
                    <p>Reduce meat consumption, buy local produce, minimize food waste, and choose seasonal foods.</p>
                    <a href="#" class="btn" style="margin-top: 20px;">Learn More</a>
                </div>
                
                <div class="action-card">
                    <div class="action-icon">
                        <i class="fas fa-shopping-bag"></i>
                    </div>
                    <h3>Shop Responsibly</h3>
                    <p>Choose products with minimal packaging, bring reusable bags, support eco-friendly brands, and buy secondhand.</p>
                    <a href="#" class="btn" style="margin-top: 20px;">Learn More</a>
                </div>
                
                <div class="action-card">
                    <div class="action-icon">
                        <i class="fas fa-hands-helping"></i>
                    </div>
                    <h3>Get Involved</h3>
                    <p>Join local environmental groups, participate in cleanups, sign petitions, and vote for climate-conscious leaders.</p>
                    <a href="#" class="btn" style="margin-top: 20px;">Learn More</a>
                </div>
            </div>
            
            <div style="text-align: center; margin-top: 60px;">
                <h3 style="font-size: 1.8rem; margin-bottom: 20px;">Calculate Your Carbon Footprint</h3>
                <p style="max-width: 700px; margin: 0 auto 30px;">Use our carbon calculator to understand your environmental impact and get personalized recommendations.</p>
                <a href="#" class="btn" style="font-size: 1.1rem; padding: 15px 40px;">Calculate Now</a>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer id="contact">
        <div class="container">
            <div class="footer-content">
                <div class="footer-column">
                    <h3>EcoGuardian</h3>
                    <p>We're dedicated to raising awareness about environmental issues and empowering individuals to take action for a sustainable future.</p>
                    <div class="social-icons">
                        <a href="#"><i class="fab fa-facebook-f"></i></a>
                        <a href="#"><i class="fab fa-twitter"></i></a>
                        <a href="#"><i class="fab fa-instagram"></i></a>
                        <a href="#"><i class="fab fa-youtube"></i></a>
                        <a href="#"><i class="fab fa-linkedin-in"></i></a>
                    </div>
                </div>
                
                <div class="footer-column">
                    <h3>Quick Links</h3>
                    <ul class="footer-links">
                        <li><a href="#home">Home</a></li>
                        <li><a href="#problems">Environmental Problems</a></li>
                        <li><a href="#causes">Root Causes</a></li>
                        <li><a href="#solutions">Solutions</a></li>
                        <li><a href="#action">Take Action</a></li>
                        <li><a href="#gallery">Gallery</a></li>
                    </ul>
                </div>
                
                <div class="footer-column">
                    <h3>Resources</h3>
                    <ul class="footer-links">
                        <li><a href="#">Climate Reports</a></li>
                        <li><a href="#">Educational Materials</a></li>
                        <li><a href="#">Volunteer Opportunities</a></li>
                        <li><a href="#">Sustainable Products</a></li>
                        <li><a href="#">Environmental Laws</a></li>
                        <li><a href="#">Research Papers</a></li>
                    </ul>
                </div>
                
                <div class="footer-column">
                    <h3>Newsletter</h3>
                    <p>Subscribe to our newsletter for monthly updates on environmental news, tips, and action alerts.</p>
                    <form class="newsletter-form" id="newsletterForm">
                        <input type="email" placeholder="Your email address" required>
                        <button type="submit"><i class="fas fa-paper-plane"></i></button>
                    </form>
                    <p style="margin-top: 15px; font-size: 0.9rem; color: #bbb;">We respect your privacy. Unsubscribe at any time.</p>
                </div>
            </div>
            
            <div class="footer-bottom">
                <p>&copy; 2023 EcoGuardian. All rights reserved. | Designed with <i class="fas fa-heart" style="color: var(--primary-green);"></i> for our planet.</p>
                <p style="margin-top: 10px;">This website uses only sustainable web hosting powered by renewable energy.</p>
            </div>
        </div>
    </footer>

    <!-- JavaScript -->
    <script>
        // Mobile Menu Toggle
        const mobileMenuBtn = document.getElementById('mobileMenuBtn');
        const navLinks = document.getElementById('navLinks');
        
        mobileMenuBtn.addEventListener('click', () => {
            navLinks.classList.toggle('active');
            mobileMenuBtn.innerHTML = navLinks.classList.contains('active') 
                ? '<i class="fas fa-times"></i>' 
                : '<i class="fas fa-bars"></i>';
        });
        
        // Close mobile menu when clicking a link
        document.querySelectorAll('.nav-links a').forEach(link => {
            link.addEventListener('click', () => {
                navLinks.classList.remove('active');
                mobileMenuBtn.innerHTML = '<i class="fas fa-bars"></i>';
            });
        });
        
        // Header scroll effect
        window.addEventListener('scroll', () => {
            const header = document.getElementById('header');
            if (window.scrollY > 100) {
                header.classList.add('scrolled');
            } else {
                header.classList.remove('scrolled');
            }
        });
        
        // Tab functionality for solutions section
        document.querySelectorAll('.tab-btn').forEach(button => {
            button.addEventListener('click', () => {
                // Remove active class from all buttons and content
                document.querySelectorAll('.tab-btn').forEach(btn => btn.classList.remove('active'));
                document.querySelectorAll('.tab-content').forEach(content => content.classList.remove('active'));
                
                // Add active class to clicked button
                button.classList.add('active');
                
                // Show corresponding content
                const tabId = button.getAttribute('data-tab');
                document.getElementById(`${tabId}-tab`).classList.add('active');
            });
        });
        
        // Gallery filter functionality
        document.querySelectorAll('.filter-btn').forEach(button => {
            button.addEventListener('click', () => {
                // Remove active class from all filter buttons
                document.querySelectorAll('.filter-btn').forEach(btn => btn.classList.remove('active'));
                
                // Add active class to clicked button
                button.classList.add('active');
                
                // Filter gallery items
                const filter = button.getAttribute('data-filter');
                const galleryItems = document.querySelectorAll('.gallery-item');
                
                galleryItems.forEach(item => {
                    if (filter === 'all' || item.getAttribute('data-category') === filter) {
                        item.style.display = 'block';
                        setTimeout(() => {
                            item.style.opacity = '1';
                            item.style.transform = 'scale(1)';
                        }, 10);
                    } else {
                        item.style.opacity = '0';
                        item.style.transform = 'scale(0.8)';
                        setTimeout(() => {
                            item.style.display = 'none';
                        }, 300);
                    }
                });
            });
        });
        
        // Video player functionality
        const videoPlaceholder = document.getElementById('videoPlaceholder');
        const environmentVideo = document.getElementById('environmentVideo');
        
        // In a real implementation, you would use a real video ID
        // For demo, we'll use a placeholder
        videoPlaceholder.addEventListener('click', () => {
            videoPlaceholder.style.display = 'none';
            environmentVideo.style.display = 'block';
            environmentVideo.src = "https://www.youtube.com/embed/G4H1N_yXBiA?autoplay=1&rel=0&modestbranding=1";
        });
        
        // Newsletter form submission
        const newsletterForm = document.getElementById('newsletterForm');
        newsletterForm.addEventListener('submit', (e) => {
            e.preventDefault();
            const email = newsletterForm.querySelector('input[type="email"]').value;
            
            // In a real implementation, you would send this to a server
            // For demo, we'll just show an alert
            alert(`Thank you for subscribing with ${email}! You'll receive our next newsletter soon.`);
            newsletterForm.reset();
        });
        
        // Smooth scrolling for anchor links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function(e) {
                e.preventDefault();
                
                const targetId = this.getAttribute('href');
                if (targetId === '#') return;
                
                const targetElement = document.querySelector(targetId);
                if (targetElement) {
                    window.scrollTo({
                        top: targetElement.offsetTop - 80,
                        behavior: 'smooth'
                    });
                }
            });
        });
        
        // Animate elements on scroll
        const observerOptions = {
            threshold: 0.1,
            rootMargin: '0px 0px -50px 0px'
        };
        
        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.classList.add('animate__animated', 'animate__fadeInUp');
                }
            });
        }, observerOptions);
        
        // Observe elements to animate
        document.querySelectorAll('.problem-card, .timeline-item, .solution-item, .gallery-item, .action-card').forEach(el => {
            observer.observe(el);
        });
        
        // Carbon footprint calculator (simplified demo)
        function calculateCarbonFootprint() {
            // This would be a complex calculation in a real implementation
            // For demo, we'll show a modal with tips
            const modalHTML = `
                <div style="position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.8); display: flex; align-items: center; justify-content: center; z-index: 2000;">
                    <div style="background: white; padding: 30px; border-radius: 15px; max-width: 500px; width: 90%; max-height: 80vh; overflow-y: auto;">
                        <h3 style="color: var(--dark-green); margin-bottom: 20px;">Your Carbon Footprint Results</h3>
                        <p>Based on average data, your estimated annual carbon footprint is:</p>
                        <h2 style="font-size: 3rem; color: var(--danger-red); text-align: center; margin: 20px 0;">16.4 tons</h2>
                        <p>The global average is 4 tons per person. The target to combat climate change is 2 tons.</p>
                        
                        <h4 style="margin-top: 30px;">Top Recommendations for You:</h4>
                        <ul style="margin-left: 20px; margin-top: 10px;">
                            <li>Reduce meat consumption by 50% (saves 1.6 tons/year)</li>
                            <li>Switch to renewable energy (saves 2.5 tons/year)</li>
                            <li>Use public transportation 3 days/week (saves 1.2 tons/year)</li>
                            <li>Reduce flights by 50% (saves 1.8 tons/year)</li>
                        </ul>
                        
                        <button onclick="this.parentElement.parentElement.remove()" style="display: block; margin: 30px auto 0; padding: 10px 30px; background: var(--primary-green); color: white; border: none; border-radius: 5px; cursor: pointer;">Close</button>
                    </div>
                </div>
            `;
            
            document.body.insertAdjacentHTML('beforeend', modalHTML);
        }
        
        // Add click event to the calculate button
        document.querySelector('a[href="#"]:last-child').addEventListener('click', (e) => {
            e.preventDefault();
            calculateCarbonFootprint();
        });
        
        // Initialize with some animations
        window.addEventListener('load', () => {
            // Add animation to hero elements if they're visible
            const heroElements = document.querySelectorAll('.hero h1, .hero p, .hero-btns');
            heroElements.forEach((el, index) => {
                el.style.animationDelay = `${index * 0.3}s`;
            });
        });
    </script>
</body>
</html>
```
