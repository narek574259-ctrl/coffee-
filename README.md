<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Brew & Bean - Premium Coffee Shop</title>
    <style>
        /* ===== RESET & BASE ===== */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Georgia', serif;
            line-height: 1.6;
            color: #3e2723;
            background: #faf6f1;
        }

        html {
            scroll-behavior: smooth;
        }

        /* ===== NAVIGATION ===== */
        nav {
            background: #3e2723;
            padding: 1rem 2rem;
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
            box-shadow: 0 2px 10px rgba(0,0,0,0.3);
        }

        .nav-container {
            max-width: 1200px;
            margin: 0 auto;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            color: #d7a86e;
            font-size: 1.8rem;
            font-weight: bold;
            letter-spacing: 2px;
        }

        .nav-links {
            display: flex;
            list-style: none;
            gap: 2rem;
        }

        .nav-links a {
            color: #faf6f1;
            text-decoration: none;
            font-size: 1rem;
            transition: color 0.3s;
        }

        .nav-links a:hover {
            color: #d7a86e;
        }

        .menu-toggle {
            display: none;
            background: none;
            border: none;
            color: #faf6f1;
            font-size: 1.5rem;
            cursor: pointer;
        }

        /* ===== HERO SECTION ===== */
        .hero {
            height: 100vh;
            background: linear-gradient(rgba(62, 39, 35, 0.7), rgba(62, 39, 35, 0.7)),
                        url('https://images.unsplash.com/photo-1509042239860-f550ce710b93?w=1600') center/cover;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            color: #faf6f1;
            padding: 0 2rem;
        }

        .hero-content h1 {
            font-size: 4rem;
            margin-bottom: 1rem;
            letter-spacing: 3px;
        }

        .hero-content p {
            font-size: 1.3rem;
            margin-bottom: 2rem;
            font-style: italic;
        }

        .btn {
            display: inline-block;
            padding: 0.9rem 2.5rem;
            background: #d7a86e;
            color: #3e2723;
            text-decoration: none;
            border-radius: 30px;
            font-weight: bold;
            transition: all 0.3s;
            border: none;
            cursor: pointer;
            font-size: 1rem;
        }

        .btn:hover {
            background: #faf6f1;
            transform: translateY(-3px);
            box-shadow: 0 5px 15px rgba(0,0,0,0.3);
        }

        /* ===== SECTIONS ===== */
        section {
            padding: 5rem 2rem;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
        }

        .section-title {
            text-align: center;
            font-size: 2.5rem;
            margin-bottom: 1rem;
            color: #3e2723;
        }

        .section-subtitle {
            text-align: center;
            color: #6d4c41;
            margin-bottom: 3rem;
            font-style: italic;
        }

        /* ===== ABOUT ===== */
        .about {
            background: #fff;
        }

        .about-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 3rem;
            align-items: center;
        }

        .about-image {
            height: 400px;
            background: url('https://images.unsplash.com/photo-1442512595331-e89e73853f31?w=800') center/cover;
            border-radius: 10px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.2);
        }

        .about-text h2 {
            font-size: 2.2rem;
            margin-bottom: 1rem;
            color: #3e2723;
        }

        .about-text p {
            margin-bottom: 1rem;
            color: #5d4037;
            font-size: 1.05rem;
        }

        /* ===== MENU ===== */
        .menu {
            background: #faf6f1;
        }

        .menu-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 2rem;
        }

        .menu-item {
            background: #fff;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
            transition: transform 0.3s, box-shadow 0.3s;
        }

        .menu-item:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 30px rgba(0,0,0,0.2);
        }

        .menu-item-image {
            height: 220px;
            background-size: cover;
            background-position: center;
        }

        .menu-item-content {
            padding: 1.5rem;
        }

        .menu-item h3 {
            color: #3e2723;
            margin-bottom: 0.5rem;
            font-size: 1.4rem;
        }

        .menu-item p {
            color: #6d4c41;
            margin-bottom: 1rem;
            font-size: 0.95rem;
        }

        .price {
            color: #d7a86e;
            font-size: 1.3rem;
            font-weight: bold;
        }

        /* ===== FEATURES ===== */
        .features {
            background: #3e2723;
            color: #faf6f1;
        }

        .features .section-title {
            color: #faf6f1;
        }

        .features-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
            margin-top: 2rem;
        }

        .feature {
            text-align: center;
            padding: 2rem;
        }

        .feature-icon {
            font-size: 3rem;
            margin-bottom: 1rem;
        }

        .feature h3 {
            color: #d7a86e;
            margin-bottom: 0.5rem;
            font-size: 1.3rem;
        }

        /* ===== CONTACT ===== */
        .contact {
            background: #fff;
        }

        .contact-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 3rem;
        }

        .contact-info h3 {
            color: #3e2723;
            margin-bottom: 1rem;
            font-size: 1.5rem;
        }

        .contact-info p {
            margin-bottom: 0.8rem;
            color: #5d4037;
        }

        .contact-form input,
        .contact-form textarea {
            width: 100%;
            padding: 0.8rem;
            margin-bottom: 1rem;
            border: 1px solid #d7a86e;
            border-radius: 5px;
            font-family: inherit;
            font-size: 1rem;
            background: #faf6f1;
        }

        .contact-form textarea {
            resize: vertical;
            min-height: 120px;
        }

        .contact-form input:focus,
        .contact-form textarea:focus {
            outline: none;
            border-color: #3e2723;
        }

        /* ===== FOOTER ===== */
        footer {
            background: #2c1a17;
            color: #faf6f1;
            text-align: center;
            padding: 2rem;
        }

        .social-links {
            margin-bottom: 1rem;
        }

        .social-links a {
            color: #d7a86e;
            margin: 0 0.5rem;
            text-decoration: none;
            font-size: 1.5rem;
            transition: color 0.3s;
        }

        .social-links a:hover {
            color: #faf6f1;
        }

        /* ===== RESPONSIVE ===== */
        @media (max-width: 768px) {
            .menu-toggle {
                display: block;
            }

            .nav-links {
                display: none;
                position: absolute;
                top: 100%;
                left: 0;
                right: 0;
                background: #3e2723;
                flex-direction: column;
                padding: 1rem;
                gap: 1rem;
            }

            .nav-links.active {
                display: flex;
            }

            .hero-content h1 {
                font-size: 2.5rem;
            }

            .hero-content p {
                font-size: 1rem;
            }

            .about-grid,
            .contact-grid {
                grid-template-columns: 1fr;
            }

            .section-title {
                font-size: 2rem;
            }
        }
    </style>
