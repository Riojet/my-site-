# my-site-
<!doctype html>
<html lang="uk">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Стоматологія "WhiteCare" — Демо</title>
<style>
  :root{
    --bg:#f6fbff; --card:#ffffff; --accent1:#0ea5a4; --accent2:#60a5fa; --muted:#6b7280;
    --glass: rgba(255,255,255,0.6);
  }
  *{box-sizing:border-box}
  body{margin:0;font-family:Inter,ui-sans-serif,system-ui,-apple-system,"Segoe UI",Roboto,"Helvetica Neue",Arial; background:linear-gradient(180deg,var(--bg),#eef6ff); color:#0f172a; -webkit-font-smoothing:antialiased; -moz-osx-font-smoothing:grayscale;}
  .container{max-width:1100px;margin:0 auto;padding:28px;}
  header{display:flex;align-items:center;justify-content:space-between;padding:14px 0;}
  .brand{display:flex;gap:12px;align-items:center}
  .logo{width:56px;height:56px;border-radius:12px;background:linear-gradient(135deg,var(--accent2),var(--accent1));display:flex;align-items:center;justify-content:center;color:white;font-weight:700;font-size:20px;box-shadow:0 6px 18px rgba(10,10,25,0.08);}
  nav a{margin-left:18px;color:var(--muted);text-decoration:none;font-weight:600}
  .hero{display:grid;grid-template-columns:1fr 420px;gap:30px;align-items:center;padding:36px 0;}
  .hero-card{background:linear-gradient(90deg, rgba(255,255,255,0.6), rgba(255,255,255,0.45)); border-radius:18px;padding:28px;box-shadow:0 10px 30px rgba(10,10,25,0.06);backdrop-filter:blur(6px)}
  h1{margin:0 0 12px;font-size:34px;line-height:1.05}
  p.lead{margin:0;color:var(--muted);font-size:16px}
  .cta{margin-top:18px;display:flex;gap:12px}
  .btn{background:var(--accent1);color:white;padding:12px 16px;border-radius:10px;border:0;font-weight:700;cursor:pointer;box-shadow:0 8px 20px rgba(14,165,164,0.18)}
  .btn.alt{background:transparent;border:2px solid rgba(14,165,164,0.12);color:var(--accent1);font-weight:700}
  .stats{display:flex;gap:12px;margin-top:18px}
  .stat{background:linear-gradient(180deg,#fff, #f8fdff);padding:10px 12px;border-radius:10px;font-weight:700;box-shadow:0 6px 18px rgba(10,10,25,0.04)}
  .card-image{padding:18px;border-radius:12px;background:linear-gradient(180deg,#eef9f9,#fff);display:flex;flex-direction:column;gap:10px;align-items:center;justify-content:center;height:100%}
  .person{width:120px;height:120px;border-radius:16px;background:linear-gradient(135deg,#fff,#f1f9ff);display:flex;align-items:center;justify-content:center;font-size:48px;color:var(--accent2);}
  section.services{display:grid;grid-template-columns:repeat(3,1fr);gap:18px;margin-top:28px}
  .service{background:var(--card);border-radius:12px;padding:18px;box-shadow:0 6px 20px rgba(12,16,50,0.04)}
  .service h4{margin:8px 0;color:#07323b}
  .services-grid{display:grid;grid-template-columns:1fr 1fr;gap:18px}
  .cases{display:flex;gap:14px;margin-top:20px}
  .case{flex:1;background:linear-gradient(180deg,#fff,#f8fdff);padding:12px;border-radius:12px}
  .price-list{margin-top:14px;background:linear-gradient(180deg,#fff,#f8fdff);padding:12px;border-radius:12px}
  .testimonials{margin-top:22px;display:grid;grid-template-columns:repeat(3,1fr);gap:12px}
  footer{margin-top:40px;padding:20px 0;color:var(--muted);display:flex;justify-content:space-between;align-items:center}
  .small{font-size:13px;color:var(--muted)}
  /* responsive */
  @media(max-width:980px){
    .hero{grid-template-columns:1fr; padding-bottom:8px}
    section.services{grid-template-columns:1fr 1fr}
    .testimonials{grid-template-columns:1fr}
    nav a{display:none}
  }
  @media(max-width:520px){
    .services-grid{grid-template-columns:1fr}
    .brand .logo{width:48px;height:48px}
    h1{font-size:26px}
  }
  /* simple animations */
  .fade-in{opacity:0;transform:translateY(6px);animation:fadeIn 0.6s ease forwards}
  @keyframes fadeIn{to{opacity:1;transform:none}}
  .pill{display:inline-flex;gap:8px;align-items:center;padding:6px 10px;border-radius:999px;background:linear-gradient(90deg,#e6fbfa,#f0f8ff);font-weight:700;color:var(--accent1)}
  .badge{font-size:12px;color:var(--muted)}
  .contact-bar{display:flex;gap:10px;align-items:center;margin-top:12px}
  .phone{font-weight:800;color:#042f2f}
</style>
<style>
/* Друкований ефект заголовків */
/* .typing {
  overflow: hidden;
  white-space: nowrap;
  border-right: 3px solid var(--accent1);
  animation: typing 3s steps(40, end), blink 0.6s step-end infinite;
}

@keyframes typing {
  from { width: 0 }
  to { width: 100% }
}

@keyframes blink {
  50% { border-color: transparent }
}

/* Плавна поява (fade-in) */
.fade-in {
  opacity: 0;
  transform: translateY(20px);
  transition: all 0.8s ease;
}

.fade-in.show {
  opacity: 1;
  transform: translateY(0);
} */

/* Паралакс для кнопок */
.btn {
  position: relative;
  overflow: hidden;
  transition: transform 0.2s ease;
}

.btn:hover {
  transform: translateY(-3px) scale(1.03);
  box-shadow: 0 12px 24px rgba(14,165,164,0.25);
}
</style>

<script>
// Ефект друку для заголовка
document.addEventListener("DOMContentLoaded", function(){
  const h1 = document.querySelector("h1");
  const text = h1.textContent;
  h1.textContent = "";
  h1.classList.add("typing");
  let i = 0;
  function type() {
    if (i < text.length) {
      h1.textContent += text.charAt(i);
      i++;
      setTimeout(type, 50);
    }
  }
  type();
});

// Плавна поява блоків
const observer = new IntersectionObserver(entries => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.classList.add("show");
    }
  });
}, { threshold: 0.1 });

document.querySelectorAll(".fade-in").forEach(el => observer.observe(el));

// Паралакс кнопок при русі миші
document.querySelectorAll(".btn").forEach(btn => {
  btn.addEventListener("mousemove", e => {
    const rect = btn.getBoundingClientRect();
    const x = e.clientX - rect.left - rect.width / 2;
    const y = e.clientY - rect.top - rect.height / 2;
    btn.style.transform = `translate(${x * 0.05}px, ${y * 0.05}px) scale(1.03)`;
  });
  btn.addEventListener("mouseleave", () => {
    btn.style.transform = "translate(0,0) scale(1)";
  });
});
</script>

</head>
<body>
<div class="container">
  <header>
    <div class="brand">
      <div class="logo">WC</div>
      <div>
        <div style="font-weight:800">WhiteCare</div>
        <div class="small">Стоматологія. Демонстраційний сайт</div>
      </div>
    </div>
    <nav>
      <a href="#services">Послуги</a>
      <a href="#cases">Кейси</a>
      <a href="#reviews">Відгуки</a>
      <a href="#contact">Контакти</a>
    </nav>
  </header>

  <main>
    <section class="hero">
      <div class="hero-card fade-in">
        <div class="pill">Пропозиція: 15–30 заявок / міс</div>
        <h1>Сучасна стоматологія у <span style="color:var(--accent1)">[Твій Місто]</span> — без болю і страху</h1>
        <p class="lead">Комплексні послуги: лікування, імпланти, протезування та естетична стоматологія. Ми не просто робимо зуби — ми повертаємо впевненість у посмішці.</p>
        <div class="cta">
          <button class="btn" onclick="openModal()">Записатися на консультацію</button>
          <button class="btn alt" onclick="showAudit()">Отримати безкоштовний аудит</button>
        </div>
        <div class="stats">
          <div class="stat">10+ років досвіду</div>
          <div class="stat">9.6 рейтинг</div>
          <div class="stat">Гарантія на роботи</div>
        </div>
        <div class="contact-bar">
          <div class="phone">+38 (0XX) XXX-XX-XX</div>
          <div class="badge">Працюємо щодня 9:00–20:00</div>
        </div>
      </div>

      <div class="card-image fade-in" style="min-height:320px">
        <div class="person">🦷</div>
        <div style="text-align:center">
          <div style="font-weight:800;font-size:18px;margin-top:6px">Лікар: Олексій Іванов</div>
          <div class="small">Стоматолог-імплантолог, 12 років досвіду</div>
        </div>
        <div style="margin-top:14px;font-size:14px;color:var(--muted);text-align:center">Показове демо — адаптуй під бренд клієнта. Це покроковий сайт, який продає консультації та лікування.</div>
      </div>
    </section>

    <section id="services" class="services fade-in">
      <div class="service">
        <h4>Імплантація</h4>
        <p class="small">Сучасні імпланти з гарантією, відновлення зубів будь-якої складності.</p>
      </div>
      <div class="service">
        <h4>Відбілювання та естетика</h4>
        <p class="small">Професійні методи відбілювання, вініри та художня реставрація.</p>
      </div>
      <div class="service">
        <h4>Лікування карієсу</h4>
        <p class="small">Швидко, без болю, з гарантією на матеріали.</p>
      </div>
    </section>

    <div class="services-grid fade-in">
      <div class="case">
        <h3 id="cases">Кейси: До / Після</h3>
        <div style="display:flex;gap:10px;margin-top:10px">
          <div style="flex:1">
            <img alt="case" style="width:100%;border-radius:10px" src="data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='600' height='360'><rect rx='12' width='100%' height='100%' fill='%23e6f9f9'/><text x='50%' y='50%' font-size='20' text-anchor='middle' fill='%23072e2e' font-family='Arial'>Фото кейсу (до)</text></svg>" />
            <div class="small" style="margin-top:8px">Відновлення переднього зуба за 2 тижні</div>
          </div>
          <div style="flex:1">
            <img alt="case" style="width:100%;border-radius:10px" src="data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='600' height='360'><rect rx='12' width='100%' height='100%' fill='%23fff7e6'/><text x='50%' y='50%' font-size='20' text-anchor='middle' fill='%23423a00' font-family='Arial'>Фото кейсу (після)</text></svg>" />
            <div class="small" style="margin-top:8px">Імплант + коронка — природний вигляд</div>
          </div>
        </div>

        <div class="price-list">
          <strong>Ціни (демо):</strong>
          <ul style="margin:8px 0 0 18px;color:var(--muted)">
            <li>Лікування карієсу — від 600 грн</li>
            <li>Видалення зуба — від 800 грн</li>
            <li>Імплантація — від 8000 грн</li>
            <li>Відбілювання — від 1500 грн</li>
          </ul>
        </div>
      </div>

      <div class="case">
        <h3 id="reviews">Відгуки пацієнтів</h3>
        <div class="testimonials">
          <div style="padding:12px;border-radius:10px;background:linear-gradient(180deg,#fff,#f8fdff)">
            <div style="font-weight:800">Марія</div>
            <div class="small">"Ніколи не бачила такої турботи. Лікар дуже уважний."</div>
          </div>
          <div style="padding:12px;border-radius:10px;background:linear-gradient(180deg,#fff,#f8fdff)">
            <div style="font-weight:800">Олександр</div>
            <div class="small">"Прийшов з сильним болем — через день усе було вирішено."</div>
          </div>
          <div style="padding:12px;border-radius:10px;background:linear-gradient(180deg,#fff,#f8fdff)">
            <div style="font-weight:800">Ірина</div>
            <div class="small">"Супер обслуговування і приємна атмосфера."</div>
          </div>
        </div>

        <div style="margin-top:12px">
          <strong>Гарантія:</strong> матеріали сертифіковані, післямонтажна підтримка до 12 місяців.
        </div>
      </div>
    </div>

    <section id="contact" style="margin-top:26px">
      <div style="display:flex;gap:18px;align-items:center;flex-wrap:wrap">
        <div style="flex:1;min-width:260px">
          <h3>Записатися на консультацію</h3>
          <p class="small">Залиште контакт, і ми зателефонуємо для уточнення.</p>
          <form onsubmit="submitForm(event)" style="display:flex;flex-direction:column;gap:10px;max-width:420px">
            <input required placeholder="Ім'я" id="nm" style="padding:10px;border-radius:8px;border:1px solid #e6eef4"/>
            <input required placeholder="Телефон" id="ph" style="padding:10px;border-radius:8px;border:1px solid #e6eef4"/>
            <textarea placeholder="Коротко про проблему (необов'язково)" id="msg" style="padding:10px;border-radius:8px;border:1px solid #e6eef4"></textarea>
            <button class="btn" type="submit">Надіслати</button>
            <div id="sent" style="display:none;color:green;font-weight:700;margin-top:6px">Дякуємо! Ми зателефонуємо найближчим часом.</div>
          </form>
        </div>
        <div style="min-width:220px">
          <div style="background:linear-gradient(180deg,#fff,#f8fdff);padding:12px;border-radius:10px">
            <div style="font-weight:800">Контакти</div>
            <div class="small" style="margin-top:6px">Адреса: вул. Демонстраційна, 12, [Твій Місто]</div>
            <div class="small">Телефон: +38 (0XX) XXX-XX-XX</div>
            <div style="margin-top:10px"><iframe style="border:0;width:100%;height:160px;border-radius:8px" srcdoc="<style>html,body{height:100%;margin:0}</style><div style='height:100%;display:flex;align-items:center;justify-content:center;background:#eef9ff;border-radius:8px'>Карта (демо)</div>"></iframe></div>
          </div>
        </div>
      </div>
    </section>

    <footer>
      <div class="small">© WhiteCare — демонстраційний сайт. Адаптуй та використовуй для презентацій.</div>
      <div class="small">Зроблено для демо • Твій розробник</div>
    </footer>
  </main>
</div>

<!-- modal and scripts -->
<div id="modal" style="position:fixed;inset:0;display:none;align-items:center;justify-content:center;background:rgba(6,8,12,0.45)">
  <div style="width:420px;background:white;padding:18px;border-radius:12px;box-shadow:0 30px 60px rgba(10,10,40,0.35)">
    <h3 style="margin:0 0 8px">Запис на консультацію</h3>
    <p class="small" style="margin:0 0 12px">Залиште номер — ми передзвонимо і підберемо зручний час.</p>
    <input id="mname" placeholder="Ім'я" style="width:100%;padding:10px;border-radius:8px;margin-bottom:8px;border:1px solid #e6eef4"/>
    <input id="mphone" placeholder="Телефон" style="width:100%;padding:10px;border-radius:8px;border:1px solid #e6eef4"/>
    <div style="display:flex;gap:10px;margin-top:10px;justify-content:flex-end">
      <button onclick="closeModal()" class="btn alt">Закрити</button>
      <button onclick="sendModal()" class="btn">Надіслати</button>
    </div>
  </div>
</div>

<script>
function openModal(){document.getElementById('modal').style.display='flex'}
function closeModal(){document.getElementById('modal').style.display='none'}
function sendModal(){document.getElementById('modal').style.display='none';alert('Дякуємо! Ми отримаємо ваші дані і зателефонуємо.')}
function showAudit(){alert('Можу підготувати короткий аудит сайту — напишіть, кому відправити')}
function submitForm(e){e.preventDefault();document.getElementById('sent').style.display='block'; setTimeout(()=>{document.getElementById('sent').style.display='none'},4500)}
</script>
</body>
</html>
