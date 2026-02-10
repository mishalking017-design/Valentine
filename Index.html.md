# Index.html  
<!DOCTYPE html>  
<html lang="en">  
<head>  
<meta charset="UTF-8">  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
<title>For Riya ❤️</title>  
  
<style>  
body {  
    margin: 0;  
    font-family: 'Segoe UI', sans-serif;  
    background: linear-gradient(135deg, #1f1c2c, #928dab);  
    color: white;  
    text-align: center;  
    padding: 30px 15px;  
}  
  
h1 {  
    font-size: 2.4em;  
    margin-bottom: 5px;  
}  
  
.subtitle {  
    opacity: 0.85;  
    margin-bottom: 20px;  
}  
  
.card {  
    background: rgba(255,255,255,0.12);  
    border-radius: 18px;  
    padding: 22px;  
    margin: 20px auto;  
    max-width: 420px;  
    box-shadow: 0 0 25px rgba(0,0,0,0.25);  
}  
  
.quote {  
    font-style: italic;  
    margin: 14px 0;  
    line-height: 1.5;  
}  
  
button {  
    background: #ff4d6d;  
    border: none;  
    color: white;  
    padding: 12px 22px;  
    border-radius: 30px;  
    font-size: 16px;  
    cursor: pointer;  
    margin-top: 15px;  
}  
  
button:hover {  
    background: #ff2f55;  
}  
  
#secret {  
    display: none;  
    margin-top: 18px;  
    font-size: 1.15em;  
    color: #ffe3ea;  
}  
  
.music-btn {  
    background: transparent;  
    border: 1px solid white;  
    margin-top: 10px;  
}  
  
footer {  
    margin-top: 35px;  
    font-size: 0.9em;  
    opacity: 0.75;  
}  
</style>  
</head>  
  
<body>  
  
<h1>Riya 💌</h1>  
<p class="subtitle">Different places, same heartbeat.</p>  
  
<div class="card">  
    <p class="quote">“Even with miles between us, my heart chooses you every single day.”</p>  
    <p class="quote">“Distance isn’t separating us, it’s just proving how real this is.”</p>  
    <p class="quote">“Love doesn’t need presence — it needs connection.”</p>  
</div>  
  
<div class="card">  
    <h2>Little Notes 📝</h2>  
    <p>If you’re smiling right now — mission successful 😌</p>  
    <p>This page exists because you exist 💖</p>  
    <p>Scan করছিস মানে tui already special.</p>  
  
    <button onclick="reveal()">Tap for a surprise 💝</button>  
    <div id="secret">  
        Happy Valentine’s Day Riya ❤️    
        <br><br>  
        No matter how far we are,    
        I’m always yours.    
        <br><br>  
        — Mishal  
    </div>  
</div>  
  
<div class="card">  
    <h2>Play our song 🎵</h2>  
    <button class="music-btn" onclick="playMusic()">Play “Perfect”</button>  
</div>  
  
<footer>  
    Made with love, only for you 🌙  
</footer>  
  
<!-- Hidden Music -->  
<iframe id="music" width="0" height="0" style="display:none"  
src="https://www.youtube.com/embed/2Vv-BfVoq4g?enablejsapi=1">  
</iframe>  
  
<script>  
function reveal() {  
    document.getElementById("secret").style.display = "block";  
}  
  
function playMusic() {  
    var iframe = document.getElementById("music");  
    iframe.src += "&autoplay=1";  
}  
</script>  
  
</body>  
</html>  
  
