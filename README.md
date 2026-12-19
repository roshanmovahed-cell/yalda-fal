# yalda-fal
<!doctype html>
<html lang="fa" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#54152d">
<title>فال حافظ شب یلدا</title>
<style>
:root{--wine:#54152d;--wine2:#7b2340;--gold:#f3cf83;--cream:#fff7e8;--ink:#351b28}
*{box-sizing:border-box}
body{margin:0;min-height:100vh;color:var(--cream);font-family:Tahoma,"Vazirmatn",sans-serif;background:radial-gradient(ellipse at 50% 0%,#8d2948 0,#54152d 48%,#250d1b 100%);overflow-x:hidden}
body:before{content:"";position:fixed;inset:0;pointer-events:none;opacity:.16;background-image:radial-gradient(#ffe8b0 1px,transparent 1px);background-size:27px 27px}
main{width:min(920px,92%);margin:0 auto;padding:34px 0 42px;text-align:center;position:relative}
.topline{color:var(--gold);font-size:.92rem;letter-spacing:.04em}
h1{font-size:clamp(2rem,6vw,3.7rem);margin:12px 0 8px;color:#fff0c9;text-shadow:0 3px 20px #1a0710}
.subtitle{margin:0 auto 22px;line-height:2;color:#f8dfd0;max-width:620px}
.scene{display:flex;justify-content:center;align-items:center;margin:10px auto 18px}
#fortuneImage{width:min(340px,78vw);height:auto;cursor:pointer;filter:drop-shadow(0 16px 25px #17071199);transition:transform .22s,filter .22s;outline:none}
#fortuneImage:hover,#fortuneImage:focus-visible{transform:translateY(-5px) scale(1.025);filter:drop-shadow(0 20px 30px #170711)}
.hint{color:var(--gold);font-size:.98rem;margin:0 0 20px}
.card{display:none;text-align:center;background:linear-gradient(145deg,#fff8eb,#f3dfc5);color:var(--ink);border:1px solid #e8c77d;border-radius:22px;padding:clamp(20px,4vw,34px);max-width:700px;margin:0 auto;box-shadow:0 18px 55px #16071188;animation:appear .35s ease}
.card.show{display:block}
@keyframes appear{from{opacity:0;transform:translateY(12px)}to{opacity:1;transform:translateY(0)}}
.card h2{color:#7b2340;margin:0 0 16px;font-size:1.45rem}
.verse{font-family:Georgia,"Times New Roman",serif;font-size:clamp(1.2rem,3.8vw,1.65rem);line-height:2.1;color:#4b2032;margin:8px 0 18px}
.meaning{border-top:1px solid #dfc7a6;padding-top:16px;line-height:2.1;font-size:1rem}
.actions{display:flex;gap:10px;justify-content:center;flex-wrap:wrap;margin-top:20px}
button{border:0;border-radius:999px;padding:12px 23px;font:inherit;font-weight:bold;cursor:pointer;transition:transform .15s,opacity .15s}
button:hover{transform:translateY(-2px)}
.primary{background:#7b2340;color:white}
.secondary{background:#ead3b2;color:#54243a}
footer{margin-top:32px;color:#eacb9f;font-size:.82rem;line-height:1.9}
.small{opacity:.85}
@media(prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}}
</style>
</head>
<body>
<main>
  <div class="topline">🍂 بلندترین شب سال، به شیرینی امید 🍂</div>
  <h1>فال حافظ شب یلدا</h1>
  <p class="subtitle">نیت کن، چند لحظه آرام باش و روی هندوانه بزن تا حافظ برایت غزلی بیاورد.</p>

  <div class="scene">
    <svg id="fortuneImage" role="button" tabindex="0" aria-label="برای گرفتن فال حافظ روی هندوانه بزن" viewBox="0 0 360 310" xmlns="http://www.w3.org/2000/svg">
      <defs>
        <linearGradient id="rind" x1="0" y1="0" x2="1" y2="1"><stop stop-color="#a8c85b"/><stop offset=".48" stop-color="#4f9a4c"/><stop offset="1" stop-color="#24653d"/></linearGradient>
        <linearGradient id="flesh" x1="0" y1="0" x2="0.8" y2="1"><stop stop-color="#ff8b79"/><stop offset="1" stop-color="#d92e51"/></linearGradient>
        <filter id="shadow"><feGaussianBlur stdDeviation="5"/></filter>
      </defs>
      <ellipse cx="180" cy="275" rx="120" ry="15" fill="#160711" opacity=".35" filter="url(#shadow)"/>
      <path d="M56 178 Q180 25 304 178 Q180 286 56 178Z" fill="url(#rind)" stroke="#d7e58c" stroke-width="5"/>
      <path d="M73 178 Q180 54 287 178 Q180 261 73 178Z" fill="#f3e7ae"/>
      <path d="M84 178 Q180 73 276 178 Q180 244 84 178Z" fill="url(#flesh)"/>
      <g fill="#4a172d">
        <ellipse cx="133" cy="161" rx="5" ry="10" transform="rotate(25 133 161)"/>
        <ellipse cx="166" cy="132" rx="5" ry="10" transform="rotate(15 166 132)"/>
        <ellipse cx="199" cy="132" rx="5" ry="10" transform="rotate(-12 199 132)"/>
        <ellipse cx="230" cy="158" rx="5" ry="10" transform="rotate(-25 230 158)"/>
        <ellipse cx="179" cy="181" rx="5" ry="10"/>
        <ellipse cx="145" cy="193" rx="5" ry="10" transform="rotate(18 145 193)"/>
        <ellipse cx="214" cy="194" rx="5" ry="10" transform="rotate(-18 214 194)"/>
      </g>
      <path d="M180 44 Q191 22 215 28" fill="none" stroke="#8ac46a" stroke-width="8" stroke-linecap="round"/>
      <path d="M208 30 Q235 8 250 31 Q226 48 208 30Z" fill="#78b65b"/>
      <text x="180" y="292" text-anchor="middle" fill="#ffe8b0" font-size="15" font-family="Tahoma">برای گرفتن فال لمس کن</text>
    </svg>
  </div>
  <p class="hint">👆 روی تصویر هندوانه بزن و فالت را بگیر</p>

  <section class="card" id="result" aria-live="polite">
    <h2>🍷 فال حافظ تو</h2>
    <div class="verse" id="verse"></div>
    <div class="meaning"><strong>تعبیر فال</strong><br><span id="meaning"></span></div>
    <div class="actions">
      <button class="primary" id="again">فال دیگری بگیر</button>
      <button class="secondary" id="share">اشتراک‌گذاری فال</button>
    </div>
  </section>
  <footer>شب یلدایتان پر از عشق، آرامش و خبرهای خوش ❤️<br><span class="small">این فال برای سرگرمی و حال خوب است.</span></footer>
</main>
<script>
const fortunes = [
 {verse:"یوسفِ گمگشته بازآید به کنعان، غم مخور<br>کلبهٔ احزان شود روزی گلستان، غم مخور",meaning:"اگر مدتی است چشم‌انتظار خبری یا رسیدن به خواسته‌ای هستی، ناامید نشو. شرایط می‌تواند به‌تدریج بهتر شود؛ صبور بمان و امیدت را حفظ کن."},
 {verse:"رسید مژده که ایامِ غم نخواهد ماند<br>چنان نماند و چنین نیز هم نخواهد ماند",meaning:"دوران سختی همیشگی نیست. تغییر در راه است؛ با آرامش تصمیم بگیر و اجازه نده نگرانی امروز، امید فردایت را کم‌رنگ کند."},
 {verse:"دوش وقتِ سحر از غصه نجاتم دادند<br>وَندر آن ظلمتِ شب آبِ حیاتم دادند",meaning:"نشانه‌ای از گشایش و روشن‌شدن مسیر است. شاید راه‌حل از جایی برسد که انتظارش را نداری؛ پذیرای فرصت‌های تازه باش."},
 {verse:"الا یا ایها الساقی ادر کاساً و ناولها<br>که عشق آسان نمود اول ولی افتاد مشکل‌ها",meaning:"برای رسیدن به خواسته‌ات باید واقع‌بین و شکیبا باشی. مسیر ارزشمند ممکن است دشواری داشته باشد؛ با شناخت و اراده ادامه بده."},
 {verse:"صلاحِ کار کجا و منِ خراب کجا<br>ببین تفاوتِ ره کز کجاست تا به کجا",meaning:"پیش از هر تصمیم، شرایط را بی‌طرفانه بسنج و از مشورت با فردی دانا کمک بگیر. فروتنی و شناخت خودت راه را روشن‌تر می‌کند."},
 {verse:"بر سرِ آنم که گر ز دست برآید<br>دست به کاری زنم که غصه سرآید",meaning:"وقت آن است که به‌جای چشم‌انتظاری، قدمی عملی برداری. یک تصمیم سنجیده و کوچک می‌تواند آغاز تغییری بزرگ باشد."}
];
let lastIndex = -1;
function showFortune(){
 let i;
 do { i = Math.floor(Math.random()*fortunes.length); } while(i===lastIndex && fortunes.length>1);
 lastIndex=i;
 const f=fortunes[i];
 document.getElementById('verse').innerHTML=f.verse;
 document.getElementById('meaning').textContent=f.meaning;
 document.getElementById('result').classList.add('show');
 document.getElementById('result').scrollIntoView({behavior:'smooth',block:'center'});
}
const image=document.getElementById('fortuneImage');
image.addEventListener('click',showFortune);
image.addEventListener('keydown',e=>{if(e.key==='Enter'||e.key===' '){e.preventDefault();showFortune();}});
document.getElementById('again').addEventListener('click',showFortune);
document.getElementById('share').addEventListener('click',async()=>{
 const text='فال حافظ شب یلدا 🍉\n'+document.getElementById('verse').innerText+'\nتعبیر: '+document.getElementById('meaning').innerText+'\n';
 if(navigator.share){try{await navigator.share({title:'فال حافظ شب یلدا',text});}catch(e){}}
 else if(navigator.clipboard){try{await navigator.clipboard.writeText(text);alert('متن فال کپی شد؛ می‌توانی آن را ارسال کنی.');}catch(e){alert(text);}}
 else{alert(text);}
});
</script>
</body>
</html>