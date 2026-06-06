# Shopamp! Clothing Store(Manual Coding)

## Description
This project is a fully responsive fashion e-commerce website built with HTML, CSS, Bootstrap, and Font Awesome.

---

## Full Source Code

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Enhanced Clothing Store</title>
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">

<style>
body{
body{font-family:Arial,sans-serif;background:#f8f9fa}
.section-title{text-align:center;font-weight:700;margin-bottom:40px}
.card{border:none;box-shadow:0 5px 15px rgba(0,0,0,.08);transition:.4s}
.card:hover{transform:translateY(-8px)}
.card img,.team-img{height:260px;object-fit:cover}
.latest-banner{
background:linear-gradient(rgba(0,0,0,.5),rgba(0,0,0,.5)),
url('https://images.unsplash.com/photo-1496747611176-843222e1e57c?auto=format&fit=crop&w=1600&q=80');
background-size:cover;background-position:center;
padding:120px 0;color:#fff;text-align:center
}
}

/* Navbar */
.navbar{
background:#fff;
box-shadow:0 2px 15px rgba(0,0,0,.08);
}
.logo{
font-size:32px;
font-weight:bold;
color:#20c997!important;
}
.nav-link{
font-weight:600;
margin:0 8px;
transition:.3s;
}
.nav-link:hover{
color:#0d6efd!important;
}
.buy-btn{
background:#356dff;
color:white!important;
padding:10px 24px;
border-radius:40px;
text-decoration:none;
transition:.3s;
}
.buy-btn:hover{
transform:translateY(-3px);
}

/* Hero */
.hero{
height:85vh;
background:linear-gradient(rgba(0,0,0,.45),rgba(0,0,0,.45)),
url('https://images.unsplash.com/photo-1529139574466-a303027c1d8b?auto=format&fit=crop&w=1600&q=80');
background-size:cover;
background-position:center;
display:flex;
align-items:center;
justify-content:center;
text-align:center;
color:white;
}
.hero h1{font-size:60px;font-weight:bold;}

/* Sections */
.section-title{
text-align:center;
font-weight:bold;
margin-bottom:40px;
position:relative;
}
.section-title::after{
content:"";
width:70px;
height:4px;
background:#0d6efd;
display:block;
margin:10px auto;
}

/* Cards */
.card{
border:none;
border-radius:15px;
overflow:hidden;
box-shadow:0 5px 20px rgba(0,0,0,.08);
transition:.4s;
}
.card:hover{
transform:translateY(-10px);
box-shadow:0 15px 30px rgba(0,0,0,.15);
}
.card img{
height:280px;
object-fit:cover;
transition:.5s;
}
.card:hover img{
transform:scale(1.08);
}

/* Feature cards */
.feature-card{
padding:25px;
text-align:center;
background:white;
border-radius:15px;
height:100%;
}

/* Sale Banner */
.sale-banner{
background:linear-gradient(rgba(0,0,0,.5),rgba(0,0,0,.5)),
url('https://images.unsplash.com/photo-1555529669-e69e7aa0ba9a?auto=format&fit=crop&w=1600&q=80');
background-size:cover;
background-position:center;
padding:120px 0;
text-align:center;
color:white;
}

/* Team */
.team-img{
height:250px;
width:100%;
object-fit:cover;
border-radius:15px;
transition:.5s;
}
.team-img:hover{
transform:scale(1.05);
}

/* Collection */
.latest-collection{
background:linear-gradient(rgba(0,0,0,.45),rgba(0,0,0,.45)),
url('https://images.unsplash.com/photo-1496747611176-843222e1e57c?auto=format&fit=crop&w=1600&q=80');
background-size:cover;
background-position:center;
padding:120px 0;
text-align:center;
color:white;
}

/* Contact */
.contact-box{
background:white;
padding:30px;
border-radius:15px;
box-shadow:0 5px 20px rgba(0,0,0,.08);
}

/* Footer */
.footer{
background:#1f1f1f;
color:white;
padding:60px 0 20px;
}
.footer a{
color:#ccc;
text-decoration:none;
}
.footer a:hover{
color:white;
}
.footer{background:#222;color:#fff;padding:40px 0}
</style>
</head>
<body>

<!-- Navbar -->
<nav class="navbar navbar-expand-lg sticky-top">
<div class="container">
<a class="navbar-brand logo" href="#">Shopamp!</a>

<button class="navbar-toggler" data-bs-toggle="collapse" data-bs-target="#menu">
<span class="navbar-toggler-icon"></span>
</button>

<div class="collapse navbar-collapse justify-content-end" id="menu">
<ul class="navbar-nav align-items-center">
<li class="nav-item"><a class="nav-link" href="#">HOME</a></li>

<li class="nav-item dropdown">
<a class="nav-link dropdown-toggle" href="#" data-bs-toggle="dropdown">LIVE DEMO</a>
<ul class="dropdown-menu">
<li><a class="dropdown-item" href="#">Cloth Store</a></li>
<li><a class="dropdown-item" href="#">Food Store</a></li>
</ul>
</li>

<li class="nav-item dropdown">
<a class="nav-link dropdown-toggle" href="#" data-bs-toggle="dropdown">LIVE DEMO BLOCKS</a>
<ul class="dropdown-menu">
<li><a class="dropdown-item" href="#">Header</a></li>
<li><a class="dropdown-item" href="#">Content</a></li>
<li><a class="dropdown-item" href="#">Shop</a></li>
<li><a class="dropdown-item" href="#">Slider</a></li>
</ul>
</li>

<li class="nav-item ms-3">
<a href="#" class="buy-btn">Buy Now</a>
</li>
</ul>
</div>
</div>
</nav>

<!-- Hero Section -->
<section class="hero">
<div>
<h1>Fashion For Everyone</h1>
<p class="lead">Discover modern styles and premium collections.</p>
<a href="#" class="btn btn-primary btn-lg">Explore Collection</a>
</div>
</section>

<!-- Products -->
<section class="py-5">
<div class="container">
<h2 class="section-title">New Arrivals</h2>
<div class="row g-4">
<div class="col-md-4"><div class="card"><img src="https://images.unsplash.com/photo-1445205170230-053b83016050?auto=format&fit=crop&w=900&q=80"><div class="card-body"><h5>Winter Jacket</h5><p>Premium quality jacket for all seasons.</p></div></div></div>
<div class="col-md-4"><div class="card"><img src="https://images.unsplash.com/photo-1483985988355-763728e1935b?auto=format&fit=crop&w=900&q=80"><div class="card-body"><h5>Casual Shirt</h5><p>Comfortable and stylish daily wear.</p></div></div></div>
<div class="col-md-4"><div class="card"><img src="https://images.unsplash.com/photo-1496747611176-843222e1e57c?auto=format&fit=crop&w=900&q=80"><div class="card-body"><h5>Fashion Coat</h5><p>Elegant look with modern design.</p></div></div></div>
</div>
</div>
</section>

<!-- Sale Banner -->
<section class="sale-banner">
<div class="container">
<h2 class="display-5 fw-bold">SALE UP TO 50% OFF</h2>
<p>Exclusive fashion deals and seasonal discounts.</p>
<a href="#" class="btn btn-light">Shop Sale</a>
</div>
</section>

<!-- Features -->
<section class="py-5">
<div class="container">
<h2 class="section-title">Our Features</h2>
<div class="row g-4">
<div class="col-md-3"><div class="feature-card card"><h2>🚚</h2><h5>Free Delivery</h5><p>Fast and secure delivery service.</p></div></div>
<div class="col-md-3"><div class="feature-card card"><h2>💳</h2><h5>Secure Payment</h5><p>Trusted payment gateways.</p></div></div>
<div class="col-md-3"><div class="feature-card card"><h2>🎁</h2><h5>Gift Service</h5><p>Special gift wrapping available.</p></div></div>
<div class="col-md-3"><div class="feature-card card"><h2>📞</h2><h5>24/7 Support</h5><p>Always available for help.</p></div></div>
</div>
</div>
</section>

<!-- Our Team Section -->
<section class="py-5">
<div class="container">
<h2 class="section-title">Our Team</h2>
<div class="row g-4">

<div class="col-md-3">
<div class="card h-100">
<img class="team-img" src="https://images.unsplash.com/photo-1500648767791-00dcc994a43e?auto=format&fit=crop&w=700&q=80">
<div class="card-body text-center">
<h5>John Smith</h5>
<p>Store Manager responsible for customer satisfaction and operations.</p>
</div>
</div>
</div>

<div class="col-md-3">
<div class="card h-100">
<img class="team-img" src="https://images.unsplash.com/photo-1506794778202-cad84cf45f1d?auto=format&fit=crop&w=700&q=80">
<div class="card-body text-center">
<h5>Alex Brown</h5>
<p>Marketing Head leading promotions and brand campaigns.</p>
</div>
</div>
</div>

<div class="col-md-3">
<div class="card h-100">
<img class="team-img" src="https://images.unsplash.com/photo-1504257432389-52343af06ae3?auto=format&fit=crop&w=700&q=80">
<div class="card-body text-center">
<h5>David Lee</h5>
<p>Fashion Designer creating modern clothing collections.</p>
</div>
</div>
</div>

<div class="col-md-3">
<div class="card h-100">
<img class="team-img" src="https://images.unsplash.com/photo-1504593811423-6dd665756598?auto=format&fit=crop&w=700&q=80">
<div class="card-body text-center">
<h5>Michael Khan</h5>
<p>Sales Executive helping customers find the perfect style.</p>
</div>
</div>
</div>

</div>
</div>
</section>

<!-- Latest Works Section -->
<section class="py-5 bg-light">
<div class="container">
<h2 class="section-title">Latest Works</h2>
<div class="row g-4">

<div class="col-md-4">
<div class="card h-100">
<img src="https://images.unsplash.com/photo-1521572267360-ee0c2909d518?auto=format&fit=crop&w=900&q=80">
<div class="card-body">
<h5>Urban Fashion Campaign</h5>
<p>Professional photoshoot featuring our newest streetwear collection.</p>
</div>
</div>
</div>

<div class="col-md-4">
<div class="card h-100">
<img src="https://images.unsplash.com/photo-1489987707025-afc232f7ea0f?auto=format&fit=crop&w=900&q=80">
<div class="card-body">
<h5>Seasonal Collection</h5>
<p>Premium seasonal outfits designed for comfort and style.</p>
</div>
</div>
</div>

<div class="col-md-4">
<div class="card h-100">
<img src="https://images.unsplash.com/photo-1490114538077-0a7f8cb49891?auto=format&fit=crop&w=900&q=80">
<div class="card-body">
<h5>Luxury Showcase</h5>
<p>Exclusive luxury fashion pieces presented in a special event.</p>
</div>
</div>
</div>

</div>
</div>
</section>

<!-- Latest Collection Banner -->
<section class="latest-banner">
<div class="container">
<h1>Latest Collection</h1>
<p>Discover premium fashion trends and exclusive designs.</p>
<a href="#" class="btn btn-light">Shop Collection</a>
</div>
</section>

<!-- News & Fashion Section -->
<section class="py-5">
<div class="container">
<h2 class="section-title">News & Fashion</h2>
<div class="row g-4">

<div class="col-md-4">
<div class="card h-100">
<img src="https://images.unsplash.com/photo-1515886657613-9f3515b0c78f?auto=format&fit=crop&w=900&q=80">
<div class="card-body">
<h5>Fashion Trends 2026</h5>
<p>Explore the newest trends shaping the fashion industry this year.</p>
</div>
</div>
</div>

<div class="col-md-4">
<div class="card h-100">
<img src="https://images.unsplash.com/photo-1529139574466-a303027c1d8b?auto=format&fit=crop&w=900&q=80">
<div class="card-body">
<h5>Summer Collection Launch</h5>
<p>Lightweight fabrics and modern designs for summer fashion lovers.</p>
</div>
</div>
</div>

<div class="col-md-4">
<div class="card h-100">
<img src="https://images.unsplash.com/photo-1487412947147-5cebf100ffc2?auto=format&fit=crop&w=900&q=80">
<div class="card-body">
<h5>Style Tips</h5>
<p>Simple styling ideas to improve your everyday wardrobe.</p>
</div>
</div>
</div>

</div>
</div>
</section>

<!-- Contact Us Section -->
<section class="py-5 bg-light">
<div class="container">
<h2 class="section-title">Contact Us</h2>

<div class="row align-items-center">

<div class="col-md-6">
<img src="https://images.unsplash.com/photo-1556742049-0cfed4f6a45d?auto=format&fit=crop&w=1000&q=80"
class="img-fluid rounded shadow" alt="Ecommerce Shopping">
</div>

<div class="col-md-6">
<h4>Get In Touch</h4>
<p><strong>Email:</strong> info@clothingstore.com</p>
<p><strong>Phone:</strong> +92 300 1234567</p>
<p><strong>Address:</strong> Lahore, Pakistan</p>
<p><strong>Business Hours:</strong> Monday - Saturday, 9:00 AM to 8:00 PM</p>
<p>We are always available to help you with orders, products, and customer support.</p>
<a href="#" class="btn btn-primary">Contact Now</a>
</div>

</div>
</div>
</section>

<!-- Footer -->
<footer class="footer">
<div class="container">
<div class="row">
<div class="col-md-3">
<h5>About Store</h5>
<p>Modern clothing and fashion e-commerce website.</p>
</div>
<div class="col-md-3">
<h5>Quick Links</h5>
<p><a href="#">Home</a></p>
<p><a href="#">Shop</a></p>
<p><a href="#">Contact</a></p>
</div>
<div class="col-md-3">
<h5>Contact Details</h5>
<p>📧 info@clothingstore.com</p>
<p>📞 +92 300 1234567</p>
<p>📍 Lahore, Pakistan</p>
</div>
<div class="col-md-3">
<h5>Business Hours</h5>
<p>Mon - Fri: 9 AM - 8 PM</p>
<p>Sat - Sun: 10 AM - 6 PM</p>
</div>
</div>
<hr>
<p class="text-center">© 2026 Clothing Store. All Rights Reserved.</p>
</div>
</footer>

<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>

```
