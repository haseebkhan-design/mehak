<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>For Mehak Shahzadi</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: #f9f3f9;
            color: #333;
            line-height: 1.6;
            overflow-x: hidden;
        }

        /* Header & Navigation */
        header {
            position: fixed;
            top: 0;
            width: 100%;
            z-index: 1000;
            background-color: rgba(255, 255, 255, 0.95);
            box-shadow: 0 2px 15px rgba(0, 0, 0, 0.1);
            padding: 15px 0;
            transition: all 0.3s ease;
        }

        .container {
            width: 90%;
            max-width: 1200px;
            margin: 0 auto;
        }

        .header-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-size: 28px;
            font-weight: 700;
            color: #d63384;
            text-decoration: none;
            display: flex;
            align-items: center;
        }

        .logo i {
            margin-right: 10px;
            font-size: 32px;
        }

        .logo span {
            color: #6c757d;
        }

        nav ul {
            display: flex;
            list-style: none;
        }

        nav ul li {
            margin-left: 30px;
        }

        nav ul li a {
            text-decoration: none;
            color: #555;
            font-weight: 600;
            font-size: 18px;
            transition: color 0.3s ease;
            position: relative;
        }

        nav ul li a:hover {
            color: #d63384;
        }

        nav ul li a::after {
            content: '';
            position: absolute;
            width: 0;
            height: 2px;
            background: #d63384;
            left: 0;
            bottom: -5px;
            transition: width 0.3s ease;
        }

        nav ul li a:hover::after {
            width: 100%;
        }

        /* Hero Section */
        .hero {
            height: 100vh;
            display: flex;
            align-items: center;
            background: linear-gradient(rgba(255, 240, 245, 0.9), rgba(255, 240, 245, 0.8)), url('https://images.unsplash.com/photo-1518568814500-bf0f8d125f46?ixlib=rb-4.0.3&auto=format&fit=crop&w=1920&q=80');
            background-size: cover;
            background-position: center;
            text-align: center;
            padding-top: 80px;
        }

        .hero-content {
            max-width: 800px;
            margin: 0 auto;
            padding: 20px;
        }

        .hero h1 {
            font-size: 4.5rem;
            margin-bottom: 20px;
            color: #d63384;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.1);
            animation: fadeInDown 1.5s ease;
        }

        .hero h1 span {
            color: #6c757d;
            display: block;
            font-size: 3.5rem;
        }

        .hero p {
            font-size: 1.5rem;
            margin-bottom: 30px;
            color: #6c757d;
            animation: fadeInUp 1.5s ease 0.3s both;
        }

        .cta-button {
            display: inline-block;
            background-color: #d63384;
            color: white;
            padding: 15px 40px;
            border-radius: 50px;
            text-decoration: none;
            font-size: 1.3rem;
            font-weight: 600;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(214, 51, 132, 0.4);
            animation: fadeIn 2s ease 0.6s both;
        }

        .cta-button:hover {
            background-color: #c22575;
            transform: translateY(-5px);
            box-shadow: 0 6px 20px rgba(214, 51, 132, 0.6);
        }

        /* About Section */
        .section {
            padding: 100px 0;
        }

        .section-title {
            text-align: center;
            margin-bottom: 60px;
        }

        .section-title h2 {
            font-size: 2.8rem;
            color: #d63384;
            margin-bottom: 15px;
            position: relative;
            display: inline-block;
        }

        .section-title h2::after {
            content: '';
            position: absolute;
            width: 70px;
            height: 3px;
            background: #d63384;
            bottom: -10px;
            left: 50%;
            transform: translateX(-50%);
        }

        .section-title p {
            font-size: 1.2rem;
            color: #6c757d;
            max-width: 700px;
            margin: 0 auto;
        }

        .about-content {
            display: flex;
            align-items: center;
            flex-wrap: wrap;
            gap: 50px;
        }

        .about-text {
            flex: 1;
            min-width: 300px;
        }

        .about-text h3 {
            font-size: 2rem;
            color: #333;
            margin-bottom: 20px;
        }

        .about-text p {
            font-size: 1.2rem;
            color: #555;
            margin-bottom: 20px;
        }

        .about-image {
            flex: 1;
            min-width: 300px;
            text-align: center;
        }

        .profile-img {
            width: 350px;
            height: 350px;
            border-radius: 50%;
            object-fit: cover;
            border: 10px solid #f0d9e7;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
            animation: float 6s ease-in-out infinite;
        }

        /* Feelings Section */
        .feelings {
            background-color: #fdf2f8;
        }

        .feelings-content {
            display: flex;
            flex-wrap: wrap;
            gap: 30px;
            justify-content: center;
        }

        .feeling-card {
            background: white;
            border-radius: 15px;
            padding: 30px;
            width: 300px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.08);
            transition: transform 0.3s ease, box-shadow 0.3s ease;
            text-align: center;
        }

        .feeling-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 40px rgba(0, 0, 0, 0.15);
        }

        .feeling-card i {
            font-size: 3rem;
            color: #d63384;
            margin-bottom: 20px;
        }

        .feeling-card h3 {
            font-size: 1.8rem;
            margin-bottom: 15px;
            color: #333;
        }

        .feeling-card p {
            color: #666;
        }

        /* Message Section */
        .message-container {
            max-width: 800px;
            margin: 0 auto;
            background: white;
            border-radius: 20px;
            padding: 50px;
            box-shadow: 0 15px 40px rgba(0, 0, 0, 0.1);
            position: relative;
            overflow: hidden;
        }

        .message-container::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 5px;
            background: linear-gradient(to right, #d63384, #f8a5c2);
        }

        .message-text {
            font-size: 1.3rem;
            line-height: 1.8;
            color: #444;
            text-align: center;
            font-style: italic;
            margin-bottom: 30px;
        }

        .signature {
            text-align: right;
            font-size: 1.5rem;
            color: #d63384;
            font-weight: 700;
        }

        /* Gallery */
        .gallery {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            gap: 20px;
            margin-top: 40px;
        }

        .gallery-item {
            border-radius: 15px;
            overflow: hidden;
            height: 250px;
            position: relative;
            cursor: pointer;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
            transition: transform 0.3s ease;
        }

        .gallery-item:hover {
            transform: scale(1.05);
        }

        .gallery-item img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.5s ease;
        }

        .gallery-item:hover img {
            transform: scale(1.1);
        }

        /* Footer */
        footer {
            background-color: #333;
            color: white;
            padding: 60px 0 30px;
            text-align: center;
        }

        .footer-content {
            display: flex;
            flex-wrap: wrap;
            justify-content: space-between;
            margin-bottom: 40px;
        }

        .footer-section {
            flex: 1;
            min-width: 250px;
            margin-bottom: 30px;
        }

        .footer-section h3 {
            font-size: 1.5rem;
            margin-bottom: 20px;
            color: #f8a5c2;
        }

        .footer-section p, .footer-section a {
            color: #bbb;
            margin-bottom: 10px;
            display: block;
            text-decoration: none;
            transition: color 0.3s ease;
        }

        .footer-section a:hover {
            color: #f8a5c2;
        }

        .social-icons {
            display: flex;
            justify-content: center;
            gap: 15px;
            margin-top: 20px;
        }

        .social-icons a {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            width: 40px;
            height: 40px;
            background-color: #444;
            border-radius: 50%;
            color: white;
            font-size: 1.2rem;
            transition: all 0.3s ease;
        }

        .social-icons a:hover {
            background-color: #d63384;
            transform: translateY(-5px);
        }

        .copyright {
            padding-top: 30px;
            border-top: 1px solid #444;
            color: #bbb;
            font-size: 0.9rem;
        }

        /* Heart Animation */
        .heart-container {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: -1;
        }

        .heart {
            position: absolute;
            color: rgba(214, 51, 132, 0.3);
            font-size: 20px;
            animation: fall 10s linear infinite;
        }

        /* Animations */
        @keyframes fadeInDown {
            from {
                opacity: 0;
                transform: translateY(-50px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(50px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }

        @keyframes float {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-20px); }
        }

        @keyframes fall {
            to {
                transform: translateY(100vh);
            }
        }

        /* Responsive Design */
        @media (max-width: 992px) {
            .hero h1 {
                font-size: 3.5rem;
            }
            
            .hero h1 span {
                font-size: 2.8rem;
            }
            
            nav ul {
                display: none;
            }
            
            .mobile-menu-btn {
                display: block;
                font-size: 1.8rem;
                color: #d63384;
                cursor: pointer;
            }
        }

        @media (max-width: 768px) {
            .hero h1 {
                font-size: 2.8rem;
            }
            
            .hero h1 span {
                font-size: 2.2rem;
            }
            
            .hero p {
                font-size: 1.2rem;
            }
            
            .section {
                padding: 70px 0;
            }
            
            .message-container {
                padding: 30px;
            }
        }

        /* Interactive Elements */
        .secret-message {
            display: none;
            position: fixed;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            background: white;
            padding: 40px;
            border-radius: 20px;
            box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
            z-index: 2000;
            text-align: center;
            max-width: 500px;
            width: 90%;
        }

        .secret-message h2 {
            color: #d63384;
            margin-bottom: 20px;
        }

        .secret-message p {
            font-size: 1.2rem;
            margin-bottom: 30px;
        }

        .close-btn {
            background-color: #d63384;
            color: white;
            border: none;
            padding: 10px 30px;
            border-radius: 50px;
            font-size: 1rem;
            cursor: pointer;
            transition: background-color 0.3s ease;
        }

        .close-btn:hover {
            background-color: #c22575;
        }

        .overlay {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.7);
            z-index: 1500;
        }

        .show {
            display: block;
        }

        .heart-btn {
            position: fixed;
            bottom: 30px;
            right: 30px;
            width: 60px;
            height: 60px;
            background-color: #d63384;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 1.8rem;
            cursor: pointer;
            box-shadow: 0 5px 20px rgba(214, 51, 132, 0.5);
            transition: all 0.3s ease;
            z-index: 100;
        }

        .heart-btn:hover {
            transform: scale(1.1);
            box-shadow: 0 8px 25px rgba(214, 51, 132, 0.7);
        }
    </style>
