# trevor-investment
Perfect choice 
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>TREVOR INVESTMENT LIMITED (T I L)</title>

<style>
* { box-sizing: border-box; }

body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #f4f6f9;
}

/* HEADER */
header {
  background: #0b5ed7;
  color: white;
  padding: 30px;
  text-align: center;
}

.logo {
  font-size: 32px;
  font-weight: bold;
}

.logo span {
  font-size: 16px;
  display: block;
}

/* NAV */
nav {
  background: #084298;
  display: flex;
  justify-content: center;
  flex-wrap: wrap;
}

nav a {
  color: white;
  padding: 15px;
  text-decoration: none;
  font-weight: bold;
}

/* SECTIONS */
section {
  padding: 40px 20px;
  text-align: center;
}

.services {
  display: flex;
  gap: 20px;
  justify-content: center;
  flex-wrap: wrap;
}

.card {
  background: white;
  width: 260px;
  padding: 20px;
  border-radius: 8px;
  box-shadow: 0 0 10px rgba(0,0,0,0.1);
}

/* FORM */
form {
  max-width: 400px;
  margin: auto;
}

input, textarea {
  width: 100%;
  padding: 12px;
  margin: 10px 0;
}

button {
  padding: 12px 25px;
  background: #0b5ed7;
  color: white;
  border: none;
  border-radius: 5px;
  cursor: pointer;
}

button:hover {
  background: #084298;
}

/* WHATSAPP */
.whatsapp {
  position: fixed;
  bottom: 20px;
  right: 20px;
  background: #25D366;
  color: white;
  padding: 15px;
  border-radius: 50%;
  font-size: 20px;
  text-decoration: none;
}

/* FOOTER */
footer {
  background: #0b5ed7;
  color: white;
  padding: 20px;
  text-align: center;
}

/* MOBILE */
@media (max-width: 600px) {
  .services { flex-direction: column; }
}
</style>
</head>

<body>

<header>
  <div class="logo">
    TREVOR INVESTMENT LIMITED
    <span>(T I L)</span>
  </div>
  <p>Registered Business • Investments • Technology • Consultancy</p>
</header>

<nav>
  <a href="#home">Home</a>
  <a href="#services">Services</a>
  <a href="#contact">Contact</a>
</nav>

<section id="home">
  <h2>Welcome to T I L</h2>
  <p>
    Trevor Investment Limited (T I L) provides professional investment,
    technology, and business consultancy solutions.
  </p>
  <button onclick="callUs()">Call Us</button>
</section>

<section id="services">
  <h2>Our Services</h2>
  <div class="services">
    <div class="card">
      <h3>Business Investments</h3>
      <p>Smart and sustainable investment solutions.</p>
    </div>
    <div class="card">
      <h3>Technology Solutions</h3>
      <p>Websites, IT support, and digital services.</p>
    </div>
    <div class="card">
      <h3>Business Consultancy</h3>
      <p>Guidance for startups and growing enterprises.</p>
    </div>
  </div>
</section>

<section id="contact">
  <h2>Contact Us</h2>
  <p><strong>Phone:</strong> 0752180786</p>

  <form onsubmit="sendMessage(event)">
    <input type="text" placeholder="Your Name" required>
    <input type="email" placeholder="Your Email" required>
    <textarea placeholder="Your Message" required></textarea>
    <button type="submit">Send Message</button>
  </form>
</section>

<footer>
  <p>© 2025 TREVOR INVESTMENT LIMITED (T I L)</p>
</footer>

<a class="whatsapp" href="https://wa.me/256752180786" target="_blank">💬</a>

<script>
function callUs() {
  alert("Call TREVOR INVESTMENT LIMITED on 0752180786");
}

function sendMessage(e) {
  e.preventDefault();
  alert("Thank you! Your message has been received.");
}
</script>

</body>
</html>
