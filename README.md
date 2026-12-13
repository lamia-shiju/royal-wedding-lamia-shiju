<!DOCTYPE html>
<html lang="en"><head><meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>Lamia & Shiju - The Wedding</title>
<link href="https://fonts.googleapis.com/css2?family=Great+Vibes&family=Cormorant+Garamond:ital,wght@0,400;0,600;1,400&family=Jost:wght@300;400;500&display=swap" rel="stylesheet">
<style>
*{margin:0;padding:0;box-sizing:border-box}
body{font-family:'Jost',sans-serif;background:#FDF8F2;color:#5A3A3A}
.script{font-family:'Great Vibes',cursive;color:#C17A8A}
.serif{font-family:'Cormorant Garamond',serif}
.center{text-align:center}
/* ENVELOPE */
#env{position:fixed;inset:0;z-index:100;background:#FDF8F2;display:flex;flex-direction:column;align-items:center;justify-content:center;padding:20px;overflow:hidden}
.floral{position:absolute;font-size:24px;opacity:.9}
.env-box{width:330px;max-width:92vw;height:230px;background:#fff;position:relative;border-radius:12px;box-shadow:0 25px 60px rgba(0,0,0,.12);border:1px solid #F3D8DE;cursor:pointer;overflow:hidden}
.env-top{position:absolute;top:0;left:0;right:0;height:110px;background:linear-gradient(180deg,#FFF0F3,#fff);clip-path:polygon(0 0,100% 0,50% 100%);border-bottom:2px solid #F3D8DE}
.env-rose{position:absolute;top:6px;left:0;right:0;text-align:center;font-size:22px}
.env-rose2{position:absolute;bottom:6px;left:0;right:0;text-align:center;font-size:22px}
.seal{position:absolute;left:50%;top:50%;transform:translate(-50%,-50%);width:84px;height:84px;background:#D99AA8;color:#fff;border-radius:50%;display:flex;align-items:center;justify-content:center;font-family:'Great Vibes',cursive;font-size:34px;box-shadow:0 0 0 6px #fff,0 0 0 8px #F3D8DE;z-index:2}
.tapBtn{margin-top:24px;background:#C98A99;color:#fff;padding:12px 30px;border-radius:30px;letter-spacing:2px;font-size:13px;cursor:pointer}
/* PETALS */
.petal{position:fixed;top:-30px;z-index:200;pointer-events:none;animation:fall linear forwards}
@keyframes fall{to{transform:translateY(110vh) rotate(360deg)}}
/* MAIN */
#main{display:none;max-width:700px;margin:0 auto;padding:0 18px 60px}
.border-top,.border-bottom{height:18px;background:repeating-linear-gradient(90deg,#F5C6D0 0 30px,#fff 30px 60px);opacity:.7;border-radius:20px}
.hero{padding:50px 10px 10px;text-align:center}
.hero h1{font-size:64px;line-height:.9}
.hero p{letter-spacing:3px;font-size:12px;margin-top:12px}
.card{background:#fff;border:1px solid #F5D8DE;border-radius:22px;padding:32px 22px;margin:26px 0;text-align:center;box-shadow:0 12px 30px rgba(0,0,0,.05)}
.card h3{font-family:'Great Vibes',cursive;font-size:42px;color:#C17A8A;font-weight:400}
.card h4{font-family:'Cormorant Garamond',serif;font-size:24px;margin:8px 0}
.card p{line-height:1.9;font-size:14.5px;color:#6B4A4A}
.count{display:flex;justify-content:center;gap:10px;margin-top:18px}
.count div{background:#FDF0F2;border:1px solid #F3D8DE;border-radius:16px;width:68px;padding:12px 0}
.count b{font-size:24px;color:#C17A8A;display:block}
.pill{display:inline-block;background:#FDF0F2;border:1px solid #F3D8DE;padding:7px 16px;border-radius:20px;font-size:12px;letter-spacing:1px;margin:4px}
.btn{display:inline-block;background:#C98A99;color:#fff;padding:13px 28px;border-radius:30px;text-decoration:none;margin-top:16px;font-size:14px}
.two{display:flex;gap:14px;text-align:left}
.two>div{flex:1;background:#FDF8F2;border-radius:16px;padding:18px}
input,select,textarea{width:100%;padding:13px;border:1px solid #F0C8D0;border-radius:14px;margin:8px 0;font-family:inherit;background:#FFFBFA}
.timeline{border-left:2px solid #F3C6D0;margin:20px auto;text-align:left;max-width:380px;padding-left:20px}
.timeline div{margin:18px 0;position:relative}
.timeline div:before{content:"♥";position:absolute;left:-30px;top:0;color:#D99AA8}
.dots{display:flex;justify-content:center;gap:8px;margin:14px 0}
.dots span{width:14px;height:14px;border-radius:50%;display:inline-block}
</style></head><body>
<audio id="song" loop><source src="https://cdn.pixabay.com/audio/2024/05/27/audio_2e0d0a5a1a.mp3" type="audio/mpeg"></audio>

<div id="env">
<div class="floral" style="top:0;left:0;right:0;text-align:center">🌸 🌷 🌹 🌷 🌸 🌷 🌹 🌷 🌸</div>
<div class="floral" style="bottom:0;left:0;right:0;text-align:center">🌹 🌸 🌷 🌸 🌹 🌸 🌷 🌸 🌹</div>
<p style="letter-spacing:5px;font-size:11px">IN THE NAME OF ALLAH, THE MOST GRACIOUS</p>
<h1 class="script" style="font-size:52px;margin:12px 0">Lamia & Shiju</h1>
<p>Thursday • 17 December 2026<br>Bride's Paternal Residence</p>
<div class="env-box" onclick="openCard()"><div class="env-top"></div><div class="env-rose">🌸 🌹 🌸</div><div class="seal">L & S</div><div class="env-rose2">🌹 🌸 🌹</div></div>
<div class="tapBtn" onclick="openCard()">TAP TO OPEN 💌</div>
<p style="font-size:12px;margin-top:14px">With Love, Family & Prayers</p>
</div>

<div id="main">
<div class="border-top"></div>
<div class="hero"><p>WE ARE GETTING MARRIED</p><h1 class="script">Lamia<br>&<br>Shiju</h1><p>THURSDAY • 17 DECEMBER 2026<br>BRIDE'S PATERNAL RESIDENCE</p><a class="btn" href="https://maps.google.com/?q=Bride's+Paternal+Residence" target="_blank">View Location 📍</a></div>

<div class="card"><h3>The Wedding</h3><p>IN THE NAME OF ALLAH, THE MOST GRACIOUS, THE MOST MERCIFUL<br>And among His signs is that He created for you spouses from among yourselves, so that you may find tranquility in them.</p><h4>*** SAVE THE DATE ***</h4><p>Thursday<br><b style="font-size:32px">17</b><br>December 2026</p><div class="count"><div><b id="d">00</b>Days</div><div><b id="h">00</b>Hours</div><div><b id="m">00</b>Mins</div><div><b id="s">00</b>Secs</div></div><p style="margin-top:14px">JANUARY • DECEMBER • 2026<br>at Bride's Paternal Residence</p></div>

<div class="card"><h3>With Love</h3><p>Like olive leaves that find each other in the wind,<br>our hearts found their home in each other.<br>With grateful hearts, we invite you to share<br>in the joy of our beginning — <b>“ক্ষণিকের নীড়”</b><br>Our little nest of love, built with patience, prayers & 12 years of love.</p></div>

<div class="card"><h3>With The Blessings Of Their Families</h3><div class="two"><div><p style="font-size:30px">🌸</p><h4>THE BRIDE</h4><p><b>Alfarun Islam Lamia</b><br>Daughter of a loving family<br>With love & dua</p></div><div><p style="font-size:30px">🤍</p><h4>THE GROOM</h4><p><b>Faysal Dewan Shiju</b><br>Son of a loving family<br>With love & dua</p></div></div></div>

<div class="card"><h3>Our Story</h3><p><b>🌸 The First Hello — Mawa</b><br>A chance meeting that changed everything. A smile, a conversation, and destiny began to write itself.<br><br><b>🌸 12 Years Of Love</b><br>Through distance, dreams, patience & dua — we grew together.<br><br><b>🌸 She Said Yes!</b><br>And forever began. Now we invite you to witness our Nikah.</p></div>

<div class="card"><h3>The Celebrations</h3><p><span class="pill">15 DEC 2026</span><br><b>Gaye Holud / Kacha Holud & Mehendi</b><br>Colours, laughter & henna night<br><a class="btn" href="#">Details</a><br><br><span class="pill">16 DEC 2026</span><br><b>Holud Ceremony</b><br>Yellow, love & blessings<br><br><span class="pill">17 DEC 2026</span><br><b>The Wedding — Nikah</b><br>The day we become one<br><a class="btn" href="#">Details</a></p></div>

<div class="card"><h3>The Evening Unfolds</h3><div class="timeline"><div><b>Guests Arrive</b><br>Welcome drinks & love</div><div><b>The Nikah</b><br>The sacred promise</div><div><b>Dinner Under The Lights</b><br>Feast & laughter</div><div><b>Budding Farewell</b><br>Blessings & goodbyes</div></div></div>

<div class="card"><h3>Dress Code</h3><p>Wear your softest pastel — be part of our dreamy palette</p><div class="dots"><span style="background:#D9C7E7"></span><span style="background:#F5C6D0"></span><span style="background:#B8D8C8"></span><span style="background:#F5E6C8"></span><span style="background:#C8D8E8"></span></div><p><b>Holud:</b> Yellow / Purple / White<br><b>Nikah:</b> Traditional & Elegant</p><p style="font-size:30px">👗 🤍</p></div>

<div class="card"><h3>Will You Join Us?</h3><p>Your presence is the greatest gift.<br>Please let us know if you can make it.</p><input placeholder="Your Name"><select><option>Joyfully Accepts 💌</option><option>Regretfully Declines 💔</option></select><input placeholder="How many guests?"><textarea placeholder="Message for us..."></textarea><a class="btn" href="#">Confirm RSVP</a></div>

<div class="card"><h3>Wishes For The Couple</h3><p>Leave your love & dua for Lamia & Shiju</p><input placeholder="Your Name"><textarea placeholder="Write your wish..."></textarea><a class="btn" href="#">Send Wish 🌸</a></div>

<div class="card"><h3>Need A Hand?</h3><p>For questions about directions or anything on the day,<br>feel free to reach out to our family.</p><p><b>Lamia's Family</b><br><b>Shiju's Family</b></p></div>

<div class="center"><div class="border-bottom"></div><h1 class="script" style="font-size:48px;margin-top:20px">Lamia & Shiju</h1><p>Thank you for being part of our story.<br>With all our love and every prayer, we can't wait to celebrate with you.</p><p style="letter-spacing:3px;font-size:11px;margin-top:14px">17 DECEMBER 2026 • FOREVER TO GO</p></div>
</div>
<script>
function openCard(){document.getElementById('env').style.display='none';document.getElementById('main').style.display='block';var a=document.getElementById('song');a.play().catch(()=>{});for(let i=0;i<50;i++){let p=document.createElement('div');p.className='petal';p.innerHTML=['🌸','🌷','🌹','💖','✨'][Math.floor(Math.random()*5)];p.style.left=Math.random()*100+'vw';p.style.fontSize=(14+Math.random()*18)+'px';p.style.animationDuration=(3+Math.random()*3)+'s';document.body.appendChild(p);setTimeout(()=>p.remove(),6500);}window.scrollTo(0,0);}
var t=new Date('2026-12-17T00:00:00').getTime();setInterval(()=>{var n=new Date().getTime();var d=t-n;if(d<0)d=0;document.getElementById('d').innerHTML=Math.floor(d/(1000*60*60*24));document.getElementById('h').innerHTML=Math.floor(d/(1000*60*60)%24);document.getElementById('m').innerHTML=Math.floor(d/(1000*60)%60);document.getElementById('s').innerHTML=Math.floor(d/1000%60);},1000);
</script></body></html>