</head>
<body>
    <!-- Floating Hearts Background -->
    <div class="heart-container" id="heartContainer"></div>

    <!-- Header -->
    <header>
        <div class="container">
            <div class="header-content">
                <a href="#" class="logo">
                    <i class="fas fa-heart"></i> For <span>Mehak</span>
                </a>
                <nav>
                    <ul>
                        <li><a href="#home">Home</a></li>
                        <li><a href="#about">About Mehak</a></li>
                        <li><a href="#feelings">My Feelings</a></li>
                        <li><a href="#message">Special Message</a></li>
                        <li><a href="#memories">Memories</a></li>
                    </ul>
                </nav>
                <div class="mobile-menu-btn" id="mobileMenuBtn">
                    <i class="fas fa-bars"></i>
                </div>
            </div>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="hero" id="home">
        <div class="container">
            <div class="hero-content">
                <h1>For The Most Beautiful Soul <span>Mehak Shahzadi</span></h1>
                <p>This website is created with love to express what words often fail to convey. Every line of code here represents a beat of my heart for you.</p>
                <a href="#message" class="cta-button">Read My Heart's Message</a>
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section class="section" id="about">
        <div class="container">
            <div class="section-title">
                <h2>About Mehak</h2>
                <p>To the one who makes every moment magical and every day brighter</p>
            </div>
            <div class="about-content">
                <div class="about-text">
                    <h3>The Light of My Life</h3>
                    <p>Mehak, your name means "fragrance" and indeed, you bring a beautiful fragrance to every life you touch. Your smile is like sunshine that brightens even the cloudiest days.</p>
                    <p>You are not just beautiful on the outside, but your heart is even more beautiful. Your kindness, intelligence, and grace inspire everyone around you.</p>
                    <p>This website is a small token of my feelings for you, a digital garden where my admiration for you blossoms in every line of code and every pixel.</p>
                </div>
                <div class="about-image">
                    <img src="https://images.unsplash.com/photo-1494790108755-2616b612b786?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80" alt="Mehak's Portrait" class="profile-img">
                </div>
            </div>
        </div>
    </section>

    <!-- Feelings Section -->
    <section class="section feelings" id="feelings">
        <div class="container">
            <div class="section-title">
                <h2>My Feelings For You</h2>
                <p>These are just a few of the countless emotions you inspire in me</p>
            </div>
            <div class="feelings-content">
                <div class="feeling-card">
                    <i class="fas fa-heart"></i>
                    <h3>Admiration</h3>
                    <p>I admire your strength, intelligence, and the way you carry yourself with such grace and confidence.</p>
                </div>
                <div class="feeling-card">
                    <i class="fas fa-star"></i>
                    <h3>Respect</h3>
                    <p>I respect your values, your dreams, and the person you are becoming every single day.</p>
                </div>
                <div class="feeling-card">
                    <i class="fas fa-laugh-beam"></i>
                    <h3>Happiness</h3>
                    <p>Your smile is contagious, and your laughter is the most beautiful melody I've ever heard.</p>
                </div>
                <div class="feeling-card">
                    <i class="fas fa-infinity"></i>
                    <h3>Love</h3>
                    <p>What I feel for you is beyond words - it's a connection that touches my soul in ways I never imagined.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Message Section -->
    <section class="section" id="message">
        <div class="container">
            <div class="section-title">
                <h2>My Heart's Message</h2>
                <p>A special message just for you, Mehak</p>
            </div>
            <div class="message-container">
                <div class="message-text">
                    <p>Dear Mehak,</p>
                    <p>From the moment I met you, something changed in my world. You brought colors to my monochrome days and gave meaning to my ordinary moments. Your presence is like a gentle breeze on a summer day - refreshing, comforting, and absolutely essential.</p>
                    <p>I know I'm not perfect, but I promise you this: I will always be honest with you, respect you, support your dreams, and cherish every moment we share. You deserve nothing less than the universe, and while I can't give you that, I can give you my whole heart.</p>
                    <p>This website is my digital love letter to you. Every animation, every color, every word is chosen with you in mind. I hope it makes you smile, even if just a little.</p>
                    <p>With all my love and admiration,</p>
                </div>
                <div class="signature">
                    <p>Someone who cares about you deeply</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Memories Section -->
    <section class="section" id="memories">
        <div class="container">
            <div class="section-title">
                <h2>Our Digital Memories</h2>
                <p>Moments I imagine we'd share together (and hope we will someday)</p>
            </div>
            <div class="gallery">
                <div class="gallery-item">
                    <img src="https://images.unsplash.com/photo-1518568814500-bf0f8d125f46?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="Sunset Walk">
                </div>
                <div class="gallery-item">
                    <img src="https://images.unsplash.com/photo-1529254479751-fbacb4c7a587?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="Coffee Together">
                </div>
                <div class="gallery-item">
                    <img src="https://images.unsplash.com/photo-1534528741775-53994a69daeb?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="Beautiful Portrait">
                </div>
                <div class="gallery-item">
                    <img src="https://images.unsplash.com/photo-1511795409834-ef04bbd61622?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="Starry Night">
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <div class="footer-content">
                <div class="footer-section">
                    <h3>For Mehak</h3>
                    <p>This website is dedicated to Mehak Shahzadi, a remarkable person who inspires beauty, kindness, and love wherever she goes.</p>
                    <div class="social-icons">
                        <a href="#"><i class="fab fa-facebook-f"></i></a>
                        <a href="#"><i class="fab fa-instagram"></i></a>
                        <a href="#"><i class="fab fa-twitter"></i></a>
                        <a href="#"><i class="fab fa-pinterest"></i></a>
                    </div>
                </div>
                <div class="footer-section">
                    <h3>Quick Links</h3>
                    <a href="#home">Home</a>
                    <a href="#about">About Mehak</a>
                    <a href="#feelings">My Feelings</a>
                    <a href="#message">Special Message</a>
                </div>
                <div class="footer-section">
                    <h3>Contact</h3>
                    <p>If you were touched by this website, share the love!</p>
                    <p>Made with <i class="fas fa-heart" style="color:#d63384;"></i> for Mehak</p>
                </div>
            </div>
            <div class="copyright">
                <p>&copy; 2023 For Mehak Shahzadi. All rights reserved. | Created with love and code</p>
            </div>
        </div>
    </footer>

    <!-- Secret Message Modal -->
    <div class="overlay" id="overlay"></div>
    <div class="secret-message" id="secretMessage">
        <h2>Just For You, Mehak</h2>
        <p>I know this might seem unexpected, but I needed to tell you how special you are. You're the kind of person who makes others want to be better. Every time I see you smile, my day gets brighter. I hope this website brings a smile to your face today.</p>
        <p>You deserve all the happiness in the world.</p>
        <button class="close-btn" id="closeBtn">Close</button>
    </div>

    <!-- Floating Heart Button -->
    <div class="heart-btn" id="heartBtn">
        <i class="fas fa-heart"></i>
    </div>

    <script>
        // Create floating hearts
        const heartContainer = document.getElementById('heartContainer');
        
        function createHeart() {
            const heart = document.createElement('div');
            heart.classList.add('heart');
            heart.innerHTML = '❤';
            heart.style.left = Math.random() * 100 + 'vw';
            heart.style.fontSize = (Math.random() * 20 + 10) + 'px';
            heart.style.opacity = Math.random() * 0.5 + 0.2;
            heart.style.animationDuration = (Math.random() * 10 + 10) + 's';
            
            heartContainer.appendChild(heart);
            
            // Remove heart after animation completes
            setTimeout(() => {
                heart.remove();
            }, 15000);
        }
        
        // Create initial hearts
        for (let i = 0; i < 20; i++) {
            setTimeout(() => createHeart(), i * 300);
        }
        
        // Continue creating hearts
        setInterval(createHeart, 800);
        
        // Smooth scrolling for navigation links
        document.querySelectorAll('nav a').forEach(anchor => {
            anchor.addEventListener('click', function(e) {
                e.preventDefault();
                
                const targetId = this.getAttribute('href');
                if(targetId === '#') return;
                
                const targetSection = document.querySelector(targetId);
                if(targetSection) {
                    window.scrollTo({
                        top: targetSection.offsetTop - 80,
                        behavior: 'smooth'
                    });
                }
            });
        });
        
        // Secret message functionality
        const heartBtn = document.getElementById('heartBtn');
        const secretMessage = document.getElementById('secretMessage');
        const overlay = document.getElementById('overlay');
        const closeBtn = document.getElementById('closeBtn');
        
        heartBtn.addEventListener('click', () => {
            secretMessage.classList.add('show');
            overlay.classList.add('show');
        });
        
        closeBtn.addEventListener('click', () => {
            secretMessage.classList.remove('show');
            overlay.classList.remove('show');
        });
        
        overlay.addEventListener('click', () => {
            secretMessage.classList.remove('show');
            overlay.classList.remove('show');
        });
        
        // Header scroll effect
        window.addEventListener('scroll', () => {
            const header = document.querySelector('header');
            if (window.scrollY > 100) {
                header.style.padding = '10px 0';
                header.style.boxShadow = '0 5px 20px rgba(0, 0, 0, 0.1)';
            } else {
                header.style.padding = '15px 0';
                header.style.boxShadow = '0 2px 15px rgba(0, 0, 0, 0.1)';
            }
        });
        
        // Gallery image click effect
        document.querySelectorAll('.gallery-item').forEach(item => {
            item.addEventListener('click', function() {
                this.style.transform = 'scale(1.2)';
                this.style.zIndex = '100';
                
                setTimeout(() => {
                    this.style.transform = 'scale(1.05)';
                    this.style.zIndex = '1';
                }, 500);
            });
        });
        
        // Mobile menu toggle
        const mobileMenuBtn = document.getElementById('mobileMenuBtn');
        const nav = document.querySelector('nav ul');
        
        mobileMenuBtn.addEventListener('click', () => {
            nav.style.display = nav.style.display === 'flex' ? 'none' : 'flex';
        });
        
        // Typewriter effect for hero text
        const heroText = document.querySelector('.hero h1');
        const originalText = heroText.innerHTML;
        
        // Reset text for animation
        heroText.innerHTML = '';
        
        let i = 0;
        function typeWriter() {
            if (i < originalText.length) {
                heroText.innerHTML += originalText.charAt(i);
                i++;
                setTimeout(typeWriter, 50);
            }
        }
        
        // Start typewriter effect after page loads
        window.addEventListener('load', () => {
            setTimeout(typeWriter, 1000);
        });
    </script>
</body>
</html>
