<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Version Immo | وسيط عقاري موثوق</title>
    <!-- استيراد خطوط عربية وفرنسية من Google Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@300;400;600;700&family=Montserrat:wght@400;600;700&display=swap" rel="stylesheet">
    <!-- مكتبة الأيقونات Font Awesome -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">

    <style>
        /* 
         * متغيرات الألوان والتصميم
         * الأزرق الداكن يعبر عن الثقة، والذهبي يعبر عن الفخامة في العقارات
         */
        :root {
            --primary-color: #1e3a8a; /* أزرق كحلي */
            --secondary-color: #d97706; /* ذهبي */
            --bg-light: #f8fafc;
            --text-dark: #1e293b;
            --text-light: #64748b;
            --white: #ffffff;
            --font-ar: 'Cairo', sans-serif;
            --font-fr: 'Montserrat', sans-serif;
            --card-shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.1), 0 8px 10px -6px rgba(0, 0, 0, 0.1);
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: var(--font-ar);
            background-color: var(--bg-light);
            color: var(--text-dark);
            line-height: 1.6;
        }

        /* تنسيق العناوين الفرنسية */
        .fr-font {
            font-family: var(--font-fr);
        }

        a {
            text-decoration: none;
            color: inherit;
            transition: 0.3s;
        }

        ul {
            list-style: none;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        .btn {
            display: inline-block;
            padding: 12px 30px;
            background-color: var(--secondary-color);
            color: var(--white);
            border-radius: 5px;
            font-weight: 700;
            border: none;
            cursor: pointer;
            transition: all 0.3s ease;
        }

        .btn:hover {
            background-color: #b45309;
            transform: translateY(-2px);
        }

        .btn-outline {
            background-color: transparent;
            border: 2px solid var(--secondary-color);
            color: var(--secondary-color);
        }

        .btn-outline:hover {
            background-color: var(--secondary-color);
            color: var(--white);
        }

        /* ===========================
           1. قسم عرض بطاقة العمل
           =========================== */
        .business-card-section {
            padding: 60px 20px;
            background-color: #e2e8f0;
            text-align: center;
            border-bottom: 5px solid var(--primary-color);
        }

        .section-title {
            text-align: center;
            margin-bottom: 40px;
            color: var(--primary-color);
            font-size: 2rem;
        }

        .card-container {
            display: flex;
            justify-content: center;
            align-items: center;
            gap: 40px;
            flex-wrap: wrap;
        }

        /* تصميم البطاقة نفسها */
        .business-card {
            width: 500px;
            height: 280px;
            background: var(--white);
            border-radius: 15px;
            box-shadow: 0 20px 40px rgba(0,0,0,0.2);
            overflow: hidden;
            display: flex;
            position: relative;
            /* This creates the printable look */
        }

        /* الوجه الأمامي للبطاقة */
        .card-front, .card-back {
            width: 100%;
            height: 100%;
            position: absolute;
            top: 0;
            left: 0;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            padding: 25px;
        }

        /* نعرض بطاقة واحدة تحتوي على كل المعلومات لتكون جاهزة للطباعة على وجه واحد (Double sided info print) 
           أو يمكن تخصيصها كوجهين. هنا سأصممها كواجهة متكاملة أنيقة */
        .card-layout {
            display: flex;
            height: 100%;
        }

        .card-sidebar {
            width: 35%;
            background: linear-gradient(135deg, var(--primary-color), #172554);
            color: var(--white);
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            padding: 20px;
            border-radius: 0 15px 15px 0; /* LTR override via JS/HTML logic if needed, keeping generic */
        }

        .card-main {
            width: 65%;
            padding: 25px;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            position: relative;
        }

        .brand-logo {
            font-size: 1.8rem;
            font-weight: 800;
            letter-spacing: 1px;
            margin-bottom: 10px;
            line-height: 1.2;
        }

        .brand-slogan {
            font-size: 0.8rem;
            opacity: 0.9;
        }

        .agent-name {
            font-size: 1.4rem;
            font-weight: 700;
            color: var(--primary-color);
            margin-bottom: 5px;
        }

        .agent-role {
            font-size: 0.9rem;
            color: var(--secondary-color);
            font-weight: 600;
            text-transform: uppercase;
        }

        .contact-info-grid {
            display: grid;
            grid-template-columns: 1fr;
            gap: 8px;
            font-size: 0.85rem;
            color: var(--text-dark);
        }

        .contact-item {
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .contact-item i {
            color: var(--secondary-color);
            width: 20px;
            text-align: center;
        }

        .decoration-circle {
            position: absolute;
            top: -20px;
            right: -20px;
            width: 80px;
            height: 80px;
            background-color: rgba(217, 119, 6, 0.1);
            border-radius: 50%;
            z-index: 0;
        }

        /* ===========================
           2. واجهة الموقع (Website UI)
           =========================== */
        
        /* الهيدر */
        header {
            background-color: var(--white);
            box-shadow: 0 2px 10px rgba(0,0,0,0.05);
            position: sticky;
            top: 0;
            z-index: 1000;
        }

        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
            height: 80px;
        }

        .logo {
            font-size: 1.5rem;
            font-weight: 800;
            color: var(--primary-color);
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .logo i {
            color: var(--secondary-color);
        }

        .nav-links {
            display: flex;
            gap: 30px;
        }

        .nav-links a {
            font-weight: 600;
            color: var(--text-dark);
            position: relative;
        }

        .nav-links a:hover {
            color: var(--secondary-color);
        }

        /* Hero Section */
        .hero {
            position: relative;
            height: 600px;
            background: linear-gradient(rgba(30, 58, 138, 0.7), rgba(30, 58, 138, 0.7)), url('https://picsum.photos/seed/realestatehero/1920/1080');
            background-size: cover;
            background-position: center;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            color: var(--white);
        }

        .hero-content h1 {
            font-size: 3.5rem;
            margin-bottom: 20px;
            line-height: 1.2;
        }

        .hero-content p {
            font-size: 1.2rem;
            margin-bottom: 30px;
            max-width: 700px;
            margin-left: auto;
            margin-right: auto;
            opacity: 0.9;
        }

        .hero-badges {
            display: flex;
            justify-content: center;
            gap: 20px;
            margin-bottom: 20px;
            font-size: 0.9rem;
        }

        .badge {
            background: rgba(255,255,255,0.2);
            padding: 5px 15px;
            border-radius: 20px;
            backdrop-filter: blur(5px);
        }

        /* الخدمات */
        .services {
            padding: 80px 0;
        }

        .section-header {
            text-align: center;
            margin-bottom: 60px;
        }

        .section-header h2 {
            font-size: 2.2rem;
            color: var(--primary-color);
            margin-bottom: 10px;
        }

        .services-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
        }

        .service-card {
            background: var(--white);
            padding: 40px 30px;
            border-radius: 10px;
            text-align: center;
            box-shadow: var(--card-shadow);
            transition: 0.3s;
            border-top: 4px solid transparent;
        }

        .service-card:hover {
            transform: translateY(-10px);
            border-top: 4px solid var(--secondary-color);
        }

        .service-icon {
            font-size: 3rem;
            color: var(--secondary-color);
            margin-bottom: 20px;
        }

        .service-card h3 {
            margin-bottom: 15px;
            color: var(--text-dark);
        }

        .service-card p {
            color: var(--text-light);
            font-size: 0.95rem;
        }

        /* عقارات مميزة */
        .listings {
            padding: 80px 0;
            background-color: #f1f5f9;
        }

        .listings-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
            gap: 30px;
        }

        .property-card {
            background: var(--white);
            border-radius: 10px;
            overflow: hidden;
            box-shadow: var(--card-shadow);
            transition: 0.3s;
        }

        .property-card:hover {
            transform: translateY(-5px);
        }

        .property-img {
            height: 220px;
            background-size: cover;
            background-position: center;
            position: relative;
        }

        .property-tag {
            position: absolute;
            top: 15px;
            right: 15px;
            background-color: var(--secondary-color);
            color: var(--white);
            padding: 5px 12px;
            border-radius: 4px;
            font-size: 0.8rem;
            font-weight: 700;
        }

        .property-details {
            padding: 20px;
        }

        .property-price {
            color: var(--primary-color);
            font-size: 1.3rem;
            font-weight: 700;
            margin-bottom: 10px;
            display: block;
        }

        .property-title {
            font-size: 1.1rem;
            font-weight: 600;
            margin-bottom: 10px;
            color: var(--text-dark);
        }

        .property-meta {
            display: flex;
            gap: 15px;
            font-size: 0.9rem;
            color: var(--text-light);
            margin-bottom: 20px;
            border-bottom: 1px solid #e2e8f0;
            padding-bottom: 15px;
        }

        .property-meta span i {
            margin-left: 5px;
            color: var(--secondary-color);
        }

        /* تواصل معنا */
        .contact {
            padding: 80px 0;
        }

        .contact-wrapper {
            display: grid;
            grid-template-columns: 1fr 1.5fr;
            gap: 50px;
            background: var(--white);
            padding: 40px;
            border-radius: 15px;
            box-shadow: var(--card-shadow);
        }

        .contact-info-box h3 {
            color: var(--primary-color);
            margin-bottom: 20px;
            font-size: 1.5rem;
        }

        .info-item {
            display: flex;
            align-items: flex-start;
            margin-bottom: 25px;
            gap: 15px;
        }

        .info-item i {
            width: 40px;
            height: 40px;
            background-color: rgba(30, 58, 138, 0.1);
            color: var(--primary-color);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            flex-shrink: 0;
        }

        .info-content h4 {
            margin-bottom: 5px;
            font-size: 1rem;
        }

        .info-content p {
            color: var(--text-light);
            font-size: 0.95rem;
        }

        .contact-form form {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
        }

        .form-group {
            margin-bottom: 15px;
        }

        .full-width {
            grid-column: span 2;
        }

        input, textarea, select {
            width: 100%;
            padding: 12px;
            border: 1px solid #cbd5e1;
            border-radius: 5px;
            font-family: var(--font-ar);
            outline: none;
            transition: 0.3s;
        }

        input:focus, textarea:focus {
            border-color: var(--primary-color);
            box-shadow: 0 0 0 3px rgba(30, 58, 138, 0.1);
        }

        footer {
            background-color: var(--primary-color);
            color: var(--white);
            padding: 40px 0;
            text-align: center;
            margin-top: 50px;
        }

        .footer-logo {
            font-size: 1.8rem;
            font-weight: 700;
            margin-bottom: 10px;
        }

        .footer-text {
            opacity: 0.8;
            font-size: 0.9rem;
        }

        /* Responsive */
        @media (max-width: 768px) {
            .hero-content h1 {
                font-size: 2.5rem;
            }
            
            .nav-links {
                display: none; /* يمكن إضافة قائمة هامبرغر في نسخة متقدمة */
            }

            .business-card {
                width: 100%;
                height: auto;
                flex-direction: column;
            }
            
            .card-layout {
                flex-direction: column;
            }
            
            .card-sidebar, .card-main {
                width: 100%;
                border-radius: 0;
                padding: 30px 20px;
            }

            .card-sidebar {
                border-radius: 15px 15px 0 0;
            }

            .card-main {
                border-radius: 0 0 15px 15px;
            }

            .contact-wrapper {
                grid-template-columns: 1fr;
            }

            .contact-form form {
                grid-template-columns: 1fr;
            }
            
            .full-width {
                grid-column: span 1;
            }
        }
    </style>
</head>
<body>

    <!-- 1. قسم بطاقة العمل (للمعاينة والطباعة) -->
    <section class="business-card-section">
        <div class="container">
            <h2 class="section-title">تصميم بطاقة العمل <span style="font-size: 0.6em; color: #666;">(Carte de visite)</span></h2>
            <p style="margin-bottom: 30px; color: #555;">يمكنك طباعة هذا التصميم أو استخدامه رقمياً</p>
            
            <div class="card-container">
                <!-- تصميم البطاقة -->
                <div class="business-card" id="businessCard">
                    <div class="card-layout">
                        <!-- الشريط الجانبي (Branding) -->
                        <div class="card-sidebar">
                            <div class="brand-logo">VERSION<br>IMMO</div>
                            <div class="brand-slogan" style="margin-top: 10px;">Immobilier & Commerce</div>
                            <div style="margin-top: auto; font-size: 2rem; color: var(--secondary-color);">
                                <i class="fa-solid fa-building"></i>
                            </div>
                        </div>

                        <!-- المحتوى الرئيسي (البيانات) -->
                        <div class="card-main">
                            <div class="decoration-circle"></div>
                            
                            <!-- الرأس -->
                            <div>
                                <div class="agent-name">Adil Wisaa</div>
                                <div class="agent-role">Agent Immobilier & Agréé</div>
                                <div style="font-size: 0.8rem; color: #64748b; margin-top: 5px;">
                                    Vente - Achat - Location
                                </div>
                            </div>

                            <!-- تفاصيل التواصل -->
                            <div class="contact-info-grid">
                                <div class="contact-item">
                                    <i class="fa-solid fa-phone"></i>
                                    <div>
                                        <div style="font-size: 0.7rem; color: #999;">Tel</div>
                                        <strong>0682435835</strong>
                                    </div>
                                </div>
                                <div class="contact-item">
                                    <i class="fa-brands fa-whatsapp"></i>
                                    <div>
                                        <div style="font-size: 0.7rem; color: #999;">WhatsApp</div>
                                        <strong>0631286102</strong>
                                    </div>
                                </div>
                                <div class="contact-item">
                                    <i class="fa-solid fa-envelope"></i>
                                    <div>
                                        <div style="font-size: 0.7rem; color: #999;">Email</div>
                                        <strong style="font-size: 0.8rem;">wisaaadil@gmail.com</strong>
                                    </div>
                                </div>
                                <div class="contact-item">
                                    <i class="fa-solid fa-globe"></i>
                                    <div>
                                        <div style="font-size: 0.7rem; color: #999;">Web</div>
                                        <strong style="font-size: 0.8rem;">www.versionimmo.com</strong>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
            
            <div style="margin-top: 30px;">
                <button onclick="window.print()" class="btn btn-outline">
                    <i class="fa-solid fa-print"></i> طباعة البطاقة
                </button>
            </div>
        </div>
    </section>

    <!-- 2. الموقع الإلكتروني -->
    
    <!-- Header -->
    <header>
        <div class="container">
            <nav>
                <a href="#" class="logo">
                    <i class="fa-solid fa-house-chimney"></i>
                    VERSION IMMO
                </a>
                <div class="nav-links">
                    <a href="#home">الرئيسية</a>
                    <a href="#about">من نحن</a>
                    <a href="#services">خدماتنا</a>
                    <a href="#contact">تواصل معنا</a>
                </di
