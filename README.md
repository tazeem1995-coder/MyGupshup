
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MyGupShup by Tazeem 🔥</title>
<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:'Segoe UI',system-ui,sans-serif}
body{background:#0f0529;color:white;display:flex;justify-content:center;min-height:100vh}
.box{width:100%;max-width:500px;min-height:100vh;display:flex;flex-direction:column;background:linear-gradient(180deg,#1a0b3d,#0f0529,#1e0a4a)}
.top{background:linear-gradient(90deg,#ff00cc,#7c3aed,#00e5ff);padding:14px;text-align:center}
.top b{font-size:19px;text-shadow:0 2px 10px rgba(0,0,0,.4)}
.top small{display:block;font-size:12px;opacity:.9;margin-top:2px}
.welcome{margin:18px 16px 0;background:rgba(255,255,255,.12);border:1px solid rgba(255,255,255,.25);backdrop-filter:blur(10px);padding:16px;border-radius:20px;text-align:center}
.welcome h1{font-size:22px;line-height:1.3}
.welcome h1 span{background:linear-gradient(90deg,#ffeb3b,#ff00cc,#00e5ff);-webkit-background-clip:text;-webkit-text-fill-color:transparent}
.welcome p{font-size:13px;color:#e9d5ff;margin-top:6px;line-height:1.5}
.badge{display:inline-block;background:#ffeb3b;color:#000;font-size:11px;font-weight:800;padding:4px 10px;border-radius:20px;margin-top:8px}
#join{padding:18px;display:flex;flex-direction:column;gap:12px}
input{padding:15px;border-radius:16px;border:2px solid rgba(255,255,255,.2);outline:none;font-size:16px;background:rgba(255,255,255,.12);color:white}
input::placeholder{color:#c4b5fd}
.joinBtn{padding:15px;border:none;border-radius:16px;background:linear-gradient(90deg,#ff00cc,#7c3aed);color:white;font-weight:800;font-size:17px;cursor:pointer;box-shadow:0 8px 25px rgba(255,0,204,.4)}
.joinBtn:active{transform:scale(.97)}
#chat{display:none;flex-direction:column;flex:1}
#msgs{flex:1;overflow-y:auto;padding:14px;display:flex;flex-direction:column;gap:10px}
.msg{background:rgba(255,255,255,.14);padding:11px 13px;border-radius:18px 18px 18px 4px;max-width:85%;word-break:break-word;border:1px solid rgba(255,255,255,.1)}
.msg b{color:#ffeb3b;font-size:13px;display:block;margin-bottom:2px}
.me{background:linear-gradient(135deg,#7c3aed,#ff00cc);align-self:flex-end;border-radius:18px 18px 4px 18px;border:none}
.me b{color:#fff}
.sys{align-self:center;background:#ffeb3b;color:#000;font-size:12px;font-weight:700;padding:6px 12px;border-radius:20px}
.bottom{display:flex;gap:8px;padding:12px;background:rgba(0,0,0,.4);backdrop-filter:blur(10px)}
.bottom input{flex:1}
.sendBtn{width:55px;border-radius:50%;background:linear-gradient(135deg,#00e5ff,#7c3aed);border:none;font-size:20px;cursor:pointer}
.emojiRow{display:flex;gap:8px;justify-content:center;padding:8px}
.emojiRow span{font-size:22px;cursor:pointer;background:rgba(255,255,255,.12);padding:6px 10px;border-radius:12px}
.emojiRow span:active{transform:scale(1.2)}
.report{margin:12px 16px 16px;text-align:center}
.report a{color:#fda4af;font-size:12px;text-decoration:underline}
.footer{text-align:center;font-size:11px;color:#a78bfa;padding:0 0 14px}
</style>
</head>
<body>
<div class="box">
<div class="top">
<b>🔥 MyGupShup ✨</b>
<small>by Mohd Tazeem • Sab Apne Hai Yahan 💜</small>
</div>

<div id="join">
<div class="welcome">
<div style="font-size:40px">🙏✨</div>
<h1><span>Tazeem Apka Swagat<br>Karta Hai! 🎉</span></h1>
<p>Welcome to MyGupShup 💬<br>Yahan sab dost hai, sab apne hai.<br>Naam daalo, group me ghus jao aur masti shuru karo! 🚀</p>
<span class="badge">● 100% FREE • NO LOGIN • JUST MAZA 😎</span>
</div>
<input id="nameInput" placeholder="✍️ Apna Naam Likho... Jaise: Tazeem">
<button class="joinBtn" onclick="joinChat()">Chat Me Ghuso → 🚀</button>
<div style="text-align:center;font-size:28px;letter-spacing:6px">🔥💜😂😎🎉✨</div>
<div class="report"><a href="#" onclick="reportIssue()">⚠️ Kuch Issue Ho To Yahan Report Karo</a></div>
</div>

<div id="chat">
<div id="msgs"></div>
<div class="emojiRow">
<span onclick="addEmoji('😂')">😂</span><span onclick="addEmoji('🔥')">🔥</span><span onclick="addEmoji('❤️')">❤️</span><span onclick="addEmoji('😎')">😎</span><span onclick="addEmoji('🙏')">🙏</span><span onclick="addEmoji('🎉')">🎉</span><span onclick="addEmoji('👍')">👍</span>
</div>
<div class="bottom">
<input id="msgInput" placeholder="💬 Message likho...">
<button class="sendBtn" onclick="sendMsg()">🚀</button>
</div>
<div class="footer">Made with ❤️ by Tazeem • MyGupShup © 2026</div>
</div>
</div>

<script type="module">
import { initializeApp } from "https://www.gstatic.com/firebasejs/10.7.1/firebase-app.js";
import { getDatabase, ref, push, onChildAdded } from "https://www.gstatic.com/firebasejs/10.7.1/firebase-database.js";

const firebaseConfig = {
  apiKey: "AIzaSyDoJW-ET42K6aBBGgreJxuHbuSRJSNJFco",
  authDomain: "mygupshup-1685d.firebaseapp.com",
  databaseURL: "https://mygupshup-1685d-default-rtdb.europe-west1.firebasedatabase.app",
  projectId: "mygupshup-1685d",
  storageBucket: "mygupshup-1685d.firebasestorage.app",
  messagingSenderId: "240966563027",
  appId: "1:240966563027:web:4aa8382d6048d24249d026",
  measurementId: "G-Z0MKMSJ0G3"
};

const app = initializeApp(firebaseConfig);
const db = getDatabase(app);
const msgRef = ref(db, "group-chat");

let myName = "";
window.joinChat = function(){
  myName = document.getElementById("nameInput").value.trim();
  if(!myName){ alert("Are naam to daalo yaar 😅"); return; }
  document.getElementById("join").style.display="none";
  document.getElementById("chat").style.display="flex";
  push(msgRef, { name: "System", text: "🎉 " + myName + " ne group join kiya! Swagat hai! 🙏", time: Date.now() });
}
window.sendMsg = function(){
  let inp = document.getElementById("msgInput");
  let text = inp.value.trim();
  if(!text) return;
  push(msgRef, { name: myName, text: text, time: Date.now() });
  inp.value = "";
}
window.addEmoji = function(e){
  let inp = document.getElementById("msgInput");
  inp.value += e; inp.focus();
}
window.reportIssue = function(){
  let issue = prompt("Kya issue hai bhai? Yahan likho, Tazeem dekh lega 👇");
  if(issue){ push(msgRef, { name: "⚠️ REPORT", text: "Issue by " + (myName || "Guest") + ": " + issue, time: Date.now() }); alert("Report mil gaya! Tazeem jald fix karega 🙏"); }
}
onChildAdded(msgRef, (snap)=>{
  let m = snap.val();
  let div = document.createElement("div");
  if(m.name==="System" || m.name==="⚠️ REPORT"){ div.className="msg sys"; div.innerHTML = m.text; }
  else{
    div.className = "msg" + (m.name === myName ? " me" : "");
    div.innerHTML = `<b>${m.name}</b>${m.text}`;
  }
  document.getElementById("msgs").appendChild(div);
  document.getElementById("msgs").scrollTop = 999999;
});
</script>
</body>
</html>
