<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#10243a">
<title>ALERTA SEGURO</title>
<style>
body{font-family:Arial;background:#eef2f6;margin:0;color:#183047}
header{background:#10243a;color:white;padding:22px;text-align:center}
main{padding:16px;max-width:600px;margin:auto}
.card{background:white;padding:18px;border-radius:14px;margin:14px 0}
button{width:100%;padding:15px;margin:6px 0;border:0;
border-radius:9px;background:#1769aa;color:white;font-size:16px}
.stop{background:#a52b2b}
.data{font-size:14px;line-height:2;overflow-wrap:anywhere}
#map{height:280px;border-radius:10px}
</style>
<link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css">
</head>
<body>
<header>
<h1>🛡️ ALERTA SEGURO</h1>
<p>Proteção e localização inteligente</p>
<strong>Versão 0.2</strong>
</header>
<main>
<div class="card">
<h3 id="status">GPS aguardando autorização</h3>
<button onclick="iniciar()">INICIAR GPS</button>
<button class="stop" onclick="parar()">PARAR GPS</button>
<div class="data">
Latitude: <b id="lat">--</b><br>
Longitude: <b id="lon">--</b><br>
Precisão: <b id="prec">--</b><br>
Atualização: <b id="hora">--</b>
</div>
</div>
<div class="card">
<h3>Minha localização</h3>
<div id="map"></div>
</div>
<div class="card">
<h3>Modo de aviso</h3>
<select id="modo" style="width:100%;padding:12px">
<option value="sonoro">Sonoro</option>
<option value="silencioso">Silencioso</option>
</select>
<button onclick="testar()">TESTAR AVISO</button>
<p id="aviso">Sistema de demonstração.</p>
</div>
<div class="card">
<h3>Histórico</h3>
<div id="historico">Aguardando GPS...</div>
</div>
</main>
<script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
<script>
const map=L.map('map').setView([-23.5505,-46.6333],12);
L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png',{
attribution:'© OpenStreetMap'
}).addTo(map);
let marcador=null, circulo=null, timer=null, ativo=false;

function atualizar(p){
 const c=p.coords;
 lat.textContent=c.latitude.toFixed(6);
 lon.textContent=c.longitude.toFixed(6);
 prec.textContent='± '+Math.round(c.accuracy)+' metros';
 hora.textContent=new Date(p.timestamp).toLocaleTimeString('pt-BR');
 const pos=[c.latitude,c.longitude];
 if(!marcador){
  marcador=L.marker(pos).addTo(map);
  circulo=L.circle(pos,{radius:c.accuracy}).addTo(map);
  map.setView(pos,16);
 }else{
  marcador.setLatLng(pos);
  circulo.setLatLng(pos);
  circulo.setRadius(c.accuracy);
 }
 status.textContent='GPS ATIVO';
 historico.innerHTML='Última leitura: '+hora.textContent;
}

function solicitar(){
 if(!ativo)return;
 navigator.geolocation.getCurrentPosition(
  atualizar,
  e=>{status.textContent='Erro GPS: '+e.message},
  {enableHighAccuracy:true,maximumAge:0,timeout:20000}
 );
}

function iniciar(){
 if(!navigator.geolocation){
  status.textContent='GPS não disponível';return;
 }
 if(!window.isSecureContext){
  status.textContent='É necessário acessar por HTTPS';return;
 }
 ativo=true;
 status.textContent='Solicitando localização...';
 solicitar();
 timer=setInterval(solicitar,5000);
}

function parar(){
 ativo=false;
 if(timer)clearInterval(timer);
 timer=null;
 status.textContent='GPS parado';
}

function testar(){
 const modo=document.getElementById('modo').value;
 if(modo==='sonoro'){
  const audio=new AudioContext();
  const som=audio.createOscillator();
  som.connect(audio.destination);
  som.frequency.value=880;
  som.start();
  som.stop(audio.currentTime+0.4);
  som.onended=()=>audio.close();
  aviso.textContent='Aviso sonoro testado.';
 }else{
  if(navigator.vibrate)navigator.vibrate(200);
  aviso.textContent='Aviso silencioso testado.';
 }
}
</script>
</body>
</html>
