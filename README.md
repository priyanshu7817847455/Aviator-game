<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>AVIATOR CHALLENGE GAME - Live</title>
<style>
  body{
      margin:0;
      background:#0b1020;
      font-family:Arial, sans-serif;
      color:white;
  }
  header{
      background:#111827;
      padding:15px;
      text-align:center;
      font-size:22px;
      font-weight:bold;
  }
  .container{
      display:flex;
      height:100vh;
      overflow:hidden;
  }
  .left{
      flex:3;
      padding:20px;
      text-align:center;
      display:flex;
      flex-direction: column;
      align-items: center;
      justify-content: flex-start;
  }
  .right{
      flex:1;
      background:#111827;
      padding:15px;
      overflow-y:auto;
      height:100vh;
  }
  canvas{
      background:linear-gradient(to top,#1e293b,#0f172a);
      border-radius:10px;
      margin-bottom: 10px;
      max-width: 100%;
  }
  #multiplier{
      font-size:55px;
      margin:15px;
      color:#22c55e;
      text-shadow:0 0 15px #22c55e;
      min-height: 70px;
  }
  .controls input{
      padding:8px;
      width:120px;
      font-size:16px;
      border-radius:6px;
      border:none;
      margin-bottom:10px;
  }
  button{
      padding:10px 20px;
      margin:5px;
      border:none;
      border-radius:6px;
      cursor:pointer;
      transition:0.2s;
      font-size:16px;
  }
  button:hover{
      transform:scale(1.05);
  }
  .start-btn{background:#2563eb;color:white;}
  .cash-btn{background:#16a34a;color:white;}
  .history-box{
      margin-bottom:20px;
  }
  .history-item{
      padding:6px;
      margin:3px 0;
      border-radius:4px;
      font-size:14px;
      word-break:break-word;
  }
  .win{background:#14532d;}
  .loss{background:#7f1d1d;}
  .crash-red{color:#ef4444;}
  .crash-green{color:#22c55e;}
  .balance{
      margin:10px 0;
      font-size:18px;
  }
  #result {
    min-height:30px;
    font-size:20px;
    margin-top:5px;
    font-weight:bold;
  }
  .note{
    position:fixed;
    bottom:0;
    width:100%;
    background:#111827;
    text-align:center;
    padding:10px;
    font-size:14px;
    color:#facc15;
    border-top:1px solid #334155;
  }
</style>
</head>
<body>

<header>✈️  AVIATOR CHALLENGE GAME - Live</header>

<div class="container">
  <div class="left">
    <div class="balance">
      Balance: ₹<span id="balance">1000</span>
    </div>

    <canvas id="gameCanvas" width="700" height="350"></canvas>

    <div id="multiplier">1.00x</div>

    <div class="controls">
      <input type="number" id="betAmount" placeholder="Bet Amount" min="1" step="any">
      <br>
      <button class="start-btn" onclick="startGame()">Start</button>
      <button class="cash-btn" onclick="cashOut()">Cash Out</button>
      <button class="start-btn" onclick="resetGame()">Reset Balance</button>
    </div>

    <div id="result"></div>
  </div>

  <div class="right">
    <div class="history-box">
      <h3>🔥 Crash History</h3>
      <div id="crashHistory"></div>
    </div>
    <div class="history-box">
      <h3>💰 Bet History</h3>
      <div id="betHistory"></div>
    </div>
  </div>
</div>

<div class="note">
  💰 Special Challenge: Increase your balance to ₹1,00,000, take a screenshot, and email it to priyanshurawt001@gmail.com
. Upon verification, you will receive ₹100 as a reward
</div>

<!-- New Audio -->
<audio id="bgMusic" loop>
  <source src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3" type="audio/mpeg">
</audio>

<audio id="crashSound">
  <source src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-2.mp3" type="audio/mpeg">
</audio>

<audio id="winSound">
  <source src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-3.mp3" type="audio/mpeg">
</audio>

<script>
const canvas = document.getElementById("gameCanvas");
const ctx = canvas.getContext("2d");
const bgMusic = document.getElementById("bgMusic");
const crashSound = document.getElementById("crashSound");
const winSound = document.getElementById("winSound");

let balance = 1000;
let multiplier = 1;
let crashPoint;
let gameRunning = false;
let betAmount = 0;
let lakhNotified = false;

let x = 0;
let points = [];

function drawGraph() {
    // Draw smooth gradient trail
    ctx.fillStyle = "rgba(30,41,59,0.1)";
    ctx.fillRect(0,0,canvas.width,canvas.height);

    ctx.beginPath();
    if(points.length>0){
      ctx.moveTo(points[0].x, points[0].y);
      for(let p of points) ctx.lineTo(p.x,p.y);
    }
    ctx.strokeStyle = "#22c55e";
    ctx.lineWidth = 3;
    ctx.stroke();

    if(points.length>0){
      let last = points[points.length-1];
      ctx.font="25px Arial";
      ctx.fillText("✈️",last.x,last.y-15);
    }
}

function updateBalance(){
    document.getElementById("balance").innerText = balance.toFixed(2);
    if(balance>=100000 && !lakhNotified){
        lakhNotified = true;
        alert("🎉 CONGRATULATIONS!\nYou reached ₹1,00,000!\n📸 Screenshot & send to priyanshurawt001@gmail.com to claim ₹100!");
    }
}

function startGame(){
    if(gameRunning) return;
    if(balance<=0){ alert("⚠️ Your balance is ₹0! Game over."); return; }
    betAmount=parseFloat(document.getElementById("betAmount").value);
    if(!betAmount || betAmount<=0 || betAmount>balance){ alert("Invalid Bet Amount"); return; }

    balance -= betAmount;
    updateBalance();
    multiplier = 1;
    crashPoint = (Math.random()*6+1).toFixed(2);
    x = 0; points=[]; gameRunning=true;
    document.getElementById("result").innerText = "";
    bgMusic.currentTime=0; bgMusic.play();
    animate();
}

function animate(){
    if(!gameRunning) return;
    multiplier += 0.02;
    x += 3;

    // Plane position with slight curve for visual smoothness
    let y = canvas.height - (multiplier*35) - 20*Math.sin(x/30);
    points.push({x:x, y:y});

    document.getElementById("multiplier").innerText = multiplier.toFixed(2)+"x";
    drawGraph();

    if(multiplier >= crashPoint) { endGame(false); return; }
    requestAnimationFrame(animate);
}

function cashOut(){
    if(!gameRunning) return;
    let win = betAmount * multiplier;
    balance += win;
    updateBalance();
    winSound.play();
    endGame(true, win);
}

function endGame(cashedOut, win=0){
    gameRunning=false;
    bgMusic.pause();
    const betHistoryDiv = document.getElementById("betHistory");
    const crashHistoryDiv = document.getElementById("crashHistory");

    let resultText="";
    if(cashedOut){
        resultText = "🎉 WON ₹"+win.toFixed(2);
        let item = document.createElement("div");
        item.className="history-item win";
        item.innerText = "Win at "+multiplier.toFixed(2)+"x | +₹"+win.toFixed(2);
        betHistoryDiv.prepend(item);
    } else {
        crashSound.play();
        resultText = "💥 Lost ₹"+betAmount;
        let item = document.createElement("div");
        item.className="history-item loss";
        item.innerText = "Lost at "+crashPoint+"x | -₹"+betAmount;
        betHistoryDiv.prepend(item);
    }

    let crashItem = document.createElement("span");
    crashItem.innerText = crashPoint+"x ";
    crashItem.className = crashPoint<2?"crash-red":"crash-green";
    crashHistoryDiv.prepend(crashItem);

    document.getElementById("result").innerText = resultText;
    if(balance<=0) alert("⚠️ Your balance is ₹0! Game over.");
}

function resetGame(){
    if(gameRunning){ alert("Finish the current game before resetting balance."); return; }
    balance = 1000; lakhNotified=false; updateBalance();
    document.getElementById("betHistory").innerHTML="";
    document.getElementById("crashHistory").innerHTML="";
    document.getElementById("result").innerText="";
    document.getElementById("multiplier").innerText="1.00x";
    points=[]; x=0; ctx.clearRect(0,0,canvas.width,canvas.height);
}
</script>

</body>
</html>
