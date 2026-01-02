<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<title>DEVAN BOOK • Online Pro</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">

<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:Poppins}
body{
background:linear-gradient(135deg,#020617,#0f172a);
color:#e5e7eb;
min-height:100vh;
display:flex;
justify-content:center;
align-items:center;
padding:20px;
}
.hidden{display:none}
.card{
width:100%;
max-width:900px;
background:rgba(2,6,23,.88);
backdrop-filter:blur(18px);
border-radius:22px;
padding:20px;
box-shadow:0 30px 80px rgba(0,0,0,.7);
animation:fade .5s ease;
}
@keyframes fade{from{opacity:0;transform:translateY(15px)}to{opacity:1}}
h1{font-size:22px;font-weight:700}
p{font-size:13px;opacity:.85}
input,textarea,button{
background:#020617;
border:1px solid #334155;
color:#e5e7eb;
padding:10px 14px;
border-radius:12px;
font-size:14px;
}
button:hover{background:#1e293b;cursor:pointer}
textarea{
width:100%;
height:55vh;
margin-top:12px;
resize:none;
line-height:1.7;
}
.topbar{
display:flex;
justify-content:space-between;
align-items:center;
flex-wrap:wrap;
gap:10px;
}
.controls{
display:flex;
gap:8px;
flex-wrap:wrap;
margin-top:10px;
}
.footer{
display:flex;
justify-content:space-between;
align-items:center;
margin-top:10px;
flex-wrap:wrap;
gap:8px;
font-size:13px;
opacity:.85;
}
.clock{font-weight:600}
.health{
position:fixed;
bottom:20px;
right:20px;
background:#020617;
border:1px solid #334155;
padding:14px;
border-radius:16px;
box-shadow:0 10px 30px rgba(0,0,0,.6);
display:none;
max-width:260px;
}
.playlist iframe{
width:100%;
height:120px;
border-radius:14px;
border:none;
margin-top:10px;
}
.status{
font-size:12px;
opacity:.7;
}
</style>
</head>

<body>

<!-- LOGIN -->
<div class="card" id="login">
<h1>🔐 DEVAN BOOK</h1>
<p style="margin:6px 0 10px">Catatan online & offline modern</p>
<input type="password" id="pin" placeholder="Masukkan PIN">
<br><br>
<button onclick="login()">Masuk</button>

<p style="margin-top:12px">
<b>PIN awal:</b> <code>1234</code><br>
<em>Silakan login lalu ganti PIN sesuai keinginan Anda.</em>
</p>

<p class="status" id="net"></p>
</div>

<!-- APP -->
<div class="card hidden" id="app">
<div class="topbar">
<h1>📘 DEVAN BOOK</h1>
<div>
<span class="clock" id="clock"></span><br>
<span class="status" id="net2"></span>
</div>
</div>

<div class="controls">
<button onclick="prev()">◀</button>
<button onclick="next()">▶</button>
<input type="number" id="jump" min="1" max="100" placeholder="Hal">
<button onclick="go()">Go</button>
<button onclick="download()">⬇ Backup</button>
<button onclick="togglePlaylist()">🎵 Playlist</button>
<button onclick="chat()">💬 Saran AI</button>
<button onclick="changePin()">🔁 Ganti PIN</button>
</div>

<textarea id="text" placeholder="Tulis catatan Anda di sini..."></textarea>

<div class="playlist hidden" id="playlist">
<iframe src="https://www.youtube.com/embed/videoseries?list=PLFgquLnL59alCl_2TQvOiD5Vgm1hCaGSI"></iframe>
</div>

<div class="footer">
<div>Hal <b id="page">1</b> / 100</div>
<div>Autosave aktif • Aman</div>
</div>
</div>

<div class="health" id="health">
⚠️ <b>Perhatian Kesehatan</b><br>
Anda sudah lama menggunakan perangkat.<br>
Silakan istirahat sejenak 🙏
</div>

<script>
let PIN=localStorage.getItem("devan_pin")||"1234";
let page=1,total=100,start=Date.now();
let data=JSON.parse(localStorage.getItem("devan_book"))||Array(total).fill("");

function login(){
if(pin.value===PIN){
loginEl.classList.add("hidden");
app.classList.remove("hidden");
load();
}else alert("PIN salah. Silakan cek kembali.");
}

function changePin(){
let p=prompt("Masukkan PIN baru:");
if(p){
PIN=p;
localStorage.setItem("devan_pin",p);
alert("PIN berhasil diganti");
}
}

function load(){
text.value=data[page-1];
pageEl.innerText=page;
}

text.oninput=()=>{
data[page-1]=text.value;
localStorage.setItem("devan_book",JSON.stringify(data));
}

function prev(){if(page>1){page--;load()}}
function next(){if(page<total){page++;load()}}
function go(){let n=jump.value;if(n>=1&&n<=total){page=n;load()}}

function download(){
let c=data.map((t,i)=>`HALAMAN ${i+1}\n${t}`).join("\n\n");
let a=document.createElement("a");
a.href=URL.createObjectURL(new Blob([c]));
a.download="DevanBook_Backup.txt";
a.click();
}

function togglePlaylist(){playlist.classList.toggle("hidden")}

function chat(){
window.open("https://wa.me/6287790108523?text=Halo%20saya%20membutuhkan%20saran%20dari%20Devan%20Book%20AI");
}

setInterval(()=>{
clock.innerText=new Date().toLocaleTimeString();
let online=navigator.onLine?"🟢 Online":"🔴 Offline";
net.innerText=online;
net2.innerText=online;
if(Date.now()-start>30*60000){health.style.display="block"}
},1000);

const loginEl=login;
const app=document.getElementById("app");
const text=document.getElementById("text");
const pageEl=document.getElementById("page");
const jump=document.getElementById("jump");
const playlist=document.getElementById("playlist");
const health=document.getElementById("health");
const pin=document.getElementById("pin");
const net=document.getElementById("net");
const net2=document.getElementById("net2");
const clock=document.getElementById("clock");
</script>

</body>
</html>
