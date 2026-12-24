# A Christmas Present · Source

**Made By JesunsWu&Unaria**　·　v5.8.1　·　[下载完整源码与素材 · Download source and assets](https://jesunswu.github.io/a-christmas-present/Source.zip)

以下源码包含剧情细节。The code below contains spoilers.

- [`card.html`](#cardhtml)
- [`src/player.js`](#srcplayerjs)
- [`src/director.js`](#srcdirectorjs)
- [`src/world.js`](#srcworldjs)
- [`build.mjs`](#buildmjs)
- [`src/actors.js`](#srcactorsjs)
- [`src/atelier.js`](#srcatelierjs)
- [`src/attack.js`](#srcattackjs)
- [`src/beside.js`](#srcbesidejs)
- [`src/bisqueHand.js`](#srcbisquehandjs)
- [`src/bisqueTeddy.js`](#srcbisqueteddyjs)
- [`src/brace.js`](#srcbracejs)
- [`src/catchlights.js`](#srccatchlightsjs)
- [`src/contact.glsl`](#srccontactglsl)
- [`src/doll.js`](#srcdolljs)
- [`src/dollEmbroidery.js`](#srcdollembroideryjs)
- [`src/dollForm.js`](#srcdollformjs)
- [`src/dollHair.js`](#srcdollhairjs)
- [`src/dollHead.js`](#srcdollheadjs)
- [`src/dollMaterials.js`](#srcdollmaterialsjs)
- [`src/dollSurface.glsl`](#srcdollsurfaceglsl)
- [`src/dollTailor.js`](#srcdolltailorjs)
- [`src/dollVoice.js`](#srcdollvoicejs)
- [`src/enamelMarks.js`](#srcenamelmarksjs)
- [`src/falling.js`](#srcfallingjs)
- [`src/film.glsl`](#srcfilmglsl)
- [`src/footing.js`](#srcfootingjs)
- [`src/fracture.js`](#srcfracturejs)
- [`src/gaze.js`](#srcgazejs)
- [`src/grasp.js`](#srcgraspjs)
- [`src/hairBanks.js`](#srchairbanksjs)
- [`src/hairLight.glsl`](#srchairlightglsl)
- [`src/hairLocks.js`](#srchairlocksjs)
- [`src/hairMaterial.js`](#srchairmaterialjs)
- [`src/hairPin.js`](#srchairpinjs)
- [`src/handActing.js`](#srchandactingjs)
- [`src/handForm.js`](#srchandformjs)
- [`src/handSleeve.js`](#srchandsleevejs)
- [`src/lapHands.js`](#srclaphandsjs)
- [`src/lastPose.js`](#srclastposejs)
- [`src/lining.js`](#srcliningjs)
- [`src/optics.js`](#srcopticsjs)
- [`src/present.js`](#srcpresentjs)
- [`src/ribbon.js`](#srcribbonjs)
- [`src/room.js`](#srcroomjs)
- [`src/roomDetails.js`](#srcroomdetailsjs)
- [`src/roomFire.js`](#srcroomfirejs)
- [`src/roomFlame.glsl`](#srcroomflameglsl)
- [`src/roomFurniture.js`](#srcroomfurniturejs)
- [`src/roomHall.js`](#srcroomhalljs)
- [`src/roomJoinery.js`](#srcroomjoineryjs)
- [`src/roomMantel.js`](#srcroommanteljs)
- [`src/roomPalette.js`](#srcroompalettejs)
- [`src/ruptureChina.js`](#srcrupturechinajs)
- [`src/ruptureRelief.js`](#srcrupturereliefjs)
- [`src/seating.js`](#srcseatingjs)
- [`src/silkPhysics.js`](#srcsilkphysicsjs)
- [`src/skinSurface.js`](#srcskinsurfacejs)
- [`src/solstice.js`](#srcsolsticejs)
- [`src/sound.js`](#srcsoundjs)
- [`src/stalk.js`](#srcstalkjs)
- [`src/steam.glsl`](#srcsteamglsl)
- [`src/stride.js`](#srcstridejs)
- [`src/tea.js`](#srcteajs)
- [`src/torchGrip.js`](#srctorchgripjs)
- [`src/twins.glsl`](#srctwinsglsl)
- [`src/twins.js`](#srctwinsjs)
- [`src/varnish.js`](#srcvarnishjs)
- [`src/viewer.js`](#srcviewerjs)
- [`src/visibility.js`](#srcvisibilityjs)
- [`src/winding.js`](#srcwindingjs)
- [`src/winter.js`](#srcwinterjs)
- [`src/winterBase.js`](#srcwinterbasejs)
- [`src/winterBulb.glsl`](#srcwinterbulbglsl)
- [`src/winterFir.js`](#srcwinterfirjs)
- [`src/winterForest.js`](#srcwinterforestjs)
- [`src/winterGlass.glsl`](#srcwinterglassglsl)
- [`src/winterLights.js`](#srcwinterlightsjs)
- [`src/winterNeedles.js`](#srcwinterneedlesjs)
- [`src/winterNight.js`](#srcwinternightjs)

## card.html

````html
<!doctype html>
<html lang="zh-CN">
<head>
<meta charset="utf-8">
<meta name="version" content="5.8.1">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="theme-color" content="#110e0a">
<meta property="og:type" content="website">
<meta property="og:title" content="A Christmas Present">
<meta property="og:image" content="poster.jpg">
<meta name="description" content="To my dearest friend. Merry Christmas. — Unaria">
<meta property="og:description" content="To my dearest friend. Merry Christmas. — Unaria">
<title>A Christmas Present</title>
<style>
:root{color-scheme:dark;--cream:#ffedc8;--metal:#e6be78;--deep:#0a211e;--serif:'Palatino Linotype','Book Antiqua',Palatino,Georgia,serif;--cn:'Songti SC','SimSun',serif}
*{margin:0;padding:0;box-sizing:border-box;-webkit-tap-highlight-color:transparent}
html,body{width:100%;height:100%;background:#000;color:var(--cream);overflow:hidden;font-family:var(--serif);user-select:none;touch-action:none;overscroll-behavior:none}
button,input,select{cursor:pointer;color:inherit;font:inherit;accent-color:#cca86a}
button{background:none;border:0}button:focus-visible,select:focus-visible,input:focus-visible{outline:2px solid #ffe2b0;outline-offset:6px}
canvas,#front,#end,#fail,#post,#pause{display:grid;position:fixed;inset:0;width:100%;height:100%;align-items:center;justify-items:center}
canvas{cursor:grab;touch-action:none}canvas:active{cursor:grabbing}canvas.idle{cursor:none}canvas.hot{cursor:pointer}
[hidden]{display:none!important}
#front{perspective:1500px;z-index:4;background:#0e100e;opacity:1;transition:opacity 1s ease .16s;isolation:isolate}
#front::before{content:"";position:absolute;inset:-15px;background:url('__POSTER__') center center/cover;filter:blur(6px);z-index:-2}
#front::after{content:"";position:absolute;inset:0;background:radial-gradient(ellipse,#10050425,#07050298 81%);z-index:-1}
#front.unseal{opacity:0;pointer-events:none}
#front.unseal #envelope{transform:translateY(7%) rotateX(26deg) rotateY(-42deg) scale(1.17);opacity:0}
#envelope{height:auto;width:min(708px,88vw,126vh);aspect-ratio:1.63;position:relative;container-type:inline-size;box-shadow:0 33px 85px #000d,0 6px 16px #0008,0 0 0 1px #342608;transition:transform 1.03s cubic-bezier(.6,0,.26,1),opacity .93s ease;transform:rotate(-1.2deg);overflow:visible;display:flex;flex-direction:column;align-items:center;justify-content:center;background-color:#0b2924;background-image:radial-gradient(ellipse at 39% 25%,#244c3d96,#071c18be),repeating-linear-gradient(97deg,#162f2b4d 0px,#162f2b4d 1px,#5870594d 1px,#5870594d 2px)}
#envelope:hover{transform:rotate(-.45deg) translateY(-3px)}
#envelope:before,#envelope:after{content:"";inset:2.2cqw;position:absolute;border:1px solid #946d34;box-shadow:inset 0 0 0 3px #0d231c, inset 0 0 0 4px #aa8647}
#envelope:after{inset:1.05cqw;border-color:#bf995368;box-shadow:none}
.gild{color:#e6ba63;background:linear-gradient(110deg,#cd9749,#ffe6a2 24%,#d3a44d 44%,#ffe9bd 62%,#b87f31 78%,#edc87d);background-clip:text;-webkit-background-clip:text;-webkit-text-fill-color:transparent;filter:drop-shadow(0 2px 1px #170b04)}
#envelope .art{position:absolute;inset:0;width:100%;pointer-events:none}
#envelope h1{font:italic 9cqw/.99 var(--serif);text-align:center;letter-spacing:-.52cqw;padding:1.2cqw 3cqw 1.5cqw;transform:translateY(-2cqw)}
#envelope h1 span{display:block;font:normal 10.75cqw/.98 var(--serif);letter-spacing:.4cqw}
#sign{font:italic 2.66cqw var(--serif);letter-spacing:.14cqw;position:absolute;bottom:12.2cqw}
#action{position:absolute;bottom:5.52cqw;font:normal 1.75cqw var(--cn);letter-spacing:.45cqw;color:#f4d6a1}
#action.loading{animation:ink 2.4s infinite ease-in-out}
@keyframes ink{50%{opacity:.6}}
#tools{display:flex;position:fixed;gap:7px;z-index:8;right:max(18px,env(safe-area-inset-right));top:max(17px,env(safe-area-inset-top));opacity:0;pointer-events:none;transition:opacity .6s}
#tools.active,#tools:focus-within,#tools.solo{opacity:1;pointer-events:auto}
#tools button{border-radius:50%;background:#11100dc2;display:grid;place-items:center;width:40px;height:40px;box-shadow:0 0 0 1px #fff4cf38 inset;transition:color .2s,background .2s,box-shadow .2s}
#tools svg{width:19px;height:19px;fill:none;stroke:currentColor;stroke-linejoin:round;stroke-linecap:round;stroke-width:1.55}
#tools.solo{z-index:10}
#tools.solo button:not(#fullscreen),#tools:not(.solo) #fullscreen span{display:none}
#tools.solo #fullscreen{display:flex;justify-content:center;gap:9px;width:auto;padding:0 16px;border-radius:24px;color:#f1cf8f;background:#0c211dd9;box-shadow:0 0 0 1px #d2a85c88 inset,0 4px 16px #0003;font:14px var(--cn);letter-spacing:.09em}
#tools button:hover,#tools.solo #fullscreen:hover{background:#234236;color:#ffebbe;box-shadow:0 0 0 1px #ecbd77bc inset}
#fullscreen[aria-pressed=true] .expand,#fullscreen[aria-pressed=false] .shrink{display:none}
#screenNotice{position:fixed;z-index:11;top:calc(max(17px,env(safe-area-inset-top)) + 53px);right:max(18px,env(safe-area-inset-right));max-width:min(335px,85vw);background:#0c211df5;border:1px solid #d2a85c88;padding:11px 16px;box-shadow:0 5px 20px #0005;font:14px/1.6 'Microsoft YaHei',sans-serif;pointer-events:none}
#sub{position:fixed;left:50%;bottom:max(5.2%,24px);transform:translateX(-50%);font-family:'Segoe UI','Microsoft YaHei',sans-serif;font-size:clamp(17px,2vw,29px);line-height:1.5;max-width:86vw;width:max-content;text-align:center;text-shadow:0 1px 5px #000,0 0 18px #000,0 2px 3px #000;color:white;pointer-events:none}
#sub.right{left:auto;right:7vw;transform:none}
#pause,#fail,#end{z-index:9;background:#04070599;backdrop-filter:blur(10px)}
#pause{overflow-y:auto;touch-action:pan-y;align-items:safe center}
#panel{width:min(425px,94vw);padding:30px 39px;background:linear-gradient(148deg,#142e26fa,#091b17fd);border:1px solid #b5935c;outline:1px solid #a9895463;outline-offset:-7px;box-shadow:0 15px 90px #0008}
#panel h2,#fail h2{font:italic 29px var(--serif);margin:3px 0 16px;text-align:center}
#panel p{font:13px/1.8 'Microsoft YaHei',sans-serif;color:#cdbfa8;text-align:center;margin-bottom:17px}
#panel label{display:flex;justify-content:space-between;align-items:center;min-height:42px;font:15px 'Microsoft YaHei',sans-serif;border-bottom:1px solid #e4c89521}
#panel input[type=range]{width:145px}
#panel select{background:#122a24;border:0;color:#f2c789;text-align:right}
#panel label input[type=checkbox]{width:19px;height:19px}
.options{display:flex;justify-content:center;align-items:center;gap:31px;margin-top:24px;font:15px 'Microsoft YaHei',sans-serif;color:#e1cda8}
.primary{border:1px solid #b6935b;padding:9px 24px;transition:.25s;background:#1f281c78;color:#ffe1ac;box-shadow:inset 0 0 0 3px #06090960}
.primary:hover{background:#9c743f72}
#post{z-index:2;pointer-events:none;text-align:center;background:radial-gradient(ellipse at center,#0c08037a 0,#0c07034a 50%,transparent 96%);text-shadow:0 2px 15px #100602,0 2px 5px #100602}
#post div{position:absolute;max-width:93vw}
#peace{font:italic clamp(33px,6vw,79px)/1.1 var(--serif)}
#peace small{display:block;margin-top:17px;font:italic clamp(19px,2.8vw,35px) var(--serif)}
#credits{font:italic clamp(31px,6vw,72px) var(--serif)}
#credits em{display:block;font:normal 19px var(--serif);letter-spacing:.25em;margin-top:13px}
#credits small{display:block;font:11px/1.5 Georgia;letter-spacing:.21em;text-transform:uppercase;margin-top:30px}
#gift{position:absolute;bottom:20%;pointer-events:auto;font:italic clamp(17px,2.35vw,29px) var(--serif);padding:.64em 1.32em;color:#ffe4b3;background:linear-gradient(154deg,#19352cfa,#0d221dfa);border:1px solid #e1bc76;outline:1px solid #b38a47;outline-offset:-5px;box-shadow:0 6px 46px #05020178}
#gift:hover{filter:brightness(1.2)}
#end{background:radial-gradient(ellipse 54% 42% at 50% 46%,#100d08,transparent),#000;backdrop-filter:none;text-align:center}
#finalCredit{display:grid;justify-items:center;transform:translateY(-2vh)}
#finalCredit .ornament{width:min(60vw,45vh,370px);color:#e2bd79;margin-bottom:clamp(14px,3.6vh,42px);animation:afterglow 1s ease-out backwards}
#maker{font:italic clamp(16px,min(6.55vw,7.25vh),68px)/1.28 var(--serif);letter-spacing:.018em;white-space:nowrap;color:#f6e4c2;text-shadow:0 0 24px #fbd38e26;animation:afterglow 1.15s ease-out .1s backwards}
#end .options{position:relative;gap:clamp(18px,3.5vw,48px);margin-top:clamp(17px,6vh,65px);animation:afterglow .8s ease-out .5s backwards}
#end .options::before{content:"";position:absolute;width:1px;height:16px;background:#c19c6059}
#end button{display:flex;align-items:center;justify-content:center;gap:10px;min-width:86px;min-height:44px;color:#cfb78f;font:normal clamp(15px,1.3vw,20px) var(--cn);letter-spacing:.13em;transition:color .25s}
#end button:hover,#end button:focus-visible{color:#fff1cd}
#end button svg{width:1.1em;height:1.1em;fill:none;stroke:currentColor;stroke-width:1.6;stroke-linecap:round;stroke-linejoin:round}
@keyframes afterglow{from{opacity:0}to{opacity:1}}
#fail{background:#0a1f1a;text-align:center;padding:10vw;z-index:12}
@media(max-width:710px) and (max-height:620px) and (min-height:471px),(max-width:550px) and (max-height:470px){#pause{padding:calc(max(17px,env(safe-area-inset-top)) + 52px) 0 12px}}
@media(max-width:440px){#panel{padding:22px 7vw}#panel h2{font-size:clamp(22px,7vw,26px)}#panel p{font-size:clamp(12px,3.15vw,13px);text-wrap:balance}#panel .options{gap:7vw}}
@media(max-height:470px){
 #tools.solo #fullscreen{width:40px;padding:0}#tools.solo #fullscreen span{display:none}
 #panel{padding:14px 24px}#panel h2{font-size:23px;margin:0 0 5px}
 #panel p{font-size:12px;line-height:1.5;margin-bottom:5px}#panel label{min-height:32px}
 #panel .options{margin-top:10px}#panel .primary{padding-block:6px}
}
@media(max-width:620px) and (orientation:portrait){#envelope{width:93vw;aspect-ratio:1.08}#envelope h1{font-size:10.6cqw}#envelope h1 span{font-size:13cqw}#envelope .art{top:15cqw}#sign{bottom:24cqw;font-size:4.2cqw}#action{font-size:3.6cqw;bottom:8cqw}#tools button{width:36px;height:36px}}
@media(prefers-reduced-motion:reduce){*{transition:none!important;animation:none!important}}
</style>
<link rel="icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 32 32'%3E%3Crect x='1' y='1' width='30' height='30' rx='6' fill='%23142922'/%3E%3Cpath d='M6 12h20v13H6z' fill='%2391252d'/%3E%3Cpath d='M16 11v14M5 15h22M16 12C-2 9 13 0 16 12C19 0 34 9 16 12' fill='none' stroke='%23ecce86' stroke-width='2'/%3E%3C/svg%3E">
</head>
<body>
<canvas id="screen" aria-label="A Christmas Present"></canvas>
<div id="front">
<button id="envelope" aria-label="打开贺卡" type="button">
<svg class="art" viewBox="0 0 800 490" xmlns="http://www.w3.org/2000/svg">
<defs>
<linearGradient id="ink" x2=".95" y2=".8"><stop stop-color="#9e7839"/><stop offset=".44" stop-color="#f9d487"/><stop offset="1" stop-color="#a17434"/></linearGradient>
<path id="star" d="M0 -14 Q1 -2 8 -1 L12 0 Q2 1 1 8 L0 14 Q-1 1 -11 0 Q-1 -1 0 -14" fill="#e0bb75"/>
<g id="leaf" fill="none" stroke="#c9a25c" stroke-width="1.25"><path d="M0 0 Q-9 -17 -4 -32 Q3 -44 0 -54 Q14 -35 9 -20 Q15 -12 0 0ZM0 0 Q8 -23 0 -44"/></g>
<g id="corner" fill="none" stroke="url(#ink)">
<path d="M38 146 Q62 70 169 37 M46 129 Q36 78 89 56 Q151 36 180 41M36 97 C54 99 76 75 61 61 C45 46 34 77 56 70 M77 39 Q95 81 139 40"/>
<use href="#leaf" transform="translate(59 91) rotate(18)"/><use href="#leaf" transform="translate(67 87) rotate(80) scale(.84)"/><use href="#leaf" transform="translate(89 64) rotate(52) scale(.72)"/>
<path d="M45 150 Q71 122 72 97 M44 150 Q76 128 83 94 M45 150 Q94 130 97 99 M96 60 Q137 82 185 39 M100 55 Q139 85 179 49" stroke-width="1"/>
<circle cx="60" cy="96" r="4" fill="#b78a4c"/><circle cx="69" cy="95" r="4" fill="#92472c"/><circle cx="65" cy="104" r="4" fill="#af4b36"/>
<path d="M45 166 Q45 181 34 185 M159 48 Q188 40 196 27 M35 37 L54 39 L37 54Z"/>
<use href="#star" x="141" y="93"/><use href="#star" transform="translate(98 165) scale(.6)"/>
</g>
<g id="snow" fill="none" stroke="#e5bd78" stroke-width="1.5"><path d="M0 0V-39 M-12 -27 L0 -19 L12 -27 M-8 -35 L0 -29 L8 -35 M-6 -16 L0 -12 L6 -16 M0 -39 L-3 -43 L0 -47 L3 -43 Z"/></g>
</defs>
<use href="#corner"/><use href="#corner" transform="translate(800) scale(-1 1)"/><use href="#corner" transform="translate(0 490) scale(1 -1)"/><use href="#corner" transform="translate(800 490) scale(-1 -1)"/>
<g transform="translate(400 89) scale(.86)"><use href="#snow"/><use href="#snow" transform="rotate(60)"/><use href="#snow" transform="rotate(120)"/><use href="#snow" transform="rotate(180)"/><use href="#snow" transform="rotate(240)"/><use href="#snow" transform="rotate(300)"/><use href="#star"/></g>
<path d="M229 89H327M473 89H571M213 380H322M478 380H587" stroke="url(#ink)"/>
<use href="#star" transform="translate(338 89) scale(.48)"/><use href="#star" transform="translate(462 89) scale(.48)"/>
<use href="#star" transform="translate(117 241) scale(.8)"/><use href="#star" transform="translate(683 241) scale(.8)"/>
</svg>
<h1 class="gild">A Christmas<span>Present</span></h1>
<div id="sign" class="gild">Unaria</div>
<div id="action" class="loading">正在点亮树灯</div>
</button>
</div>
<div id="post" hidden><div id="peace">Merry Christmas.<small>Wishing you a peaceful night.</small></div><div id="credits">A Christmas Present<em>UNARIA</em><small>Three.js &nbsp; · &nbsp; WebGL 2 &nbsp; · &nbsp; GLSL ES 3.00 &nbsp; · &nbsp; Web Audio</small></div><button id="gift" hidden>Open Your Real Christmas Gift</button></div>
<div id="tools" class="solo">
<button id="mute" aria-label="静音 M"><svg viewBox="0 0 24 24"><path d="M3 9H7L12 5V19L7 15H3Z"/><path id="soundmark" d="M15 9Q18 12 15 15 M18 6Q24 12 18 18"/></svg></button>
<button id="cc" aria-label="中文字幕 C"><svg viewBox="0 0 24 24"><rect x="2" y="5" width="20" height="14" rx="3"/><path d="M5 11H10 M13 11H18 M5 15H8 M11 15H18"/></svg></button>
<button id="options" aria-label="暂停与设置 Esc"><svg viewBox="0 0 24 24"><path stroke-width="3" d="M8 5V19 M16 5V19"/></svg></button>
<button id="fullscreen" type="button" aria-label="进入全屏" aria-pressed="false" aria-keyshortcuts="Shift+F" title="进入全屏 (Shift+F)">
<svg viewBox="0 0 24 24" aria-hidden="true"><path class="expand" d="M3 9V4H8 M16 4H21V9 M21 15V20H16 M8 20H3V15"/><path class="shrink" d="M3 9H8V4 M16 4V9H21 M21 15H16V20 M8 20V15H3"/></svg>
<span>全屏</span></button>
</div>
<div id="screenNotice" role="status" hidden></div>
<div id="sub" hidden></div>
<section id="pause" hidden>
<div id="panel">
<h2>A Christmas Present</h2>
<p>拖动环顾，轻触物件。放松双手，镜头会带你继续。<br>约五分钟，含突然的近距离画面和声音。</p>
<label>画质<select id="quality" autocomplete="off"><option value="0">轻量</option><option value="1">标准</option><option value="2">电影</option><option value="3" selected>4K</option></select></label>
<label>音量<input type="range" min="0" max="100" value="80" id="volume"></label>
<label>聆听方式<select id="phones"><option value="1">耳机</option><option value="0">双声道</option></select></label>
<label>字幕<select id="captions"><option value="0">关闭</option><option value="1">简体中文</option><option value="2">English</option></select></label>
<label>减少动态<input type="checkbox" id="steady"></label>
<div class="options"><button id="resume" class="primary">继续</button><button id="restart">重播</button><button id="leave">退出</button></div>
</div></section>
<section id="end" aria-labelledby="maker" hidden>
 <div id="finalCredit">
  <svg class="ornament" viewBox="0 0 400 68" aria-hidden="true">
   <defs>
    <linearGradient id="lastLight" gradientUnits="userSpaceOnUse" x1="0" x2="400"><stop stop-color="currentColor" stop-opacity="0"/><stop offset=".5" stop-color="currentColor"/><stop offset="1" stop-color="currentColor" stop-opacity="0"/></linearGradient>
    <path id="iceRay" d="M0 -6V-24L-2.5 -27L0 -31L2.5 -27L0 -24M-9 -20L0 -13L9 -20M-5 -23L0 -19L5 -23M-4 -10L0 -7L4 -10"/>
   </defs>
   <path d="M0 34H151M249 34H400" stroke="url(#lastLight)"/>
   <path d="M156 34l4 -3 4 3 -4 3zM236 34l4 -3 4 3 -4 3z" fill="currentColor"/>
   <g transform="translate(200 34)" fill="none" stroke="currentColor" stroke-width="1.2" stroke-linejoin="round">
    <use href="#iceRay"/><use href="#iceRay" transform="rotate(60)"/><use href="#iceRay" transform="rotate(120)"/><use href="#iceRay" transform="rotate(180)"/><use href="#iceRay" transform="rotate(240)"/><use href="#iceRay" transform="rotate(300)"/>
    <path d="M0 -6L5.2 -3V3L0 6L-5.2 3V-3Z"/><circle r="1.4" fill="currentColor"/>
   </g>
  </svg>
  <h2 id="maker" lang="en">Made By JesunsWu&amp;Unaria</h2>
  <div class="options">
   <button id="again"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M3 4V10H9M3.5 10A8.5 8.5 0 1 1 5 17"/></svg>重播</button>
   <button id="exit"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M11 4H4V20H11M9 12H21M16 7L21 12L16 17"/></svg>退出</button>
  </div>
 </div>
</section>
<section id="fail" hidden><div><h2>A Christmas Present</h2><p id="error"></p></div></section>
<script>__PLAYER__</script>
</body></html>
````

## src/player.js

````js
import * as T from 'three'
import {v,fade,clamp,smooth as S,TAU} from './atelier.js'
import {createWorld} from './world.js'
import {sound,captions} from './sound.js'
import {sight} from './gaze.js'
import {clips} from 'sound-bank'
import {attackTime} from './attack.js'
import {depth as windingDepth} from './winding.js'
const $=id=>document.getElementById(id),canvas=$('screen')
const studio=location.hash.startsWith('#studio'),testAuto=studio&&location.hash.includes('auto')
let t=0,world,audio,sensor,F,params,last=0,mode='cover',devSpeed=1,wait=false,muted=false,ready=false,requested=false
let hiddenAt=null,mouse=null,barAt=-1000,absolute=null,hiddenPause=false,pointer=0,trace=[],fps=0,frames=0,stamp=0,soundReady=false,shotFrame=0
const waitFrame=()=>new Promise(r=>requestAnimationFrame(r)),now=()=>performance.now()/1000
function fresh(at=0){
 const params={...sensor.reset(at),dx:0,dy:0,manual:false,look:null,returnAge:0,reduce:$('steady').checked,interacted:-1e4,window:0,lookUntil:-1,moveAt:-10,spin:0,swing:0,swingAt:-10,branch:0,pull:0,inspect:0,photoAt:-20}
 return params
}
function resize(){
 if(!world||!ready)return
 world.setSize(+$('quality').value)
 if(mode!=='loading'){draw(true);ui()}
}
function draw(seek=false){
 F=world.frame(t,seek?0:shotFrame,params,seek)
 if(params.manual){params.dx=F.rawYaw;params.dy=F.rawPitch}
 sensor.refresh()
 if(mode==='play'&&soundReady)audio.mixFrame(t,F,sensor.occluded)
}
function audioOptions(){
 audio?.settings(+$('volume').value/100,muted,$('phones').value==='1')
 $('soundmark').setAttribute('d',muted?'M16 9L22 15 M16 15L22 9':'M15 9Q18 12 15 15 M18 6Q24 12 18 18')
 $('mute').ariaLabel=muted?'开启声音 M':'静音 M'
}
const mute=()=>{muted=!muted;audioOptions()}
const fullscreenActive=()=>!!(document.fullscreenElement||document.webkitFullscreenElement)
let noticeTimer
function screenNotice(message){
 const notice=$('screenNotice')
 clearTimeout(noticeTimer)
 notice.textContent=message;notice.hidden=false
 noticeTimer=setTimeout(()=>notice.hidden=true,4200)
}
function syncFullscreen(){
 const active=fullscreenActive(),button=$('fullscreen'),label=active?'退出全屏':'进入全屏'
 button.setAttribute('aria-pressed',String(active))
 button.setAttribute('aria-label',label)
 button.title=label+' (Shift+F)'
 button.querySelector('span').textContent=active?label:'全屏'
 $('screenNotice').hidden=true
 if(mode==='play')barAt=now()
}
function fullscreenFailed(){
 screenNotice(fullscreenActive()?'请按 Esc 或使用浏览器菜单退出全屏。':'未能进入全屏，请检查浏览器的全屏权限。')
}
async function toggleFullscreen(){
 const root=document.documentElement
 try{
  if(fullscreenActive()){
   const close=document.exitFullscreen||document.webkitExitFullscreen
   await close.call(document)
  }else{
   const open=root.requestFullscreen||root.webkitRequestFullscreen
   if(!open)return screenNotice('此浏览器不支持网页全屏。')
   if((document.fullscreenEnabled??document.webkitFullscreenEnabled)===false)
    return screenNotice('此页面没有全屏权限，请在浏览器中单独打开贺卡。')
   await open.call(root)
  }
 }catch{fullscreenFailed()}
}
function subtitles(){
 const lang=+$('captions').value
 $('cc').style.color=lang?'#ffcb5c':''
 if(!lang&&!(muted&&t>=167.9&&t<169.3)){$('sub').hidden=true;return}
 const phrase=captions.find(x=>t>=x[0]&&t<x[1])
 $('sub').hidden=!phrase
 if(phrase){$('sub').className=phrase[0]===167.89?'right':'';$('sub').textContent=phrase[lang===2?2:3]}
}
function ui(){
 const active=mode==='play'||mode==='paused',post=active&&t>=253.32&&t<=270
 $('post').hidden=!post
 if(post){
  $('peace').style.opacity=fade(t,253.38,254.9,258.6,260.32)
  $('credits').style.opacity=fade(t,260.3,261.66,266.22,268.1)
  $('gift').hidden=t<268.88
  $('gift').style.opacity=S(268.88,269.78,t)
 }
 $('end').hidden=mode!=='end'
 $('pause').hidden=mode!=='paused'
 let show=mode==='play'&&(now()-barAt<2.6)&&!F.lock
 $('tools').classList.toggle('solo',mode==='cover'||mode==='paused'||mode==='end')
 $('tools').classList.toggle('active',show)
 canvas.classList.toggle('idle',!show)
 if(active)subtitles();else $('sub').hidden=true
}
function playFrom(at=0){
 mode='play';t=at;wait=false;params=fresh(at);absolute=mouse=null;last=now();stamp=last;trace=[];frames=0;barAt=-5
 audio?.reset(at);audio?.resume();draw(true);ui()
}
function start(){
 requested=true;audio?.resume()
 if(!ready){$('action').textContent='正在点亮树灯';return}
 if(mode!=='cover')return
 mode='opening';$('front').classList.add('unseal');ui()
 const cue=({'#unwrap':52.16,'#open':62.8,'#rules':88.21,'#glance':106.45,'#paper':117.64,'#note':275.78,'#lift':69.3,'#winding':76.9,'#chair':93.35,'#count':134.2,'#under':177.6,'#found':194.9,'#ceiling':224.32,'#finale':285.04})[location.hash]??0
 setTimeout(()=>{if(mode!=='opening')return;$('front').hidden=true;playFrom(cue)},860)
}
function pause(){
 if(mode!=='play')return
 mode='paused';audio?.pause();mouse=null;ui()
}
function resume(){
 if(mode!=='paused'||document.hidden)return
 mode='play';last=now();audio?.resume();ui()
}
function leave(){
 if(fullscreenActive())toggleFullscreen()
 audio?.clear();audio?.pause()
 mode='cover';t=0;params=fresh();wait=false;requested=false
 $('front').classList.remove('unseal');$('front').hidden=false;$('action').textContent='轻触开启'
 draw(true);ui()
}
function exit(){
 mode='end';audio?.clear();audio?.pause();ui()
}
function openGift(){
 if(t<268.88||mode!=='play')return
 // Keep the last displayed offset. The director blends it out during the walk.
 params.seatTurn={x:F.panYaw,y:F.panPitch};params.dx=params.dy=0
 wait=false;t=270.004;last=now();params.manual=false;params.look=absolute=mouse=null;params.returnAge=0
 draw(true);ui()
}
function priority(){
 return F?.lock||t>166.97&&t<168.64||t>216.64&&t<219.52||t>=238.98&&t<245||params?.hold>.65
}
function inputStep(dt){
 let p=params,ago=now()-p.interacted,elapsed=t-p.swingAt
 p.swing=elapsed<4?Math.sin(elapsed*5.4)*.67*Math.exp(-.76*elapsed):0
 p.spin+=dt*7.6*(1-S(0,3,t-p.moveAt))
 p.window+=(Number(t<p.lookUntil&&t<44&&t<245)-p.window)*(1-Math.exp(-1.31*dt))
 if(!mouse&&t>131&&t<136)p.branch=clamp(p.branch+dt*(p.branch>.38?1.6:-.85))
 if(t>136)p.branch=0
 if(t>=63.4)p.pull=0
 p.drag=mouse?.key==='ribbon'&&t<62.86?{side:mouse.dir,mm:clamp((mouse.y-mouse.py)*205/innerHeight,-9,39)}:null
 p.inspect=S(0,.68,t-p.photoAt)*(1-S(2.08,2.89,t-p.photoAt))
 if(t>176&&t<183)p.inspect*=1-S(179.71,180.64,t)
 if(t>44&&t<160)p.inspect*=1-S(44,46.55,t)
 if(t>=291.9)return
 const forced=priority()
 p.manual=!forced&&absolute!==null&&(mouse?.looking||ago<1.72)
 if(p.manual){
  p.seatTurn=null
  // Integrate the exponential filter along the pointer's path between samples.
  // A steady swipe then stays steady even when frames alternate long and short.
  const look=p.look??={yaw:F.aimYaw,pitch:F.aimPitch,lastYaw:F.aimYaw,lastPitch:F.aimPitch}
  const u=26*dt,tail=Math.exp(-u),mean=(1-tail)/u
  const x=(mean-tail)*(look.lastYaw-look.yaw)+(1-mean)*(absolute.yaw-look.yaw)
  const y=(mean-tail)*(look.lastPitch-look.pitch)+(1-mean)*(absolute.pitch-look.pitch)
  const gain=Math.min(1,6.4*dt/Math.max(1e-8,Math.hypot(x,y)))
  look.yaw+=x*gain;look.pitch+=y*gain;p.returnAge=0
  look.lastYaw=absolute.yaw;look.lastPitch=absolute.pitch
 }else{
  if(forced&&mouse?.looking)mouse.blocked=true
  absolute=p.look=null
  // Critically damped return from rest. A forced read can accelerate a return
  // already in progress without restarting it or snapping to the shot.
  if(p.dx||p.dy){
   const u=dt*(forced?7.1:t>45?4.1:2.65)
   const decay=(1+u/(1+p.returnAge))*Math.exp(-u)
   p.returnAge+=u;p.dx*=decay;p.dy*=decay
   if(Math.hypot(p.dx,p.dy)<.00001)p.dx=p.dy=0
  }
 }
}
function advance(dt){
 let p=params,prev=t
 inputStep(dt)
 if(!wait){
  // While pinching the hem, advance the actual performed gesture, including
  // the arms, only as far as the user draws the ribbon. No retying by reversal.
  let step=dt
  // Input moves the common gesture clock, never the brass alone.
  if(t>=79.54&&t<81.584){
    const lead=79.54+2.044*(p.wind||0)-t
    if(mouse?.key==='key'&&now()-mouse.started<4.6)step=Math.min(dt*1.36,Math.max(0,lead))
    else if(lead>0)step=dt*(1+.34*S(0,.34,lead))
  }
  if(t>=60.52&&t<62.86){
    const held=mouse?.key==='ribbon'
    if(held||p.pull>0){
      const ahead=60.52+2.34*p.pull-t
      if(held&&now()-mouse.started<6)step=Math.min(dt*1.64,Math.max(0,ahead))
      else if(ahead>0)step=dt*(1+.49*S(0,.6,ahead))
    }
  }
  t=sensor.advance(p,F,step)
  if(t>=245&&prev<245){p.spin=0;p.moveAt=p.swingAt=-10;p.branch=p.swing=p.pull=0;p.lookUntil=-1}
  if(studio&&p.isHeld&&trace.at(-1)?.why!==p.isHeld)trace.push({at:t,why:p.isHeld})
  if(t>=269.98&&prev<269.98){t=269.98;wait=true;if(testAuto)openGift()}
  // Preserve a last complete contact frame even on a slow GPU.
  if(prev<243.264&&t>=243.279)t=243.264
  t=attackTime(prev,t)
 }
 shotFrame=dt;draw()
 if(t>=300)exit()
}
function frame(ms){
 let cur=ms*.001
 if(mode==='play'&&!document.hidden){
   if(cur-last<.0145){requestAnimationFrame(frame);return}
   let dt=clamp(cur-last,0,.11)*devSpeed
   if(t>242.76&&t<243.34)dt=Math.min(dt,.029)
   if(t>294.3&&t<295.75)dt=Math.min(dt,.11)
   if(dt>0)advance(dt)
   frames++
   if(cur-stamp>=1){fps=frames/(cur-stamp);stamp=cur;frames=0}
   ui()
 }
 last=cur
 requestAnimationFrame(frame)
}
function hit(x,y){
 if(!world||mode!=='play')return ''
 let target=(a,r)=>{let p=a.isVector3?a.clone():a.getWorldPosition(v())
 p.project(world.camera)
 return p.z<1&&p.z>0&&Math.hypot(x-(p.x+1)*innerWidth*.5,y-(1-p.y)*innerHeight*.5)<Math.max(40,r*Math.min(innerWidth,innerHeight))}
 if((t>3&&t<43.35||t>177.2&&t<179.49)&&target(world.room.anchors.photo,t<44?.101:.186))return 'photo'
 if(t>59.76&&t<62.86&&(target(world.present.pt,.278)||target(world.present.ptL,.278)))return 'ribbon'
 if(t>=78.82&&t<81.584&&target(world.actors.hero.anchors.key.localToWorld(v(0,0,-windingDepth*.001)),.203))return 'key'
 if(t>=128&&t<134.53&&target(world.winter.anchors.branch,.42))return 'branch'
 if(t>224.05&&t<225.08)return 'flash'
 if(t<48||t>245&&t<268.9){
  if(target(world.tea.turn,.146))return 'music'
  if(target(world.winter.anchors.ornament,.094))return 'glass'
  if((target(world.winter.anchors.window,.45)||target(v(3.435,1.474,-1.09),.184))&&t<42)return 'snow'
 }
 return ''
}
function act(key){
 if(key==='photo'){if(t-params.photoAt>2.92)params.photoAt=t;absolute=null}
 if(key==='music'){params.moveAt=t;audio?.click('music')}
 if(key==='glass'){params.swingAt=t;audio?.click('glass')}
 if(key==='snow'){params.lookUntil=Math.min(44,t+6.93);absolute=null}
 if(key==='branch')params.branch=Math.max(.58,params.branch)
 if(key==='ribbon'){params.pull=Math.min(1,params.pull+.24);audio?.click('wrap')}
 if(key==='key'&&mouse?.travel<10)params.wind=clamp(Math.max(params.wind||0,(t-79.54)/2.044)+1/3)
 if(key==='flash'&&t<224.99)params.flashAt??=t
}
function attach(){
 $('fullscreen').onclick=e=>{if(e.detail)e.currentTarget.blur();toggleFullscreen()}
 $('tools').onpointermove=()=>{if(mode==='play')barAt=now()}
 for(const event of ['fullscreenchange','webkitfullscreenchange'])document.addEventListener(event,syncFullscreen)
 for(const event of ['fullscreenerror','webkitfullscreenerror'])document.addEventListener(event,fullscreenFailed)
 syncFullscreen()
 $('envelope').onclick=start;$('mute').onclick=mute;$('options').onclick=pause;$('resume').onclick=resume
 $('gift').onclick=openGift;$('leave').onclick=leave;$('exit').onclick=leave;$('again').onclick=$('restart').onclick=()=>playFrom()
 $('volume').oninput=()=>{muted=false;audioOptions()};$('phones').onchange=audioOptions
 $('quality').onchange=resize;$('steady').onchange=()=>params.reduce=$('steady').checked
 $('cc').onclick=()=>{$('captions').value=+$('captions').value?'0':'1';subtitles()}
 $('captions').onchange=subtitles
 canvas.onpointerdown=e=>{
  if(mode!=='play'||!e.isPrimary||mouse)return
  barAt=now();canvas.setPointerCapture(e.pointerId)
  mouse={id:e.pointerId,x:e.clientX,y:e.clientY,px:e.clientX,py:e.clientY,travel:0,key:hit(e.clientX,e.clientY),started:now(),wound:clamp((t-79.54)/2.044),taken:clamp((t-60.52)/2.34),dir:e.clientX<innerWidth*.5?-1:1}
 }
 canvas.onpointermove=e=>{
   if(mode!=='play'||!e.isPrimary)return
   barAt=now()
   if(!mouse){canvas.classList.toggle('hot',!!hit(e.clientX,e.clientY));return}
   if(e.pointerId!==mouse.id||mouse.blocked)return
   const dx=e.clientX-mouse.px,dy=e.clientY-mouse.py;mouse.px=e.clientX;mouse.py=e.clientY
   mouse.travel+=Math.hypot(dx,dy)
   if(mouse.travel<4||priority())return
   const d=mouse.travel/Math.min(innerWidth,innerHeight)
   if(mouse.key==='ribbon'){
    const along=(e.clientX-mouse.x)*mouse.dir+.16*Math.max(0,e.clientY-mouse.y)
    params.pull=Math.max(params.pull,clamp(mouse.taken+along/(.257*Math.min(innerWidth,innerHeight))))
    return
   }
   if(mouse.key==='key'){params.wind=clamp(Math.max(params.wind||0,mouse.wound+d*2.55));return}
   if(mouse.key==='branch'){params.branch=clamp(d*3.92);return}
   if(mouse.key==='glass')params.swingAt=t-.19
   const gain=Math.min(.0067,3.4/innerWidth)*(params.reduce?.67:1)
   mouse.looking=true
   if(!absolute)absolute={yaw:F.aimYaw,pitch:F.aimPitch}
   absolute.yaw+=dx*gain;absolute.pitch=clamp(absolute.pitch+dy*gain,-1.46,1.47)
   params.interacted=now()
 }
 canvas.onpointerup=e=>{
   if(e.pointerId!==mouse?.id)return
   if(mouse.looking)params.interacted=now()
   if(mouse.travel<10||['ribbon','key','branch'].includes(mouse.key))act(mouse.key)
   mouse=null
 }
 canvas.onlostpointercapture=canvas.onpointercancel=e=>{if(e.pointerId===mouse?.id)mouse=null}
 addEventListener('keydown',e=>{
  if(e.isComposing||e.ctrlKey||e.metaKey||e.altKey)return
  if(e.code==='KeyF'&&e.shiftKey){e.preventDefault();if(!e.repeat)toggleFullscreen();return}
  if(e.code==='Escape'&&e.repeat)return
  if(e.code==='Escape'&&fullscreenActive()){toggleFullscreen();return}
  if(e.target.matches('input,select'))return
  if(e.code==='Space'&&e.target===$('fullscreen'))return
  if(e.code==='Escape'){mode==='play'?pause():resume();return}
  if(e.code==='Space'&&mode!=='cover'){e.preventDefault();if(wait)openGift();else mode==='play'?pause():resume()}
  if(e.code==='KeyM')mute()
  if(e.code==='KeyC')$('cc').click()
  if(e.code==='KeyF'&&t>224&&t<225.18)act('flash')
  if(studio&&e.code==='KeyJ'&&mode==='play')window.studio.seek(Math.min(299,t+10),true)
 })
 const suspend=()=>{
   if(mode==='play'){hiddenAt=t;hiddenPause=true;pause()}
 }
 const restore=()=>{
   if(!document.hidden&&hiddenPause){hiddenPause=false;resume()}
 }
 document.addEventListener('visibilitychange',()=>document.hidden?suspend():restore())
 document.addEventListener('freeze',suspend)
 document.addEventListener('resume',restore)
 addEventListener('blur',suspend)
 addEventListener('focus',restore)
 addEventListener('pagehide',suspend)
 addEventListener('pageshow',restore)
 addEventListener('resize',resize)
 canvas.addEventListener('webglcontextlost',e=>{e.preventDefault();pause();fail('图形设备暂时不可用。请关闭其他占用显卡的页面后刷新。')})
}
function fail(msg){$('fail').hidden=false;$('error').textContent=msg}
async function boot(){
 attach()
 $('steady').checked=matchMedia('(prefers-reduced-motion: reduce)').matches
 $('quality').value='3'
 try{audio=sound(clips);audio.ready.then(()=>{audioOptions();soundReady=true}).catch(e=>{console.warn('音频解码未完成',e);$('captions').value='1'})}catch{$('captions').value='1'}
 await waitFrame();await waitFrame()
 world=createWorld(canvas);sensor=sight(world);params=fresh()
 world.setSize(+$('quality').value)
 await world.prepare()
 // Exercise material variants including fractured porcelain before starting the clock.
 const shots=[5,26,40,51.16,58.64,60.6,62.14,65.23,68,80.6,99,120.6,168.27,186.43,206.7,233.33,240.31,282.3,295.4,5]
 for(let i=0;i<shots.length;i++){
  await waitFrame()
  world.frame(shots[i],0,{dx:0,dy:0},true)
  if(i===0)$('action').textContent='正在系上缎带'
  if(i===8)$('action').textContent='正在落款'
 }
 world.setSize(+$('quality').value)
 ready=true;$('action').textContent='轻触开启';$('action').classList.remove('loading')
 if(studio){
  window.studio={world,audio,sensor,seek(at,play=false){
    t=at;wait=false;params=fresh(at);absolute=null;mouse=null;audio?.reset(t)
    $('front').hidden=true;mode=play?'play':'studio';last=now();if(play)audio?.resume();else audio?.pause()
    draw(true);ui();return this.info()
   },get state(){return params},info:()=>({t,mode,wait,fps,hiddenAt,audio:audio?.context.state,soundReady,trace,hold:params?.hold,why:params?.isHeld,beats:params?.beats,escape:params?.escape,people:params?.people?.slice(-5),...world.info()}),
   set speed(n){devSpeed=clamp(n,.1,8)},get speed(){return devSpeed},
   play:()=>playFrom(),pause,resume,exit:leave,frame(at,opt={}){t=at;params={...fresh(at),...opt};mode='studio';$('front').hidden=true;draw(true);ui();return canvas.toDataURL('image/jpeg',.96)}}
 }
 if(requested)start()
 requestAnimationFrame(frame)
}
boot().catch(e=>{console.error(e);fail('此作品需要 WebGL 2 和硬件加速。请使用支持该功能的 Chrome、Edge、Safari 或 Firefox。')})
````

## src/director.js

````js
import {passThrough,breathe,parcelPosition} from './footing.js'
import * as T from 'three'
import {v,clamp,mix,smooth as S,fade,TAU} from './atelier.js'
const start=[0,1.15,3.35,.314,.357,-.8,74],chair=[-.283,.568,.493,.151,.262,-.36,49]
const fir=[1.484,.436,.613,1.568,.174,-.228,46],under=[-.065,.196,-4.57,0,.098,-5.314,41]
const beam=[0,1.15,3.28,0,4.36,1.80,67]
const lap=[0,1.020,3.39,0,.770,3.073,49]
const letter=[0,1.082,3.138,-.044,.904,2.536,39]
const kf=[
 [0,...start],[7,...start],[10.5,-.024,1.109,3.226,-.126,.588,2.26,66],[13,-.043,1.128,3.192,-.212,.605,1.936,61],
 [20,.023,1.162,3.301,.513,1.032,-1.4,74],[26,.047,1.182,3.317,1.78,2.192,-.84,79],
 [33,.085,1.158,3.325,3.45,1.374,.372,71],[39,-.015,1.16,3.316,-1.82,1.325,-3.52,57],
 [44,.023,1.129,3.265,.315,.652,1.899,49],[47,.032,1.15,3.32,.34,.624,1.935,53],
 [49,.11,1.194,3.116,1.39,.166,.55,65],[51,.922,1.571,2.637,1.39,.166,.55,69],
 [53,1.321,1.503,1.427,1.39,.18,.55,65],[56,1.399,.793,1.082,1.39,.224,.60,49],
 [58.28,1.399,.755,1.031,1.41,.447,.719,43],[59.52,1.399,.755,1.031,1.41,.447,.719,43],
 [60.33,1.42,.64,.884,1.391,.258,.522,49],[61.18,1.411,.656,.878,1.391,.266,.531,51],
 [62.74,1.363,.795,1.08,1.392,.253,.59,65],[63.94,1.371,.744,1.078,1.435,.213,.718,56],
 [64.57,1.365,.776,1.082,1.436,.257,.703,54],[65.46,1.364,.754,.975,1.393,.214,.569,57],
 [68,1.337,.788,.775,1.39,.111,.542,66],[70.7,1.344,.571,.571,1.39,.119,.398,44],
 [72,1.344,.571,.571,1.39,.119,.398,44],
 [75,1.398,.781,1.13,1.39,.605,.594,47],[77,1.386,.824,1.121,1.39,.698,.632,41],
 [79.54,1.267,.674,1.049,1.405,.601,.698,46],[81.78,1.225,.656,1.026,1.407,.594,.697,44],
 [83.6,1.378,.827,1.144,1.39,.701,.633,37],[88,1.378,.827,1.144,1.39,.701,.633,37],
 [90.1,1.362,.62,.837,1.39,.096,.611,38],[91.5,1.362,.62,.837,1.39,.096,.611,38],
 [93.8,.903,1.385,.902,.67,1.131,.46,63],[96,-.154,.874,.404,.221,.416,-.30,57],
 [98,...chair],[100.8,...chair],
 [102.5,-.27,.59,.499,3.45,1.58,1.15,66],[104,-.27,.59,.499,3.45,1.58,1.15,66],[105.7,...chair],[106.9,...chair],
 [108.3,-.293,.57,.507,.33,.62,1.89,63],[109.7,-.293,.57,.507,.33,.62,1.89,63],[111.2,-.283,.568,.493,.139,.207,-.36,54],[112.6,-.283,.568,.493,.139,.207,-.36,54],
 [114,-.266,.56,.493,-1.87,.48,-3.56,55],[115.6,-.266,.56,.493,-1.87,.48,-3.56,55],[116.9,-.283,.568,.493,.139,.205,-.36,54],[118.2,-.283,.568,.493,.139,.205,-.36,54],
 [119.7,-.29,.529,.476,-.93,.104,.865,61],[121.7,-.29,.529,.476,-.93,.104,.865,61],[123.3,...chair],[125.4,...chair],
 [128,-.25,.62,.58,1.51,.116,-.2,55],[130,.8,.634,.789,1.56,.182,-.196,56],[132,1.449,.501,.611,1.566,.149,-.197,55],
 [135,...fir],[138.5,1.50,.362,.436,1.57,.217,-.22,37],[141.6,1.50,.362,.436,1.57,.217,-.22,37],
 [144,...fir],[153,...fir],[159.2,1.42,.513,.714,1.56,.168,-.22,49],[164.5,1.462,.432,.571,1.57,.193,-.22,43.8],
 [168.7,1.455,.417,.547,1.57,.193,-.22,42.6],
 [170.4,1.397,.543,.693,3.1,.876,2.64,62],[172,1.32,.81,.88,.12,1.07,3.59,74],[173.5,1.32,.81,.88,.12,1.07,3.59,74],
 [176,1.31,.712,.752,1.57,.16,-.22,52],[177,1.31,.712,.752,1.57,.16,-.22,52],
 [177.87,.783,1.347,-.175,-1.1,1.25,-3.32,69],
 [179,.101,1.524,-1.61,-1.87,1.59,-3.31,46],[180.4,.077,1.529,-2.63,-.108,.687,-5.79,64],
 [182.5,.028,.661,-4.024,.01,.178,-5.342,62],[184.1,...under],
 [187.4,.084,.151,-4.667,.013,.096,-5.306,34],[190,-.112,.179,-4.687,-.021,.098,-5.38,37.8],
 [191.98,.029,.196,-4.751,-.293,.106,-6.6,42],[194,.076,.973,-4.215,.061,.32,-6.938,74],
 [196,.117,1.49,-2.178,-3.09,2.79,2.13,47],[198,.119,1.504,-2.176,-3.09,2.73,2.17,38],
 [200,.093,1.434,-2.591,0,.859,-6.288,55],[203.4,.093,1.434,-2.591,0,.712,-6.288,51],
 [206,-.404,1.416,-1.64,.27,2.449,3.06,81],[209,-.801,1.487,-.058,-.072,1.652,3.04,81],
 [211.5,-.951,1.422,1.343,-2.916,1.59,1.604,70],[213.27,-.916,1.433,2.446,-1.28,.962,3.253,64],[214,-.622,1.416,2.62,-1.16,.914,3.129,68],[215.45,-.08,1.353,2.982,-1.11,.904,3.103,62],
 [216.65,.035,1.158,3.293,-.28,.292,1.39,76],
 [217.227,.032,1.15,3.297,.62,.637,1.746,69],
 [217.941,.069,1.152,3.341,.229,1.263,3.708,42],
 [218.854,.088,1.16,3.382,.236,1.253,3.699,39],
 [220.4,.025,1.16,3.291,.268,1.201,3.72,48],
 [224.8,0,1.15,3.28,-3.09,2.72,2.23,70],[226.4,0,1.15,3.28,-3.09,2.72,2.23,70],
 [228.7,0,1.15,3.28,.069,.91,-5.49,63],[230.9,0,1.15,3.28,1.153,.72,3.121,66],
 [231.9,0,1.15,3.28,.336,.624,1.9,59],[233.3,-.056,1.023,3.088,-.093,.505,2.17,37],
 [234.8,-.056,1.023,3.088,-.093,.505,2.17,37],[236.8,0,1.15,3.28,-.29,3.95,-1.018,68],
 [238,0,1.15,3.28,-.143,4.49,.621,66],[239.6,...beam],[240.8,...beam],[242.48,-.023,1.14,3.28,.002,4.447,2.038,61],[245,-.023,1.14,3.28,.002,4.447,2.038,61],
 [245.001,...start],[253,...start],[260,-.012,1.15,3.35,-.274,.719,-1.047,73],[266,...start],[270,...start],
 [271.22,1.008,1.436,2.51,1.39,.163,.591,67],[272.69,1.389,.741,1.097,1.39,.147,.577,58],
 [273.2,1.318,.864,1.239,1.349,.312,.619,56],[274.27,.709,1.401,1.924,.679,.819,1.332,64],
 [275.75,.013,1.156,2.84,0,.625,1.961,53],[278,.014,1.28,2.717,0,.54,1.974,53],
 [280.25,.019,1.173,2.473,0,.528,1.989,51],[282.1,...letter],[285.08,...letter],
 [286.8,-.056,1.13,3.042,0,.535,2.848,38],[288.53,-.097,1.11,3.079,-.037,.605,2.938,35],
 [290,-.183,.966,3.173,-.1,.624,2.995,37.5],[291.9,...lap],[295.4,...lap],[299,...lap]
]
const coords=kf.map(([t,x,y,z,a,b,c,fov])=>{
 const aim=v(a-x,b-y,c-z)
 return {t,pos:v(x,y,z),yaw:Math.atan2(-aim.x,-aim.z),pitch:Math.atan2(aim.y,Math.hypot(aim.x,aim.z)),fov,focus:aim.length()}
})
const wrap=a=>Math.atan2(Math.sin(a),Math.cos(a))
export function cameraAt(F,input){
 const t=F.time,c=F.camera
 let i=0;while(i<coords.length-2&&coords[i+1].t<=t)i++
 const a=coords[i],b=coords[i+1],f=S(a.t,b.t,t)
 c.position.lerpVectors(a.pos,b.pos,f)
 passThrough(coords,i,t,c)
 const turn=wrap(b.yaw-a.yaw)
 // A glance precedes the shoulders. Hands and objects stay on their
 // original world-space marks throughout the move.
 const react=(t>=47&&t<55||t>100.8&&t<118.2||t>168.7&&t<182.5||t>=194&&t<216.65||t>=225&&t<232||t>=270&&t<272.69)
 const lead=react&&!F.reduce?Math.min(.37,.116+.1*Math.abs(turn))*.5*(1-Math.cos(f*TAU)):0
 let yaw=a.yaw+turn*(f+lead*.36),pitch=mix(a.pitch,b.pitch,f+lead*.242),hfov=mix(a.fov,b.fov,f)
 const [nod,bank]=breathe(F,t,yaw)
 pitch+=nod
 if(t>272.68&&t<275.75){
   const gift=v(),weight=fade(t,272.68,273.46,275.24,275.75)
   parcelPosition(t,gift)
   gift.y+=.127
   gift.sub(c.position)
   yaw+=weight*wrap(Math.atan2(-gift.x,-gift.z)-yaw)
   pitch=mix(pitch,Math.atan2(gift.y,Math.hypot(gift.x,gift.z)),weight)
   hfov+=5*weight
 }
 if(!F.reduce){
   const counter=turn*Math.sin(Math.PI*f)
   if(react){
     c.position.x-=.028*counter*Math.cos(yaw)
     c.position.z+=.028*counter*Math.sin(yaw)
   }
 }
 const back=(input.window||0)*fade(t,0,1,44,49)
 if(back>0){c.position.lerp(v(2.53,1.37,1.32),back);yaw+=wrap(-1.409-yaw)*back;pitch*=1-back}
 const recoil=F.reduce?0:S(295.538,295.679,t)
 const roll=bank+(F.reduce?0:fade(t,243.16,243.29,244,245)*.168)-.071*recoil
 if(t>=242.5&&t<245){
    // Follow the face as its fall leaves the cone of the torch.
    pitch+=.16*S(242.5,243.15,t)
    hfov-=28*S(243.135,243.238,t)
 }
 if(t>=295){
   const u=t-295
   const jolt=F.reduce?0:fade(u,.143,.17,.172,.211)
   // Avoid a zoom out which gives away the next forward movement.
   const lockOn=fade(u,.082,.174,.367,.611)
   hfov-= (F.reduce?2.2:6.1)*lockOn+2.1*S(.469,.658,u)
   pitch-=.018*S(.146,.303,u)-.021*recoil-.005*jolt
   c.position.z+=.026*recoil
   c.position.y+=.008*recoil
 }
 // Resolve the user's world-space bearing against this frame's track. Feeding
 // back the previous frame's composite angle imprints frame-time changes on a pan.
 F.panYaw=input.look?wrap(input.look.yaw-yaw):input.dx
 F.panPitch=input.look?input.look.pitch-pitch:input.dy
 F.rawYaw=F.panYaw;F.rawPitch=F.panPitch
 let limit=1-S(290.4,291.78,t)
 if(t>216.64&&t<219.57)limit*=1-fade(t,216.64,217.64,219.38,219.55)
 limit*=1-fade(t,166.97,167.26,168.69,169.34)
 limit*=1-fade(t,238.94,239.39,244.82,245)
 // Keep the head turn responsive even after taking the last gift.
 // Ease into the reading pose before the hands lower the note.
 if(t>=270){
   const w=S(270,271.385,t)
   const read=S(279.81,281.92,t)
   const turns=mix(.68,.146,read),tilt=mix(.47,.073,read)
   F.panYaw=mix(F.panYaw,turns*Math.tanh(F.panYaw/turns),w)
   F.panPitch=mix(F.panPitch,tilt*Math.tanh(F.panPitch/tilt),w)
   if(input.seatTurn&&!input.manual){
     F.panYaw=input.seatTurn.x*(1-S(270,271.22,t))
     F.panPitch=input.seatTurn.y*(1-S(270,271.22,t))
   }
 }
 if(t>183.48&&t<190.45)c.position.x+=clamp(-F.panYaw*.21,-.127,.127)*fade(t,183.48,184,190,190.45)
 F.pivot=c.position.clone()
 const glance=clamp(F.panYaw*limit,-1.33,1.33),dip=clamp(F.panPitch*limit,-.83,.82)
 const neck=(F.reduce?0:.071)*(1-.83*fade(t,54,55.72,98.08,100)-.77*fade(t,179.7,183.4,192,194)-.75*S(278,280,t))
 // The eyes rotate about a point just behind them. This gives the
 // player lateral parallax when looking past a chair leg or window edge.
 c.position.x-=neck*(Math.sin(yaw+glance)-Math.sin(yaw))
 c.position.z-=neck*(Math.cos(yaw+glance)-Math.cos(yaw))
 c.position.y+=neck*.47*Math.sin(dip)
 yaw+=F.panYaw*limit;pitch+=F.panPitch*limit
 // Optional glance at the framed photograph, while the clock keeps running.
 const inspect=input.inspect||0
 let photoFocus=0
 if(inspect>0){
   const aim=v(-1.87,1.585,-3.298).sub(c.position)
   photoFocus=aim.length()
   yaw+=wrap(Math.atan2(-aim.x,-aim.z)-yaw)*inspect
   pitch=mix(pitch,Math.atan2(aim.y,Math.hypot(aim.x,aim.z)),inspect)
   const framing=Math.atan(.503/photoFocus)*360/Math.PI
   hfov=mix(hfov,framing,inspect)
 }
 if(t>223&&t<238.94)pitch=Math.min(pitch,.568+S(234.5,238.94,t))
 // Narrow phones need a small pan to keep both eyes in view on push-off.
 if(c.aspect<.73&&!F.manual)yaw-=.087*clamp((.73-c.aspect)/.27)*fade(t,190.27,190.61,190.79,191.26)
 c.rotation.set(clamp(pitch,-1.53,1.533),yaw,roll,'YXZ')
 let wide=Math.min(1.825,Math.max(1.06,c.aspect)),angle=Math.tan(hfov*Math.PI/360)
 c.fov=2*Math.atan(angle/wide)*180/Math.PI
 if(c.aspect<1.06){let protect=fade(t,55.3,57.97,60.07,62.66);c.fov=Math.min(94,c.fov+Math.min(22,(1.06-c.aspect)*46)+protect*13)}
 c.updateProjectionMatrix();c.updateMatrixWorld()
 F.focus=mix(a.focus,b.focus,f);if(t<8||t>=245&&t<254)F.focus=mix(1.444,F.focus,S(3.4,7.99,t>=245?t-245:t));F.focus=mix(F.focus,photoFocus,inspect);if(t>217.59&&t<219.5)F.focus=mix(F.focus,c.position.distanceTo(v(.225,1.275,3.693)),fade(t,217.59,217.97,219.38,219.5));F.aimYaw=yaw;F.aimPitch=pitch
 F.aperture=1.28*(1-S(3.6,5.4,t>=245?t-245:t))+1.5*fade(t,9,11,15,18)+1.82*fade(t,42,44,47,49)+1.57*fade(t,56,58,91,94)+1.75*fade(t,134,135,142,144)+1.72*fade(t,183,185,190,192)+1.26*fade(t,217.59,218,219.31,219.58)+1.1*fade(t,232,233,235,236)+2.6*fade(t,280,281,294.95,295.1)
}
export const chairTimes=[101.92,107.94,113.64,119.23],changes=[.42,.46,.48,2.38]
export function stage(t,dt,camera,input,q,seek=false){
 const F={time:t,dt,camera,quality:q,seek,reduce:input.reduce,manual:input.manual,lock:t>=290.4||t>217.45&&t<219.5||t>=239.45&&t<245}
 F.clickAt=Math.min(224.99,input.flashAt??224.99)
 const warm=t<144||t>=245,lights=t<219.36,back=t>=245,flash=fade(t,F.clickAt,F.clickAt+.145,243.23,243.27)
 F.room=warm?1:(1-S(147.1,151.55,t))
 F.fire=lights||back?1:0
 F.tree=warm?1:1-S(155.78,155.86,t)
 F.dining=warm?1:Math.max(1-S(152.98,153.107,t),.77*fade(t,199.87,200.12,219.26,219.38))
 F.stairs=warm?1:Math.max(1-S(154.39,154.5,t),.98*fade(t,195.47,195.75,219.26,219.38))
 F.reveal=fade(t,204.82,205.26,219.24,219.39)
 F.wind=input.wind||0;F.torch=flash
 F.exposure=1.01+.343*fade(t,152,156,219,219.42)+.2*flash
 F.black=Math.max(fade(t,219.38,219.55,F.clickAt-.09,F.clickAt+.2),fade(t,243.26,243.28,245,245.001),S(295.672,295.692,t))
 F.photoChanged=t>=172&&t<245;F.branch=Math.max(input.branch||0,fade(t,131.68,133.76,177,178))
 F.snowSlip=t>=102.26&&t<=105?t-102.26:-1;F.clink=t>=106.9&&t<109?t-106.9:0
 F.ornament=input.swing||0;F.spin=input.spin||0;F.pull=input.pull||0;F.drag=input.drag||null
 F.spotted=input.spotted??0;F.escape=input.escape??S(170.23,173.36,t);F.people=input.people;F.beats=chairTimes.map((a,i)=>input.beats?.[i]??S(a,a+changes[i],t))
 F.rock=fade(t,96.7,97.5,104,107)*.066*Math.sin((t-97.4)*4.46)+fade(t,112,113,118.7,120)*F.beats[2]*.104+fade(t,119,120,128,132)*.115*Math.sin(t*5.27)
 cameraAt(F,input)
 return F
}
````

## src/world.js

````js
import * as T from 'three'
import {arrange,directLightGuards} from './visibility.js'
import {inlay} from './varnish.js'
import {pictures} from './roomPalette.js'
import {createRoom} from './room.js'
import {createWinter} from './winter.js'
import {createTea} from './tea.js'
import {createPresent} from './present.js'
import {lighting,optics} from './optics.js'
import {cast} from './actors.js'
import {viewpoint} from './viewer.js'
import {solstice} from './solstice.js'
import {stage} from './director.js'
export function createWorld(canvas){
 directLightGuards()
 const gl=canvas.getContext('webgl2',{alpha:false,antialias:false,powerPreference:'high-performance'})
 if(!gl)throw new Error('WebGL 2')
 const renderer=new T.WebGLRenderer({canvas,context:gl,antialias:false,alpha:false})
 renderer.info.autoReset=false
 const scene=new T.Scene(),camera=new T.PerspectiveCamera(46,1,.006,49),adjust=optics(renderer,camera)
 let q=1,shape=adjust.size(q),stats
 const detail=solstice(scene),light=lighting(scene,renderer),room=createRoom(),winter=createWinter(),tea=createTea(scene),present=createPresent(scene)
 scene.add(room.root,winter.root)
 const reflectTable=inlay(room,tea)
 // The winter module culls windows behind the viewer. Their occlusion of the moon
 // is still visible on the rug, so keep a shadow-only copy of the actual joinery.
 const veil=new T.MeshBasicMaterial({depthWrite:false,colorWrite:false,side:T.DoubleSide})
 winter.root.updateWorldMatrix(true,true)
 winter.root.traverse(o=>{
   if(o.isMesh&&['Carved window sash','Velvet drape'].includes(o.name)){
     const caster=o.clone(false)
     caster.material=veil;caster.matrix.copy(o.matrixWorld);caster.matrixAutoUpdate=false
     caster.castShadow=true;caster.receiveShadow=false;caster.name='Moon occluder'
     scene.add(caster)
   }
 })
 const actors=cast(scene,room),viewer=viewpoint(scene,actors,tea,present,winter)
 // Front-to-back for the expensive close-ups. Opaque porcelain and cloth
 // reject fragments of the illuminated needles and pane glass behind them.
 arrange(viewer,present,actors)
 const setSize=quality=>{q=quality;shape=adjust.size(q);return shape}
 let F
 function frame(t,dt=0,input={},seek=true,skip=false){
  F=stage(t,dt,camera,{dx:0,dy:0,...input},q,seek)
  const roomFrame=t>=245?{...F,time:t-245,snowSlip:-1}:F
  room.update(roomFrame);winter.update(roomFrame);tea.update(F);reflectTable(F);detail(F);present.update(F);actors.update(F);viewer.update(F);light(F)
  if(!skip)stats=adjust.render(scene,F)
  return F
 }
 async function prepare(){
  await Promise.all(pictures)
  renderer.setRenderTarget(adjust.main)
  await renderer.compileAsync(scene,camera)
  renderer.setRenderTarget(null)
 }
 return {scene,camera,renderer,prepare,room,winter,tea,present,actors,viewer,frame,setSize,info:()=>({...stats,shape,hdr:adjust.hf,version:T.REVISION})}
}
````

## build.mjs

````js
import { build } from 'esbuild'
import fs from 'node:fs'
const clips=Object.fromEntries(fs.readdirSync('assets').filter(p=>p.endsWith('.mp3')).map(p=>[p.slice(0,-4),fs.readFileSync('assets/'+p).toString('base64')]))
const poster=fs.readFileSync('assets/poster.jpg')
const player=await build({entryPoints:['src/player.js'],target:'es2022',bundle:true,minify:true,format:'iife',legalComments:'inline',write:false,loader:{'.glsl':'text','.png':'dataurl'},plugins:[{name:'audio',setup(b){
 b.onResolve({filter:/^sound-bank$/},()=>({path:'dubs',namespace:'tracks'}))
 b.onLoad({filter:/.*/,namespace:'tracks'},()=>({contents:'export const clips='+JSON.stringify(clips)}))
}}]})
const js=player.outputFiles[0].text.replaceAll(/<\/script/gi,'<\\/script')
const page=fs.readFileSync('card.html','utf8').replace('__POSTER__',()=> 'data:image/jpeg;base64,'+poster.toString('base64')).replace('__PLAYER__',()=>js)
fs.mkdirSync('dist',{recursive:true});fs.writeFileSync('dist/index.html',page+'\n<!--\n'+fs.readFileSync('node_modules/three/LICENSE','utf8')+'\n-->\n');fs.writeFileSync('dist/poster.jpg',poster)
fs.copyFileSync('node_modules/three/LICENSE','dist/THREE-LICENSE.txt')
console.log((Buffer.byteLength(page)/1048576).toFixed(2)+' MiB · '+Object.keys(clips).length+' local audio masters · dist/index.html')
````

## src/actors.js

````js
import {stare,shadeCollar} from './dollMaterials.js'
import {glassReflections} from './catchlights.js'
import {stalk} from './stalk.js'
import {falling,afterFallPose} from './falling.js'
import {atYourShoulder,uncoverOne,leanOut} from './beside.js'
import {lastPose} from "./lastPose.js"
import * as T from 'three'
import {winding} from './winding.js'
import {createDoll} from './doll.js'
import {setDown,restOnCushion,fitHem} from './seating.js'
import {v,TAU,smooth as S,clamp,mix,fade,shade,rng} from './atelier.js'
const PI=Math.PI,sz=[.19,.095,0],ease=S
import {jawMotion,groupJaw} from './dollVoice.js'
const parkour=[[.2,.185,-.36],[.064,.211,-.315],[-.055,.202,-.215],[.072,.202,-.105],[.36,.202,-.052],[.72,.202,-.061],[1.06,.202,-.094],[1.36,.202,-.17],[1.57,.049,-.22]]
const sneak=new T.CatmullRomCurve3(parkour.map(k=>v(...k)))
export const lastTurn=295,release=242.476
function hang(q,x,y,z,theta=0){
 q.rotation.set(1.242+theta,0,PI,'XYZ')
 q.position.set(x,y,z)
}
export function cast(scene,room){
 const hero=createDoll(),{root,anchors,bear}=hero;scene.add(root)
 const shadow=shade(scene,0,.012,0,.36,.38,.86),bearShade=shade(scene,0,.013,0,.24,.19,.82)
 const crowd=Array.from({length:44},(_,i)=>{let d=createDoll({detail:'crowd',seed:i+1});scene.add(d.root);d.crowd.castShadow=true;d.root.visible=false;d.seed=i;d.shadow=shade(scene,0,.014,0,.29,.3,.84);d.shadow.visible=false;return d})
 const reflect=glassReflections(scene,crowd)
 const places=[]
 const seat=(x,y,z,yaw=0,sit=1)=>places.push({x,y:y+(sit?.031:.191),z,yaw,sit})
 for(let j=0;j<3;j++)seat(-3.09,2.45+j*.175,1.92+j*.27,PI)
 for(let x of [-1,1])for(let j=0;j<3;j++)seat(.665*x,.46,-5.55-j*.8,-x*PI*.5)
 for(let i=-4;i<=4;i++)seat(i*.536+(i===0?.12:0),3.58,Math.abs(i)<3?3.85:2.79,PI)
 // A human-sized gap between the skirts. The seventh sits above it on
 // the piping, leaving the cushion under the spectator actually clear.
 for(let i=-3;i<=3;i++){
   if(!i)seat(-.484,1.069,3.719,PI)
   else seat(Math.sign(i)*(.334+.249*(Math.abs(i)-1)),.445,2.91,PI)
 }
 for(let x of [-1,1])for(let z of [3.06,3.41])seat(x*1.158,.71,z,PI+x*.82)
 for(let z of [1.12,1.36,1.81,2.16])seat(-3.045,1.32,z,PI/2)
 for(let x of [-2.41,-1.35])seat(x,1.323,-3.232)
 for(let i=0;i<4;i++)seat(.55*Math.cos(i*1.57),3.17,-6.35+.55*Math.sin(i*1.57))
 for(let p of [[-1.225,.29],[-.676,-.086],[.724,.693],[-1.371,1.425],[1.34,1.22]])seat(p[0],.011,p[1],0,0)
 const yAxis=v(0,1,0),q=new T.Quaternion(),rnd=rng(35)
 const hangs=Array.from({length:44},(_,i)=>{
    const row=Math.floor(i/11),col=i%11-5
    const n=rnd(),angle=.41+n*.84,beam=row<2?.79:2.30
    let x=col*.418+(rnd()-.5)*.129+(row%2?.162:-.095)
    const cross=[0,10,11,21,22,32,33,43,1,20,23,42,27,38].indexOf(i)
    const tilt=.385*Math.sin(7.1*i)
    if(cross>=0){
      // Longer braces also have occupants. At least a shoe grips each beam.
      const [peg,z]=[[-1.78,1.289],[1.47,1.15],[-1.78,1.67],[1.47,1.53],
        [-1.78,2.075],[1.47,2.01],[-1.78,2.747],[1.47,2.754],
        [-.175,1.373],[-.175,1.887],[-1.78,3.23],[-.175,3.041],
        [1.47,3.18],[-.175,.434]][cross]
      const pitch=peg===-.175?.476+.389*n:.444+.581*n
      return [peg+.189*Math.sin(tilt),4.921-.191*Math.cos(pitch)*Math.cos(tilt),z-.191*Math.sin(pitch),pitch,tilt]
    }
    return [x+.056*Math.sin(tilt),4.754-.191*Math.cos(angle)*Math.cos(tilt),beam-.193*Math.sin(angle)+(row%2?.097:-.094),angle,tilt]
 })
 function ensemble(F){
 const {camera,time:t}=F,eye=camera.position
 for(let i=0;i<crowd.length;i++){
  const o=crowd[i],r=o.root,ceiling=t>=221&&t<=243.28
  let on=t>=([195.32,199.7,204.76][i<3?0:i<9?1:2])&&t<219.54
  r.visible=on||ceiling;o.shadow.visible=false
  if(!r.visible)continue
  let s={tree:0,fire:F.fire,room:F.room,roll:.238*Math.sin(71*i),time:t}
  if(ceiling){
    let [x,y,z,pitch,tilt]=hangs[i]
    if(Math.abs(z-2.3)<.401&&Math.abs(x)<1.71){
      const side=x<0?-1:1
      x=side*(.335+Math.abs(x)*.79)
    }
    let n=clamp((pitch-.38)/.87)
    const c=S(239.31,239.523,t)
    hang(r,x,y,z,pitch-1.242);r.rotateZ(tilt)
    let dir=eye.clone().sub(r.position).applyQuaternion(r.quaternion.clone().invert())
    Object.assign(s,{headYaw:mix(Math.sin(i*13)*1.5,Math.atan2(dir.x,dir.z),c),headPitch:mix(.5*(n-.5),-Math.atan2(dir.y,Math.hypot(dir.x,dir.z))-.07,c),roll:mix(s.roll,.064*Math.cos(5.31*i),c),hair:-.36,jaw:c*(.29+.159*Math.cos(i*8)),reachL:i%3?.25+.16*n:.78,reachR:i%3?.76+.15*n:.16*n})
    // Some pairs turn far enough to hit the stop, then go rigid on
    // the same frame. Their bodies never leave their respective beams.
    s.roll+=.254*Math.sin(2.81*i)*c+.131*Math.sin(43*i)*fade(t,239.456,239.529,239.538,239.632)
    s.jaw+=.22*c
    s.reachL=clamp(s.reachL+.226*Math.sin(i*9.991)+c*.102)
    s.reachR=clamp(s.reachR+.135*Math.cos(i*4.56)+c*.172)
    s.headPitch+=.059*c
  }else{
    const {x,y,z,yaw,sit}=places[i],progress=F.people?.[i]??clamp((t-207-i%4*.61)*.16)
    r.position.set(x,y,z);r.rotation.set(0,yaw,0,'YXZ')
    if(i>=39){
      const target=[[-.91,2.41],[-.306,1.39],[.59,1.41],[-.992,2.556],[.863,2.387]][i-39]
      r.position.set(mix(x,target[0],progress),y,mix(z,target[1],progress));r.rotation.y=Math.atan2(target[0]-x,target[1]-z)
      s.walk=progress>0&&progress<1?1:0;s.stride=progress*Math.hypot(x-target[0],z-target[1])*TAU/.14
      o.shadow.visible=true;o.shadow.position.set(r.position.x,.013,r.position.z)
    }
    // The outer pair grip opposing edges of the roll, never inside it.
    if(i>=25&&i<=28)r.rotation.y=PI+(i%2?-.24:.21)
    const to=eye.clone().sub(r.position).add(v(0,-.18,0)),d=to.length(),w=Math.atan2(to.x,to.z)-r.rotation.y
    const spin=S(i<3?196.56:i<9?201.17:205.62,i<3?197.42:i<9?202:206.44,t)
    s.headYaw=spin*Math.atan2(Math.sin(w),Math.cos(w));s.headPitch=-spin*Math.asin(clamp(to.y/d,-.93,.93))
    s.gazeX=.018;s.gazeY=.016;s.sit=sit;s.jaw=groupJaw(t,i);s.lap=(i%4)*.19
    if(sit){
      s.headPitch+=(1-spin)*.38*Math.sin(i*10.1)
      s.headYaw+=(1-spin)*.47*Math.cos(i*17.61)
      s.roll*=1-.48*spin
      const tic=spin*S(210.2+.421*(i%7),210.37+.421*(i%7),t)
      const lag=1-S(216.79,217.87,t)
      s.roll+=tic*(.19+.161*Math.sin(3.92*i))*Math.sign(Math.cos(i*44))*lag
      if(i>=18&&i<=24){
        s.lap=.06+.128*(i%5)
        s.hug=(i===19||i===21)?.84:0
        s.headPitch+=.25*Math.cos(i*5.2)*lag
        s.headYaw+=.244*Math.sin(i*15.7)*lag
      }
      if(i%9===1)s.cover=1-spin
      if(i===20||i===25||i===12)s.reachL=.61*spin
      if(i===22||i===9||i===27)s.reachR=.47*spin
    }
  }
  o.pose(s)
 }
 }
 function update(F){
 const {time:t,beats:[head,drop,foot,leave],camera,tree:fir,room:light,fire}=F
 const showing=t>=63.08&&t<174.9||t>=178&&t<199.74||t>=204.73&&t<219.54||t>=221&&t<243.28||t>=285.88&&t<295.695
 root.visible=showing;shadow.visible=false
 const s={time:t,tree:fir,room:light,fire,eyes:1,bear:false}
 root.rotation.set(0,0,0,'YXZ')
 let loose=drop>0&&t>=100&&t<245
 if(!loose&&bear.parent!==root)root.add(bear)
 bearShade.visible=loose
 if(loose){
  if(bear.parent!==scene)scene.add(bear)
  bear.position.set(.138-.173*drop,.202*(1-drop*drop)+.052*drop*drop,-.338+.068*drop)
  bear.rotation.set(-.17-1.24*drop,-1.26+.91*drop,-.076-.33*drop);bear.visible=true
  bearShade.position.set(bear.position.x,.012,bear.position.z)
 }
 // Give the packed skirt, key and curls room above the instruction card.
 // The compressed layers recover as the lid lifts, ahead of the reveal.
 const releasePacking=S(64.35,65.64,t)
 root.scale.z=mix(.713,1,releasePacking)
 if(t<72){
  root.position.set(1.39,mix(.111,.130,releasePacking),.579);root.rotation.x=-PI/2
  s.eyes=0;s.hug=1;s.bear=true
 }else if(t<97.61){
  const u=S(72,75.82,t),up=S(72.7,75.81,t),turn=fade(t,77.52,79.49,81.88,83.65),spring=winding(t),wind=spring.load
  const aside=fade(t,88.22,89.94,91.65,93.34)
  root.position.set(1.39+.342*aside,.102+.028*(1-S(72,73.57,t))+.426*u-.093*aside,.579+.048*u-.029*aside)
  root.rotation.x=-PI*.5*(1-up);root.rotation.y=turn*PI
  Object.assign(s,{eyes:S(73.42,75.73,t),headYaw:-.18*wind+.14*S(84,85,t)-.073*fade(t,74.72,75.72,76.83,77.52),headPitch:-.137*u+.204*fade(t,72.34,74.21,74.32,75.67)+.099*fade(t,73.6,75.77,77.53,79.04)+.079*fade(t,82.41,83.83,88.24,89.21),roll:-.079*S(81.09,82.71,t)+.072*fade(t,74.73,75.89,76.57,77.52),hug:1,bear:true,key:spring.angle,winding:spring,jaw:jawMotion(t),hair:.107*Math.sin(turn*PI*3)})
  // The weighted lids arrive before the pupils seem to find the spectator.
  const align=S(75.73,75.877,t),catchLight=S(83.284,83.44,t)
  s.gazeX=mix(-.201,.036,align)+.15*fade(t,78,79,83.29,83.44)-.02*catchLight
  s.gazeY=mix(.132,-.076,align)-.038*catchLight
  s.roll+=.033*fade(t,84.73,85.01,88.72,89.71)
  // The eyes register the spectator before the last two words.
  s.gazeY+=.049*fade(t,86.43,86.55,86.958,87.02)
  s.gazeX-=.064*fade(t,86.43,86.55,86.958,87.02)
  if(t>=91.6)setDown(root,room.anchors.seat,s,t)
 }else if(t<125.5){
  restOnCushion(root,room.anchors.seat,foot)
  Object.assign(s,{sit:1,hug:1,bear:!loose,headYaw:.268*head,step:foot,headPitch:-.079*head,roll:-.047*head,gazeX:.245*head,gazeY:-.129*head,key:winding(t).angle})
  if(leave>0){
    let u=S(0,.14,leave),b=S(.79,1,leave)
    const seated=root.position.clone(); root.position.copy(sneak.getPointAt(leave)).lerp(seated,1-S(0,.073,leave));root.rotation.set(0,mix(-1.26,1.6,S(0,.21,leave))-1.69*b,0)
    s.sit=1-u;s.floorSit=b;s.step=foot*(1-u);s.hug=1-u;s.walk=u*(1-b);s.stride=leave*sneak.getLength()*TAU/.14;s.headYaw=mix(.26,-.04,u);s.cover=b
    shadow.visible=true
  }
 }else if(t<178){
  const escape=F.escape
  root.position.set(1.57-.51*Math.sin(Math.PI*escape),.049+.147*fade(escape,0,.14,.965,1),-.22-.904*escape)
  root.rotation.y=-.128-2.486*S(0,.18,escape)
  if(escape>=1)root.visible=false
  s.floorSit=1-S(0,.142,escape);s.walk=fade(escape,0,.1,.9,1);s.stride=escape*TAU*10;s.cover=(1-fade(t,135.3,136.52,141.54,143.4))*(1-S(.0,.125,escape));s.headPitch=-.212*(1-s.cover)
  s.jaw=jawMotion(t)
  s.roll=fade(t,136,137,141,142)*-.142
  s.gazeX=.186*(1-S(136.55,136.682,t))+.035;s.gazeY=-.073-.025*S(139.18,139.31,t)
  // An irregular sliver of blue between the fingers after Nine.
  s.peek=Math.max(fade(t,156.92,157.87,158.86,159.064),F.spotted*fade(t,159.13,159.14,166.81,167.13))
  s.gazeX+=s.peek*(-.089+.182*S(158.17,158.24,t)-.091*S(159.32,159.44,t))
  s.gazeY-=s.peek*.113
  shadow.visible=escape<1
 }else if(t<199.74){
  stalk(root,s,F)
  shadow.visible=true
 }else if(t<220){
  atYourShoulder(root,s,F)
 }else if(t<245){
  falling(root,s,F)
 }else{
  const u=t-lastTurn
  // The latch lets go before the return spring. The curls overshoot while
  // the head comes up against a hard stop. The hands are still on the wrists.
  const {heel,pose}=lastPose(u)
  const fired=clamp((u-.413)/.27),thrust=fired*fired*(1.24-.24*fired)
  root.position.set(.0024*heel,.592-.006*heel,3.069-.005*heel);root.rotation.y=PI
  Object.assign(s,pose)
  const last=camera.position.clone().addScaledVector(camera.getWorldDirection(v()),.063).sub(v(0,.188,0))
  root.position.lerp(last,thrust)
  // Track a point between mouth and eyes as she crosses the focus plane.
  const rise=Math.sin(PI*fired)
  root.position.y+=.034*rise
  const near=S(.56,.67,u)
  root.position.addScaledVector(v(0,1,0).applyQuaternion(camera.quaternion),.017*near)
  root.position.addScaledVector(camera.getWorldDirection(v()),-.005*near)
  root.position.x+=.012*rise-.004*thrust
 }
 if(showing){
  const count=fade(t,151.36,156.4,171.45,174.81)
  const under=fade(t,178,184.25,193.1,194.84)
  const lean=fade(t,208.54,216.82,219.43,220)
  const air=fade(t,235.34,239.6,243.24,244.89)
  const catch1=S(189.31,189.46,t),catch2=S(218.241,218.385,t)
  const dark=.146*fade(t,85,86.72,88,90.2)+.48*count+under*(.38+.566*catch1)+lean*(.41+.559*catch2)+air*(.64+.31*S(242.476,243.056,t))
  stare(dark,count*.58+under*(.39+.537*catch1)+lean*(.53+.46*catch2)+air*.68,1-S(139.46,158.61,t))
  hero.pose(s)
  afterFallPose(hero,s,F)
  if(s.peek)uncoverOne(hero,s.peek)
  if(s.creep)leanOut(hero,s,t)
  if(t>=91.6&&t<125.5&&s.sit)fitHem(hero.joints.skirt,s.sit)
  // The eyes find the spectator just before the neck catches. Recompute
  // vergence from both bearings; the near portrait needs a different toe-in
  // from the seated doll across the room.
  const fix=.96*fade(t,75.742,75.911,77.56,78.197)
    +.97*fade(t,83.298,83.471,88.5,89.67)*(1-.51*fade(t,86.43,86.555,86.944,87.067))
    +.93*fade(t,136.563,136.775,141.086,141.59)
    +.87*fade(t,217.98,218.267,219.326,219.574)
  if(fix>0)for(const globe of [hero.joints.eyeL,hero.joints.eyeR]){
    const d=globe.parent.worldToLocal(camera.position.clone()).sub(globe.position)
    const turn=clamp(Math.atan2(d.x,d.z),-.465,.465)
    const dip=clamp(-Math.atan2(d.y,Math.hypot(d.x,d.z))+.057*(1-S(139,141,t)),-.32,.32)
    globe.quaternion.slerp(new T.Quaternion().setFromEuler(new T.Euler(dip,turn,0,'YXZ')),fix)
  }
  root.updateMatrixWorld(true)
  shadeCollar(anchors.head)
  if(shadow.visible)shadow.position.set(root.position.x,t>=178?.002:.0195,root.position.z)
 }
 ensemble(F);reflect(F);F.pose=s
 }
 return {hero,crowd,update}
}
````

## src/atelier.js

````js
import * as T from 'three'
import { RoundedBoxGeometry } from 'three/addons/geometries/RoundedBoxGeometry.js'
import { mergeGeometries } from 'three/addons/utils/BufferGeometryUtils.js'
export const v=(x=0,y=0,z=0)=>new T.Vector3(x,y,z), TAU=2*Math.PI
export const clamp=(x,a=0,b=1)=>Math.max(a,Math.min(b,x)), mix=(a,b,u)=>a+(b-a)*u
export const smooth=(a,b,t)=>{const u=clamp((t-a)/(b-a));return u*u*(3-2*u)}
export const fade=(t,a,b,c,d)=>smooth(a,b,t)*(1-smooth(c,d,t))
export function rng(s=1723){return ()=>((s=Math.imul(1664525,s)+1013904223>>>0)/4294967296)}
export function add(parent,o,x=0,y=0,z=0){parent?.add(o);o.position.set(x,y,z);return o}
export const group=(p,...a)=>add(p,new T.Group(),...a)
export const mat=(color,roughness=.6,metalness=0,opt={})=>new T.MeshStandardMaterial({color,roughness,metalness,...opt})
export const gold=mat(0xf1b45d,.26,.85),gold2=mat(0xc5873a,.39,.83)
export function mesh(p,g,m,...pos){let o=add(p,new T.Mesh(g,m),...pos);o.castShadow=o.receiveShadow=true;return o}
export const block=(p,m,x,y,z,w,h,d,r=0)=>mesh(p,r?new RoundedBoxGeometry(w,h,d,3,r):new T.BoxGeometry(w,h,d),m,x,y,z)
export const ellipse=(p,m,x,y,z,a,b=a,c=a,s=24)=>{let obj=mesh(p,new T.SphereGeometry(1,s,Math.ceil(s*.68)),m,x,y,z);obj.scale.set(a,b,c);return obj}
export const cyl=(p,m,x,y,z,r,h,r2=r,n=48)=>mesh(p,new T.CylinderGeometry(r,r2,h,n),m,x,y,z)
export function rod(p,m,a,b,r,r2=r,n=12){const d=b.clone().sub(a),o=cyl(p,m,...a.clone().lerp(b,.5).toArray(),r,d.length(),r2,n);o.quaternion.setFromUnitVectors(v(0,1,0),d.normalize());return o}
export function lathe(p,m,x,y,z,path,n=64){return mesh(p,new T.LatheGeometry(path.map(a=>new T.Vector2(...a)),n),m,x,y,z)}
export function ring(p,m,x,y,z,r,t,n=64){let o=mesh(p,new T.TorusGeometry(r,t,8,n),m,x,y,z);o.rotation.x=Math.PI/2;return o}
export function tube(p,m,path,r,N=24,s=8){return mesh(p,new T.TubeGeometry(new T.CatmullRomCurve3(path.map(a=>v(...a))),N,r,s,false),m)}
export function paint(w,h,draw,repeat=1){const c=document.createElement('canvas');c.width=w;c.height=h;const g=c.getContext('2d',{willReadFrequently:true});draw(g,w,h,rng());let tex=new T.CanvasTexture(c);tex.colorSpace=T.SRGBColorSpace;tex.wrapS=tex.wrapT=T.RepeatWrapping;tex.repeat.set(repeat,repeat);tex.anisotropy=8;return tex}
export function grain(c,W,H,R,amp=20){let i=c.getImageData(0,0,W,H),d=i.data;for(let n=0;n<d.length;n+=4){let z=amp*(R()-.5);d[n]+=z;d[n+1]+=z;d[n+2]+=z}c.putImageData(i,0,0)}
export function bake(p){let arr=new Map();p.updateWorldMatrix(true,true);let inv=p.matrixWorld.clone().invert();p.traverse(o=>{if(o.isMesh&&!o.isInstancedMesh&&o.visible&&!o.material.transparent){const m=o.material;if(!arr.has(m))arr.set(m,[]);arr.get(m).push(o)}});for(let [m,L] of arr){if(L.length<2)continue;let gs=L.map(o=>{let g=o.geometry.index?o.geometry.toNonIndexed():o.geometry.clone();g.applyMatrix4(new T.Matrix4().multiplyMatrices(inv,o.matrixWorld));o.removeFromParent();return g});let g=mergeGeometries(gs);if(g)mesh(p,g,m);for(let k of gs)k.dispose()}return p}
let shadowMap
export function shade(p,x,y,z,w,h,alpha=.48){shadowMap??=paint(128,128,(g)=>{let f=g.createRadialGradient(64,64,0,64,64,64);f.addColorStop(0,'#000');f.addColorStop(.35,'#000a');f.addColorStop(.67,'#0004');f.addColorStop(1,'#0000');g.fillStyle=f;g.fillRect(0,0,128,128)});let o=mesh(p,new T.PlaneGeometry(w,h),new T.MeshBasicMaterial({map:shadowMap,transparent:true,opacity:alpha,depthWrite:false,polygonOffset:true,polygonOffsetFactor:-1}),x,y,z);o.castShadow=false;o.rotation.x=-Math.PI/2;return o}
export function cloth(p,m,fn,nu=48,nv=12){let g=new T.PlaneGeometry(1,1,nu,nv),a=g.attributes.position; for(let j=0,i=0;j<=nv;j++)for(let k=0;k<=nu;k++,i++){let q=fn(k/nu,j/nv);a.setXYZ(i,q.x,q.y,q.z)}g.computeVertexNormals();return mesh(p,g,m)}
export function scriptTexture(lines,sign,small=false){return paint(1536,896,(g,w,h,R)=>{
 let wash=g.createLinearGradient(0,0,w,h);wash.addColorStop(0,'#f2dfbc');wash.addColorStop(.53,'#fff3db');wash.addColorStop(1,'#efe3c9');g.fillStyle=wash;g.fillRect(0,0,w,h)
 for(let inset of [33,47,62]){g.strokeStyle=inset==47?'#ac7b37':'#c2a168';g.lineWidth=inset==47?5:2;g.strokeRect(inset,inset,w-inset*2,h-inset*2)}
 g.strokeStyle='#a77437';g.lineWidth=3
 for(let x of [1,-1])for(let y of [1,-1]){g.save();g.translate(x<0?w:0,y<0?h:0);g.scale(x,y)
 for(let i=0;i<2;i++){g.beginPath();g.moveTo(45,240);g.bezierCurveTo(180,50,45,65,74,140);g.bezierCurveTo(100,186,166,109,204,83);g.stroke();g.transform(0,1,1,0,0,0)}
 g.restore()}
 for(let i=0;i<320;i++){g.fillStyle='rgba(140,100,40,0.087)';g.fillRect(R()*w,R()*h,R()*6,1)}
 g.textAlign='center';g.textBaseline='middle';g.fillStyle='#513023'
 let typeset=(txt,y,px,face)=>{g.font=px+'px '+face;g.fillText(txt,w/2,y,w*.864)}
 let script='"Segoe Script","Apple Chancery",cursive'
 lines.forEach((l,i)=>typeset(l,(sign?382:474)+(i-(lines.length-1)/2)*160,small?99:113,script))
 if(sign){g.fillStyle='#922a27';typeset(sign,656,98,script)}
 g.fillStyle='#ad7635';typeset('✧   ❦   ✧',139,54,'Georgia');grain(g,w,h,R,15)
})}
export function makeCard(p,w,lines,sign){const o=group(p),h=w*896/1536;block(o,mat(0xd0b583),0,0,0,w,.0014,h,.00045);let face=mesh(o,new T.PlaneGeometry(w,h),mat(0xffffff,.84,0,{map:scriptTexture(lines,sign),emissive:0x352512,emissiveIntensity:.55}),0,.0008,0);face.rotation.x=-Math.PI/2;return o}
````

## src/attack.js

````js
// Protect the short gestures at the end of the shot. Keep real time
// whenever the device can show them. Slow down only the gesture being missed.
export const catches=[
 [295.057,295.091,295.076], // turning profile
 [295.144,295.181,295.156], // lock catches
 [295.190,295.219,295.204], // the painted smile separates
 [295.264,295.342,295.287], // hinge hits the stop
 [295.404,295.475,295.419], // stillness just before she launches
 [295.552,295.595,295.579], // face enters the foreground
 [295.616,295.648,295.637], // teeth at the bottom of the picture
 [295.66,295.68,295.673]    // shards at the lens
]
export function attackTime(prev,next){
 if(next<295.057||prev>=295.66)return next
 for(const [a,b,pose] of catches)if(prev<a&&next>b)return pose
 return next
}
````

## src/beside.js

````js
import * as T from 'three'
import {smooth as S,fade,v,clamp,mix} from './atelier.js'
import {groupJaw} from './dollVoice.js'

// Pivot about one shoulder. The fingers remain rigid porcelain and are
// carried around the cheek before the spring is allowed to catch again.
const lift=new T.Quaternion(),axis=v(.33,-.19,-.925).normalize()
export function uncoverOne(doll,amount){
 doll.joints.shoulderL.quaternion.premultiply(lift.setFromAxisAngle(axis,amount*.425))
}

// She sits astride the leather piping. The hands come off at different
// times. Only after the wrists pass her cheeks can the head tip sideways.
export function atYourShoulder(root,s,F) {
 const {camera,time:t}=F
 const release=S(217.983,218.217,t),tip=S(218.261,218.374,t),stop=fade(t,218.332,218.386,218.41,218.521)
 root.position.set(.246,1.095,3.758)
 root.rotation.y=Math.PI+.426
 const d=camera.position.clone().sub(root.position).add(v(0,-.188,0)).applyQuaternion(root.quaternion.clone().invert())
 
 const tipForward=S(218.471,219.412,t)
 const recoil=fade(t,218.58,218.696,218.799,219.191)
 const advance=.556*tipForward+.131*recoil
 // The hips still sit on the backrest. Only the chest comes forward.
 s.creep=advance
 const reduced=d.z-.187*Math.sin(advance)
 const angle=clamp(Math.atan2(d.x,reduced),-1.46,1.46)
 const chin=-Math.atan2(d.y+.188*(1-Math.cos(advance)),Math.hypot(d.x,reduced))
 const roll=-.746*tip-.136*stop+.043*S(218.68,219.23,t)
 Object.assign(s,{sit:1,cover:1-release,peek:.915*fade(t,214.41,215.02,218.005,218.191),
  headYaw:angle*(.111+.848*release),headPitch:.012+release*(chin+.049)+.098*stop,roll,
  jaw:groupJaw(t,0)+.57*S(218.54,218.761,t)+.52*tipForward,hair:.231*stop-.16*fade(t,218.26,218.34,218.35,218.56)})
 d.y+=.188*(1-Math.cos(advance));d.z=reduced
 const look=d.applyQuaternion(lift.setFromEuler(new T.Euler(s.headPitch,s.headYaw,roll,'YXZ')).invert())
 s.gazeX=.018+clamp(Math.atan2(look.x,look.z),-.33,.33)
 s.gazeY=.02-clamp(Math.atan2(look.y,Math.hypot(look.x,look.z)),-.31,.31)
}
// The same hand that covered her eye now reaches out of the near side
// of the frame. Rotate at the actual shoulder, preserving elbow lengths.
export function leanOut(hero,s,t){
 if(!s.creep)return
 const {spine,head,shoulderR,elbowR,wristR}=hero.joints
 spine.rotation.x+=s.creep
 head.quaternion.premultiply(lift.setFromAxisAngle(v(1,0,0),-s.creep))
 const reach=S(218.411,219.201,t)
 shoulderR.quaternion.slerp(lift.setFromEuler(new T.Euler(-2.049-s.creep,.313,-.218-.24*Math.sin(Math.PI*reach),'YXZ')),reach)
 elbowR.quaternion.slerp(lift.setFromEuler(new T.Euler(.153,-.054,.053)),reach)
 wristR.quaternion.slerp(lift.setFromEuler(new T.Euler(-.49,-.09,.38)),reach)
}
````

## src/bisqueHand.js

````js
import * as T from 'three';
import {C,color,surface,spline,mix,sm,sq,sin,cos,abs,exp,sqrt,pow,min,max} from './dollForm.js';

// Distances run from the wrist towards the pads. Cross-sections contain the
// centre, half-width and half-depth of the mould in fired millimetres. Keep
// the loaded pads on the existing marks on Patches and the floorboards.
const fingers=[
  // MCP, PIP, DIP, pad, lateral marks, arch, scale
  [18.7,25.7,30.52,33.57,-7.71,-8.36,-8.64,.87,1],
  [19.5,27.6,32.27,35.94,-2.62,-2.65,-2.66,1.14,1.035],
  [18.9,26.5,31.28,33.71, 2.59, 2.79, 2.76,1.12,1.0],
  [17.6,23.7,27.66,29.86, 7.46, 7.89, 7.94,.65,.91]
];
const bell=(x,w=1)=>exp(-sq(x/w));
// The fingers leave the mould together, then part by a thread's width.
// A wide, softly domed pad turns under the short, painted half-moon.
const sections=fingers.map(([m,p,d,t,x,u,v,z,s])=>[
  [m-6.2,.82*x,1,2.35,2.8],
  [m,x,z+1.02,3.37*s,3.81*s],
  [m+2.9,mix(x,u,.33),z+.97,2.99*s,3.39*s],
  [p-1.4,mix(x,u,.83),z+.72,2.64*s,2.93*s],
  [p,u,z+.49,2.56*s,2.79*s],
  [p+1.8,mix(u,v,.34),z+.08,2.45*s,2.57*s],
  [d,mix(u,v,.80),z-.61+.14*x/8,2.38*s,2.44*s],
  [t,v,z-1.84+.15*x/8,2.32*s,2.37*s],
  [t+2.52*s,v,z-2.55+.26*x/8,2.26*s,2.33*s]
]);
sections.push([
 [5,-4,-.4,3.64,4.42],[9,-7.33,-1.18,4.36,4.13],
 [12.3,-9.85,-1.78,4.07,3.93],[15,-11.83,-2.71,3.76,3.56],
 [17.5,-13.23,-3.71,3.37,3.22],[19.6,-13.7,-4.88,3.09,3.02],
 [21.1,-13.77,-5.91,2.91,2.90],[24.01,-13.31,-6.43,2.84,2.88]
]);
const palm=[
 [-6.9,0,0,3.8,3.71],[-4,0,0,6.72,6.13],[-1,0,0,7.6,6.65],
 [2,0,0,7.82,6.66],[4,-.14,.21,8.41,6.61],
 [8,-.18,.36,9.87,6.72],[12,.15,.63,10.91,6.51],
 [15,.11,.78,11.31,6.19],[18,-.15,1.06,11.24,5.64],[20.5,-.5,1.29,10.29,4.83],
 [22.5,-.73,1.41,8.77,3.56],[23.53,-1.1,1.42,6.68,2.65],[24.8,-1.37,1.51,4,1.71]
];
function cross(profile,d){
 const end=profile.at(-1)[0],pad=profile.at(-2)[0];
 const [x,z,w,b]=spline(profile,d);
 return [x,z,w,b,sq(max(0,(d-pad)/(end-pad)))+sq(max(0,(profile[0][0]+1.27-d)/1.27))];
}
function join(a,b,r){
 return min(a,b)-.25/r*sq(max(r-abs(a-b),0));
}
// The thenar pad folds into the heel of the thumb. Its curved boundary
// and the two transverse palm folds face the lens in the reaching shot.
function folds(x,d){
 const a=d-14.43+.19*x+.018*x*x;
 const b=d-18.65-.095*x+.029*x*x;
 const c=x+2.48+.061*sq(d-9);
 return bell(x-1.3,6.61)*bell(a,.43)+bell(x-1,7.24)*bell(b,.44)+
   .86*bell(c,.49)*bell(d-8.94,5.78)+.67*bell(d-3.48+.013*x*x,.33);
}
function relief(x,d){
 let rise=0;
 for(const [m,,,,u] of fingers)rise+=bell(x-u,2.28)*bell(d-m,3.42);
 return rise
}
function wash(x,y,z){
 const d=-y,face=sm(-3,2,z);
 let warmth=.26*relief(x,d)+.12*bell(d-23,6.4);
 let fold=(1-face)*folds(x,d)*.225;
 for(const [,p,q,t,,u] of fingers){
   const l=bell(x-u,2.48),arc=.11*sq(x-u);
   warmth+=l*(.15*bell(p-d,2.81)+.25*sm(t-3,t+2,d));
   fold+=l*(.11*bell(d-p+arc,.59)+.032*bell(d-q+arc*.41,.47));
 }
 warmth+=bell(x+13,3.1)*(.16*bell(d-17.22,2.21)+.31*sm(18,23,d));
 const ao=.46*sm(6,-2,d)+.08*bell(d-21,2.37)*(1-face);
 return C(0xffe7d5).lerp(C(0xe59080),min(.6,warmth))
   .lerp(C(0xb06b5a),min(.3,fold)).multiplyScalar(1-ao);
}
// A single watertight casting for palm, webs and all five digits. Sample
// one cross-section per row and extract a quad round each crossing edge.
// This runs once per film, with the second mould reflected from the first.
function casting(){
 const h=.65,nx=58,ny=84,nz=35,plane=nx*ny,size=plane*nz;
 const ox=-18.37,oy=-40.24,oz=-10.65;
 const field=new Float32Array(size),indices=new Uint32Array(size);
 for(let j=0;j<ny;j++){
   const d=-oy-j*h,ring=cross(palm,d),bands=sections.map(s=>cross(s,d));
   for(let i=0;i<nx;i++){
     const x=ox+i*h,[a,z,w,r,clip]=ring;
     const knuckle=relief(x,d);
     const plump=.67*bell(x+5,3.25)*bell(d-9,5.1)+.44*bell(x-6,3.48)*bell(d-11,5);
     const hollow=.75*bell(x-.36,3.28)*bell(d-11.26,4.6)+.24*folds(x,d);
     const bulge=knuckle*.31;
     const base=sq((x-a)/w)+clip;
     const tips=[];
     for(let k=0;k<5;k++){
       const [cx,cz,rx,rz,cap]=bands[k];
       const u=x-cx;
       if(abs(u)>rx+2.4||cap>3)continue;
       const p=k===4?17.39:fingers[k][1],q=k===4?25:fingers[k][2];
       const crease=(.041*bell(d-p-.31+.15*u*u,.43)+.06*bell(d-q+.057*u*u,.35))*bell(u,1.58);
       tips.push([sq(u/rx)+cap,cz,rz-crease,k===4?2.3:mix(1.36,.29,sm(20,26,d))]);
     }
     for(let k=0;k<nz;k++){
       const t=oz+k*h;
       const depth=t>z?r+bulge:r+plump-hollow;
       let f=(sqrt(base+sq((t-z)/depth))-1)*r;
       for(const [xx,cz,rz,web] of tips){
         const b=(sqrt(xx+sq((t-cz)/rz))-1)*rz;
         f=join(f,b,web);
       }
       field[i+nx*j+plane*k]=f;
     }
   }
 }
 const pos=[],idx=[],axis=[1,nx,plane],stride=[0,1,nx,nx+1,plane,plane+1,plane+nx,plane+nx+1];
 for(let k=0;k<nz-1;k++)for(let j=0;j<ny-1;j++)for(let i=0;i<nx-1;i++){
   const start=i+nx*j+plane*k,inside=field[start]<0;
   let other=1;
   while(other<8&&(field[start+stride[other]]<0)===inside)other++;
   if(other===8)continue;
   let x=0,y=0,z=0,n=0;
   for(let a=0;a<3;a++){
     const delta=axis[a],bit=1<<a;
     for(let b=0;b<8;b++)if(!(b&bit)){
       const c=start+stride[b],v=field[c],u=field[c+delta];
       if((v<0)===(u<0))continue;
       const t=v/(v-u);
       x+=a===0?t:b&1;y+=a===1?t:(b>>1)&1;z+=a===2?t:b>>2;n++;
     }
   }
   const id=indices[start]=pos.length/3;
   pos.push(ox+h*(i+x/n),oy+h*(j+y/n),oz+h*(k+z/n));
   for(let a=0;a<3;a++)if((field[start+axis[a]]<0)!==inside){
     const b=axis[(a+1)%3],c=axis[(a+2)%3];
     const l=indices[start-b],r=indices[start-c],p=indices[start-b-c];
     if(inside)idx.push(id,l,p,id,p,r);else idx.push(id,r,p,id,p,l);
   }
 }
 const g=new T.BufferGeometry();
 g.setIndex(idx);
 g.setAttribute('position',new T.Float32BufferAttribute(pos,3));
 g.setAttribute('uv',new T.BufferAttribute(new Float32Array(pos.length/3*2),2));
 g.computeVertexNormals();
 return color(g,wash)
}

// Lay the painted crescent in the actual bent finger section. The crown
// sinks below the fired surface at the side folds and around the cuticle.
function nail(profile,j){
 const thumb=j===4,end=profile.at(-1)[0],len=thumb?3.48:j===3?2.65:3.11;
 const twist=[-.05,.018,.047,.143,-.57][j];
 return surface(16,16,(u,v)=>{
   const f=2*u-1,t=2*v-1;
   const d=end-(thumb?1.24:.91)-len*(.5-.5*t*sqrt(1-.61*f*f));
   const [x,z,w,b,cap]=cross(profile,d);
   const a=twist+(.651-.047*t)*f*sqrt(1-.5*t*t);
   const r=sqrt(max(0,1-cap));
   const crown=.069+.041*(1-f*f)-.21*pow(max(abs(f),abs(t)),10);
   return [x+(w*r+crown)*sin(a),-d,z+(b*r+crown)*cos(a)]
 },(x,y,z,k)=>{
   const a=k%17/8-1,v=Math.floor(k/17)/16;
   const edge=sm(.52,1,abs(a))+.82*sm(.28,0,v);
   return C(0xffcbb8).lerp(C(0xd3897d),min(.76,.62*edge))
     .lerp(C(0xffebd5),.71*sm(.74,.92,v+.1*a*a)+.45*sm(.37,.1,v+.23*a*a));
 },true);
}
let master,glazed;
export function porcelainHand(side){
 if(!master)master=[casting(),...sections.map(nail)];
 if(side===1)return master;
 return master.map(piece=>{
   const g=piece.clone().scale(-1,1,1),f=g.index.array;
   for(let k=0;k<f.length;k+=3)[f[k],f[k+1]]=[f[k+1],f[k]];
   return g
 })
}
export function handGlaze(skin){
 if(!glazed){
   glazed=skin.clone();
   glazed.roughness=.39;glazed.clearcoat=.312;glazed.clearcoatRoughness=.27;
   glazed.onBeforeCompile=shader=>{
     skin.onBeforeCompile(shader);
     shader.fragmentShader=shader.fragmentShader.replace(
       '#include <lights_physical_fragment>',
       'diffuseColor.rgb=mix(diffuseColor.rgb,vColor.rgb,.45);\n#include <lights_physical_fragment>');
   };
   glazed.customProgramCacheKey=()=>skin.customProgramCacheKey()+' / hand wash';
 }
 return glazed
}
````

## src/bisqueTeddy.js

````js
import * as T from 'three';
import {C,V,ell,pipe,makeRing,rand,sm,sq,sin,cos,abs,exp,sqrt,max,PI,TAU} from './dollForm.js';

const gold=0xba8953,thread=0xd6b278,cocoa=0x432115;
const soft=(x,s)=>exp(-sq(x/s));
const gusset=y=>.64*sin(.216*y+.33)+.07*(y-61);
const oval=(x,y,a,b,c)=>c*sqrt(max(0,1-sq(x/a)-sq(y/b)));
const eye=(x,y)=>soft(abs(x)-10,4.17)*soft(y-60,4.52);
const inset=(x,y)=>.62*soft(x-gusset(y),.72)+1.18*eye(x,y);
function crown(x,y){
 return oval(x,y-57,30,26,22)-inset(x,y)
}
// Give the head a dart between the ears. The nap changes direction on the
// two sides, and the glass eyes pull their surrounding fabric in slightly.
export function plushHead(fur){
 const head=ell(0,57,0,30,26,22,(x,y,z)=>{
   const d=x-gusset(y),s=sm(1,11,z);
   const light=1-.16*soft(d,2.03)-.32*soft(d,.43)-.65*eye(x,y)+.08*sin(.58*y+.047*x*x);
   const shade=.44*soft(y-50,9.32)*soft(x,15.7);
   return C(fur).multiplyScalar((1-s)+s*(light-shade));
 },78,44);
 const p=head.attributes.position;
 for(let k=0;k<p.count;k++){
   let x=p.getX(k),y=p.getY(k),z=p.getZ(k);
   p.setZ(k,z-sm(0,10,z)*inset(x,y));
 }
 head.computeVertexNormals();
 return head
}
export function earPatch(){
 return ell(21,75,3,7.24,7.45,3,(x,y)=>{
   const a=(x+.42*y)*TAU/5.83,b=(y-.42*x)*TAU/6.24;
   const twill=.32*sm(.33,.71,cos(a))+.34*sm(.26,.57,cos(b));
   const stripe=sm(.78,.99,-cos(a+.53))+.81*sm(.81,.98,-cos(b-.48));
   return C(0xb53735).lerp(C(0x391d19),twill).lerp(C(0xd7a468),.52*stripe)
 },36,24);
}
// Combed tufts are bent tapered ribbons with the same normal as the
// stuffing underneath them. Keep the muzzle, eye wells and worn seam bare.
export function nap(){
 const rng=rand(118),p=[],normal=[],colors=[],index=[];
 const up=V(),side=V(),down=V(),at=V(),u=V(),outward=V();
 for(let j=0;j<3600;j++){
   const a=rng()*TAU,y=rng()*2-1,b=sqrt(1-y*y),x=b*sin(a),z=b*cos(a);
   at.set(x*30,57+y*26,z*22);
   const xx=at.x,yy=at.y,d=xx-gusset(yy);
   if(z>0&&(eye(xx,yy)>.41||abs(d)<.82||sq(xx/14.79)+sq((yy-50)/10.85)<1))continue;
   if(at.y<39.2)continue;
   at.z-=sm(0,10,at.z)*inset(xx,yy);
   up.set(x/30,y/26,z/22).normalize();
   outward.set(xx>=gusset(yy)?1:-1,0,0);
   down.set(.48*(rng()-.5),-1,.2*(rng()-.5)).addScaledVector(outward,.46+.66*rng());
   down.addScaledVector(up,-down.dot(up)).normalize();
   side.crossVectors(down,up).normalize();
   const w=.064+.113*rng(),h=.34+.74*rng(),l=.65+1.38*rng(),twist=rng()-.5;
   const color=C(rng()<.83?0xaf6b37:0xdda868).multiplyScalar(.7+rng()*.51);
   const base=p.length/3;
   function point(t,edge,lift){
     u.copy(at).addScaledVector(up,lift).addScaledVector(down,l*t).addScaledVector(side,edge*w+twist*t*t);
     p.push(u.x,u.y,u.z);normal.push(up.x,up.y,up.z);
     const fade=.54+t*.61;
     colors.push(color.r*fade,color.g*fade,color.b*fade)
   }
   point(0,1,-.31);point(0,-1,-.31);
   point(.52,.71,h*.77);point(.52,-.71,h*.77);point(1,0,h);
   index.push(base,base+2,base+1,base+1,base+2,base+3,base+2,base+4,base+3)
 }
 const g=new T.BufferGeometry();
 for(const [name,data] of [['position',p],['normal',normal],['color',colors]])g.setAttribute(name,new T.Float32BufferAttribute(data,3));
 g.setAttribute('uv',new T.BufferAttribute(new Float32Array(p.length/3*2),2));
 g.setIndex(index);return g
}

export function darn(paw){
 const threads=[],rr=rand(989);
 // Waxed brown floss over the crown. The paired ends disappear into the dart.
 for(let j=0;j<11;j++){
   const y=59.25+j*1.96;
   threads.push(pipe([-1,0,1].map(k=>{
     const v=y+k*.41+.19*(rr()-.5),x=gusset(v)+k*(.96+.22*rr());
     return [x,v,crown(x,v)+.71-1.02*abs(k)]
   }),.177,j%4?0x704026:gold,5,4));
 }
 // Existing right ear has been darned with a small scrap of tartan.
 for(let j=0;j<15;j++){
   const a=TAU*(j+rr()*.21)/15,s=sin(a),c=cos(a);
   threads.push(pipe([[5.49,4.55],[6.11,5.06],[7.17,4.46],[8.41,3.31],[8.83,2.18]]
     .map(([r,z],i)=>[21+s*r+c*.18*i,75+c*r-s*.18*i,z]),.257,j%4?thread:0x9d6138,6,5))
 }
 // Half-backstitch around the nose panel and the two compressed sole patches.
 for(let j=0;j<28;j++){
   const a=TAU*j/28;
   threads.push(pipe([-1,0,1].map(k=>{
     const v=a+.066*k,x=12.72*sin(v),y=9.04*cos(v);
     return [x,50+y,19+oval(x,y,14,10,7)+.37-.64*abs(k)]
   }),.187,0x8c5332,4,4))
 }
 for(let s of [-1,1])for(let j=0;j<21;j++){
   const a=TAU*(j+.15*rr())/21;
   threads.push(paw(pipe([-1,0,1].map(k=>{
     const v=a+.093*k,x=7.53*sin(v),y=8.36*cos(v);
     return [s*15+x,10+y,27+oval(x,y,8,9,3.34)+.38-.62*abs(k)]
   }),.204,0x94542e,4,4)))
 }
 return threads
}

export function details(){
 const out=[];
 for(const side of [-1,1]){
   const x=10*side;
   out.push(ell(x,60,19.62,3.25,3.26,2.89,0x180e09,28,18));
   out.push(makeRing(a=>[x+3.25*sin(a),60+3.27*cos(a),19.3-side*1.03*sin(a)-.27*cos(a)],.41,cocoa,32,6));
   out.push(makeRing(a=>[x+2.91*sin(a),60+2.92*cos(a),20.72],.14,0x875027,32,5));
 }
 return out
}
export function floss(){
 const out=[];
 // Satin stitch over a soft triangular nose, from a flattened top to the
 // central knot. The smile uses two strands pulled taut on the backing.
 const nose=ell(0,53.31,25.33,4.91,3.21,2.48,0x301812,32);
 const p=nose.attributes.position;
 for(let k=0;k<p.count;k++)p.setX(k,p.getX(k)*(1+.088*(p.getY(k)-53.31)));
 nose.computeVertexNormals();out.push(nose);
 for(let j=-11;j<=11;j++){
   const u=j/11*.978;
   out.push(pipe(Array.from({length:11},(_,i)=>{
     const a=(i/10-.5)*PI,y=3.21*sin(a);
     return [u*4.91*cos(a)*(1+.088*y),53.31+y,25.33+2.48*sqrt(1-u*u)*cos(a)]
   }),.234,j%3?0x46271a:0x59301b,13,5))
 }
 for(let i of [-1,1])out.push(pipe([[i*.07,52,26.01],[i*.17,47.52,25.76],[i*2.3,46.18,25.46],[i*4.36,46.64,25.27],[i*5.06,47.41,24.77]],
   t=>.34+.081*sin(23*t),0x412217,21,6));
 return out
}
````

## src/brace.js

````js
import * as T from 'three'
import {v,mix,smooth as S,fade} from './atelier.js'

const rotate=(x,y,z)=>new T.Quaternion().setFromEuler(new T.Euler(x,y,z,'YXZ'))
const pose=(fingers,thumb,twist=0)=>({fingers,thumb,twist})
const slack=pose([[-.098,.12,.26,.15],[-.014,.15,.34,.17],[.072,.22,.4,.22],[.174,.33,.47,.24]],
 [-46,-15,-58,-59,-29,-79,-59,-39,-99,-.85,.45,.03])
const spread=pose([[-.209,.034,.134,.047],[-.022,.028,.128,.051],[.109,.036,.114,.048],[.274,.047,.135,.066]],
 [-49,-7.5,-51,-67,-9.2,-70,-79,-12.6,-88,-.79,.64,.07])
const touching=pose([[-.154,.034,.134,.047],[-.018,.028,.128,.051],[.086,.036,.114,.048],[.218,.053,.135,.066]],
 [-49,-8.2,-51,-65,-10.6,-71,-75,-14.1,-89,-.79,.64,.07])
const closed=pose([[-.085,.402,.652,.28],[-.006,.51,.904,.49],[.038,.65,1.11,.57],[.095,.71,1.18,.62]],
 [-46,-24,-54,-51,-45,-70,-43,-58,-88,-.91,-.16,.24],.17)
function flex(a,b,w){
 if(w<=0)return a
 if(w>=1)return b
 const interpolate=(l,r)=>l.map((x,i)=>mix(x,r[i],w))
 return pose(a.fingers.map((p,i)=>interpolate(p,b.fingers[i])),interpolate(a.thumb,b.thumb),mix(a.twist,b.twist,w))
}

// Reach past the lock at the right ear. Let the fingers close on empty
// air as the head turns. The shoulder follows later to clear the open box.
function whisper(t,c){
 const up=S(168.138,168.684,t),miss=S(168.664,168.925,t),down=S(169.012,169.741,t)
 const reach=up*(1-down)
 const g=flex(flex(slack,spread,up),closed,miss*(1-.78*down))
 const p=v(.205-.061*reach+.029*miss,-.141+.061*reach+.016*miss-.121*down,-.166-.045*reach+.037*miss+.077*down)
 const q=rotate(-.14+.583*reach-.188*down,.02+.334*reach,-.21-.163*reach-.147*miss)
 const yaw=-.148-2.063*S(168.79,170.247,t),turn=rotate(-.281+.192*S(168.7,169.8,t),yaw,0)
 const base=c.position.clone()
 base.x=Math.min(base.x,1.454)
 const shoulder=v(.185,-.088,.11).applyAxisAngle(v(0,1,0),yaw).add(base)
 const tuck=.624+.253*fade(t,168.725,168.934,169.174,169.425)
 return {p:p.applyQuaternion(turn).add(base),q:turn.multiply(q),g,yaw:yaw-tuck,shoulder}
}

// The five pads land first. Splay the fingers as the heel of the hand
// settles by 3.52 mm, keeping the wrist over a fixed point on the board.
function floor(t,c){
 const reach=S(182.956,184.012,t),lean=S(182.98,183.988,t)
 const rise=S(189.535,189.815,t),pull=S(189.582,190.066,t)
 const squeeze=S(189.545,189.856,t)
 const load=fade(t,184.012,184.391,189.481,189.632)
 const mark=v(-.189,.03067-.00352*load,-5.073)
 const p=v(-.271,-.241,-.196+.154*(1-S(182.84,183.328,t))).add(c.position).lerp(mark,reach)
 p.y+=.107*Math.sin(Math.PI*reach)+.108*rise+.177*pull*pull
 p.x-=.149*pull
 p.z+=.272*pull
 const q=rotate(-.096+.022*load-.192*(1-lean)+.223*rise,-.262+.12*pull,.37*(1-lean)+.453*rise)
 const g=flex(flex(slack,flex(touching,spread,load),lean),closed,squeeze)
 // Keep a slight bend in the elbow while the head moves sideways.
 // The shoulder lifts as the wrist recoils from the porcelain neck snap.
 const shoulder=c.position.clone().add(v(-.202,-.097,.122))
 const dx=(c.position.x-.201-mark.x)*.96
 shoulder.lerp(v(mark.x+dx,.265,mark.z+Math.sqrt(Math.max(0,.567**2-(.265-mark.y)**2-dx*dx))),reach)
 shoulder.y+=.098*Math.sin(Math.PI*reach)+.058*rise+.034*pull
 return {p,q,g,shoulder}
}

export function brace(k,{time:t,camera}){
 if(k>0&&t>168.13&&t<169.806)return whisper(t,camera)
 if(k<0&&t>182.83&&t<190.25)return floor(t,camera)
 return null
}
````

## src/catchlights.js

````js
import * as T from 'three'
import {v,fade,smooth as S} from './atelier.js'

// Reflections from the curved glass, attached to the articulated eyes.
// The depth buffer keeps glints behind the rail, hands and hair.
export function glassReflections(scene,dolls){
 const count=2*dolls.length,points=new T.BufferGeometry()
 const pos=new T.BufferAttribute(new Float32Array(3*count),3)
 const energy=new T.BufferAttribute(new Float32Array(count),1)
 points.setAttribute('position',pos);points.setAttribute('energy',energy)
 const shader=new T.ShaderMaterial({
   transparent:true,blending:T.AdditiveBlending,depthWrite:false,
   uniforms:{widthPx:{value:1800}},
   vertexShader:`
   attribute float energy; varying float gleam;
   uniform float widthPx;
   void main(){
     vec4 p=modelViewMatrix*vec4(position,1.);
     gl_Position=projectionMatrix*p;
     float footprint=.00454*widthPx*projectionMatrix[0][0]*.5/max(.07,-p.z);
     float size=clamp(footprint,1.42,6.4);
     gleam=energy*min(1.,max(.44,footprint/size));
     gl_PointSize=3.*size;
   }`,
   fragmentShader:`
   varying float gleam;
   void main(){
     vec2 v=(gl_PointCoord-.5)*3.;
     float r=dot(v,v);
     float core=exp(-5.63*r)+.041*exp(-1.27*r);
     gl_FragColor=vec4(vec3(1.,.882,.69)*gleam*core,1.);
   }`
 })
 const glints=new T.Points(points,shader)
 glints.frustumCulled=false;glints.name='Fire reflected in glass pupils';scene.add(glints)
 const a=v(),f=v(),view=v(),aim=v(),z=v(0,0,1)
 return F=>{
   const {time:t,camera,quality}=F
   const lamp=F.torch*fade(t,237.19,238.59,242.77,243.18)
   const warm=fade(t,195.32,196.4,219.22,219.39)
   glints.visible=lamp+warm>0
   if(!glints.visible)return
   const width=[900,1920,2560,3840][quality]
   shader.uniforms.widthPx.value=width*Math.min(1,camera.aspect)
   camera.getWorldDirection(aim)
   let n=0
   for(let i=0;i<dolls.length;i++){
     const o=dolls[i]
     if(!o.root.visible)continue
     o.root.updateMatrixWorld(true)
     for(let eye of [o.joints.eyeL,o.joints.eyeR]){
        a.setFromMatrixPosition(eye.matrixWorld)
        f.copy(z).transformDirection(eye.matrixWorld)
        view.subVectors(camera.position,a).normalize()
        const falloff=S(.842,.993,f.dot(view))
        const power=falloff*(.71+.29*Math.sin(18.272*i))*(lamp*6.37*S(.79,.938,-view.dot(aim))+1.36*warm)
        if(power<.014)continue
        a.addScaledVector(f,.006).addScaledVector(view,.0105)
        a.y+=.00159;a.x-=.00135
        pos.setXYZ(n,a.x,a.y,a.z)
        energy.setX(n,power);n++
     }
   }
   points.setDrawRange(0,n)
   pos.needsUpdate=energy.needsUpdate=true
 }
}
````

## src/contact.glsl

````glsl
precision highp float;
in vec2 st;
out vec4 frag;
uniform sampler2D depthMap;
uniform vec2 plane,tanFov;
float depthAt(vec2 uv){
 float z=texture(depthMap,uv).r;
 return plane.x*plane.y/(plane.y-z*(plane.y-plane.x));
}
void main(){
 float z=depthAt(st);
 // Evaluate local valleys in opposite pairs. A tilted plane has one positive
 // and one negative sample and should never darken itself.
 float nearCamera=1.-smoothstep(.64,1.68,z);
 float rad=min(.045/max(z,.012),mix(.046,.022,nearCamera));
 float theta=6.2831853*fract(52.982*fract(dot(gl_FragCoord.xy,vec2(.06711,.005837))));
 vec2 dir=vec2(cos(theta),sin(theta));
 mat2 rot=mat2(-.7374,-.6755,.6755,-.7374);
 float h=0.;
 for(int i=0;i<12;i++){
  float v=(float(i)+.735)/12.;
  vec2 ofs=dir*(.82*v*rad)/tanFov;
  float a=z-depthAt(st+ofs),b=z-depthAt(st-ofs);
  vec2 ab=vec2(a,b)/max(.0016,rad*z*(.16+1.14*v));
  vec2 front=smoothstep(.16,.99,ab)*(1.-smoothstep(1.5,4.85,ab));
  vec2 back=smoothstep(-1.075,-.045,ab.yx);
  h+=dot(front,back)*(1.28-.57*v);
  dir=rot*dir;
 }
 frag=vec4(min(.716,h*mix(.092,.068,nearCamera)),z/(1.+z),0.,1.);
}
````

## src/doll.js

````js
import * as T from 'three';
import {V,group,crowdSkin,mix,sm,sat,sin,cos,PI,TAU,sqrt,sq,max,min} from './dollForm.js';
import {materials,tuneDoll} from './dollMaterials.js';
import {headRig} from './dollHead.js';
import {hairRig} from './dollHair.js';
import {trunk,craftLeg,craftArm,teddy} from './dollTailor.js';
import {brace} from './stalk.js';

const axis=V(0,0,1), Q=()=>new T.Quaternion();
function orient(direction,outward=axis){
 const y=direction.clone().normalize().multiplyScalar(-1),x=V().crossVectors(y,outward).normalize();
 const z=V().crossVectors(x,y);
 if(x.lengthSq()<.01)return Q().setFromUnitVectors(V(0,1,0),y);
 return Q().setFromRotationMatrix(new T.Matrix4().makeBasis(x,y,z))
}
function solve(a,b,c,goal,pole,facing=axis){
 let L=-b.position.y,R=-c.position.y,p=goal.clone().sub(a.position),d=min(L+R-.01,max(1,p.length()));
 p.normalize();
 const k=(L*L-R*R+d*d)/(2*d);
 const bend=pole.addScaledVector(p,-p.dot(pole)).normalize().multiplyScalar(sqrt(max(0,L*L-k*k))).addScaledVector(p,k);
 a.quaternion.copy(orient(bend));
 let fore=orient(p.multiplyScalar(d).sub(bend),facing);
 b.quaternion.copy(a.quaternion).invert().multiply(fore);
 return fore
}
// Contact half of the gait is linear in stride. The other half is raised and
// carried forwards, with opposed hands and feet loaded together.
function plant(angle){
 const phase=((angle/TAU)%1+1)%1;
 return phase<.5?[1-4*phase,0]:[-cos(TAU*(phase-.5)),sin(TAU*(phase-.5))];
}
function arms({shoulder,elbow,wrist,i,side},s){
 const raise=s['reach'+side]??s.reach,h=s.hug,l=s.lap,f=s.cover,g=s.crawl,walk=s.walk;
 const [progress,air]=plant(s.stride+(i>0?PI:0));
 const goal=V(i*84,-17,15+walk*28*progress),dir=V(i*.15,-1,.09),pole=V(i*.7,.08,-.66),face=V(.52*i,.16,1);
 function blend(t,point,direction,out,flex){
   goal.lerp(point,t);dir.lerp(direction,t);face.lerp(out,t);pole.lerp(flex,t);
 }
 blend(max(s.sit,s.floorSit),V(i*88,12,55),V(i*.19,-.57,1),V(i*.63,.66,.05),V(i*.8,.12,-.48));
 blend(h,V(i*39,41+i*5,92),V(-i*1,-.31*i,.041),V(i*.25,.14,1),V(i*.86,-.67,-.09));
 blend(l,V(i*92,37,69),V(i*.12,-.48,1),V(i*.24,1,-.54),V(i*.84,.03,-.56));
 blend(f,V(i*23,166,61),V(-i*.15,1,-.18),V(i*.13,.06,1),V(i*.98,-.44,.62));
 blend(raise,V(i*82,208,13),V(i*.11,1,-.12),V(i*.41,.01,1),V(i*.76,.22,-.43));
 const arc=sin(PI*f)+.8*sin(PI*raise);
 goal.x+=i*arc*13;goal.z+=arc*36;
 dir.z+=arc*.76;face.y+=arc*.25;
 blend(g,V(i*(102+air*11),102+progress*40,82.65-air*22+shoulder.parent.position.y),V(i*.28,1,.15),V(i*.12,.1,-1),V(i*.88,-.6,-.18));
 let q=solve(shoulder,elbow,wrist,goal,pole,face);
 wrist.quaternion.copy(q).invert().multiply(orient(dir,face));
}
function legs({hip,knee,ankle,i},s){
 const t=s.sit,b=s.floorSit,k=s.step*(i>0?1:0),g=s.crawl,w=s.walk;
 const [progress,air]=plant(s.stride+(i<0?PI:0));
 const goal=V(i*23,-164+air*21*w,progress*35*w);
 let front=V(0,0,1);
 goal.lerp(V(i*29,-86,83),t).lerp(V(i*35,-144,57),k).lerp(V(i*52,-8,155),b);
 goal.lerp(V(i*(58+air*7),-48.1+air*20,-99+progress*40),g);
 front.lerp(V(i*.19,.18,1),t).lerp(V(i*.92,.06,.11),b).lerp(V(i*1,.47,-.91),g);
 const q=solve(hip,knee,ankle,goal,front);
 const angle=mix(mix(mix(.05*w*air,.11-.214*k,t),-1.21,b),1.51,g);
 ankle.quaternion.copy(q).invert().multiply(Q().setFromEuler(new T.Euler(angle,i*(.045+.07*t+.147*b),0,'YXZ')))
}
const defaults={
 time:0,eyes:1,headYaw:0,headPitch:0,roll:0,gazeX:0,gazeY:0,jaw:0,breakage:0,
 sit:0,floorSit:0,hug:0,cover:0,crawl:0,stride:0,walk:0,hair:0,key:0,
 tree:1,fire:1,room:1,reach:0,step:0,lap:0,bear:true,
};
export function createDoll({detail='hero',seed=0}={}){
 const low=detail!=='hero',A=materials(low);
 const root=new T.Group();root.name=low?'Eleanor · '+seed:'Eleanor';
 const base=group(root,0,0,0,'Armature');base.scale.setScalar(.001);
 const spine=group(base,0,0,0,'Body'),chest=group(spine,0,78,0,'Chest');
 const body=trunk(base,spine,A,low),head=headRig(spine,A,low),hair=hairRig(head.head,A,low,seed);
 const arm=[1,-1].map(i=>craftArm(spine,A,i,low)),leg=[1,-1].map(i=>craftLeg(base,A,i,low));
 const bear=low?null:teddy(root,A);
 const anchors={hip:root,chest,head:head.head,key:body.key,neck:head.neck,eyes:group(head.head,0,-3.85,51),nose:group(head.head,0,-18,60)};
 const joints={spine,neck:head.neck,head:head.head,jaw:head.jaw,key:body.key,skirt:body.skirt,curls:hair.curls.map(c=>c.anchor)};
 for(let n=0;n<2;n++){
   let side=n===0?'L':'R';
   for(let k of ['shoulder','elbow','wrist','hand'])anchors[k+side]=joints[k+side]=arm[n][k];
   for(let k of ['hip','knee','ankle','foot'])anchors[k+side]=joints[k+side]=leg[n][k];
   const eye=head.eyes[n];
   anchors['eye'+side]=group(eye.ball,0,0,14);
   joints['eye'+side]=eye.ball;joints['lid'+side]=eye.lid;
 }
 const crowd=low?crowdSkin(root,A.skin):null;
 const variant=low?sin(seed*277.17):0;
 const lidWear=low?cos(seed*34.94):0;
 function pose(state={}){
   const s=Object.assign({},defaults,state);
   const sitting=max(s.sit,s.floorSit),crawl=s.crawl;
   if(!low)tuneDoll(s.tree,s.fire,s.room,sm(0,.57,s.breakage),s.breakage);
   if(bear&&bear.parent===root){
     bear.visible=s.bear!==false&&s.hug>.001;
     bear.scale.setScalar(1);bear.position.set(0,.0145,.066);bear.rotation.set(-.16,0,-.073);
   }
   spine.rotation.x=crawl*PI*.5;
   const stance=((s.stride/PI%1)+1)%1;
   base.position.y=-3.7*sq(1-2*stance)*s.walk*(1-crawl)*(1-sitting);
   spine.position.y=-crawl*s.walk*(2.6+2.2*cos(2*s.stride));
   if(crawl&&s.stalk){spine.rotation.x+=s.stalk.bend;spine.position.y=0}
   body.key.rotation.z=s.key;
   body.skirt.rotation.set((low?-1.15*sitting:0)+crawl*1.41-.37*s.hair*(1-sitting)-.038*s.walk*cos(s.stride),variant*.21,.06*s.walk*sin(s.stride));
   body.skirt.scale.set(1+.06*sitting+.037*variant,1-.04*sitting,.985-(low?.57*sitting:0)-.12*crawl);
   if(crawl&&s.stalk){
     // With the trunk horizontal, keep the waistband on the actual stays.
     body.skirt.position.set(0,35,-12).applyQuaternion(spine.quaternion);
     body.skirt.rotation.x+=.422;
     body.skirt.scale.y=.534;
   }else if(body.skirt.position.z)body.skirt.position.set(0,35,0);
   if(!low)for(const item of body.skirt.children){
     item.morphTargetInfluences[0]=s.sit*(1-s.floorSit);
     item.morphTargetInfluences[1]=s.floorSit;
   }
   head.head.quaternion.copy(spine.quaternion).invert().multiply(Q().setFromEuler(new T.Euler(s.headPitch,s.headYaw,s.roll+PI*crawl,'YXZ')));
   head.pose(s);hair.pose(s);
   // The lace is tucked away across the dark cuts for the inverted crawl
   // and the sideways reveal. Neither turn drags the trim through the curls.
   if(body.frill)body.frill.visible=crawl<.5&&(s.time<199.74||s.time>=220);
   if(low){
     // Slight differences at the mechanical stops. Never offset the glass
     // pivots used by catchlights, or advance the shared speaking cues.
     joints.lidL.rotation.x+=.053*lidWear;
     joints.lidR.rotation.x+=.042*variant;
     joints.jaw.rotation.z+=.028*variant*s.jaw;
   }
   if(crawl&&s.stalk)return brace(s,head,arm,leg,solve,orient);
   for(let a of arm)arms(a,s);
   for(let l of leg)legs(l,s)
 }
 pose();
 return {root,joints,anchors,pose,bear,crowd}
}
````

## src/dollEmbroidery.js

````js
// One hand-stitched swatch per pattern piece. UV1 stays attached to the
// fabric through both seated morphs. The original UVs still drive the nap.
import * as T from 'three';
import {paint} from './atelier.js';
import {TAU,PI,cos,sin,rand,mesh} from './dollForm.js';

const W=2048,H=1536;
// width and height in millimetres describe the flat piece before gathering.
const swatches={
 gown:  [  16,  16,2016,516,468,124,'#961629'],
 collar:[  16, 554,1432,204,266, 29,'#f1e0c8'],
 cuff:  [1464, 554, 568,132,104, 15,'#9c2031'],
 stays: [  16, 786,1056,710,231,116,'#881525'],
 puff:  [1096, 786, 928,422,146, 73,'#91152a'],
 sleeve:[1096,1232, 580,276, 86, 48,'#590e1e'],
};
let cloth;
const coated=new WeakMap();
function samplers(g){
 const r=rand(933);
 g.fillStyle='#fff';g.fillRect(0,0,W,H);
 for(const [name,[x,y,w,h,L,B,c]] of Object.entries(swatches)){
   g.save();g.translate(x,y);g.scale(w/L,h/B);
   g.beginPath();g.rect(-1,-1,L+2,B+2);g.clip();
   g.fillStyle=c;g.fillRect(-1,-1,L+2,B+2);
   g.lineCap=g.lineJoin='round';
   const ivory=name==='collar',dark=ivory?'#76503066':'#240613a0';
   const gold=ivory?'#cca574':'#ba8245',lit=ivory?'#fff5db':'#e1ba76';
   // A dark pinhole beneath each thread and one lit edge on its twist.
   function seam(path,color=gold,weight=.35,dash=0,shine=lit){
     const line=new Path2D();
     for(let j=0;j<path.length;j++){
       const [u,v]=path[j];
       if(j)line.lineTo(u,v);else line.moveTo(u,v);
     }
     if(dash)g.setLineDash([dash,dash*.59]);
     for(const [dy,t,ink] of [[-.13,weight+.36,dark],[0,weight,color],[.075,weight*.39,shine]]){
       g.translate(0,dy);g.lineWidth=t;g.strokeStyle=ink;g.stroke(line);g.translate(0,-dy);
     }
     if(dash)g.setLineDash([]);
   }
   function row(at,ink,size,dash,light){
     const line=[];
     for(let j=-1;j<=w/2+1;j++){
       const t=j*2/w;
       line.push([t*L,typeof at==='number'?at:at(t)]);
     }
     seam(line,ink,size,dash,light);
   }
   function knot(u,v,a,span,width,ink,angle=.22){
     const p=[];
     for(let k=0;k<=10;k++){
       const t=k*TAU/10,d=span*(1-cos(t))/2,b=width*sin(t);
       p.push([u+d*cos(a)-b*sin(a),v+d*sin(a)+b*cos(a)]);
     }
     seam(p,ink,angle);
   }
   function bloom(u,v,count,scale,thread){
     let phase=(r()-.5)*.4;
     for(let k=0;k<count;k++)knot(u,v,phase+k*TAU/count,scale,.25*scale,thread,.32);
     g.beginPath();g.arc(u,v,.32*scale,0,TAU);g.fillStyle=gold;g.fill();
     g.beginPath();g.arc(u-.1,v+.1,.14*scale,0,TAU);g.fillStyle=lit;g.fill();
   }
   // A spray of satin stitches, worked outwards from the midrib. Leave
   // the tone-on-tone vines darker than the silk on the outer borders.
   function leaf(u,v,a,l,ink,tip){
     const at=(p,b)=>[u+l*(p*cos(a)-b*sin(a)),v+l*(p*sin(a)+b*cos(a))];
     for(let j=1;j<9;j++){
       const t=j*.1,d=.146*sin(t*PI);
       seam([at(t-.074,-d),at(t+.031,0),at(t-.057,d)],ink,.27,0,tip);
     }
     seam([at(-.08,0),at(1,0)],tip,.18,0,ink);
   }
   function sprig(u,v,l,ink,shine){
     const h=l*.55;
     seam([[u,v+h],[u-.14,v],[u+.19,v-h]],ink,.29,0,shine);
     for(const k of [-1,1]){
       leaf(u,v+.31*h,k*.93-PI/2,l*.71,ink,shine);
       leaf(u,v+h,k*1.27-PI/2,l*.64,ink,shine);
     }
     leaf(u,v-.32*h,-PI/2,l*.61,ink,shine);
     for(const x of [-.84,.84]){
       g.beginPath();g.arc(u+x,v+.46,.61,0,TAU);g.fillStyle='#b54538';g.fill();
       g.beginPath();g.arc(u+x-.1,v+.57,.28,0,TAU);g.fillStyle=shine;g.fill();
     }
   }
   if(name==='gown'){
     for(let j=0;j<=18;j++){
       const a=j*L/18;
       sprig(a+L/36,28,8.34,'#a74434','#ca8560');
       for(const i of [-1,1]){
         seam([[a,11],[a+i*3.12,21],[a+i*7.5,26],[a+i*11.2,34]],'#8c2831',.53,0,'#a44137');
         leaf(a+i*3.1,21,i>0?-.82:PI+.82,5.86,'#9d2e37','#b04a39');
         leaf(a+i*7.5,26,i>0?-.54:PI+.54,6.11,'#ae4232','#c47548');
       }
       bloom(a,32,6,2.21,'#b86d4e');
       knot(a,33.3,PI/2,5.48,1.02,'#ae6a38',.47);
     }
     // Register all three borders in millimetres from the waist. This
     // keeps the same thread visible as one tier passes in front of another.
     for(const drop of [57,84,107]){
       row(drop-5.28,'#893f2b',.35,1.09);
       row(drop-7.31,'#cc9a5c',1.06);
       row(drop-9.49,'#e5cd9f',.62);
       row(t=>drop-12.15+1.68*cos(TAU*36*t),gold,.63);
       row(t=>drop-14.43+1.52*cos(TAU*36*t),gold,.29,.89);
       for(let j=0;j<=36;j++){
         const u=j*L/36,v=drop-16.87+r()*.48;
         bloom(u,v,5,1.94,'#d48b65');
         for(let k of [-1,1])leaf(u+1.32*k,v-.2,k*.31+PI*(k<0),3.71,'#ae7e4a','#dfb577');
       }
     }
   }else if(name==='collar'){
     row(1.73,gold,.37,.72);row(2.73,lit,.53);
     row(19.62,'#e6c599',.53,.78);
     // Echo the raised cords where the folded linen passes over them.
     for(const [base,d] of [[6,1.54],[9,-1.68],[13,1.45]])
       row(t=>base+d*cos(TAU*t*22),gold,.61);
     for(let j=0;j<=22;j++){
       const u=(j+.5)*L/22;
       for(let k of [-1,1]){
         const x=u+2.74*k,y=21.55;
         g.beginPath();g.ellipse(x,y,1.01,1.52,k*.39,0,TAU);
         g.fillStyle='#be986a';g.fill();
         g.lineWidth=.54;g.strokeStyle='#fff4da';g.stroke();
         g.beginPath();g.ellipse(x,y+.22,.67,1,k*.39,0,TAU);
         g.fillStyle='#99704b';g.fill();
         leaf(u+1.33*k,15.79,k*.41+PI*(k<0),3.94,'#bd965b','#f1d59d');
       }
       knot(u,7.5,0,1.2,.43,'#b28a57');
       knot(u,7.5,PI,1.2,.43,'#b28a57');
       bloom(u,15.72+.2*(r()-.5),5,1.94,'#b99457');
       knot(u,19.98,PI/2,4.53,.73,'#c19867',.32);
     }
   }else if(name==='cuff'){
     for(const v of [1.25,4.48,10.24,13.31])row(v,gold,.33,v<2||v>13?.87:0);
     row(t=>7.36+1.51*cos(TAU*14*t),'#d49b62',.54);
     for(let j=0;j<14;j++){
       const u=(j+.5)*L/14;
       knot(u,6.29,PI/2,2.89,.73,'#e1ab68',.31);
       for(let k of [-1,1])leaf(u+k*.74,7.44,k*.68-PI/2,2.51,'#b65c40','#e4ae69');
     }
   }else if(name==='stays'){
     // Raised leaves along the two back darts frame the clock escutcheon.
     for(let s of [-1,1]){
       const dart=v=>L*.5+s*(14.5+v*.19);
       for(let d of [-1,1])seam([[dart(41)+d,41],[dart(94)+d,94]],'#af5534',.38,d<0?.88:0);
       for(let j=0;j<8;j++){
         const v=48+j*5;
         knot(dart(v)-s*1.1,v,s*PI*.69,4.4,.86,'#bd8050',.38);
       }
     }
     for(let j=0;j<16;j++)knot(L/2+8.3*cos(j*PI/8),76+8.3*sin(j*PI/8),j*PI/8,4.3,.93,gold,.36);
     for(let u of [0,L/2,L])for(let d of [-1,1])
       seam([[u+d*4,48],[u+d*4,94]],'#c18563',.31,1.05);
     for(let u of [0,L])for(let k of [-1,1])for(let n=0;n<3;n++){
       sprig(u+k*(10+n),55+n*11.6,5.3,'#ab4f38','#d18a57');
     }
   }else if(name==='puff'){
     row(14,'#8c332b',.61);
     row(15.8,gold,.34,1.04);
     row(t=>19.16+1.6*cos(t*TAU*14),'#ac653e',.49);
     for(let j=0;j<14;j++){
       const u=(j+.5)*L/14;
       knot(u,18.07,PI/2,5.7,1.26,'#b47344',.36);
       // Tonal chain tucks follow the nap up the velvet, leaving the
       // highlights on the shoulders quiet beside the face.
       for(let v=25;v<58;v+=4.3)
         knot(u-.018*(v-25),v,1.59,3.89,.59,'#ad4a37',.31);
       const x=u+L/28;
       sprig(x-.19,34.68,5.73,'#a24537','#c67d53');
       sprig(x-.41,48.74,4.23,'#9c3340','#b65c49');
       for(let s of [-1,1])
         seam([[x,23],[x+3.36*s,32],[x+2.79*s,39],[x,43]],'#822031',.39,0,'#a73739');
     }
   }else{
     row(18,'#a45d3a',.28,.88);
     row(t=>21+1.47*cos(t*TAU*12),'#b76645',.36);
     for(let j=0;j<12;j++){
       const u=(j+.5)*L/12;
       sprig(u,26,3.86,'#8c3936','#b66447');
     }
   }
   g.restore();
 }
}

// Keep the existing velvet, lace and silk lighting, including fingertip AO.
// Geometry-only tools can also construct the doll without a browser canvas.
export function garment(parent,material,name,low,build){
 if(low||typeof document==='undefined')return mesh(parent,material,(low?'c':'h')+name,build);
 if(!coated.has(material)){
   if(!cloth){
     cloth=paint(W,H,samplers);cloth.channel=1;cloth.flipY=false;
     cloth.wrapS=cloth.wrapT=T.ClampToEdgeWrapping;
   }
   const m=material.clone();
   m.onBeforeCompile=material.onBeforeCompile;m.customProgramCacheKey=material.customProgramCacheKey;
   if(name==='stays'||name==='gown'||name==='puff'||name==='sleeve'){
     // The pale couching sits above the red velvet pile. Resolve the
     // raised edges from the filtered embroidery map on the seated drape.
     m.customProgramCacheKey=()=>material.customProgramCacheKey()+' / gilt thread';
     m.onBeforeCompile=shader=>{
       material.onBeforeCompile(shader);
       shader.fragmentShader=shader.fragmentShader.replace('#include <lights_physical_fragment>',`
         float gilt=smoothstep(.034,.219,diffuseColor.g-.052*diffuseColor.r);
         roughnessFactor=mix(roughnessFactor,.376,gilt);
         metalnessFactor=mix(metalnessFactor,.27,gilt);
         diffuseColor.rgb*=1.+gilt*.37;
         normal=normalize(normal-vec3(dFdx(gilt),dFdy(gilt),0.)*.27);
         #include <lights_physical_fragment>`);
     };
   }
   m.map=cloth;coated.set(material,m);
 }
 return mesh(parent,coated.get(material),'h'+name,()=>{
   const parts=[build()].flat(Infinity),welt=name==='petticoat';
   const skirt=welt||name==='gown',[x,y,w,h]=swatches[skirt?'gown':name];
   for(const [j,g] of parts.entries()){
     const {uv,color}=g.attributes,coords=new T.BufferAttribute(new Float32Array(2*uv.count),2);
     const panel=welt ? j>=parts.length-9 : name==='gown'||j===(name==='sleeve'?1:0);
     const piping=welt||(name==='gown'&&j%2===1);
     for(let k=0;k<uv.count;k++){
       if(!panel){
         // Pearl edging, loops and piping keep their original vertex colours.
         coords.setXY(k,.9,.9);
         continue;
       }
       let u=uv.getX(k),v=uv.getY(k);
       if(skirt){
         const p=g.attributes.position;
         if(piping){
           // The narrow cords are made around the same elliptical folds.
           // Keep their UVs continuous across the front seam.
           let azimuth=Math.atan2(p.getX(k),p.getZ(k)/.91)/TAU;
           u=azimuth+Math.round(u-azimuth);
         }
         v=-p.getY(k)/swatches.gown[5];
       }
       coords.setXY(k,(x+u*w)/W,(y+v*h)/H);
       const tint=welt ? .93 : [.78,.97,1.19,.98][Math.floor(j/2)];
       const light=skirt?(.82+.18*cos(u*TAU*18+.52*v))*tint:1;
       color.setXYZ(k,light,light,light);
     }
     g.setAttribute('uv1',coords);
   }
   return parts;
 })
}
````

## src/dollForm.js

````js
import * as T from "three";
import {mergeGeometries} from "three/addons/utils/BufferGeometryUtils.js";
export const {sin,cos,abs,exp,sqrt,pow,min,max,PI}=Math, TAU=2*PI;
export const V=(...a)=>new T.Vector3(...a), C=x=>x?.isColor?x:new T.Color(x);
export const mix=(a,b,t)=>a+(b-a)*t, sat=x=>max(0,min(1,x)), sq=x=>x*x;
export function sm(a,b,x){let t=sat((x-a)/(b-a));return t*t*(3-2*t)}
export function rand(s=47){return ()=>((s=Math.imul(s,1664525)+1013904223|0)>>>0)/4294967296}
export function group(parent,x=0,y=0,z=0,name=''){
  const g=new T.Group();g.name=name;g.position.set(x,y,z);parent.add(g);return g
}
const cache=new Map();
export function cached(key,fn){if(!cache.has(key)) cache.set(key,fn());return cache.get(key)}
export function mesh(p,material,key,make){
  const geo=cached(key,()=>{
    let parts=make();
    if(!Array.isArray(parts)) return parts;
    parts=parts.flat(Infinity).filter(Boolean);
    return parts.length==1?parts[0]:mergeGeometries(parts,false);
  });
  const m=new T.Mesh(geo,material);
  m.name=key;m.castShadow=m.receiveShadow=true;p.add(m);return m
}
export function color(g,c){
  let p=g.attributes.position,n=p.count,d=new Float32Array(n*3),a=typeof c==='function'?null:C(c);
  for(let i=0;i<n;i++)(a||C(c(p.getX(i),p.getY(i),p.getZ(i),i))).toArray(d,i*3);
  g.setAttribute('color',new T.BufferAttribute(d,3));return g
}
export function surface(n,m,fn,c,rev=false,norm){
  let N=(n+1)*(m+1),pos=new Float32Array(N*3),uv=new Float32Array(N*2),idx=[],nor=norm&&new Float32Array(N*3);
  for(let j=0;j<=m;j++)for(let i=0;i<=n;i++){
    let k=j*(n+1)+i,u=i/n,v=j/m,p=fn(u,v,i,j);
    pos.set(p,k*3);uv[k*2]=u;uv[k*2+1]=v;
    if(norm)nor.set(norm(...p,u,v),k*3);
    if(i<n&&j<m){
      let b=k+1,d=k+n+1,e=d+1;
      if(rev)idx.push(k,d,b,b,d,e);else idx.push(k,b,d,b,e,d)
    }
  }
  let g=new T.BufferGeometry();
  g.setAttribute('position',new T.BufferAttribute(pos,3));g.setAttribute('uv',new T.BufferAttribute(uv,2));g.setIndex(idx);
  if(nor)g.setAttribute('normal',new T.BufferAttribute(nor,3));else g.computeVertexNormals();
  return color(g,c)
}
export function ell(x,y,z,a,b,d,c,n=20,m=Math.ceil(n*.68),rx=0,ry=0,rz=0){
  let g=new T.SphereGeometry(1,n,m).scale(a,b,d);
  if(rx)g.rotateX(rx);if(ry)g.rotateY(ry);if(rz)g.rotateZ(rz);
  return color(g.translate(x,y,z),c)
}
export function pipe(points,r,c,n=18,m=7){
  const path=new T.CatmullRomCurve3(points.map(p=>p.isVector3?p:V(...p)),false,'centripetal');
  path.arcLengthDivisions=2*n;
  const g=new T.TubeGeometry(path,n,typeof r==='function'?1:r,m,false);
  if(typeof r==='function'){
    const p=g.attributes.position,a=V();
    for(let i=0;i<=n;i++){
      const o=path.getPointAt(i/n),s=max(.002,r(i/n));
      for(let j=0;j<=m;j++){let k=i*(m+1)+j;a.fromBufferAttribute(p,k).sub(o).multiplyScalar(s).add(o);p.setXYZ(k,a.x,a.y,a.z)}
    }
  }
  return color(g,c)
}
export function makeRing(fn,r,c,n=48,m=5){
  return pipe(Array.from({length:n+1},(_,i)=>fn(TAU*i/n)),r,c,n,m);
}
export function spline(knots,t){
  let i=1;while(i<knots.length-1&&knots[i][0]<t)i++;
  const A=knots[max(0,i-2)],B=knots[i-1],D=knots[i],E=knots[min(knots.length-1,i+1)];
  const h=D[0]-B[0],v=sat((t-B[0])/h),w=1-v;
  let y=[];for(let j=1;j<B.length;j++){
    let left=(D[j]-A[j])/(D[0]-A[0]),right=(E[j]-B[j])/(E[0]-B[0]);
    y.push(mix(B[j],D[j],v*v*(3-2*v))+h*v*w*(w*left-v*right));
  }
  return y
}
export function lathe(knots,c,n=36,m=24,k=0){
  return surface(n,m,(u,v)=>{
    let y=mix(knots[0][0],knots.at(-1)[0],v),[r,d=r,z=0]=spline(knots,y),a=TAU*u;
    let scale=1+k*(cos(14*a+v*.8)+.37*sin(27*a-v*1.85)+.35*sin(6*a-1));
    return [r*sin(a)*scale,y,z+d*cos(a)*scale]
  },c)
}
export function buckle(x,y,z,w,h,b,c,thread=1,n=40){
  return makeRing(a=>[x+w*sin(a),y+h*cos(a),z+b*sin(a)],thread,c,n,6);
}
// One byte per vertex keeps the different finishes in the same indexed mesh.
// Coordinates stay on the unposed part, including across the jaw hinge.
const panels={
 farEye:2,ccoiffure:3,'cringlets-1':3,cringlets1:3,
 cgown:4,cstays:5,cpuff:6,csleeve:6,ccuff:7,cbelt:7,cbow:7,
 ccollar:8,cpetticoat:9,cflounce:10,cstocking:11,clegging:11,
 ckey:12,cmaryJane:13,dcavity:14,dThroat:14,'dlashes-1':14,dlashes1:14
}
function markTwinPart(g,name){
 const id=name.startsWith('smallshell')?1:panels[name]||0
 const {position,uv}=g.attributes
 const code=new Uint8Array(position.count).fill(id)
 if(id===8||id===9||id===10){
   const repeat=id===8?24:id===9?50:14
   for(let k=0;k<position.count;k++){
     // Collar combines the yoke and the separately gathered lace flange.
     if(id===8&&Math.abs(position.getY(k)+9*uv.getY(k)-89)>.01)continue
     if(id===8)code[k]=15
     position.setY(k,position.getY(k)+uv.getY(k)*2.17*Math.cos(repeat*2*Math.PI*uv.getX(k)))
   }
   g.computeVertexNormals()
 }
 g.setAttribute('finish',new T.Uint8BufferAttribute(code,1))
}

// Build the small articulated costume once. Keep each set of five digits
// rigidly on its wrist, as on the porcelain hand of the principal doll.
function twinFingers(side){
  const porcelain=0xf2d9c6;
  const pieces=[lathe([[-23.4,7.2,2.31],[-20.5,10.4,4.74],[-14,11.18,6.32],[-5,8.3,6.4],[4,8.3,7.36]],porcelain,8,6),
    ell(0,.8,0,7.98,8.7,7.63,porcelain,7,5)];
  for(let j=0;j<5;j++){
    const thumb=j===4,x=side*(j-1.5)*4.93,length=[35,37.5,36,31.9,22][j];
    pieces.push(surface(6,5,(u,v)=>{
      const t=1-sq(1-v),a=u*TAU,r=(thumb?3.97:2.59)*(1-.21*t)*sqrt(1-pow(t,12));
      const pad=thumb?-side*(6.2+9.1*t):x*(1+.21*t);
      const z=thumb?-1-5*t:.9-.31*sq(j-1.5)-2.66*sq(t);
      return [pad+r*sin(a),mix(thumb?-7:-16,-length,t),z+r*cos(a)]
    },(x,y)=>C(porcelain).lerp(C(0xb46551),.31*sm(-19,-length,y)),true));
  }
  return mergeGeometries(pieces,false)
}
// A distant costume shares one indexed rigid skin. Each independently moving
// piece receives one bone, letting an entire crowd retain eye and jaw motion.
export function crowdSkin(root,material){
  const parts=[],bones=[];
  root.traverse(o=>{if(o.isMesh){parts.push(o);if(!bones.includes(o.parent))bones.push(o.parent)}});
  const geo=cached('crowdSkin',()=>{
    const list=parts.map(o=>{
      const g=o.name.startsWith('cfingers')?twinFingers(o.name==='cfingers1'?1:-1):o.geometry.clone();
      o.updateMatrix();g.applyMatrix4(o.matrix);
      markTwinPart(g,o.name);
      const n=g.attributes.position.count,indices=new Uint16Array(4*n),weights=new Float32Array(4*n);
      let id=bones.indexOf(o.parent);
      for(let j=0;j<n;j++){weights[4*j]=1;indices[4*j]=id}
      g.setAttribute("skinIndex",new T.Uint16BufferAttribute(indices,4));
      g.setAttribute("skinWeight",new T.Float32BufferAttribute(weights,4));
      return g
    });
    return mergeGeometries(list,false)
  });
  parts.forEach(m=>m.removeFromParent());
  const body=new T.SkinnedMesh(geo,material);
  body.name="Porcelain · articulated chorus";
  body.bind(new T.Skeleton(bones,bones.map(()=>new T.Matrix4())),new T.Matrix4());
  body.boundingSphere=new T.Sphere(V(0,.05,0),.36);
  body.receiveShadow=true;body.castShadow=false;root.add(body);
  return body
}
````

## src/dollHair.js

````js
import * as T from 'three'
import {V,C,group,mesh,ell,pipe,surface,rand,mix,sm,sin,cos,abs,pow,sqrt,max,PI,TAU} from './dollForm.js';
import {foundation,parting,lock} from './hairLocks.js'
import {hairpin} from './hairPin.js'
import {banks} from './hairBanks.js'
import {hairMaterial} from './hairMaterial.js'
const red=0x720d1d,rim=0xcfaa6b;
export function bow(size,low,shade=red){
  const G=[ell(0,0,0,.19,.22,.183,shade,low?6:18)];
  for(let i of [-1,1]){
    G.push(surface(low?8:26,low?3:10,(u,v)=>{
      let a=u*TAU,k=sin(PI*u);
      return [i*(.073+.87*k*(1+.044*cos(PI*v))),(.13+.038*i)*k+(v-.5)*(.23+.51*k),.13*sin(a)+.048*sin(v*PI*3.3)]
    },shade,i<0));
    G.push(surface(low?4:13,low?2:8,(u,v)=>{
      let k=v-.5;
      return [i*(.076+.31*u+.13*sin(3*u)+k*(.15+.2*u)),-.033-u*(.76+.09*i)+.25*u*max(0,.38-abs(k)),.053+.07*sin(u*7+i)+k*.089]
    },shade,i>0));
    if(!low)for(let v of [.03,.97]){
      G.push(pipe(Array.from({length:17},(_,j)=>{
        let u=j/16,a=u*TAU,k=sin(PI*u);
        return [i*(.073+.87*k*(1+.044*cos(PI*v))),(.13+.038*i)*k+(v-.5)*(.23+.51*k),.13*sin(a)+.048*sin(v*PI*3.3)]
      }),.011,rim,29,4));
    }
  }
  return G.map(g=>g.scale(size,size,size))
}

// The fringe leaves the part at slightly different angles. Roll each end
// back under its neighbour, keeping the brow line clear in profile.
function fringe(out){
 const r=rand(7053)
 const rolls=[
  [6.3,.94,[[-10,51,38],[-8,45,50],[-1,38,58],[10,29,63],[19,24,62],[28,23,58],[36,27,54],[43,32,48],[51,34,40],[57,24,26]]],
  [6.2,.96,[[-12,53,37],[-14,45,48],[-18,35,54],[-25,26,55],[-33,23,50],[-40,25,46],[-45,31,40],[-51,33,35],[-57,24,26]]],
  [4.7,1.11,[[-10,49,42],[-10,40,54],[-9,33,59],[-4,25,62],[3,21,61],[10,21,58],[14,26,57],[10,30,57]]],
  [3.6,1.09,[[-12,43,43],[-15,35,51],[-18,27,56],[-23,21,55],[-30,19,51],[-35,23,49],[-34,29,48]]],
  [1.42,.92,[[-11,40,46],[-13,32,54],[-12,25,57],[-8,19,58],[-2,17,57],[2,20,56],[1,23,56],[-3,23,57]]],
  [1.05,1.12,[[22,31,56],[30,25,54],[37,23,49],[42,25,46],[49,31,41],[54,29,37],[55,21,30]]],
  [1.67,1.16,[[-10,51,39],[-6,45,51],[2,39,59],[13,33,64],[25,31,63],[35,32,58],[43,35,51],[49,36,44],[57,32,31]]],
  [1.19,.99,[[-12,51,41],[-14,40,53],[-14,31,58],[-17,24,57],[-21,19,56],[-26,19,54],[-28,23,52]]]
 ]
 for(const [w,shade,guide] of rolls){
   lock(out,r,guide,{scalp:true,n:w>5?47:32,m:w>3?10:7,
     width:t=>w*sm(-.01,.27,t)*sm(1,.48,t),depth:.54,shade,children:w>4?2:1,fly:w>4?8:4})
 }
}

function crown(){
 const out=[]
 fringe(out)
 for(const i of [-1,1]){
   const crest=[[39,32,40],[47,29,42],[50,21,44],[46,13,47],[42,8,48],[43,2,48],[48,-1,47],[51,3,44],[47,6,44]]
   lock(out,rand(1530*i),crest.map(([x,y,z],k)=>[x*i,y+2.2*i*sin(k*.71),z]),
       {scalp:true,n:38,m:9,width:t=>3.82*sm(0,.21,t)*sm(1,.34,t),depth:.52,shade:1.08,children:1,fly:7})
   // A short rolled section runs from behind the clasp to the longer
   // gathered wave, covering the foundation at oblique angles.
   const temple=[[45,31,35],[53,28,34],[59,24,26],[63,20,15],
      [65,17,4],[66,16,-9],[63,13,-21],[55,9,-28]]
   lock(out,rand(363*i),temple.map(([x,y,z])=>[i*x,y,z]),{scalp:true,n:28,m:9,
     width:t=>7.63*sm(-.02,.28,t)*sm(1,.64,t),depth:.43,shade:.86,children:1,fly:4})
   const wave=rand(705*i)
   for(let k=0;k<2;k++){
     const strand=Array.from({length:15},(_,l)=>{
       const t=l/14,a=1.13+2.28*t-.071*k
       const y=25-27*t-7.1*k+3.3*i*t+4.2*sin(6.2*t)
       const rad=56+13*sm(0,.26,t)+5*sm(.23,.56,t)-14*sm(.87,1,t)+1.2*sin(7.7*t+i)+.81*k
       return [i*rad*sin(a),y,rad*cos(a)]
     })
     lock(out,wave,strand,{scalp:true,n:47,m:12,width:t=>(10.1-4*k)*sm(0,.29,t)*sm(1,.78,t),depth:.54,shade:.86-.12*k,children:2,fly:12})
   }
   // Finer twists spring free of the two gathered waves, then tuck
   // below the winding at the nape. Stagger their tips on each side.
   for(let j=0;j<3;j++){
     const lockLine=Array.from({length:16},(_,k)=>{
       const t=k/15,a=1.17+(2.01+.14*sin(2.31*j+i))*t,f=TAU*t+j*1.62+.3*i
       const y=22-25*t-3.8*j+4.3*i*t+6.8*sin(5.81*t)+6.4*cos(f)
       const rad=57+14*sm(0,.27,t)+7.2*sm(.19,.63,t)-6*sm(.74,1,t)+1.4*sin(f*2)
       return [i*rad*sin(a),y,rad*cos(a)]
     })
     lock(out,wave,lockLine,{scalp:true,n:33,m:7,width:t=>(1.37-.36*j)*sm(0,.31,t)*sm(1,.75,t),
       depth:.57,shade:1.12-.13*j,children:0,fly:3})
   }
 }
 // A narrow lock turns twice around the pinned half-up hair.
 for(let i of [-1,1]){
   const wrap=[[7,-6,-61],[7,-15,-69],[4,-13,-78],[1,-5,-81],[-3,4,-80],[-6,9,-73],[-7,10,-60]]
   lock(out,rand(153*i),wrap.map(([x,y,z],k)=>[x+i*(2.45+.51*sin(k)),y+i,z]),{
     n:25,m:10,width:t=>3.24*sm(0,.22,t)*sm(1,.71,t),depth:.58,shade:.88,children:2,fly:6})
 }
 // Keep the side waves over the china, even when its temple plates open.
 for(const g of out){
   const p=g.attributes.position
   for(let k=0;k<p.count;k++){
     const x=p.getX(k),y=p.getY(k),z=p.getZ(k),d=sqrt(x*x+z*z)
     if(!d)continue
     const side=sm(30,19,y)*sm(26,38,abs(x))*sm(-21,-7,z)
     const radius=side*.83*softLift(65-d,7)
     p.setXYZ(k,x+x*radius/d,y,z+z*radius/d)
   }
 }
 // The cap tucks into the skull. Only the free waves follow the lifted temples.
 out.push(foundation(),parting())
 banks(out)
 return out
}

// The set around the cheek has three depths. The inside roll lies
// against the jaw, the outside roll turns back into the hair at the ear.
const cheekRolls=[
 [[50,34,26],[53,27,35],[55,16,42],[49,4,45],[48,-7,46],[53,-16,45],
   [58,-25,42],[53,-34,41],[45,-39,43],[42,-47,41],[47,-53,39],[55,-52,37],[58,-46,36],[54,-43,37],[51,-46,39]],
 [[47,30,22],[58,24,30],[65,14,32],[67,4,30],[62,-7,32],[59,-16,31],
   [64,-24,31],[70,-34,28],[71,-44,26],[64,-52,27],[55,-56,30],[47,-57,28],[42,-61,23],[42,-65,21],[49,-68,21],[54,-63,21]],
 [[53,29,18],[65,26,20],[71,17,21],[73,5,17],[70,-5,13],[70,-13,15],
   [76,-22,18],[77,-31,18],[74,-38,19],[69,-40,17],[64,-37,15],[63,-31,14],[68,-29,13],[70,-33,14]],
 [[48,21,8],[57,16,12],[62,0,20],[66,-16,21],[62,-24,24],[53,-27,24],
   [46,-33,23],[46,-44,22],[52,-50,21],[60,-54,18],[63,-61,14],[58,-68,9],[51,-67,6],[47,-61,5],[51,-58,4]]
]
function cheekGuide(j,i){
 return cheekRolls[j].map(([x,y,z],k)=>{
   const f=.57*k+j*2.39,shift=sm(1,5,k)*i
   return [i*(x+shift*2.36*sin(f)),y+shift*(3.35*cos(f*.79)+1.97*sin(2.1*j+1)),z+shift*2.6*cos(f)]
 })
}
function ringlets(i){
 const out=[],r=rand(4913+i*116)
 for(let j=0;j<10;j++){
   const a=mix(1.038,3.069,j/9)+.064*(r()-.5),q=j%2
   const length=108+9*r()-11*q-9*sm(2.46,3.14,a)
   const loops=TAU*(1.17+.41*r()+.17*q),phase=j*1.17+r()*.72+i*(.56+.64*sin(j*2.6))
   const front=j<cheekRolls.length
   const path=front?cheekGuide(j,i):Array.from({length:29},(_,k)=>{
     const t=k/28,w=sm(.025,.33,t),f=loops*(t+.16*t*t)+phase
     const radius=(7.8+5.4*sm(.28,.87,t))*(.38+.62*w)*(1-.25*q)
     const rad=48+(17-7*q)*w+radius*cos(f)+2.2*sin(7*t+phase)
     const tangent=radius*sin(f)-7.3*sin(3.7*t+phase)*(1-w)
     const x=rad*sin(a)+tangent*cos(a),z=rad*cos(a)-tangent*sin(a)
     return [i*x,32-length*t+2.6*sin(f*1.27),z]
   })
   const w=(8.11-1.76*q)*(.93+.17*r())
   // Consume the same sequence of seed values for each roll, keeping
   // the original set at the nape clear of the turning hand.
   const options={n:41,m:9,width:t=>w*sm(-.035,.21,t)*pow(max(0,1-t*t),1.23),
     depth:.47+.092*r(),shade:.9+.29*r()-.23*q,children:q?2:3,fly:q?8:13,
     twist:i*(1.13+.52*r()),roll:r()*PI,ends:true}
   if(front){
     const width=[7.64,10.47,10.3,10.8][j]
     Object.assign(options,{n:61,m:12,width:t=>width*sm(-.032,.174,t)*pow(sm(1,.46,t),.71),
       depth:[.58,.66,.68,.74][j],shade:[1.00,.87,.99,.79][j],
       twist:i*[3.56,-3.74,2.42,-1.83][j],roll:i*[.31,-.07,.28,.39][j]})
   }
   lock(out,r,path,options)
   if(!j){
     // A thinner lock has slipped out of the set. It catches the edge light
     // before it curls back towards the larger wave over the shoulder.
     const loose=path.map(([x,y,z],k)=>{
       const t=k/(path.length-1),u=sm(0,.27,t)
       return [x+i*(.2+5.9*sin(9*t+i*.8))*u,y-u*(3+2*i)*t,z+u*(4.46+3*sin(8*t+i))]
     })
     lock(out,rand(581*i),loose,{n:54,m:9,width:t=>1.98*sm(-.014,.18,t)*sm(1.01,.6,t),depth:.61,shade:1.16,children:2,fly:9,twist:i*1.5,roll:.7,ends:true})
   }
 }
 // A fine, lifted ripple separates the loops at the outer edge.
 const ribbon=cheekGuide(1,i).map(([x,y,z],k)=>{
   const f=k*.58+.7*i
   return [x+i*(2.1+6.4*sin(f)),y+3.87*cos(f),z+8.47+2.65*cos(f+.8)]
 })
 lock(out,rand(3297*i),ribbon,{n:54,m:8,width:t=>2.73*sm(0,.21,t)*sm(1,.61,t),
     depth:.63,shade:1.14,children:1,fly:5,roll:.48*i,twist:2.27*i,ends:true})
 // The short underlayer is wound inwards. Leave the nape covered
 // above the key when the whole head tips forward.
 for(let k=0;k<3;k++){
   const shift=16*k,x=i*(shift-4.11)
   const back=[[x+4*i,9,-49],[x+3*i,-5,-54],[x+i*6,-17,-55+3*k],
     [x+i*11,-28,-52+4.4*k],[x+i*14,-37,-44+4*k],[x+i*8,-45,-42+3*k],
     [x+2*i,-53,-46+2*k],[x+i*7,-58+i*3,-49+2*k],[x+14*i,-58+i*3,-46+k]]
   lock(out,r,back,{n:25,m:7,width:t=>(9.62-.33*k)*sm(0,.19,t)*sm(1.01,.49,t),depth:.48,
      shade:.74+.09*k,children:1,fly:3,roll:.09,twist:.27*i,ends:true})
 }
 // A shaded, slack wave covers the edge of the wig behind the ear.
 const under=[[46,21,13],[57,9,18],[61,-5,14],[55,-19,5],
   [49,-31,-2],[43,-40,-6],[39,-51,-6],[44,-58,0],[49,-57,6],[48,-51,9],[43,-50,9]]
 lock(out,r,under.map(([x,y,z],k)=>[i*x,y+1.3*i*sin(k),z]),{n:39,m:10,
   width:t=>11.72*sm(0,.25,t)*sm(1,.61,t),depth:.71,shade:.68,children:2,fly:6,twist:.48*i,ends:true})
 // Bridge between the outer curls and the nape. This shaded roll
 // sits behind the hinge when the lower half of the face opens.
 const inset=[[49,14,-24],[56,2,-22],[55,-9,-25],[49,-20,-28],[41,-30,-28],
    [34,-38,-27],[32,-47,-25],[36,-54,-23],[43,-58,-23],[49,-55,-24],[49,-50,-26],[44,-49,-27]]
 lock(out,r,inset.map(([x,y,z],k)=>[i*x,y+i*1.82*sin(k*.5),z]),{n:35,m:9,
   width:t=>10.95*sm(0,.26,t)*sm(1,.64,t),depth:.68,shade:.64,children:1,fly:4,twist:.72*i,ends:true})
 // Set the curl around the ear and cheek. A soft stop gives the outer and
 // inner strands distinct radii, even where the iron curls in towards the face.
 for(const g of out){
   const p=g.attributes.position
   for(let k=0;k<p.count;k++){
     const x=p.getX(k),y=p.getY(k),z=p.getZ(k),d=sqrt(x*x+z*z)
     const temple=sm(32,19,y)*sm(-65,-24,y)
     const outward=temple*.74*softLift(66-d,7)
     const a=x+x*outward/d,b=z+z*outward/d
     const jaw=sm(25,9,y)*sm(-13,17,b)
     p.setXYZ(k,a+i*jaw*.52*softLift(52-i*a,6),y,b)
   }
   g.translate(-46*i,-16,-7)
 }
 return out
}

function softLift(x,h){
 return x < -h ? 0 : x > h ? x : (x+h)*(x+h)/(4*h)
}

// A pose-space bend. Leave the roots on the head, let the lower curls
// trail the turn, then slide the tips over the shoulder and away from the
// moving jaw. The actual positions feed shadows and the early depth pass.
function dressCurls(mesh,side){
 // Leave the cached rest pose intact if the player creates another world.
 mesh.geometry=mesh.geometry.clone()
 const g=mesh.geometry,p=g.attributes.position,n=g.attributes.normal,h=g.attributes.comb
 const rest=p.array.slice(),normal=n.array.slice(),comb=h.array.slice()
 p.setUsage(T.DynamicDrawUsage);n.setUsage(T.DynamicDrawUsage);h.setUsage(T.DynamicDrawUsage)
 const rotate=new T.Matrix4(),fall=new T.Matrix4(),euler=new T.Euler()
 const neck=new T.Matrix4(),gravity=new T.Quaternion(),identity=new T.Quaternion(),up=V(0,1,0),axis=V()
 const pos=p.array,nor=n.array,lay=h.array,offset=side*46
 const weights=new Float32Array(rest.length)
 for(let k=0;k<rest.length;k+=3){
   const y=rest[k+1]+16,z=rest[k+2]+7
   weights[k]=sm(13,-56,y)
   weights[k+1]=.73*sm(-32,31,z)
   weights[k+2]=sm(21,1,y)*side
 }
 g.computeBoundingSphere();g.boundingSphere.radius+=55
 function bendVector(source,target,m,k,w){
   const x=source[k],y=source[k+1],z=source[k+2]
   target[k]=x+w*(m[0]*x+m[4]*y+m[8]*z)
   target[k+1]=y+w*(m[1]*x+m[5]*y+m[9]*z)
   target[k+2]=z+w*(m[2]*x+m[6]*y+m[10]*z)
 }
 let prev=''
 return s=>{
   const pitch=s.headPitch,roll=s.roll,follow=sm(0,.26,-pitch)*s.lap
   const wind=s.winding?sm(78.45,79.4,s.time)*(1-sm(81.79,82.6,s.time)):0
   const drift=.15*s.walk*sin(s.stride)+.071*wind
   const swing=s.hair
   const shoulder=s.creep!=null
   const tuck=shoulder?sm(.42,.93,s.cover):0
   const lean=shoulder&&side===1?sm(.02,.33,-roll):0
   const contact=s.lap||s.winding
   const dressed=contact||shoulder
   const id=[dressed?pitch:0,dressed?roll:0,follow,drift,swing,dressed?s.headYaw:0,!!contact,shoulder?s.creep:'',tuck].join(',')
   if(id===prev)return
   prev=id
   const head=rotate.makeRotationFromEuler(euler.set(pitch,s.headYaw,roll,'YXZ')).elements
   // Subtract the identity once so the inner loop blends a displacement.
   const m=fall.makeRotationFromEuler(euler.set(-pitch*follow-drift,-.154*swing,-roll*follow+.063*swing,'ZXY')).elements
   if(shoulder){
     // As the head tips at the shoulder the low-side curls slide down
     // the outside of the neck. Include the chest's subsequent lean.
     const h=neck.makeRotationX(-s.creep).multiply(rotate).elements
     gravity.setFromUnitVectors(up,axis.set(h[1],h[5],h[9])).slerp(identity,1-.885*lean)
     fall.premultiply(neck.makeRotationFromQuaternion(gravity))
   }
   m[0]--;m[5]--;m[10]--
   for(let k=0;k<rest.length;k+=3){
     const a=rest[k]+offset,b=rest[k+1]+16,c=rest[k+2]+7
     const w=lean?mix(weights[k],sm(19,-34,b),lean):weights[k]*(1-follow*weights[k+1])
     let x=a+w*(m[0]*a+m[4]*b+m[8]*c)
     let y=b+w*(m[1]*a+m[5]*b+m[9]*c)
     let z=c+w*(m[2]*a+m[6]*b+m[10]*c)
     if(z>-15)x+=weights[k+2]*.59*sm(-15,16,z)*softLift(50+10*follow-side*x,7)
     if(shoulder){
       // The cuffs lift the front curls while the china hands cover
       // the eyes. Let the ends slide free as the wrists turn away.
       if(tuck&&b<0){
         const press=tuck*sm(0,-30,b)
         z-=press*.85*softLift(z-34,10)
         x+=side*press*3
       }
       const height=axis.x*x+axis.y*y+axis.z*z
       const lift=(.95-.19*lean)*softLift(-61+7*tuck-1.5*lean-height,10)
       x+=axis.x*lift;y+=axis.y*lift;z+=axis.z*lift
     }else if(contact){
       const height=head[1]*x+head[5]*y+head[9]*z
       if(height < -59){
         const d=head[2]*x+head[6]*y+head[10]*z
         const lift=.84*softLift(-66-19*sm(19,46,abs(d))-height,7)
         x+=head[1]*lift;y+=head[5]*lift;z+=head[9]*lift
       }
     }
     pos[k]=x-offset;pos[k+1]=y-16;pos[k+2]=z-7
     bendVector(normal,nor,m,k,w)
     bendVector(comb,lay,m,k,w)
   }
   p.needsUpdate=n.needsUpdate=h.needsUpdate=true
 }
}

function gravity(){
 const out=[],r=rand(821)
 for(let i of [-1,1])for(let k=0;k<4;k++){
   const f=sin(4.73*k+i),x=(38+4*k)*i,wave=cos(2.2*k+i)
   const guide=[
     [x*.79,44,18],[x,55,23+f],[x*(1.1+.09*wave),66,28+5*f],
     [x*(1.32+.13*wave),78+2*f,25+8*f],[x*(1.29+.12*f),86+f,20+9*f],[x*1.08,88,23+11*f],
     [x*.95,89,37+10*f],[x*(1.1+.11*f),89,42+8*wave],[x*(1.39+.16*wave),88,34+10*f]
   ]
   lock(out,r,guide,{n:29,m:8,width:t=>(2.81+.72*f)*sm(0,.13,t)*sm(1,.4,t),depth:.48,shade:.9+.21*r(),children:1,fly:6,ends:true})
 }
 return out
}

// Low detail only. Swept ribbons carry a continuous fibre UV, including
// around the seam. Reserve most sections for the lit front two ringlets.
function smallLock(points,width,c,n,m=5,flat=.72){
 const curve=new T.CatmullRomCurve3(points.map(p=>V(...p)))
 curve.arcLengthDivisions=n*4
 const {normals,binormals}=curve.computeFrenetFrames(n,false)
 const centers=curve.getSpacedPoints(n)
 const axis=(i,a,k)=>normals[i].clone().multiplyScalar(cos(a)).addScaledVector(binormals[i],k*sin(a))
 const phase=(u,v)=>v*TAU+u*1.6+.23*sin(7*u)
 return surface(n,m,(u,v,i)=>centers[i].clone().addScaledVector(axis(i,phase(u,v),flat),width(u)).toArray(),
   (x,y,z,i)=>{
     const v=Math.floor(i/(n+1))/m,u=(i%(n+1))/n
     const shadow=.58+.42*sm(0,.31,u)*sm(1.05,.8,u)
     return C(c).multiplyScalar((.82+.18*cos(v*TAU*3+.56*sin(7.4*u))+.1*sin(v*TAU))*shadow)
   },true,(x,y,z,u,v)=>axis(Math.round(u*n),phase(u,v),1/flat).normalize().toArray())
}
function smallCrown(){
 const out=[surface(18,7,(u,v)=>{
   const a=(u-.5)*TAU,b=(2.57-1.51*sm(-.08,.86,cos(a)))*v
   return [60.6*sin(a)*sin(b),1.7+68.37*cos(b),-2+57.6*cos(a)*sin(b)]
 },0x6c361a,true)]
 for(const side of [-1,1]){
   const fringe=side>0?
    [[-11,54,35],[-6,52,41],[2,42,50],[15,32,51],[29,29,45],[40,31,37],[48,33,28],[55,20,17],[53,8,17]]:
    [[-10,54,35],[-17,52,40],[-22,43,46],[-26,32,46],[-34,24,43],[-41,25,36],[-48,31,27],[-54,21,21],[-50,10,19]]
   const ridge=[[0,66,-16],[9*side,68,-17],[23*side,65,-18],[38*side,58,-20],[49*side,45,-23],[56*side,31,-24],[59*side,13,-21],[55*side,0,-15],[48*side,-10,-11]]
   for(let j=0;j<5;j++){
     const v=j/4
     const guide=fringe.map(([x,y,z],k)=>{
       const [a,b,c]=ridge[k],s=sin(PI*v)*sin(PI*k/8)
       const X=mix(x,a,v)+14*s*side,Y=mix(y,b,v)+13*s-3*sm(.29,0,v),Z=mix(z,c,v)+12*s
       const scalp=2.3+66.81*sqrt(max(0,1-(X/59.9)**2-((Z+2)/56.86)**2))
       return [X+side*1.28*sm(3,0,k),k===0?scalp:k<4?max(Y,scalp+2.2):Y,Z]
     })
     out.push(smallLock(guide,t=>(j===0?8.41:11.3)*sm(-.05,.19,t)*sm(1.01,.72,t),
        [0xe5ab68,0xba804a,0xeab774,0xb67944,0xcc9753][j],j?11:16,j?4:6))
   }
   for(let j=0;j<4;j++){
     const a=mix(1.47,2.99,j/3)
     const line=Array.from({length:9},(_,k)=>{
       const b=2.18*k/8,f=side*(a+.16*sin(2.9*b+.76*j))
       return [60.7*sin(f)*sin(b),1.7+68.9*cos(b),-2+57.7*cos(f)*sin(b)]
     })
     out.push(smallLock(line,t=>15*pow(sin(2.16*t),.7)*sm(1.1,.77,t),j%2?0x965322:0xb07837,6,3))
   }
   const crest=[[39,35,32],[47,32,32],[52,24,33],[51,13,37],[49,7,40],[45,9,42],[46,14,40],[52,13,33]]
   out.push(smallLock(crest.map(([x,y,z])=>[side*x,y,z]),t=>3.73*sin(PI*t),0xe2a354,13,4))
 }
 out.push(smallLock([[-10,54,33],[-10,46,45],[-9,35,55],[-4,26,59],[2,21,59],[9,21,57],[15,29,51]],
   t=>5.3*sm(-.09,.43,t)*sm(1.01,.67,t),0xd89f59,14,5))
 return out
}
function smallRinglets(i){
 const r=rand(i*390+12),out=[]
 for(let j=0;j<5;j++){
   const a=mix(1.045,3.02,j/4.4),depth=54+(j%2)*5.1
   const h=98+17*r()+4.7*sin(j*3.1),twists=(1.06+.42*r())*TAU
   const line=j<2?cheekGuide(j,i).map(([x,y,z])=>[x-46*i,y-16,z-7]):Array.from({length:24},(_,k)=>{
     const u=k/23,q=sm(.04,.85,u),f=twists*u+j*.87+i*.73,ring=(8.3+4.2*q)*sin(u*.5*PI+.4)
     const rad=depth+8.1+ring*cos(f)+2.7*q-17*sm(.26,0,u)
     const lateral=ring*sin(f),x=rad*sin(a)+lateral*cos(a)
     const z=rad*cos(a)-lateral*sin(a)
     return [i*(x-46),14-h*u+2.7*sin(1.31*f),z-7]
   })
   const w=j?10.86:8.24
   out.push(smallLock(line,t=>(w*pow(max(0,1-t*t*t),.87)+.079)*sm(-.07,.16,t),
     [0xe7ac66,0xc38b50,0xca9252,0xc7803e,0xb67538][j],j<2?21:11,j<2?5:4))
   if(j<2){
     const guide=line.map(([x,y,z],k)=>{
       const u=k/(line.length-1),f=u*9.7+1.2*i+2.34*j
       return [x+i*(5.2+5.3*sin(f)),y+5*u-2.5*cos(f),z+4.6+4.26*cos(f)]
     })
     out.push(smallLock(guide,t=>2.35*sm(-.05,.22,t)*sm(.99,.61,t),0xe4af63,17,3))
     if(!j)for(let side of [-1,1]){
       const fly=guide.map(([x,y,z],k)=>V(x+i*side*(3.6+2.5*sin(k*.47)),y-3.6*side,z+2.6*sin(k*.59+i)))
       const path=new T.CatmullRomCurve3(fly)
       out.push(surface(20,1,(u,v)=>{
         const p=path.getPoint(u)
         p.z+=3.7;p.x+=(v-.5)*1.21*sin(PI*u)
         return p.toArray()
       },side>0?0xcd934a:0xa46132))
     }
   }
 }
 return out
}

// The single-strand ribbons have their own UV band. Put their triangles
// last so small drawing buffers can omit them in the colour, shadow and
// early depth passes together, without splitting any draw calls.
function strandDetail(head){
 const levels=[],size=new T.Vector2()
 let output
 function choose(){
   if(!output)return
   output.getDrawingBufferSize(size)
   const sparse=Math.min(size.x,size.y)<850
   for(const g of levels)g.setDrawRange(0,sparse?g.userData.lockCount:g.index.count)
 }
 function remember(renderer){output=renderer}
 function firstShadow(renderer){
   if(!output){output=renderer;choose()}
 }
 head.traverse(o=>{
   if(!o.isMesh||o.material.name!=='Eleanor / hair')return
   const g=o.geometry
   if(g.userData.lockCount===undefined){
     const idx=g.index.array,v=g.attributes.uv
     const sorted=new idx.constructor(idx.length)
     let lock=0,fly=idx.length
     for(let k=0;k<idx.length;k+=3){
       const loose=v.getY(idx[k])>=2
       if(loose)fly-=3
       const j=loose?fly:lock
       sorted[j]=idx[k];sorted[j+1]=idx[k+1];sorted[j+2]=idx[k+2]
       if(!loose)lock+=3
     }
     idx.set(sorted)
     g.userData.lockCount=lock
   }
   levels.push(g)
   o.onBeforeRender=remember
   o.onBeforeShadow=firstShadow
 })
 return choose
}

export function hairRig(head,A,low,seed=0){
 const q=low?'c':'h',curls=[],mat=low?A.skin:hairMaterial()
 const spill=group(head,0,0,0,'Loose strands in reverse gravity')
 if(!low)mesh(spill,mat,'Gravity curls',gravity)
 mesh(head,mat,q+'coiffure',low?smallCrown:crown)
 for(let i of [-1,1]){
   const anchor=group(head,i*46,16,7,'Ringlet roots')
   const curlsMesh=mesh(anchor,mat,q+'ringlets'+i,()=>low?smallRinglets(i):ringlets(i))
   const bias=low?sin(seed*5.23+2.04*i):0
   curls.push({i,anchor,bias,dress:low?null:dressCurls(curlsMesh,i)})
   if(!low)hairpin(head,A,i)
   else{
     const clip=group(head,57*i,33+bias*2.62,44,'Velvet ribbon')
     clip.rotation.set(0,i*.58,-.28*i+.22*bias)
     anchor.scale.y+=.068*bias
     mesh(clip,A.silk,q+'bow',()=>bow(19,low))
   }
 }
 const choose=low?null:strandDetail(head)
 return {curls,pose(s){
   choose?.()
   spill.visible=s.crawl>.02;
   if(spill.visible){
     spill.scale.y=(.958-.035*s.walk)*s.crawl;
     spill.rotation.y=.115*s.walk*sin(s.stride)
   }
   for(const {i,anchor,bias,dress} of curls){
     if(dress){dress(s);continue}
     const turn=.24*s.hair,air=.15*s.walk*sin(s.stride);
     anchor.position.set(i*46*cos(turn)+7*sin(turn),16,7*cos(turn)-i*46*sin(turn));
     // As the head tilts forward, the hanging locks lag before they
     // settle against the collar, leaving clearance for the turning hand.
     const settle=s.winding ? sm(78.45,79.4,s.time)*(1-sm(81.79,82.6,s.time)) : 0;
     anchor.rotation.set(-.17*s.hair*(.86+i*.14)-air-.071*settle+.067*bias,turn,i*.017+.189*s.hair+.084*bias,'YXZ');
   }
 }}
}
````

## src/dollHead.js

````js
import * as T from 'three';
import {failureRig} from './fracture.js';
import {V,C,group,mesh,ell,pipe,surface,spline,cached,rand,mix,sat,sm,sq,sin,cos,abs,exp,sqrt,pow,min,max,PI,TAU} from './dollForm.js';

const china=0xfff2e8,E=20.25,Y=-5.84,Z=33.94,R=14.08;
const profile=[
 [-56,.12,.16,24],[-55,9.3,11.61,23.8],[-52,17.63,21.45,21.28],[-48,25.09,29.31,17.53],
 [-40,36.32,39.6,9.59],[-29,46.52,46.34,3.83],[-17,53.1,50.22,.24],[-5,56.1,51.5,-.8],
 [9,56.8,53,-1.4],[25,55.5,52,-1.8],[37,51,48,-1.5],[49,42.5,39,-1.7],
 [58,30.2,28,-2.5],[64,15,16,-2.5],[66,.08,.1,-2.5]
];
const bell=(x,y,w,h)=>exp(-sq(x/w)-sq(y/h));
// The hand-painted smile and the cut of the lower plate follow one curve.
const lipLine=x=>-32.32+.31*cos(x*.735)*exp(-sq(x/4.16))+
 (1.19+.015*x)*sq(x/10.42)*exp(1.02-1.03*sq(x/10.42));
function jawEdge(a){
 let x=43.91*sin(a),u=abs(a);
 return mix(lipLine(x),-30+10*(u-1.13)+1.2*sin(u*7),sm(.27,1.07,u))
}
const mn=8.33,mx=32.17;
const eyeArc=(a,up)=>{
 let x=56*sin(a),q=(x-E)/(mx-E),k=pow(max(0,1-q*q),.735);
 const side=max(-1,min(1,q))
 return Y+.62*side+(up?7.91-.48*side:-6.44-.38*side)*k;
};
function zFront(x,y,rx,d,z,a){
 const X=abs(x),D=X-E,U=y-Y;
 const socket=bell(D,U,14.55,11.48);
 let h=z+d*cos(a);
 if(a>1.65)return h;
 // Reference all relief to the smooth skull rather than to the detached
 // pieces, preserving normals across the cut lines of the sprung jaw.
 const mouth=y-lipLine(x),snub=y+19.62-.016*x
 const cheek=bell(X-25.45,y+23.04-.012*x,15.96,12.62)
 const chin=bell(X-.23,y+43.74,11.65,6.87)
 const fold=bell(X-9.1+.53*(y+21),y+23.18,1.7,4.34)
 h+= (4.14+.004*x)*cheek+1.31*bell(X-35.1,y+23.7,12,16.57)
    +1.11*bell(X-18.9,y-7.81-.042*X,18,9.7)
    -2.82*socket-.43*bell(X-13.7,y-1,7.8,5.3)
    +1.43*bell(X,y+31.54,16.67,8.72)
    +1.59*chin-.834*bell(X,y+38.76,7.43,2.32)
    -.17*bell(X,y+44.89,3.47,3.08)
    -.07*fold;
 // A flattened nasal root, continuous bridge, two alar wings and a real
 // groove under the columella throw a shadow even before underpainting.
 h+= 1.04*bell(X,y-4.17,9.42,10.72)+2.89*bell(X,y+11.4,5.47,11.34)
    +5.23*bell(X,snub,5.05,4.36)
    +1.89*bell(X-4.64,y+21.03-.024*x,2.41,2.41)
    -1.077*bell(X-3.31,y+22.78+.218*(X-3.31)-.012*x,1.29,.697)
    +.34*bell(X-3.83,y+23.39+.16*(X-3.47),2.28,.86)
    -.217*bell(X-6.92,y+21.42-.39*(X-6.92),.912,1.81)
    +.737*bell(X,y+22.48,1.41,1.26)
    -.26*bell(X,y+24.13,3.06,.995);
 h+= -.082*bell(X,y+26.3,1.72,1.83)+.163*bell(X-1.52+.128*(y+25.69),y+26.25,1.67,3.31)
    -.614*bell(X-10.45,mouth-.06,2.34,2.09)-.29*bell(X-12.23,mouth-.41,1.62,1.42)
    +1.75*bell(X-2.36,mouth-1.63,4.92,2.19)
    +.49*bell(X-6.61,mouth-1.11,2.32,1.45)
    +1.97*bell(X,mouth+1.86,6.68,2.22)
    -.82*bell(X,mouth,9.46,.57)
    +.197*bell(X-5.73,mouth+2.31,3.15,1.77)
    -.25*bell(X-9.44,mouth+.187*(X-10),2.33,1.01);
 const q=sqrt(D*D+U*U),u=max(-1,min(1,D/11.92));
 const globe=Z+sqrt(max(.02,sq(R+.77)-q*q));
 const arc=U-.62*u,upper=arc>0
 const hEye=upper?7.91-.48*u:6.44+.38*u
 const oval=pow(max(0,1-sq(u)),.735)
 const distance=sqrt(sq(D/11.92)+pow(abs(arc)/hEye,1/.735))
 // Project the eyelid margin outward along its own radius. Sampling the
 // back of the sphere here used to carve a second ring into the cheeks.
 const rim=max(1,distance),along=max(0,distance-1);
 const ledge=Z+sqrt(max(.02,sq(R+.91)-sq(D/rim)-sq(U/rim)));
 const lead=mix(.387,.477,sm(-4.7,5.7,arc));
 h=mix(h,ledge+.18+.14*sm(.1,.31,along),exp(-sq(along/lead))*sm(19.44,14.3,abs(D)));
 const delta=h-globe;
 h+=.5*(sqrt(delta*delta+.39)-delta)*sm(14.62,11.63,q);
 h+=.227*exp(-sq((distance-1.087)/.116));
 h-=.253*exp(-sq((distance-1.32)/.083))*sm(.7,4,arc)*exp(-sq(D/10.67));
 h+=.259*bell(D,arc+8.77*oval,8.1,1.79);
 return h
}
function xyz(t,y){
 const [r,d,c]=spline(profile,y),x=r*sin(t);
 return [x,y,zFront(x,y,r,d,c,abs(t))]
}
function norm(x,y,z){
 const r=spline(profile,y)[0],u=Math.asin(min(.999999,max(-.999999,x/r)));
 const a=z<spline(profile,y)[2]?(u<0?-PI:PI)-u:u;
 const A=V(...xyz(a+.0008,y)).sub(V(...xyz(a-.0008,y))),
 B=V(...xyz(a,y+.04)).sub(V(...xyz(a,y-.04)));
 return A.cross(B).normalize().toArray()
}
function blush(x,y,z){
  let X=abs(x),skin=C(china);
  if(z<9)return skin.multiplyScalar(.84);
  skin.lerp(C(0xfa7b78),.487*bell(X-29.41,y+22.69-.019*x,13.31,8.17));
  skin.lerp(C(0xd78670),.28*bell(X-E,y+5,15.11,10.23));
  skin.lerp(C(0xd8938b),.11*bell(X-E,y+13.8,11.8,3.55));
  skin.lerp(C(0xb77658),.22*bell(X-33,y+6,4.94,6.34));
  skin.lerp(C(0xf69587),.22*bell(X,y+19,7.5,4.17));
  skin.lerp(C(0x98544c),.59*bell(X-3.31,y+22.78+.218*(X-3.31)-.012*x,1.268,.534));
  let q=y-lipLine(x),h=q>0?2.41+1.02*exp(-sq((X-3)/2.35)):3.97;
  let painted=sm(1.12,.56,sq(X/10.57)+sq(q/h));
  skin.lerp(C(q>0?0xc95557:0xe37776),painted*.99);
  skin.lerp(C(0x984547),.78*exp(-sq(q/.41))*sm(11.83,8.79,X));
  skin.lerp(C(0xb75552),.51*bell(X-10.48,q,1.12,1.21));
  const brow=sm(15,34,y)*sm(-10,41,z);
  const fringe=bell(X-39,y-8,8,29);
  return skin.multiplyScalar((.77+.23*sm(-4,36,z))*(1-.115*brow-.078*fringe))
}
// All regions share a sampled seam. The back edges are extruded inwards,
// remaining physically visible as the independent porcelain plates release.
function plates(head,jaw,A,low){
 const r=[],prefix=low?'small':'hero';
 const angles=[0,Math.asin(mn/56),.391,Math.asin(mx/56),1.16,PI];
 const counts=low?[5,5,5,4,6]:[30,28,28,27,29];
 const wave=(k,t,m,side)=>{
  if(k===0||k===5||t===0)return 0;
  let a=(k*51+m*5+side),q=t*7;
  let piece=spline([[0,0],[.14,-.52],[.26,.32],[.32,-.17],[.48,1.1],[.57,.41],[.72,-.5],[.82,-.27],[1,.99]],t)[0];
  return (.042*piece*sin(a-1.35)+.114*t*sin(a)+(.017+.04*sm(.05,.5,t))*t*sin(q*5+a)+.009*sin(107*t+a)*sin(PI*t))*sin(PI*t*1.3)
 };
 for(let sign of [-1,1])for(let k=0;k<5;k++)for(let m=0;m<3;m++){
   const isJaw=m==2,front=k<4,n=counts[k],h=low?[14,10,7][m]:[73,57,46][m];
   const part=group(isJaw?jaw:head,...(isJaw?[0,18,5]:[0,0,0]),'China '+sign+' '+k+' '+m);
   let key=prefix+'shell'+sign+'_'+k+'_'+m;
   let shape=(u,v)=>{
     // Reuse the back-of-head budget along the eye and jaw openings.
     if(low)v=m===2?v+.53*v*(1-v):m===1?v-.64*v*(1-v):mix(v,.5-.5*cos(v*PI),.53);
     if(!low)v=m===2?v+.292*v*(1-v):m===1?v-.441*v*(1-v):v;
     let t=m==0?1-v:m==1?v:0;
     let a=mix(angles[k]+wave(k,t,m,sign),angles[k+1]+wave(k+1,t,m,sign),u);
     if(m==2)a+=mix(wave(k,1,0,sign),wave(k+1,1,0,sign),u)*v;
     let eye=eyeArc(min(1.5,a),m==1);
     if(k===0)eye+=mix(1.21,0,u)+.65*sin(u*TAU*2)*sign;
     if(k===3)eye+=sin(PI*u)*(2.2*sin(u*14+sign*2)+6.3*sign);
     if(a>1.5)eye=Y+.62;
     let y=m==2?mix(-56,jawEdge(a*sign),v):m==0?mix(jawEdge(a*sign),eye,v):mix(eye,66,v);
     if(!low&&k===0){
       let drift=spline([[-62,0],[-42,-.011],[-34,0],[-28,.017],[-22,-.021],[-19,-.012],
          [-12,.051],[-8,.024],[-6,.034],[-3,-.005],[4,-.023],[9,-.063],[13,-.04],
          [17,-.049],[27,.008],[32,-.016],[42,.032],[46,.013],[66,.022]],y)[0];
       return xyz(sign*a+drift*(1-u),y)
     }
     return xyz(sign*a,y);
   };
   // Sparse interpolated paint bleeds into the lips and nostrils. Only the
   // diffuse undercoat is vertex painted here. Detail follows the rest pose.
   const tint=low&&front?(x,y,z)=>C(china).lerp(C(0x9e4337),.43*bell(abs(x)-30,y+19,11.7,9.8))
       .multiplyScalar(1-.34*sm(13,35,y)-.29*sm(32,52,abs(x))):blush;
   const skin=mesh(part,A.plates,key,()=>surface(n,h,shape,tint,sign<0,norm));
   if(!low&&isJaw&&k<2){
     const p=skin.geometry.attributes.position,open=p.clone();
     for(let i=0;i<p.count;i++){
       const x=p.getX(i),y=p.getY(i),f=sm(10.3,5.2,abs(x))*sm(-47,-33,y);
       open.setY(i,y-3.36*f*(1-.015*x));open.setZ(i,p.getZ(i)-.46*f)
     }
     skin.geometry.morphAttributes.position=[open];skin.updateMorphTargets();
     r.push((b,speech)=>skin.morphTargetInfluences[0]=speech*(1-b))
   }
   if(!low&&front){
     let walls=mesh(part,A.inner,key+'chipped',()=>{
       const edge=(N,fn)=>surface(N,3,(u,v)=>{
         let [x,y,z]=fn(u);const grit=sin(41.7*x+13.27*y)*.076+.08*cos(7.2*x-1.37*y);
         return [x*(1-.038*v),y*(1-.025*v),z-(2.17+grit)*v]
       },(x,y,z,i)=>C(0xddbe9b).lerp(C(0x301d19),sm(.052,.94,Math.floor(i/(N+1))/3)).multiplyScalar(.87+.13*cos(x*11+y*61+z*13)));
       return [edge(n,u=>shape(u,0)),edge(n,u=>shape(u,1)),edge(h,u=>shape(0,u)),edge(h,u=>shape(1,u))]
     });
     let origin=V(...shape(.48,.46)),base=part.position.clone(),id=(k*4+m*7+sign*5);
     let direction=V(sign*(.14+1.96*abs(sin(id))),m==2?-3.1:m==0?-1.52:.68,3.6*sin(4.1*id));
     if(!k)direction.x*=.21;
     if(m==0&&k==1)direction.multiplyScalar(2.12);
     if(m==0&&k==2)direction.add(V(sign*1.98,-2.45,2.18*sign));
     if(m===1&&k===2)direction.add(V(1.68*sign,1.32,-2.1));
     const rot=V(.084*sin(id*.8),.095*cos(id),.111*sign*sin(id*.65));
     if(k===0){rot.multiplyScalar(.21);direction.multiplyScalar(.22)}
     r.push(b=>{
       const f=sm(.12+(id+31)%5*.049,.84+.064*sin(id),b)*(1+.26*sm(.38,.73,b)*(1-sm(.73,1,b)));
       part.rotation.set(rot.x*f,rot.y*f,rot.z*f);
       part.position.copy(base).addScaledVector(direction,f).add(origin).sub(V().copy(origin).applyQuaternion(part.quaternion));
       walls.visible=b>0.012;
     });
   }
 }
 return r
}
// Pivot about the glass, with a variable travel across the width. The ends
// remain seated in the corners. A lash turns as a unit with its own root.
function sleepingGlass(lid,A,sign){
 const span=11.92;
 function angle(x,closed){
   const t=max(-1,min(1,x*sign/span)),m=pow(max(0,1-t*t),.735);
   const y=.62*t-.115+(closed?(-6.59-.38*t):(6.58-.48*t))*m;
   return Math.asin(y/sqrt(sq(R+.88)-sq(span*t)))
 }
 function curve(u,v){
   let x=(u-.5)*24.16,h=sqrt(sq(R+.88)-sq(x)),a=mix(angle(x,false),1.87,v);
   return [x,h*sin(a),h*cos(a)]
 }
 const shells=mesh(lid,A.lid,'sleep'+sign,()=>surface(58,24,curve,
   (x,y,z,i)=>C(0xffdcc9).lerp(C(0xc18470),.38*exp(-Math.floor(i/59)/2.7))
    .multiplyScalar(1-.26*sm(4,12,abs(x))),false,(x,y,z)=>V(x,y,z).normalize().toArray()));
 let roots=[];
 const hair=mesh(lid,A.inner,'silkLashes'+sign,()=>{
   const rr=rand(365+sign*93),parts=[pipe(Array.from({length:39},(_,i)=>curve(.015+.97*i/38,0)),t=>.132+.223*pow(sin(t*PI),.61),0x321a14,52,7)];
   for(let i=0;i<75;i++){
     const cl=Math.floor(i/3),j=i%3-1,pitch=.46*sin(cl*3.31);
     let k=.082+.831*(3*cl+1.68+pitch+.52*j+.23*(rr()-.5))/75;
     const [x,y,z]=curve(.5+sign*(k-.5),0);
     const length=(1.84+3.62*k)*(.72+.295*rr()+.1*sin(cl*1.63));
     const spread=sign*((k-.25)*1.88+.23*sin(cl*1.87)+.33*(rr()-.5)+j*.31);
     const sweep=(.86+3.09*k)*(.76+.571*rr()),width=(.081+.065*k)*(.81+rr()*.34);
     const tuft=pipe([[x,y,z],[x+spread*.27,y-.18,z+length*.34],
       [x+spread*.68,y+.37*sweep,z+length*.78],[x+spread,y+sweep,z+length]],
       t=>width*pow(1-t,.76),j?0x341d19:0x5c3b29,8,4);
     roots.push([parts.at(-1).attributes.position.count,x,tuft.attributes.position.count]);
     parts.push(tuft)
   }
   return parts
 });
 const animate=[shells,hair].map((m,i)=>{
   const g=m.geometry,{position:p,normal:n}=g.attributes;
   const pos=p.array.slice(),nor=n.array.slice();
   const arcs=new Float32Array(p.count);
   const turn=x=>angle(x,true)-angle(x,false);
   for(let j=0;j<arcs.length;j++)arcs[j]=turn(pos[j*3]);
   if(i&&roots.length){
     let base=roots[0][0];
     for(let [,x,n] of roots){arcs.fill(turn(x),base,base+n);base+=n}
     g.userData.arcs=arcs
   }
   const data=g.userData.arcs||arcs;
   return f=>{
     for(let j=0,k=1;j<data.length;j++,k+=3){
       const theta=(1-f)*data[j],c=cos(theta),s=sin(theta);
       p.array[k]=pos[k]*c+pos[k+1]*s;p.array[k+1]=pos[k+1]*c-pos[k]*s;
       n.array[k]=nor[k]*c+nor[k+1]*s;n.array[k+1]=nor[k+1]*c-nor[k]*s
     }
     p.needsUpdate=n.needsUpdate=true
   }
 });
 let prev=-1;
 return f=>{if(f!==prev){for(let bend of animate)bend(f);prev=f}}
}
function eyeAssembly(head,A,sign,low){
 const eye=group(head,E*sign,Y,Z,sign===1?'Glass L':'Glass R');
 const ball=group(eye),lid=group(eye);
 const q=low?'d':'h';
 if(low){
   // A single continuous cornea, turned by the existing glass-eye pivots.
   // The moving catchlight now clears the dome without a second white bead.
   mesh(ball,A.skin,'farEye',()=>surface(16,8,(u,v)=>{
     let a=TAU*u,b=v*(1.12+.64*v);
     return [R*cos(a)*sin(b),R*sin(a)*sin(b),R*cos(b)+.49*exp(-sq(b/.42))]
   },0xffffff,true,(x,y,z)=>V(x,y,z).normalize().toArray()));
 }else{
   mesh(ball,A.sclera,'sclera',()=>{
     let a0=Math.asin(7.69/R);
     return surface(76,45,(u,v)=>{
       let a=u*TAU,p=mix(a0,PI,v);
       return [R*cos(a)*sin(p),R*sin(a)*sin(p),R*cos(p)]
     },(x,y,z)=>C(0xfff6e9).multiplyScalar(1.-.125*sm(1,9,y)-.18*sm(7.2,12.37,abs(x))),true)
   });
   mesh(ball,A.iris,'iris',()=>surface(124,38,(u,v)=>{
     let a=u*TAU,r=v*7.87;
     return [r*cos(a),r*sin(a),11.33+.485*v*v-.224*sm(.46,.42,v)]
   },0xffffff,true));
   mesh(ball,A.glass,'dome',()=>surface(88,34,(u,v)=>{
     let a=u*TAU,p=v*1.12;
     return [14.13*cos(a)*sin(p),14.13*sin(a)*sin(p),14.14*cos(p)+.716*exp(-sq(p/.409))]
   },0x000000,true)).castShadow=false;
 }
 const adjust=low?null:sleepingGlass(lid,A,sign);
 if(low){
 const contour=(u,v)=>{
   let x=(u-.5)*23.46,h=sqrt(sq(R+.716)-sq(x)),a=mix(-.107*(1-sq(x/11.73))+.056*x*sign/11.73,2.5,v);
   return [x,h*sin(a),h*cos(a)]
 };
 mesh(lid,A.lid,q+'eyelid'+sign,()=>surface(low?13:51,low?8:36,contour,
   (x,y,z)=>C(0xeecdb0).lerp(C(0x9d6355),sm(4,-3,y)*.68).multiplyScalar((low?.52:1)*(1-.25*sm(5,12,abs(x))))));
 mesh(lid,A.inner,q+'lashes'+sign,()=>{
   const rr=rand(sign*793+91),parts=[pipe(Array.from({length:19},(_,i)=>contour(.01+.98*i/18,0)),t=>.191+.29*sin(t*PI),0x39201a,low?9:24,low?3:6)];
   if(low)for(let i=0;i<19;i++){
     const u=(i+.33+.34*rr())/19,[x,y,z]=contour(u,0);
     const w=.19+.17*rr(),sweep=sign*(.72+.73*rr())+.079*x;
     const size=(2.7+2.3*(.5+(u-.5)*sign))*(.62+.51*rr());
     parts.push(surface(1,2,(t,v)=>[x+(t-.5)*2*w*(1-v)+sweep*v,
       y-.43*v+size*.32*v*v,z+size*v-.11],0x221514));
   }
   return parts
 });
 }
 const detail=mesh(head,A.inner,q+'brow'+sign,()=>{
     let out=[];
     if(low)out.push(pipe(Array.from({length:13},(_,j)=>{
       const t=j/12,a=mix(.18,.593,t),y=eyeArc(a,false)-.19;
       const p=xyz(sign*a,y);p[2]+=.21;return p
     }),t=>.36*pow(sin(PI*t),.48),0x4e221b,12,3));
     for(let i=0;i<(low?0:17);i++){
       let u=(i+.5+.17*sin(i*4.63))/17,a=mix(.179,.592,u),y=eyeArc(a,false)-.156,[x,_,z]=xyz(sign*a,y);
       out.push(pipe([[x,y,z],[x+sign*(u-.2)*.6,y-.59,z+.31],[x+sign*(u*1.15-.24+.19*sin(4*i)),y-.97-.318*cos(8.1*i),z+.43]],t=>.071*(1-t),0x784537,5,4))
     }
     return out
   });
 return {eye,ball,lid,pose:(s,b)=>{
   detail.visible=b<.16;
   // The two weights catch on different teeth. Only the gravity input drives
   // the release and the short rebound, so a completely still pose stays still.
   const l=sign>0?.037:.197;
   const f=.32*sm(l,l+.32,s.eyes)+.68*sm(l+.329,l+.69,s.eyes)
     +.047*sm(l+.61,l+.704,s.eyes)*(1-sm(l+.706,l+.8,s.eyes));
   const lock=.018*sign-.016;
   ball.position.set(0,-1.62*b,-24*b-1.07*(1-f));
   ball.rotation.set(s.gazeY+lock+.19*(1-f),s.gazeX-sign*.019-.018,0,'YXZ');
   const sleepy=sm(0,.06,s.jaw||0)*.012
   if(adjust)adjust(f-sleepy*(1-b));
   lid.rotation.x=(low?.342-(.775+.015*sign)*f+sleepy*(1-b):0)-.95*b;
 }}
}
function throat(head,jaw,A){
 const n=112,m=72,depth=new Float32Array((n+1)*(m+1));
 const lip=Array.from({length:n+1},(_,i)=>{
   const u=(i/n-.5)*2,a=u*1.3;
   return V(...xyz(a,jawEdge(a)))
 });
 const g=surface(n,m,(u,v,i)=>lip[i].toArray(),(x,y,z,i)=>{
   // The old leather bellows pulls inside out as the lower plate falls.
   const k=i%(n+1),v=Math.floor(i/(n+1))/m;
   const a=x/32+(v-.5)*.17,h=2*v-1;
   const r=Math.sqrt(a*a+h*h),arc=Math.atan2(h,a);
   const rib=pow(.5+.5*cos(37*r+1.9*sin(arc*3)+.47*sin(arc*15)+.36*sin(arc*28)),3);
   const fold=sm(.27,.66,r)*(1-.74*sm(1.03,1.64,r));
   depth[i]=fold*(rib*2.32+.45*sin(arc*13+r*2))-(1-sm(.02,.82,r))*9;
   const border=sm(.75,1.08,r);
   return C(0x060303).lerp(C(0x603c2d),fold*(.26+.68*rib+.22*border)).multiplyScalar(.68+.32*sin(k*1.761+v))
 });
 const pocket=new T.Mesh(g,A.inner);
 pocket.name='Inner cavity';pocket.frustumCulled=false;head.add(pocket);
 const struts=[];
 for(let i of [-1,1]){
   const hinge=group(head,i*29,-27,31,'Jaw spring');
   mesh(hinge,A.brass,'Return shaft',()=>[
     ell(0,0,0,2.6,2.6,2.4,0xad7741,13),
     pipe([[0,0,0],[0,-9,0],[0,-27,0]],.94,0xa87545,5,9),
     pipe(Array.from({length:73},(_,k)=>[1.65*cos(k*.77),-1.3-k*.23,1.65*sin(k*.77)]),.47,0x62371e,88,5),
     ell(0,-27,0,2.1,2.1,2.1,0x8e632f,12)
   ]);
   // Frayed strands hold on to the two worn stitches alongside each strut.
   const strands=mesh(hinge,A.brass,'Bent retainers '+i,()=>{
     const R=rand(733+i),bits=[];
     for(let q=0;q<7;q++){
       const x=1.6+q*.95,z=-3-R()*4.5,s=(q%2)*2-1;
       const points=Array.from({length:11},(_,k)=>{
         const t=k*.1,mid=sin(t*PI);
         return [-i*(x+mid*(2.1+q*.55+.62*sin(10*t+q)+R()*.7)),
           -t*27+mid*s*(R()*1.8+.15*q),
           z+mid*(.1+q*.7+.52*sin(8*t+q))];
       });
       bits.push(pipe(points,q===1?.4:.17+R()*.1,q%3===1?0x9c6032:0x482922,22,6));
     }
     return bits
   });
   strands.castShadow=false;
   struts.push({i,hinge})
 }
 const pos=g.attributes.position,top=V(),bottom=V(),p=V();
 return s=>{
   let b=sm(.21,.96,s.breakage);
   pocket.visible=b>.003;
   for(let {i,hinge} of struts){
     hinge.visible=b>.16;
     if(!hinge.visible)continue;
     bottom.set(i*27,-13,42).applyQuaternion(jaw.quaternion).add(jaw.position).sub(hinge.position);
     hinge.scale.y=bottom.length()/27;
     hinge.quaternion.setFromUnitVectors(V(0,-1,0),bottom.normalize())
   }
   if(!pocket.visible)return;
   for(let k=0;k<=n;k++){
     top.copy(lip[k]);
     bottom.copy(top).add(V(0,18,5)).applyQuaternion(jaw.quaternion).add(jaw.position);
     for(let j=0;j<=m;j++){
       const v=j/m,f=sin(PI*v);
       p.copy(top).lerp(bottom,v);
       const idx=k+j*(n+1),radius=1-.25*f+f*.035*sin(v*35+1.2*k/n);
       pos.setXYZ(idx,p.x*radius,p.y,p.z-3-(16-depth[idx])*b*f)
     }
   }
   pos.needsUpdate=true;g.computeVertexNormals()
 }
}
export function headRig(spine,A,low){
 const neck=group(spine,0,127,0,'Cervical pivot'),head=group(neck,0,61,0,'Head');
 const jaw=group(head,0,-18,-5,'Mandible'),q=low?'d':'h';
 const shards=plates(head,jaw,A,low),eyes=[1,-1].map(i=>eyeAssembly(head,A,i,low));
 const aperture=low?null:throat(head,jaw,A);
 const damage=low?null:failureRig(head,jaw,A,a=>V(...xyz(a,jawEdge(a))));
 mesh(head,A.inner,q+'cavity',()=>[
   ell(0,4,-10,46,45,34,0x070404,low?8:36),
   ell(0,-24,8,31.5,12.4,28.4,0x0c0402,low?7:28),
   ...(low?[]:[-1,1].map(i=>ell(i*E,Y,8,16.8,14.5,10.8,0x130b0b,23)))
 ]);
 if(low)mesh(head,A.inner,'dThroat',()=>surface(19,2,(u,v)=>{
   const a=(u-.5)*2.58,y=jawEdge(a)+1.6-9*v;
   const [x,,z]=xyz(a,y);
   return [.94*x,y,z-4.9-2.6*sin(PI*v)]
 },0x110506));
 if(!low){
   mesh(head,A.inner,'aperture',()=>[
     ...[-1,1].map(i=>surface(38,9,(u,t)=>{
        const a=TAU*u;
        return [E*i+(14.73+2.1*sin(t*PI))*cos(a),Y+(12.1+3.9*sin(t*PI))*sin(a),37.5-28*t]
     },0x0c0504)),
     ...[-1,1].map(i=>ell(i*E,Y,9,16.88,15.03,11.47,0x030101,28)),
     ell(0,-33,23,23.1,6.34,16.13,0x100304),
     ell(0,-33,11,26.3,7.6,16.2,0x0c070a)
   ]);
   mesh(jaw,A.inner,'mandibleInlay',()=>[
     ell(0,-22,23,25,6.7,19.2,0x120706,28),
     ell(0,-22,29,21,5,17,0x110203,25),
   ]);
   mesh(head,A.brass,'pivots',()=>[-1,1].map(i=>[
     ell(i*35,-24,18,4.23,5.6,5.6,0xbb8745),
     pipe([[i*34,-20,14],[i*31,-32,23],[i*25,-39,24]],2.25,0x996638,9,7),
     ...Array.from({length:6},(_,k)=>ell(i*(k+.5)*3.09,-31.4,42.1-.13*k*k,1.32,3.18,1.9,0x735539,10,6))
   ]));
   mesh(head,A.skin,'lobes',()=>[-1,1].map(i=>[
     ell(i*53,-10.4,1,7,10.2,6.45,0xf4cbb7),
     ell(i*56,-10.3,2.9,4.1,6.92,4.37,0xe4ab96)
   ]));
 }
 return {neck,head,jaw,eyes,pose(s){
   let b=sm(0,.57,s.breakage);
   const snap=sm(.21,.84,s.breakage)
   const catchBack=sm(.84,1,s.breakage)
   const stretch=s.snap||0
   jaw.rotation.x=(low?.106*s.jaw:0)+1.19*snap-.116*catchBack+.063*stretch;
   jaw.position.set(4.35*snap,-18-14*snap-2.2*stretch,-5+31*snap);
   jaw.rotation.y=-.058*snap;
   jaw.rotation.z=.202*snap+.11*stretch;
   eyes.forEach(e=>e.pose(s,b));shards.forEach(run=>run(s.breakage,s.jaw));
   if(aperture){aperture(s);damage(s)}
 }}
}
````

## src/dollMaterials.js

````js
import * as T from 'three';
import surface from './dollSurface.glsl';
import {stressLines} from './fracture.js';
import {makeMarks} from './enamelMarks.js';
import {twinMaterial} from './twins.js';
let fractureMap,marksMap;
// The inner painted ring yields to the aperture in two catches. Shared
// only by the hero surfaces, so the distant figures keep their own glass.
const darkAdaptation={value:new T.Vector2()};
const innocence={value:1};
export function stare(pupil,tarnish,light=1){innocence.value=light;darkAdaptation.value.set(pupil,tarnish)}
const chin={value:new T.Vector3()};
export function shadeCollar(head){
  chin.value.set(0,-38,13).applyMatrix4(head.matrixWorld);
}
const uniforms={innocence,chin,darkAdaptation,practicals:{value:new T.Vector4(1,1,1,0)},failure:{value:0}};
// Track both pinches in metres. Screen-space AO cannot see the supporting
// hand on the far side of a sleeve, or the gap inside each brass petal.
const pads={value:Array.from({length:8},()=>new T.Vector4())};
const p=new T.Vector3();
export function fingerShadows(hands,t){
 for(let j=0;j<2;j++){
   const hand=hands[j];
   if((t<70.48||t>98.76)&&(t<285.88||t>295.695)||!hand.root.visible){
     for(let i=0;i<4;i++)pads.value[j*4+i].w=0;
     continue;
   }
   hand.model.updateWorldMatrix(true,false);
   for(let i=0;i<2;i++){
     const finger=hand.contact.fingers[i?4:0];
     p.copy(finger.pad).applyMatrix4(hand.model.matrixWorld);
     pads.value[j*4+i*2].set(p.x,p.y,p.z,i?.0082:.0068);
     p.copy(finger.joints[2]).applyMatrix4(hand.model.matrixWorld);
     pads.value[j*4+i*2+1].set(p.x,p.y,p.z,i?.0102:.0077);
   }
 }
}
// Soft occlusion on the neck, yoke and the bear. The source follows the
// moving weight of the head even when the chin is off screen.
const occlusion=`
 vec3 toChin=1000.*(eyeWorld-chin);
 float gap2=max(0.,dot(toChin,toChin)-729.);
 float underJaw=.37*exp2(-.00136*gap2)+.164*exp2(-.00051*gap2);
 outgoingLight *= 1.-vec3(.915,.969,1.)*underJaw;
 if(heldPads[0].w>0.){
   float sh=0.;
   for(int i=0;i<8;i+=2){
     vec3 a=heldPads[i].xyz;
     vec3 axis=heldPads[i+1].xyz-a;
     float t=clamp(dot(eyeWorld-a,axis)/max(1.e-9,dot(axis,axis)),0.,1.);
     vec3 d=(a+t*axis-eyeWorld)*1000.;
     float r=mix(heldPads[i].w,heldPads[i+1].w,t)*1000.;
     float distance2=max(0.,dot(d,d)-r*r);
     sh=max(sh,.548*exp2(-distance2*.022)+.209*exp2(-distance2*.0023));
   }
   outgoingLight *= 1.-vec3(.89,.98,1.)*sh;
 }`;
const glaze = {
  brass:['',
    String.raw`vec2 xy=finePos.xy+vec2(.52,.74)*finePos.z;
      float bloom=enamelNoise(xy*.29+1.1*enamelNoise(xy*.57));
      float grit=enamelNoise(xy*2.84);
      float damage=smoothstep(.59,.893,bloom*.7+.3*grit);
      float striae=enamelNoise(xy*vec2(12.1,.794))-.5;
      float detail=1.-smoothstep(.086,.17,length(fwidth(xy)));
      diffuseColor.rgb=mix(diffuseColor.rgb,vec3(.039,.091,.074),damage*.79);
      diffuseColor.rgb*=.96+.14*striae*detail+.116*(grit-.5);
      roughnessFactor+=.21*damage+.051*(grit-.5)+.124*striae*detail;
      float carving=.092*damage+.05*striae*detail;
      normal=normalize(normal+vec3(dFdx(carving),dFdy(carving),0.));`,''],
  mohair:['',
    String.raw`vec2 fibreUV=finePos.xy+finePos.z*vec2(.63,-.88);
      float nap=enamelNoise(fibreUV*vec2(4.1,2.5));
      float tuft=enamelNoise(fibreUV*1.75);
      diffuseColor.rgb*=.57+.43*nap+.38*tuft;
      normal=normalize(normal+vec3(dFdx(tuft),dFdy(tuft),0.)*.42);`, ''],
  sclera:['',
    String.raw`vec2 glassXY=finePos.xy;
      float join=abs(glassXY.x);
      float radius2=length(glassXY*vec2(.074,.131));
      float rim=smoothstep(.67,1.11,radius2);
      float wisp=enamelNoise(glassXY*vec2(.34,3.14))-.5;
      diffuseColor.rgb*=(vec3(1.,.995,.987)-rim*vec3(.235,.32,.337)+.044*wisp)*(1.-.837*darkAdaptation.y);
      float stain=enamelNoise(glassXY*.34)*.39+enamelNoise(glassXY*3.8)*.12;
      diffuseColor.rgb*=mix(vec3(1.,.994,.983),vec3(.81,.56,.462),
        smoothstep(6.,12.5,join)*(.51+stain));`,
    'outgoingLight*=(1.-.9998*practicals.w)*(1.04+.032*innocence-.465*smoothstep(-1.,7.,finePos.y));'],
  porcelain:[
    'roughnessFactor *= .89+.21*enamelNoise(finePos.xy*1.8);',
    String.raw`vec2 xy=finePos.xy+.35*finePos.z;
    float fissure=enamelHairline(xy*.105)*(1.-.935*innocence);
    float age=smoothstep(.17,.83,enamelNoise(xy*.056));
    float grain=enamelNoise(xy*8.);
    float fine=1.-smoothstep(.056,.255,length(fwidth(xy)));
    grain=mix(.5,grain,fine);
    float slip=enamelNoise(xy*.83+.121*enamelNoise(xy*1.91))-.5;
    float pore=smoothstep(.74,.93,grain)*smoothstep(.26,.68,age);
    diffuseColor.rgb*=vec3(1.,.976,.932)+vec3(.023,.054,.073)*slip-vec3(.39,.48,.54)*pore;
    roughnessFactor+=.041*age+.084*slip+pore*.151;
    float dent=grain*.043+slip*.115-.21*fissure-.13*pore;
    normal=normalize(normal-vec3(dFdx(dent),dFdy(dent),0.));
    float wax=enamelNoise(xy*.35)*.065+enamelNoise(xy*2.6)*.028;
    diffuseColor.rgb*=.95+wax+.058*(grain-.5)-fissure*age*(.55+.33*failure);
    roughnessFactor+=fissure*.16+(grain-.5)*.079;
    normal=normalize(normal+vec3(dFdx(grain),dFdy(grain),0.)*.025);
    `,
    ''
  ],
  velvet:['',
    String.raw`float nap=enamelNoise(finePos.xy*vec2(2.8,.73)+.37*finePos.z);
      float thread=enamelNoise(finePos.zy*9.+finePos.x);
      vec2 weave=finePos.xy+vec2(.764,-.119)*finePos.z;
      float age=enamelNoise(weave*.16);
      float coverage=1.-smoothstep(.085,.225,length(fwidth(weave)));
      float warp=weave.x*27.5+sin(1.9*weave.y)*1.17;
      float weft=coverage*sin(warp)*cos(weave.y*26.4+.64*sin(warp));
      thread=mix(.5,thread,coverage);
      float lint=coverage*smoothstep(.75,.96,enamelNoise(weave*vec2(11.2,1.63)+.83*nap));
      diffuseColor.rgb*=1.+.21*lint+.09*weft;
      diffuseColor.rgb*=(.57+.31*nap+.25*thread+.2*age+.039*weft);
      float d=cos(weave.x*.77)*sin(weave.y*.49+.6*cos(weave.x*.77));
      diffuseColor.rgb+=vec3(.023,.006,.003)*smoothstep(.71,.86,d)*age;
      roughnessFactor=clamp(.69+.19*nap,0.,1.);
      float velvetFuzz=thread+.31*weft+.5*lint;normal=normalize(normal+vec3(dFdx(velvetFuzz),dFdy(velvetFuzz),0.)*.128);`,
    String.raw`float rim=pow(1.-abs(dot(normal,normalize(vViewPosition))),2.5);
      outgoingLight+=(vec3(.38,.10,.105)*rim*rim+vec3(.23,.045,.035)*rim)
        *(reflectedLight.directDiffuse.r+reflectedLight.indirectDiffuse.r)*3.1;`
  ],
  silk:['',
    String.raw`float weft=.5+.5*sin(fineUV.y*181.+.68*sin(fineUV.x*24.));
      diffuseColor.rgb*=.91+.11*weft;
      roughnessFactor*=.93+.18*weft;`,
    String.raw`vec3 weave=normalize(dFdx(vViewPosition)*dFdy(fineUV.y)-dFdy(vViewPosition)*dFdx(fineUV.y)+vec3(1.e-9));
      float streak=pow(1.-abs(dot(weave,normalize(vViewPosition))),8.);
      outgoingLight+=streak*(totalDiffuse+totalSpecular)*vec3(.69,.47,.32);`
  ],
  lace:['',
    String.raw`vec2 warp=finePos.xy+.41*finePos.z;
      float twist=enamelNoise(warp*vec2(3.6,1.8));
      float tea=enamelNoise(warp*.22);
      diffuseColor.rgb*=vec3(.993,.975,.913)*(.71+.31*twist+.189*tea);
      normal=normalize(normal+vec3(dFdx(twist),dFdy(twist),0.)*.14);`,''],
  iris:['',
    String.raw`vec2 p=finePos.xy/7.87;
      vec3 ray=normalize(refract(-normalize(vViewPosition),normal,1./1.51));
      // The painted iris sits behind the glass. Resolve the incident
      // ray along object-space tangents so the refraction turns with the eye.
      vec3 dpdx=dFdx(vViewPosition),dpdy=dFdy(vViewPosition);
      vec2 du=dFdx(finePos.xy),dv=dFdy(finePos.xy);
      vec3 basisX=normalize(dpdx*dv.y-dpdy*du.y+vec3(1e-9));
      vec3 basisY=normalize(dpdy*du.x-dpdx*dv.x+vec3(1e-9));
      p+=vec2(dot(ray,basisX),dot(ray,basisY))*.086*max(0.,1.-length(p));
      float t=atan(p.y,p.x)*19., r=length(p);
      float f=enamelNoise(vec2(t*2.15,r*4.3));
      float line=enamelNoise(vec2(t*6.5,r*7.));
      float limbus=1.-smoothstep(.803,.98,r);
      float outer=smoothstep(.71,.957,r);
      float micro=enamelNoise(vec2(t*4.57+.77*sin(t*.82+11.*r),r*12.47));
      float whirl=enamelNoise(vec2(t*.744+.68*cos(14.*r),r*18.6));
      vec3 pigment=mix(vec3(.002,.013,.035),vec3(.064,.191,.361),f*.42+line*.54);
      float core=.52+.354*darkAdaptation.x+.016*(f-.5)+.016*(line-.5);
      float tendril=enamelNoise(vec2(t*1.2+2.2*sin(r*8.+.22*t),r*8.));
      float corona=1.-smoothstep(.012,.12,abs(r-.552-.092*tendril));
      float fibers=pow(enamelNoise(vec2(4.92*t+f*2.3,r*2.35)),2.);
      pigment*=vec3(.84,1.02,1.02)*(.73+fibers*1.38);
      pigment*=.71+.5*micro+.29*whirl;
      pigment+=vec3(.042,.108,.107)*tendril+vec3(.28,.123,.035)*(.24+.76*line)*corona;
      pigment=mix(pigment,vec3(.15,.17,.13),.56*(1.-smoothstep(.47,.66,r)));
      pigment+=vec3(.054,.076,.114)*exp(-pow(13.*abs(r-.78+.06*f),2.))*line;
      float suns=exp(-pow(abs(r-.481-.102*whirl-.047*line)*22.,2.));
      pigment+=vec3(.271,.167,.049)*suns*(.19+.82*line)*(.937-.472*micro);
      pigment*=1.-outer*.339;
      float lens=exp(-pow(abs(r-.792)*6.6,2.))*smoothstep(-.16,.73,-p.y);
      pigment+=vec3(.045,.129,.183)*lens*(.65+.41*micro);
      vec3 vitrum=vec3(.0005,.0009,.0015)+vec3(.002,.009,.014)*smoothstep(.21,.437,r);
      float edgeAA=.013+clamp(fwidth(r)*.35,0.,.078);
      float brass=exp(-pow(abs(r-core-.024)*46.,2.))*(.52+.48*line);
      pigment+=darkAdaptation.x*brass*vec3(.18,.084,.022);
      vitrum*=1.-.836*darkAdaptation.x;
      diffuseColor.rgb=mix(vitrum,pigment,smoothstep(core-edgeAA,core+edgeAA,r)*limbus);
      diffuseColor.rgb*=(1.-.98*practicals.w)*(.40+1.24*(1.-smoothstep(-.76,.52,p.y))+.257*innocence);`,
    'outgoingLight*=(1.-.9998*practicals.w)*(1.-.64*darkAdaptation.x);'
  ],
  cornea:['','',
    String.raw`vec3 wNormal=inverseTransformDirection(normal,viewMatrix);
      vec3 mirror=reflect(normalize(eyeWorld-cameraPosition),wNormal);
      vec3 spots=.92*eyeHighlights(eyeWorld,mirror);
      // Reflected softbox from the moonlit window and two pinpoints of the garland.
      vec3 viewN=normal;
      vec2 aperture=viewN.xy+vec2(.268,-.194);
      float blink=smoothstep(1.48,4.2,finePos.z)*(1.-smoothstep(5.9,9.,length(finePos.xy)));
      float dust=exp(-dot(aperture,aperture)*92.);
      vec2 second=aperture-vec2(.118,-.102);
      float sharp=exp(-dot(aperture,aperture)*(1890.-1120.*innocence))+.71*exp(-dot(second,second)*(3900.-2050.*innocence));
      spots+=blink*practicals.z*(vec3(.121,.146,.178)*dust+vec3(2.61,2.42,2.26)*sharp);
      float rimCatch=smoothstep(.31,.62,length(viewN.xy));
      float apron=smoothstep(.16,.43,-viewN.y)*(1.-smoothstep(.46,.71,-viewN.y));
      float glow=.032+.087*rimCatch+.118*apron;
      spots+=blink*darkAdaptation.y*(vec3(.116,.153,.212)*dust+vec3(1.91,1.97,2.08)*sharp);
      spots+=practicals.z*glow*vec3(.49,.57,.68);
      vec3 flame=normalize(vec3(-1.87,.38,-3.52)-eyeWorld);
      float fleck=length(mirror-flame);
      float bounced=length(finePos.xy-vec2(1.3,-.22)-flame.xy*1.6);
      outgoingLight=outgoingLight*(1.-.9999*practicals.w)+spots*(1.-practicals.w)
       +vec3(1.32,.44,.15)*practicals.y*practicals.w*(exp(-220.*fleck*fleck)+.71*exp(-7.*bounced*bounced));
      diffuseColor.a=clamp(.031+max(max(outgoingLight.r,outgoingLight.g),outgoingLight.b),0.,1.);`
  ]
}
glaze.lids=[glaze.porcelain[0],glaze.porcelain[1]+String.raw`
 float lashRoot=1.-smoothstep(.0,.09,fineUV.y);
 float fold=exp(-pow(abs(fineUV.y-.263+.021*sin(fineUV.x*3.14))*34.,2.));
 float shadow=exp(-pow(abs(fineUV.y-.146)*9.4,2.))*(.58+abs(fineUV.x-.5));
 diffuseColor.rgb*=vec3(1.,.945,.91)*(1.-.08*lashRoot-.078*fold-.139*shadow);
 roughnessFactor+=lashRoot*.078;`,glaze.porcelain[2]];
glaze.plates=[glaze.porcelain[0],glaze.porcelain[1]+String.raw`
 // Warm diffuse scatter under a milk-white slip. Let the stark blue and
 // soot tones take over as the room goes dark.
 float scatter=innocence*smoothstep(15.,42.,finePos.z);
 diffuseColor.rgb*=1.+scatter*vec3(.185,.204,.22);
 float jawShade=(1.-smoothstep(-55.,-44.,finePos.y))*(1.-smoothstep(13.,41.,finePos.z));
 diffuseColor.rgb*=1.-jawShade*vec3(.32,.37,.41);
 float fringeLine=32.87-.0067*pow(abs(finePos.x+7.),2.)+1.1*sin(finePos.x*.32);
 float underFringe=smoothstep(-11.,3.6,finePos.y-fringeLine)*smoothstep(8.,32.,finePos.z);
 diffuseColor.rgb*=1.-vec3(.41,.49,.52)*underFringe;
 float brush=(abs(finePos.x)-8.72)/25.9;
 float arch=8.29+3.6*sin(.041+brush*2.91)-brush*1.05+sign(finePos.x)*.22;
 float falloff=abs(finePos.y-arch)/(1.31-.86*clamp(brush,.0,1.));
 float mark=(1.-smoothstep(.58,1.19,falloff))*smoothstep(.0,.12,brush)*(1.-smoothstep(.72,1.,brush));
 vec3 brushMarks=texture2D(marks,finePos.xy/128.+.5).rgb*smoothstep(20.,35.,finePos.z);
 float ink=1.-(1.-.387*mark)*(1.-.877*brushMarks.r);
 diffuseColor.rgb=mix(diffuseColor.rgb,vec3(.196,.093,.042),ink*step(24.,finePos.z));
 vec2 face=vec2(abs(finePos.x),finePos.y);
 float paintedFace=smoothstep(21.,35.,finePos.z);
 vec2 around=face-vec2(20.25,-5.84);
 around.y-=.62*around.x/11.92;
 float sideEye=clamp(around.x/11.92,-1.,1.);
 float rimRise=around.y>0.?7.91-.48*sideEye:6.44+.38*sideEye;
 float socket=sqrt(pow(abs(around.x)/11.92,2.)+pow(abs(around.y)/rimRise,1.36054));
 float lidShadow=exp(-pow(abs(socket-.99)*2.87,2.))*paintedFace;
 float eyeFold=exp(-pow(abs(socket-1.31)*16.5,2.))*.21*paintedFace;
 float blueVeil=exp(-dot(around/vec2(16.,11.),around/vec2(16.,11.)))*paintedFace;
 diffuseColor.rgb*=1.-(vec3(.13,.21,.258)*blueVeil+vec3(.37,.437,.457)*lidShadow+.45*eyeFold)*(1.-.73*innocence);
 float cheek=length((face-vec2(29.,-22.8))/vec2(10.,8.7));
 float dapple=enamelNoise(finePos.xy*.66)+.5*enamelNoise(finePos.xy*3.7);
 diffuseColor.rgb*=1.-.14*dapple*exp(-cheek*cheek)*vec3(.12,1.,.81);
 // Sparse hand-spattered umber under the top glaze, strongest over the blush.
 vec2 dabs=finePos.xy*vec2(.34,.41);
 vec2 cell=floor(dabs);
 vec2 offset=fract(dabs)-.2-.6*vec2(enamelHash(cell),enamelHash(cell+21.));
 float spot=length(offset);
 float flecks=(1.-smoothstep(.024,.118+.37*fwidth(spot),spot))*smoothstep(.47,.84,enamelHash(cell+9.));
 float rouge=exp(-pow(length((face-vec2(22.,-17.65))/vec2(15.,4.22)),2.))*paintedFace;
 diffuseColor.rgb*=1.-rouge*flecks*vec3(.21,.37,.46);
 float lowerLid=(1.-smoothstep(-2.,.19,around.y))*paintedFace;
 float lidLip=exp(-pow(24.*abs(socket-1.089),2.))*lowerLid;
 float lidPaint=exp(-pow(19.*abs(socket-1.033),2.))*lowerLid;
 float rimTarnish=exp(-pow(6.*abs(socket-1.175),2.))*lowerLid;
 diffuseColor.rgb=mix(diffuseColor.rgb,vec3(.397,.181,.093),.34*lidLip);
 diffuseColor.rgb*=1.-.167*lidPaint;
 diffuseColor.rgb+=vec3(.052,.019,.018)*rimTarnish;
 roughnessFactor-=.213*lidLip;
 float innerCorner=exp(-pow(length((around-vec2(-11.41,-.66))/vec2(1.27,.662)),2.))*paintedFace;
 diffuseColor.rgb=mix(diffuseColor.rgb,vec3(.32,.088,.057),.41*innerCorner);
 roughnessFactor-=(.122*innerCorner);
 float eyelidLine=exp(-pow(27.*abs(socket-1.035),2.))*paintedFace;
 diffuseColor.rgb=mix(diffuseColor.rgb,vec3(.29,.097,.064),.235*eyelidLine);
 roughnessFactor-=.09*eyelidLine;
 float irisStain=exp(-pow(length((face-vec2(22.4,-15.3))/vec2(11.,2.8)),2.));
 diffuseColor.rgb*=1.-irisStain*vec3(.045,.082,.056)*paintedFace;
 // Surface dirt catches in the unglazed seam below the glass, down to
 // the capillary seams of the cheek. The marks live in fired millimetres.
 float patina=darkAdaptation.y*paintedFace;
 float speckle=enamelNoise(finePos.xy*vec2(.67,.124));
 float socketArc=length(around/vec2(14.12,9.72));
 float hollow=1.-smoothstep(.72,1.64,socketArc+speckle*.143);
 float rivulet=abs(around.x+1.71*sign(finePos.x)+.167*around.y+1.14*speckle+.16*sin(around.y*1.94));
 float seep=(1.-smoothstep(.21,1.33,rivulet))*smoothstep(6.,11.,-around.y)*(1.-smoothstep(17.,25.,-around.y));
 float frost=patina*clamp(hollow+.48*seep+.32*irisStain,0.,1.);
 diffuseColor.rgb*=1.-frost*vec3(.87,.923,.885);
 roughnessFactor-=.105*seep*patina;
 float corner=length((face-vec2(10.42,-31.13+finePos.x*.015))/vec2(1.83,1.24));
 diffuseColor.rgb*=1.-exp(-corner*corner)*.33*paintedFace;
 float paintLips=(1.-smoothstep( .61,1.,length((face-vec2(0.,-32.32))/vec2(10.65,4.61))))*paintedFace;
 float cupid=-32.32+.31*cos(face.x*.735)*exp(-pow(face.x/4.16,2.))+
 (1.19+.015*finePos.x)*pow(face.x/10.42,2.)*exp(1.02-1.03*pow(face.x/10.42,2.));
 float lipY=face.y-cupid;
 float rimY=lipY>0.?2.41+1.02*exp(-pow(abs(face.x-3.)/2.35,2.)):3.97;
 float shape=length(vec2(face.x/10.57,lipY/rimY));
 float rougeLip=(1.-smoothstep(.871,1.018,shape+.029*(dapple-.7)))*paintedFace;
 float polish=smoothstep(.23,1.69,abs(lipY))*rougeLip;
 vec3 dye=mix(vec3(.823,.209,.197),vec3(.643,.117,.134),smoothstep(-.42,.24,lipY));
 diffuseColor.rgb=mix(diffuseColor.rgb,dye*(.91+.094*dapple),.71*polish);
 float glossLip=exp(-pow(length(vec2((finePos.x+1.24)/3.04,(lipY+2.28)/.59)),2.))*polish;
 diffuseColor.rgb+=glossLip*vec3(.123,.079,.078);
 float lipGrain=enamelNoise(vec2(finePos.x*3.68,lipY*.45));
 diffuseColor.rgb*=1.-.371*exp(-pow(abs(lipY)*2.29,2.))*rougeLip+.087*(lipGrain-.46)*polish;
 float lipRim=exp(-pow(abs(shape-.947)*17.87,2.))*paintedFace;
 diffuseColor.rgb*=1.-vec3(.051,.119,.126)*lipRim;
 roughnessFactor=clamp(roughnessFactor- .186*polish,.125,.68);
 diffuseColor.rgb*=1.-paintLips*(.068+.08*enamelNoise(finePos.xy*vec2(5.,.74)));
 // Tiny spots of exposed bisque below the pigments.
 vec3 scuff=vec3(.83,.634,.461)*(.68+.31*dapple);
 float unpainted=.67*brushMarks.g*(1.-.84*innocence);
 diffuseColor.rgb=mix(diffuseColor.rgb,scuff,unpainted);
 float stress=brushMarks.b*(1.-.972*innocence);
 diffuseColor.rgb*=1.-vec3(.76,.887,.93)*stress;
 float bevel=stress*.72-unpainted*.33;
 normal=normalize(normal+vec3(dFdx(bevel),dFdy(bevel),0.)*.36);
 roughnessFactor+=.16*stress+.16*unpainted;
 float contourNose=length((face-vec2(5.,-20.))/vec2(3.53,2.73));
 float nostrilFold=exp(-pow(9.73*abs(contourNose-.98),2.))*smoothstep(4.5,6.9,face.x)*(1.-smoothstep(-20.,-18.,face.y));
 diffuseColor.rgb*=1.-.06*nostrilFold*paintedFace;
 float nostril=face.y+22.78+.218*(face.x-3.31)-.012*finePos.x;
 float underNose=1.-smoothstep(.463,1.238,length(vec2(face.x-3.31,nostril)/vec2(1.27,.588)));
 float noseWing=exp(-pow(length((face-vec2(6.1,-20.35))/vec2(2.1,1.36)),2.));
 diffuseColor.rgb*=1.-paintedFace*(.373*underNose+.025*noseWing)*vec3(.8,.97,1.);
 vec2 edgeMM=min(fineUV,1.-fineUV)*vec2(14.,34.);
 float dist=min(edgeMM.x,edgeMM.y);
 float width=.012+.296*failure;
 float front=smoothstep(.01,.38,failure+.035-.038*length(finePos.xy-vec2(17.,-3.))/9.);
 float hairCrack=1.-smoothstep(width*.23,width+.44*fwidth(dist),dist);
 diffuseColor.rgb*=1.-.91*hairCrack*front;
 roughnessFactor+=hairCrack*front*.27;
 if(failure>.001&&paintedFace>.001){
   vec2 at=finePos.xy/128.+.5;
   vec2 torn=texture2D(stresses,at).rg;
   float wave=smoothstep(.018,.487,failure-.0052*length(around)+.144*dapple)*paintedFace;
   float pit=exp(-.572*socket*socket);
   float fireMark=pow(torn.r,.7);
   diffuseColor.rgb*=1.-(.944*fireMark+.091*torn.g)*wave;
   float fadePigment=smoothstep(.16,.78,failure);
   float luma=dot(diffuseColor.rgb,vec3(.34,.56,.1));
   diffuseColor.rgb=mix(diffuseColor.rgb,luma*vec3(.92,.965,1.02),fadePigment*.52);
   diffuseColor.rgb*=1.-wave*(.82*pit+.27*exp(-3.*abs(socket-1.31)));
   normal=normalize(normal+wave*vec3(dFdx(fireMark),dFdy(fireMark),0.)*.52);
   roughnessFactor+=wave*(.18*fireMark+.044*dapple-.107);
 } `,glaze.porcelain[2]];
function satin(type,opts){
  const material=new T.MeshPhysicalMaterial({vertexColors:true,...opts});
  material.name='Eleanor / '+type;
  if(!glaze[type])return material;
  const [rough,color,finish]=glaze[type];
  const touched=['brass','velvet','silk','lace','mohair','porcelain'].includes(type);
  material.customProgramCacheKey=()=>type;
  material.onBeforeCompile=shader=>{
    Object.assign(shader.uniforms,uniforms);
    if(touched)shader.uniforms.heldPads=pads;
    if(type==='plates'){
      fractureMap??=stressLines();marksMap??=makeMarks();shader.uniforms.marks={value:marksMap}
      shader.uniforms.stresses={value:fractureMap}
    }
    shader.vertexShader='varying vec3 finePos; varying vec3 eyeWorld; varying vec2 fineUV;\n'+
      shader.vertexShader.replace('#include <begin_vertex>',
        '#include <begin_vertex>\nfinePos=position;fineUV=uv;eyeWorld=(modelMatrix*vec4(position,1.)).xyz;');
    shader.fragmentShader=(type==='plates'?'uniform sampler2D stresses;uniform sampler2D marks;\n':'')+surface+'\n'+shader.fragmentShader
      .replace('#include <roughnessmap_fragment>','#include <roughnessmap_fragment>\n'+rough)
      .replace('#include <normal_fragment_maps>','#include <normal_fragment_maps>\n'+color)
      .replace('#include <opaque_fragment>',finish+(touched?occlusion:'')+'\n#include <opaque_fragment>');
    if(touched){
      shader.vertexShader=shader.vertexShader.replace('#include <project_vertex>',
        '#include <project_vertex>\n eyeWorld=(modelMatrix*vec4(transformed,1.)).xyz;');
      shader.fragmentShader='uniform vec3 chin;uniform vec4 heldPads[8];\n'+shader.fragmentShader;
    }
  };
  return material
}
const hero={
  skin:satin('porcelain',{roughness:.419,clearcoat:.261,clearcoatRoughness:.292,ior:1.39}),
  plates:satin('plates',{roughness:.467,clearcoat:.252,clearcoatRoughness:.313,ior:1.39}),
  lid:satin('lids',{roughness:.447,clearcoat:.196,clearcoatRoughness:.329,ior:1.39}),
  velvet:satin('velvet',{roughness:.84,sheen:.64,sheenColor:0xb93143,sheenRoughness:.68,side:T.DoubleSide}),
  silk:satin('silk',{roughness:.31,side:T.DoubleSide}),
  lace:satin('lace',{roughness:.74,side:T.DoubleSide}),
  brass:satin('brass',{roughness:.34,metalness:.79}),
  shoe:satin('patent',{roughness:.25,clearcoat:.65,clearcoatRoughness:.16}),
  iris:satin('iris',{roughness:.92,ior:1.16,side:T.DoubleSide}),
  sclera:satin('sclera',{roughness:.31,ior:1.36}),
  glass:satin('cornea',{roughness:.08,ior:1.54,transparent:true,depthWrite:false}),
  inner:satin('carving',{roughness:.86,side:T.DoubleSide,ior:1.18}),
  bear:satin('mohair',{roughness:.88,sheen:.21,sheenColor:0xba8854}),
};
const farMat=twinMaterial(()=>marksMap??=makeMarks());
const crowd=Object.fromEntries(Object.keys(hero).map(k=>[k,farMat]));
export const materials=low=>low?crowd:hero;
export function tuneDoll(tree,fire,room,retreat,fracture){
  uniforms.practicals.value.set(tree,fire,room,retreat);uniforms.failure.value=fracture;
}
````

## src/dollSurface.glsl

````glsl

// Object-space coordinates below are millimetres of fired porcelain.
varying vec3 finePos;
varying vec2 fineUV;
varying vec3 eyeWorld;
uniform vec2 darkAdaptation;
uniform float innocence;
uniform vec4 practicals; // tree, hearth, room, retreat
uniform float failure;
float enamelHash(vec2 p) {
  vec3 q=fract(vec3(p.xyx)*vec3(.1031,.1030,.0973));
  q+=dot(q,q.yzx+33.33);
  return fract((q.x+q.y)*q.z);
}
float enamelNoise(vec2 p) {
  vec2 i=floor(p), f=fract(p); f*=f*(3.0-2.0*f);
  return mix(mix(enamelHash(i),enamelHash(i+vec2(1,0)),f.x),
             mix(enamelHash(i+vec2(0,1)),enamelHash(i+vec2(1)),f.x),f.y);
}
float enamelHairline(vec2 p) {
  p*=vec2(1.27,.87);
  p+=vec2(enamelNoise(p*1.26),enamelNoise(p*1.54+11.3))*.32;
  p+=enamelNoise(p*7.)*.066+enamelNoise(p*17.3)*.019;
  vec2 i=floor(p),f=fract(p);
  float a=9.,b=9.;
  for(int y=-1;y<=1;y++)for(int x=-1;x<=1;x++){
    vec2 c=vec2(float(x),float(y));
    vec2 v=c+.11+.78*vec2(enamelHash(i+c),enamelHash(i+c+630.21))-f;
    float h=dot(v,v);
    b=min(b,max(a,h));a=min(a,h);
  }
  float d=sqrt(b)-sqrt(a);
  float hairline=1.0-smoothstep(.001,.004+min(.061,.74*fwidth(d)),d);
  return hairline*(.12+.88*smoothstep(.18,.71,enamelNoise(p*1.61+5.7)));
}
vec3 eyeHighlights(vec3 w,vec3 d){
  vec3 light=vec3(0.);
  vec3 f=normalize(vec3(-1.87,.38,-3.52)-w);
  float glint=length(f-d);
  light+=practicals.y*vec3(3.4,1.34,.32)*(exp(-1450.*glint*glint)+.13*exp(-140.*glint*glint));
  vec3 farWindow=w+d*((3.45-w.x)/max(.001,d.x));
  vec2 pane=(farWindow.zy-vec2(-4.1,.12))/vec2(6.45,3.84);
  vec2 frame=abs(fract(pane*vec2(6.,4.))-.5);
  float seen=smoothstep(-.068,.096,min(pane.x,pane.y))*(1.-smoothstep(.894,1.064,max(pane.x,pane.y)))*step(.001,d.x);
  seen*=1.-.54*smoothstep(.348,.51,max(frame.x,frame.y));
  vec2 middle=(pane-.5)*1.44;
  light+=seen*vec3(.171,.262,.397)*(.5+.5*practicals.z)*max(.0,1.-.978*dot(middle,middle));
  // Reflected canopy, anchored to the actual cone of bulbs in the room.
  for(int i=0;i<13;i++){
    float j=float(i), a=j*2.4;
    vec3 tree=vec3(1.78,.42+.173*j,-1.02)+vec3(cos(a),0.,sin(a))*(1.23-.078*j);
    if(i==0)tree=vec3(1.22,1.23,-.19);
    vec3 v=tree-w;
    float delta=length(normalize(v)-d), fall=max(.0001,.00026/dot(v,v));
    float k=exp(-delta*delta/(.00075+fall));
    light+=practicals.x*vec3(3.4,1.75,.64)*k;
  }
  return light;
}
````

## src/dollTailor.js

````js
import {porcelainHand,handGlaze} from './bisqueHand.js';
import {C,group,mesh,ell,pipe,surface,makeRing,buckle,lathe,spline,mix,sat,sm,sq,sin,cos,abs,exp,sqrt,pow,max,PI,TAU} from './dollForm.js';
import {nap,plushHead,earPatch,darn,details,floss} from './bisqueTeddy.js';
import {garment} from './dollEmbroidery.js';
import {pitch,depth} from './winding.js';
import {bow} from './dollHair.js';
const red=0x811622,wine=0x580e1c,silk=0x981c2e,brass=0xcfa05f,cream=0xf2d9ad,white=0xf6e7d1,skin=0xf5deca;
function lace(r,y,length,count,ratio=1,low=false,fold=0,thumbFold=false){
 const pos=(a,t)=>{
   let d=r+(t*length*.39+sin(a*count)*.58*t)+fold*(cos(18*a)+.5*sin(11*a));
   // The right thumb rolls one scallop back over its own cuff.
   const tuck=thumbFold ? .935*sm(1.34,1.56,a)*sm(2.46,1.98,a) : 0;
   return [d*sin(a),y-t*length*(1-tuck),d*ratio*cos(a)]
 };
 if(low)return surface(count*2,2,(u,t)=>pos(TAU*u,t),white,true);
 const cuff=count===14;
 const out=[makeRing(a=>pos(a,0),.83,cream,count*(cuff?8:3),cuff?8:5)];
 const thread=(f,n=10,s=.45)=>{
   if(cuff)n*=3;else if(count===24)n=Math.ceil(n*1.46);
   return pipe(Array.from({length:n+1},(_,i)=>f(i/n)),s,white,n,cuff?7:4)
 };
 for(let i=0;i<count;i++){
   let a=TAU*i/count,w=TAU/count;
   out.push(thread(t=>pos(a+t*w,.08+.91*sin(PI*t)),12,.54));
   out.push(thread(t=>pos(a+(.5+.26*sin(TAU*t))*w,.43+.29*cos(TAU*t)),10,.42));
   if(cuff){
     // The two threads of the picot meet at a small seed pearl.
     out.push(thread(t=>pos(a+(.1+.8*t)*w,.095+.73*sin(PI*t)),9,.22));
     for(const side of [-1,1])
       out.push(thread(t=>pos(a+(.5+side*.17*sin(PI*t))*w,.36+.47*t),5,.21));
   }
   if(count<30){
     out.push(thread(t=>pos(a+(.17+.66*t)*w,.196+.24*sin(PI*t)),6,.38));
     out.push(ell(...pos(a+.5*w,.91),.91,.89,.91,cream,cuff?13:6,cuff?9:4))
   }
 }
 return out
}
const yoke=[[88,48,36],[94,49,36],[103,47,34],[110,36,30],[114,23,21],[117,17,17]];
// Sew through the actual folds of the yoke, including where it rolls onto
// a puff sleeve. Each of the 22 tucks meets a crest of the couched cord.
function cord(a,y,lift=.24){
 const v=(y-88)/29,[w,d]=spline(yoke,y);
 const f=1+.03*(cos(14*a+v*.8)+.37*sin(27*a-v*1.85)+.35*sin(6*a-1));
 return [(w*f+lift)*sin(a),y,(d*f+lift)*cos(a)]
}
export function trunk(base,spine,A,low){
 const q=low?'c':'h',N=low?13:38;
 mesh(spine,A.skin,q+'body',()=>[
   lathe([[74,31,20],[97,34,24],[111,23,20],[119,16,17],[134,17,17]],skin,N,low?5:15),
   ell(0,9,0,40,30,30,wine,N)
 ]);
 garment(spine,A.velvet,'stays',low,()=>lathe([[-4,41,30],[26,40,29],[44,36,27],[73,44,32],[96,48,31],[106,40,28],[112,19,18]],red,N*2,low?8:35,.019));
 garment(spine,A.lace,'collar',low,()=>[
   lathe(yoke,white,low?N*2:N*3,low?6:26,.03),
   lace(48,89,9,24,.76,low,1.62),
   ...(low?[]:[
      makeRing(a=>[20*sin(a),116.4,19*cos(a)],1.27,cream,74,6),
      makeRing(a=>[23.4*sin(a),114,21.5*cos(a)],1.06,cream,74,6),
      makeRing(a=>cord(a,101+1.45*cos(22*a)),.58,cream,198,5),
      makeRing(a=>cord(a,97-1.68*cos(22*a)),.56,0xe5c88d,198,5),
      makeRing(a=>cord(a,94+1.54*cos(22*a)),.51,cream,198,5),
      ...Array.from({length:22},(_,j)=>{
         const a=j*TAU/22;
         return pipe(Array.from({length:13},(_,i)=>cord(a+.014*sin(i*PI/6),116.32-i*1.16,.15)),
          .38,0xfdecd4,16,5)
      })
   ])
 ]);
 const frill=!low&&mesh(spine,A.lace,'Gathered neck frill',()=>{
   // Bias-cut batiste folds back at the edge. Individual scallops
   // rise above the braid but stay below the chin's sweep.
   const fold=(a,t)=>{
     const wave=cos(22*a+.25*t);
     const r=18.12+.96*sin(PI*t)+1.87*t*t+.97*t*wave;
     return [r*sin(a),115.6+5.3*t+(.85*wave+.26*cos(7*a))*t*t,r*cos(a)]
   };
   return [
     surface(176,8,(u,t)=>fold(TAU*u,t),(x,y,z)=>
       C(0xfff2dd).multiplyScalar(.71+.32*sm(116,120,y))),
     makeRing(a=>fold(a,1),.43,0xfff5dd,176,5)
   ]
 });
 mesh(spine,A.silk,q+'belt',()=>[
   lathe([[31,40,32],[34,40,32],[37,39,31],[44,38,30],[46,39,30]],silk,N*2,low?3:12,.014),
   ...bow(21,low,wine).map(g=>g.translate(0,94,37.5)),
   ...(low?[ell(0,94,41.7,5.07,6.03,1.3,0xb47730,8,5),ell(0,94,42.82,3.41,4.62,.84,0x251713,7,4)]:[]),
   ...bow(34,low,red).map(g=>g.rotateY(PI).translate(0,35,-33))
 ]);
 if(!low)mesh(spine,A.brass,'brooch',()=>[
   ...[56,66,76].map(y=>ell(0,y,33,2.13,2.13,2.13,brass)),
   ell(0,94,41.6,5.61,6.73,1.8,0xab743f,24),
   buckle(0,94,43.36,4.76,5.77,0,brass,.73,36),
   ...Array.from({length:19},(_,j)=>{
     const a=j*TAU/19;
     return ell(5.6*sin(a),94+6.78*cos(a),42.1,.79,.79,.79,0xe3b870,7,4)
   }),
   ...[-1,1].map(i=>pipe([[i*18,94,35],[i*13,88,36],[i*8,86,37],[i*5,91,40]],.44,brass,16,5)),
   pipe([[1.83,96.4,44.79],[-.04,97.1,44.92],[-1.62,95.4,44.91],[-.86,94.38,45.07],[.68,94.52,45.09],
         [-1.9,92.68,44.83],[-.04,91.06,44.8],[1.84,91.91,44.8]],.29,0xf3ca81,25,5),
   ...[-1,1].map(sign=>pipe([[sign*21,44,25],[sign*20,70,29],[sign*15,81,32],[sign*9,89,35]],.54,brass)),
   ...[32,44].map(y=>makeRing(a=>[39.7*sin(a),y,31.7*cos(a)],.58,brass,56))
 ]);
 if(!low)mesh(spine,A.shoe,'Cloisonné monogram',()=>[
   ell(0,94,43.21,4.36,5.26,1.69,0x13202b,26),
   ell(0,84.73,37.39,1.93,2.52,1.87,cream,15)
 ]);
 const key=group(spine,0,72,-41,'Clock key');
 mesh(key,A.brass,q+'key',()=>[
   pipe([[0,0,13],[0,0,-depth]],2.54,0xaa7038,4,low?6:24),
   ell(0,0,8,8.47,8.47,3.6,brass,low?8:20),
   ...[0,1,2].map(j=>makeRing(a=>[-13-6.95*cos(a),4.72*sin(a),-depth],1.68,0xe9b864,low?14:54,low?6:16).rotateZ(pitch*j)),
   ell(0,0,-depth,6.93,6.93,2.6,0xb98141,low?8:32),
   ...(low?[]:[
    ...[2,-1,-18,-20,-23].map(z=>makeRing(a=>[3.32*sin(a),3.32*cos(a),z],.92,brass,36,9)),
    makeRing(a=>[5.24*sin(a),5.24*cos(a),-depth-1.85],.62,0xffd585,48,10),
    ell(0,0,-depth-2.26,3.94,3.94,1.05,0x5b2712,28),
    ell(0,0,-depth-2.89,2.7,2.7,1.12,0xeabc63,22),
    ...Array.from({length:19},(_,i)=>ell(6.31*sin(TAU*i/19),6.31*cos(TAU*i/19),-depth-1.14,.45,.45,.45,0xf5c97b,8))
   ])
 ]);
 const skirt=group(base,0,35,0,'Skirt');
 const skirtPos=(a,t,r,h)=>{
   let fold=cos(18*a+t*.52)+.5*sin(11*a-1.27*t)+.38*cos(28*a-t*1.38);
   let d=mix(39,r,pow(t,.74))+(2+5.3*t)*fold + 3*t*sin(5*a+1);
   return [d*sin(a),-t*h+(t*t)*(2.4*cos(a*8.3)+1.71*sin(a*13)),.91*d*cos(a)]
 };
 garment(skirt,A.velvet,'gown',low,()=>{
   const parts=[];
   for(let [r,h,color] of (low?[[83,117,wine],[77,91,red]]:[[78,117,0x721523],[87,107,red],[78,84,0x9b1025],[65,57,red]])){
     parts.push(surface(low?44:142,low?6:22,(u,v)=>skirtPos(u*TAU,v,r,h),
      (x,y,z,k)=>C(color).multiplyScalar(.83+.16*cos((k%(low?45:143))/(low?44:142)*18*TAU)),true));
     if(!low)parts.push(makeRing(a=>skirtPos(a,.997,r,h),1.63,color,158,6))
   }
   return parts
 });
 garment(skirt,A.lace,'petticoat',low,()=>[
   lace(80,-114,10.4,50,.91,low,5.37),
   ...(!low?[[87,107],[78,84],[65,57]].map(([r,h])=>[
     // Keep the raised welt under the thumb. The gold now runs across the cloth itself.
     makeRing(a=>skirtPos(a,.951,r+1.23,h),.71,0x760f1b,174,4),
     makeRing(a=>skirtPos(a,.922,r+1.14,h),.37,0x861729,174,4),
     makeRing(a=>skirtPos(a,.886+.021*cos(a*36),r+1.06,h),.39,0x861729,236,4)
   ]):[])
 ]);
 if(!low)for(const m of skirt.children){
   const g=m.geometry;
   if(!g.morphAttributes.position){
     const p=g.attributes.position;
     const targets=[0,1].map(floor=>{
       const posed=g.clone(),dst=posed.attributes.position;
       for(let i=0;i<p.count;i++){
         const x=p.getX(i),y=p.getY(i),z=p.getZ(i),t=sat(-y/118);
         const r=sqrt(x*x+z*z),front=sm(-.39,.63,z/r),hold=sm(0,.5,z/r);
         const drape=sin(Math.atan2(x,z)*18+.53)*4.2*t;
         const bottom=-(.59-.41*front)*118*t+drape;
         const y1=mix(bottom-11*sm(.68,1,t)*hold,max(-59,bottom)+4*t*front,floor);
         dst.setXYZ(i,x*(1.03+.065*t),y1,z+(41+floor*16)*t*(.7+.3*front))
       }
       posed.computeVertexNormals();return posed
     });
     g.morphAttributes.position=targets.map(o=>o.attributes.position);
     g.morphAttributes.normal=targets.map(o=>o.attributes.normal);
   }
   m.updateMorphTargets();
 }
 return {key,skirt,frill}
}
// Old shell buttons have a dished face with two drilled holes. A loop of
// silk still hangs from the empty place on Eleanor's left cuff.
function button(k){
 const holes=(x,y)=>exp(-sq((abs(x)-.82)/.38)-sq(y/.42));
 return [
   surface(28,12,(u,v)=>{
     const a=u*TAU,r=2.68*sin(PI*v),x=r*sin(a),y=r*cos(a);
     const z=1.68*cos(PI*v)+sm(0,.4,cos(PI*v))*(.79*exp(-sq((r-2.13)/.39))-.86*holes(x,y));
     return [x,y,z]
   },(x,y,z)=>C(0xf9edd2).lerp(C(0x372118),holes(x,y)).multiplyScalar(.82+.19*sm(.1,1.38,z))),
   ...[-1,1].map(d=>pipe([[-.82,0,1.01],[-.64,d*.15,1.68],[.02,d*.17,1.96],[.73,d*.1,1.64],[.82,0,1.06]],.14,0xb67853,9,5))
 ].map(g=>g.rotateZ(.21+1.14*k).translate(0,-42,17.61).rotateY(k))
}
export function craftArm(spine,A,i,low){
 const q=low?'c':'h',N=low?8:23,side=i===1?'L':'R';
 const shoulder=group(spine,i*46,95,1,'Shoulder '+side),elbow=group(shoulder,0,-63,0,'Elbow '+side);
 const wrist=group(elbow,0,-58,0,'Wrist '+side),hand=group(wrist,0,-16,0,'Hand '+side);
 garment(shoulder,A.velvet,'puff',low,()=>lathe([[-57,11],[-42,14],[-37,19],[-25,24],[-5,23],[10,15],[16,1]],red,N*2,low?7:32,.094));
 garment(elbow,A.velvet,'sleeve',low,()=>[
   ell(0,0,0,13,14,13,low?red:(x,y)=>C(wine).lerp(C(red),sm(-2,10,y)),N),
   lathe([[-48,14],[-44,16],[-37,13],[-28,14],[-15,13],[-7,13],[0,12]],wine,N,low?5:23,.042)
 ]);
 garment(elbow,A.silk,'cuff',low,()=>[
   lathe([[-50,17],[-46,17.6],[-38,16],[-35,16.5]],silk,N,low?3:8),
   makeRing(a=>[17.3*sin(a),-47,17.3*cos(a)],.61,brass,low?12:31),
   ...(!low?[
      makeRing(a=>[16.50*sin(a),-36.36,16.50*cos(a)],.58,brass,39,5),
      makeRing(a=>[16.71*sin(a),-37.99+.65*cos(16*a),16.71*cos(a)],.27,cream,96,4)
   ]:[])
 ]);
 mesh(elbow,A.lace,q+'flounce'+(i<0&&!low?'R':''),()=>lace(16.8,-49,11,14,1,low,0,i<0&&!low)).name=q+'flounce';
 if(!low)mesh(elbow,A.velvet,'hlining',()=>[
   surface(80,12,(u,v)=>{
     const a=TAU*u,d=sin(16*a+.41*v)+.41*cos(11*a-v);
     const r=mix(15.7,5.88,v)+.67*d*sin(PI*v);
     return [r*sin(a),-46.9-v*7.12-.79*d*sin(PI*v),r*cos(a)]
   },(x,y,z)=>C(0x821127).multiplyScalar(.34+.66*sm(5,14,sqrt(x*x+z*z)))),
   makeRing(a=>[6.78*sin(a),-53.21,6.78*cos(a)],.76,0x651325,58,6)
 ]);
 mesh(elbow,A.skin,q+'buttons'+i,()=>{
   let out=[];
   for(let j=-1;j<=1;j++){
     let k=.52*j,x=17.61*sin(k),z=17.61*cos(k);
     if(i<0||j!=0)out.push(low?ell(x,-42,z,2.72,2.72,2.72,white,6):button(k));
     else if(!low){
       for(let d of [-1,1])out.push(ell(d*.9,-42,z-.67,.51,.61,.64,0x2e0f12,8));
       out.push(pipe([[-1,-42,17],[.12,-42.78,18.5],[1.21,-41,18.9],[2.24,-41.79,18.2],[2.14,-43.59,18.01]],.24,cream,15,4))
     }
   }
   return out
 });
 mesh(wrist,low?A.skin:handGlaze(A.skin),q+'fingers'+i,()=>low?[
   lathe([[-23.4,7.2,2.31],[-20.5,10.4,4.74],[-14,11.18,6.32],[-10,10.6,6.58],[-4,8.3,6.4],[1,7.8,6.82],[5,8.3,7.36]],skin,N,6),
   ell(0,.8,0,7.98,8.7,7.63,skin,N),
   ell(0,-23,0,10.81,11.5,4.71,skin,8),ell(-i*9,-13,0,4,8.9,5,skin,7)
 ]:porcelainHand(i));
 // A softly gathered inner sleeve follows the rotating hand. It tucks
 // beneath the lined cuff even when the palm turns across the bear.
 if(!low)mesh(wrist,A.velvet,'wrist facing',()=>[
   surface(84,18,(u,t)=>{
     const a=TAU*u,bend=sin(14*a+.56*t)+.53*cos(7*a),
       r=8.85+1.43*sin(t*PI)+.47*bend*sm(0,.61,t)-6.3*sm(.5,1,t);
     return [r*sin(a),-3.78+11.94*t,r*.93*cos(a)]
   },(x,y)=>C(wine).multiplyScalar(.48+.56*sm(4,-3,y))),
   makeRing(a=>[8.88*sin(a),-3.78,8.25*cos(a)],.59,0xe7c58b,72,6)
 ]);
 return {shoulder,elbow,wrist,hand,side,i}
}
export function craftLeg(base,A,i,low){
 const q=low?'c':'h',N=low?9:26,side=i===1?'L':'R';
 const hip=group(base,22*i,0,0,'Hip '+side),knee=group(hip,0,-82,0,'Knee '+side),ankle=group(knee,0,-82,0,'Ankle '+side);
 const foot=group(ankle,0,-23,12,'Foot '+side);
 mesh(hip,A.lace,q+'legging',()=>lathe([[-84,16],[-60,20],[-36,22],[0,21]],0xe6d4b8,N,low?4:16));
 mesh(knee,A.lace,q+'stocking',()=>[
   ell(0,0,0,16,16,16,white,N),
   lathe([[-86,10],[-78,12],[-64,11],[-37,15],[-24,16],[-13,15],[0,15]],white,N,low?6:21,.023),
   ...(low?[]:[-9,-12,-15,-68,-71].map(y=>makeRing(a=>[(y<-30?11.8:15.5)*sin(a),y,(y<-30?11.8:15.5)*cos(a)],.75,cream,29,4)))
 ]);
 mesh(ankle,A.shoe,q+'maryJane',()=>[
   ell(0,-9.4,-3.3,15,14.4,16.4,0x1c1115,N),
   ell(0,-15.7,17,17.7,10.4,25,0x20171e,N),
   ell(0,-8.4,7,14.9,9.27,18,white,N),
   ell(0,-15.4,27.1,16.9,10.4,16.8,0x180e15,N),
   lathe([[-26.16,15,29.5,12],[-24.96,17.7,31,12],[-21.97,17.8,31.2,12],[-21.1,16,30,12]],0x120b0a,N,4),
   surface(N,3,(u,v)=>[15.87*cos(PI*u),-11+12*sin(PI*u)-1.5*v,4+6.34*v],0x150b0d),
   ...(low?[]:[makeRing(a=>[17.86*sin(a),-22.1,12+31.43*cos(a)],.64,0x553d2d,47)])
 ]);
 if(!low)mesh(ankle,A.brass,q+'shoeLatch'+i,()=>[
   ell(i*15.75,-6.8,7.1,1.98,3.89,3.6,brass,14),buckle(0,-6,26,3.3,1.3,0,brass,.68,18)
 ]);
 return {hip,knee,ankle,foot,side,i}
}
// The two worn patches of stuffing flatten differently beneath the
// little finger and the heel of the opposite hand. The sole, pad and
// plush underneath share one displacement, in the bear's local mm.
function paw(shape){
 const {position:p,color}=shape.attributes;
 for(let i=0;i<p.count;i++){
   const x=p.getX(i),y=p.getY(i),z=p.getZ(i);
   const pressure=x>0?
     4.35*exp(-sq((x-12.06)/6.1)-sq((y-10.81-.4*(x-12))/4.26))+
     2.13*exp(-sq((x-19.12)/5.3)-sq((y-16.48)/5.05)):
     2.07*exp(-sq((x+20.17)/6.44)-sq((y-14.07)/5.41));
   const dent=pressure*sm(5,24,z),shade=1-.35*sm(0,3.65,dent);
   p.setZ(i,z-dent);
   color.setXYZ(i,color.getX(i)*shade,color.getY(i)*shade,color.getZ(i)*shade);
 }
 shape.computeVertexNormals();
 return shape
}
export function teddy(root,A){
 const bear=group(root,0,0,0,'Patches'),p=group(bear);p.scale.setScalar(.001);
 let fur=0xa86836,muzzle=0xdbad71,foot=0x8a4925;
 mesh(p,A.bear,'bear',()=>{
   const G=[
     ell(0,24,0,24,27,18,fur,23),plushHead(fur),
     ell(0,50,19,14,10,7,muzzle,23),ell(0,19,14,16,19,6,muzzle)
   ];
   for(let i of [-1,1])G.push(
     ell(i*21,75,0,11,11.4,5,fur),i<0?ell(i*21,75,3,7.24,7.45,3,muzzle):earPatch(),
     ell(i*24,24,4,8,17.5,9,fur,16,12,.41,0,i*.48),
     paw(ell(i*15,8,11,11,11,16,fur)),paw(ell(i*15,9,24,11,13,5,foot,28)),
     paw(ell(i*15,10,27,8,9,3.34,muzzle,32))
   );
   G.push(nap());
   return G
 });
 mesh(p,A.shoe,'bearEyes',details);
 mesh(p,A.lace,'needlework',()=>[...floss(),...darn(paw)]);
 mesh(p,A.silk,'bearTie',()=>bow(10,false,0x31523f).map(g=>g.translate(0,35,20)));
 return bear
}
````

## src/dollVoice.js

````js
// Source offsets and story time stay paired, including the hold before Nine.
// Sampled from the cut master every 25 ms. Only the motion envelope is in JS.
const response = '00000000000000000000000000000000000000000003133c81badfeddec5b8b198611f0e1a2a498ead905c45433627306babcbcfc2af9c835b2e1e1f19080100000000000000000000000000000e3a94e1f1dab9a5a3acc2d7dbc9ae9ea5ac96653c393d3f6bc5efe4caaf99959b9a9290919aaabfced9e5f2f5e9d9c7af906d4824090000000000000000000000000000000000000000071e5087b2d5e7e1caad98897a76859cafb6b0a8aeb8a262190000000a296db1e0f9fffcf7efe6cbaeb1cddbbd78240200000a2457787f7f81888b8a888684817f7c7b7e807b746e66513012030000000000000000000000000000000000000000000000000000000000000000000000000000000000000000040b1821262b31332c2328497fb5d3dee3ddc9af98866f57443528160d1936351c0b0508141e1f1e1b160e060200000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000a26608ba3b4b6ab9b806a697574592f111c56a0c08d3811245d9bbdc8d0cdc5c6c3b598765b47321a06144297af9f998e8c929894878080807c736e6e6b635f574c3e2f2315060000000000000000000000000000000000000000000000000000000000000000000000000000000000000000020e306eaed8ebeee7d4b79a806950331a0d0601000000000000000000000000000000000000000000000000000000000c3483beb2856c6968635a4b3f36312f30302c271e1615161b0b0000000000000000000000000000000000000000000000000000000000000000000000041e50919597a9b2b6b8ae937e75726e625a4c34251b110500000000000000000000000000000000000000000000000000000000030f2c5784abbfcbc4c7cdcdcac3c0b8b3b0b0b4b4a88e756357452b140500000000000000000000000000000000000000000000000207142a569ccbd8ddd8cabbb3afa9a5a09483755d3c271c1109020001050d1412080100000000000000000000000000000000000000000000030e2a507b9cafc4d0d1c3b8bebba47f5021060000000000091f4551423b36323438362309000000000000000000000000000000000000020d2851758ea5b2a7929ec0d2d0b4794d4c5c686b65594d40301a080100000000000000000000000000000000000000000000000000000001030502000000000b3079b0a98f847d7974675544372b1c11090200000000000000113a7a762b0500000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000020f2d5a7e92999a9da6b2bdc1beb7aa92795f4b3b312a22190c0300000000010201000000000000000000000000000000000000000000000000000000'.match(/../g).map(n => parseInt(n,16)/255)
export const lines=[
 // story time, source offset, duration, gain, reflected send
 [83.146,0,5.95,1.14,.078],
 [135.185,6.65,1.78,1.57,.16],
 [139.182,9.15,2.14,1.58,.125],
 [143.726,11.98,11.15,1.55,.133],
 [155.72,23.86,1.36,1.65,.064]
]
export const counts=[143.91,145.15,146.53,147.95,149.27,150.71,152.09,153.69,155.9]
export const found=216.778
export const unison=218.016
export function jawMotion(t){
 for(const [at,offset,span] of lines){
   if(t<at-.03)break
   if(t>=at+span)continue
   const frame=(offset+t-at+.028)*40
   const a=Math.floor(frame), f=frame-a
   const y=(response[a]||0)*(1-f)+(response[a+1]||0)*f
   // The stiff lower lip hinges only a little before each breath.
   return Math.min(.71,.68*Math.pow(y, .79))
 }
 return 0
}
export function groupJaw(t,i){
 const pulse=(a,b,c,d)=>Math.max(0,Math.min(1,(t-a)/(b-a),(d-t)/(d-c)))
 const at=found+.032*(i%9)
 return .36*pulse(at-.04,at+.04,at+.157,at+.244)+.58*pulse(at+.222,at+.355,at+.499,at+.636)+.41*pulse(unison-.06,unison+.056,unison+.41,unison+.795)
}
````

## src/enamelMarks.js

````js
import * as T from 'three'
import {rand,sin,cos,PI} from './dollForm.js'

// One atlas for all the china plates. Keep brush marks in millimetres of
// the intact face, including when the jaw moves and the shell comes apart.
// Red carries umber ink, green the abraded patches, blue the old repairs.
export function makeMarks(){
 if(typeof document==='undefined')return new T.Texture()
 const canvas=document.createElement('canvas'),size=2048,R=rand(76451)
 canvas.width=canvas.height=size
 const c=canvas.getContext('2d',{alpha:false})
 c.fillStyle='#000';c.fillRect(0,0,size,size)
 c.scale(size/128,-size/128);c.translate(64,-64)
 c.lineJoin='round';c.lineCap='round'
 c.globalCompositeOperation='lighter'
 function stroke(color,density,radius,count,curve){
   c.strokeStyle=color
   let [a,b]=curve(0)
   const phase=R()*6
   for(let k=1;k<=count;k++){
     const t=k/count,[x,y]=curve(t),p=(k-.5)/count
     const taper=Math.pow(sin(PI*p),.45)*(.94+.05*cos(22*p+phase))
     c.lineWidth=radius*(.17+.83*taper)
     c.globalAlpha=Math.min(1,density*(.31+.69*taper)*(.76+.24*R()))
     c.beginPath();c.moveTo(a,b);c.lineTo(x,y);c.stroke();a=x;b=y
   }
 }
 const ink='#ff0000',chip='#00ff00',old='#0000ff'
 for(const side of [-1,1]){
   // Fan out small pressure strokes from the drawn eyebrow.
   const arch=t=>8.29+3.6*sin(.041+t*2.91)-t*1.05+side*.22
   for(let i=0;i<78;i++){
     let root=(i+R()*.67)/79,span=(.059+R()*.18)*(1.1-.48*root)
     let height=(R()-.48)*(2.57-1.48*root),rise=1.09*(1-root)+.34*R()-.35
     stroke(ink,.31+.54*R(),.064+.112*R(),13,t=>{
       const v=root+span*t-.064
       return [side*(8.72+25.9*v),arch(v)+height+rise*(t-.46)+.24*sin(t*PI)]
     })
   }
   // Fine strokes painted along the underside of the rotating eye.
   for(let i=0;i<24;i++){
     const q=-.83+(i+R()*.58)*.074,h=Math.pow(1-q*q,.735)
     const x=20.25+11.92*q,y=-5.84+.62*q-(6.44+.38*q)*h
     const reach=.86+R()*.8+(q+.4)*.68
     stroke(ink,.24+.37*R(),.089+R()*.077,7,t=>[side*(x+t*reach*(q*.78+.17+t*.3)),y-.24-t*reach*(1.13-.47*q*q)])
   }
   for(let k=0;k<3;k++){
     const off=k*.22
     stroke(ink,.49-k*.072,.26-k*.027,78,t=>{
       const q=1.92*t-.96
       return [side*(20.25+11.92*q),-5.84+.62*q-(6.56+.38*q+off)*Math.pow(1-q*q,.735)]
     })
   }
   for(let i=0;i<270;i++){
     const a=R()*PI*2,r=Math.pow(R(),.68),x=side*(26+r*13*cos(a)),y=-18.3+r*6.23*sin(a)
     c.fillStyle=ink;c.globalAlpha=.045+.25*R()**2
     c.beginPath();c.ellipse(x,y,.042+.12*R()**4,.048+.093*R(),a,0,2*PI);c.fill()
   }
 }
 // Distinct thread-thin faults, with small forks and a short worn lip.
 const fault=(x,y,angle,length,weight,depth)=>{
   const n=Math.ceil(length/.53)
   let h=angle
   for(let i=0;i<n;i++){
     const f=1-i/n
     h+=.27*(angle-h)+(R()-.5)*1.08
     const d=.31+.41*R(),X=x+d*cos(h),Y=y+d*sin(h)
     c.strokeStyle=old
     for(const [w,a] of [[.57,.054],[.17,.16],[.072,.74]]){
       c.globalAlpha=a*weight*(.28+.72*f)
       c.lineWidth=w*(.68+.32*f)
       c.beginPath();c.moveTo(x,y);c.lineTo(X,Y);c.stroke()
     }
     if(depth>0&&i>4&&R()<.084)fault(X,Y,h+(R()>.5?.77:-.91),length*f*.376,weight*.69,depth-1)
     x=X;y=Y
   }
 }
 fault(-22.7,-9.3,-1.28,23.92,.93,2)
 fault(33.03,-4.1,.48,15.18,.67,2)
 fault(12.2,33.2,-1.76,26.53,.88,2)
 fault(12.7,-29.8,-.78,10.2,.91,1)
 fault(-7,-36,-1.73,13,.91,2)
 // Broken patches where a raised detail has rubbed against fabric.
 for(let i=0;i<187;i++){
   const site=[[8,-35,3,2],[-7.2,-32,5,2.7],[24,-19,8,4],[-33,-12,5,4],[6,-21,3,3],[20,12,9,1.6]][i%6]
   const [x,y,w,h]=site,px=x+(R()-.5)*w*2,py=y+(R()-.5)*h*2
   const size=.043+.214*R()**5
   for(let j=0;j<4;j++){
     c.fillStyle=chip;c.globalAlpha=R()*.56
     c.beginPath();c.ellipse(px+(R()-.5)*size*2,py+(R()-.5)*size,size*R(),size*.55*R(),R(),0,PI*2);c.fill()
   }
 }
 const texture=new T.CanvasTexture(canvas)
 texture.anisotropy=4
 return texture
}
````

## src/falling.js

````js
import * as T from 'three'
import {v,smooth as S,clamp,mix,fade} from './atelier.js'

const first=241.095,release=242.476,hit=243.26,flight=hit-release
const grip=v(-.077,4.718,2.175),right=v(-.083,.191,-.055)
const headHeight=.188,centre=.073
const rotation=(x,y,z,order='YXZ')=>new T.Quaternion().setFromEuler(new T.Euler(x,y,z,order))

// The right palm stays on the front edge of the 4.75 m beam. The loose
// shoulder drops first, then the shoes pass under it and swing back.
function suspended(t){
 const d=Math.max(0,t-first),load=S(0,.19,d)
 const swing=(1-Math.cos(7.05*d))*Math.exp(-.93*d)
 const slip=S(242.25,release,t)
 const roll=-.52*swing-.24*load-.19*slip
 const pitch=.858-.33*swing-.1*load+.086*slip
 const q=rotation(pitch,-.16*swing,roll,'ZYX')
 const p=grip.clone().sub(right.clone().applyQuaternion(q))
 return {q,p,roll,swing}
}
const start=suspended(release)
const launch=start.p.clone().add(v(0,centre,0).applyQuaternion(start.q))
const endRotation=rotation(1.45,-.036,-.21)
// At impact a single eye sweeps across the centre of the lens. Keep
// this offset in world space so the camera's recoil cannot steer her.
const endOffset=v(.033,.093,-.02).sub(v(0,headHeight-centre,0).applyQuaternion(endRotation))

export function falling(root,s,F){
 const {time:t,camera}=F
 const turn=S(239.29,239.69,t),u=clamp((t-release)/flight)
 const {p,q,roll,swing}=t<release?suspended(t):start
 root.quaternion.copy(q)
 root.position.copy(p)
 if(t>=release){
   // Parabola through the centre of mass, not the chin. The head is
   // offset from that same moving body on both sides of the release.
   const target=camera.position.clone().add(endOffset)
   root.quaternion.slerp(endRotation,S(0,.81,u))
   root.rotateZ(-.34*Math.sin(u*Math.PI*1.18)* (1-S(.53,.93,u)))
   root.rotateY(.246*Math.sin(u*Math.PI)* (1-S(.55,.88,u)))
   root.position.lerpVectors(launch,target,u)
   root.position.y+=4.905*flight*flight*u*(1-u)
   root.position.sub(v(0,centre,0).applyQuaternion(root.quaternion))
 }
 const toEye=camera.position.clone().sub(root.position)
   .applyQuaternion(root.quaternion.clone().invert()).sub(v(0,headHeight,0)).normalize()
 const neck=fade(t,241.84,242.12,242.66,242.91)
 const snap=fade(t,243.035,243.133,243.196,243.256)
 const air=S(.09,.69,u)
 Object.assign(s,{
   headYaw:mix(1.31,Math.atan2(toEye.x,toEye.z),turn),
   headPitch:mix(.25,-Math.asin(toEye.y),turn)+.155*snap,
   roll:mix(-.19,-.31*roll+.091*neck,turn)*(1-air)-.084*snap,
   gazeX:.018+.16*fade(t,239.28,239.39,239.41,239.61),
   gazeY:.015-.164*snap,
   jaw:0,hair:-.15+.48*swing*(1-air)+.86*air
 })
}

// Each wrist target uses the actual shoulder, elbow and wrist pivots in
// millimetres. Local -Y follows the forearm, +Z faces the back of the hand.
function orient(along,out){
 const y=along.clone().normalize().negate()
 const x=v().crossVectors(y,out).normalize()
 return new T.Quaternion().setFromRotationMatrix(new T.Matrix4().makeBasis(x,y,v().crossVectors(x,y)))
}
const hooked=rotation(.858,0,0).multiply(orient(v(0,.85,-.54),v(0,1,1)))
function reach(j,side,goal,pole,hand,i){
 const a=j['shoulder'+side],b=j['elbow'+side],w=j['wrist'+side]
 const l=-b.position.y,r=-w.position.y
 const axis=goal.sub(a.position),length=axis.length(),stop=l+r-3
 const d=length<stop?length:stop+2.9*(1-Math.exp((stop-length)/2.9))
 axis.normalize()
 const k=(l*l-r*r+d*d)/(2*d)
 const bend=pole.addScaledVector(axis,-pole.dot(axis)).setLength(Math.sqrt(Math.max(0,l*l-k*k))).addScaledVector(axis,k)
 // Keep both sleeve seams normal to the bend plane. A fixed forward
 // axis would spin the cuff when the forearm points straight at us.
 const front=v().crossVectors(bend,axis).multiplyScalar(i)
 a.quaternion.copy(orient(bend,front))
 const fore=orient(axis.multiplyScalar(d).sub(bend),front)
 b.quaternion.copy(a.quaternion).invert().multiply(fore)
 w.quaternion.copy(fore).invert().multiply(hand)
}

// The fingertips and their painted nails are parts of a single ceramic
// mesh. Bend only a private copy, preserving the cached mould for replay.
const hands=new WeakMap()
function fingers(mesh,i,spread,curl){
 if(!hands.has(mesh)){
   const rest=mesh.geometry,grasp=rest.clone()
   grasp.attributes.position.setUsage(T.DynamicDrawUsage)
   grasp.attributes.normal.setUsage(T.DynamicDrawUsage)
   grasp.computeBoundingSphere()
   grasp.boundingSphere.radius+=15
   hands.set(mesh,{rest,grasp})
 }
 const pose=hands.get(mesh),{rest,grasp}=pose
 mesh.geometry=grasp
 if(pose.spread===spread&&pose.curl===curl)return
 pose.spread=spread;pose.curl=curl
 const a=rest.attributes.position.array,b=rest.attributes.normal.array
 const p=grasp.attributes.position,n=grasp.attributes.normal
 // Bending follows the longitudinal section of the casting, including
 // the nail inlays. Spread changes in the webs, staying constant across
 // each pad. Keep the thenar mound, thumb and heel on the wrist.
 for(let k=0;k<a.length;k+=3){
   const x=a[k],d=-a[k+1]-24,z=a[k+2]-1,u=i*x
   if(d<=0)continue
   const finger=S(-6.3,-4.6,u)+S(-.85,.85,u)+S(4.55,6.3,u)
   const side=finger-1.5,axis=i*side*5.35
   const angle=.33*spread*i*side*S(0,5,d)
   // Roll the first eight millimetres into a continuous arc, then
   // carry the end of the finger and its nail together on the tangent.
   const length=Math.min(8,d),tail=d-length
   const curvature=curl*(.58+.055*finger)/8,flex=curvature*length
   const c=Math.cos(angle),s=Math.sin(angle),h=Math.cos(flex),g=Math.sin(flex)
   const along=(curvature>1e-6?g/curvature:length)+tail*h+z*g
   const depth=-(curvature>1e-6?(1-h)/curvature:0)-tail*g+z*h
   const ny=h*b[k+1]-g*b[k+2]
   p.setXYZ(k/3,axis+c*(x-axis)+s*along,-24+s*(x-axis)-c*along,1+depth)
   n.setXYZ(k/3,c*b[k]-s*ny,s*b[k]+c*ny,g*b[k+1]+h*b[k+2])
 }
 p.needsUpdate=n.needsUpdate=true
}

export function afterFallPose(hero,s,F){
 const {joints:j}=hero,t=F.time
 const active=t>=221&&t<243.28
 const air=S(release+.046,release+.49,t)
 for(const anchor of j.curls){
   const side=Math.sign(anchor.position.x)
   const lift=active?air*(.32+.128*Math.sin((t-release)*11.38+side)):0
   anchor.rotation.set(lift*.71,0,side*lift)
 }
 for(const i of [1,-1]){
   const side=i===1?'L':'R'
   const mesh=j['wrist'+side].children.find(o=>o.isMesh)
   if(!active){
     const hand=hands.get(mesh)
     if(hand)mesh.geometry=hand.rest
     continue
   }
   const u=clamp((t-release)/flight)
   const drop=i===1?S(first,first+.35,t):S(release,release+.233,t)
   const strike=i===1?S(.29,.77,u):S(.49,.86,u)
   const close=S(i===1?.814:.904,.975,u)
   const swept=Math.sin(Math.PI*drop)
   const goal=v(i*83,191,-55).lerp(v(i*112,34,32),drop)
   goal.x+=i*58*swept
   goal.z+=42*swept
   goal.lerp(v(i*(94-13*close),142+19*i,94+7*close),strike)
   const pole=v(i,.07,-.47).lerp(v(i*.87,-.56,-.13),strike)
   // Interpolate from the orientation at release. Choosing the shortest
   // arc from a moving wrist every frame can switch arcs mid-swing.
   const pivot=i===1?rotation(.858,0,0):t<release?hero.root.quaternion:start.q
   const hand=pivot.clone().invert().multiply(hooked)
   hand.slerp(orient(v(i*.41,-.83,.35),v(i,.02,.65)),drop)
   hand.slerp(orient(v(-i*(.3+.16*close),.75+.23*i,.69),v(i*(1.3-.75*i),.21,-.8)),strike)
   reach(j,side,goal,pole,hand,i)
   fingers(mesh,i,.09+.3*strike,.49*(1-drop)+.08*drop+.86*close)
   j['hip'+side].rotation.x+=.09*drop+(.083+.048*i)*strike
   j['hip'+side].rotation.z+=i*(.061*drop+.066*strike)
   j['knee'+side].rotation.x+=.13*drop+(.32+.22*i)*strike
   j['ankle'+side].rotation.x-=.145*drop
 }
 if(active){
   j.skirt.rotation.x=.203*air-.07*(1-air)*s.hair
   j.skirt.rotation.z=.076*air
 }
}
````

## src/film.glsl

````glsl
precision highp float;
in vec2 st;
out vec4 frag;
uniform sampler2D beauty,depthMap,halo,shadeMap,aureole;
uniform float printGrade,jump,spread,reflex;
uniform vec3 coneOrigin,coneAxis;
uniform vec2 px,plane,travel,tanFov,fireScreen;
uniform float lens,focus,aperture,black,exposure,torch,fire,clock,ao,scale,fadeEye,edge;
float getDepth(vec2 uv){
 float z=texture(depthMap,uv).x;
 return plane.x*plane.y/(plane.y-z*(plane.y-plane.x));
}
float filmLuma(vec3 a){return dot(a,vec3(.25,.61,.14));}
vec3 tonemap(vec3 x){
 const mat3 inputMat=mat3(.59719,.076,.0284,.35458,.90834,.13383,.04823,.01566,.83777);
 const mat3 outputMat=mat3(1.60475,-.10208,-.00327,-.53108,1.10813,-.07276,-.07367,-.00605,1.07602);
 x=inputMat*(x*exposure*1.66667);
 vec3 fit=(x*(x+.0245786)-.000090537)/(x*(.983729*x+.432951)+.238081);
 return clamp(outputMat*fit,0.,1.);
}
// Resolve diagonal covers on the two presets with no multisample buffer.
// Work in perceptual luminance, but never average a filament with a dark needle.
float level(vec3 c){float k=filmLuma(c);return sqrt(k/(1.+k));}
vec3 fineEdge(vec2 uv,vec3 rgb){
 float nw=level(texture(beauty,uv+vec2(-px.x,px.y)).rgb);
 float ne=level(texture(beauty,uv+px).rgb);
 float se=level(texture(beauty,uv+vec2(px.x,-px.y)).rgb);
 float sw=level(texture(beauty,uv-px).rgb);
 float lo=min(min(nw,ne),min(sw,se)),hi=max(max(nw,ne),max(sw,se));
 vec2 along=vec2(nw+ne-sw-se,nw+sw-ne-se);
 float slope=max(abs(along.x),abs(along.y)),here=level(rgb);
 if(hi-lo<.046||slope<.053||here>hi+.04||here<lo-.04)return rgb;
 vec2 stepUV=along*(px*.624)/(slope+.034);
 vec3 adj=(texture(beauty,uv+stepUV).rgb+texture(beauty,uv-stepUV).rgb)*.5;
 float ratio=abs(level(adj)-here);
 return mix(rgb,adj,.736*smoothstep(.04,.165,slope)*(1.-smoothstep(.192,.422,ratio)));
}
float contact(vec2 uv,float z){
 // Reconstruct the half-resolution contact term on its own surface. Keep
 // nearby skin soft without drawing a dark silhouette around the arm.
 float weight=.13,h=0.,center=z/(1.+z);
 for(int y=-1;y<=1;y++)for(int x=-1;x<=1;x++){
   vec2 texel=vec2(x,y);
   vec2 s=texture(shadeMap,uv+px*texel*2.28).rg;
   float delta=abs(center-s.g);
   float w=(1.-smoothstep(.0031,.014,delta))/(1.+.48*dot(texel,texel));
   weight+=w;h+=s.r*w;
 }
 return 1.-ao*h/weight;
}
void main(){
 vec2 uv=st;
 float z=getDepth(st);
 // Heat shimmer occurs only just beyond the flame.
 vec2 q=(st-fireScreen)*tanFov;
 float radius=length(q*vec2(1.,.75));
 float shimmer=fire*(1.-smoothstep(.016,.078,radius))*smoothstep(1.1,3.,z);
 uv.x+=shimmer*.00076*sin(q.y*175.-clock*5.+sin(clock*4.+q.x*83.));
 vec3 ref=texture(beauty,uv).rgb,c=ref;
 float coc=clamp(abs(1.-focus/z)*aperture,0.,6.6);
 float r=max(lens,coc)*scale;
 if(r>.52||length(travel)>.0008){
  vec2 b=vec2(1.,0.);float ww=1.;
  int n=lens>2.5?32:16;
  for(int i=0;i<n;i++){
   float f=(float(i)+.5)/float(n);
   vec2 x=uv+px*r*sqrt(f)*b+travel*(f-.5);
   vec3 col=texture(beauty,x).rgb;
   float w=1.+min(2.,filmLuma(col)*.27);
   w*=mix(1.,smoothstep(.78,.94,getDepth(x)/z),step(lens,1.));
   c+=col*w; ww+=w;
   b=mat2(-.7374,-.6755,.6755,-.7374)*b;
  }
  c/=ww;
 }else if(edge>.5)c=fineEdge(uv,c);
 if(ao>.01&&z<14.&&r<4.)c*=mix(contact(uv,z),1.,smoothstep(1.8,4.,r));
 vec3 heat=texture(aureole,uv).rgb;
 // The wide component only takes energy from highlights above scene white.
 c+=texture(halo,uv).rgb*.088+min(heat,vec3(1.75))*vec3(.064,.045,.034);
 vec2 a=(2.*uv-1.)*tanFov;
 // Integrate scattering from the lens of the carried lamp to the
 // visible surface along this pixel's ray. Close fingers cannot glow.
 if(torch>.001&&z>max(0.,-coneOrigin.z)){
   float beam=0.;
   float nearD=max(0.,-coneOrigin.z),h=(min(z,8.)-nearD)/16.;
   for(int i=0;i<16;i++){
    float d=nearD+(float(i)+.5)*h;
    vec3 p=vec3(a,-1.)*d-coneOrigin;
    float along=max(.0001,dot(p,coneAxis));
    float r2=max(0.,dot(p,p)-along*along);
    float radius=.017+spread*along;
    float rho=r2/(radius*radius);
    float w=exp(-d*.26)/(1.+along*.56);
    beam+=w*(.8*(1.-smoothstep(.026,.86,rho))+.2*(1.-smoothstep(.17,1.96,rho)))*h;
   }
   c+=vec3(.93,.922,.866)*beam*.0167*torch;
 }
 c*=1.-.185*smoothstep(.145,.51,dot(st-.5,st-.5));
 float lid=abs(uv.y-.5)*2.+pow(abs(uv.x-.5),2.)*.61;
 float open=1.-smoothstep(fadeEye-.22,fadeEye+.21,lid);
 if(reflex>0.){
   float arch=(uv.x-.497)*(uv.x-.497);
   float top=1.22-.912*reflex-.486*arch;
   float bottom=-.19+.419*reflex+.236*arch;
   open*=smoothstep(bottom-.111,bottom+.103,uv.y)*(1.-smoothstep(top-.128,top+.131,uv.y));
 }
 // Retain a cool toe on the reflected side of the key without colouring the flames.
 float lower=1.-smoothstep(.015,.255,filmLuma(c));
 c*=mix(vec3(1.),vec3(.857,.937,1.013),lower*.87);
 // A cool silver shadow in the dark rooms while the practicals stay warm.
 float luminance=filmLuma(c);
 vec3 silver=vec3(.88,.976,1.08);
 vec3 chroma=c-luminance;
 c=mix(c,(luminance+chroma*.873)*silver,printGrade*.64*(.48+.52*lower));
 vec2 lensXY=(uv-vec2(.499,.493))*vec2(1.,.664);
 float field=smoothstep(.16,.538,length(lensXY));
 c*=1.-jump*.504*field;
 c=mix(c,(luminance+chroma*.83)*vec3(.94,.98,1.016)*(1.-.48*field),jump*.48);
 vec3 rgb=tonemap(max(c,vec3(0.)));
 // Compress excess chroma in very bright areas and retain detail in white glaze.
 float density=filmLuma(rgb);
 rgb=mix(rgb,vec3(density),.14*smoothstep(.36,.94,density));
 rgb=rgb*(1.+.139*(1.-density)*(density-.157));
 // Fine, low-contrast grain prevents banding on the dimmest gradients
 // without adding a moving mask over the image or lifting full black.
 rgb*=open*(1.-black);
 rgb=mix(12.92*rgb,1.055*pow(max(rgb,vec3(0.)),vec3(1./2.4))-.055,step(vec3(.0031308),rgb));
 float dither=fract(52.982*(fract(dot(gl_FragCoord.xy,vec2(.06711056,.00583715)))))-.5;
 rgb+=dither*(.88/255.)*smoothstep(.0,.015,filmLuma(rgb));
 frag=vec4(rgb,1.);
}
````

## src/footing.js

````js
import {v,clamp,mix,smooth as S,fade,TAU} from './atelier.js'

// Heel strikes are shared by the walking pose and the room recording. A
// half stride ends over the loaded foot, the next one starts on that foot.
export const walks=[
 [48.96,49.68,50.32,50.86,51.74,52.27,52.99],
 [92.73,93.34,93.94,94.6,95.29],
 [128.12,128.83,129.48,130.17,131.05],
 [177.19,177.71,178.14,178.58,179.08,179.67,180.22,180.76,181.29,181.86,182.43],
 [193.94,194.54,195.06,195.64,196.09],
 [198.79,199.57],
 [204.32,204.98,205.58,206.28,206.88,207.47,208.09,208.76,209.39,210.04,210.53,211.08,211.56,212.29,212.93,213.45,214.04,214.66,215.24],
 [270.38,270.85,271.34,271.82,272.26],
 [273.42,273.95,274.51,275.13,275.62]
]
const {cos,sin,PI,min,max,abs}=Math
// The hands clear the music box before lowering the parcel. The viewer
// follows this lateral shift with the eyes, keeping both feet on the path.
export function parcelPosition(t,point){
 const u=S(272.68,275.75,t)
 point.set(1.39*(1-S(272.68,275.056,t)),.012+.45*u+.478*sin(PI*u),.55+1.433*u)
 return u
}
function rate(x,y,z,dt,ds){
 const a=(y-x)/dt,b=(z-y)/ds
 return a*b>0?2*a*b/(a+b):0
}
// Interpolate eye positions with continuous velocities. The tangents
// vanish at a reversal and where the actor has reached a fixed mark.
export function passThrough(track,i,t,c){
 const a=track[i],b=track[i+1],dt=b.t-a.t,u=clamp((t-a.t)/dt)
 if(!((t>=47&&t<56)||(t>125.4&&t<135)||(t>168.7&&t<184.1)||(t>=191.98&&t<216.65)||(t>270&&t<272.69)))return
 const l=track[i-1],r=track[i+2]
 for(const axis of ['x','z','y']){
   const x=a.pos[axis],y=b.pos[axis]
   const m=rate(l.pos[axis],x,y,a.t-l.t,dt)
   const n=rate(x,y,r.pos[axis],dt,r.t-b.t)
   c.position[axis]+=u*(1-u)*dt*((1-u)*m-u*n)
 }
}
export function bearing(t){
 for(let n=0;n<walks.length;n++){
  const walk=walks[n],end=walk.length-1
  if(t<walk[0]-.31||t>walk[end]+.34)continue
  let i=0
  while(i<end-1&&t>=walk[i+1])i++
  const phase=i+(t-walk[i])/(walk[i+1]-walk[i])
  const force=fade(t,walk[0]-.31,walk[0]+.18,walk[end]-.09,walk[end]+.34)
  const down=cos(TAU*(phase-.064))
  const weight=sin(PI*(phase+.18))
  const strength=[1,.48,.51,1.04,.93,.71,.91,.81,.5][n]*force
  return {n,phase,force,shift:.022*strength*weight,lift:strength*(.003-.012*down-.0034*cos(TAU*2*(phase-.026))),
    roll:.009*strength*sin(PI*(phase-.135)),nod:.0027*strength*sin(TAU*(phase-.149))}
 }
 return null
}
export function breathe(F,t,heading){
 const c=F.camera,walk=F.foot=bearing(t)
 if(F.reduce||t>=291.9||(t>239.4&&t<245))return [0,0]
 const k=t>=245?t-245:t
 const full=fade(k,0,2,47,49)
 const scare=fade(t,145,152,165.52,166.94)+fade(t,168.78,169.67,182.25,184.55)+fade(t,192.62,193.7,216.22,217.56)+fade(t,224,225.3,235.6,238.89)
 const air=sin(k*1.672-.59+.17*sin(k*.66))*(.0042*full+.0015)+scare*(sin(t*3.51)*.0038+.0025*sin(t*2.822))
 const still=1-S(290.45,291.84,t)
 c.position.y+=((walk?.lift??0)+air)*still
 const right=(walk?.shift??0)+(.0011+.002*full)*sin(k*.824)*still
 c.position.x+=cos(heading)*right;c.position.z-=sin(heading)*right
 c.position.z+=air*.74
 const startle=fade(t,168.039,168.28,168.46,169.48)
 const recoil=fade(t,189.74,189.935,190.18,190.74)
 const flinch=fade(t,218.29,218.477,218.58,219.36)
 c.position.z+=.043*startle+.043*recoil-.018*flinch
 c.position.x+=-.045*startle+.022*flinch
 c.position.y+=.03*startle+.009*recoil
 return [(walk?.nod??0)-.27*air+.032*startle+.017*recoil+.022*flinch,
  (walk?.roll??0)+.0014*sin(k*.92)*still+.043*startle-.021*recoil+.046*flinch]
}
````

## src/fracture.js

````js
import {lastPose} from "./lastPose.js"
import * as T from 'three'
import {splitRims,lining} from './ruptureRelief.js'
import {brokenSmile,socket} from './ruptureChina.js'
import {V,C,group,rand,sm,PI,TAU,sin,cos} from './dollForm.js'

// Hairline glaze fractures are laid out in the material coordinates of the
// unbroken mould. Each rigid shard subsequently carries its piece of the map.
export function stressLines(){
 const board=document.createElement('canvas'),R=rand(19473)
 board.width=board.height=1536
 const c=board.getContext('2d',{alpha:false})
 c.scale(12,-12);c.translate(64,-64)
 c.fillStyle='black';c.fillRect(-64,-64,128,128)
 c.globalCompositeOperation='lighten'
 function fissure(x,y,dx,dy,width,order){
   const count=Math.ceil(Math.hypot(dx,dy)/1.31)
   let angle=Math.atan2(dy,dx),a=angle,step=Math.hypot(dx,dy)/count
   for(let i=0;i<count;i++){
     const t=i/count,k=width*(1-.8*t),d=step*(.56+.8*R())
     a+=(angle-a)*.46+1.05*(R()-.5)
     const u=x+cos(a)*d,v=y+sin(a)*d
     if(order&&i>0&&i<count-1&&R()<.23){
       const b=a+(R()<.5?-1:1)*(.57+R()*.8),m=(count-i)*step*(.14+.46*R())
       fissure(x,y,m*cos(b),m*sin(b),k*.49,order-1)
     }
     c.lineCap='round'
     c.beginPath();c.moveTo(x,y);c.lineTo(u,v)
     for(let [w,col] of [[k*2.42+.21,'#162000'],[k*1.54+.106,'#502800'],[k*.85+.019,'#ff5000']]){
       c.strokeStyle=col;c.lineWidth=w;c.stroke()
     }
     if(R()<.17){
       c.beginPath();c.moveTo(x,y);c.lineTo(u,v)
       c.lineTo(x+(u-x)*.52+k*(R()-.5)*4,y+(v-y)*.4+k*2);c.fillStyle='#fa8a00';c.fill()
     }
     x=u;y=v
   }
 }
 for(let s of [-1,1]){
   for(let j=0;j<17;j++){
     let a=TAU*(j+R()*.77)/17,h=(j%3?6.4:19.4)+11*R()
     fissure(s*(21+11*cos(a)),-4+7*sin(a),s*h*cos(a),h*sin(a),.16+.45*R(),2)
   }
   fissure(s*8,4,s*9,34,.54,3)
   fissure(s*23,-30,s*15,-9,.67,2)
   fissure(s*10,-35,s*11,-23,.54,2)
   fissure(s*29,-33,s*9,13,.29,2)
 }
 fissure(-2.5,18,19,9,.33,2);fissure(1,-7,-9,-19,.25,1)
 const map=new T.CanvasTexture(board)
 map.anisotropy=4
 return map
}

// Uneven broken blades of china line the ragged edges of the two plates.
// They slide out from behind the painted lip, never replacing the face.
export function failureRig(head,jaw,A,edge){
 const rims=splitRims(head,jaw,A),bellows=lining(head)
 // Preserve the original ballistic sequence independently of crown topology.
 const R=rand(2107464557),chips=[],halves=[],catches=[]
 const enamel=new T.MeshStandardMaterial({color:0xfff5dd,roughness:.29,metalness:.09,vertexColors:true,side:T.DoubleSide})
 const blackened=new T.MeshStandardMaterial({vertexColors:true,roughness:.46,metalness:.6,side:T.DoubleSide})
 for(const lower of [false,true]){
   const tray=group(lower?jaw:head,0,lower?18:0,lower?5:0,'Detached ceramic border')
   const sign=lower?1:-1,y0=lower?-31:-32
   const hook=group(tray,0,y0,43)
   const bank=group(hook,0,-y0,-43)
   brokenSmile(bank,lower,edge,A,blackened)
   halves.push({tray,hook,sign,y0})
 }
 for(const s of [-1,1])catches.push(socket(head,s,A,blackened))
 // Spall leaves the rim with the velocity of the dislocated jaw. These
 // slivers go ballistic in the room after release. Use millimetres so
 // gravity and launch speeds are independent of the doll's model scale.
 const anchor=V(),inv=new T.Quaternion(),q=new T.Quaternion(),offset=V()
 const poseAt=(u,out)=>{
   const p=lastPose(u).pose
   return out.setFromEuler(new T.Euler(p.headPitch,p.headYaw,p.roll,'YXZ')).premultiply(new T.Quaternion(0,1,0,0))
 }
 for(let i=0;i<27;i++){
   const s=i%2?1:-1,a=s*(.16+R()*.81),p=edge(a)
   const extent=.32+2.45*R()**2
   const obj=new T.Mesh(new T.OctahedronGeometry(1),enamel)
   obj.name='Loose faience'
   obj.castShadow=false;obj.receiveShadow=true
   const count=obj.geometry.attributes.position.count
   const colors=new Float32Array(count*3)
   for(let n=0;n<count;n+=3){
     const c=C(R()<.42?0xaa7853:0xf8e1be).multiplyScalar(.45+.63*R())
     for(let j=n;j<n+3;j++)c.toArray(colors,j*3)
   }
   obj.geometry.setAttribute('color',new T.BufferAttribute(colors,3))
   obj.scale.set(extent*(.32+.53*R()),extent*(.87+1.33*R()),extent*.26)
   head.add(obj)
   const origin=V(...p).add(V(0,0,-1))
   const impulse=V(s*(27+210*R()),-55+R()*327,9+R()*180)
   const w=V(R()-.5,R()-.5,R()-.5).multiplyScalar(65),start=.051*R()+.23
   const release=poseAt(start,new T.Quaternion())
   origin.applyQuaternion(release)
   impulse.set(impulse.x*1.61,1007+impulse.y,332+impulse.z*1.35)
   chips.push({obj,origin,impulse,w,start,release})
 }
 return s=>{
   const elapsed=s.time-295,b=s.breakage
   rims(b);bellows(b)
   for(let eye of catches)eye.visible=b>.22
   for(let {tray,hook,sign,y0} of halves){
     const f=sm(sign===1?.25:.215,.83,b)
     // The wider studs are hidden until there is physical clearance behind the lip.
     tray.visible=b>.37
     hook.rotation.x=-sign*(1-f)*1.53
     // Compensate for the lower tooth bed pitching forward with the jaw.
     hook.position.y=y0-(sign>0?7.62:0)*(1-f)
     hook.position.z=43-(1-f)*11.6
   }
   const active=elapsed>.23&&elapsed<.558
   if(active){
     head.updateWorldMatrix(true,false)
     head.getWorldQuaternion(inv).invert()
     head.getWorldPosition(anchor)
     offset.set(0,.780,3.069).sub(anchor).multiplyScalar(1000)
   }
   for(let {obj,origin,impulse,w,start,release} of chips){
     const t=elapsed-start
     obj.visible=active&&b>0&&t>=0&&t<.276
     if(!obj.visible)continue
     obj.position.copy(origin).add(offset).addScaledVector(impulse,t)
     obj.position.y-=4905*t*t
     obj.position.applyQuaternion(inv)
     q.setFromEuler(new T.Euler(w.x*t,w.y*t,w.z*t))
     obj.quaternion.copy(inv).multiply(release).multiply(q)
   }
 }
}
````

## src/gaze.js

````js
import * as T from 'three'
import {v,smooth as S,clamp,mix} from './atelier.js'
import {chairTimes,changes} from './director.js'
const points=['head','eyes','shoulderL','shoulderR','chest','hip','footL','footR','handL','handR']
const closeAt=[103.91,109.57,115.47,121.66],seenAt=[106.66,112.36,118.08,125.13]
const checks=[
 [58.83,'tag',.33],[67.82,'hero',.22],[76.63,'face',.3],[83.49,'face',.33],[90.48,'rule',.35],[99.76,'hero',.43],
 [135.07,'face',.4],[139.06,'face',.26],[143.65,'face',.25],[155.61,'face',.22],[167.13,'face',.65],
 [184.71,'face',.56],[190.14,'face',.4],[197.43,'stair',.38],[202.56,'meal',.4],[208.43,'many',.4],
 [232.61,'pearl',.18],[239.34,'ceiling',.36],[241.03,'ceiling',.69],[282.52,'note',.57],[291.85,'back',.38]
]
export function sight(world){
 const {camera,room,winter,actors,tea,present}=world,hero=actors.hero
 const occluders=[...room.occluders,...winter.occluders]
 const ray=new T.Raycaster(),m=new T.Matrix4(),frustum=new T.Frustum(),buf=v(),projected=v()
 function refresh(){
  m.multiplyMatrices(camera.projectionMatrix,camera.matrixWorldInverse);frustum.setFromProjectionMatrix(m)
 }
 function blocked(x){
  const d=buf.subVectors(x,camera.position),len=d.length()
  if(len<.041)return false
  ray.set(camera.position,d.normalize());ray.near=.008;ray.far=len-.025
  return ray.intersectObjects(occluders,false).length>0
 }
 function within(p,pad=0){
  projected.copy(p).applyMatrix4(m)
  if(projected.z< -1||projected.z>=1||Math.abs(projected.x)>1+pad||Math.abs(projected.y)>1+pad)return false
  return !blocked(p)
 }
 function visible(d,strict=false){
  if(!d?.root.visible)return false
  d.root.updateWorldMatrix(true,true)
  let seen=0
  for(let k of points){
   const p=d.anchors[k].getWorldPosition(v())
   if(strict&&!frustum.containsPoint(p))continue
   if(within(p,strict?-.035:.149)){seen++;if(!strict||seen>=2)return true}
  }
  return false
 }
 function ready(name,F){
  const origin=k=>k.getWorldPosition(v())
  switch(name){
   case 'face':return hero.root.visible&&within(origin(hero.anchors.eyes),-.24)&&(F.fire+F.room+F.torch>.03)
   case 'back':return hero.root.visible&&within(origin(hero.anchors.head),-.135)
   case 'hero':return visible(hero,true)
   case 'ceiling':return hero.root.visible&&F.torch>.6&&within(origin(hero.anchors.head),-.058)&&actors.crowd.filter(d=>visible(d)).length>=3
   case 'stair':return actors.crowd.slice(0,3).some(d=>visible(d,true))
   case 'meal':return actors.crowd.slice(3,9).filter(d=>visible(d)).length>=2
   case 'many':return actors.crowd.slice(9,29).filter(d=>visible(d)).length>=3
   case 'pearl':return within(v(-.1,.482,2.178),-.068)
   default:return within(origin(present[name]),-.21)
  }
 }
 function reset(t=0){
  return {spotted:0,lookedAway:0,beats:chairTimes.map((a,i)=>S(a,a+changes[i],t)),watch:0,escape:S(170.23,173.36,t),off:0,people:actors.crowd.map((d,i)=>clamp((t-207-i%4*.61)*.152)),away:actors.crowd.map(()=>0),dwell:checks.map(()=>0),completed:checks.map(([x])=>x<t),isHeld:'',hold:0}
 }
 function advance(state,F,dt){
  let t=F.time,n=t+dt,why=''
  function freeze(at,reason){if(n>=at){n=Math.max(t,at);why=reason}}
  refresh()
  if(t>=100&&t<125.45){
   
   // An individual change is armed only in its own shot. Seeing it separates it from the next.
   for(let j=0;j<4;j++){
    if(t<chairTimes[j]-.52||t>seenAt[j]+.00001)continue
    const on=visible(hero)
    if(state.beats[j]<1){
     state.off=on?0:state.off+dt
     if(state.off>.265)state.beats[j]=clamp(state.beats[j]+dt/changes[j])
     if(state.beats[j]<1)freeze(closeAt[j],'out-'+j)
     else{state.off=0;state.watch=0}
    }else {
     const rocking=within(room.anchors.seat.localToWorld(v(0,.133,.023)),-.113)
     const noticed=j===3?rocking:visible(hero,true)
     if(noticed)state.watch+=dt
     else state.watch=0
     if(state.watch<.47)freeze(seenAt[j],'return-'+j)
    }
   }
  }
  // An unguarded peek lasts only while the spectator looks away.
  // A short hold makes the gesture readable on returning, even at 20 fps.
  if(t>159.44&&t<167.18){
    const fixed=within(hero.anchors.eyes.getWorldPosition(v()),-.55)
    if(!fixed){
      state.lookedAway+=dt
      if(state.lookedAway>.29)state.spotted=clamp(state.spotted+dt*3.41)
    }else{
      state.lookedAway=0
      state.spotted=clamp(state.spotted-dt*2.03)
    }
  }
  if(t>169.01&&t<175&&state.escape<1){
   state.off=visible(hero)?0:state.off+dt
   if(state.off>.243)state.escape=clamp(state.escape+dt/1.934)
   if(state.escape<1)freeze(173.28,'behind')
  }
  if(t>=205.5&&t<219.39){
   for(let i=0;i<actors.crowd.length;i++){
    state.away[i]=visible(actors.crowd[i])?0:state.away[i]+dt
    if(i>=39&&state.away[i]>.291)state.people[i]=clamp(state.people[i]+dt*.202)
   }
  }
  for(let i=0;i<checks.length;i++){
    const [at,key,dur]=checks[i];if(state.completed[i]||at>n+dur+.48||at<t-.01)continue
    state.dwell[i]=ready(key,F)?state.dwell[i]+dt:0
    if(n>=at){
      if(state.dwell[i]<dur)freeze(at,'look-'+key)
      else state.completed[i]=true
    }
  }
  state.hold=why&&why===state.isHeld?state.hold+dt:0
  state.isHeld=why
  return n
 }
 return {advance,reset,visible,ready,refresh,blocked,occluded:p=>blocked(v(...p))}
}
````

## src/grasp.js

````js
// Shared material clamp and hand rig. Distances in millimetres relative
// to the top of the package. The two arms take up slack at different times.
export const sat=u=>Math.max(0,Math.min(1,u))
const S=(a,b,t)=>{let u=sat((t-a)/(b-a));return u*u*(3-2*u)}
const knots=[
  [0,99,33,73],[.17,102,37,76],[.59,125,47,89],
  [.83,150,50,99],[1.21,187,57,104],[1.47,224,63,111],
  [1.73,274,68,115],[1.91,306,73,117],[2.13,351,81,120],
  [2.26,394,85,123],[2.38,442,93,121],[2.52,467,113,132],[2.71,481,136,143]
]
function curve(u,j){
 let a=0
 while(a<knots.length-2&&u>knots[a+1][0])a++
 const b=a+1,p=knots[Math.max(0,a-1)],q=knots[a],r=knots[b],s=knots[Math.min(b+1,knots.length-1)]
 const h=r[0]-q[0],t=sat((u-q[0])/h),i=1-t
 return q[j]+(r[j]-q[j])*t*t*(3-2*t)+t*i*h*((r[j]-p[j])/(r[0]-p[0])*i-(s[j]-q[j])/(s[0]-q[0])*t)
}
export const clasp=2.38
export function grasp(t,k,haunted=false){
 const u=t-(k<0?.053:0),m=S(0,2.33,u)
 const x=curve(u,1),y=curve(u,2)+k*4.5*m+1.7*Math.sin(m*9)+ (haunted?32*m:0)
 const z=curve(u,3)+k*7*m-(haunted?(k<0?117:22)*m:0)
 const yaw=Math.atan2(z-8,x-4),slope=.112+.103*m
 const c=Math.cos(yaw),s=Math.sin(yaw),h=Math.sin(slope),v=Math.cos(slope)
 const roll=.517+.113*Math.sin(m*4.9+k)-.06*m+(.148-.06*k)*(1-S(.35,.858,m)),a=Math.cos(roll),b=Math.sin(roll)
 // Positive normal goes from the index pad through the fabric into the thumb.
 const T=[k*c*v,h,s*v],W=[k*(-s*a-c*h*b),v*b,c*a-s*h*b],N=[k*(c*h*a-s*b),-v*a,s*h*a+c*b]
 const wrist=.589+.111*m
 const release=S(clasp-.006,clasp+.139,u)
 const openWidth=1-S(-.174,-.017,u)+release
 const out=1-S(k<0?-.277:-.44,-.138,u)+release
 const wide=1-S(-.643,-.436,u)+S(clasp+.139,clasp+.265,u)
 return {u,x:k*x,y,z,T,W,N,m,wrist,openWidth,out,wide}
}
// Separating plane fitted to the two deforming pads in the hand's local frame.
export const anchor=[-35.1,-62.62,-99.2], axis=[-.678475,-.654669,.333286]
export const locked={fingers:[[-.055,.65,1.05,.55],[.13,.57,.9,.43],[.14,.73,1.05,.51],[.176,.87,1.164,.53]],
 thumb:[-43,-33,-54,-49,-56,-82,-36.8,-78.8,-105.7,-.88,-.33,.34],twist:.49}
````

## src/hairBanks.js

````js
// A bank runs from the part to the temples, then fans out round the back.
// Each row of points is a comb line. The turned-under front edge hides
// the wig foundation without cutting a straight edge across the porcelain.
import * as T from 'three'
import {V,C,sm,rand,sin,cos,abs,pow,sqrt,PI,TAU,max,min,surface} from './dollForm.js'

function combLines(side){
 const right=side===1
 const swept=right?[
   [[-10,41,41],[-6,33,46],[3,28,49],[13,26,48],[24,26,43],[34,28,38],[43,29,31],[49,23,24],[53,12,17]],
   [[-10,46,45],[-5,36,52],[5,27,55],[16,24,54],[28,25,49],[40,29,41],[48,31,33],[54,23,28],[55,12,21]],
   [[-9,53,40],[0,46,50],[14,38,53],[28,34,50],[40,35,42],[48,37,31],[54,34,24],[58,23,19],[56,12,16]]
 ]:[
   [[-13,41,41],[-17,35,44],[-22,29,44],[-28,25,42],[-34,25,39],[-40,28,34],[-45,29,29],[-50,22,23],[-53,12,17]],
   [[-14,46,44],[-18,36,50],[-24,28,50],[-31,24,47],[-39,25,42],[-45,29,37],[-49,31,33],[-54,24,28],[-55,12,21]],
   [[-14,54,40],[-22,46,46],[-28,39,47],[-37,34,44],[-43,35,39],[-49,37,31],[-54,34,24],[-58,23,19],[-56,12,16]]
 ]
 const outer=[
   [[6,60,30],[17,58,37],[29,52,39],[42,45,35],[51,40,28],[57,35,20],[61,28,16],[62,20,12],[58,9,8]],
   [[8,67,16],[19,67,20],[35,60,22],[49,51,17],[58,41,10],[63,31,6],[65,21,5],[64,12,5],[59,4,3]],
   [[10,70,-1],[24,68,-2],[40,59,-6],[52,46,-11],[59,34,-13],[63,22,-12],[64,12,-11],[62,5,-10],[55,-3,-10]],
   [[8,69,-15],[23,65,-20],[37,55,-27],[47,43,-32],[56,31,-35],[60,20,-34],[61,11,-34],[60,3,-32],[48,-8,-27]],
   [[4,65,-24],[13,58,-35],[25,49,-43],[31,38,-50],[34,25,-55],[36,15,-59],[35,5,-61],[35,-5,-59],[31,-15,-46]],
   [[-1,63,-29],[-2,54,-42],[-2,44,-53],[-3,33,-61],[-4,23,-66],[-3,11,-70],[-3,1,-71],[-1,-10,-70],[-2,-19,-58]]
 ]
 const roots=[37,35,30,21,8,-3,-10,-14,-16]
 const p=[...swept,...outer.map((row,k)=>row.map(([x,y,z],j)=>{
   const x0=-max(.36,.21*(roots[k+3]+16))*sm(4,0,j)
   return [x*side+x0,y+.71*side*sin(j*.65),z+.95*side*cos(j*.68)]
 }))]
 return p.map((row,k)=>{
   const z=roots[k],x=-.21*(z+16)+side*(.49+.18*cos(2.7*k))
   const y=2.4+66.81*sqrt(1-(x/59.9)**2-((z+2)/56.86)**2)
   return new T.CatmullRomCurve3([V(x,y,z),...row.map(a=>V(...a))],false,'catmullrom',.5)
 })
}

function bank(out,side){
 const r=rand(9271+side*106),lines=combLines(side)
 const n=53,m=131
 const tooth=side*.41
 const grid=[],up=[],shades=[]
 for(let i=0;i<=n;i++){
   const t=i/n,base=new T.CatmullRomCurve3(lines.map(c=>c.getPoint(t)),false,'catmullrom',.5)
   const wave=sin(PI*t),root=sm(.001,.235,t),tuck=sm(.99,.67,t)
   for(let j=0;j<=m;j++){
     const v=j/m
     const drift=sin(1.9*TAU*v+7*t+tooth)
     const row=v+.016*drift*wave*sin(PI*v)
     const p=base.getPoint(row)
     // Fold the trailing edge under the gathered band and soften the
     // point above the brows, where the two returns meet.
     const end=sm(.74,1,t)*sm(.82,.59,v)
     p.x*=1-.22*end;p.z*=1-.18*end
     const part=sm(.14,.01,v)*sm(.29,.011,t)
     p.x-=side*1.47*part
     p.y-=3.86*part
     p.z+=2.3*part
     const axis=V(p.x,p.y*.81,p.z+2).normalize()
     const a=TAU*(11.3*v+.14*sin(21*v+8*t+tooth)+.17*cos(36*v+tooth)+.09*drift)
     const groove=pow(.5+.5*cos(a),3),flute=cos(a*2.3+.23*sin(a*3.1)+1.2*t)
     const crest=sin(16*v+1.1*t+tooth)+.52*sin(32*v-3.8*t+side)
     const loft=2.21-2.62*groove+.49*flute+1.52*crest
     const edge=sm(0,.054,v)*sm(1,.956,v)
     const rim=sm(.235,.102,v)
     const lift=loft*root*tuck*edge+rim*(2.86+.81*sin(t*8+side))*root*sm(.92,.59,t)
     p.addScaledVector(axis,lift)
     // Lift the two banks gently away from the part, then narrow them
     // again at the clasps. Preserve the height of the planted roots.
     const puff=sm(.009,.209,t)*sm(.902,.411,t)*sm(.946,.67,v)
     p.x+=side*6.63*puff
     p.y+=2.14*puff-2.32*rim*root*sm(.721,.448,t)
     p.z+=4.74*puff*sm(.582,.26,v)
     // The front strands turn back under the clip. Leave room for the
     // opening temple pieces and tuck the rest beneath the silk band.
     const hollow=(1-end)*sm(31,19,p.y)*sm(26,38,abs(p.x))*sm(-21,-7,p.z)
     const d=sqrt(p.x*p.x+p.z*p.z)
     const offset=hollow*.86*max(0,65-d)/max(1,d)
     p.x+=p.x*offset;p.z+=p.z*offset
     const k=i+j*(n+1)
     grid[k]=p;up[k]=axis
     const dye=.5+.21*cos(22*v+.5*side)+.16*sin(46*v+side)+.12*flute
     const tint=C(0xc08b51).lerp(C(0xf6cd8e),dye)
     const depth=(.26+.74*root)*(.52+.48*tuck)*(.58+.42*edge)
     const catchPin=sm(23,6,Math.hypot(abs(p.x)-57,p.y-33,p.z-42))
     shades[k]=tint.multiplyScalar(depth*(.97-.32*groove+.071*crest-.27*catchPin))
   }
 }
 const g=surface(n,m,(_,__,i,j)=>grid[i+j*(n+1)].toArray(),(x,y,z,k)=>shades[k],side<0)
 const {uv,normal}=g.attributes,comb=new Float32Array(uv.count*3)
 const cycle=r()
 for(let j=0;j<=m;j++)for(let i=0;i<=n;i++){
   const k=i+j*(n+1),axis=up[k],v=j/m,t=i/n
   const dir=grid[i===n?k:k+1].clone().sub(grid[i===0?k:k-1]).normalize()
   dir.toArray(comb,3*k)
   const N=V().fromBufferAttribute(normal,k)
   if(N.dot(axis)<0&&v>.1)N.negate()
   N.lerp(axis,v<.1?.18:.37).normalize()
   normal.setXYZ(k,N.x,N.y,N.z)
   uv.setXY(k,cycle+v*3+.011*sin(5*t+19*v+side),t*1.22+.12*v)
 }
 g.setAttribute('comb',new T.BufferAttribute(comb,3))
 out.push(g)

 // Combed strands share the curved surface. Only their free arc lifts
 // off the wig, including the staggered row growing out of the part.
 function sample(t,v){
   const x=t*n,y=v*m,i=min(n-1,Math.floor(x)),j=min(m-1,Math.floor(y))
   const k=i+j*(n+1),h=k+n+1
   return grid[k].clone().lerp(grid[k+1],x-i).lerp(grid[h].clone().lerp(grid[h+1],x-i),y-j)
 }
 const count=138
 for(let j=0;j<count;j++){
   const front=j<29,root=j>=count-43,bundle=j%7===1&&!root
   const phase=TAU*r(),span=root?.12+.26*r():.63+.33*r(),start=root?.0001:(1-span)*r()
   const v0=front?.042+.128*r():root?.083+.78*(j-count+43+r())/43:.14+.82*r()
   const w=(bundle?.16+.29*r():.051+.082*r())
   const loft=root?.79+1.82*r():.74+3.6*pow(r(),2.3)
   const hue=shades[Math.round(.37*n)+Math.round(v0*m)*(n+1)].clone().multiplyScalar(.62+.92*r())
   const steps=root?12:front?35:24,offset=r(),strand=[],lat=[],shade=[]
   for(let k=0;k<=steps;k++){
     const u=k/steps,t=start+span*u,arch=sin(PI*u)
     const v=max(0,min(.997,v0+.013*arch*sin(phase+7*t)))
     const p=sample(t,v),lane=sample(t,v+.002).sub(p).normalize(),normal=V(p.x,.79*p.y,p.z).normalize()
     const lift=arch*(loft+.42*sin(13*t+phase))-(root?.1:.62)
     p.addScaledVector(normal,lift)
     if(front)p.y-=(1.12+3.51*sin(phase)*sin(phase))*arch*sm(.15,.04,v)
     if(root)p.x-=side*(.48+.61*cos(phase))*sm(.3,0,u)
     lat.push(lane.multiplyScalar(w*pow(arch,.43)));strand.push(p)
     shade.push(hue.clone().multiplyScalar(.35+.65*sm(.003,.173,t)))
   }
   const s=surface(steps,1,(u,v,k)=>strand[k].clone().addScaledVector(lat[k],2*v-1).toArray(),
    (x,y,z,k)=>shade[k%(steps+1)],side<0)
   const tex=s.attributes.uv,fiber=new Float32Array(3*tex.count)
   for(let k=0;k<=steps;k++){
     const tangent=strand[min(steps,k+1)].clone().sub(strand[max(0,k-1)]).normalize()
     for(let l=0;l<2;l++){
       const h=k+l*(steps+1)
       tex.setXY(h,offset+l*w*.036,.78*k/steps+(bundle?0:2))
       tangent.toArray(fiber,3*h)
     }
   }
   s.setAttribute('comb',new T.BufferAttribute(fiber,3))
   out.push(s)
 }
}
export function banks(out){
 bank(out,1);bank(out,-1)
}
````

## src/hairLight.glsl

````glsl
// Longitudinal specular response of the woven mohair wig. Evaluate
// both the clean surface reflection and a displaced amber lobe under
// each actual lamp, after Three has applied its cone and shadow map.
vec3 directionOfHair;
float sheenOfHair,tiltOfHair;
void directHair(const in IncidentLight lamp,const in vec3 point,const in vec3 N,
                const in vec3 V,const in vec3 coat,const in PhysicalMaterial mat,
                inout ReflectedLight sum){
 vec3 H=normalize(lamp.direction+V);
 float nl=max(dot(N,lamp.direction),0.);
 float nh=max(dot(N,H),0.);
 float longitudinal=dot(directionOfHair,H)+tiltOfHair;
 float a=longitudinal-.057*nh;
 float b=longitudinal+.161*nh;
 vec3 gloss=vec3(.106,.104,.096)*exp2(-111.*a*a)
           +vec3(.057,.045,.033)*exp2(-22.*b*b);
 sum.directDiffuse+=lamp.color*(.106+.882*nl)*BRDF_Lambert(mat.diffuseColor);
 sum.directSpecular+=lamp.color*gloss*(nl*sheenOfHair*(.32+.68*nh));
}
#undef RE_Direct
#define RE_Direct directHair
````

## src/hairLocks.js

````js
import * as T from 'three'
import {V,C,surface,mix,sm,sin,cos,pow,PI,TAU,min,max,abs} from './dollForm.js'

// The darker foundation sits under the parted locks and inside the curls.
export function foundation(){
 const edge=a=>2.12-1.20*sm(-.045,.769,cos(a))-.18*sm(.49,.031,abs(a+.224))
 const cap=surface(62,21,(u,v)=>{
   const a=(u-.5)*TAU,b=edge(a)*v
   const seam=sm(1.1,1.33,b)*sm(-.25,.35,cos(a))
   const radius=sin(b)*(1-.23*sm(1.65,2.12,b)-.104*seam)
   return [59.9*sin(a)*radius,2.3+66.81*cos(b),-2+56.86*cos(a)*radius]
 },0x693c22,true)
 const {position,uv}=cap.attributes,comb=new Float32Array(position.count*3)
 for(let k=0;k<position.count;k++){
   const a=TAU*(uv.getX(k)-.5)
   const b=edge(a)*uv.getY(k)
   V(sin(a)*cos(b),-sin(b),cos(a)*cos(b)).toArray(comb,3*k)
   uv.setX(k,uv.getX(k)*7)
 }
 cap.setAttribute('comb',new T.BufferAttribute(comb,3))
 return cap
}

// A narrow strip of wig lace glimpsed through the off-centre part. Its
// scalloped edges lie under the first row of dark, tightly planted roots.
export function parting(){
 const g=surface(56,6,(u,v)=>{
   const z=34-50*u
   const x=-10.5+10.5*u+.35*sin(25*u)+(v-.5)*(2.24+.43*cos(51*u))
   const y=2.284+66.81*Math.sqrt(1-(x/59.9)**2-((z+2)/56.86)**2)
   return [x,y,z]
 },(x,y,z,k)=>{
   const u=k%57/56,v=Math.floor(k/57)/6
   return C(0x532918).lerp(C(0xae7752),sm(.48,.05,abs(.5-v))*sm(0,.09,u)*sm(1,.89,u))
 },true)
 const {position}=g.attributes,comb=new Float32Array(position.count*3)
 for(let k=0;k<position.count;k++)V(1,0,.2).toArray(comb,3*k)
 return g.setAttribute('comb',new T.BufferAttribute(comb,3))
}

// Keep every filament on the same transported frame as the parent lock.
// The crown follows the scalp. Free curls turn with the curling iron.
export function lock(out,r,points,{width,depth,n=38,m=14,scalp=false,twist=0,shade=1,children=2,fly=6,roll=0,ends=false}){
 const curve=new T.CatmullRomCurve3(points.map(p=>V(...p)))
 curve.arcLengthDivisions=3*n
 const path=curve.getSpacedPoints(n),normal=[],across=[],size=[]
 const seed=TAU*r(),base=C(0xf3c989).lerp(C(0xbb8043),r()*.85).multiplyScalar(shade)
 for(let i=0;i<=n;i++){
   const t=i/n,p=path[i],tangent=path[min(n,i+1)].clone().sub(path[max(0,i-1)]).normalize()
   let up=!i||scalp?p.clone().multiply(V(1,.78,1)):normal[i-1].clone()
   if(abs(up.normalize().dot(tangent))>.998)up.set(.5,.6,-.4)
   const spread=up.cross(tangent).normalize()
   up=V().crossVectors(tangent,spread)
   const turn=scalp?.11*sin(t*6+seed):i?twist/n:roll
   normal.push(up.applyAxisAngle(tangent,turn))
   across.push(spread.applyAxisAngle(tangent,turn))
   size.push(max(.005,width(t))*(.99+.066*sin(8*t+seed)+.054*sin(17*t+seed)))
 }

 function layer(j){
   const core=!j,hair=j>children,rows=hair?1:core?m:6
   const phase=TAU*r(),flip=j%2?-1:1
   const angle=hair?TAU*(scalp?.02+.46*r():r()):PI*.5+flip*(.41+.84*r())+(j===3?PI:0)
   const scale=core?1:hair?.054+.11*r():.17+.205*r()
   const hue=base.clone().multiplyScalar(core?1:hair?.59+.77*r():.71+.53*r())
   const occlusion=core?.32:.19,fineOffset=r(),lon=r(),gleam=r()
   const span=core?1:hair?.86+.14*r():.917+.083*r()
   const step=core?n:max(12,Math.round(n*(hair?.78:.87)))
   const centers=[],axisA=[],axisB=[],high=[],wide=[],vec=[]
   for(let i=0;i<=step;i++){
     const t=i/step,c=t*span*n,k=min(n-1,Math.floor(c)),mixAt=list=>list[k].clone().lerp(list[k+1],c-k)
     const w=mix(size[k],size[k+1],c-k)
     const f=angle+.38*sin(t*8+phase)+.12*cos(t*14+phase)+(hair?.15*sin(t*12.7+seed):0)
     const point=mixAt(path),a=mixAt(across),b=mixAt(normal)
     let width=w,thick=w*depth
     if(!core){
       const taper=sm(0,.21,t)*sm(1,.78,t),flare=ends?sm(.73,.96,t):0
       const e=hair?1.12+.19*sin(9*t+phase)+.14*riser(t,phase):.92+.19*sin(11*t+phase)
       const gap=(hair?(.47+2.83*gleam**2)*taper:ends?.65*taper:.37*taper)+flare*(.64+gleam*2.06)
       point.addScaledVector(a,cos(f)*(e*w+gap)).addScaledVector(b,sin(f)*(e*thick+gap))
       width=hair?scale*pow(sin(t*PI),.36):scale*w*(.95+.26*cos(t*11+phase))*sm(1,.77,t)
       thick=hair?0:width*.46
     }
     centers.push(point);wide.push(width);high.push(thick)
     axisA.push(a);axisB.push(b)
   }
   for(let i=0;i<=step;i++){
     vec.push(centers[min(step,i+1)].clone().sub(centers[max(0,i-1)]).normalize())
   }
   const g=surface(step,rows,(t,v,i)=>{
     const a=TAU*v+.16*cos(t*7+phase)+.08*sin(t*13+phase)
     const relief=1+.068*sin(a*3+phase+t*2)+.047*cos(a*5-t*3)
     return centers[i].clone()
       .addScaledVector(axisA[i],wide[i]*(hair?2*v-1:cos(a)*relief))
       .addScaledVector(axisB[i],high[i]*sin(a)*relief).toArray()
   },(x,y,z,k)=>{
     const t=(k%(step+1))/step,v=Math.floor(k/(step+1))/rows
     const a=v*TAU
     const pigment=hair?1:1+.109*sin(a*3+phase+1.5*t)+.063*sin(a*5-2.1*t)
     const root=.29+.71*sm(0,.19+.055*gleam,t),end=.94+.23*sm(.46,1,t)
     const shadow=scalp?1-occlusion*(.5-.5*sin(a)):.71+.29*sm(-86,-26,y)
     return hue.clone().multiplyScalar(pigment*root*end*shadow)
   },!hair)
   const {uv,normal:ns}=g.attributes,comb=new Float32Array(3*uv.count)
   for(let i=0;i<=step;i++){
     const last=i+(step+1)*rows
     const mean=hair?axisB[i]:V().fromBufferAttribute(ns,i).add(V().fromBufferAttribute(ns,last)).normalize()
     ns.setXYZ(i,mean.x,mean.y,mean.z);ns.setXYZ(last,mean.x,mean.y,mean.z)
     for(let k=i;k<=last;k+=step+1){
       const t=i/step,v=uv.getY(k)
       uv.setXY(k,fineOffset+v*(hair?.002:core?1:.37)+.007*cos(phase+5*t),lon+t*.88+(hair?2:0))
       vec[i].toArray(comb,k*3)
     }
   }
   g.setAttribute('comb',new T.BufferAttribute(comb,3))
   out.push(g)
 }
 for(let j=0;j<=children+fly;j++)layer(j)
}
const riser=(t,phase)=>cos(19*t+phase)*sin(t*PI)
````

## src/hairMaterial.js

````js
import * as T from 'three'
import {rand,sat,TAU,sin,mix} from './dollForm.js'
import brdf from './hairLight.glsl'

// Two overlapping flows share one periodic pigment / cuticle / tilt field.
// Its mip levels integrate the fibres as the curl recedes from the camera.
function fibres(){
 const W=2048,H=128,pixels=new Uint8Array(W*H*4),r=rand(1933)
 function field(n){
   const f=Array.from({length:n},()=>r()-.5)
   return u=>{
     const x=(u+2)*n,i=Math.floor(x),k=x-i
     return mix(f[i%n],f[(i+1)%n],k*k*(3-2*k))
   }
 }
 const body=field(17),lock=field(65),tips=field(243),fine=field(537),cuticle=field(365),tilt=field(121)
 for(let j=0;j<H;j++)for(let i=0;i<W;i++){
   const t=j/H*TAU,v=i/W,k=(i+j*W)*4
   const w=v+.0074*sin(t+v*TAU*5)+.0028*sin(2*t-v*TAU*21)
   const u=w+.0036*sin(v*TAU*7+3*t)+.0021*sin(5*t+TAU*v*11)
   const a=lock(w),b=tips(u),c=fine(w)
   pixels[k]=255*sat(.5+.095*body(v)+.23*a+.53*b+.94*c)
   pixels[k+1]=255*sat(.5+.7*cuticle(u)+.54*c+.28*b)
   pixels[k+2]=255*sat(.5+.71*tilt(w)+.33*a+.44*b)
   pixels[k+3]=255*sat(.5+.32*a+.39*b+.79*c)
 }
 const tex=new T.DataTexture(pixels,W,H)
 tex.wrapS=tex.wrapT=T.RepeatWrapping
 tex.anisotropy=4;tex.generateMipmaps=true;tex.minFilter=T.LinearMipMapLinearFilter
 tex.magFilter=T.LinearFilter;tex.needsUpdate=true
 return tex
}

let wig
export function hairMaterial(){
 if(wig)return wig
 wig=new T.MeshStandardMaterial({vertexColors:true,side:T.DoubleSide,roughness:.68})
 wig.name='Eleanor / hair'
 wig.customProgramCacheKey=()=>'Eleanor fibres'
 const map=fibres()
 wig.onBeforeCompile=s=>{
   s.uniforms.fibreMap={value:map}
   const vary='varying vec3 vComb; varying vec2 vLay;\n'
   s.vertexShader=vary+'attribute vec3 comb;\n'+s.vertexShader.replace('#include <begin_vertex>',
     '#include <begin_vertex>\nvComb=normalize(normalMatrix*comb); vLay=uv;')
   s.fragmentShader=vary+'uniform sampler2D fibreMap;\n'+s.fragmentShader
     .replace('#include <lights_physical_pars_fragment>','#include <lights_physical_pars_fragment>\n'+brdf)
     .replace('#include <normal_fragment_maps>',String.raw`
       #include <normal_fragment_maps>
       float loose=step(2.,vLay.y);
       vec2 lay=vec2(vLay.x,vLay.y-2.*loose);
       vec4 fibre=texture2D(fibreMap,lay);
       vec4 crossing=texture2D(fibreMap,vec2(lay.x+.029*sin(lay.y*8.+sin(lay.x*6.28318)),.27+lay.y));
       directionOfHair=normalize(vComb);
       float density=(mix(fibre.r,crossing.r,.34)-.5)*(1.-.75*loose);
       diffuseColor.rgb*=vec3(1.)+vec3(.94,1.08,1.29)*density;
       sheenOfHair=max(.07,-.26+1.47*fibre.g+.93*crossing.g+.83*density)*(1.-.57*loose);
       tiltOfHair=.21*(fibre.b-.5)+.16*(crossing.b-.5);
       normal=normalize(normal+.405*(fibre.a+crossing.a-1.)*cross(directionOfHair,normal));`)
     .replace('#include <opaque_fragment>',String.raw`
       float grazing=1.-abs(dot(normal,geometryViewDir));
       outgoingLight+=totalDiffuse*vec3(.49,.54,.59)*grazing*grazing;
       #include <opaque_fragment>`)
 }
 return wig
}
````

## src/hairPin.js

````js
// The little bows are pleated, turned back and bound in the middle. The
// velvet and old brass share the finishes already used by the dress.
import {group,mesh,C,surface,ell,pipe,makeRing,sin,cos,abs,sm,PI,TAU} from './dollForm.js'

// Return each selvedge into the knot. The back fold is darker than
// the face, and the cloth pulls together at the root of each loop.
function wing(sign,u,v){
  const a=u*TAU,b=sin(PI*u),s=v-.5
  const x=sign*(1.45+14.1*b*(1-.079*s+.026*cos(3.1*v+sign)))
  const y=b*(2.4+sign*.43)+s*(4.06+8.73*b)+.52*sin(6*u+sign)*b
  const pinch=sin(PI*(v*3.75+.16*sin(6*u+sign)))
  return [x,y,2.61*sin(a)+(.44+.61*b)*pinch+.53*b-.63*s*s]
}

function velvet(){
 const out=[ell(0,0,.3,3.35,4.17,2.73,0x680b20,15,9)]
 for(const sign of [-1,1]){
   const tail=(u,v)=>{
     const q=v-.5
     return [sign*(1.8+4.13*u+3.38*sin(2.39*u)+q*(3.48+2.67*u)),
       -.9-u*(11.96+.69*sign)+u*u*(2.49-5.3*abs(q))+.66*q,
       -.91+1.04*sin(u*5.09+sign)+1.34*u+q*(1.25+3.52*u)+.3*sin(8*v+5*u)]
   }
   out.push(surface(28,13,(u,v)=>wing(sign,u,v),(x,y,z)=>C(0xa41a33).multiplyScalar(
     (.38+.62*sm(-1.36,1.8,z))*(.47+.53*sm(1.9,7.16,abs(x)))),sign<0))
   out.push(surface(12,8,tail,(x,y)=>C(0x7d1025).multiplyScalar(.51+.49*sm(-1.9,-8,y)),sign>0))
   for(const edge of [0,1]){
     // Narrow rolled hem with a pale couched thread just inside the roll.
     out.push(pipe(Array.from({length:27},(_,j)=>wing(sign,j/26,edge)),.208,0xb12736,31,4))
     out.push(pipe(Array.from({length:15},(_,j)=>tail(j/14,edge)),.143,0xb12837,16,4))
   }
 }
 return out
}
function setting(){
 const out=[ell(0,0,2.59,3.97,4.52,.83,0x995325,18,9),
   pipe([[0,0,-1],[0,-.6,-5],[0,-3.6,-11]],.76,0x8e4f25,5,6)]
 for(const [w,h,z,r] of [[2.06,2.61,3.72,.22],[3.69,4.41,3.06,.19]]){
   out.push(makeRing(a=>[w*sin(a),h*cos(a),z],r,0xebb578,29,5))
 }
 // The little claws and scallops are modelled separately from the polished
 // cabochon. One brass pass for all the metal, including the wing tips.
 for(let j=0;j<8;j++){
   const a=TAU*j/8
   out.push(ell(2.04*sin(a),2.52*cos(a),3.92,.28,.32,.36,0xe9b971,6,4))
   out.push(makeRing(t=>{
     const b=a+.32*sin(t),q=.73*cos(t)
     return [(2.93+q)*sin(b),(3.52+q)*cos(b),3.46+.13*cos(t)]
   },.145,0xe3ab69,11,4))
 }
 for(const sign of [-1,1]){
   for(const edge of [-1,1]){
     const guide=Array.from({length:15},(_,j)=>{
       const p=wing(sign,.458*j/14+.043,.5+.433*edge)
       p[2]+=.156
       return p
     })
     out.push(pipe(guide,.184,0xffd597,19,4))
   }
 }
 return out
}
function stones(){
 const out=[ell(0,0,3.6,1.98,2.59,1.44,(x,y,z)=>C(0x8b122d).multiplyScalar(.29+.71*sm(2,-1.62,y)),18,11)]
 for(let j=0;j<8;j++){
   const a=TAU*j/8
   out.push(ell(2.99*sin(a),3.64*cos(a),3.53,.69,.69,.68,0xffe8c0,8,5))
 }
 return out
}
export function hairpin(head,A,side){
 const pin=group(head,57.4*side,34+side*.61,46.24,'Velvet ribbon')
 pin.rotation.set(-.21,side*.578,-side*.304+.053,'YXZ')
 pin.scale.set(1.17,1.21,1.12)
 mesh(pin,A.velvet,'hbow',velvet)
 mesh(pin,A.brass,'Scalloped gilt bow pin',setting)
 mesh(pin,A.silk,'Seed-pearl bow pin',stones)
}
````

## src/handActing.js

````js
import * as T from 'three'
import {torchGrip} from './torchGrip.js'
import {brace} from './brace.js'
import {v,clamp,mix,smooth as S,fade} from './atelier.js'
import {windHand,tintPads} from './winding.js'
import {seatHands} from './seating.js'
import {lapHands} from './lapHands.js'
import {handForm,complexion} from './handForm.js'
import {sleeve,knitting} from './handSleeve.js'
const {sin,cos,PI,min,max,sqrt,acos}=Math
const Y=v(0,1,0),Z=v(0,0,1)
const Q=()=>new T.Quaternion()
const rotate=(x=0,y=0,z=0)=>Q().setFromEuler(new T.Euler(x,y,z,'YXZ'))
const world=(o,x=0,y=0,z=0)=>o.localToWorld(v(x,y,z))
const kind=(fingers,thumb,twist=0)=>({fingers,thumb,twist})
const soft=kind([[-.079,.14,.22,.1],[-.012,.17,.26,.11],[.039,.23,.35,.14],[.114,.31,.42,.18]],
 [-46,-16,-60,-53,-25,-84,-51,-36,-105,-.86,.43,-.04])
const lap=kind([[-.121,.047,.135,.116],[-.016,.015,.142,.101],[.077,.074,.147,.103],[.162,.12,.218,.15]],
 [-46,-9,-54,-61,-13,-77,-69,-19,-98,-.83,.53,.01])
const open=kind([[-.148,.37,.68,.44],[-.013,.49,.81,.46],[.063,.62,.89,.5],[.142,.74,.96,.56]],
 [-49,-27,-50,-60,-43,-69,-62,-54,-90,-.91,-.1,.26],.17)
const pinch=kind([[-.055,.65,1.05,.55],[-.004,.68,1.036,.51],[.052,.806,1.25,.57],[.126,.95,1.31,.69]],
 [-42,-30,-53,-50.455,-49.237,-74.649,-39.91,-63.474,-93.797,-.94,-.51,.18],.52)
const page=kind([pinch.fingers[0],[.006,.32,.51,.28],[.034,.39,.6,.3],[.057,.47,.69,.37]],
 [-43,-33,-54,-49,-56,-82,-38.36,-80.29,-104.96,-.88,-.33,.34],.49)
const hold=kind([[-.064,.337,.667,.436],[-.006,.371,.71,.382],[.042,.306,.623,.385],[.136,.256,.557,.424]],
 [-45,-20,-39,-49,-42,-42,-48,-65,-34,-.54,.09,.91],.066)
const support=kind([[-.053,.068,.168,.127],[-.004,.188,.477,.298],[.048,.23,.526,.284],[.115,.136,.481,.289]],
 [-44,-20,-43,-48,-43,-54,-44,-67.15,-59,-.54,.09,.91],.04)
const box=kind([[-.062,.096,.071,.071],[-.008,.119,.068,.041],[.056,.091,.075,.052],[.097,.084,.116,.071]],
 [-46,-24,-38,-47,-49,-45,-41,-71,-45,-.72,.11,.83])
const lift=kind([[-.083,.41,1.04,.58],[-.007,.48,1.07,.59],[.046,.5,1.12,.66],[.136,.59,1.2,.68]],
 [-46,-28,-48,-47,-53,-61,-39,-76,-69,-.68,-.31,.77],.108)
function blend(a,b,w){
 if(w<=0)return a
 if(w>=1)return b
 const line=(l,r)=>l.map((x,i)=>mix(x,r[i],w))
 return kind(a.fingers.map((p,i)=>line(p,b.fingers[i])),line(a.thumb,b.thumb),mix(a.twist,b.twist,w))
}
// The centres of the index and thumb pads, matching the articulated geometry.
function pads(g,k){
 const [s,a,b,c]=g.fingers[0],m=g.thumb
 const reach=39*cos(a)+23.4*cos(a+b)+(20.7-9.6*.698)*cos(a+b+c)
 const idx=v(k*(-29+sin(s)*reach),.5-39*sin(a)-23.4*sin(a+b)-(20.7-9.6*.698)*sin(a+b+c),-81-cos(s)*reach)
 const th=v(k*m[6],m[7],m[8])
 th.addScaledVector(v(k*m[3],m[4],m[5]).sub(th).normalize(),11.56*.698)
 const n=th.clone().sub(idx).normalize()
 return {center:idx.lerp(th,.438).multiplyScalar(.001),n}
}
function frame(back,top,fixedTop=false){
 const x=v().crossVectors(top,back).normalize()
 const y=fixedTop?top.clone().normalize():v().crossVectors(back,x).normalize()
 return Q().setFromRotationMatrix(new T.Matrix4().makeBasis(x,y,v().crossVectors(x,y)))
}
function aimed(p,q,g){return {p,q,g}}
function grab(k,p,q,g){
 return aimed(p.clone().sub(pads(g,k).center.applyQuaternion(q)),q,g)
}
function cross(a,b,u,h=0){
 if(u<=0)return a
 if(u>=1)return b
 let p=a.p.clone().lerp(b.p,u)
 p.y+=h*sin(PI*u)
 return aimed(p,a.q.clone().slerp(b.q,u),blend(a.g,b.g,u))
}
// A thin sheet stays in the same coordinate frame as the pads during
// approach and release. Separate the thumb along the paper normal before
// withdrawing sideways, so no fingertip has to travel through the paper.
function card(o,x,z,open=0,slide=0){
 const take=kind(page.fingers,page.thumb.slice(),page.twist)
 const center=v(35.65,-62.95,-98.76).multiplyScalar(.001)
 const n=v(.704,-.614,.357).normalize()
 const A=frame(center.clone().negate(),n,true)
 const B=frame(v(-.86,0,.54),Y,true)
 const q=o.getWorldQuaternion(Q()).multiply(B).multiply(A.invert())
 for(let j=0;j<3;j++){
   take.thumb[j+3]-=[.704,.614,-.357][j]*6*open
   take.thumb[j+6]-=[.704,.614,-.357][j]*13*open
 }
 return aimed(world(o,x-slide,.00004-.004*open,z).sub(center.applyQuaternion(q)),q,take)
}
import {grasp,anchor,axis,locked} from './grasp.js'
function ribbon(k,t,present){
 const {x,y,z,N,T,W,m,u,wrist:tilt,openWidth,out,wide}=grasp(t-60.52,k)
 const normal=v(...N), tip=v(k*anchor[0],anchor[1],anchor[2])
 const local=v(k*axis[0],axis[1],axis[2]).normalize()
 const wrist=v(...T).applyAxisAngle(normal,k*tilt)
 const q=present.p.getWorldQuaternion(Q()).multiply(frame(wrist,normal,true)).multiply(frame(tip.clone().negate(),local,true).invert())
 // Open the opposed pads along their common normal. Keep the nail and
 // interphalangeal joint moving together as the thumb abducts.
 const thumb=locked.thumb.slice()
 for(let j=0;j<3;j++){
   thumb[j+3]+=axis[j]*9.2*openWidth
   thumb[j+6]+=axis[j]*13*openWidth
 }
 const tense=.069*Math.sin(m*3.14)
 const firm=kind(locked.fingers.map((a,i)=>i?[a[0],a[1]+tense,a[2]+tense,a[3]]:a),thumb,locked.twist)
 const g=blend(firm,open,wide)
 const point=world(present.p,x*.001,.201+(y+present.cloth.rise[k])*.001,z*.001-.051)
 point.addScaledVector(v(...T),.072*out).addScaledVector(normal,-.0062*openWidth-.043*wide)
 let state=aimed(point.sub(tip.multiplyScalar(.001).applyQuaternion(q)),q,g)
 const approach=S(59.24,60.232,t)
 if(k>0){
   state.p.add(v(.287*(1-approach),-.129*(1-approach)+.047*sin(PI*approach),.216*(1-approach)))
 }else{
   const rise=S(55.71,56.47,t),withdraw=S(59.679,59.925,t)
   const free=1-S(56.35,56.61,t)+S(59.584,59.723,t)
   const paper=card(present.tag,-.111,.045+.163*withdraw,free,.168*(1-rise))
   paper.p.y+=.036*sin(PI*rise)-.059*(1-rise)+.123*S(59.827,60.049,t)
   const transition=S(59.902,60.29,t)
   state=cross(paper,state,transition,.121)
   state.p.z+=.092*sin(PI*transition)
 }
 if(t<62.90)return state
 if(k<0){
   const out=S(63.056,63.95,t)
   state.p.add(v(-.115*out,-.226*out,.273*out))
   return state
 }
 // The index and middle fingertips rest on the top. Hook the thumb pad
 // round the lower radius of the lip and travel with the hinge itself.
 const edge=present.edge,reach=S(63.045,64.016,t)
 const hook=kind(lift.fingers,[-42,-33,-37,-47,-63,-36,-40,-86,-43,-.6,-.25,.75],lift.twist)
 const clear=S(65.525,65.826,t)
 const hinge=edge.getWorldQuaternion(Q()).multiply(rotate(.658,.175,.255))
 const handHeel=world(edge,.133+.062*clear,.02152+.051*clear*clear,.09112+.108*clear)
 const grip=aimed(handHeel,hinge,hook)
 if(t<64.016){
   const arriving=cross(state,grip,reach,.106)
   // Clear the gilt bead on the front panel before curling under it.
   arriving.p.z+=(.077+.069*S(.897,.99,reach))*sin(PI*reach)
   return arriving
 }
 // Let the thumb slip free before straightening the other fingers.
 if(t<65.645)return grip
 const off=S(65.615,66.88,t)
 const away=aimed(world(present.p,.276+.234*off,.666-.366*off,.394+.084*off),rotate(.26,.14,-.76),soft)
 return cross(grip,away,S(65.645,66.06,t),.021)
}
// Enter the box from above the tissue, then draw the thumb onto the
// velvet sleeve, index behind the puff and ring finger under the waist.
// The two cuffs are at different heights because she is holding the bear.
function cradle(k,t,h){
 const left=k<0
 // Keep the thumb saddle close to the palm. The two IP joints meet
 // different points on the sleeves, with the index curved around the cap.
 const g=kind([[-.061,left?.234:.239,.26,.371],[-.006,left?.48:.505,.631,.465],[.042,left?.354:.326,.61,.385],[.093,left?.438:.479,.631,.508]],
   [-38.3,-20.75,-50.5,left?-43.5:-44.5,-42.1,-74,left?-41.18:-49.21,-65,-94.875,-.45,.15,.923],.066)
 const u=t-(left?0:.066)
 const reach=S(70.48,71.38,u),down=S(71.014,71.775,u),press=S(71.428,71.862,u)
 const p=v(k*(.115+.189*(1-reach)+.016*(1-press)),.025-.168*(1-reach),.141+.202*(1-down))
 const q=h.root.quaternion.clone().multiply(rotate(.054,.045*k,-1.52*k))
 return aimed(h.root.localToWorld(p),q,blend(soft,g,press))
}
// Lateral travel, in mm, of the supporting hand round the rotating
// pleats. Keys are indexed by fraction of a half-turn, in both directions.
// Fitted against the actual gown, binding and lace using a horizontal
// sweep of the skin and nails. Leave ~0.36 mm for interpolation.
const relief=[
 [0.18787,-7.26],[0.18909,-7.34],[0.20021,-5.33],[0.21664,-3.8],[0.22566,-3.73],[0.24405,-4.28],
 [0.25073,-3.57],[0.25746,-3.37],[0.26696,-4.45],[0.27657,-3.19],[0.28626,-2.43],[0.30734,-2.29],
 [0.35054,0.32],[0.37406,1.29],[0.38741,1.25],[0.39785,0.2],[0.41133,2.06],[0.42789,3.37],
 [0.43998,3.75],[0.46272,3.6],[0.47336,5.09],[0.47945,5.49],[0.48706,5.42],[0.49619,4.77],
 [0.5099,0.88],[0.53424,-1.59],[0.56002,0.63],[0.58717,4.89],[0.59766,5.74],[0.6111,7.48],
 [0.61853,7.83],[0.62594,7.55],[0.64067,5.03],[0.64946,3.07],[0.6827,0.91],[0.71652,-0.36],
 [0.7344,0.54],[0.75061,-0.07],[0.75595,0.54],[0.7652,0.82],[0.77951,1.94],[0.79226,2.08],
 [0.80228,1.72],[0.81091,3.49],[0.83247,7.04],[0.83829,7.41],[0.84403,7.22],[0.86298,8.52],
 [0.86837,8.57],[0.87578,8.08],[0.87994,7.43],[0.88404,6.27],[0.896,1.81],[0.91293,-0.91],
 [0.96597,-0.22],[1,-0.52]
]
function braceTravel(turn){
 if(turn<relief[0][0])return .004*fade(turn,.12,.14,.148,.17)-.0028*S(.15,.166,turn)-.00446*S(.175,relief[0][0],turn)
 let i=1
 while(i<relief.length-1&&relief[i][0]<turn)i++
 const [a,x]=relief[i-1],[b,y]=relief[i]
 return .001*mix(x,y,(turn-a)/(b-a))
}
function doll(k,t,h,F){
 const turn=fade(t,77.52,79.49,81.88,83.65),pivot=sin(PI*turn)
 if(!turn)return seatHands(k,t,h,F,cradle(k,t,h),cross)
 const upright=rotate(h.root.rotation.x)
 const q=upright.clone().multiply(rotate(.057,k*(.136-.043*turn),-k*1.52))
 const offset=v(k*(.110-.004*turn+.004*pivot),.036-.032*turn,.087-.004*turn)
 offset.z+=.029*pivot*k
 if(k<0){
   offset.y-=.047*fade(turn,.018,.153,.66,.95)
 }else offset.x+=.042*pivot+.009*fade(turn,.392,.467,.554,.629)+.014*fade(turn,.307,.428,.451,.5)+.039*fade(turn,.618,.713,.774,.859)
 const g=blend(blend(hold,support,turn),soft,.79*pivot)
 // Draw the left thumb around the waistband as the key swings overhead.
 if(k<0&&turn>0&&turn<1){
   const cup=fade(turn,.15,.4,.65,.91)
   // Yield at the raised pleats and let the distal phalanx roll back in.
   const flex=1.35*fade(turn,.283,.326,.362,.395)
        +6.55*fade(turn,.492,.537,.553,.602)+3.35*fade(turn,.65,.697,.712,.748)
   const wrap=[-40,-20,-40,-47,-39+.37*flex,-49,-39,-57.25+flex,-53,-.56,.1,.87]
   g.thumb=g.thumb.map((x,i)=>mix(x,wrap[i],cup))
 }
 let state=aimed(h.root.position.clone().add(offset.applyQuaternion(upright)),q,g)
 const u=k<0?S(.025,.176,turn):S(.264,.465,turn)
 if(u<1){
   const from=cradle(k,t,h)
   const letGo=k<0?S(.013,.068,turn):S(.214,.32,turn)
   from.p.add(v(.044*k*letGo,0,(k<0?.044:.012)*letGo).applyQuaternion(h.root.quaternion))
   state=cross(from,state,u)
   state.p.x+=k*(k<0?.043:.034)*sin(PI*u)
 }
 if(k<0){
   state.p.x-=braceTravel(turn)
   return state
 }
 const take=fade(t,78.74,79.214,81.881,82.71)
 if(!take)return state
 const clamped=windHand(h.anchors.key,F.pose.winding)
 const arm=cross(state,clamped,take,-.013)
 arm.p.z+=.082*sin(PI*take)
 arm.p.x+=.098*sin(PI*take)
 return arm
}
function carry(k,t,present){
 const w=S(271.74,272.68,t),lift=sin(PI*w)
 const q=present.p.getWorldQuaternion(Q()).multiply(rotate(-.046,k*.049,-k*1.476))
 // The thumbs brace the front below the lid, fingers along the sides.
 const p=world(present.p,k*(.192+.213*(1-w)),.084+.093*(1-w)+.048*lift,.3292+.17*(1-w)+.03*lift)
 return aimed(p,q,blend(soft,box,S(.08,.893,w)))
}
function rest(k,t){
 const last=S(285.657,287.11,t),tense=S(287.53,289.963,t)
 const breath=.0016*sin(t*1.67+k*.93)
 const spread=.144+.0022*k
 const p=v(k*(spread+.004*tense),.611+breath+.004*tense,mix(3.068,3.046,last)+.006*k)
 const q=rotate(.063-.02*tense,k*(.126-.077*last),-k*(.245+.044*last))
 const lift=sin(2.2*t+k)*.019+tense*.025
 const pose=kind(lap.fingers.map(([s,a,b,c],i)=>[s*(1+tense*.29),a+lift*(.6+.21*i),b+lift,c+.4*lift]),lap.thumb)
 return aimed(p,q,pose)
}
// Stretch cold fingers in the firelight before they settle on the wool.
function wake(k,t){
 const wait=rest(k,t),at=t-(k<0?0:.46)
 const u=fade(at,8.24,10.67,12.67,16.31),turn=fade(at,9.63,11.35,12.23,14.69)
 if(!u)return wait
 const near=k===-1
 const y=.761+(near?.057:.009)+.012*sin(at*1.38)
 const p=v(k*(.189+.026*turn),y,2.928-(near?.049:0)+.017*cos(at*1.99))
 const q=rotate(.253+.17*turn,k*(.099+.122*turn),-k*(1.37+turn*1.263))
 const fingers=soft.fingers.map(([s,a,b,c],j)=>{
    const w=fade(at,9.31+j*.069,10.46+j*.069,11.27,11.89)+.71*fade(at,12.31-j*.076,13.03-j*.069,13.26,14.32)
    return [s*(1.33-.57*w),a+.19*w,b+.28*w,c+.146*w]
 })
 const g=kind(fingers,blend(soft,open,.48*turn).thumb,.047*turn)
 return cross(wait,aimed(p,q,g),u,.021)
}
function branch(t,F){
 const u=fade(t,130.15,131.68,132.896,134.19),b=F.branch
 // Slide onto the right fork of the bough as it lifts away from the lens.
 const p=v(.084+.154*S(.01,.84,b),-.297,.575).applyEuler(new T.Euler(-.678*b,-.446*b,.188*b,'YXZ')).add(v(1.55,.596,-.449))
 const q=rotate(.269+.22*b,.472,-1.715)
 const state=grab(1,p,q,blend(open,lift,u))
 state.p.add(v(.335*(1-u),-.209*(1-u),.152*(1-u)))
 return state
}
function pickRule(t,present){
 const lift=S(119.89,120.42,t),back=S(121.725,122.14,t)
 const clear=1-S(120.317,120.469,t)+S(121.57,121.711,t)
 const pinch=card(present.rule,-.096,.041,clear,.112*(1-lift+back))
 const idle=aimed(v(-.611,.31,.635),rotate(.05,1.03,-.06),soft)
 const take=S(119.05,120.15,t)*(1-S(122.16,122.96,t))
 const state=cross(idle,pinch,take,.124)
 state.p.y+=.082*fade(t,119.71,119.944,120.15,120.38)
 state.shoulder=v(-.422,.343,.824)
 state.yaw=2.116
 return state
}
function surprise(k,t,present){
 // The second bow unravels by itself. Hold the box still until the movement
 // is noticed. The wrists hesitate and the hands recoil in two separate beats.
 const edge=carry(k,275.75,present)
 const beat=t+(k>0?.08:0),flinch=S(276.09,276.544,beat)
 const back=S(276.716,277.713,beat)
 const openUp=aimed(world(present.p,k*(.261+.008*k),.141,.435),rotate(.065,.211*k,-1.158*k),soft)
 const free=S(.209,.982,flinch)
 let state=cross(edge,openUp,free)
 state.p=edge.p.clone().lerp(openUp.p,flinch).addScaledVector(v(k*.016,.016,.034),sin(PI*flinch))
 const wait=aimed(world(present.p,k*.249,.209,.505),rotate(-.27,.507*k,-.425*k),open)
 state=cross(state,wait,back,.027)
 if(k>0)return cross(state,rest(k,t),S(277.52,279.1,t))
 if(t<278.97)return state
 return note(t,present,state)
}
function releasedNote(){
 return aimed(v(-.27,.744,2.732),rotate(-.1,-.6,.372),open)
}
function note(t,present,wait){
 const reach=S(278.99,279.877,t)
 const open=1-S(279.951,280.086,t)+S(285.10,285.221,t)
 const read=card(present.note,-.10,.041,open,.056*(1-S(279.864,280.02,t)+S(285.167,285.342,t)))
 const state=cross(wait,read,reach,.214)
 return cross(state,releasedNote(),S(285.327,285.618,t),.026)
}
export function makeHands(scene,actors,present){
 const materials=complexion(),cloth=knitting(),lamp=torchGrip(scene)
 const hands=[-1,1].map(k=>({...handForm(scene,k,materials),k,sleeve:sleeve(scene,k,cloth)}))
 function update(F,sitting){
   const {time:t,camera:c}=F
   const holding=lamp(F)
   for(const hand of hands){
     const {k}=hand
     let state=null,yaw=0
     if(sitting&&t<270)state=wake(k,t>=245?t-245:t)
     if(t>145&&t<213)state=brace(k,F)
     if(k===1&&holding)state=holding
     if(k===-1&&t>55.7&&t<63.95||k===1&&t>=59.24&&t<66.89)state=ribbon(k,t,present)
     else if(t>=70.48&&t<=98.76){
       state=doll(k,t,actors.hero,F)
       yaw=-.52*S(93.75,96.8,t)
     }else if(k===-1&&t>118.13&&t<123.096)state=pickRule(t,present)
     else if(k===1&&t>=130.15&&t<136.09)state=branch(t,F)
     else if(t>=271.74&&t<275.75)state=carry(k,t,present)
     else if(t>=285.624)state=lapHands(k,t,actors.hero,k>0?rest(k,285.624):releasedNote(),cross,soft)
     else if(t>=275.75&&(k<0||t<279.1))state=surprise(k,t,present)
     else if(t>=275.75)state=rest(k,t)
     hand.root.visible=!!state
     if(!state){hand.sleeve.set(null);continue}
     const {p,q,g}=state
     yaw=state.yaw??yaw
     hand.root.position.copy(p);hand.root.quaternion.copy(q)
     // Solve an outward-pointing elbow from the shoulder, wrist and upper
     // arm length. Restrict the angle at the wrist to avoid broken silhouettes.
     const shoulder=v(.206*k,-.213,.077).applyAxisAngle(Y,yaw).add(c.position)
     // The viewer is leaning over the box. Let the elbows clear both
     // gilt rails while the wrists reach between them.
     if(t>=70.48&&t<74)shoulder.y+=.12*(1-S(72.32,74,t))
     // Carry the shoulders with the sideways reach to read the card.
     if(t>=88.22&&t<93.34)shoulder.x+=.258*fade(t,88.22,89.94,91.65,93.34)
     if(sitting)shoulder.lerp(v(k*.237,.884,3.401),t<270?1:S(280.42,282.1,t))
     if(state.shoulder)shoulder.copy(state.shoulder)
     const line=shoulder.clone().sub(p),d=line.length()
     line.normalize()
     let pole=v(.665*k,-1,-.048).applyAxisAngle(Y,yaw)
     pole.addScaledVector(line,-line.dot(pole)).normalize()
     const reach=clamp((.258**2+d*d-.313**2)/max(.05,2*d),.048,.256)
     let fore=line.multiplyScalar(reach).addScaledVector(pole,sqrt(max(0,.258**2-reach**2))).normalize()
     const axis=Z.clone().applyQuaternion(q)
     const angle=acos(clamp(fore.dot(axis),-1,1))
     if(angle>.795){
       const hinge=Q().setFromUnitVectors(axis,fore)
       fore=axis.applyQuaternion(Q().slerp(hinge,.795/angle))
     }
     if(k<0&&t>118.13&&t<123.096){
       // The left arm reaches around the outside of the planted knee.
       // Keep the elbow away from the thigh even at full extension.
       const limit=clamp((-.454-p.x)/.258,-.76,.96)
       const x=min(fore.x,limit),r=sqrt(max(0,1-x*x))
       const y=clamp(max(fore.y,(.178-p.y)/.258),-r,r)
       fore.set(x,y,sqrt(max(0,r*r-y*y)))
     }
     const elbow=p.clone().addScaledVector(fore,.258)
     const segment=k<0&&t>118.13&&t<123.096?shoulder:shoulder.sub(elbow).normalize().multiplyScalar(.30).add(elbow)
     hand.sleeve.set(p,q,elbow,segment)
     fore.applyQuaternion(q.clone().invert());fore.x*=k
     hand.shape(g,fore)
     if(k>0)tintPads(hand,F.pose?.winding,t)
   }
 }
 return {hands,update}
}
````

## src/handForm.js

````js
import * as T from 'three'
import {v,group,mesh,mix,smooth as S,TAU} from './atelier.js'
import {skinMaterial} from './skinSurface.js'
const {sin,cos,exp,pow,sqrt,abs,max,min,PI}=Math
const bell=x=>exp(-x*x), sq=x=>x*x

// Right hand, in mm. X runs across the knuckles, Y points out of the back
// of the hand, fingers reach down -Z. The other hand uses a mirrored frame.
// MCP xyz, bone lengths, proximal radius, and nail half width.
const rays=[
 [-29,.5,81,39,23.4,20.7,9.6,5.58],
 [-8.65,1.6,84.3,42,26.8,21.6,9.74,5.75],
 [10.78,-.13,80.75,40,25,20.6,9.07,5.28],
 [28.1,-2.96,72.5,33.8,18.6,17.4,7.82,4.40],
 [-60,0,31,33,29.5,24,11.56,7.01]
]
const Z=v(0,0,1)

// Build the Catmull-Clark stencils once. The original cage has a common
// boundary at every interdigital web and around the base of the thumb.
function surface(points,faces,tipOwner,palmFaces){
 const n=points.length,E=new Map(),V=points.map(()=>({edges:[],faces:[]})),facesCC=[]
 const blend=(a,b,w)=>{for(const [i,q] of b)a.set(i,(a.get(i)||0)+w*q);return a}
 const pc=i=>new Map([[i,1]])
 const fp=faces.map(r=>new Map(r.map(i=>[i,1/r.length])))
 const edges=faces.map((r,j)=>r.map((a,i)=>{
   const b=r[(i+1)%r.length],key=min(a,b)*n+max(a,b)
   let e=E.get(key)
   if(!e){e={a,b,faces:[],id:n+E.size};E.set(key,e);V[a].edges.push(e);V[b].edges.push(e)}
   e.faces.push(j);V[a].faces.push(j)
   return e
 }))
 const coef=V.map(({edges,faces},i)=>{
   const n=edges.length,w=1/(n*n),ends=edges.filter(e=>e.faces.length===1)
   if(ends.length||!n)return pc(i)
   const c=new Map([[i,(n-2)/n]])
   for(const j of faces)blend(c,fp[j],w)
   for(const e of edges)blend(c,pc(e.a===i?e.b:e.a),w)
   return c
 })
 for(const e of E.values()){
   const c=new Map([[e.a,1/(2+e.faces.length)],[e.b,1/(2+e.faces.length)]])
   for(const j of e.faces)blend(c,fp[j],1/(2+e.faces.length))
   coef.push(c)
 }
 const k=coef.length
 faces.forEach((r,j)=>{
   coef.push(fp[j])
   r.forEach((a,i)=>{let l=edges[j];facesCC.push(a,l[i].id,k+j,a,k+j,l[(i+l.length-1)%l.length].id)})
 })
 const idx=knuckleRefinement(points,coef,facesCC,palmFaces*24,blend)
 const inds=[],weights=[],offset=[0],uv=[],color=[],back=[],tips=Array.from({length:5},()=>[])
 for(const col of coef){
   let u=0,s=0,r=0,g=0,b=0,d=0,web=0,owner=0,wTip=0
   for(const [i,w] of col){
     inds.push(i*3);weights.push(w)
     if(tipOwner[i]){owner=tipOwner[i];wTip+=w}
     const P=points[i];u+=w*P[0];s+=w*P[1];r+=w*P[2];g+=w*P[3];b+=w*P[4];d+=w*P[5];web+=w*P[6]
   }
   if(wTip>=.5)tips[owner-1].push(back.length/2)
   offset.push(inds.length);uv.push((u+85)/144,(s+56)/240);color.push(r,g,b);back.push(d,web)
 }
 const I=Uint16Array.from(inds),W=Float32Array.from(weights),O=Uint32Array.from(offset)
 const G=new T.BufferGeometry(),P=new Float32Array(3*coef.length)
 const pos=new T.BufferAttribute(P,3).setUsage(T.DynamicDrawUsage)
 G.setAttribute('position',pos);G.setAttribute('uv',new T.Float32BufferAttribute(uv,2))
 G.setAttribute('color',new T.Float32BufferAttribute(color,3));G.setIndex(idx)
 G.setAttribute('dorsal',new T.Float32BufferAttribute(back,2))
 G.boundingSphere=new T.Sphere(v(0,0,-63),142)
 const tendons=metacarpals(G)
 function set(A,tension){
   for(let i=0,j=0;i<O.length-1;i++){
     let x=0,y=0,z=0
     for(let h=O[i];h<O[i+1];h++){
       const k=I[h],w=W[h]
       x+=w*A[k];y+=w*A[k+1];z+=w*A[k+2]
     }
     P[j++]=x;P[j++]=y;P[j++]=z
   }
   tendons(tension)
   pos.needsUpdate=true;G.computeVertexNormals()
 }
 return {G,set,tips}
}

// A second, local Loop pass rounds the silhouettes of the metacarpal
// heads. The small transition band is stitched into adjacent triangles
// without changing the vertices or the triangles of any fingertip.
function knuckleRefinement(points,coef,faces,limit,blend){
 const size=coef.length,output=[],neighbors=new Map(),midpoints=new Map()
 const palm=new Set(faces.slice(0,limit))
 for(let f=limit;f<faces.length;f++)palm.delete(faces[f])
 for(const id of palm){
   let x=0,s=0,up=0
   for(const [i,w] of coef[id]){
     x+=points[i][0]*w;s+=points[i][1]*w;up+=points[i][5]*w
   }
   if(x>-37&&up>.59&&s>59&&s<93)neighbors.set(id,new Set())
 }
 const edge=(a,b)=>min(a,b)*size+max(a,b)
 const next=([a,b,c])=>[b,c,a]
 for(let f=0;f<limit;f+=3)for(let j=0;j<3;j++){
   const a=faces[f+j],b=faces[f+(j+1)%3],c=faces[f+(j+2)%3]
   if(!neighbors.has(a)&&!neighbors.has(b))continue
   neighbors.get(a)?.add(b);neighbors.get(b)?.add(a)
   const key=edge(a,b)
   let data=midpoints.get(key)
   if(!data){
     data={id:coef.length,stencil:blend(blend(new Map(),coef[a],.375),coef[b],.375)}
     midpoints.set(key,data);coef.push(data.stencil)
   }
   blend(data.stencil,coef[c],.125)
 }
 const old=coef.slice(0,size)
 for(const [id,list] of neighbors){
   const w=.375/list.size,col=blend(new Map(),old[id],.625)
   for(const n of list)blend(col,old[n],w)
   coef[id]=col
 }
 for(let f=0;f<limit;f+=3){
   const a=faces[f],b=faces[f+1],c=faces[f+2]
   const ab=midpoints.get(edge(a,b))?.id,bc=midpoints.get(edge(b,c))?.id,ca=midpoints.get(edge(c,a))?.id
   if(ab&&bc&&ca){output.push(a,ab,ca,ab,b,bc,ca,bc,c,ab,bc,ca);continue}
   if(!(ab||bc||ca)){output.push(a,b,c);continue}
   let v=[a,b,c],m=[ab,bc,ca]
   while(!m[0]||m[2]){m=next(m);v=next(v)}
   output.push(v[0],m[0],v[2])
   if(m[1])output.push(m[0],v[1],m[1],m[0],m[1],v[2])
   else output.push(m[0],v[1],v[2])
 }
 return output.concat(faces.slice(limit))
}

// Narrow structures between the cage rows are evaluated *after*
// subdivision. All offsets are in mm, on the back of the hand only.
// The annular ligaments hold the tendons down at the wrist, so each
// ridge gradually disappears before reaching the cuff.
function metacarpals(G){
 const {uv,dorsal,color,position}=G.attributes
 const offsets=[]
 for(let i=0;i<uv.count;i++){
   const x=uv.getX(i)*144-85,s=uv.getY(i)*240-56
   const back=S(.48,.92,dorsal.getX(i))*(1-S(.02,.33,dorsal.getY(i)))
   if(!back||s>92||s<-13||x<-39)continue
   let arch=0,slip=0,recess=0
   for(let f=0;f<4;f++){
     const [end,,reach]=rays[f],u=S(-9,reach-4,s)
     const delta=x-mix([-13,-5,4,12][f],end,u)-[1.2,-.5,1,-.9][f]*sin(u*PI)
     const head=s-reach+.7
     const band=bell((s-42)/33)*S(-13,17,s)*(1-S(reach-20,reach+1,s))
     slip+=band*[1.14,1.27,1.06,.78][f]*(1.11*bell(delta/3.18)-.42*bell(delta/6.1))
     arch+=bell((delta+.9)/5.8)*bell(head/7.16)
     recess+=bell((abs(delta)-8.7)/3.88)*bell((head+3.2)/13.6)
   }
   const valley=bell((x+24+.28*s)/5.6)*bell((s-23)/14.1)
   const adductor=bell((x+29.9)/7.7)*bell((s-55.4)/15.9)
   const bump=back*(1.08*arch-.69*recess-1.68*valley+1.66*adductor)
   const light=1+back*(.115*slip+.137*arch-.087*recess-.172*valley+.06*adductor)
   color.setXYZ(i,color.getX(i)*light,color.getY(i)*light,color.getZ(i)*light)
   offsets.push([3*i+1,bump,back*slip])
 }
 return tension=>{
   const y=position.array
   for(let i=0;i<offsets.length;i++){
     const [h,depth,cable]=offsets[i]
     y[h]+=depth+cable*tension
   }
 }
}

export function complexion(){
 const skin=skinMaterial(rays)
 const nail=new T.MeshPhysicalMaterial({color:0xffffff,vertexColors:true,side:T.DoubleSide,
   roughness:.432,ior:1.426,clearcoat:.073,clearcoatRoughness:.32})
 // Longitudinal fibres disturb the reflection much more than the colour.
 // Fade them out below a pixel to avoid shimmer during the winding shot.
 nail.defines.USE_UV=''
 nail.onBeforeCompile=shader=>{
   shader.fragmentShader=shader.fragmentShader.replace('#include <roughnessmap_fragment>',`
     #include <roughnessmap_fragment>
     vec2 plate=vUv;
     float widthNail=plate.x*2.-1.,alongNail=1.-plate.y;
     float rootNail=min(1.-abs(widthNail),alongNail*2.);
     float lineNail=widthNail*88.+.46*sin(widthNail*21.+alongNail*1.9);
     float fibreNail=(sin(lineNail)+.69*sin(1.87*lineNail+alongNail)+.42*sin(3.39*lineNail))
         *(1.-smoothstep(.65,2.53,fwidth(lineNail)));
     roughnessFactor+=.134*(1.-smoothstep(.02,.23,rootNail))+.046*fibreNail+.083*smoothstep(.82,.96,alongNail);
     diffuseColor.rgb*=1.+.027*fibreNail;
    `)
 }
 return {skin,nail}
}

// Sample the crown and shoulders of the subdivided distal section. Roll
// under at the cuticle and return the end into the pad below the free edge.
function nailPlate(parent,material,r,width,length,digit){
 const nu=38,nv=38,geo=new T.PlaneGeometry(1,1,nu,nv),a=geo.attributes.position
 const thumb=digit===4,slant=[.026,-.011,-.023,-.034,.018][digit]
 const bed=new T.Color(0xd18980),tip=new T.Color(0xffc2af),rim=new T.Color(0xffefd5)
 const flush=new T.Color(0xc86a67),milk=new T.Color(0xffede2)
 let col=[]
 for(let j=0,i=0;j<=nv;j++)for(let k=0;k<=nu;k++,i++){
   const u=k/nu*2-1,t=j/nv,round=1-sqrt(1-.997*pow(abs(u),2.32))
   const x=width*(u*(.857+.076*sin(t*PI)-.052*sq(1-t))+slant*(t-.43))
   const base=(thumb?.739:.731)-.19*round-.038*u*u+slant*u*.58
   const edge=.118+.087*round+.061*u*u+slant*u
   const fraction=mix(base,edge,t),z=length*fraction
   const fall=max(0,.455-fraction),shoulder=.763-1.26*fall*fall
   const side=abs(x)/(r*shoulder)
   const crown=r*(.669+.094*fraction+.023*fraction*fraction-6.42*fall**3)-.40
   const elevation=crown*sqrt(max(0,1-pow(side,2.16)))
   const eponychium=bell((t-.048)/.028),margin=bell((abs(u)-.952)/.046)
   const striae=.007*sin(27*u+1.17*t)+.0035*sin(49*u+2.36*t)
   let y=elevation+.228+.094*(1-u*u)+.058*sin(PI*t)+.038*eponychium+.065*margin+striae
   y-=.78*pow(t,38)+.76*pow(1-t,28)+.65*pow(abs(u),24)
   a.setXYZ(i,x,y,z)
   const root=t+.283*u*u+.006*sin(9*u+digit)
   const lunula=(1-S(.135,.208,root))*(thumb?.28:.17)
   const smile=t+.038*u*u-.034*round+slant*u*.26+.009*sin(4*u+digit)
   const seal=bell((t-.044)/.027)+.73*bell((abs(u)-.963)/.043)
   const shade=1-.115*round-.12*seal+1.5*striae
   let c=bed.clone().lerp(tip,.32+.218*t+.094*sin(4*u+1.2*t)+.049*cos(9*u+1.9*t))
   c.lerp(flush,.39*bell((smile-.808)/.084)+.28*margin)
   c.lerp(milk,lunula)
   c.lerp(rim,S(.869,.919,smile)*(.61-.21*round))
   c.lerp(tip,.16*eponychium+.15*margin)
   c.lerp(flush,.14*eponychium)
   c.multiplyScalar(shade);col.push(c.r,c.g,c.b)
 }
 geo.setAttribute('color',new T.Float32BufferAttribute(col,3));geo.computeVertexNormals()
 return mesh(parent,geo,material)
}

// The first metacarpal does not emerge from the vertical edge of the palm.
// It spans the radial half of the palm, from the wrist crease to just below
// the index knuckle. These two ellipses control the muscles over the bone.
// The clockwise contour runs down the back, round the web, over the thenar
// eminence and finally over the radial styloid. Coordinates are in mm.
const mound=[
 [-25,11.4,11],[-27,10.1,22],[-29.4,9,35],[-32.2,10.4,49],[-33.8,7.6,58],
 [-35.3,4.3,62],[-36,.4,63.5],[-34.8,-4.9,62],[-30.8,-10.7,60],[-25.7,-14.5,58],
 [-19.3,-16,56.3],[-15.6,-18.6,47],[-15.9,-21.6,35],[-16.5,-21.3,23],[-18.1,-19.3,14],
 [-21.8,-17,10],[-26,-14,8.7],[-29.6,-8,8.2],[-31.6,-.7,8.5],[-29.5,7.2,9]
]
const saddle=[
 [-32.9,6.6,22],[-34.6,5.4,30],[-35.8,5.1,40],[-36.6,5.6,49],[-36.8,4.8,54],
 [-36.8,2.2,56.7],[-36.7,-.9,58.5],[-35.4,-5.1,57],[-34.1,-10.4,55],[-31.6,-15.2,53.6],
 [-28.4,-18.7,49.8],[-25.4,-21.6,43],[-24.3,-24.1,35],[-25,-23.8,28],[-27,-21.6,22],
 [-30.1,-18.6,18.6],[-33.1,-14,17.7],[-34.9,-9.2,17.2],[-35.8,-3,17.9],[-35.5,3.7,19.7]
]
const around=40
function contour(source){
 const curve=new T.CatmullRomCurve3(source.map(([x,y,z])=>v(x,y,-z)),true,'catmullrom')
 return Array.from({length:around},(_,j)=>curve.getPoint(j/around))
}
const flank=contour(mound),ridge=contour(saddle)
const column=[.17,1/3,.50,2/3,.772,.871,.94]
const spline=new T.CatmullRomCurve3([v(1,0,0),v(0,1,0),v(0,0,1),v()],false,'catmullrom')
const weights=column.map(t=>{
 const {x,y,z}=spline.getPoint(t)
 return [x,y,z,1-x-y-z]
})
const spokes=(n,offset)=>Array.from({length:n},(_,j)=>{
 const h=(j-offset)*TAU/n
 return [Math.sign(sin(h))*pow(abs(sin(h)),.918),Math.sign(cos(h))*pow(abs(cos(h)),.943)]
})
const fingerSpokes=spokes(16,2),thumbSpokes=spokes(around,2)

// A short fairing pass across the metacarpal and adjoining wrist. Since
// both sides share the same vertices, no normals are split at the web.
function fairing(coords,faces,aperture,rows){
 const mask=new Float32Array(coords.length)
 for(let id of aperture)mask[id]=.54
 rows.slice(0,10).forEach((r,k)=>{
   for(let id of r.ring)mask[id]=k<6?.76:k===6?.69:k===7?.57:k===8?.35:.17
 })
 const links=new Map()
 for(let r of faces)for(let j=0;j<r.length;j++){
   let a=r[j]
   if(!mask[a])continue
   if(!links.has(a))links.set(a,[])
   links.get(a).push(r[(j+1)%r.length])
 }
 const B=new Float32Array(3*coords.length),stencil=[]
 for(const [i,ids] of links)stencil.push({offset:i*3,w:mask[i],neighbors:ids.map(id=>id*3)})
 return A=>{
   let prev=A,out=B
   B.set(A)
   for(let pass=0;pass<4;pass++){
     for(const {offset:i,w,neighbors} of stencil){
       let x=0,y=0,z=0
       for(const j of neighbors){x+=prev[j];y+=prev[j+1];z+=prev[j+2]}
       const n=w/neighbors.length
       out[i]=prev[i]*(1-w)+n*x
       out[i+1]=prev[i+1]*(1-w)+n*y
       out[i+2]=prev[i+2]*(1-w)+n*z
     }
     const old=prev;prev=out;out=old
   }
 }
}

// The measurements are kept apart from the animation. All four fingers
// have independent abduction, MCP, PIP and DIP flexion. The thumb has its
// own metacarpal opposition, phalanx path and nail roll.
export function handForm(parent,k,materials){
 const root=group(parent),model=group(root)
 root.name=(k>0?'Right':'Left')+' hand'
 model.scale.set(k*.001,.001,.001)
 let coords=[],quads=[],sections=[],nails=[]
 const add=(x,s,warm=0,shadow=1,blush=0,web=0)=>{
   const mul=shadow
   return coords.push([x,s,mul*(1+.035*warm+.01*blush),mul*(1-.12*warm-.015*blush),mul*(1-.106*warm-.013*blush),1-blush,web])-1
 }
 const bridge=(a,b,lim=a.length)=>{for(let i=0;i<lim;i++){
   const j=(i+1)%a.length;quads.push([a[i],a[j],b[j],b[i]])
 }}
 const palm=[]
 // axial position, transverse half-width, depth, centre height, lateral offset
 const rows=[[-62,34,25,-2,-.4],[-46,32,23.5,-1.7,-.32],[-32,30.1,21.6,-1,0],
  [-22,27.1,18.4,-.6,.1],[-13,26.3,17.8,-.35,.26],[-6,26.4,17.5,-.2,.3],
  [0,26.8,17.6,0,.24],[7,27.9,17.66,.05,0],[13,29.4,17.6,.05,-.4],
  [22,31.4,17.22,-.12,-.93],[34,33.5,16.62,-.43,-.71],[46,35.1,15.67,-.36,-.33],
  [57,37.2,14.34,-.12,-.26],[66,38.2,13.15,.24,-.35],[74,38.7,12.41,.26,-.43],
  [81,38.5,11.46,.19,-.72],[88,38.2,10.35,.02,-.87]]
 // Top and bottom rows share the same corner indices as the side walls.
 for(const [j,[s,w,d,yc,shift]] of rows.entries()){
   let ring=[]
   for(let i=0;i<40;i++){
     if(j>6&&j<14&&(i<2||i>30)){ring.push(-1);continue}
     let q,b
     if(i<=16){q=i/8-1;b=1}
     else if(i<20){q=1;b=1-(i-16)*.5}
     else if(i<=36){q=(28-i)/8;b=-1}
     else {q=-1;b=(i-38)*.5}
     const end=S(56,88,s),L=(q+1)*2,u=L%1,dorsal=b>0
     const t=pow(abs(q),3)
     const x=q*w*(1-sq(q)*sq(b)*(.175-.139*end))+shift+2.3*bell((q+1)/.17)*bell((s-37)/21)
     let y=yc+b*d*sqrt(max(.1,1-.68*sq(q)+.32*sq(q)*end))
     const wrist=bell((s+4)/12),bone=bell((s-78)/10)
     const offset=(1.73-1.38*sq(q+.22)-5.9*S(.25,1,q)+.52*cos(PI*2*u-PI))*end
     y+=offset*.61
     let tendon=0,head=0,hollow=0
     if(dorsal){
       // Four tendons leave a common retinaculum, then fan out onto
       // staggered heads. The ulnar two sit lower than the index ridge.
       for(let f=0;f<4;f++){
         const [cx,,reach]=rays[f]
         const long=S(-9,reach-4,s),ax=mix([-13,-5,4,12][f],cx,long)+[1.2,-.5,1,-.9][f]*sin(long*PI)
         tendon+=bell((x-ax)/3.18)*bell((s-45)/37)*[1.03,.91,.87,.72][f]
         head+=bell((x-cx)/6.7)*bell((s-reach+3.2)/8.6)
         if(f<3)hollow+=bell((x-(cx+rays[f+1][0])*.5)/4.9)*bell((s-reach+7)/15.1)
       }
       y+=b*(1.25*tendon-1.07*hollow+2.36*head-1.10*bone-2.8*pow(t,1.6)*end)
       y+=b*(2.48*bell((x-22)/5.7)*wrist+1.15*bell((x+28)/8)*bell((s-43)/21))
     }else{
       const thenar=bell((x+22)/13)*bell((s-35)/19)
       const hypothenar=bell((x-23)/12)*bell((s-43)/25)
       const cup=bell(x/13)*bell((s-49)/21)
       const mounts=bell((s-74)/8)*(.34+.66*sq(sin(PI*u)))
       const sulcus=bell((x+5+.016*sq(s-33))/4.2)*bell((s-33)/22)
       y-=abs(b)*(7.9*thenar+5.39*hypothenar-6.12*cup+1.83*mounts-1.9*sulcus)
     }
     let span=s+offset+end*(1.8*sq(sin(PI*u))-.25)
     const az=1-.092*S(.3,1,t)-.64*S(4,21,-s)-.185*hollow+.047*tendon
     const id=add(x,span,.67*head+.18*bone+.12*wrist,az,1-b)
     ring.push(id);palm.push({id,x,y,s:span,weight:S(70,89,s),f:L,
       pull:max(0,b)*(1.03*tendon+1.19*head-.76*hollow)})
   }
   if(j>6&&j<=14)bridge(sections[j-1].slice(2,31),ring.slice(2,31),28)
   else if(j)bridge(sections[j-1],ring)
   sections.push(ring)
 }
 const corner=sections.at(-1),webs=[ [corner[0],corner[39],corner[38],corner[37],corner[36]] ]
 for(let i=1;i<=3;i++){
   const x=(rays[i-1][0]+rays[i][0])*.5
   let ids=[corner[i*4]]
   for(let j=1;j<=3;j++)ids.push(add(x,91+.73*j,.49,.70+.075*abs(j-2)))
   ids.push(corner[36-i*4]);webs.push(ids)
 }
 webs.push(corner.slice(16,21))
 const aperture=[]
 for(let j=6;j<14;j++)aperture.push(sections[j][2])
 for(let i=42;i>30;i--)aperture.push(sections[14][i%40])
 for(let j=14;j>6;j--)aperture.push(sections[j][30])
 for(let i=30;i<42;i++)aperture.push(sections[6][i%40])
 const rings=[],tipOwner=[],palmFaces=quads.length
 for(let i=0;i<5;i++){
   let [x,,s,a,b,c,r,n]=rays[i],u=i===4
   let first=u?aperture:[
    ...corner.slice(i*4,i*4+5),...webs[i+1].slice(1),...corner.slice(33-i*4,37-i*4),
    ...webs[i].slice(1,4).reverse()
   ]
   const line=[],end=a+b+c
   const profile=[
    ...(u?[[a*.10,1,1],[a*.21,1,1],[a*.345,1,1],[a*.48,1,1],[a*.635,1,1]]:
      [[13.85,.911,.868],[18.5,.838,.836],[a*.64,.795,.819]]),
    [a-6,.824,.823],[a-3,.843,.843],[a,u?.939:.851,u?.926:.857],[a+3,u?.873:.833,u?.88:.847],
    [a+6,.80,.817],[a+.51*b,.768,.778],[a+b-5,.79,.813],
    [a+b-2.2,.827,.825],[a+b,.858,.859],[a+b+2.35,.821,.781],
    [end-c*.736,.778,.762],[end-c*.53,.77,.782],[end-c*.354,.77,.795],
    [end-c*.225,.712,.718],[end-c*.118,.608,.559],
    [end-c*.043,.382,.345],[end-.16,.19,.159]
   ]
   for(const [t,rx,ry] of profile){
     const ring=[]
     const size=first.length
     for(let j=0;j<size;j++){
       const h=(j-2)*TAU/size,dx=sin(h),dy=cos(h)
       let warm=.42*bell((t-a)/6)+.31*bell((t-a-b)/5)+.27*S(end-18,end,t)
       const interspace=(i===0?max(0,dx):i===3?max(0,-dx):abs(dx))
       let shade=u?1-.037*max(0,-dy):(1-.36*interspace**2.3*(1-S(15,46,t))-.082*(1-S(14,35,t))-.034*max(0,-dy))
       let tx=x+r*rx*dx,ty=s+t,side=dy,web=0
       if(u&&t<a){
         const edge=coords[aperture[j]],m=line.length,q=column[m]
         const [u0,u1,u2,u3]=weights[m]
         tx=u0*edge[0]+u1*flank[j].x+u2*ridge[j].x+u3*tx
         ty=u0*edge[1]-u1*flank[j].z-u2*ridge[j].z+u3*ty
         side=mix(edge[5],dy,S(.27,.956,q))
         web=bell((j-13.25)/5.4)*bell((q-.548)/.43)
         warm+=.45*bell((j-24.5)/6.8)*bell((q-.54)/.36)
         // Both sides of the radial hollow recede from the two thumb
         // extensors. Carry its very soft occlusion into the saddle.
         const lane=j>24?j-40:j
         const hollow=bell((lane+2.85+1.47*q)/2.42)
         const long=bell((lane-.87)/1.94)
         const short=bell((lane+7.25)/2.36)
         shade+=bell((q-.514)/.379)*(.089*long+.057*short-.169*hollow-.132*bell((lane-5.33)/2.1))
       }
       const id=add(tx,ty,warm,shade,1-side,web)
       if(t>=a+b)tipOwner[id]=i+1
       ring.push(id)
     }
     // The widths of the condyles, shaft and extensor are intrinsic to
     // each section. Cache those profiles and flex only the soft tissue.
     let relief=null
     if(t<a+b-5&&(!u||t>=a)){
       const arc=bell((t-a)/8.15),flex=arc*(u?.84:.90)
       const belly=bell((t-a*.55)/8.6),taper=bell((t-a-.505*b)/6.07)
       relief=(u?thumbSpokes:fingerSpokes).map(([dx,dy])=>{
         const width=dx*(.34*flex*bell((dy-.27)/.49)-.42*belly*dy)
             +(i<2?1:-1)*(.35*belly-.095*arc)
         if(dy>0){
           const extensor=bell(dx/.42)
           const height=dy*((.54*belly+.40*flex+.47*taper)*extensor+.43*flex*dx*dx-.24*taper)
           return [width,height,-.31*flex*dy,0]
         }
         return [width,dy*dy*(-.71*belly-.51*bell((t-a-9)/4)),0,.51*dy*dy*bell((t-a-1)/3.3)]
       })
     }
     line.push({t,rx,ry,ring,relief})
     bridge(first,ring);first=ring
   }
   quads.push(first)
   rings.push(line);nails.push(nailPlate(model,materials.nail,r,n,c,i))
 }
 const A=new Float32Array(3*coords.length)
 const fair=fairing(coords,quads,aperture,rings[4])
 // The UVs have the same relaxed metric as the underlying muscle. This
 // keeps the thumb crease continuous when the skin slides over the base.
 for(let i=0;i<coords.length;i++){A[i*3]=coords[i][0];A[i*3+1]=coords[i][1];A[i*3+2]=coords[i][5]}
 fair(A)
 for(let i=0;i<coords.length;i++){coords[i][0]=A[i*3];coords[i][1]=A[i*3+1];coords[i][5]=A[i*3+2]}
 const {G,set,tips}=surface(coords,quads,tipOwner,palmFaces)
 const skin=mesh(model,G,materials.skin);skin.name='Wrist, metacarpals, webbing and digits'
 const Q=new T.Quaternion(),M=new T.Matrix4()
 const index=v(),thumb=v(),middle=v(),pad=v()
 // Contact data are updated in place in unmirrored model millimetres.
 // Apply model.matrixWorld to obtain the corresponding world coordinates.
 const contact={positions:G.attributes.position.array,triangles:G.index.array,
   fingers:tips.map((ids,i)=>({joints:[v(),v(),v(),v()],pad:[index,middle,null,null,thumb][i]||v(),
       tipIndices:Uint16Array.from(ids)}))}
 // Rigid segments and rotating cross sections retain the soft tissue over
 // the knuckles while the inside of the joint compresses.
 function shape(pose,armDir){
   const {fingers,thumb:t}=pose
   const arm=Q.setFromUnitVectors(Z,armDir)
   const point=v(),r=new T.Quaternion()
   for(let i=0;i<palm.length;i++){
     const {id,x,y:y0,s,weight,f,pull}=palm[i]
     // The transition between adjacent digits is continuous at the webs.
     const base=min(3,max(0,f-.5)),q=Math.floor(base)
     const a=mix(fingers[q][1],fingers[min(3,q+1)][1],base-q)
     const y=y0+pull*S(.07,.935,a)
     const h=weight*a*.59
     point.set(x,y*cos(h)-weight*7.52*sin(a),-s-y*sin(h)+weight*7.52*(1-cos(a)))
     point.toArray(A,id*3)
   }
   for(let i=1;i<=3;i++){
     const ids=webs[i],d=ids[0]*3,e=ids[4]*3
     const a=(fingers[i-1][1]+fingers[i][1])*.5
     for(let j=1;j<=3;j++){
       const o=ids[j]*3,w=j*.25,h=sin(PI*w)*4.15
       A[o]=mix(A[d],A[e],w);A[o+1]=mix(A[d+1],A[e+1],w)-h*sin(a)
       A[o+2]=mix(A[d+2],A[e+2],w)-h*cos(a)
     }
   }
   for(let i=0;i<5;i++){
     let [x,y,s,a,b,c,R]=rays[i],u=i===4
     const vecs=u?thumbSpokes:fingerSpokes
     const [spread,b0,b1,b2]=fingers[i]||[0,0,0,0]
     let base=v(x,y,-s),f0=v(),f1=v(),f2=v(),up=v(),side=v(),dir=v()
     const bearing=d=>v(sin(spread)*cos(d),-sin(d),-cos(spread)*cos(d))
     if(!u){f0=bearing(b0);f1=bearing(b0+b1);f2=bearing(b0+b1+b2)}
     else{
       base.set(-28,-4,-34)
       f0.fromArray(t,0).sub(base);a=f0.length();f0.normalize()
       f1.fromArray(t,3).sub(v().fromArray(t,0));b=f1.length();f1.normalize()
       f2.fromArray(t,6).sub(v().fromArray(t,3));c=f2.length();f2.normalize()
     }
     const mid=base.clone().addScaledVector(f0,a),dip=mid.clone().addScaledVector(f1,b)
     const end=dip.clone().addScaledVector(f2,c)
     const finger=contact.fingers[i],joints=finger.joints
     joints[0].copy(base);joints[1].copy(mid);joints[2].copy(dip);joints[3].copy(end)
     finger.pad.copy(end).addScaledVector(f2,-R*.698)
     const aa=rays[i][3],bb=rays[i][4],cc=rays[i][5]
     // At a deep bend the inner skin travels a shorter arc than the
     // centreline. Slide the two sides of the fold apart along the joint
     // bisector. A thumb can flex sideways, so derive its concavity from
     // the two bone axes instead of assuming it is on the palmar side.
     const before=u?f1:f0,after=u?f2:f1
     const inside=v().subVectors(after,before).normalize()
     const axis=v().addVectors(before,after).normalize()
     const squeeze=u?S(.70,.944,before.angleTo(after)):S(1.12,1.47,b1)
     for(const {t:l,rx,ry,ring,relief} of rings[i]){
       if(u&&l<aa)continue
       if(l<=aa)point.copy(base).addScaledVector(f0,l*a/aa)
       else if(l<=aa+bb)point.copy(mid).addScaledVector(f1,(l-aa)*b/bb)
       else point.copy(dip).addScaledVector(f2,(l-aa-bb)*c/cc)
       // A quadratic fillet rounds the bone path on each side of the joint.
       const halfSpan=u?10.24:13.24
       const round1=.25*halfSpan*sq(max(0,1-abs(l-aa)/halfSpan)),round2=1.775*sq(max(0,1-abs(l-aa-bb)/7.1))
       point.addScaledVector(f0,-round1).addScaledVector(f1,round1-round2).addScaledVector(f2,round2)
       const p=S(-10.7,10.7,l-aa),d=S(-7.5,7.5,l-aa-bb)
       dir.copy(f0).lerp(f1,p).normalize().lerp(f2,d).normalize()
       if(!u)side.set(cos(spread),0,sin(spread))
       else{
         const roll=S(0,aa+bb-2,l)
         up.set(-.49,.85,.06).lerp(v(t[9],t[10],t[11]),roll)
         side.crossVectors(dir,up).normalize()
       }
       up.crossVectors(side,dir).normalize()
       if(!u&&i===0){
         const rotation=pose.twist*S(9,aa+bb,l)
         side.applyAxisAngle(dir,rotation);up.crossVectors(side,dir).normalize()
       }
       const tip=S(aa+bb+1,aa+bb+cc*.68,l)
       const bulge=(1-abs(2*p-1))*min(b1,.96)+(1-abs(2*d-1))*min(b2,.89)
       const offset=l-(u?aa+bb:aa)
       const slide=(u?offset>=-5&&offset<=2.36:abs(offset)<=6.01)
         ?squeeze*offset*.63*bell(offset/(u?4.35:5.92)):0
       const alongWidth=side.dot(inside)/R,alongDepth=up.dot(inside)/R
       for(let j=0;j<ring.length;j++){
         const [dx,dy]=vecs[j],o=ring[j]*3
         let w=dx*R*rx*(1-.047*dy)
         let h=dy*R*ry
         if(dy>0)h*=1+.071*bulge-.105*tip
         else h*=1-.215*bulge+.03*tip
         h-=.43*tip
         if(relief){
           const local=relief[j]
           w+=local[0]
           h+=local[1]+local[2]*bulge+local[3]*min(1,b1)
         }
         const shift=slide*S(.27,.735,w*alongWidth+h*alongDepth)
         A[o]=point.x+w*side.x+h*up.x+shift*axis.x
         A[o+1]=point.y+w*side.y+h*up.y+shift*axis.y
         A[o+2]=point.z+w*side.z+h*up.z+shift*axis.z
       }
     }
     if(u){
       // Moving anchors at the two muscle bellies. The broad proximal
       // insertions move much less than the mobile metacarpal head.
       const rows=rings[4]
       const delta=mid.clone().sub(v(-46,-9,-54))
       for(let j=0;j<around;j++){
         const h=aperture[j]*3,e=rows[7].ring[j]*3
         const [dx,dy]=vecs[j]
         const a=flank[j],b=ridge[j]
         const w=.12+.082*dx-.064*dy
         const slide=(1-S(6,18,-delta.y))*bell((j-13.75)/3.27)
         const tendon=3.41*bell((j-2.5)/1.78)-2.34*bell((j-5.2)/1.85)+1.95*bell((j-8.4)/2.4)
         const heel=2.69*bell((j-23.8)/3.4)+1.22*bell((j-27.9)/3.9)
         const radial=bell((j-36.1)/3.8)+bell((j+3.9)/3.8)
         // Paired thumb extensors leave a depression between their
         // insertions. Retain the original profile at the web of the index.
         const lane=j>24?j-40:j
         const groove=bell((lane+3.55)/2.25)
         const rope=bell((lane+7.9)/1.73)+bell((lane-.73)/1.56)
         const ax=a.x+delta.x*w+slide*1.48+.55*radial+2.07*groove-1.24*rope,ay=a.y+delta.y*w-heel+tendon,az=a.z+delta.z*w-slide*1.86
         const bx=b.x+delta.x*(w+.25)+slide*2.33+.86*radial+2.86*groove-1.79*rope,by=b.y+delta.y*(w+.21)-heel*.78+tendon*.82,bz=b.z+delta.z*(w+.27)-slide*.79
         for(let m=0;m<7;m++){
           const [u0,u1,u2,u3]=weights[m],o=rows[m].ring[j]*3
           A[o]=u0*A[h]+u1*ax+u2*bx+u3*A[e]
           A[o+1]=u0*A[h+1]+u1*ay+u2*by+u3*A[e+1]
           A[o+2]=u0*A[h+2]+u1*az+u2*bz+u3*A[e+2]
         }
       }
     }
     nails[i].position.copy(end);nails[i].scale.z=c/cc
     nails[i].quaternion.setFromRotationMatrix(M.makeBasis(side,up,dir.negate()))
   }
   fair(A)
   // Both the thumb base and the palm follow the same curved wrist.
   for(let i=0;i<A.length;i+=3){
     const z=A[i+2]
     if(z<=-22)continue
     // Finish the rotation inside the cuff. The axial displacement is
     // the integral of the same cubic used for the bone rotation.
     const u=min(1,(22+z)/44),angle=u*u*(3-2*u)
     const axial=u<1?44*u*u*u*(1-u*.5):z
     point.set(A[i],A[i+1],0).applyQuaternion(r.identity().slerp(arm,angle))
     point.z+=z-axial
     point.addScaledVector(armDir,axial).toArray(A,i)
   }
   set(A,.73+.64*S(.12,.87,(fingers[0][1]+fingers[1][1])*.5))
   pad.copy(index).lerp(thumb,.438)
 }
 // A fixed, relaxed volume lets the pores follow the muscle over the
 // radial side of the thumb, where the two planar atlases meet edge-on.
 shape({fingers:rays.slice(0,4).map((_,i)=>[(i-1.5)*.069,.14,.23,.1]),
   thumb:[-46,-16,-56,-55,-32,-77,-57,-48,-95,-.82,.48,.08],twist:0},Z)
 G.setAttribute('restSkin',new T.BufferAttribute(G.attributes.position.array.slice(),3))
 G.setAttribute('restAxis',new T.BufferAttribute(G.attributes.normal.array.slice(),3))
 return {root,model,shape,index,thumb,middle,pad,skin,nails,contact}
}
````

## src/handSleeve.js

````js
import * as T from 'three'
import {v,group,cloth,paint,grain,TAU,smooth as S} from './atelier.js'
const {sin,cos,exp,sqrt,max}=Math
const bell=x=>exp(-x*x)

// Two-colour rib and stocking stitches woven from short twisted strands.
export function knitting(){
 // Keep stitch relief independent of the colour of the yarn. Both the
 // light pattern and the dark ribs catch a tiny grazing highlight.
 const weave=paint(192,192,(g,W,H,R)=>{
   g.fillStyle='#252525';g.fillRect(0,0,W,H)
   for(let j=-1;j<=4;j++)for(let i=-1;i<=4;i++){
     for(let side of [-1,1]){
       g.save();g.translate(48*i+24+11.3*side,48*j+26);g.rotate(.396*side)
       const f=g.createLinearGradient(-12,0,12,0)
       f.addColorStop(0,'#525252');f.addColorStop(.48,'#d9d9d9');f.addColorStop(1,'#525252')
       g.fillStyle=f;g.beginPath();g.ellipse(0,0,11.7,33.6,0,0,TAU);g.fill()
       g.clip();g.strokeStyle='#59595955';g.lineWidth=1.9
       for(let y=-44;y<43;y+=7.86){g.beginPath();g.moveTo(-12,y);g.lineTo(12,y+14);g.stroke()}
       g.restore()
     }
   }
   grain(g,W,H,R,12)
 },8)
 weave.colorSpace=T.NoColorSpace
 function make(rib){
   const map=paint(768,768,(g,W,H,R)=>{
     g.fillStyle='#142625';g.fillRect(0,0,W,H)
     const yarn=['#2d4c45','#446357','#315247','#2c4942','#385b50']
     for(let j=-1;j<32;j++)for(let i=0;i<32;i++){
       let x=i*24+12,y=j*24+13,c=0
       if(rib){
         const n=i%8
         if(j===8||j===22||j===27&&i%2===0)c=2
         if(j===10||j===20||j===12&&n===4||j===18&&n===4||Math.abs(j-15)===Math.abs(n-4))c=1
         if(j===15&&n===4)c=2
       }
       for(let sign of [-1,1]){
         g.save();g.translate(x+sign*5.65,y);g.rotate(sign*.396)
         let grad=g.createLinearGradient(-6,-1,6,0)
         const base=c===1?'#e5cca1':c===2?'#a66a43':yarn[Math.floor(R()*yarn.length)]
         grad.addColorStop(0,c?'#654f36':'#122320');grad.addColorStop(.38,base)
         grad.addColorStop(.64,base);grad.addColorStop(1,c?'#77532f':'#13241f')
         g.fillStyle=grad;g.beginPath();g.ellipse(0,0,5.86,16.8,0,0,TAU);g.fill()
         g.strokeStyle='#f0ffe721';g.lineWidth=.97
         for(let l=-10;l<13;l+=3.93){g.beginPath();g.moveTo(-4,l);g.lineTo(3,l+4);g.stroke()}
         g.restore()
       }
     }
     grain(g,W,H,R,19)
   })
   return new T.MeshPhysicalMaterial({color:0xf9f9f4,roughness:.94,map,bumpMap:weave,bumpScale:.59,
      sheen:.56,sheenColor:new T.Color(0x475948),sheenRoughness:.95,side:T.DoubleSide,vertexColors:true})
 }
 return {rim:make(true),body:make(false)}
}

// The forearm slides inside an elliptical ribbed cuff. The outer sleeve is
// gathered behind the welt and again over the point of the elbow.
function panel(parent,material,fn,n,m){
 const cols=[],uv=[]
 const o=cloth(parent,material,(u,t)=>{
   const [x,y,z,U,V,c]=fn(u,t)
   cols.push(c,c,c);uv.push(U,V)
   return v(x,y,z)
 },n,m)
 const g=o.geometry
 g.setAttribute('color',new T.Float32BufferAttribute(cols,3))
 g.setAttribute('uv',new T.Float32BufferAttribute(uv,2))
 return o
}
export function sleeve(scene,k,materials){
 const fore=group(scene),upper=group(scene)
 fore.name='Forearm and folded ribbed cuff'
 upper.name='Shoulder and elbow'
 panel(fore,materials.rim,(u,t)=>{
   const a=u*TAU,h=TAU*32*u+.16*sin(TAU*t*2+a*4)
   // Fold the welt back inside the wrist. A short row of tighter stitches
   // follows the roll so that the sleeve has a visible thickness in profile.
   const welt=bell((t-.111)/.067),binding=bell((t-.154)/.029)
   const rib=(.00091*cos(h)+.000178*cos(h*2))*(.33+.67*S(.054,.25,t))
   const lip=.00235*welt+.00116*binding+.002*bell((t-.91)/.067)
   const inside=1-S(.008,.127,t)
   const w=.0353+.0085*t+lip+rib-.0135*inside
   const d=.0271+.0115*t+lip+rib-.0127*inside
   const warp=.00161*cos(3*a+.53)+.0012*sin(6*a-3*t)+.001*sin(2*a+.81)
   const z=.012+t*.074+warp+.0082*bell(t/.038)-.0031*welt+.00029*cos(2*h)*binding
   const shade=(.88+.128*cos(h))*(.36+.64*S(.028,.129,t))*(1-.29*S(.88,1,t))*(1+.095*binding)
   return [w*cos(a),d*sin(a)-.00065*welt,z,u*2,t,shade]
 },192,36)
 panel(fore,materials.body,(u,t)=>{
   const a=u*TAU,p=t+.021*sin(4*a+4*t)+.042*cos(a+2*t)+.02*sin(2*a+3*t)
   const ripple=(.0056*cos(38*p)+.002*cos(85*p+2*a))*(.25+.55*bell((p-.152)/.19)+.67*bell((p-.77)/.13))
   const fold=.0029*sin(6*a+1.8*sin(t*6))+.0017*cos(10*a+.82*sin(t*11))
   const pinch=.006*bell((p-.192)/.035)+.005*bell((p-.57)/.047)+.0055*bell((p-.743)/.039)
   let radius=.038+.019*S(.009,.114,t)+.009*S(.18,.66,t)+ripple+fold-pinch
   radius*=sqrt(max(.0001,1-S(.794,1,t)**1.44))
   const z=.077+.253*t+.004*sin(2*a+3*t)*S(.006,.18,t)
   return [radius*cos(a)+.011*k*t,(radius-.004*(1-t))*sin(a)-.009*t*t,z,
      3.5*u,2.51*t,.89+14*ripple-34*pinch-.39*bell((t-.009)/.044)]
 },68,64)
 panel(upper,materials.body,(u,t)=>{
   const a=u*TAU,p=t+.027*sin(3*a+4*t)+.019*sin(5*a-7*t)
   const fold=.0039*sin(5*a+t*8)+.0043*cos(38*p)+.0022*sin(83*p)
   const r=(.063+.012*t+fold)*sqrt(max(.0001,S(0,.186,t)*(1-S(.86,1,t))))
   return [r*cos(a),r*sin(a),.355*t-.067,3.7*u,3.53*t,.886+18*fold]
 },52,58)
 function set(wrist,rotation,elbow,shoulder){
   fore.visible=upper.visible=!!wrist
   if(!wrist)return
   const z=elbow.clone().sub(wrist),len=z.length()
   z.normalize()
   const axis=v(0,0,1).applyQuaternion(rotation)
   const correction=new T.Quaternion().setFromUnitVectors(axis,z)
   fore.position.copy(wrist);fore.quaternion.copy(correction).multiply(rotation)
   fore.scale.z=len/.259
   upper.position.copy(elbow);upper.position.y-=.006
   const upperDir=shoulder.clone().sub(elbow)
   upper.scale.z=upperDir.length()/.275
   upper.quaternion.setFromUnitVectors(v(0,0,1),upperDir.normalize())
 }
 return {fore,upper,set}
}
````

## src/lapHands.js

````js
import * as T from 'three'
import {v,smooth as S} from './atelier.js'

// Four contacts. A thumb bears on each velvet sleeve just above the braid,
// and the opposing index curls against the outside of the silk cuff.
const grip={
 fingers:[[-.018,.316,1.21,.646],[.057,.46,1.12,.71],[.105,.5,1.15,.69],[.17,.56,1.09,.62]],
 thumb:[-49,-18,-52,-57,-32,-77,-59,-44,-97,-.88,.27,.06],twist:.14
}
const startled={
 fingers:[[-.164,.05,.132,.064],[-.014,.013,.157,.058],[.098,.091,.179,.126],[.252,.171,.258,.17]],
 thumb:[-48,-14,-52,-63,-26,-70,-73,-34,-89,-.87,.46,.013],twist:0
}
export function lapHands(k,t,hero,from,cross,soft){
 const pose=(x,y,z,p,a,b,g)=>({
   p:v(k*x,y,z).multiplyScalar(.001),
   q:new T.Quaternion().setFromEuler(new T.Euler(p,k*a,k*b,'YXZ')),g
 })
 // The free hand moves first. The other has further to travel from the note.
 const ready=pose(194,648,3070,.031,.105,-.42,soft)
 const arrive=S(285.624,k>0?285.88:286.965,t)
 if(arrive<1)return cross(from,ready,arrive,k>0?.005:.043)
 const firm=pose(169,668,3109,-.07,.019,-.68,grip)
 const grasp=S(k>0?286.32:287.09,k>0?287.62:288.39,t)
 if(grasp<1)return cross(ready,firm,grasp,.017)
 // Let the wrist rock a few degrees about the line joining the loaded pads.
 // The outer fingers tense independently, without sliding either contact.
 const tense=S(288.53,290.13,t)-.3*S(291.17,292.8,t)+.53*S(295.033,295.19,t)
 const pressure=S(k>0?287.62:288.39,289.16,t)*(.64+.36*Math.sin(2.33*t+k*.91))
 const turn=k*(.031*pressure-.038*tense+.024*k*S(288.4,289.55,t))
 const a=v(k*.1005,.6648,3.0376),axis=v(k*.0087,-.024,-.034).normalize()
 const roll=new T.Quaternion().setFromAxisAngle(axis,turn)
 firm.p.sub(a).applyQuaternion(roll).add(a)
 firm.q.premultiply(roll)
 const gripFlex=.029*tense+.025*pressure
 firm.g={...grip,fingers:grip.fingers.map(([s,b,c,d],i)=>i?
   [s,b+gripFlex*(.32+i*.19),c+gripFlex,d+gripFlex*.54]:grip.fingers[0])}
 // The head has already turned when the hands let go. Uncurl the fingers
 // before the forearms recoil and the doll leaves the lap at 295.413.
 const beat=t-(k<0?295.237:295.269)
 const release=S(0,.139,beat),away=S(.007,.235,beat)
 if(beat<.139)firm.p.addScaledVector(hero.root.position.clone().sub(v(0,.592,3.069)),1-release)
 if(!release)return firm
 const recoil=k<0?pose(253,707,3144,.167,-.108,-.511,startled):pose(238,696,3127,.116,-.063,-.69,startled)
 const arm=cross(firm,recoil,release)
 arm.p=firm.p.clone().lerp(recoil.p,away)
 arm.p.y+=.012*Math.sin(Math.PI*away)
 return arm
}
````

## src/lastPose.js

````js
import {smooth as S,fade} from './atelier.js'
const PI=Math.PI
// Seconds after the latch releases. Also sampled by the ceramic fragments
// at the instant they detach so their flight can be evaluated at any time.
export function lastPose(u){
  const tw=S(.003,.151,u),whip=fade(u,.094,.154,.155,.238)
  const lock=fade(u,.149,.209,.236,.345)
  const rupture=.265*S(.074,.168,u)+.735*S(.183,.292,u)
  const bounce=fade(u,.206,.277,.279,.361)-.26*fade(u,.287,.335,.34,.404)
  const rush=S(.435,.663,u),heel=fade(u,.296,.419,.42,.504)
  return {heel,rush,pose:{floorSit:1,lap:1,headYaw:PI*tw+.154*whip-.049*lock+.081*heel-.062*rush,
    headPitch:-.548*tw+.117*lock-.118*bounce-.053*rush,
    roll:-.115*tw-.175*bounce+.132*heel+.232*rush,
    breakage:rupture,snap:bounce,
    hair:1.06*fade(u,.037,.166,.167,.304)-.37*fade(u,.194,.262,.263,.382)-.69*rush}}
}
````

## src/lining.js

````js
import * as T from 'three'
import {cloth,mat,mix,smooth as S,v} from './atelier.js'

const {abs,sin,cos,max,min,PI}=Math

// Dimensions in millimetres, in the local frame of the gift. Sample densely
// at the rolled hem so that it can be part of the sheet, including the turns.
function axis(half,n){
 const values=[]
 for(let i=-n;i<=n;i++)values.push((half-14)*i/n)
 for(let i=1;i<=28;i++){
  values.push(half-14+i*.5)
  values.unshift(-half+14-i*.5)
 }
 return values
}
function hem(x,z){
 const a=abs(x)-135,b=abs(z)-246
 const d=15-min(0,max(a,b))-Math.hypot(max(0,a),max(0,b))
 return [d,125+8*Math.sqrt(max(0,1-((d-5.5)/5.6)**2))+.76*cos(.178*z+.06*x)+.42*sin(.143*x-.026*z)]
}
function liningPoint(x,z){
 const [d,roll]=hem(x,z)
 if(d<=11)return v(x,roll,z).multiplyScalar(.001)
 const X=abs(x),Z=abs(z)
 const pleatX=sin(.143*z+.037*x+1.38*sin(.056*z+.017*x))*cos(.052*z+.014*x)+.38*sin(.269*z+.018*x)
 const pleatZ=sin(.111*x+.016*z+sin(.03*z))*cos(.072*x+.017*z)+.38*sin(.254*x+.04*z)
 const wrinkle=mix(pleatX,pleatZ,S(-40,40,Z-X-111))
 // Leave the centre flat under both cards, including a full cell beyond
 // each edge. Gathers start at the temples and the heels.
 const head=S(-23,-74,z),toe=S(115,193,z)
 const foot=toe*(53+6*S(193,238,z))
 const pillow=head*(4+19*S(48,115,X)+37*S(179,242,-z))
 const gather=S(112-31*max(head,toe),143,X)
 const border=1-(1-gather)*(1-S(229,251,Z))
 const p=mix(24+foot+pillow,125,border)
 const relief=(1-border)*(.95*head+4.8*toe)+16*border*(1-border)
 const y=mix(p+relief*(wrinkle+.4*sin(.08*z+.031*x)),roll,S(17,11,d))
 const fold=4*gather*(1-gather)*S(11,18,d)*(1-S(217,246,Z))
 return v(x-Math.sign(x)*4.8*pleatX*fold,y,z).multiplyScalar(.001)
}

// Each warp starts at the crest of the piping. Integrate its tangent along
// fixed-length segments. The inner bend unrolls first, then the cloth bends
// over the rail. Only the free length can droop down the outside of the box.
function leaf(p,tissue,side){
 const nx=40,nz=164
 const strip=cloth(p,tissue,()=>v(),nx,nz)
 strip.name='Lining · '+(side<0?'left':'right')
 strip.frustumCulled=false
 const pos=strip.geometry.attributes.position
 pos.setUsage(T.DynamicDrawUsage)
 const rows=Array.from({length:nz+1},(_,i)=>{
   const t=i/nz,z=-211+448*t
   const start=.092+(side>0?.031:0)+.121*S(-62,-211,z)+.019*sin(9*t)
   const length=113+3.2*sin(15*t+side)+2.1*sin(29*t)-13*S(85,36,abs(z+21))-14*S(-128,-182,z)
   const y0=hem(side*144.5,z)[1]+.12
   return {t,z,start,length,y0}
 })
 let prev
 return open=>{
   if(prev===open)return
   prev=open
   let n=0
   for(const {t,z,start,length,y0} of rows){
     const u=S(start,start+.563,open),swing=sin(PI*u)
     const flutter=.04*sin(53*t+side)+.022*sin(115*t)
     const step=length/nx
     let x=144.5,y=y0
     pos.setXYZ(n++,side*x*.001,y*.001,z*.001)
     for(let k=1;k<=nx;k++){
       const d=(k-.5)*step,s=d/length
       const release=S(.015,.42+.092*s,u)
       const drape=S(.32,.82+.18*s,u)
       const folded=-PI*.5*S(23,42,d)
       const hung=1.56*S(41,67,d)+1.04*S(66,111,d)
       const bias=flutter+.064*sin(37*t+side*5*s)+.043*cos(78*t-8*s)
       const wave=bias*(.45+.6*drape)+swing*(.184*sin(7*s+12*t-9*u)+.097*cos(19*t+s*4))
       const angle=folded*(1-release)+hung*drape+wave*S(27,76,d)
       x+=step*sin(angle)
       y+=step*cos(angle)
       pos.setXYZ(n++,side*x*.001,y*.001,(z+3.4*s*sin(4*s+side+.69*t))*.001)
     }
   }
   pos.needsUpdate=true
   strip.geometry.computeVertexNormals()
 }
}

export function linePresent(p,ivory,cambric){
 const xs=axis(150,45),zs=axis(261,76)
 const nx=xs.length-1,nz=zs.length-1
 const silk=cloth(p,ivory,(s,t)=>liningPoint(xs[Math.round(s*nx)],zs[Math.round(t*nz)]),nx,nz)
 silk.name='Lining · cushion'
 const tissue=mat(0xf0dcbd,.78,0,{bumpMap:cambric,bumpScale:.00032,side:T.DoubleSide})
 const left=leaf(p,tissue,-1),right=leaf(p,tissue,1)
 return open=>{left(open);right(open)}
}
````

## src/optics.js

````js
import * as T from 'three'
import film from './film.glsl'
import contact from './contact.glsl'
import {v,rng,add,mix,clamp,smooth as S,fade} from './atelier.js'
const vert='out vec2 st;void main(){st=uv; gl_Position=vec4(position.xy,0.,1.);}'
export function optics(renderer,camera){
 const hf=renderer.extensions.has('EXT_color_buffer_float'),type=hf?T.HalfFloatType:T.UnsignedByteType
 const main=new T.WebGLRenderTarget(4,4,{type,depthTexture:new T.DepthTexture(4,4,T.UnsignedIntType)})
 const small=()=>new T.WebGLRenderTarget(2,2,{type,depthBuffer:false})
 const a=small(),b=small(),aura=small(),haze=small(),shade=new T.WebGLRenderTarget(2,2,{type,format:T.RGFormat,depthBuffer:false})
 const screen=new T.Mesh(new T.PlaneGeometry(2,2)),cam=new T.Camera()
 screen.frustumCulled=false
 function pass(code,spec){
  let uniforms={};for(let key in spec)uniforms[key]={value:spec[key]}
  let m=new T.ShaderMaterial({glslVersion:T.GLSL3,uniforms,vertexShader:vert,fragmentShader:code,depthTest:false,depthWrite:false})
  return (rt,opt)=>{for(let k in opt)uniforms[k].value=opt[k];screen.material=m;renderer.setRenderTarget(rt);renderer.render(screen,cam)}
 }
 const bright=pass(`in vec2 st;out vec4 frag;uniform sampler2D img;uniform vec2 px;
 void main(){vec3 col=vec3(0);for(int j=0;j<2;j++)for(int i=0;i<2;i++){
 vec3 c=texture(img,st+(vec2(i,j)-.5)*px).rgb;float p=max(max(c.r,c.b),c.g);
 col+=min(c,vec3(14.))*smoothstep(1.08,3.2,p)*.25;}frag=vec4(col,1.);}`,{img:main.texture,px:null})
 const blur=pass(`in vec2 st;out vec4 frag;uniform sampler2D img;uniform vec2 dir;void main(){
 vec3 c=texture(img,st).rgb*.227027;
 for(int j=-1;j<=1;j+=2){c+=texture(img,st+float(j)*dir*1.384615).rgb*.316216;
 c+=texture(img,st+float(j)*dir*3.230769).rgb*.070270;}frag=vec4(c,1.);}`,{img:a.texture,dir:null})
 const trace=pass(contact,{depthMap:main.depthTexture,plane:null,tanFov:null})
 const finish=pass(film,{reflex:0,coneOrigin:null,coneAxis:null,spread:0,beauty:main.texture,depthMap:main.depthTexture,halo:a.texture,aureole:aura.texture,printGrade:0,jump:0,shadeMap:shade.texture,px:null,plane:null,travel:null,tanFov:null,fireScreen:null,lens:0,focus:2,aperture:1,black:0,exposure:1,torch:0,fire:1,clock:0,ao:1,scale:1,fadeEye:2,edge:0})
 let quality=1,screenSize,prev=null
 function size(q){
  quality=q
  let lim=[900,1920,2560,3840][q],sc=Math.min(lim/Math.max(1,innerWidth,innerHeight),q<2?devicePixelRatio:q==2?Math.max(1.25,devicePixelRatio):Infinity)
  let w=Math.max(1,Math.round(innerWidth*sc)),h=Math.max(1,Math.round(innerHeight*sc))
  renderer.setSize(w,h,false);camera.aspect=w/h
  let samples=q>=2?Math.min(4,renderer.capabilities.maxSamples):0
  if(samples!=main.samples){main.dispose();main.samples=samples}
  main.setSize(w,h)
  shade.setSize(Math.ceil(w*.5),Math.ceil(h*.5))
  let div=q===0?3:2
  for(let rt of [a,b])rt.setSize(Math.ceil(w/div),Math.ceil(h/div))
  // A broad, low-energy secondary image for halation around flame and hot metal.
  for(let rt of [aura,haze])rt.setSize(Math.ceil(w/10),Math.ceil(h/10))
  screenSize=[1/w,1/h];prev=null;return [w,h]
 }
 function render(scene,F){
  const t=F.time,begin=t>=245?t-245:t,dt=F.dt
  renderer.info.reset();renderer.setRenderTarget(main);renderer.render(scene,camera)
  const stats={calls:renderer.info.render.calls,triangles:renderer.info.render.triangles}
  bright(a,{px:[.5/a.width,.5/a.height]})
  const bSize=Math.min(1.27,Math.max(.68,main.height/970))
  blur(b,{img:a.texture,dir:[bSize/a.width,0]});blur(a,{img:b.texture,dir:[0,bSize/a.height]})
  blur(haze,{img:a.texture,dir:[1.77/aura.width,0]})
  blur(aura,{img:haze.texture,dir:[0,1.77/aura.height]})
  const fv=Math.tan(camera.fov*Math.PI/360)
  trace(shade,{plane:[camera.near,camera.far],tanFov:[fv*camera.aspect,fv]})
  const fc=v(-1.87,.72,-3.46).project(camera),back=fc.z>1||fc.z<0
  const p=camera.getWorldDirection(v()),shift=[0,0]
  if(prev&&dt>0&&dt<.08&&!F.lock&&!F.reduce){
   let motion=p.clone().sub(prev).applyQuaternion(camera.quaternion.clone().invert())
   shift[0]=clamp(motion.x*.13,-.004,.004);shift[1]=clamp(motion.y*.13,-.004,.004)
  }
  prev=p
  // A soft upper-lid reflex follows the whisper and the rush backwards.
  // The eye stays open for the reveal itself and throughout manual looks.
  const flinch=(F.reduce||F.manual)?0:
    .94*fade(t,168.904,169.014,169.032,169.202)+.82*fade(t,192.982,193.052,193.077,193.24)+
    .621*fade(t,215.38,215.456,215.487,215.683)
  finish(null,{reflex:flinch,coneOrigin:F.coneOrigin??v(),coneAxis:F.coneAxis??v(0,0,-1),spread:F.spread??.315,printGrade:fade(t,136,156,243.282,245),jump:S(295.019,295.225,t),px:screenSize,plane:[camera.near,camera.far],travel:shift,tanFov:[fv*camera.aspect,fv],fireScreen:back?[-2,-2]:[fc.x*.5+.5,fc.y*.5+.5],
   lens:12*(1-S(.45,3.9,begin)),focus:F.focus,aperture:F.manual?0:F.aperture,black:F.black,exposure:F.exposure,torch:F.torch,fire:F.fire,clock:t>=245?t-245:t,ao:quality===0?.53:.945,edge:main.samples>0?0:1,scale:main.height/850,fadeEye:mix(-.24,1.57,S(0,2.45,begin))})
  return stats
 }
 return {size,render,main,hf}
}
function probe(renderer){
 // Radiance from the room's window panes, sconces and dark oak ceiling.
 const pixels=new Uint16Array(256*128*4);const half=T.DataUtils.toHalfFloat
 for(let y=0,i=0;y<128;y++)for(let x=0;x<256;x++){
  const u=x/256,h=(y-64)/64,k=(h+.2)**2,side=Math.exp(-24*k)
  let lamp=Math.pow(Math.max(0,Math.sin(u*18.849)),24)*side*4
  const window=Math.abs(u-.53)<.094&&h<.54&&h>-.21&&x%7>0&&y%13>0?2.4:0
  pixels[i++]=half(.24+lamp+.44*window);pixels[i++]=half(.137+lamp*.57+.68*window);pixels[i++]=half(.088+lamp*.18+window);pixels[i++]=half(1)
 }
 const tx=new T.DataTexture(pixels,256,128,T.RGBAFormat,T.HalfFloatType);tx.mapping=T.EquirectangularReflectionMapping;tx.needsUpdate=true
 const gen=new T.PMREMGenerator(renderer),c=gen.fromEquirectangular(tx);gen.dispose();tx.dispose();return c.texture
}
export function lighting(scene,renderer){
 scene.background=new T.Color(0x090e1b);scene.environment=probe(renderer)
 const sky=add(scene,new T.HemisphereLight(0xffedd2,0xc09070,.45))
 const point=(c,x,y,z,d=6)=>add(scene,new T.PointLight(c,0,d,2),x,y,z)
 const moon=add(scene,new T.DirectionalLight(0x82aeff,.65),7,4.42,-3.37)
 scene.add(moon.target);moon.target.position.set(-.08,.36,.413)
 moon.castShadow=true
 Object.assign(moon.shadow.camera,{left:-4.88,right:4.88,top:4.22,bottom:-3.52,near:.6,far:16})
 moon.shadow.camera.updateProjectionMatrix()
 moon.shadow.mapSize.set(2048,2048);moon.shadow.bias=-.00018;moon.shadow.normalBias=.0034
 // Light escaping the hearth has its own low viewpoint. Timber, chair legs and hands
 // project across the floor independently of the overhead pool and the window.
 const coals=add(scene,new T.SpotLight(0xff863f,9,8.3,.96,.84,1.67),-1.86,.626,-3.102)
 scene.add(coals.target);coals.target.position.set(.26,.335,.6)
 coals.castShadow=true;coals.shadow.mapSize.set(1536,1536)
 coals.shadow.camera.near=.38;coals.shadow.bias=-.000052;coals.shadow.normalBias=.00245
 const fire=point(0xff9b54,-1.86,.51,-3.065,6.9),fir=point(0xffbc70,1.055,1.53,-.126,5.7),sconce=point(0xffc678,-2.4,3.22,1.12,5),meal=point(0xffc485,0,2.08,-6.28,5.5)
 const special=point(0xffdbab,0,0,0,3.2),bounce=point(0xfce8d5,0,0,0,2.15)
 const key=add(scene,new T.SpotLight(0xffca99,10,9,.99,.78,2),-1.912,2.93,.542)
 scene.add(key.target);key.target.position.set(.59,.12,.142)
 key.castShadow=true;key.shadow.mapSize.set(2048,2048);key.shadow.normalBias=.002;key.shadow.bias=-.00012;key.shadow.radius=2;key.shadow.camera.near=.52
 const torch=add(scene,new T.SpotLight(0xfff5dd,0,14,.315,.63,1.48))
 torch.castShadow=true;torch.shadow.mapSize.set(1536,1536);torch.shadow.normalBias=.002;torch.shadow.bias=-.00014;torch.shadow.camera.near=.018
 scene.add(torch.target);renderer.shadowMap.enabled=true;renderer.shadowMap.type=T.PCFSoftShadowMap
 renderer.shadowMap.autoUpdate=false
 const rand=rng(104),points=new Float32Array(1700*3)
 for(let i=0;i<points.length;){points[i++]=(rand()-.5)*6.7;points[i++]=rand()*4.6;points[i++]=rand()*7.1-3.4}
 let geom=new T.BufferGeometry();geom.setAttribute('position',new T.BufferAttribute(points,3))
 const dust=new T.Points(geom,new T.ShaderMaterial({glslVersion:T.GLSL3,transparent:true,depthWrite:false,uniforms:{t:{value:0},beam:{value:0},warm:{value:1},origin:{value:v()},aim:{value:v()},cone:{value:.315}},vertexShader:`out float alpha;uniform vec3 origin,aim;uniform float t,beam,warm,cone;void main(){vec3 p=position;p.x+=.062*sin(t*.46+p.z*7.);p.y+=.13*sin(t*.27+p.x*6.);vec4 mv=modelViewMatrix*vec4(p,1.);gl_Position=projectionMatrix*mv;
 float d=-mv.z;vec3 ray=mv.xyz-origin;
 float s=dot(aim,ray);
 float spot=(1.-smoothstep(.17,1.,length(ray-s*aim)/(.02+cone*max(0.,s))))*smoothstep(.02,.32,s);
 gl_PointSize=clamp((3.8+3.4*beam)/d,1.,7.);
 alpha=(warm*.082+beam*.58*spot)*smoothstep(.03,.75,d);}`,fragmentShader:`in float alpha;out vec4 frag;void main(){frag=vec4(1.,.85,.58,alpha*(1.-smoothstep(.0,.5,length(gl_PointCoord-.5))));}`}))
 scene.add(dust)
 // The four casters have different clocks. A hand needs the nearby key
 // immediately, but the distant window changes much more slowly.
 const shadowLights=[key,coals,moon,torch],lastShade=[-9,-9,-9,-9]
 let lastTorch=-1,lastLamp=false,slot=0
 function update(F){
  let {time:t,room,tree,stairs,dining,fire:heat,camera,quality:q}=F
  const flameT=t>=245?t-245:t
  let flick=1+Math.sin(6.6*flameT)*.052+Math.sin(13.21*flameT)*.034+Math.sin(27.34*flameT)*.018
  let upstairs=F.reveal, torchOn=F.torch
  const unease=fade(t,62.5,98,219,220),north=fade(t,136,166,214,220)
  const cloud=1-.28*fade(t,110,119,127,132)-.43*fade(t,180,183,192.12,194)
  const close=fade(t,55,58,98,101)+fade(t,129,131,169.6,171)+fade(t,274,277,297,298)
  sky.color.setHex(0xa9bde2)
  sky.intensity=.024+.108*room+.017*heat+.08*upstairs
  moon.intensity=(.215+.96*room+.19*upstairs-.17*torchOn)*cloud
  scene.environmentIntensity=.026+.142*room+.032*tree+.026*heat
  fire.intensity=3.86*flick*heat
  coals.position.y=.666+.021*Math.sin(flameT*1.42)+.007*Math.cos(flameT*3.61)
  coals.position.x=-1.856+.044*Math.cos(flameT*.73)+.013*Math.cos(flameT*2.822)
  coals.intensity=9.61*flick*heat*(1+.15*unease)
  fir.intensity=1.46*tree*(1-.39*unease)
  meal.intensity=3.99*dining;sconce.intensity=1.97*stairs
  key.intensity=7.08*room*(1-.56*unease)+.51*heat+2.37*upstairs
  // A warm edge on the cheek and a cool falloff on the far side. Keep the sockets dark.
  bounce.position.copy(camera.position).add(v(-.298,.085,-.044).applyQuaternion(camera.quaternion))
  bounce.color.setHex(t>153&&t<193?0xffb47f:0xffdbbc)
  bounce.intensity=close*(.093+.037*room+.082*north+.127*fade(t,61.2,73.11,89,99.79)+.061*fade(t,132,135,142,151))+.029*upstairs+.084*fade(t,243.05,243.2,243.244,243.268)
  if(t>=154&&t<=176.88){
   special.position.set(1.005,.176,.115);special.color.setHex(0xff9851)
   special.intensity=(.122+.065*fade(t,156.91,157.85,158.76,159.23))*flick*fade(t,154,156,169.06,170.746)
   const watch=fade(t,156.3,157.83,158.84,159.47)
   bounce.position.set(1.91,.341,.01)
   bounce.color.setHex(0x8cbbec)
   bounce.intensity=.011+.124*watch
  }
  else if(t>=180&&t<195){
    // Two blades of reflected light between the chair legs.
    const turn=S(185.17,186.93,t),away=S(190.39,192.37,t)
    special.position.set(-.467+.192*turn-.081*away,.182+.036*turn,-5.225-1.39*away)
    special.color.setHex(0xffbf8c)
    special.intensity=(.083+.058*away)*S(183.42,185.69,t)*(1-S(192.16,193.4,t))
    bounce.position.set(.667-.27*away,.378,-5.98-1.22*away)
    bounce.color.setHex(0x86b3ea)
    bounce.intensity=.312*fade(t,184.83,186.98,191.99,193.18)
  }
  else if(t>=195&&t<221){
    const reach=fade(t,204.31,205.15,209.44,212.32)
    special.position.copy(camera.position).add(v(-.27,.41,.08)).lerp(v(.463,2.88,2.781),reach)
    special.color.setHex(0xffdec3);special.intensity=upstairs*(.36+.67*reach)
    const near=fade(t,214.68,217.69,219.27,219.41)
    // Fireplace seen from below, the cold window clips one temple.
    const watch=S(217.6,217.84,t)
    special.position.lerp(v(-.113,1.103,3.681),watch)
    special.color.lerp(new T.Color(0xff813f),watch)
    special.intensity=mix(special.intensity,.035*upstairs,watch)
    bounce.position.lerp(v(.556,1.307,3.664),near)
    bounce.color.lerp(new T.Color(0x7faff4),near)
    bounce.intensity=mix(bounce.intensity,.103*upstairs,near)
    sky.intensity*=1-.71*near;scene.environmentIntensity*=1-.84*near
    const swallow=S(218.449,219.378,t)
    special.intensity*=1-.67*swallow
    bounce.intensity*=1-.55*swallow
    bounce.position.y-=.188*swallow
    key.intensity*=1-.97*near;moon.intensity*=1-.52*near
    sconce.intensity*=1-.72*near
  }else if(t>=236.15&&t<243.275){
    special.position.set(.366,3.35,1.35);special.color.setHex(0x9fb2d1);special.intensity=.881*fade(t,236.17,238.97,242.99,243.239)
  }
  else {special.position.set(-.466,.69,1.889+.252*S(270,273,t));special.color.setHex(0xffbb69);special.intensity=.107*room*flick}
  const rushing=1-S(242.93,243.24,t)
  torch.position.copy(camera.position).add(v(.132,-.104,-.08).multiplyScalar(rushing).applyQuaternion(camera.quaternion));torch.target.position.copy(camera.position).add(camera.getWorldDirection(v()).multiplyScalar(3))
  if(F.flashOrigin&&F.torch>.001){
    torch.position.copy(F.flashOrigin)
    torch.target.position.copy(F.flashAim)
    // Just enough spill from the table to pick out the nail and metal.
    bounce.position.copy(camera.position).add(v(-.04,.08,-.26).applyQuaternion(camera.quaternion))
    bounce.intensity=.031*F.torch
    bounce.color.setHex(0xe1daca)
    F.coneOrigin=F.flashOrigin.clone().applyMatrix4(camera.matrixWorldInverse)
    F.coneAxis=F.flashAim.clone().sub(F.flashOrigin).transformDirection(camera.matrixWorldInverse)
  }
  const beam=fade(t,234.73,238.52,243.13,243.28)
  const lowLamp=fade(t,52,67,157,158)*tree
  if(lowLamp>.0001){
   // Raking light from the lowest strand runs below the chair's armrests.
   torch.position.set(.967,.79,-.71)
   torch.target.position.set(-.151,.034,-.098)
   torch.color.setHex(0xffbd6f);torch.angle=.741;torch.penumbra=.86
   torch.intensity=1.926*lowLamp*flick
   torch.shadow.camera.near=.222;torch.shadow.bias=-.000102
  }else{
   torch.color.setHex(0xfff5dd);torch.angle=.315+beam*.111;torch.penumbra=.63+beam*.124
   torch.shadow.camera.near=.038;torch.shadow.bias=-.00012
   const closeLight=.61*fade(t,230.12,230.78,231.05,231.7)+.51*fade(t,231.61,232.31,235.34,236.3)
   torch.intensity=F.torch*(1-closeLight)*(.012+(14.4-4.6*beam)*Math.pow(rushing,1.48))
  }
  F.spread=Math.tan(torch.angle)
  if(t>295&&t<296){
    // The practicals fall behind her rising head. A narrow cold edge
    // catches the glaze, while fire rakes across the broken lower plate.
    const dark=S(295.014,295.168,t),step=S(295.225,295.535,t)
    sky.intensity*=1-.86*dark;fire.intensity*=1-.76*dark;coals.intensity*=1-.48*dark
    scene.environmentIntensity*=1-.7*dark
    key.intensity*=1-.76*dark;fir.intensity*=1-.84*dark;sconce.intensity*=1-.9*dark
    moon.intensity*=1+.19*dark
    special.position.set(.156,1.048,3.176+.121*step)
    special.color.setHex(0xa6ceff)
    special.intensity=.118*dark
    bounce.position.set(-.175,.651+.139*step,3.201+.106*step)
    bounce.color.setHex(0xff9354)
    bounce.intensity=.098-.05*dark
  }
  if(t>239&&t<243.28){
    // Let the beam pass behind the jaw. The hands occlude its centre.
    const rush=fade(t,242.71,243.156,243.25,243.276)
    bounce.position.lerp(camera.position.clone().add(v(.229,-.193,-.108).applyQuaternion(camera.quaternion)),rush)
    bounce.color.setHex(0x89a3c9)
    bounce.intensity=mix(bounce.intensity,.146,rush)
    const spill=fade(t,242.94,243.147,243.171,243.23)
    special.position.lerp(camera.position.clone().add(v(-.339,.036,-.227).applyQuaternion(camera.quaternion)),spill)
    special.color.lerp(new T.Color(0xded6c6),spill)
    special.intensity+=.249*spill
    torch.intensity*=(1-.26*rush)*(1-.37*fade(t,239.26,239.51,242.31,242.92))
    torch.color.lerp(new T.Color(0xc9d5e4),.62*fade(t,239,239.51,242.52,242.94))
  }
  const sh=F.torch>.005||t<0
  const active=t>8&&t<17||t>49&&t<124||t>129&&t<146||t>178&&t<220||t>=270
  const lower=lowLamp>.0001
  const change=F.seek||lastTorch!==sh||lastLamp!==lower||(!sh&&Math.abs(t-lastShade[0])>1)
  const interval=q>1?.032:q===1?.048:.08
  const cadence=[active?interval:.182,active?interval*1.47:.121,active?.126:.548,lower?interval*1.8:Infinity]
  for(let i=0;i<4;i++)shadowLights[i].shadow.autoUpdate=false
  let updated=false
  function updateDepth(i){
    shadowLights[i].shadow.autoUpdate=updated=true;lastShade[i]=t
  }
  if(change){
    for(let i=0;i<4;i++)updateDepth(i)
  }else if(sh)updateDepth(3)
  else{
    // Split independent shadow maps across consecutive frames. Select by
    // normalized age, including at low frame rates, to keep all sources live.
    let due=-1,score=.99
    for(let i=0;i<4;i++){
      const j=(slot+i)%4
      if(j===1&&heat<.001)continue
      let age=Math.abs(t-lastShade[j])/cadence[j]
      if(age>score){due=j;score=age}
    }
    if(due>=0){
      updateDepth(due);slot=(due+1)%4
    }
  }
  renderer.shadowMap.needsUpdate=updated
  lastTorch=sh;lastLamp=lower
  if(F.coneAxis){
    const u=dust.material.uniforms
    u.origin.value.copy(F.coneOrigin);u.aim.value.copy(F.coneAxis);u.cone.value=F.spread
  }
  dust.material.uniforms.t.value=flameT;dust.material.uniforms.beam.value=F.torch;dust.material.uniforms.warm.value=room
  dust.geometry.setDrawRange(0,[440,870,1500,1700][q])
 }
 return update
}
````

## src/present.js

````js
import * as T from 'three'
import {tiePresent} from './ribbon.js'
import {parcelPosition} from './footing.js'
import {linePresent} from './lining.js'
import {v,add,group,clamp,mat,mesh,block,ellipse,cyl,lathe,rod,tube,ring,gold,gold2,cloth,shade,paint,grain,makeCard,bake,rng,TAU,mix,fade,smooth as S} from './atelier.js'
function paper(){
 const map=paint(1024,1024,(c,w,h,R)=>{
 c.fillStyle='#20413c';c.fillRect(0,0,w,h)
 for(let j=-1;j<=9;j++)for(let i=-1;i<=8;i++){
 c.save();c.translate(i*128+(j%2)*64,j*128)
 c.strokeStyle='#ac995d';c.fillStyle='#e2c488';c.lineWidth=1.6
 for(let k=0;k<6;k++){
 c.rotate(Math.PI/3);c.beginPath();c.moveTo(0,0);c.lineTo(0,37);c.moveTo(-8,18);c.lineTo(0,26);c.lineTo(8,18);c.moveTo(-5,10);c.lineTo(0,15);c.lineTo(5,10);c.stroke();c.beginPath();c.arc(0,42,2.2,0,TAU);c.fill()}
 c.fillRect(62,-2,4,4);c.restore()}
 for(let i=0;i<4;i++){
  c.save();c.translate(512,512);c.rotate(i*Math.PI/2);c.translate(-512,-512)
  c.strokeStyle='#9b834b';c.fillStyle='#bc9a57';c.lineWidth=1.25
  for(let edge of [23,30]){
   c.beginPath();c.moveTo(1024-76,edge);c.lineTo(76,edge);c.bezierCurveTo(46,edge,edge,40,edge,76);c.lineTo(edge,948);c.stroke()
  }
  c.beginPath();c.moveTo(34,34);c.bezierCurveTo(48,66,63,61,69,91);c.bezierCurveTo(76,131,24,92,56,80);c.stroke()
  c.beginPath();c.moveTo(52,51);c.bezierCurveTo(80,69,137,79,100,46);c.bezierCurveTo(83,33,76,61,92,59);c.stroke()
  for(let j=0;j<5;j++){c.beginPath();c.arc(43+j*10,43+j*10,3.2-.27*j,0,TAU);c.fill()}
  for(let n=0;n<850;n++){c.globalAlpha=R()*.3;c.fillStyle=R()<.44?'#b79f76':'#143833';c.fillRect(R()*1024,R()*1024,R()*3,1)}
  c.restore()
 }
 grain(c,w,h,R,19)})
 const m=mat(0xffffff,.55,.096,{map,bumpMap:map,bumpScale:.00088})
 m.onBeforeCompile=shader=>{
   shader.fragmentShader=shader.fragmentShader.replace('#include <roughnessmap_fragment>','#include <roughnessmap_fragment>\n float giltInk=smoothstep(.085,.325,diffuseColor.r);roughnessFactor=mix(roughnessFactor,.275,giltInk);').replace('#include <metalnessmap_fragment>','#include <metalnessmap_fragment>\n metalnessFactor=mix(metalnessFactor,.76,giltInk);')
 }
 return m
}
// Contact shading belongs to the supporting surface. Keep it off the satin
// and crop the original gradients at the edge of the rug or flat tabletop.
function footprint(scene,w,d,opacity){
 const o=shade(scene,0,0,0,w,d,opacity)
 o.name='Present contact'
 o.material.polygonOffset=false
 const {position,uv}=o.geometry.attributes
 o.geometry.computeBoundingSphere()
 return ({x,y,z},table)=>{
  const lift=y-(table?.46:.012)
  o.material.opacity=opacity*(1-S(.001,.118,lift))
  o.visible=o.material.opacity>0
  const plane=(table?.46:.0101)+.00045
  if(!o.visible||o.position.x===x&&o.position.z===z&&o.position.y===plane)return
  o.position.set(x,plane,z)
  const right=Math.min(w/2,(table?.626:2.24)-x)
  const rear=table?Math.min(d/2,z-1.643):d/2
  const front=table?Math.min(d/2,2.277-z):d/2
  for(let i=0;i<4;i++){
   const u=i%2?right:-w/2,v=i<2?rear:-front
   position.setXY(i,u,v)
   uv.setXY(i,.5+u/w,.5+v/d)
  }
  position.needsUpdate=uv.needsUpdate=true
 }
}
export function createPresent(scene){
 // The hinge pin sits below and behind the rear skirt. Its whole rim
 // clears the box as it rotates, including at the two rear corners.
 const p=group(scene),A=group(p),base=group(A),lid=group(p,0,.137,-.288),top=group(lid,0,.043,.288)
 const W=.326,D=.55,wrap=paper(),inside=mat(0xc99f71,.57),ivory=new T.MeshPhysicalMaterial({color:0xeacfa7,roughness:.42,sheen:.84,sheenColor:new T.Color(0xffe7d5),side:T.DoubleSide})
 // Recess the inner board into the walls. Its faces previously coincided
 // with the printed paper along the entire bottom 10 mm of each side.
 block(base,inside,0,.009,0,W-.006,.018,D-.006,.004)
 for(let a of [-1,1]){
 block(base,wrap,a*(W/2-.005),.092,0,.01,.18,D,.002)
 block(base,inside,a*(W/2-.011),.091,0,.002,.177,D-.02)
 block(base,wrap,0,.092,a*(D/2-.005),W-.019,.18,.01,.002)
 block(base,inside,0,.09,a*(D/2-.011),W-.02,.178,.003)
 block(base,gold2,a*(W/2-.005),.182,0,.01,.001,D)
 block(base,gold2,0,.182,a*(D/2-.005),W,.001,.01)
 for(let y of [.024,.031,.134]){block(base,gold2,a*(W/2+.0001),y,0,.001,.0014,D);block(base,gold2,0,y,a*(D/2+.0001),W,.0014,.001)}
 }
 // A gathered liner under tension. Short seams follow the sides of the box
 // and bunch around the head and shoes rather than radiating from one point.
 const cambric=paint(512,512,(g,w,h,R)=>{
  g.fillStyle='#ebe5dc';g.fillRect(0,0,w,h)
  for(let j=0;j<h;j+=2){g.fillStyle='#b6a69038';g.fillRect(0,j,w,1)}
  for(let i=0;i<w;i+=4){g.fillStyle='#fffbee61';g.fillRect(i,0,1,h)}
  grain(g,w,h,R,13)
 },4)
 ivory.bumpMap=cambric;ivory.bumpScale=.00026;ivory.roughness=.487
 ivory.anisotropy=.37
 const unfold=linePresent(p,ivory,cambric)
 const broad=footprint(scene,.66,.98,.82),tight=footprint(scene,.46,.72,.75)
 // The doll rests on a wrinkled lining. Apply its soft occlusion on those
 // folds directly so a flat shadow card cannot cut through the silk.
 const weight={value:0}
 ivory.onBeforeCompile=shader=>{
  shader.uniforms.uWeight=weight
  shader.vertexShader='varying vec2 vLining;\n'+shader.vertexShader.replace('#include <begin_vertex>','#include <begin_vertex>\n vLining=position.xz/vec2(.1325,.246);')
  shader.fragmentShader='varying vec2 vLining;uniform float uWeight;\n'+shader.fragmentShader.replace('#include <opaque_fragment>','outgoingLight*=1.-uWeight*(1.-smoothstep(0.,1.,length(vLining)));\n #include <opaque_fragment>')
 }
 block(top,wrap,0,.014,0,W+.017,.013,D+.016,.003)
 block(top,inside,0,.0053,0,W+.009,.0044,D+.009,.0015)
 // Three knuckles per hinge. Leave gaps between the moving centre barrel
 // and the two fixed cheeks rather than rotating a strip through a block.
 for(const x of [-.104,.104]){
  for(const side of [-1,1]){
   const at=x+.017*side
   block(base,gold,at,.132,-.282,.009,.012,.014,.001)
   cyl(base,gold2,at,.137,-.288,.0045,.011,.0045,20).rotation.z=Math.PI/2
  }
  block(top,gold,x,-.033,-.285,.020,.021,.004,.001)
  cyl(top,gold2,x,-.043,-.288,.0045,.022,.0045,20).rotation.z=Math.PI/2
 }
 for(let a of [-1,1]){
  // The long skirts end inside the short ones, leaving a single exposed
  // wrap face at each corner even in the underside view of the open lid.
  block(top,wrap,(W/2+.006)*a,-.01,0,.007,.056,D+.007,.0015)
  block(top,wrap,0,-.01,a*(D/2+.006),W+.019,.056,.007,.0015)
  for(let y of [-.032,.011]){block(top,gold,(W/2+.010)*a,y,0,.001,.0017,D+.016);block(top,gold,0,y,(D/2+.010)*a,W+.019,.0017,.001)}
  block(top,gold2,a*(W/2-.003),.021,0,.0015,.0006,D)
  block(top,gold2,0,.021,a*(D/2-.003),W,.0006,.0015)
 }
 const silks=tiePresent(p,top),{pt,ptL,draw:tie}=silks
 const tag=makeCard(scene,.234,['To my dearest friend.','Merry Christmas.'],'— Unaria')
 const note=makeCard(scene,.216,['I’m already sitting','on your lap.'])
 const rule=makeCard(scene,.208,['Eleanor loves playing','hide-and-seek.'])
 bake(base)
 const edge=add(top,new T.Object3D(),0,-.018,.282)
 function update(F){
 const t=F.time,last=t>=270
 // Cross the music box at the top of the lift before lowering the
 // parcel onto the raised brass inlay of the tea table.
 const u=parcelPosition(t,p.position)
 p.rotation.set(-Math.sin(Math.PI*u)*.23,Math.sin(Math.PI*u)*.24,.045*Math.sin(Math.PI*2*u))
 const shut=t>=245&&t<270
 // The hinge first sticks, then swings past the fingers and settles under its own weight.
 const a=clamp((t-64.03)/1.62),b=clamp((t-65.65)/1.33)
 const o=shut?0:last?S(277.29,280.23,t):.39*a*a*(1.22-.22*a)+.61*b*(.938+1.124*b-1.062*b*b)
 const pull=shut?0:last?S(275.83,277.39,t):S(60.52,63.814,t)
 tie(shut?0:t,last,F)
 const carried=!last&&t>=89&&t<245
 if(carried){let b=S(92.63,95.67,t);p.position.x+=b*.63;p.position.z+=b*.16}
 broad(p.position,u>.5);tight(p.position,u>.5)
 lid.rotation.x=-o*2.46-.014*Math.sin(o*7*Math.PI)*(1-o)+.033*Math.sin(b*Math.PI*3)*b**6*(last?0:1)
 unfold(o)
 // Keep all three sheets independent of the lid. The overhanging corner
 // leaves room for the index pad below the card. The other fingers clear
 // the rim before the wrist rolls the print towards the viewer.
 const read=S(56.61,58.28,t),away=S(59.345,60.032,t),fall=S(59.896,60.52,t)
 const cardOut=read*(1-away)
 tag.visible=true
 tag.position.set(1.39-.100+.119*S(57.06,58.28,t)-.422*away-.194*fall,
   .2143+.215*S(56.61,58.11,t)-.117*away-.3011*fall,
   .695+.023*read-.048*away-.252*fall)
 tag.rotation.set(.55*S(57.04,58.2,t)-.29*away-.26*fall+.089*Math.sin(2*Math.PI*fall),
   -.212+.198*read+.116*away-.29*fall,.05*Math.sin(Math.PI*read)-.086*Math.sin(Math.PI*fall),'YXZ')
 // On the false awakening the parcel is intact again. Nobody takes the
 // tag off this time. Keep the dedication pinned to the outside face.
 if(t>=245){
   top.localToWorld(tag.position.set(-.100,.0223,.145))
   top.getWorldQuaternion(tag.quaternion)
   tag.rotateY(-.212)
 }
 // The instruction sheet is under the gown, on the flat section of
 // the lining. Lift it clear before it drifts out on the far side.
 rule.visible=t>=63.08&&t<245
 weight.value=.45*fade(t,63.08,64.04,72,73.18)
 if(rule.visible){
  const rise=S(92.03,92.59,t),travel=S(92.41,96.27,t),land=S(95.05,96.49,t)
  const slip=S(118.66,119.88,t),catchEdge=S(119.92,120.44,t),lift=S(120.48,121.55,t),set=S(121.67,123.07,t)
  const wave=Math.sin(Math.PI*travel),edge=.761*catchEdge*(1-lift)
  const flutter=Math.sin(Math.PI*slip)
  rule.position.set(1.39-2.195*travel-.116*slip+.154*lift-.129*set,
    .037+.269*rise+.092*wave-.2948*land+.058*flutter+.104*Math.sin(edge)+.234*lift-.234*set,
    .596-.46*wave-.053*travel+.241*slip-.060*lift+.151*set)
  rule.rotation.set(.21*wave*Math.sin(16*travel)+.28*flutter+.552*lift-.552*set,
    1.816*travel+.285*slip-.11*lift+.247*set,
    wave*.282*Math.cos(12*travel)-.233*flutter-edge-.135*lift+.135*set,'YXZ')
 }
 // After the bow releases itself the last note rises to meet the hand.
 // On release it falls between the table and knees, short of the lap.
 note.visible=last&&o>0
 const rise=S(279.08,279.956,t),n=S(280.1,281.8,t),drop=S(285.385,286.81,t)
 const curl=Math.sin(drop*Math.PI)
 note.position.set(-.045*n+.13*drop,.487+.293*rise+.125*n-.8938*drop+.117*curl*drop,
   2.029+.078*rise+.429*n+.046*drop)
 note.rotation.set(.19*rise+.72*n-.91*drop+2.75*curl,.025*rise-.09*n+3*drop,-.04*n+.04*drop+1.5*curl,'YXZ')
 return {o,pull,cardOut}
 }
 return {p,lid,tag,note,rule,edge,pt,ptL,cloth:silks,update}
}
````

## src/ribbon.js

````js
import * as T from 'three'
import {group,mesh,block,add,paint,grain,clamp,smooth as S} from './atelier.js'

// Satin cut on the straight grain. U follows the warp all the way from under the
// box to the V-shaped free end. The metallic selvedge travels with the material.
function satin(keeper=false){
 const weave=paint(1024,256,(g,w,h,R)=>{
  g.fillStyle='#a3132c';g.fillRect(0,0,w,h)
  for(let j=0;j<256;j++){
   let val=9*Math.sin(j*.056)+5*Math.sin(j*.41)+7*R()
   g.fillStyle='rgb('+Math.round(136+val)+','+(14+Math.floor(val*.34))+','+Math.round(35+val*.55)+')'
   g.fillRect(0,j,w,1)
  }
  for(let i=0;i<w;i+=2){
   g.fillStyle=i%6?'#ffb8a918':'#17000a33';g.fillRect(i,0,1,h)
  }
  for(let j of [0,1]){
   g.save();if(j){g.translate(0,h);g.scale(1,-1)}
   for(let [y,k,c] of [[0,2,'#5d0b25'],[2,4,'#ba5e41'],[8,3,'#f1c475'],[13,1.5,'#dd974e'],[17,1,'#d46346']]){
    g.fillStyle=c;g.fillRect(0,y,w,k)
   }
   for(let x=0;x<w;x+=4){g.fillStyle='#43170f88';g.fillRect(x,2,1.4,8);g.fillStyle='#ffe4ad';g.fillRect(x+1,8,1.7,1.4)}
   g.restore()
  }
  if(keeper){
   // Gilt embroidery matching the gold snowflakes in the wrapping paper.
   g.save()
   g.translate(w/2,h/2)
   g.scale(w/200,h/27)
   g.strokeStyle='#ffc96a';g.lineWidth=.62
   for(const d of [-10.8,10.8]){
    g.beginPath();g.moveTo(-98,d);g.lineTo(98,d);g.stroke()
   }
   for(const x of [-26,0,26]){
    g.save();g.translate(x,0)
    if(x)g.scale(.57,.57)
    g.fillStyle='#ffe3a3'
    for(let i=0;i<6;i++){
     g.rotate(Math.PI/3);g.beginPath()
     g.moveTo(0,0);g.lineTo(0,8.2)
     g.moveTo(-2.4,5.9);g.lineTo(0,3.9);g.lineTo(2.4,5.9)
     g.stroke();g.beginPath();g.arc(0,8.2,.7,0,2*Math.PI);g.fill()
    }
    g.restore()
   }
   g.restore()
  }
  grain(g,w,h,R,14)
 })
 weave.anisotropy=8
 const thread=paint(512,128,(c,w,h,R)=>{
  c.fillStyle='#bdbdbd';c.fillRect(0,0,w,h)
  for(let y=0;y<h;y++){c.fillStyle='rgb('+(y%3?158:193)+',160,160)';c.fillRect(0,y,w,1)}
  for(let x=0;x<w;x+=4){c.fillStyle='#56565666';c.fillRect(x,0,1,h)}
  grain(c,w,h,R,9)
 })
 thread.anisotropy=4
 return new T.MeshPhysicalMaterial({map:weave,color:0xfde6eb,roughness:.386,metalness:.126,sheen:1,
   sheenRoughness:.436,sheenColor:0xed6f7a,anisotropy:.79,anisotropyRotation:.15,bumpMap:thread,bumpScale:.00028,
   side:T.DoubleSide})
}

import {across,stride,loom} from './silkPhysics.js'

// Reconstruct the ruled surface at higher visual resolution without moving
// the constrained node at the pinch. Tangents and selvedges follow the warp.
function spline(a,b,c,d,u){return b+.5*u*(c-a+u*(2*a-5*b+4*c-d+u*(-a+3*b-3*c+d)))}
function fabric(root,silk,F,pt){
 const V=16,U=(F.rows-1)*3,geo=new T.PlaneGeometry(1,1,V,U)
 const {position,uv}=geo.attributes,strip=mesh(root,geo,silk)
 const colors=new T.BufferAttribute(new Float32Array(position.count*3),3)
 geo.setAttribute('color',colors)
 colors.setUsage(T.DynamicDrawUsage)
 strip.name='Satin '+(pt?(F.k<0?'left':'right'):'cinch')
 strip.frustumCulled=false
 const wide=new Float32Array((V+1)*F.rows*3)
 const len=(V+1)*3
 const stations=[]
 for(let i=0;i<=U;i++)for(let j=0;j<=V;j++){
   const slot=i*(V+1)+j
   let tail=pt?S(U-9,U,i)*(1-Math.abs(j/V*2-1))*1.48:0
   const d=i/3-tail,b=Math.floor(d)
   const B=b*len+j*3,lo=j*3,hi=lo+(F.rows-1)*len
   stations.push([Math.max(lo,B-len),B,Math.min(hi,B+len),Math.min(hi,B+2*len),d-b])
   uv.setXY(slot,pt?d*F.step/206:d/(F.rows-1),j/V)
 }
 position.setUsage(T.DynamicDrawUsage)
 function update(data,t,last){
   const touch=!last&&pt?S(60.298,60.542,t)*(1-S(F.k>0?62.90:62.953,F.k>0?62.984:63.037,t)):0
   const tuck=1-S(1.72,2.12,last?(t-275.83)*2.29:t-60.52)
   const base=F.begin*3
   for(let i=0;i<F.rows;i++){
     const h=base+i*stride
     for(let j=0;j<=V;j++){
       let y=j*(across-1)/V,a=Math.floor(y)
       const B=h+a*3,A=Math.max(h,B-3),C=Math.min(h+stride-3,B+3),D=Math.min(h+stride-3,B+6)
       for(let c=0;c<3;c++)
         wide[i*len+j*3+c]=spline(data[A+c],data[B+c],data[C+c],data[D+c],y-a)
     }
   }
   for(let i=0;i<stations.length;i++){
     const [A,B,C,D,u]=stations[i]
     const out=position.array,k=i*3
     for(let c=0;c<3;c++)out[k+c]=.001*spline(wide[A+c],wide[B+c],wide[C+c],wide[D+c],u)
     // The cubic interpolation can overhang the convex collision shell.
     // Apply the same rounded lip to the render vertices between nodes.
     const abs=Math.abs(out[k]),side=out[k]<0?-1:1
     const y=out[k+1],limit=.1658+.0111*S(-.077,-.061,y)
     if(pt&&abs<limit&&y<.00245){
       if(.00245-y<limit-abs)out[k+1]=.00245
       else out[k]=side*limit
     }
     if(out[k+1]<-.1988)out[k+1]=-.1988
     // Fine contact occlusion below a fingertip and inside the folded plies.
     const dist=(uv.getX(i)*206-F.grip*F.step),z=(uv.getY(i)-.5)*F.span
     const shadow=touch?.48*touch*Math.exp(-dist*dist/135-z*z/108):0
     const buried=pt?tuck*(1-S(.008,.043,abs))*.59:0
     const light=1-shadow-buried
     colors.setXYZ(i,light,light-.09*shadow,light-.046*shadow)
   }
   colors.needsUpdate=position.needsUpdate=true
   geo.computeVertexNormals()
   if(pt)pt.position.fromArray(data,base+stride*F.grip+(across>>1)*3).multiplyScalar(.001)
 }
 return update
}
export function tiePresent(p,top){
 const surface=group(p,0,.201,-.051)
 // The keeper is stitched to the wrapping paper on the lid. The two long
 // ends slide through this sleeve, then stay anchored under the box.
 const keeper=group(top,0,.021,-.051)
 const silk=satin(),pt=add(surface,new T.Object3D()),ptL=add(surface,new T.Object3D())
 const regular=loom(),table=loom(true)
 const underside=silk.clone();silk.vertexColors=true
 const pieces=regular.strips.map((F,i)=>fabric(i===2?keeper:surface,i===2?satin(true):silk,F,[ptL,pt,null][i]))
 block(p,underside,0,.0014,-.051,.333,.0014,.036)
 let current=null,clock=-1,live=null
 const rise={[-1]:0,1:0}
 function draw(t,last,F={}){
   const sim=last?table:regular
   const elapsed=last?clamp(t-275.83,0,2.82):clamp(t-60.52,0,4.15)
   if(live&&(last||t<60.52||elapsed<clock||F.seek&&F.dt===0&&elapsed!==clock)){
     live=null;rise[-1]=rise[1]=0;current=null
   }
   if(!last&&!live&&t>=60.52&&elapsed<2.34&&F.drag)live=regular.fork(elapsed)
   if(sim===current&&elapsed===clock&&(!live||elapsed>=4.15)&&!(t>=60.295&&t<60.53))return
   current=sim;clock=elapsed
   const data=live?live.move(elapsed,F.dt||0,F.drag):sim.sample(elapsed)
   if(live){rise[-1]=live.rise[-1];rise[1]=live.rise[1]}
   for(const update of pieces)update(data,t,last)
 }
 draw(0,false)
 return {pt,ptL,draw,regular,table,rise}
}
````

## src/room.js

````js
import * as T from 'three'
import {palette} from './roomPalette.js'
import {joinery} from './roomJoinery.js'
import {buildHall,buildStairs} from './roomHall.js'
import {coffeeTable,rockingChair,seating,dining} from './roomFurniture.js'
import {buildMantel} from './roomMantel.js'
import {hearthFire} from './roomFire.js'
import {dressing} from './roomDetails.js'

export function createRoom(){
  const root=new T.Group(),occluders=[],materials=palette()
  root.name='The Christmas parlour'
  const join=joinery(root,materials,occluders)
  buildHall(join)
  buildStairs(join)
  seating(join)
  coffeeTable(join)
  const rocker=rockingChair(join,root)
  dining(join)
  const photograph=buildMantel(join,root)
  dressing(join,materials)
  join.section()
  const flame=hearthFire(root)
  const candles=new T.PointLight(0xffb866,.48,2.64,2)
  candles.position.set(-1.94,1.85,-3.05);candles.name='Candlelight above the fireplace'
  const lamp=new T.PointLight(0xffbb6a,2.05,4.5,2)
  lamp.position.set(-1.86,1.14,2.96);lamp.name='Parlour lamp'
  root.add(lamp,candles)
  const anchors={
    seat:rocker.seat,photo:new T.Vector3(-1.87,1.585,-3.298),
    fire:new T.Vector3(-1.87,.38,-3.52),table:new T.Vector3(0,.46,1.96),
    dining:new T.Vector3(0,.779,-6.35)
  }
  function update({time=0,fire=1,dining=1,stairs=1,room=1,photoChanged=false,rock=0}={}){
    const hearthTime=time>=245?time-245:time
    const flick=.97+.023*Math.sin(hearthTime*11.8)+.014*Math.sin(hearthTime*5.8)
    photograph(photoChanged)
    flame(hearthTime,fire)
    rocker.tilt(rock)
    rocker.seat.updateWorldMatrix(true,false)
    materials.room.emissiveIntensity=3.57*room*flick
    materials.room.visible=room>.008
    materials.dining.visible=dining>.008
    materials.fire.emissive.setRGB(1,.103,.012)
    materials.fire.emissiveIntensity=1.86*fire*flick
    materials.dining.emissiveIntensity=3.12*dining*flick
    materials.stairs.emissiveIntensity=1.33*stairs
    candles.intensity=.48*room*flick
    lamp.intensity=2.05*stairs
  }
  root.updateMatrixWorld(true);update()
  return {root,anchors,occluders,update}
}
````

## src/roomDetails.js

````js
import * as T from 'three'
import {PI,TAU,oak,walnut,umber,gilt,cream,wine} from './roomJoinery.js'
import {randomStream} from './roomPalette.js'

// No photography or stock textures. The varnished landscape above the sofa is
// painted once on a small canvas in layers of sky, hills, firs and reflected light.
function nocturne(){
  const canvas=document.createElement('canvas')
  canvas.width=1152;canvas.height=512
  const c=canvas.getContext('2d',{willReadFrequently:true}),r=randomStream(7285)
  function wash(y0,y1,...cols){
    const g=c.createLinearGradient(0,y0,0,y1)
    cols.forEach((col,i)=>g.addColorStop(i/(cols.length-1),col))
    return g
  }
  function dab(x,y,w,h,col){
    c.fillStyle=col;c.fillRect(x,y,w,h)
  }
  function polygon(col,...pts){
    c.fillStyle=col;c.beginPath();c.moveTo(pts[0],pts[1])
    for(let j=2;j<pts.length;j+=2)c.lineTo(pts[j],pts[j+1])
    c.closePath();c.fill()
  }
  dab(0,0,1152,512,wash(0,343,'#102334','#264668','#708ba4','#e3b688','#fdce9a'))
  const moon=c.createRadialGradient(747,122,22,747,122,203)
  moon.addColorStop(0,'rgba(255,216,147,.94)')
  moon.addColorStop(.38,'rgba(255,226,174,.27)')
  moon.addColorStop(1,'rgba(255,235,189,0)')
  dab(0,0,1152,382,moon)
  c.beginPath();c.arc(747,122,29,0,TAU);c.fillStyle='#fff2ca';c.fill()
  for(let j=0;j<1600;j++){
    const y=r()*275,x=r()*1152
    c.globalAlpha=.066*r()
    dab(x,y,r()*108,r()*9,'#ecd4bd')
  }
  for(let j=0;j<146;j++){
    c.globalAlpha=.74*r();dab(1152*r(),174*r(),1.8,1.8,'#fff8cd')
  }
  c.globalAlpha=1
  for(let j=0;j<3;j++){
    const col=['#627589','#48596a','#253948'][j],y0=210+j*50
    for(let x=0;x<1152;x++){
      const y=y0+47*Math.sin(x*.009-j*.61)+11*Math.cos(x*.026+j*.82)+7*Math.sin(x*.057)+r()*9
      dab(x,y,1,419-y,col)
      if(r()<.85)dab(x,y,1,2+r()*17,'#8e9fa8')
    }
  }
  function fir(x,y,h,col){
    dab(x-h*.012,y,h*.025,-h,col)
    for(let j=0;j<23;j++){
      let v=j/23,top=y-h+v*.84*h
      for(let s of [-1,1]){
        let w=(.041+.163*v)*h*(.54+r()*.59)*s
        polygon(col,x,top,x+w,top+h*(.06+r()*.11),x,top+h*.17)
        if(r()<.47)polygon('#80909b',x,top,x+w,top+h*.121,x,top+h*.047)
      }
    }
  }
  for(let j=0;j<223;j++)fir(1152*r(),387+r()*13,38+r()*118,r()>.5?'#21303a':'#263d4d')
  dab(0,361,1152,151,wash(361,512,'#78919a','#374d62','#172c42'))
  for(let j=0;j<2200;j++){
    c.globalAlpha=.39*r()
    let y=362+r()*150,x=1152*r()
    dab(x,y,r()*45,1+r()*2,x>665&&x<802?'#f0cb89':r()>.5?'#9baeba':'#182834')
  }
  c.globalAlpha=1
  polygon('#abb7bf',0,373,555,355,911,357,1152,339,1152,406,847,382,492,375,231,394,111,485,0,487)
  function lodge(x,y,s) {
    c.save();c.translate(x,y);c.scale(s,s)
    dab(-86,-68,173,69,'#4e3730')
    dab(33,-128,14,73,'#352928')
    polygon('#232839',-109,-58,-56,-112,56,-112,103,-58)
    polygon('#d8dfdb',-105,-62,-56,-116,56,-116,100,-62,55,-83,-48,-83)
    polygon('#604131',-87,-62,-55,-106,-17,-62,-17,0,-87,0)
    for(let i=0;i<4;i++){
      let x=-71+i*41
      const g=c.createRadialGradient(x,-36,0,x,-36,28)
      g.addColorStop(0,'#ffb74a');g.addColorStop(1,'rgba(255,169,69,0)')
      dab(x-28,-65,56,56,g)
      dab(x-4,-45,14,21,'#fed78d');dab(x+2,-45,2,21,'#7d5136');dab(x-4,-35,14,2,'#76412c')
      for(let j=0;j<26;j++){
        c.globalAlpha=.08+r()*.36
        dab(x+18*(r()-.5),14+j*3.6,4+r()*17,1+r()*2,'#f5ac5c')
      }
      c.globalAlpha=1
    }
    c.restore()
  }
  lodge(826,363,.58);lodge(497,364,.94)
  for(let j=0;j<12;j++)fir(337*r(),398+r()*68,109+r()*304,'#12242e')
  for(let j=0;j<12;j++)fir(944+r()*209,395+r()*82,113+r()*333,'#122531')
  polygon('#82929b',0,428,118,437,237,475,484,495,597,512,0,512)
  const im=c.getImageData(0,0,1152,512),d=im.data
  for(let y=0,i=0;y<512;y++)for(let x=0;x<1152;x++,i+=4){
    let n=31*(r()-.5)+4*Math.sin(x*2.6)+5*Math.sin(y*2.6)
    d[i]+=n;d[i+1]+=n;d[i+2]+=n
  }
  c.putImageData(im,0,0)
  const t=new T.CanvasTexture(canvas);t.colorSpace=T.SRGBColorSpace;t.anisotropy=4
  return t
}

export function dressing(J,materials){
  const {at,section,insert,box,block,ball,pin,rod,ring,lathe,cord,panel,shadow,finial,seam,rand}=J
  section('Drawing room • gilt and gesso')
  const painting=nocturne()
  materials.oil=new T.MeshStandardMaterial({name:'Winter nocturne',vertexColors:true,map:painting,bumpMap:painting,bumpScale:.005,roughness:.58})
  at([0,1.791,4.107],[0,PI,0],()=>{
    box('oak',umber,0,0,0,2.047,1.012,.078,.016)
    insert(new T.PlaneGeometry(1.86,.829),'oil',0xffffff,[0,0,.045])
    for(let s of [-1,1]){
      for(const [inset,width,depth,col] of [[.002,.023,.031,gilt],[.024,.018,.027,0xaf783d],[.05,.032,.023,0x9b602d],[.072,.008,.027,gilt],[.087,.009,.019,0xfbe098]]){
        box('brass',col,s*(1.012-inset),0,.042,width,1.005-inset*2,depth,.006)
        box('brass',col,0,s*(.498-inset),.042,2.047-inset*2,width,depth,.006)
      }
      for(let i=-15;i<=15;i++){
        box('brass',0xc79856,i*.061,.45*s,.063,.031,.01,.01,.003)
      }
      for(let t of [-1,1])for(let j=-2;j<=2;j++){
        let a=PI*.25+j*.38
        ball('brass',gilt,s*(1.002-.04*Math.cos(a)),t*(.487-.04*Math.sin(a)),.065,.041,.008,.009,[0,0,s*t*a],8)
      }
    }
  })
  function sconce(x,y,z,angle) {
    at([x,y,z],[0,angle,0],()=>{
      ball('brass',0xab763d,0,0,0,.095,.171,.042)
      ring('brass',gilt,0,.032,.026,.084,.006,[0,0,0])
      for(let s of [-1,1]){
        const x=s*.128
        cord('brass',gilt,[[0,.024,.023],[x*.34,-.021,.133],[x,-.055,.169],[x,.054,.196]],.012,18,8)
        pin('brass',gilt,x,.064,.196,.031,.039,.067)
        ring('brass',gilt,x,.081,.196,.066,.005)
        pin('paint',cream,x,.152,.196,.024,.141)
        pin('iron',0x3a2616,x,.23,.196,.003,.019)
        ball('room',cream,x,.259,.196,.013,.036,.013)
        ball('glaze',cream,x,-.082,.166,.013,.039,.013)
      }
      ball('brass',gilt,0,-.176,.019,.021)
    })
  }
  for(let x of [-1.55,1.55])sconce(x,1.677,4.087,PI)
  sconce(-3.748,2.187,-2.82,PI/2)
  sconce(-3.748,3.04,.036,PI/2)
  section('Fireside • brass irons and cut birch')
  // Keep the approach from the rug free. The fire irons live to the left of the hearth.
  at([-3.176,0,-3.304],[0,.312,0],()=>{
    shadow(0,.003,.189,1.04,1.059)
    for(let s of [-1,1]){
      cord('iron',0x302927,[[-.262,.398,.136*s],[-.24,.178,.136*s],[-.177,.068,.136*s],[.177,.068,.136*s],[.24,.178,.136*s],[.262,.398,.136*s]],.013,18,8)
      rod('iron',0x302927,[s*.215,.008,-.184],[s*.203,.094,-.136],.018)
      rod('iron',0x302927,[s*.215,.008,.184],[s*.203,.094,.136],.018)
      rod('brass',gilt,[s*.261,.389,-.138],[s*.261,.389,.138],.018)
      for(let t of [-1,1])ball('brass',gilt,s*.261,.413,.138*t,.023)
    }
    for(let j=0;j<3;j++)for(let i=0;i<4-j;i++){
      let r=.046+rand()*.013,len=.391+rand()*.09,x=(i-(3-j)*.5)*.114,y=.132+j*.095,z=(rand()-.5)*.081
      at([x,y,z],[rand()*.106-.054,rand()*.136-.068,0],()=>{
        pin('stone',i%2?0xc7a87a:0x8e6a43,0,0,0,r,len,r,[PI/2,0,0])
        pin('oak',0xf2c28c,0,0,len/2,r*.91,.003,r*.91,[PI/2,0,0])
        for(let a of [.29,.67])ring('oak',0xb07c4f,0,0,len/2+.0019,r*a,.0014,[0,0,0],13)
        for(let k=0;k<6;k++){
          let z=(rand()-.5)*len
          ball('stone',0x453b34,r*(k%2?.89:-.89),.002,z,.007,.016,.023,undefined,6)
        }
      })
    }
  })
  at([-3.032,0,-3.69],()=>{
    pin('brass',0xb7844c,0,.02,0,.137,.04,.112)
    pin('iron',0x37322c,0,.365,0,.013,.681)
    finial(0,.647,0,.156,.035,'brass',gilt)
    ring('brass',gilt,0,.618,0,.082,.009)
    for(let i=0;i<3;i++){
      let a=TAU*i/3,x=.077*Math.cos(a),z=.077*Math.sin(a)
      pin('iron',0x363334,x,.35,z,.007,.538)
      finial(x,.569,z,.164,.017,'brass',gilt)
      ring('brass',gilt,x,.739,z,.018,.005,[0,0,0],16)
      if(i===0)pin('iron',0x443e35,x,.112,z,.039,.102,.019)
      if(i===1)box('iron',0x37322c,x,.119,z,.088,.118,.016,.008)
    }
  })
}
````

## src/roomFire.js

````js
import * as T from 'three'
import fragmentShader from './roomFlame.glsl'
import {randomStream} from './roomPalette.js'

export function hearthFire(root) {
  const rand=randomStream(1401), n=128, pixels=new Uint8Array(n*n*4)
  for(let i=0;i<n*n;i++)pixels[i*4]=rand()*255
  for(let x=0;x<n;x++)for(let y=0;y<n;y++){
    pixels[(y*n+x)*4+1]=pixels[(((y+17)%n)*n+(x+37)%n)*4]
  }
  const texture=new T.DataTexture(pixels,n,n)
  texture.wrapS=texture.wrapT=T.RepeatWrapping
  texture.magFilter=texture.minFilter=T.LinearFilter; texture.needsUpdate=true
  const uniforms={field:{value:texture},clock:{value:0},power:{value:1}}
  const flame=new T.Mesh(new T.BoxGeometry(1.2,.828,.43),new T.ShaderMaterial({
    glslVersion:T.GLSL3,
    depthWrite:false,transparent:true,blending:T.AdditiveBlending,uniforms,
    vertexShader:`out vec3 chamber;
      void main(){chamber=position;gl_Position=projectionMatrix*modelViewMatrix*vec4(position,1.);}`,
    fragmentShader
  }))
  flame.name='Hearth • rolling convection'
  flame.position.set(-1.87,.609,-3.705)
  flame.frustumCulled=true
  root.add(flame)
  const sparks=new T.BufferGeometry()
  let seed=Float32Array.from({length:36*3},rand)
  sparks.setAttribute('position',new T.BufferAttribute(seed,3))
  sparks.boundingSphere=new T.Sphere(new T.Vector3(),1.2)
  const embers=new T.Points(sparks,new T.ShaderMaterial({
    glslVersion:T.GLSL3,
    depthWrite:false,transparent:true,blending:T.AdditiveBlending,uniforms,
    vertexShader:`uniform float clock;
      out float energy;
      void main(){
        float t=fract(position.x+clock*(.35+.84*position.z));
        vec3 p=vec3((position.y-.5)*.91+.052*sin(t*8.+position.x*3.),t*(.25+.37*position.z),position.x*.146);
        vec4 v=modelViewMatrix*vec4(p,1.);
        energy=smoothstep(0.,.11,t)*(1.-smoothstep(.32,.96,t));
        gl_PointSize=max(1.,(5.3+position.y*4.)/(-v.z));
        gl_Position=projectionMatrix*v;
      }`,
    fragmentShader:`in float energy;
      uniform float power;
      out vec4 radiance;
      void main(){
        float r=length(gl_PointCoord-.5);
        radiance=vec4(vec3(4.,1.1,.08)*(1.-smoothstep(.05,.5,r))*energy*power,1.);
      }`
  }))
  embers.name='Hearth • sparks'
  embers.position.set(-1.87,.264,-3.526);root.add(embers)
  return (time,fire)=>{
    uniforms.clock.value=time
    uniforms.power.value=fire
    flame.visible=embers.visible=fire>.001
  }
}
````

## src/roomFlame.glsl

````glsl
// Ray integration in log-stack space. The red and green texture channels hold
// neighbouring z slices, allowing a single bilinear lookup per octave.
uniform sampler2D field;
uniform float clock, power;
in vec3 chamber;
out vec4 radiance;
float potential(vec3 x) {
  vec3 a = floor(x);
  vec3 u = fract(x);
  u=u*u*(3.-2.*u);
  vec2 st = a.xy + vec2(37.,17.)*a.z + u.xy;
  vec2 v = textureLod(field,(st+.5)/128.,0.).rg;
  return mix(v.x,v.y,u.z);
}
void main(){
  vec3 halfBox=vec3(.60,.414,.215);
  vec3 rd=normalize(chamber+vec3(-1.87,.609,-3.705)-cameraPosition);
  vec3 farFace=(sign(rd)*halfBox-chamber)/(rd+vec3(.00001));
  float depth=max(.0,min(min(farFace.x,farFace.y),farFace.z));
  float ds=depth/24.;
  float jitter=fract(52.982*fract(dot(gl_FragCoord.xy,vec2(.06711,.005837))));
  vec3 sum=vec3(0.);
  float transmission=1.;
  for(int i=0;i<24;i++){
    vec3 p=chamber+rd*((float(i)+jitter)*ds);
    p.y+=.414;
    vec3 drift=vec3(p.x*5.8,p.y*3.5-clock*2.,p.z*8.+clock*.18);
    float curl=potential(drift);
    float vorticity=potential(drift*2.34+curl*1.38+vec3(1.,clock*.6,0.));
    float eddy=potential(drift*5.3+vorticity);
    vec2 bend=p.xz+(vec2(curl,vorticity)-.5)*(.054+p.y*.25);
    float stem=clamp(1.-p.y*1.26,0.,1.);
    float scallop=abs(fract(5.*bend.x+.44+.26*curl)-.5);
    float centre=abs(bend.x)*1.84;
    float plume=.51*curl+.31*vorticity+.18*eddy+.40*stem-.74-.34*centre*centre-.28*scallop;
    plume-=abs(bend.y)*2.66+pow(p.y*1.22,3.)*.51;
    float hearth=smoothstep(.0,.073,p.y);
    float hot=smoothstep(-.108,.125,plume)*hearth;
    float shell=smoothstep(-.23,-.06,plume)*hearth;
    vec3 light=vec3(1.,.049,.003)*shell*.54+
      mix(vec3(2.4,.36,.015),vec3(3.7,2.1,.54),hot*hot)*hot;
    sum+=transmission*light*(26.*ds);
    transmission*=exp(-hot*ds*14.);
  }
  radiance=vec4(sum*power,1.);
}
````

## src/roomFurniture.js

````js
import * as T from 'three'
import {PI,TAU,oak,walnut,umber,gilt,cream,wine} from './roomJoinery.js'

function cushion(J,x,y,z,w,h,d,colour,piping,tilt=0,sag=.011,tuft=0) {
  const {at,insert,ball,cord}=J
  // The piping and the fabric share a rounded superelliptic cross-section.
  at([x,y,z],[tilt,0,0],()=>{
    const A=w/2,B=h/2,C=d/2
    const spow=(a,b)=>Math.sign(a)*Math.pow(Math.abs(a),b)
    function point(a,b){
      let u=spow(Math.cos(a),.297),v=spow(Math.sin(a),.297),s=spow(Math.cos(b),.45),f=spow(Math.sin(b),.45)
      let x=A*u*s,z=C*v*s,y=B*f
      let fold=(Math.sin(u*53+v*8)+Math.sin(v*47+u*11))*.0022*(1-Math.abs(f))
      y+=fold
      if(f>0)y-=(1-u*u)*(1-v*v)*sag
      if(tuft&&f>0){
        let m=0
        for(let i=-1;i<=1;i++)for(let k of [-1,1]){
          let dx=x-i*w*.286,dz=z-k*d*.181,q=dx*dx+dz*dz
          m+=.032*Math.exp(-q*391)+.0037*Math.cos(6*Math.atan2(dx,dz))*Math.exp(-q*144)
        }
        y-=m*f
      }
      return [x+fold*.3,y,z+fold*.46]
    }
    let n=tuft?92:54,m=tuft?34:23,p=[],uv=[],faces=[]
    for(let i=0;i<=m;i++)for(let j=0;j<=n;j++){
      const a=TAU*j/n,b=PI*(i/m-.5)
      let q=point(a,b)
      p.push(...q)
      const arclength=B-Math.abs(q[1])
      uv.push(q[0]*(1+arclength/A)*3.4,q[2]*(1+arclength/C)*3.4)
      const k=i*(n+1)+j
      if(i<m&&j<n)faces.push(k,k+n+1,k+1,k+1,k+n+1,k+n+2)
    }
    const g=new T.BufferGeometry()
    g.setAttribute('position',new T.Float32BufferAttribute(p,3));g.setAttribute('uv',new T.Float32BufferAttribute(uv,2))
    g.setIndex(faces);g.computeVertexNormals()
    insert(g,'leather',colour)
    for(let t of [-.54,.54])cord('leather',piping,Array.from({length:68},(_,j)=>point(j*TAU/68,t)),.0043,88,6,true)
    if(tuft)for(let i=-1;i<=1;i++)for(let k of [-1,1])ball('leather',piping,i*w*.286,B-.035,k*d*.181,.019,.012,.019)
  })
}
export function seating(J) {
  const {at,section,insert,box,block,ball,pin,rod,ring,lathe,cord,panel,shadow,finial,seam,rand}=J
  section('Chesterfield')
  const hide=0x8f4328,edge=0x52231b
  shadow(0,.0118,3.238,3.26,1.59)
  box('leather',0x5d3025,0,.223,3.416,2.481,.213,1.027,.065)
  box('oak',walnut,0,.12,3.392,2.436,.066,1.046,.031)
  box('leather',edge,0,.577,3.841,2.489,.84,.314,.135)
  block(0,.476,3.853,2.48,.818,.275)
  for(let x of [-1.131,1.131])for(let z of [2.994,3.79]){
    finial(x,.012,z,.126,.073)
    pin('brass',gilt,x,.017,z,.059,.014)
  }
  for(let x of [-.665,0,.665]) {
    cushion(J,x,.354,3.255,.686,.201,.798,hide,edge,0,.009)
    cushion(J,x,.705,3.708,.697,.258,.727,hide,edge,-PI/2-.177,.002,1)
  }
  block(0,.28,3.302,2,.319,.799)
  for(let s of [-1,1]) {
    const x=s*1.16
    box('leather',hide,x,.36,3.391,.302,.517,1.068,.09)
    cushion(J,x,.584,3.375,.356,.267,1.101,hide,edge,-.038,.004)
    block(x,.407,3.375,.306,.588,1.05)
    for(let j=0;j<18;j++){
      const a=j/18*TAU
      ball('brass',gilt,x+.128*Math.cos(a),.554+.094*Math.sin(a),2.837,.009)
    }
    for(let j=0;j<11;j++){
      ball('brass',gilt,x+s*.082,.181+.029*j,2.847,.009)
    }
  }
  for(let i=0;i<74;i++){
    ball('brass',gilt,-.972+.0266*i,.147,2.872,.007)
  }
  // Wing cushions in wool with edge stitching.
  for(let s of [-1,1])at([s*.833,.654,3.36],[-.34,.17*s,-.24*s],()=>{
    box('cloth',s===1?0x376555:0xb43337,0,0,0,.394,.432,.191,.093)
    seam('cloth',0xf7c283,0,0,.024,.392,.433,.061,.005,PI/2)
    for(let j=-2;j<=2;j++){
      box('cloth',cream,j*.071,0,.096,.006,.327,.003)
      box('cloth',cream,0,j*.073,.096,.322,.006,.003)
    }
  })
  section('Parlour lamp')
  at([-1.86,0,2.96],()=>{
    shadow(0,.001,0,.97,.92)
    pin('oak',walnut,0,.61,0,.35,.052,.349,undefined,48)
    ring('oak',oak,0,.627,0,.35,.012,undefined,48)
    ring('brass',gilt,0,.637,0,.29,.003,undefined,48)
    finial(0,.053,0,.538,.096)
    for(let i=0;i<3;i++){
      const a=i*TAU/3
      cord('oak',walnut,[[0,.119,0],[.163*Math.cos(a),.13,.163*Math.sin(a)],[.253*Math.cos(a),.034,.253*Math.sin(a)]],.032)
    }
    lathe('brass',gilt,0,.636,0,[[.125,0],[.124,.022],[.08,.036],[.068,.04],[.061,.075],[.078,.132],[.083,.183],[.072,.229],[.034,.282],[.018,.321],[.018,.497]],32)
    ring('brass',gilt,0,.745,0,.075,.009)
    // Stitched pleated shade.
    let n=72,p=[],uv=[],faces=[]
    for(let j=0;j<=n;j++){
      let a=j*TAU/n,fold=j%2?.008:0
      for(let i=0;i<2;i++){
        let r=(i?.121:.239)+fold
        p.push(r*Math.sin(a),.972+i*.325,r*Math.cos(a))
        uv.push(2*j/n,i)
      }
      if(j<n){let k=j*2;faces.push(k,k+2,k+1,k+1,k+2,k+3)}
    }
    const g=new T.BufferGeometry()
    g.setAttribute('position',new T.Float32BufferAttribute(p,3));g.setAttribute('uv',new T.Float32BufferAttribute(uv,2))
    g.setIndex(faces);g.computeVertexNormals()
    insert(g,'stairs',0xffdd94)
    for(let i=0;i<2;i++){
      ring('brass',gilt,0,.971+.327*i,0,i?.127:.243,.007)
      ring('cloth',0xa23624,0,.988+.295*i,0,i?.135:.241,.004)
    }
    for(let j=0;j<72;j++){
      let a=j*TAU/72
      pin('cloth',0xe3b778,.239*Math.cos(a),.944,.239*Math.sin(a),.004,.053,.002,undefined,5)
    }
  })
}

export function coffeeTable(J){
  const {at,section,box,block,ball,pin,rod,ring,cord,shadow,finial,seam}=J
  section('Rosewood marquetry table')
  at([0,0,1.96],()=>{
    shadow(0,.0112,0,1.82,1.19)
    box('oak',0x7a4330,0,.428,0,1.3,.064,.68,.023)
    box('oak',0x653724,0,.39,0,1.26,.028,.641,.013)
    seam('brass',0xd79e5d,0,.416,0,1.298,.679,.033,.0028)
    seam('brass',0xe7ac6e,0,.46,0,1.209,.589,.071,.0022)
    seam('brass',0xd59a57,0,.4601,0,1.184,.564,.066,.0013)
    for(let s of [-1,1]){
      box('oak',walnut,0,.343,s*.248,1.137,.083,.052,.014)
      box('oak',walnut,s*.537,.343,0,.052,.083,.493,.014)
      for(let t of [-1,1]){
        let x=.53*s,z=.244*t
        shadow(x,.0119,z,.269,.223)
        finial(x,.011,z,.372,.052,'oak',0x935739,24)
        for(let y of [.044,.239,.352])ring('brass',gilt,x,y,z,y===.239?.036:.049,.003)
        box('oak',walnut,x,.331,z,.106,.104,.106,.008)
        block(x,.242,z,.054,.332,.054)
        ball('brass',gilt,x,.338,z+t*.053,.015,.013,.008)
        // Fan spandrel inlay.
        for(let i=0;i<6;i++){
          let a=(i+.5)*PI/12
          ball('brass',i%2?0xf0bf7c:0xc68648,s*(.548-.022*Math.cos(a)),.4601,t*(.244-.022*Math.sin(a)),.021,.00037,.0016,[0,-a*s*t,0])
        }
      }
    }
    block(0,.429,0,1.29,.061,.673)
  })
}

export function rockingChair(J,root) {
  const {at,section,box,block,ball,pin,rod,ring,cord,panel,shadow,finial,seam}=J
  const swivel=new T.Group(),seat=new T.Group()
  swivel.position.set(.20,.155,-.36);swivel.rotation.y=-1.26
  swivel.name='Rocker axis';seat.name='Eleanor’s seat';swivel.add(seat);root.add(swivel)
  shadow(.2,.0115,-.36,.67,.47)
  at([.2,0,-.36],[0,-1.26,0],()=>{
    for(let s of [-1,1])shadow(s*.108,.0118,0,.105,.315)
  })
  section('Bentwood cradle',seat)
  // The hip pivot is forward of the middle of the cushion so the porcelain
  // stockings can swing over the front lip and both shoes can clear the brace.
  box('oak',0x8a4728,0,-.022,-.035,.244,.032,.136,.016)
  box('cloth',0x307066,0,-.007,-.035,.209,.014,.126,.007)
  seam('cloth',gilt,0,-.003,-.035,.207,.124,.020,.002)
  block(0,-.017,-.035,.224,.031,.129)
  const cherry=0x99502b
  for(let s of [-1,1]) {
    const x=s*.111,runway=[]
    for(let i=-13;i<=13;i++) {
      let z=i*.0167
      runway.push([x,-.134+(.38-Math.sqrt(.38*.38-z*z)),z])
    }
    cord('oak',cherry,runway,.0103,34,10)
    cord('brass',gilt,runway.map(([a,b,c])=>[a+.0094*s,b,c]),.0016,32,5)
    for(let t of [-1,1]) {
      const leg=t<0?-.073:.012
      finial(x,-.127,leg,.100,.012,'oak',cherry)
      finial(x,-.007,leg,.115,.009,'oak',cherry)
      ball('oak',cherry,x,-.068,.217*t,.013)
    }
    cord('oak',cherry,[[x,.098,-.105],[x,.108,-.032],[x,.104,.022],[x,.096,.045],[x,.084,.045]],.011,16,10)
    ball('brass',gilt,x,.084,.045,.0085)
    rod('oak',cherry,[x,-.021,-.079],[x,.267,-.137],.011,.008)
    ball('oak',cherry,x,.275,-.138,.015,.019,.015)
    ring('brass',gilt,x,.256,-.135,.0095,.0028,[-.18+PI/2,0,0])
    rod('oak',cherry,[-x,-.089,s<0?-.073:.012],[x,-.089,s<0?-.073:.012],.006)
  }
  at([0,0,-.087],[-.19,0,0],()=>{
    for(let i=-2;i<=2;i++)finial(i*.036,.003,0,.199,.0078,'oak',cherry)
    panel('oak',cherry,[[-.11,.188],[-.11,.231],[-.068,.239],[-.032,.258],[0,.264],[.032,.258],[.068,.239],[.11,.231],[.11,.188]],-.01,.019,.004)
    box('oak',oak,0,.085,0,.222,.023,.02,.006)
    for(let i=-2;i<=2;i++){
      let a=i*.55
      ball('brass',gilt,Math.sin(a)*.024,.21+Math.cos(a)*.022,.011,.004,.019,.003,[0,0,-a])
    }
    block(0,.213,0,.209,.048,.016)
  })
  section('Rocker floor')
  return {seat,tilt(angle){
    seat.rotation.x=angle
    // Rolling arc conserves contact with the rug as the centre of curvature moves.
    const rise=.246
    seat.position.set(0,rise*(1-Math.cos(angle)),.38*angle-rise*Math.sin(angle))
  }}
}

export function dining(J){
  const {at,section,box,block,ball,pin,rod,ring,lathe,cord,shadow,finial,seam,rand}=J
  section('Six dining chairs and walnut table')
  shadow(0,.001,-6.35,1.953,3.187)
  box('oak',0x885334,0,.745,-6.35,1.02,.068,2.4,.023,undefined,true)
  seam('brass',gilt,0,.736,-6.35,1.017,2.397,.035,.004)
  for(let s of [-1,1]){
    box('oak',umber,s*.404,.677,-6.35,.052,.078,2.164,.009)
    box('oak',umber,0,.677,-6.35+s*1.065,.839,.078,.052,.009)
    for(let t of [-1,1]) {
      let x=.413*s,z=-6.35+t*1.066
      finial(x,.007,z,.702,.061,'oak',oak,20)
      box('oak',walnut,x,.655,z,.111,.112,.111,.007)
      ring('brass',gilt,x,.102,z,.052,.0045)
      shadow(x,.002,z,.372,.302)
      block(x,.358,z,.068,.676,.068)
    }
    for(let j=-1;j<=1;j++){
      at([s*.804,0,-6.35+j*.8],[0,-s*PI/2,0],()=>{
        shadow(0,.0014,0,.708,.739)
        box('oak',walnut,0,.393,0,.452,.059,.36,.012)
        box('cloth',wine,0,.433,0,.447,.054,.357,.027)
        seam('cloth',gilt,0,.435,0,.446,.356,.038,.004)
        block(0,.412,0,.437,.084,.351)
        for(let x of [-.189,.189]){
          finial(x,0,.141,.375,.029,'oak',oak)
          rod('oak',walnut,[x,.01,-.172],[x,.431,-.143],.019,.024)
          cord('oak',oak,[[x,.404,-.148],[x,.622,-.166],[x,.826,-.187],[x,1.018,-.191]],.022)
          ball('oak',oak,x,1.03,-.19,.03)
          shadow(x,.002,-.173,.168,.145)
          shadow(x,.002,.141,.157,.173)
          block(x,.201,.141,.032,.367,.032)
          block(x,.201,-.16,.037,.386,.037)
        }
        for(let i=-2;i<=2;i++)rod('oak',oak,[i*.059,.43,-.151],[i*.059,.915,-.19],.011,.009)
        box('oak',walnut,0,.940,-.186,.403,.11,.048,.021)
        box('oak',oak,0,.619,-.166,.411,.041,.037,.019)
      })
    }
  }
  // Berry-coloured velvet runner with narrow gilt embroidery.
  box('cloth',wine,0,.781,-6.35,.334,.0035,2.373)
  for(let s of [-1,1]){
    box('cloth',gilt,.149*s,.783,-6.35,.008,.001,2.373)
    box('cloth',wine,0,.726,-6.35+1.205*s,.334,.115,.009)
    for(let i=-12;i<=12;i++)pin('cloth',gilt,i*.013,.648,-6.35+1.21*s,.003,.04,.002,undefined,6)
  }
  for(let k=-1;k<=1;k++){
    let z=-6.35+.269*k,h=.168+(k===0?.082:0)
    finial(0,.784,z,h,.043,'brass',gilt)
    pin('brass',gilt,0,.792,z,.065,.017)
    pin('paint',cream,0,.847+h,z,.023,.129)
    ball('dining',0xffecb1,0,.939+h,z,.011,.03,.011)
  }
  section('Dining chandelier')
  pin('brass',0x9c6631,0,3.49,-6.35,.021,.48)
  ring('brass',gilt,0,3.17,-6.35,.55,.023,undefined,64)
  ring('brass',gilt,0,3.125,-6.35,.528,.008,undefined,64)
  for(let i=0;i<8;i++){
    let a=i*TAU/8,x=.55*Math.cos(a),z=.55*Math.sin(a)
    rod('brass',gilt,[0,3.491,-6.35],[x,3.169,z-6.35],.008)
    pin('brass',gilt,x,3.202,z-6.35,.024,.061,.058)
    pin('paint',cream,x,3.293,z-6.35,.018,.133)
    ball('dining',cream,x,3.389,z-6.35,.013,.031,.012)
    ball('glaze',cream,x,3.047,z-6.35,.024,.066,.024)
  }
}
````

## src/roomHall.js

````js
import * as T from 'three'
import {PI,TAU,oak,walnut,umber,gilt,cream,wine} from './roomJoinery.js'

// Only the upper surface and the chamfer are visible once the continuous
// subfloor is fitted. Reuse this indexed strip for every sawn length.
function boardGeometry(){
  const p=[],uv=[],idx=[0,1,2,0,2,3]
  for(let [u,v,h] of [[.497,.488,0],[.4996,.497,-.0017],[.5,.5,-.009]]){
    for(let [sx,sz] of [[-1,-1],[-1,1],[1,1],[1,-1]]){
      p.push(u*sx,h,v*sz);uv.push(u*sx+.5,v*sz+.5)
    }
  }
  for(let base of [0,4])for(let i=0;i<4;i++){
    let j=base+i,k=base+(i+1)%4
    idx.push(j,j+4,k,k,j+4,k+4)
  }
  const g=new T.BufferGeometry()
  g.setAttribute('position',new T.Float32BufferAttribute(p,3))
  g.setAttribute('uv',new T.Float32BufferAttribute(uv,2))
  g.setIndex(idx);g.computeVertexNormals()
  return g
}

export function buildHall(J) {
  const {at,section,insert,box,block,ball,pin,rod,ring,lathe,cord,panel,shadow,finial,seam,rand}=J
  const timber=[0x8e5a39,0xb47b48,0x986441,0xab694d,0xa66e45,0x93613e]
  section('Parquet and Persian wool')
  // Stagger board joints and tint each cut independently.
  box('paint',0x241910,-.175,-.03,-.025,7.26,.048,8.35)
  box('paint',0x241910,-.85,-.03,-6.44,3.9,.048,4.50)
  const plank=boardGeometry()
  for(let k=0;k<72;k++){
    let z=4.15-(k+.5)*.18,x=z< -4.28?-2.8:-3.80,end=z< -4.28?1.10:3.45
    while(x<end-.008){
      const d=Math.min(end-x,x===-3.8?.31+1.55*rand():1.2+1.3*rand())
      insert(plank,'oak',timber[(rand()*timber.length)|0],[x+d/2,0,z],undefined,[Math.max(.002,d-.0012),1,.1788],[d*.78,.43,rand(),rand()])
      x+=d
    }
  }
  for(let i=-3;i<4;i++){
    shadow(-3.789,.0011,i*1.13,.68,3.83)
    shadow(3.448,.0011,i*1.13,.54,3.22)
  }
  shadow(-3.177,.0014,.91,1.894,5.031)
  shadow(-1.45,.0014,-4.184,2.996,1.254)
  shadow(.922,.0014,-4.22,.374,.957)
  shadow(.01,.0014,-8.114,2.857,1.321)
  box('cloth',0x56362b,0,.005,.85,4.49,.009,4.77,.004)
  insert(new T.PlaneGeometry(4.48,4.76),'rug',0xdfcdb9,[0,.0101,.85],[-PI/2,0,0])
  for(let s of [-1,1]){
    for(let i=0;i<207;i++){
      const x=-2.21+i*.0214
      rod('cloth',rand()>.5?0xd9b387:0xc99d77,[x,.005,.85+s*2.367],[x+.008*(rand()-.5),.003,.85+s*(2.422+.028*rand())],.005,.0024,4)
    }
  }
  section('Hall • wainscoting')
  function panelledWall(w,h) {
    box('paper',0xd7cfc3,0,h/2,-.059,w,h,.118)
    box('oak',walnut,0,.48,.008,w,.96,.032)
    for(let [y,d,m,c] of [[.07,.063,.14,umber],[.16,.051,.032,oak],[.89,.057,.077,umber],[.95,.077,.034,oak],[.973,.072,.012,gilt],[h-.17,.11,.11,umber],[h-.083,.16,.093,walnut],[h-.02,.22,.04,oak]]){
      box(c===gilt?'brass':'oak',c,0,y,d*.5,w,m,d,.004)
    }
    let n=Math.max(1,Math.round(w/.66)),q=w/n
    for(let i=0;i<n;i++) {
      const x=-w/2+(i+.5)*q
      box('oak',0x865236,x,.516,.025,q-.098,.62,.014)
      for(let s of [-1,1]) {
        box('oak',oak,x+s*(q/2-.073),.51,.048,.026,.604,.031,.006)
        box('oak',oak,x,.51+s*.295,.048,q-.137,.028,.031,.006)
      }
    }
  }
  at([-3.80,0,-.025],[0,PI/2,0],()=>panelledWall(8.35,5.18))
  at([-.175,0,4.15],[0,PI,0],()=>panelledWall(7.25,5.18))
  at([3.45,0,3.25],[0,-PI/2,0],()=>panelledWall(1.80,5.18))
  at([-2.325,0,-4.2],()=>panelledWall(2.95,5.18))
  at([.975,0,-4.2],()=>panelledWall(.25,5.18))
  // Round-headed passage. The jamb and the archway are genuine open geometry.
  const arch=(r,a)=>[Math.cos(a)*r,1.94+Math.sin(a)*r]
  const overdoor=[[-.85,5.18],[.85,5.18]]
  for(let j=0;j<=40;j++)overdoor.push(arch(.85,j*PI/40))
  panel('paper',0xd7cfc3,overdoor,-4.44,.24,0)
  block(0,3.995,-4.32,1.68,2.39,.235)
  block(-2.32,2.59,-4.28,2.94,5.18,.16)
  block(.968,2.59,-4.28,.236,5.18,.16)
  function trim(r,R,z,d,col,mat='oak') {
    const shape=[]
    for(let j=0;j<=36;j++)shape.push(arch(r,j*PI/36))
    for(let j=36;j>=0;j--)shape.push(arch(R,j*PI/36))
    panel(mat,col,shape,z,d,.004)
    for(let s of [-1,1])box(mat,col,s*(r+R)/2,.97,z+d/2,R-r,1.94,d,.004)
  }
  trim(.851,1.025,-4.45,.33,umber)
  trim(.868,.973,-4.126,.018,oak)
  trim(.854,.88,-4.113,.03,0xb78050)
  trim(.96,.977,-4.112,.024,gilt,'brass')
  trim(1.,1.037,-4.133,.05,walnut)
  for(let s of [-1,1]){
    box('oak',oak,s*.95,1.937,-4.107,.235,.12,.122,.01)
    box('oak',walnut,s*.95,2.006,-4.09,.266,.033,.157,.006)
    box('brass',gilt,s*.95,1.885,-4.052,.229,.012,.014,.003)
    box('oak',walnut,s*.95,.115,-4.085,.234,.23,.136,.005)
  }
  panel('oak',oak,[[-.076,2.763],[.076,2.763],[.135,3.028],[-.135,3.028]],-4.132,.11,.01)
  for(let x of [-.047,0,.047])ball('brass',gilt,x,2.89,-4.001,.018,.065,.012,[0,0,-2.9*x])
  // Plank ceiling with recessed panels and exposed structural timbers.
  section('High oak ceiling')
  box('stone',0xab966e,-.175,5.23,-.025,7.25,.1,8.35)
  for(let i=0;i<31;i++)box('oak',i%2?0x976345:0x885936,-.175,5.143,4.15-(i+.5)*.269,7.26,.08,.266,.003)
  for(let z of [-3.72,-2.21,-.71,.79,2.30,3.79]){
    box('oak',umber,-.175,4.932,z,7.26,.364,.235,.012,undefined,true)
    box('oak',walnut,-.175,5.07,z,7.26,.067,.314,.009)
    for(let x of [-3.37,-2.76,2.69,3.08]){
      box('iron',0x342e28,x,4.92,z,.058,.348,.241,.004)
      for(let s of [-1,1]) ball('brass',0xbd8144,x,4.846,z+s*.124,.017,.017,.009)
    }
  }
  for(let x of [-3.42,-1.78,-.175,1.47,3.1]){
    box('oak',walnut,x,5.01,-.025,.158,.186,8.35,.009)
  }
  section('Dinner hall • architecture')
  at([-.85,0,-8.68],()=>panelledWall(3.90,3.77))
  at([-2.8,0,-6.50],[0,PI/2,0],()=>panelledWall(4.38,3.77))
  at([1.10,0,-6.50],[0,-PI/2,0],()=>panelledWall(4.38,3.77))
  box('paper',0xd7cfc3,-1.835,1.884,-4.354,1.94,3.77,.156)
  box('paper',0xd7cfc3,.974,1.884,-4.354,.248,3.77,.156)
  box('stone',0xc6ad86,-.85,3.82,-6.46,3.94,.1,4.53)
  for(let z of [-5.1,-6.35,-7.6])box('oak',walnut,-.85,3.685,z,3.90,.174,.15,.009)
  // A sideboard and a large hand-painted ceramic charger at the end of the dining room.
  at([-.425,0,0],()=>{
  for(let s of [-1,1]) {
    box('oak',umber,s*.831,.49,-8.297,.905,.87,.575,.016)
    for(let t of [-1,1]){
      box('oak',oak,s*.831+t*.211,.48,-8.001,.398,.77,.035,.014)
      box('oak',walnut,s*.831+t*.211,.48,-7.977,.332,.704,.031,.015)
      ball('brass',gilt,s*.831+t*.084,.58,-7.935,.021)
    }
  }
  box('oak',oak,0,.914,-8.295,2.71,.076,.65,.019)
  for(let i=0;i<4;i++){
    box('oak',walnut,0,.165+i*.193,-8.303,.758,.186,.645,.009)
    ball('brass',gilt,0,.165+i*.193,-7.96,.022)
  }
  for(let s of [-1,1]) {
    lathe('glaze',0xe3d6bd,s*1.036,.95,-8.297,[[.096,0],[.094,.017],[.07,.033],[.139,.149],[.145,.227],[.112,.277],[.059,.304],[.047,.386],[.071,.416],[.07,.423],[.057,.423]],32)
    for(let i of [0,.32,.405])ring('brass',gilt,s*1.036,.95+i,-8.297,i===0?.095:.058,.007)
    for(let j=0;j<7;j++){
      let q=(rand()-.5)*.44,top=1.67+rand()*.41
      rod('oak',umber,[s*1.036,1.32,-8.297],[s*1.036+q,top,-8.297],.006,.002)
      for(let k=1;k<=6;k++){
        let f=k/6,x=s*1.036+q*f,y=1.32+(top-1.32)*f
        ball('paint',0x425932,x,y,-8.29,.022,.049,.009,[0,0,k%2?.72:-.72],7)
        if(k>4)ball('glaze',0xbd2219,x,y,-8.26,.013)
      }
    }
  }
  })
  at([-.029,1.93,-8.56],[PI/2,0,0],()=>{
    pin('glaze',0xccc4a7,0,0,0,.477,.038,.477,undefined,64)
    pin('paint',0x26474a,0,.022,0,.259,.01,.262,undefined,64)
    ring('brass',gilt,0,.031,0,.232,.004,undefined,56)
    for(let r of [.457,.423,.364,.283,.266])ring('brass',gilt,0,.023,0,r,.008,undefined,64)
    for(let i=0;i<24;i++){
      let a=i*TAU/24
      ball('glaze',0x2b5661,.32*Math.cos(a),.023,.32*Math.sin(a),.029,.008,.055,[0,-a+.6,0])
    }
    for(let i=0;i<8;i++){
      let a=i*PI/4
      at([0,.031,0],[0,-a,0],()=>{
        rod('paint',cream,[.02,0,0],[.205,0,0],.006,.004,6)
        for(let s of [-1,1]){
          ball('paint',0xd2c196,.136,.001,s*.024,.042,.005,.009,[0,-s*.738,0],9)
          ball('paint',0x91ad9f,.086,.001,s*.018,.035,.005,.008,[0,-s*.731,0],9)
        }
        ball('brass',gilt,.212,.004,0,.009)
      })
    }
    ball('brass',gilt,0,.033,0,.036,.009,.036)
  })
}

export function buildStairs(J) {
  const {at,section,box,block,ball,pin,rod,ring,lathe,cord,panel,shadow,finial,rand}=J
  section('Staircase and gallery')
  const begin=-1.64
  for(let i=0;i<16;i++){
    let z=begin+i*.27,y=(i+1)*.175
    box('oak',walnut,-3.18,y-.092,z+.073,1.124,.162,.133,.005)
    box('oak',oak,-3.18,y-.023,z+.127,1.18,.046,.298,.008)
    box('oak',0xba8456,-3.18,y-.049,z,1.146,.016,.035,.004)
    box('cloth',wine,-3.18,y+.002,z+.126,.655,.009,.289,.003)
    box('cloth',wine,-3.18,y-.079,z-.019,.655,.167,.01,.002)
    for(let s of [-1,1]){
      box('cloth',0xe7bc77,-3.18+s*.294,y+.007,z+.126,.022,.003,.289)
      box('cloth',0xe7bc77,-3.18+s*.294,y-.079,z-.026,.022,.167,.004)
    }
    block(-3.18,y-.091,z+.135,1.124,.174,.27)
    if(i!==0)finial(-2.668,y,z+.126,.81,.034,'oak',0x956643,10)
  }
  let angle=-Math.atan(.175/.27)
  box('oak',walnut,-2.648,1.39,.52,.126,.215,5.1,.017,[angle,0,0])
  box('oak',oak,-2.656,2.279,.52,.089,.083,5.091,.032,[angle,0,0])
  box('brass',gilt,-2.605,2.26,.52,.009,.014,5.095,.003,[angle,0,0])
  function post(x,y,z) {
    box('oak',walnut,x,y+.382,z,.122,.76,.122,.009)
    for(let h of [.067,.184,.658,.773]){
      box('oak',oak,x,y+h,z,.145,.046,.145,.006)
      box('brass',gilt,x,y+h+.027,z,.142,.01,.142,.003)
    }
    ball('oak',oak,x,y+.891,z,.089,.099,.089,undefined,20)
    pin('brass',gilt,x,y+.807,z,.062,.028,.059)
  }
  post(-2.654,.147,begin+.06)
  // A recessed section leaves a clear shaft of vision from the sofa to the beams.
  function gallery(a,b,z){
    let x=(a+b)*.5,w=b-a
    box('oak',walnut,x,2.697,(z+4.15)/2,w,.205,4.15-z,.01,undefined,true)
    box('oak',oak,x,2.707,z,w,.174,.094,.011)
    for(let y of [2.586,2.807])box('oak',walnut,x,y,z,w,.045,.155,.01)
  }
  gallery(-3.80,-1.44,2.675);gallery(-1.44,1.44,3.80);gallery(1.44,3.45,2.675)
  function rail(a,b,z){
    const len=b-a,n=Math.round(len/.207),x=(a+b)*.5
    for(let j=1;j<n;j++)finial(a+j*len/n,2.802,z,.741,.037,'oak',oak,10)
    box('oak',oak,x,3.541,z,len,.078,.11,.024)
    box('brass',gilt,x,3.544,z-.058,len,.009,.009,.004)
  }
  for(let x of [-2.595,-1.52,1.52,3.21])post(x,2.8,2.79)
  for(let x of [-1.52,0,1.52])post(x,2.8,3.85)
  rail(-2.595,-1.52,2.79);rail(1.52,3.21,2.79)
  rail(-1.52,0,3.85);rail(0,1.52,3.85)
  for(let s of [-1,1])at([s*1.52,0,2.79],[0,-PI/2,0],()=>{
    rail(0,1.06,0)
    box('oak',oak,.53,2.71,s*.072,1.06,.172,.05,.005)
  })
  // Built-in library filling the space beneath the staircase.
  section('Books under the stairs')
  const books=[0x7e2f27,0x1b433b,0x614533,0x594154,0x303d4d,0xba7941,0x663333,0x735347]
  for(let i=0;i<4;i++){
    let z=-.52+i*.808,h=.63+i*.524
    box('oak',0x321e19,-3.47,h*.5,z,.053,h,.81)
    for(let s of [-1,1])box('oak',walnut,-3.286,h*.5,z+s*.4,.406,h,.051,.008)
    for(let j=0;j<=i+1;j++){
      let level=.063+j*.397
      box('oak',oak,-3.272,level,z,.406,.051,.81,.008)
      if(i>=2&&j===3)continue
      let pos=z-.351
      while(pos<z+.301){
        let width=.031+rand()*.057,bh=.215+rand()*.12,col=books[(rand()*books.length)|0],d=.204+rand()*.055
        let p=pos+width*.5,base=level+.025
        box('leather',col,-3.181,base+bh/2,p,d,bh,width-.001,.005)
        for(let y of [base+.019,base+.036,base+bh-.037,base+bh-.025])box('brass',0xcaa161,-3.179+d/2,y,p,.005,.003,width*.83)
        if(rand()>.52) {
          box('leather',0x42241c,-3.179+d/2,base+bh*.66,p,.004,.06,width*.88)
          for(let k=-1;k<=1;k++)box('brass',0xc9a478,-3.175+d/2,base+bh*.66+k*.012,p,.005,.004,(k===0?.411:.654)*width)
        }
        if(width>.05)box('brass',0xb28a55,-3.179+d/2,base+.075,p,.004,.012,.012,0,[PI/4,0,0])
        pos+=width
      }
    }
  }
  box('oak',oak,-3.23,1.295,1.477,.449,.05,2.166,.008)
  block(-3.29,.604,1.173,.386,1.20,2.973)
}
````

## src/roomJoinery.js

````js
import * as T from 'three'
import { RoundedBoxGeometry } from 'three/addons/geometries/RoundedBoxGeometry.js'
import {randomStream} from './roomPalette.js'

export const V=(x,y,z)=>new T.Vector3(x,y,z), PI=Math.PI,TAU=PI*2
export const oak=0x905535,walnut=0x64402e,umber=0x44241c, gilt=0xefba66,cream=0xf8e7c1,wine=0x9e2a2a
const ZERO=[0,0,0],ONE=[1,1,1]
function transform(p=ZERO,r=ZERO,s=ONE) {
  const q=r.isQuaternion?r:new T.Quaternion().setFromEuler(new T.Euler(...r))
  return new T.Matrix4().compose(V(...p),q,V(...s))
}
export function joinery(root,palette,occluders) {
  const rand=randomStream(1184),cache=new Map()
  const memo=(key,make)=>{
    if(!cache.has(key)) cache.set(key,make())
    return cache.get(key)
  }
  const up=V(0,1,0),position=V(),normal=V(),color=new T.Color()
  let frame=new T.Matrix4(), group=root, title='Oak hall', packs={},blocks=[]
  function at(pos,rot,callback) {
    if(!callback){callback=rot;rot=ZERO}
    const save=frame
    frame=frame.clone().multiply(transform(pos,rot))
    callback()
    frame=save
  }
  function batch(data) {
    let n=0,f=0
    for(let [g] of data) {
      n+=g.attributes.position.count
      f+=g.index?g.index.count:g.attributes.position.count
    }
    const P=new Float32Array(n*3),N=new Float32Array(n*3),C=new Uint8Array(n*3),U=new Float32Array(n*2)
    const I=n>65534?new Uint32Array(f):new Uint16Array(f)
    let v=0,j=0
    const nm=new T.Matrix3()
    for(let [g,m,col,uv] of data){
      const {position:p,normal:no,uv:t}=g.attributes
      nm.getNormalMatrix(m)
      color.set(col)
      const r=color.r*255,g1=color.g*255,b=color.b*255
      const [su,sv,ox,oy,swap]=uv
      for(let k=0;k<p.count;k++){
        const a=k+v
        position.fromBufferAttribute(p,k).applyMatrix4(m).toArray(P,a*3)
        normal.fromBufferAttribute(no,k).applyNormalMatrix(nm).toArray(N,a*3)
        C[a*3]=r;C[a*3+1]=g1;C[a*3+2]=b
        if(t){
          U[2*a]=(swap?t.getY(k):t.getX(k))*su+ox
          U[2*a+1]=(swap?t.getX(k):t.getY(k))*sv+oy
        }
      }
      if(g.index){let t=g.index.array;for(let k=0;k<t.length;k++)I[j++]=t[k]+v}
      else for(let k=0;k<p.count;k++)I[j++]=v+k
      v+=p.count
    }
    const mesh=new T.BufferGeometry()
    mesh.setAttribute('position',new T.BufferAttribute(P,3))
    mesh.setAttribute('normal',new T.BufferAttribute(N,3))
    mesh.setAttribute('uv',new T.BufferAttribute(U,2))
    mesh.setAttribute('color',new T.BufferAttribute(C,3,true))
    mesh.setIndex(new T.BufferAttribute(I,1))
    mesh.computeBoundingSphere();mesh.computeBoundingBox()
    return mesh
  }
  function section(next='Detail',obj=root){
    for(const [mat,data] of Object.entries(packs)){
      const mesh=new T.Mesh(batch(data),palette[mat])
      mesh.name=title+' / '+mat
      mesh.receiveShadow=!mesh.material.transparent
      mesh.castShadow=['Bentwood cradle','Rosewood marquetry table','Six dining chairs and walnut table'].includes(title)
        && (mat==='oak'||mat==='leather'||mat==='cloth') || /wainscoting|architecture|Staircase and gallery|High oak ceiling|limewashed chimney|Dining chandelier/.test(title)&&['paper','oak','stone','iron'].includes(mat)
      group.add(mesh)
    }
    if(blocks.length){
      const collision=new T.Mesh(batch(blocks),new T.MeshBasicMaterial({side:T.DoubleSide}))
      collision.name=title+' / Sight lines'
      collision.visible=false
      group.add(collision)
      occluders.push(collision)
      if(title==='Chesterfield'){
        // Use the seat envelopes for the sofa's shadow. The pleats, upholstery
        // piping and brass studs need not be rasterised a second time.
        const proxy=new T.Mesh(collision.geometry,new T.MeshBasicMaterial({colorWrite:false,depthWrite:false}))
        proxy.castShadow=true;proxy.name='Chesterfield • shadow'
        group.add(proxy)
      }
    }
    title=next;group=obj;packs={};blocks=[]
  }
  function insert(g,mat,col,p,r,s,uv=[1,1,0,0],block=false){
    const item=[g,frame.clone().multiply(transform(p,r,s)),col,uv]
    if(mat)(packs[mat]??=[]).push(item)
    if(block)blocks.push(item)
  }
  function box(mat,col,x,y,z,w,h,d,corner=0,rot=ZERO,block=false) {
    const g=corner?memo(['bevel',w,h,d,corner].join(),()=>new RoundedBoxGeometry(w,h,d,corner>.033?3:1,corner)):memo('cube',()=>new T.BoxGeometry())
    const tall=h>Math.max(w,d)
    let uv=[1,1,0,0]
    if(mat==='oak'||mat==='leather')uv=[Math.max(w,h,d)*.78,Math.max(.33,tall?Math.max(w,d):Math.max(h,Math.min(w,d)))*1.8,rand(),rand(),tall]
    if(mat==='stone'||mat==='cloth')uv=[Math.max(w,d)*1.58,Math.max(h,Math.min(w,d))*1.7,rand(),rand()]
    if(mat==='paper')uv=[w/.41,h/.615,0,0]
    insert(g,mat,col,[x,y,z],rot,corner?ONE:[w,h,d],uv,block)
  }
  function block(x,y,z,w,h,d,rot=ZERO) {box(null,0,x,y,z,w,h,d,0,rot,true)}
  function ball(mat,col,x,y,z,a,b=a,c=a,rot=ZERO,steps=12) {
    if(steps===12&&Math.max(a,b,c)<.018)steps=8
    const g=memo('orb'+steps,()=>new T.SphereGeometry(1,steps,Math.max(5,Math.floor(steps*.7))))
    insert(g,mat,col,[x,y,z],rot,[a,b,c])
  }
  function pin(mat,col,x,y,z,r,h,rt=r,rot=ZERO,n=16) {
    let k=rt/r
    const g=memo('pin'+k+','+n,()=>new T.CylinderGeometry(k,1,1,n))
    insert(g,mat,col,[x,y,z],rot,[r,h,r])
  }
  function rod(mat,col,a,b,r,t=r,n=10){
    const v=V(...b).sub(V(...a)),q=new T.Quaternion().setFromUnitVectors(up,v.clone().normalize())
    pin(mat,col,(a[0]+b[0])*.5,(a[1]+b[1])*.5,(a[2]+b[2])*.5,r,v.length(),t,q,n)
  }
  function ring(mat,col,x,y,z,R,r,rot=[PI/2,0,0],n=32){
    const g=memo('ring'+[R,r,n].join(),()=>new T.TorusGeometry(R,r,6,n))
    insert(g,mat,col,[x,y,z],rot,ONE)
  }
  function lathe(mat,col,x,y,z,profile,n=20,rot=ZERO){
    const g=memo('turned'+profile.join()+n,()=>new T.LatheGeometry(profile.map(([r,h])=>new T.Vector2(r,h)),n))
    insert(g,mat,col,[x,y,z],rot,ONE)
  }
  function cord(mat,col,pts,r,n=16,sides=7,closed=false){
    const line=new T.CatmullRomCurve3(pts.map(p=>V(...p)),closed)
    insert(new T.TubeGeometry(line,n,r,sides,closed),mat,col)
  }
  function panel(mat,col,xy,z,depth,bevel=.008){
    const outline=new T.Shape(xy.map(([x,y])=>new T.Vector2(x,y)))
    let g=new T.ExtrudeGeometry(outline,{depth,bevelEnabled:!!bevel,bevelSegments:2,bevelThickness:bevel,bevelSize:bevel,curveSegments:5})
    insert(g,mat,col,[0,0,z])
  }
  function shadow(x,y,z,w,d) {
    insert(memo('plane',()=>new T.PlaneGeometry()),'shadow',0xffffff,[x,y,z],[-PI/2,0,0],[w,d,1])
  }
  function finial(x,y,z,h,r,mat='oak',col=walnut,n=12){
    const p=[[.86,0],[.85,.06],[1,.09],[1,.11],[.8,.14],[.55,.18],[.68,.22],[.76,.29],[.74,.33],[.5,.4],[.39,.55],[.44,.59],[.64,.62],[.66,.65],[.56,.67],[.5,.79],[.86,.88],[.88,.92],[1,.93],[1,.97],[.87,1]]
    lathe(mat,col,x,y,z,p.map(([a,b])=>[r*a,h*b]),n)
  }
  // Upholstery piping, mouldings and the bentwood rocker rim.
  function seam(mat,col,x,y,z,w,d,r,size,tilt=0){
    const path=[]
    for(let i=0;i<4;i++)for(let j=0;j<=4;j++){
      let a=(i+j*.25)*PI/2
      path.push([(i===0||i===3?1:-1)*(w/2-r)+Math.cos(a)*r,0,(i<2?1:-1)*(d/2-r)+Math.sin(a)*r])
    }
    at([x,y,z],[tilt,0,0],()=>cord(mat,col,path,size,52,6,true))
  }
  return {at,section,insert,box,block,ball,pin,rod,ring,lathe,cord,panel,shadow,finial,seam,rand}
}
````

## src/roomMantel.js

````js
import * as T from 'three'
import {PI,TAU,oak,walnut,umber,gilt,cream,wine} from './roomJoinery.js'
import {portrait} from './roomPalette.js'

function bow(J,x,y,z,size) {
  const {at,insert,ball,cord}=J
  at([x,y,z],()=>{
    for(let sign of [-1,1]){
      function strip(loop) {
        const p=[],uv=[],idx=[],edges=[[],[]],n=loop?24:17
        for(let i=0;i<=n;i++){
          let t=i/n,a=t*TAU
          for(let j=0;j<=5;j++){
            let v=j/5-.5
            let x=loop?(.07+.59*(1-Math.cos(a))):(.094+.92*t-.42*t*t+.084*Math.sin(t*7)+v*.43)
            let y=loop?(.174*(1-Math.cos(a))+v*(.29+.245*(1-Math.cos(a)))):(.016-t*1.662+.084*Math.sin(t*5.6)+Math.abs(v)*-.34*Math.pow(t,11))
            let z=loop?.29*Math.sin(a)-.1*v*v+.023*Math.cos(11*v):(-.015+.107*Math.sin(9*t-2*v)+.062*Math.cos(v*8+t))
            let q=[x*sign*size,y*size,z*size]
            p.push(...q);uv.push(t,j/5)
            if(j===0)edges[0].push(q)
            if(j===5)edges[1].push(q)
            let k=i*6+j
            if(i<n&&j<5){
              idx.push(k,k+6,k+1,k+1,k+6,k+7)
            }
          }
        }
        let g=new T.BufferGeometry()
        g.setAttribute('position',new T.Float32BufferAttribute(p,3));g.setAttribute('uv',new T.Float32BufferAttribute(uv,2))
        g.setIndex(idx);g.computeVertexNormals()
        insert(g,'ribbon',0xb72729)
        for(let edge of edges)cord('brass',gilt,edge,size*.013,n,5)
      }
      strip(true);strip(false)
    }
    ball('ribbon',0xc02d27,0,0,.18*size,.27*size,.284*size,.213*size)
    ball('brass',gilt,0,0,.377*size,.063*size)
  })
}
export function greenery(J){
  const {at,insert,box,rod,pin,ball,ring,cord,rand}=J
  // Broad spruce sprays; each branch has an axis and alternating drooping leaf pairs.
  const greens=[0x18372b,0x3a5a35,0x536334,0x244e3a,0x1b4031,0x597c49]
  function spray(path,count,sz,group='room') {
    const p=[],uv=[],idx=[]
    for(let j=0;j<count;j++){
      let [x,y,z]=path(j/count),[xx,yy,zz]=path((j+1)/count)
      let a=Math.atan2(yy-y,xx-x)
      if(j%4===0)rod('paint',0x38251b,[x,y,z],path(Math.min(1,(j+4)/count)),sz*.141,sz*.123,6)
      for(let i=0;i<4;i++){
        let q=a+(rand()-.5)*2.9,len=(.63+.64*rand())*sz,e=.45+rand()*.79
        let u=Math.cos(q)*len,v=Math.sin(q)*len,k=(rand()-.36)*sz
        for(let t of [-1,1]){
          let d=(.074+rand()*.122)*sz*t,h=(rand()-.5)*d
          let m=p.length/3
          p.push(x,y,z, x+u*.56-Math.sin(q)*d,y+v*.56+Math.cos(q)*d,z+k*.59+h, x+u,y+v-.011,z+k)
          uv.push(e,.54,e+.22,0,e+.37,.91);idx.push(m,m+1,m+2)
        }
      }
      if(j%7===0){
        ball('glaze',0xb0211a,x,y,z+.48*sz,.014,.014,.014,undefined,8)
        ball('glaze',0xd93d2a,x+.021,y-.012,z+.50*sz,.013,.013,.013,undefined,8)
      }
      if(j%9===1)ball(group,cream,x,y,z+sz*.68,.009,.009,.009,undefined,7)
      if(j%23===9){
        let s=.022+rand()*.022
        ball(j%2?'glaze':'brass',j%2?0xb1201c:gilt,x,y,z+sz*.63,s,s,s)
        pin('brass',gilt,x,y+s,z+sz*.63,.007,.012)
      }
    }
    const g=new T.BufferGeometry()
    g.setAttribute('position',new T.Float32BufferAttribute(p,3));g.setAttribute('uv',new T.Float32BufferAttribute(uv,2))
    g.setIndex(idx);g.computeVertexNormals()
    insert(g,'leaves',greens[1])
  }
  function wreath(x,y,z,r){
    const path=f=>[x+r*Math.cos(TAU*f),y+r*Math.sin(TAU*f),z]
    ring('paint',0x1c3726,x,y,z,r,r*.139,[0,0,0],64)
    spray(path,229,r*.312)
    // Visible winding gold thread and velvet bow.
    const winding=[]
    for(let i=0;i<=280;i++){
      let a=TAU*i/280,q=r*(1+.201*Math.cos(a*13))
      winding.push([x+q*Math.cos(a),y+q*Math.sin(a),z+.067*Math.sin(a*13)])
    }
    cord('brass',0xecc47a,winding,.0042,288,5)
    bow(J,x,y+r-.016,z+r*.274,r*.372)
  }
  return {spray,wreath}
}
function stocking(J,x,y,z,s,shade) {
  const {at,panel,ball,box,cord,rand}=J
  at([x,y,z],[0,-.09*s,.13*s],()=>{
    const pts=[[-.081,-.01],[.075,-.01],[.069,-.253],[.114,-.263],[.195,-.273],[.218,-.302],[.217,-.339],[.194,-.377],[.128,-.399],[.013,-.41],[-.053,-.406],[-.088,-.372],[-.089,-.323],[-.067,-.23]]
    panel('cloth',shade,pts.map(([u,v])=>[u*s,v]),-.021,.04,.016)
    box('cloth',cream,0,-.024,0,.213,.088,.101,.03)
    for(let j=0;j<31;j++) {
      let f=j/30
      ball('cloth',cream,.187*(f-.5),-.062+rand()*.013,.036,.022,.019,.023,undefined,7)
    }
    ball('cloth',cream,.188*s,-.329,.004,.055,.069,.043,[0,0,-.46*s])
    cord('cloth',cream,[[-s*.055,.0,.004],[-s*.092,.086,0],[-s*.053,.106,0],[-s*.028,.018,0]],.007,12)
    for(let j=0;j<6;j++) {
      let a=j*PI/3
      let pt=t=>[Math.sin(a)*.057*t,-.163+Math.cos(a)*.057*t,.037]
      cord('cloth',0xf3d69f,[pt(0),pt(.5),pt(1)],.0034,3)
      let [px,py,pz]=pt(.71)
      for(let t of [-1,1]){
        let q=a+1.034*t
        cord('cloth',0xf3d69f,[[px,py,pz],[px+.021*Math.sin(q),py+.021*Math.cos(q),pz]],.0026,3,4)
      }
    }
  })
}
export function buildMantel(J,root){
  const {at,section,insert,box,block,ball,pin,rod,ring,lathe,cord,panel,shadow,finial,seam,rand}=J
  const {spray,wreath}=greenery(J)
  const stone=[0xc8ac8d,0xcab293,0xbca68d,0xc5b39f,0xcbaf97,0xb9a187], pick=()=>stone[Math.floor(rand()*stone.length)]
  section('Fireplace • limewashed chimney')
  at([-1.87,0,-3.6],()=>{
    shadow(0,.002,.13,2.84,1.34)
    box('stone',0x685449,0,.052,.046,2.05,.102,.985,.021,undefined,true)
    for(let j=0;j<4;j++)box('stone',pick(),-.76+j*.506,.118,.056,.503,.067,.945,.016)
    box('stone',0x282523,0,.719,-.482,1.751,1.255,.185)
    for(let row=0;row<12;row++)for(let i=0;i<6;i++){
      box('stone',0x462f27,-.86+i*.32+(row%2)*.15,.224+row*.085,-.383,.312,.079,.058,.005)
    }
    for(let s of [-1,1]){
      box('stone',0x6c5542,s*.763,.664,-.118,.224,1.04,.625,.006,undefined,true)
      for(let i=0;i<5;i++) {
        const y=.253+i*.198
        box('stone',pick(),s*.769,y,.026,.347+(rand()-.5)*.024,.194,.476,.012)
        box('stone',pick(),s*.819,y,.276,.144,.195,.065,.012)
      }
      box('stone',pick(),s*.773,.206,.174,.414,.135,.34,.015)
      box('stone',pick(),s*.773,.978,.165,.4,.099,.353,.011)
      for(let i=0;i<3;i++)box('stone',pick(),s*.763,.616-i*.098,.291,.172-i*.013,.108,.085,.015)
    }
    const p=(a,t)=>[Math.cos(a)*(.636+.277*t),.738+Math.sin(a)*(.253+.204*t)]
    for(let i=0;i<13;i++){
      const a=i*PI/13+.0032,b=(i+1)*PI/13-.0032
      panel('stone',pick(),[p(a,0),p((a+b)/2,0),p(b,0),p(b,1),p(a,1)],-.216,i===6?.52:.472,.004)
    }
    box('stone',0xa38d71,0,3.127,-.267,1.709,3.867,.608,0,undefined,true)
    // Dressed stones above the shelf and hand cut fireplace surround.
    for(let i=0;i<15;i++){
      let count=i%2?4:3
      for(let j=0;j<count;j++){
        let l=1.712/count
        box('stone',pick(),-.856+l*(j+.5),1.459+i*.251,.039,l-.007,.245,.092,.012)
      }
    }
    box('oak',umber,0,1.182,.014,1.89,.087,.624,.014)
    box('oak',oak,0,1.226,.018,1.958,.065,.729,.012)
    box('oak',walnut,0,1.287,.013,2.009,.076,.799,.016,undefined,true)
    box('brass',gilt,0,1.259,.41,1.966,.009,.01,.003)
    for(let i=-18;i<=18;i++)box('oak',oak,i*.049,1.186,.327,.028,.063,.054,.004)
    // Coal grate and fire dogs.
    for(let s of [-1,1]){
      const x=.501*s
      finial(x,.149,.296,.348,.042,'brass',0xc49753)
      pin('brass',gilt,x,.175,.296,.054,.036,.046)
      ball('brass',gilt,x,.513,.296,.05,.056,.05)
      pin('brass',gilt,x,.572,.296,.022,.026,.006)
      rod('iron',0x252123,[x,.232,-.291],[x,.232,.308],.014)
    }
    for(let i=-5;i<=5;i++) {
      let x=i*.088
      rod('iron',0x302725,[x,.227,-.279],[x,.227,.244],.011)
      rod('iron',0x302725,[x,.226,.244],[x,.363,.271],.009)
      ball('brass',0xc99959,x,.355,.271,.013)
    }
    for(let y of [.224,.304])rod('iron',0x463733,[-.5,y,.252],[.5,y,.252],.013)
    for(let i=0;i<107;i++){
      let x=(rand()-.5)*.904,z=(rand()-.5)*.325+.051,r=.014+rand()*.045
      ball(i%4?'stone':'fire',i%4?0x462e2a:0xb64113,x,.197+rand()*.052,z,r,r*.747,r*.854,undefined,7)
    }
    for(let k=0;k<4;k++){
      let a=[-.438+.104*rand(),.262+rand()*.141,-.192+.091*k],b=[.429-.065*rand(),.253+rand()*.154,-.169+.106*k]
      rod('stone',0x392120,a,b,.056,.064,12)
      for(let i=0;i<11;i++){
        let t=rand(),x=a[0]*(1-t)+b[0]*t,y=a[1]*(1-t)+b[1]*t,z=a[2]*(1-t)+b[2]*t
        rod('fire',0xe2591e,[x,y,z+.058],[x+.032+rand()*.068,y+.003+rand()*.021,z+.055],.0025,.0013,5)
      }
    }
  })
  section('Mantel • holly and keepsakes')
  at([-1.87,0,-3.6],()=>{
    wreath(0,2.594,.177,.482)
    // Heavy brass frame with a linen mount; the print is its own surface.
    box('oak',umber,0,1.585,.246,.743,.52,.082,.009)
    box('paint',0xe6c092,0,1.585,.287,.674,.459,.014)
    for(let s of [-1,1]) {
      for(let [q,r,col] of [[.012,.013,gilt],[.027,.006,0xba7842],[.056,.004,0xd09855]]){
        box('brass',col,s*(.369-q),1.585,.300,r*2,.52-2*q,r*1.7,.004)
        box('brass',col,0,1.585+s*(.26-q),.300,.738-2*q,r*2,r*1.7,.004)
      }
      for(let i=0;i<3;i++){
        const x=s*(.578+.117*i),h=[.169,.318,.251][i],z=.187-i*.054
        finial(x,1.325,z,h,.047,'brass',gilt)
        pin('brass',gilt,x,1.333,z,.06,.016)
        pin('brass',gilt,x,1.334+h,z,.036,.037,.05)
        pin('paint',cream,x,1.418+h,z,.028,.153)
        pin('iron',0x28251c,x,1.502+h,z,.0026,.021)
        ball('room',cream,x,1.529+h,z,.012,.034,.009)
      }
      stocking(J,s*.681,1.169,.459,s,s===1?0xaa2528:0x9a2822)
      ball('brass',gilt,s*.605,1.255,.437,.018)
    }
    spray(t=>[-.982+t*1.964,1.313-.074*Math.abs(Math.sin(t*PI*2)),.414],155,.091)
    for(let s of [-1,1])spray(t=>[s*(.96+.038*Math.sin(t*4.3)),1.324-t*.645,.392],42,.075)
    bow(J,.009,1.321,.47,.083)
  })
  const stills=[portrait(false),portrait(true)]
  const print=new T.Mesh(new T.PlaneGeometry(.617,.4),new T.MeshStandardMaterial({map:stills[0],roughness:.62}))
  print.name='Christmas portrait at the fireplace'
  // A warm ivory print catches reflected light from the mantel.
  print.material.color.setRGB(1.48,1.63,1.72)
  print.position.set(-1.87,1.585,-3.298)
  root.add(print)
  // Garland follows the real stair handrail.
  section('Christmas swags')
  spray(t=>[-2.588,.968+t*2.711-.18*Math.abs(Math.sin(PI*t*4)),-1.55+t*4.19],258,.102,'stairs')
  for(let [x,l,z] of [[-2.595,1.075,2.79],[1.52,1.69,2.79],[-1.52,1.52,3.85],[0,1.52,3.85]]){
    spray(t=>[x+t*l,3.53-.271*Math.sin(t*PI),z-.111],72,.128,'stairs')
    bow(J,x,3.523,z-.219,.127)
  }
  bow(J,3.21,3.523,2.571,.127);bow(J,1.52,3.523,3.631,.127)
  section('Archway sprigs')
  spray(t=>[1.038*Math.cos(PI*t),1.945+1.04*Math.sin(PI*t),-4.041],165,.104,'dining')
  bow(J,0,2.958,-3.971,.124)
  return changed=>{print.material.map=stills[changed?1:0]}
}
````

## src/roomPalette.js

````js
import * as T from 'three'

// Damask, wool pile, cut oak and hammered minerals are
// seeded from this set. Separate random streams keep the resets identical.
export function randomStream(seed) {
  return () => ((seed=Math.imul(1664525,seed)+1013904223>>>0)/4294967296)
}
function canvas(w,h){
  const c=document.createElement('canvas')
  c.width=w;c.height=h
  return c.getContext('2d',{willReadFrequently:true})
}
function texture(c,repeat=true) {
  const t=new T.CanvasTexture(c.canvas)
  t.colorSpace=T.SRGBColorSpace
  if(repeat) t.wrapS=t.wrapT=T.RepeatWrapping
  t.anisotropy=4
  return t
}
function relief(c,kind,rand) {
  const {width:w,height:h}=c.canvas, im=c.createImageData(w,h),d=im.data
  const layers=[4,8,16,32,64,128].map(n=>{
    const a=Float32Array.from({length:n*n},()=>rand()-.5)
    return (x,y)=>{
      x=x/w*n+n*4;y=y/h*n+n*4
      const ix=x|0,iy=y|0,u=x-ix,v=y-iy,l=ix%n,r=(ix+1)%n,t=iy%n*n,b=(iy+1)%n*n
      return (a[l+t]*(1-u)+a[r+t]*u)*(1-v)+(a[l+b]*(1-u)+a[r+b]*u)*v
    }
  })
  for(let y=0,i=0;y<h;y++)for(let x=0;x<w;x++) {
    const broad=layers[0](x,y)+layers[1](x,y)*.65, fine=layers[4](x,y)+layers[5](x,y)
    let f=216
    if(kind==='oak'){
      const v=y+21*broad+layers[2](x,y)*4+fine+5*Math.sin(3.3*broad)
      const g=Math.sin(v*.332+2.4*Math.sin(v*.121+layers[1](x,y)))
      f=209+18*g+37*layers[3](x,v)+18*Math.sin(v*1.61)+13*layers[5](x,y)+27*(rand()-.5)
      if(g<-.84)f-=15
    }else if(kind==='leather'){
      const m=layers[3](x,y)+fine*.45
      f=218-27*Math.exp(-43*m*m)+22*rand()+broad*14
    }else if(kind==='stone'){
      f=192+62*broad+layers[2](x,y)*36+layers[3](x,y)*24+fine*33+60*(rand()-.5)
      if(rand()<.012) f-=80
    }else if(kind==='cloth'){
      f=207+24*Math.sin(y*2.06+x*.12)+16*Math.sin(x*2.06+y*.12)+46*(rand()-.5)+broad*8
    }
    d[i++]=f;d[i++]=f;d[i++]=f;d[i++]=255
  }
  c.putImageData(im,0,0)
  return texture(c)
}
function dot(c,x,y,w,h,col,a=0){
  c.fillStyle=col;c.beginPath();c.ellipse(x,y,w,h,a,0,Math.PI*2);c.fill()
}
function poly(c,col,...pts){
  c.fillStyle=col;c.beginPath();c.moveTo(pts[0],pts[1])
  for(let i=2;i<pts.length;i+=2)c.lineTo(pts[i],pts[i+1])
  c.closePath();c.fill()
}
function rosette(c,x,y,s,n,petal,core,ink) {
  c.save();c.translate(x,y)
  for(let i=0;i<n;i++){
    c.rotate(Math.PI*2/n)
    dot(c,0,s*.65,s*1.46/n,s*.38,ink)
    dot(c,0,s*.65,s*1.15/n,s*.325,petal)
    dot(c,0,s*.59,s*.52/n,s*.22,core)
  }
  dot(c,0,0,s*.33,s*.33,ink);dot(c,0,0,s*.25,s*.25,core)
  dot(c,0,0,s*.12,s*.12,petal);c.restore()
}
function rug(rand){
  const n=1536,c=canvas(n,n)
  const ink='#292729',navy='#233334',red='#713035',gold='#ae845c',oat='#d4ba92',green='#4a605a',rose='#925046'
  c.fillStyle=red;c.fillRect(0,0,n,n)
  for(const [m,h,col] of [[0,15,ink],[15,8,oat],[24,43,navy],[63,9,gold],[73,114,ink],[190,7,oat],[199,42,navy],[242,6,gold]]){
    c.strokeStyle=col;c.lineWidth=h;c.strokeRect(m+h*.5,m+h*.5,n-2*m-h,n-2*m-h)
  }
  c.translate(n/2,n/2)
  for(let k=0;k<4;k++){
    c.rotate(Math.PI*.5)
    for(let x=-640;x<640;x+=128) {
      rosette(c,x,-638,50,8,gold,rose,red)
      rosette(c,x+64,-638,25,6,rose,gold,navy)
      for(let s of [-1,1]){
        dot(c,x+48,-638+s*33,24,9,green,-s*.46)
        dot(c,x+79,-638+s*33,24,9,oat,s*.46)
      }
    }
    for(let [y,a,b] of [[-722,720,36],[-548,546,39]]){
      for(let x=-a,i=0;x<a;x+=b,i++){
        let q=i%2?12:-12
        c.beginPath();c.moveTo(x,y+q);c.lineTo(x+b,y-q);c.strokeStyle=gold;c.lineWidth=4;c.stroke()
        dot(c,x+16,y+q,11,5,i%2?rose:oat,.27)
      }
    }
    poly(c,oat,-515,-515,-60,-515,-341,-344,-515,-60)
    poly(c,navy,-515,-515,-78,-515,-347,-349,-515,-78)
    rosette(c,-438,-446,61,10,red,gold,green)
    rosette(c,-472,-314,31,7,rose,oat,ink)
    rosette(c,-311,-466,31,7,rose,oat,ink)
    for(let x=-311;x<=311;x+=103)for(let y=-434;y<-Math.abs(x);y+=108) {
      rosette(c,x+(y%2)*12,y,32,7,rose,gold,ink)
      for(let s of [-1,1]){
        dot(c,x+37*s,y-18,17,7,green,s*-.54)
        dot(c,x+33*s,y+20,14,5,oat,s*.66)
      }
    }
  }
  for(let i=0;i<16;i++){
    c.rotate(Math.PI/8)
    poly(c,gold,-107,140,0,i%4?321:459,107,140)
    poly(c,navy,-101,139,0,i%4?305:444,101,139)
    rosette(c,0,251,36,8,rose,oat,green)
    if(i%4===0)rosette(c,0,345,35,8,gold,red,green)
  }
  rosette(c,0,0,219,16,gold,red,ink)
  rosette(c,0,0,134,12,red,green,oat)
  rosette(c,0,0,76,8,oat,rose,navy)
  const im=c.getImageData(0,0,n,n),d=im.data
  for(let y=0,j=0;y<n;y++)for(let x=0;x<n;x++,j+=4) {
    let a=1.00+rand()*.21-.081*(x%2)-.094*(y%2)+.05*Math.sin(y*.5)+.032*Math.sin(y*.10+Math.sin(x*.033))
    if(rand()<.04)a*=1.22
    d[j]*=a;d[j+1]*=a;d[j+2]*=a
  }
  c.putImageData(im,0,0)
  return texture(c,false)
}
function wallpaper(){
  const c=canvas(256,384)
  c.fillStyle='#3e5143';c.fillRect(0,0,256,384)
  for(let [x,y] of [[0,0],[256,0],[128,192],[0,384],[256,384]]){
    c.save();c.translate(x,y)
    for(let j=0;j<2;j++) {
      c.scale(-1,1)
      c.beginPath();c.moveTo(0,-181);c.bezierCurveTo(16,-61,127,-97,115,-3)
      c.bezierCurveTo(98,77,27,66,0,181);c.strokeStyle='#96764a';c.lineWidth=3;c.stroke()
      for(let i=0;i<5;i++){
        dot(c,15+i*9,-79+i*28,9,24,'#857c51',.3+i*.32)
        dot(c,23+i*14,112-i*26,5,15,'#766849',.47+i*.12)
      }
    }
    rosette(c,0,0,35,10,'#937849','#5c5f47','#364136')
    c.restore()
  }
  return texture(c)
}
// Two exposures of the same sitting. Decode before warming the scene.
import before from '../assets/family.png'
import after from '../assets/family-after.png'
export const pictures=[]
export function portrait(changed) {
  const im=new Image(),t=new T.Texture(im)
  t.colorSpace=T.SRGBColorSpace;t.anisotropy=8
  t.repeat.y=1.5/1.5425;t.offset.y=(1-t.repeat.y)*.5
  im.src=changed?after:before
  pictures.push(im.decode().then(()=>{t.needsUpdate=true}))
  return t
}
export function palette(){
  const r=randomStream(443), p={},put=(name,roughness,metalness=0,extra={})=>p[name]=new T.MeshStandardMaterial({name:'House '+name,roughness,metalness,vertexColors:true,...extra})
  for(const [name,roughness,bumpScale] of [['oak',.43,.006],['stone',.88,.018],['cloth',.87,.004],['leather',.48,.006]]) {
    let map=relief(canvas(name==='oak'?1024:512,512),name,r)
    put(name,roughness,0,{map,bumpMap:map,bumpScale})
  }
  const carpet=rug(r)
  put('rug',.98,0,{map:carpet,bumpMap:carpet,bumpScale:.008})
  p.rug.onBeforeCompile=s=>{
    s.fragmentShader=s.fragmentShader.replace('#include <opaque_fragment>',`
      float fibreAngle=1.-max(dot(normal,normalize(vViewPosition)),0.);
      float tuft=texture2D(map,vMapUv).r;
      vec3 lifted=(reflectedLight.directDiffuse+reflectedLight.indirectDiffuse)*(.13+.235*tuft);
      outgoingLight+=pow(fibreAngle,3.)*lifted;
      #include <opaque_fragment>`)
  }
  put('paper',.84,0,{map:wallpaper()})
  put('brass',.49,.72,{roughnessMap:p.stone.map})
  put('iron',.66,.56)
  put('paint',.63)
  put('glaze',.24,.09)
  put('leaves',.67,0,{side:T.DoubleSide,map:p.stone.map})
  put('ribbon',.31,.07,{side:T.DoubleSide,map:p.cloth.map})
  for(let name of ['dining','room','stairs','fire']) put(name,.5,0,{emissive:new T.Color(0xffad57),emissiveIntensity:2})
  let c=canvas(128,128),g=c.createRadialGradient(64,64,0,64,64,64)
  g.addColorStop(0,'rgba(0,0,0,1)');g.addColorStop(.32,'rgba(0,0,0,.71)');g.addColorStop(.65,'rgba(0,0,0,.24)');g.addColorStop(1,'rgba(0,0,0,0)')
  c.fillStyle=g;c.fillRect(0,0,128,128)
  p.shadow=new T.MeshBasicMaterial({map:texture(c,false),transparent:true,opacity:.76,depthWrite:false,vertexColors:true})
  return p
}
````

## src/ruptureChina.js

````js
import {C,group,mesh,surface,ell,pipe,makeRing,rand,sm,PI,TAU,sin,cos,abs,max} from './dollForm.js'

// Deliberately uneven heights in mm. A few surviving crowns have a scalloped
// cutting edge. Others are only a cracked sleeve over a dark metal stud.
const heights=[
 [8.2,4.6,9.1,7.1,13.78,3.8,12.6,7.7,5.9,11.2,15.18,7.4,4.3,8.2],
 [6.1,8.4,11.2,4.1,12.51,7.3,6.3,13.2,6.2,4.8,9.4,9.7,14.1,4.4,7.6]
]
function crown(R,p,a,l,w,sign,back,i){
 const n=20,m=14
 const slant=R()*2.57-1.31,turn=a*.93+R()*.96-.48
 const lean=(R()-.5)*3.21-p.x*.051,loss=R()*.38+.16+(l>11?.138:0),chip=R()*1.48-.74
 const snap=(i%4===1||i%6===2),defect=(snap?.21:.044)*l
 const depth=sign>0?-.68:-.24
 const hue=back?0xb99a73:[0xe4ccab,0xd9b481,0xf9e4cb,0xeeddd1,0xe9d4bb][i%5]
 const rounded=x=>Math.sign(x)*Math.pow(abs(x),.58)
 return surface(n,m,(u,t,k,j)=>{
   const x=rounded(sin(TAU*u)),z=rounded(cos(TAU*u))
   const v=j===0?0:j<m-3?(j-1)/(m-4)*.932:j===m-3?.972:1
   const cap=(j===0||j===m)?0:j===m-1?.82:1
   const split=sm(.49,.04,abs(x-chip))*(.74+.26*z)
   const cut=(slant*x-defect*split+sin(31*x+15*z)*.22-.32*x*x)*cap
   const f=sm(.56,1,v)
   const width=.71+.38*sm(.0,.46,v)-loss*f-.22*split*f
   const X=w*(cap*(width*x+.072*sin(6*x)*v)+.11*slant*v*v)
   const Z=(.68+.35*sm(.03,.46,v)-.51*f-.17*split*f)*cap*z*w
   const d=l*v+cut*f-.33*(1-cap)
   return [p.x+X*cos(turn)+Z*sin(turn)+lean*v,
           p.y+sign*(d-1.98-.27*z*sin(v*PI)),
           p.z+Z*cos(turn)-X*sin(turn)+depth*d+.89*sin(PI*v)-.38*split*f*cap]
 },(x,y,z,k)=>{
   const t=(Math.floor(k/(n+1))-1)/(m-3),a=(k%(n+1))/n*TAU
   const stain=.29+.058*cos(6*a)+.07*R()
   const root=C(0x28110d).lerp(C(0x975936),sm(.12,stain,t))
   const face=root.lerp(C(hue),sm(stain,.56,t))
   const occlusion=(.52+.48*max(0,cos(a)))*(.84+.23*R())*(back?.68:1)
   return face.multiplyScalar(occlusion*(t>1?.53:1))
 },sign<0)
}

export function brokenSmile(bank,lower,edge,A,metal){
 const sign=lower?1:-1,heightsMM=heights[+lower],R=rand(10231+sign)
 const crowns=[],studs=[]
 for(let i=0;i<heightsMM.length;i++){
   const a=(i-.5*(heightsMM.length-1))*.091+.017*(R()-.5)+(lower?.024:0)
   const p=edge(a),l=heightsMM[i]
   p.z-=1.96+.83*R()
   crowns.push(crown(R,p,a,l,1.82+.39*R(),sign,false,i))
   studs.push(ell(p.x,p.y-.13*sign,p.z-.59,2.16,1.37,.98,i%3?0x38231e:0x543625,10,7))
   if(i%5!==0&&i%6!==4){
     const inner=edge(a+.044)
     inner.z-=5.9+1.8*R()
     crowns.push(crown(R,inner,a,5.56+5.56*R(),1.41+.39*R(),sign,true,i))
   }
 }
 mesh(bank,A.skin,'Crazed incisors '+sign,()=>crowns)
 mesh(bank,metal,'Oxidised studs '+sign,()=>studs)
}

// The original glass catches the room light even after its counterweight
// falls. A much smaller splinter of silvering remains behind that dome.
// The retracted eye itself uncovers it, so the iris still has real parallax.
export function socket(head,s,A,metal){
 const eye=group(head,21.15*s,-3.85,0,'Recessed socket bezel')
 const R=rand(4047+s)
 mesh(eye,metal,'Socket seats '+s,()=>[
   makeRing(a=>[12.6*cos(a),8.98*sin(a),33+1.52*cos(a)*s],.57,0x30221e,54,6),
   makeRing(a=>[11.04*cos(a),8.3*sin(a),30.1+1.93*cos(a)*s],.46,0x624025,59,6),
   ...Array.from({length:8},(_,n)=>{
     const a=PI*(.98+n*.145+.072*R()),x=12.27*cos(a),y=9.53*sin(a)
     const k=.61+.25*R()
     return pipe([[x,y,33],[x*.88,y*.84,32.22],[x*k,y*(k-.04),28.2]],t=>.33-.17*t,0x68412d,7,5)
   })
 ])
 const n=100,m=15
 mesh(eye,A.inner,'Tarnished glass silvering '+s,()=>surface(n,m,(u,v)=>{
   const a=u*TAU,r=v*(4.49+.094*sin(a*9+s)+.068*sin(a*29))
   return [r*cos(a)+.61-.69*s,-1.52+r*sin(a),23.52-.07*r*r]
 },(x,y,z,k)=>{
   const a=k%(n+1)/n*TAU,v=Math.floor(k/(n+1))/m
   const pigment=C(0x020103).lerp(C(0x74858b),sm(.27,.43,v))
     .lerp(C(0xcec8b1),sm(.51,.64,v)).lerp(C(0x0a1117),sm(.61,.85,v))
   const ray=.46+.15*sin(42*a+v+2*sin(11*a))+.42*R()
   return pigment.multiplyScalar(ray*(.76-.19*sin(a)+.12*sin(3*a)))
 },true)).castShadow=false
 return eye
}
````

## src/ruptureRelief.js

````js
import {V,C,mesh,surface,rand,sm,sin,cos,abs,PI} from './dollForm.js'

// Sample the outer loop of each rigid porcelain plate directly from its
// indexed mould. A narrow lip of white slip overhangs rough umber bisque.
// The parent plate supplies all motion, including the brief impact rebound.
export function splitRims(head,jaw,A){
 const rims=[]
 for(const parent of [head,jaw])for(const plate of parent.children){
   const skin=plate.children.find(m=>m.material===A.plates)
   if(!skin||!plate.children.some(m=>m.material===A.inner))continue
   const rim=mesh(plate,A.inner,skin.name+' · exposed bisque',()=>{
     const {position:P,normal:N,uv}=skin.geometry.attributes
     const width=Math.round(1/uv.getX(1))+1,rows=P.count/width
     const r=rand(width*93+rows*7+P.getX(0)*153)
     const border=(start,step,inside,n)=>{
       const points=[]
       for(let i=0;i<=n;i++){
         const k=start+i*step,o=V().fromBufferAttribute(P,k),normal=V().fromBufferAttribute(N,k)
         const tangent=V().fromBufferAttribute(P,k+(i<n?step:0)).sub(V().fromBufferAttribute(P,k-(i?step:0)))
         const out=tangent.cross(normal).normalize()
         if(out.dot(V().fromBufferAttribute(P,k+inside).sub(o))>0)out.negate()
         // Larger islands of unglazed china hang on near the eye and smile.
         const near=sm(12,33,o.z)*sm(42,18,o.y)*sm(-56,-36,o.y)*sm(.2,4.6,abs(o.x))
         const broken=.072+.12*r()+r()**3*.53+(r()<.067?.4+1.61*r():0)
         points.push({o,normal,out,amount:broken*near*(i===0||i===n?.03:1)})
       }
       return surface(n,4,(u,v,i,j)=>{
         const {o,normal,out,amount}=points[i]
         const lift=[0,.19,1,.62,-.16][j]*amount
         const retreat=[.002,.075,.44+r()*.23,1.25+.48*r(),2.06][j]
         return o.clone().addScaledVector(out,lift).addScaledVector(normal,-retreat).toArray()
       },(x,y,z,k)=>{
         const row=Math.floor(k/(n+1))
         const worn=sm(.07,.59,points[k%(n+1)].amount)
         return C([0x2c1817,0xceb69e,0xffeed5,0x795335,0x160d0b][row]).multiplyScalar((.39+.64*r())*(.21+.79*worn))
       })
     }
     const w=width-1,h=rows-1
     return [border(0,1,width,w),border(h*width,1,-width,w),border(0,width,1,h),border(w,width,-1,h)]
   })
   rim.castShadow=false
   rims.push(rim)
 }
 return b=>{for(const rim of rims)rim.visible=b>.413}
}

// The original bellows follows both edges of the jaw every frame. Sculpt
// its folds in material space once, then add those displacements to the
// freshly posed membrane. No extra transparent layers or new draw calls.
export function lining(head){
 const cloth=head.getObjectByName('Inner cavity'),g=cloth.geometry
 const {position:p,uv,color}=g.attributes,relief=new Float32Array(p.count)
 const R=rand(28418)
 for(let k=0;k<p.count;k++){
   const h=2*uv.getY(k)-1,x=(uv.getX(k)-.5)*3.68+.091*h+.021
   const a=Math.atan2(h,x)
   const r=Math.hypot(x,h)+.037*sin(3*a)+.021*sin(11*a+.29)+.015*cos(19*a+x)
   const pulse=cos(34.7*r+.51*sin(7*a+r)+.28*sin(23*a)+.14*R())
   const ridge=(.5+.5*pulse)**2.5
   const crease=(.5+.5*sin(29*a+3.7*r+.8*sin(9*a)))**3
   const folds=sm(.24,.56,r)*sm(1.2,.91,r),worn=folds*ridge
   const depth=1-sm(.29,.87,r)
   const flank=sm(.91,1.41,r)*sm(1.98,1.07,r)*(.53+.43*cos(23*r+3.7*h+.36*sin(3*a)))
   relief[k]=(3.22*worn+1.34*crease*folds-10*depth+2.3*flank)*sin(PI*uv.getY(k))
   const hue=C(0x030205).lerp(C(0x502f29),folds*(.29+.68*crease))
     .lerp(C(0x966953),worn*(.52+.31*crease)).lerp(C(0x593930),flank)
   hue.multiplyScalar(.68+.47*R())
   color.setXYZ(k,hue.r,hue.g,hue.b)
 }
 return b=>{
   if(!cloth.visible)return
   const amp=sm(.21,.97,b)
   for(let k=0;k<p.count;k++)p.array[3*k+2]+=amp*relief[k]
   p.needsUpdate=true
   g.computeVertexNormals()
 }
}
````

## src/seating.js

````js
import * as T from 'three'
import {v,smooth as S,fade} from './atelier.js'

// Seat coordinates are in metres, at the top face of the moving cushion.
const hipY=.024, hipZ=.018
export function restOnCushion(root,seat,foot=0){
 root.position.copy(seat.localToWorld(v(0,hipY+.004*foot,hipZ+.026*foot)))
 seat.getWorldQuaternion(root.quaternion)
}
export function fitHem(skirt,sit){
 // Gather the pleats between the turned posts and lift the rear lace onto
 // the cushion. The belt stays at its original pivot above the hips.
 skirt.scale.x*=1-.174*sit
 skirt.scale.y*=1-.17*sit
}
export function setDown(root,seat,s,t){
 const across=S(93.84,96.22,t),bend=S(95.25,96.87,t),settle=S(96.02,97.36,t)
 const lower=1-settle,level=S(95.2,97.37,t)
 root.position.lerp(v(.682,1.018,.408),S(91.6,93.86,t))
 const start=root.position.clone()
 // Approach from above and in front. Curl the knees over the seat lip
 // before descending and settle the last few degrees over the hips.
 restOnCushion(root,seat)
 root.position.add(v(.062*lower*lower,.245*lower,.127*lower).applyQuaternion(root.quaternion))
 root.position.lerp(start,1-across)
 root.quaternion.slerp(new T.Quaternion(),1-S(93.84,96.58,t))
 root.rotateX(.069*fade(t,95.54,96.52,96.71,97.45))
 s.sit=bend
 s.headPitch*=1-level
 s.headYaw*=1-level
 s.roll*=1-level
 s.gazeX*=1-level
 s.gazeY*=1-level
}

const brace=(k,shift=0)=>({
 fingers:[[-.065,(k<0?.765:.823)-.155*shift,.395,.451],[-.007,.271,.452,.457],[.169,.024,.252,.322],[.228,.297,.456,.321]],
 thumb:[-46.756,-23.705,-41.748,-63.921,-41.418,-58.34,-66.602,-64.28,-54.86,-.54,.09,.91],
 twist:.066
})
const loose={
 fingers:[[-.084,.21,.34,.19],[-.013,.23,.42,.2],[.056,.24,.45,.22],[.112,.29,.48,.25]],
 thumb:[-46,-16,-60,-53,-25,-84,-51,-36,-105,-.86,.43,-.04],
 twist:0
}
export function seatHands(k,t,h,F,state,cross){
 const {root}=h
 // One hand at a time changes its grip. The index curls behind the
 // puffed sleeve, the thumb steadies the front. All offsets in hip mm.
 const change=k<0?94.17:94.92,press=S(change,change+.75,t)
 if(!press)return state
 const pose=(x,y,z,p,a,b,g)=>({
   p:root.localToWorld(v(k*x,y,z).multiplyScalar(.001)),
   q:root.quaternion.clone().multiply(new T.Quaternion().setFromEuler(new T.Euler(p,k*a,k*b,'YXZ'))),g
 })
 const arc=Math.sin(Math.PI*press)
 const firm=pose(152.623,93.96,84.126,.173,.256,-.496,brace(k,arc))
 if(press<1){
   const shift=cross(state,firm,press)
   // Unhook the index before moving up past the gathered puff.
   shift.g.fingers[0][1]-=.172*arc
   shift.p.add(v(k*.041*arc,0,(.021-.015*press)*arc).applyQuaternion(root.quaternion))
   return shift
 }
 // Wait until the cushion bears the weight. Uncurl and lift over the
 // bentwood arms before withdrawing towards the viewer's shoulders.
 const u=t-(k<0?97.49:97.58)
 if(u<=0)return firm
 const rise=S(0,.3,u),away=S(.13,.99,u)
 const lift=pose(199,135,89,.16,.24,-.51,brace(k,1.55))
 const retreat=k<0?pose(-110,17,734,-.235,-.71,-.93,loose):pose(714,8,275,-.18,.725,-.91,loose)
 return cross(cross(firm,lift,rise),retreat,away,.025)
}
````

## src/silkPhysics.js

````js
// Ribbon dynamics in millimetres. A 2D elastic lattice for each end, plus a
// third piece of bias tape stitched to the lid to keep the knot compact.
// Integrate at a fixed rate, independent of refresh and playback speed.
import {grasp,clasp,sat} from './grasp.js'
const {sqrt,hypot,sin,cos,abs,max,min,floor,PI}=Math
const S=(a,b,x)=>{let u=sat((x-a)/(b-a));return u*u*(3-2*u)}
const lerp=(a,b,t)=>a+(b-a)*t
export const rate=96, width=36, across=5, stride=3*across
const m=across>>1, dt=1/rate
const dist=(p,q)=>hypot(p[0]-q[0],p[1]-q[1],p[2]-q[2])
function arc(points){
 const a=[points[0]],l=[0]
 let len=0
 for(let i=1;i<points.length;i++){
   const A=points[max(0,i-2)],B=points[i-1],C=points[i],D=points[min(points.length-1,i+1)]
   for(let j=1;j<=7;j++){
     const t=j/7,b=1-t
     let p=B.map((v,k)=>lerp(v,C[k],t*t*(3-2*t))+.5*t*b*(b*(C[k]-A[k])-(D[k]-v)*t))
     len+=dist(p,a[a.length-1]);l.push(len);a.push(p)
   }
 }
 let h=1
 const at=d=>{
   while(h<l.length-1&&d>l[h])h++
   while(h>1&&d<l[h-1])h--
   const u=sat((d-l[h-1])/(l[h]-l[h-1]||1))
   return a[h-1].map((v,k)=>lerp(v,a[h][k],u))
 }
 return {len,at}
}
// The guides describe contact with the folded layers at the knot. They are
// sampled by distance *through* a guide, never by normalised texture UVs.
const lay=arc([[166,-198.4,0],[166,-165,0],[166,-92,0],[167.5,-76,0],
 [176.5,-60,0],[177,-23,0],[176.6,-6,0],[174,1,0],[166,2.5,0],[124,2.5,0],[49,2.5,0],[15,2.5,0]])
const throat=arc([[15,2.5,0],[7,4,0],[4.8,9,-1],[7.8,14,-2],[15,16,-3]])
const turn=arc([[15,43,-3],[7,41,0],[5,35,1],[8,29,5],[16,27,8]])
const ear=(d,k)=>{
 let h=S(0,64,d),b=k*3*h
 return arc([[15,16,-3],[15+.35*d,16+4*h,-3-14*h],[15+.76*d,18+7*h,-3-25*h],
 [15+d,25+15*h+b,-3-32*h],[15+.92*d,36+23*h+b,-3-33*h],[15+.69*d,42+26*h+b,-3-26*h],
 [15+.33*d,43+13*h,-3-13*h],[15,43,-3]])
}
const exit=[16,27,8]
const bight=lay.len+throat.len, material=95,tail=4
function makeEnd(k){
 const a=ear(90,k)
 const run=dist(exit,[99,33,73])
 const L=bight+a.len+turn.len+run,step=L/material
 return {k,step,rows:material+tail+1,span:width,grip:material,free:0}
}
function widthFrame(A,t,r){
 const lo=A.at(t-.25),hi=A.at(t+.25)
 const x=hi[0]-lo[0],y=hi[1]-lo[1],z=hi[2]-lo[2],n=hypot(x,y,z)||1,p=hypot(x,y)||1
 const a=sin(r),b=cos(r)
 return [(-b*z*x/n-a*y)/p,(-b*z*y/n+a*x)/p,b*p/n]
}
function setRow(F,i,c,w,f,strong=0,fold=0){
 const {k,span,begin}=F
 for(let j=0;j<across;j++){
   const e=(j-m)/m,b=e*.5*span,h=(begin+i*across+j)*3
   const y=fold*(e*e-.5)
   F.guidePos[h]=k*(c[0]+w[0]*b)
   F.guidePos[h+1]=c[1]+w[1]*b+y
   F.guidePos[h+2]=c[2]+w[2]*b
   F.weights[h/3]=f
   F.lock[h/3]=strong
 }
}
// Grip a material station, not the last vertex. The cut ends are free to
// overhang. The pad normal and the hand come from the same opposition frame.
function fingers(F,g,held){
 if(!held)return
 const {T,W,x,y,z}=g
 for(let i=material-4;i<F.rows;i++){
   const d=(i-material)*F.step
   const q=abs(i-material)
   const c=[(x+d*T[0])*F.k,y+d*T[1],z+d*T[2]]
   setRow(F,i,c,[W[0]*F.k,W[1],W[2]],q<2?1:q===2?.64:q===3?.22:.075,q<=1?1:0)
   // Keep the outer selvedges compliant beyond the actual contact patch.
   if(q<=1)for(let j of [0,across-1]){
     const n=F.begin+i*across+j
     F.lock[n]=0;F.weights[n]=.235
   }
 }
}
// The section inside the keeper has two hairpins and one folded loop.
// Determine the aperture by arc length. Once slack is exhausted let the
// lower hairpin roll across the lid. The solver is free between guides.
const join=lay.len-137
function threading(F,g){
 const k=F.k,px=abs(g.x),py=g.y,pz=g.z
 const L=F.grip*F.step-join
 const start=lay.at(join)
 function path(d){
   const r=max(0,d),advance=max(0,-d),closed=S(0,28,r)
   const offset=advance*.87
   const dz=pz*(advance/L)*.8
   const A=[6+advance,9+.18*offset,dz]
   const top=[16+advance,18+.18*offset,dz+3]
   const h=S(0,65,r),b=k*3*h
   const lift=S(22,68,r)
   const loop=[
     [15+.35*r,16+3*lift,-3-14*h],[15+.76*r,16+7*lift,-3-25*h],
     [15+r,21+19*lift+b,-3-32*h],[15+.92*r,26+33*lift+b,-3-33*h],
     [15+.69*r,28+39*lift+b,-3-31*h],[15+.33*r,28+12*lift,-3-27*h],
     [15,28,-3],[7,29,0],[5,35,1],[8,40,6],[16,41,13]
   ]
   const chain=[start,[lerp(start[0],A[0],.64),2.6,dz*.61],
     [15+advance,2.6+.14*offset,dz],[7+advance,4+.17*offset,dz],A,
     [8+advance,14+.18*offset,dz-.5],[top[0],lerp(top[1],16,closed),lerp(top[2],-3,closed)]]
   const end=[px,py,pz]
   const sag=6-2*g.m
   for(let j=0;j<loop.length;j++){
     let u=(j+1)*.011
     let vertex=loop[j].map((v,a)=>lerp(lerp(top[a],end[a],u),v,closed))
     chain.push(vertex)
   }
   let origin=chain[chain.length-1]
   for(let u of [.091,.32,.58,.824,.93,1]){
     const v=origin.map((x,j)=>lerp(x,end[j],u))
     v[1]-=sag*sin(PI*u)
     if(u>.80)for(let j=0;j<3;j++)v[j]=lerp(v[j],end[j]-g.T[j]*(j===0?k:1)*dist(v,end),S(.80,.93,u))
     chain.push(v)
   }
   return {A:arc(chain),closed,r,advance}
 }
 let lo=-135,hi=100,Q
 for(let i=0;i<11;i++){
   const param=(lo+hi)*.5
   Q=path(param)
   if(Q.A.len>L)hi=param
   else lo=param
 }
 return Q
}
function feed(F,g){
 const {k,step}=F
 if(g.u>clasp)return
 const {A,closed,r,advance}=threading(F,g)
 const curl=1-S(2.184,2.383,g.u),still=1-S(1.93,2.254,g.u)
 const span=137-advance
 const q0=span+throat.len,q1=A.len-dist(exit,[abs(g.x),g.y,g.z])-turn.len
 const tail=[k*g.W[0],g.W[1],g.W[2]]
 for(let i=0;i<=material-4;i++){
   const d=i*step,h=d-join
   let P,W,f,fold=0
   if(h<0){
     P=lay.at(d);W=[0,0,1]
     f=d<=205?.77*(.067+.933*still):.135*curl
   }else{
     P=A.at(h)
     const tailStart=lerp(span+25,q1+turn.len,closed)
     const w=S(tailStart-12,tailStart+75,h)
     const u=sat((h-q0)/max(5,q1-q0)),swell=sin(PI*u)
     const warp=closed*S(q0,q0+16,h)*(1-S(q1-15,q1,h))
     let dir=widthFrame(A,h,.178*sin(2*PI*u)+.098*k*swell)
     const pinch=S(9,30,P[0])*.2+.8
     W=tail.map((c,j)=>lerp(lerp(j===2?1:0,dir[j],warp)*pinch,c,w))
     const n=h-span
     const contact=1-S(12,36,abs(n-13))
     const tuck=(1-S(4,24,abs(h-q1-13)))*closed
     const loop=closed*S(q0-22,q0+4,h)*(1-S(q1-2,q1+18,h))
     const bridge=1-S(0,24,h-span)
     const outer=1-S(.027,.14,abs(u-.50))
     f=(.015+.48*contact+.364*tuck+.032*bridge+loop*(.032+.093*outer))*curl
     fold=(2.5*swell*loop-2.08*sin(PI*sat((h-tailStart)/(A.len-tailStart))))*curl
     // The end returning through the loop runs above its outgoing ply.
     // Keep the turned-up selvedge from sawing through the diagonal tail.
     const lift=S(-13,3,h-tailStart)*(1-S(36,83,h-tailStart))*closed
     P[1]+=2.4*lift
     f+=.26*lift
   }
   setRow(F,i,P,W,f,0,fold)
 }
 fingers(F,g,true)
}
// Lay the returning bight on the preceding ply. Gravity alone can push a
// whole row through another between integration steps as it hits the rug.
// These are soft contacts in a vertical section, in travel order along the
// satin. Reparameterise by length so the contact moves through the cloth.
const pull=[
 [166,-198],[166,-170],[166,-137],[166,-106],[171,-71],[178,-23],
 [176,-3],[169,3],[144,3],[94,3],[61,3],[54,9],[63,14],
 [114,12],[170,10],[211,0],[278,8],[351,28],[405,69],[449,97],[472,103]
]
const drop=[
 [166,-198],[219,-198],[231,-187],[218,-178],[190,-161],[180,-116],
 [179,-51],[178,-13],[174,1],[159,3],[134,3],[128,10],[138,15],
 [179,12],[206,-10],[243,-60],[290,-105],[349,-131],[413,-112],[458,-67],[471,-19]
]
const fold=[
 [166,-198],[268,-198],[292,-185],[269,-172],[219,-170],[197,-161],
 [187,-144],[184,-126],[184,-100],[184,-80],[189,-65],[199,-59],[215,-65],
 [258,-144],[308,-186],[366,-198],[428,-198],[461,-188],[459,-168],[429,-165],[390,-145]
]
const ground=[
 [166,-198],[309,-198],[334,-188],[326,-179],[302,-186],[279,-193],
 [266,-193],[249,-193],[227,-193],[207,-192],[196,-186],[196,-175],[212,-169],
 [268,-188],[325,-171],[385,-196],[457,-198],[482,-187],[470,-173],[425,-193],[371,-185]
]

function landing(F,g,table){
 const u=(g.u-clasp)/(table?2.29:1)
 if(u<-.05)return
 const f=S(-.05,.04,u),b=S(0,.164,u),c=S(.156,.34,u),d=S(.329,.636,u)
 const right=F.k===1
 const points=pull.map((p,i)=>{
   let [x,y]=p.map((v,j)=>lerp(lerp(lerp(v,drop[i][j],b),fold[i][j],c),ground[i][j],d))
   if(c&&c<1&&i>=7&&i<=13){
    // Clear the bead before the turn rolls outboard and can drop.
    const past=S(.63,1,c)
    x=lerp(lerp(drop[i][0],[183,184,185,188,196,210,247][i-7],S(0,.63,c)),fold[i][0],past)
    y=lerp(drop[i][1],fold[i][1],past)
   }
   if(i>12){
    if(table)x-=S(333,493,x)*(right?57:69)*b
    x+=F.k*8*S(14,18,i)*d
   }
   let z=table?(right?104:0):F.k*9+118
   z*=S(9+3*c,20,i)
   if(table){
    const away=S(166,278,x)*(right?79:-31)
    z=lerp(z,away+z*.05,b)
    if(i>2&&i<16)y+=[3,4,4,4,4,4,4,4,4,10,11,8,5][i-3]*d
    if(i>=18)y+=d*(i-18)*6
   }
   return [x,y,z]
 })
 const track=arc(points)
 for(let i=1;i<F.rows;i++){
   const s=i/(F.rows-1),h=s*track.len
   const c=track.at(h)
   const w=widthFrame(track,h,.27*(1-b)*S(.41,.68,s)).map((v,j)=>lerp(v,+(j===2),b*.87))
   const pin=S(.03,.145,u)
   const force=f*(.12+(table?.34:.14)*b)*(1-S(.6,.89,s)*(1-pin))
   const j=(F.begin+i*across)*3
   if(force>F.weights[j/3])setRow(F,i,c,w,force)
 }
}
function keeper(F,release){
 // An empty sleeve flattens after both bights have left it. Grow the
 // footprint along Z as the loop loses height, keeping its circumference.
 const H=55-38*release,R=34+11*release
 const curve=arc([[0,0,-.3],[0,0,-R*.68],[0,.13*H,-R*.96],[0,.54*H,-R],
   [0,.9*H,-R*.88],[0,H,-R*.54],[0,H,0],[0,H,R*.54],
   [0,.9*H,R*.88],[0,.54*H,R],[0,.13*H,R*.96],[0,0,R*.68],[0,0,.3]])
 for(let i=0;i<F.rows;i++){
   const c=curve.at(i*curve.len/(F.rows-1))
   const arch=S(.1,.82,c[1]/H),crease=sin(.79*i)*S(5,8,i)*(1-S(14,17,i))
   c[0]=release*(.29*c[2]+arch*5*crease)
   c[1]+=release*arch*(6*crease+2*sin(i*1.93))
   c[1]+=.96
   setRow(F,i,c,[1-.11*arch,arch*(.078*sin(i*.52)+.17*crease*release),.017-.18*release],1,1,arch*1.72)
 }
}
// All arrays and contact pairs are local to one simulation. Positions are
// never integrated from the wall clock. Seeking reads the same history.
export function loom(haunted=false,seed=null){
 const strips=[makeEnd(-1),makeEnd(1),{k:1,rows:23,span:27,step:7.3}]
 const left=strips[0],right=strips[1],seal=strips[2]
 let count=0
 for(const F of strips){F.begin=count;count+=F.rows*across}
 const vector=()=>new Float64Array(3*count)
 const x=vector(),prev=vector(),guidePos=vector(),weights=new Float64Array(count),lock=new Uint8Array(count)
 const inv=new Float64Array(count).fill(1)
 const links=[]
 for(const F of strips){
   Object.assign(F,{guidePos,weights,lock})
   const w=F.span/(across-1),d=F.step
   for(let i=0;i<F.rows;i++)for(let j=0;j<across;j++){
     const n=F.begin+i*across+j
     function link(a,b,l,c){links.push([n*3,(n-a*across-b)*3,l,c])}
     if(i)link(1,0,d,.003)
     if(j)link(0,1,w,.03)
     if(i&&j)link(1,1,hypot(w,d),.33)
     if(i&&j<across-1)link(1,-1,hypot(w,d),.33)
     // Compliant second-neighbour constraints resist sharp folds.
     if(i>=2)link(2,0,2*d,2.29)
     if(j>=2)link(0,2,2*w,1.87)
   }
 }
 const [head,tailIndex,rest,alpha]=[0,1,2,3].map(i=>Float64Array.from(links,l=>l[i]))
 const lambda=new Float64Array(links.length)
 function project(reverse){
   let a=reverse?links.length-1:0,inc=reverse?-1:1
   for(let j=0;j<head.length;j++,a+=inc){
     const p=head[a],q=tailIndex[a],w=inv[p/3],v=inv[q/3]
     const dx=x[p]-x[q],dy=x[p+1]-x[q+1],dz=x[p+2]-x[q+2]
     const l=sqrt(dx*dx+dy*dy+dz*dz)||1e-6
     const dl=(rest[a]-l-alpha[a]*lambda[a])/(w+v+alpha[a])
     lambda[a]+=dl
     const h=dl/l,wp=h*w,vq=h*v
     x[p]+=dx*wp;x[p+1]+=dy*wp;x[p+2]+=dz*wp
     x[q]-=dx*vq;x[q+1]-=dy*vq;x[q+2]-=dz*vq
   }
 }
 function guides(){
   for(let n=0,i=0;n<count;n++,i+=3){
     const f=weights[n]
     if(f>0){
       x[i]+=(guidePos[i]-x[i])*f
       x[i+1]+=(guidePos[i+1]-x[i+1])*f
       x[i+2]+=(guidePos[i+2]-x[i+2])*f
     }
   }
 }
 function obstacle(first,stop,k,finish){
   for(let n=first;n<stop;n++){
     const i=n*3
     let px=k?x[i]*k:abs(x[i]),py=x[i+1],pz=x[i+2]
     const side=k||Math.sign(x[i])||1
     let floor=-198.4
     // Rounded collision shell around the lip, stepped at the overhang.
     let sidewall=166.1+10.8*S(-77,-61,py)
     if(px<sidewall&&py<2.55){
       if(2.55-py<=sidewall-px)py=2.55
       else px=sidewall
     }
     if(haunted&&py<-45){
       const dx=px-(side>0?328:307),dz=pz-(side>0?-48:131),r=side>0?99:128
       const d=sqrt(dx*dx+dz*dz)||.001,top=side>0?-79:-147
       if(d<r&&py<top){
         if(top-py<r-d)floor=top
         else{px+=dx*(r/d-1);pz+=dz*(r/d-1)}
       }
       if(px>443)px=443
     }
     if(py<floor){
       py=floor
       if(finish){prev[i]=lerp(prev[i],x[i],.367);prev[i+2]=lerp(prev[i+2],pz,.367)}
     }
     x[i]=px*side;x[i+1]=py;x[i+2]=pz
   }
 }
 // Broad phase by transverse row, narrow phase on the two sampled surfaces.
 // Nonadjacent material only. Separate a pair in proportion to inverse mass.
 function separate(){
   const r=6.4
   for(let a=0;a<x.length;a+=stride){
     const p=a+6,owner=a<right.begin*3?0:a<seal.begin*3?1:2
     for(let b=a+stride;b<x.length;b+=stride){
       if(b-a<=stride*2&&owner===(b<right.begin*3?0:b<seal.begin*3?1:2))continue
       const q=b+6
       if(abs(x[p]-x[q])>45||abs(x[p+1]-x[q+1])>45||abs(x[p+2]-x[q+2])>45)continue
       for(let i=a;i<a+stride;i+=3)for(let j=b;j<b+stride;j+=3){
         let dx=x[i]-x[j],dy=x[i+1]-x[j+1],dz=x[i+2]-x[j+2],d=dx*dx+dy*dy+dz*dz
         if(d>r*r||d<1e-6)continue
         const v=inv[i/3],w=inv[j/3],h=(r/sqrt(d)-1)*.87/(v+w||1)
         dx*=h;dy*=h;dz*=h
         x[i]+=dx*v;x[i+1]+=dy*v;x[i+2]+=dz*v
         x[j]-=dx*w;x[j+1]-=dy*w;x[j+2]-=dz*w
       }
     }
   }
 }
 // A unilateral contact constraint remains after the no-slip pins open.
 // Project on the thumb envelope in opposed-pad coordinates. It supports
 // the cloth only until the bound edge has slid past the end of the digit.
 function support(F,g){
   if(g.u<=clasp||g.u>clasp+.146||haunted)return
   const {T,N,W,out,openWidth}=g
   const cx=g.x+T[0]*72*out,cy=g.y+T[1]*72*out,cz=g.z+T[2]*72*out
   for(let i=(F.begin+(F.grip-16)*across)*3;i<(F.begin+F.rows*across)*3;i+=3){
     let a=x[i]-cx,b=x[i+1]-cy,c=x[i+2]-cz
     let v=a*W[0]+b*W[1]+c*W[2]
     const j=sat((v+15)/32)
     const dx=a*T[0]+b*T[1]+c*T[2]-(-3+10*j),dz=v-(-15+32*j)
     const r=dx*dx+dz*dz
     if(r>238)continue
     const d=a*N[0]+b*N[1]+c*N[2]
     const plane=5.2*openWidth+.015-1.11*S(.018,.057,g.u-clasp)+Math.max(0,r-36)*.026
     if(d>plane){
       const h=d-plane
       x[i]-=N[0]*h;x[i+1]-=N[1]*h;x[i+2]-=N[2]*h
     }
   }
 }
 // A discrete curvature penalty on each warp strand and each cross row.
 // Counter-translate the two neighbours to avoid damping rigid translations.
 function flex(){
   for(const F of strips){
     let begin=F.begin*3,end=begin+F.rows*stride
     for(let i=begin;i<end;i+=3){
       if(!inv[i/3])continue
       let j=(i-begin)%stride
       for(let dim=0;dim<2;dim++){
         if(dim?(j===0||j===stride-3):(i<begin+stride||i>=end-stride))continue
         const d=dim?3:stride
         const a=dim?.116:.109
         for(let h=i;h<i+3;h++){
           let corr=a*(.5*(x[h-d]+x[h+d])-x[h])
           x[h]+=corr
           x[h-d]-=.5*corr;x[h+d]-=.5*corr
         }
       }
     }
   }
 }
 const history=[],rise={[-1]:0,1:0}
 function step(time,init=false){
   const t=haunted?time*2.29:time
   weights.fill(0);lock.fill(0)
   const gL=grasp(t,-1,haunted),gR=grasp(t,1,haunted)
   gL.y+=rise[-1];gR.y+=rise[1]
   feed(left,gL,haunted)
   feed(right,gR,haunted)
   landing(left,gL,haunted)
   landing(right,gR,haunted)
   keeper(seal,S(2.29,2.61,t))
   if(init)x.set(guidePos)
   for(let s of [left,right]){
     for(let j=0;j<across;j++){
       let n=s.begin+j
       lock[n]=1;weights[n]=1
       guidePos[n*3]=166.1*s.k;guidePos[n*3+1]=-198.4;guidePos[n*3+2]=(j-2)*9
     }
   }
   for(let i=0;i<count;i++)inv[i]=lock[i]?0:1
   if(!init){
     for(let i=0;i<x.length;i+=3){
       const dx=x[i]-prev[i],dy=x[i+1]-prev[i+1],dz=x[i+2]-prev[i+2]
       const damp=min(t>2.52?.958:t<2.20?.91:.98,(haunted?29:18)/(sqrt(dx*dx+dy*dy+dz*dz)||1))
       prev[i]=x[i];prev[i+1]=x[i+1];prev[i+2]=x[i+2]
       x[i]+=dx*damp;x[i+1]+=dy*damp-9810*dt*dt;x[i+2]+=dz*damp
     }
   }
   lambda.fill(0)
   for(let j=init?49:10;j>=0;j--){
     if(j&1)flex()
     project(j&1)
     guides()
     if(j===1||j===5||init&&j%4===0)separate()
     support(left,gL);support(right,gR)
     obstacle(0,right.begin,-1,!j)
     obstacle(right.begin,seal.begin,1,!j)
   }
   if(init)prev.set(x)
   if(!seed)history.push(Float32Array.from(x))
 }
 if(seed){
   x.set(seed.now);prev.set(seed.before)
 }else{
   step(0,true)
   for(let j=0;j<9;j++){history.pop();step(0)}
 }
 const output=new Float32Array(x.length)
 function sample(elapsed){
   const frame=min(haunted?270:398,max(0,elapsed*rate)),n=floor(frame),f=frame-n
   const end=Math.ceil(frame)
   while(history.length<=end)step(history.length*dt)
   const a=history[n],b=history[end]
   if(f===0)return a
   for(let i=0;i<a.length;i++)output[i]=lerp(a[i],b[i],f)
   return output
 }
 // Interactive branches start with the pose AND velocity of the same
 // material at take-over. Continue the solve while playback is held,
 // so fingers can raise a single tail without paying out more ribbon.
 function fork(time){
   const n=floor(time*rate)
   sample(time)
   return loom(false,{now:history[n],before:history[max(0,n-1)],t:n*dt})
 }
 let last=seed?.t||0,residual=0
 function move(time,elapsed,drag){
   const interval=max(0,time-last),duration=max(interval,min(.125,elapsed))
   residual+=duration
   let advances=max(0,floor(residual/dt))
   if(!advances&&interval>0)advances=1
   residual=max(-dt,residual-advances*dt)
   for(let j=1;j<=advances;j++){
     const moment=last+interval*j/advances
     for(let k of [-1,1]){
       const target=(drag?.side===k?drag.mm:0)*(1-S(1.893,2.265,moment))
       rise[k]+=(target-rise[k])*.094
     }
     step(moment)
   }
   last=time
   return x
 }
 return {strips,history,sample,fork,move,rise}
}
````

## src/skinSurface.js

````js
import * as T from 'three'
import {paint,rng,TAU} from './atelier.js'
const {sin,cos,min}=Math

// The UV layout is in relaxed millimetres. Pigment and height use the
// same seeded paths. A fold is mainly a change of slope, with only a
// little haemoglobin visible at the bottom of the crease.
function draw(g,W,H,rays,palm,relief){
 const R=rng(palm?92751:47445),scale=W/144
 g.save()
 g.fillStyle=relief?'#808080':palm?'#f5cbb7':'#efc6b1'
 g.fillRect(0,0,W,H)
 g.setTransform(scale,0,0,-scale,85*scale,184*scale)
 g.lineCap='round';g.lineJoin='round'
 function stain(x,y,a,b,tint,amount){
   g.save();g.translate(x,y);g.scale(a,b)
   const f=g.createRadialGradient(0,0,0,0,0,1)
   f.addColorStop(0,tint);f.addColorStop(1,tint+'00')
   g.globalAlpha=amount;g.fillStyle=f;g.fillRect(-1,-1,2,2)
   g.restore()
 }
 function line(path,width,tint,amount,shift=0){
   const [x,y]=path[0],[a,b]=path.at(-1)
   const grad=g.createLinearGradient(x,y,a,b)
   grad.addColorStop(0,tint+'00');grad.addColorStop(.27,tint)
   grad.addColorStop(.71,tint);grad.addColorStop(1,tint+'00')
   g.strokeStyle=grad;g.lineWidth=width;g.globalAlpha=amount
   g.beginPath();g.moveTo(x,y+shift)
   for(let j=1;j<path.length-1;j++){
     const [u,v]=path[j],[r,s]=path[j+1]
     g.quadraticCurveTo(u,v+shift,(u+r)*.5,(v+s)*.5+shift)
   }
   g.lineTo(a,b+shift);g.stroke();g.globalAlpha=1
 }
 function fold(points,size=1,strength=1){
   const low=relief?'#141414':'#a25242',high=relief?'#ffffff':'#ffefda'
   line(points,1.22*size,low,(relief?.122:.061)*strength)
   line(points,.31*size,low,(relief?.255:.127)*strength)
   line(points,.42*size,high,(relief?.18:.101)*strength,.39*size)
   line(points,.21*size,high,(relief?.12:.078)*strength,-.32*size)
 }
 if(!relief){
   const color=rng(1138)
   for(let i=0;i<3150;i++){
     const size=i<350?11:i<1600?3.5:1.2
     stain(color()*137-80,color()*232-52,.75+size*color(),1.1+size*color(),
       color()<.48?'#c66e54':'#fff6d9',.032+.056*color())
   }
   if(palm){
     stain(-26,32,26,33,'#db6258',.39)
     stain(-20,39,12,25,'#ffd8ba',.31)
     stain(5,41,26,40,'#ffefcd',.49)
     stain(26,40,15,36,'#d56156',.38)
     stain(-9,63,28,10,'#c9504c',.19)
   }else{
     stain(2,34,39,54,'#fff4e3',.19)
     stain(-36,43,19,27,'#bd7765',.17)
     stain(-29,24,12,18,'#617f91',.162)
     stain(-48,47,11,23,'#ffd9b0',.27)
     stain(-20,51,15,23,'#fff0c8',.20)
     stain(-8,-1,28,19,'#7c8e93',.132)
     stain(22,8,7,12,'#ffc99a',.22)
     for(let j=0;j<43;j++){
       const x=color()*68-35,y=color()*139-13
       stain(x,y,.19+color()*.56,.23+color()*.45,'#924327',.08+color()*.14)
     }
   }
 }
 if(!palm){
   // Translucent veins running diagonally between the extensor tendons.
   // The broader, cooler wash sits under a very shallow raised centre.
   const arcs=[
    [[-14,-31],[-15,-5],[-18,10],[-15,28],[-21,38],[-16,48],[-19,61],[-17,73]],
    [[-17,31],[-12,38],[-2,43],[2,57],[0,75]],
    [[9,-28],[9,-5],[13,6],[12,25],[16,35],[15,44],[20,54],[18,70]],
    [[13,22],[7,28],[5,40],[-5,45],[-12,41]],
    [[-18,7],[-21,17],[-29,22],[-31,31],[-37,36],[-40,43]],
    [[-29,22],[-26,34],[-28,43],[-22,52],[-23,59],[-16,66]],
    [[-17,45],[-10,49],[-3,57],[0,66]],
    [[17,36],[22,43],[24,53],[22,57],[23,62]]
   ]
   for(const [i,pts] of arcs.entries()){
     for(const [width,a] of [[6.5,.028],[4.1,.036],[2.8,.044],[1.6,.027],[.8,.018]]){
       line(pts,width,relief?'#ffffff':'#507f80',a*(relief?2.14:1.04)*(i>=5?.55:1))
     }
   }
   // Fine, interrupted folds arch over the flexing base of the thumb.
   for(const path of [
      [[-47,54],[-42,55],[-37,59],[-35,63],[-35.5,66]],
      [[-43,59],[-39,60],[-36,64],[-36,67]],
      [[-48,52],[-42,54],[-40,54],[-37,57]]
   ])fold(path,.74,.53)
   // Gliding tendons along the thumb and the index separate the two
   // planes of the web. Keep their highlights broad at the wrist.
   for(const path of [
     [[-21,0],[-23,16],[-28,26],[-35,34],[-44,45],[-54,59]],
     [[-13,2],[-11,16],[-12,29],[-20,43],[-27,58],[-29,77]],
     [[-27,3],[-31,18],[-37,29],[-45,38],[-54,52],[-61,66]]
   ]){
     line(path,8.6,relief?'#dedede':'#fff2d5',relief?.077:.077)
     line(path,4.8,relief?'#ffffff':'#ffe5bf',relief?.082:.056)
   }
   for(const path of [
     [[-15,3],[-20,5],[-23,8],[-30,11]],
     [[-16,6],[-21,8],[-24,10],[-27,11]],
     [[1,2],[9,3],[16,1],[23,-1],[28,-3]],
     [[-5,-4],[4,-3],[15,-4.1],[22,-6]]
   ])fold(path,.6,.29)
 }else{
   for(const [y,s] of [[-5.3,.40],[.8,.75],[4.7,.27]])
     fold([[-24,y+1.8],[-16,y+.1],[-9,y-.9],[-4,y+.12],[11,y+1.4],[24,y-.3]],.93,s)
   fold([[-23,3],[-12,11],[-6,20],[-3,31],[-4,41],[-7,49],[-14,55],[-22,58],[-34,61]],1.7,1.24)
   fold([[-30,58],[-18,56.9],[-7,54],[-1,53],[14,50],[28,46],[38,41]],1.15,1.18)
   fold([[-15,77],[-9,72],[-6,69],[9,63],[26,62],[38,57]],1.45,1.13)
   fold([[-1,13],[1,26],[1,37],[5,46],[4,62]],.82,.59)
   fold([[-17,8.8],[-11,14],[-7,20],[-6,23]],.54,.73)
   fold([[-3.7,36],[-5.4,43],[-8.1,47],[-13,52]],.64,.65)
   fold([[-10.3,23],[-14,21],[-19,17]],.45,.52)
   // The transverse folds split before the base of each finger. These
   // shorter branches terminate in the pads and do not encircle the digit.
   for(const path of [
     [[-30,62],[-19,58],[-17,58],[-9,55]],
     [[-24,59],[-19,56],[-12,55],[-9,53],[-8,51]],
     [[-22,51],[-14,52],[-10,51],[-5,49]],
     [[-16,63],[-7,61],[-5,59],[0,53],[5,51]],
     [[22,61],[13,62],[5,66],[-5,68],[-11,74]],
     [[14,50],[18,47],[24,45],[32,40]],
     [[9,49],[7,43],[8,38],[12,27]],
     [[-9,8],[-6,18],[-2,22],[0,32]],
     [[-4,31],[-3,37],[-6,45],[-9,47]],
     [[-10,16],[-6,26],[-6,30],[-4,33]],
     [[-11,20],[-13,31],[-14,35],[-21,43]],
     [[3,16],[3,24],[7,31],[10,34]]
   ])fold(path,.65,.65)
   for(let i=0;i<39;i++){
     const x=R()*56-28,y=R()*48+15,length=R()*7+5
     const slope=(x<0?.52:-.56)+.65*(R()-.5)
     fold([[x,y],[x+length*.48,y+length*slope*.58],[x+length,y+length*slope]],.51,.28)
   }
   for(let i=0;i<63;i++){
     const h=R()*2.95-1.56,a=12+R()*18,l=R()*3.5+1.4
     const x=-29+a*cos(h),z=31+21*sin(h)
     fold([[x,z],[x+l*sin(.7*h),z-l],[x+l*sin(.55*h)*1.65,z-1.8*l]],.45,.20+R()*.26)
   }
 }
 for(let i=0;i<rays.length;i++){
   const [x,,s,a,b,c,r,n]=rays[i],end=s+a+b+c,thumb=i===4
   if(!relief){
     stain(x,end-7,r*1.2,13,'#d96253',palm?.43:.40)
     stain(x,end-9,r*.64,7,'#ffe2c4',palm?.48:.17)
     stain(x,s+a*.60,r*.74,12,'#fff1db',.25)
     stain(x-.1*r,s+a+.54*b,r*.71,9,'#fff2da',.24)
     if(!palm){
       stain(x-r*.74,end-7,r*.4,7,'#b44b3e',.21)
       stain(x+r*.74,end-7,r*.4,7,'#b44b3e',.18)
     }
   }else if(palm){
     // Nested ridges flatten near the nail and curl around the pad centre.
     // They contribute only a few microns of height. Mipmaps resolve them
     // away when the hand leaves close focus.
     for(let k=1;k<17;k++){
       const p=[]
       for(let j=0;j<=56;j++){
         const a=j/56*TAU-2.09
         const h=sin(a)*k*.57
         p.push([x+.62+h*.137+.411*k*cos(a),end-.412*c+h+.76*cos(2*a)*min(1,k/7)])
       }
       g.beginPath();g.moveTo(...p[0])
       for(const q of p)g.lineTo(...q)
       g.lineWidth=.18;g.strokeStyle='#626262'
       g.globalAlpha=.16*(1-(k/17)**3);g.stroke()
     }
     g.globalAlpha=1
   }
   for(let j=0;j<3;j++){
     if(thumb&&j===0)continue
     const joint=s+[palm?5:0,a,a+b][j],mcp=j===0,l=j===2?.77:1
     if(!relief){
       stain(x,joint,r*1.42,11*l,'#cf6555',mcp?.34:.31)
       stain(x-.6,joint+.8,r*.55,5.2*l,'#ffefd4',.42)
       if(!palm){
         stain(x-r*.59,joint-1,r*.44,6*l,'#b85345',.19)
         stain(x+r*.58,joint+1,r*.39,5.3*l,'#ac5342',.22)
       }
     }
     const angle=(R()-.5)*.23+(thumb&&j===1?.13:0)
     const width=r*l*(mcp?.91:thumb?.96:1.02)
     // An oblique flexion crease and fine interrupted branches. The
     // metacarpal heads stretch on a closed fist, leaving fewer folds.
     for(let q=0;q<(palm?3:mcp?6:9);q++){
       const primary=q===0,delta=primary?0:(q%2?1:-1)*(.69+R()*(mcp?2.7:2.45))*l
       const center=x+(primary?0:(R()-.5)*width*.88)
       const half=width*(primary?.93:.27+R()*.45),phase=R()*TAU,slope=angle+.22*(R()-.5)
       const curve=(palm?1:-1)*(.64+R()*.85)*(q===2?-1:1)
       const pts=[]
       for(let k=-6;k<=6;k++){
         let u=k/6
         pts.push([center+half*u,joint+delta+half*u*slope+curve*u*u+.23*sin(4*u+phase)+R()*.18])
       }
       fold(pts,(primary?1.05:.46+.55*R())*l,(palm?1.04:mcp?.84:.95)*(primary?1:.42+.26*R()))
     }
     for(let h of [-1,1]){
       const edge=x+h*width*.69,p=joint+h*angle*width*.72
       fold([[edge+h*2,p-1.45],[edge,p-.65],[edge-h*3.6,p-.31],[x,p+.52]],.66,.64)
       fold([[edge+h*2,p+2],[edge,p+1.69],[edge-h*1.6,p+.85],[x,p+.65]],.65,.71)
       if(!palm){
         for(let j=0;j<8;j++){
           const a=edge-h*R()*width*.6,b=p+R()*5.6-2.8
           fold([[a+h*2.1,b-1.68],[a,b],[a-h*.3,b+.8],[a-h*1.3,b+1.9]],.49,.31)
         }
       }
     }
   }
   if(!palm){
     const surround=[]
     for(let j=-24;j<=24;j++){
       const h=j/24*2.19
       surround.push([x+n*.87*sin(h),end-c*(.407+.297*cos(h))])
     }
     // The proximal nail fold joins the skin, with no outline on the pad.
     line(surround,1.33,relief?'#ffffff':'#c06255',.23)
     line(surround,.52,relief?'#aaaaaa':'#983e35',.18)
     const smile=[]
     for(let j=-12;j<=12;j++){
       const h=j/12
       smile.push([x+h*n,end-c*(.154+.135*h*h)])
     }
     line(smile,.83,relief?'#4d4d4d':'#9b332a',.13)
     line(smile,.35,relief?'#141414':'#773029',.14)
   }
 }
 // Fine skin grain is drawn at a much lower contrast than the landmarks.
 g.globalAlpha=relief?.077:.048;g.lineWidth=.14
 for(let i=0;i<5000;i++){
   const x=R()*135-80,y=R()*224-45
   g.strokeStyle=R()<.51?'#fffaf1':relief?'#333333':'#893e2f'
   g.beginPath();g.moveTo(x,y)
   g.quadraticCurveTo(x+.75,y+(R()-.5)*.6,x+.51+R()*1.12,y+(.5-R())*2)
   if(R()<.37)g.lineTo(x+2.19,y+(R()-.5)*1.1)
   g.stroke()
 }
 g.restore()
}
function reliefAtlas(rays){
 const tex=paint(1152,1920,(g,w,h,R)=>{
   draw(g,w,h,rays,false,true)
   const map=g.getImageData(0,0,w,h),dst=map.data
   draw(g,w,h,rays,true,true)
   const src=g.getImageData(0,0,w,h).data
   for(let i=0;i<dst.length;i+=4){
     const grain=R()+R()-1,pores=R()<.033?1:0
     dst[i]+=grain*2.8-pores*3
     dst[i+1]=src[i]+grain*2.3-pores*2
     dst[i+2]=128+grain*65-pores*13
   }
   g.putImageData(map,0,0)
 })
 tex.colorSpace=T.NoColorSpace
 return tex
}

// A 32 mm repeating patch of epidermis. The channels are independent:
// cutaneous colour, the relief of intersecting furrows and pore roughness.
// Mipmap the patch before projection so that its fine structure disappears
// naturally as the hand moves away from the camera.
function epidermis(){
 const size=512,R=rng(249116),pixels=new Uint8Array(size*size*4)
 const table=Float32Array.from({length:65536},()=>R()*2-1)
 const hermite=x=>x*x*(3-2*x)
 function noise(x,y,n){
   const px=x*n,py=y*n,ix=Math.floor(px),iy=Math.floor(py)
   const a=hermite(px-ix),b=hermite(py-iy),mask=n-1
   const left=ix&mask,right=(ix+1)&mask,low=(iy&mask)<<8,high=((iy+1)&mask)<<8
   return (1-b)*(table[low+left]*(1-a)+table[low+right]*a)
         +b*(table[high+left]*(1-a)+table[high+right]*a)
 }
 for(let j=0,i=0;j<size;j++)for(let k=0;k<size;k++,i+=4){
   const x=k/size,y=j/size
   const warm=noise(x,y,16)*.56+noise(x,y,32)*.5+noise(x,y,64)*.32
   const broad=noise(y+.31,x+.51,8),fine=noise(x,y,128)
   const cell=noise(x+.0021*warm,y+.0032*broad,64)
   const seam=Math.max(0,1-4.1*Math.abs(cell+.15*fine))
   const branch=Math.max(0,1-3.3*Math.abs(noise(y,x,32)+.18*cell))
   const pore=R()<.033?1:0,grain=R()+R()-1
   pixels[i]=128+64*warm+37*fine
   pixels[i+1]=143+18*grain-60*seam-27*branch-52*pore+16*fine
   pixels[i+2]=131+51*grain+33*broad+24*cell-43*pore
   pixels[i+3]=255
 }
 const map=new T.DataTexture(pixels,size,size)
 map.wrapS=map.wrapT=T.RepeatWrapping
 map.generateMipmaps=true;map.minFilter=T.LinearMipmapLinearFilter
 map.magFilter=T.LinearFilter;map.anisotropy=2;map.needsUpdate=true
 return map
}

export function skinMaterial(rays){
 const relief=reliefAtlas(rays),grain=epidermis()
 const pigment=palm=>paint(palm?864:1152,palm?1440:1920,(g,w,h)=>draw(g,w,h,rays,palm,false))
 const palm=pigment(true)
 const skin=new T.MeshPhysicalMaterial({color:0xfffcfb,roughness:.552,ior:1.402,
   specularIntensity:.83,vertexColors:true,map:pigment(false)})
 skin.defines.SKIN_BACKSCATTER=1
 skin.onBeforeCompile=shader=>{
   shader.uniforms.palmMap={value:palm}
   shader.uniforms.skinHeight={value:relief}
   shader.uniforms.epidermalMap={value:grain}
   const vary='varying vec2 facing; varying vec3 skinCoord,skinAxis;\n'
   shader.vertexShader='attribute vec2 dorsal; attribute vec3 restSkin,restAxis;\n'+vary+shader.vertexShader
     .replace('#include <begin_vertex>',`#include <begin_vertex>
      facing=dorsal;
      skinCoord=restSkin/32.;
      skinAxis=restAxis*restAxis;`)
   // Scatter the red wavelengths further across the light terminator.
   // This replaces only the diffuse lobe. GGX, light falloff, shadow maps
   // and ambient illumination are evaluated by the physical material.
   const lights=T.ShaderChunk.lights_physical_pars_fragment.replace(
     'reflectedLight.directDiffuse += irradiance * BRDF_Lambert( material.diffuseColor );',`
       float ndlSkin=dot(geometryNormal,directLight.direction);
       float thinSkin=smoothstep(.471,.681,vMapUv.y)+.48*facing.y;
       vec3 scatterWidth=vec3(.31,.149,.101)*(.71+.62*thinSkin);
       vec3 scaleSkin=1./(1.+scatterWidth);
       vec3 skinIrradiance=max(vec3(0.),ndlSkin+scatterWidth)*scaleSkin*scaleSkin;
       float throughSkin=saturate(-dot(geometryViewDir,directLight.direction));
       skinIrradiance+=vec3(.123,.021,.009)*thinSkin*throughSkin*throughSkin*saturate(.38-ndlSkin)*smoothstep(-.83,-.47,ndlSkin);
       reflectedLight.directDiffuse+=directLight.color*mix(vec3(dotNL),skinIrradiance,.68)
          *BRDF_Lambert(material.diffuseColor);`)
   shader.fragmentShader='uniform sampler2D palmMap,skinHeight,epidermalMap;\n'+vary+shader.fragmentShader
    .replace('#include <lights_physical_pars_fragment>',lights)
    .replace('#include <map_fragment>',`
      float dorsum=smoothstep(-.49,.51,facing.x);
      vec3 poreAxis=skinAxis*skinAxis;
      poreAxis/=max(.001,dot(poreAxis,vec3(1.)));
      vec3 pores=poreAxis.x*texture2D(epidermalMap,skinCoord.zy).rgb+
                 poreAxis.y*texture2D(epidermalMap,skinCoord.xz).rgb+
                 poreAxis.z*texture2D(epidermalMap,skinCoord.yx).rgb-vec3(.5);
      vec3 skinData=texture2D(skinHeight,vMapUv).rgb;
      vec3 pigment=mix(texture2D(palmMap,vMapUv).rgb,texture2D(map,vMapUv).rgb,dorsum);
      vec2 atlasMM=vMapUv*vec2(144.,240.)-vec2(85.,56.);
      float radialStretch=(1.-smoothstep(-35.,-21.,atlasMM.x))*(1.-smoothstep(37.,60.,atlasMM.y));
      pigment=mix(pigment,mix(vec3(.866,.518,.412),vec3(.836,.518,.408),dorsum),.35*radialStretch);
      diffuseColor.rgb*=pigment*(.977+.046*skinData.b);
      diffuseColor.rgb*=1.-vec3(.111,.103,.079)*pores.r+.094*pores.g;
      diffuseColor.rgb*=1.-vec3(.242,.329,.337)*facing.y;`)
    .replace('#include <roughnessmap_fragment>',`
      #include <roughnessmap_fragment>
      roughnessFactor+=.082*(skinData.b-.5)+.045*(1.-dorsum)+.062*facing.y+.21*pores.b-.062*pores.g;`)
    .replace('#include <normal_fragment_maps>',`
      #include <normal_fragment_maps>
      // Reconstruct a surface gradient in millimetres. Attenuate relief
      // near the silhouette, where a single pixel covers a long skin arc.
      vec3 dxSkin=dFdx(-vViewPosition)*1000.,dySkin=dFdy(-vViewPosition)*1000.;
      float skinH=(mix(skinData.g,skinData.r,dorsum)-.50)*.76*(1.-.64*radialStretch)
          +(.067+.028*dorsum)*pores.g;
      vec3 r1Skin=cross(dySkin,normal),r2Skin=cross(normal,dxSkin);
      float detSkin=dot(dxSkin,r1Skin);
      vec3 gradSkin=(r1Skin*dFdx(skinH)+r2Skin*dFdy(skinH))*sign(detSkin)/max(.00036,abs(detSkin));
      float strengthSkin=smoothstep(.12,.63,abs(dot(normal,normalize(vViewPosition))));
      normal=normalize(normal-strengthSkin*gradSkin/(1.+2.26*length(gradSkin)));`)
 }
 return skin
}
````

## src/solstice.js

````js
import * as T from 'three'
import {v,rng,group,mat,mesh,cloth,lathe,ellipse,ring,shade,tube,block,cyl,rod,bake,gold,gold2,paint,grain,TAU,smooth as S} from './atelier.js'
// A brass travelling candlestick with a cut orange, holly and cassia.
export function solstice(scene){
 const random=rng(44),base=group(scene,-.494,.461,1.83),s=group(base)
 const wax=mat(0xe6bb89,.67,0,{emissive:0xd6662d,emissiveIntensity:.1})
 const metal=mat(0xb37634,.29,.86)
 lathe(s,metal,0,0,0,[[0,.001],[.063,.001],[.074,.004],[.075,.011],[.072,.014],[.066,.011],[.051,.006],[.042,.007],[.028,.018],[.016,.025],[.02,.044],[.036,.057],[.042,.066],[.028,.069],[0,.069]],42)
 for(let [y,r] of [[.009,.073],[.012,.071],[.018,.029],[.034,.018],[.059,.038],[.067,.042]])ring(s,gold,0,y,0,r,.0015,40)
 const loop=ring(s,gold2,-.068,.038,0,.029,.0042,34);loop.rotation.x=0
 const ivory=lathe(s,wax,0,0,0,[[.001,.064],[.026,.064],[.026,.077],[.025,.164],[.023,.175],[.019,.174],[.016,.165],[.01,.163],[0,.163]],56)
 let a=ivory.geometry.attributes.position
 for(let i=0;i<a.count;i++){
   const th=Math.atan2(a.getX(i),a.getZ(i))
   a.setY(i,a.getY(i)+S(.13,.17,a.getY(i))*(.004*Math.sin(4*th)+.004*Math.sin(7*th)))
 }
 for(let j=0;j<12;j++){let th=j*2.4
  let x=.0246*Math.cos(th),z=.0246*Math.sin(th),h=.008+.057*Math.pow(random(),3)
  ellipse(s,wax,x,.162-h*.41,z,.0034,h*.69,.0034,10)}
 tube(s,mat(0x231710),[[0,.162,0],[0,.178,0],[-.005,.183,0]],.0016)
 const flame=lathe(base,new T.MeshBasicMaterial({color:new T.Color(8,3.2,.69)}),0,.174,0,[[.001,0],[.005,.004],[.006,.012],[.004,.017],[.0001,.035]],12)
 const halo=paint(128,128,(g,w,h)=>{let r=g.createRadialGradient(64,64,1,64,64,64);for(let [x,c] of [[0,'#ffcc83cc'],[.13,'#ff8f3580'],[.39,'#ff732533'],[1,'#ff5c1700']])r.addColorStop(x,c);g.fillStyle=r;g.fillRect(0,0,w,h)})
 let glow=new T.Sprite(new T.SpriteMaterial({map:halo,transparent:true,depthWrite:false,blending:T.AdditiveBlending}))
 base.add(glow);glow.position.set(0,.189,.007);glow.scale.set(.256,.284,1)
 shade(base,0,.0015,0,.221,.21,.96)
 const herb=group(scene,.433,.462,2.126),plant=group(herb)
 const leaves=[0x223519,0x254723,0x395332].map(c=>mat(c,.39,.05,{side:T.DoubleSide})),red=mat(0xab190f,.27),brown=mat(0x5b321d,.81),stem=mat(0x657238,.51)
 for(let b=0;b<13;b++){
  let t=group(plant,.017*(random()-.5),.015,.013*(random()-.5))
  let a=TAU*random(),length=.074+random()*.094;t.rotation.y=a;t.rotation.x=(random()-.64)*.26
  let f=(u,g)=>{const d=g*2-1,w=(Math.pow(Math.max(.0,Math.sin(u*Math.PI)),.65)*.015+.005*Math.pow(Math.max(0,Math.cos(TAU*(u*4.25+d*.2))),3))
    return v(d*w,.007*Math.sin(Math.PI*u)-.004*d*d+.004*Math.sin(u*12+d*3),u*length)}
  cloth(t,leaves[b%3],f,26,6)
  tube(t,stem,Array.from({length:10},(_,i)=>f(i/9,.5).toArray()),.00052,12,4)
 }
 for(let j=0;j<12;j++){
  let t=j*2.4,r=.011+.024*random(),x=Math.cos(t)*r,z=Math.sin(t)*r,y=.028+random()*.019
  ellipse(plant,red,x,y,z,.01,.0095,.01,14);ellipse(plant,brown,x,y+.009,z,.002,.0011,.002,8)
 }
 for(let i=0;i<2;i++){
  let c=group(plant,-.081+i*.011,.011+i*.006,-.008+i*.015);c.rotation.y=1.26+.11*i;c.rotation.x=.021*i
  let bark=mat(i?0x7f371b:0x924921,.77,0,{side:T.DoubleSide})
  cloth(c,bark,(t,u)=>{let r=.001+.0069*t,a=t*9.7;return v(Math.cos(a)*r,Math.sin(a)*r,(u-.5)*.138+.002*Math.sin(a*6))},50,6)
 }
 const fruit=paint(256,256,(g,w,h,R)=>{
  g.fillStyle='#a44616';g.fillRect(0,0,w,h)
  for(let j=0;j<11;j++){
   let a=j*TAU/11;g.fillStyle=j%2?'#c97426':'#ce7f2a';g.strokeStyle='#f1ba6b';g.lineWidth=4
   g.beginPath();g.moveTo(128,128);g.arc(128,128,115,a,a+TAU/11);g.closePath();g.fill();g.stroke()
   for(let i=0;i<100;i++){let r=Math.sqrt(R())*104,b=a+.52*R();g.fillStyle='#ea9f57';g.fillRect(128+r*Math.cos(b),128+r*Math.sin(b),R()*6,2)}
  }grain(g,w,h,R,35)
 })
 let slice=cyl(plant,mat(0xffffff,.78,0,{map:fruit}),-.119,.009,.042,.042,.006);slice.rotation.x=-.11
 ring(plant,gold2,-.119,.009,.042,.041,.0014).rotation.x=Math.PI/2-.11
 shade(herb,-.038,.001,0,.42,.239,.84)
 bake(s);bake(plant)
 return F=>{
 const t=F.time<245?F.time:F.time-245
 base.position.z=1.843+.278*S(270,273,F.time)
 base.position.x=-.516+.015*S(270,273,F.time)
 flame.visible=glow.visible=F.room>.02
 let strength=(.91+.089*Math.sin(7.3*t)+.041*Math.sin(15.88*t))*F.room
 flame.rotation.z=.145*Math.cos(5.2*t)+.074*Math.sin(9.5*t)
 flame.scale.y=strength;wax.emissiveIntensity=strength*.225;glow.material.opacity=.69*strength
 }
}
````

## src/sound.js

````js
import {v,rng,clamp,mix,fade,smooth as S} from './atelier.js'
import {walks} from './footing.js'
// All clips are edits from Sound. Time spans refer to the cut MP3 masters.
const underTree=[1.57,.227,-.22],gift=[1.39,.175,.55],box=[.33,.63,1.884],chair=[.2,.252,-.36]
const numbers='One Two Three Four Five Six Seven Eight Nine'.split(' ')
import {lines,counts as beats,found,unison} from './dollVoice.js'
export const captions=[
 [54.65,60.09,'To my dearest friend. Merry Christmas. — Unaria','致我最亲爱的朋友。圣诞快乐。  — Unaria'],
 [83.69,88.89,'Merry Christmas! My name is Eleanor. Will you play with me?','圣诞快乐！我叫埃莉诺。你愿意陪我玩吗？'],
 [89.5,92.04,'Eleanor loves playing hide-and-seek.','埃莉诺最喜欢玩捉迷藏。'],
 [135.3,137,'You found me!','你找到我啦！'],[139.33,141.27,'Now it’s my turn.','现在轮到我了。'],
 ...numbers.map((n,i)=>[beats[i],beats[i]+(i===8?1.15:1.03),n+'.','一二三四五六七八九'[i]+'。']),
 [167.89,169.29,'Ten.   ↘','十。　〔右耳后方〕'],[216.81,219.24,'We found you.','我们找到你了。'],
 [281.35,285.1,'I’m already sitting on your lap.','我已经坐在你腿上了。']
]
function score(){
 let events=[],R=rng(814)
 function event(t,id,start,duration,gain,pos=null,rate=1,wet=.14){
  events.push({t,id,start,duration,gain,pos,rate,wet})
 }
 const f=(t,s,d,g,p,r=1)=>event(t,'foley',s,d,g,p,r)
 const tap=(t,p,g=.3,r=1)=>{const s=[10.14,10.53,10.912,11.23,11.55,11.89,12.275,12.74,13.26,13.84][Math.floor(R()*10)];f(t,s,.229,g,p,r)}
 const foot=(t,x,z)=>tap(t,[x,.03,z],.4,.54+R()*.1)
 for(let t of walks[0].slice(0,6))foot(t,.49+.15*(t-49),2.91-.43*(t-49))
 f(14.58,.17,.75,.28,[-.295,.56,1.94])
 f(45.1,9.12,.68,.28,box);f(56.45,4.003,.91,.49,gift)
 f(60.73,3.16,1.5,.61,[1.375,.235,.54],.92);f(62.26,4.67,1.78,.73,[1.361,.22,.503],1.11)
 f(62.881,3.22,.874,.32,[1.632,.126,.559],1.04);f(63.013,4.5,.736,.284,[1.14,.119,.56],.94)
 f(64.23,15.41,2.364,.34,gift,1.127);f(65.42,4.77,1.419,.36,[1.38,.195,.438],1.19);f(71.5,5.55,1.06,.34,gift)
 f(79.63,7.33,2.21,.73,[1.39,.646,.67],1.07)
 for(const [at,source,span,level,send] of lines)event(at,'doll',source,span,level,at<100?[1.39,.71,.633]:underTree,1,send)
 f(89.84,4.6,2.03,.26,gift)
 for(let t of walks[1])foot(t,1.19-.34*(t-92.73),.695)
 f(97.42,15.35,2.31,.37,chair,.92)
 event(102.21,"rafters",.274,2.02,1.09,[3.61,1.53,1.13],.86);f(106.98,1.16,1.51,.39,box)
 f(112.86,9.043,.61,.26,box);f(118.64,5.81,1.116,.32,[-.65,.23,.77]);f(120.42,3.59,.85,.19,[-.838,.05,.83])
 tap(125.18,underTree,.48,.93);tap(125.68,[1.69,.018,-.31],.42)
 event(126.01,'breath',.018,1.73,.713,[1.611,.214,-.31],1.043,.084)
 f(131.69,4.27,1.87,.38,underTree,1.31)
 // The held breath after Nine lasts until the gaze check lets the scene proceed.
 // Quiet the crawl of the fingernails as soon as the palm closes.
 event(156.962,'porcelain',8.1,1.31,.46,underTree,.74,.091)
 event(167.746,'hush',.43,1.25,.965,'ear',1,0)
 f(178.94,.164,.591,.64,[0,.202,-5.68],.67)
 f(182.5,20.94,1.187,.26,[0,.101,-5.63],.52)
 for(let j=0;j<18;j++)tap(190.383+j*.125,[j%2?.091:-.163,.01,-5.53-j*.133],.66-j*.021,.73+R()*.39)
 f(190.44,4.18,1.37,.44,[0,.035,-6],.71)
 event(184.891,'porcelain',2.535,1.85,.74,[.126,.088,-5.43],.74,.066)
 event(189.738,'porcelain',8.147,.43,.98,[-.041,.097,-5.355],.83,.054)
 f(195.45,24.094,.412,.26,[-3.1,2.76,2.11],.7)
 f(199.83,24.094,.412,.19,[0,.72,-6.16],.87)
 f(204.74,24.094,.412,.22,[0,3.6,2.88],.83)
 for(let i=0;i<19;i++)tap(206+i*.482,'blind',.198+R()*.29,.67+R()*.46)
 event(211.724,'porcelain',.073,1.619,.68,[-1.159,.718,3.284],.84,.074)
 event(215.409,'porcelain',5.643,1.942,.97,[.214,1.092,3.681],1.03,.034)
 event(218.326,'porcelain',8.134,.423,.86,[.246,1.204,3.671],.82,.012)
 f(215.82,7.94,1.656,.69,[-.61,.521,2.082],1.56)
 // Offsets spread the onset among the figures. The last syllable comes from
 // one voice against a much quieter reflection, with no chorus modulation.
 for(const [lag,where,gain] of [[0,[-.5,1,2.34],.71],[.095,[1.34,1.22,1.56],.34],[.169,[.87,.52,3.28],.265],[.236,[-1.4,.62,1.7],.26]]){
    event(found+lag-.085,'hush',2.934,.751,gain,where,1,.25)
 }
 event(unison-.043,'hush',3.625,.912,1.36,null,1,.064)
 event(unison-.011,'hush',3.625,.912,.25,[-.54,.93,2.413],1,.18)
 event(219.37,"rafters",12.01,5.59,.95,[.82,1.6,3],1.58,.21)
 for(let i=0;i<79;i++){
  const ang=i*2.39,d=mix(3.4,.36,i/79)
  tap(219.424+i*.0438,[Math.cos(ang)*d,.063+4.311*S(24,78,i),2.73+Math.sin(ang)*d],.29+R()*.51,.61+R()*.52)
 }
 f(224.945,24.104,.53,.42,null,.8)
 const pearl=[-.121,.475,2.16]
 f(232.686,18.194,.86,.72,pearl,.991)
 event(234.37,"rafters",4.151,4.541,2.46,[.022,4.749,2.326],.82)
 f(237.226,15.5,2.11,.22,[.022,4.749,1.716],.717)
 f(241.1,24.068,.46,.19,[.022,4.749,2.326],.61)
 f(242.461,24.106,.41,.44,[0,4.659,2.33])
 event(239.24,'porcelain',5.771,1.63,1.45,[-.516,4.487,2.275],1.189,.26)
 event(239.424,'porcelain',2.546,1.579,.74,[1.27,4.51,.745],1.25,.2)
 event(243.158,'impact',.14,1.552,.513,null,.814,.163)
 event(243.176,'cracks',2.221,1.63,.94,null,.88,.089)
 event(243.212,'cracks',7.038,1.95,.76,null,.84,.13)
 f(271.72,15.39,2.34,.26,gift,.72)
 f(275.83,3.15,3.93,.68,[0,.59,1.89],.81)
 f(280.22,5.38,1.313,.53,[0,.75,2.35])
 f(285.126,3.593,1.04,.35,[0,.846,2.592])
 event(294.992,'cracks',.175,.671,.78,null,.93,0)
 event(295.085,'cracks',2.239,.71,.81,null,.97,0)
 event(295.19,'cracks',5.08,.662,.63,null,1.12,0)
 // Impact arrives after the last fraction of silence, just as the
 // backward travel of the observer runs out. Cut its tail with the image.
 event(295.511,'impact',.14,.39,.794,null,.764,0)
 event(295.478,'cracks',7.036,.42,.92,null,.9,0)
 // Existing felt and heel takes, behind the bright porcelain taps. Keep
 // each heel strike at its world position as the listener turns away.
 const soles=[10.14,11.23,12.74,10.53,13.26,11.55]
 for(const [n,walk] of walks.entries())for(const [i,t] of walk.entries()){
  if((n===0&&i<6)||n===1)continue
  const leg=i%2?'heelRight':'heelLeft'
  const level=[.24,0,.11,.26,.32,.19,.13,.22,.2][n]
  event(t,'foley',soles[(i+2*n)%soles.length],.229,level,leg,.513+.093*R(),.077)
 }
 event(168.24,'foley',4.231,.57,.127,null,.92,.013)
 event(183.954,'foley',3.614,.56,.139,[-.22,.037,-4.87],.72,.06)
 event(189.673,'foley',4.03,.72,.151,[-.246,.04,-4.78],.91,.054)
 return events.sort((a,b)=>a.t-b.t)
}
const events=score()
export function sound(files){
 const context=new AudioContext({latencyHint:'interactive'}),buffers={},voices=new Set(),loops={}
 const ready=Promise.all(Object.entries(files).map(async([name,data])=>{
 let a=Uint8Array.from(atob(data),c=>c.charCodeAt(0))
 buffers[name]=await context.decodeAudioData(a.buffer)
 }))
 let volume=.8,muted=false,prev=-.1,headphones=true
 const input=context.createGain(),compress=context.createDynamicsCompressor(),master=context.createGain()
 Object.assign(compress.threshold,{value:-13});compress.knee.value=7;compress.ratio.value=12;compress.attack.value=.002;compress.release.value=.14
 input.connect(compress);compress.connect(master);master.connect(context.destination);master.gain.value=volume
 // A tapped delay room made exclusively from dry source clips.
 const room=context.createGain()
 for(let [time,lvl] of [[.023,.32],[.041,.237],[.075,.179],[.13,.14],[.197,.089]]){
  const tap=context.createDelay(.24),gain=context.createGain(),lp=context.createBiquadFilter()
  tap.delayTime.value=time;gain.gain.value=lvl;lp.frequency.value=5200-12000*time
  room.connect(tap);tap.connect(lp);lp.connect(gain);gain.connect(input)
 }
 const pan=(p,x,y,z)=>{p.positionX.value=x;p.positionY.value=y;p.positionZ.value=z}
 let cam,obstruction=()=>false,placement=rng(45)
 function play({id,start=0,duration,gain=1,pos,rate=1,wet=.12},repeat=false,delay=0){
  if(!buffers[id])return
  const src=context.createBufferSource(),g=context.createGain(),b=buffers[id]
  src.buffer=b;src.playbackRate.value=rate;src.loop=repeat;g.gain.value=gain
  let end=src
  if(pos==='heelLeft'||pos==='heelRight'){
   const side=pos==='heelLeft'?-1:1
   pos=cam.position.clone().addScaledVector(v(1,0,0).applyQuaternion(cam.quaternion),.17*side).toArray()
   pos[1]=.015
   const low=context.createBiquadFilter();low.type='lowpass';low.frequency.value=1280
   end.connect(low);end=low
  }
  if(pos==='blind'){
   const sign=cam.getWorldDirection(v()).x>0?-1:1
   pos=cam.localToWorld(v(sign*(.44+placement()*.92),-.91,.31)).toArray()
  }
  if(id==='doll'){
   const f=context.createBiquadFilter();f.type='peaking';f.frequency.value=3570;f.gain.value=-1.7;f.Q.value=.79;end.connect(f);end=f
  }
  if(pos==='ear'){
    if(headphones){
     const near=cam.localToWorld(v(.122,-.014,.087))
     const h=context.createPanner();h.panningModel='HRTF';h.rolloffFactor=0
     pan(h,...near.toArray());end.connect(h);end=h
    }
    const p=context.createStereoPanner();p.pan.value=headphones?.21:.69;end.connect(p);end=p
  }else if(pos){
   const p=context.createPanner();p.panningModel=headphones?'HRTF':'equalpower';p.distanceModel='inverse';p.refDistance=.865;p.rolloffFactor=.391
   pan(p,...pos);end.connect(p);end=p
   if(!repeat&&obstruction(pos)){
    const f=context.createBiquadFilter();f.frequency.value=2850;end.connect(f);end=f
   }
  }
  end.connect(g);g.connect(input)
  if(wet){let a=context.createGain();a.gain.value=wet;g.connect(a);a.connect(room)}
  const when=context.currentTime+delay
  if(repeat){src.loopStart=.14;src.loopEnd=b.duration-.11;src.start(when,start%b.duration)}
  else {let span=Math.min(duration??b.duration,b.duration-start);if(span<=0)return
   let stop=when+span/rate;g.gain.setValueAtTime(0,when);g.gain.linearRampToValueAtTime(gain,when+.005)
   g.gain.setValueAtTime(gain,Math.max(when+.006,stop-.029));g.gain.linearRampToValueAtTime(0,stop)
   src.start(when,start,span)}
  voices.add(src);src.onended=()=>{voices.delete(src);src.disconnect();g.disconnect()}
  return g
 }
 function set(g,x,s=.041){if(g)g.gain.setTargetAtTime(x,context.currentTime,s)}
 function clear(){for(let s of voices)try{s.stop()}catch{}voices.clear();for(let k of Object.keys(loops))delete loops[k]}
 function mixFrame(t,F,occluded){
  cam=F.camera;obstruction=occluded
  const c=context.listener,d=cam.getWorldDirection(v()),up=v(0,1,0).applyQuaternion(cam.quaternion)
  if(c.positionX){pan(c,...cam.position.toArray());for(let k of ['X','Y','Z']){c['forward'+k].value=d[k.toLowerCase()];c['up'+k].value=up[k.toLowerCase()]}}
  else {c.setPosition(...cam.position.toArray());c.setOrientation(...d.toArray(),...up.toArray())}
  if(t>=295.689){input.gain.value=0;clear();prev=t;return}
  input.gain.value=1
  if(!loops.hearth){
    loops.hearth=play({id:'hearth',gain:0,start:t%30,pos:[-1.87,.39,-3.43]},true)
    loops.winter=play({id:'winter',gain:0,start:t%24,pos:[3.66,1.6,.45],wet:.19},true)
  }
  const quiet=(1-.98*fade(t,286,291.89,296,297))*(1-.74*fade(t,156,158,167.92,170.55))*(1-.66*fade(t,207,217.72,219.39,219.73))
  set(loops.hearth,(t>=244.1||t<219.39?1.14:0)*quiet)
  set(loops.winter,(t<222.89||t>=225?.168:0)*quiet)
  if(t<74&&!loops.theme)loops.theme=play({id:'snowfall',gain:0,start:t,duration:73})
  set(loops.theme,.517*fade(t,-.4,2.4,65,72.03))
  if(t>=245&&t<276&&!loops.return)loops.return=play({id:'snowfall',gain:0,start:t-245+38.84,duration:34})
  set(loops.return,.421*fade(t,245.1,248,269.46,270.01))
  for(const e of events){
    const onset=e.t===224.945?Math.min(e.t,(F.clickAt??224.99)+.012):e.t
    if(prev<onset&&onset<=t)play(e)
  }
  prev=t
 }
 function settings(vol,mute,hp){volume=vol;muted=mute;headphones=hp;master.gain.setTargetAtTime(mute?0:vol,context.currentTime,.02)}
 return {ready,context,master,settings,mixFrame,resume:()=>context.resume(),pause:()=>context.suspend(),clear,reset(t=0){clear();prev=t-.001;placement=rng(45);input.gain.value=1},click(id){
 if(id==='music')play({id:'snowfall',start:1.8,duration:3.5,gain:.28,pos:box})
 if(id==='glass')play({id:'foley',start:.17,duration:.576,gain:.27,pos:[1.22,1.23,-.19],rate:1.33})
 if(id==='wrap')play({id:'foley',start:4.18,duration:.62,gain:.46,pos:gift})
 }}
}
````

## src/stalk.js

````js
import * as T from 'three'
import {clamp,fade,mix,smooth as S,v} from './atelier.js'

// Millimetres, in the same units as the porcelain joints. The last bend
// goes between the two front posts of the last chair on the left.
const track=new T.CatmullRomCurve3([
 [98,-5485],[134,-5649],[100,-5820],[-89,-6172],[-187,-6478],
 [-217,-6784],[-319,-7017],[-510,-7164],[-660,-7196],[-810,-7176]
].map(([x,z])=>v(x,0,z)))
function path(beat){
 const u=clamp(beat/18)
 const p=track.getPointAt(u)
 // Hips pull the head around each corner a fraction of a stride later.
 const yaw=-.49+.95*S(.38,3.63,beat)-.39*S(4,8.8,beat)+1.5*S(9,17,beat)
 return {p,yaw}
}
const up=v(0,1,0),pi=Math.PI

// Each fingertip or toe stays planted at a fixed mark on the floor.
// Centre the planted interval on the supporting shoulder/hip's journey.
function mark(n,i,arm){
 const frame=path(n+.45),start=n<0
 let {yaw,p}=frame
 const x=arm?(start?103-i*9:92-10*S(9,11,n)-12*S(15,17,n)):start?86:76
 const z=arm?(start?98-i*26:95):(start?-61-i*19:-74)
 p.add(v(i*x,arm?(start?15.8:21):46,z).applyAxisAngle(up,yaw))
 yaw+=i*(arm?(start?(i>0?2.24:.58):.54):.38)
 return {p,yaw}
}
function contact(s,i,arm){
 const {beat,yaw,p}=s.stalk
 // The trailing toe leaves a fraction after the opposite hand. Its
 // counterpart is already down when the next hand releases.
 const phase=beat-(arm?0:.064)
 const parity=(i>0)===arm?0:1
 const n=Math.floor((phase-parity)*.5)*2+parity
 const u=n< -2||n>=17?0:clamp((phase-n-(arm?.91:1.04))/(arm?1.09:.96))
 const air=Math.sin(u*pi),a=mark(n,i,arm),b=mark(n+2,i,arm)
 const t=S(0,1,u)
 const goal=a.p.lerp(b.p,t).sub(p).applyAxisAngle(up,-yaw)
 goal.x+=i*air*(arm?24-23*S(15,17,beat):22)
 goal.y+=air*(arm?42:31)
 return {goal,air,angle:mix(a.yaw,b.yaw,t)-yaw,rest:n<0?1-t:0}
}

export function stalk(root,s,{time:t,camera}){
 // The eighteen existing porcelain impacts are spaced exactly 125 ms.
 const beat=clamp((t-190.383)*8,-1.2,18.07)
 const move=clamp(beat,0,18)
 const active=fade(beat,-.93,.05,17.2,18)
 const press=fade(beat,-1.2,-.25,.04,.55)
 const step=move-Math.floor(move)
 const travel=move+.046*Math.sin(2*pi*step)
 const {p,yaw}=path(travel)
 const drive=active*Math.sin(pi*step)**2
 const load=active*Math.sin(pi*beat)
 p.y=102+7*drive-5*active-9*press
 p.add(v(4*load,0,0).applyAxisAngle(up,yaw))
 root.position.copy(p).multiplyScalar(.001)
 root.rotation.set(0,yaw,0,'YXZ')
 // The body holds through the entire first look. The stop on the neck
 // releases in two catches while the eyes stay trained on the spectator.
 const catch1=S(189.365,189.452,t),catch2=S(189.514,189.58,t)
 const recoil=fade(t,189.40,189.456,189.46,189.565)
 const tilt=.29-.48*catch1-.151*catch2-.086*recoil
 const turn=S(190.36,190.66,t)
 const eye=camera.position.clone().multiplyScalar(1000).sub(p).applyAxisAngle(up,-yaw)
 const headY=91+7*drive-5*active-4*press
 const bend=Math.asin((p.y-headY)/188)
 const face=Math.atan2(eye.x,eye.z-188)
 const pitch=-Math.atan2(eye.y-headY+p.y,Math.hypot(eye.x,eye.z-188))
 Object.assign(s,{
  crawl:1,walk:active,stride:pi*beat,hair:.15*recoil-.10*load,
  roll:mix(tilt,-.11+.147*load,turn),
  headPitch:mix(-.03+.109*catch1-.08*press,clamp(pitch,-.32,.24)+.065*drive,turn),
  headYaw:mix(.168-.377*catch1-yaw,face+.087*load,turn),
  jaw:.78*S(189.57,190.135,t)-.75*S(190.29,190.39,t),
  stalk:{p,yaw,beat,eye,bend,headY}
 })
}

export function brace(s,head,arm,leg,solve,orient){
 const {eye}=s.stalk
 const spine=head.neck.parent,inv=spine.quaternion.clone().invert()
 for(const {shoulder,elbow,wrist,i} of arm){
  const {goal,air,angle,rest}=contact(s,i,true)
  const pole=v(i*(1-.54*S(15,17.2,s.stalk.beat)),1.11+air,-.73+rest*(i>0?1.04:0)).applyQuaternion(inv)
  const normal=up.clone().applyQuaternion(inv)
  const fore=solve(shoulder,elbow,wrist,goal.applyQuaternion(inv),pole,normal)
  const dir=v(Math.sin(angle),-.54+.2*rest+.73*air,Math.cos(angle)).applyQuaternion(inv)
  wrist.quaternion.copy(fore).invert().multiply(orient(dir,normal))
 }
 for(const {hip,knee,ankle,i} of leg){
  const {goal,air,angle}=contact(s,i,false)
  const shin=solve(hip,knee,ankle,goal,v(i,1.3+air,-.41))
  ankle.quaternion.copy(shin).invert().multiply(new T.Quaternion().setFromEuler(new T.Euler(1.49+.47*air,angle,0,'YXZ')))
 }
 // Undo both rotations (including the inversion) before converging
 // the glass globes individually, from their actual pivots.
 const target=eye.clone().applyQuaternion(inv).sub(head.neck.position).sub(head.head.position)
 target.applyQuaternion(head.head.quaternion.clone().invert())
 for(const {eye,ball} of head.eyes){
  const d=target.clone().sub(eye.position)
  const yaw=Math.atan2(d.x,d.z),pitch=-Math.atan2(d.y,Math.hypot(d.x,d.z))
  ball.rotation.set(clamp(pitch,-.346,.346),clamp(yaw,-.516,.516),0,'YXZ')
 }
 const loose=head.head.getObjectByName('Gravity curls')
 if(loose)dragTips(loose,spine.quaternion.clone().multiply(head.head.quaternion),s.stalk.headY,s.walk)
}

// Only the loose strands dangling from the inverted crown touch the boards.
// Keep their roots pinned. Each bank bends separately as the head rolls.
const strands=new WeakMap()
function dragTips(mesh,q,height,walk){
 if(!strands.has(mesh)){
  const source=mesh.geometry
  mesh.geometry=source.clone()
  // The early depth copy in visibility.js must follow the deformed tips.
  for(const m of mesh.children)if(m.geometry===source)m.geometry=mesh.geometry
  const p=mesh.geometry.attributes.position
  p.setUsage(T.DynamicDrawUsage)
  const weight=Float32Array.from({length:p.count},(_,j)=>S(49,84,p.getY(j)))
  strands.set(mesh,{rest:p.array.slice(),weight})
 }
 const {rest,weight}=strands.get(mesh),p=mesh.geometry.attributes.position
 const inv=q.multiply(mesh.parent.quaternion).invert()
 const vertical=up.clone().applyQuaternion(inv),trail=v(0,0,16*walk).applyQuaternion(inv)
 const lift=[-16,-16],sy=mesh.parent.scale.y
 for(let k=0,j=0;k<rest.length;k+=3,j++){
  const w=weight[j]
  if(w===0)continue
  const side=rest[k]>0?1:0
  const h=height+rest[k]*vertical.x+rest[k+1]*sy*vertical.y+rest[k+2]*vertical.z
  lift[side]=Math.max(lift[side],(.32-h)/w)
 }
 for(let k=0,j=0;k<rest.length;k+=3,j++){
  const w=weight[j],d=lift[rest[k]>0?1:0]
  p.setXYZ(j,rest[k]+w*(d*vertical.x+trail.x),
   rest[k+1]+w*(d*vertical.y+trail.y)/sy,rest[k+2]+w*(d*vertical.z+trail.z))
 }
 p.needsUpdate=true
}
````

## src/steam.glsl

````glsl
in vec2 st;
out vec4 frag;
uniform float uTime,uLight;
float hash(vec2 v){vec3 p=fract(v.xyx*.1031);p+=dot(p,p.yzx+33.33);return fract((p.x+p.y)*p.z);}
float cloud(vec2 p){vec2 i=floor(p),f=fract(p);f=f*f*(3.-2.*f);return mix(mix(hash(i),hash(i+vec2(1,0)),f.x),mix(hash(i+vec2(0,1)),hash(i+1.),f.x),f.y);}
void main(){
 float y=st.y,t=uTime,x=st.x-.5;
 vec2 p=vec2(x*6.,y*4.-t*.87);
 float f=cloud(p*1.4+cloud(p*2.-t*.1));
 x+=(f-.44)*(.21+y*.33)+sin(y*6.-t)*.07-y*y*.18;
 float a=exp(-x*x/(.002+y*.026))*smoothstep(.0,.15,y)*pow(max(0.,1.-y),1.4);
 a*=.14*pow(max(.001,f+.39*cloud(p*5.+f)),2.)+.022;
 frag=vec4(vec3(1.,.783,.593)*uLight,a);
}
````

## src/stride.js

````js
import * as T from 'three'
import {v,group,ellipse,cloth,mat,tube,bake,shade,clamp,mix,smooth as S,fade,TAU} from './atelier.js'
import {walks} from './footing.js'
import {cameraAt} from './director.js'

const {sin,cos,PI,sqrt,max,min,abs}=Math, up=v(0,1,0)
const wrap=a=>Math.atan2(sin(a),cos(a))
const toe=v(0,.001,-.196),ankleOffset=v(0,.128,0)
const roll=.70, rug=.011, kneelWidth=.248, heelZ=1.756
// Roll around the toe of the shoe, then solve back up the shin. These
// supports are in room coordinates and do not travel with the eyes.
const loaded=v(kneelWidth,rug,heelZ).add(toe)
 .add(ankleOffset.clone().sub(toe).applyAxisAngle(v(1,0,0),-roll))
const kneeX=.185,kneeY=.108
const kneeZ=loaded.z-sqrt(.393**2-(loaded.x-kneeX)**2-(loaded.y-kneeY)**2)
const femur=sqrt(.411**2-(kneeX-.102)**2)
const chairX=-.027,chairZ=.862,treeX=1.324,treeZ=.991
// Travel is independent of where a player happens to be looking.
// Turning one's head cannot turn either planted foot.
const turns=[
 [0,0],[49.07,0],[50.13,-1.18],[51,-.76],[52.65,-.14],[54,0],
 [91.75,0],[93,1.04],[94.51,1.017],[96,-.34],[125.7,-.34],[128.15,-1.19],
 [130.42,-.85],[132.33,0],[168.82,0],[171,-.924],[174,-.885],[176.3,-.19],
 [177.61,.41],[179.21,.106],[181,0],[193.46,0],[195.84,2.24],[198.21,2.24],
 [199.85,0],[203.33,0],[205.54,3.26],[209.52,3.26],[211.86,3.83],[213.08,3.78],
 [214.8,5.74],[215.6,TAU],[270,0],[270.87,-.956],[272.23,-.119],[272.88,0],
 [274.16,.446],[275.67,0],[300,0]
]
function heading(t){
 let i=1;while(i<turns.length-1&&turns[i][0]<t)i++
 const [a,x]=turns[i-1],[b,y]=turns[i]
 return x+wrap(y-x)*S(a,b,t)
}
const eye=new T.PerspectiveCamera()
function locate(t){
 cameraAt({camera:eye,time:t,reduce:true},{dx:0,dy:0})
 return eye.position.clone()
}
function marks(side){
 const all=[]
 for(let n=0;n<walks.length;n++){
  const walk=walks[n]
  for(let j=-2;j<walk.length+2;j++){
   if((j%2===0?1:-1)!==side)continue
   let start=j<0?walk[0]+j*.52:walk[j]??walk.at(-1)+(j-walk.length+1)*.51
   const mid=clamp(start+.27,walk[0]-.093,walk.at(-1)+.081)
   let yaw=heading(mid)
   const p=locate(mid).add(v(side*.108,0,.077).applyAxisAngle(up,yaw))
   // Replace the extrapolated steps between rests with actual contacts.
   // The first visit is a kneel. The return is a quick squat, elbows out.
   if(n===0&&j>7||n===1&&j<0||n===2&&j<0||n===3&&j<0||n===7&&j>=walk.length||n===8&&j<0)continue
   if(n===0&&j===0){p.set(.571,0,2.706);yaw=-.785}
   if(n===0&&j===1)p.set(.316,0,2.488)
   if(n===0&&j===2)p.set(.906,0,2.706)
   if(n===0&&j===3)p.set(.825,0,2.474)
   if(n===0&&j>=6){
     p.set(1.39+side*kneelWidth,0,heelZ)
     yaw=side*.132
   }
   if(n===1&&j===0){p.set(1.165,0,1.214);yaw=.86}
   if(n===1&&j===1)p.set(.844,0,1.281)
   if(n===1&&j===3){p.set(-.015,0,1.153);yaw=.43}
   if(n===1&&j>=4){
     if(j>5)continue
     p.set(chairX+side*kneelWidth,0,chairZ+heelZ-kneeZ)
     yaw=side*.132
   }
   if(n===2&&j<4){
     p.set([.558,.188,1.028,.655][j],0,[1.325,1.333,1.42,1.454][j])
     yaw=side*.132
   }
   if(n===2&&j>=4){
     if(j>5)continue
     p.set(treeX+side*kneelWidth,0,treeZ+heelZ-kneeZ)
     yaw=side*.132
   }
   if(n===3&&j===0)p.set(1.365,0,.688)
   if(n===3&&j===1)p.set(.782,0,.026)
   if(n===7&&j===0)p.set(.673,0,2.706)
   if(n===7&&j===1)p.set(.738,0,2.456)
   if(n===7&&j===2)p.set(1.295,0,2.346)
   if(n===7&&j>=3){p.set(1.39+side*.119,0,1.665);yaw=side*.132}
   if(n===8&&j===0){p.set(1.512,0,1.766);yaw=.071}
   if(n===8&&j===1){p.set(.88,0,2.385);yaw=.08}
   if(n===8&&j===2)p.set(1.023,0,2.654)
   if(n===8&&j===3)p.set(.041,0,2.706)
   if(n===8&&j===4)p.set(.261,0,2.706)
   // Floor clearance at both sides of the tea table.
   if(n===6&&p.z>1.36&&p.z<2.4)p.x=min(p.x,-.796)
   if(n===0||n===6||n>=7)p.z=min(p.z,2.706)
   if(n===0&&p.z<2.414)p.x=max(p.x,.814)
   if(n>=7&&p.z<2.408)p.x=max(p.x,.821)
   all.push({start,side,p,yaw,n})
  }
 }
 return all
}
function shoe(parent,side,lining){
 const root=group(parent),ox=mat(0x361e18,.56),sole=mat(0x211916,.82),thread=mat(0xb88550,.73)
 const edge=(a,z)=>[.052*cos(a)*(1-.15*sin(a))+.006*side,.022+z,-.059+.137*sin(a)]
 const point=(a,s)=>{
  const r=Math.pow(max(0,cos(s*PI*.5)),.65),p=edge(a,.0)
  return v(p[0]*r,.03+(.055+.038*S(-.88,.17,sin(a)))*sin(s*PI*.5),-.059+(p[2]+.059)*r)
 }
 cloth(root,ox,(u,t)=>point(u*TAU,t),36,12)
 cloth(root,sole,(u,t)=>v(...edge(u*TAU,-.021+.032*t)),40,4)
 tube(root,thread,Array.from({length:49},(_,j)=>point(j*TAU/48,.164).toArray()),.00135,50,5)
 ellipse(root,lining,0,.111,.002,.057,.086,.059)
 bake(root);return root
}
function panel(parent,wool,top,bottom){
 const leg=group(parent)
 function pattern(u,t){
   const a=TAU*u
   const shell=mix(top,bottom,t)*(1+.042*sin(PI*t)-.028*cos(2*a))
   const tension=.36+.52*S(.31,.92,t)
   const fold=tension*(.0041*sin(t*34+4.8*sin(a+.8)+1.71*sin(3*a))+.0021*cos(56*t+5.3*cos(a*2)))
   const r=shell+fold
   return v(r*cos(a),-t,r*sin(a)*1.08)
 }
 cloth(leg,wool,pattern,35,62)
 tube(leg,mat(0x473c41,.971),Array.from({length:38},(_,i)=>pattern(.004,i/37).toArray()),.00175,41,5)
 return leg
}
function link(leg,a,b){
 const line=a.clone().sub(b)
 leg.position.copy(a);leg.scale.y=line.length()
 leg.quaternion.setFromUnitVectors(up,line.normalize())
}
export function stride(scene,denim){
 denim=denim.clone()
 denim.emissive.setHex(0x131219);denim.emissiveIntensity=.276
 const root=group(scene),knit=denim.clone()
 knit.color.setHex(0x628679)
 const sweater=ellipse(root,knit,0,0,0,.189,.261,.147,32)
 const legs=[-1,1].map(side=>({
   side,plants:marks(side),calf:panel(root,denim,.084,.071),thigh:panel(root,denim,.105,.083),
   knee:ellipse(root,denim,0,0,0,.085,.089,.091,24),
   foot:shoe(root,side,denim),ground:shade(root,0,.012,0,.237,.438,.77)
 }))
 root.name='Weight and footfalls'
 return F=>{
  const {time:t,camera:c}=F
  root.visible=(t>=49.44&&t<182.85||t>=193.52&&t<215.54||t>=270.29&&t<275.59)
  if(!root.visible)return
  const chest=locate(t),kneel=fade(t,53.13,55.38,91.68,93.32),lift=fade(t,271.22,272.38,273.32,274.12)
  const chair=fade(t,94.83,97.68,126.1,128.35),tree=fade(t,130.51,132.27,176.46,177.92)
  const shift=fade(t,126.1,127.47,131.51,132.27)
  const fixed=fade(t,49,49.44,178.05,178.61)+S(270,270.29,t)
  const corner=fade(t,273.44,274.11,274.72,275.46)
  const yaw=heading(t)*(1-kneel-Math.min(1,chair+shift+tree)-corner),low=1-S(.74,1.28,mix(c.position.y,chest.y,fixed))
  const base=chest.clone().add(v(0,0,.109+.186*low).applyAxisAngle(up,yaw))
  base.y=clamp(chest.y-.715,.232,.874)
  if(kneel){
   // Reach across the box by extending the hips about fixed knees. The
   // length of the thigh stays the same through the whole forward hinge.
   const bend=.699+.942*(1-S(.55,1.133,chest.z))
   base.lerp(v(1.39,kneeY+femur*sin(bend),kneeZ+femur*cos(bend)),kneel)
  }
  base.lerp(v(1.39,.51,1.596),fade(t,53.03,54.06,54.06,55.38))
  const stand=fade(t,91.5,92.43,92.57,93.55)
  base.lerp(v(1.297,.588,1.327),stand)
  const turn=fade(t,92.71,93.33,94.84,95.67)
  base.z+=.151*turn
  if(chair){
    const bend=.928+.159*fade(t,117.9,119.97,121.44,123.46)
    base.lerp(v(chairX,kneeY+femur*sin(bend),chairZ+femur*cos(bend)),chair)
  }
  base.lerp(v(chairX,.603,1.241),fade(t,94.54,95.67,95.93,97.68))
  base.y+=.044*fade(t,94.42,95.09,95.09,95.81)
  if(tree){
    const bend=.752+.693*(1-S(.42,.91,chest.z))
    base.lerp(v(treeX,kneeY+femur*sin(bend),treeZ+femur*cos(bend)),tree)
  }
  if(shift){
    const u=S(127.2,131.95,t)
    base.lerp(v(mix(chairX,treeX,u),.513,1.242+.065*u),shift)
  }
  const spring=fade(t,176.09,176.88,177.35,177.86)
  base.y=mix(base.y,.552,spring)
  base.z+=.119*spring
  if(lift)base.lerp(v(chest.x,.439+.36*(chest.y-.741),chest.z+.45),lift)
  base.z-=.173*fade(t,270.1,270.29,270.38,270.77)
  // Back around the table's right corner before turning to set the gift down.
  base.x+=.278*corner
  base.z+=.108*corner+.361*fade(t,274.16,274.86,275.11,275.52)
  base.y+=.075*fade(t,274.41,274.84,275.06,275.43)
  if(t>204&&t<214.1&&base.z>1.37&&base.z<2.46)base.x=min(-.894,base.x)
  sweater.position.copy(base).add(v(0,.172-.126*low,.009+.091*low).applyAxisAngle(up,yaw))
  sweater.rotation.set(-.176-low*.57,yaw,0,'YXZ')
  const lean=Math.min(1,kneel+lift+chair+tree+shift+corner)
  if(lean){
    const spine=chest.clone().sub(base).normalize()
    sweater.position.lerp(base.clone().addScaledVector(spine,.125),lean)
    sweater.quaternion.slerp(new T.Quaternion().setFromUnitVectors(up,spine),lean)
  }
  for(const {side,plants,foot,ground,calf,thigh,knee} of legs){
   let j=0;while(j<plants.length-2&&plants[j+1].start<=t)j++
   const a=plants[j],b=plants[j+1],swing=min(.615,(b.start-a.start)*.477)
   const u=S(b.start-swing,b.start,t),step=sin(PI*u)
   const heel=a.p.clone().lerp(b.p,u)
   if(b.start===275.13)heel.z+=step*.113
   let angle=a.yaw+wrap(b.yaw-a.yaw)*u
   const hip=base.clone().add(v(side*.102,0,0).applyAxisAngle(up,yaw))
   const floor=S(-1.6,-1.5,chest.z)*.009+.002
   const tucked=hip.clone().add(v(side*.067,0,.284).applyAxisAngle(up,yaw))
   const tuck=low*(1-fixed)
   heel.lerp(tucked,tuck)
   angle+=wrap(yaw-angle)*tuck
   heel.y=floor+.078*step*(1-tuck)
   const tilt=roll*(fade(t,53.62,55.38,91.87,side>0?92.11:92.72)+fade(t,95.9,97.68,126.1,127.42)+fade(t,131.58,132.27,176.09,176.57))
   foot.rotation.set(-.17*step*(1-tuck)-tilt,angle-side*.132,0,'YXZ')
   if(tilt)heel.add(toe).sub(toe.clone().applyQuaternion(foot.quaternion))
   foot.position.copy(heel)
   ground.position.copy(heel).add(v(0,0,-.047).applyAxisAngle(up,angle))
   ground.position.y=floor+.001;ground.rotation.z=angle;ground.material.opacity=.73-.5*step
   const ankle=heel.clone().add(ankleOffset.clone().applyQuaternion(foot.quaternion))
   const line=ankle.clone().sub(hip),span=line.length()
   line.normalize()
   const spread=.07-.107*lift+.26*shift+.115*(fade(t,49.08,49.48,50.34,51)+fade(t,270.3,270.65,271.25,271.74)+fade(t,274.12,274.38,274.73,275.1))
   const clear=side<0?.29*fade(t,274.51,274.72,274.78,274.98):0
   const pole=v(spread*side+.145*corner+clear,0,-1).applyAxisAngle(up,yaw)
   if(kneel){
    const guide=v(1.39+side*kneeX,kneeY,kneeZ)
    guide.lerp(v(side>0?1.605:.934,.39,1.099),stand)
    pole.lerp(guide.sub(hip).normalize(),kneel)
   }
   if(chair)pole.lerp(v(chairX+side*kneeX,kneeY,chairZ).sub(hip).normalize(),chair*(1-shift))
   if(tree)pole.lerp(v(treeX+side*kneeX,kneeY,treeZ).sub(hip).normalize(),tree*(1-shift)*(1-spring))
   pole.addScaledVector(line,-pole.dot(line)).normalize()
   const reach=clamp((.411**2-.393**2+span*span)/(2*max(.02,span)),.057,.424)
   const middle=hip.clone().addScaledVector(line,reach).addScaledVector(pole,sqrt(max(.003,.411**2-reach*reach)))
   middle.lerp(hip.clone().add(v(side*.05,.108-hip.y,-.281).applyAxisAngle(up,yaw)),tuck)
   knee.position.copy(middle)
   link(thigh,hip,middle);link(calf,middle,ankle)
  }
 }
}
````

## src/tea.js

````js
import * as T from 'three'
import {v,group,add,mat,mesh,block,ellipse,cyl,lathe,rod,tube,ring,gold,gold2,cloth,shade,paint,grain,bake,rng,TAU,mix,smooth as S} from './atelier.js'
import steamFS from './steam.glsl'
function cocoa(p){
 const cup=group(p,-.299,.46,1.96),still=group(cup)
 const glaze=new T.MeshPhysicalMaterial({color:0x255046,roughness:.26,clearcoat:.9,clearcoatRoughness:.08}),porcelain=mat(0xffecc5,.17),milk=mat(0xfff1d5,.79)
 lathe(still,porcelain,0,0,0,[[0,0],[.07,0],[.102,.011],[.105,.015],[.101,.018],[.08,.012],[.052,.008],[0,.008]])
 ring(still,gold,0,.017,0,.102,.0015);ring(still,gold,0,.013,0,.088,.00065)
 lathe(still,glaze,0,0,0,[[.002,.008],[.041,.008],[.042,.016],[.051,.02],[.059,.034],[.062,.063],[.064,.114],[.063,.122],[.058,.123],[.057,.101],[.054,.03]])
 tube(still,glaze,[[-.056,.101,0],[-.082,.106,0],[-.101,.09,0],[-.094,.063,0],[-.058,.036,0]],.008,32,16)
 tube(still,gold,[[-.056,.106,0],[-.082,.112,0],[-.107,.092,0],[-.10,.061,0],[-.059,.03,0]],.002)
 for(let [y,r,s] of [[.123,.061,.0025],[.114,.0636,.001],[.048,.061,.0008],[.015,.0415,.0017]])ring(still,gold,0,y,0,r,s)
 for(let i=0;i<12;i++){let star=group(still);star.rotation.y=i*TAU/12
 for(let k=0;k<3;k++){let h=block(star,gold,0,.082,.0627,.001,k==0?.026:.019,.0011);h.rotation.z=k*Math.PI/3}
 ellipse(star,gold,.015,.075,.061,.0019,.0027,.001,8)}
 const foam=paint(512,512,(g,w,h,R)=>{let gr=g.createRadialGradient(241,298,0,256,256,252);gr.addColorStop(0,'#955029');gr.addColorStop(.78,'#6f3118');gr.addColorStop(.975,'#bc7e50');gr.addColorStop(1,'#482009');g.fillStyle=gr;g.fillRect(0,0,w,h)
 for(let i=0;i<700;i++){let th=R()*TAU,r=244*(1-Math.pow(R(),5)),x=w/2+Math.cos(th)*r,y=h/2+Math.sin(th)*r;g.beginPath();g.arc(x,y,R()**3*7+1,0,TAU);g.strokeStyle='#fff4ce99';g.lineWidth=1;g.stroke()}grain(g,w,h,R,15)})
 cyl(still,mat(0xffffff,.21,0,{map:foam}),0,.107,0,.059,.004)
 const R=rng(72)
 for(let i=0;i<7;i++){let a=TAU*i/7,r=.023+R()*.015,b=block(still,milk,r*Math.cos(a),.111+R()*.002,r*Math.sin(a),.018,.014,.019,.004);b.rotation.set(R()*.6,a,R()*.7)}
 shade(cup,0,.001,0,.3,.28,.89)
 bake(still)
 const fumes=[]
 for(let j=0;j<3;j++){
 let steam=mesh(cup,new T.PlaneGeometry(.215,.43),new T.ShaderMaterial({glslVersion:T.GLSL3,uniforms:{uTime:{value:j},uLight:{value:1}},transparent:true,depthWrite:false,side:T.DoubleSide,vertexShader:'out vec2 st;void main(){st=uv;gl_Position=projectionMatrix*modelViewMatrix*vec4(position,1.);}',fragmentShader:steamFS}),.018*(j-1),.32,.016*(j-1))
 steam.castShadow=false;fumes.push(steam)}
 return {cup,fumes}
}
function cookies(p){
 let q=group(p,.028,.462,2.003),m=mat(0xe4c29e,.32),icing=mat(0xffedd1,.75),red=mat(0xa12222,.29)
 lathe(q,m,0,0,0,[[0,0],[.081,0],[.124,.012],[.126,.016],[.12,.021],[.09,.009],[0,.008]])
 ring(q,gold,0,.02,0,.12,.0017)
 const map=paint(256,256,(g,w,h,R)=>{g.fillStyle='#af5f2b';g.fillRect(0,0,w,h);grain(g,w,h,R,84)},7)
 let biscuit=mat(0xffffff,.89,0,{map,bumpMap:map,bumpScale:.0018})
 for(let i=0;i<3;i++){
 let b=group(q,(i-1)*.046,.014+.009*i,i==1?-.026:.014);b.rotation.y=(i-1)*.55
 let shape=new T.Shape(),dots=[]
 for(let k=0;k<10;k++){let r=k%2?.03:.052,a=k*TAU/10,x=Math.sin(a)*r,z=Math.cos(a)*r;k?shape.lineTo(x,z):shape.moveTo(x,z);dots.push([x*.81,.011,-z*.81])}
 let st=mesh(b,new T.ExtrudeGeometry(shape,{depth:.008,bevelSegments:3,bevelThickness:.002,bevelSize:.003}),biscuit);st.rotation.x=-Math.PI/2
 tube(b,icing,[...dots,dots[0]],.0015,58,7);ellipse(b,red,0,.011,0,.006,.004,.006)
 }
 bake(q);shade(q,0,.0006,0,.31,.29,.85);return q
}
function musical(p){
 const base=group(p,.328,.46,1.884),casework=group(base),turn=group(base,0,.127,0)
 const enamel=new T.MeshPhysicalMaterial({color:0x6c0e1a,roughness:.29,clearcoat:1}),dark=mat(0x352324),snow=mat(0xf3dbb9,.3)
 lathe(casework,enamel,0,0,0,[[.001,.012],[.087,.012],[.094,.019],[.095,.032],[.089,.038],[.089,.095],[.096,.099],[.096,.111],[.077,.118],[0,.118]])
 for(let [r,y,t] of [[.087,.012,.003],[.095,.027,.003],[.09,.041,.0015],[.09,.086,.0015],[.095,.103,.004],[.087,.114,.002],[.073,.119,.0015]])ring(casework,gold,0,y,0,r,t)
 for(let i=0;i<24;i++){
 let part=group(casework);part.rotation.y=i*TAU/24
 let r=ring(part,gold2,0,.064,.089,.009,.00115,18);r.rotation.x=0;r.scale.y=1.8
 ellipse(part,i%2?gold:enamel,0,.064,.091,.004,.007,.003,12)
 if(i%6==0)ellipse(part,gold2,0,.011,.069,.013,.012,.013)
 }
 cyl(turn,snow,0,-.004,0,.074,.008);ring(turn,gold,0,.001,0,.068,.001)
 // The gilt figure balances on the toe of her right shoe.
 let d=group(turn);d.rotation.y=-.55
 ellipse(d,gold,0,.013,0,.005,.016,.005)
 tube(d,gold,[[0,.011,0],[0,.05,0],[.009,.085,0]],.0055)
 tube(d,gold,[[0,.076,0],[.037,.054,.011],[.008,.037,.006]],.0052)
 lathe(d,gold,0,0,0,[[.012,.076],[.009,.093],[.017,.111],[.011,.116],[.004,.122],[.004,.13]],28)
 for(let i of [-1,1]){
 tube(d,gold,[[i*.012,.112,0],[i*.028,.123,0],[i*.029,.153,.001],[i*.006,.171,.004]],.0039)
 ellipse(d,gold,i*.005,.17,.005,.004,.006,.004)
 }
 ellipse(d,gold,0,.137,0,.012,.016,.011)
 ellipse(d,gold2,0,.151,-.009,.009,.009,.009)
 for(let i=0;i<3;i++)cloth(d,i==2?gold:enamel,(s,t)=>{let a=TAU*s,r=.008+(.04-i*.003)*t;return v(Math.sin(a)*r,.092-.023*t+i*.004+.006*Math.sin(a*14)*t*t,Math.cos(a)*r)},96,6).material.side=T.DoubleSide
 bake(casework);bake(turn);shade(base,0,.001,0,.3,.28,.74)
 return {base,turn}
}
export function createTea(scene){
 const p=group(scene),{cup,fumes}=cocoa(p),plate=cookies(p),{base,turn}=musical(p)
 const pearl=ellipse(scene,new T.MeshPhysicalMaterial({color:0xffebce,metalness:.22,roughness:.14,clearcoat:1,iridescence:.32}),-.098,1.5,2.218,.008,.007,.008)
 const dot=shade(scene,0,.461,0,.045,.04,.7)
 function update(F){
 const t=F.time,move=S(270,273,t),time=t>=245?t-245:t
 plate.position.x=.028-.335*move;plate.position.z=2.003+.06*move;cup.position.z=1.96-.131*move;cup.position.x=-.299-.219*move
 cup.rotation.z=F.clink?Math.sin(F.clink*40)*.021*Math.exp(-5*F.clink):0
 turn.rotation.y=1.38*Math.min(time,43)+.1725*(16-(4-Math.max(0,Math.min(4,time-43)))**2)+F.spin
 for(let i=0;i<fumes.length;i++){let s=fumes[i];s.rotation.y=Math.atan2(F.camera.position.x-cup.position.x,F.camera.position.z-cup.position.z)+.6*(i-1);s.material.uniforms.uTime.value=time*.68+i*32;s.material.uniforms.uLight.value=.04+.56*F.room+.4*F.fire}
 pearl.visible=dot.visible=t>=231.8&&t<245
 if(pearl.visible){let tt=t-232.71;let y=tt<0?Math.max(0,4.05-4.905*(tt+.909)**2):tt<.36?4.905*tt*(.36-tt):tt<.57?4.905*(tt-.36)*(.57-tt):0
 pearl.position.set(-.145+Math.min(.124,tt*.112),.469+y,2.172+.02*Math.sin(tt*2));dot.position.set(pearl.position.x,.462,pearl.position.z);dot.material.opacity=.55/(1+32*y)}
 }
 return {cup,plate,base,turn,pearl,update}
}
````

## src/torchGrip.js

````js
import * as T from 'three'
import {v,group,lathe,mat,ring,block,bake,paint,grain,TAU,mix,fade,smooth as S} from './atelier.js'
import {cameraAt} from './director.js'
const {sin,cos,PI}=Math
const Q=()=>new T.Quaternion()

// Millimetres, in the right hand's metacarpal frame. A reverse grip keeps
// the thumb over the end switch while the four pads curl under the barrel.
const bearing=v(1,.02,.17).normalize(),centre=v(0,-31,-70.5)
const back=bearing.clone().negate(),up=v().crossVectors(back,v(0,0,1)).normalize()
const grip=Q().setFromRotationMatrix(new T.Matrix4().makeBasis(v().crossVectors(up,back),up,back)).invert()
const fingers=[[-.04,.87,1.212,.714],[-.01,1.06,1.295,.726],[.024,1.05,1.281,.742],[.08,.854,1.10,.85]]
function grasp(press){
 const s=.36+.54*(1-press)
 return {fingers,twist:.07,thumb:[-34,-34,-40,-46,-53-2*s,-54+2*s,-59,-54-4*s,-72+3*s,-.5,-.72,.59]}
}

function casing(parent){
 const root=group(parent),body=group(root)
 root.name='Pocket torch'
 root.scale.setScalar(.001)
 body.rotation.x=-PI/2
 const marks=paint(256,128,(g,w,h,R)=>{
   g.fillStyle='#999';g.fillRect(0,0,w,h)
   for(let i=0;i<160;i++){
     g.fillStyle=R()<.5?'#ccc5':'#5553'
     g.fillRect(w*R(),h*R(),w*R(),R()*.71)
   }
   grain(g,w,h,R,46)
 })
 marks.colorSpace=T.NoColorSpace
 const bronze=mat(0xf1c892,.36,.76,{roughnessMap:marks})
 const steel=mat(0x9db2bb,.48,.81,{roughnessMap:marks})
 const black=mat(0x1c2325,.46,.44)
 const rubber=mat(0x171414,.7,.05)
 const knurl=paint(384,64,(g,w,h)=>{
   let a=g.createImageData(w,h)
   for(let y=0,k=0;y<h;y++)for(let x=0;x<w;x++){
     let l=TAU*(x*48/w+y*4/h),r=TAU*(x*48/w-y*4/h)
     let u=sin(l),v=sin(r)
     a.data[k++]=128+52*(u+v)
     a.data[k++]=128+52*(u-v)
     a.data[k++]=226
     a.data[k++]=255
   }
   g.putImageData(a,0,0)
 })
 knurl.colorSpace=T.NoColorSpace
 const check=mat(0x9c896b,.39,.71,{normalMap:knurl})
 const turned=(m,profile)=>lathe(body,m,0,0,0,profile,96)
 turned(steel,[[0,-62],[11,-62],[14.7,-61.8],[15.5,-60],[15.5,65],[15.3,66],[0,66]])
 turned(check,[[15.4,-59],[16.1,-58.7],[16.1,-44.8],[15.4,-44.5]])
 for(const u of [-60,-44,41,60])ring(body,bronze,0,u,0,15.52,.56)
 turned(black,[[0,-62.5],[12,-62.5],[13,-62],[13,-61]])
 for(const u of [2,12.7,14.5])ring(body,bronze,0,-62.33,0,u,.4)
 // Cold-stamped eight-point star in the end cap.
 for(let j=0;j<8;j++){
   const a=PI*j/4,r=j%2?4:5.6
   const mark=block(body,bronze,r*sin(a),-62.52,r*cos(a),.71,.18,2*r,.08)
   mark.rotation.y=a
 }
 const button=group(body,0,-53,0)
 button.rotation.y=PI*.816
 block(button,bronze,0,0,15.5,11,16,1.84,.86)
 const switchCap=block(button,rubber,0,0,17.4,9,12,3,1.4)
 turned(check,[[15.4,44],[15.98,44.5],[15.98,57.5],[15.44,58]])
 turned(bronze,[[15,60],[16.2,60.3],[17.2,61],[17.3,62.1],[17.1,62.8],[16.3,63]])
 turned(steel,[[15,62],[16.6,63.6],[17.5,66],[19,69],[21.5,72],[25.6,76],[29,79],[30.4,81],[31,84],[31,97],[30,98]])
 for(let i=0;i<4;i++)ring(body,i===1?bronze:steel,0,83+i*1.85,0,30.83,.78)
 turned(black,[[30,90],[31.5,90.6],[32,92],[32,98],[31.5,99],[30,99]])
 turned(bronze,[[31,98],[32,98.5],[32.6,99],[32.9,100],[33,101],[33,112],[32.8,113],[32,113.6],[29.6,113.6],[28.8,112.7],[28.8,109]])
 turned(check,[[32.8,101],[33.2,101.3],[33.2,108.7],[32.8,109]])
 for(const h of [99.6,109.4])ring(body,bronze,0,h,0,32.78,.41)
 turned(steel,[[0,93],[8,94],[17,97],[25,102],[29,109]])
 const lens=mat(0xd8e5f7,.159,.4,{emissive:0xffeabc})
 turned(lens,[[29,110],[18,111],[0,111.4]])
 ring(body,lens,0,111,0,32.92,.42,96)
 switchCap.removeFromParent()
 bake(body);button.add(switchCap)
 root.traverse(o=>{if(o.isMesh)o.castShadow=o.receiveShadow=false})
 return (press,on)=>{
   switchCap.position.z=18.62-2.16*press
   lens.emissiveIntensity=.76*on
 }
}
export function torchGrip(scene){
 const lamp=group(scene),switchOn=casing(lamp),damped=new T.PerspectiveCamera()
 lamp.visible=false
 return F=>{
   const {time:t,camera:c}=F
   const action=t+224.99-(F.clickAt??224.99)
   lamp.visible=action>=224.5&&t<243.28
   if(!lamp.visible)return null
   const raise=S(224.58,225.46,action),press=S(224.94,225.14,action)*(1-S(225.41,225.95,action))
   const pearl=fade(t,231.76,233.26,234.83,236.8)
   const panic=S(242.7,243.16,t),over=S(235,239.5,t)
   const sway=F.reduce?0:1
   // Sample the authored camera track, so seeking and live playback have the
   // same lag. A deliberate look takes over the aim without a second delay.
   const auto=1-S(.008,.15,Math.hypot(F.panYaw,F.panPitch))
   const rest=fade(t,230.08,230.58,231.08,231.73)
   damped.aspect=c.aspect
   cameraAt({camera:damped,time:t-.086*sway*auto,reduce:F.reduce,manual:F.manual},{dx:F.panYaw,dy:F.panPitch})
   const wristTurn=c.quaternion.clone().slerp(damped.quaternion,.9)
   const target=c.quaternion.clone().slerp(damped.quaternion,.205)
   const tremor=sway*(.002+.003*over+.01*panic)
   const narrow=1-S(.61,1.29,c.aspect)
   const offset=v(.175-.024*rest-.049*pearl+.008*sin(2*t)*sway,-.049-.042*pearl-.16*(1-raise)+.011*sin(2.35*t)*sway-.16*panic,
        -.425+.078*rest+.069*pearl+.052*(1-raise)+.14*panic+.056*over)
   const halfHeight=-offset.z*Math.tan(c.fov*PI/360)
   offset.x=mix(offset.x,Math.min(offset.x,.73*halfHeight*c.aspect),narrow)
   offset.y-=.35*narrow*halfHeight
   lamp.position.copy(c.position).add(offset.applyQuaternion(wristTurn))
   const sight=v(tremor*(sin(15*t)+.34*cos(25*t)),tremor*sin(18*t+1)-.21*(1-raise),-1).normalize().applyQuaternion(target)
   const near=rest+fade(t,231.73,232.68,234.8,236.38)
   const free=mix(2.45,1.35,S(.23,.60,-sight.y))
   const aim=c.position.clone().addScaledVector(sight,mix(free,mix(3,1.07,near),auto))
   // Aim between the airborne bead and the table through the first bounce.
   aim.lerp(v(-.106,.626-.114*S(232.68,233.12,t),2.175),.72*auto*fade(t,232.25,232.664,233.17,234.96))
   const beam=aim.sub(lamp.position).normalize()
   lamp.up.set(0,1,0).applyQuaternion(wristTurn)
   lamp.lookAt(lamp.position.clone().sub(beam))
   lamp.rotateZ(-2.14+.075*sway*sin(1.48*t)-.18*(1-raise))
   F.flashOrigin=lamp.position.clone().addScaledVector(beam,.115)
   F.flashAim=F.flashOrigin.clone().addScaledVector(beam,3)
   switchOn(press,F.torch)
   const q=lamp.quaternion.clone().multiply(grip)
   const p=lamp.position.clone().sub(centre.clone().multiplyScalar(.001).applyQuaternion(q))
   const yaw=damped.rotation.y
   const shoulder=v(.206,-.21,.077).applyAxisAngle(v(0,1,0),yaw).add(c.position)
   // Let the shoulder follow the reach, particularly when looking up.
   const reach=p.distanceTo(shoulder)
   if(reach>.547)shoulder.lerp(p,1-.547/reach)
   return {p,q,g:grasp(press),yaw,shoulder}
 }
}
````

## src/twins.glsl

````glsl
// All coordinates are local millimetres. The face and the socket are measured
// against the same profile as the high-resolution doll.
int layer=int(dye+.5);
vec3 specularTint=vec3(1.);
vec2 coord=rest.xy+.278*rest.z;
float grain=texture2D(mohair,coord/vec2(267.,33.375)).a-.5;

if(layer==1 && rest.z>16.){
  vec2 p=vec2(abs(rest.x),rest.y);
  vec3 marks=texture2D(lacquer,rest.xy/128.+.5).rgb;
  vec2 arc=p-vec2(20.25,-5.84);
  arc.y-=.62*arc.x/11.92;
  float radius=length(arc/vec2(11.92,arc.y>0.?7.91:6.44));
  float socket=1.-smoothstep(.91,1.88,radius+.119*grain);
  float shadow=exp(-.68*radius*radius);
  float bag=exp(-pow(abs(radius-1.34)*14.,2.));
  float traced=exp(-pow(abs(radius-1.105)*23.,2.));
  float ash=exp(-pow(length(arc/vec2(18.,14.)),2.));
  diffuseColor.rgb*=vec3(1.,.979,.939)+.185*grain;
  diffuseColor.rgb*=1.-vec3(.53,.68,.65)*ash;
  diffuseColor.rgb*=1.-.93*socket;
  diffuseColor.rgb*=1.-.61*shadow-.29*bag;
  diffuseColor.rgb+=vec3(.078,.026,.013)*traced;
  // Umber has crept down the old chips under one socket more than the other.
  float drip=-arc.y-5.;
  float lengthMM=rest.x<0.?17.:10.;
  float stain=arc.x-1.08-.29*sin(drip*.81)-.17*sin(drip*2.2);
  float damp=exp(-pow(abs(stain+.076*drip)*.78,2.))
            +.47*exp(-pow(abs(arc.x-5.41+.32*sin(drip))*1.53,2.));
  float wear=smoothstep(-2.,2.,drip)*(1.-smoothstep(.0,lengthMM,drip));
  diffuseColor.rgb*=1.-wear*damp*(.57+.41*grain);
  float bristle=(p.x-9.5)/26.;
  float brow=9.62+4.62*sin(.19+bristle*2.77)-bristle*3.34+sign(rest.x)*.89;
  float width=abs(p.y-brow)/(1.12-.46*clamp(bristle,.0,1.));
  float brush=(1.-smoothstep(.41,1.23,width))*smoothstep(.0,.17,bristle)*(1.-smoothstep(.68,1.,bristle));
  float ink=1.-(1.-.83*brush)*(1.-.92*marks.r);
  diffuseColor.rgb=mix(diffuseColor.rgb,vec3(.068,.022,.011),ink);
  // Worn red lacquer has run into the smile. Leave the hairline at
  // the centre black on both plates, even when the voice parts them.
  float x2=p.x*p.x/108.5764;
  float crease=-32.32+.31*cos(p.x*.735)*exp(-p.x*p.x/17.3056)
    +(1.19+.015*rest.x)*x2*exp(1.02-1.03*x2);
  float dy=p.y-crease;
  float height=dy>0.?2.65+1.24*exp(-pow(abs(p.x-3.)*.5,2.)):4.09;
  float profile=length(vec2(p.x/10.57,dy/height));
  float lipstick=1.-smoothstep(.85,1.095,profile+.095*grain);
  float seams=(1.-smoothstep(.27,1.39,abs(dy)+.19*grain))* (1.-smoothstep(12.,16.4,p.x));
  float corner=exp(-pow(length(vec2((p.x-13.96)*.4,dy*.58)),2.));
  float repair=exp(-pow(abs(dy+.04-.59*max(0.,p.x-13.)) * 1.84,2.))*(1.-smoothstep(15.8,20.,p.x));
  vec3 madder=mix(vec3(.239,.019,.023),vec3(.115,.007,.012),smoothstep(-.83,.19,dy));
  diffuseColor.rgb=mix(diffuseColor.rgb,madder*(1.+.69*grain),lipstick);
  diffuseColor.rgb*=1.-.94*seams;
  diffuseColor.rgb*=max(.04,1.-.71*corner-.69*repair);
  // Nose and residual skin pigments are kept separate from the threadlike
  // crazing in the glaze. Only the darker fibres of those cracks catch light.
  float nostril=length((p-vec2(3.68,-21.59+.18*(p.x-3.6)))/vec2(1.68,1.08));
  diffuseColor.rgb*=1.-.86*exp(-nostril*nostril);
  diffuseColor.rgb*=1.-vec3(.26,.38,.41)*exp(-pow(length((p-vec2(2.,-22.))/vec2(6.5,2.67)),2.));
  diffuseColor.rgb*=1.-.98*pow(marks.b,.62);
  diffuseColor.rgb=mix(diffuseColor.rgb,vec3(.85,.64,.49),.63*marks.g);
  float relief=.34*marks.b+.057*grain;
  normal=normalize(normal+vec3(dFdx(relief),dFdy(relief),0.));
  roughnessFactor=.395+.101*grain+.15*socket-.158*lipstick+.18*marks.b;
  specularTint=vec3((1.-.88*socket)*(1.-.87*seams));
}else if(layer==2){
  // The dark annulus, radial blue glass and pupil are one continuous dome.
  vec2 p=rest.xy/6.55;
  float r=length(p),a=atan(p.y,p.x);
  float vein=texture2D(mohair,vec2(a/6.2831853+.008*sin(14.*r),.41*r)).r;
  float limbus=smoothstep(.79,1.,r);
  float ring=exp(-pow(abs(r-.648-.043*vein)*23.,2.));
  vec3 blue=vec3(.031,.086,.110)*(.27+1.65*vein)+vec3(.169,.089,.039)*ring;
  blue*=.93-.77*limbus;
  vec3 iris=mix(vec3(.0009,.0019,.0028),blue,smoothstep(.59,.63,r));
  vec3 ivory=vec3(.38,.31,.261)*(1.-.66*smoothstep(.92,1.5,r));
  diffuseColor.rgb=mix(iris,ivory,smoothstep(.981,1.02,r));
  diffuseColor.rgb*=.81-.58*smoothstep(-.25,.55,p.y);
  roughnessFactor=.21;
  specularTint=vec3(.53,.57,.66);
}else if(layer==3){
  vec2 dir=panel.yx;
  vec3 fibre=texture2D(mohair,dir).rgb-.5;
  vec3 crossing=texture2D(mohair,vec2(dir.x+.036*sin(dir.y*8.),dir.y+.28)).rgb-.5;
  float band=.72*fibre.r+.28*crossing.r;
  diffuseColor.rgb*=vec3(1.)+vec3(1.73,1.88,1.98)*band;
  vec3 line=normalize(dFdx(vViewPosition)*dFdy(dir.x)-dFdy(vViewPosition)*dFdx(dir.x)+vec3(1.e-10));
  float grazing=1.-abs(dot(normal,normalize(vViewPosition)));
  diffuseColor.rgb*=1.+.43*grazing*grazing;
  normal=normalize(normal+(.58*fibre.g+.37*crossing.b)*cross(line,normal));
  roughnessFactor=.486+.19*fibre.b-.16*band;
  specularTint=vec3(.98,.72,.46)*(.79+1.13*band+.31*crossing.g);
}else if(layer>=4 && layer<=7){
  // Use the same gold piping and scalloped thread as the hero, filtered
  // over the footprint of a stitch so that long shots retain a clean line.
  float edge=0.;
  float w=panel.x*6.2831853;
  float y=rest.y;
  if(layer==4){
    float v=(panel.y-.918)*100.;
    float petal=v+2.9*cos(36.*w);
    edge=exp(-pow(abs(petal)*1.31,2.))+.78*exp(-pow(abs(v-4.86)*1.33,2.));
    edge+=.64*exp(-pow(abs(v+4.1-1.15*cos(18.*w))*1.77,2.));
    float folds=.5+.5*cos(18.*w+.52*panel.y);
    diffuseColor.rgb*=.68+.42*folds;
  }else if(layer==5){
    float dart=abs(abs(rest.x)-16.-.115*(y-43.));
    edge=exp(-dart*dart)*smoothstep(0.,30.,rest.z);
    float stud=length(vec2(rest.x,mod(y-51.,10.)-5.));
    edge+=step(53.,y)*step(y,80.)*step(15.,rest.z)*(1.-smoothstep(1.32,2.31,stud));
  }else if(layer==6){
    float stitch=y+36.+1.76*cos(14.*w);
    edge=.63*exp(-stitch*stitch)+.59*exp(-pow(abs(y+39.)*1.4,2.));
    diffuseColor.rgb*=.94+.12*sin(14.*w+.081*y);
  }else edge=.71*exp(-pow(abs(y+39.+1.9*cos(16.*w)),2.));
  float fuzz=pow(1.-abs(dot(normal,normalize(vViewPosition))),2.);
  diffuseColor.rgb*=.88+.65*grain+.39*fuzz;
  float resolve=1.-smoothstep(.8,3.9,fwidth(rest.y));
  diffuseColor.rgb=mix(diffuseColor.rgb,vec3(.49,.239,.093),clamp((.19+.47*resolve)*edge,0.,1.));
  roughnessFactor=(layer==7?.44:.76)-.21*edge+.12*grain;
  specularTint=vec3(.91,.63,.54);
}else if(layer==8 || layer==9 || layer==10 || layer==15){
  float n=layer==9?50.:layer==10?14.:24.;
  float x=panel.x*6.2831853*n;
  if(layer==8){
    float gather=sin(x)*.5+.5;
    float row=rest.y-97.+1.63*cos(x);
    float seam=exp(-row*row)+exp(-pow(abs(row-4.),2.))+.56*exp(-pow(abs(row+3.),2.));
    diffuseColor.rgb*=vec3(.98,.92,.82)*(.69+.28*gather+.49*grain);
    diffuseColor.rgb*=1.-vec3(.19,.37,.55)*seam;
    diffuseColor.rgb*=1.-.48*smoothstep(98.,118.,rest.y);
  }else{
    float u=fract(panel.x*n)-.5,v=panel.y;
    float picot=abs(length(vec2(u*2.1,(v-.49)*2.62))-.83);
    float thread=abs(v-.28-.29*cos(x+.17));
    float weave=max(1.-smoothstep(.04,.24,picot),1.-smoothstep(.041,.203,thread));
    diffuseColor.rgb*=vec3(.98,.85,.7)*(.36+.66*weave+.24*grain);
  }
  roughnessFactor=.71;
}else if(layer==11){
  float knit=.78+.18*grain+.094*sin(87.96459*panel.x);
  float edge=1.-smoothstep(.58,1.45,abs(mod(rest.y+2.,3.43)-1.7));
  float hem=smoothstep(58.,65.,-rest.y)+1.-smoothstep(12.,17.,-rest.y);
  diffuseColor.rgb*=vec3(.96,.91,.84)*knit*(1.-.31*edge*hem);
  roughnessFactor=.81;
}else if(layer==12){
  metalnessFactor=.76;roughnessFactor=.39+.26*grain;
}else if(layer==13){
  roughnessFactor=.29;
}else if(layer==14){
  specularTint=vec3(.034);
  roughnessFactor=.89;
}
````

## src/twins.js

````js
import * as T from 'three'
import finish from './twins.glsl'

// Periodic strands, loose bundles and tilt. Filtering the small strip keeps
// highlights stable when all forty-four wigs fit inside a torch beam.
function mohair(){
 const w=512,h=64,data=new Uint8Array(4*w*h)
 const {sin,cos,PI}=Math
 let speck=469
 for(let j=0;j<h;j++)for(let i=0;i<w;i++){
   const u=i*2*PI/w,v=j*2*PI/h
   const x=u+.047*sin(3*u+v)+.014*sin(11*u-2*v)+.007*cos(17*u+v*3)
   const streak=sin(7*x+sin(4*x))+.64*cos(12*x-3)+.37*sin(21*x+v)
   const fine=.37*cos(43*x+sin(8*x-v))+.47*sin(92*x)+.33*sin(126*x+cos(u*9))
   const k=(i+j*w)*4
   data[k]=Math.min(255,Math.max(0,123+43*streak+87*fine))
   data[k+1]=125+47*cos(7*x)+36*sin(12*x-3)+36*sin(21*x+v)
   data[k+2]=128+52*cos(27*x)+67*sin(57*x+sin(17*x-2*v))
   // The fourth channel is isotropic porcelain grain, independent of the wig.
   speck=Math.imul(1664525,speck)+1013904223|0
   data[k+3]=speck>>>24
 }
 const tex=new T.DataTexture(data,w,h)
 tex.generateMipmaps=true;tex.minFilter=T.LinearMipmapLinearFilter;tex.magFilter=T.LinearFilter
 tex.wrapS=tex.wrapT=T.RepeatWrapping;tex.needsUpdate=true
 return tex
}

export function twinMaterial(marks){
 const mat=new T.MeshStandardMaterial({vertexColors:true,roughness:.54,side:T.DoubleSide})
 mat.name='Eleanor / chorus'
 mat.customProgramCacheKey=()=>'Eleanor chorus'
 let fibres
 mat.onBeforeCompile=s=>{
   s.uniforms.lacquer={value:marks()}
   s.uniforms.mohair={value:fibres??=mohair()}
   const vary='varying vec3 rest; varying vec2 panel; varying float dye;\n'
   s.vertexShader=vary+'attribute float finish;\n'+s.vertexShader.replace('#include <begin_vertex>',
     '#include <begin_vertex>\nrest=position; panel=uv; dye=finish;')
   s.fragmentShader=vary+'uniform sampler2D lacquer; uniform sampler2D mohair;\n'+s.fragmentShader
     .replace('#include <normal_fragment_maps>','#include <normal_fragment_maps>\n'+finish)
     .replace('#include <opaque_fragment>','outgoingLight+=totalSpecular*(specularTint-vec3(1.));\n#include <opaque_fragment>')
 }
 return mat
}
````

## src/varnish.js

````js
import * as T from 'three'
import {smooth as S,rng} from './atelier.js'

// Height/finish of a hand-rubbed surface. Its long fine scratches disturb
// the reflected practicals, not the geometry of the inlay or its shadow.
function rubbed(){
 const c=document.createElement('canvas')
 c.width=1536;c.height=768
 const g=c.getContext('2d'),rand=rng(7125)
 g.fillStyle='#7f7f7f';g.fillRect(0,0,c.width,c.height)
 g.lineCap='round'
 for(let i=0;i<15270;i++){
   const x=rand()*1536,y=rand()*768
   const l=4+173*rand()**4
   g.lineWidth=.26+1.16*rand()
   g.strokeStyle=rand()<.46?'rgba(33,31,29,.28)':'rgba(241,238,233,.24)'
   g.beginPath()
   g.moveTo(x,y);g.lineTo(x+l,y+(rand()-.5)*(i%49?1.15:36))
   g.stroke()
 }
 for(let i=0;i<190;i++){
   const a=rand()*6.28
   g.strokeStyle='rgba(234,223,209,.17)';g.lineWidth=.43+rand()*.97
   g.beginPath();g.arc(rand()*1536,rand()*768,28+rand()*420,a,a+.007+.67*rand()**2);g.stroke()
 }
 const map=new T.CanvasTexture(c)
 map.anisotropy=8;map.wrapS=map.wrapT=T.RepeatWrapping
 return map
}

const library=`
 varying vec3 plankWorld;
 uniform vec4 teaAndSaucer;
 uniform vec4 flameAndGlass;
 uniform vec3 lacquerLights;
 uniform sampler2D wax;
 // Mirror a small area light in a horizontal surface, with roughness
 // broadened along the direction of incidence at grazing angles.
 float reflected(vec3 p,vec3 light,vec2 radius,vec2 scratch){
   float h=max(.001,light.y-p.y);
   vec3 ray=cameraPosition-p;
   vec2 centre=mix(light.xz,cameraPosition.xz,h/(h+max(.012,ray.y)));
   vec2 a=(centre-p.xz)+scratch*(.014+.013*h);
   vec2 axis=normalize(ray.xz+vec2(.00001));
   vec2 q=vec2(dot(a,vec2(axis.y,-axis.x)),dot(a,axis)*mix(.36,1.,abs(normalize(ray).y)));
   q/=radius;
   return exp(-dot(q,q));
 }
`
const floor=`
 vec3 pWood=plankWorld;
 vec2 qWood=pWood.xz;
 vec2 sc=texture2D(wax,qWood*vec2(.95,1.75)).rg-.5;
 sc.x+=.066*sin(qWood.y*182.);
 float glancing=1.-clamp(normalize(cameraPosition-pWood).y,0.,1.);
 vec3 flamePos=vec3(-1.857,.47,-3.081);
 float hearth=reflected(pWood,flamePos,vec2(.49,.3),sc);
 float blade=reflected(pWood,flamePos,vec2(.19,.135),sc);
 vec3 coloured=vec3(.083,.023,.004)*(hearth+.98*blade)*lacquerLights.x;
 float pane=reflected(pWood,vec3(3.53,1.26,-1.22),vec2(1.49,.54),sc);
 coloured+=vec3(.007,.017,.036)*pane*(.26+lacquerLights.y);
 outgoingLight+=coloured*(.23+1.34*glancing)*max(.28,.86+sc.y);
`
const table=`
 vec3 pWood=plankWorld;
 vec2 qWood=pWood.xz;
 float topFace=smoothstep(.45,.4596,pWood.y);
 vec2 sc=texture2D(wax,(qWood-vec2(-.65,1.62))*vec2(.769,1.47)).rg-.5;
 sc.x+=.18*(texture2D(map,vMapUv).r-.59);
 vec3 wick=vec3(flameAndGlass.x,.654,flameAndGlass.y);
 vec3 cup=vec3(teaAndSaucer.x,.536,teaAndSaucer.y);
 vec3 plate=vec3(teaAndSaucer.z,.481,teaAndSaucer.w);
 vec3 key=vec3(.328,.575,1.884);
 float glancing=1.-clamp(normalize(cameraPosition-pWood).y,0.,1.);
 float lamp=reflected(pWood,wick,vec2(.023,.045),sc)+.162*reflected(pWood,wick,vec2(.064,.145),sc);
 float silver=reflected(pWood,cup,vec2(.086,.062),sc);
 float gold=reflected(pWood,key,vec2(.088,.075),sc);
 float tea=reflected(pWood,plate,vec2(.142,.064),sc);
 float casement=reflected(pWood,vec3(3.55,1.47,-1.26),vec2(.84,.47),sc);
 float tightness=1.-.56*silver-.52*gold-.32*tea;
 vec3 sheen=vec3(.54,.212,.044)*lamp*flameAndGlass.z;
 sheen+=vec3(.018,.033,.038)*silver+vec3(.046,.014,.004)*gold+vec3(.041,.015,.005)*tea;
 sheen+=vec3(.013,.022,.062)*casement;
 float distCandle=length(qWood-wick.xz);
 float falloff=1./(1.+96.*distCandle*distCandle);
 vec3 diffuseBounce=falloff*flameAndGlass.z*vec3(.28,.061,.008)*(.53+texture2D(map,vMapUv).r);
 float shadowLamp=smoothstep(.056,.098,distCandle);
 float contactLift=smoothstep(.02,.10,length(qWood-cup.xz));
 float grainFactor=clamp(1.+(sc.x+sc.y)*1.8,.24,1.82);
 outgoingLight*=mix(1.,clamp(tightness,.28,1.)*(.34+.66*shadowLamp)*(.84+.16*contactLift),topFace);
 outgoingLight+=topFace*shadowLamp*(diffuseBounce+sheen*grainFactor*(.119+.93*pow(glancing,1.7))*lacquerLights.y);
`
export function inlay(room,tea){
 const wax=rubbed(),u={wax:{value:wax},teaAndSaucer:{value:new T.Vector4()},flameAndGlass:{value:new T.Vector4()},lacquerLights:{value:new T.Vector3()}}
 for(const [name,extra] of [['Rosewood marquetry table / oak',table],['Parquet and Persian wool / oak',floor]]){
   const obj=room.root.getObjectByName(name)
   if(!obj)continue
   const oak=obj.material.clone()
   oak.name=name
   oak.customProgramCacheKey=()=>name
   oak.roughness=extra===table?.372:.465
   oak.onBeforeCompile=sh=>{
     Object.assign(sh.uniforms,u)
     sh.vertexShader='varying vec3 plankWorld;\n'+sh.vertexShader.replace('#include <begin_vertex>','#include <begin_vertex>\nplankWorld=(modelMatrix*vec4(position,1.)).xyz;')
     sh.fragmentShader=library+sh.fragmentShader.replace('#include <opaque_fragment>',extra+'\n#include <opaque_fragment>')
   }
   obj.material=oak
 }
 return F=>{
   const t=F.time,flameTime=t>=245?t-245:t
   const drift=S(270,273,t),c=tea.cup.position,p=tea.plate.position
   u.teaAndSaucer.value.set(c.x,c.z,p.x,p.z)
   u.flameAndGlass.value.set(-.516+.015*drift,1.843+.278*drift,F.room*(.91+.089*Math.sin(7.3*flameTime)+.041*Math.sin(15.88*flameTime)),0)
   u.lacquerLights.value.set(F.fire*(1+.052*Math.sin(6.6*flameTime)),F.room,F.tree)
 }
}
````

## src/viewer.js

````js
import * as T from 'three'
import {v,group,mat,tube,ellipse,cloth,paint,grain,bake,rng,TAU,smooth as S,fade} from './atelier.js'
import {makeHands} from './handActing.js'
import {fingerShadows} from './dollMaterials.js'
function wool(dark){
 let tex=paint(512,512,(g,W,H,R)=>{
 g.fillStyle=dark?'#28242a':'#2b403a';g.fillRect(0,0,W,H)
 for(let j=-1;j<32;j++)for(let i=0;i<32;i++)for(let d of [-1,1]){
 let x=i*16+8+d*3,y=j*16+8
 g.save();g.translate(x,y);g.rotate(d*.39);let gr=g.createLinearGradient(-3,0,4,0)
 gr.addColorStop(0,'#151415a0');gr.addColorStop(.33,'#cbc1ac32');gr.addColorStop(.67,'#cbc1ac11');gr.addColorStop(1,'#1515158f')
 g.fillStyle=gr;g.beginPath();g.ellipse(0,0,3.3,10,0,0,TAU);g.fill();g.restore()
 }grain(g,W,H,R,15)
 },dark?6:3)
 const m=mat(0xffffff,.93,0,{map:tex,bumpMap:tex,bumpScale:.00116,side:T.DoubleSide})
 return m
}
// The doll rests on the two wrinkled trouser legs. Her left shoe loads a
// higher fold, then both thighs yield together as she pushes off. Keep the
// contact shadow on the receiving wool, away from her lace and stockings.
function bearWeight(thigh){
 const g=thigh.geometry
 g.setAttribute('color',new T.BufferAttribute(new Float32Array(g.attributes.position.count*3).fill(1),3))
 const targets=[0,1].map(press=>{
   const h=g.clone(),{position:p,color:c}=h.attributes
   for(let i=0;i<p.count;i++){
     const x=p.getX(i),y=p.getY(i),z=p.getZ(i)
     const top=S(.523,.554,y)*(1-S(.121,.177,Math.abs(x)))
     const fold=(1-S(.023,.115,Math.abs(z-2.902)))*(1-S(.026,.068,Math.abs(x+.066)))
     const seat=S(2.818,2.868,z)*(1-S(3.094,3.166,z))
     p.setY(i,y-top*(.009*fold+(.00026+.0089*press)*seat))
     const light=1-top*seat*(.65+.12*press)
     c.setXYZ(i,light,light,light)
   }
   h.computeVertexNormals()
   return h
 })
 for(const a of ['position','normal','color'])g.morphAttributes[a]=targets.map(o=>o.attributes[a])
 thigh.updateMorphTargets()
 return thigh.morphTargetInfluences
}
function lap(scene){
 const root=group(scene),denim=wool(true),worn=denim.clone(),knees=[]
 worn.vertexColors=true
 for(let side of [-1,1]){
 const shape=(u,t)=>{
  let a=u*TAU,z=2.787+.78*t
  let r=.104*Math.pow(Math.max(.0001,Math.sin(Math.PI*t)),.21)
  let wrinkle=.006*Math.sin(t*54+1.65*Math.sin(a)+Math.cos(a*3))+ .002*Math.cos(t*117+4*Math.sin(a))
  let crease=.024*Math.exp(-((t-.372)**2)/.01)*Math.max(0,Math.cos(a))
  return v(side*(.087+.041*(1-t))+Math.sin(a)*(r+wrinkle),.504+Math.cos(a)*(r*.945-crease+wrinkle)-.034*t,z)
 }
 knees.push(bearWeight(cloth(root,worn,shape,60,125)))
 tube(root,mat(0x433637,.94),Array.from({length:50},(_,i)=>shape(side>0?.204:.796,.04+.91*i/49).toArray()),.002,53,7)
 ellipse(root,denim,.119*side,.293,2.837,.081,.258,.091)
 }
 function update(t){
   const load=fade(t,285.624,285.88,295.439,295.568)
   const push=load*S(295.296,295.419,t)
   for(const target of knees){target[0]=load-push;target[1]=push}
 }
 return {root,update}
}
function lockOfHair(scene){
 const lock=group(scene),rnd=rng(1739)
 const tones=[0x58301a,0x9f672f,0xbe8a46,0xe8ba71].map((c,i)=>mat(c,.56-i*.045,.023,{
   emissive:c,emissiveIntensity:[.04,.071,.09,.126][i]
 }))
 for(let i=0;i<98;i++){
   const bundle=i%5,fly=i>83
   const a=bundle*.426+(.5-rnd())*.19
   const phase=a+(rnd()-.5)*(fly?1.87:.44)
   const span=.88+.18*rnd(),loops=7.95+.21*bundle+rnd()*.55
   const radius=.009+.0017*bundle+(rnd()-.5)*(fly?.014:.005)
   const drag=rnd()*.014,wiggle=TAU*rnd()
   const points=Array.from({length:43},(_,j)=>{
     let u=j/42*span,t=phase+u*loops
     let f=radius*(.84+.19*Math.sin(t+.4)+.087*Math.cos(3*t+wiggle))
     return [.054*(1-u)**2+f*Math.cos(t)+.0008*Math.cos(wiggle+u*23),
       .088-(.126+drag)*u+.003*Math.sin(t*1.04+wiggle*.12),f*Math.sin(t)+.0009*Math.cos(t*2.4+wiggle)]
   })
   const o=tube(lock,tones[i%19<2?3:i%4===2?2:i%3?1:0],points,fly?.000046:.000064+rnd()*.000041,63,5)
   const {position:p,normal:n}=o.geometry.attributes
   for(let j=52;j<=63;j++){
     const trim=o.geometry.parameters.radius*.79*((j-52)/11)**1.3
     for(let k=j*6;k<j*6+6;k++)p.setXYZ(k,p.getX(k)-n.getX(k)*trim,p.getY(k)-n.getY(k)*trim,p.getZ(k)-n.getZ(k)*trim)
   }
   o.castShadow=false
 }
 bake(lock);lock.traverse(x=>x.castShadow=false)
 return lock
}
export function viewpoint(scene,actors,tea,present,winter){
 const knees=lap(scene),arms=makeHands(scene,actors,present),hands=arms.hands
 const curl=lockOfHair(scene)
 function update(F){
 const {time:t,camera:c}=F
 const sitting=t<49.44||t>=215.54&&t<270.29||t>=275.59
 // The seated lap supports Eleanor. Keep the walking rig, including its
 // contact shadows, out of the first-person scene in every other pose.
 knees.root.visible=sitting
 if(sitting)knees.update(t)
 curl.visible=t>167.92&&t<169
 if(curl.visible){
  let s=(t-167.92)/1.08
  curl.position.copy(c.localToWorld(v(.131-.077*Math.sin(s*Math.PI),.093-s*.19,-.217-.012*Math.cos(6*s))))
  curl.quaternion.copy(c.quaternion)
  curl.rotateZ(-.19+.377*Math.sin(s*3.8));curl.rotateY(.52*Math.cos(4.9*s))
 }
 arms.update(F,sitting)
 fingerShadows(hands,t)
 }
 return {knees,hands,update}
}
````

## src/visibility.js

````js
import * as T from 'three'

// This private bundle pins Three r180. Keep the same array of lights in
// every shot, but skip shadow lookups and BRDF terms for unlit fragments.
// No extra shader permutations when the room lamps go out one by one.
export function directLightGuards(){
 const chunk=T.ShaderChunk.lights_fragment_begin
 if(chunk.includes('bool receivingLight'))return
 const edited=chunk.replace('IncidentLight directLight;', 'IncidentLight directLight;\nbool receivingLight;')
  .replace(/(get(?:Point|Spot|Directional)LightInfo\([^;]*?;)/g,`$1
   // Skin uses wrapped diffuse and sees warm transmission past the terminator.
   // Its scattering contribution falls to zero before this earlier cutoff.
   #ifdef SKIN_BACKSCATTER
     receivingLight = directLight.visible && (dot(geometryNormal, directLight.direction)>-0.79 ||
   #else
     receivingLight = directLight.visible && (dot(geometryNormal, directLight.direction)>0.0 ||
   #endif
           dot(geometryClearcoatNormal,directLight.direction)>0.0);
   if(receivingLight){`)
  .replace(/(RE_Direct\( directLight,[^;]+;)/g,'$1\n}')
 if((edited.match(/if\(receivingLight\)/g)||[]).length===3 &&
    (edited.match(/RE_Direct\( directLight,/g)||[]).length===3)T.ShaderChunk.lights_fragment_begin=edited
}

// Coarse front-to-back order and a depth-only copy of the opaque curls.
// The three densely overlapping meshes share their vertex buffers and
// transforms with the originals. No second render pass or MSAA resolve.
export function arrange(viewer,present,actors){
 const order=(node,priority)=>{
   node.traverse(o=>{
     if(o.isMesh&&o.material.depthWrite&&!o.material.transparent&&!o.renderOrder)o.renderOrder=priority
   })
 }
 for(let h of viewer.hands)order(h.root,-5)
 for(let card of [present.tag,present.note,present.rule])order(card,-4)
 order(present.lid,-3)
 order(actors.hero.root,-2)
 order(present.p,-1)
 order(viewer.knees.root,-1)
 const early=new T.MeshBasicMaterial({side:T.DoubleSide,colorWrite:false,depthWrite:true})
 const curls=[]
 actors.hero.root.traverse(o=>{
   if(o.isMesh&&!o.material.transparent&&!o.isSkinnedMesh&&!o.morphTargetInfluences&&o.material.name==='Eleanor / hair')curls.push(o)
 })
 for(let hair of curls){
   const mask=new T.Mesh(hair.geometry,early)
   mask.name='Curls · early depth'
   mask.renderOrder=-6
   mask.castShadow=mask.receiveShadow=false
   hair.add(mask)
 }
}
````

## src/winding.js

````js
import * as T from 'three'
import {v,TAU,smooth as S,fade} from './atelier.js'
import {axis} from './grasp.js'

// The three brass petals repeat every 120 degrees. Only the driving
// stroke moves the shaft. During recovery the other hand bears the load.
export const pitch=TAU/3, depth=37
const turns=[[79.54,79.984],[80.327,80.748],[81.105,81.584]]
export function winding(t){
 let count=0,lift=0,open=0,reset=0,engaged=false,pressure=0
 for(const [start,end] of turns){
   const u=S(start,end,t)
   count+=u
   pressure+=Math.sin(u*Math.PI)
   if(t>=start&&t<=end)engaged=true
 }
 for(let j=0;j<2;j++){
   const a=turns[j][1],b=turns[j+1][0]
   reset+=S(a+.074,b-.076,t)
   open+=fade(t,a,a+.075,b-.077,b)
   lift+=fade(t,a+.015,a+.126,b-.128,b-.014)
 }
 const outside=1-fade(t,79.348,79.54,81.584,81.801)
 open+=outside
 lift+=1-fade(t,79.204,79.44,81.676,81.914)
 return {angle:count*pitch-.692,load:count/3,reset,open,lift,engaged,pressure}
}
// Fingertip registration from the subdivided skin in the key coordinate
// system, in mm. Both pads transmit torque at the same fixed radius.
const pose={fingers:[[-.02,.585,1.04,.575],[.053,.81,1.35,.77],[.06,.915,1.45,.81],[.103,1.04,1.47,.81]],
 thumb:[-46,-31,-54,-54,-53,-82,-46,-77,-103,-.94,.21,.27],twist:.49}
const Z=v(0,0,1),face=new T.Quaternion().setFromAxisAngle(v(0,1,0),Math.PI)
const roll=new T.Quaternion().setFromAxisAngle(v(0,1,0),-.48)
const gripQ=new T.Quaternion(.313744,.409587,.295747,.803951).normalize().premultiply(roll)
const heel=v(103.04-13,42.78,76.31).applyQuaternion(roll).add(v(13.45,.054,0))
export function windHand(key,w){
 const {reset,open,lift,pressure}=w
 const g={thumb:pose.thumb.slice(),twist:pose.twist,fingers:pose.fingers.map(([s,a,b,c],i)=>{
   if(!i)return [s,a-.067*open,b-.092*open,c-.056*open]
   return [s,a+.036*pressure-.061*open,b+.028*pressure-.044*open,c-.042*open]
 })}
 for(let i=0;i<3;i++){
   g.thumb[i+6]+=axis[i]*(5.35+8.1*open)
   g.thumb[i+3]+=axis[i]*(5.35+8.1*open)*.63
 }
 const q=key.getWorldQuaternion(new T.Quaternion()).multiply(face)
 q.multiply(new T.Quaternion().setFromAxisAngle(Z,reset*pitch))
 const p=heel.clone().add(v(lift*16+open*4.4,0,depth+lift*35)).multiplyScalar(.001)
 p.applyQuaternion(q).add(key.getWorldPosition(v()))
 return {p,q:q.multiply(gripQ),g}
}

// Use the actual articulated tip vertices, in millimetres, to tint the
// crescent of skin that is in contact with the polished wire. This follows
// the two pads as they peel away, including partial turns held by the viewer.
const pigment=new WeakMap()
export function tintPads(hand,w,t){
 const attribute=hand.skin.geometry.attributes.color
 let base=pigment.get(hand)
 if(!w||t<79.22||t>81.897||w.lift>.36){
   if(base){
     attribute.array.set(base)
     attribute.needsUpdate=true
     pigment.delete(hand)
   }
   return
 }
 if(!base){base=attribute.array.slice();pigment.set(hand,base)}
 const p=v(),origin=heel.clone().add(v(w.lift*16+w.open*4.4,0,w.lift*35))
 for(const j of [0,4])for(const i of hand.contact.fingers[j].tipIndices){
   p.fromArray(hand.contact.positions,i*3).applyQuaternion(gripQ).add(origin)
   const u=p.x-13,a=Math.atan2(p.y*6.95,u*4.72)
   const gap=Math.max(0,Math.hypot(u-6.95*Math.cos(a),p.y-4.72*Math.sin(a),p.z)-1.68)
   const edge=Math.exp(-gap*.39),press=w.pressure*Math.exp(-gap*.27)
   attribute.setXYZ(i,base[i*3]*(1-.52*edge+.067*press),
     base[i*3+1]*(1-.59*edge+.193*press),base[i*3+2]*(1-.63*edge+.144*press))
 }
 attribute.needsUpdate=true
}
````

## src/winter.js

````js
import * as T from 'three';
import {V,TAU,UP,C,seed,batch,canvas,mesh,group,std,grid,shadowMap,fiber} from './winterBase.js';
import {bulbs} from './winterLights.js';
import {createFir} from './winterFir.js';
import {createNight} from './winterNight.js';

const center=V(1.78,0,-1.02);
function radial(y,a,r){return V(center.x+Math.sin(a)*r,y,center.z+Math.cos(a)*r)}
function radius(y){return Math.max(.06,1.13-Math.max(0,y-.55)*.292)}
function goldTransfer(){
  const [t,ctx]=canvas(1024,512);
  ctx.fillStyle='black';ctx.fillRect(0,0,1024,512);
  ctx.fillStyle=ctx.strokeStyle='white';ctx.lineWidth=1.18;ctx.lineJoin='round';ctx.lineCap='round';
  function dot(x,y,s){ctx.beginPath();ctx.arc(x,y,s,0,TAU);ctx.fill()}
  for(let n=0;n<16;n++){
    ctx.save();ctx.translate(n*64+32,251);
    const b=n%2?16:11;
    for(let i=0;i<6;i++){
      ctx.rotate(TAU/6);ctx.beginPath();ctx.moveTo(0,0);ctx.lineTo(0,-b);
      ctx.moveTo(-.262*b,-.52*b);ctx.lineTo(0,-.8*b);ctx.lineTo(.262*b,-.52*b);
      ctx.moveTo(0,-.39*b);ctx.lineTo(-.179*b,-.273*b);ctx.moveTo(0,-.39*b);ctx.lineTo(.179*b,-.273*b);ctx.stroke();
      dot(0,-b-2,1.09);
    }
    for(let s of [-1,1]){
      ctx.beginPath();ctx.moveTo(-32,s*2);ctx.bezierCurveTo(-16,s*29,16,s*29,32,s*2);ctx.stroke();
      for(let j=0;j<12;j++)dot((j-6)*64/12,s*27.5,.89);
      dot(s*24,0,1.92);
    }
    ctx.restore();
  }
  t.anisotropy=4;return t;
}
function baubles(root,u,nodes){
  const colorSet=[0x960a1a,0x850721,0xab3026,0xe2a349,0xd4934e,0xf7ddab,0x175356];
  const rng=seed(8132),brass=std(0xf9b64f,.25,.7),ball=std(0xffffff,.162,.63),foils=goldTransfer();
  // A row stores the nearest twelve lights and their actual emitted colours.
  // Glints move across the curved glass during a touch, including at very close
  // focus. This replaces the repeating dot pattern of a generic environment.
  const samples=12,records=new Float32Array(128*samples*2*4);
  const reflections=new T.DataTexture(records,samples*2,128,T.RGBAFormat,T.FloatType);
  reflections.needsUpdate=true;
  let series=0;
  function nearest(where){
    const lights=nodes.slice().sort((a,b)=>a.p.distanceToSquared(where)-b.p.distanceToSquared(where));
    for(let i=0;i<samples;i++){
      const k=(series*samples+i)*8,{p,c}=lights[i];
      records.set([p.x,p.y,p.z,1.,c.r,c.g,c.b,1.],k);
    }
    series++;
  }
  ball.onBeforeCompile=s=>{
    s.uniforms.lit=u.tree;s.uniforms.firelight=u.fire;s.uniforms.roomLight=u.room;
    s.uniforms.foil={value:foils};s.uniforms.specLights={value:reflections};
    s.vertexShader='varying vec3 mark,glassPoint;flat out int row;\n'+s.vertexShader.replace('#include <begin_vertex>',`
      #include <begin_vertex>
      mark=vec3(uv,instanceMatrix[3].y<0.?1.:step(.59,fract(instanceMatrix[3].x*9.6+instanceMatrix[3].z*.537)));
      glassPoint=(modelMatrix*instanceMatrix*vec4(position,1.)).xyz;
      row=instanceMatrix[3].y<0.?0:gl_InstanceID+1;
    `);
    s.fragmentShader='uniform float lit, firelight,roomLight; uniform sampler2D foil,specLights; varying vec3 mark,glassPoint;flat in int row;\n'+s.fragmentShader.replace('#include <color_fragment>',`
      #include <color_fragment>
      float transfer=texture2D(foil,mark.xy).r*mark.z;
      diffuseColor.rgb=mix(diffuseColor.rgb,vec3(.96,.65,.22),transfer);
    `).replace('#include <opaque_fragment>',`
      vec3 vv=normalize(vViewPosition);
      vec3 r=inverseTransformDirection(reflect(-vv,normal),viewMatrix);
      float edge=pow(1.-max(0.,dot(vv,normal)),3.);
      vec2 win=r.zy/max(.001,r.x);
      vec2 grid=win*vec2(3.6,3.2),bars=abs(fract(grid)-.5);
      vec2 rad=clamp(.5*fwidth(grid),vec2(.019),vec2(.5));
      vec2 beam=(1.-smoothstep(.043-rad,.043+rad,bars))*min(vec2(1.),.07/rad);
      float pane=step(.01,r.x)*(1.-beam.x)*(1.-beam.y)*step(abs(win.x),1.65)*step(abs(win.y-.32),.91);
      float flame=pow(max(0.,dot(r,normalize(vec3(-1.,-.24,.24)))),28.);
      vec3 glint=vec3(0.);
      vec3 dd=fwidth(r);
      float pixel=min(.075,dot(dd,dd)*.18);
      for(int i=0;i<12;i++){
        vec3 p=texelFetch(specLights,ivec2(i*2,row),0).xyz-glassPoint;
        vec3 colour=texelFetch(specLights,ivec2(i*2+1,row),0).xyz;
        float len2=max(.001,dot(p,p));
        float size=.000129/len2+.00054;
        float width=size+pixel;
        vec3 delta=r-p*inversesqrt(len2);
        float squared=dot(delta,delta);
        glint+=colour*size/width*(7.14*exp(-squared/width)+.45*exp(-squared/(7.*width)));
      }
      vec3 env=vec3(.115,.217,.37)*pane+vec3(.64,.174,.04)*flame*firelight
         +lit*glint+vec3(.12,.079,.04)*roomLight*smoothstep(.5,1.,r.y);
      outgoingLight+=env*(.13+.57*edge+diffuseColor.rgb*.29)+diffuseColor.rgb*lit*(.075+transfer*.62);
      #include <opaque_fragment>`);
  };
  const ballsG=new T.SphereGeometry(1,18,14),crownG=new T.CylinderGeometry(.85,1,1,24);
  const a=crownG.getAttribute('position');
  for(let i=0;i<a.count;i++){const x=a.getX(i),z=a.getZ(i),k=.928+.075*Math.cos(12*Math.atan2(z,x));a.setX(i,x*k);a.setZ(i,z*k)}
  crownG.computeVertexNormals();
  const ringG=new T.TorusGeometry(1,.023,4,19);
  const groupParts=parent=>[
    batch(parent,parent===root?ballsG:new T.SphereGeometry(1,44,31),ball,'Glass ornaments'),batch(parent,crownG,brass,'Fluted caps'),batch(parent,parent===root?ringG:new T.TorusGeometry(1,.014,8,48),brass,'Gilt filigree'),batch(parent,new T.CylinderGeometry(1,1,1,6),brass,'Lurex hanging cords')
  ];
  const base=groupParts(root),pivot=group(root,V(1.22,1.41,-.19)),move=groupParts(pivot);
  const placed=[];
  function place([b,k,t,w],p,s,c,thread,pattern){
    nearest(p.y<0?V(1.22,1.23,-.19):p);
    b.put(p,s,s*1.03,s,c);
    const above=p.clone().add(V(0,s*1.084,0));k.put(above,s*.22,s*.235,s*.22);
    t.put(p.clone().add(V(0,s*1.297,0)),s*.105);
    for(let i=0;i<pattern;i++){
      const h=i===0?-.27:i===1?.27:-.18;
      t.put(p.clone().add(V(0,h*s*1.03,0)),s*Math.sqrt(1-h*h),s*Math.sqrt(1-h*h),s*.93,undefined,[Math.PI/2,0,0]);
    }
    const tip=p.clone().add(V(0,s*1.39,0)); w.rod(tip,p.clone().add(V(0,thread,0)),.00115);
    return thread;
  }
  place(move,V(0,-.18,0),.082,0xa90d25,.18,3);placed.push({p:V(1.22,1.23,-.19),s:.09,thread:.18});
  for(let i=0;i<10;i++){
    const y=.59+i*.32,phase=rng()*TAU,n=Math.ceil(radius(y)*9);
    for(let j=0;j<n;j++){
      const angle=phase+j*TAU/n+rng()*.3, height=y+.2*rng(),s=(.045+rng()*.048)*(1-.35*(i/10)**2);
      const p=radial(height,angle,1.045*radius(height)+s*.4);
      if(placed.some(q=>q.p.distanceTo(p)<q.s+s+.068)||nodes.some(q=>q.p.distanceTo(p)<s*.98))continue;
      if(p.y<.74&&p.z>-.24&&p.x>1.29&&p.x<1.78)continue;
      const thread=place(base,p,s,colorSet[Math.floor(rng()*colorSet.length)],s*1.56+rng()*.119,rng()<.39?2:0);
      placed.push({p,s,thread});
    }
  }
  [...move,...base].forEach(b=>b.end());return {pivot,placed};
}
function topper(root,nodes){
  const p=V(1.78,4.052,-1.02),pos=[],colors=[];
  const mount=group(root,p);mount.rotation.y=-.39;
  const points=Array.from({length:10},(_,i)=>{const a=i*TAU/10,b=i%2?.112:.261;return V(b*Math.sin(a),b*Math.cos(a),0)});
  const golden=std(0xffd479,.25,.43,{vertexColors:true,side:T.DoubleSide,emissive:0xffd185});
  golden.onBeforeCompile=s=>{
    s.fragmentShader=s.fragmentShader.replace('#include <emissivemap_fragment>',
      '#include <emissivemap_fragment>\ntotalEmissiveRadiance *= vColor.rgb;');
  };
  const brass=std(0xffcd7c,.29,.71);
  const edge=batch(mount,new T.CylinderGeometry(1,1,1,6,1,true),brass,'Folded brass seams');
  for(let i=0;i<10;i++)for(const s of [1,-1]){
    const a=points[i],b=points[(i+1)%10],peak=V(0,0,s*.093);
    const pale=i%2===0;
    const border=C(pale?0xffc769:0xe2893e).multiplyScalar(pale?.91:.34);
    const center=C(pale?0xffffe3:0xffd98d).multiplyScalar(pale?2.91:1.41);
    pos.push(...a,...b,...peak);colors.push(...border,...border,...center);
    if(s===1)edge.rod(a,b,.0042);
    edge.rod(a,peak,i%2?.0021:.003);
    edge.rod(a.clone().lerp(peak,.18),b.clone().lerp(peak,.18),.0025);
  }
  const geo=new T.BufferGeometry();geo.setAttribute('position',new T.Float32BufferAttribute(pos,3));geo.setAttribute('color',new T.Float32BufferAttribute(colors,3));geo.computeVertexNormals();
  edge.end();mesh(mount,geo,golden);
  mesh(root,new T.CylinderGeometry(.02,.054,.165,18),brass,V(1.78,3.839,-1.02));
  nodes.push({p:p.clone().add(V(-.039,0,.088)),c:C(0xffb65b),size:.43});
  return golden;
}

function smallGifts(root,shade,occluders){
  const r=seed(348);const texture=fiber(13),canvasP=canvas(256),[paper,x]=canvasP;
  x.fillStyle='#f7f6f4';x.fillRect(0,0,256,256);
  for(let y=0;y<8;y++)for(let i=0;i<4;i++){
    x.save();x.translate((i+.5*(y%2))*64+12,y*32+15);x.rotate(r()*.6);
    x.fillStyle='#af8a68';x.strokeStyle='#ab8b64';x.lineWidth=1.7;
    for(let d=0;d<6;d++){x.rotate(TAU/6);x.beginPath();x.moveTo(0,0);x.lineTo(9,0);x.moveTo(7,0);x.lineTo(4,-3);x.moveTo(7,0);x.lineTo(4,3);x.stroke()}
    x.restore();
  }
  paper.wrapS=paper.wrapT=T.RepeatWrapping;paper.anisotropy=4;
  const cloth=std(0xffffff,.61,.12,{map:paper,bumpMap:paper,bumpScale:.00023}),silk=new T.MeshPhysicalMaterial({color:0xffffff,roughness:.3,metalness:.36,sheen:.6,sheenColor:0xffda92,side:T.DoubleSide,map:texture,anisotropy:.64});
  cloth.onBeforeCompile=shader=>{
    shader.vertexShader=shader.vertexShader.replace('#include <uv_vertex>',`
      #include <uv_vertex>
      vec3 ext=vec3(length(instanceMatrix[0].xyz),length(instanceMatrix[1].xyz),length(instanceMatrix[2].xyz));
      vec2 face=abs(normal.y)>.5?ext.xz:(abs(normal.z)>.5?ext.xy:ext.zy);
      vMapUv=(vMapUv-.5)*face*3.4+.5;
      vBumpMapUv=vMapUv;
    `);
  };
  const carton=batch(root,new T.BoxGeometry(),cloth,'Gift wrap'),bands=batch(root,new T.BoxGeometry(),silk,'Satin bands'),stiches=batch(root,new T.SphereGeometry(1,12,9),silk,'Ribbon knots');
  const loops=batch(root,grid(21,4,(a,b)=>{const k=a*TAU;return [V((1-Math.cos(k))*.49+.024,Math.sin(k)*.23+(.5-.5*Math.cos(k))*.34+.139+.034*Math.cos(2*TAU*b),(b-.5)*.47+Math.sin(k)*.055)]}),silk,'Folded satin');
  const shadow=batch(root,new T.PlaneGeometry(),shade,'Soft contact');
  for(const [px,py,pz,w,h,d,rot,c,s] of [
    [2.45,0,-.015,.46,.296,.366,-.34,0x1f4d41,0xffd186],
    [2.46,.296,-.034,.32,.16,.235,.042,0xe4bf8f,0x961229],
    [2.073,0,.049,.28,.148,.29,.16,0xac2036,0xffd080],
    [2.803,0,-.433,.29,.41,.375,.153,0xa32337,0xd8ac65],
    [1.02,0,-.625,.365,.215,.254,-.42,0xeeb779,0x8b1d23],
    [.834,0,-.782,.213,.238,.256,.426,0x28524e,0xb69363],
    [2.22,0,-.497,.372,.23,.37,-.25,0xb93125,0xe4c388]
  ]){
    const v=V(px,py,pz),q=new T.Quaternion().setFromAxisAngle(UP,rot);
    const place=(m,offset,a,b,d,color)=>m.put(offset.applyQuaternion(q).add(v),a,b,d,color,q);
    place(carton,V(0,h*.45,0),w*.978,h*.9,d*.976,c);
    place(carton,V(0,h*.918,0),w,h*.164,d,c);
    const l=Math.min(w,d)*.15;
    place(bands,V(0,h*.5,0),l,h+.002,d+.002,s);place(bands,V(0,h*.5,0),w+.002,h+.003,l,s);
    place(stiches,V(0,h+.018,0),l*.66,l*.44,l*.6,s);
    for(let a=0;a<4;a++)loops.put(V(px,py+h+.009,pz),l*(1.96+r()*.5),l*2.15,l*2,s,[0,a*TAU/4+.406+rot,0]);
    shadow.put(v.add(V(0,py? .004:.0185,0)),w*1.85,d*1.85,1,undefined,[-Math.PI/2,0,rot]);
  }
  const paperBoxes=carton.end();occluders.push(paperBoxes);
  paperBoxes.receiveShadow=true;paperBoxes.castShadow=true;
  [bands,stiches,loops,shadow].forEach(x=>x.end());
}
export function createWinter(){
  const root=new T.Group(),occluders=[],anchors={window:V(3.45,1.35,1.25),ornament:V(1.22,1.23,-.19),branch:V(1.55,.36,.105),snow:V(4.6,1.86,.95)};
  root.name='Evergreen and solstice';
  const u={tree:{value:1},fire:{value:1},room:{value:1},time:{value:0}};
  const shade=new T.MeshBasicMaterial({map:shadowMap(),depthWrite:false,transparent:true,opacity:.87});
  const treeSet=group(root);treeSet.name='Christmas tree';
  const lamps=bulbs(treeSet,u,radial,radius),glass=baubles(treeSet,u,lamps.nodes),star=topper(treeSet,lamps.nodes);
  const fir=createFir(treeSet,u,lamps.nodes,glass.placed,shade),night=createNight(root,u,lamps.nodes,occluders,fir.spruces);
  occluders.push(fir.trunk);smallGifts(treeSet,shade,occluders);
  const frustum=new T.Frustum(),projection=new T.Matrix4();
  const treeBound=new T.Box3(V(.153,-.07,-2.71),V(3.39,4.54,.58));
  function update(frame){
    const {tree=1,room=1,time=0,fire=1,ornament=0}=frame;
    u.tree.value=tree;u.fire.value=fire;u.room.value=room;u.time.value=time;
    star.emissiveIntensity=tree*1.14;
    glass.pivot.rotation.set(.37*ornament,.19*ornament,ornament);
    anchors.ornament.set(0,-.18,0).applyQuaternion(glass.pivot.quaternion).add(glass.pivot.position);
    const camera=frame.camera;
    if(camera){
      camera.updateMatrixWorld();
      frustum.setFromProjectionMatrix(projection.multiplyMatrices(camera.projectionMatrix,camera.matrixWorldInverse));
    }
    treeSet.visible=!camera||frustum.intersectsBox(treeBound);
    const view=camera?frustum:null;
    lamps.update(camera,view,frame.quality??1);
    fir.update(frame,view);night.update(frame,view);
  }
  update({});return {root,occluders,anchors,update};
}
````

## src/winterBase.js

````js
import * as T from 'three';
export const V=(x=0,y=0,z=0)=>new T.Vector3(x,y,z), TAU=Math.PI*2, UP=V(0,1,0), C=c=>new T.Color(c);
export const seed = v=>()=>((v=Math.imul(v,1664525)+1013904223>>>0)/4294967296);
export const std=(color,roughness=.6,metalness=0,extra={})=>new T.MeshStandardMaterial({color,roughness,metalness,...extra});
export function mesh(root,geo,mat,p,rx=0,ry=0,rz=0){
  const m=new T.Mesh(geo,mat); if(p)m.position.copy(p); m.rotation.set(rx,ry,rz); root.add(m); return m;
}
export function group(root,p){const o=new T.Group();if(p)o.position.copy(p);root.add(o);return o}
export function batch(root,geo,mat,name='') {
  const ms=[],cs=[],d=new T.Object3D();
  return {
    put(p,x,y=x,z=x,c,q){
      d.position.copy(p);d.scale.set(x,y,z); d.rotation.set(0,0,0);
      if(q?.isQuaternion)d.quaternion.copy(q);else if(q?.isVector3)d.quaternion.setFromUnitVectors(UP,q);else if(q)d.rotation.set(...q);
      d.updateMatrix();ms.push(d.matrix.clone()); if(c!==undefined)cs.push(c.isColor?c.clone():C(c));return this;
    },
    rod(a,b,rad,c){
      const v=b.clone().sub(a);this.put(a.clone().lerp(b,.5),rad,v.length(),rad,c,v.normalize());return this;
    },
    end(){
      if(!ms.length)return;
      const m=new T.InstancedMesh(geo,mat,ms.length);
      for(let i=0;i<ms.length;i++){m.setMatrixAt(i,ms[i]);if(cs[i])m.setColorAt(i,cs[i])}
      root.add(m); m.name=name; m.receiveShadow=false; m.computeBoundingSphere();return m;
    }
  }
}
export function canvas(w,h=w) {
  const c=document.createElement('canvas'); c.width=w;c.height=h;
  const ctx=c.getContext('2d'),t=new T.CanvasTexture(c); t.colorSpace=T.SRGBColorSpace;t.anisotropy=4;
  return [t,ctx];
}
export function grid(n,m,func){
  const pos=[],uv=[],idx=[],col=[];
  for(let j=0;j<=m;j++)for(let i=0;i<=n;i++){
    const a=i/n,b=j/m,k=i+j*(n+1);
    const [v,c]=func(a,b);pos.push(v.x,v.y,v.z); if(c)col.push(c.r,c.g,c.b); uv.push(a,b);
    if(i<n&&j<m)idx.push(k,k+1,k+n+1,k+n+1,k+1,k+n+2);
  }
  const g=new T.BufferGeometry();g.setAttribute('position',new T.Float32BufferAttribute(pos,3));g.setAttribute('uv',new T.Float32BufferAttribute(uv,2));
  if(col.length)g.setAttribute('color',new T.Float32BufferAttribute(col,3));g.setIndex(idx);g.computeVertexNormals();return g;
}
export function shadowMap(){
  const [t,x]=canvas(128); const g=x.createRadialGradient(64,64,0,64,64,64);g.addColorStop(0,'#000f');g.addColorStop(.48,'#000c');g.addColorStop(1,'#0000');x.fillStyle=g;x.fillRect(0,0,128,128);return t;
}
export function fiber(seedN,hor=false){
  const [t,x]=canvas(256),r=seed(seedN);x.fillStyle='#e3e3e3';x.fillRect(0,0,256,256);
  for(let i=0;i<1900;i++){x.fillStyle=r()<.3?'#ffffff42':'#33221115';let px=r()*256,py=r()*256,s=3+r()*32;x.fillRect(px,py,hor?s:1,hor?1:s)}
  t.wrapS=t.wrapT=T.RepeatWrapping;t.repeat.set(3,3);return t;
}

// Only the visible instances of diffuse or emissive details are sent to the GPU.
// These never cast a shadow, so the colour frustum can be used without losing
// silhouettes outside the frame. Stable ordering prevents random detail popping.
export function cullDetails(mesh,radius){
  const matrices=mesh.instanceMatrix.array.slice(),tints=mesh.instanceColor?.array.slice();
  const n=mesh.count,visibility=new Uint8Array(n).fill(1);
  const cell=new T.Sphere(V(),radius);
  return (frustum,density=1)=>{
    let changed=false;
    for(let i=0;i<n;i++){
      cell.center.fromArray(matrices,i*16+12);
      const inFrame=Number((i*.61803398875)%1<density&&(!frustum||frustum.intersectsSphere(cell)));
      if(inFrame!==visibility[i]){changed=true;visibility[i]=inFrame}
    }
    if(!changed)return;
    const target=mesh.instanceMatrix.array,colors=mesh.instanceColor?.array;
    let j=0;
    for(let i=0;i<n;i++){
      if(!visibility[i])continue;
      for(let k=0;k<16;k++)target[j*16+k]=matrices[i*16+k];
      if(tints)for(let k=0;k<3;k++)colors[j*3+k]=tints[i*3+k];
      j++;
    }
    mesh.count=j;mesh.instanceMatrix.needsUpdate=true;
    if(tints)mesh.instanceColor.needsUpdate=true;
  };
}
````

## src/winterBulb.glsl

````glsl
precision highp float;
uniform float tree,room,fire;
in vec3 shade,point,eye,wn,ray;
out vec4 pixel;

// Orthographic distance to an internal filament, evaluated along the eye ray
// through the glass. Filter with the actual pixel footprint at long range.
float wireDistance(vec3 p,vec3 viewDir,vec3 a,vec3 b){
  vec3 v=p-a,t=b-a;
  vec3 x=v-viewDir*dot(v,viewDir),y=t-viewDir*dot(t,viewDir);
  float u=clamp(dot(x,y)/max(.00001,dot(y,y)),0.,1.);
  return length(x-y*u);
}
void main(){
  vec3 n=normalize(wn),v=normalize(ray),d=normalize(eye);
  float grazing=pow(1.-clamp(dot(n,v),0.,1.),2.);
  float foot=min(1.55,.52*(length(dFdx(point))+length(dFdy(point))));
  vec3 p=point;
  float dist=wireDistance(p,d,vec3(0.,-.38,0.),vec3(0.,.71,0.));
  float d0=wireDistance(p,d,vec3(-.22,-.805,0.),vec3(-.203,.44,0.));
  float d1=wireDistance(p,d,vec3(.22,-.805,0.),vec3(.203,.44,0.));
  float d2=wireDistance(p,d,vec3(-.203,.44,0.),vec3(.0,.683,0.));
  float d3=wireDistance(p,d,vec3(.203,.44,0.),vec3(.0,.683,0.));
  float sd=min(min(d0,d1),min(d2,d3));
  float width=.074+.57*foot;
  float filament=exp(-sd*sd/(width*width))*.083/width;
  float bulb=exp(-dist*dist*1.88);
  float tip=smoothstep(-1.39,-.6,p.y)*(1.-.28*smoothstep(.95,1.78,p.y));
  vec3 R=reflect(-v,n);
  float pane=pow(max(0.,dot(R,normalize(vec3(1.,.35,-.49)))),12.);
  float line=pow(max(0.,dot(R,normalize(vec3(-.4,.81,.6)))),47.);
  float base=(.214+bulb*2.47+grazing*.23)*(.225+.775*tip);
  vec3 hot=mix(shade,vec3(1.,.79,.46),.19)*filament*8.84;
  float outline=mix(1.,1.-smoothstep(.058,.63,grazing),smoothstep(.24,.78,foot));
  vec3 local=(shade*base+hot)*tree*outline;
  vec3 materials=vec3(.038,.047,.053)*(.24+.76*grazing)*(.12+.88*room)
       +vec3(.124,.184,.37)*pane*(.32+room*.61)+vec3(.57,.345,.097)*line*(room+.25*fire);
  pixel=vec4(local+materials,1.);
  #define gl_FragColor pixel
  #include <tonemapping_fragment>
  #include <colorspace_fragment>
}
````

## src/winterFir.js

````js
import {lampField,firAtlas,terminalTips,spruceMaterial} from './winterNeedles.js';
import * as T from 'three';
import {V,TAU,UP,C,seed,batch,canvas,mesh,group,std,grid,shadowMap,fiber} from './winterBase.js';

// Four hand-grown tips with different fans and tapers. Stems are textured only on the
// smaller branches. The low bough gets solid twigs and individual tapered needles too.
export function spruceMap(){
  const [t,x]=canvas(1536),r=seed(539);
  for(let n=0;n<4;n++){
    const w=768;
    x.save();x.translate(n%2*w,Math.floor(n/2)*w);
    x.beginPath();x.rect(0,0,w,w);x.clip();
    x.lineCap='round';
    function stroke(px,py,tx,ty,width,color){x.beginPath();x.moveTo(px,py);x.lineTo(tx,ty);x.lineWidth=width;x.strokeStyle=color;x.stroke()}
    function tip(a,b,c,d,k,flourish){
      const dx=c-a,dy=d-b, l=Math.hypot(dx,dy), X=dx/l,Y=dy/l;
      const m=Math.floor(l*.24);
      stroke(a,b,c,d,6*k,'#71512c');
      for(let i=0;i<m;i++){
        const f=i/m,g=Math.min(1,(1.12-f)*3),l1=k*(.63+r()*.54)*g;
        const t=a+f*dx+Math.sin(4*f)*flourish,y=b+f*dy;
        for(let j=-1;j<=1;j++){
          const l=(j+r()*.6-.3)*l1*(30+r()*29),h=(33+31*r())*l1;
          const tx=t+X*h+Y*l,ty=y+Y*h-X*l;
          const v=(.63+.37*r())*(.83+f*.17)*(j===0?.71:1);
          stroke(t,y,tx,ty,4.6*k,'rgb('+Math.floor(84*v)+','+Math.floor(139*v)+','+Math.floor(87*v)+')');
          if(r()<.39)stroke(.72*tx+.28*t,.72*ty+.28*y,tx,ty,k*1.95,'#97b07a');
        }
      }
    }
    const m=6+n%3;
    for(let i=0;i<m;i++)for(let side of [-1,1]){
      const depth=i/m;
      const y=700-461*depth+r()*64;
      const length=1-depth*.48;
      const xx=384+side*length*(175+r()*142),yy=y-length*(175+r()*149);
      tip(384,y,xx,yy,1-depth*.25,r()*7);
    }
    tip(384,756,384+(r()-.5)*90,53,1,r()*9);
    x.restore();
  }
  t.anisotropy=3;return t;
}
export function foliageBuffer(){
  const pos=[],uv=[],idx=[],col=[],glow=[],norm=[];
  function sprig(start,tip,width,side,shading,gold,variant,bend=0){
    const k=pos.length/3,dx=(variant%2)*.5,dy=Math.floor(variant/2)*.5;
    const a=tip.clone().sub(start).normalize();
    const normal=side.clone().cross(a).normalize();if(normal.y<0)normal.negate();
    normal.y+=.76;normal.normalize();
    for(let i=0;i<=2;i++){
      const t=i*.5;
      const p=start.clone().lerp(tip,t);p.y+=bend*(i===1?1:0);
      for(const d of [-1,1]){
        const v=p.clone().addScaledVector(side,width*d*.5);
        pos.push(v.x,v.y,v.z);uv.push(dx+(d<0?.002:.498),dy+.002+.496*t);
        const n=normal.clone().addScaledVector(side,d*.55).normalize();norm.push(...n);
        const s=.6+.52*t;col.push(shading.r*s,shading.g*s,shading.b*s);
        if(gold)glow.push(gold.x,gold.y,gold.z);
      }
    }
    idx.push(k,k+1,k+3,k,k+3,k+2,k+2,k+3,k+5,k+2,k+5,k+4);
  }
  function geometry(){
    const g=new T.BufferGeometry();
    for(const [name,d,sz] of [['position',pos,3],['uv',uv,2],['color',col,3],['normal',norm,3],['bleed',glow,3]])if(d.length)g.setAttribute(name,new T.Float32BufferAttribute(d,sz));
    g.setIndex(idx);g.computeBoundingSphere();return g;
  }
  return {sprig,geometry};
}
export function createFir(root,u,nodes,baubles,shade){
  const rng=seed(18973);
  const spruces=spruceMap(),cedar=std(0x492f1d,.87,0,{map:fiber(814)});
  const field=lampField(nodes);
  const needles=spruceMaterial(field,u,firAtlas());
  const solid=spruceMaterial(field,u);
  const tips=terminalTips(root,solid);
  const trunk=mesh(root,new T.CylinderGeometry(.019,.126,3.89,19),cedar,V(1.78,1.946,-1.02));
  trunk.name='Douglas fir';
  const sur=mesh(root,new T.PlaneGeometry(3.08,3.14),shade,V(1.78,.0114,-1.02),-Math.PI/2);
  sur.renderOrder=-1;
  const skirt=grid(96,28,(a,b)=>{
    const t=a*TAU,r=.12+.825*b+.019*Math.sin(t*5)*b;
    const c=C(b>.91&&b<.939||b>.977?0xd1a868:b>.94?0x691625:0x193b2f);
    const wave=.5+.5*Math.sin(21*t+Math.cos(t*5.));
    return [V(Math.cos(t)*r,.0129+(1-b)**4*.17+wave*(.016-.013*b),Math.sin(t)*r),c.multiplyScalar(.61+.39*wave)]
  });
  mesh(root,skirt,std(0xffffff,.86,0,{vertexColors:true,side:T.DoubleSide,map:fiber(76)}),V(1.78,0,-1.02));
  const wood=batch(root,new T.CylinderGeometry(.37,1,1,6,1,true),cedar,'Boughs');
  const clumps=foliageBuffer();
  const center=V(1.78,0,-1.02);
  const pivot=V(1.55,.596,-.449),sway=group(root,pivot),swayGeo=foliageBuffer(),limbs=batch(sway,new T.CylinderGeometry(.5,1,1,8,1,true),cedar,'Liftable lower branch');
  const p=[],n=[],col=[];
  function sprig(a,b,extent,tilt,unit,hero=false){
    const d=b.clone().sub(a),s=d.clone().cross(UP).normalize().applyAxisAngle(d.clone().normalize(),tilt);
    const c=C(rng()<.64?0xb5d5b9:0xe3daac).multiplyScalar((.49+.59*rng())*unit);
    if(!hero)tips.add(a,b,s,extent,c);
    const origin=hero?pivot:V();
    const result=hero?swayGeo:clumps;
    const r=a.clone().sub(origin),end=b.clone().sub(origin);
    result.sprig(r,hero?end:end.clone().lerp(r,.037),extent*(hero?1:.94),s,c,null,Math.floor(rng()*4),d.length()*.071);
    if(!hero)return;
    // Slender individual needles along a group of five real twigs.
    const axis=d.clone().normalize();
    for(let j=-2;j<=2;j++){
      const h=Math.abs(j),base=r.clone().addScaledVector(d,h*.24);
      const tip=end.clone().addScaledVector(s,Math.sign(j)*extent*(h===1?.34:.267)).addScaledVector(d,-(h===0?.07:h===1?.36:.185));
      const v=tip.clone().sub(base);
      limbs.rod(base,tip,.0018);
      for(let z=0;z<42;z++){
        const t=rng(),q=base.clone().addScaledVector(v,t);
        const angle=rng()*TAU;
        const lifted=s.clone().applyAxisAngle(axis,angle);
        const e=q.clone().addScaledVector(axis,.013+rng()*.014).addScaledVector(lifted,.01+rng()*.024);
        e.y-=.004*(1-t);
        // Grow a curved lanceolate blade with a sunlit central ridge. Reusing the
        // three growth samples keeps the branch silhouette stable between takes.
        const w=lifted.clone().cross(axis).normalize().multiplyScalar(.00072+rng()*.00041);
        const neck=q.clone().lerp(e,.45).addScaledVector(lifted,.0011);
        const left=neck.clone().sub(w),right=neck.clone().add(w);
        const ridge=neck.clone().addScaledVector(axis,.00052);
        const tip=C(0x538054).multiplyScalar(.62+rng()*.96);
        const rootTint=tip.clone().multiplyScalar(.29+rng()*.16),glint=tip.clone().multiplyScalar(1.25);
        function half(a,b,c,A,B,D) {
          const m=b.clone().sub(a).cross(c.clone().sub(a)).normalize();
          p.push(...a,...b,...c);
          n.push(...m,...m,...m);col.push(...A,...B,...D);
        }
        half(q,left,ridge,rootTint,tip,glint);
        half(q,ridge,right,rootTint,glint,tip);
        half(left,e,ridge,tip,tip,glint);
        half(right,ridge,e,tip,glint,tip);
      }
    }
  }
  function point(y,a,r){
    return V(center.x+Math.sin(a)*r,y,center.z+Math.cos(a)*r)
  }
  // Each tier has its own phase, uneven shoulders and rising shoot tips.
  for(let i=0;i<19;i++){
    const y=.527+i*.176,R=1.147-Math.max(0,y-.49)*.294;
    const count=Math.ceil(4+R*11.85);
    const phase=i*2.4+.26*rng();
    for(let j=0;j<count;j++){
      const a=phase+TAU*(j+.41*rng())/count,h=y+.123*rng(),reach=R*(.815+.232*rng());
      const tip=point(h,a,reach);
      if(i<2&&tip.z>-.34&&tip.x>1.153&&tip.x<1.963)continue;
      const outward=V(Math.sin(a),0,Math.cos(a)),tangent=V(Math.cos(a),0,-Math.sin(a));
      const off=.096*(rng()-.5),pitch=.38*(rng()-.5);
      function loc(t){return point(h+reach*(.143-.243*t**1.43)+pitch*reach*t+.19*(1-reach)*t,a,reach*t).addScaledVector(tangent,off*t*t)}
      const a0=loc(.04),a1=loc(.53),a2=loc(.921);
      wood.rod(a0,a1,.007+.018*R);wood.rod(a1,a2,.005+.007*R);
      const count2=Math.ceil(2+reach*6.8);
      for(let k=0;k<count2;k++){
        const t=.065+.713*(k+.39*rng())/count2,b=loc(t);
        for(let s=-1;s<=1;s++){
          const l=(.143+.365*reach)*(.782+rng()*.39)*(1-t*.59);
          const end=b.clone().addScaledVector(outward,l*(s===0?1:.41+rng()*.45)).addScaledVector(tangent,l*s*(.5+rng()*.43));
          end.y+=l*(s===0?.09+.35*rng():-.36+.45*rng());
          if(end.y<.572&&end.z>-.308&&end.x>1.225&&end.x<1.917)continue;
          const obj=baubles.find(row=>row.p.distanceToSquared(end)<row.s**2*1.81);
          if(obj)end.y+=obj.s*1.38;
          sprig(b,end,l*(.86+.33*rng()),(rng()-.5)*1.18+(s===0?1.02:0),.44+.75*t);
        }
      }
      sprig(loc(.756),loc(1.072),.104+reach*.136,.45*(rng()-.5),1);
    }
  }
  // Every string is tied around a real supporting twig, including the moving bauble.
  for(const {p,thread} of baubles){
    const top=p.clone().add(V(0,thread,0)),out=V(top.x-center.x,0,top.z-center.z).normalize();
    const base=top.clone().addScaledVector(out,-.255);base.y+=.036;
    const end=top.clone().addScaledVector(out,.039);
    end.y+=.006;
    wood.rod(base,top,.0051);wood.rod(top,end,.0026);
    const side=out.clone().cross(UP);
    for(let i=-1;i<=1;i++){
      const tip=end.clone().addScaledVector(side,.068*i);
      tip.y+=(i===0?-.016:.003)+rng()*.035;
      sprig(base.clone().lerp(top,i===0?.23:.47),tip,.118,i===0?1.28:.65*i,1.);
    }
  }
  wood.rod(V(1.78,.705,-1.02),pivot,.026);
  const tip=V(1.575,.341,.122),mid=V(1.54,.526,-.174);
  limbs.rod(V(),mid.clone().sub(pivot),.015);
  limbs.rod(mid.clone().sub(pivot),tip.clone().sub(pivot),.009);
  for(let j=0;j<12;j++){
    const t=(j+.1)*.078;
    const start=t<.5?pivot.clone().lerp(mid,t*2):mid.clone().lerp(tip,(t-.5)*2);
    for(let s=-1;s<=1;s++){
      const a=t<.35?.354:.226,b=(.93+rng()*.17);
      const end=start.clone().add(V(a*s*b,.002-.142*t-.063*rng(),s===0?.18:.128));
      if(end.z<-.108&&end.y<.414)end.y=.414;
      sprig(start,end,.174+.102*rng(),(rng()-.5)*1.3,s===0?.94:.83,true);
    }
  }
  // The viewer approaches from the west. A fork covers that oblique sightline
  // while leaving a narrow strip of the hem visible beneath it.
  const fork=V(1.343,.413,-.135);
  limbs.rod(mid.clone().sub(pivot),fork.clone().sub(pivot),.009);
  for(let j=0;j<15;j++){
    const f=j/14,a=-1.59+f*1.76;
    const start=fork.clone().lerp(mid,.63*f);
    const tip=V(1.57+Math.sin(a)*.273,.152+rng()*.067,-.22+Math.cos(a)*.261);
    sprig(start,tip,.197+rng()*.05,.45-rng()*.83,.95,true);
  }
  const fine=new T.BufferGeometry();for(const [k,d] of [['position',p],['color',col],['normal',n]])fine.setAttribute(k,new T.Float32BufferAttribute(d,3));
  const closeNeedles=mesh(sway,fine,solid);closeNeedles.name='Single fir needles';
  const leaves=mesh(root,clumps.geometry(),needles),low=mesh(sway,swayGeo.geometry(),needles);
  leaves.name='Foliage';low.name='Liftable sprigs';
  // The depth pass uses the same cutout and multisample coverage as the lit pass.
  // Resolve the front branch before evaluating the light field in all overlapping layers.
  const prime=new T.MeshBasicMaterial({map:needles.map,side:T.DoubleSide,colorWrite:false,alphaTest:needles.alphaTest});
  for(const o of [leaves,low]){
    const shell=mesh(o.parent,o.geometry,prime);shell.name='Needle depth';shell.renderOrder=2;
    o.renderOrder=3;
  }
  needles.depthWrite=false;
  limbs.end();wood.end();const adjustTips=tips.finish();
  return {trunk,spruces,update({branch=0,quality=1,camera,beats,time=0},frustum){
    adjustTips(quality,frustum);
    const slide=beats?.[3]||0,S=T.MathUtils.smoothstep;
    const push=S(slide,.631,.746)*(1-S(slide,.914,1));
    // The lid nudges this branch up on the first unwrapping. It settles after
    // the box has slid beyond the outermost twigs.
    const lid=S(time,65.11,66.08)*(1-S(time,95.05,96.31));
    sway.rotation.set(-.678*branch-.98*push-1.36*lid,-.446*branch+.197*push+.17*lid,.188*branch-.154*push,'YXZ');
    leaves.castShadow=quality>=2;low.castShadow=quality>=1;
    if(needles.alphaToCoverage!==(quality>=2)){
      prime.alphaToCoverage=needles.alphaToCoverage=quality>=2;
      prime.needsUpdate=needles.needsUpdate=true;
    }
    closeNeedles.visible=(quality>0||branch>0)&&(!camera||camera.position.distanceToSquared(tip)<5);
  }};
}
````

## src/winterForest.js

````js
import * as T from 'three';
import {V,TAU,UP,C,seed,batch,mesh,group,grid} from './winterBase.js';
import {foliageBuffer} from './winterFir.js';
function drift(){
  // Irregular snow settles on the top of each stem and feathers out toward the tip.
  return grid(17,9,(u,v)=>{
    const a=TAU*u,lat=Math.PI*(v-.5),ring=Math.cos(lat);
    const noise=.074*Math.sin(a*4+lat*2)+.054*Math.cos(7*a-lat*9)+.089*Math.sin(3*a+5*lat);
    const y=Math.sin(lat)*(1.+noise),z=Math.sin(a)*ring*(1.+noise);
    const p=V(Math.cos(a)*ring*(1.+noise)*(.94-.29*z),y-.32*z*z+.089*Math.cos(a*6.)*ring,z);
    const f=.13+.59*Math.max(0,.5+.5*y)**1.75+.22*(.5+.5*Math.cos(a)*ring)+.38*noise;
    return [p,C(0xffffff).multiplyScalar(f)];
  });
}
function flakes(root,u,side){
  const g=new T.InstancedBufferGeometry();
  g.setAttribute('position',new T.Float32BufferAttribute([-1,-1,0,1,-1,0,1,1,0,-1,1,0],3));g.setIndex([0,1,2,0,2,3]);
  const rng=seed(side?1849:964),v=[];
  for(let j=0;j<2650;j++)v.push(rng(),rng(),rng(),rng());
  g.setAttribute('scatter',new T.InstancedBufferAttribute(new Float32Array(v),4));g.instanceCount=v.length/4;
  const mat=new T.ShaderMaterial({uniforms:{time:u.time},defines:{SIDE:side?1:0},vertexShader:`
    attribute vec4 scatter; uniform float time;
    varying vec2 delta; varying float brightness;
    void main(){
      float t=time,d=pow(scatter.x,1.65)*6.7;
      vec3 loc=vec3(.265+d,7.*fract(scatter.y-time*(.058+scatter.w*.084))-.143,scatter.z*13.5-7.);
      loc.x+=.171*cos(2.73*scatter.y+loc.z*.46+t*.83);
      loc.z+=.33*cos(3.12*scatter.y+loc.y*.5+t*.64)+.2*sin(t*1.47+loc.x*.77);
      #if SIDE == 1
        vec3 world=loc+vec3(3.45,0.,0.);
      #else
        vec3 world=vec3(1.48+scatter.z*5.8+.23*sin(t*.63+scatter.y*19.),loc.y,-4.21-loc.x);
      #endif
      vec4 view=viewMatrix*vec4(world,1.);
      delta=position.xy;
      brightness=(.17+.53*scatter.w)*(.85+.15*sin(time*3.74+scatter.z*57.))*(1.-.068*d);
      float s=.0034+.0095*pow(scatter.w,2.)+.0033*scatter.x;
      view.xy+=vec2(position.x*.92+position.y*.22*sin(t*.67+loc.y),position.y*1.33)*s;
      gl_Position=projectionMatrix*view;
    }`,fragmentShader:`
    varying vec2 delta;varying float brightness;
    void main(){
      float radial=1.-smoothstep(.07,.98,length(delta));
      gl_FragColor=vec4(vec3(.43,.653,1.)*(.48+brightness*.74),radial*brightness);
      #include <tonemapping_fragment>
      #include <colorspace_fragment>
    }`,transparent:true,depthWrite:false});
  const m=mesh(root,g,mat);m.frustumCulled=false;m.renderOrder=-1;m.name='Snowfall';return g;
}
export function createForest(root,u,sprites){
  const grove=group(root),r=seed(538509);grove.name='Solstice wood';
  const sky=new T.ShaderMaterial({vertexShader:`
    varying vec3 col;
    void main(){
      vec3 dir=normalize(position);
      float horizon=pow(1.-abs(dir.y),4.);
      col=mix(vec3(.006,.024,.078),vec3(.041,.129,.323),horizon);
      col+=vec3(.071,.115,.22)*pow(max(0.,dot(dir,normalize(vec3(1.,.54,-.24)))),12.);
      gl_Position=projectionMatrix*modelViewMatrix*vec4(position,1.);
    }`,fragmentShader:`
    varying vec3 col;
    void main(){gl_FragColor=vec4(col,1.);
      #include <tonemapping_fragment>
      #include <colorspace_fragment>
    }`,side:T.BackSide});
  mesh(grove,new T.SphereGeometry(22,36,18),sky);
  const unlit=new T.MeshBasicMaterial({color:0xffffff,vertexColors:true,side:T.DoubleSide});
  function field(side){
    const g=grid(41,23,(u,v)=>{
      const a=side?(u-.5)*39:1.192+u*2.33,b=v*17;
      const f=Math.sin(a*.51+Math.cos(1.4*b))*Math.cos(a*.57+b*.814)+Math.cos(.4*b);
      const y=-.146+.12*f+.037*r()+.035*b;
      const c=C(0x244376).multiplyScalar((1.34+f*.194)*(.78+r()*.32));
      return [side?V(3.495+b,y,a):V(a,y,-4.235-b),c]
    });
    mesh(grove,g,unlit).name='Snow bank';
  }
  field(true);field(false);
  const clump=drift();
  const snowy=batch(grove,clump,unlit,'Frosted branches');
  const trunks=batch(grove,new T.CylinderGeometry(.28,1,1,7),new T.MeshBasicMaterial({color:0xffffff}),'Trunks');
  const bare=batch(grove,new T.CylinderGeometry(.28,1,1,4),new T.MeshBasicMaterial({color:0xffffff}),'Branches');
  const sprays=foliageBuffer();
  function snowTree(x,z,h,radius,close){
    const P=V(x,-.2,z),distance=Math.hypot(x,z);
    const far=T.MathUtils.smoothstep(distance,5.6,16.2),ink=C(0x0d2446).lerp(C(0x375987),far);
    trunks.put(V(x,h*.443,z),h*.014,h*.957,h*.014,ink.clone().multiplyScalar(.79));
    const count=close?11:7,phase=r()*TAU;
    for(let j=0;j<count;j++){
      const y=h*(.1+j/count*.943);
      const radiusY=radius*(1-y/h)**.629,arms=close?8:6;
      for(let k=0;k<arms;k++){
        const a=phase+TAU*(k+r()*.58)/arms;
        const len=radiusY*(.71+.35*r());
        const start=V(x,y+.07*r(),z),fwd=V(Math.sin(a),0,Math.cos(a)),tangent=V(Math.cos(a),0,-Math.sin(a));
        const end=start.clone().addScaledVector(fwd,len);end.y-=.32*len+.177*r();
        const side=tangent.clone().applyAxisAngle(fwd,(r()-.5)*.68);
        const cover=C(0x678ec1).lerp(C(0x274a7b),far).multiplyScalar(.7+.33*r()+.12*j/count);
        if(close)bare.rod(start,end,.013*len,ink);
        sprays.sprig(start,end,len*.98+.164,side,ink.clone().multiplyScalar(4.3),null,Math.floor(r()*4),.091);
        if(close){
          for(let i=0;i<4;i++){
            const stem=start.clone().lerp(end,.19+i*.152);
            const tip=stem.clone().addScaledVector(fwd,.31*len).addScaledVector(side,(i%2?1:-1)*len*.344);
            tip.y-=len*(.034+.11*r());
            sprays.sprig(stem,tip,len*.4+.081,side.clone().applyAxisAngle(fwd,(r()-.5)*.77),ink.clone().multiplyScalar(5.67),null,Math.floor(4*r()),.041);
          }
        }
        if(close&&x<6.12&&z> -3.1&&r()<.31){
          const c=1;
          for(let i=0;i<c;i++){
            const t=.32+(i+.47)/c*.39;
            const p=start.clone().lerp(end,t);p.y+=len*.046;
            const q=new T.Quaternion().setFromEuler(new T.Euler(.41,a,0,'YXZ'));
            snowy.put(p,.108*len+.032,.022+.047*len,.341*len,cover,q);
          }
        }
      }
    }
    for(let i=0;i<10;i++){
      const a=i*2.399,b=h*(.915+.075*i/10);
      sprays.sprig(V(x,b,z),V(x+.11*Math.sin(a),b+.23,z+.11*Math.cos(a)),.238,V(Math.cos(a),0,-Math.sin(a)),ink.clone().multiplyScalar(5.6),null,i%4);
    }
  }
  for(const [x,z,h,w] of [[5.68,1.052,5.37,1.96],[6.56,-3.43,4.92,2.063],[5.53,4.06,3.65,1.27],[3.916,-6.41,5.9,1.817],[2.53,-7.62,3.73,1.07]])snowTree(x,z,h,w,true);
  for(let i=0;i<49;i++){
    const t=(i+r())/49*TAU*.312+.226;
    const dist=8.24+r()*9.9;
    const h=2.8+r()*6.6;
    const dx=Math.sin(t)*dist;
    snowTree(dx,-Math.cos(t)*dist,h,Math.min(h*(.177+r()*.113),(dx-1.2)*.71),false);
  }
  snowy.end();trunks.end();bare.end();
  const foliage=new T.ShaderMaterial({uniforms:{pine:{value:sprites}},vertexShader:`
    varying vec3 tint,world; varying vec2 tuft;
    attribute vec3 color;
    void main(){
      tint=color;world=position;tuft=uv;
      gl_Position=projectionMatrix*viewMatrix*vec4(world,1.);
    }`,fragmentShader:`
    varying vec3 tint,world;varying vec2 tuft;
    uniform sampler2D pine;
    float snow(vec2 v){
      vec3 p=fract(vec3(v.xyx)*vec3(.103,.1137,.0973));p+=dot(p,p.yzx+31.32);
      return fract((p.x+p.y)*p.z);
    }
    float wind(vec2 p){
      vec2 q=floor(p),f=fract(p);f=f*f*(3.-2.*f);
      return mix(mix(snow(q),snow(q+vec2(1.,0.)),f.x),mix(snow(q+vec2(0.,1.)),snow(q+1.),f.x),f.y);
    }
    void main(){
      vec4 fir=texture2D(pine,tuft);if(fir.a<.36)discard;
      vec2 uv=fract(tuft*2.);
      vec2 pos=world.zx*.87+vec2(world.y*.14,-world.y*.514);
      float ice=.58*wind(pos*6.)+.29*wind(pos*29.)+.13*wind(pos*77.);
      float lump=ice-.32*abs(uv.x-.5)-.17*abs(uv.y-.59);
      float w=smoothstep(.32,.58,lump)*smoothstep(.06,.23,uv.y);
      float glow=.16+.53*ice+.33*fir.g+.22*uv.y;
      vec3 dust=vec3(.092,.211,.439)*glow;
      vec3 tree=tint*(vec3(.067)+fir.g*.89)*vec3(.64,.88,1.);
      float air=smoothstep(4.5,18.7,length(world.xz));
      vec3 col=mix(mix(tree,dust,w*.86),vec3(.034,.084,.163),air*.86);
      gl_FragColor=vec4(col,1.);
      #include <tonemapping_fragment>
      #include <colorspace_fragment>
    }`,side:T.DoubleSide});
  mesh(grove,sprays.geometry(),foliage).name='Winter firs';
  const snow=[flakes(grove,u,true),flakes(grove,u,false)];
  const slip=group(grove,V(4.6,1.86,.95)),snowBall=batch(slip,clump,unlit,'Sliding snow');
  for(let i=0;i<8;i++){
    const a=r()*.068+.048;
    snowBall.put(V(r()*.248-.147,r()*.039,r()*.158-.096),a*1.37,a*.61,a*.76,C(0x7198cf).multiplyScalar(.8+.28*r()));
  }
  const stem=V(5.68,2.13,1.052),point=V(4.41,1.768,.94);
  const support=batch(grove,new T.CylinderGeometry(.23,1.,1.,7),new T.MeshBasicMaterial({color:0x122741}),'Bough with loose snow');
  support.rod(stem,point,.036);support.end();
  const tips=foliageBuffer();
  for(let j=0;j<14;j++){
    const p=stem.clone().lerp(point,.23+.053*j);
    tips.sprig(p,p.clone().add(V(-.244,-.104*r(),j%2?.204:-.197)),.238,V(0,.1,1),C(0x17427b),null,j%4,.033);
  }
  mesh(grove,tips.geometry(),foliage);
  snowBall.end();
  const powder=batch(grove,new T.IcosahedronGeometry(1,0),new T.MeshBasicMaterial({color:0x8daee9,transparent:true,opacity:.81}),'Loose snow');
  const parts=[];
  for(let j=0;j<31;j++){
    const s=.009+r()*.051;
    parts.push({s,dx:r()*.81-.44,dy:r()*.8-.29,dz:r()-.5});powder.put(V(4.6,1.86,.95),s);
  }
  const dust=powder.end(),obj=new T.Object3D();dust.frustumCulled=false;
  return {grove,update({quality=1,snowSlip=-1}){
    for(const g of snow)g.instanceCount=[1250,1820,2400,2650][quality]||1820;
    const spent=snowSlip<0&&u.time.value>=105&&u.time.value<245;
    const t=spent?4:Math.max(0,snowSlip),fall= Math.max(0,t-.22);
    slip.visible=fall<.738;slip.position.set(4.6-.38*Math.min(.52,t),1.86-.055*t-4.89*fall**2,.95+.142*fall);slip.rotation.set(.14*t,.67*t,t*2.7);
    dust.visible=t>.159&&t<1.79;
    if(dust.visible){
      dust.material.opacity=.74*Math.min(1,1.98-t);
      parts.forEach(({s,dx,dy,dz},i)=>{
        obj.position.set(4.5+dx*fall,1.92+dy*fall-(1+69*s)*fall**2,.95+dz*fall);
        obj.scale.setScalar(s);obj.updateMatrix();dust.setMatrixAt(i,obj.matrix);
      });dust.instanceMatrix.needsUpdate=true;
    }
  }};
}
````

## src/winterGlass.glsl

````glsl
varying vec3 world,n;
varying vec2 tex;
uniform vec2 panes;
uniform float lit,fire,room;
float hash(vec2 v){
    vec3 q=fract(v.xyx*vec3(.1031,.103,.0973));
    q+=dot(q,q.yzx+33.33);
    return fract((q.x+q.y)*q.z);
}
float cold(vec2 uv){
    vec2 p=floor(uv),f=fract(uv);f=f*f*(3.-2.*f);
    return mix(mix(hash(p),hash(p+vec2(1,0)),f.x),mix(hash(p+vec2(0,1)),hash(p+1.),f.x),f.y);
}
void main(){
    vec3 eye=normalize(cameraPosition-world),dir=reflect(-eye,n);
    float F=.045+.68*pow(1.-max(0.,dot(n,eye)),4.);
    vec2 q=tex*panes;
    vec2 d=.5-abs(fract(q)-.5);
    float edge=min(d.x,d.y);
    float grain=cold(q*236.);
    float fog=cold(q*9.)*.54+cold(q*47.)*.28+grain*.18;
    float frost=pow(1.-smoothstep(.006,.27*fog,edge),1.7)*fog;
    vec2 loc=q*vec2(110.,88.);
    float drop=1.-smoothstep(.025,.28,length(fract(loc)-.5));
    drop*=smoothstep(.92,.98,hash(floor(loc)))*(1.-smoothstep(.01,.21,edge));
    vec3 tree=vec3(1.78,1.83,-1.02)-world;
    float axis=clamp(dot(tree.xz,dir.xz)/dot(dir.xz,dir.xz),0.,4.);
    vec3 h=axis*dir-tree;h.y+=1.83;
    float needles=(1.-smoothstep(.22,1.16,length(h.xz)+h.y*.264-fog*.18))*smoothstep(.19,.65,h.y)*step(.01,axis);
    vec3 diffuse=vec3(.024,.048,.103)+vec3(.077,.068,.045)*room;
    diffuse=mix(diffuse,vec3(.031,.062,.043)*lit,needles);
    vec3 moisture=vec3(.182,.259,.432)*(frost*.85+drop);
    float alpha=min(.91,F+.035+frost*.69+drop*.32);
    gl_FragColor=vec4(diffuse+moisture,alpha);
    #include <tonemapping_fragment>
    #include <colorspace_fragment>
}
````

## src/winterLights.js

````js
import * as T from 'three';
import {V,TAU,UP,C,seed,batch,std,cullDetails} from './winterBase.js';
import bulbGLSL from './winterBulb.glsl';

// Small blown-glass lamps. All profile dimensions are in units of the glass radius.
// The socket and lamp share a centre line so they move as a single assembly.
function turn(profile,n){
  return new T.LatheGeometry(profile.map(([x,y])=>new T.Vector2(x,y)),n);
}
function glass(tree,room,fire){
  return new T.ShaderMaterial({
    glslVersion:T.GLSL3,
    uniforms:{tree,room,fire},
    vertexShader:`
      out vec3 shade,point,eye,wn,ray;
      void main(){
        mat4 transform=modelMatrix*instanceMatrix;
        mat3 axes=mat3(transform);
        vec4 pos=transform*vec4(position,1.);
        shade=instanceColor;
        point=position;
        wn=normalize(axes*normal);
        ray=cameraPosition-pos.xyz;
        eye=ray*axes;
        gl_Position=projectionMatrix*viewMatrix*pos;
      }
    `,
    fragmentShader:bulbGLSL
  });
}

// Soft rubber cable links successive brass collars with a real sag between
// neighbouring attachment points. The two cores meet at the strain relief.
function cable(wire,route){
  const up=V(0,1,0);
  for(let k=0;k<route.length;k++){
    const a=route[k],b=route[(k+1)%route.length],delta=b.clone().sub(a);
    const side=delta.clone().cross(up).normalize();
    const forward=delta.clone().normalize();
    const length=delta.length(),height=Math.min(.035,.167*length);
    const steps=length>.14?5:3;
    const near=delta.z>.0?a.z:b.z;
    const two=near>-.85||a.x<1.52;
    for(let sign=two?-1:1;sign<=1;sign+=2){
      let previous=a;
      for(let i=1;i<=steps;i++){
        const t=i/steps,sw=4*t*(1-t);
        const p=a.clone().lerp(b,t);
        p.y-=sw*height;
        if(two){
          const offset=side.clone().applyAxisAngle(forward,TAU*t+k*.33);
          p.addScaledVector(offset,.00131*sign*Math.sqrt(sw));
        }
        wire.rod(previous,p,two?.00115:.0014);previous=p;
      }
    }
  }
}
export function bulbs(root,u,radial,radius){
  const wire=batch(root,new T.CylinderGeometry(1,1,1,4,1,true),std(0x192a20,.54,.13),'Twisted green wire');
  const socketProfile=turn([[.09,-4.12],[.39,-4.12],[.551,-3.45],[.696,-3.36],[.725,-2.99],[.824,-2.84],[.88,-1.68],[.87,-1.32],[.64,-1.3]],9);
  const capProfile=turn([[.887,-1.84],[.97,-1.8],[.98,-1.53],[.91,-1.41],[.92,-1.2],[.71,-1.11]],10);
  const socket=batch(root,socketProfile,std(0x203425,.53,.26),'Lamp sockets');
  const brass=batch(root,capProfile,std(0xe5ae5a,.31,.68),'Crimped collars');
  const bulbProfile=turn([[.64,-1.33],[.827,-1.13],[.931,-.71],[.978,-.13],[.947,.55],[.82,1.04],[.635,1.391],[.43,1.62],[.219,1.743],[0,1.79]],14);
  const bead=batch(root,bulbProfile,glass(u.tree,u.room,u.fire),'Hand blown lights');
  // Preserve the positions of the old string so the glass ornament, lid sweep
  // and branch interaction keep precisely the same clearance.
  const nodes=[],r=seed(23789),construction=seed(78413);
  for(let i=0;i<12;i++){
    const h=.51+i*.29, phase=r()*TAU, n=Math.ceil(9+33*radius(h)), f=4+Math.floor(r()*3);
    const route=[];
    for(let j=0;j<=n;j++){
      const a=j*TAU/n+phase+(j===n?0:r()*.072);
      const y=h+.085*Math.sin(f*a+phase)+.037*Math.cos(a*3)+.055*r();
      if(j===n)continue;
      const p=radial(y,a,radius(y)*(.86+.11*r()+.046*Math.sin(a*6+phase)));
      if(i<3&&p.z>-.41&&p.x>1.03&&p.x<2.34)
        p.y=Math.max(p.y,.744+.147*i+.047*Math.cos(a*7+phase));
      const original=V(Math.sin(a)+r()-.5,r()*1.4-.4,Math.cos(a)+r()-.5).normalize();
      const b=p.clone().addScaledVector(original,.026).addScaledVector(original,.012);
      const tone=r(),c=C(tone<.28?0xff8323:tone<.652?0xffa444:tone<.91?0xffc365:0xffdf95).multiplyScalar(.62+r()*.72);
      const side=V(Math.cos(a),0,-Math.sin(a));
      const dir=original.clone().multiplyScalar(.52+construction()*.32)
        .addScaledVector(side,(construction()-.5)*1.98)
        .addScaledVector(UP,construction()*1.31-.43).normalize();
      const s=.0092*(.897+.211*construction());
      const base=b.clone().addScaledVector(dir,-4.03*s);
      route.push(base);
      socket.put(b,s,s,s,undefined,dir);
      brass.put(b,s,s,s,undefined,dir);
      bead.put(b,s,s,s,c,dir);
      nodes.push({p:b,c,dir});
    }
    cable(wire,route);
  }
  const cordMesh=wire.end(),socketMesh=socket.end(),capMesh=brass.end(),bulbMesh=bead.end();
  const clip=[cullDetails(cordMesh,.106),cullDetails(socketMesh,.057),cullDetails(capMesh,.034),cullDetails(bulbMesh,.032)];
  const simpleSocket=turn([[.33,-4.1],[.69,-3.26],[.859,-1.59]],7);
  const simpleCap=turn([[.93,-1.84],[.96,-1.47],[.731,-1.11]],7);
  const simpleLamp=turn([[.66,-1.33],[.92,-.74],[.978,.12],[.805,1.05],[.47,1.63],[0,1.79]],10);
  const hub=V(1.78,1.5,-1.02);
  return {nodes,update(camera,frustum,quality){
    const close=!camera||quality>1||camera.position.distanceToSquared(hub)<4.24;
    socketMesh.geometry=close?socketProfile:simpleSocket;
    capMesh.geometry=close?capProfile:simpleCap;
    bulbMesh.geometry=close?bulbProfile:simpleLamp;
    for(const trim of clip)trim(frustum);
  }};
}
````

## src/winterNeedles.js

````js
import * as T from 'three';
import {C,seed,canvas,V,batch,cullDetails} from './winterBase.js';

// RGB irradiance from hundreds of fixed incandescent sources is stored as two
// trilinearly-filtered channels, energy and colour temperature. Baking world-space
// energy rather than vertex colours also handles the articulated bottom branch.
export function lampField(nodes){
  const w=112,h=164,step=.026,origin=V(1.78-w*step*.5,-.006,-1.02-w*step*.5);
  const energy=new Float32Array(w*w*h*2),data=new Uint8Array(energy.length);
  const limit=.247,limit2=limit*limit,radius=Math.ceil(limit/step);
  for(const {p,c,size} of nodes){
    const x=(p.x-origin.x)/step-.5,y=(p.y-origin.y)/step-.5,z=(p.z-origin.z)/step-.5;
    const a=Math.floor(x),b=Math.floor(y),d=Math.floor(z);
    for(let k=Math.max(0,d-radius);k<=Math.min(w-1,d+radius);k++){
      const distZ=(z-k)*(z-k)*step*step;
      for(let j=Math.max(0,b-radius);j<=Math.min(h-1,b+radius);j++){
        const distYZ=distZ+(y-j)*(y-j)*step*step;
        if(distYZ>=limit2)continue;
        for(let i=Math.max(0,a-radius);i<=Math.min(w-1,a+radius);i++){
          const d2=distYZ+(x-i)*(x-i)*step*step;if(d2>limit2)continue;
          const cutoff=1-d2/limit2;
          const amount=(size?.0048:.00325)*cutoff*cutoff/(.00071+d2);
          const index=(i+w*(j+k*h))*2;
          energy[index]+=c.r*amount;
          energy[index+1]+=c.g*amount;
        }
      }
    }
  }
  for(let i=0;i<energy.length;i+=2){
    if(energy[i]===0)continue;
    data[i]=Math.min(255,Math.round(Math.sqrt(energy[i]/5.6)*255));
    data[i+1]=Math.min(255,Math.round(255*energy[i+1]/energy[i]));
  }
  const map=new T.Data3DTexture(data,w,h,w);
  map.format=T.RGFormat;map.type=T.UnsignedByteType;
  map.minFilter=map.magFilter=T.LinearFilter;map.generateMipmaps=false;
  map.unpackAlignment=1;map.needsUpdate=true;
  return {map,origin,unit:V(1/(w*step),1/(h*step),1/(w*step))};
}
export function spruceMaterial(lights,u,atlas){
  const mat=new T.MeshLambertMaterial({color:0xffffff,side:T.DoubleSide,vertexColors:true});
  if(atlas){mat.map=atlas;mat.alphaTest=.33}
  mat.onBeforeCompile=s=>{
    s.uniforms.lampMap={value:lights.map};
    s.uniforms.origin={value:lights.origin};
    s.uniforms.scaleField={value:lights.unit};
    s.uniforms.powerLevel=u.tree;
    s.uniforms.logFire=u.fire;
    s.vertexShader=`
      uniform vec3 origin,scaleField;
      varying vec3 fieldPosition;
    `+s.vertexShader.replace('#include <begin_vertex>',`
      #include <begin_vertex>
      vec4 offset=vec4(transformed,1.);
      #ifdef USE_INSTANCING
        offset=instanceMatrix*offset;
      #endif
      fieldPosition=((modelMatrix*offset).xyz-origin)*scaleField;
    `);
    s.fragmentShader=`
      uniform float powerLevel, logFire;
      uniform highp sampler3D lampMap;
      varying vec3 fieldPosition;
    `+s.fragmentShader.replace('#include <opaque_fragment>',`
      vec2 transfer=texture(lampMap,fieldPosition).rg;
      float energy=transfer.r*transfer.r*5.6;
      vec3 lamp=vec3(1.,transfer.g,.047+transfer.g*transfer.g*.6);
      vec3 ink=diffuseColor.rgb;
      vec3 backscatter=vec3(.142,.075,.023)+ink*vec3(2.82,1.79,1.45);
      float bounce=1.-smoothstep(.065,.185,fieldPosition.y);
      // A room-scale point light also sits in the canopy. Ease its response at
      // contact, leaving the nearby tungsten filaments as the brightest detail.
      float peak=max(outgoingLight.g,max(outgoingLight.r,outgoingLight.b));
      outgoingLight=outgoingLight*(.8/(1.+max(0.,peak-.36)*1.09)) + ink*(.166*powerLevel+.029*logFire)
           + lamp*powerLevel*energy*backscatter
           + ink*powerLevel*vec3(.41,.177,.078)*bounce;
      #include <opaque_fragment>`);
  };
  return mat;
}

// Undergrowth is made of branchlets with a real taper, a brown stem, dark older
// needles and lighter green at the annual growth tips. Keep this atlas separate
// from the much denser snowy boughs outside.
export function firAtlas(){
  const [map,x]=canvas(2048),rng=seed(478116);
  const W=1024;
  for(let variant=0;variant<4;variant++){
    x.save();
    x.translate((variant%2)*W,Math.floor(variant*.5)*W);
    x.beginPath();x.rect(0,0,W,W);x.clip();x.lineCap='round';x.lineJoin='round';
    function twig(ax,ay,bx,by,scale,dark){
      const dx=bx-ax,dy=by-ay,L=Math.hypot(dx,dy),xx=dx/L,yy=dy/L;
      const bend=(rng()-.5)*L*.143;
      function point(t){
        const b=bend*4*t*(1-t);
        return [ax+t*dx-yy*b,ay+t*dy+xx*b];
      }
      x.strokeStyle='#67482b';x.lineWidth=scale*9;
      x.beginPath();x.moveTo(ax,ay);const [cx,cy]=point(.5);
      x.quadraticCurveTo(cx-yy*bend,cy+xx*bend,bx,by);x.stroke();
      const count=Math.ceil(L/(6.4*scale));
      for(let i=0;i<count;i++){
        const u=(i+rng()*.7)/count;
        const [sx,sy]=point(u);
        const f=scale*Math.min(1,(1.13-u)*3.7);
        for(let side=-1;side<=1;side++){
          const a=(side+(rng()-.5)*.61)*(rng()*.56+.59);
          const l=(69+rng()*62)*f;
          const tx=sx+l*(xx*Math.cos(a)+yy*Math.sin(a)),ty=sy+l*(yy*Math.cos(a)-xx*Math.sin(a));
          const w=(2.32+rng()*1.84)*scale;
          const m=((.66+.53*rng())*(.71+.29*u)*dark)*(side===0?.86:1.);
          const h=92+(rng()-.5)*24;
          x.fillStyle='rgb('+((h*m)|0)+','+((151*m)|0)+','+((103*m)|0)+')';
          const vx=(ty-sy)*w/l,vy=(sx-tx)*w/l;
          x.beginPath();x.moveTo(sx+vx,sy+vy);x.quadraticCurveTo(.55*sx+.45*tx+2*vx,.55*sy+.45*ty+2*vy,tx,ty);
          x.lineTo(sx-vx,sy-vy);x.closePath();x.fill();
          if(rng()<.24){
            x.strokeStyle='rgba(195,211,155,.48)';x.lineWidth=1.47;
            x.beginPath();x.moveTo(.52*sx+.48*tx+vx,.52*sy+.48*ty+vy);x.lineTo(tx,ty);x.stroke();
          }
        }
      }
    }
    const n=4+(variant%2);
    for(let i=0;i<n;i++)for(let d of [-1,1]){
      const amount=i/n,t=.082+.656*amount+rng()*.052;
      const y=974-814*t;
      const extent=(.82+rng()*.17)*(1-.52*amount);
      twig(512,y,512+d*(317+rng()*117)*extent,y-(184+rng()*195)*extent,.878+rng()*.19,.85+.19*amount);
    }
    twig(512,995,512+47*(rng()-.5),86,1.027,1);
    x.restore();
  }
  map.anisotropy=6;return map;
}

// A three-dimensional whorl in local coordinates. Y is the direction of the twig,
// X spans the side shoots, Z inclines toward the sky. This mesh is shared by the
// sunlit terminal growths and instanced with local size, colour and orientation.
function terminalGeometry(){
  const p=[],n=[],col=[],r=seed(7812);
  const bark=C(0x5d4529);
  function emit(a,b,c,normal,A,B,D){
    p.push(...a,...b,...c);n.push(...normal,...normal,...normal);
    col.push(A.r,A.g,A.b,B.r,B.g,B.b,D.r,D.g,D.b);
  }
  function shoot(a,b,width,blades){
    const v=b.clone().sub(a),axis=v.clone().normalize();
    const across=axis.clone().cross(V(0,0,1)).normalize(),zAxis=across.clone().cross(axis).normalize();
    const baseS=across.clone().multiplyScalar(.0087*width);
    const z=V(0,0,1);
    emit(a.clone().sub(baseS),a.clone().add(baseS),b,z,bark,bark,bark);
    emit(a.clone().sub(zAxis.clone().multiplyScalar(.007*width)),a.clone().addScaledVector(zAxis,.007*width),b,across,bark,bark,bark);
    for(let i=0;i<blades;i++){
      const t=(i+r()*.55)/blades;
      const angle=i*2.39996+r()*.27;
      const face=across.clone().multiplyScalar(Math.cos(angle)).addScaledVector(zAxis,Math.sin(angle)*.82);
      const q=a.clone().addScaledVector(v,t);
      const l=width*(.094+r()*.069)*Math.min(1,(1.17-t)*3.);
      const delta=face.clone().multiplyScalar(l).addScaledVector(axis,(.081+r()*.093)*width);
      const end=q.clone().add(delta);
      const w=face.clone().cross(axis).normalize().multiplyScalar(.0055*width);
      const normal=delta.clone().cross(w).normalize();
      if(normal.z<0)normal.negate();
      const tip=C(r()<.4?0x659454:0x438960).multiplyScalar((.48+.74*r())*(.72+.28*t));
      const base=tip.clone().multiplyScalar(.43);
      emit(q.clone().sub(w),q.clone().add(w),end,normal,base,base,tip);
    }
  }
  for(let i=0;i<2;i++)for(let d of [-1,1]){
    const t=.12+i*.32+.03*r();
    shoot(V(0,t,.003),V(d*(.373-.095*i),.545+i*.215,.025+r()*.114),.86,33);
  }
  shoot(V(),V(.018,.947,.049),1,60);
  const g=new T.BufferGeometry();
  for(const [k,v] of [['position',p],['normal',n],['color',col]])g.setAttribute(k,new T.Float32BufferAttribute(v,3));
  return g;
}
export function terminalTips(root,material){
  const twigs=batch(root,terminalGeometry(),material,'Three-dimensional spruce tips');
  const r=seed(3173),q=new T.Quaternion(),basis=new T.Matrix4();
  function add(a,b,tangent,width,col){
    const axis=b.clone().sub(a),length=axis.length();
    if(length<.115)return;
    const ratio=Math.hypot(b.x-1.78,b.z+1.02)/Math.max(.155,1.12-.29*Math.max(0,b.y-.55));
    if(ratio<.782||b.y<.81&&b.x>1.06&&b.x<2.37&&b.z>-.41)return;
    const front=b.x<1.225||b.z>-.93;
    if(r()>(front?.82:.18))return;
    axis.normalize();
    const right=tangent.clone().normalize();
    const up=right.clone().cross(axis).normalize();
    if(up.y<0){right.negate();up.negate()}
    const base=a.clone().lerp(b,.191);
    basis.makeBasis(right,axis,up);q.setFromRotationMatrix(basis);
    twigs.put(base,Math.min(.25,width)*.871,length*.841,Math.min(.24,length)*.78,col.clone().multiplyScalar(1.31),q);
  }
  const finish=()=>{
    const tips=twigs.end(),trim=cullDetails(tips,.389);
    return (q,frustum)=>trim(frustum,[.29,.65,1,1][q]??.65);
  };
  return {add,finish};
}
````

## src/winterNight.js

````js
import * as T from 'three';
import {V,TAU,UP,C,seed,batch,canvas,mesh,group,std,grid,fiber} from './winterBase.js';
import {createForest} from './winterForest.js';
import paneGLSL from './winterGlass.glsl';

// Virtual bulbs are reflected across the glass, then projected back onto it.
// This gives each light its real parallax and puts its depth exactly behind the trim.
function mirror(root,u,nodes,side){
  const data=[],color=[],size=[],axes=[];
  for(const {p,c,size:s,dir} of nodes){
    data.push(side?6.9-p.x:p.x,p.y,side?p.z:-8.4-p.z);
    const v=dir||UP;
    axes.push(side?-v.x:v.x,v.y,side?v.z:-v.z);
    color.push(c.r,c.g,c.b);size.push(s?.266:.047);
  }
  const g=new T.InstancedBufferGeometry();g.setAttribute('position',new T.Float32BufferAttribute([-1,-1,0,1,-1,0,1,1,0,-1,1,0],3));g.setIndex([0,1,2,0,2,3]);
  g.setAttribute('virtualPosition',new T.InstancedBufferAttribute(new Float32Array(data),3));
  g.setAttribute('axis',new T.InstancedBufferAttribute(new Float32Array(axes),3));
  g.setAttribute('tone',new T.InstancedBufferAttribute(new Float32Array(color),3));g.setAttribute('dia',new T.InstancedBufferAttribute(new Float32Array(size),1));g.instanceCount=size.length;
  const mat=new T.ShaderMaterial({uniforms:{lit:u.tree},defines:{SIDE:side?1:0},vertexShader:`
    attribute vec3 virtualPosition,tone,axis;attribute float dia;
    varying vec3 tint;
    varying vec2 delta,where,rise;
    varying float star;
    void main(){
      vec3 v=virtualPosition+vec3(position.xy*dia,0.)*mat3(viewMatrix);
      vec3 ray=v-cameraPosition;
      #if SIDE == 1
        float t=(3.435-cameraPosition.x)/max(.0001,ray.x);
        float facing=abs(normalize(ray).x);
        vec2 hub=vec2(5.12,-1.02);
      #else
        float t=(-4.185-cameraPosition.z)/min(-.0001,ray.z);
        float facing=abs(normalize(ray).z);
        vec2 hub=vec2(1.78,-7.38);
      #endif
      vec3 hit=cameraPosition+t*ray;
      #if SIDE == 1
        where=hit.zy;
      #else
        where=hit.xy;
      #endif
      vec2 radial=normalize(virtualPosition.xz-hub);
      float visible=smoothstep(-.49,.24,dot(radial,normalize(cameraPosition.xz-virtualPosition.xz)));
      star=step(.1,dia);
      rise=(mat3(viewMatrix)*axis).xy;
      tint=tone*(.165+1.27*pow(1.-facing,4.))*mix(visible,1.,star);
      delta=position.xy;
      gl_Position=projectionMatrix*viewMatrix*vec4(hit,1.);
    }`,fragmentShader:`
    varying vec3 tint; varying vec2 delta,where,rise; varying float star; uniform float lit;
    float image(vec2 p,float blur){
      float t=clamp(dot(p,rise)/max(.01,dot(rise,rise)),-.098,.137);
      vec2 q=p-t*rise;
      float d=dot(q,q);
      return .064*exp(-7.8*d)+1.78*exp(-d/(.022+blur))*.022/(.022+blur);
    }
    void main(){
      float blur=.055*dot(fwidth(delta),fwidth(delta));
      #if SIDE == 1
        if(where.x < -4.0||where.x>2.24) discard;
      #else
        if(where.x<1.19||where.x>3.32)discard;
      #endif
      if(where.y<.21||where.y>4.75)discard;
      #if SIDE == 1
        float offset=(where.x+4.02)*8./6.29;
      #else
        float offset=(where.x-1.18)*3./2.14;
      #endif
      if(abs(fract(offset+.5)-.5)<.045 || abs(fract((where.y-.198)*5./4.545+.5)-.5)<.029)discard;
      float light;
      if(star>.5){
        vec2 q=vec2(delta.x*1.27,delta.y);
        float a=abs(mod(atan(q.x,q.y)+.62832,1.25664)-.62832);
        float d=length(q)*(.26*cos(a)+.655*sin(a));
        light=.21*(1.-smoothstep(.227,.28,d))+.31*exp(-length(q)*6.);
      }else{
        light=image(delta,blur)+.17*image(delta-vec2(.265,.018),blur);
      }
      gl_FragColor=vec4(lit*tint*light,1.);
      #include <tonemapping_fragment>
      #include <colorspace_fragment>
    }`,transparent:true,depthWrite:false,blending:T.AdditiveBlending});
  const m=mesh(root,g,mat);m.frustumCulled=false;m.renderOrder=2;m.name='Double glazing';return m;
}

function joinery(root,u,side,mats,occluders){
  const w=side?6.45:2.3,xt=w*.5,cols=side?8:3,rows=5,h=4.545,y0=.198;
  const obj=group(root,side?V(3.45,0,-.875):V(2.25,0,-4.2));if(side)obj.rotation.y=-Math.PI/2;
  const {wood,gold,cloth,border}=mats;
  const pine=batch(obj,new T.BoxGeometry(),wood,'Carved window sash'),gilt=batch(obj,new T.BoxGeometry(),gold,'Brass inlay');
  const W=(x,y,z,s,t,k,c=0xffffff)=>pine.put(V(x,y,z),s,t,k,c);
  W(0,y0/2,-.036,w,y0,.19);W(0,y0+h+(5.05-y0-h)/2,-.04,w,5.05-y0-h,.198);
  W(0,.186,.07,w,.068,.22);W(0,.119,.064,w,.052,.089);
  const wire=(x,y,z,s,t,k)=>gilt.put(V(x,y,z),s,t,k);
  wire(0,.153,.15,w,.009,.012);
  for(let j=0;j<=cols;j++){
    const x=(j/cols-.5)*(w-.16),heavy=j===0||j===cols;
    const s=heavy?.188:side&&j%2===0?.084:.042;
    W(x,h*.5+y0,-.01,s,h,.115);
    W(x,h*.5+y0,.059,s*.67,h,.03,0xd3cfc5);
    if(s>.05)wire(x,h*.5+y0,.079,.007,h,.009);
  }
  for(let j=0;j<=rows;j++){
    const y=y0+j*h/rows;
    const k=j===0||j===rows?.114:j===3?.094:.048;
    W(0,y,-.01,w,k,.11);W(0,y,.058,w,k*.57,.03,0xf1d9b9);
    if(k>.05)wire(0,y,.075,w,.008,.009);
  }
  const snow=batch(obj,new T.SphereGeometry(1,8,4),new T.MeshBasicMaterial({color:0xffffff}),'Snow on the sill');
  const r=seed(4742);for(let j=0;j<rows;j++)for(let k=0;k<cols*2;k++){
    const x=w*((k+.5)/(cols*2)-.5),y=y0+j*h/rows+.02;
    snow.put(V(x,y,-.091),w/cols*.37,(j===0?.041:.011)+r()*.022,.047,C(0x416596).multiplyScalar(.38+r()*.33));
  }
  snow.end();
  const pineMesh=pine.end();gilt.end();pineMesh.receiveShadow=true;
  const rail=batch(obj,new T.CylinderGeometry(1,1,1,14),gold,'Drapery pole');
  rail.rod(V(-xt,4.78,.166),V(xt,4.78,.166),.032);
  const frill=batch(obj,new T.TorusGeometry(1,.119,7,15),gold,'Tie-backs');
  const tassels=batch(obj,new T.CylinderGeometry(.34,1,1,18),border,'Tassels');
  const cords=batch(obj,new T.CylinderGeometry(1,1,1,7,1,true),border,'Tie cord');
  for(const end of [-1,1]){
    const wide=side?.964:.427;
    const drop=(f,t,shadow=false)=>{
      const y=.033+4.708*t,tie=Math.exp(-(((y-1.3)/.736)**2));
      const span=wide*(.544+.49*t+ .381*Math.exp(-y*2.) - .356*tie);
      const pleats=f*TAU*(side?7.1:4.1)+Math.cos(t*6.3+2.4*f)*.74;
      const twist=.4*Math.sin(f*TAU*1.5+t*5.61);
      const lift=Math.cos(pleats+twist);
      const x=end*(xt-.056-Math.pow(f,.97)*span)+Math.sin(pleats)*.011;
      const z=.18+lift*(.077-.043*tie)+.021*Math.sin(2*pleats+t*2.6)+.108*tie+.156*Math.exp(-6.1*y*y);
      return V(x,y+.042*lift*(1-t)**7,z);
    }
    const clothGeo=grid(side?97:61,29,(f,t)=>{
      const c=C(0xffffff).multiplyScalar(.74+.21*Math.cos(f*TAU*(side?7.1:4.1)+Math.cos(t*6.3+2.4*f)*.74));return [drop(f,t),c]
    });
    const panel=mesh(obj,clothGeo,cloth);panel.name='Velvet drape';panel.receiveShadow=true;
    for(const [a,b] of [[.944,.951],[.971,.999]]){
      const edge=grid(3,58,(f,t)=>{const v=drop(a+(b-a)*f,t);v.z+=.012;return [v]});
      mesh(obj,edge,border);
    }
    for(let i=0;i<(side?9:5);i++){
      const p=drop((i+.2)/(side?9:5),1);p.y=4.76;p.z=.166;
      frill.put(p,.066,.071,.066,undefined,[0,Math.PI/2,0]);
    }
    const ring=drop(.5,.27);
    frill.put(ring,wide*.171,.114,.094,undefined,[Math.PI/2,0,0]);
    for(let d of [-1,1]){
      const a=ring.clone().add(V(-end*wide*.096,.006,.081)),b=a.clone().add(V(-end*.077+d*.036,-.32+d*.052,.019));
      cords.rod(a,b,.009);tassels.put(b.add(V(0,-.073,0)),.038,.15,.038);
    }
  }
  rail.end();frill.end();tassels.end();cords.end();
  const glass=new T.ShaderMaterial({uniforms:{lit:u.tree,fire:u.fire,room:u.room,panes:{value:new T.Vector2(cols,rows)}},vertexShader:`
    varying vec3 world,n;varying vec2 tex;
    void main(){world=(modelMatrix*vec4(position,1.)).xyz;n=mat3(modelMatrix)*normal;tex=uv;gl_Position=projectionMatrix*viewMatrix*vec4(world,1.);}
    `,fragmentShader:paneGLSL,transparent:true,depthWrite:false});
  const glassMesh=mesh(obj,new T.PlaneGeometry(w-.16,h),glass,V(0,y0+h*.5,.009));glassMesh.renderOrder=1;glassMesh.name='Cold clear glass';
  return obj;
}
export function createNight(root,u,nodes,occluders,sprites){
  const velvet=new T.MeshPhysicalMaterial({color:0x69192a,roughness:.86,sheen:1,sheenRoughness:.64,sheenColor:0x9b5150,map:fiber(96),side:T.DoubleSide,vertexColors:true});
  const mats={cloth:velvet,wood:std(0x7b5235,.47,.04,{map:fiber(813)}),gold:std(0xd69b4e,.29,.73),border:std(0xcd9849,.52,.38,{side:T.DoubleSide,map:fiber(11)})};
  const rightPanels=joinery(root,u,true,mats,occluders),rearPanels=joinery(root,u,false,mats,occluders);
  const side=mirror(root,u,nodes,true),rear=mirror(root,u,nodes,false);
  const forest=createForest(root,u,sprites);
  const rightBound=new T.Box3(V(2.95,-.05,-4.22),V(3.67,5.16,2.39));
  const backBound=new T.Box3(V(1.04,-.05,-4.46),V(3.54,5.16,-3.71));
  return {update(frame,frustum){
    rightPanels.visible=!frustum||frustum.intersectsBox(rightBound);
    rearPanels.visible=!frustum||frustum.intersectsBox(backBound);
    side.visible=rightPanels.visible&&u.tree.value>.003;
    rear.visible=rearPanels.visible&&u.tree.value>.003;
    forest.grove.visible=rightPanels.visible||rearPanels.visible;
    if(forest.grove.visible)forest.update(frame);
  }};
}
````
