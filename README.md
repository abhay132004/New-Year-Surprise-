# New-Year-Surprise-
index.html
style.css
script.js
<!DOCTYPE html>
<html>
<head>
  <title>New Year Surprise</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>

<div id="screen1" class="screen active">
  <h2>A little New Year surprise for you</h2>
  <div id="heart">❤️</div>
  <p>Touch & hold the heart for 3 sec</p>
</div>

<div id="screen2" class="screen">
  <h2>Something is waiting for you</h2>
  <div id="gift">🎁</div>
</div>

<div id="screen3" class="screen">
  <h2>🎉</h2>
  <img src="photo1.jpg">
  <img src="photo2.jpg">
  <p>Tap to continue</p>
</div>

<div id="screen4" class="screen">
  <h1>Happy New Year ❤️</h1>
  <p>Always stay with me</p>
</div>

<script src="script.js"></script>
</body>
</html>
body {
  background:#000;
  color:#fff;
  text-align:center;
  font-family:sans-serif;
}

.screen { display:none; }
.active { display:block; }

#heart {
  font-size:80px;
  cursor:pointer;
}

#gift {
  font-size:70px;
  cursor:pointer;
}

img {
  width:120px;
  margin:10px;
  border-radius:10px;
}
let holdTimer;

document.getElementById("heart").addEventListener("touchstart", ()=>{
  holdTimer = setTimeout(()=>{
    show(2);
  },3000);
});

document.getElementById("heart").addEventListener("touchend", ()=>{
  clearTimeout(holdTimer);
});

document.getElementById("gift").onclick = ()=>{
  show(3);
};

document.getElementById("screen3").onclick = ()=>{
  show(4);
};

function show(n){
  document.querySelectorAll(".screen").forEach(s=>s.classList.remove("active"));
  document.getElementById("screen"+n).classList.add("active");
}
