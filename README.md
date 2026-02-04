<!DOCTYPE html>
<html lang="bn">
<head>
<meta charset="UTF-8">
<title>GramMart | Online Village Market</title>
<meta name="viewport" content="width=device-width, initial-scale=1">
<style>
body{margin:0;font-family:Arial;background:#f1f3f6}
header{background:#2874f0;color:#fff;padding:12px;text-align:center}
.products{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:15px;padding:15px}
.card{background:#fff;border-radius:5px;padding:10px;cursor:pointer}
.card img{width:100%;height:150px;object-fit:cover}
.price{color:green;font-weight:bold}
button{padding:10px;border:none;border-radius:4px;cursor:pointer}
.buy{background:#ff9f00;width:100%}
.adminBtn{background:#388e3c;color:#fff;margin:10px}
.modal{display:none;position:fixed;top:0;left:0;width:100%;height:100%;background:rgba(0,0,0,.6)}
.box{background:#fff;margin:5% auto;padding:15px;width:90%;max-width:400px;border-radius:5px}
input,textarea{width:100%;padding:8px;margin:5px 0}
.close{float:right;color:red;cursor:pointer}
footer{text-align:center;padding:15px}
</style>
</head>

<body>

<header>
<h2>🛒 GramMart</h2>
<p>গ্রামের জিনিস, গ্রামের দাম</p>
<button class="adminBtn" onclick="openAdmin()">Admin Panel</button>
</header>

<div class="products" id="productList"></div>

<!-- PRODUCT DETAILS -->
<div class="modal" id="detailModal">
  <div class="box">
    <span class="close" onclick="closeAll()">✖</span>
    <img id="dimg" style="width:100%;height:180px;object-fit:cover">
    <h3 id="dname"></h3>
    <p id="dprice"></p>
    <p id="ddesc"></p>
    <button class="buy" onclick="openOrder()">Order Now (COD)</button>
  </div>
</div>

<!-- ORDER FORM -->
<div class="modal" id="orderModal">
  <div class="box">
    <span class="close" onclick="closeAll()">✖</span>
    <h3>Delivery Details</h3>
    <input id="cname" placeholder="আপনার নাম">
    <input id="cphone" placeholder="ফোন নম্বর">
    <textarea id="caddress" placeholder="সম্পূর্ণ ঠিকানা"></textarea>
    <input id="cqty" placeholder="পরিমাণ">
    <p>Payment: <b>Cash on Delivery</b></p>
    <button class="buy" onclick="sendOrder()">Confirm Order</button>
  </div>
</div>

<!-- ADMIN PANEL -->
<div class="modal" id="adminModal">
  <div class="box">
    <span class="close" onclick="closeAll()">✖</span>
    <h3>Add Product</h3>
    <input id="pname" placeholder="Product name">
    <input id="pprice" placeholder="Price">
    <input id="pimg" placeholder="Image URL">
    <textarea id="pdesc" placeholder="Description"></textarea>
    <button class="adminBtn" onclick="addProduct()">Add</button>
    <hr>
    <h4>Remove Product</h4>
    <div id="adminList"></div>
  </div>
</div>

<script>
let adminPhone="917810931188";
let products=JSON.parse(localStorage.getItem("products"))||[
 {name:"চাল",price:"₹50/kg",img:"https://i.imgur.com/8Qf4K8M.jpg",desc:"খাঁটি গ্রামের চাল"},
 {name:"ডাল",price:"₹90/kg",img:"https://i.imgur.com/2nCt3S6.jpg",desc:"ভালো মানের ডাল"}
];
let current={};

function render(){
 localStorage.setItem("products",JSON.stringify(products));
 let html="";
 products.forEach((p,i)=>{
  html+=`<div class="card" onclick="openDetail(${i})">
  <img src="${p.img}"><h3>${p.name}</h3>
  <p class="price">${p.price}</p></div>`;
 });
 document.getElementById("productList").innerHTML=html;
 adminList();
}
render();

function openDetail(i){
 current=products[i];
 dimg.src=current.img;
 dname.innerText=current.name;
 dprice.innerText=current.price;
 ddesc.innerText=current.desc;
 detailModal.style.display="block";
}
function openOrder(){
 detailModal.style.display="none";
 orderModal.style.display="block";
}
function sendOrder(){
 let msg=`🛒 New Order (GramMart)
Product: ${current.name}
Price: ${current.price}
Qty: ${cqty.value}
Name: ${cname.value}
Phone: ${cphone.value}
Address: ${caddress.value}
Payment: Cash on Delivery`;
 window.open("https://wa.me/"+adminPhone+"?text="+encodeURIComponent(msg));
}
function openAdmin(){adminModal.style.display="block";}
function addProduct(){
 products.push({name:pname.value,price:pprice.value,img:pimg.value,desc:pdesc.value});
 render(); alert("Product Added");
}
function removeProduct(i){products.splice(i,1);render();}
function adminList(){
 let h="";
 products.forEach((p,i)=>{
  h+=`<p>${p.name} <button onclick="removeProduct(${i})">Remove</button></p>`;
 });
 document.getElementById("adminList").innerHTML=h;
}
function closeAll(){
 detailModal.style.display=orderModal.style.display=adminModal.style.display="none";
}
</script>

<footer>
📞 <a href="tel:+917810931188">Call</a> |
💬 <a href="https://wa.me/917810931188">WhatsApp</a>
</footer>

</body>
</html>
