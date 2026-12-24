<!doctype html>
<html>
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Daud Yatra</title>
<style>
body{margin:0;background:#141026;color:#fff;font-family:sans-serif;text-align:center;padding:10px;user-select:none}
h1{margin:6px;color:#ffd54a}
canvas{width:100%;max-width:640px;border-radius:14px;touch-action:none}
button{margin:4px;padding:10px 14px;border:2px solid #555;border-radius:10px;background:#2b2450;color:#fff;font-size:15px}
.on{border-color:#ffd54a;background:#5a3fa0}
#go{background:#1f9d55;font-size:20px;padding:12px 40px}
</style>
</head>
<body>
<h1>Daud Yatra</h1>
<canvas id="c" width="400" height="300"></canvas>
<div id="menu">
<div id="ch"></div>
<div id="df"></div>
<button id="go">▶ Khelo</button>
</div>
<button id="mu">🔊 Music</button>
<p>Tap = jump, dobara tap = double jump</p>
<script>
const $=i=>document.getElementById(i),c=$('c'),x=c.getContext('2d'),G=245;
const chars=[['Raju','#e53935','#3b2416'],['Priya','#ec407a','#1b1b1b'],['Robo','#90a4ae','#4dd0e1'],['Ninja','#222222','#d32f2f']];
const diffs=[['Aasaan',200,4],['Mushkil',260,6],['Bahut Mushkil',320,9]];
const scenes=[
 ['Maidan','#64b5f6','#e1f5fe','#66bb6a','#2e7d32',[262,330,392,330,440,392,330,294]],
 ['Paani','#26c6da','#e0f7fa','#1565c0','#4db6ac',[392,440,523,440,392,330,349,330]],
 ['Pahad','#7986cb','#ffccbc','#8d6e63','#5c6b8a',[220,262,330,262,294,349,294,262]],
 ['Registan','#ff8a65','#ffe082','#e0a85a','#c67c3e',[294,311,370,392,370,311,294,277]],
 ['Barf','#283593','#9fa8da','#eceff1','#b0bec5',[523,659,784,659,698,587,523,494]]];
let ch=0,df=0,run=false,y,v,j,obs,coins,got,dist,gap,t0=0,last=0,au,mute=false,note=0,banner=0,lv=0,msg='Character aur level chuno';
let best=0;try{best=+localStorage.getItem('dy')||0}catch(e){}
function picks(id,list,set){
 list.forEach((a,i)=>{const b=document.createElement('button');b.textContent=a[0];if(!i)b.className='on';
 b.onclick=()=>{set(i);[...$(id).children].forEach(k=>k.className='');b.className='on'};$(id).appendChild(b)});
}
picks('ch',chars,i=>ch=i);picks('df',diffs,i=>df=i);
function beep(f,d,type,vol){
 if(!au||mute)return;const o=au.createOscillator(),g=au.createGain();
 o.type=type||'square';o.frequency.value=f;g.gain.setValueAtTime(vol||.06,au.currentTime);
 g.gain.exponentialRampToValueAtTime(.001,au.currentTime+d);
 o.connect(g);g.connect(au.destination);o.start();o.stop(au.currentTime+d);
}
setInterval(()=>{if(run&&!document.hidden){const m=scenes[lv%5][5];beep(m[note%8],.2,'triangle',.09);if(note%2==0)beep(m[0]/2,.25,'sine',.12);note++}},230);
function reset(){y=G;v=0;j=0;obs=[];coins=[];got=0;dist=0;gap=250;lv=0;banner=2}
reset();banner=0;
const score=()=>Math.floor(dist)+got*20;
$('go').onclick=()=>{try{au=au||new AudioContext();au.resume()}catch(e){}reset();run=true;$('menu').style.display='none'};
$('mu').onclick=()=>{mute=!mute;$('mu').textContent=mute?'🔇 Music':'🔊 Music'};
c.onpointerdown=e=>{e.preventDefault();if(run&&j<2){v=-520;j++;beep(j==1?400:600,.12)}};
function R(a,b,w,h,col){x.fillStyle=col;x.fillRect(a,b,w,h)}
function O(a,b,r,col){x.fillStyle=col;x.beginPath();x.arc(a,b,r,0,7);x.fill()}
function T(a,b,w,h,col){x.fillStyle=col;x.beginPath();x.moveTo(a,b);x.lineTo(a+w/2,b-h);x.lineTo(a+w,b);x.fill()}
const wrap=(n,w)=>((n%w)+w)%w;
function back(s,n){
 const g=x.createLinearGradient(0,0,0,G);g.addColorStop(0,s[1]);g.addColorStop(1,s[2]);R(0,0,400,300,g);
 O(330,60,26,n==4?'#fffde7':'#ffeb3b');
 for(let i=0;i<4;i++){const a=wrap(i*140-dist,560)-80;O(a,50+i*13,16,'#fff9');O(a+18,45+i*13,20,'#fff9');O(a+38,50+i*13,15,'#fff9')}
 for(let i=0;i<5;i++){const a=wrap(i*130-dist*2.5,650)-150;
  T(a,G,190,n==2||n==4?150:80,s[4]);if(n==2||n==4)T(a+67,G-97,56,53,'#fff')}
 R(0,G,400,55,s[3]);R(0,G,400,5,'#0003');
 for(let i=0;i<14;i++){const a=wrap(i*33-dist*14,462)-30;
  if(n==1)R(a,G+14+i%3*11,18,3,'#fff8');else if(n==0)T(a,G+2,8,10,'#2e7d32');else O(a,G+18+i%3*10,3,'#0002')}
 if(n==1){R(30,G-1,70,9,'#8d5524');for(let i=0;i<5;i++){const a=wrap(i*97-dist*5,460);O(a,G+38,5,'#ffab40');T(a+3,G+43,10,9,'#ffab40')}}
 if(n==4)for(let i=0;i<30;i++)O(wrap(i*53-dist*6,400),wrap(i*37+dist*8,G),2,'#fff');
}
function thing(o,n){
 const a=o.x,w=o.w,h=o.h;
 if(o.fly){const f=Math.sin(dist*3)*8;O(a+15,o.y+10,10,'#37474f');T(a,o.y+10,30,10+f,'#546e7a');T(a-6,o.y+13,10,6,'#ffa000');return}
 if(n==0){O(a+9,G-13,14,'#1b5e20');O(a+22,G-22,17,'#2e7d32');O(a+30,G-11,12,'#1b5e20')}
 else if(n==1){R(a,G-h+8,w,h-8,'#6d4c41');O(a+w/2,G-h+8,w/2,'#a1887f')}
 else if(n==2){T(a-4,G,w+8,h+6,'#4e342e');T(a+8,G,w,h-8,'#795548')}
 else if(n==3){R(a+10,G-h,12,h,'#2e7d32');R(a,G-h+10,8,18,'#2e7d32');R(a,G-h+22,12,7,'#2e7d32');R(a+24,G-h+6,8,18,'#2e7d32');R(a+20,G-h+18,12,7,'#2e7d32')}
 else{O(a+16,G-13,15,'#fff');O(a+16,G-34,10,'#fff');O(a+12,G-36,2,'#000');T(a+8,G-42,16,12,'#c62828')}
}
function hero(){
 const k=chars[ch],s=run&&y==G?Math.sin(dist*2.2)*9:5;
 x.lineWidth=6;x.lineCap='round';
 function line(a,b,d,e,col){x.strokeStyle=col;x.beginPath();x.moveTo(a,b);x.lineTo(d,e);x.stroke()}
 line(64,y-18,64+s,y-3,'#263238');line(64,y-18,64-s,y-3,'#263238');
 line(64,y-34,64,y-18,k[1]);line(64,y-32,64-s,y-20,'#ffcc99');line(64,y-32,64+s,y-20,'#ffcc99');
 if(ch==2){R(55,y-53,19,16,k[1]);R(63,y-49,10,5,k[2]);return}
 O(65,y-44,9,ch==3?k[1]:'#ffcc99');
 if(ch==3){R(57,y-49,18,4,k[2]);R(62,y-45,11,4,'#ffcc99')}else{O(63,y-50,7,k[2]);if(ch==1)O(54,y-43,5,k[2])}
 O(69,y-45,1.5,'#000');
}
function loop(t){
 const d=Math.min((t-last)/1000,.033);last=t;
 if(run){
  const sp=diffs[df][1]+lv*25+dist*diffs[df][2]/30;
  v+=1500*d;y=Math.min(G,y+v*d);if(y==G){v=0;j=0}
  dist+=12*d;gap-=sp*d;banner-=d;
  const nl=Math.floor(dist/150);
  if(nl>lv){lv=nl;banner=2;obs=[];gap=300;beep(880,.5)}
  if(gap<=0){
   const fly=(lv>0||df>0)&&Math.random()<.22;
   obs.push(fly?{x:420,y:G-95,w:30,h:20,fly:true}:{x:420,y:G-42,w:32,h:36+Math.random()*12});
   gap=sp*(1.15-df*.12+Math.random()*.6);
   for(let i=0;i<3;i++)coins.push({x:420+gap*.4+i*24,y:G-35-(i==1?55:35)});
  }
  obs.forEach(o=>o.x-=sp*d);coins.forEach(o=>o.x-=sp*d);
  obs=obs.filter(o=>o.x>-60);
  coins=coins.filter(o=>{if(Math.abs(o.x-64)<16&&o.y>y-58&&o.y<y+6){got++;beep(1200,.12,'sine',.1);return false}return o.x>-20});
  const hit=obs.some(o=>{const top=o.fly?o.y:G-o.h,bot=o.fly?o.y+o.h:G;return o.x+5<72&&o.x+o.w-5>56&&y>top+6&&y-50<bot-2});
  if(hit){run=false;beep(100,.6,'sawtooth',.15);const s=score();
   msg=s>best?'Naya record! '+s:'Game over! Score '+s;best=Math.max(best,s);
   try{localStorage.setItem('dy',best)}catch(e){}$('menu').style.display='block'}
 }
 const n=lv%5,s=scenes[n];
 back(s,n);obs.forEach(o=>thing(o,n));
 coins.forEach(o=>{O(o.x,o.y,8,'#ffb300');O(o.x,o.y,5,'#ffe54c')});
 hero();
 R(6,6,150,62,'#0007');x.fillStyle='#fff';x.textAlign='left';x.font='bold 15px sans-serif';
 x.fillText('Score '+score()+'  🪙'+got,12,24);x.fillText('Level '+(lv+1)+' '+s[0],12,43);x.fillText('Best '+best,12,62);
 x.textAlign='center';x.font='bold 22px sans-serif';
 if(run&&banner>0)x.fillText('Level '+(lv+1)+': '+s[0],200,110);
 if(!run){R(40,95,320,44,'#000a');x.fillStyle='#fff';x.fillText(msg,200,124)}
 requestAnimationFrame(loop);
}
requestAnimationFrame(loop);
</script>
</body>
</html>
