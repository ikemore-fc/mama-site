[index.html](https://github.com/user-attachments/files/35549895/index.html)
# mama-site<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>С Днём матери, мамочка!</title>
<link href="https://fonts.googleapis.com/css2?family=Comfortaa:wght@400;700&family=Caveat:wght@600;700&display=swap" rel="stylesheet">
<style>
  :root{ --rose:#e88ba0; --rose-dark:#c2607a; --cream:#fff7f4; --lav:#c9b6e4; --text:#4a3640; }
  *{margin:0;padding:0;box-sizing:border-box;}
  body{ font-family:'Comfortaa',sans-serif; color:var(--text); background:var(--cream); overflow-x:hidden; }
  section{padding:70px 20px;}

  /* HERO */
  .hero{
    position:relative; min-height:100vh; display:flex; flex-direction:column; align-items:center; justify-content:center;
    text-align:center; background:linear-gradient(160deg,#fff7f4 0%,#ffe4ea 55%,#f3e8ff 100%); overflow:hidden; padding:40px 20px;
  }
  .hero h1{ font-family:'Caveat',cursive; font-size:clamp(3rem,9vw,6.5rem); color:var(--rose-dark); line-height:1.05; z-index:2; animation:fadeUp 1.4s ease both; }
  .hero .sub{ margin-top:18px; font-size:clamp(1rem,2.5vw,1.25rem); color:#8a6270; z-index:2; animation:fadeUp 1.4s ease .3s both; }
  .hero-btn{
    margin-top:38px; z-index:2; display:inline-block; padding:18px 46px; border:none; border-radius:60px;
    background:linear-gradient(135deg,var(--rose),var(--rose-dark)); color:#fff; font-family:'Comfortaa',sans-serif; font-size:1.15rem; font-weight:700;
    cursor:pointer; box-shadow:0 12px 30px rgba(194,96,122,.35); animation:fadeUp 1.4s ease .6s both, pulse 2.4s ease-in-out 2s infinite; transition:transform .25s;
  }
  .hero-btn:hover{transform:scale(1.06);}
  .falling{ position:absolute; top:-60px; z-index:1; user-select:none; pointer-events:none; animation:fall linear infinite; opacity:.85; }
  @keyframes fall{ 0%{transform:translateY(-80px) rotate(0deg);} 100%{transform:translateY(110vh) rotate(360deg);} }
  @keyframes fadeUp{ from{opacity:0;transform:translateY(30px);} to{opacity:1;transform:translateY(0);} }
  @keyframes pulse{ 0%,100%{box-shadow:0 12px 30px rgba(194,96,122,.35);} 50%{box-shadow:0 12px 44px rgba(194,96,122,.6);} }

  /* ОБЩЕЕ */
  .block-title{ font-family:'Caveat',cursive; font-size:clamp(2.2rem,5vw,3.4rem); color:var(--rose-dark); text-align:center; margin-bottom:40px; }
  .reveal{opacity:0;transform:translateY(40px);transition:opacity .9s ease,transform .9s ease;}
  .reveal.visible{opacity:1;transform:translateY(0);}

  /* ПОСЛАНИЕ */
  .message{ background:#fff; max-width:820px; margin:0 auto; border-radius:32px; padding:clamp(30px,5vw,60px); box-shadow:0 18px 50px rgba(194,96,122,.12); position:relative; }
  .message::before{ content:'❝'; position:absolute; top:-10px; left:26px; font-size:5rem; color:var(--lav); font-family:Georgia,serif; line-height:1; }
  .message p{ font-size:clamp(1rem,2.2vw,1.15rem); line-height:1.9; margin-bottom:18px; }
  .message .sign{ text-align:right; font-family:'Caveat',cursive; font-size:1.6rem; color:var(--rose-dark); margin-top:24px; }

  /* ГАЛЕРЕЯ */
  .gallery-wrap{ max-width:1080px; margin:0 auto; position:relative; }
  .upload-zone { text-align: center; background: #fff; padding: 40px; border-radius: 26px; box-shadow: 0 14px 36px rgba(194,96,122,.16); border: 2px dashed var(--rose); margin-bottom: 30px; }
  .upload-btn { background: var(--rose); color: #fff; padding: 15px 30px; border: none; border-radius: 30px; font-family: 'Comfortaa', sans-serif; font-size: 1rem; cursor: pointer; transition: 0.3s; }
  .upload-btn:hover { background: var(--rose-dark); }
  .slider{ display:none; gap:26px; overflow-x:auto; scroll-snap-type:x mandatory; padding:10px 4px 30px; scrollbar-width:none; }
  .slider.active { display: flex; }
  .slider::-webkit-scrollbar{display:none;}
  .photo-card{ flex:0 0 min(78vw,340px); scroll-snap-align:center; background:#fff; border-radius:26px; overflow:hidden; box-shadow:0 14px 36px rgba(194,96,122,.16); transition:transform .3s; }
  .photo-card:hover{transform:translateY(-8px) rotate(-1deg);}
  .photo-card .img-holder{ height:320px; display:flex; align-items:center; justify-content:center; font-size:4rem; background:linear-gradient(140deg,#ffe4ea,#f3e8ff); overflow:hidden; }
  .photo-card .img-holder img{ width:100%; height:100%; object-fit:cover; transition:transform .5s; display: block; }
  .photo-card:hover .img-holder img{ transform:scale(1.08); }
  .photo-card .caption{ padding:18px 20px 24px; text-align:center; font-size:.95rem; line-height:1.6; color:#7a5a66; }
  .slider-nav{ display:none; justify-content:center; gap:14px; margin-top:6px; }
  .slider-nav.active { display: flex; }
  .slider-nav button{ width:52px; height:52px; border-radius:50%; border:none; cursor:pointer; background:#fff; color:var(--rose-dark); font-size:1.4rem; box-shadow:0 8px 22px rgba(194,96,122,.2); transition:background .25s,transform .25s; }
  .slider-nav button:hover{background:var(--rose); color:#fff; transform:scale(1.08);}
  .reset-photos { display: none; margin: 20px auto 0; background: transparent; border: 2px solid #c2607a; color: #c2607a; padding: 10px 20px; border-radius: 20px; cursor: pointer; font-family: 'Comfortaa', sans-serif; transition: 0.3s; }
  .reset-photos:hover { background: #c2607a; color: #fff; }

  /* ЗА ЧТО ЛЮБИМ */
  .love-grid{ max-width:1080px; margin:0 auto; display:grid; grid-template-columns:repeat(auto-fit,minmax(230px,1fr)); gap:24px; }
  .love-card{ background:#fff; border-radius:26px; padding:34px 24px; text-align:center; box-shadow:0 12px 34px rgba(194,96,122,.12); transition:transform .3s,box-shadow .3s; }
  .love-card:hover{transform:translateY(-10px); box-shadow:0 20px 44px rgba(194,96,122,.22);}
  .love-card .icon{font-size:2.8rem; display:block; margin-bottom:16px;}
  .love-card h3{ font-size:1.05rem; color:var(--rose-dark); margin-bottom:10px; }
  .love-card p{ font-size:.9rem; line-height:1.65; color:#7a5a66; }

  /* СЕРДЕЧКО */
  .love-action-section { background: linear-gradient(160deg,#f3e8ff 0%,#ffe4ea 100%); text-align: center; position: relative; overflow: hidden; }
  .love-action-inner { max-width: 800px; margin: 0 auto; position: relative; z-index: 10; }
  .heart-btn {
    font-size: 5rem; background: none; border: none; cursor: pointer;
    transition: transform 0.3s cubic-bezier(0.175, 0.885, 0.32, 1.275);
    margin: 20px auto; display: block;
    animation: pulseHeart 2s infinite;
  }
  .heart-btn:hover { transform: scale(1.2); }
  @keyframes pulseHeart { 0%, 100% { transform: scale(1); } 50% { transform: scale(1.1); } }
  
  .love-message {
    font-family: 'Caveat', cursive;
    font-size: clamp(2rem, 5vw, 3.5rem);
    color: var(--rose-dark);
    margin-top: 20px;
    opacity: 0;
    transform: translateY(20px);
    transition: opacity 1s ease, transform 1s ease;
  }
  .love-message.show { opacity: 1; transform: translateY(0); }
  .click-hint { font-size: 1.1rem; color: #8a6270; margin-bottom: 10px; }

  /* Падающие сердечки для кнопки */
  .falling-heart {
    position: fixed; top: -50px; z-index: 9999; pointer-events: none;
    animation: fallHeart linear forwards;
  }
  @keyframes fallHeart {
    0% { transform: translateY(0) rotate(0deg) scale(1); opacity: 1; }
    100% { transform: translateY(110vh) rotate(360deg) scale(0.5); opacity: 0; }
  }

  /* ФУТЕР */
  footer{ text-align:center; padding:60px 20px 50px; background:#fff; }
  footer .love{ font-family:'Caveat',cursive; font-size:clamp(1.8rem,4vw,2.6rem); color:var(--rose-dark); }
  footer .date{ margin-top:14px; font-size:.95rem; letter-spacing:.15em; color:#a98a95; text-transform:uppercase; }
  html{scroll-behavior:smooth;}
</style>
</head>
<body>

<header class="hero" id="hero">
  <h1>С Днём матери,<br>мамочка!</h1>
  <p class="sub">Самому любимому человеку на свете — от всей нашей семьи</p>
  <button class="hero-btn" onclick="document.getElementById('message').scrollIntoView({behavior:'smooth'})">Открыть сюрприз ✨</button>
</header>

<section id="message">
  <h2 class="block-title reveal">Наше приветственное послание</h2>
  <div class="message reveal">
    <p>Дорогая мамочка! В этот день мы хотим сказать тебе то, что, возможно, говорим слишком редко: <strong>спасибо</strong>. За каждое утро, за каждый тёплый ужин, за бессонные ночи у нашей кроватки и за бесконечную веру в нас.</p>
    <p>Ты — наш дом, наша тихая гавань и наш самый яркий свет. Ты умеешь согреть одним словом, поддержать одним взглядом и рассмешить в самый грустный день. Мы выросли благодаря твоей любви — и продолжаем расти, потому что ты рядом.</p>
    <p>Пусть этот день принесёт тебе столько же тепла, сколько ты даришь нам каждый день. Мы тебя очень любим!</p>
    <p class="sign">С любовью, твоя семья ❤️</p>
  </div>
</section>

<section id="gallery">
  <h2 class="block-title reveal">Моменты, которые мы храним</h2>
  <div class="gallery-wrap reveal">
    <div class="upload-zone" id="uploadZone">
      <p style="margin-bottom: 15px; color: #7a5a66;">Нажми на кнопку ниже и выбери наши 6 фотографий на компьютере</p>
      <input type="file" id="fileInput" multiple accept="image/*" style="display: none;">
      <button class="upload-btn" onclick="document.getElementById('fileInput').click()">Выбрать наши фотографии 📸</button>
    </div>
    <div class="slider" id="slider"></div>
    <div class="slider-nav" id="sliderNav">
      <button onclick="scrollSlider(-1)" aria-label="Назад">‹</button>
      <button onclick="scrollSlider(1)" aria-label="Вперёд">›</button>
    </div>
    <button class="reset-photos" id="resetPhotosBtn" onclick="clearSavedPhotos()">Выбрать другие фото</button>
  </div>
</section>

<section id="love">
  <h2 class="block-title reveal">За что мы тебя любим</h2>
  <div class="love-grid">
    <div class="love-card reveal"><span class="icon">🤗</span><h3>За твои объятия</h3><p>В них всегда спокойно, тепло и ничего не страшно.</p></div>
    <div class="love-card reveal"><span class="icon">🍲</span><h3>За твою заботу</h3><p>За вкусные ужины и умение почувствовать, что нам нужно.</p></div>
    <div class="love-card reveal"><span class="icon">🌟</span><h3>За веру в нас</h3><p>Ты всегда знаешь, что у нас получится, даже когда мы сомневаемся.</p></div>
    <div class="love-card reveal"><span class="icon">😂</span><h3>За твой смех</h3><p>Он заразителен и делает дом по-настоящему живым.</p></div>
    <div class="love-card reveal"><span class="icon">🕊️</span><h3>За твоё терпение</h3><p>За то, что выслушаешь, поймёшь и никогда не осудишь.</p></div>
    <div class="love-card reveal"><span class="icon">💞</span><h3>За то, что ты есть</h3><p>Просто за то, что ты — наша мама. Этого достаточно.</p></div>
  </div>
</section>

<!-- НОВЫЙ БЛОК С СЕРДЕЧКОМ -->
<section class="love-action-section">
  <div class="love-action-inner reveal">
    <h2 class="block-title">Нажми на сердечко</h2>
    <p class="click-hint">Мамочка, у нас для тебя сюрприз!</p>
    
    <button class="heart-btn" onclick="triggerLove()">💖</button>
    
    <div class="love-message" id="loveMessage">
      Спасибо тебе за всё! Ты самая лучшая мама в мире!
    </div>
  </div>
</section>

<footer>
  <div class="love">С любовью, твоя семья ❤️</div>
  <div class="date">29 ноября 2026</div>
</footer>

<script>
// --- МАГИЯ СЕРДЕЧКА ---
function triggerLove() {
  // 1. Показываем надпись
  const msg = document.getElementById('loveMessage');
  msg.classList.add('show');

  // 2. Запускаем падающие сердечки
  const symbols = ['❤️', '💖', '💕', '💗', '💓', '💞', '🌸'];
  const count = 50; // Сколько сердечек упадет

  for (let i = 0; i < count; i++) {
    setTimeout(() => {
      const heart = document.createElement('div');
      heart.className = 'falling-heart';
      heart.textContent = symbols[Math.floor(Math.random() * symbols.length)];
      
      // Случайный размер
      heart.style.fontSize = (20 + Math.random() * 30) + 'px';
      
      // Случайная позиция по горизонтали
      heart.style.left = Math.random() * 100 + 'vw';
      
      // Случайная скорость
      const duration = 2 + Math.random() * 3;
      heart.style.animationDuration = duration + 's';
      
      document.body.appendChild(heart);

      // Удаляем элемент после завершения анимации, чтобы не засорять страницу
      setTimeout(() => {
        heart.remove();
      }, duration * 1000);
    }, i * 80); // Небольшая задержка между сердечками
  }
}

// --- СОХРАНЕНИЕ ФОТО ---
const fileInput = document.getElementById('fileInput');
const slider = document.getElementById('slider');
const sliderNav = document.getElementById('sliderNav');
const uploadZone = document.getElementById('uploadZone');
const resetPhotosBtn = document.getElementById('resetPhotosBtn');
const captions = [
  "Ты самая красивая и стильная мама на свете!",
  "Спасибо, что всегда рядом и поддерживаешь нас.",
  "Твоя улыбка освещает всё вокруг ярче любого солнца.",
  "С тобой даже обычный день превращается в праздник.",
  "Спасибо за твое тепло и заботу, которую ты даришь без остатка.",
  "Ты — наше самое большое сокровище и наш дом."
];

function renderPhotos(images) {
  slider.innerHTML = '';
  images.forEach((src, index) => {
    const card = document.createElement('div');
    card.className = 'photo-card';
    const captionText = captions[index] || "Любимой мамочке!";
    card.innerHTML = `
      <div class="img-holder"><img src="${src}" alt="Мама"></div>
      <div class="caption">${captionText}</div>
    `;
    slider.appendChild(card);
  });
  uploadZone.style.display = 'none';
  slider.classList.add('active');
  sliderNav.style.display = 'flex';
  resetPhotosBtn.style.display = 'block';
}

window.addEventListener('DOMContentLoaded', () => {
  const savedPhotos = localStorage.getItem('mama_photos');
  if (savedPhotos) {
    renderPhotos(JSON.parse(savedPhotos));
  }
});

fileInput.addEventListener('change', function(e) {
  const files = Array.from(e.target.files).slice(0, 6);
  if (files.length === 0) return;
  let base64Images = [];
  let loadedCount = 0;

  files.forEach((file, index) => {
    const reader = new FileReader();
    reader.onload = function(event) {
      base64Images.push(event.target.result);
      loadedCount++;
      if (loadedCount === files.length) {
        renderPhotos(base64Images);
        try {
          localStorage.setItem('mama_photos', JSON.stringify(base64Images));
        } catch (e) {
          alert("Фотографии слишком большие для сохранения. Попробуйте выбрать фото меньшего размера.");
        }
      }
    };
    reader.readAsDataURL(file);
  });
});

function clearSavedPhotos() {
  if(confirm("Вы уверены, что хотите удалить эти фото и выбрать другие?")) {
    localStorage.removeItem('mama_photos');
    slider.innerHTML = '';
    slider.classList.remove('active');
    sliderNav.style.display = 'none';
    resetPhotosBtn.style.display = 'none';
    uploadZone.style.display = 'block';
    fileInput.value = ''; 
  }
}

function scrollSlider(dir){
  const card = slider.querySelector('.photo-card');
  const step = card ? card.offsetWidth + 26 : 320;
  slider.scrollBy({left: dir*step, behavior:'smooth'});
}

// --- ФОНОВЫЕ АНИМАЦИИ ---
(function makeFalling(){
  const hero = document.querySelector('.hero');
  const symbols = ['❤️','💖','🌸','🌷','💕','✿','❀','💗'];
  for(let i=0;i<22;i++){
    const el = document.createElement('span');
    el.className = 'falling';
    el.textContent = symbols[Math.floor(Math.random()*symbols.length)];
    el.style.left = Math.random()*100 + '%';
    el.style.fontSize = (16 + Math.random()*22) + 'px';
    const dur = 7 + Math.random()*9;
    el.style.animationDuration = dur + 's';
    el.style.animationDelay = (-Math.random()*dur) + 's';
    hero.appendChild(el);
  }
})();

const observer = new IntersectionObserver(entries=>{
  entries.forEach(e=>{
    if(e.isIntersecting){ e.target.classList.add('visible'); observer.unobserve(e.target); }
  });
},{threshold:.15});
document.querySelectorAll('.reveal').forEach(el=>observer.observe(el));
</script>
</body>
</html>
