
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Federal Bureau | FBI</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;
 font-family:Arial,sans-serif;
 background:#080d16;
 color:#fff;
}
header{
 background:#101a2b;
 padding:22px;
 text-align:center;
 border-bottom:2px solid #b99b52;
}
.logo{font-size:28px;font-weight:bold;color:#d8bd78}
nav{
 display:flex;justify-content:center;gap:12px;
 flex-wrap:wrap;padding:18px;background:#0c1422;
}
nav a{color:white;text-decoration:none;padding:10px 16px}
nav a:hover{color:#d8bd78}
.hero{
 min-height:390px;display:flex;flex-direction:column;
 justify-content:center;align-items:center;text-align:center;
 padding:30px;
 background:linear-gradient(135deg,#101e34,#080d16);
}
.hero h1{font-size:42px;color:#d8bd78}
.hero p{color:#b9c2d0;font-size:18px}
button{
 background:#b99b52;color:#101010;border:0;
 padding:13px 25px;border-radius:5px;
 font-weight:bold;cursor:pointer;
}
section{padding:35px 8%;text-align:center}
h2{color:#d8bd78}
.cards{
 display:grid;grid-template-columns:repeat(auto-fit,minmax(210px,1fr));
 gap:18px;margin-top:25px;
}
.card{
 background:#111c2e;padding:25px;border:1px solid #29364a;
 border-radius:10px;
}
.card h3{color:#d8bd78}
form{max-width:500px;margin:20px auto;display:grid;gap:12px}
input,select,textarea{
 width:100%;padding:13px;background:#101a2b;
 border:1px solid #39465a;color:white;border-radius:5px;
}
footer{background:#101a2b;padding:22px;text-align:center;color:#9ca9ba}
</style>
</head>
<body>

<header>
 <div class="logo">🦅 FEDERAL BUREAU</div>
 <p>FEDERAL INVESTIGATION & SECURITY</p>
</header>

<nav>
 <a href="#home">الرئيسية</a>
 <a href="#sectors">القطاعات</a>
 <a href="#ranks">الرتب</a>
 <a href="#apply">التقديم</a>
</nav>

<div class="hero" id="home">
 <h1>FEDERAL BUREAU OF INVESTIGATION</h1>
 <p>النظام الفدرالي الموحد - عالم المحاكاة RP</p>
 <button onclick="document.getElementById('apply').scrollIntoView({behavior:'smooth'})">
 تقديم طلب انضمام
 </button>
</div>

<section id="sectors">
 <h2>القطاعات الفدرالية</h2>
 <div class="cards">
  <div class="card"><h3>FBI</h3><p>مكتب التحقيقات الفدرالي</p></div>
  <div class="card"><h3>CIA</h3><p>وكالة الاستخبارات المركزية</p></div>
  <div class="card"><h3>CIA DO</h3><p>العمليات الاستخباراتية</p></div>
  <div class="card"><h3>CID</h3><p>التحقيقات الجنائية</p></div>
  <div class="card"><h3>IAA</h3><p>وكالة الشؤون الداخلية</p></div>
  <div class="card"><h3>FEDERAL COMMAND</h3><p>القيادة الفدرالية</p></div>
 </div>
</section>

<section id="ranks">
 <h2>الرتب الفدرالية</h2>
 <div class="cards">
  <div class="card">رئيس المكتب</div>
  <div class="card">نائب رئيس المكتب</div>
  <div class="card">مستشار فدرالي</div>
  <div class="card">مدير قطاع</div>
  <div class="card">ضابط</div>
  <div class="card">فرد</div>
 </div>
</section>

<section id="apply">
 <h2>طلب الانضمام</h2>
 <form id="application">
  <input id="name" placeholder="الاسم داخل المدينة" required>
  <input id="discord" placeholder="معرف Discord" required>
  <select id="sector" required>
   <option value="">اختر القطاع</option>
   <option>FBI</option>
   <option>CIA</option>
   <option>CIA DO</option>
   <option>CID</option>
   <option>IAA</option>
  </select>
  <textarea id="reason" placeholder="لماذا ترغب بالانضمام؟" required></textarea>
  <button type="submit">إرسال الطلب</button>
 </form>
 <p id="message"></p>
</section>

<footer>
 FEDERAL BUREAU © 2027<br>
 FiveM Roleplay - Unofficial Project
</footer>

<script>
document.getElementById("application").addEventListener("submit",function(e){
 e.preventDefault();
 document.getElementById("message").textContent=
 "تم تجهيز طلبك محلياً. إرسال الطلبات وحفظها يحتاج ربط قاعدة بيانات.";
});
</script>
</body>
</html>
