# 商務網站程式設計實作期末作業

<!DOCTYPE html>
<html lang="zh-Hant-TW">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>海洋事務研究中心｜國立高雄科技大學</title>

<style>
* {
    box-sizing: border-box;
}

html {
    scroll-behavior: smooth;
    scroll-padding-top: 80px;
}

body {
    margin: 0;
    font-family: "Microsoft JhengHei", Arial, sans-serif;
    color: #103745;
    line-height: 1.7;
    background: #fff;
}

a {
    color: inherit;
    text-decoration: none;
}

a:focus-visible, button:focus-visible {
    outline: 3px solid #d5a33d;
    outline-offset: 4px;
}

.container {
    width: 90%;
    max-width: 1192px;
    margin: auto;
}

/* 導覽列 */
header {
    position: sticky;
    top: 0;
    background: white;
    z-index: 10;
    border-bottom: 1px solid #dce6e6;
}

.header-inner {
    min-height: 80px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 20px;
}

.brand {
    display: flex;
    align-items: center;
    gap: 12px;
    white-space: nowrap;
}

.logo {
    width: 42px;
    height: 42px;
    border-radius: 50%;
    background: #103d50;
    color: #bce8de;
    display: grid;
    place-items: center;
    font-size: 30px;
}

.brand small {
    display: block;
    color: #58747c;
    font-size: 11px;
}

.brand strong {
    display: block;
    color: #103d50;
    font-size: 19px;
}

nav {
    display: flex;
    gap: 22px;
    align-items: center;
    font-size: 14px;
    font-weight: bold;
}

nav a:hover {
    color: #137972;
}

.menu {
    display: none;
    background: #fff;
    border: 1px solid #c7dedb;
    border-radius: 5px;
    padding: 5px 12px;
    font-size: 24px;
    color: #103d50;
    cursor: pointer;
}

/* 首頁主視覺 */
.hero {
    background:
        linear-gradient(
            90deg,
            rgba(6,32,48,.88),
            rgba(6,36,48,.32)
        ),
        url("assets/hero.jpg") center/cover no-repeat,
        #103d50;
    color: white;
    min-height: 520px;
    display: flex;
    align-items: center;
}

.hero-content {
    padding: 70px 0;
}

.hero h1 {
    font-size: clamp(38px, 5.3vw, 70px);
    line-height: 1.2;
    margin: 16px 0;
}

.hero p {
    max-width: 460px;
    margin: 0 0 26px;
}

.eyebrow {
    font-size: 13px;
    font-weight: bold;
    letter-spacing: 3px;
    color: #137972;
}

.hero .eyebrow {
    color: #bce8de;
}

.btn {
    display: inline-block;
    padding: 12px 22px;
    margin: 0 8px 8px 0;
    border-radius: 4px;
    background: #bce8de;
    color: #103d50;
    font-weight: bold;
}

.btn.secondary {
    background: transparent;
    color: white;
    border: 1px solid #fff;
}

/* 共用區塊 */
section {
    padding: 60px 0;
}

h2 {
    margin: 4px 0 22px;
    font-size: clamp(26px, 3vw, 36px);
    line-height: 1.4;
}

.section-title {
    display: flex;
    align-items: end;
    justify-content: space-between;
    gap: 12px;
    margin-bottom: 18px;
}

.section-title h2 {
    margin-bottom: 0;
}

.more {
    font-weight: bold;
    color: #137972;
    font-size: 14px;
}

/* 最新消息 */
.news-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 20px;
}

.news-card {
    padding: 20px;
    display: flex;
    align-items: center;
    gap: 18px;
    border: 1px solid #dce6e6;
    border-radius: 7px;
    background: #fff;
}

.news-card:hover, .card:hover {
    border-color: #137972;
}

.date {
    min-width: 68px;
    padding-right: 14px;
    border-right: 1px solid #dce6e6;
    text-align: center;
    color: #137972;
    line-height: 1.4;
    font-weight: bold;
    font-size: 24px;
}

