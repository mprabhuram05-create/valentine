<!DOCTYPE html>  
<html>  
<head>  
<title>For Pullokita ❤️</title>  
  
<style>  
body {  
    margin: 0;  
    font-family: 'Arial', sans-serif;  
    text-align: center;  
    background: linear-gradient(135deg, #ff4d6d, #ff99c8);  
    color: white;  
    overflow: hidden;  
}  
  
/* Netflix style intro */  
#intro {  
    position: fixed;  
    width: 100%;  
    height: 100%;  
    background: black;  
    color: red;  
    display: flex;  
    justify-content: center;  
    align-items: center;  
    font-size: 60px;  
    font-weight: bold;  
    letter-spacing: 5px;  
    animation: fadeOut 3s forwards;  
}  
  
@keyframes fadeOut {  
    0% {opacity:1;}  
    80% {opacity:1;}  
    100% {opacity:0; visibility:hidden;}  
}  
  
#main {  
    margin-top: 120px;  
}  
  
button {  
    padding: 15px 30px;  
    font-size: 20px;  
    margin: 15px;  
    border: none;  
    border-radius: 30px;  
    cursor: pointer;  
    transition: 0.3s;  
}  
  
#yes {  
    background: white;  
    color: #ff4d6d;  
    font-weight: bold;  
}  
  
#no {  
    background: black;  
    color: white;  
    position: relative;  
}  
  
#final {  
    display: none;  
    margin-top: 100px;  
    font-size: 28px;  
    animation: pop 1s ease forwards;  
}  
  
@keyframes pop {  
    0% {transform: scale(0);}  
    100% {transform: scale(1);}  
}  
</style>  
</head>  
  
<body>  
  
<div id="intro">PULLIX 🎬</div>  
  
<div id="main">  
    <h1>Pullokita… will you be my Valentine? 💖</h1>  
    <button id="yes">Yes 💘</button>  
    <button id="no">No 🙈</button>  
</div>  
  
<div id="final">  
    You just made the best decision of your life 😌❤️<br><br>  
    Officially your boyfriend now. No returns. No refunds. 💍✨  
</div>  
  
<audio id="music" autoplay loop>  
    <source src="https://www.bensound.com/bensound-music/bensound-romantic.mp3" type="audio/mpeg">  
</audio>  
  
<script>  
let yesBtn = document.getElementById("yes");  
let noBtn = document.getElementById("no");  
let finalMsg = document.getElementById("final");  
let mainDiv = document.getElementById("main");  
  
noBtn.addEventListener("mouseover", function() {  
    noBtn.style.position = "absolute";  
    noBtn.style.left = Math.random() * window.innerWidth + "px";  
    noBtn.style.top = Math.random() * window.innerHeight + "px";  
  
    let currentSize = parseInt(window.getComputedStyle(yesBtn).fontSize);  
    yesBtn.style.fontSize = (currentSize + 4) + "px";  
});  
  
yesBtn.addEventListener("click", function() {  
    mainDiv.style.display = "none";  
    finalMsg.style.display = "block";  
});  
</script>  
  
</body>  
</html>  
