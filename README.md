# PROJECT-REVIEW
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #f7f5f2;
  color: #333;
  scroll-behavior: smooth; /* enables smooth scrolling when clicking nav links */
}

/* Header */
.header {
  background: #4d3624;
  color: white;
  padding: 1rem 2rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
  position: fixed;        /* keep header fixed to top */
  width: 100%;
  top: 0;
  left: 0;
  z-index: 1000;
}

.header h1 {
  margin: 0;
}

.header a {
  color: white;
  margin-left: 1rem;
  text-decoration: none;
  font-weight: bold;
}

.header a:hover {
  text-decoration: underline;
}

/* Add space below fixed header */
.hero,
.products,
.support,
.footer {
  margin-top: 70px;
}

/* Hero Section */
.hero {
  background: url('https://via.placeholder.com/1200x400') no-repeat center center/cover;
  color: white;
  text-align: center;
  padding: 120px 20px;
}

.hero h2 {
  font-size: 2.5rem;
}

.hero p {
  font-size: 1.2rem;
  max-width: 600px;
  margin: 0 auto;
}

.hero button {
  padding: 10px 20px;
  margin-top: 20px;
  background: #4d3624;
  color: white;
  border: none;
  cursor: pointer;
}

/* Products Section */
.products {
  padding: 3rem 2rem;
  background: #fff;
  text-align: center;
}

.product-list {
  display: grid;
  grid-template-columns: repeat(4, 1fr); /* 4 per row */
  gap: 20px;
  justify-items: center;
}

.product {
  background: #fafafa;
  padding: 1rem;
  border: 1px solid #ddd;
  width: 100%;
  max-width: 220px;
  text-align: center;
  transition: transform 0.3s ease;
}

.product:hover {
  transform: scale(1.05);
}

.product img {
  width: 100%;
  height: 180px; /* adjust as needed */
  object-fit: cover; /* ensures proper fit */
  border-radius: 8px;
}

/* Responsive grid: adjust number of columns on smaller screens */
@media (max-width: 992px) {
  .product-list {
    grid-template-columns: repeat(3, 1fr);
  }
}

@media (max-width: 768px) {
  .product-list {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 500px) {
  .product-list {
    grid-template-columns: 1fr;
  }
}

/* Support Section */
.support {
  padding: 2rem;
  background: #eee;
  text-align: center;
}

.support button {
  padding: 10px 20px;
  background: #4d3624;
  color: white;
  border: none;
  cursor: pointer;
}

/* Footer */
.footer {
  background: #333;
  color: white;
import React from 'react';
import './App.css';

function App() {
  const products = [
    { id: 1, name: "Handwoven Basket", image: "https://u-mercari-images.mercdn.net/photos/m43384901659_2.jpg", price: "$25" },
    { id: 2, name: "Wooden Mask", image: "https://thepurpleturtles.com/cdn/shop/files/SUJP0571_700x700.jpg?v=1755471777", price: "$40" },
    { id: 3, name: "Beaded Jewelry", image: "https://m.media-amazon.com/images/I/816LXJqP9QL._UY1100_.jpg", price: "$30" },
    { id: 4, name: "Tribal Painting", image: "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTpIirNVAQN3e6J-K5NtNJvRUcaLEN03A-Q4A&s", price: "$35" },
    { id: 5, name: "Clay Pottery", image: "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSitAPaaJdaWto_yq_Fg1xnIo5FWRB5Yax4oA&s", price: "$20" },
  ];

  return (
    <div>
      {/* Header */}
      <header className="header">
        <h1>Tribal Treasures</h1>
        <nav>
          <a href="#products">Products</a>
          <a href="#support">Support</a>
          <a href="#contact">Contact</a>
        </nav>
      </header>

      {/* Hero Section */}
      <section className="hero">
        <h2>Empowering Tribes Through Art</h2>
        <p>Buy unique, handcrafted goods and support sustainable livelihoods for tribal artisans.</p>
        <button onClick={() => document.getElementById('products').scrollIntoView({ behavior: 'smooth' })}>
          Explore Products
        </button>
      </section>

      {/* Products Section */}
      <section className="products" id="products">
        <h2>Our Handicrafts</h2>
        <div className="product-list">
          {products.map(product => (
            <div key={product.id} className="product">
              <img src={product.image} alt={product.name} />
              <h3>{product.name}</h3>
              <p>{product.price}</p>
            </div>
          ))}
        </div>
      </section>

      {/* Support Section */}
      <section className="support" id="support">
        <h2>Support the Cause</h2>
        <p>Your purchase directly supports tribal artisans and their communities. You can also donate or partner with us.</p>
        <button>Donate Now</button>
      </section>

      {/* Footer */}
      <footer className="footer" id="contact">
        <p>Contact us: tribalart@support.org | +1 123 456 7890</p>
        <p>&copy; 2025 Tribal Treasures. All rights reserved.</p>
      </footer>
    </div>
  );
}

export default App;
  text-align: center;
  padding: 1rem;
}
