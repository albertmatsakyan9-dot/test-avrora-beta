<html lang="ru">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Тепло на Авроре — демо-версия</title>
<meta name="description" content="Кофейня с завтраками, пастой и боулами в Краснодаре. Dog-friendly, настольные игры, кофе с собой, доставка.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Unbounded:wght@500;700&family=Onest:wght@400;500;600&display=swap" rel="stylesheet">
<style>
:root{
  --bg:#FFF8F4; --ink:#3B2A47; --muted:#7C6A84; --line:#F2DCD7; --panel:#FDEBE5;
  --accent:#C4527A; --h-on-dark:#F9C4A8; --hero-ink:#3B2A47;
  color-scheme:light;
  box-sizing:border-box;
  padding-top:env(safe-area-inset-top,0px); padding-bottom:env(safe-area-inset-bottom,0px);
}
@media (prefers-color-scheme:dark){
  :root:not([data-theme="light"]){
    --bg:#241A2E; --ink:#FBEAE4; --muted:#BBA6BF; --line:#46385A; --panel:#2F2339;
    --accent:#F29BB5; --h-on-dark:#B8456C; color-scheme:dark;
  }
}
:root[data-theme="dark"]{
  --bg:#241A2E; --ink:#FBEAE4; --muted:#BBA6BF; --line:#46385A; --panel:#2F2339;
  --accent:#F29BB5; --h-on-dark:#B8456C; color-scheme:dark;
}
*,*::before,*::after{box-sizing:inherit}
html{scroll-padding-top:env(safe-area-inset-top,0px);scroll-behavior:smooth}
body{margin:0;background:var(--bg);color:var(--ink);font:400 17px/1.6 Onest,system-ui,-apple-system,"Segoe UI",Roboto,sans-serif}
a{color:inherit}
a:focus-visible{outline:3px solid var(--accent);outline-offset:3px;border-radius:4px}
.wrap{max-width:1040px;margin:0 auto;padding:0 22px}
h1,h2,h3{font-family:Unbounded,"Arial Rounded MT Bold",system-ui,sans-serif;line-height:1.1;margin:0}

