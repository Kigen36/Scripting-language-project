# Scripting-language-project
An e commerce website with html and JavaScript 
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Moses' Shop</title>

<style>
* { box-sizing: border-box; }

html { scroll-behavior: smooth; }

body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #f4f6f8;
}

header {
  position: sticky;
  top: 0;
  z-index: 1000;
  background: #0a3d62;
  color: white;
  padding: 15px 30px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

nav a {
  color: white;
  margin-left: 15px;
  text-decoration: none;
  font-weight: bold;
}

.hero {
  background: #3c6382;
  color: white;
  padding: 60px 20px;
  text-align: center;
}

.container {
  padding: 40px 20px;
}

.products {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 20px;
}

.product, .panel, .cart {
  background: white;
  padding: 15px;
  border-radius: 6px;
  box-shadow: 0 2px 6px rgba(0,0,0,.1);
}

.product img {
  width: 100%;
  height: 170px;
  object-fit: cover;
  border-radius: 4px;
}

button {
  background: #38ada9;
  border: none;
  padding: 8px 12px;
  cursor: pointer;
  border-radius: 4px;
  color: white;
  font-weight: bold;
}

button:hover { background: #079992; }

.cart-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 8px;
}

.cart-controls button {
  margin: 0 3px;
}

input {
  width: 100%;
  padding: 8px;
  margin-bottom: 10px;
}

footer {
  background: #0a3d62;
  color: white;
  text-align: center;
  padding: 20px;
  margin-top: 50px;
}
</style>
</head>

<body>

<header>
  <h2>Moses' Shop</h2>
  <nav>
    <a href="#products">Products</a>
    <a href="#cart">Cart</a>
    <a href="#admin">Admin</a>
  </nav>
</header>

<section class="hero">
  <h1>Affordable Electronics in Kenya</h1>
  <p>Fast • Secure • Reliable</p>
</section>

<!-- PRODUCTS -->
<div class="container" id="products">
<h2>Products</h2>
<div class="products" id="productList"></div>
</div>

<!-- CART -->
<div class="container" id="cart">
<h2>Shopping Cart</h2>

<div class="cart" id="cartBox"></div>
<h3>Total: KES <span id="total">0</span></h3>

<button onclick="clearCart()">Clear Cart</button>
<button onclick="mpesaCheckout()">Pay with M-Pesa</button>
</div>

<!-- ADMIN PANEL -->
<div class="container" id="admin">
<h2>Admin Panel (Add Product)</h2>

<div class="panel">
<input id="pName" placeholder="Product Name">
<input id="pPrice" type="number" placeholder="Price (KES)">
<input id="pImage" placeholder="Image URL">
<button onclick="addProduct()">Add Product</button>
</div>
</div>

<footer>
<p>© 2026 Moses' Shop</p>
</footer>

<script>
/* ---------- DATA ---------- */
let products = JSON.parse(localStorage.getItem("products")) || [
  { name: "Laptop", price: 85000, img: "https://images.unsplash.com/photo-1517336714731-489689fd1ca8?auto=format&fit=crop&w=600&q=60" },
  { name: "Smartphone", price: 45000, img: "https://images.unsplash.com/photo-1511707171634-5f897ff02aa9?auto=format&fit=crop&w=600&q=60" },
  { name: "Headphones", price: 6500, img: "https://images.unsplash.com/photo-1505740420928-5e560c06d30e?auto=format&fit=crop&w=600&q=60" }
];

let cart = JSON.parse(localStorage.getItem("cart")) || {};

/* ---------- RENDER PRODUCTS ---------- */
function renderProducts() {
  const list = document.getElementById("productList");
  list.innerHTML = "";

  products.forEach(p => {
    list.innerHTML += `
      <div class="product">
        <img src="${p.img}">
        <h3>${p.name}</h3>
        <p>KES ${p.price}</p>
        <button onclick="addToCart('${p.name}', ${p.price})">Add to Cart</button>
      </div>
    `;
  });

  localStorage.setItem("products", JSON.stringify(products));
}

/* ---------- CART LOGIC ---------- */
function addToCart(name, price) {
  cart[name] = cart[name] || { price, qty: 0 };
  cart[name].qty++;
  saveCart();
}

function changeQty(name, delta) {
  cart[name].qty += delta;
  if (cart[name].qty <= 0) delete cart[name];
  saveCart();
}

function clearCart() {
  cart = {};
  saveCart();
}

function saveCart() {
  localStorage.setItem("cart", JSON.stringify(cart));
  renderCart();
}

function renderCart() {
  const box = document.getElementById("cartBox");
  box.innerHTML = "";
  let total = 0;

  const items = Object.keys(cart);
  if (!items.length) {
    box.innerHTML = "<p>Cart is empty</p>";
  }

  items.forEach(item => {
    const { price, qty } = cart[item];
    total += price * qty;

    box.innerHTML += `
      <div class="cart-item">
        <span>${item} (${qty})</span>
        <div class="cart-controls">
          <button onclick="changeQty('${item}',1)">+</button>
          <button onclick="changeQty('${item}',-1)">−</button>
        </div>
        <strong>KES ${price * qty}</strong>
      </div>
    `;
  });

  document.getElementById("total").textContent = total;
}

/* ---------- ADMIN ---------- */
function addProduct() {
  const name = pName.value;
  const price = +pPrice.value;
  const img = pImage.value;

  if (!name || !price || !img) return alert("Fill all fields");

  products.push({ name, price, img });
  pName.value = pPrice.value = pImage.value = "";
  renderProducts();
}

/* ---------- MPESA ---------- */
function mpesaCheckout() {
  if (!Object.keys(cart).length) return alert("Cart is empty");

  const phone = prompt("Enter M-Pesa phone number:");
  if (!phone) return;

  alert("STK Push sent to " + phone + "\n( Simulation )");
  clearCart();
}

/* ---------- INIT ---------- */
renderProducts();
renderCart();
</script>

</body>
</html>
