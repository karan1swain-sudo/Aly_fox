<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="theme-color" content="#000000">
<title>ALY FOX – Turn Your HTML Into Android Apps</title>
<style>
:root{--bg:#000;--card:#111113;--card2:#18181b;--line:#27272a;--tx:#f5f5f5;--mut:#a1a1aa;--or:#ff7a1a;--or2:#ff9a4d;--ok:#22c55e;--bad:#ef4444;--r:20px}
*{box-sizing:border-box;margin:0;-webkit-tap-highlight-color:transparent}
html,body{background:var(--bg);color:var(--tx);font-family:system-ui,-apple-system,"Segoe UI",Roboto,sans-serif;line-height:1.5}
body{min-height:100vh;padding:calc(64px + env(safe-area-inset-top,0px)) 0 calc(78px + env(safe-area-inset-bottom,0px))}
svg.i{width:20px;height:20px;fill:none;stroke:currentColor;stroke-width:2;stroke-linecap:round;stroke-linejoin:round;flex:none}
.top{position:fixed;top:0;left:0;right:0;z-index:20;display:flex;align-items:center;gap:10px;padding:calc(10px + env(safe-area-inset-top,0px)) 16px 10px;background:rgba(0,0,0,.88);backdrop-filter:blur(12px);border-bottom:1px solid var(--line)}
.brand{display:flex;align-items:center;gap:10px;font-weight:800;letter-spacing:.5px;font-size:18px}
.brand small{display:block;font-weight:500;color:var(--mut);font-size:11px;letter-spacing:0}
.nav{position:fixed;bottom:0;left:0;right:0;z-index:20;display:flex;background:rgba(10,10,11,.96);backdrop-filter:blur(12px);border-top:1px solid var(--line);padding:6px 8px calc(6px + env(safe-area-inset-bottom,0px))}
.nav button{flex:1;display:flex;flex-direction:column;align-items:center;gap:2px;background:none;border:0;color:var(--mut);font:600 12px inherit;font-family:inherit;padding:8px 0;border-radius:14px;cursor:pointer}
.nav button.on{color:var(--or)}
main{max-width:760px;margin:0 auto;padding:18px 16px}
.view{display:none}.view.on{display:block;animation:in .25s ease}
@keyframes in{from{opacity:0;transform:translateY(6px)}to{opacity:1;transform:none}}
h1{font-size:26px;line-height:1.2}h2{font-size:18px;margin-bottom:12px}
p.m,.m{color:var(--mut)}
.card{background:var(--card);border:1px solid var(--line);border-radius:var(--r);padding:18px;margin-bottom:14px}
.hero{background:radial-gradient(120% 140% at 100% 0,rgba(255,122,26,.25),transparent 55%),var(--card);border-color:#3a2412}
.btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;background:var(--or);color:#000;border:0;border-radius:14px;padding:14px 20px;font:700 15px inherit;font-family:inherit;cursor:pointer;text-decoration:none;transition:transform .12s,background .2s}
.btn:hover{background:var(--or2)}.btn:active{transform:scale(.97)}
.btn.g{background:transparent;color:var(--tx);border:1px solid var(--line)}
.btn[disabled]{opacity:.45;pointer-events:none}
.btn.w{width:100%}
.stats{display:grid;grid-template-columns:repeat(3,1fr);gap:10px;margin-bottom:14px}
.stat{background:var(--card);border:1px solid var(--line);border-radius:var(--r);padding:14px}
.stat b{display:block;font-size:26px;color:var(--or)}.stat span{font-size:12px;color:var(--mut)}
.row{display:flex;align-items:center;gap:12px;padding:12px 0;border-top:1px solid var(--line)}
.row:first-child{border-top:0}.row .t{flex:1;min-width:0}.row .t b,.row .t span{display:block;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.row .t span{font-size:12px;color:var(--mut)}
.badge{font-size:11px;font-weight:700;padding:3px 9px;border-radius:99px;background:#27272a}
.badge.ready{background:rgba(34,197,94,.15);color:var(--ok)}.badge.failed{background:rgba(239,68,68,.15);color:var(--bad)}.badge.run{background:rgba(255,122,26,.15);color:var(--or)}
.empty{text-align:center;padding:22px 8px;color:var(--mut)}
.steps{display:flex;gap:6px;margin-bottom:16px}
.steps div{flex:1;text-align:center;font-size:12px;font-weight:600;padding:9px 4px;border-radius:12px;background:var(--card);border:1px solid var(--line);color:var(--mut)}
.steps div.on{border-color:var(--or);color:var(--or)}.steps div.done{color:var(--ok)}
.drop{display:block;border:2px dashed #3f3f46;border-radius:var(--r);padding:30px 16px;text-align:center;cursor:pointer;transition:border-color .2s,background .2s}
.drop:hover,.drop.over{border-color:var(--or);background:rgba(255,122,26,.06)}
.drop svg{width:38px;height:38px;color:var(--or);margin-bottom:6px}
input[type=file]{display:none}
label.f{display:block;font-size:13px;font-weight:600;margin:14px 0 6px}
input[type=text],input[type=number],select{width:100%;background:var(--card2);border:1px solid var(--line);color:var(--tx);border-radius:12px;padding:13px;font:16px inherit;font-family:inherit}
input:focus,select:focus,.btn:focus-visible,.nav button:focus-visible{outline:2px solid var(--or);outline-offset:1px}
.g2{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.hint{font-size:12px;color:var(--mut);margin-top:5px}.err{font-size:12px;color:var(--bad);margin-top:5px;min-height:0}
.bar{height:10px;background:var(--card2);border-radius:99px;overflow:hidden;margin:8px 0}
.bar i{display:block;height:100%;width:0;background:linear-gradient(90deg,var(--or),var(--or2));border-radius:99px;transition:width .2s}
.msg{border-radius:14px;padding:12px 14px;font-size:14px;margin-top:12px}
.msg.bad{background:rgba(239,68,68,.12);border:1px solid rgba(239,68,68,.4)}.msg.ok{background:rgba(34,197,94,.12);border:1px solid rgba(34,197,94,.4)}.msg.warn{background:rgba(255,122,26,.1);border:1px solid rgba(255,122,26,.4)}
.stage{display:flex;align-items:center;gap:10px;padding:9px 0;color:var(--mut)}
.stage .d{width:22px;height:22px;border-radius:50%;border:2px solid #3f3f46;display:grid;place-items:center;flex:none}
.stage.on{color:var(--tx)}.stage.on .d{border-color:var(--or);border-top-color:transparent;animation:sp 1s linear infinite}
.stage.done{color:var(--tx)}.stage.done .d{background:var(--ok);border-color:var(--ok);color:#000}.stage.fail .d{background:var(--bad);border-color:var(--bad);color:#000}
.stage .d svg{width:12px;height:12px;stroke-width:3;display:none}.stage.done .d svg,.stage.fail .d svg{display:block}
@keyframes sp{to{transform:rotate(360deg)}}
.phone{width:120px;height:210px;border:3px solid #3f3f46;border-radius:22px;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:8px;text-align:center;font-size:12px;font-weight:700;padding:8px;overflow:hidden;flex:none}
.phone img{width:48px;height:48px;border-radius:12px;object-fit:cover}
.sp{display:flex;gap:16px;align-items:center}
.toast{position:fixed;left:50%;bottom:calc(92px + env(safe-area-inset-bottom,0px));transform:translateX(-50%) translateY(20px);background:#27272a;border:1px solid var(--or);padding:12px 18px;border-radius:14px;font-size:14px;opacity:0;pointer-events:none;transition:.25s;z-index:40;max-width:90%}
.toast.on{opacity:1;transform:translateX(-50%)}
@media(min-width:900px){body{padding-left:230px;padding-bottom:30px}.nav{top:64px;bottom:0;right:auto;width:230px;flex-direction:column;justify-content:flex-start;gap:6px;border-top:0;border-right:1px solid var(--line);padding:16px 12px}.nav button{flex:none;flex-direction:row;gap:12px;font-size:15px;padding:13px 14px;justify-content:flex-start}.toast{bottom:30px}}
@media(prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}}
</style>
</head>
<body>
<svg width="0" height="0" style="position:absolute"><defs>
<symbol id="home" viewBox="0 0 24 24"><path d="M3 11l9-8 9 8v9a1 1 0 0 1-1 1h-5v-6H9v6H4a1 1 0 0 1-1-1z"/></symbol>
<symbol id="plus" viewBox="0 0 24 24"><circle cx="12" cy="12" r="10"/><path d="M12 8v8M8 12h8"/></symbol>
<symbol id="clock" viewBox="0 0 24 24"><circle cx="12" cy="12" r="10"/><path d="M12 6v6l4 2"/></symbol>
<symbol id="up" viewBox="0 0 24 24"><path d="M12 16V4M6 10l6-6 6 6M4 20h16"/></symbol>
<symbol id="ck" viewBox="0 0 24 24"><path d="M5 12l5 5 9-10"/></symbol>
<symbol id="dl" viewBox="0 0 24 24"><path d="M12 4v12M6 12l6 6 6-6M4 21h16"/></symbol>
<symbol id="logo" viewBox="0 0 64 64"><rect width="64" height="64" rx="16" fill="#000" stroke="#ff7a1a" stroke-width="2"/><path d="M10 10l14 9h16l14-9-3 22c0 9-8 16-19 16S13 41 13 32z" fill="#ff7a1a"/><path d="M22 40l10-20 10 20M26 34h12" fill="none" stroke="#000" stroke-width="4.5" stroke-linecap="round" stroke-linejoin="round"/></symbol>
</defs></svg>

<header class="top"><div class="brand"><svg width="38" height="38"><use href="#logo"/></svg><div>ALY FOX<small>Turn Your HTML Into Android Apps</small></div></div></header>

<nav class="nav" aria-label="Main">
<button data-v="dash" class="on"><svg class="i"><use href="#home"/></svg>Dashboard</button>
<button data-v="new"><svg class="i"><use href="#plus"/></svg>New APK</button>
<button data-v="hist"><svg class="i"><use href="#clock"/></svg>History</button>
</nav>

<main>
<!-- DASHBOARD -->
<section class="view on" id="dash">
 <div class="card hero"><h1>Welcome to ALY FOX</h1><p class="m" style="margin:8px 0 16px">Upload your HTML or a ZIP of your website and build a real Android app.</p><button class="btn" data-go="new"><svg class="i"><use href="#plus"/></svg>Create New APK</button></div>
 <div class="stats"><div class="stat"><b id="sTotal">0</b><span>Total builds</span></div><div class="stat"><b id="sOk">0</b><span>Successful</span></div><div class="stat"><b id="sBad">0</b><span>Failed</span></div></div>
 <div class="card"><h2>Recent projects</h2><div id="recent"></div></div>
</section>

<!-- NEW -->
<section class="view" id="new">
 <div class="steps" id="steps"><div class="on">Upload</div><div>Customize</div><div>Build</div></div>

 <div id="p1">
  <div class="card"><h2>Upload your website</h2>
   <label class="drop" id="drop" for="fileIn"><svg class="i"><use href="#up"/></svg><b>Tap to choose a file</b><div class="hint">.html file or .zip (with index.html, CSS, JS, images)<br>Max 50 MB</div></label>
   <input type="file" id="fileIn" accept=".html,.htm,.zip,text/html,application/zip">
   <div id="fInfo" style="display:none">
    <div class="row"><div class="t"><b id="fName"></b><span id="fSize"></span></div><span class="badge" id="fBadge"></span></div>
    <div class="bar"><i id="fBar"></i></div>
   </div>
   <div id="fMsg"></div>
  </div>
  <button class="btn w" id="to2" disabled>Continue</button>
 </div>

 <div id="p2" style="display:none">
  <div class="card"><h2>App details</h2>
   <label class="f" for="appName">Android app name</label><input type="text" id="appName" maxlength="30" placeholder="My Awesome App"><div class="err" id="eName"></div>
   <label class="f" for="pkg">Package name</label><input type="text" id="pkg" maxlength="80" placeholder="com.alyfox.myapp" autocapitalize="none" autocorrect="off" spellcheck="false"><div class="err" id="ePkg"></div>
   <div class="g2"><div><label class="f" for="vName">Version name</label><input type="text" id="vName" value="1.0.0"><div class="err" id="eVn"></div></div>
   <div><label class="f" for="vCode">Version code</label><input type="number" id="vCode" value="1" min="1" max="2100000000"><div class="err" id="eVc"></div></div></div>
   <label class="f" for="iconIn">App icon (PNG or JPG, 512×512 recommended)</label>
   <input type="file" id="iconIn" accept="image/png,image/jpeg"><label class="btn g w" for="iconIn"><svg class="i"><use href="#up"/></svg><span id="iconLbl">Choose icon</span></label><div class="err" id="eIcon"></div>
  </div>
  <div class="card"><h2>Splash screen</h2>
   <div class="sp"><div class="phone" id="phone"><img id="phImg" alt="" style="display:none"><span id="phTxt"></span></div>
   <div style="flex:1;min-width:0">
    <label class="f" style="margin-top:0" for="spBg">Background colour</label><input type="color" id="spBg" value="#000000" style="width:100%;height:44px;border-radius:12px;border:1px solid var(--line);background:var(--card2)">
    <label class="f" for="spTx">Splash text</label><input type="text" id="spTx" maxlength="30" placeholder="Welcome">
   </div></div>
   <div class="g2"><div><label class="f" for="spDur">Duration</label><select id="spDur"><option value="1000">1 second</option><option value="2000" selected>2 seconds</option><option value="3000">3 seconds</option></select></div>
   <div><label class="f" for="spIc">Show icon</label><select id="spIc"><option value="1">Yes</option><option value="0">No</option></select></div></div>
  </div>
  <div class="g2"><button class="btn g" id="back1">Back</button><button class="btn" id="to3">Build APK</button></div>
 </div>

 <div id="p3" style="display:none">
  <div class="card"><h2 id="bTitle">Building your app</h2>
   <div id="stages"></div>
   <div class="bar"><i id="bBar"></i></div>
   <div id="bMsg"></div>
  </div>
  <div class="card" id="result" style="display:none"><h2>Your APK</h2>
   <div class="row"><div class="t"><b id="rName"></b><span id="rMeta"></span></div><span class="badge ready">Build complete</span></div>
   <a class="btn w" id="rDl" style="margin-top:10px" href="#"><svg class="i"><use href="#dl"/></svg>Download APK</a>
  </div>
  <button class="btn g w" id="again" style="display:none">Build another app</button>
 </div>
</section>

<!-- HISTORY -->
<section class="view" id="hist"><div class="card"><h2>Build history</h2><div id="histList"></div></div>
 <p class="hint">Download links expire when the server deletes old builds. Expired builds show as unavailable.</p></section>
</main>
<div class="toast" id="toast" role="status"></div>

<script>
"use strict";
/* ===== CONFIG: set API_BASE to your deployed backend URL (e.g. https://aly-fox-api.onrender.com). Leave empty until backend is live. ===== */
const CONFIG={API_BASE:"",MAX_BYTES:50*1024*1024,MAX_HTML:10*1024*1024,MAX_ENTRIES:3000,MAX_UNZIPPED:300*1024*1024,POLL_MS:2500,RETENTION_HOURS:24};
const BLOCKED=/\.(exe|apk|aab|dex|so|jar|sh|bat|cmd|msi|dll|php|py|rb|pl|scr|com)$/i;
const STAGES=[["uploading","Uploading Files"],["preparing","Preparing Android Project"],["building","Building APK"],["signing","Signing APK"],["ready","APK Ready"]];
const $=id=>document.getElementById(id);
const store={get(){try{return JSON.parse(localStorage.getItem("alyfox_builds")||"[]")}catch(e){return[]}},set(v){try{localStorage.setItem("alyfox_builds",JSON.stringify(v.slice(0,50)))}catch(e){}}};
let upload=null,iconFile=null,building=false;

const fmt=b=>b<1024?b+" B":b<1048576?(b/1024).toFixed(1)+" KB":(b/1048576).toFixed(1)+" MB";
function toast(t){const e=$("toast");e.textContent=t;e.classList.add("on");clearTimeout(toast.t);toast.t=setTimeout(()=>e.classList.remove("on"),3200)}
function esc(s){const d=document.createElement("div");d.textContent=s;return d.innerHTML}
function show(v){document.querySelectorAll(".view").forEach(x=>x.classList.toggle("on",x.id===v));document.querySelectorAll(".nav button").forEach(b=>b.classList.toggle("on",b.dataset.v===v));if(v==="dash"||v==="hist")render();scrollTo(0,0)}
document.querySelectorAll(".nav button").forEach(b=>b.onclick=()=>show(b.dataset.v));
document.querySelectorAll("[data-go]").forEach(b=>b.onclick=()=>show(b.dataset.go));

/* ===== Render dashboard + history ===== */
function item(b){
 const cls=b.status==="ready"?"ready":b.status==="failed"?"failed":"run";
 const lbl=b.status==="ready"?"Ready":b.status==="failed"?"Failed":"In progress";
 const exp=b.status==="ready"&&(Date.now()-b.createdAt>CONFIG.RETENTION_HOURS*3600e3);
 const dl=b.status==="ready"&&b.downloadUrl&&!exp?`<a class="btn" style="padding:9px 12px" href="${esc(b.downloadUrl)}" aria-label="Download ${esc(b.appName)}"><svg class="i"><use href="#dl"/></svg></a>`:(exp?'<span class="m" style="font-size:12px">Expired</span>':"");
 return `<div class="row"><div class="t"><b>${esc(b.appName)}</b><span>${esc(b.pkg)} · v${esc(b.versionName)} · ${new Date(b.createdAt).toLocaleString()}</span></div><span class="badge ${cls}">${lbl}</span>${dl}</div>`}
function render(){
 const l=store.get();$("sTotal").textContent=l.length;$("sOk").textContent=l.filter(x=>x.status==="ready").length;$("sBad").textContent=l.filter(x=>x.status==="failed").length;
 const empty='<div class="empty">No builds yet. Tap “Create New APK” to start.</div>';
 $("recent").innerHTML=l.length?l.slice(0,3).map(item).join(""):empty;
 $("histList").innerHTML=l.length?l.map(item).join(""):empty}

/* ===== Upload + validation ===== */
const fileIn=$("fileIn"),drop=$("drop");
["dragover","dragenter"].forEach(e=>drop.addEventListener(e,ev=>{ev.preventDefault();drop.classList.add("over")}));
["dragleave","drop"].forEach(e=>drop.addEventListener(e,ev=>{ev.preventDefault();drop.classList.remove("over")}));
drop.addEventListener("drop",ev=>{if(ev.dataTransfer.files[0])handleFile(ev.dataTransfer.files[0])});
fileIn.onchange=()=>fileIn.files[0]&&handleFile(fileIn.files[0]);

function readBuf(file,onp){return new Promise((res,rej)=>{const r=new FileReader();r.onprogress=e=>e.lengthComputable&&onp(e.loaded/e.total);r.onload=()=>res(r.result);r.onerror=()=>rej(new Error("Could not read the file."));r.readAsArrayBuffer(file)})}
function setMsg(kind,html){$("fMsg").innerHTML=html?`<div class="msg ${kind}">${html}</div>`:""}

async function handleFile(file){
 upload=null;$("to2").disabled=true;setMsg("","");
 $("fInfo").style.display="block";$("fName").textContent=file.name;$("fSize").textContent=fmt(file.size);$("fBar").style.width="0";$("fBadge").className="badge run";$("fBadge").textContent="Checking";
 const fail=m=>{$("fBadge").className="badge failed";$("fBadge").textContent="Rejected";setMsg("bad",esc(m))};
 const ext=(file.name.split(".").pop()||"").toLowerCase();
 if(!["html","htm","zip"].includes(ext))return fail("Unsupported file type. Upload a .html, .htm or .zip file.");
 if(file.size===0)return fail("This file is empty.");
 if(file.size>CONFIG.MAX_BYTES)return fail(`File is too large (${fmt(file.size)}). The limit is ${fmt(CONFIG.MAX_BYTES)}.`);
 let buf;try{buf=await readBuf(file,p=>$("fBar").style.width=Math.round(p*100)+"%")}catch(e){return fail(e.message)}
 $("fBar").style.width="100%";
 const res=ext==="zip"?checkZip(buf):checkHtml(buf,file.size);
 if(!res.ok)return fail(res.error);
 upload={file,kind:ext==="zip"?"zip":"html"};
 $("fBadge").className="badge ready";$("fBadge").textContent="Valid";
 setMsg(res.warn?"warn":"ok",esc(res.warn||res.info));
 if(!$("appName").value)$("appName").value=file.name.replace(/\.[^.]+$/,"").replace(/[-_]+/g," ").slice(0,30);
 $("to2").disabled=false}

function checkHtml(buf,size){
 if(size>CONFIG.MAX_HTML)return{ok:false,error:"A single HTML file can be up to 10 MB. Use a ZIP for larger sites."};
 const t=new TextDecoder("utf-8",{fatal:false}).decode(buf);
 if(t.includes("\u0000"))return{ok:false,error:"This does not look like a text HTML file."};
 if(!/<\s*(!doctype\s+html|html|body|head|div|script)\b/i.test(t))return{ok:false,error:"No HTML markup found. Check that this is a valid HTML file."};
 const local=/(?:src|href)\s*=\s*["'](?!https?:|data:|#|mailto:|tel:|\/\/|javascript:)([^"']+\.(?:css|js|png|jpe?g|gif|svg|webp|woff2?|ttf|mp4|mp3))["']/ig;
 const found=[...t.matchAll(local)].map(m=>m[1]);
 if(found.length)return{ok:true,warn:`This HTML links to ${found.length} local file(s) (e.g. ${found[0]}). A single HTML file cannot include them. Upload a ZIP with all files so they work in the app.`};
 return{ok:true,info:"HTML file looks good."}}

/* Reads ZIP central directory in the browser (no unzip) to catch problems early. The server repeats all checks. */
function checkZip(buf){
 const v=new DataView(buf),n=buf.byteLength;
 if(n<22||v.getUint32(0,true)!==0x04034b50)return{ok:false,error:"This is not a valid ZIP file."};
 let e=-1;for(let i=n-22;i>=Math.max(0,n-65557);i--){if(v.getUint32(i,true)===0x06054b50){e=i;break}}
 if(e<0)return{ok:false,error:"ZIP is damaged (no directory found)."};
 const count=v.getUint16(e+10,true);let p=v.getUint32(e+16,true);
 if(count===0)return{ok:false,error:"The ZIP is empty."};
 if(count>CONFIG.MAX_ENTRIES)return{ok:false,error:`Too many files in ZIP (${count}). The limit is ${CONFIG.MAX_ENTRIES}.`};
 const dec=new TextDecoder();let total=0,idx=false,seen=0;
 for(let k=0;k<count;k++){
  if(p+46>n||v.getUint32(p,true)!==0x02014b50)return{ok:false,error:"ZIP is damaged (bad directory entry)."};
  const flags=v.getUint16(p+8,true),usz=v.getUint32(p+24,true),nl=v.getUint16(p+28,true),xl=v.getUint16(p+30,true),cl=v.getUint16(p+32,true);
  const name=dec.decode(new Uint8Array(buf,p+46,nl));p+=46+nl+xl+cl;seen++;
  if(flags&1)return{ok:false,error:"Password-protected ZIPs are not supported."};
  if(name.startsWith("/")||/^[a-z]:/i.test(name)||name.includes("\\")||name.split("/").includes(".."))return{ok:false,error:`Unsafe path in ZIP: “${name.slice(0,60)}”. Remove it and try again.`};
  if(BLOCKED.test(name))return{ok:false,error:`Blocked file type in ZIP: “${name.slice(0,60)}”.`};
  total+=usz;if(total>CONFIG.MAX_UNZIPPED)return{ok:false,error:`ZIP expands to more than ${fmt(CONFIG.MAX_UNZIPPED)}.`};
  if(/^([^/]+\/)?index\.html?$/i.test(name))idx=true}
 if(!idx)return{ok:false,error:"No index.html found. Put index.html in the ZIP root (or one top-level folder)."};
 return{ok:true,info:`ZIP looks good: ${seen} files, ${fmt(total)} unzipped.`}}

/* ===== Wizard ===== */
function step(n){["p1","p2","p3"].forEach((id,i)=>$(id).style.display=i===n?"block":"none");[...$("steps").children].forEach((d,i)=>d.className=i<n?"done":i===n?"on":"");scrollTo(0,0)}
$("to2").onclick=()=>step(1);$("back1").onclick=()=>step(0);

/* Icon */
$("iconIn").onchange=()=>{
 const f=$("iconIn").files[0];$("eIcon").textContent="";iconFile=null;$("phImg").style.display="none";if(!f)return;
 if(!["image/png","image/jpeg"].includes(f.type))return $("eIcon").textContent="Icon must be PNG or JPG.";
 if(f.size>2*1048576)return $("eIcon").textContent="Icon must be under 2 MB.";
 const url=URL.createObjectURL(f),im=new Image();
 im.onload=()=>{if(im.width<192||im.height<192){$("eIcon").textContent=`Icon is ${im.width}×${im.height}. Use at least 192×192.`}else if(Math.abs(im.width-im.height)>im.width*0.05){$("eIcon").textContent="Icon should be square."}else{iconFile=f;$("iconLbl").textContent=f.name;$("phImg").src=url;$("phImg").style.display=$("spIc").value==="1"?"block":"none"}};
 im.onerror=()=>$("eIcon").textContent="Could not read this image.";im.src=url};
function splash(){const p=$("phone"),c=$("spBg").value;p.style.background=c;const l=parseInt(c.slice(1,3),16)*.3+parseInt(c.slice(3,5),16)*.59+parseInt(c.slice(5,7),16)*.11;p.style.color=l>140?"#000":"#fff";$("phTxt").textContent=$("spTx").value||$("appName").value||"ALY FOX";$("phImg").style.display=(iconFile&&$("spIc").value==="1")?"block":"none"}
["spBg","spTx","spIc","appName"].forEach(i=>$(i).addEventListener("input",splash));splash();

function validateForm(){
 const e={eName:"",ePkg:"",eVn:"",eVc:""};const name=$("appName").value.trim(),pkg=$("pkg").value.trim(),vn=$("vName").value.trim(),vc=Number($("vCode").value);
 if(name.length<2)e.eName="Enter an app name (2–30 characters).";
 if(!/^[a-z][a-z0-9_]*(\.[a-z][a-z0-9_]*){1,}$/.test(pkg))e.ePkg="Use lowercase letters, numbers and dots, like com.alyfox.myapp.";
 else if(/\.(class|new|int|for|if|do|try|void|enum|goto|public|static)(\.|$)/.test(pkg))e.ePkg="A part of the package name is a reserved Java word.";
 if(!/^\d+(\.\d+){0,3}$/.test(vn))e.eVn="Use a format like 1.0.0.";
 if(!Number.isInteger(vc)||vc<1||vc>2100000000)e.eVc="Whole number from 1 to 2,100,000,000.";
 Object.keys(e).forEach(k=>$(k).textContent=e[k]);
 if(!iconFile&&!$("eIcon").textContent)$("eIcon").textContent="Choose an app icon.";
 return!Object.values(e).some(Boolean)&&!!iconFile&&!!upload}

/* ===== Build ===== */
function drawStages(cur,failed){
 $("stages").innerHTML=STAGES.map((s,i)=>`<div class="stage ${failed&&i===cur?"fail":i<cur||(i===cur&&s[0]==="ready"&&!failed)?"done":i===cur?"on":""}"><span class="d"><svg class="i"><use href="#ck"/></svg></span>${s[1]}</div>`).join("");
 $("bBar").style.width=Math.min(100,(cur/(STAGES.length-1))*100)+"%"}
function buildFail(cur,msg,rec){
 building=false;drawStages(cur,true);$("bTitle").textContent="Build failed";
 $("bMsg").innerHTML=`<div class="msg bad">${esc(msg)}</div>`;$("again").style.display="block";
 if(rec){rec.status="failed";saveRec(rec)}}
function saveRec(rec){const l=store.get().filter(x=>x.id!==rec.id);l.unshift(rec);store.set(l)}

$("to3").onclick=()=>{if(!validateForm())return toast("Fix the highlighted fields first.");step(2);startBuild()};
$("again").onclick=()=>{upload=null;iconFile=null;fileIn.value="";$("iconIn").value="";$("iconLbl").textContent="Choose icon";$("fInfo").style.display="none";setMsg("","");$("to2").disabled=true;$("result").style.display="none";$("again").style.display="none";$("bMsg").innerHTML="";step(0)};

async function startBuild(){
 if(building)return;building=true;
 $("result").style.display="none";$("again").style.display="none";$("bMsg").innerHTML="";$("bTitle").textContent="Building your app";drawStages(0);
 if(!CONFIG.API_BASE)return buildFail(0,"The build server is not connected yet. This frontend cannot compile an APK by itself. Deploy the ALY FOX backend and set CONFIG.API_BASE in index.html.");
 const rec={id:"local-"+Date.now(),appName:$("appName").value.trim(),pkg:$("pkg").value.trim(),versionName:$("vName").value.trim(),versionCode:$("vCode").value,status:"building",createdAt:Date.now()};
 const fd=new FormData();
 fd.append("site",upload.file);fd.append("siteKind",upload.kind);fd.append("icon",iconFile);
 fd.append("appName",rec.appName);fd.append("packageName",rec.pkg);fd.append("versionName",rec.versionName);fd.append("versionCode",rec.versionCode);
 fd.append("splash",JSON.stringify({color:$("spBg").value,text:$("spTx").value.trim(),durationMs:Number($("spDur").value),showIcon:$("spIc").value==="1"}));
 let id;
 try{
  id=await new Promise((res,rej)=>{
   const x=new XMLHttpRequest();x.open("POST",CONFIG.API_BASE.replace(/\/$/,"")+"/api/builds");x.timeout=10*60e3;
   x.upload.onprogress=e=>{if(e.lengthComputable)$("bBar").style.width=(e.loaded/e.total*100/(STAGES.length-1))+"%"};
   x.onload=()=>{let j={};try{j=JSON.parse(x.responseText)}catch(e){}
    if(x.status>=200&&x.status<300&&j.id)res(j.id);else rej(new Error(j.error||`Server rejected the upload (HTTP ${x.status}).`))};
   x.onerror=()=>rej(new Error("Could not reach the build server. Check your connection and the API address."));
   x.ontimeout=()=>rej(new Error("Upload timed out."));x.send(fd)})
 }catch(err){return buildFail(0,err.message,rec)}
 rec.id=id;saveRec(rec);poll(rec)}

async function poll(rec){
 try{
  const r=await fetch(CONFIG.API_BASE.replace(/\/$/,"")+"/api/builds/"+encodeURIComponent(rec.id));
  const j=await r.json().catch(()=>({}));
  if(!r.ok)throw new Error(j.error||`Status check failed (HTTP ${r.status}).`);
  const i=Math.max(0,STAGES.findIndex(s=>s[0]===j.status));
  if(j.status==="failed")return buildFail(Math.max(0,STAGES.findIndex(s=>s[0]===j.failedStage)),j.error||"The build failed on the server.",rec);
  if(j.status==="ready"){
   if(!j.downloadUrl||!j.sizeBytes)return buildFail(3,"Server reported success but returned no APK. Build was not marked as ready.",rec);
   building=false;drawStages(4);$("bBar").style.width="100%";$("bTitle").textContent="Build complete";
   rec.status="ready";rec.downloadUrl=j.downloadUrl.startsWith("http")?j.downloadUrl:CONFIG.API_BASE.replace(/\/$/,"")+j.downloadUrl;rec.sizeBytes=j.sizeBytes;saveRec(rec);
   $("rName").textContent=rec.appName;$("rMeta").textContent=`${fmt(j.sizeBytes)} · v${rec.versionName} · available ${CONFIG.RETENTION_HOURS} h`;$("rDl").href=rec.downloadUrl;$("rDl").setAttribute("download",rec.pkg+".apk");$("result").style.display="block";$("again").style.display="block";return}
  drawStages(i);setTimeout(()=>poll(rec),CONFIG.POLL_MS)
 }catch(err){buildFail(1,err.message,rec)}}

render();
</script>
</body>
</html>
