<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>FARMTOHOME – From Earth to You</title>

    <style>
        body {
            margin: 0;
            font-family: "Poppins", sans-serif;
            background: #ffffff;
        }

        header {
            background: #0b3d2e;
            color: white;
            padding: 20px 40px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
        }

        header h1 {
            margin: 0;
            font-size: 26px;
            color: #d4af37;
        }

        nav a {
            color: white;
            margin-left: 20px;
            text-decoration: none;
            font-weight: 500;
        }

        /* Hero Section */
        .hero {
            background: #0b3d2e;
            color: white;
            padding: 150px 40px;
            text-align: center;
        }

        .hero h2 {
            font-size: 45px;
            color: #d4af37;
        }

        .btn {
            background: #d4af37;
            color: #0b3d2e;
            padding: 12px 30px;
            border-radius: 6px;
            display: inline-block;
            font-size: 18px;
            text-decoration: none;
            margin-top: 20px;
            font-weight: bold;
        }

        /* Sections */
        section {
            padding: 80px 40px;
        }

        .title {
            font-size: 32px;
            color: #0b3d2e;
            margin-bottom: 20px;
            text-align: center;
        }

        /* Categories Grid */
        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 25px;
        }

        .card {
            padding: 30px;
            border-radius: 12px;
            border: 2px solid #d4af37;
            text-align: center;
            font-weight: 500;
            color: #0b3d2e;
        }

        /* Contact */
        .contact {
            background: #0b3d2e;
            color: white;
            text-align: center;
            padding: 60px 40px;
        }

        .contact h2 {
            color: #d4af37;
        }
    </style>

</head>
<body>

    <!-- Navbar -->
    <header>
        <h1>FARMTOHOME</h1>
        <nav>
            <a href="#about">About</a>
            <a href="#features">Features</a>
            <a href="#categories">Products</a>
            <a href="#contact">Contact</a>
        </nav>
    </header>

    <!-- Hero Section -->
    <div class="hero">
        <h2>From Earth to You</h2>
        <p>Fresh, Pure & Premium Products Delivered to Your Doorstep</p>
        <a class="btn" href="#categories">Shop Now</a>
    </div>

    <!-- About Section -->
    <section id="about">
        <h2 class="title">About Us</h2>
        <p style="text-align:center; max-width: 800px; margin: auto;">
            FARMTOHOME connects you directly with verified farmers, artisans, and eco-product makers. 
            We ensure authenticity, freshness, and fair pricing while promoting sustainable living.
        </p>
    </section>

    <!-- Features -->
    <section id="features">
        <h2 class="title">Why Choose Us</h2>

        <div class="grid">
            <div class="card">Direct-from-Farm Freshness</div>
            <div class="card">100% Traceability</div>
            <div class="card">EcoRewards Loyalty Program</div>
            <div class="card">Premium Quality Products</div>
            <div class="card">Fast & Reliable Delivery</div>
        </div>
    </section>

    <!-- Categories -->
    <section id="categories">
        <h2 class="title">Our Product Categories</h2>

        <div class="grid">
            <div class="card">Organic Fruits</div>
            <div class="card">Organic Vegetabless</div>
            <div class="card">Eco-Friendly Artwork</div>
            <div class="card">Original Handicrafts</div>
            
        </div>
    </section>

    <!-- Contact Section -->
    <div id="contact" class="contact">
        <h2>Contact Us</h2>
        <p>Email: farmtohome@gmail.com</p>
        <p>Phone: +91-XXXXXXXXXX</p>
        <p>Maharashtra, India</p>
    </div>

<script>
    // Smooth scroll script
    document.querySelectorAll("nav a").forEach(link => {
        link.addEventListener("click", function(e) {
            e.preventDefault();
            document.querySelector(this.getAttribute("href")).scrollIntoView({
                behavior: "smooth"
            });
        });
    });
</script>

</body>
</html>
