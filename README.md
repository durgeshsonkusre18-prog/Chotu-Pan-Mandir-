# Chotu Pan Mandir <!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Chhotu Pan Mandir | Online Menu</title>
    <style>
        :root {
            --gold: #D4AF37;
            --dark-bg: #1a1a1a;
            --card-bg: #2d2d2d;
            --text-color: #ffffff;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: var(--dark-bg);
            color: var(--text-color);
            margin: 0;
            padding: 0;
        }

        header {
            background: linear-gradient(rgba(0,0,0,0.7), rgba(0,0,0,0.7)), url('https://images.unsplash.com/photo-1621932953986-15fcf084da0f?auto=format&fit=crop&q=80');
            background-size: cover;
            background-position: center;
            text-align: center;
            padding: 50px 20px;
            border-bottom: 3px solid var(--gold);
        }

        h1 {
            color: var(--gold);
            font-size: 2.5rem;
            margin: 0;
            text-transform: uppercase;
            letter-spacing: 2px;
        }

        .container {
            max-width: 1000px;
            margin: 20px auto;
            padding: 10px;
        }

        .section-title {
            border-left: 5px solid var(--gold);
            padding-left: 15px;
            margin: 30px 0 20px;
            font-size: 1.5rem;
            color: var(--gold);
        }

        .menu-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(160px, 1fr));
            gap: 15px;
        }

        .menu-item {
            background-color: var(--card-bg);
            padding: 15px;
            border-radius: 10px;
            text-align: center;
            transition: transform 0.3s;
            border: 1px solid transparent;
        }

        .menu-item:hover {
            transform: translateY(-5px);
            border-color: var(--gold);
        }

        .item-name {
            display: block;
            font-weight: bold;
            margin-bottom: 8px;
            height: 40px;
        }

        .item-price {
            color: var(--gold);
            font-size: 1.2rem;
            font-weight: bold;
        }

        .btn-order {
            display: block;
            width: 100%;
            padding: 10px;
            margin-top: 10px;
            background-color: var(--gold);
            color: black;
            text-decoration: none;
            border-radius: 5px;
            font-weight: bold;
            font-size: 0.9rem;
        }

        footer {
            text-align: center;
            padding: 40px;
            font-size: 0.9rem;
            opacity: 0.7;
        }
    </style>
</head>
<body>

<header>
    <h1>CHHOTU PAN MANDIR</h1>
    <p>Premium Quality & Royal Taste</p>
</header>

<div class="container">
    
    <h2 class="section-title">Exclusive Paan Menu</h2>
    <div class="menu-grid">
        <div class="menu-item">
            <span class="item-name">Sada Paan</span>
            <span class="item-price">₹15</span>
            <a href="#" class="btn-order">Order Now</a>
        </div>
        <div class="menu-item">
            <span class="item-name">Chatni Chaman</span>
            <span class="item-price">₹20</span>
            <a href="#" class="btn-order">Order Now</a>
        </div>
        <div class="menu-item">
            <span class="item-name">Masala Paan</span>
            <span class="item-price">₹25</span>
            <a href="#" class="btn-order">Order Now</a>
        </div>
        <div class="menu-item">
            <span class="item-name">Meenakshi Paan</span>
            <span class="item-price">₹30</span>
            <a href="#" class="btn-order">Order Now</a>
        </div>
        <div class="menu-item">
            <span class="item-name">Karanji Paan</span>
            <span class="item-price">₹50</span>
            <a href="#" class="btn-order">Order Now</a>
        </div>
    </div>

    <h2 class="section-title">Cigarette Varieties</h2>
    <div class="menu-grid">
        <div class="menu-item">
            <span class="item-name">Badi Gold</span>
            <span class="item-price">₹240</span>
            <a href="#" class="btn-order">Order Now</a>
        </div>
        <div class="menu-item">
            <span class="item-name">Benson (20pc)</span>
            <span class="item-price">₹480</span>
            <a href="#" class="btn-order">Order Now</a>
        </div>
        <div class="menu-item">
            <span class="item-name">Advance</span>
            <span class="item-price">₹240</span>
            <a href="#" class="btn-order">Order Now</a>
        </div>
        <div class="menu-item">
            <span class="item-name">Marlboro Double</span>
            <span class="item-price">₹240</span>
            <a href="#" class="btn-order">Order Now</a>
        </div>
        <div class="menu-item">
            <span class="item-name">Classic Clove</span>
            <span class="item-price">₹150</span>
            <a href="#" class="btn-order">Order Now</a>
        </div>
        <div class="menu-item">
            <span class="item-name">Chhoti Gold</span>
            <span class="item-price">₹120</span>
            <a href="#" class="btn-order">Order Now</a>
        </div>
    </div>

</div>

<footer>
    <p>&copy; 2026 Chhotu Pan Mandir - Nagpur</p>
    <p>Contact: +91 8788041089</p>
</footer>

</body>
</html>
