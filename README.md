<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Rushford Foods Inventory Manager</title>

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:'Segoe UI',sans-serif;
}

body{
background:#f4f7fa;
}

.sidebar{
position:fixed;
width:250px;
height:100%;
background:#156c30;
color:white;
padding:20px;
}

.sidebar h2{
margin-bottom:30px;
}

.sidebar ul{
list-style:none;
}

.sidebar li{
padding:15px 0;
cursor:pointer;
}

.main{
margin-left:250px;
padding:25px;
}

.header{
display:flex;
justify-content:space-between;
margin-bottom:25px;
}

.cards{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
gap:20px;
margin-bottom:25px;
}

.card{
background:white;
padding:20px;
border-radius:12px;
box-shadow:0 3px 8px rgba(0,0,0,.08);
}

.card h3{
color:#555;
}

.big{
font-size:32px;
font-weight:bold;
color:#156c30;
margin-top:10px;
}

.alert{
color:#d60000;
font-weight:bold;
}

.table-box{
background:white;
padding:20px;
border-radius:12px;
box-shadow:0 3px 8px rgba(0,0,0,.08);
}

table{
width:100%;
border-collapse:collapse;
margin-top:15px;
}

th{
background:#156c30;
color:white;
}

th,td{
padding:12px;
border:1px solid #ddd;
text-align:left;
}

.low{
background:#ffe0e0;
}

.search{
padding:10px;
width:300px;
margin-bottom:15px;
}

button{
padding:8px 15px;
background:#156c30;
border:none;
color:white;
border-radius:5px;
cursor:pointer;
}

</style>
</head>

<body>

<div class="sidebar">

<h2>Rushford Foods</h2>

<ul>
<li>📊 Dashboard</li>
<li>📦 Inventory</li>
<li>🚚 Receiving</li>
<li>📋 Purchase Orders</li>
<li>🥩 Meat</li>
<li>🥛 Dairy</li>
<li>🍎 Produce</li>
<li>❄ Frozen</li>
<li>👥 Employees</li>
<li>⚙ Settings</li>
</ul>

</div>

<div class="main">

<div class="header">

<h1>Inventory Dashboard</h1>

<div>
Manager Logged In
</div>

</div>

<div class="cards">

<div class="card">
<h3>Total Products</h3>
<div class="big">5,483</div>
</div>

<div class="card">
<h3>Inventory Value</h3>
<div class="big">$487,422</div>
</div>

<div class="card">
<h3>Low Stock Items</h3>
<div class="big alert">37</div>
</div>

<div class="card">
<h3>Deliveries Today</h3>
<div class="big">4</div>
</div>

</div>

<div class="cards">

<div class="card">
<h3>Receiving Dock</h3>
<p>✓ McLane Delivery 8:00 AM</p>
<p>✓ Pepsi Delivery 10:30 AM</p>
<p>Next: Dairy Farmers 1:00 PM</p>
</div>

<div class="card">
<h3>Critical Alerts</h3>
<p class="alert">Milk 2% - 6 units left</p>
<p class="alert">Bananas - 18 lbs left</p>
<p class="alert">Mountain Dew 12pk - 4 cases</p>
</div>

</div>

<div class="table-box">

<input
class="search"
placeholder="Search Inventory"
onkeyup="searchInventory()"
id="search">

<table id="inventoryTable">

<thead>

<tr>
<th>Product</th>
<th>Department</th>
<th>Shelf</th>
<th>Backroom</th>
<th>Total</th>
<th>Location</th>
<th>Status</th>
</tr>

</thead>

<tbody>

<tr>
<td>Milk Gallon</td>
<td>Dairy</td>
<td>6</td>
<td>12</td>
<td>18</td>
<td>D2-R3</td>
<td class="alert">Low</td>
</tr>

<tr>
<td>Bananas</td>
<td>Produce</td>
<td>18</td>
<td>50</td>
<td>68</td>
<td>P1-R2</td>
<td>Good</td>
</tr>

<tr>
<td>Pepsi 12 Pack</td>
<td>Grocery</td>
<td>15</td>
<td>48</td>
<td>63</td>
<td>G4-R1</td>
<td>Good</td>
</tr>

<tr>
<td>Ribeye Steaks</td>
<td>Meat</td>
<td>8</td>
<td>22</td>
<td>30</td>
<td>M1-R4</td>
<td>Good</td>
</tr>

</tbody>

</table>

</div>

</div>

<script>

function searchInventory(){

let input =
document.getElementById("search").value.toLowerCase();

let rows =
document.querySelectorAll("#inventoryTable tbody tr");

rows.forEach(row=>{

row.style.display=
row.innerText.toLowerCase().includes(input)
? ""
: "none";

});

}

</script>

</body>
</html>