.date small {
    display: block;
    font-size: 12px;
}

.news-card h3 {
    margin: 4px 0;
    font-size: 16px;
}

.news-card small {
    color: #137972;
}

/* 中心簡介 */
.about {
    background: #f5f8f7;
}

.about-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 50px;
    align-items: center;
}

.about-photo {
    height: 300px;
    border-radius: 8px;
    background:
        url("assets/harbor.jpg") center/cover no-repeat,
        #bcd7d4;
}

.about p, .card p {
    color: #5b6e72;
}

/* 研究領域卡片 */
.cards {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 22px;
}

.card {
    border: 1px solid #dce6e6;
    border-radius: 8px;
    overflow: hidden;
    background: #fff;
}

.card-photo {
    height: 180px;
    background-position: center;
    background-size: cover;
    background-color: #bcd7d4;
}

.card-content {
    padding: 20px;
}

.card h3 {
    margin: 0;
    font-size: 21px;
}

.card p {
    font-size: 15px;
}

/* 相關資源 */
.resources {
    background: #dceee9;
    padding: 32px 0;
}

.resource-inner {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 20px;
}

.resources h2 {
    font-size: 26px;
    margin: 0 0 5px;
}

.resources p {
    margin: 0;
}

.resources .btn {
    background: #fff;
    border: 1px solid #bfd9d2;
    margin-bottom: 0;
}

/* 頁尾 */
footer {
    padding: 42px 0 20px;
    background: #0c2e3e;
    color: #d4e5e6;
}

.footer-grid {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
    gap: 28px;
}

footer h3 {
    color: white;
    margin-top: 0;
}

footer a:hover {
    text-decoration: underline;
}

.footer-bottom {
    border-top: 1px solid #46636d;
    margin-top: 24px;
    padding-top: 16px;
    display: flex;
    justify-content: space-between;
    font-size: 12px;
    gap: 12px;
}

/* RWD：平板版 */
@media (max-width: 930px) {
    .menu {
        display: block;
    }

    nav {
        display: none;
        position: absolute;
        top: 100%;
        left: 0;
        right: 0;
        padding: 15px 5%;
        background: #fff;
        box-shadow: 0 8px 12px #103d501c;
        flex-direction: column;
        align-items: stretch;
        gap: 0;
    }

    nav.open {
        display: flex;
    }

    nav a {
        padding: 11px;
        border-bottom: 1px solid #dce6e6;
    }

    .about-grid {
        gap: 24px;
    }
}

/* RWD：手機版 */
@media (max-width: 700px) {
    .header-inner {
        min-height: 68px;
    }

    .brand strong {
        font-size: 16px;
    }

    .hero {
        min-height: 460px;
        background-position: center;
    }

    .hero-content {
        padding: 48px 0;
    }

    .hero h1 {
        font-size: clamp(35px, 10vw, 50px);
    }

    .hero p {
        font-size: 15px;
    }

    .btn {
        padding: 10px 14px;
        font-size: 14px;
    }

    section {
        padding: 40px 0;
    }

    .section-title .more {
        font-size: 12px;
        text-align: right;
    }

    .news-grid,
    .about-grid,
    .cards,
    .footer-grid {
        grid-template-columns: 1fr;
    }

    .news-card {
        padding: 15px;
        gap: 12px;
    }

    .date {
        min-width: 55px;
        padding-right: 10px;
        font-size: 20px;
    }

    .about-photo {
        height: 220px;
    }

    .card-photo {
        height: 195px;
    }

    .resource-inner {
        align-items: flex-start;
        flex-direction: column;
    }

    .footer-bottom {
        flex-wrap: wrap;
    }
}

@media (prefers-reduced-motion: reduce) {
    html {
        scroll-behavior: auto;
    }
}
</style>
</head>

<body id="top">

