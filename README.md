# GTS-website
Website for my company
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Griffin Technology Services</title>

<style>

body {
font-family: Arial, sans-serif;
margin: 0;
padding: 0;
background: #f5f7fa;
}

header {
background: #0b3d91;
color: white;
padding: 20px;
text-align: center;
}

.logo {
font-size: 28px;
font-weight: bold;
}

nav {
background: #072a63;
padding: 10px;
text-align: center;
}

nav a {
color: white;
margin: 0 15px;
text-decoration: none;
font-weight: bold;
}

.hero {
padding: 60px 20px;
text-align: center;
background: white;
}

.hero h1 {
font-size: 36px;
}

.button {
background: #0b3d91;
color: white;
padding: 12px 25px;
border: none;
border-radius: 5px;
cursor: pointer;
margin-top: 20px;
}

.services {
padding: 40px;
background: #f5f7fa;
}

.service-grid {
display: grid;
grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
gap: 20px;
}

.card {
background: white;
padding: 20px;
border-radius: 10px;
box-shadow: 0 2px 10px rgba(0,0,0,0.1);
}

.contact {
padding: 40px;
background: white;
text-align: center;
}

.contact input, .contact textarea {
width: 80%;
padding: 10px;
margin: 10px;
border-radius: 5px;
border: 1px solid #ccc;
}

.testimonials {
padding: 40px;
background: #f5f7fa;
text-align: center;
}

.testimonial-card {
background: white;
padding: 20px;
margin: 15px;
border-radius: 10px;
display: inline-block;
width: 250px;
box-shadow: 0 2px 10px rgba(0,0,0,0.1);
}

footer {
background: #072a63;
color: white;
padding: 20px;
text-align: center;
}

</style>

</head>

<body>

<header>
<div class="logo">Griffin Technology Services</div>
<p>Professional IT Solutions for Businesses in Los Lunas, NM</p>
<p>📞 <a href="tel:5055551234" style="color:white;">Call Now (505) 555-1234</a></p>
</header>

<nav>
<a href="#">Home</a>
<a href="#services">Services</a>
<a href="#testimonials">Reviews</a>
<a href="#contact">Contact</a>
</nav>

<section class="hero">
<h1>Reliable IT Support for Your Business</h1>
<p>Fast, Affordable, and Professional Technology Services</p>
<a href="#contact"><button class="button">Book Service</button></a>
</section>

<section id="services" class="services">
<h2 style="text-align:center;">Our Services</h2>

<div class="service-grid">

<div class="card">
<h3>WiFi Setup</h3>
<p>Professional WiFi setup.</p>
<p><strong>$75</strong></p>
</div>

<div class="card">
<h3>Computer Repair</h3>
<p>Fix slow computers and crashes.</p>
<p><strong>$75</strong></p>
</div>

<div class="card">
<h3>Virus Removal</h3>
<p>Remove malware and viruses.</p>
<p><strong>$75</strong></p>
</div>

<div class="card">
<h3>New Computer Setup</h3>
<p>Setup and transfer files.</p>
<p><strong>$75</strong></p>
</div>

<div class="card">
<h3>Business IT Support</h3>
<p>Monthly IT services.</p>
<p>Starting at <strong>$99</strong></p>
</div>

<div class="card">
<h3>Network Setup</h3>
<p>Full network installation.</p>
<p>Starting at <strong>$99</strong></p>
</div>

<div class="card">
<h3>Printer Setup</h3>
<p>Printer installation.</p>
<p><strong>$50</strong></p>
</div>

<div class="card">
<h3>Security Camera Installation</h3>
<p>Install cameras.</p>
<p>Starting at <strong>$150</strong></p>
</div>

</div>
</section>

<section id="testimonials" class="testimonials">
<h2>Customer Reviews</h2>

<div class="testimonial-card">
⭐ ⭐ ⭐ ⭐ ⭐  
<p>Fast and professional service. Highly recommend!</p>
<strong>- Local Business Owner</strong>
</div>

<div class="testimonial-card">
⭐ ⭐ ⭐ ⭐ ⭐  
<p>Fixed my computer same day!</p>
<strong>- Sarah M.</strong>
</div>

<div class="testimonial-card">
⭐ ⭐ ⭐ ⭐ ⭐  
<p>Great pricing and very knowledgeable.</p>
<strong>- Mike R.</strong>
</div>

</section>

<section class="services">
<h2 style="text-align:center;">Payment Options</h2>

<div class="service-grid">

<div class="card">
<h3>CashApp</h3>
<p>$GriffinTech</p>
</div>

<div class="card">
<h3>Credit Card</h3>
<p>Secure payment available</p>
</div>

<div class="card">
<h3>Business Invoicing</h3>
<p>Net 30 for businesses</p>
</div>

</div>

</section>

<section id="contact" class="contact">
<h2>Book Service</h2>

<form>
<input type="text" placeholder="Your Name" required><br>
<input type="email" placeholder="Your Email" required><br>
<input type="tel" placeholder="Phone Number"><br>
<textarea placeholder="What can we help with?" rows="5"></textarea><br>

<button class="button">Send Message</button>
</form>

</section>

<section class="services">
<h2 style="text-align:center;">Our Location</h2>

<div style="text-align:center;">
<iframe 
src="https://www.google.com/maps?q=Los+Lunas+New+Mexico&output=embed"
width="80%" 
height="300" 
style="border:0;" 
allowfullscreen="" 
loading="lazy">
</iframe>
</div>

</section>

<footer>
<p>© 2026 Griffin Technology Services</p>
<p>Los Lunas, New Mexico</p>
</footer>

</body>
</html>
