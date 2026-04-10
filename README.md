# Casa--2026
Restaurant 
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Casa De Tata - Venez goûter la différence !</title>
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;600;700&family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --primary: #e74c3c;
            --secondary: #2c3e50;
            --accent: #c0392b;
            --light: #fafafa;
            --dark: #1a1a2e;
            --success: #27ae60;
            --whatsapp: #25d366;
            --orange: #ff6600;
        }

        body {
            font-family: 'Poppins', sans-serif;
            background: #f8f9fa;
            color: var(--dark);
            line-height: 1.6;
        }

        h1, h2, h3, .logo-text {
            font-family: 'Playfair Display', serif;
        }

        /* Header */
        header {
            background: white;
            box-shadow: 0 2px 20px rgba(0,0,0,0.1);
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
        }

        .header-content {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0.5rem 2rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 1rem;
        }

        .logo img {
            height: 60px;
            width: auto;
        }

        .logo-text {
            font-size: 1.5rem;
            font-weight: 700;
            color: var(--secondary);
        }

        .logo-text span {
            color: var(--primary);
        }

        nav {
            display: flex;
            gap: 2rem;
            align-items: center;
        }

        nav a {
            color: var(--secondary);
            text-decoration: none;
            font-weight: 500;
            cursor: pointer;
            position: relative;
        }

        nav a::after {
            content: '';
            position: absolute;
            bottom: -5px;
            left: 0;
            width: 0;
            height: 2px;
            background: var(--primary);
            transition: width 0.3s;
        }

        nav a:hover::after {
            width: 100%;
        }

        .cart-btn {
            background: var(--primary);
            color: white;
            border: none;
            padding: 0.8rem 1.5rem;
            border-radius: 50px;
            cursor: pointer;
            font-weight: 600;
            display: flex;
            align-items: center;
            gap: 0.5rem;
            position: relative;
        }

        .cart-badge {
            position: absolute;
            top: -8px;
            right: -8px;
            background: var(--orange);
            color: white;
            border-radius: 50%;
            width: 24px;
            height: 24px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 0.8rem;
            font-weight: 700;
        }

        /* Hero */
        .hero {
            margin-top: 80px;
            background: linear-gradient(rgba(0,0,0,0.6), rgba(0,0,0,0.6)), url('https://images.unsplash.com/photo-1414235077428-338989a2e8c0?ixlib=rb-4.0.3&auto=format&fit=crop&w=1920&q=80');
            background-size: cover;
            background-position: center;
            height: 600px;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            color: white;
        }

        .hero-content {
            max-width: 800px;
            padding: 2rem;
        }

        .hero-logo {
            width: 150px;
            height: 150px;
            background: white;
            border-radius: 50%;
            padding: 1rem;
            margin: 0 auto 2rem;
            box-shadow: 0 10px 30px rgba(0,0,0,0.3);
        }

        .hero-logo img {
            width: 100%;
            height: 100%;
            object-fit: contain;
        }

        .hero h1 {
            font-size: 3.5rem;
            margin-bottom: 1rem;
        }

        .tagline {
            font-size: 1.5rem;
            font-style: italic;
            margin-bottom: 2rem;
            color: #f1c40f;
        }

        .hero-buttons {
            display: flex;
            gap: 1rem;
            justify-content: center;
            flex-wrap: wrap;
        }

        .btn {
            padding: 1rem 2.5rem;
            border-radius: 50px;
            text-decoration: none;
            font-weight: 600;
            transition: all 0.3s;
            cursor: pointer;
            border: none;
            font-size: 1rem;
        }

        .btn-primary {
            background: var(--primary);
            color: white;
        }

        .btn-primary:hover {
            background: var(--accent);
            transform: translateY(-3px);
        }

        .btn-secondary {
            background: white;
            color: var(--dark);
        }

        /* Order Section */
        .order-section {
            background: white;
            padding: 4rem 2rem;
            margin: -50px auto 0;
            max-width: 1000px;
            border-radius: 20px;
            box-shadow: 0 10px 40px rgba(0,0,0,0.1);
            position: relative;
            z-index: 100;
        }

        .section-title {
            text-align: center;
            font-size: 2.5rem;
            margin-bottom: 3rem;
            color: var(--dark);
        }

        .section-title::after {
            content: '';
            display: block;
            width: 80px;
            height: 4px;
            background: var(--primary);
            margin: 1rem auto;
        }

        .order-options {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
        }

        .order-card {
            border: 2px solid #eee;
            border-radius: 20px;
            padding: 2rem;
            text-align: center;
            cursor: pointer;
            transition: all 0.3s;
        }

        .order-card:hover, .order-card.active {
            border-color: var(--primary);
            transform: translateY(-5px);
            box-shadow: 0 15px 30px rgba(0,0,0,0.1);
        }

        .order-card.active {
            background: #fff5f5;
        }

        .order-icon {
            width: 80px;
            height: 80px;
            margin: 0 auto 1rem;
            border-radius: 50%;
            overflow: hidden;
        }

        .order-icon img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        /* Daily Specials */
        .daily-specials {
            background: linear-gradient(135deg, var(--secondary) 0%, var(--dark) 100%);
            color: white;
            padding: 4rem 2rem;
            margin: 4rem 0;
        }

        .daily-specials .section-title {
            color: white;
        }

        .week-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
            gap: 1.5rem;
            max-width: 1200px;
            margin: 0 auto;
        }

        .day-card {
            background: rgba(255,255,255,0.1);
            backdrop-filter: blur(10px);
            padding: 1.5rem;
            border-radius: 15px;
            border: 1px solid rgba(255,255,255,0.2);
            transition: all 0.3s;
        }

        .day-card:hover {
            transform: translateY(-5px);
            background: rgba(255,255,255,0.15);
        }

        .day-card h4 {
            color: var(--primary);
            font-size: 1.2rem;
            margin-bottom: 1rem;
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }

        .day-card h4 img {
            width: 30px;
            height: 30px;
            border-radius: 50%;
            object-fit: cover;
        }

        .day-items {
            list-style: none;
            margin-bottom: 1rem;
        }

        .day-items li {
            padding: 0.5rem 0;
            border-bottom: 1px solid rgba(255,255,255,0.1);
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .day-items li:last-child {
            border-bottom: none;
        }

        .add-day-item {
            background: var(--success);
            color: white;
            border: none;
            padding: 0.3rem 0.8rem;
            border-radius: 20px;
            cursor: pointer;
            font-size: 0.8rem;
            font-weight: 600;
            transition: all 0.3s;
        }

        .add-day-item:hover {
            background: #229954;
            transform: scale(1.05);
        }

        /* Menu */
        .menu-container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 2rem;
        }

        .menu-category {
            margin-bottom: 4rem;
        }

        .category-header {
            display: flex;
            align-items: center;
            gap: 1rem;
            margin-bottom: 2rem;
            padding-bottom: 1rem;
            border-bottom: 3px solid var(--primary);
        }

        .category-icon {
            width: 60px;
            height: 60px;
            border-radius: 15px;
            overflow: hidden;
        }

        .category-icon img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .category-title {
            font-size: 2rem;
            color: var(--dark);
        }

        .menu-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 2rem;
        }

        .menu-item {
            background: white;
            border-radius: 20px;
            overflow: hidden;
            box-shadow: 0 5px 20px rgba(0,0,0,0.08);
            transition: all 0.3s;
            border: 2px solid transparent;
        }

        .menu-item:hover {
            transform: translateY(-10px);
            border-color: var(--primary);
        }

        .item-image {
            width: 100%;
            height: 220px;
            position: relative;
            overflow: hidden;
        }

        .item-image img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.3s;
        }

        .menu-item:hover .item-image img {
            transform: scale(1.1);
        }

        .item-badge {
            position: absolute;
            top: 1rem;
            right: 1rem;
            background: var(--primary);
            color: white;
            padding: 0.3rem 0.8rem;
            border-radius: 20px;
            font-size: 0.8rem;
            font-weight: 600;
        }

        .item-content {
            padding: 1.5rem;
        }

        .item-header {
            display: flex;
            justify-content: space-between;
            align-items: start;
            margin-bottom: 0.5rem;
        }

        .item-name {
            font-size: 1.2rem;
            font-weight: 600;
        }

        .item-price {
            font-size: 1.3rem;
            font-weight: 700;
            color: var(--primary);
        }

        .item-description {
            color: #666;
            font-size: 0.9rem;
            margin-bottom: 1rem;
        }

        .add-btn {
            width: 100%;
            background: var(--success);
            color: white;
            border: none;
            padding: 0.8rem;
            border-radius: 10px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s;
        }

        .add-btn:hover {
            background: #229954;
        }

        /* Cart */
        .cart-overlay {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.5);
            display: none;
            z-index: 2000;
        }

        .cart-overlay.active {
            display: block;
        }

        .cart-sidebar {
            position: fixed;
            top: 0;
            right: -450px;
            width: 450px;
            height: 100vh;
            background: white;
            box-shadow: -5px 0 30px rgba(0,0,0,0.2);
            transition: right 0.3s;
            z-index: 2001;
            display: flex;
            flex-direction: column;
        }

        .cart-sidebar.open {
            right: 0;
        }

        .cart-header {
            background: var(--secondary);
            color: white;
            padding: 1.5rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .close-cart {
            background: none;
            border: none;
            color: white;
            font-size: 1.5rem;
            cursor: pointer;
            width: 40px;
            height: 40px;
            border-radius: 50%;
        }

        .cart-items {
            flex: 1;
            overflow-y: auto;
            padding: 1.5rem;
        }

        .empty-cart {
            text-align: center;
            padding: 3rem;
            color: #999;
        }

        .cart-item {
            display: flex;
            gap: 1rem;
            padding: 1rem;
            background: #f8f9fa;
            border-radius: 15px;
            margin-bottom: 1rem;
            align-items: center;
        }

        .cart-item-image {
            width: 70px;
            height: 70px;
            border-radius: 10px;
            overflow: hidden;
        }

        .cart-item-image img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .cart-item-details {
            flex: 1;
        }

        .quantity-control {
            display: flex;
            align-items: center;
            gap: 0.5rem;
            margin-top: 0.5rem;
        }

        .qty-btn {
            width: 30px;
            height: 30px;
            border: 1px solid #ddd;
            background: white;
            border-radius: 8px;
            cursor: pointer;
        }

        .remove-item {
            background: none;
            border: none;
            color: #e74c3c;
            cursor: pointer;
            font-size: 1.2rem;
        }

        .cart-footer {
            background: #f8f9fa;
            padding: 1.5rem;
            border-top: 1px solid #eee;
        }

        .cart-total {
            display: flex;
            justify-content: space-between;
            font-size: 1.3rem;
            font-weight: 700;
            margin-bottom: 1rem;
        }

        .checkout-btn {
            width: 100%;
            background: var(--whatsapp);
            color: white;
            border: none;
            padding: 1rem;
            border-radius: 12px;
            font-size: 1.1rem;
            font-weight: 600;
            cursor: pointer;
        }

        /* Modal */
        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.6);
            z-index: 3000;
            justify-content: center;
            align-items: center;
            padding: 1rem;
        }

        .modal.active {
            display: flex;
        }

        .modal-content {
            background: white;
            border-radius: 20px;
            width: 100%;
            max-width: 600px;
            max-height: 90vh;
            overflow-y: auto;
        }

        .modal-header {
            background: linear-gradient(135deg, var(--primary), var(--accent));
            color: white;
            padding: 2rem;
            text-align: center;
        }

        .modal-body {
            padding: 2rem;
        }

        .form-group {
            margin-bottom: 1.5rem;
        }

        .form-group label {
            display: block;
            margin-bottom: 0.5rem;
            font-weight: 600;
        }

        .form-group input,
        .form-group select,
        .form-group textarea {
            width: 100%;
            padding: 0.8rem;
            border: 2px solid #e0e0e0;
            border-radius: 10px;
            font-family: inherit;
        }

        .payment-methods {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 1rem;
        }

        .payment-method {
            border: 2px solid #e0e0e0;
            border-radius: 12px;
            padding: 1rem;
            text-align: center;
            cursor: pointer;
        }

        .payment-method.selected {
            border-color: var(--primary);
            background: #fff5f5;
        }

        .modal-footer {
            display: flex;
            gap: 1rem;
            padding: 0 2rem 2rem;
        }

        .modal-footer .btn {
            flex: 1;
        }

        /* Events */
        .events-section {
            background: #f8f9fa;
            padding: 4rem 2rem;
        }

        .events-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
            max-width: 1200px;
            margin: 0 auto;
        }

        .event-card {
            background: white;
            border-radius: 20px;
            padding: 2rem;
            text-align: center;
            box-shadow: 0 10px 30px rgba(0,0,0,0.08);
        }

        .event-icon {
            width: 100px;
            height: 100px;
            margin: 0 auto 1.5rem;
            border-radius: 50%;
            overflow: hidden;
        }

        .event-icon img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .event-price {
            font-size: 1.8rem;
            color: var(--primary);
            font-weight: 700;
            margin: 1rem 0;
        }

        /* Contact */
        .contact-section {
            background: var(--secondary);
            color: white;
            padding: 4rem 2rem;
            text-align: center;
        }

        .contact-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
            max-width: 1000px;
            margin: 3rem auto 0;
        }

        .contact-card {
            background: rgba(255,255,255,0.1);
            padding: 2rem;
            border-radius: 15px;
        }

        .contact-icon {
            width: 60px;
            height: 60px;
            background: var(--primary);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 0 auto 1rem;
        }

        /* Footer */
        footer {
            background: var(--dark);
            color: white;
            text-align: center;
            padding: 2rem;
        }

        .footer-logo {
            height: 80px;
            margin-bottom: 1rem;
            filter: brightness(0) invert(1);
        }

        /* Toast */
        .toast {
            position: fixed;
            bottom: 100px;
            left: 50%;
            transform: translateX(-50%) translateY(100px);
            background: var(--dark);
            color: white;
            padding: 1rem 2rem;
            border-radius: 50px;
            opacity: 0;
            transition: all 0.3s;
            z-index: 4000;
        }

        .toast.show {
            opacity: 1;
            transform: translateX(-50%) translateY(0);
        }

        /* Responsive */
        @media (max-width: 768px) {
            .hero h1 { font-size: 2rem; }
            .cart-sidebar { width: 100%; right: -100%; }
            nav { display: none; }
        }
    </style>
