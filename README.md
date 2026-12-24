[server.js](https://github.com/user-attachments/files/36798028/server.js)
const express = require("express");
const http = require("http");
const { Server } = require("socket.io");
const crypto = require("crypto");

const app = express();
const server = http.createServer(app);
const io = new Server(server, { cors: { origin: "*" } });
const PORT = process.env.PORT || 3000;

app.use(express.static("public"));
app.get("/health", (_, res) => res.json({ ok: true }));

const rooms = new Map();
const makeCode = () => crypto.randomBytes(3).toString("hex").toUpperCase();

function publicPlayers(room) {
  return [...room.players.values()].map(p => ({
    id: p.id, name: p.name, peak: Math.round(p.peak), joined: p.joined
  })).sort((a,b) => b.peak - a.peak);
}
function broadcast(roomCode) {
  const room = rooms.get(roomCode);
  if (!room) return;
  io.to(roomCode).emit("scoreboard", {
    players: publicPlayers(room), running: room.running,
    endsAt: room.endsAt, round: room.round
  });
}

io.on("connection", socket => {
  socket.on("host:create", ack => {
    let code;
    do { code = makeCode(); } while (rooms.has(code));
    rooms.set(code, { host: socket.id, players: new Map(), running: false, endsAt: 0, round: 0 });
    socket.join(code);
    socket.data.hostRoom = code;
    if (typeof ack === "function") ack({ ok: true, code });
  });

  socket.on("player:join", ({ code, name }, ack) => {
    code = String(code || "").toUpperCase().replace(/[^A-Z0-9]/g, "").slice(0, 8);
    const room = rooms.get(code);
    if (!room) return typeof ack === "function" && ack({ ok:false, error:"Оюн табылган жок. QR-кодду кайра сканерлеңиз." });
    const cleanName = String(name || "Катышуучу").trim().slice(0, 22) || "Катышуучу";
    room.players.set(socket.id, { id: socket.id, name: cleanName, peak: 0, joined: Date.now() });
    socket.join(code);
    socket.data.playerRoom = code;
    if (typeof ack === "function") ack({ ok:true, name:cleanName });
    broadcast(code);
    socket.emit("game:state", { running:room.running, endsAt:room.endsAt, round:room.round });
  });

  socket.on("host:start", ({ code, duration }, ack) => {
    const room = rooms.get(code);
    if (!room || room.host !== socket.id) return;
    const seconds = Math.max(5, Math.min(20, Number(duration) || 8));
    room.running = true; room.round += 1; room.endsAt = Date.now() + seconds * 1000;
    for (const p of room.players.values()) p.peak = 0;
    io.to(code).emit("game:start", { endsAt:room.endsAt, round:room.round });
    broadcast(code);
    setTimeout(() => {
      const current = rooms.get(code);
      if (!current || current.round !== room.round) return;
      current.running = false;
      io.to(code).emit("game:finish", { players:publicPlayers(current) });
      broadcast(code);
    }, seconds * 1000 + 100);
    if (typeof ack === "function") ack({ok:true});
  });

  socket.on("player:level", ({ level }) => {
    const code = socket.data.playerRoom;
    const room = rooms.get(code);
    if (!room || !room.running) return;
    const player = room.players.get(socket.id);
    if (!player) return;
    const safe = Math.max(0, Math.min(100, Number(level) || 0));
    if (safe > player.peak) {
      player.peak = safe;
      broadcast(code);
    }
  });

  socket.on("disconnect", () => {
    const code = socket.data.playerRoom;
    const room = rooms.get(code);
    if (room) { room.players.delete(socket.id); broadcast(code); }
    const hostCode = socket.data.hostRoom;
    if (hostCode && rooms.has(hostCode)) {
      io.to(hostCode).emit("host:closed");
      rooms.delete(hostCode);
    }
  });
});[package.json](https://github.com/user-attachments/files/36798039/package.json)

server.listen(PORT, () => console.log(`Kto Gromche server listening on ${PORT}`));
{
  "name": "kto-gromche-online",
  "version": "1.0.0",
  "private": true,
  "description": "QR-based live audience shout meter game",
  "main": "server.js",
  "scripts": {
    "start": "node server.js"
  },
  "engines": {
    "node": ">=18"
  },
  "dependencies": {
    "express": "^4.21.2",
    "socket.io": "^4.8.1"[index.html](https://github.com/user-attachments/files/36798042/index.html)

  }<!doctype html>
<html lang="ky">
<head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>КИМ КАТУУ? — Live</title>
<style>
:root{color-scheme:dark;--bg:#080d18;--panel:#121d30;--mint:#40f0b0;--gold:#ffd166;--muted:#a9b7cf}
*{box-sizing:border-box}body{margin:0;background:radial-gradient(ellipse at top,#1d3558,#080d18 68%);color:#fff;font-family:Arial,sans-serif;min-height:100vh}
main{max-width:1100px;margin:auto;padding:22px}header{text-align:center;padding:12px 0 20px}.eyebrow{color:var(--mint);letter-spacing:4px;font-weight:800}h1{font-size:clamp(38px,7vw,76px);margin:8px 0;text-shadow:0 0 30px #40f0b055}.sub{color:var(--muted)}
.panel{background:#121d30ed;border:1px solid #ffffff1c;border-radius:24px;padding:clamp(16px,3vw,30px);margin:16px 0;box-shadow:0 18px 55px #0006}
button,input{font:inherit;border:0;border-radius:13px;padding:14px 17px}button{background:var(--mint);color:#07130f;font-weight:900;cursor:pointer}button.alt{background:#dbe6f6;color:#101a2b}button.gold{background:var(--gold)}button:disabled{opacity:.4;cursor:not-allowed}input{background:#f2f5fa;color:#101827;width:100%;margin:8px 0}
.hidden{display:none!important}.center{text-align:center}.row{display:flex;gap:12px;align-items:center;justify-content:center;flex-wrap:wrap}.code{font-size:clamp(32px,6vw,58px);letter-spacing:8px;color:var(--gold);font-weight:900}
#qr{background:#fff;padding:12px;border-radius:16px;display:inline-block;min-height:160px;min-width:160px}#qr img{display:block}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:14px}.player{background:#0b1423;border:1px solid #ffffff20;border-radius:18px;padding:18px}.player.top{border-color:var(--gold);box-shadow:0 0 25px #ffd16625}.name{font-size:20px;font-weight:800}.score{font-size:48px;font-weight:900;color:var(--gold)}.bar{height:15px;background:#29364c;border-radius:20px;overflow:hidden;margin:12px 0}.fill{height:100%;width:0;background:linear-gradient(90deg,#40f0b0,#ffd166,#ff5e70);transition:width .08s}
#message{color:var(--muted);font-size:20px;min-height:28px;margin:15px 0}.winner{font-size:clamp(28px,5vw,48px);color:var(--gold);font-weight:1000;margin:16px 0}
.timer{font-size:56px;font-weight:900;color:var(--mint)}.hint{color:var(--muted);font-size:13px;line-height:1.5}.meterBig{font-size:clamp(52px,12vw,100px);font-weight:1000;color:var(--mint)}
@media(max-width:600px){main{padding:12px}.panel{border-radius:18px}}
</style>
</head>
<body><main>
<header><div class="eyebrow">LIVE PARTY GAME</div><h1>КИМ КАТУУ?</h1><div class="sub">QR менен кошул • Кыйкыр • Жеңүүчү бол!</div></header>

<section id="landing" class="panel center">
 <h2>Оюнду баштоо</h2><p class="sub">Бул баракты тойдогу негизги компьютерден ачыңыз.</p>
 <button id="create">🎮 ЖАҢЫ ОЮН ТҮЗҮҮ</button>
 <p class="hint">Оюнду түзгөндөн кийин QR-код жана бөлмө номери чыгат.</p>
</section>

<section id="host" class="hidden">
 <div class="panel center">
  <div class="sub">ТЕЛЕФОН МЕНЕН QR-КОДДУ СКАНЕРЛЕҢИЗ</div>
  <div class="row" style="margin:16px 0">
   <div id="qr"></div>
   <div><div class="sub">ОЮН КОДУ</div><div id="roomcode" class="code">------</div><div id="joinurl" class="hint"></div></div>
  </div>
  <div id="count" class="sub">Катышуучулар: 0</div>
  <div class="row" style="margin-top:18px"><button class="gold" id="start">🚀 БАШТОО — 8 СЕКУНД</button><button class="alt" id="fullscreen">⛶ Толук экран</button></div>
  <div id="hostmsg">Катышуучулар кошулушун күтүңүз.</div>
 </div>
 <div class="panel">
  <div class="row"><div class="timer" id="timer">—</div><div class="sub">секунд</div></div>
  <div id="winner" class="winner"></div>
  <h2>🏆 ЖАНДУУ ТАБЛО</h2><div id="board" class="grid"></div>
 </div>
</section>

<section id="join" class="hidden panel center">
 <h2>ОЮНГА КОШУЛУУ</h2><p class="sub">Атыңызды жазыңыз</p>
 <input id="playername" maxlength="22" placeholder="Мисалы: Нурбек">
 <button id="joinbtn">КОШУЛУУ</button><div id="joinmsg" class="hint"></div>
 <div id="playergame" class="hidden">
  <h2 id="hello"></h2><div class="meterBig" id="mydb">0</div><div class="sub">ҮН ДЕҢГЭЭЛИ</div>
  <div class="bar"><div class="fill" id="mymeter"></div></div>
  <button id="micbtn">🎤 МИКРОФОНДУ ИШТЕТҮҮ</button>
  <div id="playerstatus" class="sub">Алып баруучу оюнду баштаганда кыйкырыңыз!</div>
 </div>
</section>
<footer class="panel hint center">Микрофон иштеши үчүн сайт HTTPS аркылуу ачылышы керек. Ар бир катышуучу браузерден микрофонго уруксат берет. Үн көрсөткүчү салыштырмалуу dBFS шкаласы; профессионалдуу калибрленген dB эмес.</footer>
</main>
<script src="/socket.io/socket.io.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
<script>
const socket=io();const $=id=>document.getElementById(id);
let code="",audioCtx,analyser,micStream,raf,measuring=false,endsAt=0,joined=false;
function show(id){["landing","host","join"].forEach(x=>$(x).classList.toggle("hidden",x!==id))}
const params=new URLSearchParams(location.search), requested=params.get("room");
if(requested){code=requested.toUpperCase();show("join")}
$("create").onclick=()=>socket.emit("host:create",res=>{if(!res?.ok)return;code=res.code;show("host");$("roomcode").textContent=code;const url=location.origin+location.pathname+"?room="+code;$("joinurl").textContent=url;new QRCode($("qr"),{text:url,width:180,height:180,colorDark:"#07111f",colorLight:"#ffffff",correctLevel:QRCode.CorrectLevel.H});});
$("joinbtn").onclick=()=>{const name=$("playername").value.trim()||"Катышуучу";socket.emit("player:join",{code,name},res=>{if(!res?.ok){$("joinmsg").textContent=res?.error||"Кошулуу ишке ашкан жок";return;}joined=true;$("joinmsg").textContent="Сиз оюнга кошулдуңуз!";$("playergame").classList.remove("hidden");$("hello").textContent="Салам, "+res.name+"!";$("joinbtn").disabled=true;$("playername").disabled=true;});};
$("micbtn").onclick=async()=>{
 try{micStream=await navigator.mediaDevices.getUserMedia({audio:{echoCancellation:false,noiseSuppression:false,autoGainControl:false}});
 audioCtx=new (window.AudioContext||window.webkitAudioContext)();analyser=audioCtx.createAnalyser();analyser.fftSize=2048;audioCtx.createMediaStreamSource(micStream).connect(analyser);
 $("micbtn").textContent="✓ МИКРОФОН ДАЯР";$("micbtn").disabled=true;measure();
 }catch(e){$("playerstatus").textContent="Микрофонго уруксат бериңиз же HTTPS шилтемесин колдонуңуз.";}
};
function measure(){if(!analyser)return;const data=new Uint8Array(analyser.fftSize);analyser.getByteTimeDomainData(data);let sum=0;for(let x of data){let v=(x-128)/128;sum+=v*v;}let rms=Math.sqrt(sum/data.length);let db=20*Math.log10(Math.max(rms,0.00001));let level=Math.max(0,Math.min(100,(db+55)*2.1));$("mydb").textContent=Math.round(db);$("mymeter").style.width=level+"%";if(measuring)socket.emit("player:level",{level});raf=requestAnimationFrame(measure);}
socket.on("game:start",({endsAt:time})=>{measuring=true;endsAt=time;$("playerstatus").textContent="КЫЙКЫРЫҢЫЗ!";});
socket.on("game:finish",()=>{measuring=false;$("playerstatus").textContent="Раунд бүттү. Натыйжаны чоң экрандан көрүңүз!";});
socket.on("game:state",s=>{measuring=!!s.running;endsAt=s.endsAt||0;});
socket.on("scoreboard",data=>{
 if($("host").classList.contains("hidden"))return;
 $("count").textContent="Катышуучулар: "+data.players.length;
 $("board").innerHTML="";
 data.players.forEach((p,i)=>{const el=document.createElement("div");el.className="player"+(i===0&&p.peak>0?" top":"");const n=document.createElement("div");n.className="name";n.textContent=(i+1)+". "+p.name;const s=document.createElement("div");s.className="score";s.textContent=p.peak;const b=document.createElement("div");b.className="bar";const f=document.createElement("div");f.className="fill";f.style.width=p.peak+"%";b.append(f);el.append(n,s,b);$("board").append(el);});
});
socket.on("game:start",({endsAt:time})=>{if(!$("host").classList.contains("hidden")){$("winner").textContent="";$("hostmsg").textContent="КАТЫШУУЧУЛАР, КЫЙКЫРГЫЛА!";}});
socket.on("game:finish",({players})=>{if(!$("host").classList.contains("hidden")){$("hostmsg").textContent="Раунд аяктады!";if(players.length){const p=[...players].sort((a,b)=>b.peak-a.peak)[0];$("winner").textContent=p.peak>0?"🏆 "+p.name+" ЖЕҢҮҮЧҮ!":"Кийинки раундга даярданыңыз";}}});
$("start").onclick=()=>{socket.emit("host:start",{code,duration:8},res=>{if(res?.ok)$("hostmsg").textContent="Оюн жүрүп жатат...";});};
$("fullscreen").onclick=()=>document.documentElement.requestFullscreen?.();
setInterval(()=>{if(!$("host").classList.contains("hidden")&&endsAt>Date.now())$("timer").textContent=Math.max(0,Math.ceil((endsAt-Date.now())/1000));else if(!$("host").classList.contains("hidden"))$("timer").textContent="—";},100);
socket.on("host:closed",()=>{$("playerstatus").textContent="Оюн ээси бөлмөнү жапты.";});
</script></body></html>
}
