# Genkun-game
<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>げんくんのわくわくことばキャッチ！</title>
  <style>
    body {
      margin: 0;
      font-family: "Hiragino Kaku Gothic ProN", sans-serif;
      background: linear-gradient(180deg, #a8f0ff 0%, #ffffff 60%, #fff4c4 100%);
      text-align: center;
      overflow-x: hidden;
    }

    h1 {
      margin: 10px;
      color: #00a0c6;
      text-shadow: 2px 2px 0 #ffffff;
    }

    #infoBar {
      font-size: 18px;
      margin-bottom: 10px;
    }

    #game {
      position: relative;
      width: 100%;
      max-width: 520px;
      height: 620px;
      margin: auto;
      background: radial-gradient(circle at 50% 20%, #ffffff, #d2f4ff);
      border: 4px solid #00c4ff;
      overflow: hidden;
      border-radius: 20px;
      box-shadow: 0 10px 25px rgba(0,0,0,0.15);
    }

    #genkun {
      position: absolute;
      bottom: 15px;
      left: 50%;
      transform: translateX(-50%);
      font-size: 50px;
      transition: transform 0.1s;
    }

    .word {
      position: absolute;
      font-size: 24px;
      font-weight: bold;
      padding: 6px 10px;
      border-radius: 20px;
      background: #ffffff;
      border: 2px solid #ff7ac8;
      color: #ff2f92;
      box-shadow: 0 4px 10px rgba(0,0,0,0.1);
    }

    .effect {
      position: absolute;
      font-size: 22px;
      font-weight: bold;
      color: #ff9800;
      animation: pop 0.6s forwards;
      pointer-events: none;
    }

    @keyframes pop {
      0% { transform: scale(1); opacity: 1; }
      100% { transform: scale(1.8) translateY(-30px); opacity: 0; }
    }

    button {
      padding: 8px 18px;
      font-size: 16px;
      border-radius: 10px;
      border: none;
      background: #00c4ff;
      color: white;
      cursor: pointer;
      margin-bottom: 10px;
    }

    button:hover {
      background: #009ed1;
    }
  </style>
</head>
<body>
  <h1>🌟 げんくんのわくわくことばキャッチ！ 🌟</h1>

  <div id="infoBar">
    ⏰ のこり時間: <span id="time">30</span>秒　|
    ⭐ スコア: <span id="score">0</span>
  </div>

  <button onclick="startGame()">スタート！</button>

  <div id="game">
    <div id="genkun">🟢✨</div>
  </div>

<script>
const words = ["ありがとう","きらきら","ことば","ゆめ","えがお","チャレンジ","ともだち","げんき"];
const game = document.getElementById("game");
const genkun = document.getElementById("genkun");
const scoreEl = document.getElementById("score");
const timeEl = document.getElementById("time");

let score = 0;
let timeLeft = 30;
let gameInterval;
let timerInterval;
let combo = 0;

// 🎵 効果音（Web Audio API）
function playSound(type){
  const ctx = new (window.AudioContext || window.webkitAudioContext)();
  const osc = ctx.createOscillator();
  const gain = ctx.createGain();

  osc.connect(gain);
  gain.connect(ctx.destination);

  if(type === "catch"){
    osc.frequency.value = 600;
  } else {
    osc.frequency.value = 200;
  }

  osc.type = "sine";
  gain.gain.value = 0.1;

  osc.start();
  osc.stop(ctx.currentTime + 0.15);
}

// マウス操作
 document.addEventListener("mousemove", (e) => {
   const rect = game.getBoundingClientRect();
   let x = e.clientX - rect.left;
   if (x > 0 && x < rect.width) {
     genkun.style.left = x + "px";
   }
 });

function createWord(){
  const word = document.createElement("div");
  word.classList.add("word");
  word.textContent = words[Math.floor(Math.random()*words.length)];
  word.style.left = Math.random()*470 + "px";
  word.style.top = "0px";
  game.appendChild(word);

  let fall = setInterval(()=>{
    let top = parseInt(word.style.top);
    word.style.top = top + 4 + "px";

    if(top > 580){
      clearInterval(fall);
      word.remove();
      combo = 0;
      playSound("miss");
    }

    const wordRect = word.getBoundingClientRect();
    const genRect = genkun.getBoundingClientRect();

    if(wordRect.bottom > genRect.top &&
       wordRect.left < genRect.right &&
       wordRect.right > genRect.left){

      combo++;
      let addScore = 10 * combo;
      score += addScore;
      scoreEl.textContent = score;
      playSound("catch");

      showEffect("+"+addScore+" COMBO×"+combo, word.offsetLeft, word.offsetTop);

      genkun.style.transform = "translateX(-50%) scale(1.2)";
      setTimeout(()=>{
        genkun.style.transform = "translateX(-50%) scale(1)";
      },100);

      clearInterval(fall);
      word.remove();
    }
  },20);
}

function showEffect(text,x,y){
  const effect = document.createElement("div");
  effect.classList.add("effect");
  effect.textContent = text;
  effect.style.left = x+"px";
  effect.style.top = y+"px";
  game.appendChild(effect);
  setTimeout(()=>effect.remove(),600);
}

function startGame(){
  score = 0;
  combo = 0;
  timeLeft = 30;
  scoreEl.textContent = score;
  timeEl.textContent = timeLeft;

  clearInterval(gameInterval);
  clearInterval(timerInterval);

  gameInterval = setInterval(createWord, 800);

  timerInterval = setInterval(()=>{
    timeLeft--;
    timeEl.textContent = timeLeft;
    if(timeLeft <= 0){
      clearInterval(gameInterval);
      clearInterval(timerInterval);
      alert("ゲーム終了！\nスコア: " + score);
    }
  },1000);
}
</script>
</body>
</html>
