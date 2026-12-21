<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>BeatLab - Online Audio Studio</title>
<style>
:root{--bg:#0e0f14;--card:#171923;--card2:#1f2230;--line:#2b2f42;--txt:#eef0f6;--mut:#8b90a7;--acc:#7c5cff;--acc2:#27d3a2;--red:#ff5c6c;--yel:#ffc857;}
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
body{margin:0;background:var(--bg);color:var(--txt);font-family:system-ui,Segoe UI,Roboto,sans-serif;}
header{display:flex;align-items:center;justify-content:space-between;padding:14px 16px;border-bottom:1px solid var(--line);position:sticky;top:0;background:var(--bg);z-index:20}
.logo{font-weight:800;font-size:20px;letter-spacing:.5px}.logo span{color:var(--acc)}
nav a{color:var(--mut);margin-left:14px;font-size:14px;text-decoration:none}
.hero{text-align:center;padding:28px 16px 12px}
.hero h2{margin:0 0 6px;font-size:24px}.hero p{margin:0;color:var(--mut);font-size:14px}
.drop{margin:14px auto;max-width:560px;border:2px dashed var(--acc);border-radius:16px;padding:26px 16px;text-align:center;background:var(--card);}
.drop b{display:block;font-size:17px;margin-bottom:6px}
btn,button{font-family:inherit}
button{background:var(--acc);color:#fff;border:0;border-radius:10px;padding:11px 14px;font-size:15px;font-weight:600;margin:3px}
button.sec{background:var(--card2);border:1px solid var(--line)}
button.green{background:var(--acc2);color:#04231a}
button.red{background:var(--red)}
button.on{background:var(--yel);color:#222}
button:disabled{opacity:.4}
main{max-width:1100px;margin:0 auto;padding:0 12px 90px}
.panel{background:var(--card);border:1px solid var(--line);border-radius:14px;padding:12px;margin:12px 0}
.panel h3{margin:0 0 8px;font-size:15px;color:var(--mut);text-transform:uppercase;letter-spacing:1px}
.row{display:flex;align-items:center;gap:8px;flex-wrap:wrap}
.seek{width:100%;margin-top:8px}
input[type=range]{accent-color:var(--acc);width:100%}
.time{font-variant-numeric:tabular-nums;color:var(--mut);font-size:14px}
.songs{display:flex;gap:8px;flex-wrap:wrap}
.chip{background:var(--card2);border:1px solid var(--line);border-radius:20px;padding:6px 12px;font-size:13px}
#tl{position:relative;overflow-x:auto;border-radius:10px;background:#0b0c11;border:1px solid var(--line);touch-action:pan-x pan-y}
#tlInner{position:relative}
.tr{position:relative;height:64px;border-bottom:1px solid #181a25}
.trlabel{position:sticky;left:0;z-index:5;width:120px;height:64px;background:#12141c;border-right:1px solid var(--line);padding:6px;font-size:12px;float:left}
.trlabel b{display:block;font-size:13px}
.lane{position:absolute;left:120px;top:0;right:0;height:64px}
.clip{position:absolute;top:6px;height:52px;border-radius:8px;overflow:hidden;border:2px solid transparent;opacity:.95}
.clip.sel{border-color:#fff}
.clip canvas{width:100%;height:100%;display:block}
.clip .nm{position:absolute;left:4px;top:1px;font-size:10px;color:#fff;text-shadow:0 0 3px #000;pointer-events:none}
.clip .mt{position:absolute;top:0;bottom:0;background:rgba(255,92,108,.55);pointer-events:none}
#playhead{position:absolute;top:0;bottom:0;width:2px;background:var(--red);z-index:8;pointer-events:none}
#rangeSel{position:absolute;top:0;bottom:0;background:rgba(124,92,255,.25);border-left:2px solid var(--acc);border-right:2px solid var(--acc);z-index:6;pointer-events:none;display:none}
.ruler{height:22px;position:relative;background:#12141c;border-bottom:1px solid var(--line);margin-left:120px;cursor:pointer}
.ruler span{position:absolute;top:4px;font-size:10px;color:var(--mut);transform:translateX(-50%)}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(250px,1fr));gap:12px}
.ctl label{display:flex;justify-content:space-between;font-size:13px;color:var(--mut);margin-top:8px}
.hint{color:var(--mut);font-size:12px;margin-top:6px;line-height:1.5}
#toast{position:fixed;left:50%;bottom:20px;transform:translateX(-50%);background:var(--card2);border:1px solid var(--acc);padding:10px 16px;border-radius:10px;font-size:14px;display:none;z-index:50}
footer{text-align:center;color:var(--mut);font-size:12px;padding:20px}
.how{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:10px}
.how div{background:var(--card2);border-radius:10px;padding:10px;font-size:13px;color:var(--mut)}
.how b{color:var(--txt);display:block;margin-bottom:4px}
.dl{position:fixed;right:12px;bottom:12px;z-index:30;box-shadow:0 4px 14px #0008;font-size:16px;padding:14px 18px}
</style>
</head>
<body>
<header>
  <div class="logo">Beat<span>Lab</span></div>
  <nav><a href="#studio">Studio</a><a href="#how">How it works</a></nav>
</header>

<main>
<section class="hero">
  <h2>Mix, cut and remix your music</h2>
  <p>Upload songs, split them into tracks, then combine the bass of one song with the vocals of another.</p>
</section>

<div class="drop">
  <b>Upload your music</b>
  <input type="file" id="file" accept="audio/*" multiple style="display:none">
  <button class="green" id="pick">Choose song(s)</button>
  <div class="hint">You can add more songs any time. Each song gets its own Bass, Drums, Vocals, Guitar, Piano and Other tracks.</div>
  <div class="songs" id="songs" style="justify-content:center;margin-top:8px"></div>
</div>

<section id="studio">
<div class="panel">
  <div class="row">
    <button id="play" class="green">Play</button>
    <button id="pause" class="sec">Pause</button>
    <button id="stop" class="sec">Stop</button>
    <span class="time" id="time">0:00 / 0:00</span>
  </div>
  <input type="range" id="seek" class="seek" min="0" max="1000" value="0">
</div>

<div class="panel">
  <h3>Timeline</h3>
  <div class="row">
    <button class="sec" id="zoomIn">Zoom +</button>
    <button class="sec" id="zoomOut">Zoom -</button>
    <button class="sec" id="selMode">Select part: Off</button>
  </div>
  <div id="tl"><div id="tlInner">
    <div class="ruler" id="ruler"></div>
    <div id="trackArea"></div>
    <div id="rangeSel"></div>
    <div id="playhead"></div>
  </div></div>
  <div class="hint">Tap a clip to select it, then drag it to move. Tap the ruler to jump to that time. Turn on Select part, then drag across the timeline to pick a section.</div>
</div>

<div class="panel">
  <h3>Edit</h3>
  <div class="row">
    <button id="bCut" class="sec">Cut</button>
    <button id="bCopy" class="sec">Copy</button>
    <button id="bPaste" class="sec">Paste at playhead</button>
    <button id="bDel" class="red">Delete</button>
    <button id="bSplit" class="sec">Split at playhead</button>
    <button id="bMutePart" class="sec">Mute selected part</button>
    <button id="bUnmutePart" class="sec">Unmute part</button>
    <button id="bUndo" class="sec">Undo</button>
  </div>
  <div class="hint" id="selInfo">Nothing selected.</div>
</div>

<div class="grid">
  <div class="panel ctl">
    <h3>Selected clip</h3>
    <label>Volume <span id="vv">100%</span></label><input type="range" id="cVol" min="0" max="200" value="100">
    <label>Speed <span id="sv">1.00x</span></label><input type="range" id="cSpeed" min="0.5" max="2" step="0.05" value="1">
    <label>Pitch <span id="pv">0</span></label><input type="range" id="cPitch" min="-12" max="12" step="1" value="0">
    <div class="hint">Pitch below 0 makes a voice deeper. Above 0 makes it thinner. Changes apply to the selected clip.</div>
  </div>
  <div class="panel ctl">
    <h3>Beat maker</h3>
    <label>BPM <span id="bv">100</span></label><input type="range" id="bpm" min="60" max="200" value="100">
    <div class="row">
      <button id="addBeat" class="sec">Add beat track</button>
      <button id="dblBeat" class="sec">Double: Off</button>
    </div>
    <div class="hint">Adds a new Beat track the length of your project. Double puts two beats where there was one.</div>
  </div>
</div>

<div class="panel">
  <h3>Download</h3>
  <div class="row">
    <button id="export" class="green">Download WAV</button>
    <span class="hint" id="exInfo">Exports everything you hear, with all edits.</span>
  </div>
</div>
</section>

<section id="how" class="panel">
  <h3>How it works</h3>
  <div class="how">
    <div><b>1. Upload</b>Add one or more songs.</div>
    <div><b>2. Mix</b>Move clips between songs. Bass from one, vocals from another.</div>
    <div><b>3. Edit</b>Cut, copy, paste, delete, mute a part.</div>
    <div><b>4. Download</b>Save your mix as a WAV file.</div>
  </div>
  <div class="hint">Note: tracks are a rough frequency split for now. Real AI separation will be added with Colab.</div>
</section>
</main>

<button class="green dl" id="dlFloat">Download</button>
<div id="toast"></div>
<footer>BeatLab - made with Web Audio. Runs fully in your browser.</footer>

<script>
const PPS_BASE = 40; let pps = PPS_BASE;
const PARTS = ['Bass','Drums','Vocals','Guitar','Piano','Other'];
const BANDS = {Bass:[20,200],Drums:[200,500],Vocals:[500,2000],Guitar:[2000,4000],Piano:[4000,8000],Other:[8000,20000]};
const COLORS = ['#7c5cff','#27d3a2','#ff8a5c','#4cc9f0','#ffc857','#ff5c6c','#b388ff','#80ed99'];
let ctx, songs = [], tracks = [], clips = [], sel = null, clipboard = null, history = [];
let playing = false, startCtx = 0, startPos = 0, pausedAt = 0, nodes = [], raf = null;
let range = null, selMode = false, dblBeat = false, idc = 1;
const $ = id => document.getElementById(id);
function toast(m){const t=$('toast');t.textContent=m;t.style.display='block';clearTimeout(toast.h);toast.h=setTimeout(()=>t.style.display='none',2200);}
function fmt(s){s=Math.max(0,s);const m=Math.floor(s/60);return m+':'+String(Math.floor(s%60)).padStart(2,'0');}
function total(){let e=0;clips.forEach(c=>{e=Math.max(e,c.start+c.dur());});return Math.max(e,10);}

// clip model: {id,trackId,song,part,buf,start,offset,len,vol,speed,pitch,mutes:[[a,b]]}  times in seconds, offset/len in source seconds
function cdur(c){return c.len/c.speed;}
ClipDur = null;
function mkClip(o){const c=Object.assign({id:idc++,vol:1,speed:1,pitch:0,mutes:[],offset:0},o);c.dur=()=>c.len/c.speed;return c;}

function snap(){history.push(JSON.stringify(clips.map(c=>({...c,buf:undefined,songId:c.song.id}))));if(history.length>40)history.shift();}
function undo(){
  if(!history.length){toast('Nothing to undo');return;}
  const arr=JSON.parse(history.pop());
  clips=arr.map(o=>{const song=songs.find(s=>s.id===o.songId);return mkClip({...o,song,buf:song?song.buf:o.buf});}).filter(c=>c.song||c.beat);
  sel=null;render();toast('Undone');
}

function ensureTracks(){
  // one track per song+part, named SongName - Part
  tracks=[];
  songs.forEach(s=>PARTS.forEach(p=>tracks.push({id:s.id+'_'+p,label:s.name,part:p,song:s})));
  if(clips.some(c=>c.beat))tracks.push({id:'beat',label:'Beat',part:'Beat',song:null});
}

async function addFiles(files){
  ctx=ctx||new (window.AudioContext||window.webkitAudioContext)();
  for(const f of files){
    try{
      toast('Loading '+f.name+'...');
      const buf=await ctx.decodeAudioData(await f.arrayBuffer());
      const s={id:'s'+(songs.length+1),name:f.name.replace(/\.[^.]+$/,'').slice(0,24),buf,color:COLORS[songs.length%COLORS.length]};
      songs.push(s);
      snap();
      PARTS.forEach(p=>clips.push(mkClip({trackId:s.id+'_'+p,song:s,part:p,buf,start:0,offset:0,len:buf.duration})));
    }catch(e){toast('Could not read '+f.name);}
  }
  ensureTracks();render();toast('Loaded');
}
$('pick').onclick=()=>$('file').click();
$('file').onchange=e=>{if(e.target.files.length)addFiles([...e.target.files]);e.target.value='';};

function wavePeaks(c,w){
  const out=new Float32Array(w);if(!c.buf)return out;const d=c.buf.getChannelData(0),sr=c.buf.sampleRate;
  const s0=Math.floor(c.offset*sr),n=Math.floor(c.len*sr),step=Math.max(1,Math.floor(n/w));
  for(let x=0;x<w;x++){let m=0;const b=s0+x*step;for(let i=0;i<step;i+=Math.max(1,Math.floor(step/12))){const v=Math.abs(d[b+i]||0);if(v>m)m=v;}out[x]=m;}
  return out;
}

function render(){
  const T=total(),W=Math.ceil(T*pps)+60;
  $('tlInner').style.width=(W+120)+'px';
  // ruler
  const r=$('ruler');r.innerHTML='';r.style.width=W+'px';
  const stepS=pps>=60?5:pps>=30?10:20;
  for(let t=0;t<=T+1;t+=stepS){const sp=document.createElement('span');sp.style.left=(t*pps)+'px';sp.textContent=fmt(t);r.appendChild(sp);}
  const area=$('trackArea');area.innerHTML='';
  tracks.forEach(tr=>{
    const row=document.createElement('div');row.className='tr';
    row.innerHTML='<div class="trlabel"><b>'+tr.part+'</b>'+tr.label+'</div><div class="lane" data-t="'+tr.id+'" style="width:'+W+'px"></div>';
    const lane=row.querySelector('.lane');
    clips.filter(c=>c.trackId===tr.id).forEach(c=>{
      const el=document.createElement('div');el.className='clip'+(sel===c.id?' sel':'');
      const w=Math.max(4,Math.floor(c.dur()*pps));el.style.left=(c.start*pps)+'px';el.style.width=w+'px';
      el.style.background=(c.song?c.song.color:'#555')+'44';
      const cv=document.createElement('canvas');cv.width=Math.min(w,3000);cv.height=52;
      const g=cv.getContext('2d');g.fillStyle=c.song?c.song.color:'#ffc857';
      if(c.beat){for(let x=0;x<cv.width;x+=Math.max(6,Math.floor(60/c.bpm*pps/(c.dbl?2:1)))){g.fillRect(x,8,3,36);}}
      else{const pk=wavePeaks(c,cv.width);for(let x=0;x<cv.width;x++){const h=pk[x]*50;g.fillRect(x,26-h/2,1,Math.max(1,h));}}
      el.appendChild(cv);
      const nm=document.createElement('div');nm.className='nm';nm.textContent=c.song?c.song.name:'Beat';el.appendChild(nm);
      c.mutes.forEach(m=>{const d=document.createElement('div');d.className='mt';d.style.left=((m[0]-c.start)*pps)+'px';d.style.width=((m[1]-m[0])*pps)+'px';el.appendChild(d);});
      attachDrag(el,c);lane.appendChild(el);
    });
    area.appendChild(row);
  });
  updateInfo();updatePlayhead();
  $('songs').innerHTML=songs.map(s=>'<span class="chip" style="border-color:'+s.color+'">'+s.name+'</span>').join('');
}

function attachDrag(el,c){
  let sx=0,ox=0,drag=false,moved=false;
  const down=e=>{
    if(selMode)return;
    const p=e.touches?e.touches[0]:e;sx=p.clientX;ox=c.start;drag=true;moved=false;sel=c.id;
    [...document.querySelectorAll('.clip')].forEach(x=>x.classList.remove('sel'));el.classList.add('sel');updateInfo();syncCtl();
  };
  const move=e=>{
    if(!drag)return;const p=e.touches?e.touches[0]:e;const dx=(p.clientX-sx)/pps;
    if(Math.abs(dx)>0.05&&!moved){moved=true;snap();}
    if(moved){c.start=Math.max(0,ox+dx);el.style.left=(c.start*pps)+'px';if(e.cancelable)e.preventDefault();}
  };
  const up=()=>{if(drag&&moved){render();}drag=false;};
  el.addEventListener('mousedown',down);el.addEventListener('touchstart',down,{passive:true});
  window.addEventListener('mousemove',move);window.addEventListener('touchmove',move,{passive:false});
  window.addEventListener('mouseup',up);window.addEventListener('touchend',up);
}

function getSel(){return clips.find(c=>c.id===sel);}
function updateInfo(){
  const c=getSel(),b=[];
  if(c)b.push('Selected: '+(c.song?c.song.name:'Beat')+' / '+c.part+' ('+fmt(c.start)+' to '+fmt(c.start+c.dur())+')');
  else b.push('Nothing selected.');
  if(range)b.push('Part: '+fmt(range[0])+' to '+fmt(range[1]));
  $('selInfo').textContent=b.join('   |   ');
}
function syncCtl(){
  const c=getSel();if(!c)return;
  $('cVol').value=c.vol*100;$('vv').textContent=Math.round(c.vol*100)+'%';
  $('cSpeed').value=c.speed;$('sv').textContent=c.speed.toFixed(2)+'x';
  $('cPitch').value=c.pitch;$('pv').textContent=c.pitch;
}
$('cVol').oninput=e=>{const c=getSel();if(!c)return toast('Select a clip first');c.vol=e.target.value/100;$('vv').textContent=e.target.value+'%';};
$('cSpeed').onchange=e=>{const c=getSel();if(!c)return toast('Select a clip first');snap();c.speed=parseFloat(e.target.value);render();};
$('cSpeed').oninput=e=>{$('sv').textContent=parseFloat(e.target.value).toFixed(2)+'x';};
$('cPitch').oninput=e=>{const c=getSel();if(!c)return toast('Select a clip first');c.pitch=parseInt(e.target.value);$('pv').textContent=e.target.value;};
$('bpm').oninput=e=>$('bv').textContent=e.target.value;

// range select on timeline
let rs=null;
function xToTime(clientX){const tl=$('tl');const rect=tl.getBoundingClientRect();return Math.max(0,(clientX-rect.left+tl.scrollLeft-120)/pps);}
const tl=$('tl');
function rdown(e){if(!selMode)return;const p=e.touches?e.touches[0]:e;rs=xToTime(p.clientX);range=[rs,rs];drawRange();if(e.cancelable)e.preventDefault();}
function rmove(e){if(!selMode||rs===null)return;const p=e.touches?e.touches[0]:e;const t=xToTime(p.clientX);range=[Math.min(rs,t),Math.max(rs,t)];drawRange();if(e.cancelable)e.preventDefault();}
function rup(){rs=null;updateInfo();}
tl.addEventListener('mousedown',rdown);tl.addEventListener('touchstart',rdown,{passive:false});
window.addEventListener('mousemove',rmove);window.addEventListener('touchmove',rmove,{passive:false});
window.addEventListener('mouseup',rup);window.addEventListener('touchend',rup);
function drawRange(){const r=$('rangeSel');if(!range||range[1]-range[0]<0.02){r.style.display='none';return;}r.style.display='block';r.style.left=(120+range[0]*pps)+'px';r.style.width=((range[1]-range[0])*pps)+'px';}
$('selMode').onclick=()=>{selMode=!selMode;$('selMode').textContent='Select part: '+(selMode?'On':'Off');$('selMode').className=selMode?'on':'sec';if(!selMode){range=null;drawRange();}updateInfo();};
$('ruler').onclick=e=>{const rect=$('ruler').getBoundingClientRect();seekTo((e.clientX-rect.left)/pps);};

// editing
function splitClip(c,t){
  if(t<=c.start+0.02||t>=c.start+c.dur()-0.02)return null;
  const k=(t-c.start)*c.speed;
  const b=mkClip({...c,id:undefined,start:t,offset:c.offset+k,len:c.len-k,mutes:c.mutes.filter(m=>m[0]>=t)});
  c.len=k;c.mutes=c.mutes.filter(m=>m[1]<=t);return b;
}
function trimToRange(list,a,b){
  // cut the clips in list to [a,b]; return the clips fully inside
  const out=[];
  list.forEach(c=>{
    let mid=c;const e=c.start+c.dur();
    if(e<=a||c.start>=b){return;}
    if(c.start<a){mid=splitClip(c,a);if(mid)clips.push(mid);}
    if(mid&&mid.start+mid.dur()>b){const tail=splitClip(mid,b);if(tail)clips.push(tail);}
    if(mid)out.push(mid);
  });
  return out;
}
function targets(){
  if(range&&range[1]-range[0]>0.02){
    const c=getSel();return {a:range[0],b:range[1],list:c?[c]:clips.slice()};
  }
  const c=getSel();if(!c)return null;return {a:c.start,b:c.start+c.dur(),list:[c]};
}
$('bSplit').onclick=()=>{const c=getSel();if(!c)return toast('Select a clip first');snap();const b=splitClip(c,pausedAt||currentPos());if(b){clips.push(b);render();toast('Split');}else toast('Playhead must be inside the clip');};
$('bCopy').onclick=()=>{
  const t=targets();if(!t)return toast('Select a clip or a part first');
  snap();const tmp=trimToRange(t.list.slice(),t.a,t.b);
  clipboard=tmp.map(c=>({...c,rel:c.start-t.a,mutes:c.mutes.slice()}));
  render();toast('Copied');
};
$('bCut').onclick=()=>{
  const t=targets();if(!t)return toast('Select a clip or a part first');
  snap();const tmp=trimToRange(t.list.slice(),t.a,t.b);
  clipboard=tmp.map(c=>({...c,rel:c.start-t.a,mutes:c.mutes.slice()}));
  clips=clips.filter(c=>!tmp.includes(c));sel=null;render();toast('Cut');
};
$('bDel').onclick=()=>{
  const t=targets();if(!t)return toast('Select a clip or a part first');
  snap();const tmp=trimToRange(t.list.slice(),t.a,t.b);
  clips=clips.filter(c=>!tmp.includes(c));sel=null;render();toast('Deleted');
};
$('bPaste').onclick=()=>{
  if(!clipboard)return toast('Nothing copied yet');
  const at=pausedAt||currentPos();snap();
  clipboard.forEach(o=>clips.push(mkClip({...o,id:undefined,start:at+o.rel})));
  render();toast('Pasted at '+fmt(at));
};
$('bMutePart').onclick=()=>{
  if(!range||range[1]-range[0]<0.02)return toast('Turn on Select part and drag first');
  const c=getSel();if(!c)return toast('Select a clip first');
  snap();c.mutes.push([Math.max(range[0],c.start),Math.min(range[1],c.start+c.dur())]);render();toast('Part muted');
};
$('bUnmutePart').onclick=()=>{const c=getSel();if(!c)return toast('Select a clip first');snap();c.mutes=[];render();toast('Mutes cleared');};
$('bUndo').onclick=undo;

// beat
$('dblBeat').onclick=()=>{dblBeat=!dblBeat;$('dblBeat').textContent='Double: '+(dblBeat?'On':'Off');$('dblBeat').className=dblBeat?'on':'sec';};
$('addBeat').onclick=()=>{
  if(!songs.length)return toast('Upload a song first');
  snap();const bpm=parseInt($('bpm').value),T=total(),sr=ctx.sampleRate;
  const buf=ctx.createBuffer(1,Math.ceil(T*sr),sr),d=buf.getChannelData(0),iv=60/bpm;
  const hit=t=>{const s=Math.floor(t*sr);for(let i=0;i<sr*0.1&&s+i<d.length;i++){const k=i/sr;d[s+i]+=Math.sin(2*Math.PI*(120-600*k)*k)*Math.exp(-k*40)*0.9;}};
  for(let t=0;t<T;t+=iv){hit(t);if(dblBeat)hit(t+iv/2);}
  clips=clips.filter(c=>!c.beat);
  clips.push(mkClip({trackId:'beat',beat:true,bpm,dbl:dblBeat,part:'Beat',buf,start:0,offset:0,len:T}));
  ensureTracks();render();toast('Beat track added');
};

// playback
function audible(c,t0){return c;}
function buildGraph(dest,when,from,ctxx){
  const list=[];
  const solo=false;
  clips.forEach(c=>{
    const cs=c.start,ce=c.start+c.dur();if(ce<=from)return;
    const src=ctxx.createBufferSource();src.buffer=c.buf;src.playbackRate.value=c.speed;src.detune.value=c.pitch*100;
    let head=src;
    if(!c.beat){
      const [lo,hi]=BANDS[c.part]||[20,20000];
      const hp=ctxx.createBiquadFilter();hp.type='highpass';hp.frequency.value=lo;
      const lp=ctxx.createBiquadFilter();lp.type='lowpass';lp.frequency.value=hi;
      src.connect(hp);hp.connect(lp);head=lp;
    }
    const g=ctxx.createGain();g.gain.value=c.vol;head.connect(g);g.connect(dest);
    // mutes
    c.mutes.forEach(m=>{
      const a=when+Math.max(0,m[0]-from),b=when+Math.max(0,m[1]-from);
      if(b>when){g.gain.setValueAtTime(0,Math.max(a,when));g.gain.setValueAtTime(c.vol,b);}
    });
    const delay=Math.max(0,cs-from),skip=Math.max(0,from-cs)*c.speed;
    src.start(when+delay,c.offset+skip,Math.max(0.01,c.len-skip));
    list.push(src);
  });
  return list;
}
function currentPos(){return playing?startPos+(ctx.currentTime-startCtx):pausedAt;}
function play(){
  if(!clips.length)return toast('Upload a song first');
  ctx.resume();stopNodes();
  startPos=pausedAt;startCtx=ctx.currentTime+0.05;
  nodes=buildGraph(ctx.destination,startCtx,startPos,ctx);
  playing=true;tick();
}
function stopNodes(){nodes.forEach(n=>{try{n.stop();}catch(e){}});nodes=[];}
$('play').onclick=play;
$('pause').onclick=()=>{if(!playing)return;pausedAt=currentPos();playing=false;stopNodes();};
$('stop').onclick=()=>{playing=false;stopNodes();pausedAt=0;updatePlayhead();};
function seekTo(t){const was=playing;pausedAt=Math.max(0,Math.min(total(),t));if(was){play();}else{updatePlayhead();}}
$('seek').oninput=e=>seekTo(e.target.value/1000*total());
function updatePlayhead(){
  const p=currentPos(),T=total();
  $('playhead').style.left=(120+p*pps)+'px';
  $('time').textContent=fmt(p)+' / '+fmt(T);
  if(document.activeElement!==$('seek'))$('seek').value=Math.min(1000,p/T*1000);
}
function tick(){
  updatePlayhead();
  if(playing){
    if(currentPos()>=total()){playing=false;pausedAt=0;stopNodes();updatePlayhead();return;}
    const t=$('tl'),x=120+currentPos()*pps;if(x>t.scrollLeft+t.clientWidth-40)t.scrollLeft=x-60;
    raf=requestAnimationFrame(tick);
  }
}
$('zoomIn').onclick=()=>{pps=Math.min(160,pps*1.5);render();};
$('zoomOut').onclick=()=>{pps=Math.max(8,pps/1.5);render();};

// export
async function doExport(){
  if(!clips.length)return toast('Upload a song first');
  toast('Preparing your download...');
  const T=total(),sr=44100;
  const off=new OfflineAudioContext(2,Math.ceil(T*sr),sr);
  buildGraph(off.destination,0,0,off);
  const out=await off.startRendering();
  const blob=toWav(out);
  const a=document.createElement('a');a.href=URL.createObjectURL(blob);a.download='my-mix.wav';
  document.body.appendChild(a);a.click();a.remove();
  toast('Downloaded: my-mix.wav');
}
$('export').onclick=doExport;$('dlFloat').onclick=doExport;
function toWav(buf){
  const ch=buf.numberOfChannels,len=buf.length*ch*2+44,ab=new ArrayBuffer(len),v=new DataView(ab);
  const ws=(o,s)=>{for(let i=0;i<s.length;i++)v.setUint8(o+i,s.charCodeAt(i));};
  ws(0,'RIFF');v.setUint32(4,len-8,true);ws(8,'WAVE');ws(12,'fmt ');v.setUint32(16,16,true);v.setUint16(20,1,true);v.setUint16(22,ch,true);
  v.setUint32(24,buf.sampleRate,true);v.setUint32(28,buf.sampleRate*ch*2,true);v.setUint16(32,ch*2,true);v.setUint16(34,16,true);ws(36,'data');v.setUint32(40,len-44,true);
  let o=44;const chd=[];for(let c=0;c<ch;c++)chd.push(buf.getChannelData(c));
  for(let i=0;i<buf.length;i++)for(let c=0;c<ch;c++){const s=Math.max(-1,Math.min(1,chd[c][i]));v.setInt16(o,s<0?s*0x8000:s*0x7FFF,true);o+=2;}
  return new Blob([ab],{type:'audio/wav'});
}
render();
</script>
</body>
</html>
