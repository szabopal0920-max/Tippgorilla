<!DOCTYPE html>
<html lang="hu">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Tippgorilla - Csomagok</title>

<style>
body{
    margin:0;
    font-family: Arial, sans-serif;
    background:#f5f5f5;
}

header{
    background:white;
    padding:20px;
    text-align:center;
    font-size:28px;
    font-weight:bold;
}

h1{
    text-align:center;
    margin-top:40px;
}

.container{
    width:90%;
    max-width:1100px;
    margin:40px auto;
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
    gap:20px;
}

.card{
    background:white;
    border-radius:10px;
    box-shadow:0 5px 15px rgba(0,0,0,0.1);
    overflow:hidden;
    text-align:center;
}

.price{
    background:#d0892c;
    color:white;
    font-size:40px;
    padding:30px 0;
    font-weight:bold;
}

.card h2{
    margin:20px 0 10px 0;
}

.features{
    padding:20px;
    text-align:left;
}

.features li{
    margin-bottom:10px;
}

button{
    background:#d0892c;
    border:none;
    color:white;
    padding:15px;
    width:80%;
    margin-bottom:20px;
    border-radius:5px;
    font-size:16px;
    cursor:pointer;
}

button:hover{
    opacity:0.9;
}

.bank{
    display:none;
    padding:15px;
    background:#f9f9f9;
    font-size:14px;
}
</style>

<script>
function toggleBank(id){
    var x = document.getElementById(id);
    if(x.style.display === "none"){
        x.style.display = "block";
    } else {
        x.style.display = "none";
    }
}
</script>

</head>
<body>

<header>
Tippgorilla
</header>

<h1>Csomagjaink</h1>

<div class="container">

<!-- CSOMAG 1 -->
<div class="card">
<h2>Alap csomag</h2>
<div class="price">17.990 Ft</div>
<ul class="features">
<li>Napi tippek</li>
<li>2-4x szorzók</li>
<li>Statisztika</li>
<li>Messenger értesítés</li>
</ul>
<button onclick="toggleBank('bank1')">Megrendelem</button>
<div class="bank" id="bank1">
<b>Banki utalás adatok:</b><br><br>
Név: Csórvás Gyula<br>
Számlaszám: 1177345602605065<br>
Közlemény: Alap csomag + Email címed<br>
Bizonylat küldése: davidmestertipp@gmail.com
</div>
</div>

<!-- CSOMAG 2 -->
<div class="card">
<h2>Prémium csomag</h2>
<div class="price">23.990 Ft</div>
<ul class="features">
<li>Magasabb odds</li>
<li>Napi több tipp</li>
<li>ROI kimutatás</li>
<li>VIP csoport</li>
</ul>
<button onclick="toggleBank('bank2')">Megrendelem</button>
<div class="bank" id="bank2">
<b>Banki utalás adatok:</b><br><br>
Név: Csórvás Gyula<br>
Számlaszám: 1177345602605065<br>
Közlemény: Prémium csomag + Email címed<br>
Bizonylat küldése: davidmestertipp@gmail.com
</div>
</div>

<!-- CSOMAG 3 -->
<div class="card">
<h2>VIP csomag</h2>
<div class="price">23.990 Ft</div>
<ul class="features">
<li>Nagytétes tippek</li>
<li>Exkluzív szorzók</li>
<li>Statisztikai elemzés</li>
<li>Kiemelt támogatás</li>
</ul>
<button onclick="toggleBank('bank3')">Megrendelem</button>
<div class="bank" id="bank3">
<b>Banki utalás adatok:</b><br><br>
Név: Csórvás Gyula<br>
Számlaszám: 1177345602605065<br>
Közlemény: VIP csomag + Email címed<br>
Bizonylat küldése: davidmestertipp@gmail.com
</div>
</div>

<!-- CSOMAG 4 -->
<div class="card">
<h2>Ultimate csomag</h2>
<div class="price">29.990 Ft</div>
<ul class="features">
<li>Minden prémium tartalom</li>
<li>Napi több nagytétes tipp</li>
<li>Teljes ROI riport</li>
<li>Elsőbbségi ügyfélszolgálat</li>
</ul>
<button onclick="toggleBank('bank4')">Megrendelem</button>
<div class="bank" id="bank4">
<b>Banki utalás adatok:</b><br><br>
Név: Csórvás Gyula<br>
Számlaszám: 1177345602605065<br>
Közlemény: Ultimate csomag + Email címed<br>
Bizonylat küldése: davidmestertipp@gmail.com
</div>
</div>

</div>

</body>
</html>
