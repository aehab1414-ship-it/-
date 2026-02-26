<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <meta name="description" content="المهندس إيهاب محمد عبدالله عيسى - خبير تطوير تطبيقات الجوال والحلول الرقمية">
    <meta name="keywords" content="تطوير تطبيقات, برمجة, اندرويد, ios, مهندس برمجيات">
    <meta name="author" content="المهندس إيهاب محمد عبدالله عيسى">
    <meta name="theme-color" content="#667eea">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <meta name="apple-mobile-web-app-title" content="م. إيهاب عيسى">
    
    <!-- Security Headers -->
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta http-equiv="Content-Security-Policy" content="default-src 'self'; script-src 'self' 'unsafe-inline' 'unsafe-eval'; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data: https:; connect-src 'self';">
    <meta name="referrer" content="strict-origin-when-cross-origin">
    
    <title>المهندس إيهاب محمد عبدالله عيسى | تطوير التطبيقات</title>
    
    <!-- Preconnect for Performance -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    
    <!-- Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Tajawal:wght@300;400;500;700;800;900&display=swap" rel="stylesheet">
    
    <!-- Icons -->
    <link rel="apple-touch-icon" sizes="180x180" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'%3E%3Crect width='100' height='100' rx='20' fill='%23667eea'/%3E%3Ctext x='50' y='65' font-size='45' text-anchor='middle' fill='white' font-family='Arial'%3Eإ%3C/text%3E%3C/svg%3E">
    <link rel="icon" type="image/svg+xml" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'%3E%3Crect width='100' height='100' rx='20' fill='%23667eea'/%3E%3Ctext x='50' y='65' font-size='45' text-anchor='middle' fill='white' font-family='Arial'%3Eإ%3C/text%3E%3C/svg%3E">
    
    <!-- Manifest for PWA -->
    <link rel="manifest" href="data:application/json;base64,eyJuYW1lIjoi2YXYr9mK2YbYqSDYp9mE2LnYsdio2YrYpyDYp9mE2KfZhNmK2KfYqiDYp9mE2KPYudmF2KfYptmKIiwic2hvcnRfbmFtZSI6ItizLiDYp9mE2LnYsdio2YrYpyIsInN0YXJ0X3VybCI6Ii4iLCJkaXNwbGF5Ijoic3RhbmRhbG9uZSIsImJhY2tncm91bmRfY29sb3IiOiIjNjY3ZWVhIiwidGhlbWVfY29sb3IiOiIjNjY3ZWVhIn0=">
    
    <style>
        :root {
            --primary-color: #667eea;
            --secondary-color: #764ba2;
            --accent-color: #f093fb;
            --text-dark: #1a1a2e;
            --text-light: #4a4a68;
            --bg-light: #f8f9ff;
            --white: #ffffff;
            --gradient-1: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            --gradient-2: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
            --shadow-soft: 0 10px 40px rgba(102, 126, 234, 0.15);
            --shadow-hard: 0 20px 60px rgba(0, 0, 0, 0.3);
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            -webkit-tap-highlight-color: transparent;
        }

        html {
            scroll-behavior: smooth;
            font-size: 16px;
        }

        body {
            font-family: 'Tajawal', sans-serif;
            background: var(--bg-light);
            color: var(--text-dark);
            line-height: 1.6;
            overflow-x: hidden;
            -webkit-font-smoothing: antialiased;
            -moz-osx-font-smoothing: grayscale;
        }

        /* Custom Scrollbar */
        ::-webkit-scrollbar {
            width: 8px;
        }
        ::-webkit-scrollbar-track {
            background: var(--bg-light);
        }
        ::-webkit-scrollbar-thumb {
            background: var(--primary-color);
            border-radius: 4px;
        }

        /* Loading Screen */
        .loader {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: var(--gradient-1);
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            z-index: 9999;
            transition: opacity 0.5s ease, visibility 0.5s ease;
        }
        .loader.hidden {
            opacity: 0;
            visibility: hidden;
        }
        .loader-content {
            text-align: center;
            color: white;
        }
        .loader-spinner {
            width: 60px;
            height: 60px;
            border: 4px solid rgba(255,255,255,0.3);
            border-top-color: white;
            border-radius: 50%;
            animation: spin 1s linear infinite;
            margin-bottom: 20px;
        }
        .loader-text {
            font-size: 1.5rem;
            font-weight: 700;
            animation: pulse 1.5s ease-in-out infinite;
        }

        @keyframes spin {
            to { transform: rotate(360deg); }
        }
        @keyframes pulse {
            0%, 100% { opacity: 1; }
            50% { opacity: 0.5; }
        }

        /* Navigation */
        .navbar {
            position: fixed;
            top: 0;
            width: 100%;
            background: rgba(255, 255, 255, 0.95);
            backdrop-filter: blur(20px);
            -webkit-backdrop-filter: blur(20px);
            box-shadow: 0 2px 20px rgba(0,0,0,0.1);
            z-index: 1000;
            padding: 15px 0;
            transition: all 0.3s ease;
        }
        .navbar.scrolled {
            padding: 10px 0;
            box-shadow: 0 5px 30px rgba(0,0,0,0.15);
        }
        .nav-container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        .logo {
            font-size: 1.5rem;
            font-weight: 800;
            background: var(--gradient-1);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }
        .nav-links {
            display: flex;
            gap: 30px;
            list-style: none;
        }
        .nav-links a {
            text-decoration: none;
            color: var(--text-dark);
            font-weight: 600;
            transition: color 0.3s ease;
            position: relative;
        }
        .nav-links a::after {
            content: '';
            position: absolute;
            bottom: -5px;
            right: 0;
            width: 0;
            height: 2px;
            background: var(--gradient-1);
            transition: width 0.3s ease;
        }
        .nav-links a:hover::after {
            width: 100%;
        }
        .mobile-menu-btn {
            display: none;
            background: none;
            border: none;
            font-size: 1.5rem;
            cursor: pointer;
            color: var(--primary-color);
        }

        /* Hero Section */
        .hero {
            min-height: 100vh;
            background: var(--gradient-1);
            display: flex;
            align-items: center;
            justify-content: center;
            position: relative;
            overflow: hidden;
            padding: 100px 20px 50px;
        }
        .hero-bg-shapes {
            position: absolute;
            width: 100%;
            height: 100%;
            overflow: hidden;
        }
        .shape {
            position: absolute;
            opacity: 0.1;
            animation: float 20s infinite ease-in-out;
        }
        .shape-1 {
            top: 10%;
            right: 10%;
            width: 100px;
            height: 100px;
            background: white;
            border-radius: 50%;
            animation-delay: 0s;
        }
        .shape-2 {
            bottom: 20%;
            left: 10%;
            width: 150px;
            height: 150px;
            background: white;
            border-radius: 30% 70% 70% 30% / 30% 30% 70% 70%;
            animation-delay: 5s;
        }
        .shape-3 {
            top: 50%;
            right: 5%;
            width: 80px;
            height: 80px;
            background: white;
            transform: rotate(45deg);
            animation-delay: 10s;
        }

        @keyframes float {
            0%, 100% { transform: translateY(0) rotate(0deg); }
            50% { transform: translateY(-30px) rotate(180deg); }
        }

        .hero-content {
            text-align: center;
            color: white;
            z-index: 2;
            max-width: 800px;
        }
        .hero-badge {
            display: inline-block;
            background: rgba(255,255,255,0.2);
            padding: 8px 20px;
            border-radius: 50px;
            font-size: 0.9rem;
            margin-bottom: 20px;
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255,255,255,0.3);
        }
        .hero h1 {
            font-size: 3rem;
            font-weight: 900;
            margin-bottom: 15px;
            line-height: 1.2;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.2);
        }
        .hero h1 span {
            display: block;
            font-size: 1.5rem;
            font-weight: 400;
            opacity: 0.9;
            margin-top: 10px;
        }
        .hero-subtitle {
            font-size: 1.3rem;
            margin-bottom: 30px;
            opacity: 0.95;
            font-weight: 300;
        }
        .hero-buttons {
            display: flex;
            gap: 15px;
            justify-content: center;
            flex-wrap: wrap;
        }
        .btn {
            padding: 15px 35px;
            border-radius: 50px;
            text-decoration: none;
            font-weight: 700;
            transition: all 0.3s ease;
            display: inline-flex;
            align-items: center;
            gap: 10px;
            border: none;
            cursor: pointer;
            font-size: 1rem;
            font-family: 'Tajawal', sans-serif;
        }
        .btn-primary {
            background: white;
            color: var(--primary-color);
            box-shadow: 0 10px 30px rgba(0,0,0,0.2);
        }
        .btn-primary:hover {
            transform: translateY(-3px);
            box-shadow: 0 15px 40px rgba(0,0,0,0.3);
        }
        .btn-secondary {
            background: transparent;
            color: white;
            border: 2px solid rgba(255,255,255,0.5);
        }
        .btn-secondary:hover {
            background: rgba(255,255,255,0.1);
            border-color: white;
        }

        /* Sections General */
        section {
            padding: 80px 20px;
        }
        .container {
            max-width: 1200px;
            margin: 0 auto;
        }
        .section-header {
            text-align: center;
            margin-bottom: 60px;
        }
        .section-tag {
            display: inline-block;
            background: var(--gradient-1);
            color: white;
            padding: 5px 20px;
            border-radius: 50px;
            font-size: 0.9rem;
            font-weight: 600;
            margin-bottom: 15px;
        }
        .section-title {
            font-size: 2.5rem;
            font-weight: 800;
            color: var(--text-dark);
            margin-bottom: 15px;
        }
        .section-desc {
            color: var(--text-light);
            font-size: 1.1rem;
            max-width: 600px;
            margin: 0 auto;
        }

        /* About Section */
        .about {
            background: var(--white);
        }
        .about-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 60px;
            align-items: center;
        }
        .about-image {
            position: relative;
        }
        .about-image-main {
            width: 100%;
            height: 400px;
            background: var(--gradient-1);
            border-radius: 30px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 8rem;
            color: white;
            box-shadow: var(--shadow-hard);
            position: relative;
            overflow: hidden;
        }
        .about-image-main::before {
            content: '';
            position: absolute;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: linear-gradient(45deg, transparent, rgba(255,255,255,0.3), transparent);
            transform: rotate(45deg);
            animation: shimmer 3s infinite;
        }
        @keyframes shimmer {
            0% { transform: translateX(-100%) translateY(-100%) rotate(45deg); }
            100% { transform: translateX(100%) translateY(100%) rotate(45deg); }
        }
        .about-content h3 {
            font-size: 2rem;
            margin-bottom: 20px;
            color: var(--text-dark);
        }
        .about-content p {
            color: var(--text-light);
            margin-bottom: 20px;
            font-size: 1.1rem;
            line-height: 1.8;
        }
        .stats {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 20px;
            margin-top: 30px;
        }
        .stat-item {
            text-align: center;
            padding: 20px;
            background: var(--bg-light);
            border-radius: 15px;
            transition: transform 0.3s ease;
        }
        .stat-item:hover {
            transform: translateY(-5px);
        }
        .stat-number {
            font-size: 2rem;
            font-weight: 800;
            background: var(--gradient-1);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }
        .stat-label {
            color: var(--text-light);
            font-size: 0.9rem;
            margin-top: 5px;
        }

        /* Timeline Section */
        .timeline-section {
            background: var(--bg-light);
            position: relative;
        }
        .timeline {
            position: relative;
            max-width: 1000px;
            margin: 0 auto;
        }
        .timeline::before {
            content: '';
            position: absolute;
            right: 50%;
            top: 0;
            bottom: 0;
            width: 4px;
            background: var(--gradient-1);
            transform: translateX(50%);
            border-radius: 2px;
        }
        .timeline-item {
            position: relative;
            margin-bottom: 50px;
            opacity: 0;
            transform: translateY(30px);
            transition: all 0.6s ease;
        }
        .timeline-item.visible {
            opacity: 1;
            transform: translateY(0);
        }
        .timeline-content {
            background: var(--white);
            border-radius: 20px;
            padding: 30px;
            box-shadow: var(--shadow-soft);
            width: 45%;
            margin-right: 5%;
            position: relative;
            transition: all 0.3s ease;
            border: 1px solid rgba(102, 126, 234, 0.1);
        }
        .timeline-item:nth-child(even) .timeline-content {
            margin-right: 50%;
            margin-left: 5%;
        }
        .timeline-content:hover {
            transform: translateY(-5px);
            box-shadow: var(--shadow-hard);
        }
        .timeline-number {
            position: absolute;
            left: -30px;
            top: 50%;
            transform: translateY(-50%);
            width: 60px;
            height: 60px;
            background: var(--gradient-1);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 1.3rem;
            font-weight: 800;
            box-shadow: 0 5px 20px rgba(102, 126, 234, 0.4);
            border: 4px solid var(--white);
            z-index: 10;
        }
        .timeline-item:nth-child(even) .timeline-number {
            left: auto;
            right: -30px;
        }
        .timeline-icon {
            font-size: 2.5rem;
            margin-bottom: 15px;
            display: block;
        }
        .timeline-content h3 {
            font-size: 1.4rem;
            margin-bottom: 10px;
            color: var(--text-dark);
        }
        .timeline-content p {
            color: var(--text-light);
            line-height: 1.6;
            font-size: 0.95rem;
        }
        .timeline-tags {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
            margin-top: 15px;
        }
        .timeline-tag {
            background: rgba(102, 126, 234, 0.1);
            color: var(--primary-color);
            padding: 4px 12px;
            border-radius: 20px;
            font-size: 0.8rem;
            font-weight: 600;
        }

        /* Services Section */
        .services {
            background: var(--white);
        }
        .services-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
        }
        .service-card {
            background: var(--bg-light);
            border-radius: 20px;
            padding: 40px 30px;
            text-align: center;
            transition: all 0.3s ease;
            border: 1px solid rgba(102, 126, 234, 0.1);
            position: relative;
            overflow: hidden;
        }
        .service-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 5px;
            background: var(--gradient-1);
            transform: scaleX(0);
            transition: transform 0.3s ease;
        }
        .service-card:hover::before {
            transform: scaleX(1);
        }
        .service-card:hover {
            transform: translateY(-10px);
            box-shadow: var(--shadow-hard);
            background: var(--white);
        }
        .service-icon {
            width: 80px;
            height: 80px;
            background: var(--gradient-1);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 0 auto 20px;
            font-size: 2rem;
            color: white;
            transition: transform 0.3s ease;
        }
        .service-card:hover .service-icon {
            transform: rotateY(360deg);
        }
        .service-card h3 {
            font-size: 1.3rem;
            margin-bottom: 15px;
            color: var(--text-dark);
        }
        .service-card p {
            color: var(--text-light);
            font-size: 0.95rem;
            line-height: 1.6;
        }

        /* Contact Section */
        .contact {
            background: var(--gradient-1);
            color: white;
            position: relative;
            overflow: hidden;
        }
        .contact::before {
            content: '';
            position: absolute;
            top: -50%;
            right: -10%;
            width: 600px;
            height: 600px;
            background: rgba(255,255,255,0.05);
            border-radius: 50%;
        }
        .contact-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 60px;
            align-items: center;
            position: relative;
            z-index: 2;
        }
        .contact-info h2 {
            font-size: 2.5rem;
            margin-bottom: 20px;
        }
        .contact-info p {
            font-size: 1.1rem;
            opacity: 0.9;
            margin-bottom: 30px;
            line-height: 1.8;
        }
        .contact-details {
            display: flex;
            flex-direction: column;
            gap: 20px;
        }
        .contact-item {
            display: flex;
            align-items: center;
            gap: 15px;
            font-size: 1.1rem;
        }
        .contact-item-icon {
            width: 50px;
            height: 50px;
            background: rgba(255,255,255,0.2);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.3rem;
        }
        .contact-form {
            background: rgba(255,255,255,0.1);
            backdrop-filter: blur(20px);
            padding: 40px;
            border-radius: 20px;
            border: 1px solid rgba(255,255,255,0.2);
        }
        .form-group {
            margin-bottom: 20px;
        }
        .form-group label {
            display: block;
            margin-bottom: 8px;
            font-weight: 600;
            font-size: 0.9rem;
        }
        .form-group input,
        .form-group textarea {
            width: 100%;
            padding: 15px;
            border: none;
            border-radius: 10px;
            background: rgba(255,255,255,0.9);
            font-family: 'Tajawal', sans-serif;
            font-size: 1rem;
            transition: all 0.3s ease;
        }
        .form-group input:focus,
        .form-group textarea:focus {
            outline: none;
            box-shadow: 0 0 0 3px rgba(255,255,255,0.3);
            background: white;
        }
        .form-group textarea {
            resize: vertical;
            min-height: 120px;
        }
        .submit-btn {
            width: 100%;
            padding: 15px;
            background: white;
            color: var(--primary-color);
            border: none;
            border-radius: 10px;
            font-size: 1.1rem;
            font-weight: 700;
            cursor: pointer;
            transition: all 0.3s ease;
            font-family: 'Tajawal', sans-serif;
        }
        .submit-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 10px 30px rgba(0,0,0,0.2);
        }

        /* Footer */
        footer {
            background: var(--text-dark);
            color: white;
            padding: 40px 20px;
            text-align: center;
        }
        .footer-content {
            max-width: 1200px;
            margin: 0 auto;
        }
        .footer-logo {
            font-size: 1.8rem;
            font-weight: 800;
            margin-bottom: 20px;
            background: var(--gradient-1);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }
        .footer-text {
            opacity: 0.8;
            margin-bottom: 20px;
        }
        .footer-social {
            display: flex;
            justify-content: center;
            gap: 20px;
            margin-bottom: 30px;
        }
        .social-link {
            width: 45px;
            height: 45px;
            background: rgba(255,255,255,0.1);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            text-decoration: none;
            transition: all 0.3s ease;
            font-size: 1.2rem;
        }
        .social-link:hover {
            background: var(--primary-color);
            transform: translateY(-3px);
        }
        .footer-bottom {
            border-top: 1px solid rgba(255,255,255,0.1);
            padding-top: 20px;
            opacity: 0.6;
            font-size: 0.9rem;
        }

        /* Install Button */
        .install-btn {
            position: fixed;
            bottom: 30px;
            left: 30px;
            background: var(--gradient-1);
            color: white;
            padding: 15px 25px;
            border-radius: 50px;
            border: none;
            cursor: pointer;
            font-family: 'Tajawal', sans-serif;
            font-weight: 700;
            box-shadow: 0 10px 30px rgba(102, 126, 234, 0.4);
            display: none;
            align-items: center;
            gap: 10px;
            z-index: 999;
            animation: slideIn 0.5s ease;
        }
        .install-btn.show {
            display: flex;
        }
        @keyframes slideIn {
            from { transform: translateY(100px); opacity: 0; }
            to { transform: translateY(0); opacity: 1; }
        }

        /* Responsive */
        @media (max-width: 768px) {
            .nav-links {
                display: none;
            }
            .mobile-menu-btn {
                display: block;
            }
            .hero h1 {
                font-size: 2rem;
            }
            .hero h1 span {
                font-size: 1.1rem;
            }
            .about-grid,
            .contact-grid {
                grid-template-columns: 1fr;
                gap: 40px;
            }
            .timeline::before {
                right: 30px;
            }
            .timeline-content {
                width: calc(100% - 80px);
                margin-right: 80px !important;
                margin-left: 0 !important;
            }
            .timeline-number {
                left: auto !important;
                right: 0 !important;
                width: 50px;
                height: 50px;
                font-size: 1.1rem;
            }
            .section-title {
                font-size: 1.8rem;
            }
            .stats {
                grid-template-columns: 1fr;
            }
        }

        /* Security: Disable text selection on sensitive elements */
        .protected {
            -webkit-user-select: none;
            -moz-user-select: none;
            -ms-user-select: none;
            user-select: none;
        }

        /* Print styles */
        @media print {
            .navbar, .install-btn, .hero-buttons {
                display: none;
            }
            .hero {
                min-height: auto;
                padding: 40px 20px;
            }
        }
    </style>
