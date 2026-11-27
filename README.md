<!doctype html><html><head><meta charset=utf8><meta name=viewport content="width=device-width,initial-scale=1,viewport-fit=cover"><style>:root{color-scheme:light;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}html{scroll-padding-top:env(safe-area-inset-top,0px)}body{margin:0;padding:0;font:14px -apple-system,BlinkMacSystemFont,sans-serif;background:#fff;color:#000}img{max-width:100%}[hidden]:not([hidden=until-found i]){display:none!important}</style></head><body>
<title>Chorus and Oracle</title>
<meta name="claude:viewport-fit-sides" content="cover">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Bellefair&family=Hanken+Grotesk:wght@400;600;700&display=swap">
<style>
/* Layout: one centered stage column; a meander frieze across the top, big tap targets for projector play */
:root{--bg:#EEF0F4;--surface:#FFFFFF;--ink:#1B2030;--muted:#586079;--line:#C6CCDA;--accent:#8A5A00;--accent-ink:#FFFFFF;--good:#1E7A4C;--bad:#B3321F;--hot:#4B3F9E;--sel:#E6E1FA;
--display:'Bellefair','Georgia',serif;--body:'Hanken Grotesk','Segoe UI',system-ui,sans-serif}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#0F1424;--surface:#182038;--ink:#EDEFF6;--muted:#9AA3BC;--line:#2C3658;--accent:#F0B43C;--accent-ink:#1A1300;--good:#4CC38A;--bad:#FF7A66;--hot:#9C8CFF;--sel:#2A2650;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#0F1424;--surface:#182038;--ink:#EDEFF6;--muted:#9AA3BC;--line:#2C3658;--accent:#F0B43C;--accent-ink:#1A1300;--good:#4CC38A;--bad:#FF7A66;--hot:#9C8CFF;--sel:#2A2650;color-scheme:dark}
*{box-sizing:border-box}
body{background:var(--bg);color:var(--ink);font-family:var(--body);font-size:17px;line-height:1.5;padding-left:max(16px,env(safe-area-inset-left,0px));padding-right:max(16px,env(safe-area-inset-right,0px));padding-block:0 40px}
.frieze{height:14px;margin:0 calc(-1*max(16px,env(safe-area-inset-left,0px)));background:repeating-linear-gradient(90deg,var(--accent) 0 14px,transparent 14px 28px),var(--line);background-size:auto 6px,auto;background-repeat:repeat-x;background-position:0 4px}
.wrap{max-width:900px;margin:0 auto;padding-top:20px}
h1,h2,h3{font-family:var(--display);font-weight:400;line-height:1.1;text-wrap:balance;margin:0 0 .4em}
h1{font-size:clamp(2.3rem,7vw,3.6rem)}h2{font-size:clamp(1.6rem,4.5vw,2.2rem)}h3{font-size:1.3rem}
.kicker{font-size:.8rem;letter-spacing:.14em;text-transform:uppercase;color:var(--muted);font-weight:600;margin:0 0 .5rem}
p{margin:0 0 1rem;max-width:65ch}.muted{color:var(--muted)}
.card{background:var(--surface);border:1px solid var(--line);border-radius:10px;padding:22px;margin-bottom:16px}
.row{display:flex;gap:12px;flex-wrap:wrap;align-items:center}
.btn{font:inherit;font-weight:700;border:2px solid var(--ink);background:var(--surface);color:var(--ink);padding:12px 20px;border-radius:8px;cursor:pointer;min-height:48px}
.btn.go{background:var(--accent);border-color:var(--accent);color:var(--accent-ink)}
.btn:disabled{opacity:.45;cursor:not-allowed}
.btn:focus-visible,.chip:focus-visible,.opt:focus-visible,.blank:focus-visible,input:focus-visible{outline:3px solid var(--hot);outline-offset:2px}
.scores{display:flex;gap:10px;flex-wrap:wrap;margin-bottom:14px}
.pl{border:2px solid var(--line);border-radius:8px;padding:6px 14px;background:var(--surface);font-weight:600}
.pl.on{border-color:var(--accent)}.pl b{font-family:var(--display);font-size:1.5rem;font-weight:400;margin-left:8px;font-variant-numeric:tabular-nums}
.timer{height:10px;background:var(--line);border-radius:5px;overflow:hidden;margin-bottom:6px}
.timer i{display:block;height:100%;width:100%;background:var(--accent);transition:width 1s linear}
.timer.low i{background:var(--bad)}
.clock{font-family:var(--display);font-size:1.8rem;font-variant-numeric:tabular-nums}
.passage{font-size:1.25rem;line-height:2.1;max-width:none}
.blank{display:inline-block;min-width:8.5ch;border:0;border-bottom:3px solid var(--accent);background:var(--sel);color:var(--ink);font:inherit;font-weight:700;padding:0 10px;border-radius:4px 4px 0 0;cursor:pointer;text-align:center}
.bank{display:flex;gap:10px;flex-wrap:wrap;margin:10px 0 4px}
.chip{font:inherit;font-weight:600;border:2px solid var(--hot);color:var(--ink);background:var(--surface);padding:8px 16px;border-radius:999px;cursor:pointer;min-height:44px}
.chip.used{opacity:.3}
.opts{display:grid;gap:10px}
.opt{font:inherit;text-align:left;border:2px solid var(--line);background:var(--surface);color:var(--ink);padding:14px 16px;border-radius:8px;cursor:pointer;min-height:48px}
.opt.sel{border-color:var(--hot);background:var(--sel)}.opt.ok{border-color:var(--good)}.opt.no{border-color:var(--bad)}
.claim{display:grid;grid-template-columns:1fr auto;gap:12px;align-items:center;padding:10px 0;border-top:1px solid var(--line)}
@media (max-width:560px){.claim{grid-template-columns:1fr}}
.tog{display:flex;gap:8px}.tog .opt{text-align:center;padding:10px 18px}
.pill{display:inline-block;font-size:.8rem;font-weight:700;padding:2px 10px;border-radius:999px;border:1px solid currentColor}
.good{color:var(--good)}.bad{color:var(--bad)}
.hunt{border:2px dashed var(--accent);border-radius:10px;padding:18px;margin-bottom:16px}
.lead{display:flex;justify-content:space-between;gap:12px;padding:12px 0;border-top:1px solid var(--line);font-size:1.15rem}
.lead b{font-family:var(--display);font-size:1.5rem;font-weight:400;font-variant-numeric:tabular-nums}
input[type=text]{font:inherit;padding:10px 12px;border:2px solid var(--line);border-radius:8px;background:var(--surface);color:var(--ink);width:100%;min-width:0}
.setup{display:grid;gap:10px;grid-template-columns:repeat(auto-fit,minmax(200px,1fr))}
@media (prefers-reduced-motion:reduce){.timer i{transition:none}}
</style>
<div class="frieze"></div>
<div class="wrap">
<div id="app"></div>
</div>
<script>
/* Scene data. Every line is written in original wording; students find the text in their own Fitts and Fitzgerald copies. */
var D=[
{t:"Sisters at Dawn",ref:"Prologue and Parados",
 p:"Antigone and Ismene are {1} in Thebes. After the war, Creon has decreed that {2} must lie unburied. Antigone will bury him anyway, but Ismene refuses because she believes women must {3} those in power.",
 b:["sisters","Polyneices","obey"],bank:["sisters","Polyneices","obey","cousins","Eteocles","defy"],
 l:["The brothers killed each other fighting over Thebes.","Creon honors Eteocles and brands Polyneices a traitor.","Antigone plans to bury Polyneices despite the decree.","Creon orders both brothers buried with full honors."],li:3,
 c:[["Antigone is willing to die rather than leave her brother unburied.",1,""],["Ismene joins Antigone at dawn to bury the body.",0,"Ismene refuses to break the decree."],["The Chorus sided with Eteocles in the war.",1,""]],
 h:"Find where Ismene explains why women should not defy rulers. Write down the page number.",
 q:"Why might Sophocles open with two sisters who disagree?",
 o:["To show that obeying the state and honoring family duty can tear one person apart","To make Creon look like a gentle king","To prove women had no role in religion"],a:0,
 w:"Your slides say burial rites were the one important role open to women, so the sisters' split puts law versus family on stage at once."},
{t:"The Edict",ref:"Scene 1 and Ode 1",
 p:"Creon calls the Chorus together to announce that Polyneices, a {1} to his city, will get no burial. A {2} then reports that someone has covered the body with dust. Ode 1 calls {3} the most wonderful of all wonders.",
 b:["traitor","sentry","man"],bank:["traitor","sentry","man","prophet","hero","god"],
 l:["Creon says loyalty to the state outranks loyalty to family.","The Sentry reports that the body has been covered with dust.","Creon threatens the Sentry unless the culprit is found.","Creon rewards the Sentry for his honesty."],li:3,
 c:[["Creon suspects the burial was done by people who were bribed.",1,""],["Ode 1 says humans have found a way to escape death.",0,"The ode admits humans cannot escape death."],["The Chorus does not challenge Creon's decree at this point.",1,""]],
 h:"Find the list of things humans have mastered in Ode 1 (sea, earth, animals, speech). Write down the page number.",
 q:"Ode 1 praises human cleverness but names one limit. Why include that?",
 o:["To warn that human power, including a ruler's, has limits set by the gods and death","To say humans never make mistakes","To advertise Athens' navy"],a:0,
 w:"It sets up Creon's overreach: a ruler who thinks his word outranks divine law."},
{t:"Caught",ref:"Scene 2 and Ode 2",
 p:"The Sentry returns with {1}, caught covering the body a second time. She admits the deed and says Creon's law cannot overrule the gods' {2} laws. Creon then accuses {3}, who tries to share the blame.",
 b:["Antigone","unwritten","Ismene"],bank:["Antigone","unwritten","Ismene","Haemon","written","Eurydice"],
 l:["The guards catch Antigone when she returns to the body.","Antigone denies burying Polyneices.","Antigone is engaged to Haemon, Creon's son.","Ismene tries to claim a share of the guilt."],li:1,
 c:[["Antigone is Creon's niece and Haemon's fiancée.",1,""],["Ismene refuses to claim any part of the guilt.",0,"Ismene tries to share the blame, and Antigone refuses to let her."],["Antigone says the gods' laws outrank Creon's.",1,""]],
 h:"Find Antigone's reason for defying the decree. Write the page number and a few words of your own.",
 q:"Why would Sophocles give Antigone a defense based on unwritten laws?",
 o:["To ask Athenians whether state law can override older religious duties","To suggest she is stubborn for fun","To criticize Thebes' weather"],a:0,
 w:"Your slides say Sophocles wrote the play to challenge a law that put government rules above spiritual ones."},
{t:"Haemon Speaks",ref:"Scene 3 and Ode 3",
 p:"Haemon begins by promising to obey his {1}, then warns that the city privately sides with {2}. He uses a tree that bends in a storm and a sail that is {3} to argue Creon should listen. Creon dismisses him as a boy ruled by a woman.",
 b:["father","Antigone","loosened"],bank:["father","Antigone","loosened","tightened","mother","Ismene"],
 l:["Haemon says the people of Thebes pity Antigone.","Creon says a ruler must be obeyed in small matters and large.","Haemon hints that Antigone's death will bring another death.","Creon agrees with Haemon and decides to free Antigone."],li:3,
 c:[["Creon changes the sentence to walling Antigone up alive in a cave.",1,""],["Haemon shares his father's view of women.",0,"Haemon defends Antigone."],["Ode 3 focuses on the power of love.",1,""]],
 h:"Find where Haemon uses the tree or the sail. Write down the page number.",
 q:"Why stage a king arguing with his own son?",
 o:["To show that a ruler who refuses advice from the young and the people turns into a tyrant","To show Haemon dislikes Antigone","To fill time before intermission"],a:0,
 w:"A ruler who cannot be corrected is the danger Sophocles puts before his Athenian audience."},
{t:"The Prophet",ref:"Scenes 4 and 5, Odes 4 and 5",
 p:"As Antigone is led away, she compares her fate to {1}, turned to stone. Later {2}, the blind prophet, warns Creon after the birds refuse his offerings. Creon accuses him of taking bribes, and the Chorus urges Creon to free {3} and bury Polyneices.",
 b:["Niobe","Tiresias","Antigone"],bank:["Niobe","Tiresias","Antigone","Eurydice","Ismene","Daphne"],
 l:["Tiresias says Creon's stubbornness has fouled the city's altars.","Tiresias predicts Creon will lose a child of his own flesh.","Creon thanks Tiresias and follows his advice at once.","Creon accuses Tiresias of being paid to speak against him."],li:2,
 c:[["Antigone sees her fate as lonely, like Niobe's.",1,""],["The Chorus's advice makes Creon give in and rush to bury Polyneices.",1,""],["The omen is that the altar fire burns brightly.",0,"The fire would not light and the offerings sputtered."]],
 h:"Find the warnings Tiresias gives Creon. Write down the page number.",
 q:"Why make the prophet the one to break Creon's pride?",
 o:["To show that divine law, spoken by the gods' messenger, outweighs a king's pride","To show prophets are always wrong","To prove Creon is a gifted listener"],a:0,
 w:"At a festival for Dionysus, the audience would hear the gods' authority backing the burial rite."},
{t:"Too Late",ref:"Exodus",
 p:"A messenger says Creon is a living dead man. {1} has hanged herself in the tomb, and Haemon, after lunging at his father, falls on his sword. Creon's wife {2} then kills herself, cursing her husband. The Chorus ends by saying that {3} is punished by the gods, and wisdom comes through suffering.",
 b:["Antigone","Eurydice","pride"],bank:["Antigone","Eurydice","pride","loyalty","Ismene","wealth"],
 l:["Creon reaches the tomb too late to save Antigone.","Haemon lunges at his father, then turns the sword on himself.","Eurydice curses Creon for her son's death as she dies.","Creon dies in the tomb beside Haemon."],li:3,
 c:[["Creon admits his mistakes and begs to be taken away.",1,""],["Haemon's death fulfills the prophecy of paying with his own flesh and blood.",1,""],["Creon frees Antigone first, then buries Polyneices.",0,"He buries Polyneices first, then rushes to the cave, too late."]],
 h:"Find the Chorus's final words about pride and the gods. Write down the page number.",
 q:"How does this ending fit a tragedy at the Festival of Dionysus?",
 o:["The hero's flaw brings a reversal and a painful recognition","It is a happy wedding","The gods punish no one"],a:0,
 w:"Your slides list the flaw, the reversal and the recognition as the tragic pattern Sophocles uses to warn Athens."}
];
</script>
<script>
const $=s=>document.querySelector(s),app=$('#app');
const sh=a=>{a=a.slice();for(let i=a.length-1;i>0;i--){const j=Math.floor(Math.random()*(i+1));[a[i],a[j]]=[a[j],a[i]]}return a};
const esc=s=>String(s).replace(/[&<>"]/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c]));
let G=null,T=null,su={np:2,len:6,cpu:true,names:['Player 1','Player 2','Player 3']};
const stopT=()=>{if(T){clearInterval(T);T=null}};
function runT(sec,onEnd){stopT();let left=sec;G.left=left;const draw=()=>{const b=$('#tbar');if(!b)return;b.style.width=(left/sec*100)+'%';b.parentNode.className='timer'+(left<=10?' low':'');$('#clock').textContent=left+'s'};draw();T=setInterval(()=>{left--;G.left=left;draw();if(left<=0){stopT();onEnd()}},1000)}
const scoreBar=()=>`<div class="scores">${G.pl.map((p,i)=>`<div class="pl${i===G.pi?' on':''}">${esc(p.n)}<b>${p.s}</b></div>`).join('')}</div>`;
const frameScores=()=>{const s=document.querySelector('.scores');if(s)s.outerHTML=scoreBar()};
const hideT=()=>{const c=$('#clock');if(c)c.parentNode.style.display='none';const t=document.querySelector('.timer');if(t)t.style.display='none'};
function frame(kick,title,withTimer){app.innerHTML=`${scoreBar()}<p class="kicker">${esc(kick)}</p><h2>${esc(title)}</h2>${withTimer?'<div class="row" style="justify-content:flex-end"><span class="clock" id="clock"></span></div><div class="timer"><i id="tbar"></i></div>':''}<div id="area"></div>`}
const lead=()=>G.pl.slice().sort((a,b)=>b.s-a.s).map((p,i)=>`<div class="lead"><span>${i+1}. ${esc(p.n)}</span><b>${p.s}</b></div>`).join('');

function readNames(){for(let i=0;i<3;i++){const e=$('#nm'+i);if(e)su.names[i]=e.value}const c=$('#cpu');if(c)su.cpu=c.checked}
function setup(){stopT();G=null;
 app.innerHTML=`<p class="kicker">An Antigone review game</p><h1>Chorus and Oracle</h1>
 <p>Fill in the Chorus's report, catch the planted lie, and answer the Oracle. Every scene ends with a hunt in your own book, and the table judges it.</p>
 <div class="card"><h3>Players</h3><div class="row">${[1,2,3].map(n=>`<button class="opt${su.np===n?' sel':''}" data-np="${n}">${n} ${n===1?'player':'players'}</button>`).join('')}</div>
 <div class="setup" style="margin-top:14px">${Array.from({length:su.np},(_,i)=>`<label>Name<input type="text" id="nm${i}" value="${esc(su.names[i])}" maxlength="16"></label>`).join('')}</div>
 <label class="row" style="margin-top:14px"><input type="checkbox" id="cpu"${su.cpu?' checked':''}> Add the Computer Chorus as a rival</label></div>
 <div class="card"><h3>Length</h3><div class="row">${[[3,'Quick: 3 scenes'],[6,'Full: all 6 scenes']].map(([n,l])=>`<button class="opt${su.len===n?' sel':''}" data-len="${n}">${l}</button>`).join('')}</div></div>
 <button class="btn go" id="go">Raise the curtain</button>`;
 app.querySelectorAll('[data-np]').forEach(b=>b.onclick=()=>{readNames();su.np=+b.dataset.np;setup()});
 app.querySelectorAll('[data-len]').forEach(b=>b.onclick=()=>{readNames();su.len=+b.dataset.len;setup()});
 $('#go').onclick=()=>{readNames();begin()}}
function begin(){const pl=[];for(let i=0;i<su.np;i++)pl.push({n:(su.names[i]||'').trim()||'Player '+(i+1),s:0});
 if(su.cpu)pl.push({n:'The Chorus',s:0,cpu:true});
 let sc=D.map((_,i)=>i);if(su.len===3)sc=sh(sc).slice(0,3).sort((a,b)=>a-b);
 G={pl:sh(pl),sc,si:0,pi:0};turn()}
function turn(){const p=G.pl[G.pi];if(p.cpu)return cpuTurn();
 const d=D[G.sc[G.si]];frame(`Scene ${G.si+1} of ${G.sc.length} · ${d.ref}`,d.t,false);
 $('#area').innerHTML=`<div class="card"><h3>${esc(p.n)}, you're up</h3><p class="muted">Three stages: the Chorus's report, the Oracle, then the motive question. The clock starts when you press go.</p><button class="btn go" id="st">Go</button></div>`;
 $('#st').onclick=phaseA}

function phaseA(){G.A={fill:[null,null,null],lie:-1,order:sh([0,1,2,3]),bank:sh(D[G.sc[G.si]].bank)};
 frame('Stage 1 · The Chorus reports','Fill the gaps and catch the lie',true);areaA();runT(60,lockA)}
function areaA(){const d=D[G.sc[G.si]],A=G.A;
 const ps=d.p.replace(/\{(\d)\}/g,(_,n)=>{const v=A.fill[n-1];return `<button class="blank" data-b="${n-1}">${v?esc(v):'     '}</button>`});
 $('#area').innerHTML=`<div class="card"><p class="passage">${ps}</p><div class="bank">${A.bank.map((w,i)=>`<button class="chip${A.fill.includes(w)?' used':''}" data-w="${i}">${esc(w)}</button>`).join('')}</div></div>
 <div class="card"><h3>One of these lines is a planted lie. Tap it.</h3><div class="opts">${A.order.map(i=>`<button class="opt${A.lie===i?' sel':''}" data-l="${i}">${esc(d.l[i])}</button>`).join('')}</div></div>
 <button class="btn go" id="lock">Lock in answers</button>`;
 $('#area').querySelectorAll('.blank').forEach(b=>b.onclick=()=>{A.fill[+b.dataset.b]=null;areaA()});
 $('#area').querySelectorAll('.chip').forEach(c=>c.onclick=()=>{const w=A.bank[+c.dataset.w];if(A.fill.includes(w))return;const k=A.fill.indexOf(null);if(k<0)return;A.fill[k]=w;areaA()});
 $('#area').querySelectorAll('[data-l]').forEach(b=>b.onclick=()=>{A.lie=+b.dataset.l;areaA()});
 $('#lock').onclick=lockA}
function lockA(){stopT();hideT();const d=D[G.sc[G.si]],A=G.A,p=G.pl[G.pi];
 const nb=A.fill.filter((x,i)=>x===d.b[i]).length,lieOk=A.lie===d.li,full=A.fill.every(x=>x)&&A.lie>=0;
 const bonus=(full&&nb===3&&lieOk)?Math.floor(G.left/15):0,pts=nb*2+(lieOk?3:0)+bonus;p.s+=pts;
 const ps=d.p.replace(/\{(\d)\}/g,(_,n)=>`<b class="${A.fill[n-1]===d.b[n-1]?'good':'bad'}">${esc(d.b[n-1])}</b>`);
 $('#area').innerHTML=`<div class="card"><p class="passage">${ps}</p><p>Blanks: <b>${nb}/3</b>. Lie ${lieOk?'<span class="good">caught</span>':'<span class="bad">missed</span>'}. The false line was: <i>${esc(d.l[d.li])}</i></p><p><b>+${pts} points</b>${bonus?` (includes a +${bonus} speed bonus)`:''}</p></div><button class="btn go" id="nx">Next: the Oracle</button>`;
 $('#nx').onclick=phaseB;frameScores()}
</script>
<script>
function phaseB(){G.B={ord:sh([0,1,2]),ans:[null,null,null]};
 frame('Stage 2 · Teiresias speaks','Heed the Oracle or defy it',true);areaB();runT(30,lockB)}
function areaB(){const d=D[G.sc[G.si]],B=G.B;
 $('#area').innerHTML=`<div class="card"><p class="muted">The prophet's claims about this part of the play. Heed means true. Defy means false.</p>${B.ord.map(i=>`<div class="claim"><span>${esc(d.c[i][0])}</span><span class="tog"><button class="opt${B.ans[i]===1?' sel':''}" data-c="${i}" data-v="1">Heed</button><button class="opt${B.ans[i]===0?' sel':''}" data-c="${i}" data-v="0">Defy</button></span></div>`).join('')}</div><button class="btn go" id="lock">Lock in</button>`;
 $('#area').querySelectorAll('[data-c]').forEach(b=>b.onclick=()=>{B.ans[+b.dataset.c]=+b.dataset.v;areaB()});
 $('#lock').onclick=lockB}
function lockB(){stopT();hideT();const d=D[G.sc[G.si]],B=G.B,p=G.pl[G.pi];let n=0;
 const rows=B.ord.map(i=>{const ok=B.ans[i]===d.c[i][1];if(ok)n++;return `<div class="claim"><span>${esc(d.c[i][0])}${d.c[i][1]?'':`<br><span class="muted">Actually: ${esc(d.c[i][2])}</span>`}</span><span class="pill ${ok?'good':'bad'}">${ok?'Right':'Wrong'}: ${d.c[i][1]?'true':'false'}</span></div>`}).join('');
 p.s+=n*2;
 $('#area').innerHTML=`<div class="card">${rows}<p style="margin-top:12px"><b>+${n*2} points</b></p></div><button class="btn go" id="nx">Next: the motive</button>`;
 $('#nx').onclick=phaseC;frameScores()}

function phaseC(){const d=D[G.sc[G.si]];G.C={ord:sh([0,1,2]),pick:-1};
 frame('Stage 3 · Why did Sophocles write this?',d.t,true);areaC();runT(40,lockC)}
function areaC(){const d=D[G.sc[G.si]],C=G.C;
 $('#area').innerHTML=`<div class="card"><h3>${esc(d.q)}</h3><div class="opts">${C.ord.map(i=>`<button class="opt${C.pick===i?' sel':''}" data-o="${i}">${esc(d.o[i])}</button>`).join('')}</div></div><button class="btn go" id="lock">Lock in</button>`;
 $('#area').querySelectorAll('[data-o]').forEach(b=>b.onclick=()=>{C.pick=+b.dataset.o;areaC()});
 $('#lock').onclick=lockC}
function lockC(){stopT();hideT();const d=D[G.sc[G.si]],C=G.C,p=G.pl[G.pi],ok=C.pick===d.a;if(ok)p.s+=3;
 $('#area').innerHTML=`<div class="card"><h3>${ok?'<span class="good">Right.</span>':'<span class="bad">Not quite.</span>'} ${esc(d.o[d.a])}</h3><p>${esc(d.w)}</p><p><b>+${ok?3:0} points</b></p></div>
 <div class="hunt"><p class="kicker">Book hunt</p><p><b>${esc(d.h)}</b></p><p class="muted">Race through your copy. The table judges: award 2 points if the page and evidence hold up.</p><div class="row"><button class="btn go" id="aw">Award +2</button><button class="btn" id="no">No points</button></div></div>`;
 frameScores();$('#aw').onclick=()=>{p.s+=2;nextTurn()};$('#no').onclick=nextTurn}
function nextTurn(){G.pi++;if(G.pi>=G.pl.length)return sceneEnd();turn()}

function cpuTurn(){const p=G.pl[G.pi],d=D[G.sc[G.si]],r=x=>Math.random()<x;
 const nb=[0,1,2].filter(()=>r(.7)).length,lie=r(.6),cl=[0,1,2].filter(()=>r(.7)).length,mo=r(.6),bonus=Math.floor(Math.random()*3);
 const pts=nb*2+(lie?3:0)+bonus+cl*2+(mo?3:0);p.s+=pts;
 frame(`Scene ${G.si+1} of ${G.sc.length} · ${d.ref}`,d.t,false);
 $('#area').innerHTML=`<div class="card"><h3>The Chorus answers</h3><p>Blanks ${nb}/3. Lie ${lie?'caught':'missed'}. Oracle claims ${cl}/3. Motive ${mo?'right':'wrong'}.</p><p><b>+${pts} points</b></p><button class="btn go" id="nx">Continue</button></div>`;$('#nx').onclick=nextTurn}
function sceneEnd(){const last=G.si>=G.sc.length-1;G.pi=-1;
 frame(`Scene ${G.si+1} of ${G.sc.length} complete`,'Standings',false);
 $('#area').innerHTML=`<div class="card">${lead()}</div><button class="btn go" id="nx">${last?'See the final result':'Next scene'}</button>`;
 $('#nx').onclick=()=>{G.si++;G.pi=0;last?final():turn()}}
function final(){stopT();G.pi=-1;const s=G.pl.slice().sort((a,b)=>b.s-a.s),win=s.filter(p=>p.s===s[0].s);
 app.innerHTML=`<p class="kicker">Final standings</p><h1>${win.length>1?'A tie: '+win.map(p=>esc(p.n)).join(' and '):esc(win[0].n)+' wins'}</h1><div class="card">${lead()}</div>
 <div class="card"><h3>One more round?</h3><p class="muted">Lightning Round: 30 seconds of Heed or Defy for each player, right +1, wrong -1, added to your totals. Or replay with the scenes reshuffled and scores reset.</p><div class="row"><button class="btn go" id="lt">Lightning Round</button><button class="btn" id="rp">Replay, scores reset</button><button class="btn" id="nw">New players</button></div></div>`;
 $('#lt').onclick=()=>{G.li=0;lightTurn()};$('#rp').onclick=()=>{G.pl.forEach(p=>p.s=0);G.pl=sh(G.pl);G.sc=sh(G.sc);G.si=0;G.pi=0;turn()};$('#nw').onclick=setup}

function lightTurn(){stopT();if(G.li>=G.pl.length)return final();G.pi=G.li;const p=G.pl[G.li];G.pool=sh(D.flatMap(d=>d.c));G.k=0;
 if(p.cpu){let n=0;for(let i=0;i<10;i++)n+=Math.random()<.7?1:-1;p.s+=n;frame('Lightning Round','The Chorus answers',false);
  $('#area').innerHTML=`<div class="card"><p>Ten quick calls: <b>${n>=0?'+':''}${n} points</b>.</p><button class="btn go" id="nx">Continue</button></div>`;$('#nx').onclick=()=>{G.li++;lightTurn()};return}
 frame('Lightning Round',`${p.n}, 30 seconds`,false);
 $('#area').innerHTML=`<div class="card"><p class="muted">Heed means true, Defy means false. Right +1, wrong -1.</p><button class="btn go" id="st">Go</button></div>`;
 $('#st').onclick=()=>{frame('Lightning Round',p.n,true);cardL();runT(30,()=>{G.li++;lightTurn()})}}
function cardL(){const c=G.pool[G.k%G.pool.length],p=G.pl[G.li];
 $('#area').innerHTML=`<div class="card"><p class="passage" style="line-height:1.5">${esc(c[0])}</p><div class="tog"><button class="opt" data-v="1">Heed</button><button class="opt" data-v="0">Defy</button></div></div>`;
 $('#area').querySelectorAll('[data-v]').forEach(b=>b.onclick=()=>{p.s+=(+b.dataset.v===c[1])?1:-1;G.k++;frameScores();cardL()})}
setup();
</script>

</body></html>
