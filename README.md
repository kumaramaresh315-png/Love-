<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Amaresh ❤️ Navya</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@600;700&family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">

<style>
*{margin:0;padding:0;box-sizing:border-box}
body{
  font-family:'Poppins',sans-serif;
  background:linear-gradient(135deg,#ff416c,#ff8fa3);
  color:#fff;
  overflow:hidden;
}
.slide{
  height:100vh;width:100%;
  display:flex;
  justify-content:center;
  align-items:center;
  flex-direction:column;
  text-align:center;
  position:absolute;
  transition:opacity 1s;
  padding:20px;
}
.hidden{opacity:0;pointer-events:none}
h1{font-family:'Playfair Display',serif;font-size:42px}
p{max-width:750px;font-size:18px;line-height:1.9;margin:20px}
button{
  padding:14px 36px;
  border:none;border-radius:40px;
  background:#fff;color:#ff416c;
  font-size:18px;cursor:pointer;
  box-shadow:0 12px 30px rgba(0,0,0,.3);
  transition:.3s;
}
button:hover{transform:scale(1.1)}

input{
  padding:12px 20px;
  border-radius:30px;
  border:none;
  font-size:16px;
  text-align:center;
}

.heart,.rose{
  position:absolute;
  animation:float 6s linear infinite;
}
@keyframes float{
  to{transform:translateY(-120vh)}
}
.firework{
  position:absolute;width:6px;height:6px;
  background:#fff;border-radius:50%;
  animation:explode 1.4s forwards;
}
@keyframes explode{
  to{transform:translate(var(--x),var(--y));opacity:0}
}

.gallery img{
  width:220px;height:280px;
  object-fit:cover;
  border-radius:20px;
  margin:10px;
  box-shadow:0 15px 30px rgba(0,0,0,.4);
}
</style>
</head>

<body>

<!-- 🎵 Background Music -->
<audio autoplay loop>
  <source src="https://cdn.pixabay.com/audio/2022/03/15/audio_0fcd1d1e9c.mp3">
</audio>

<!-- 🔒 PASSWORD SLIDE -->
<div class="slide" id="lock">
  <h1>For Navya Only ❤️</h1>
  <p>Enter the secret word of our love</p>
  <input id="pass" placeholder="Hint: Love ❤️">
  <br><br>
  <button onclick="unlock()">Enter ✨</button>
</div>

<!-- SLIDE 1 -->
<div class="slide hidden" id="s1">
  <h1>Navya ❤️</h1>
  <p>
    Tum meri kahani ka wo hissa ho  
    jiske bina sab kuch adhoora hai.
  </p>
  <button onclick="next(1)">Begin Our Love 💫</button>
</div>

<!-- SLIDE 2 -->
<div class="slide hidden" id="s2">
  <h1>My Favourite Memories</h1>
  <div class="gallery">
    <!-- Replace images later -->
    <img src="https://images.unsplash.com/photo-1529626455594-4ff0802cfb7e">
    <img src="https://images.unsplash.com/photo-1517841905240-472988babdf9">
    <img src="https://images.unsplash.com/photo-1524504388940-b1c1722653e1">
  </div>
  <button onclick="next(2)">Next 💕</button>
</div>

<!-- SLIDE 3 -->
<div class="slide hidden" id="s3">
  <h1>Listen My Heart 🎧</h1>
  <p>Play this when you miss me</p>
  <!-- Replace with your own voice note -->
  <audio controls>
    <source src="https://cdn.pixabay.com/audio/2022/10/30/audio_6c60b39b8f.mp3">
  </audio>
  <button onclick="next(3)">Continue ❤️</button>
</div>

<!-- SLIDE 4 -->
<div class="slide hidden" id="s4">
  <h1>Ek Aakhri Sawaal…</h1>
  <h1 id="count">3</h1>
</div>

<!-- SLIDE 5 -->
<div class="slide hidden" id="s5">
  <h1>Navya 💍</h1>
  <p>
    Kya tum meri zindagi banogi?<br>
    Kya tum mere har kal ka hissa banogi?<br><br>
    <strong>Will you be mine forever?</strong>
  </p>
  <button onclick="yes()">YES ❤️</button>
</div>

<!-- SLIDE 6 -->
<div class="slide hidden" id="s6">
  <h1>Forever & Always 💖</h1>
  <p>
    Main tumse sirf pyaar nahi karta,<br>
    main tumhari izzat karta hoon,<br>
    tumhari kadar karta hoon,<br>
    aur tumhe hamesha chahunga.
  </p>
  <h1>— Amaresh Rai</h1>
</div>

<script>
function unlock(){
  if(document.getElementById("pass").value.toLowerCase()=="love"){
    document.getElementById("lock").classList.add("hidden");
    document.getElementById("s1").classList.remove("hidden");
  }else alert("Wrong password ❤️");
}

function next(n){
  document.getElementById("s"+n).classList.add("hidden");
  document.getElementById("s"+(n+1)).classList.remove("hidden");
}

setTimeout(()=>countdown(),1000);
function countdown(){
  let c=3;
  let el=document.getElementById("count");
  let t=setInterval(()=>{
    el.innerText=c;
    c--;
    if(c<0){clearInterval(t);next(4)}
  },1000);
}

function yes(){
  next(5);
  for(let i=0;i<180;i++){
    let f=document.createElement("div");
    f.className="firework";
    f.style.left=Math.random()*100+"vw";
    f.style.top=Math.random()*100+"vh";
    f.style.setProperty("--x",(Math.random()*400-200)+"px");
    f.style.setProperty("--y",(Math.random()*400-200)+"px");
    document.body.appendChild(f);
    setTimeout(()=>f.remove(),1500);
  }
}

// hearts & roses
setInterval(()=>{
  let h=document.createElement("div");
  h.className="heart";
  h.innerHTML="❤️";
  h.style.left=Math.random()*100+"vw";
  h.style.fontSize=Math.random()*22+18+"px";
  document.body.appendChild(h);
  setTimeout(()=>h.remove(),6000);
},250);

setInterval(()=>{
  let r=document.createElement("div");
  r.className="rose";
  r.innerHTML="🌹";
  r.style.left=Math.random()*100+"vw";
  document.body.appendChild(r);
  setTimeout(()=>r.remove(),7000);
},500);
</script>

</body>
</html>
