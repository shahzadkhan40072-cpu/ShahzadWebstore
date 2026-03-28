<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
    <title>Shahzad Webstore | Professional Web Development Services</title>
    <!-- Font Awesome CDN -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <!-- Google Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:opsz,wght@14..32,300;14..32,400;14..32,500;14..32,600;14..32,700;14..32,800&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Inter', sans-serif;
            background-color: #050508;
            color: #fff;
            scroll-behavior: smooth;
            line-height: 1.6;
            overflow-x: hidden;
        }

        /* Animated Gradient Background */
        .animated-bg {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: radial-gradient(circle at 20% 30%, rgba(79,70,229,0.12), rgba(0,0,0,0.96));
            z-index: -2;
        }

        .developer-bg-pattern {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-image: url('https://images.unsplash.com/photo-1555066931-4365d14bab8c?ixlib=rb-4.0.3&auto=format&fit=crop&w=2070&q=80');
            background-size: cover;
            background-position: center;
            opacity: 0.04;
            z-index: -1;
            pointer-events: none;
        }

        .container {
            max-width: 1300px;
            margin: 0 auto;
            padding: 0 30px;
        }

        /* Header */
        header {
            padding: 20px 0;
            border-bottom: 1px solid rgba(255,255,255,0.08);
            position: sticky;
            top: 0;
            background: rgba(5,5,8,0.9);
            backdrop-filter: blur(15px);
            z-index: 1000;
        }

        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
        }

        .logo h1 {
            font-size: 28px;
            font-weight: 800;
            background: linear-gradient(135deg, #fff, #a78bfa, #4f46e5);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            letter-spacing: -0.5px;
        }

        .logo p {
            font-size: 12px;
            color: #a0a0a0;
        }

        .nav-links {
            display: flex;
            gap: 35px;
            list-style: none;
        }

        .nav-links a {
            color: #e0e0e0;
            text-decoration: none;
            font-weight: 500;
            transition: 0.3s;
            font-size: 16px;
        }

        .nav-links a:hover {
            color: #a78bfa;
        }

        /* Buttons */
        .btn-primary {
            background: linear-gradient(95deg, #4f46e5, #7c3aed);
            color: white;
            padding: 12px 32px;
            border-radius: 40px;
            text-decoration: none;
            font-weight: 600;
            transition: all 0.3s;
            display: inline-block;
            border: none;
            cursor: pointer;
            box-shadow: 0 8px 20px rgba(79,70,229,0.3);
        }

        .btn-primary:hover {
            transform: translateY(-3px);
            box-shadow: 0 15px 35px rgba(79,70,229,0.5);
        }

        .btn-outline {
            border: 1.5px solid #4f46e5;
            background: transparent;
            padding: 10px 28px;
            border-radius: 40px;
            color: white;
            font-weight: 600;
            text-decoration: none;
            transition: 0.3s;
            display: inline-block;
        }

        .btn-outline:hover {
            background: #4f46e5;
            border-color: #4f46e5;
            transform: translateY(-2px);
        }

        /* Hero Section */
        .hero {
            padding: 100px 0 80px;
            text-align: center;
        }

        .hero h2 {
            font-size: 62px;
            font-weight: 800;
            line-height: 1.2;
            background: linear-gradient(to right, #ffffff, #c084fc, #a78bfa);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
        }

        .hero p {
            font-size: 18px;
            color: #b0b0b0;
            max-width: 700px;
            margin: 20px auto;
        }

        /* Packages */
        .packages {
            padding: 100px 0;
        }

        .section-title {
            text-align: center;
            font-size: 42px;
            font-weight: 700;
            margin-bottom: 60px;
        }

        .section-title span {
            background: linear-gradient(135deg, #a78bfa, #4f46e5);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
        }

        .package-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(330px, 1fr));
            gap: 40px;
        }

        .package-card {
            background: rgba(20,20,30,0.6);
            backdrop-filter: blur(10px);
            border-radius: 32px;
            padding: 40px 30px;
            border: 1px solid rgba(255,255,255,0.1);
            transition: all 0.4s;
        }

        .package-card:hover {
            transform: translateY(-15px);
            border-color: #4f46e5;
            box-shadow: 0 25px 45px rgba(79,70,229,0.2);
        }

        .package-card h3 {
            font-size: 30px;
            margin-bottom: 15px;
        }

        .price {
            font-size: 48px;
            font-weight: 800;
            color: #a78bfa;
            margin: 20px 0;
        }

        .price span {
            font-size: 18px;
            font-weight: 400;
            color: #aaa;
        }

        .features-list {
            list-style: none;
            margin: 25px 0;
        }

        .features-list li {
            margin: 12px 0;
            display: flex;
            align-items: center;
            gap: 10px;
            font-weight: 400;
        }

        .features-list i {
            color: #4f46e5;
        }

        /* Projects */
        .projects {
            padding: 100px 0;
            background: rgba(0,0,0,0.4);
        }

        .project-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
            gap: 35px;
        }

        .project-card {
            background: #0a0a12;
            border-radius: 28px;
            overflow: hidden;
            transition: 0.4s;
            border: 1px solid #1a1a24;
        }

        .project-card:hover {
            transform: translateY(-8px);
            border-color: #4f46e5;
        }

        .project-img {
            width: 100%;
            height: 240px;
            object-fit: cover;
        }

        .project-card h4 {
            font-size: 24px;
            margin: 20px 20px 10px;
            font-weight: 600;
        }

        .project-card p {
            margin: 0 20px 20px;
            color: #bbb;
            font-weight: 400;
        }

        /* Reviews Section - NORMAL FONTS */
        .reviews {
            padding: 100px 0;
        }

        .review-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
            gap: 35px;
        }

        .review-card {
            background: rgba(30,30,45,0.6);
            backdrop-filter: blur(8px);
            border-radius: 28px;
            padding: 35px;
            border-left: 4px solid #a78bfa;
            transition: 0.3s;
        }

        .review-card:hover {
            transform: translateX(8px);
            background: rgba(50,50,70,0.7);
        }

        .review-text {
            font-size: 16px;
            font-weight: 400;
            line-height: 1.6;
            margin-bottom: 20px;
            color: #e0e0e0;
            font-style: normal;
        }

        .client-name {
            font-weight: 600;
            color: #c084fc;
            font-size: 15px;
            letter-spacing: 0.3px;
            font-style: normal;
        }

        /* Support Section */
        .support-section {
            padding: 100px 0;
            background: linear-gradient(135deg, rgba(79,70,229,0.08), rgba(0,0,0,0.85));
            position: relative;
            overflow: hidden;
        }

        .support-section::before {
            content: '';
            position: absolute;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: radial-gradient(circle, rgba(79,70,229,0.15), transparent);
            animation: rotate 20s linear infinite;
            z-index: 0;
        }

        @keyframes rotate {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }

        .support-wrapper {
            position: relative;
            z-index: 2;
            max-width: 1200px;
            margin: 0 auto;
            background: rgba(10,10,20,0.9);
            backdrop-filter: blur(20px);
            border-radius: 60px;
            padding: 60px 50px;
            border: 2px solid rgba(79,70,229,0.4);
            box-shadow: 0 30px 60px rgba(0,0,0,0.5);
            transition: all 0.4s;
        }

        .support-wrapper:hover {
            border-color: #a78bfa;
            box-shadow: 0 40px 80px rgba(79,70,229,0.25);
        }

        .support-title {
            font-size: 48px;
            font-weight: 800;
            text-align: center;
            margin-bottom: 15px;
            background: linear-gradient(135deg, #fff, #c084fc);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
        }

        .support-sub {
            text-align: center;
            color: #ccc;
            font-size: 18px;
            margin-bottom: 50px;
            font-weight: 400;
        }

        .support-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 40px;
            margin-bottom: 50px;
        }

        .support-card {
            background: rgba(0,0,0,0.5);
            border-radius: 32px;
            padding: 35px 25px;
            text-align: center;
            transition: 0.4s;
            cursor: pointer;
            border: 1px solid rgba(79,70,229,0.3);
        }

        .support-card:hover {
            transform: scale(1.03);
            background: rgba(79,70,229,0.15);
            border-color: #a78bfa;
        }

        .support-card i {
            font-size: 54px;
            color: #a78bfa;
            margin-bottom: 20px;
        }

        .support-card h3 {
            font-size: 28px;
            margin-bottom: 15px;
            font-weight: 600;
        }

        .support-card p {
            color: #bbb;
            margin-bottom: 25px;
            font-weight: 400;
            line-height: 1.5;
        }

        .urgent-btn {
            background: linear-gradient(95deg, #dc2626, #ef4444);
            padding: 14px 32px;
            border-radius: 50px;
            font-weight: 600;
            border: none;
            color: white;
            cursor: pointer;
            transition: 0.3s;
            font-size: 16px;
        }

        .urgent-btn:hover {
            transform: scale(1.05);
            box-shadow: 0 0 25px rgba(220,38,38,0.5);
        }

        .support-cta {
            text-align: center;
            margin-top: 40px;
            padding-top: 30px;
            border-top: 1px solid rgba(255,255,255,0.1);
        }

        .support-cta .btn-primary {
            font-size: 18px;
            padding: 16px 40px;
            animation: pulse 2s infinite;
        }

        @keyframes pulse {
            0%, 100% { box-shadow: 0 0 0 0 rgba(79,70,229,0.7); }
            50% { box-shadow: 0 0 0 15px rgba(79,70,229,0); }
        }

        /* Support Section Reviews - NORMAL FONTS */
        .support-reviews {
            margin: 50px 0 30px;
        }

        .support-reviews h3 {
            text-align: center;
            font-size: 28px;
            margin-bottom: 30px;
            font-weight: 600;
        }

        .support-review-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
        }

        .support-review-card {
            background: rgba(20,20,35,0.7);
            border-radius: 24px;
            padding: 28px;
            border-left: 3px solid #a78bfa;
        }

        .support-review-text {
            font-size: 15px;
            font-weight: 400;
            line-height: 1.6;
            margin-bottom: 18px;
            color: #d0d0d0;
            font-style: normal;
        }

        .support-client-name {
            font-weight: 600;
            color: #c084fc;
            font-size: 14px;
            font-style: normal;
        }

        /* Contact Section */
        .contact {
            padding: 100px 0;
            text-align: center;
        }

        .contact-info {
            display: flex;
            justify-content: center;
            gap: 50px;
            flex-wrap: wrap;
            margin-top: 50px;
        }

        .contact-item {
            background: #0a0a12;
            padding: 25px 40px;
            border-radius: 80px;
            display: flex;
            align-items: center;
            gap: 18px;
            border: 1px solid #2d2d3a;
            transition: 0.3s;
        }

        .contact-item:hover {
            border-color: #4f46e5;
            transform: translateY(-5px);
        }

        .contact-item i {
            font-size: 36px;
            color: #a78bfa;
        }

        .contact-item a {
            color: white;
            text-decoration: none;
            font-size: 18px;
            font-weight: 500;
        }

        footer {
            text-align: center;
            padding: 40px;
            border-top: 1px solid rgba(255,255,255,0.05);
            color: #888;
            font-weight: 400;
        }

        @media (max-width: 800px) {
            .hero h2 {
                font-size: 38px;
            }
            .nav-links {
                gap: 20px;
                margin-top: 15px;
            }
            nav {
                flex-direction: column;
            }
            .support-title {
                font-size: 32px;
            }
            .support-wrapper {
                padding: 30px 20px;
            }
            .section-title {
                font-size: 32px;
            }
        }
    </style>
