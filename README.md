<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Digital Store</title>
<style>
* {box-sizing:border-box}
body {
margin:0;
font-family:Arial;
background:#0b1120;
color:white;
text-align:center;
}
header {
background:#14213d;
padding:35px 15px;
}
h1 {color:#00d9ff;font-size:35px}
header p {color:#ddd}
h2 {margin-top:35px}
.products {
display:flex;
justify-content:center;
flex-wrap:wrap;
gap:20px;
padding:25px;
}
.product {
background:#192b46;
padding:25px;
border-radius:15px;
width:250px;
}
.product h3 {color:#00d9ff}
.product p {color:#ddd}
button {
background:#00bcd4;
color:#00121b;
border:0;
padding:12px 25px;
border-radius:8px;
font-weight:bold;
cursor:pointer;
}
button:hover {background:#fff}
footer {
background:#14213d;
padding:20px;
margin-top:40px;
}
</style>
</head>
<body>

<header>
<h1>Digital Store</h1>
<p>متجرك الرقمي لكل ما تحتاجه</p>
</header>

<h2>منتجاتنا الرقمية</h2>

<div class="products">

<div class="product">
<h3>المنتج الأول</h3>
<p>منتج رقمي مميز</p>
<p>السعر: قريباً</p>
<button onclick="alert('قريباً')">اطلب الآن</button>
</div>

<div class="product">
<h3>المنتج الثاني</h3>
<p>منتج رقمي مميز</p>
<p>السعر: قريباً</p>
<button onclick="alert('قريباً')">اطلب الآن</button>
</div>

<div class="product">
<h3>المنتج الثالث</h3>
<p>منتج رقمي مميز</p>
<p>السعر: قريباً</p>
<button onclick="alert('قريباً')">اطلب الآن</button>
</div>

</div>

<footer>
<p>جميع الحقوق محفوظة © 2026</p>
<p>Digital Store</p>
</footer>

</body>
</html>
