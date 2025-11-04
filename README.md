# Restaurant-Menu
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Royal Feast</title>
<style>
  body {
    margin: 0;
    font-family: "Poppins", sans-serif;
    background: #1a0f00 url('https://www.toptal.com/designers/subtlepatterns/patterns/royal-pattern.png');
    background-size: cover;
    color: #f8d47b;
    overflow-x: hidden;
  }

  h1, h2, h3 { text-align: center; }

  .hidden { display: none; }

  .container {
    padding: 20px;
    text-align: center;
    max-width: 900px;
    margin: 0 auto;
  }

  input, button, textarea {
    font-family: inherit;
    padding: 10px;
    border-radius: 10px;
    border: none;
    margin: 5px;
  }

  input, textarea { width: 80%; }

  button {
    background: linear-gradient(135deg, #d4af37, #8b7500);
    color: #fff;
    cursor: pointer;
    font-weight: bold;
  }

  button:hover {
    background: linear-gradient(135deg, #f1d86b, #a98c00);
  }

  .menu, .cuisine-options {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 20px;
  }

  .dish, .cuisine {
    background: rgba(255, 255, 255, 0.05);
    border: 1px solid #d4af37;
    border-radius: 15px;
    width: 220px;
    text-align: center;
    padding: 15px;
    transition: transform 0.3s;
  }

  .dish:hover, .cuisine:hover { transform: scale(1.05); }

  .bill-table {
    width: 80%;
    margin: 0 auto;
    border-collapse: collapse;
    color: white;
  }

  .bill-table th, .bill-table td {
    border: 1px solid #d4af37;
    padding: 8px;
  }

  .bill-table th { background: rgba(212,175,55,0.3); }

  .btn-row { margin-top: 20px; }

  /* Scooter animation */
  .scooter {
    position: absolute;
    bottom: 50px;
    left: -200px;
    width: 150px;
    transition: left 3s linear;
  }
  .move { left: 110%; }

  /* Spinner */
  .spinner {
    border: 6px solid rgba(255,255,255,0.1);
    border-top: 6px solid #d4af37;
    border-radius: 50%;
    width: 60px;
    height: 60px;
    margin: 20px auto;
    animation: spin 1s linear infinite;
  }

  @keyframes spin { 0% {transform: rotate(0deg);} 100% {transform: rotate(360deg);} }

  /* ✨ Shimmering Text */
  .shimmer-text {
    font-size: 1.5rem;
    font-weight: bold;
    background: linear-gradient(90deg, #f8d47b, #fff7c0, #f8d47b);
    background-size: 200%;
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    animation: shimmer 2s linear infinite;
  }

  @keyframes shimmer {
    0% { background-position: 0% 50%; }
    100% { background-position: 200% 50%; }
  }

  /* Payment Message */
  .payment-box {
    background: rgba(255, 255, 255, 0.05);
    border: 2px solid #d4af37;
    border-radius: 15px;
    padding: 20px;
    color: #fff;
    margin: 20px auto;
    max-width: 400px;
    display: none;
  }

  .success { color: #00ff80; }
  .failed { color: #ff5050; }

  /* Print styles */
  @media print {
    body * { visibility: hidden; }
    #billPage, #billPage * { visibility: visible; }
    #billPage {
      position: absolute;
      left: 0; top: 0;
      width: 100%;
      background: white;
      color: black;
    }
    button { display: none; }
  }
</style>
</head>
<body>

<!-- FRONT PAGE -->
<section id="frontPage" class="container">
  <h1>🍽️ Royal Feast</h1>
  <h3>Enter Your Details</h3>
  <form id="customerForm">
    <input type="text" id="custName" placeholder="Full Name" required /><br>
    <input type="tel" id="custPhone" placeholder="Phone Number" required /><br>
    <textarea id="custAddress" placeholder="Delivery Address" required></textarea><br>
    <button type="submit">Continue to Cuisines ➡️</button>
  </form>
</section>

<!-- CUISINE PAGE -->
<section id="cuisinePage" class="container hidden">
  <h2>🍴 Select Your Cuisine</h2>
  <div class="cuisine-options" id="cuisineOptions"></div>
</section>

<!-- MENU PAGE -->
<section id="menuPage" class="container hidden">
  <h2 id="cuisineTitle">🍛 Dishes</h2>
  <div id="menuList" class="menu"></div>
  <h3>Total: ₹<span id="total">0</span></h3>
  <button id="viewBill">View Bill 🧾</button>
</section>

<!-- BILL PAGE -->
<section id="billPage" class="container hidden">
  <h2>🧾 Royal Feast Bill</h2>
  <div id="customerDetails"></div>
  <table class="bill-table" id="billTable">
    <thead>
      <tr><th>Dish</th><th>Qty</th><th>Price</th><th>Subtotal</th></tr>
    </thead>
    <tbody></tbody>
  </table>
  <h3>Total: ₹<span id="billTotal">0</span></h3>
  <div class="btn-row">
    <button id="printBill">🖨️ Print Bill</button>
    <button id="payNow">💳 Pay Now</button>
  </div>
  <div id="paymentMessage" class="payment-box"></div>
  <div id="processing" class="hidden">
    <div class="spinner"></div>
    <h3 class="shimmer-text">Processing Bill...</h3>
  </div>
</section>

<!-- THANK YOU PAGE -->
<section id="thankPage" class="container hidden">
  <h1>🙏 நன்றி!</h1>
  <h2>உங்கள் சுவையான பயணம் ராயல் ஃபீஸ்டுடன் தொடங்குகிறது!</h2>
  <img class="scooter" id="scooter" src="https://cdn-icons-png.flaticon.com/512/2972/2972185.png">
</section>

<script>
  const frontPage = document.getElementById('frontPage');
  const cuisinePage = document.getElementById('cuisinePage');
  const menuPage = document.getElementById('menuPage');
  const billPage = document.getElementById('billPage');
  const thankPage = document.getElementById('thankPage');
  const cuisineOptions = document.getElementById('cuisineOptions');
  const menuList = document.getElementById('menuList');
  const totalSpan = document.getElementById('total');
  const billTotal = document.getElementById('billTotal');
  const billTableBody = document.querySelector('#billTable tbody');
  const scooter = document.getElementById('scooter');
  const customerDetails = document.getElementById('customerDetails');
  const processingDiv = document.getElementById('processing');
  const paymentMsg = document.getElementById('paymentMessage');
  let customer = {}, cart = {}, selectedCuisine = '';

  const cuisines = [
    { name: "Indian" }, { name: "Chinese" },
    { name: "Italian" }, { name: "Dessert" }
  ];

  const dishes = {
    Indian: [
      ["Butter Chicken",240],["Paneer Tikka",180],["Biryani",220],["Masala Dosa",150],
      ["Chicken Tandoori",250],["Rogan Josh",260],["Dal Makhani",170],["Pav Bhaji",140]
    ],
    Chinese: [
      ["Hakka Noodles",160],["Manchurian",170],["Spring Rolls",120],["Fried Rice",150],
      ["Schezwan Noodles",180],["Chilli Paneer",190],["Garlic Chicken",210],["Hot & Sour Soup",120]
    ],
    Italian: [
      ["Margherita Pizza",300],["Pasta Alfredo",260],["Lasagna",280],["Bruschetta",150],
      ["Arrabiata Pasta",250],["Garlic Bread",140],["Cheese Risotto",270],["Veg Pizza",280]
    ],
    Dessert: [
      ["Gulab Jamun",100],["Chocolate Lava Cake",150],["Ice Cream Sundae",130],["Rasmalai",140],
      ["Cheesecake",180],["Brownie",120],["Falooda",160],["Kulfi",110]
    ]
  };

  document.getElementById('customerForm').addEventListener('submit', e => {
    e.preventDefault();
    customer = {
      name: document.getElementById('custName').value,
      phone: document.getElementById('custPhone').value,
      address: document.getElementById('custAddress').value
    };
    frontPage.classList.add('hidden');
    cuisinePage.classList.remove('hidden');
  });

  cuisines.forEach(c => {
    const div = document.createElement('div');
    div.className = 'cuisine';
    div.innerHTML = `<h3>${c.name}</h3><button onclick="selectCuisine('${c.name}')">Select</button>`;
    cuisineOptions.appendChild(div);
  });

  function selectCuisine(name) {
    selectedCuisine = name;
    cuisinePage.classList.add('hidden');
    menuPage.classList.remove('hidden');
    showMenu(name);
  }

  function showMenu(cuisine) {
    document.getElementById('cuisineTitle').textContent = cuisine + " Dishes 🍴";
    menuList.innerHTML = '';
    dishes[cuisine].forEach(([name, price]) => {
      const div = document.createElement('div');
      div.className = 'dish';
      div.innerHTML = `
        <h3>${name}</h3>
        <p>₹${price}</p>
        <button onclick="addToCart('${name}', ${price})">Add</button>
        <button onclick="removeFromCart('${name}')">Remove</button>
      `;
      menuList.appendChild(div);
    });
  }

  function updateTotal() {
    let total = 0;
    Object.values(cart).forEach(i => total += i.qty * i.price);
    totalSpan.textContent = total;
  }

  function addToCart(name, price) {
    if (!cart[name]) cart[name] = { qty: 0, price };
    cart[name].qty++;
    updateTotal();
  }

  function removeFromCart(name) {
    if (cart[name]) {
      cart[name].qty--;
      if (cart[name].qty <= 0) delete cart[name];
      updateTotal();
    }
  }

  document.getElementById('viewBill').addEventListener('click', () => {
    menuPage.classList.add('hidden');
    billPage.classList.remove('hidden');
    generateBill();
  });

  function generateBill() {
    customerDetails.innerHTML = `
      <h3>Customer: ${customer.name}</h3>
      <p>📞 ${customer.phone}</p>
      <p>🏠 ${customer.address}</p>
      <p>🍴 Cuisine: ${selectedCuisine}</p>
    `;
    billTableBody.innerHTML = '';
    let total = 0;
    for (let dish in cart) {
      let item = cart[dish];
      let subtotal = item.qty * item.price;
      total += subtotal;
      billTableBody.innerHTML += `<tr><td>${dish}</td><td>${item.qty}</td><td>₹${item.price}</td><td>₹${subtotal}</td></tr>`;
    }
    billTotal.textContent = total;
  }

  document.getElementById('printBill').addEventListener('click', () => window.print());

  document.getElementById('payNow').addEventListener('click', () => {
    paymentMsg.style.display = 'block';
    paymentMsg.innerHTML = "<p>Processing Payment...</p>";
    paymentMsg.className = 'payment-box';
    setTimeout(() => {
      const success = Math.random() > 0.4; // 60% chance success
      if (success) {
        paymentMsg.innerHTML = "<h3 class='success'>✅ Payment Successful!</h3>";
        paymentMsg.classList.add('success');
        setTimeout(() => {
          billPage.classList.add('hidden');
          thankPage.classList.remove('hidden');
          scooter.classList.add('move');
        }, 3000);
      } else {
        paymentMsg.innerHTML = "<h3 class='failed'>❌ Payment Denied! Please Try Again.</h3>";
        paymentMsg.classList.add('failed');
      }
    }, 2000);
  });
</script>
</body>
</html>