</head>
<body>

    <header>
        <div class="header-content">
            <div class="logo">
                <img src="/upload/A69BB83C-1F64-4505-A8DE-47A2C7809F69.jpg" alt="Casa De Tata">
                <div class="logo-text">Casa De <span>Tata</span></div>
            </div>
            <nav>
                <a onclick="scrollToSection('menu')">Menu</a>
                <a onclick="scrollToSection('daily')">Plats du Jour</a>
                <a onclick="scrollToSection('events')">Événements</a>
                <a onclick="scrollToSection('contact')">Contact</a>
                <button class="cart-btn" onclick="toggleCart()">
                    Panier
                    <span class="cart-badge" id="cartCount">0</span>
                </button>
            </nav>
        </div>
    </header>

    <section class="hero">
        <div class="hero-content">
            <div class="hero-logo">
                <img src="/upload/A69BB83C-1F64-4505-A8DE-47A2C7809F69.jpg" alt="Logo">
            </div>
            <h1>Casa De Tata</h1>
            <p class="tagline">"Venez goûter la différence !"</p>
            <div class="hero-buttons">
                <button class="btn btn-primary" onclick="scrollToSection('menu')">Commander</button>
                <button class="btn btn-secondary" onclick="scrollToSection('contact')">Réserver</button>
            </div>
        </div>
    </section>

    <section class="order-section">
        <h2 class="section-title">Mode de commande</h2>
        <div class="order-options">
            <div class="order-card" onclick="selectOrderType('delivery')" id="delivery-card">
                <div class="order-icon">
                    <img src="https://images.unsplash.com/photo-1526367790999-015075668a5a?w=100&h=100&fit=crop" alt="Livraison">
                </div>
                <h3>Livraison</h3>
                <p>Livraison à domicile</p>
            </div>
            <div class="order-card" onclick="selectOrderType('pickup')" id="pickup-card">
                <div class="order-icon">
                    <img src="https://images.unsplash.com/photo-1556742049-0cfed4f6a45d?w=100&h=100&fit=crop" alt="À emporter">
                </div>
                <h3>À emporter</h3>
                <p>Retrait en 20-30 min</p>
            </div>
            <div class="order-card active" onclick="selectOrderType('dinein')" id="dinein-card">
                <div class="order-icon">
                    <img src="https://images.unsplash.com/photo-1517248135467-4c7edcad34c4?w=100&h=100&fit=crop" alt="Sur place">
                </div>
                <h3>Sur place</h3>
                <p>Réservation table</p>
            </div>
        </div>
    </section>

    <section class="daily-specials" id="daily">
        <h2 class="section-title">Plats du Jour - 3 000 FCFA</h2>
        <div class="week-grid">
            <div class="day-card">
                <h4>
                    <img src="https://images.unsplash.com/photo-1546069901-ba9599a7e63c?w=100&h=100&fit=crop" alt="Lundi">
                    Lundi
                </h4>
                <ul class="day-items">
                    <li>
                        <span>Sauce arachide</span>
                        <button class="add-day-item" onclick="addToCart('Sauce arachide (Plat du jour)', 3000, 'https://images.unsplash.com/photo-1546069901-ba9599a7e63c?w=100&h=100&fit=crop')">+</button>
                    </li>
                    <li>
                        <span>Saga Saga</span>
                        <button class="add-day-item" onclick="addToCart('Saga Saga (Plat du jour)', 3000, 'https://images.unsplash.com/photo-1546069901-ba9599a7e63c?w=100&h=100&fit=crop')">+</button>
                    </li>
                    <li>
                        <span>Woudjoula</span>
                        <button class="add-day-item" onclick="addToCart('Woudjoula (Plat du jour)', 3000, 'https://images.unsplash.com/photo-1546069901-ba9599a7e63c?w=100&h=100&fit=crop')">+</button>
                    </li>
                </ul>
            </div>

            <div class="day-card">
                <h4>
                    <img src="https://images.unsplash.com/photo-1512058564366-18510be2db19?w=100&h=100&fit=crop" alt="Mardi">
                    Mardi
                </h4>
                <ul class="day-items">
                    <li>
                        <span>Tchièp</span>
                        <button class="add-day-item" onclick="addToCart('Tchièp (Plat du jour)', 3000, 'https://images.unsplash.com/photo-1512058564366-18510be2db19?w=100&h=100&fit=crop')">+</button>
                    </li>
                    <li>
                        <span>Fonio</span>
                        <button class="add-day-item" onclick="addToCart('Fonio (Plat du jour)', 3000, 'https://images.unsplash.com/photo-1512058564366-18510be2db19?w=100&h=100&fit=crop')">+</button>
                    </li>
                </ul>
            </div>

            <div class="day-card">
                <h4>
                    <img src="https://images.unsplash.com/photo-1604329760661-e71dc83f8f26?w=100&h=100&fit=crop" alt="Mercredi">
                    Mercredi
                </h4>
                <ul class="day-items">
                    <li>
                        <span>Fakoye</span>
                        <button class="add-day-item" onclick="addToCart('Fakoye (Plat du jour)', 3000, 'https://images.unsplash.com/photo-1604329760661-e71dc83f8f26?w=100&h=100&fit=crop')">+</button>
                    </li>
                    <li>
                        <span>Djouka</span>
                        <button class="add-day-item" onclick="addToCart('Djouka (Plat du jour)', 3000, 'https://images.unsplash.com/photo-1604329760661-e71dc83f8f26?w=100&h=100&fit=crop')">+</button>
                    </li>
                </ul>
            </div>

            <div class="day-card">
                <h4>
                    <img src="https://images.unsplash.com/photo-1596560548464-f010549b84d7?w=100&h=100&fit=crop" alt="Jeudi">
                    Jeudi
                </h4>
                <ul class="day-items">
                    <li>
                        <span>Yassa</span>
                        <button class="add-day-item" onclick="addToCart('Yassa (Plat du jour)', 3000, 'https://images.unsplash.com/photo-1596560548464-f010549b84d7?w=100&h=100&fit=crop')">+</button>
                    </li>
                    <li>
                        <span>Tô ou Bachi</span>
                        <button class="add-day-item" onclick="addToCart('Tô ou Bachi (Plat du jour)', 3000, 'https://images.unsplash.com/photo-1596560548464-f010549b84d7?w=100&h=100&fit=crop')">+</button>
                    </li>
                </ul>
            </div>

            <div class="day-card">
                <h4>
                    <img src="https://images.unsplash.com/photo-1547592166-23ac45744acd?w=100&h=100&fit=crop" alt="Vendredi">
                    Vendredi
                </h4>
                <ul class="day-items">
                    <li>
                        <span>Soupe pattes bœuf</span>
                        <button class="add-day-item" onclick="addToCart('Soupe pattes de bœuf (Plat du jour)', 3000, 'https://images.unsplash.com/photo-1547592166-23ac45744acd?w=100&h=100&fit=crop')">+</button>
                    </li>
                    <li>
                        <span>Tchièp</span>
                        <button class="add-day-item" onclick="addToCart('Tchièp Vendredi (Plat du jour)', 3000, 'https://images.unsplash.com/photo-1547592166-23ac45744acd?w=100&h=100&fit=crop')">+</button>
                    </li>
                    <li>
                        <span>Attiéké Poisson</span>
                        <button class="add-day-item" onclick="addToCart('Attiéké Poisson (Plat du jour)', 3000, 'https://images.unsplash.com/photo-1547592166-23ac45744acd?w=100&h=100&fit=crop')">+</button>
                    </li>
                </ul>
            </div>
        </div>
    </section>

    <div class="menu-container" id="menu">
        <!-- Fast Food -->
        <div class="menu-category">
            <div class="category-header">
                <div class="category-icon">
                    <img src="https://images.unsplash.com/photo-1561758033-d89a9ad46330?w=100&h=100&fit=crop" alt="Fast Food">
                </div>
                <div>
                    <h2 class="category-title">Fast Food</h2>
                    <p style="color: #666;">Rapide et délicieux</p>
                </div>
            </div>
            <div class="menu-grid">
                <div class="menu-item">
                    <div class="item-image">
                        <img src="https://images.unsplash.com/photo-1609198092458-38a293c7ac4b?w=400&h=300&fit=crop" alt="Pastels">
                    </div>
                    <div class="item-content">
                        <div class="item-header">
                            <div>
                                <div class="item-name">Pastels</div>
                                <div class="item-description">Chaussons frits farcis au poisson</div>
                            </div>
                            <div class="item-price">1 000 F</div>
                        </div>
                        <button class="add-btn" onclick="addToCart('Pastels', 1000, 'https://images.unsplash.com/photo-1609198092458-38a293c7ac4b?w=100&h=100&fit=crop')">+ Ajouter</button>
                    </div>
                </div>

                <div class="menu-item">
                    <div class="item-image">
                        <img src="https://images.unsplash.com/photo-1528735602780-2552fd46c7af?w=400&h=300&fit=crop" alt="Sandwich">
                    </div>
                    <div class="item-content">
                        <div class="item-header">
                            <div>
                                <div class="item-name">Sandwich</div>
                                <div class="item-description">Sandwich garni frais</div>
                            </div>
                            <div class="item-price">1 000 F</div>
                        </div>
                        <button class="add-btn" onclick="addToCart('Sandwich', 1000, 'https://images.unsplash.com/photo-1528735602780-2552fd46c7af?w=100&h=100&fit=crop')">+ Ajouter</button>
                    </div>
                </div>

                <div class="menu-item">
                    <div class="item-image">
                        <img src="https://images.unsplash.com/photo-1561651823-34a0658ebc9d?w=400&h=300&fit=crop" alt="Chawarma">
                        <span class="item-badge">Best-seller</span>
                    </div>
                    <div class="item-content">
                        <div class="item-header">
                            <div>
                                <div class="item-name">Chawarma</div>
                                <div class="item-description">Viande grillée façon libanaise</div>
                            </div>
                            <div class="item-price">2 000 F</div>
                        </div>
                        <button class="add-btn" onclick="addToCart('Chawarma', 2000, 'https://images.unsplash.com/photo-1561651823-34a0658ebc9d?w=100&h=100&fit=crop')">+ Ajouter</button>
                    </div>
                </div>

                <div class="menu-item">
                    <div class="item-image">
                        <img src="https://images.unsplash.com/photo-1568901346375-23c9450c58cd?w=400&h=300&fit=crop" alt="Burger">
                    </div>
                    <div class="item-content">
                        <div class="item-header">
                            <div>
                                <div class="item-name">Burger</div>
                                <div class="item-description">Steak juteux et frites</div>
                            </div>
                            <div class="item-price">2 000 F</div>
                        </div>
                        <button class="add-btn" onclick="addToCart('Burger', 2000, 'https://images.unsplash.com/photo-1568901346375-23c9450c58cd?w=100&h=100&fit=crop')">+ Ajouter</button>
                    </div>
                </div>

                <div class="menu-item">
                    <div class="item-image">
                        <img src="https://images.unsplash.com/photo-1534422298391-e4f8c172dddb?w=400&h=300&fit=crop" alt="Nems">
                    </div>
                    <div class="item-content">
                        <div class="item-header">
                            <div>
                                <div class="item-name">Nems</div>
                                <div class="item-description">Rouleaux de printemps croustillants</div>
                            </div>
                            <div class="item-price">3 000 F</div>
                        </div>
                        <button class="add-btn" onclick="addToCart('Nems', 3000, 'https://images.unsplash.com/photo-1534422298391-e4f8c172dddb?w=100&h=100&fit=crop')">+ Ajouter</button>
                    </div>
                </div>

                <div class="menu-item">
                    <div class="item-image">
                        <img src="https://images.unsplash.com/photo-1626645738196-c2a7c87a8f58?w=400&h=300&fit=crop" alt="KFC">
                    </div>
                    <div class="item-content">
                        <div class="item-header">
                            <div>
                                <div class="item-name">KFC Style</div>
                                <div class="item-description">Poulet pané croustillant</div>
                            </div>
                            <div class="item-price">3 000 F</div>
                        </div>
                        <button class="add-btn" onclick="addToCart('KFC Style', 3000, 'https://images.unsplash.com/photo-1626645738196-c2a7c87a8f58?w=100&h=100&fit=crop')">+ Ajouter</button>
                    </div>
                </div>

                <div class="menu-item">
                    <div class="item-image">
                        <img src="https://images.unsplash.com/photo-1565299624946-b28f40a0ae38?w=400&h=300&fit=crop" alt="Pizza">
                    </div>
                    <div class="item-content">
                        <div class="item-header">
                            <div>
                                <div class="item-name">Pizza</div>
                                <div class="item-description">Pâte fine et garnie</div>
                            </div>
                            <div class="item-price">3 000 F</div>
                        </div>
                        <button class="add-btn" onclick="addToCart('Pizza', 3000, 'https://images.unsplash.com/photo-1565299624946-b28f40a0ae38?w=100&h=100&fit=crop')">+ Ajouter</button>
                    </div>
                </div>
            </div>
        </div>

        <!-- Grillades -->
        <div class="menu-category">
            <div class="category-header">
                <div class="category-icon">
                    <img src="https://images.unsplash.com/photo-1544025162-d76694265947?w=100&h=100&fit=crop" alt="Grillades">
                </div>
                <div>
                    <h2 class="category-title">Grillades</h2>
                    <p style="color: #666;">Au feu de bois - À partir de 3 000 FCFA</p>
                </div>
            </div>
            <div class="menu-grid">
                <div class="menu-item">
                    <div class="item-image">
                        <img src="https://images.unsplash.com/photo-1598103442097-8b74394b95c6?w=400&h=300&fit=crop" alt="Poulet braisé">
                    </div>
                    <div class="item-content">
                        <div class="item-header">
                            <div>
                                <div class="item-name">Poulet Braisé</div>
                                <div class="item-description">Poulet mariné grillé sur charbon</div>
                            </div>
                            <div class="item-price">3 000 F</div>
                        </div>
                        <button class="add-btn" onclick="addToCart('Poulet Braisé', 3000, 'https://images.unsplash.com/photo-1598103442097-8b74394b95c6?w=100&h=100&fit=crop')">+ Ajouter</button>
                    </div>
                </div>

                <div class="menu-item">
                    <div class="item-image">
                        <img src="https://images.unsplash.com/photo-1615141982880-1313d06a7db9?w=400&h=300&fit=crop" alt="Poisson braisé">
                    </div>
                    <div class="item-content">
                        <div class="item-header">
                            <div>
                                <div class="item-name">Poisson Braisé</div>
                                <div class="item-description">Poisson frais grillé</div>
                            </div>
                            <div class="item-price">3 000 F</div>
                        </div>
                        <button class="add-btn" onclick="addToCart('Poisson Braisé', 3000, 'https://images.unsplash.com/photo-1615141982880-1313d06a7db9?w=100&h=100&fit=crop')">+ Ajouter</button>
                    </div>
                </div>

                <div class="menu-item">
                    <div class="item-image">
                        <img src="https://images.unsplash.com/photo-1555939594-58d7cb561ad1?w=400&h=300&fit=crop" alt="Brochettes">
                    </div>
                    <div class="item-content">
                        <div class="item-header">
                            <div>
                                <div class="item-name">Brochettes de Filet</div>
                                <div class="item-description">Bœuf mariné grillé</div>
                            </div>
                            <div class="item-price">3 000 F</div>
                        </div>
                        <button class="add-btn" onclick="addToCart('Brochettes de Filet', 3000, 'https://images.unsplash.com/photo-1555939594-58d7cb561ad1?w=100&h=100&fit=crop')">+ Ajouter</button>
                    </div>
                </div>

                <div class="menu-item">
                    <div class="item-image">
                        <img src="https://images.unsplash.com/photo-1544025162-d76694265947?w=400&h=300&fit=crop" alt="Choukouya viande">
                    </div>
                    <div class="item-content">
                        <div class="item-header">
                            <div>
                                <div class="item-name">Choukouya Viande</div>
                                <div class="item-description">Viande séchée épicée</div>
                            </div>
                            <div class="item-price">3 000 F</div>
                        </div>
                        <button class="add-btn" onclick="addToCart('Choukouya Viande', 3000, 'https://images.unsplash.com/photo-1544025162-d76694265947?w=100&h=100&fit=crop')">+ Ajouter</button>
                    </div>
                </div>

                <div class="menu-item">
                    <div class="item-image">
                        <img src="https://images.unsplash.com/photo-1606728035253-49e8a23146de?w=400&h=300&fit=crop" alt="Choukouya poulet">
                    </div>
                    <div class="item-content">
                        <div class="item-header">
                            <div>
                                <div class="item-name">Choukouya Poulet</div>
                                <div class="item-description">Poulet séché aux épices</div>
                            </div>
                            <div class="item-price">3 000 F</div>
                        </div>
                        <button class="add-btn" onclick="addToCart('Choukouya Poulet', 3000, 'https://images.unsplash.com/photo-1606728035253-49e8a23146de?w=100&h=100&fit=crop')">+ Ajouter</button>
                    </div>
                </div>
            </div>
        </div>

        <!-- Boissons Chaudes -->
        <div class="menu-category">
            <div class="category-header">
                <div class="category-icon">
                    <img src="https://images.unsplash.com/photo-1495474472287-4d71bcdd2085?w=100&h=100&fit=crop" alt="Boissons chaudes">
                </div>
                <div>
                    <h2 class="category-title">Boissons Chaudes</h2>
                </div>
            </div>
            <div class="menu-grid">
                <div class="menu-item">
                    <div class="item-image">
                        <img src="https://images.unsplash.com/photo-1572442388796-11668a67e53d?w=400&h=300&fit=crop" alt="Café au lait">
                    </div>
                    <div class="item-content">
                        <div class="item-header">
                            <div class="item-name">Café au Lait</div>
                            <div class="item-price">1 000 F</div>
                        </div>
                        <button class="add-btn" onclick="addToCart('Café au Lait', 1000, 'https://images.unsplash.com/photo-1572442388796-11668a67e53d?w=100&h=100&fit=crop')">+ Ajouter</button>
                    </div>
                </div>

                <div class="menu-item">
                    <div class="item-image">
                        <img src="https://images.unsplash.com/photo-1514432324607-a09d9b4aefdd?w=400&h=300&fit=crop" alt="Café expresso">
                    </div>
                    <div class="item-content">
                        <div class="item-header">
                            <div class="item-name">Café Expresso</div>
                            <div class="item-price">1 000 F</div>
                        </div>
                        <button class="add-btn" onclick="addToCart('Café Expresso', 1000, 'https://images.unsplash.com/photo-1514432324607-a09d9b4aefdd?w=100&h=100&fit=crop')">+ Ajouter</button>
                    </div>
                </div>

                <div class="menu-item">
                    <div class="item-image">
                        <img src="https://images.unsplash.com/photo-1497515114629-f71d768fd07c?w=400&h=300&fit=crop" alt="Café noir">
                    </div>
                    <div class="item-content">
                        <div class="item-header">
                            <div class="item-name">Café Noir</div>
                            <div class="item-price">500 F</div>
                        </div>
                        <button class="add-btn" onclick="addToCart('Café Noir', 500, 'https://images.unsplash.com/photo-1497515114629-f71d768fd07c?w=100&h=100&fit=crop')">+ Ajouter</button>
                    </div>
                </div>

                <div class="menu-item">
                    <div class="item-image">
                        <img src="https://images.unsplash.com/photo-1597481499750-3e6b22637e12?w=400&h=300&fit=crop" alt="Thé Lipton">
                    </div>
                    <div class="item-content">
                        <div class="item-header">
                            <div class="item-name">Thé Lipton</div>
                            <div class="item-price">500 F</div>
                        </div>
                        <button class="add-btn" onclick="addToCart('Thé Lipton', 500, 'https://images.unsplash.com/photo-1597481499750-3e6b22637e12?w=100&h=100&fit=crop')">+ Ajouter</button>
                    </div>
                </div>

                <div class="menu-item">
                    <div class="item-image">
                        <img src="https://images.unsplash.com/photo-1564890369478-c89ca6d9cde9?w=400&h=300&fit=crop" alt="Kinkeliba">
                    </div>
                    <div class="item-content">
                        <div class="item-header">
                            <div class="item-name">Kinkeliba</div>
                            <div class="item-price">500 F</div>
                        </div>
                        <button class="add-btn" onclick="addToCart('Kinkeliba', 500, 'https://images.unsplash.com/photo-1564890369478-c89ca6d9cde9?w=100&h=100&fit=crop')">+ Ajouter</button>
                    </div>
                </div>
            </div>
        </div>

        <!-- Boissons Fraîches -->
        <div class="menu-category">
            <div class="category-header">
                <div class="category-icon">
                    <img src="https://images.unsplash.com/photo-1544145945-f90425340c7e?w=100&h=100&fit=crop" alt="Boissons fraîches">
                </div>
                <div>
                    <h2 class="category-title">Boissons Fraîches</h2>
                </div>
            </div>
            <div class="menu-grid">
                <div class="menu-item">
                    <div class="item-image">
                        <img src="https://images.unsplash.com/photo-1623065422902-30a2d299bbe4?w=400&h=300&fit=crop" alt="Jus 1L">
                    </div>
                    <div class="item-content">
                        <div class="item-header">
                            <div>
                                <div class="item-name">Jus Naturel 1L</div>
                                <div class="item-description">Frais pressé</div>
                            </div>
                            <div class="item-price">2 000 F</div>
                        </div>
                        <button class="add-btn" onclick="addToCart('Jus 1L', 2000, 'https://images.unsplash.com/photo-1623065422902-30a2d299bbe4?w=100&h=100&fit=crop')">+ Ajouter</button>
                    </div>
                </div>

                <div class="menu-item">
                    <div class="item-image">
                        <img src="https://images.unsplash.com/photo-1622483767028-3f66f32aef97?w=400&h=300&fit=crop" alt="Cannettes">
                    </div>
                    <div class="item-content">
                        <div class="item-header">
                            <div class="item-name">Cannettes</div>
                            <div class="item-price">1 000 F</div>
                        </div>
                        <button class="add-btn" onclick="addToCart('Cannettes', 1000, 'https://images.unsplash.com/photo-1622483767028-3f66f32aef97?w=100&h=100&fit=crop')">+ Ajouter</button>
                    </div>
                </div>

                <div class="menu-item">
                    <div class="item-image">
                        <img src="https://images.unsplash.com/photo-1546173159-315724a31696?w=400&h=300&fit=crop" alt="Jus locaux">
                    </div>
                    <div class="item-content">
                        <div class="item-header">
                            <div>
                                <div class="item-name">Jus Locaux</div>
                                <div class="item-description">Bissap, Gingembre, Tamarin</div>
                            </div>
                            <div class="item-price">500 F</div>
                        </div>
                        <button class="add-btn" onclick="addToCart('Jus Locaux', 500, 'https://images.unsplash.com/photo-1546173159-315724a31696?w=100&h=100&fit=crop')">+ Ajouter</button>
                    </div>
                </div>

                <div class="menu-item">
                    <div class="item-image">
                        <img src="https://images.unsplash.com/photo-1548839140-29a749e1cf4d?w=400&h=300&fit=crop" alt="Eau minérale">
                    </div>
                    <div class="item-content">
                        <div class="item-header">
                            <div class="item-name">Eau Minérale</div>
                            <div class="item-price">250 F</div>
                        </div>
                        <button class="add-btn" onclick="addToCart('Eau Minérale', 250, 'https://images.unsplash.com/photo-1548839140-29a749e1cf4d?w=100&h=100&fit=crop')">+ Ajouter</button>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- Events -->
    <section class="events-section" id="events">
        <div class="menu-container">
            <h2 class="section-title">Événements sur Commande</h2>
            <div class="events-grid">
                <div class="event-card">
                    <div class="event-icon">
                        <img src="https://images.unsplash.com/photo-1565958011703-44f9829ba187?w=200&h=200&fit=crop" alt="Anniversaire">
                    </div>
                    <h3>Gâteaux d'Anniversaire</h3>
                    <p>Personnalisés selon vos goûts</p>
                    <div class="event-price">7 500 FCFA</div>
                    <button class="btn btn-primary" onclick="openEventModal('Anniversaire')">Commander</button>
                </div>

                <div class="event-card">
                    <div class="event-icon">
                        <img src="https://images.unsplash.com/photo-1535254973040-607b474cb50d?w=200&h=200&fit=crop" alt="Mariage">
                    </div>
                    <h3>Gâteaux de Mariage</h3>
                    <p>Pièces montées élégantes</p>
                    <div class="event-price">30 000 FCFA</div>
                    <button class="btn btn-primary" onclick="openEventModal('Mariage')">Commander</button>
                </div>

                <div class="event-card">
                    <div class="event-icon">
                        <img src="https://images.unsplash.com/photo-1558326567-98ae2405596b?w=200&h=200&fit=crop" alt="Petits fours">
                    </div>
                    <h3>Plateaux Petits Fours</h3>
                    <p>Assortiments de mignardises</p>
                    <div class="event-price">10 000 FCFA</div>
                    <button class="btn btn-primary" onclick="openEventModal('Petits Fours')">Commander</button>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact -->
    <section class="contact-section" id="contact">
        <h2 class="section-title" style="color: white;">Contact</h2>
        <div class="contact-grid">
            <div class="contact-card">
                <div class="contact-icon">📞</div>
                <h3>Téléphone</h3>
                <p>+223 70 60 45 60</p>
                <button class="btn btn-secondary" onclick="window.location.href='tel:+22370604560'">Appeler</button>
            </div>

            <div class="contact-card">
                <div class="contact-icon" style="background: var(--whatsapp);">💬</div>
                <h3>WhatsApp</h3>
                <p>Commande directe</p>
                <button class="btn btn-primary" style="background: var(--whatsapp);" onclick="window.open('https://wa.me/22370604560', '_blank')">WhatsApp</button>
            </div>

            <div class="contact-card">
                <div class="contact-icon" style="background: var(--orange);">📱</div>
                <h3>Orange Money</h3>
                <p>+223 70 60 45 60</p>
            </div>
        </div>
    </section>

    <footer>
        <img src="/upload/A69BB83C-1F64-4505-A8DE-47A2C7809F69.jpg" alt="Logo" class="footer-logo">
        <h3>Casa De Tata</h3>
        <p>"Venez goûter la différence !"</p>
        <p style="margin-top: 1rem; opacity: 0.7;">© 2024 - Tous droits réservés</p>
    </footer>

    <!-- Cart -->
    <div class="cart-overlay" id="cartOverlay" onclick="toggleCart()"></div>
    <div class="cart-sidebar" id="cartSidebar">
        <div class="cart-header">
            <h2>Votre Panier</h2>
            <button class="close-cart" onclick="toggleCart()">✕</button>
        </div>
        <div class="cart-items" id="cartItems">
            <div class="empty-cart">
                <p>Votre panier est vide</p>
            </div>
        </div>
        <div class="cart-footer">
            <div class="cart-total">
                <span>Total:</span>
                <span id="cartTotal">0 FCFA</span>
            </div>
            <button class="checkout-btn" onclick="openCheckoutModal()">Commander par WhatsApp</button>
        </div>
    </div>

    <!-- Checkout Modal -->
    <div class="modal" id="checkoutModal">
        <div class="modal-content">
            <div class="modal-header">
                <h2>Finaliser la commande</h2>
            </div>
            <div class="modal-body">
                <div class="form-group">
                    <label>Type de commande</label>
                    <input type="text" id="orderTypeDisplay" readonly>
                </div>
                <div class="form-group">
                    <label>Nom complet *</label>
                    <input type="text" id="customerName" placeholder="Votre nom">
                </div>
                <div class="form-group">
                    <label>Téléphone *</label>
                    <input type="tel" id="customerPhone" placeholder="70 60 45 60">
                </div>
                <div class="form-group" id="addressGroup">
                    <label>Adresse de livraison *</label>
                    <textarea id="deliveryAddress" rows="3"></textarea>
                </div>
                <div class="form-group">
                    <label>Mode de paiement</label>
                    <div class="payment-methods">
                        <div class="payment-method selected" onclick="selectPayment('orange')">
                            <div style="font-size: 2rem;">📱</div>
                            <div>Orange Money</div>
                            <small>+223 70 60 45 60</small>
                        </div>
                        <div class="payment-method" onclick="selectPayment('cash')">
                            <div style="font-size: 2rem;">💵</div>
                            <div>Espèces</div>
                            <small>À la livraison</small>
                        </div>
                    </div>
                </div>
                <div class="form-group">
                    <label>Notes</label>
                    <textarea id="orderNotes" rows="2" placeholder="Allergies, préférences..."></textarea>
                </div>
            </div>
            <div class="modal-footer">
                <button class="btn btn-secondary" onclick="closeCheckoutModal()">Annuler</button>
                <button class="btn btn-primary" onclick="sendOrder()">Confirmer</button>
            </div>
        </div>
    </div>

    <!-- Event Modal -->
    <div class="modal" id="eventModal">
        <div class="modal-content">
            <div class="modal-header">
                <h2>Commande Événement</h2>
            </div>
            <div class="modal-body">
                <div class="form-group">
                    <label>Type</label>
                    <input type="text" id="eventType" readonly>
                </div>
                <div class="form-group">
                    <label>Date de l'événement *</label>
                    <input type="date" id="eventDate">
                </div>
                <div class="form-group">
                    <label>Nombre de personnes *</label>
                    <input type="number" id="guestCount" placeholder="50">
                </div>
                <div class="form-group">
                    <label>Contact *</label>
                    <input type="text" id="eventContact" placeholder="Nom et téléphone">
                </div>
                <div class="form-group">
                    <label>Détails</label>
                    <textarea id="eventDetails" rows="3"></textarea>
                </div>
            </div>
            <div class="modal-footer">
                <button class="btn btn-secondary" onclick="closeEventModal()">Annuler</button>
                <button class="btn btn-primary" onclick="sendEventOrder()">Envoyer</button>
            </div>
        </div>
    </div>

    <div class="toast" id="toast">Article ajouté !</div>

    <script>
        let cart = [];
        let orderType = 'dinein';
        let paymentMethod = 'orange';

        function selectOrderType(type) {
            orderType = type;
            document.querySelectorAll('.order-card').forEach(c => c.classList.remove('active'));
            document.getElementById(type + '-card').classList.add('active');
        }

        function addToCart(name, price, image) {
            const existing = cart.find(item => item.name === name);
            if (existing) {
                existing.quantity++;
            } else {
                cart.push({ name, price, quantity: 1, image });
            }
            updateCart();
            showToast();
        }

        function removeFromCart(index) {
            cart.splice(index, 1);
            updateCart();
        }

        function updateQuantity(index, delta) {
            cart[index].quantity += delta;
            if (cart[index].quantity <= 0) removeFromCart(index);
            else updateCart();
        }

        function updateCart() {
            const container = document.getElementById('cartItems');
            const count = document.getElementById('cartCount');
            const total = document.getElementById('cartTotal');
            
            const itemCount = cart.reduce((sum, item) => sum + item.quantity, 0);
            const totalPrice = cart.reduce((sum, item) => sum + item.price * item.quantity, 0);
            
            count.textContent = itemCount;
            total.textContent = totalPrice.toLocaleString() + ' FCFA';
            
            if (cart.length === 0) {
                container.innerHTML = '<div class="empty-cart"><p>Votre panier est vide</p></div>';
            } else {
                container.innerHTML = cart.map((item, i) => `
                    <div class="cart-item">
                        <div class="cart-item-image">
                            <img src="${item.image}" alt="${item.name}">
                        </div>
                        <div class="cart-item-details">
                            <div style="font-weight: 600;">${item.name}</div>
                            <div style="color: var(--primary); font-weight: 600;">${item.price.toLocaleString()} F</div>
                            <div class="quantity-control">
                                <button class="qty-btn" onclick="updateQuantity(${i}, -1)">-</button>
                                <span>${item.quantity}</span>
                                <button class="qty-btn" onclick="updateQuantity(${i}, 1)">+</button>
                            </div>
                        </div>
                        <button class="remove-item" onclick="removeFromCart(${i})">🗑️</button>
                    </div>
                `).join('');
            }
        }

        function toggleCart() {
            document.getElementById('cartOverlay').classList.toggle('active');
            document.getElementById('cartSidebar').classList.toggle('open');
        }

        function showToast() {
            const toast = document.getElementById('toast');
            toast.classList.add('show');
            setTimeout(() => toast.classList.remove('show'), 2000);
        }

        function openCheckoutModal() {
            if (cart.length === 0) {
                alert('Panier vide !');
                return;
            }
            const types = {delivery: 'Livraison', pickup: 'À emporter', dinein: 'Sur place'};
            document.getElementById('orderTypeDisplay').value = types[orderType];
            document.getElementById('addressGroup').style.display = orderType === 'delivery' ? 'block' : 'none';
            document.getElementById('checkoutModal').classList.add('active');
            toggleCart();
        }

        function closeCheckoutModal() {
            document.getElementById('checkoutModal').classList.remove('active');
        }

        function selectPayment(method) {
            paymentMethod = method;
            document.querySelectorAll('.payment-method').forEach(m => m.classList.remove('selected'));
            event.currentTarget.classList.add('selected');
        }

        function sendOrder() {
            const name = document.getElementById('customerName').value;
            const phone = document.getElementById('customerPhone').value;
            const address = document.getElementById('deliveryAddress').value;
            
            if (!name || !phone || (orderType === 'delivery' && !address)) {
                alert('Veuillez remplir tous les champs obligatoires');
                return;
            }
            
            const total = cart.reduce((sum, item) => sum + item.price * item.quantity, 0);
            let msg = `🍽️ COMMANDE CASA DE TATA\n\n👤 ${name}\n📞 ${phone}\n📦 ${orderType === 'delivery' ? 'Livraison' : orderType === 'pickup' ? 'À emporter' : 'Sur place'}\n`;
            if (orderType === 'delivery') msg += `📍 ${address}\n`;
            msg += `\n🛒 Commande:\n`;
            cart.forEach(item => {
                msg += `• ${item.name} x${item.quantity} = ${(item.price * item.quantity).toLocaleString()}F\n`;
            });
            msg += `\n💰 Total: ${total.toLocaleString()} FCFA\n💳 ${paymentMethod === 'orange' ? 'Orange Money' : 'Espèces'}\n`;
            
            const notes = document.getElementById('orderNotes').value;
            if (notes) msg += `\n📝 ${notes}`;
            
            window.open(`https://wa.me/22370604560?text=${encodeURIComponent(msg)}`, '_blank');
            cart = [];
            updateCart();
            closeCheckoutModal();
        }

        function openEventModal(type) {
            document.getElementById('eventType').value = type;
            document.getElementById('eventModal').classList.add('active');
        }

        function closeEventModal() {
            document.getElementById('eventModal').classList.remove('active');
        }

        function sendEventOrder() {
            const type = document.getElementById('eventType').value;
            const date = document.getElementById('eventDate').value;
            const guests = document.getElementById('guestCount').value;
            const contact = document.getElementById('eventContact').value;
            
            if (!date || !guests || !contact) {
                alert('Veuillez remplir tous les champs');
                return;
            }
            
            let msg = `🎉 ÉVÉNEMENT - ${type}\n📅 Date: ${date}\n👥 Personnes: ${guests}\n📞 Contact: ${contact}\n`;
            const details = document.getElementById('eventDetails').value;
            if (details) msg += `\n📝 ${details}`;
            
            window.open(`https://wa.me/22370604560?text=${encodeURIComponent(msg)}`, '_blank');
            closeEventModal();
        }

        function scrollToSection(id) {
            document.getElementById(id).scrollIntoView({behavior: 'smooth'});
        }

        // Close modals on outside click
        document.querySelectorAll('.modal').forEach(m => {
            m.addEventListener('click', function(e) {
                if (e.target === this) this.classList.remove('active');
            });
        });
    </script>

</body>
</html>