<!-- 導覽列 -->
<header>
    <div class="container header-inner">
        <a class="brand" href="#top">
            <span class="logo" aria-hidden="true">≋</span>
            <span>
                <small>國立高雄科技大學</small>
                <strong>海洋事務研究中心</strong>
            </span>
        </a>

        <button class="menu" id="menu"
            aria-label="展開導覽選單"
            aria-controls="nav"
            aria-expanded="false">☰</button>

        <nav id="nav" aria-label="主要導覽">
            <a href="#top">首頁</a>
            <a href="#news">最新消息</a>
            <a href="#about">關於中心</a>
            <a href="#research">研究領域</a>
            <a href="#resources">研討會與活動</a>
            <a href="https://cfmar.nkust.edu.tw/p/403-1051-1910.php?Lang=zh-tw">下載專區</a>
            <a href="#contact">聯絡我們</a>
        </nav>
    </div>
</header>

<main>

    <!-- 首頁主視覺 -->
    <section class="hero">
        <div class="container hero-content">
            <div class="eyebrow">海洋事務研究・教育・永續</div>

            <h1>以海洋為起點，<br>共築永續未來</h1>

            <p>
                連結海洋研究、產業實務與社會需求，
                推動海洋教育及跨域合作，
                讓永續從知識走向行動。
            </p>

            <a class="btn" href="#about">
                認識研究中心 →
            </a>

            <a class="btn secondary" href="#research">
                探索研究領域 →
            </a>
        </div>
    </section>

    <!-- 最新消息 -->
    <section id="news">
        <div class="container">
            <div class="section-title">
                <div>
                    <span class="eyebrow">NEWS &amp; EVENTS</span>
                    <h2>最新消息與活動</h2>
                </div>
                <a class="more" href="https://cfmar.nkust.edu.tw/p/403-1051-1940.php?Lang=zh-tw">更多消息 ↗</a>
            </div>

            <div class="news-grid">
                <a class="news-card" href="https://cfmar.nkust.edu.tw/p/405-1051-107780,c10746.php?Lang=zh-tw">
                    <time class="date" datetime="2026-09-16">
                        09.16<small>2026</small>
                    </time>
                    <div>
                        <small>研討會資訊</small>
                        <h3>2026 智慧海灘與近零溺斃策略國際論壇</h3>
                    </div>
                </a>

                <a class="news-card" href="https://cfmar.nkust.edu.tw/p/406-1051-94237,r1940.php?Lang=zh-tw">
                    <time class="date" datetime="2025-07-14">
                        07.14<small>2025</small>
                    </time>
                    <div>
                        <small>中心消息</small>
                        <h3>中心搬遷公告：歡迎各界夥伴蒞臨交流與指教</h3>
                    </div>
                </a>
            </div>
        </div>
    </section>

    <!-- 中心簡介 -->
    <section id="about" class="about">
        <div class="container about-grid">
            <div class="about-photo" role="img"
                aria-label="漁港與漁船示意圖">
            </div>

            <div>
                <span class="eyebrow">ABOUT OUR CENTER</span>
                <h2>跨域研究，連結海洋與生活</h2>

                <p>
                    海洋事務研究中心整合高科大海洋領域的
                    教學與研究資源，結合政府、產業及學術夥伴，
                    深化海洋事務研究、人才培育及國內外交流。
                </p>

                <a class="more" href="https://cfmar.nkust.edu.tw/p/404-1051-92799.php?Lang=zh-tw">
                    了解中心簡介 ↗
                </a>
            </div>
        </div>
    </section>

    <!-- 研究領域 -->
    <section id="research">
        <div class="container">
            <div class="section-title">
                <div>
                    <span class="eyebrow">RESEARCH &amp; ACTION</span>
                    <h2>特色研究與教育</h2>
                </div>
                <a class="more" href="https://cfmar.nkust.edu.tw/p/404-1051-93460.php?Lang=zh-tw">完整發展領域 ↗</a>
            </div>

            <div class="cards">

                <article class="card">
                    <div class="card-photo"
                        role="img" aria-label="珊瑚礁"
                        style="background-image:url('assets/coral.jpg')">
                    </div>
                    <div class="card-content">
                        <h3>珊瑚礁保育</h3>
                        <p>認識海洋生態、關注珊瑚礁與生物多樣性，建立環境保護意識。</p>
                        <a class="more" href="https://cfmar.nkust.edu.tw/p/404-1051-93460.php?Lang=zh-tw">探索相關領域 →</a>
                    </div>
                </article>

                <article class="card">
                    <div class="card-photo"
                        role="img" aria-label="海灘與救生圈"
                        style="background-image:url('assets/beach.jpg')">
                    </div>
                    <div class="card-content">
                        <h3>海域安全教育</h3>
                        <p>推廣水域安全知識與風險管理，培養安全親海的觀念。</p>
                        <a class="more" href="https://cfmar.nkust.edu.tw/p/404-1051-93460.php?Lang=zh-tw">探索相關領域 →</a>
                    </div>
                </article>

                <article class="card">
                    <div class="card-photo"
                        role="img" aria-label="潮間帶觀察活動"
                        style="background-image:url('assets/education.jpg')">
                    </div>
                    <div class="card-content">
                        <h3>海洋素養教育</h3>
                        <p>以海洋科學與公民參與促進知識交流，讓更多人理解海洋議題。</p>
                        <a class="more" href="https://cfmar.nkust.edu.tw/p/404-1051-93460.php?Lang=zh-tw">探索相關領域 →</a>
                    </div>
                </article>

            </div>
        </div>
    </section>

    <!-- 相關資源 -->
    <section id="resources" class="resources">
        <div class="container resource-inner">
            <div>
                <h2>探索更多海洋資訊</h2>
                <p>掌握研討會、活動及研究中心相關資源。</p>
            </div>

            <div>
                <a class="btn" href="https://cfmar.nkust.edu.tw/p/412-1051-10746.php?Lang=zh-tw">研討會與活動 ↗</a>
                <a class="btn" href="https://cfmar.nkust.edu.tw/p/403-1051-1910.php?Lang=zh-tw">下載專區 ↗</a>
            </div>
        </div>
    </section>

