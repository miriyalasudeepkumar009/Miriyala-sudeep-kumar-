<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="Spice Garden Restaurant — fresh food, warm hospitality and memorable meals.">
<title>Spice Garden Restaurant | Demo Website</title>
<style>
:root{--ink:#202018;--cream:#fffaf0;--orange:#d95d27;--gold:#e9b44c;--muted:#716d63}
*{box-sizing:border-box}html{scroll-behavior:smooth}body{margin:0;font-family:Arial,Helvetica,sans-serif;color:var(--ink);background:var(--cream);line-height:1.6}
a{color:inherit;text-decoration:none}.topbar{background:#211f19;color:#fff;padding:9px 5%;font-size:13px;text-align:center}
header{display:flex;align-items:center;justify-content:space-between;padding:18px 6%;background:#fffaf0;position:sticky;top:0;z-index:5;border-bottom:1px solid #eee5d6}
.brand{font-weight:800;font-size:21px;letter-spacing:.3px}.brand span{color:var(--orange)}nav{display:flex;gap:23px;font-size:14px;font-weight:700}nav a:hover{color:var(--orange)}
.btn{display:inline-block;background:var(--orange);color:white;padding:12px 19px;border-radius:5px;font-weight:700;border:0;cursor:pointer}.btn:hover{background:#b9481d}
.hero{min-height:540px;display:flex;align-items:center;padding:70px 8%;color:white;background:linear-gradient(90deg,rgba(20,18,13,.86),rgba(20,18,13,.22)),url('https://images.unsplash.com/photo-1517248135467-4c7edcad34c4?auto=format&fit=crop&w=1800&q=85') center/cover}
.hero-inner{max-width:610px}.eyebrow{color:#ffd27a;text-transform:uppercase;letter-spacing:3px;font-size:12px;font-weight:700}.hero h1{font-family:Georgia,serif;font-size:clamp(42px,7vw,72px);line-height:1.05;margin:14px 0}.hero p{font-size:17px;max-width:510px;color:#f4eee5;margin-bottom:28px}
section{padding:75px 7%}.section-head{text-align:center;max-width:650px;margin:0 auto 36px}.section-head small{color:var(--orange);font-weight:800;letter-spacing:2px;text-transform:uppercase}.section-head h2{font: bold clamp(30px,4vw,43px) Georgia,serif;margin:8px 0}.section-head p{color:var(--muted);margin:0}
.features{display:grid;grid-template-columns:repeat(3,1fr);gap:20px;margin-top:-35px;position:relative;padding:0 7%}.feature{background:white;padding:25px;border-radius:8px;box-shadow:0 8px 28px #392b1712;text-align:center}.feature b{display:block;font: bold 20px Georgia,serif}.feature span{font-size:13px;color:var(--muted)}
.menu-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:22px}.dish{background:white;border-radius:9px;overflow:hidden;box-shadow:0 5px 20px #392b170d}.dish img{width:100%;height:190px;object-fit:cover;display:block}.dish-content{padding:18px}.dish h3{margin:0 0 5px;font: bold 21px Georgia,serif}.dish p{margin:0;color:var(--muted);font-size:14px}.price{display:block;color:var(--orange);font-weight:800;margin-top:10px}
.about{background:#f3eadb;display:grid;grid-template-columns:1fr 1fr;gap:45px;align-items:center}.about img{width:100%;height:360px;object-fit:cover;border-radius:8px}.about h2{font: bold 40px Georgia,serif;line-height:1.1}.about p{color:var(--muted)}
.visit{background:#242119;color:white;text-align:center}.visit p{color:#e5ddcf}.visit .section-head p{color:#e5ddcf}.visit-details{display:flex;justify-content:center;gap:35px;flex-wrap:wrap;margin:25px 0}.visit-details div{min-width:150px}.visit-details b{display:block;color:#ffd27a}.footer{background:#171610;color:#c9c1b4;text-align:center;padding:20px;font-size:13px}
.note{background:#fff1cc;color:#61440a;padding:12px 7%;font-size:13px;text-align:center}
@media(max-width:760px){header{padding:15px 5%;flex-wrap:wrap;gap:12px}nav{order:3;width:100%;justify-content:space-between;gap:8px;font-size:12px}.header-btn{font-size:12px;padding:9px 12px}.hero{min-height:500px;padding:55px 7%}.features{grid-template-columns:1fr;margin-top:0;padding:22px 7% 0}.menu-grid{grid-template-columns:1fr}.dish img{height:210px}.about{grid-template-columns:1fr;padding:55px 7%;gap:20px}.about img{height:250px}section{padding:58px 7%}}
</style>
</head>
<body>
<div class="topbar">A little spice, a lot of love · Demo restaurant website</div>
<header>
  <a class="brand" href="#home">SPICE <span>GARDEN</span></a>
  <nav aria-label="Main navigation"><a href="#home">Home</a><a href="#menu">Menu</a><a href="#about">About</a><a href="#visit">Contact</a></nav>
  <a class="btn header-btn" href="#visit">Visit Us</a>
</header>
<main>
<section class="hero" id="home">
 <div class="hero-inner">
  <div class="eyebrow">Welcome to Spice Garden</div>
  <h1>Good food.<br>Good mood.</h1>
  <p>Discover comforting flavours, freshly prepared dishes and warm hospitality. Your table for a delicious day is waiting.</p>
  <a class="btn" href="#menu">Explore Our Menu</a>
 </div>
</section>
<div class="features">
 <div class="feature"><b>Fresh ingredients</b><span>Prepared with care every day</span></div>
 <div class="feature"><b>Made with love</b><span>Comfort food and warm service</span></div>
 <div class="feature"><b>For everyone</b><span>A welcoming place to gather</span></div>
</div>
<section id="menu">
 <div class="section-head"><small>Our favourites</small><h2>A taste of something special</h2><p>A sample menu for this demo. Replace dishes and prices with the real business menu before publishing.</p></div>
 <div class="menu-grid">
  <article class="dish"><img src="https://images.unsplash.com/photo-1565557623262-b51c2513a641?auto=format&fit=crop&w=900&q=80" alt="Indian curry served in a bowl"><div class="dish-content"><h3>Garden Special Curry</h3><p>A rich, comforting curry with fragrant spices.</p><span class="price">₹220 · Sample price</span></div></article>
  <article class="dish"><img src="https://images.unsplash.com/photo-1589302168068-964664d93dc0?auto=format&fit=crop&w=900&q=80" alt="Biryani rice dish"><div class="dish-content"><h3>House Dum Biryani</h3><p>Fragrant rice layered with a delicious blend of spices.</p><span class="price">₹250 · Sample price</span></div></article>
  <article class="dish"><img src="https://images.unsplash.com/photo-1603894584373-5ac82b2ae398?auto=format&fit=crop&w=900&q=80" alt="Indian paneer dish"><div class="dish-content"><h3>Paneer Delight</h3><p>A satisfying favourite for a relaxed meal.</p><span class="price">₹210 · Sample price</span></div></article>
 </div>
</section>
<section class="about" id="about">
 <img src="https://images.unsplash.com/photo-1414235077428-338989a2e8c0?auto=format&fit=crop&w=1000&q=85" alt="Restaurant dining table">
 <div><small style="color:#d95d27;font-weight:bold;letter-spacing:2px">OUR STORY</small><h2>Made for moments worth sharing.</h2><p>At Spice Garden, every meal is an invitation to slow down, enjoy good company and discover comforting flavours. We believe the best memories are made around the table.</p><a class="btn" href="#visit">Find Our Restaurant</a></div>
</section>
<section class="visit" id="visit">
 <div class="section-head"><small>Come say hello</small><h2>We'd love to welcome you</h2><p>This is sample contact information. Add the real business details before showing this as a client-ready website.</p></div>
 <div class="visit-details"><div><b>Address</b> Your street, Your city</div><div><b>Opening hours</b> 11:00 AM – 10:00 PM</div><div><b>Phone</b> +91 XXXXX XXXXX</div></div>
 <a class="btn" href="mailto:hello@example.com?subject=Restaurant%20enquiry">Send an enquiry</a>
</section>
</main>
<footer class="footer">© 2026 Spice Garden · Concept website created for portfolio demonstration</footer>
<div class="note">DEMO ONLY: Restaurant name, menu, prices, address, hours and contact details are fictional placeholders. Replace them with verified client information before publishing.</div>
</body>
</html>
