<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Afloka Restaurant | Premium Seafood in Jaffa</title>
    <meta name="description" content="Afloka - Premium seafood restaurant in Old Jaffa. Fresh fish, 30+ salads, Mediterranean cuisine.">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700;800;900&family=Playfair+Display:wght@400;500;600;700;800;900&display=swap');
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --primary: #0a4d68;
            --secondary: #088395;
            --accent: #05bfdb;
            --gold: #d4af37;
            --dark: #1a1a2e;
            --light: #f8f9fa;
        }

        body {
            font-family: 'Poppins', sans-serif;
            overflow-x: hidden;
            background: var(--dark);
            color: white;
        }

        /* Scrollbar */
        ::-webkit-scrollbar {
            width: 12px;
        }

        ::-webkit-scrollbar-track {
            background: var(--dark);
        }

        ::-webkit-scrollbar-thumb {
            background: linear-gradient(180deg, var(--gold), var(--accent));
            border-radius: 10px;
        }

        ::selection {
            background: var(--gold);
            color: var(--dark);
        }

        /* Loading Screen */
        .loading-screen {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: linear-gradient(135deg, var(--primary), var(--secondary));
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            z-index: 10000;
            transition: opacity 0.5s, visibility 0.5s;
        }

        .loading-screen.hidden {
            opacity: 0;
            visibility: hidden;
        }

        .loader {
            width: 100px;
            height: 100px;
            position: relative;
            margin-bottom: 2rem;
        }

        .loader::before,
        .loader::after {
            content: '';
            position: absolute;
            width: 100%;
            height: 100%;
            border: 4px solid transparent;
            border-top-color: var(--gold);
            border-radius: 50%;
            animation: spin 1.5s linear infinite;
        }

        .loader::after {
            border-top-color: var(--accent);
            animation-duration: 1s;
        }

        @keyframes spin {
            to { transform: rotate(360deg); }
        }

        .loading-text {
            font-size: 1.5rem;
            font-weight: 600;
            color: var(--gold);
            animation: pulse 1.5s ease-in-out infinite;
        }

        @keyframes pulse {
            0%, 100% { opacity: 1; }
            50% { opacity: 0.5; }
        }

        /* Navigation */
        nav {
            position: fixed;
            top: 0;
            width: 100%;
            padding: 1.5rem 5%;
            background: rgba(26, 26, 46, 0.95);
            backdrop-filter: blur(20px);
            z-index: 1000;
            transition: all 0.3s;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
        }

        nav.scrolled {
            padding: 1rem 5%;
            box-shadow: 0 5px 30px rgba(0, 0, 0, 0.5);
        }

        .nav-container {
            max-width: 1400px;
            margin: 0 auto;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-family: 'Playfair Display', serif;
            font-size: 2.5rem;
            font-weight: 900;
            background: linear-gradient(135deg, var(--gold), var(--accent));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            cursor: pointer;
            transition: transform 0.3s;
        }

        .logo:hover {
            transform: scale(1.05);
        }

        .nav-links {
            display: flex;
            gap: 3rem;
            list-style: none;
            align-items: center;
        }

        .nav-links a {
            color: white;
            text-decoration: none;
            font-weight: 500;
            font-size: 1.1rem;
            position: relative;
            transition: color 0.3s;
        }

        .nav-links a::after {
            content: '';
            position: absolute;
            bottom: -5px;
            left: 0;
            width: 0;
            height: 2px;
            background: var(--gold);
            transition: width 0.3s;
        }

        .nav-links a:hover {
            color: var(--gold);
        }

        .nav-links a:hover::after {
            width: 100%;
        }

        .book-btn {
            background: linear-gradient(135deg, var(--gold), #ffd700);
            color: var(--dark);
            padding: 0.8rem 2rem;
            border-radius: 50px;
            font-weight: 700;
            transition: all 0.3s;
            border: none;
            cursor: pointer;
            box-shadow: 0 4px 15px rgba(212, 175, 55, 0.3);
        }

        .book-btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 10px 30px rgba(212, 175, 55, 0.5);
        }

        .menu-toggle {
            display: none;
            flex-direction: column;
            gap: 5px;
            cursor: pointer;
        }

        .menu-toggle span {
            width: 30px;
            height: 3px;
            background: white;
            transition: 0.3s;
            border-radius: 3px;
        }

        /* Hero Section */
        .hero {
            height: 100vh;
            position: relative;
            display: flex;
            align-items: center;
            justify-content: center;
            overflow: hidden;
        }

        .hero-bg {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: linear-gradient(135deg, rgba(10, 77, 104, 0.85), rgba(8, 131, 149, 0.75)),
                        url(https://lh3.googleusercontent.com/gps-cs-s/APNQkAHCzX7C2vhVn9p-MYcHpdwEOUvqxVVOGOxeZ__xvAPzudy2CeOtMbQwhqbKZZCzV668h7Yy0X6e3fHGj8iTLMgkgMjhDZt9xHpaS68WRRMPrJuqE2fiEe22N_SSLDpHfq3EwRHZow=s680-w680-h510-rw);
            background-size: cover;
            background-position: center;
            animation: bgFloat 20s ease-in-out infinite;
        }

        @keyframes bgFloat {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.05); }
        }

        .hero-content {
            position: relative;
            text-align: center;
            z-index: 2;
            max-width: 1000px;
            padding: 2rem;
        }

        .hero-badge {
            display: inline-block;
            background: rgba(212, 175, 55, 0.2);
            border: 2px solid var(--gold);
            padding: 0.5rem 1.5rem;
            border-radius: 50px;
            color: var(--gold);
            font-weight: 600;
            margin-bottom: 1.5rem;
            animation: fadeInUp 1s forwards 0.1s;
            opacity: 0;
        }

        .hero-title {
            font-family: 'Playfair Display', serif;
            font-size: 7rem;
            font-weight: 900;
            margin-bottom: 1.5rem;
            line-height: 1.1;
            animation: fadeInUp 1s forwards 0.3s;
            opacity: 0;
            text-shadow: 3px 3px 30px rgba(0, 0, 0, 0.7);
        }

        .hero-subtitle {
            font-size: 1.6rem;
            margin-bottom: 2.5rem;
            animation: fadeInUp 1s forwards 0.5s;
            opacity: 0;
            color: rgba(255, 255, 255, 0.95);
            line-height: 1.6;
        }

        .hero-buttons {
            display: flex;
            gap: 1.5rem;
            justify-content: center;
            flex-wrap: wrap;
            animation: fadeInUp 1s forwards 0.7s;
            opacity: 0;
        }

        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(40px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .btn {
            padding: 1.3rem 3.5rem;
            font-size: 1.1rem;
            font-weight: 700;
            border: none;
            border-radius: 50px;
            cursor: pointer;
            transition: all 0.4s;
            text-decoration: none;
            display: inline-flex;
            align-items: center;
            gap: 0.8rem;
        }

        .btn-primary {
            background: linear-gradient(135deg, var(--gold), #ffd700);
            color: var(--dark);
            box-shadow: 0 8px 25px rgba(212, 175, 55, 0.4);
        }

        .btn-primary:hover {
            transform: translateY(-5px);
            box-shadow: 0 15px 40px rgba(212, 175, 55, 0.6);
        }

        .btn-secondary {
            background: rgba(255, 255, 255, 0.1);
            border: 2px solid white;
            color: white;
            backdrop-filter: blur(10px);
        }

        .btn-secondary:hover {
            background: white;
            color: var(--dark);
            transform: translateY(-5px);
        }

        /* Stats Section */
        .stats {
            background: linear-gradient(135deg, var(--secondary), var(--primary));
            padding: 5rem 5%;
        }

        .stats-container {
            max-width: 1400px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 3rem;
        }

        .stat-item {
            text-align: center;
            padding: 3rem 2rem;
            background: rgba(255, 255, 255, 0.1);
            backdrop-filter: blur(20px);
            border-radius: 25px;
            border: 1px solid rgba(255, 255, 255, 0.2);
            transition: all 0.4s;
        }

        .stat-item:hover {
            transform: translateY(-15px);
            box-shadow: 0 25px 50px rgba(0, 0, 0, 0.4);
        }

        .stat-icon {
            font-size: 4rem;
            color: var(--gold);
            margin-bottom: 1.5rem;
        }

        .stat-number {
            font-size: 4rem;
            font-weight: 900;
            color: white;
            margin-bottom: 0.5rem;
            font-family: 'Playfair Display', serif;
        }

        .stat-label {
            font-size: 1.3rem;
            color: rgba(255, 255, 255, 0.9);
        }

        /* About Section */
        .about {
            padding: 8rem 5%;
            background: var(--dark);
        }

        .about-container {
            max-width: 1400px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 5rem;
            align-items: center;
        }

        .about-image {
            position: relative;
            height: 650px;
            border-radius: 30px;
            overflow: hidden;
            box-shadow: 0 20px 60px rgba(0, 0, 0, 0.4);
        }

        .about-img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.5s;
        }

        .about-image:hover .about-img {
            transform: scale(1.1);
        }

        .about-content h2 {
            font-family: 'Playfair Display', serif;
            font-size: 4rem;
            margin-bottom: 2rem;
            background: linear-gradient(135deg, var(--gold), var(--accent));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .about-content p {
            font-size: 1.25rem;
            line-height: 2;
            margin-bottom: 1.5rem;
            color: rgba(255, 255, 255, 0.85);
        }

        .about-features {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 1.5rem;
            margin-top: 3rem;
        }

        .feature-item {
            display: flex;
            align-items: center;
            gap: 1.5rem;
            padding: 1.5rem;
            background: rgba(255, 255, 255, 0.05);
            border-radius: 15px;
            border-left: 4px solid var(--gold);
            transition: all 0.3s;
        }

        .feature-item:hover {
            background: rgba(255, 255, 255, 0.1);
            transform: translateX(10px);
        }

        .feature-icon {
            font-size: 2.5rem;
            color: var(--gold);
        }

        /* Section Header */
        .section-header {
            text-align: center;
            margin-bottom: 5rem;
        }

        .section-title {
            font-family: 'Playfair Display', serif;
            font-size: 4.5rem;
            margin-bottom: 1.5rem;
        }

        .section-description {
            font-size: 1.3rem;
            color: rgba(255, 255, 255, 0.8);
            max-width: 700px;
            margin: 0 auto;
        }

        /* Menu Section */
        .menu {
            padding: 8rem 5%;
            background: linear-gradient(180deg, var(--dark) 0%, var(--primary) 50%, var(--dark) 100%);
        }

        .menu-grid {
            max-width: 1400px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(380px, 1fr));
            gap: 2.5rem;
        }

        .menu-item {
            background: rgba(255, 255, 255, 0.05);
            backdrop-filter: blur(20px);
            border: 1px solid rgba(255, 255, 255, 0.1);
            border-radius: 25px;
            padding: 2.5rem;
            transition: all 0.4s;
        }

        .menu-item:hover {
            transform: translateY(-10px);
            box-shadow: 0 20px 50px rgba(0, 0, 0, 0.4);
        }

        .menu-item h3 {
            font-size: 2rem;
            margin-bottom: 1rem;
            color: white;
        }

        .popular-badge {
            background: linear-gradient(135deg, var(--gold), #ffd700);
            color: var(--dark);
            padding: 0.4rem 1.2rem;
            border-radius: 25px;
            font-size: 0.9rem;
            font-weight: 700;
            display: inline-block;
            margin-bottom: 1rem;
        }

        .menu-item p {
            color: rgba(255, 255, 255, 0.75);
            line-height: 1.8;
            font-size: 1.05rem;
        }

        /* Gallery Section */
        .gallery {
            padding: 8rem 5%;
            background: var(--dark);
        }

        .gallery-grid {
            max-width: 1400px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
            gap: 2rem;
        }

        .gallery-item {
            position: relative;
            height: 400px;
            border-radius: 20px;
            overflow: hidden;
            cursor: pointer;
            box-shadow: 0 10px 40px rgba(0, 0, 0, 0.3);
        }

        .gallery-img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.6s;
        }

        .gallery-item:hover .gallery-img {
            transform: scale(1.2);
        }

        .gallery-overlay {
            position: absolute;
            bottom: 0;
            left: 0;
            width: 100%;
            padding: 2.5rem;
            background: linear-gradient(to top, rgba(0, 0, 0, 0.9), transparent);
            opacity: 0;
            transition: opacity 0.4s;
        }

        .gallery-item:hover .gallery-overlay {
            opacity: 1;
        }

        .gallery-text h3 {
            font-size: 1.8rem;
            margin-bottom: 0.5rem;
        }

        /* Reviews Section */
        .reviews {
            padding: 8rem 5%;
            background: linear-gradient(180deg, var(--primary) 0%, var(--secondary) 100%);
        }

        .reviews-grid {
            max-width: 1400px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(380px, 1fr));
            gap: 2.5rem;
            margin-top: 4rem;
        }

        .review-card {
            background: rgba(255, 255, 255, 0.1);
            backdrop-filter: blur(20px);
            border: 1px solid rgba(255, 255, 255, 0.2);
            border-radius: 25px;
            padding: 3rem;
            transition: all 0.4s;
        }

        .review-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 25px 60px rgba(0, 0, 0, 0.4);
        }

        .review-stars {
            color: var(--gold);
            font-size: 1.8rem;
            margin-bottom: 1.5rem;
        }

        .review-text {
            font-size: 1.15rem;
            line-height: 1.9;
            margin-bottom: 2rem;
            font-style: italic;
        }

        .review-author {
            display: flex;
            align-items: center;
            gap: 1.5rem;
        }

        .author-avatar {
            width: 60px;
            height: 60px;
            border-radius: 50%;
            background: linear-gradient(135deg, var(--gold), var(--accent));
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.8rem;
            font-weight: 700;
        }

        /* Contact Section */
        .contact {
            padding: 8rem 5%;
            background: var(--dark);
        }

        .contact-container {
            max-width: 1400px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 5rem;
        }

        .contact-item {
            display: flex;
            gap: 2rem;
            padding: 2.5rem;
            background: rgba(255, 255, 255, 0.05);
            border-radius: 20px;
            margin-bottom: 2rem;
            transition: all 0.3s;
        }

        .contact-item:hover {
            background: rgba(255, 255, 255, 0.08);
            transform: translateX(15px);
        }

        .contact-icon {
            font-size: 2.5rem;
            color: var(--gold);
        }

        .contact-details h3 {
            font-size: 1.5rem;
            margin-bottom: 0.8rem;
            color: var(--accent);
        }

        .contact-details a {
            color: rgba(255, 255, 255, 0.85);
            text-decoration: none;
            font-size: 1.15rem;
        }

        .contact-form {
            background: rgba(255, 255, 255, 0.05);
            padding: 3.5rem;
            border-radius: 25px;
        }

        .form-group {
            margin-bottom: 2rem;
        }

        .form-group label {
            display: block;
            margin-bottom: 0.8rem;
            color: var(--gold);
            font-weight: 600;
            font-size: 1.1rem;
        }

        .form-group input,
        .form-group textarea,
        .form-group select {
            width: 100%;
            padding: 1.2rem;
            background: rgba(255, 255, 255, 0.1);
            border: 2px solid rgba(255, 255, 255, 0.2);
            border-radius: 15px;
            color: white;
            font-size: 1.05rem;
            font-family: inherit;
        }

        .form-group input:focus,
        .form-group textarea:focus,
        .form-group select:focus {
            outline: none;
            border-color: var(--gold);
            background: rgba(255, 255, 255, 0.15);
        }

        .submit-btn {
            width: 100%;
            padding: 1.5rem;
            background: linear-gradient(135deg, var(--gold), #ffd700);
            color: var(--dark);
            border: none;
            border-radius: 50px;
            font-size: 1.3rem;
            font-weight: 700;
            cursor: pointer;
            transition: all 0.3s;
        }

        .submit-btn:hover {
            transform: translateY(-5px);
            box-shadow: 0 15px 40px rgba(212, 175, 55, 0.6);
        }

        /* Footer */
        footer {
            background: #0d0d1e;
            padding: 5rem 5% 2rem;
        }

        .footer-container {
            max-width: 1400px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 4rem;
            margin-bottom: 3rem;
        }

        .footer-section h3 {
            font-size: 1.8rem;
            margin-bottom: 2rem;
            color: var(--gold);
        }

        .footer-section p,
        .footer-section a {
            color: rgba(255, 255, 255, 0.7);
            text-decoration: none;
            display: block;
            margin-bottom: 1rem;
            line-height: 1.8;
        }

        .social-links {
            display: flex;
            gap: 1.5rem;
            margin-top: 1.5rem;
        }

        .social-link {
            width: 55px;
            height: 55px;
            border-radius: 50%;
            background: rgba(255, 255, 255, 0.1);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.6rem;
            color: white;
            transition: all 0.3s;
        }

        .social-link:hover {
            background: linear-gradient(135deg, var(--gold), #ffd700);
            color: var(--dark);
            transform: translateY(-8px);
        }

        .footer-bottom {
            text-align: center;
            padding-top: 3rem;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
            color: rgba(255, 255, 255, 0.5);
        }

        /* Scroll to Top */
        .scroll-top {
            position: fixed;
            bottom: 40px;
            right: 40px;
            width: 65px;
            height: 65px;
            background: linear-gradient(135deg, var(--gold), #ffd700);
            color: var(--dark);
            border: none;
            border-radius: 50%;
            font-size: 1.8rem;
            cursor: pointer;
            opacity: 0;
            visibility: hidden;
            transition: all 0.4s;
            z-index: 999;
        }

        .scroll-top.visible {
            opacity: 1;
            visibility: visible;
        }

        .scroll-top:hover {
            transform: translateY(-10px);
        }

        /* Responsive */
        @media (max-width: 968px) {
            .menu-toggle {
                display: flex;
            }

            .nav-links {
                position: fixed;
                top: 0;
                left: -100%;
                width: 80%;
                height: 100vh;
                background: rgba(26, 26, 46, 0.98);
                flex-direction: column;
                padding: 8rem 3rem;
                transition: left 0.4s;
            }

            .nav-links.active {
                left: 0;
            }

            .hero-title {
                font-size: 3.5rem;
            }

            .about-container,
            .contact-container {
                grid-template-columns: 1fr;
            }

            .section-title {
                font-size: 3rem;
            }

            .menu-grid,
            .reviews-grid,
            .gallery-grid {
                grid-template-columns: 1fr;
            }
        }

        @media (max-width: 480px) {
            .hero-title {
                font-size: 2.5rem;
            }

            .section-title {
                font-size: 2.2rem;
            }
        }
    </style>
</head>
<body>
    <!-- Loading Screen -->
    <div class="loading-screen">
        <div class="loader"></div>
        <div class="loading-text">Afloka Restaurant</div>
    </div>

    <!-- Navigation -->
    <nav id="navbar">
        <div class="nav-container">
            <div class="logo">Afloka</div>
            <div class="menu-toggle" onclick="toggleMenu()">
                <span></span>
                <span></span>
                <span></span>
            </div>
            <ul class="nav-links" id="navLinks">
                <li><a href="#home" onclick="closeMenu()">Home</a></li>
                <li><a href="#about" onclick="closeMenu()">About</a></li>
                <li><a href="#menu" onclick="closeMenu()">Menu</a></li>
                <li><a href="#gallery" onclick="closeMenu()">Gallery</a></li>
                <li><a href="#reviews" onclick="closeMenu()">Reviews</a></li>
                <li><a href="#contact" onclick="closeMenu()">Contact</a></li>
                <li><button class="book-btn" onclick="scrollToContact()">Book Table</button></li>
            </ul>
        </div>
    </nav>

    <!-- Hero Section -->
    <section id="home" class="hero">
        <div class="hero-bg"></div>
        <div class="hero-content">
            <div class="hero-badge">⭐ 4.2 Rating • 2,045 Reviews</div>
            <h1 class="hero-title">Afloka Restaurant</h1>
            <p class="hero-subtitle">Premium Seafood & Mediterranean Cuisine in the Heart of Old Jaffa<br>Fresh Fish • 30+ Salads • Authentic Flavors</p>
            <div class="hero-buttons">
                <a href="tel:03-683-3339" class="btn btn-primary">
                    <i class="fas fa-phone-alt"></i> Call Now
                </a>
                <a href="#menu" class="btn btn-secondary">
                    <i class="fas fa-utensils"></i> View Menu
                </a>
            </div>
        </div>
    </section>

    <!-- Stats Section -->
    <section class="stats">
        <div class="stats-container">
            <div class="stat-item">
                <div class="stat-icon"><i class="fas fa-star"></i></div>
                <div class="stat-number">4.2</div>
                <div class="stat-label">Average Rating</div>
            </div>
            <div class="stat-item">
                <div class="stat-icon"><i class="fas fa-users"></i></div>
                <div class="stat-number">2,045</div>
                <div class="stat-label">Happy Customers</div>
            </div>
            <div class="stat-item">
                <div class="stat-icon"><i class="fas fa-clock"></i></div>
                <div class="stat-number">10+</div>
                <div class="stat-label">Years Experience</div>
            </div>
            <div class="stat-item">
                <div class="stat-icon"><i class="fas fa-award"></i></div>
                <div class="stat-number">30+</div>
                <div class="stat-label">Fresh Salads</div>
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section id="about" class="about">
        <div class="about-container">
            <div class="about-image">
                <img src="https://images.unsplash.com/photo-1544025162-d76694265947?w=800&h=650&fit=crop" alt="Afloka Restaurant" class="about-img">
            </div>
            <div class="about-content">
                <h2>Our Story</h2>
                <p>Afloka Restaurant is a premier culinary destination in the heart of Old Jaffa, specializing in the finest fresh fish and seafood. For over a decade, we have been offering an authentic Mediterranean cuisine experience that combines tradition with innovation.</p>
                <p>Every meal at our restaurant begins with an amazing variety of 20-30 fresh salads and appetizers, including our famous cauliflower falafel, smoked eggplant, and traditional Mediterranean salads prepared fresh daily with the finest ingredients.</p>
                <div class="about-features">
                    <div class="feature-item">
                        <i class="fas fa-fish feature-icon"></i>
                        <div>
                            <h4>Daily Fresh Fish</h4>
                            <p>Finest quality from the sea</p>
                        </div>
                    </div>
                    <div class="feature-item">
                        <i class="fas fa-leaf feature-icon"></i>
                        <div>
                            <h4>Fresh Ingredients</h4>
                            <p>Quality without compromise</p>
                        </div>
                    </div>
                    <div class="feature-item">
                        <i class="fas fa-heart feature-icon"></i>
                        <div>
                            <h4>Traditional Recipes</h4>
                            <p>Authentic Mediterranean taste</p>
                        </div>
                    </div>
                    <div class="feature-item">
                        <i class="fas fa-water feature-icon"></i>
                        <div>
                            <h4>Sea View</h4>
                            <p>Unique dining atmosphere</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

   <!-- Menu Section -->
<section id="menu" class="menu">
    <div class="section-header">
        <h2 class="section-title">Our Signature Dishes</h2>
        <p class="section-description">Fresh fish and authentic Mediterranean dishes prepared with passion and tradition</p>
    </div>
    <div class="menu-grid">
        <div class="menu-item">
            <span class="popular-badge">⭐ Most Popular</span>
            <h3>30+ Fresh Salads</h3>
            <p>An incredible variety of 20-30 fresh Israeli salads, hummus, tahini, smoked eggplant, our famous cauliflower falafel, and more delicious appetizers served before your main course.</p>
        </div>
        <div class="menu-item">
            <span class="popular-badge">⭐ Chef's Choice</span>
            <h3>Grilled Sea Bass</h3>
            <p>Fresh sea bass perfectly grilled over charcoal, seasoned with our special Mediterranean spice blend, and served with fresh lemon and our signature salads.</p>
        </div>
        <div class="menu-item">
            <span class="popular-badge">⭐ Signature Dish</span>
            <h3>Cauliflower Falafel</h3>
            <p>Our famous house specialty - crispy fried cauliflower with falafel coating, served with smoked eggplant, roasted tomatoes, and tahini sauce.</p>
        </div>
        <div class="menu-item">
            <h3>Calamari & Shrimp</h3>
            <p>Fresh calamari and jumbo shrimp sautéed in garlic butter with aromatic herbs, served with fresh lemon and spicy peppers.</p>
        </div>
        <div class="menu-item">
            <h3>Premium Steak</h3>
            <p>Prime cut beef grilled to perfection, served with Mediterranean chimichurri sauce, roasted vegetables, and our fresh salad selection.</p>
        </div>
        <div class="menu-item">
            <h3>Fresh Fish</h3>
            <p> Daily Fresh Catch
Hand-selected from local fishermen every morning. Our fish goes from the sea to your plate within hours, ensuring maximum freshness and unforgettable flavor. </p>
        </div>
        <div class="menu-item">
            <h3>Seafood Cocktail</h3>
            <p>Variety of fresh seafood including shrimp, calamari, mussels, and white fish in Mediterranean style.</p>
        </div>
        <div class="menu-item">
            <h3>Mixed Grill Platter</h3>
            <p>A combination of our finest grilled meats and seafood - perfect for sharing, served with all our fresh salads.</p>
        </div>
    </div>
</section>

    <!-- Gallery Section -->
    <section id="gallery" class="gallery">
        <div class="section-header">
            <h2 class="section-title">Culinary Moments</h2>
            <p class="section-description">Explore our restaurant ambiance and signature dishes</p>
        </div>
        <div class="gallery-grid">
            <div class="gallery-item">
                <img src="https://lh3.googleusercontent.com/gps-cs-s/APNQkAEgLTAMv2S_UNXcNJIMAMQN3xgoS_OFaN3EcFXFjtV1VkDWT3DmMEB13eWHNmqDpUtpmQXxeagEt2pS_xQiNIqbmo4wsF4zEi-2f8f_FJv6zJVy0FdbPi9FK8gbuPGPX-A2W4N4FA=s680-w680-h510-rw" alt="Grilled Fish" class="gallery-img">
                <div class="gallery-overlay">
                    <div class="gallery-text">
                        <h3>Fresh Grilled Fish</h3>
                        <p>Perfectly cooked to perfection</p>
                    </div>
                </div>
            </div>
            <div class="gallery-item">
                <img src="https://lh3.googleusercontent.com/gps-cs-s/APNQkAGJ3ysuNMEgLZKlZF4AFx2ZYfaNBs3euguFsQO8cQAaz2AGDijCST_-QnGulKE9MuHdmcFVIC3yHyfhYrrnY7DJNlSRZOiggdRGZ7AjuK6VlF2MfUugyNaqA02K-kZ9vpHVLwzn=s680-w680-h510-rw" alt="Fresh Salads" class="gallery-img">
                <div class="gallery-overlay">
                    <div class="gallery-text">
                        <h3>30+ Fresh Salads</h3>
                        <p>Amazing variety</p>
                    </div>
                </div>
            </div>
            <div class="gallery-item">
                <img src="https://lh3.googleusercontent.com/gps-cs-s/APNQkAE011hssk-KPdhTtTR4_R2Pd60-5suEVMkh9B8dAPLOkG-EXyb6kJeklRw-htYFhnMc7UA8dx2KYSKe2JABxz6LK7rw_mn7243XNOiaNjSeHpWR10SfSSw4xWLEdpGJdo6dJbe8=s680-w680-h510-rw" alt="" class="gallery-img">
                <div class="gallery-overlay">
                    <div class="gallery-text">
                        <h3>meat</h3>
                        <p>best quality</p>
                    </div>
                </div>
            </div>
            <div class="gallery-item">
                <img src="https://lh3.googleusercontent.com/gps-cs-s/APNQkAH5ddoGzs2wVIAw16EmI4Dgt0DjJHA60_3TllpQzoJYpbobjNQKldr4hh6fAqyxXOBwo0zYoV4Z05OOjv6gaqM2aOb600ebOr46jPm9xyzaBmWqlXjOI6HaKcARv3YTCsyE8-N07w=s680-w680-h510-rw" alt="Seafood" class="gallery-img">
                <div class="gallery-overlay">
                    <div class="gallery-text">
                        <h3>Fresh Seafood</h3>
                        <p>Premium quality</p>
                    </div>
                </div>
            </div>
            <div class="gallery-item">
                <img src="https://lh3.googleusercontent.com/gps-cs-s/APNQkAEavHOY4bCEq_tWX6hIDyHmeUDEwjPYES7AON0Qo1CXJSQ5lk8KLt8YbFtquuWVgEUbLG9v1C3BFZqQZE8ZcctHL5ZYiisGZwvnfOcn5M5DLRsGxo-Q5w5SyJv-W27zl1M4Kbnh=s680-w680-h510-rw" alt="Mediterranean Dishes" class="gallery-img">
                <div class="gallery-overlay">
                    <div class="gallery-text">
                        <h3>Deserts</h3>
                        <p>desert</p>
                    </div>
                </div>
            </div>
            <div class="gallery-item">
                <img src="https://lh3.googleusercontent.com/gps-cs-s/APNQkAGY9boKS1Qu4jCs9WXGW127_2ok8AHl4dtlFeSh2JMOauOsfLf1l_XD1GsZkf_PQPlUxXbxvwEAwGAWjCKvWakHQBIivz9xqDzqJnnVQTJkfyBeoorbscmQvZVNg0TCQUIXW8MALw=s680-w680-h510-rw" alt="Dining Experience" class="gallery-img">
                <div class="gallery-overlay">
                    <div class="gallery-text">
                        <h3>Dining Experience</h3>
                        <p>Unforgettable moments</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Reviews Section -->
    <section id="reviews" class="reviews">
        <div class="section-header">
            <h2 class="section-title">What Our Customers Say</h2>
            <p class="section-description">Thousands of satisfied customers sharing their experiences</p>
        </div>
        <div class="reviews-grid">
            <div class="review-card">
                <div class="review-stars">★★★★★</div>
                <p class="review-text">"Wonderful staff, and the food is really really good. The portions are quite large and filling too. I recommend that you ask for the garlic bread as a side. Amazing experience every time we visit!"</p>
                <div class="review-author">
                    <div class="author-avatar">E</div>
                    <div>
                        <h4>Eden Bashir</h4>
                        <p>3 months ago</p>
                    </div>
                </div>
            </div>
            <div class="review-card">
                <div class="review-stars">★★★★★</div>
                <p class="review-text">"The fish is so tasty!! They gave some 20-30 dishes of starters, which is amazing. You gonna love the food. A place you must visit when in Jaffa!"</p>
                <div class="review-author">
                    <div class="author-avatar">A</div>
                    <div>
                        <h4>Amy W</h4>
                        <p>3 years ago</p>
                    </div>
                </div>
            </div>
            <div class="review-card">
                <div class="review-stars">★★★★★</div>
                <p class="review-text">"The fish was the freshest. And the meze was incredible. Wonderful taste and soooo plentiful. The staff was very friendly and willing to please. Thank you!"</p>
                <div class="review-author">
                    <div class="author-avatar">D</div>
                    <div>
                        <h4>Dorothy Koerner</h4>
                        <p>6 months ago</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact" class="contact">
        <div class="contact-container">
            <div>
                <div class="section-header" style="text-align: left; margin-bottom: 3rem;">
                    <h2 class="section-title">Come Visit Us</h2>
                    <p class="section-description">Experience unforgettable Mediterranean dining</p>
                </div>
                <div class="contact-item">
                    <i class="fas fa-map-marker-alt contact-icon"></i>
                    <div class="contact-details">
                        <h3>Address</h3>
                        <p>69 Kedem Street<br>Tel Aviv-Jaffa, Israel</p>
                        <a href=https://maps.app.goo.gl/MipDxpmVPQ22tvF67></a>
                    </div>
                </div>
                <div class="contact-item">
                    <i class="fas fa-phone contact-icon"></i>
                    <div class="contact-details">
                        <h3>Phone</h3>
                        <a href="tel:03-683-3339">03-683-3339</a>
                        <p>Available during business hours</p>
                    </div>
                </div>
                <div class="contact-item">
                    <i class="fas fa-clock contact-icon"></i>
                    <div class="contact-details">
                        <h3>Opening Hours</h3>
                        <p>Sunday - Saturday<br>12:00 PM - 11:00 PM</p>
                    </div>
                </div>
            </div>
            <div class="contact-form">
                <h3 style="margin-bottom: 2rem; font-size: 2.2rem; color: var(--gold);">Reserve a Table</h3>
                <form id="reservationForm">
                    <div class="form-group">
                        <label><i class="fas fa-user"></i> Full Name</label>
                        <input type="text" required placeholder="John Doe">
                    </div>
                    <div class="form-group">
                        <label><i class="fas fa-phone"></i> Phone</label>
                        <input type="tel" required placeholder="+972-XX-XXX-XXXX">
                    </div>
                    <div class="form-group">
                        <label><i class="fas fa-calendar"></i> Date</label>
                        <input type="date" required>
                    </div>
                    <div class="form-group">
                        <label><i class="fas fa-clock"></i> Time</label>
                        <select required>
                            <option value="">Select time</option>
                            <option>12:00 PM</option>
                            <option>1:00 PM</option>
                            <option>2:00 PM</option>
                            <option>3:00 PM</option>
                            <option>4:00 PM</option>
                            <option>5:00 PM</option>
                            <option>6:00 PM</option>
                            <option>7:00 PM</option>
                            <option>8:00 PM</option>
                            <option>9:00 PM</option>
                            <option>10:00 PM</option>
                        </select>
                    </div>
                    <div class="form-group">
                        <label><i class="fas fa-users"></i> Number of Guests</label>
                        <select required>
                            <option value="">Select number</option>
                            <option>1-2 Guests</option>
                            <option>3-4 Guests</option>
                            <option>5-6 Guests</option>
                            <option>7-10 Guests</option>
                            <option>10+ Guests</option>
                        </select>
                    </div>
                    <div class="form-group">
                        <label><i class="fas fa-comment"></i> Special Requests</label>
                        <textarea placeholder="Allergies, dietary restrictions..." rows="3"></textarea>
                    </div>
                    <button type="submit" class="submit-btn">
                        <i class="fas fa-paper-plane"></i> Submit Reservation
                    </button>
                </form>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="footer-container">
            <div class="footer-section">
                <h3>Afloka Restaurant</h3>
                <p>A premium seafood restaurant in the heart of Old Jaffa, offering an authentic Mediterranean culinary experience with fresh fish and traditional cuisine since 2010.</p>
                <div class="social-links">
                    <a href=https://www.facebook.com/share/1CVjUBB6xK/?mibextid=wwXIfr target="_blank" class="social-link" title="Facebook">
                        <i class="fab fa-facebook-f"></i>
                    </a>
                    <a href=https://www.instagram.com/aflokajaffa?igsh=MTg0aXY5d2JrZmFiNQ== target="_blank" class="social-link" title="Instagram">
                        <i class="fab fa-instagram"></i>
                    </a>
                </div>
            </div>
            <div class="footer-section">
                <h3>Quick Links</h3>
                <a href="#home">Home</a>
                <a href="#about">About Us</a>
                <a href="#menu">Menu</a>
                <a href="#gallery">Gallery</a>
                <a href="#reviews">Reviews</a>
                <a href="#contact">Contact</a>
            </div>
            <div class="footer-section">
                <h3>Opening Hours</h3>
                <p>Sunday - Thursday<br>12:00 PM - 11:00 PM</p>
                <p>Friday - Saturday<br>12:00 PM - 12:00 AM</p>
                <p>Holidays: Special hours</p>
            </div>
            <div class="footer-section">
                <h3>Contact Info</h3>
                <p><i class="fas fa-phone"></i> <a href="tel:03-683-3339">03-683-3339</a></p>
                <p><i class="fas fa-envelope"></i> info@afloka.co.il</p>
                <p><i class="fas fa-map-marker-alt"></i> 69 Kedem St, Jaffa<br>Tel Aviv-Jaffa, Israel</p>
            </div>
        </div>
        <div class="footer-bottom">
            <p>&copy; 2024 Afloka Restaurant. All rights reserved.</p>
            <p>Designed with ❤️ for Afloka Restaurant</p>
        </div>
    </footer>

    <!-- Scroll to Top -->
    <button class="scroll-top" id="scrollTop">
        <i class="fas fa-arrow-up"></i>
    </button>

    <script>
        // Loading Screen
        window.addEventListener('load', () => {
            setTimeout(() => {
                document.querySelector('.loading-screen').classList.add('hidden');
            }, 1500);
        });

        // Navbar Scroll
        window.addEventListener('scroll', () => {
            const navbar = document.getElementById('navbar');
            if (window.scrollY > 100) {
                navbar.classList.add('scrolled');
            } else {
                navbar.classList.remove('scrolled');
            }

            // Scroll to top button
            const scrollTop = document.getElementById('scrollTop');
            if (window.scrollY > 500) {
                scrollTop.classList.add('visible');
            } else {
                scrollTop.classList.remove('visible');
            }
        });

        // Mobile Menu
        function toggleMenu() {
            document.getElementById('navLinks').classList.toggle('active');
        }

        function closeMenu() {
            document.getElementById('navLinks').classList.remove('active');
        }

        // Smooth Scroll
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({ behavior: 'smooth' });
                }
            });
        });

        function scrollToContact() {
            document.getElementById('contact').scrollIntoView({ behavior: 'smooth' });
            closeMenu();
        }

        // Scroll to Top
        document.getElementById('scrollTop').addEventListener('click', () => {
            window.scrollTo({ top: 0, behavior: 'smooth' });
        });

        // Form Submission
        document.getElementById('reservationForm').addEventListener('submit', (e) => {
            e.preventDefault();
            alert('✅ Thank you for your reservation!\n\nWe will get back to you shortly for confirmation.\n\nSee you soon at Afloka! 🐟');
            e.target.reset();
        });

        // Counter Animation
        const animateCounter = (element, target) => {
            let current = 0;
            const increment = target / 60;
            const timer = setInterval(() => {
                current += increment;
                if (current >= target) {
                    element.textContent = target % 1 === 0 ? target : target.toFixed(1);
                    clearInterval(timer);
                } else {
                    element.textContent = Math.floor(current);
                }
            }, 25);
        };

        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.querySelectorAll('.stat-number').forEach(num => {
                        animateCounter(num, parseFloat(num.textContent));
                    });
                    observer.unobserve(entry.target);
                }
            });
        });

        document.querySelectorAll('.stats').forEach(stat => observer.observe(stat));
    </script>
</body>
</html>