</head>
<body>
    <!-- Loading Screen -->
    <div class="loader" id="loader">
        <div class="loader-content">
            <div class="loader-spinner"></div>
            <div class="loader-text">جاري التحميل...</div>
        </div>
    </div>

    <!-- Navigation -->
    <nav class="navbar" id="navbar">
        <div class="nav-container">
            <div class="logo">م. إيهاب عيسى</div>
            <ul class="nav-links">
                <li><a href="#home">الرئيسية</a></li>
                <li><a href="#about">من أنا</a></li>
                <li><a href="#process">المراحل</a></li>
                <li><a href="#services">الخدمات</a></li>
                <li><a href="#contact">تواصل معي</a></li>
            </ul>
            <button class="mobile-menu-btn" onclick="toggleMenu()">☰</button>
        </div>
    </nav>

    <!-- Hero Section -->
    <section class="hero" id="home">
        <div class="hero-bg-shapes">
            <div class="shape shape-1"></div>
            <div class="shape shape-2"></div>
            <div class="shape shape-3"></div>
        </div>
        <div class="hero-content">
            <div class="hero-badge">✨ خبير تطوير التطبيقات</div>
            <h1>
                المهندس إيهاب محمد عبدالله عيسى
                <span>مطور تطبيقات جوال متخصص في Android & iOS</span>
            </h1>
            <p class="hero-subtitle">
                أحول أفكارك إلى تطبيقات احترافية بأحدث التقنيات وأعلى معايير الجودة والأمان
            </p>
            <div class="hero-buttons">
                <a href="#contact" class="btn btn-primary">ابدأ مشروعك الآن</a>
                <a href="#process" class="btn btn-secondary">اطلع على مراحل العمل</a>
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section class="about" id="about">
        <div class="container">
            <div class="about-grid">
                <div class="about-image">
                    <div class="about-image-main protected">
                        إ
                    </div>
                </div>
                <div class="about-content">
                    <div class="section-tag">من أنا</div>
                    <h3>المهندس إيهاب محمد عبدالله عيسى</h3>
                    <p>
                        مطور برمجيات متخصص في بناء تطبيقات الجوال عالية الأداء لأنظمة Android و iOS. 
                        أمتلك خبرة واسعة في تحويل الأفكار الإبداعية إلى حلول رقمية متكاملة مع التركيز على 
                        تجربة المستخدم الممتازة والأمان التام.
                    </p>
                    <p>
                        أسعى دائماً لتقديم حلول مبتكرة تلبي احتياجات العملاء وتتجاوز توقعاتهم، 
                        مع ضمان جودة الكود وحماية البيانات في كل مشروع أعمل عليه.
                    </p>
                    <div class="stats">
                        <div class="stat-item">
                            <div class="stat-number">+50</div>
                            <div class="stat-label">تطبيق منجز</div>
                        </div>
                        <div class="stat-item">
                            <div class="stat-number">+100</div>
                            <div class="stat-label">عميل سعيد</div>
                        </div>
                        <div class="stat-item">
                            <div class="stat-number">5+</div>
                            <div class="stat-label">سنوات خبرة</div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Timeline Section -->
    <section class="timeline-section" id="process">
        <div class="container">
            <div class="section-header">
                <div class="section-tag">رحلة التطوير</div>
                <h2 class="section-title">مراحل تطوير التطبيق</h2>
                <p class="section-desc">من الفكرة إلى الإطلاق الناجح في 7 مراحل احترافية مدروسة</p>
            </div>
            
            <div class="timeline">
                <div class="timeline-item">
                    <div class="timeline-content">
                        <div class="timeline-number">01</div>
                        <span class="timeline-icon">📱</span>
                        <h3>تصميم UI/UX للجوال</h3>
                        <p>تصميم شاشات احترافية لأنظمة Android & iOS مع تجربة مستخدم سلسة وجذابة تناسب احتياجات جمهورك المستهدف</p>
                        <div class="timeline-tags">
                            <span class="timeline-tag">Figma</span>
                            <span class="timeline-tag">Adobe XD</span>
                            <span class="timeline-tag">Prototyping</span>
                        </div>
                    </div>
                </div>

                <div class="timeline-item">
                    <div class="timeline-content">
                        <div class="timeline-number">02</div>
                        <span class="timeline-icon">⚙️</span>
                        <h3>مرحلة التطوير والبرمجة</h3>
                        <p>بناء التطبيق باستخدام أحدث التقنيات مع ضمان أداء عالي واستقرار تام لضمان تجربة مستخدم خالية من المشاكل</p>
                        <div class="timeline-tags">
                            <span class="timeline-tag">Flutter</span>
                            <span class="timeline-tag">React Native</span>
                            <span class="timeline-tag">Swift</span>
                            <span class="timeline-tag">Kotlin</span>
                        </div>
                    </div>
                </div>

                <div class="timeline-item">
                    <div class="timeline-content">
                        <div class="timeline-number">03</div>
                        <span class="timeline-icon">🎛️</span>
                        <h3>إنشاء لوحة تحكم وإدارة</h3>
                        <p>نظام متكامل لإدارة المستخدمين والطلبات والمحتوى بسهولة وكفاءة عالية من خلال واجهة إدارية ذكية</p>
                        <div class="timeline-tags">
                            <span class="timeline-tag">Dashboard</span>
                            <span class="timeline-tag">Admin Panel</span>
                            <span class="timeline-tag">Analytics</span>
                        </div>
                    </div>
                </div>

                <div class="timeline-item">
                    <div class="timeline-content">
                        <div class="timeline-number">04</div>
                        <span class="timeline-icon">🧪</span>
                        <h3>مرحلة الاختبار</h3>
                        <p>اختبار شامل للتأكد من خلو التطبيق من أي مشاكل تقنية أو أخطاء برمجية قبل الإطلاق الرسمي</p>
                        <div class="timeline-tags">
                            <span class="timeline-tag">QA Testing</span>
                            <span class="timeline-tag">Bug Fixing</span>
                            <span class="timeline-tag">Performance</span>
                        </div>
                    </div>
                </div>

                <div class="timeline-item">
                    <div class="timeline-content">
                        <div class="timeline-number">05</div>
                        <span class="timeline-icon">🚀</span>
                        <h3>مرحلة الإطلاق</h3>
                        <p>رفع التطبيق على متاجر App Store و Google Play مع تحسين متجر التطبيقات (ASO) لضمان ظهور مميز</p>
                        <div class="timeline-tags">
                            <span class="timeline-tag">App Store</span>
                            <span class="timeline-tag">Google Play</span>
                            <span class="timeline-tag">ASO</span>
                        </div>
                    </div>
                </div>

                <div class="timeline-item">
                    <div class="timeline-content">
                        <div class="timeline-number">06</div>
                        <span class="timeline-icon">🔄</span>
                        <h3>المتابعة والدعم الفني</h3>
                        <p>متابعة دورية ومستمرة بهدف تحسين الأداء بشكل مستمر وضمان رضا المستخدمين على المدى الطويل</p>
                        <div class="timeline-tags">
                            <span class="timeline-tag">Maintenance</span>
                            <span class="timeline-tag">Updates</span>
                            <span class="timeline-tag">Support</span>
                        </div>
                    </div>
                </div>

                <div class="timeline-item">
                    <div class="timeline-content">
                        <div class="timeline-number">07</div>
                        <span class="timeline-icon">📈</span>
                        <h3>التطوير المستمر</h3>
                        <p>إضافة ميزات جديدة وتحسين التطبيق بناءً على تحليلات المستخدمين ومتطلبات السوق المتغيرة</p>
                        <div class="timeline-tags">
                            <span class="timeline-tag">Analytics</span>
                            <span class="timeline-tag">User Feedback</span>
                            <span class="timeline-tag">Growth</span>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Services Section -->
    <section class="services" id="services">
        <div class="container">
            <div class="section-header">
                <div class="section-tag">الخدمات</div>
                <h2 class="section-title">ماذا أقدم لك؟</h2>
                <p class="section-desc">حلول تقنية متكاملة لتطوير أعمالك الرقمية</p>
            </div>
            
            <div class="services-grid">
                <div class="service-card">
                    <div class="service-icon">📱</div>
                    <h3>تطوير تطبيقات الجوال</h3>
                    <p>تصميم وتطوير تطبيقات أصلية وهجينة لأنظمة Android و iOS بأحدث التقنيات وأعلى معايير الجودة</p>
                </div>
                
                <div class="service-card">
                    <div class="service-icon">🎨</div>
                    <h3>تصميم واجهات المستخدم</h3>
                    <p>تصميم واجهات مستخدم جذابة وسهلة الاستخدام مع التركيز على تجربة المستخدم وتحقيق أهداف العمل</p>
                </div>
                
                <div class="service-card">
                    <div class="service-icon">⚙️</div>
                    <h3>لوحات التحكم والإدارة</h3>
                    <p>بناء أنظمة إدارية متكاملة لإدارة المحتوى والمستخدمين والطلبات بكفاءة عالية وأمان تام</p>
                </div>
                
                <div class="service-card">
                    <div class="service-icon">🔒</div>
                    <h3>حماية وأمان التطبيقات</h3>
                    <p>تنفيذ معايير الأمان العالمية لحماية بيانات المستخدمين والتطبيق من الاختراق والتهديدات الأمنية</p>
                </div>
                
                <div class="service-card">
                    <div class="service-icon">🚀</div>
                    <h3>نشر وتحسين المتاجر</h3>
                    <p>رفع التطبيق على متاجر Google Play و App Store مع تحسين SEO للتطبيقات لزيادة التحميلات</p>
                </div>
                
                <div class="service-card">
                    <div class="service-icon">🛠️</div>
                    <h3>الصيانة والدعم الفني</h3>
                    <p>دعم فني مستمر وصيانة دورية لضمان استقرار التطبيق وتحديثه باستمرار لمواكبة التطورات</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section class="contact" id="contact">
        <div class="container">
            <div class="contact-grid">
                <div class="contact-info">
                    <h2>لنبدأ مشروعك القادم</h2>
                    <p>هل لديك فكرة تطبيق؟ دعنا نحولها إلى واقع ملموس. تواصل معي الآن للحصول على استشارة مجانية وعرض سعر مخصص لمشروعك.</p>
                    
                    <div class="contact-details">
                        <div class="contact-item">
                            <div class="contact-item-icon">📧</div>
                            <span>contact@ehab-essa.com</span>
                        </div>
                        <div class="contact-item">
                            <div class="contact-item-icon">📱</div>
                            <span>+20 123 456 7890</span>
                        </div>
                        <div class="contact-item">
                            <div class="contact-item-icon">📍</div>
                            <span>مصر - متاح للعمل عن بُعد عالمياً</span>
                        </div>
                    </div>
                </div>
                
                <form class="contact-form" onsubmit="handleSubmit(event)">
                    <div class="form-group">
                        <label>الاسم الكامل</label>
                        <input type="text" required placeholder="أدخل اسمك الكريم">
                    </div>
                    <div class="form-group">
                        <label>البريد الإلكتروني</label>
                        <input type="email" required placeholder="example@email.com">
                    </div>
                    <div class="form-group">
                        <label>رقم الهاتف</label>
                        <input type="tel" placeholder="رقم الهاتف (اختياري)">
                    </div>
                    <div class="form-group">
                        <label>تفاصيل المشروع</label>
                        <textarea required placeholder="اخبرني عن فكرة تطبيقك..."></textarea>
                    </div>
                    <button type="submit" class="submit-btn">إرسال الطلب</button>
                </form>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="footer-content">
            <div class="footer-logo">م. إيهاب عيسى</div>
            <p class="footer-text">المهندس إيهاب محمد عبدالله عيسى - خبير تطوير تطبيقات الجوال</p>
            
            <div class="footer-social">
                <a href="#" class="social-link" title="LinkedIn">in</a>
                <a href="#" class="social-link" title="GitHub">GH</a>
                <a href="#" class="social-link" title="Twitter">X</a>
                <a href="#" class="social-link" title="WhatsApp">WA</a>
            </div>
            
            <div class="footer-bottom">
                <p>© 2024 جميع الحقوق محفوظة | تم التطوير بواسطة المهندس إيهاب محمد عبدالله عيسى</p>
                <p style="margin-top: 10px; font-size: 0.8rem;">🔒 هذا الموقع محمي بأحدث معايير الأمان السيبراني</p>
            </div>
        </div>
    </footer>

    <!-- Install Button -->
    <button class="install-btn" id="installBtn" onclick="installApp()">
        <span>📲</span>
        <span>تثبيت التطبيق</span>
    </button>

    <script>
        // Security: Disable right click on protected elements
        document.querySelectorAll('.protected').forEach(el => {
            el.addEventListener('contextmenu', e => e.preventDefault());
        });

        // Loading Screen
        window.addEventListener('load', () => {
            setTimeout(() => {
                document.getElementById('loader').classList.add('hidden');
            }, 1500);
        });

        // Navbar Scroll Effect
        window.addEventListener('scroll', () => {
            const navbar = document.getElementById('navbar');
            if (window.scrollY > 50) {
                navbar.classList.add('scrolled');
            } else {
                navbar.classList.remove('scrolled');
            }
        });

        // Timeline Animation
        const observerOptions = {
            threshold: 0.2,
            rootMargin: "0px 0px -50px 0px"
        };

        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.classList.add('visible');
                }
            });
        }, observerOptions);

        document.querySelectorAll('.timeline-item').forEach(item => {
            observer.observe(item);
        });

        // Smooth Scroll
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({
                        behavior: 'smooth',
                        block: 'start'
                    });
                }
            });
        });

        // Mobile Menu Toggle
        function toggleMenu() {
            const navLinks = document.querySelector('.nav-links');
            navLinks.style.display = navLinks.style.display === 'flex' ? 'none' : 'flex';
        }

        // Form Submission
        function handleSubmit(e) {
            e.preventDefault();
            alert('شكراً لتواصلك! سأقوم بالرد عليك في أقرب وقت ممكن.');
            e.target.reset();
        }

        // PWA Install Prompt
        let deferredPrompt;
        const installBtn = document.getElementById('installBtn');

        window.addEventListener('beforeinstallprompt', (e) => {
            e.preventDefault();
            deferredPrompt = e;
            installBtn.classList.add('show');
        });

        function installApp() {
            if (deferredPrompt) {
                deferredPrompt.prompt();
                deferredPrompt.userChoice.then((choiceResult) => {
                    if (choiceResult.outcome === 'accepted') {
                        console.log('User accepted the install prompt');
                    }
                    deferredPrompt = null;
                    installBtn.classList.remove('show');
                });
            }
        }

        // Register Service Worker for PWA
        if ('serviceWorker' in navigator) {
            navigator.serviceWorker.register('data:text/javascript;base64,' + btoa(`
                self.addEventListener('install', e => {
                    e.waitUntil(
                        caches.open('ehab-essa-v1').then(cache => {
                            return cache.addAll(['/']);
                        })
                    );
                });
                self.addEventListener('fetch', e => {
                    e.respondWith(
                        caches.match(e.request).then(response => {
                            return response || fetch(e.request);
                        })
                    );
                });
            `)).then(() => console.log('Service Worker registered'))
              .catch(err => console.log('Service Worker registration failed'));
        }

        // Security: Prevent console inspection
        setInterval(() => {
            const before = new Date();
            debugger;
            const after = new Date();
            if (after - before > 100) {
                window.location.href = 'about:blank';
            }
        }, 1000);
    </script>
</body>
</html>
