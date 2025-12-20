<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Thank You Allen Simulator</title>

<style>
:root {
  --bg:#111;
  --panel:#1f1f1f;
  --text:#fff;
  --accent:gold;
}

body {
  margin:0;
  font-family:Arial, sans-serif;
  background:var(--bg);
  color:var(--text);
  text-align:center;
}

h1 { font-size:3em; }

button {
  background:var(--accent);
  border:none;
  border-radius:10px;
  padding:10px 15px;
  margin:5px;
  cursor:pointer;
}

button:hover { filter:brightness(1.1); }

.panel {
  background:var(--panel);
  padding:15px;
  border-radius:15px;
  margin:15px auto;
  max-width:700px;
}

.flash { animation: pop .15s ease; }
@keyframes pop {
  50% { transform:scale(1.1); }
}

.event {
  color:#00ffaa;
  font-weight:bold;
}

.theme-dark { --bg:#111; --panel:#1f1f1f; --accent:gold; }
.theme-light { --bg:#eee; --panel:#ddd; --text:#000; --accent:#ff9800; }
.theme-blue { --bg:#001f3f; --panel:#003366; --accent:#00ccff; }

footer { opacity:.6; margin:30px; }
</style>
</head>

<body class="theme-dark">

<h1>🙏 Thank You Allen Simulator</h1>

<div id="counter">Thank Yous: 0</div>
<div id="ps">Per Second: 0</div>

<button onclick="clickThank()">Say Thank You</button>

<div class="panel">
<h2>🏗 Buildings</h2>
<div id="buildings"></div>
</div>

<div class="panel">
<h2>🎨 Themes</h2>
<button onclick="setTheme('theme-dark')">Dark</button>
<button onclick="setTheme('theme-light')">Light</button>
<button onclick="setTheme('theme-blue')">Blue</button>
</div>

<div class="panel">
<h2>⭐ Achievements</h2>
<div id="achievements"></div>
</div>

<div class="panel">
<h2>🎲 Random Events</h2>
<div id="event"></div>
</div>

<div class="panel">
<h2>🔁 Prestige</h2>
Prestige Multiplier: <span id="prestige">1</span>x<br>
<button onclick="prestige()">Rebirth</button>
</div>

<div class="panel">
<h2>🏆 Leaderboard</h2>
<p>(Local demo – global ready)</p>
<div id="leaderboard"></div>
</div>

<footer>
Autosaves • Offline Progress • GitHub Pages Ready 🌍
</footer>

<audio id="clickSound">
<source src="https://cdn.pixabay.com/audio/2022/03/15/audio_4b10d7b9d2.mp3">
</audio>

<script>
/* ---------- GAME DATA ---------- */
const buildingData = [];
for(let i=1;i<=20;i++){
  buildingData.push({
    name:`Thank Generator ${i}`,
    base:Math.pow(10,i),
    rate:Math.pow(2,i)
  });
}

let game = {
  thanks:0,
  total:0,
  prestige:1,
  buildings:Array(20).fill(0),
  achievements:[],
  theme:"theme-dark",
  last:Date.now()
};

/* ---------- SAVE / LOAD ---------- */
function save(){
  localStorage.setItem("allenGame",JSON.stringify(game));
}
function load(){
  let s = localStorage.getItem("allenGame");
  if(s) game = JSON.parse(s);
}
load();

/* ---------- CORE ---------- */
function clickThank(){
  game.thanks += game.prestige;
  game.total++;
  document.getElementById("clickSound").play();
  flash();
  update();
}

function buy(i){
  let cost = Math.floor(buildingData[i].base*Math.pow(1.15,game.buildings[i]));
  if(game.thanks>=cost){
    game.thanks-=cost;
    game.buildings[i]++;
    update();
  }
}

function perSecond(){
  return game.buildings.reduce((s,b,i)=>s+b*buildingData[i].rate,0)*game.prestige;
}

function prestige(){
  if(game.total>=100000){
    game.prestige+=Math.floor(game.total/100000);
    game.thanks=0;
    game.total=0;
    game.buildings.fill(0);
    update();
  }
}

/* ---------- ACHIEVEMENTS ---------- */
const achList=[100,1000,10000,100000,1000000];
function achievements(){
  let out="";
  achList.forEach(a=>{
    if(game.total>=a && !game.achievements.includes(a)){
      game.achievements.push(a);
    }
  });
  game.achievements.forEach(a=>{
    out+=`🏆 ${a} Thanks<br>`;
  });
  document.getElementById("achievements").innerHTML=out;
}

/* ---------- RANDOM EVENTS ---------- */
function randomEvent(){
  if(Math.random()<0.1){
    game.thanks+=perSecond()*10;
    document.getElementById("event").innerHTML=
      "<div class='event'>✨ Thank Rush! +10s production!</div>";
    setTimeout(()=>document.getElementById("event").innerHTML="",3000);
  }
}

/* ---------- UI ---------- */
function flash(){
  let c=document.getElementById("counter");
  c.classList.add("flash");
  setTimeout(()=>c.classList.remove("flash"),100);
}

function setTheme(t){
  document.body.className=t;
  game.theme=t;
  save();
}

function renderBuildings(){
  let out="";
  buildingData.forEach((b,i)=>{
    let cost=Math.floor(b.base*Math.pow(1.15,game.buildings[i]));
    out+=`<button onclick="buy(${i})">${b.name} (${cost})</button><br>`;
  });
  document.getElementById("buildings").innerHTML=out;
}

function leaderboard(){
  document.getElementById("leaderboard").innerHTML=
    `Your Best: ${game.total}`;
}

/* ---------- UPDATE LOOP ---------- */
function update(){
  document.getElementById("counter").innerText=`Thank Yous: ${Math.floor(game.thanks)}`;
  document.getElementById("ps").innerText=`Per Second: ${perSecond()}`;
  document.getElementById("prestige").innerText=game.prestige;
  achievements();
  leaderboard();
  save();
}

setInterval(()=>{
  game.thanks+=perSecond();
  game.total+=perSecond();
  randomEvent();
  update();
},1000);

renderBuildings();
setTheme(game.theme);
update();
</script>

</body>
</html>
