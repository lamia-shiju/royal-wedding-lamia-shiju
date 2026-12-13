<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Lamia & Shiju | The Wedding</title>
<link href="https://fonts.googleapis.com/css2?family=Great+Vibes&family=Cormorant+Garamond:wght@400;600&family=Jost:wght@300;400;500&display=swap" rel="stylesheet">
<style>
*{margin:0;padding:0;box-sizing:border-box}
body{font-family:'Jost',sans-serif;background:#fff5f7;color:#4a2c2c;overflow-x:hidden}
.script{font-family:'Great Vibes',cursive}
.serif{font-family:'Cormorant Garamond',serif}
/* ENVELOPE */
#envelopeScreen{position:fixed;inset:0;background:#fff0f3;z-index:100;display:flex;flex-direction:column;align-items:center;justify-content:center;text-align:center;padding:20px}
.flower-border{position:absolute;inset:0;pointer-events:none;font-size:28px;opacity:.9}
.envelope{width:320px;max-width:90vw;height:210px;background:#fff;position:relative;border-radius:10px;box-shadow:0 20px 50px rgba(0,0,0,.15);cursor:pointer;overflow:hidden;border:2px solid #f8c8d8}
.envelope:before{content:"🌸🌷🌹🌷🌸";position:absolute;top:8px;left:0;right:0;font-size:22px}
.envelope:after{content:"🌹🌸🌷🌸🌹";position:absolute;bottom:8px;left:0;right:0;font-size:22px}
.seal{width:78px;height:78px;background:#e88aa5;color:#fff;border-radius:50%;display:flex;align-items:center;justify-content:center;position:absolute;left:50%;top:50%;transform:translate(-50%,-50%);font-family:'Great Vibes',cursive;font-size:32px;box-shadow:0 0 0 5px #fff,0 0 0 7px #f8c8d8;z-index:2}
.tap{margin-top:22px;background:#e88aa5;color:#fff;padding:10px 28px;border-radius:30px;font-size:14px;letter-spacing:2px}
/* PETALS */
.petal{position:fixed;top:-20px;z-index:99;pointer-events:none;animation:fall linear forwards}
@keyframes fall{to{transform:translateY(110vh) rotate(360deg)}}
/* MAIN */
#main{display:none;padding:0 16px 60px;max-width:680px;margin:0 auto}
.hero{text-align:center;padding:50px 10px 20px}
.hero h1{font-size:62px;line-height:1;color:#d96a8a}
.hero h2{font-size:22px;letter-spacing:4px;margin-top:10px}
.card{background:#fff;border:1px solid #f8d0dc;border-radius:18px;padding:28px 20px;margin:22px 0;text-align:center;box-shadow:0 10px 30px rgba(0,0,0,.06)}
.card h3{font-family:'Great Vibes',cursive;font-size:38px;color:#d96a8a;margin-bottom:10px}
.card p{line-height:1.8;font-size:15px}
.badge{display:inline-block;background:#fff0f3;border:1px solid #f8c8d8;padding:6px 14px;border-radius:20px;font-size:13px;margin:4px}
.count{display:flex;justify-content:center;gap:10px;margin-top:14px}
.count div{background:#e88aa5;color:#fff;border-radius:12px;padding:12px 0;width:68px}
.count b{font-size:22px;display:block}
.btn{display:inline-block;background:#d96a8a;color:#fff;padding:12px 26px;border-radius:30px;text-decoration:none;margin-top:14px}
input,textarea,select{width:100%;padding:12px;border:1px solid #f0c0cf;border-radius:12px;margin:8px 0;font-family:inherit}
.couple{display:flex;gap:12px}
.couple div{flex:1;background:#fff5f7;border-radius:14px;padding:16px}
</style>
</head>
<body>

<audio id="song" loop>
<source src="https://cdn.pixabay.com/audio/2023/09/26/audio_1e5a1b0b0a.mp3" type="audio/mpeg">
</audio>

<div id="envelopeScreen">
<div class="flower-border">🌸 🌷 🌹 🌷 🌸 🌷 🌹 🌷 🌸</div>
<h2 style="letter-spacing:5px;font-size:13px">YOU ARE INVITED TO</h2>
<h1 class="script" style="font-size:58px;color:#d96a8a;margin:10px 0">Lamia & Shiju</h1>
<p>Thursday • 17 December 2026<br>Bride's Paternal Residence</p>
<div class="envelope" onclick="openCard()">
<div class="seal">L & S</div>
</div>
<div class="tap" onclick="openCard()">TAP TO OPEN 💌</div>
<p style="margin-top:14px;font-size:13px">With Love, Family & Prayers</p>
</div>

<div id="main">
<div class="hero">
<p style="letter-spacing:4px;font-size:12px">THE WEDDING OF</p>
<h1>Lamia & Shiju</h1>
<h2>17 . 12 . 2026</h2>
<p style="margin-top:12px">Bride's Paternal Residence</p>
<a class="btn" href="https://maps.google.com/?q=Bride's+Paternal+Residence" target="_blank">📍 View Location</a>
</div>

<div class="card"><h3>Countdown</h3><p>Counting every moment until we become one</p>
<div class="count"><div><b id="d">00</b>Days</div><div><b id="h">00</b>Hours</div><div><b id="m">00</b>Mins</div><div><b id="s">00</b>Secs</div></div></div>

<div class="card"><h3>With Love</h3><p>Two hearts, one beautiful journey.<br>After 12 years of love, we are finally saying forever.<br><br><b>“ক্ষণিকের নীড়”</b><br>Our little nest of love, built with prayers & patience.</p></div>

<div class="card"><h3>Meet The Couple</h3>
<div class="couple"><div><h2 class="serif">Alfarun Islam Lamia</h2><p>The Bride<br>Daughter of a loving family</p></div><div><h2 class="serif">Faysal Dewan Shiju</h2><p>The Groom<br>Son of a loving family</p></div></div></div>

<div class="card"><h3>Our Story</h3>
<p>💛 <b>First Meeting - Mawa</b><br>A chance meeting that changed everything.<br><br>💛 <b>12 Years of Love</b><br>Through distance, dreams & dua.<br><br>💛 <b>She Said Yes!</b><br>And forever began.</p></div>

<div class="card"><h3>The Celebrations</h3>
<p><span class="badge">15 DEC 2026</span><br><b>Kacha Holud & Mehendi</b><br>Colours, laughter & henna night<br><br><span class="badge">16 DEC 2026</span><br><b>Holud Ceremony</b><br>Yellow, love & blessings<br><br><span class="badge">17 DEC 2026</span><br><b>Nikah Ceremony</b><br>The day we become one</p></div>

<div class="card"><h3>Dress Code</h3><p>💛 <b>Holud:</b> Yellow / Purple / White<br>🤍 <b>Nikah:</b> Traditional & Elegant</p></div>

<div class="card"><h3>RSVP</h3><p>Please let us know if you are coming</p>
<input placeholder="Your Name"><select><option>Will Attend - Joyfully</option><option>Will Miss - With Love</option></select><input placeholder="How many guests?"><textarea placeholder="Your message for us..."></textarea><a class="btn" href="#">Send RSVP 💌</a></div>

<div class="card"><h3>Wishes For The Couple</h3><p>Leave your love & dua for Lamia & Shiju</p><input placeholder="Your Name"><textarea placeholder="Write your wish..."></textarea><a class="btn" href="#">Send Wish 🌸</a></div>

<p style="text-align:center;margin-top:30px" class="script" style="font-size:32px">Made with Love - Lamia & Shiju</p>
<p style="text-align:center;font-size:12px;letter-spacing:2px">17 DECEMBER 2026 • FOREVER TO GO</p>
</div>

<script>
function openCard(){
document.getElementById('envelopeScreen').style.display='none';
document.getElementById('main').style.display='block';
var a=document.getElementById('song'); a.play().catch(()=>{});
for(let i=0;i<40;i++){let p=document.createElement('div');p.className='petal';p.innerHTML=['🌸','🌷','🌹','💖','✨'][Math.floor(Math.random()*5)];p.style.left=Math.random()*100+'vw';p.style.fontSize=(16+Math.random()*16)+'px';p.style.animationDuration=(3+Math.random()*3)+'s';document.body.appendChild(p);setTimeout(()=>p.remove(),6000);}
window.scrollTo(0,0);
}
var target=new Date('2026-12-17T00:00:00').getTime();
setInterval(()=>{
var now=new Date().getTime();var diff=target-now;
if(diff<0) diff=0;
document.getElementById('d').innerHTML=Math.floor(diff/(1000*60*60*24));
document.getElementById('h').innerHTML=Math.floor(diff/(1000*60*60)%24);
document.getElementById('m').innerHTML=Math.floor(diff/(1000*60)%60);
document.getElementById('s').innerHTML=Math.floor(diff/1000%60);
},1000);
</script>
</body>
</html>
