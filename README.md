<!DOCTYPE html>
<html>
<head>
<title>Sorry 💗</title>

<style>
body {
  background-color: #ffc0cb;
  overflow: hidden;
  text-align: center;
  font-family: Arial;
}

h1 {
  color: #ff4d6d;
}

p {
  font-size: 18px;
  color: #333;
  width: 80%;
  margin: auto;
}

button {
  padding: 10px 20px;
  font-size: 16px;
  border: none;
  border-radius: 20px;
  background-color: #ff4d6d;
  color: white;
  cursor: pointer;
  position: absolute;
}

#forgiveBtn {
  position: fixed;
  bottom: 50px;
  left: 50%;
  transform: translateX(-50%);
  background-color: #ff85a2;
}

#message {
  display: none;
  font-size: 22px;
  color: #ff4d6d;
  margin-top: 20px;
}

/* hearts */
.heart {
  position: fixed;
  bottom: -10px;
  animation: float 5s linear infinite;
}

@keyframes float {
  0% { transform: translateY(0); opacity: 1; }
  100% { transform: translateY(-100vh); opacity: 0; }
}
</style>
</head>

<body>

<h1>I'm Really Sorry bulbul🥺💗</h1>

<p>
 arshan I know I was immature and I hurt you... mai dil se nhi chahti or mujhe apni glti ka bht ehasas hai  
You mean so much to me 💕  
I'm really really sorry... please forgive me baby 🥺  
</p>

<button id="runBtn">Click Me 😝</button>

<button id="forgiveBtn">Yes, I Forgive You 💖</button>

<div id="message">yess🥺💗 Thank youuu!! I promise I'll be better babu 💕 i love u so muchhh</div>

<!-- optional music -->
<audio autoplay loop>
  <source src="https://www.bensound.com/bensound-music/bensound-love.mp3" type="audio/mp3">
</audio>

<script>
let btn = document.getElementById("runBtn");
let forgiveBtn = document.getElementById("forgiveBtn");
let message = document.getElementById("message");

// running button
btn.addEventListener("mouseover", function() {
  let x = Math.random() * window.innerWidth;
  let y = Math.random() * window.innerHeight;
  btn.style.left = x + "px";
  btn.style.top = y + "px";
});

// forgive button click
forgiveBtn.addEventListener("click", function() {
  message.style.display = "block";
});

// hearts
function createHeart() {
  let heart = document.createElement("div");
  heart.className = "heart";
  heart.innerHTML = "💗";
  heart.style.left = Math.random() * 100 + "vw";
  heart.style.fontSize = Math.random() * 20 + 10 + "px";

  document.body.appendChild(heart);

  setTimeout(() => {
    heart.remove();
  }, 5000);
}

setInterval(createHeart, 300);
</script>

</body>
</html># Sorry---bulbul