</head>
<body>

    <!-- NAVIGATION -->
    <nav>
        <div class="nav-container">
            <div class="logo">☕ Brew & Bean</div>
            <button class="menu-toggle" onclick="toggleMenu()">☰</button>
            <ul class="nav-links" id="navLinks">
                <li><a href="#home">Home</a></li>
                <li><a href="#about">About</a></li>
                <li><a href="#menu">Menu</a></li>
                <li><a href="#features">Why Us</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
        </div>
    </nav>

    <!-- HERO -->
    <section class="hero" id="home">
        <div class="hero-content">
            <h1>Brewed With Passion</h1>
            <p>Experience the finest handcrafted coffee in every cup</p>
            <a href="#menu" class="btn">Explore Our Menu</a>
        </div>
    </section>

    <!-- ABOUT -->
    <section class="about" id="about">
        <div class="container">
            <div class="about-grid">
                <div class="about-image"></div>
                <div class="about-text">
                    <h2>Our Story</h2>
                    <p>Since 2010, Brew & Bean has been crafting exceptional coffee experiences. We source our beans directly from sustainable farms across Colombia, Ethiopia, and Brazil.</p>
                    <p>Every cup tells a story — from the hands that picked the cherries to the barista who perfects your drink. We believe coffee is more than a beverage; it's a ritual, a moment of peace in a busy world.</p>
                    <p>Come visit us and taste the difference that passion makes.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- MENU -->
    <section class="menu" id="menu">
        <div class="container">
            <h2 class="section-title">Our Signature Menu</h2>
            <p class="section-subtitle">Handcrafted beverages for every mood</p>
            <div class="menu-grid">
                <div class="menu-item">
                    <div class="menu-item-image" style="background-image: url('https://images.unsplash.com/photo-1509042239860-f550ce710b93?w=500')"></div>
                    <div class="menu-item-content">
                        <h3>Classic Espresso</h3>
                        <p>Rich, bold, and perfectly extracted single or double shot.</p>
                        <span class="price">$3.50</span>
                    </div>
                </div>
                <div class="menu-item">
                    <div class="menu-item-image" style="background-image: url('https://images.unsplash.com/photo-1572442388796-11668a67e53d?w=500')"></div>
                    <div class="menu-item-content">
                        <h3>Caramel Latte</h3>
                        <p>Silky steamed milk with espresso and sweet caramel drizzle.</p>
                        <span class="price">$4.75</span>
                    </div>
                </div>
                <div class="menu-item">
                    <div class="menu-item-image" style="background-image: url('https://images.unsplash.com/photo-1461023058943-07fcbe16d735?w=500')"></div>
                    <div class="menu-item-content">
                        <h3>Cold Brew</h3>
                        <p>Slow-steeped for 20 hours for a smooth, refreshing finish.</p>
                        <span class="price">$4.25</span>
                    </div>
                </div>
                <div class="menu-item">
                    <div class="menu-item-image" style="background-image: url('https://images.unsplash.com/photo-1534778101976-62847782c213?w=500')"></div>
                    <div class="menu-item-content">
                        <h3>Cappuccino</h3>
                        <p>Equal parts espresso, steamed milk, and velvety foam.</p>
                        <span class="price">$4.00</span>
                    </div>
                </div>
                <div class="menu-item">
                    <div class="menu-item-image" style="background-image: url('https://images.unsplash.com/photo-1578314675229-291d3e4a3c92?w=500')"></div>
                    <div class="menu-item-content">
                        <h3>Mocha Delight</h3>
                        <p>Espresso blended with rich chocolate and steamed milk.</p>
                        <span class="price">$5.00</span>
                    </div>
                </div>
                <div class="menu-item">
                    <div class="menu-item-image" style="background-image: url('https://images.unsplash.com/photo-1497935586351-b67a49e012bf?w=500')"></div>
                    <div class="menu-item-content">
                        <h3>Vanilla Macchiato</h3>
                        <p>Espresso marked with vanilla foam and a hint of sweetness.</p>
                        <span class="price">$4.50</span>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- FEATURES -->
    <section class="features" id="features">
        <div class="container">
            <h2 class="section-title">Why Choose Us</h2>
            <div class="features-grid">
                <div class="feature">
                    <div class="feature-icon">🌱</div>
                    <h3>Ethically Sourced</h3>
                    <p>Direct trade beans from sustainable farms worldwide.</p>
                </div>
                <div class="feature">
                    <div class="feature-icon">👨‍🍳</div>
                    <h3>Expert Baristas</h3>
                    <p>Trained professionals crafting each drink with care.</p>
                </div>
                <div class="feature">
                    <div class="feature-icon">🏆</div>
                    <h3>Award Winning</h3>
                    <p>Recognized for excellence in coffee craftsmanship.</p>
                </div>
                <div class="feature">
                    <div class="feature-icon">💚</div>
                    <h3>Eco-Friendly</h3>
                    <p>Compostable cups and zero-waste commitment.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- CONTACT -->
    <section class="contact" id="contact">
        <div class="container">
            <h2 class="section-title">Visit Us</h2>
            <p class="section-subtitle">We'd love to hear from you</p>
            <div class="contact-grid">
                <div class="contact-info">
                    <h3>Get In Touch</h3>
                    <p>📍 123 Coffee Street, Brewtown, CA 90210</p>
                    <p>📞 (555) 123-4567</p>
                    <p>✉️ hello@brewandbean.com</p>
                    <p>🕐 Mon-Fri: 7am - 9pm</p>
                    <p>🕐 Sat-Sun: 8am - 10pm</p>
                </div>
                <form class="contact-form" onsubmit="handleSubmit(event)">
                    <input type="text" placeholder="Your Name" required>
                    <input type="email" placeholder="Your Email" required>
                    <textarea placeholder="Your Message" required></textarea>
                    <button type="submit" class="btn">Send Message</button>
                </form>
            </div>
        </div>
    </section>

    <!-- FOOTER -->
    <footer>
        <div class="social-links">
            <a href="#">📘</a>
            <a href="#">📷</a>
            <a href="#">🐦</a>
            <a href="#">📌</a>
        </div>
        <p>&copy; 2026 Brew & Bean Coffee Shop. All rights reserved.</p>
        <p>Made with ☕ and ❤️</p>
    </footer>

    <script>
        // Mobile menu toggle
        function toggleMenu() {
            document.getElementById('navLinks').classList.toggle('active');
        }

        // Close menu when link clicked (mobile)
        document.querySelectorAll('.nav-links a').forEach(link => {
            link.addEventListener('click', () => {
                document.getElementById('navLinks').classList.remove('active');
            });
        });

        // Form submission handler
        function handleSubmit(event) {
            event.preventDefault();
            alert('Thank you for your message! We will get back to you soon. ☕');
            event.target.reset();
        }

        // Navbar background on scroll
        window.addEventListener('scroll', () => {
            const nav = document.querySelector('nav');
            if (window.scrollY > 50) {
                nav.style.background = '#2c1a17';
            } else {
                nav.style.background = '#3e2723';
            }
        });
    </script>

</body>
</html>
