<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Ankur Business Hub | Packaging Services in Ahmedabad</title>
<meta name="description" content="Premium Packaging Services in Ahmedabad - Custom Boxes, Corrugated Packaging, Branding & More.">

<link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css" rel="stylesheet">

<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:'Segoe UI',sans-serif;}
body{background:#0f0f0f;color:#fff;scroll-behavior:smooth}

/* NAVBAR */
nav{
position:fixed;width:100%;background:#111;
display:flex;justify-content:space-between;
padding:15px 8%;z-index:1000
}
nav .logo{font-weight:bold;font-size:20px}
nav ul{display:flex;list-style:none}
nav ul li{margin-left:20px}
nav a{text-decoration:none;color:#fff;transition:.3s}
nav a:hover{color:#00c3ff}

/* HERO */
.hero{
height:100vh;
background:url('https://images.unsplash.com/photo-1581092334651-ddf26d9a09d0') center/cover;
display:flex;justify-content:center;align-items:center;text-align:center
}
.overlay{background:rgba(0,0,0,.7);padding:40px}
.hero h1{font-size:40px;margin-bottom:15px}
.hero p{color:#ccc;margin-bottom:20px}
.btn{
background:#00c3ff;padding:12px 25px;
border-radius:30px;color:#fff;text-decoration:none;
transition:.3s;display:inline-block
}
.btn:hover{background:#0099cc}

/* SECTION */
section{padding:80px 10%;text-align:center}

/* SERVICES */
.grid{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
gap:20px;margin-top:40px
}
.card{
background:#1a1a1a;padding:30px;
border-radius:12px;transition:.3s
}
.card:hover{transform:translateY(-10px);background:#222}
.card i{font-size:35px;color:#00c3ff;margin-bottom:15px}

/* SLIDER */
.slider img{
width:100%;max-height:400px;
object-fit:cover;display:none
}
.slider img.active{display:block}

/* WHY */
.why{background:#181818}
.why-grid{display:grid;gap:15px;margin-top:30px;font-size:18px}

/* CONTACT */
.contact form{
margin-top:20px;display:flex;
flex-direction:column;gap:15px
}
input,textarea{
padding:10px;border:none;border-radius:5px
}
button{border:none;cursor:pointer}

/* FOOTER */
footer{background:#000;padding:20px}

/* WHATSAPP */
.whatsapp{
position:fixed;bottom:20px;right:20px;
background:#25D366;padding:15px;
border-radius:50%;color:white;font-size:22px
}

/* MOBILE */
@media(max-width:768px){
.hero h1{font-size:28px}
nav ul{display:none}
}
</style>
</head>

<body>

<!-- NAVBAR -->
<nav>
<div class="logo">Ankur Business Hub</div>
<ul>
<li><a href="#home">Home</a></li>
<li><a href="#services">Services</a></li>
<li><a href="#contact">Contact</a></li>
</ul>
</nav>

<!-- HERO -->
<section id="home" class="hero">
<div class="overlay">
<h1>Premium Packaging Solutions in Ahmedabad</h1>
<p>Creative • Durable • Customized Packaging</p>
<a href="#contact" class="btn">Get Free Quote</a>
</div>
</section>

<!-- SERVICES -->
<section id="services">
<h2>Our Services</h2>
<div class="grid">

<div class="card">
<i class="fa-solid fa-box"></i>
<h3>Custom Printed Boxes</h3>
</div>

<div class="card">
<i class="fa-solid fa-cube"></i>
<h3>Corrugated Packaging</h3>
</div>

<div class="card">
<i class="fa-solid fa-boxes-stacked"></i>
<h3>Product Packaging</h3>
</div>

<div class="card">
<i class="fa-solid fa-tag"></i>
<h3>Branding & Labels</h3>
</div>

<div class="card">
<i class="fa-solid fa-bullhorn"></i>
<h3>Promotional Materials</h3>
</div>

<div class="card">
<i class="fa-solid fa-briefcase"></i>
<h3>Corporate Packaging</h3>
</div>

</div>
</section>

<!-- SLIDER -->
<section class="slider">
<h2>Our Work</h2>
<img src="https://images.unsplash.com/photo-1585386959984-a4155224a1ad" class="active">
<img src="https://images.unsplash.com/photo-1600891964599-f61ba0e24092">
<img src="https://images.unsplash.com/photo-1581090700227-4c4f50b3b33b">
</section>

<!-- WHY -->
<section class="why">
<h2>Why Choose Us?</h2>
<div class="why-grid">
<div>✔ Custom Design</div>
<div>✔ Premium Printing</div>
<div>✔ Affordable Pricing</div>
<div>✔ Fast Delivery</div>
</div>
</section>

<!-- CONTACT -->
<section id="contact" class="contact">
<h2>Contact Us</h2>
<p><i class="fa-solid fa-phone"></i> +91 98985 57554</p>
<p><i class="fa-solid fa-envelope"></i> info@ankurbusinesshub.com</p>

<form>
<input type="text" placeholder="Your Name" required>
<input type="email" placeholder="Your Email" required>
<textarea placeholder="Your Message"></textarea>
<button class="btn">Send Message</button>
</form>
</section>

<footer>
© 2026 Ankur Business Hub | All Rights Reserved
</footer>

<a href="https://wa.me/919898557554" class="whatsapp" target="_blank">
<i class="fa-brands fa-whatsapp"></i>
</a>

<script>
/* NAVBAR SCROLL EFFECT */
window.addEventListener("scroll",function(){
document.querySelector("nav").style.background=
window.scrollY>50?"#000":"#111";
});

/* IMAGE SLIDER */
let slides=document.querySelectorAll(".slider img");
let index=0;
setInterval(()=>{
slides[index].classList.remove("active");
index=(index+1)%slides.length;
slides[index].classList.add("active");
},3000);
</script>

</body>
</html># ankurbusinesshub
Ankur Business Hub | Custom Printed Boxes, Corrugated Packaging &amp; Branding Services in Ahmedabad
