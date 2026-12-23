<!DOCTYPE html>
<html lang="uk">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Трекер вправ</title>
<meta name="claude:search" content="Трекер вправ на день: лічильники повторів для віджимань, присідань, пресу, планки з таймером, бою з тінню та ударів ногами. Є щоденна ціль, шкала прогресу й історія за 7 днів. Схожий на щоденник тренувань або фітнес-лічильник.">
<style>
:root{--bg:#f4f5f7;--fg:#15171a;--card:#fff;--muted:#6b7280;--accent:#d62828;--ok:#1f9d55;--bar:#e3e5e9;--line:#d9dce1;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#0e0f11;--fg:#f1f2f4;--card:#1a1c1f;--muted:#9aa0a8;--accent:#ff4d4d;--ok:#3ddc84;--bar:#2a2d31;--line:#33363b;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#0e0f11;--fg:#f1f2f4;--card:#1a1c1f;--muted:#9aa0a8;--accent:#ff4d4d;--ok:#3ddc84;--bar:#2a2d31;--line:#33363b;color-scheme:dark}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--fg);font:16px/1.4 system-ui,-apple-system,"Segoe UI",Roboto,sans-serif;max-width:560px;margin-inline:auto;padding:16px}
h1{font-size:22px;margin:4px 0 2px}
.sub{color:var(--muted);font-size:14px;margin-bottom:14px}
.total{background:var(--card);border:1px solid var(--line);border-radius:14px;padding:14px;margin-bottom:14px}
.bar{height:10px;border-radius:6px;background:var(--bar);overflow:hidden}
.bar>i{display:block;height:100%;background:var(--accent);width:0;transition:width .25s}
.bar>i.done{background:var(--ok)}
.card{background:var(--card);border:1px solid var(--line);border-radius:14px;padding:14px;margin-bottom:12px}
.row{display:flex;align-items:center;justify-content:space-between;gap:8px}
.name{font-weight:600}
.cnt{font-size:30px;font-weight:700;font-variant-numeric:tabular-nums}
.cnt small{font-size:14px;color:var(--muted);font-weight:400}
.btns{display:flex;gap:8px;margin:10px 0}
button{font:inherit;border:1px solid var(--line);background:var(--bg);color:var(--fg);border-radius:10px;padding:10px 0;flex:1;min-height:44px;cursor:pointer}
button.main{background:var(--accent);border-color:var(--accent);color:#fff;font-weight:600}
button.ghost{flex:0 0 auto;padding:10px 14px}
.goal{display:flex;align-items:center;gap:8px;color:var(--muted);font-size:14px;margin-top:8px}
input{font:inherit;background:var(--bg);color:var(--fg);border:1px solid var(--line);border-radius:8px;padding:8px;min-width:0}
.goal input{width:72px}
.add{display:grid;grid-template-columns:1fr 70px 80px;gap:8px;margin-top:10px}
.add button{grid-column:1/-1}
h2{font-size:17px;margin:20px 0 8px}
.hist{display:flex;align-items:flex-end;gap:6px;height:110px;background:var(--card);border:1px solid var(--line);border-radius:14px;padding:12px}
.hist div{flex:1;display:flex;flex-direction:column;justify-content:flex-end;align-items:center;height:100%;font-size:11px;color:var(--muted)}
.hist b{display:block;width:100%;background:var(--accent);border-radius:4px 4px 0 0;min-height:2px}
.hist b.full{background:var(--ok)}
.foot{color:var(--muted);font-size:12px;margin:16px 0 8px}
.rm{flex:0 0 auto;padding:4px 10px;min-height:32px}
</style>
</head>
<body>
<h1>Трекер вправ</h1>
<div class="sub" id="date"></div>
<div class="total"><div class="row"><span>Прогрес за день</span><b id="pct">0%</b></div><div class="bar" style="margin-top:8px"><i id="pbar"></i></div></div>
<div id="list"></div>
<div class="card"><div class="name">Додати свою вправу</div>
<div class="add"><input id="nn" placeholder="Назва"><input id="ng" type="number" min="1" placeholder="Ціль"><input id="nu" placeholder="Одиниця">
<button class="main" id="addb">Додати</button></div></div>
<h2>Останні 7 днів</h2>
<div class="hist" id="hist"></div>
<div class="foot">Дані зберігаються в цьому браузері на цьому пристрої. Цілі можна змінювати в кожній картці.</div>
<button id="reset">Скинути лічильники сьогодні</button>
<script>
var KEY="trk-v1";
var DEF=[
{id:"push",name:"Віджимання на кулаках",goal:30,step:5,unit:"разів"},
{id:"squat",name:"Присідання",goal:30,step:5,unit:"разів"},
{id:"abs",name:"Прес (верхній і нижній)",goal:20,step:5,unit:"разів"},
{id:"plank",name:"Планка",goal:60,step:10,unit:"с",timer:true},
{id:"shadow",name:"Бій з тінню",goal:4,step:1,unit:"раундів"},
{id:"kick",name:"Удари ногами",goal:40,step:10,unit:"разів"}];
var S=null,run=null,tick=null;
function load(){try{S=JSON.parse(localStorage.getItem(KEY))}catch(e){S=null}
if(!S||!S.ex){S={ex:JSON.parse(JSON.stringify(DEF)),days:{}}}}
function save(){try{localStorage.setItem(KEY,JSON.stringify(S))}catch(e){}}
function ds(d){d=d||new Date();var m=d.getMonth()+1,x=d.getDate();return d.getFullYear()+"-"+(m<10?"0":"")+m+"-"+(x<10?"0":"")+x}
function day(k){k=k||ds();if(!S.days[k])S.days[k]={};return S.days[k]}
function ratio(k){var d=S.days[k]||{},s=0;S.ex.forEach(function(e){s+=Math.min((d[e.id]||0)/e.goal,1)});return S.ex.length?s/S.ex.length:0}
function add(id,n){var d=day();d[id]=Math.max(0,(d[id]||0)+n);save();render()}
function render(){
var d=day(),h="";
document.getElementById("date").textContent=new Date().toLocaleDateString("uk-UA",{weekday:"long",day:"numeric",month:"long"});
S.ex.forEach(function(e){
var c=d[e.id]||0,p=Math.min(c/e.goal*100,100),live=run&&run.id===e.id;
h+='<div class="card"><div class="row"><span class="name">'+esc(e.name)+'</span>'+(e.custom?'<button class="rm ghost" data-rm="'+e.id+'">×</button>':'')+'</div>'
+'<div class="cnt">'+c+' <small>/ '+e.goal+' '+esc(e.unit)+'</small></div>'
+'<div class="bar"><i class="'+(c>=e.goal?"done":"")+'" style="width:'+p+'%"></i></div><div class="btns">';
if(e.timer){h+='<button class="main" data-t="'+e.id+'" id="tb">'+(live?"Стоп":"Старт таймер")+'</button>'}
h+='<button data-a="'+e.id+'" data-n="-1">−1</button><button data-a="'+e.id+'" data-n="'+e.step+'">+'+e.step+'</button>'+(e.timer?'':'<button class="main" data-a="'+e.id+'" data-n="1">+1</button>')+'</div>'
+'<div class="goal">Ціль: <input type="number" min="1" value="'+e.goal+'" data-g="'+e.id+'"></div></div>'});
document.getElementById("list").innerHTML=h;
var r=ratio(ds()),pc=Math.round(r*100);
document.getElementById("pct").textContent=pc+"%";
var pb=document.getElementById("pbar");pb.style.width=pc+"%";pb.className=pc>=100?"done":"";
var hh="",i,t,k,v;
for(i=6;i>=0;i--){t=new Date();t.setDate(t.getDate()-i);k=ds(t);v=Math.round(ratio(k)*100);
hh+='<div><span>'+v+'</span><b class="'+(v>=100?"full":"")+'" style="height:'+Math.max(v*0.75,2)+'px"></b><span>'+t.toLocaleDateString("uk-UA",{weekday:"short"})+'</span></div>'}
document.getElementById("hist").innerHTML=hh}
function esc(s){return String(s).replace(/[&<>"]/g,function(c){return{"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;"}[c]})}
document.addEventListener("click",function(ev){var b=ev.target.closest("button");if(!b)return;
if(b.dataset.a){add(b.dataset.a,parseInt(b.dataset.n,10))}
else if(b.dataset.t){
if(run){var s=Math.round((Date.now()-run.start)/1000),id=run.id;run=null;clearInterval(tick);add(id,s)}
else{run={id:b.dataset.t,start:Date.now()};render();tick=setInterval(function(){var x=document.getElementById("tb");if(x&&run)x.textContent="Стоп · "+Math.round((Date.now()-run.start)/1000)+" с"},500)}}
else if(b.dataset.rm){S.ex=S.ex.filter(function(e){return e.id!==b.dataset.rm});save();render()}
else if(b.id==="addb"){var n=document.getElementById("nn").value.trim(),g=parseInt(document.getElementById("ng").value,10),u=document.getElementById("nu").value.trim()||"разів";
if(n&&g>0){S.ex.push({id:"c"+Date.now(),name:n,goal:g,step:Math.max(1,Math.round(g/6)),unit:u,custom:true});save();
document.getElementById("nn").value="";document.getElementById("ng").value="";document.getElementById("nu").value="";render()}}
else if(b.id==="reset"){S.days[ds()]={};save();render()}});
document.addEventListener("change",function(ev){var t=ev.target;if(t.dataset&&t.dataset.g){var v=parseInt(t.value,10);
S.ex.forEach(function(e){if(e.id===t.dataset.g&&v>0)e.goal=v});save();render()}});
load();render();
</script>
</body>
</html>
# TrenerTracker-2