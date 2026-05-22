<!DOCTYPE html>
<html>
<head>
  <title>Frozen Goods System</title>
  <style>
    body { font-family: Arial; margin: 0; background:#f4f4f4; }
    .tabs { display: flex; background: #222; }
    .tabs button {
      flex: 1; padding: 15px; color: white;
      background: #222; border: none; cursor: pointer;
    }
    .tabs button:hover { background: #444; }
    .tab { display: none; padding: 20px; }
    .active { display: block; }

    input, select { padding: 8px; margin: 5px; }
    table { width: 100%; background: white; border-collapse: collapse; }
    th, td { border: 1px solid #ddd; padding: 8px; text-align: center; }
    th { background: #333; color: white; }
  </style>
</head>

<body>

<div class="tabs">
  <button onclick="showTab('orders')">Orders</button>
  <button onclick="showTab('dashboard')">Dashboard</button>
  <button onclick="showTab('inventory')">Inventory</button>
</div>

<!-- ORDERS -->
<div id="orders" class="tab active">
  <h2>Add Order</h2>

  <input id="customer" placeholder="Customer Name">
  <input id="item" placeholder="Item">
  <input id="qty" type="number" placeholder="Qty">
  <input id="price" type="number" placeholder="Price">

  <button onclick="addOrder()">Add</button>

  <h3>Orders List</h3>
  <table id="ordersTable">
    <tr><th>Customer</th><th>Item</th><th>Qty</th><th>Total</th></tr>
  </table>
</div>

<!-- DASHBOARD -->
<div id="dashboard" class="tab">
  <h2>Dashboard</h2>
  <p>Total Sales: <span id="totalSales">0</span></p>
</div>

<!-- INVENTORY -->
<div id="inventory" class="tab">
  <h2>Inventory</h2>
  <table>
    <tr><th>Item</th><th>Stock Left</th></tr>
    <tr><td>Gyoza</td><td id="stock-gyoza">50</td></tr>
    <tr><td>Lumpia</td><td id="stock-lumpia">50</td></tr>
  </table>
</div>

<script>
let orders = JSON.parse(localStorage.getItem("orders") || "[]");

function showTab(tab){
  document.querySelectorAll('.tab').forEach(t => t.classList.remove('active'));
  document.getElementById(tab).classList.add('active');
}

function addOrder(){
  let order = {
    customer: customer.value,
    item: item.value,
    qty: parseInt(qty.value),
    price: parseFloat(price.value),
  };

  order.total = order.qty * order.price;

  orders.push(order);
  localStorage.setItem("orders", JSON.stringify(orders));

  render();
}

function render(){
  let table = document.getElementById("ordersTable");
  table.innerHTML = "<tr><th>Customer</th><th>Item</th><th>Qty</th><th>Total</th></tr>";

  let totalSales = 0;

  orders.forEach(o => {
    table.innerHTML += `<tr>
      <td>${o.customer}</td>
      <td>${o.item}</td>
      <td>${o.qty}</td>
      <td>${o.total}</td>
    </tr>`;
    totalSales += o.total;
  });

  document.getElementById("totalSales").innerText = totalSales;
}

render();
</script>

</body>
</html>