</main>

<!-- 頁尾 -->
<footer id="contact">
    <div class="container">
        <div class="footer-grid">
            <div>
                <h3>海洋事務研究中心</h3>
                國立高雄科技大學
            </div>

            <div>
                <h3>聯絡資訊</h3>
                電話：07-6011000 分機 31674<br>
                高雄市楠梓區卓越路 2-1 號<br>
                產業創新園區 A 棟 3 樓
            </div>

            <div>
                <h3>相關連結</h3>
                <a href="#about">中心簡介</a><br>
                <a href="#research">研究領域</a><br>
                <a href="https://cfmar.nkust.edu.tw/app/index.php">原始網站</a>
            </div>
        </div>

        <div class="footer-bottom">
            <span>課程作業｜非官方網站・AI 生成示意影像</span>
            <a href="#top">回到頂端 ↑</a>
        </div>
    </div>
</footer>

<!-- 手機版選單功能 -->
<script>
const menu = document.getElementById("menu");
const nav = document.getElementById("nav");

function closeMenu() {
    nav.classList.remove("open");
    menu.setAttribute("aria-expanded", "false");
    menu.setAttribute("aria-label", "展開導覽選單");
    menu.textContent = "☰";
}

menu.addEventListener("click", () => {
    if (nav.classList.contains("open")) {
        closeMenu();
    } else {
        nav.classList.add("open");
        menu.setAttribute("aria-expanded", "true");
        menu.setAttribute("aria-label", "關閉導覽選單");
        menu.textContent = "×";
    }
});

nav.querySelectorAll("a").forEach(a => {
    a.addEventListener("click", closeMenu);
});

document.addEventListener("keydown", e => {
    if (e.key === "Escape" && nav.classList.contains("open")) {
        closeMenu();
        menu.focus();
    }
});

matchMedia("(min-width: 931px)").addEventListener("change", e => {
    if (e.matches) closeMenu();
});
</script>

</body>
</html>