</head>
<body>
<div class="animated-bg"></div>
<div class="developer-bg-pattern"></div>

<header>
    <div class="container">
        <nav>
            <div class="logo">
                <h1>Shahzad Webstore</h1>
                <p>Premium Web Solutions</p>
            </div>
            <ul class="nav-links">
                <li><a href="#home">Home</a></li>
                <li><a href="#packages">Packages</a></li>
                <li><a href="#projects">Portfolio</a></li>
                <li><a href="#reviews">Reviews</a></li>
                <li><a href="#support">24/7 Support</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
        </nav>
    </div>
</header>

<main>
    <!-- Hero Section -->
    <section id="home">
        <div class="container hero">
            <h2>Build Your Dream Website<br>With Shahzad Webstore</h2>
            <p>Professional, modern & fully customizable websites — Choose a package that fits your business and get online with premium design.</p>
            <a href="#packages" class="btn-primary">View Packages →</a>
        </div>
    </section>

    <!-- Packages Section -->
    <section id="packages" class="packages">
        <div class="container">
            <h2 class="section-title">Choose Your <span>Website Package</span></h2>
            <div class="package-grid">
                <div class="package-card">
                    <h3>📄 Basic Website</h3>
                    <div class="price">$199 <span>/ one-time</span></div>
                    <ul class="features-list">
                        <li><i class="fas fa-check-circle"></i> 2-3 Pages • Simple Layout</li>
                        <li><i class="fas fa-check-circle"></i> Mobile Optimized</li>
                        <li><i class="fas fa-check-circle"></i> Contact Form Integration</li>
                        <li><i class="fas fa-check-circle"></i> 30 Days Support</li>
                    </ul>
                    <a href="#contact" class="btn-outline">Get This Package</a>
                </div>
                <div class="package-card">
                    <h3>⚡ Standard Website</h3>
                    <div class="price">$399 <span>/ one-time</span></div>
                    <ul class="features-list">
                        <li><i class="fas fa-check-circle"></i> 5-6 Sections • Modern Layout</li>
                        <li><i class="fas fa-check-circle"></i> Smooth Animations</li>
                        <li><i class="fas fa-check-circle"></i> SEO Ready Structure</li>
                        <li><i class="fas fa-check-circle"></i> 3 Months Priority Support</li>
                    </ul>
                    <a href="#contact" class="btn-outline">Get This Package</a>
                </div>
                <div class="package-card">
                    <h3>🚀 Advanced Website</h3>
                    <div class="price">$799 <span>/ one-time</span></div>
                    <ul class="features-list">
                        <li><i class="fas fa-check-circle"></i> 7-8+ Dynamic Sections</li>
                        <li><i class="fas fa-check-circle"></i> Fully Customizable & CMS</li>
                        <li><i class="fas fa-check-circle"></i> Advanced UI/UX Interactions</li>
                        <li><i class="fas fa-check-circle"></i> 12 Months Premium Support</li>
                    </ul>
                    <a href="#contact" class="btn-outline">Get This Package</a>
                </div>
            </div>
        </div>
    </section>

    <!-- Projects Section -->
    <section id="projects" class="projects">
        <div class="container">
            <h2 class="section-title">Our Latest <span>Creative Projects</span></h2>
            <div class="project-grid">
                <div class="project-card">
                    <img class="project-img" src="https://images.unsplash.com/photo-1581291518633-83b4ebd1d83e?ixlib=rb-4.0.3&auto=format&fit=crop&w=1170&q=80" alt="Ecommerce project">
                    <h4>FashionStore Ecommerce</h4>
                    <p>Modern online store with cart & payment integration — fully responsive.</p>
                </div>
                <div class="project-card">
                    <img class="project-img" src="https://images.unsplash.com/photo-1551288049-bebda4e38f71?ixlib=rb-4.0.3&auto=format&fit=crop&w=1170&q=80" alt="Dashboard project">
                    <h4>Analytics Dashboard</h4>
                    <p>Interactive dashboard for real-time business metrics & data visualization.</p>
                </div>
                <div class="project-card">
                    <img class="project-img" src="https://images.unsplash.com/photo-1486312338219-ce68d2c6f44d?ixlib=rb-4.0.3&auto=format&fit=crop&w=1172&q=80" alt="Portfolio project">
                    <h4>Creative Agency Portfolio</h4>
                    <p>Stunning portfolio with modern UI, animations and smooth scroll.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Reviews Section - NORMAL FONTS -->
    <section id="reviews" class="reviews">
        <div class="container">
            <h2 class="section-title">Client <span>Testimonials</span></h2>
            <div class="review-grid">
                <div class="review-card">
                    <p class="review-text">"Shahzad Webstore delivered my business website in just 5 days! The advanced package is totally worth it. My sales increased by 40%."</p>
                    <p class="client-name">— Ahmed Raza, CEO TechStart</p>
                </div>
                <div class="review-card">
                    <p class="review-text">"Absolutely stunning work! The design is premium and the team understood exactly what I needed. Highly recommended for anyone looking for a professional site."</p>
                    <p class="client-name">— Fatima Zafar, Brand Owner</p>
                </div>
                <div class="review-card">
                    <p class="review-text">"One of the best web developers I've worked with. Clean code, modern layout and excellent support. 10/10!"</p>
                    <p class="client-name">— Usman Chaudhry, Digital Marketer</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Support & Upgrades Section -->
    <section id="support" class="support-section">
        <div class="container">
            <div class="support-wrapper">
                <h2 class="support-title">⚡ Emergency Support & Upgrades ⚡</h2>
                <p class="support-sub">Website error? Need a powerful upgrade? You've come to the right place — and you won't leave without a solution!</p>
                
                <div class="support-grid">
                    <div class="support-card" id="errorCard">
                        <i class="fas fa-bug"></i>
                        <h3>Fix Website Errors</h3>
                        <p>Critical issue? Broken layout, bugs, or downtime? I'll fix it within hours with priority support.</p>
                        <button class="urgent-btn" onclick="showContactAlert('error')">Report Error Now</button>
                    </div>
                    <div class="support-card" id="upgradeCard">
                        <i class="fas fa-rocket"></i>
                        <h3>Website Upgrades</h3>
                        <p>Add new features, redesign sections, scale your site — get premium upgrades at affordable rates.</p>
                        <button class="urgent-btn" onclick="showContactAlert('upgrade')">Request Upgrade</button>
                    </div>
                    <div class="support-card" id="expertCard">
                        <i class="fas fa-headset"></i>
                        <h3>24/7 Expert Help</h3>
                        <p>Human support, not bots. Get instant consultation for any web-related query.</p>
                        <button class="urgent-btn" onclick="showContactAlert('expert')">Talk to Expert</button>
                    </div>
                </div>

                <!-- Additional 4 Reviews inside Support Section - NORMAL FONTS -->
                <div class="support-reviews">
                    <h3>❤️ What Our Clients Say About Support ❤️</h3>
                    <div class="support-review-grid">
                        <div class="support-review-card">
                            <p class="support-review-text">"My site crashed during a sale! Shahzad fixed it in 2 hours and even optimized performance. Life saver!"</p>
                            <p class="support-client-name">— Hamza Ali, E-commerce Owner</p>
                        </div>
                        <div class="support-review-card">
                            <p class="support-review-text">"Upgraded my old site to a modern design with animations. The support team is incredibly responsive and professional."</p>
                            <p class="support-client-name">— Mahnoor Riaz, Blogger</p>
                        </div>
                        <div class="support-review-card">
                            <p class="support-review-text">"I was stuck with a bug for weeks. Within 1 hour of contacting, my website was flawless. Incredible service."</p>
                            <p class="support-client-name">— Usman Chaudhry, Agency Owner</p>
                        </div>
                        <div class="support-review-card">
                            <p class="support-review-text">"The upgrade package transformed my business website into a conversion machine. Plus support team is always available."</p>
                            <p class="support-client-name">— Fariha Sheikh, Entrepreneur</p>
                        </div>
                    </div>
                </div>

                <div class="support-cta">
                    <p style="font-size: 18px; margin-bottom: 20px; font-weight: 500;">Still reading? Let's solve your website needs right now.</p>
                    <a href="#contact" class="btn-primary">Contact Me Directly</a>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact" class="contact">
        <div class="container">
            <h2 class="section-title">Let's Build <span>Your Website</span></h2>
            <p style="margin-bottom: 20px; font-size: 18px;">Contact me directly to start your project — I'm available 24/7</p>
            <div class="contact-info">
                <div class="contact-item">
                    <i class="fab fa-whatsapp"></i>
                    <a href="https://wa.me/923282289768?text=Hello%20Shahzad%2C%20I%20want%20to%20build%20my%20website" target="_blank">0328-2289768</a>
                </div>
                <div class="contact-item">
                    <i class="fas fa-envelope"></i>
                    <a href="mailto:shahzadkhan40072@gmail.com">shahzadkhan40072@gmail.com</a>
                </div>
            </div>
        </div>
    </section>
