#   
  
<!DOCTYPE html>  
<html lang="en">  
<head>  
<meta charset="UTF-8">  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
<title>Leah Tollison Studios</title>  
<style>  
    body {  
        margin: 0;  
        font-family: Arial, sans-serif;  
        background: linear-gradient(135deg, #ff9a9e, #fad0c4, #fbc2eb, #a18cd1);  
        color: #222;  
    }  
  
    header {  
        text-align: center;  
        padding: 40px;  
        background: rgba(255,255,255,0.85);  
    }  
  
    header h1 {  
        font-size: 3em;  
        margin: 0;  
    }  
  
    nav {  
        text-align: center;  
        padding: 15px;  
        background: rgba(255,255,255,0.7);  
    }  
  
    nav a {  
        margin: 0 15px;  
        text-decoration: none;  
        color: #333;  
        font-weight: bold;  
    }  
  
    section {  
        padding: 50px 20px;  
        text-align: center;  
    }  
  
    .gallery {  
        display: grid;  
        grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));  
        gap: 20px;  
        max-width: 1000px;  
        margin: auto;  
    }  
  
    .art-card {  
        background: rgba(255,255,255,0.9);  
        border-radius: 15px;  
        padding: 15px;  
        box-shadow: 0 4px 12px rgba(0,0,0,0.2);  
    }  
  
    .art-card img {  
        width: 100%;  
        border-radius: 10px;  
    }  
  
    .buy-btn {  
        display: inline-block;  
        margin-top: 10px;  
        padding: 10px 20px;  
        background: #ff5f6d;  
        color: white;  
        text-decoration: none;  
        border-radius: 25px;  
    }  
  
    .contact-form input,  
    .contact-form textarea {  
        width: 80%;  
        max-width: 500px;  
        margin: 10px 0;  
        padding: 12px;  
        border: none;  
        border-radius: 8px;  
    }  
  
    .contact-form button {  
        padding: 12px 25px;  
        background: #6a11cb;  
        color: white;  
        border: none;  
        border-radius: 25px;  
        cursor: pointer;  
    }  
  
    footer {  
        text-align: center;  
        padding: 20px;  
        background: rgba(255,255,255,0.8);  
    }  
</style>  
</head>  
<body>  
  
<header>  
    <h1>Leah Tollison Studios</h1>  
    <p>Colorful original artwork made with passion</p>  
</header>  
  
<nav>  
    <a href="#about">About</a>  
    <a href="#gallery">Gallery</a>  
    <a href="#contact">Contact</a>  
</nav>  
  
<section id="about">  
    <h2>About the Artist</h2>  
    <p>  
        Welcome to Leah Tollison Studios. Each piece is created to bring emotion,  
        color, and beauty into your space. Browse the collection and find artwork  
        that speaks to you.  
    </p>  
</section>  
  
<section id="gallery">  
    <h2>Featured Artwork</h2>  
    <div class="gallery">  
        <div class="art-card">  
            <img src="https://via.placeholder.com/300x250" alt="Artwork 1">  
            <h3>Sunset Dreams</h3>  
            <p>$250</p>  
            <a href="#" class="buy-btn">Buy Now</a>  
        </div>  
  
        <div class="art-card">  
            <img src="https://via.placeholder.com/300x250" alt="Artwork 2">  
            <h3>Wild Bloom</h3>  
            <p>$320</p>  
            <a href="#" class="buy-btn">Buy Now</a>  
        </div>  
  
        <div class="art-card">  
            <img src="https://via.placeholder.com/300x250" alt="Artwork 3">  
            <h3>Ocean Light</h3>  
            <p>$290</p>  
            <a href="#" class="buy-btn">Buy Now</a>  
        </div>  
    </div>  
</section>  
  
<section id="contact">  
    <h2>Contact Leah</h2>  
    <form class="contact-form">  
        <input type="text" placeholder="Your Name"><br>  
        <input type="email" placeholder="Your Email"><br>  
        <textarea rows="5" placeholder="Your Message"></textarea><br>  
        <button type="submit">Send Message</button>  
    </form>  
</section>  
  
<footer>  
    <p>© 2026 Leah Tollison Studios | All Rights Reserved</p>  
</footer>  
  
</body>  
</html>  
