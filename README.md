<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>𝓜𝓝𝓗 - SONG BIEN</title>
<style>
html,body{margin:0;background:#020a14;overflow:hidden;font-family:monospace;touch-action:none}
canvas{position:fixed;top:0;left:0;z-index:1}
.mnh-wrap{position:fixed;top:38%;left:50%;transform:translate(-50%,-50%);z-index:10;pointer-events:none;text-align:center}
.mnh{font-family:'Times New Roman',serif;font-size:80px;font-weight:900;line-height:1;background:linear-gradient(180deg,#fff 0%,#b3f0ff 20%,#00e5ff 45%,#0077ff 80%,#0033aa 100%);-webkit-background-clip:text;background-clip:text;color:transparent;text-shadow:0 0 18px rgba(0,229,255,.6)}
.tan-lua{font-size:14px;letter-spacing:8px;color:#00e5ff;text-shadow:0 0 10px #00bfff;margin-top:6px}
.go{position:fixed;top:62%;left:50%;transform:translateX(-50%);color:#00e5ff;font-size:17px;z-index:10;white-space:nowrap;pointer-events:none}
.hint{position:fixed;bottom:25px;left:50%;transform:translateX(-50%);color:#fff;opacity:.6;font-size:13px;z-index:10;white-space:nowrap;pointer-events:none}
</style>
</head>
<body>
<div class="mnh-wrap"><div class="mnh">𝓜𝓝𝓗</div><div class="tan-lua">🌊 MAI NGOC HAI 🌊</div></div>
<div class="go" id="go"></div>
<div class="hint">bản quyền thuộc MNH</div>
<canvas id="c"></canvas>
<script>
var cv=document.getElementById('c'),ctx=cv.getContext('2d');
function resize(){cv.width=innerWidth;cv.height=innerHeight} resize(); addEventListener('resize',resize);
var chu='MNH0123456789$#@%&*+=';
var mau=['#ff5555','#ffaa00','#ffff00','#00ff88','#00bfff','#a55eea','#ff00ff'];
var isMobile=innerWidth<600;
var hat=[];
for(var i=0;i<(isMobile?120:200);i++){hat.push({x:Math.random()*cv.width,y:Math.random()*cv.height,tocDo:2+Math.random()*2.5,chu:chu[Math.floor(Math.random()*chu.length)],mau:mau[Math.floor(Math.random()*mau.length)],offX:(Math.random()-.5)*30,offY:(Math.random()-.5)*30})}
function veSong(t){
  var cx=cv.width/2,cy=cv.height*0.38+60;
  ctx.save();ctx.globalCompositeOperation='lighter';
  var song=[{mau:'rgba(0,229,255,.5)',bien:10,toc:.06,y:0},{mau:'rgba(0,119,255,.4)',bien:8,toc:.04,y:14}];
  for(var s=0;s<song.length;s++){var info=song[s];ctx.beginPath();ctx.moveTo(cx-150,cy+info.y);
  for(var x=-150;x<=150;x+=8){var y=cy+info.y+Math.sin(x*.05+t*info.toc)*info.bien;ctx.lineTo(cx+x,y)}
  ctx.lineTo(cx+150,cy+info.y+25);ctx.lineTo(cx-150,cy+info.y+25);ctx.closePath();ctx.fillStyle=info.mau;ctx.fill()}
  ctx.restore();
}
var bongBong=[],dangCham=false,tx=0,ty=0;
function capNhat(x,y){tx=x;ty=y}
addEventListener('mousedown',e=>{dangCham=true;capNhat(e.clientX,e.clientY)});
addEventListener('mousemove',e=>{if(dangCham)capNhat(e.clientX,e.clientY)});
addEventListener('mouseup',thaRa);
addEventListener('touchstart',e=>{e.preventDefault();dangCham=true;capNhat(e.touches[0].clientX,e.touches[0].clientY)},{passive:false});
addEventListener('touchmove',e=>{e.preventDefault();if(dangCham)capNhat(e.touches[0].clientX,e.touches[0].clientY)},{passive:false});
addEventListener('touchend',e=>{e.preventDefault();thaRa()},{passive:false});
function thaRa(){dangCham=false;for(var i=0;i<hat.length;i++){hat[i].y=Math.random()*-200;hat[i].x=Math.random()*cv.width}}
var time=0,frame=0;
function ve(){
  requestAnimationFrame(ve); frame++; if(frame%2==0) return; // chạy 30fps cho nhẹ
  time++; ctx.fillStyle='rgba(2,10,20,0.25)'; ctx.fillRect(0,0,cv.width,cv.height);
  ctx.font='11px monospace'; veSong(time);
  if(bongBong.length<25 && Math.random()>0.5) bongBong.push({x:cv.width/2+(Math.random()-.5)*180,y:cv.height*0.38+55,vx:(Math.random()-.5)*.6,vy:-(.8+Math.random()),s:1+Math.random()*2.5,life:1});
  for(var j=bongBong.length-1;j>=0;j--){var t=bongBong[j];t.x+=t.vx;t.y+=t.vy;t.life-=0.01;if(t.life<=0){bongBong.splice(j,1);continue}ctx.globalAlpha=t.life*.7;ctx.strokeStyle='#b3f0ff';ctx.beginPath();ctx.arc(t.x,t.y,t.s,0,Math.PI*2);ctx.stroke();ctx.globalAlpha=1}
  for(var i=0;i<hat.length;i++){var h=hat[i];if(Math.random()>0.995)h.chu=chu[Math.floor(Math.random()*chu.length)];
  if(dangCham){h.x+=(tx+h.offX-h.x)*0.25;h.y+=(ty+h.offY-h.y)*0.25}else{h.y+=h.tocDo;if(h.y>cv.height){h.y=Math.random()*-80;h.x=Math.random()*cv.width}}
  ctx.fillStyle=h.mau;ctx.fillText(h.chu,h.x,h.y)}
}
ve();
var lines=["Hello các con vợ","Boy hài hước"," Tym đầy vết xước"];
var li=0,ci=0,el=document.getElementById('go');
function goChu(){var cur=lines[li];if(ci<=cur.length){el.textContent=cur.slice(0,ci);ci++;setTimeout(goChu,80)}else{setTimeout(()=>{li=(li+1)%lines.length;ci=0;goChu()},1200)}}
goChu();
</script>
</body>
</html>