</main>

<footer>
    <p>© 2025 Shahzad Webstore — Crafting Digital Excellence. All rights reserved.</p>
</footer>

<script>
    // Smooth scrolling for all anchor links
    document.querySelectorAll('a[href^="#"]').forEach(anchor => {
        anchor.addEventListener('click', function(e) {
            e.preventDefault();
            const target = document.querySelector(this.getAttribute('href'));
            if(target) {
                target.scrollIntoView({ behavior: 'smooth', block: 'start' });
            }
        });
    });
    
    // Function to show contact alerts
    function showContactAlert(type) {
        let message = "";
        if(type === 'error') {
            message = "⚠️ Website Error? Don't worry! I'm here to fix it immediately. Click OK to message me on WhatsApp right now!";
        } else if(type === 'upgrade') {
            message = "🚀 Upgrade Your Website! Let's make it powerful. Click OK to contact me and get a free consultation!";
        } else {
            message = "💬 Expert Support Waiting! Click OK to chat with me now!";
        }
        
        alert(message);
        
        setTimeout(() => {
            let secondMsg = "One step away! I'm just a message away. Shall I open WhatsApp for you? Click OK to continue.";
            if(confirm(secondMsg)) {
                window.open('https://wa.me/923282289768?text=Hello%20Shahzad%2C%20I%20need%20assistance%20with%20my%20website!', '_blank');
            } else {
                alert("No problem! You can also email me at shahzadkhan40072@gmail.com. I'm waiting to help you!");
            }
        }, 100);
    }
    
    // Make support cards clickable
    document.querySelectorAll('.support-card').forEach(card => {
        card.addEventListener('click', (e) => {
            if(e.target.tagName !== 'BUTTON') {
                const btn = card.querySelector('button');
                if(btn) btn.click();
            }
        });
    });
</script>
</body>
</html>
