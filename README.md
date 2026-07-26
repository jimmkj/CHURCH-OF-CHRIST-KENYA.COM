<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Church of Christ Ministry – Kenya</title>
    <link href="https://fonts.googleapis.com/css2?family=Inter:ital,wght@0,400;0,500;0,600;0,700;0,800;1,400&display=swap" rel="stylesheet" />
    <style>
        /* ===== RESET & BASE ===== */
        *,
        *::before,
        *::after {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
            background: #fcfaf7;
            color: #1e1e2a;
            line-height: 1.6;
        }

        a {
            text-decoration: none;
            color: inherit;
        }

        img {
            max-width: 100%;
            display: block;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 24px;
        }

        /* ===== UTILITY ===== */
        .section-tag {
            display: inline-block;
            font-size: 0.75rem;
            font-weight: 700;
            letter-spacing: 2px;
            text-transform: uppercase;
            color: #b8860b;
            background: rgba(184, 134, 11, 0.10);
            padding: 6px 18px;
            border-radius: 50px;
            margin-bottom: 14px;
        }

        .section-title {
            font-size: clamp(2rem, 4vw, 3rem);
            font-weight: 800;
            line-height: 1.15;
            letter-spacing: -0.02em;
            color: #1e1e2a;
        }

        .section-title span {
            color: #b8860b;
        }

        .section-sub {
            font-size: 1.1rem;
            color: #5a5a6e;
            max-width: 640px;
            margin-top: 12px;
        }

        .btn {
            display: inline-flex;
            align-items: center;
            gap: 10px;
            font-weight: 600;
            font-size: 1rem;
            padding: 16px 36px;
            border-radius: 60px;
            border: none;
            cursor: pointer;
            transition: all 0.25s ease;
            font-family: inherit;
        }

        .btn-primary {
            background: #b8860b;
            color: #fff;
            box-shadow: 0 8px 24px rgba(184, 134, 11, 0.30);
        }
        .btn-primary:hover {
            background: #a07609;
            transform: translateY(-2px);
            box-shadow: 0 12px 32px rgba(184, 134, 11, 0.40);
        }

        .btn-outline {
            background: transparent;
            color: #1e1e2a;
            border: 2px solid #1e1e2a;
        }
        .btn-outline:hover {
            background: #1e1e2a;
            color: #fff;
        }

        .btn-white {
            background: #fff;
            color: #b8860b;
            box-shadow: 0 8px 24px rgba(0, 0, 0, 0.08);
        }
        .btn-white:hover {
            background: #f5f5f5;
            transform: translateY(-2px);
        }

        /* ===== HEADER / NAV ===== */
        .header {
            background: #fff;
            padding: 18px 0;
            border-bottom: 1px solid #eee;
            position: sticky;
            top: 0;
            z-index: 100;
        }

        .header .container {
            display: flex;
            align-items: center;
            justify-content: space-between;
            flex-wrap: wrap;
            gap: 12px;
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .logo-icon {
            width: 44px;
            height: 44px;
            background: #b8860b;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #fff;
            font-weight: 800;
            font-size: 1.2rem;
        }

        .logo-text {
            font-weight: 800;
            font-size: 1.2rem;
            letter-spacing: -0.02em;
            color: #1e1e2a;
        }
        .logo-text small {
            font-weight: 400;
            font-size: 0.7rem;
            color: #b8860b;
            display: block;
            letter-spacing: 1px;
            text-transform: uppercase;
        }

        .nav-links {
            display: flex;
            align-items: center;
            gap: 28px;
            flex-wrap: wrap;
        }

        .nav-links a {
            font-weight: 500;
            font-size: 0.95rem;
            color: #3a3a4e;
            transition: color 0.2s;
        }
        .nav-links a:hover {
            color: #b8860b;
        }

        .nav-cta {
            background: #b8860b;
            color: #fff !important;
            padding: 10px 24px;
            border-radius: 60px;
            font-weight: 600;
        }
        .nav-cta:hover {
            background: #a07609;
            color: #fff !important;
        }

        /* ===== HERO ===== */
        .hero {
            padding: 80px 0 70px;
            background: linear-gradient(145deg, #fcfaf7 0%, #f3efe8 100%);
            position: relative;
            overflow: hidden;
        }

        .hero::before {
            content: '';
            position: absolute;
            top: -30%;
            right: -10%;
            width: 600px;
            height: 600px;
            background: radial-gradient(circle, rgba(184, 134, 11, 0.06) 0%, transparent 70%);
            border-radius: 50%;
            pointer-events: none;
        }

        .hero .container {
            position: relative;
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 50px;
            align-items: center;
        }

        .hero-content h1 {
            font-size: clamp(2.6rem, 5.5vw, 4rem);
            font-weight: 800;
            line-height: 1.08;
            letter-spacing: -0.03em;
            color: #1e1e2a;
        }

        .hero-content h1 span {
            color: #b8860b;
        }

        .hero-content p {
            font-size: 1.2rem;
            color: #4a4a5e;
            margin: 20px 0 32px;
            max-width: 520px;
        }

        .hero-actions {
            display: flex;
            flex-wrap: wrap;
            gap: 16px;
        }

        .hero-stats {
            display: flex;
            gap: 40px;
            margin-top: 40px;
            padding-top: 32px;
            border-top: 1px solid rgba(0, 0, 0, 0.06);
        }

        .hero-stats .stat h3 {
            font-size: 2rem;
            font-weight: 800;
            color: #b8860b;
        }
        .hero-stats .stat p {
            font-size: 0.85rem;
            color: #5a5a6e;
            margin: 0;
            font-weight: 500;
        }

        .hero-image {
            display: flex;
            justify-content: center;
            align-items: center;
        }

        .hero-image .image-wrapper {
            background: #fff;
            border-radius: 32px;
            padding: 20px;
            box-shadow: 0 20px 60px rgba(0, 0, 0, 0.06);
            border: 1px solid rgba(0, 0, 0, 0.03);
            position: relative;
        }

        .hero-image .image-wrapper img {
            border-radius: 20px;
            width: 100%;
            height: auto;
            aspect-ratio: 4/3;
            object-fit: cover;
            background: #e8e0d6;
        }

        .hero-image .badge-float {
            position: absolute;
            bottom: -12px;
            right: -12px;
            background: #b8860b;
            color: #fff;
            padding: 12px 24px;
            border-radius: 60px;
            font-weight: 700;
            font-size: 0.85rem;
            box-shadow: 0 8px 24px rgba(184, 134, 11, 0.30);
        }

        /* ===== MISSION ===== */
        .mission {
            padding: 80px 0;
            background: #fff;
        }

        .mission .container {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 60px;
            align-items: center;
        }

        .mission-text .section-title {
            margin-bottom: 16px;
        }

        .mission-text p {
            color: #4a4a5e;
            font-size: 1.05rem;
            margin-bottom: 16px;
        }

        .mission-text ul {
            list-style: none;
            margin-top: 20px;
        }

        .mission-text ul li {
            display: flex;
            align-items: center;
            gap: 14px;
            padding: 10px 0;
            font-weight: 500;
            color: #1e1e2a;
            border-bottom: 1px solid #f0f0f0;
        }

        .mission-text ul li:last-child {
            border-bottom: none;
        }

        .mission-text ul li .icon {
            width: 32px;
            height: 32px;
            background: rgba(184, 134, 11, 0.12);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #b8860b;
            font-weight: 700;
            flex-shrink: 0;
        }

        .mission-image {
            background: #f3efe8;
            border-radius: 32px;
            overflow: hidden;
            padding: 0;
        }

        .mission-image img {
            width: 100%;
            height: 100%;
            aspect-ratio: 4/3;
            object-fit: cover;
        }

        /* ===== IMPACT NUMBERS ===== */
        .impact {
            padding: 70px 0;
            background: #1e1e2a;
            color: #fff;
        }

        .impact .container {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 32px;
            text-align: center;
        }

        .impact-item h3 {
            font-size: 2.8rem;
            font-weight: 800;
            color: #b8860b;
            line-height: 1;
        }

        .impact-item p {
            font-size: 1rem;
            color: #b0b0c0;
            margin-top: 8px;
            font-weight: 500;
        }

        /* ===== STORY / TESTIMONIAL ===== */
        .story {
            padding: 80px 0;
            background: #fcfaf7;
        }

        .story .container {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 50px;
            align-items: center;
        }

        .story-content .section-title {
            margin-bottom: 16px;
        }

        .story-content p {
            color: #4a4a5e;
            font-size: 1.05rem;
            margin-bottom: 16px;
        }

        .story-content blockquote {
            background: #fff;
            padding: 28px 32px;
            border-radius: 20px;
            border-left: 6px solid #b8860b;
            margin-top: 24px;
            box-shadow: 0 4px 16px rgba(0, 0, 0, 0.04);
        }

        .story-content blockquote p {
            font-style: italic;
            font-size: 1.1rem;
            color: #1e1e2a;
            margin-bottom: 8px;
        }

        .story-content blockquote cite {
            font-weight: 600;
            font-style: normal;
            color: #b8860b;
            font-size: 0.95rem;
        }

        .story-image img {
            border-radius: 32px;
            width: 100%;
            aspect-ratio: 4/3;
            object-fit: cover;
            box-shadow: 0 20px 60px rgba(0, 0, 0, 0.06);
        }

        /* ===== DONATE SECTION ===== */
        .donate {
            padding: 80px 0;
            background: #fff;
        }

        .donate .container {
            max-width: 900px;
            text-align: center;
        }

        .donate .section-title {
            margin-bottom: 12px;
        }

        .donate .section-sub {
            margin: 12px auto 40px;
        }

        .donate-card {
            background: #fcfaf7;
            border-radius: 32px;
            padding: 48px 40px;
            border: 1px solid #eee;
            text-align: left;
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 40px;
        }

        .donate-card .left h3 {
            font-size: 1.4rem;
            font-weight: 700;
            margin-bottom: 12px;
            color: #1e1e2a;
        }

        .donate-card .left p {
            color: #4a4a5e;
            font-size: 0.98rem;
            margin-bottom: 16px;
        }

        .donate-card .left .highlight-box {
            background: #fff;
            border-radius: 16px;
            padding: 20px 24px;
            border: 1px solid #e8e0d6;
            margin-top: 16px;
        }

        .donate-card .left .highlight-box strong {
            display: block;
            font-size: 0.85rem;
            text-transform: uppercase;
            letter-spacing: 1px;
            color: #b8860b;
            margin-bottom: 4px;
        }

        .donate-card .left .highlight-box .detail {
            font-size: 1.1rem;
            font-weight: 600;
            color: #1e1e2a;
        }

        .donate-card .left .highlight-box .detail small {
            font-weight: 400;
            font-size: 0.9rem;
            color: #5a5a6e;
        }

        .donate-card .right {
            display: flex;
            flex-direction: column;
            justify-content: center;
        }

        .donate-card .right .steps {
            list-style: none;
            counter-reset: step;
        }

        .donate-card .right .steps li {
            counter-increment: step;
            display: flex;
            align-items: flex-start;
            gap: 16px;
            padding: 14px 0;
            border-bottom: 1px solid #eee;
            font-weight: 500;
            color: #1e1e2a;
        }

        .donate-card .right .steps li:last-child {
            border-bottom: none;
        }

        .donate-card .right .steps li::before {
            content: counter(step);
            background: #b8860b;
            color: #fff;
            width: 32px;
            height: 32px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 700;
            font-size: 0.9rem;
            flex-shrink: 0;
        }

        .donate-card .right .steps li .step-detail {
            font-weight: 400;
            color: #4a4a5e;
            font-size: 0.95rem;
            display: block;
        }

        .donate-card .right .steps li .step-detail strong {
            color: #1e1e2a;
        }

        .donate-card .right .apple-badge {
            display: inline-flex;
            align-items: center;
            gap: 12px;
            background: #1e1e2a;
            color: #fff;
            padding: 12px 28px;
            border-radius: 60px;
            margin-top: 20px;
            font-weight: 600;
            font-size: 0.95rem;
            transition: background 0.2s;
            align-self: flex-start;
            border: none;
            cursor: pointer;
        }

        .donate-card .right .apple-badge:hover {
            background: #000;
        }

        .donate-card .right .apple-badge svg {
            width: 22px;
            height: 22px;
            fill: currentColor;
        }

        .donate-card .right .note {
            font-size: 0.85rem;
            color: #888;
            margin-top: 12px;
        }

        /* ===== PASTOR SECTION ===== */
        .pastor {
            padding: 60px 0;
            background: #f3efe8;
        }

        .pastor .container {
            display: flex;
            align-items: center;
            gap: 50px;
            max-width: 900px;
        }

        .pastor-image {
            flex-shrink: 0;
            width: 140px;
            height: 140px;
            border-radius: 50%;
            background: #b8860b;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #fff;
            font-size: 3.5rem;
            font-weight: 800;
            box-shadow: 0 8px 32px rgba(184, 134, 11, 0.20);
        }

        .pastor-text h3 {
            font-size: 1.6rem;
            font-weight: 700;
            color: #1e1e2a;
        }

        .pastor-text p {
            color: #4a4a5e;
            font-size: 1.05rem;
            margin-top: 6px;
        }

        .pastor-text .signature {
            margin-top: 12px;
            font-weight: 600;
            color: #b8860b;
            font-size: 1rem;
        }

        /* ===== FOOTER ===== */
        .footer {
            background: #1e1e2a;
            color: #b0b0c0;
            padding: 48px 0 32px;
        }

        .footer .container {
            display: flex;
            flex-direction: column;
            align-items: center;
            text-align: center;
            gap: 16px;
        }

        .footer .logo-text {
            color: #fff;
        }
        .footer .logo-text small {
            color: #b8860b;
        }

        .footer p {
            font-size: 0.9rem;
            max-width: 500px;
        }

        .footer .divider {
            width: 60px;
            height: 2px;
            background: #b8860b;
            margin: 8px 0;
        }

        .footer .copy {
            font-size: 0.8rem;
            color: #6a6a7e;
            margin-top: 8px;
        }

        /* ===== RESPONSIVE ===== */
        @media (max-width: 1024px) {
            .hero .container {
                grid-template-columns: 1fr;
                gap: 40px;
            }
            .hero-image {
                order: -1;
            }
            .hero-image .image-wrapper {
                max-width: 500px;
                margin: 0 auto;
            }
            .mission .container {
                grid-template-columns: 1fr;
                gap: 40px;
            }
            .story .container {
                grid-template-columns: 1fr;
                gap: 40px;
            }
            .donate-card {
                grid-template-columns: 1fr;
                gap: 32px;
            }
            .impact .container {
                grid-template-columns: repeat(2, 1fr);
                gap: 28px;
            }
            .pastor .container {
                flex-direction: column;
                text-align: center;
                gap: 24px;
            }
        }

        @media (max-width: 640px) {
            .header .container {
                flex-direction: column;
                align-items: stretch;
                gap: 12px;
            }
            .nav-links {
                justify-content: center;
                gap: 16px;
            }
            .hero {
                padding: 48px 0 40px;
            }
            .hero-stats {
                gap: 24px;
                flex-wrap: wrap;
            }
            .hero-stats .stat h3 {
                font-size: 1.6rem;
            }
            .impact .container {
                grid-template-columns: 1fr 1fr;
                gap: 20px;
            }
            .impact-item h3 {
                font-size: 2.2rem;
            }
            .donate-card {
                padding: 28px 20px;
            }
            .donate-card .right .apple-badge {
                width: 100%;
                justify-content: center;
            }
            .pastor-image {
                width: 100px;
                height: 100px;
                font-size: 2.5rem;
            }
        }
    </style>
</head>
<body>

    <!-- ===== HEADER ===== -->
    <header class="header" id="top">
        <div class="container">
            <div class="logo">
                <div class="logo-icon">✝</div>
                <div class="logo-text">
                    Church of Christ<br><small>Ministry · Kenya</small>
                </div>
            </div>
            <nav class="nav-links">
                <a href="#mission">Our Mission</a>
                <a href="#story">Stories</a>
                <a href="#donate" class="nav-cta">Donate Now</a>
            </nav>
        </div>
    </header>

    <!-- ===== HERO ===== -->
    <section class="hero" id="home">
        <div class="container">
            <div class="hero-content">
                <span class="section-tag">✝ Faith in Action</span>
                <h1>Rescuing <span>500+</span> Homeless<br />Kids in Kenya</h1>
                <p>
                    Every child deserves a home, a meal, and an education.
                    We are a Church of Christ ministry reaching the most vulnerable
                    children across Kenya — and we need your help.
                </p>
                <div class="hero-actions">
                    <a href="#donate" class="btn btn-primary">✝ Donate Now</a>
                    <a href="#mission" class="btn btn-outline">Learn More</a>
                </div>
                <div class="hero-stats">
                    <div class="stat">
                        <h3>500+</h3>
                        <p>Children Served</p>
                    </div>
                    <div class="stat">
                        <h3>12</h3>
                        <p>Communities</p>
                    </div>
                    <div class="stat">
                        <h3>Since 2018</h3>
                        <p>Years of Ministry</p>
                    </div>
                </div>
            </div>
            <div class="hero-image">
                <div class="image-wrapper">
                    <!-- decorative image – children / classroom -->
                    <img
                    src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='600' height='450' viewBox='0 0 600 450'%3E%3Crect width='600' height='450' fill='%23d9cdbc'/%3E%3Ccircle cx='120' cy='160' r='50' fill='%23b8860b' opacity='0.3'/%3E%3Ccircle cx='260' cy='140' r='44' fill='%23b8860b' opacity='0.25'/%3E%3Ccircle cx='400' cy='170' r='48' fill='%23b8860b' opacity='0.2'/%3E%3Ccircle cx='500' cy='280' r='70' fill='%23b8860b' opacity='0.15'/%3E%3Crect x='80' y='300' width='440' height='80' rx='12' fill='%23b8860b' opacity='0.12'/%3E%3Ctext x='300' y='240' font-family='Inter, sans-serif' font-size='32' fill='%23b8860b' text-anchor='middle' font-weight='700' opacity='0.5'%3E✝%3C/text%3E%3C/svg%3E"
                    alt="Children in Kenya – Church of Christ Ministry"
                    />
                    <div class="badge-float">✝ 500+ Kids Reached</div>
                </div>
            </div>
        </div>
    </section>

    <!-- ===== MISSION ===== -->
    <section class="mission" id="mission">
        <div class="container">
            <div class="mission-text">
                <span class="section-tag">Our Calling</span>
                <h2 class="section-title">Feeding, Sheltering &amp;<br /><span>Educating</span> the Forgotten</h2>
                <p>
                    We are a Church of Christ ministry based in Kenya, serving
                    orphaned and homeless children across the country. Our mission
                    is simple: to provide every child with <strong>three meals a day</strong>,
                    a <strong>safe place to sleep</strong>, and access to <strong>quality education</strong>.
                </p>
                <p>
                    With your support, we can expand our reach and give hope to
                    hundreds more children who have nowhere else to turn.
                </p>
                <ul>
                    <li><span class="icon">🍲</span> Daily nutritious meals for 500+ children</li>
                    <li><span class="icon">🏠</span> Safe shelter and care facilities</li>
                    <li><span class="icon">📚</span> School fees, uniforms &amp; supplies</li>
                    <li><span class="icon">❤️</span> Spiritual nurture &amp; discipleship</li>
                </ul>
            </div>
            <div class="mission-image">
                <img
                src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='600' height='450' viewBox='0 0 600 450'%3E%3Crect width='600' height='450' fill='%23d9cdbc'/%3E%3Crect x='60' y='80' width='480' height='160' rx='20' fill='%23b8860b' opacity='0.15'/%3E%3Ccircle cx='160' cy='160' r='35' fill='%23b8860b' opacity='0.25'/%3E%3Ccircle cx='280' cy='140' r='30' fill='%23b8860b' opacity='0.2'/%3E%3Ccircle cx='400' cy='170' r='32' fill='%23b8860b' opacity='0.25'/%3E%3Ccircle cx='500' cy='150' r='28' fill='%23b8860b' opacity='0.2'/%3E%3Crect x='80' y='280' width='440' height='100' rx='16' fill='%23b8860b' opacity='0.1'/%3E%3Ctext x='300' y='360' font-family='Inter, sans-serif' font-size='28' fill='%23b8860b' text-anchor='middle' font-weight='700' opacity='0.4'%3E✝ CHURCH OF CHRIST%3C/text%3E%3C/svg%3E"
                alt="Children learning in Kenya"
                />
            </div>
        </div>
    </section>

    <!-- ===== IMPACT NUMBERS ===== -->
    <section class="impact">
        <div class="container">
            <div class="impact-item">
                <h3>500+</h3>
                <p>Children Supported</p>
            </div>
            <div class="impact-item">
                <h3>3</h3>
                <p>Meals Per Day</p>
            </div>
            <div class="impact-item">
                <h3>4</h3>
                <p>Care Centers</p>
            </div>
            <div class="impact-item">
                <h3>100%</h3>
                <p>Your Gift Goes Directly</p>
            </div>
        </div>
    </section>

    <!-- ===== STORY / TESTIMONIAL ===== -->
    <section class="story" id="story">
        <div class="container">
            <div class="story-content">
                <span class="section-tag">A Life Changed</span>
                <h2 class="section-title">From the Streets to the <span>Classroom</span></h2>
                <p>
                    Twelve-year-old Grace was found sleeping under a market stall in
                    Nakuru. Today, she is a top student in her class, dreams of
                    becoming a nurse, and leads the children's choir at our church.
                </p>
                <p>
                    Stories like Grace's are why we do this work. But there are
                    hundreds more children waiting for a chance.
                </p>
                <blockquote>
                    <p>“Before the Church of Christ ministry found me, I had no hope.
                    Now I have a bed, a school, and a family. I want to help others
                    the way I was helped.”</p>
                    <cite>— Grace, age 12</cite>
                </blockquote>
            </div>
            <div class="story-image">
                <img
                src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='600' height='450' viewBox='0 0 600 450'%3E%3Crect width='600' height='450' fill='%23d9cdbc'/%3E%3Crect x='40' y='60' width='520' height='330' rx='24' fill='%23b8860b' opacity='0.08'/%3E%3Ccircle cx='180' cy='180' r='60' fill='%23b8860b' opacity='0.2'/%3E%3Ccircle cx='400' cy='200' r='50' fill='%23b8860b' opacity='0.15'/%3E%3Crect x='140' y='280' width='320' height='60' rx='12' fill='%23b8860b' opacity='0.12'/%3E%3Ctext x='300' y='240' font-family='Inter, sans-serif' font-size='36' fill='%23b8860b' text-anchor='middle' font-weight='700' opacity='0.4'%3E✝%3C/text%3E%3C/svg%3E"
                alt="Grace – a child supported by the ministry"
                />
            </div>
        </div>
    </section>

    <!-- ===== DONATE ===== -->
    <section class="donate" id="donate">
        <div class="container">
            <span class="section-tag">Give Now</span>
            <h2 class="section-title">Help Us Reach <span>500 More</span> Children</h2>
            <p class="section-sub">
                Your gift — no matter the size — provides food, shelter, and
                education to a child in need. 100% of your donation goes directly
                to our ministry in Kenya.
            </p>

            <div class="donate-card">
                <div class="left">
                    <h3>✝ Donate via Remitly</h3>
                    <p>
                        We partner with <strong>Remitly</strong> for fast, secure,
                        and direct transfers to our church account in Kenya.
                        Your donation reaches us within minutes — and goes
                        straight to feeding and caring for children.
                    </p>
                    <div class="highlight-box">
                        <strong>Church Account Details</strong>
                        <div class="detail">Rev. James Warigithi Karanja</div>
                        <div class="detail" style="font-weight:500; font-size:1rem; color:#4a4a5e;">
                            📱 +254 715 869 346
                        </div>
                        <div class="detail" style="font-weight:500; font-size:1rem; color:#4a4a5e;">
                            ⚡ Speed: <strong>Express</strong>
                        </div>
                        <div class="detail" style="font-weight:500; font-size:1rem; color:#4a4a5e;">
                            🇰🇪 Kenya · M-Pesa
                        </div>
                    </div>
                    <p style="margin-top:16px; font-size:0.9rem; color:#5a5a6e;">
                        <em>All donations are received directly by the ministry
                        and used exclusively for the children.</em>
                    </p>
                </div>

                <div class="right">
                    <h3 style="font-weight:700; margin-bottom:8px;">How to Donate</h3>
                    <ol class="steps">
                        <li>
                            <div>
                                <strong>Download Remitly</strong>
                                <span class="step-detail">Get the app from the <strong>Apple App Store</strong> on your iPhone or iPad.</span>
                            </div>
                        </li>
                        <li>
                            <div>
                                <strong>Create an account</strong>
                                <span class="step-detail">Sign up with your email and set up your payment method.</span>
                            </div>
                        </li>
                        <li>
                            <div>
                                <strong>Send to Kenya</strong>
                                <span class="step-detail">Select <strong>Kenya</strong> as the destination. Choose <strong>Express</strong> speed.</span>
                            </div>
                        </li>
                        <li>
                            <div>
                                <strong>Enter recipient details</strong>
                                <span class="step-detail">
                                    <strong>Name:</strong> James Warigithi Karanja &bull;
                                    <strong>M-Pesa:</strong> +254 715 869 346
                                </span>
                            </div>
                        </li>
                        <li>
                            <div>
                                <strong>Confirm &amp; send</strong>
                                <span class="step-detail">Review the amount and complete your donation. You'll receive a confirmation.</span>
                            </div>
                        </li>
                    </ol>

                    <!-- Apple Store download callout (no direct link, just instruction) -->
                    <button class="apple-badge" onclick="alert('📲 Open the Apple App Store on your iPhone or iPad and search for \u201CRemitly\u201D to download the app.')">
                        <svg viewBox="0 0 24 24" width="22" height="22"><path d="M17.5 12c0-1.3.6-2.5 1.8-3.2-1-1.2-2.5-1.8-4-1.8-1.7 0-3 .9-3.8.9s-2.5-.9-4-.9C5.7 7 4 8.3 4 10.6c0 2.4 2.2 6.7 4 6.7 1 0 1.8-.7 3-.7 1.3 0 2.1.7 3.3.7 1.8 0 2.7-1.8 2.7-1.8s-1.6-1-1.6-3.6zM13.7 6.8c.7-.8 1.2-1.9 1-3-1 .1-2.3.7-3 1.5-.6.7-1.1 1.8-1 2.9 1.1.1 2.3-.4 3-1.4z"/></svg>
                        Download Remitly from the App Store
                    </button>
                    <p class="note">
                        ⚡ <strong>Express</strong> delivery ensures your gift arrives
                        instantly to our ministry account.
                    </p>
                </div>
            </div>
        </div>
    </section>

    <!-- ===== PASTOR / LEADERSHIP ===== -->
    <section class="pastor">
        <div class="container">
            <div class="pastor-image">✝</div>
            <div class="pastor-text">
                <h3>Rev. James Warigithi Karanja</h3>
                <p>
                    Lead Pastor, Church of Christ Ministry – Kenya. For over a decade,
                    Rev. James has dedicated his life to serving the most vulnerable
                    children in his community. His vision is to see every child
                    in Kenya have access to food, shelter, and the love of Christ.
                </p>
                <div class="signature">— In Christ's service</div>
            </div>
        </div>
    </section>

    <!-- ===== FOOTER ===== -->
    <footer class="footer">
        <div class="container">
            <div class="logo">
                <div class="logo-icon" style="background:#b8860b;">✝</div>
                <div class="logo-text" style="color:#fff;">
                    Church of Christ<br><small style="color:#b8860b;">Ministry · Kenya</small>
                </div>
            </div>
            <div class="divider"></div>
            <p>
                Feeding, sheltering, and educating homeless children in Kenya
                — all for the glory of God.
            </p>
            <p style="font-size:0.85rem;">
                📱 +254 715 869 346 &bull; Kenya
            </p>
            <div class="copy">
                &copy; 2026 Church of Christ Ministry, Kenya. All rights reserved.
            </div>
        </div>
    </footer>

</body>
</html>
