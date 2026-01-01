<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>چرخه آب | آموزش بازی‌گونه</title>

<style>
body {
    margin: 0;
    font-family: Tahoma, sans-serif;
    background: linear-gradient(#81d4fa, #e0f7fa);
    text-align: center;
    color: #023;
}

.container {
    max-width: 900px;
    margin: auto;
    padding: 14px;
}

h1 {
    color: #01579b;
}

.section {
    background: #ffffffdd;
    border-radius: 18px;
    padding: 16px;
    margin: 16px 0;
    box-shadow: 0 6px 12px rgba(0,0,0,0.12);
}

/* character */
.guide {
    display: flex;
    align-items: center;
    gap: 12px;
    background: #e1f5fe;
    border-radius: 14px;
    padding: 10px;
}

.drop {
    width: 60px;
    height: 60px;
    background: #29b6f6;
    border-radius: 50% 50% 50% 50%;
    position: relative;
}

.drop::after {
    content: "😊";
    position: absolute;
    font-size: 26px;
    top: 14px;
    left: 16px;
}

.guide-text {
    font-size: 17px;
    text-align: right;
}

/* progress */
.progress {
    height: 14px;
    background: #b3e5fc;
    border-radius: 10px;
    overflow: hidden;
    margin-top: 10px;
}

.progress-bar {
    height: 100%;
    width: 0%;
    background: #0288d1;
    transition: width 0.5s;
}

/* animation */
.scene {
    position: relative;
    height: 180px;
    background: linear-gradient(#4fc3f7 60%, #0288d1 60%);
    border-radius: 14px;
    overflow: hidden;
}

.sun {
    position: absolute;
    top: 10px;
    left: 20px;
    width: 50px;
    height: 50px;
    background: gold;
    border-radius: 50%;
}

.vapor {
    position: absolute;
    bottom: 20px;
    left: 50%;
    width: 10px;
    height: 10px;
    background: rgba(255,255,255,0.8);
    border-radius: 50%;
    animation: rise 3s infinite;
}

.vapor:nth-child(2){left:45%;animation-delay:1s;}
.vapor:nth-child(3){left:55%;animation-delay:2s;}

@keyframes rise {
    from {transform: translateY(0); opacity:1;}
    to {transform: translateY(-120px); opacity:0;}
}

.buttons button {
    font-size: 18px;
    padding: 12px;
    margin: 6px;
    border-radius: 14px;
    border: none;
    background: #4caf50;
    color: white;
}

/* quiz */
.answers button {
    width: 100%;
    padding: 12px;
    font-size: 17px;
    margin: 6px 0;
    border-radius: 14px;
    background: #e1f5fe;
    border: 2px solid #0288d1;
}

.stars {
    font-size: 30px;
    color: gold;
    animation: pop 0.6s;
}

@keyframes pop {
    0% {transform: scale(0.5);}
    100% {transform: scale(1);}
}

.reset {
    background: #f44336;
    color: white;
    padding: 10px 16px;
    border-radius: 14px;
    border: none;
    margin-top: 10px;
}
</style>
</head>

<body>
<div class="container">

<h1>چرخه آب 💧</h1>

<div class="section guide">
    <div class="drop"></div>
    <div class="guide-text" id="guideText">
        سلام! من قطره آب هستم 🌊  
        بیا با هم چرخه آب را یاد بگیریم.
    </div>
</div>

<div class="progress">
    <div class="progress-bar" id="progressBar"></div>
</div>

<div class="section">
    <h2>تبخیر</h2>
    <div class="scene">
        <div class="sun"></div>
        <div class="vapor"></div>
        <div class="vapor"></div>
        <div class="vapor"></div>
    </div>
</div>

<div class="section">
    <h2>مرحله‌ها</h2>
    <div class="buttons">
        <button onclick="stage(1)">تبخیر</button>
        <button onclick="stage(2)">تشکیل ابر</button>
        <button onclick="stage(3)">بارش</button>
    </div>
</div>

<div class="section">
    <h2>کوییز پایانی</h2>
    <div id="quiz"></div>
    <div id="stars" class="stars"></div>
    <button class="reset" onclick="resetAll()">شروع دوباره</button>
</div>

</div>

<script>
const guide = document.getElementById("guideText");
const progress = document.getElementById("progressBar");

function stage(n){
    const texts = [
        "تبخیر یعنی تبدیل آب به بخار با گرمای خورشید ☀️",
        "بخارها بالا می‌روند و ابرها را می‌سازند ☁️",
        "ابرهای سنگین بارش می‌کنند 🌧️"
    ];
    guide.innerText = texts[n-1];
    progress.style.width = (n*33) + "%";
}

/* quiz */
const q = [
 {q:"تبخیر یعنی؟",a:["بارش","بخار شدن آب","یخ زدن"],c:1},
 {q:"ابر از چیست؟",a:["بخار آب","سنگ","نور"],c:0},
 {q:"بارش کی است؟",a:["ابر سنگین","ابر سبک","شب"],c:0},
 {q:"خورشید چه می‌کند؟",a:["گرم می‌کند","خاموش","سرد"],c:0},
 {q:"چرخه آب یعنی؟",a:["حرکت همیشگی آب","تمام شدن آب","خشک شدن"],c:0}
];

let i=0, score=0;

function beep(){
 const a=new AudioContext();
 const o=a.createOscillator();
 o.frequency.value=800;
 o.connect(a.destination);
 o.start(); o.stop(a.currentTime+0.15);
}

function loadQ(){
 let h=`<div>${q[i].q}</div>`;
 q[i].a.forEach((x,j)=>{
  h+=`<button onclick="ans(${j})">${x}</button>`;
 });
 quiz.innerHTML=h;
}

function ans(j){
 if(j===q[i].c){score++;beep();}
 i++;
 if(i<q.length) loadQ();
 else finish();
}

function finish(){
 let s=Math.round(score/q.length*5);
 stars.innerText="★".repeat(s)+"☆".repeat(5-s);
 guide.innerText="آفرین! تو چرخه آب را یاد گرفتی 🎉";
 progress.style.width="100%";
}

function resetAll(){
 i=0;score=0;
 stars.innerText="";
 progress.style.width="0%";
 guide.innerText="دوباره شروع کنیم! 💧";
 loadQ();
}

loadQ();
</script>
</body>
</html>
