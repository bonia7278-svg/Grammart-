<!DOCTYPE html>
<html lang="bn">
<head>
<meta charset="UTF-8">
<title>GramMart</title>
<meta name="viewport" content="width=device-width, initial-scale=1">
<style>
body{margin:0;font-family:Arial;background:#f1f3f6}
header{background:#2874f0;color:#fff;padding:12px;text-align:center}
.products{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:15px;padding:15px}
.card{background:#fff;padding:10px;border-radius:5px}
.card img{width:100%;height:140px;object-fit:cover}
button{padding:8px;border:none;border-radius:4px;cursor:pointer}
.cartBtn{background:#ff9f00;width:100%}
.modal{display:none;position:fixed;top:0;left:0;width:100%;height:100%;background:rgba(0,0,0,.6)}
.box{background:#fff;margin:5% auto;padding:15px;width:90%;max-width:420px;border-radius:5px}
input,textarea{width:100%;padding:7px;margin:5px 0}
.close{float:right;color:red}
.price{color:green;font-weight:bold}
footer{text-align:center;padding:12px}
</style>
</head>

<body>

<header>
<h2>🛒 GramMart</h2>
<p>Simple Village E-Commerce</p>
<button onclick="openCart()">🛍️ Cart (<span id="cartCount">0</span>)</button>
</header>

<div class="products" id="productList"></div>

<!-- CART -->
<div class="modal" id="cartModal">
<div class="box">
<span class="close" onclick="closeAll()">✖</span>
<h3>Your Cart</h3>
<div id="cartItems"></div>
<p>Delivery: ₹<span id="delivery">20</span></p>
<h4>Total: ₹<span id="total"></span></h4>
<button onclick="checkout()">Checkout</button>
</div>
</div>

<!-- CHECKOUT -->
<div class="modal" id="checkoutModal">
<div class="box">
<span class="close" onclick="closeAll()">✖</span>
<h3>Delivery Details</h3>
<input id="name" placeholder="Name">
<input id="phone" placeholder="Phone">
<textarea id="address" placeholder="Full Address"></textarea>
<p><b>Payment:</b> Cash on Delivery</p>
<button onclick="placeOrder()">Place Order</button>
</div>
</div>

<script>
let adminPhone="917810931188";
let deliveryCharge=20;

let products=[
 {name:"চাল",price:50,img:"https://i.imgur.com/8Qf4K8M.jpg"},
 {name:"ডাল",price:90,img:"https://i.imgur.com/2nCt3S6.jpg"},
 {name:"আলু",price:30,img:"https://i.imgur.com/6zQKZ8n.jpg"}
];

let cart=[];

function render(){
 let h="";
 products.forEach((p,i)=>{
  h+=`<div class="card">
  <img src="${p.img}">
  <h4>${p.name}</h4>
  <p class="price">₹${p.price}</p>
  <button class="cartBtn" onclick="addCart(${i})">Add to Cart</button>
  </div>`;
 });
 productList.innerHTML=h;
}
render();

function addCart(i){
 let item=cart.find(c=>c.name==products[i].name);
 if(item){item.qty++;}
 else{cart.push({...products[i],qty:1});}
 updateCart();
}

function updateCart(){
 cartCount.innerText=cart.reduce((a,b)=>a+b.qty,0);
 let h="",sum=0;
 cart.forEach((c,i)=>{
  sum+=c.price*c.qty;
  h+=`<p>${c.name} x ${c.qty} = ₹${c.price*c.qty}</p>`;
 });
 cartItems.innerHTML=h||"Cart Empty";
 total.innerText=sum+deliveryCharge;
}

function openCart(){
 updateCart();
 cartModal.style.display="block";
}

function checkout(){
 cartModal.style.display="none";
 checkoutModal.style.display="block";
}

function placeOrder(){
 let msg="🛒 GramMart New Order\n";
 cart.forEach(c=>{
  msg+=`${c.name} x ${c.qty} = ₹${c.price*c.qty}\n`;
 });
 msg+=`Delivery: ₹${deliveryCharge}\n`;
 msg+=`Total: ₹${total.innerText}\n\n`;
 msg+=`Name: ${name.value}\nPhone: ${phone.value}\nAddress: ${address.value}\nPayment: COD`;
 window.open("https://wa.me/"+adminPhone+"?text="+encodeURIComponent(msg));
}

function closeAll(){
 cartModal.style.display=checkoutModal.style.display="none";
}
</script>

<footer>
📞 <a href="tel:+917810931188">Call</a> |
💬 <a href="https://wa.me/917810931188">WhatsApp</a>
</footer>

</body>
</html>