/* hero */
.hero{position:relative;overflow:hidden;background:radial-gradient(48% 52% at 0% 100%,#7689B4 0%,rgba(118,137,180,0) 100%),radial-gradient(60% 65% at 38% 48%,#ED8FAA 0%,rgba(237,143,170,0) 100%),radial-gradient(65% 65% at 100% 0%,#FFD2C2 0%,rgba(255,210,194,0) 100%),#F8BCA2;color:var(--hero-ink);padding:28px 0 64px}
.hero h1{margin:clamp(36px,8vw,80px) 0 0;line-height:1;position:relative;z-index:1;display:inline-block;text-align:center;font-weight:400}
.logo{display:block;width:min(86vw,720px);height:auto;fill:#fff;filter:drop-shadow(0 3px 18px rgba(120,60,110,.22))}
.brand .sub{display:block;font:400 clamp(.95rem,2.6vw,1.4rem)/1 Onest,system-ui,sans-serif;letter-spacing:.45em;color:#fff;margin-top:clamp(14px,3vw,26px);padding-left:.45em;text-shadow:0 1px 10px rgba(120,60,110,.3)}
.cta .btn.alt{background:rgba(255,255,255,.55);border-color:transparent}
.nav{display:flex;justify-content:space-between;align-items:center;gap:16px;font-weight:600;position:relative;z-index:1}
.nav a{text-decoration:none}
.nav nav{display:flex;gap:20px;font-size:15px}
.hero p.lead{max-width:34em;font-size:1.1rem;margin:22px 0 0;position:relative;z-index:1}
.status{display:inline-flex;align-items:center;gap:10px;margin-top:28px;background:var(--hero-ink);color:#FBF7F0;padding:10px 18px;border-radius:999px;font-weight:600;font-size:15px;position:relative;z-index:1}
.dot{width:10px;height:10px;border-radius:50%;background:#7BE08E}
.status.closed .dot{background:#F08AA3}

section{padding:64px 0}
h2{font-size:clamp(1.6rem,4.5vw,2.4rem);margin-bottom:24px}

/* about */
.about{display:grid;gap:36px;grid-template-columns:1fr}
.facts{list-style:none;margin:0;padding:0;display:grid;gap:0}
.facts li{padding:14px 0;border-top:1px solid var(--line)}
.facts li:last-child{border-bottom:1px solid var(--line)}
.facts b{font-weight:600}
.facts span{color:var(--muted)}
@media(min-width:800px){.about{grid-template-columns:1.1fr 1fr;gap:64px}}

/* points */
.points{background:var(--panel)}
.pgrid{display:grid;gap:22px;grid-template-columns:1fr}
.pgrid{max-width:560px}
.point{background:var(--bg);border-radius:22px;padding:30px;border:1px solid var(--line)}
.point h3{font-size:1.35rem;margin-bottom:6px}
.point .place{color:var(--muted);margin:0 0 18px}
.point dl{margin:0;display:grid;grid-template-columns:auto 1fr;gap:6px 18px}
.point dt{color:var(--muted)}
.point dd{margin:0}
.point.todo{border-style:dashed}
.btn{display:inline-block;margin-top:22px;padding:12px 22px;border-radius:999px;background:var(--ink);color:var(--bg);font-weight:600;text-decoration:none}
.btn:hover{background:var(--accent);color:var(--bg)}
.cta{display:flex;flex-wrap:wrap;gap:12px;margin-top:22px;position:relative;z-index:1}
.cta .btn,.order .btn{margin-top:0}
.btn.alt{background:transparent;color:inherit;border:2px solid currentColor;padding:10px 20px}
.btn.alt:hover{background:var(--ink);color:var(--bg);border-color:var(--ink)}
.mgrid{display:grid;gap:40px;grid-template-columns:1fr}
@media(min-width:800px){.mgrid{grid-template-columns:1fr 1fr;gap:56px}}
.mgrid h3{font-size:1.05rem;margin-bottom:14px}
.mgrid .menu{gap:10px}
.order{display:flex;flex-wrap:wrap;gap:12px;margin-top:32px}

/* menu */
.menu{display:grid;gap:12px}
.row{display:flex;gap:14px;align-items:baseline}
.row i{flex:1;border-bottom:2px dotted var(--line);transform:translateY(-4px)}
.row strong{font-family:Unbounded,system-ui,sans-serif;font-weight:500;white-space:nowrap}
.note{color:var(--muted);margin-top:18px;max-width:38em}
.tags{display:flex;flex-wrap:wrap;gap:10px;margin:28px 0 0;padding:0;list-style:none}
.tags li{border:1.5px solid var(--ink);border-radius:999px;padding:6px 16px;font-weight:500;font-size:15px}

/* contacts */
.contacts{background:var(--ink);color:var(--bg)}
.contacts h2{color:var(--h-on-dark)}
.cgrid{display:grid;gap:28px;grid-template-columns:1fr}
@media(min-width:800px){.cgrid{grid-template-columns:repeat(3,1fr)}}
.cgrid h3{font-size:1rem;color:var(--h-on-dark);margin-bottom:8px}
.cgrid p{margin:0}
.cgrid a{text-underline-offset:4px}
footer{padding:24px 0 30px;text-align:center;font-size:14px;color:var(--muted)}
@media(prefers-reduced-motion:reduce){html{scroll-behavior:auto}}
.wm{position:fixed;inset:0;z-index:9999;pointer-events:none;background:url("data:image/svg+xml,%3Csvg%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%20width%3D%22360%22%20height%3D%22220%22%3E%3Ctext%20x%3D%22180%22%20y%3D%22120%22%20text-anchor%3D%22middle%22%20transform%3D%22rotate%28-25%20180%20120%29%22%20font-family%3D%22Arial%2CHelvetica%2Csans-serif%22%20font-weight%3D%22700%22%20font-size%3D%2230%22%20letter-spacing%3D%223%22%20fill%3D%22%238A7A90%22%20fill-opacity%3D%220.30%22%20stroke%3D%22%23FFFFFF%22%20stroke-opacity%3D%220.35%22%20stroke-width%3D%221%22%3E%D0%94%D0%95%D0%9C%D0%9E-%D0%92%D0%95%D0%A0%D0%A1%D0%98%D0%AF%3C%2Ftext%3E%3C%2Fsvg%3E") repeat}
</style>
</head>
<body>

<header class="hero">
  <div class="wrap">
    <div class="nav">
      <a href="#top">Тепло на Авроре</a>
      <nav aria-label="Разделы">
        <a href="#points">Точки</a>
        <a href="#menu">Меню</a>
        <a href="#contacts">Контакты</a>
      </nav>
    </div>
    <h1 id="top" class="brand"><svg class="logo" viewBox="0 0 1542 314" role="img" aria-label="Тепло"><path fill-rule="evenodd" d="M12 172Q8 183 8 189Q8 195 9 197Q11 200 20 201Q29 202 31 200Q34 198 40 184Q47 171 51 166Q56 162 62 159Q68 156 72 156Q77 156 79 158Q82 160 83 188Q85 217 84 254Q84 292 88 297Q93 302 100 302Q107 302 111 298Q116 295 116 249Q116 203 119 193Q122 184 130 173Q138 163 150 158Q163 153 173 153Q183 153 190 155Q198 157 203 160Q209 163 214 168Q219 174 224 188Q229 202 229 248Q230 294 231 297Q233 300 237 301Q242 303 249 302Q256 302 259 298Q262 295 262 249Q263 204 266 194Q270 184 279 173Q289 163 303 157Q318 152 330 154Q343 156 353 162Q364 169 369 178Q375 187 377 211Q379 236 384 250Q390 264 401 276Q412 288 421 292Q430 297 440 299Q451 302 466 301Q482 300 505 292Q528 284 532 284Q537 284 551 291Q565 298 578 301Q591 305 607 305Q624 306 639 303Q654 301 664 296Q675 291 687 282Q700 274 722 249Q745 224 748 228Q752 232 752 263Q753 294 756 297Q760 301 767 301Q774 301 776 299Q779 298 780 294Q782 290 782 252Q782 214 785 200Q788 187 797 175Q806 164 812 160Q818 157 827 154Q836 152 849 154Q863 157 868 160Q874 164 881 172Q889 181 893 193Q897 206 898 242Q900 279 905 286Q910 294 917 298Q925 302 934 302Q943 302 959 296Q976 290 985 283Q994 277 999 278Q1004 279 1016 287Q1029 295 1040 298Q1051 302 1065 301Q1079 301 1095 295Q1111 289 1124 276Q1137 264 1142 254Q1147 245 1149 236Q1152 227 1152 214Q1153 202 1156 192Q1160 183 1168 174Q1176 166 1186 161Q1197 157 1200 157Q1204 158 1207 162Q1210 166 1210 191Q1210 217 1212 227Q1214 238 1219 249Q1224 260 1238 274Q1252 289 1269 295Q1286 301 1304 300Q1322 300 1345 287Q1368 274 1371 274Q1374 275 1387 284Q1400 293 1410 297Q1421 301 1439 301Q1457 302 1465 300Q1473 298 1487 290Q1501 282 1511 270Q1521 258 1526 246Q1531 235 1532 223Q1534 211 1532 198Q1530 185 1523 171Q1516 158 1502 145Q1489 133 1473 127Q1458 122 1439 122Q1421 123 1407 128Q1394 134 1387 139Q1381 144 1374 152Q1367 161 1360 174Q1354 187 1352 209Q1350 232 1347 239Q1345 247 1335 256Q1326 265 1317 268Q1308 271 1298 269Q1288 267 1277 262Q1267 258 1259 248Q1251 239 1247 226Q1244 213 1244 174Q1244 135 1242 130Q1240 125 1234 123Q1228 121 1209 122Q1191 123 1179 127Q1167 132 1160 136Q1154 141 1147 148Q1140 155 1133 166Q1126 178 1123 188Q1120 199 1119 211Q1118 224 1115 232Q1112 240 1104 249Q1096 258 1084 263Q1073 268 1062 268Q1051 268 1043 265Q1035 262 1027 255Q1020 248 1014 236Q1008 224 1000 223Q992 222 988 224Q984 227 980 235Q977 244 969 253Q961 263 953 266Q946 270 941 269Q936 269 933 265Q931 262 930 229Q930 196 925 182Q920 169 905 152Q890 135 881 131Q872 127 858 124Q844 121 832 122Q820 123 806 128Q793 133 789 132Q785 132 780 127Q775 123 768 123Q762 123 759 124Q756 126 752 141Q748 156 743 165Q739 175 722 201Q705 227 686 244Q668 262 648 270Q628 278 608 277Q589 276 582 273Q576 270 574 268Q572 266 572 263Q572 261 608 228Q644 195 658 178Q672 162 673 158Q674 154 671 149Q669 145 659 137Q649 129 631 122Q613 116 602 115Q591 115 578 117Q566 120 556 125Q546 130 536 138Q527 147 519 160Q511 173 508 183Q505 193 504 205Q504 218 507 236Q510 255 504 259Q498 264 483 268Q469 272 455 270Q442 269 431 261Q420 253 414 239Q409 226 407 205Q405 185 400 174Q395 163 381 149Q368 135 352 128Q336 122 328 121Q320 121 305 123Q291 126 282 130Q274 134 261 143Q249 153 245 152Q242 152 228 141Q214 131 202 126Q190 122 174 122Q158 122 142 127Q127 133 124 133Q122 133 113 127Q105 122 88 122Q72 123 64 125Q57 127 46 133Q36 139 26 150Q17 161 12 172ZM1415 163Q1426 157 1437 156Q1448 156 1461 160Q1475 165 1481 170Q1487 176 1492 184Q1497 193 1498 204Q1500 215 1496 227Q1493 239 1484 248Q1476 258 1466 262Q1457 267 1443 267Q1430 268 1419 263Q1409 258 1403 252Q1397 246 1392 236Q1387 226 1386 215Q1386 204 1389 193Q1393 183 1399 176Q1405 169 1415 163ZM624 150Q630 154 630 158Q631 162 629 165Q627 169 605 191Q583 213 568 223Q553 234 548 234Q544 235 541 232Q538 230 535 222Q533 214 534 202Q535 191 538 183Q542 175 549 167Q556 159 563 154Q571 149 581 146Q592 143 605 144Q618 146 624 150ZM333 40Q334 37 326 29Q319 21 301 14Q284 8 266 10Q248 13 227 23Q207 34 193 34Q180 34 168 28Q156 22 150 23Q145 24 140 29Q136 34 136 38Q137 42 140 45Q144 49 153 54Q163 60 172 63Q181 66 199 64Q217 63 240 51Q264 39 276 39Q288 40 299 46Q311 52 315 52Q320 53 326 48Q332 44 333 40Z"/></svg><span class="sub">на авроре</span></h1>
    <p class="lead">Кофейня с завтраками, пастой и боулами. Приходите с книгой, настольной игрой или собакой. Рейтинг 4,9 по 876 оценкам на Яндекс Картах.</p>
    <div class="status" id="status" role="status"><span class="dot"></span><span id="status-text">Ежедневно до 22:00</span></div>
    <div class="cta">
      <a class="btn" href="https://eda.yandex.ru/" target="_blank" rel="noopener">Заказать через Яндекс Еду</a>
      <a class="btn alt" href="#menu">Смотреть меню</a>
    </div>
  </div>
</header>

<main>
<section class="about" style="display:block">
  <div class="wrap about">
    <div>
      <h2>Кофе, еда и место, где не хочется уходить</h2>
      <p>Авторские напитки, домашняя кухня и оригинальная концепция «собери свою пасту». Завтраки, супы, салаты, боулы и постное меню. Играет ретро, джаз и рок-н-ролл.</p>
      <p>Всё можно взять с собой или заказать с доставкой через Яндекс Еду и Delivery Club.</p>
    </div>
    <ul class="facts">
      <li><b>Можно с питомцами</b><br><span>Принимаем гостей с любыми животными</span></li>
      <li><b>Настольные игры</b><br><span>Берите с полки и играйте за столиком</span></li>
      <li><b>Wi-Fi и розетки</b><br><span>Удобно поработать с ноутбуком</span></li>
      <li><b>Кофе, чай и вода с собой</b><br><span>Заказ можно сделать заранее</span></li>
      <li><b>Подарочные сертификаты и бонусы</b><br><span>Для друзей и для постоянных гостей</span></li>
    </ul>
  </div>
</section>

<section class="points" id="points">
  <div class="wrap">
    <h2>Где нас найти</h2>
    <div class="pgrid">
      <article class="point">
        <h3>Красная, 204/1</h3>
        <p class="place">Напротив кинотеатра «Аврора»</p>
        <dl>
          <dt>Пн–пт</dt><dd>8:00–22:00</dd>
          <dt>Сб–вс</dt><dd>9:00–22:00</dd>
          <dt>Телефон</dt><dd><a href="tel:+79673106651">+7 (967) 310-66-51</a></dd>
        </dl>
        <a class="btn" href="https://yandex.ru/maps/-/CXgpARIw" target="_blank" rel="noopener">Маршрут на Яндекс Картах</a>
      </article>
    </div>
  </div>
</section>

<section id="menu">
  <div class="wrap">
    <h2>Меню</h2>
    <div class="mgrid">
      <div>
        <h3>Завтраки</h3>
        <div class="menu">
          <div class="row"><span>Шакшука сливочная со шпинатом</span><i></i><strong>340 ₽</strong></div>
          <div class="row"><span>Яичница из трёх яиц</span><i></i><strong>310 ₽</strong></div>
        </div>
        <h3 style="margin-top:32px">Салаты и сэндвичи</h3>
        <div class="menu">
          <div class="row"><span>Цезарь с курицей</span><i></i><strong>270 ₽</strong></div>
          <div class="row"><span>Сэндвич «Итальянец»</span><i></i><strong>380 ₽</strong></div>
        </div>
        <h3 style="margin-top:32px">Паста</h3>
        <div class="menu">
          <div class="row"><span>Карбонара</span><i></i><strong>470 ₽</strong></div>
          <div class="row"><span>С белыми грибами и вялеными томатами</span><i></i><strong>490 ₽</strong></div>
          <div class="row"><span>С тофу и овощами в соусе терияки</span><i></i><strong>490 ₽</strong></div>
        </div>
      </div>
      <div>
        <h3>Кофе и напитки</h3>
        <div class="menu">
          <div class="row"><span>Фильтр-кофе</span><i></i><strong>250 ₽</strong></div>
          <div class="row"><span>Айс-латте</span><i></i><strong>300 ₽</strong></div>
          <div class="row"><span>Эспрессо-тоник</span><i></i><strong>350 ₽</strong></div>
          <div class="row"><span>Кофе бамбл</span><i></i><strong>350 ₽</strong></div>
          <div class="row"><span>Матча-тоник</span><i></i><strong>350 ₽</strong></div>
          <div class="row"><span>Лимонад «Смородина-лаванда»</span><i></i><strong>300 ₽</strong></div>
          <div class="row"><span>Лимонад «Апельсин-розмарин»</span><i></i><strong>300 ₽</strong></div>
          <div class="row"><span>Лимонад «Классика»</span><i></i><strong>250 ₽</strong></div>
        </div>
        <h3 style="margin-top:32px">Десерты</h3>
        <div class="menu">
          <div class="row"><span>Чизкейк</span><i></i><strong>250 ₽</strong></div>
          <div class="row"><span>Тирамису</span><i></i><strong>250 ₽</strong></div>
          <div class="row"><span>Торт «Наполеон»</span><i></i><strong>210 ₽</strong></div>
        </div>
      </div>
    </div>
    <p class="note">Цены взяты из Яндекс Еды, Delivery Club и Яндекс Карт, меню меняется по сезонам. Пасту можно собрать самому: выбрать макароны, соус и добавки. Полное и свежее меню смотрите по кнопкам.</p>
    <div class="order">
      <a class="btn" href="https://eda.yandex.ru/" target="_blank" rel="noopener">Заказать через Яндекс Еду</a>
      <a class="btn alt" href="https://www.delivery-club.ru/srv/teplo_na_avrore_krasnodar" target="_blank" rel="noopener">Delivery Club</a>
      <a class="btn alt" href="https://teplokrasnodar.menuquickresto.ru/" target="_blank" rel="noopener">Меню на сайте кафе</a>
    </div>
    <ul class="tags">
      <li>Кофе</li><li>Авторские напитки</li><li>Чай</li><li>Завтраки</li><li>Паста</li><li>Боулы</li><li>Супы</li><li>Салаты</li><li>Постное меню</li>
    </ul>
  </div>
</section>
</main>

<section class="contacts" id="contacts">
  <div class="wrap">
    <h2>Заходите в гости</h2>
    <div class="cgrid">
      <div><h3>Позвонить</h3><p><a href="tel:+79673106651">+7 (967) 310-66-51</a></p></div>
      <div><h3>Мы в соцсетях</h3><p><a href="https://vk.link/teplo_krasnodar" target="_blank" rel="noopener">ВКонтакте</a><br><a href="https://t.me/teplo_krasnodar" target="_blank" rel="noopener">Телеграм</a></p></div>
      <div><h3>Отзывы и фото</h3><p><a href="https://yandex.ru/maps/-/CXgpARIw" target="_blank" rel="noopener">Яндекс Карты</a></p></div>
    </div>
  </div>
</section>

<footer>© Тепло на Авроре, Краснодар</footer>

<script>
(function(){
  try{
    var p=new Intl.DateTimeFormat('en-US',{timeZone:'Europe/Moscow',weekday:'short',hour:'numeric',minute:'numeric',hour12:false}).formatToParts(new Date());
    var d={};p.forEach(function(x){d[x.type]=x.value});
    var h=(+d.hour%24)+(+d.minute)/60, wk=(d.weekday==='Sat'||d.weekday==='Sun');
    var open=wk?9:8, el=document.getElementById('status'), t=document.getElementById('status-text');
    if(h>=open&&h<22){t.textContent='Сейчас открыто, до 22:00'}
    else{el.classList.add('closed');t.textContent='Сейчас закрыто, откроемся в '+(h<open?open:(wk||d.weekday==='Fri'?(d.weekday==='Fri'?9:8):8))+':00'}
  }catch(e){}
})();
</script>
<div class="wm" aria-hidden="true"></div>
</body>
</html>
