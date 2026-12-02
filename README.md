
<!DOCTYPE html>
<html lang="ar">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For Khadija ❤️</title>

<style>
* { box-sizing: border-box; }

body {
  background: #160016;
  color: white;
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  margin: 0;
  font-family: Arial, sans-serif;
  overflow: hidden;
  flex-direction: column;
  gap: 15px;
  text-align: center;
  transition: background 2s;
}

body.glow {
  background: radial-gradient(circle, #681044, #160016 75%);
}

button {
  background: #ff1744;
  color: white;
  border: none;
  padding: 18px 25px;
  font-size: 19px;
  border-radius: 15px;
  cursor: pointer;
  box-shadow: 0 0 20px #ff1744;
  z-index: 5;
  animation: appear .6s ease;
}

@keyframes appear {
  from { opacity: 0; transform: scale(.5); }
  to { opacity: 1; transform: scale(1); }
}

#message {
  display: none;
  z-index: 5;
  text-align: center;
}

.big-heart {
  font-size: 75px;
  animation: spinHeart 3s linear infinite;
  filter: drop-shadow(0 0 18px #ff1744);
  margin: 15px;
  position: relative;
}

@keyframes spinHeart {
  0% { transform: rotate(0) scale(1); }
  50% { transform: rotate(180deg) scale(1.3); }
  100% { transform: rotate(360deg) scale(1); }
}

.orbit {
  position: absolute;
  inset: -35px;
  border: 1px dashed #ff80ab;
  border-radius: 50%;
  animation: orbit 5s linear infinite;
}

.orbit::before {
  content: "💗";
  position: absolute;
  top: -10px;
  left: 50%;
  font-size: 22px;
}

@keyframes orbit {
  to { transform: rotate(360deg); }
}

#typing {
  color: #ff80ab;
  font-size: 28px;
  font-weight: bold;
  text-shadow: 0 0 15px pink;
  min-height: 40px;
}

#finalText {
  display: none;
  color: white;
  font-size: 20px;
  margin-top: 20px;
  animation: appear 2s ease;
}

.rose {
  font-size: 65px;
  margin: 10px;
  animation: rose 2s infinite alternate;
}

@keyframes rose {
  to { transform: scale(1.2) rotate(8deg); }
}

.heart {
  position: absolute;
  font-size: 30px;
  animation: explode 2s ease-out forwards;
  pointer-events: none;
}

@keyframes explode {
  0% {
    transform: translate(0,0) scale(0);
    opacity: 1;
  }
  100% {
    transform: translate(var(--x),var(--y)) scale(2);
    opacity: 0;
  }
}

.floating-heart {
  position: absolute;
  bottom: -40px;
  animation: floatUp 5s linear forwards;
  pointer-events: none;
}

@keyframes floatUp {
  to {
    transform: translateY(-110vh) rotate(360deg);
    opacity: 0;
  }
}

.star {
  position: absolute;
  color: white;
  animation: shine 2s infinite alternate;
  pointer-events: none;
}

@keyframes shine {
  from { opacity: .2; transform: scale(.7); }
  to { opacity: 1; transform: scale(1.5); }
}

/* الظرف */
#envelope {
  display: none;
  font-size: 100px;
  cursor: pointer;
  animation: envelope 1s infinite alternate;
  z-index: 6;
}

@keyframes envelope {
  to { transform: translateY(-10px) scale(1.1); }
}

#letter {
  display: none;
  color: pink;
  font-size: 18px;
  margin: 15px;
  animation: appear 1s;
}

</style>
</head>

<body>

<button id="btn1" onclick="nextStep(1)">
متوركيش هنا🙈
</button>

<button id="btn2" onclick="nextStep(2)" style="display:none">
راه كلنا لك متوركيش😑
</button>

<button id="btn3" onclick="nextStep(3)" style="display:none">
ماصوقيش أش غيترا تحملي مسؤليتك
</button>

<div id="envelope" onclick="openLetter()">
💌
<div style="font-size:16px">افتحي الرسالة ❤️</div>
</div>

<div id="letter">
كل ما في الأمر أن هناك شخصاً يستحق أن يعرف كم هو مميز ❤️
</div>

<div id="message">

<div class="rose">🌹</div>

<div class="big-heart">
❤️
<div class="orbit"></div>
</div>

<div style="font-size:30px">😍🫠</div>

<div id="typing"></div>

<div id="finalText">
💞 You are my favorite person 💞
<br><br>
❤️ KHADIJA ❤️
</div>

</div>

<script>

let started = false;

function nextStep(step) {

  if (step === 1) {
    btn1.style.display = "none";
    btn2.style.display = "block";
  }

  else if (step === 2) {
    btn2.style.display = "none";
    btn3.style.display = "block";
  }

  else if (step === 3) {
    btn3.style.display = "none";
    document.getElementById("envelope").style.display = "block";
  }
}

function openLetter() {

  document.getElementById("envelope").style.display = "none";
  document.getElementById("letter").style.display = "block";

  setTimeout(() => {
    document.getElementById("letter").style.display = "none";
    love();
  }, 3000);
}

function love() {

  if (started) return;
  started = true;

  document.body.classList.add("glow");

  document.getElementById("message").style.display = "block";

  // كتابة الرسالة
  let text = "I LOVE YOU KHADIJA";
  let i = 0;

  let typing = setInterval(() => {
    document.getElementById("typing").textContent += text[i];
    i++;

    if (i >= text.length) {
      clearInterval(typing);

      setTimeout(() => {
        document.getElementById("finalText").style.display = "block";
      }, 1000);
    }
  }, 150);

  // انفجار القلوب
  for (let i = 0; i < 100; i++) {
    let heart = document.createElement("div");
    heart.className = "heart";
    heart.innerHTML = "❤️";
    heart.style.left = "50%";
    heart.style.top = "50%";
    heart.style.setProperty("--x", (Math.random()-0.5)*800+"px");
    heart.style.setProperty("--y", (Math.random()-0.5)*800+"px");
    document.body.appendChild(heart);
    setTimeout(() => heart.remove(), 2000);
  }

  // القلوب الصاعدة
  setInterval(() => {
    let heart = document.createElement("div");
    heart.className = "floating-heart";
    heart.innerHTML = ["❤️","💕","💗","💖","💘"][Math.floor(Math.random()*5)];
    heart.style.left = Math.random()*100+"vw";
    heart.style.fontSize = (20+Math.random()*25)+"px";
    document.body.appendChild(heart);
    setTimeout(() => heart.remove(), 5000);
  }, 300);

  // النجوم
  for (let i = 0; i < 50; i++) {
    let star = document.createElement("div");
    star.className = "star";
    star.innerHTML = "✦";
    star.style.left = Math.random()*100+"vw";
    star.style.top = Math.random()*100+"vh";
    star.style.animationDelay = Math.random()*2+"s";
    star.style.fontSize = (10+Math.random()*15)+"px";
    document.body.appendChild(star);
  }

}

</script>

</body>
</html>
