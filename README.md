<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Digital Store | ديجيتال ستور</title>
<style>
*{box-sizing:border-box}
body{margin:0;font-family:Tahoma,Arial;background:#0b1020;color:#fff}
header{padding:25px 16px;text-align:center;background:linear-gradient(135deg,#14264b,#075985)}
header h1{margin:0;font-size:32px;color:#67e8f9}
header p{color:#dbeafe}
nav{display:flex;justify-content:center;gap:10px;flex-wrap:wrap;padding:15px;background:#111a30}
nav a{color:#fff;text-decoration:none;padding:9px 13px;border-radius:20px;background:#243451}
.container{max-width:1050px;margin:auto;padding:22px 15px}
.welcome{text-align:center;padding:25px 10px}
.welcome h2{color:#67e8f9}
.section-title{color:#67e8f9;margin-top:35px}
.products{display:grid;grid-template-columns:repeat(auto-fit,minmax(210px,1fr));gap:16px}
.card{background:#151f35;border:1px solid #293b5c;border-radius:15px;padding:18px;text-align:center}
.icon{font-size:42px}
.card h3{margin:12px 0 8px}
.card p{color:#cbd5e1;line-height:1.7;min-height:48px}
button{border:0;background:#0891b2;color:white;padding:11px 18px;border-radius:9px;font-size:15px;cursor:pointer}
button:hover{background:#0e7490}
.payment{background:#151f35;border-radius:15px;padding:20px;margin-top:18px;line-height:2}
footer{text-align:center;padding:25px;color:#94a3b8}
</style>
</head>
<body>

<header>
<h1>Digital Store</h1>
<p>متجرك الرقمي لكل ما تحتاجه</p>
</header>

<nav>
<a href="#cv">قوالب CV</a>
<a href="#powerpoint">PowerPoint</a>
<a href="#excel">Excel</a>
<a href="#planner">منظمات رقمية</a>
<a href="#coloring">كتب تلوين</a>
<a href="#payment">الدفع</a>
</nav>

<main class="container">
<section class="welcome">
<h2>أهلاً بك في Digital Store</h2>
<p>منتجات رقمية تساعدك في الدراسة والعمل وتنظيم حياتك.</p>
</section>

<h2 class="section-title">منتجاتنا الرقمية</h2>

<div class="products">
<div class="card" id="cv">
<div class="icon">📄</div>
<h3>قوالب السيرة الذاتية CV</h3>
<p>قوالب عربية وإنجليزية قابلة للتعديل.</p>
  <p>السعر: $3 فقط</p>
<button onclick="order('قوالب CV - $3')">شراء الآن</button>
</div>

<div class="card" id="powerpoint">
<div class="icon">📊</div>
<h3>قوالب PowerPoint</h3>
<p>عروض تقديمية للدراسة والعمل.</p>
<button onclick="order('قوالب PowerPoint')">اطلب المنتج</button>
</div>

<div class="card" id="excel">
<div class="icon">📈</div>
<h3>قوالب Excel</h3>
<p>جداول لتنظيم البيانات والحسابات.</p>
<button onclick="order('قوالب Excel')">اطلب المنتج</button>
</div>

<div class="card" id="planner">
<div class="icon">🗓️</div>
<h3>منظمات رقمية</h3>
<p>مخططات لتنظيم المهام والأهداف.</p>
<button onclick="order('منظمات رقمية')">اطلب المنتج</button>
</div>

<div class="card" id="coloring">
<div class="icon">🖍️</div>
<h3>كتب تلوين للأطفال</h3>
<p>ملفات PDF ممتعة للطباعة والتلوين.</p>
<button onclick="order('كتب تلوين للأطفال')">اطلب المنتج</button>
</div>
</div>

<section id="payment">
<h2 class="section-title">طرق الدفع</h2>
<div class="payment">
<p>🏦 التحويل عبر بنك الكريمي</p>
<p>🏦 التحويل عبر بنك القطيبي</p>
<p>📩 بعد طلب المنتج تواصل معنا لمعرفة بيانات التحويل وتأكيد الطلب.</p>
<p>🔒 لا ترسل بيانات بطاقتك أو كلمة مرورك لأي شخص.</p>
</div>
</section>
</main>

<footer>
<p>Digital Store © 2026</p>
<p>جميع الحقوق محفوظة</p>
</footer>

<script>
function order(product){
  const phone = "967781065082";
  const message = "مرحباً، أريد طلب المنتج: " + product;
  const url = "https://wa.me/" + phone + "?text=" + encodeURIComponent(message);
  window.open(url, "_blank");
}
</script>
</body>
</html>
