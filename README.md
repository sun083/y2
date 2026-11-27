
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>장선영 | Future Developer</title>

<link href="https://fonts.googleapis.com/css2?family=Pretendard:wght@300;400;500;600;700;800;900&display=swap" rel="stylesheet">

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

html {
    scroll-behavior: smooth;
}

body {
    font-family: 'Pretendard', sans-serif;
    background: #f6f8fc;
    color: #19263b;
    line-height: 1.6;
}

a {
    text-decoration: none;
    color: inherit;
}

.container {
    width: 90%;
    max-width: 1100px;
    margin: auto;
}

/* HEADER */
header {
    position: sticky;
    top: 0;
    z-index: 100;
    background: rgba(255,255,255,0.85);
    backdrop-filter: blur(15px);
    border-bottom: 1px solid #e8edf5;
}

nav {
    height: 65px;
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.logo {
    font-size: 23px;
    font-weight: 900;
    letter-spacing: -1px;
    color: #254d83;
}

.nav-links {
    display: flex;
    gap: 25px;
    font-size: 13px;
    font-weight: 600;
    color: #63738a;
}

.nav-links a:hover {
    color: #3988d8;
}

/* HERO */
.hero {
    padding: 65px 0 45px;
}

.hero-box {
    background: linear-gradient(125deg, #e5efff, #f8fbff 60%, #dceaff);
    border: 1px solid #e0eaf8;
    border-radius: 25px;
    padding: 50px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    overflow: hidden;
    position: relative;
}

.hero-text {
    z-index: 2;
}

.tag {
    display: inline-block;
    padding: 6px 14px;
    border-radius: 30px;
    background: white;
    color: #4380c4;
    font-size: 11px;
    font-weight: 800;
    letter-spacing: 1px;
    margin-bottom: 17px;
}

.hero h1 {
    font-size: clamp(40px, 7vw, 65px);
    font-weight: 900;
    letter-spacing: -3px;
    line-height: 1.15;
}

.hero h2 {
    color: #4785d1;
    font-size: clamp(20px, 3vw, 29px);
    margin-top: 12px;
    letter-spacing: -1px;
}

.hero p {
    margin-top: 15px;
    color: #63748c;
    font-size: 15px;
}

.hero-image {
    font-size: 130px;
    filter: drop-shadow(0 15px 20px #83a9d855);
    animation: float 4s ease-in-out infinite;
}

@keyframes float {
    0%, 100% { transform: translateY(0); }
    50% { transform: translateY(-12px); }
}

.btn {
    display: inline-block;
    margin-top: 23px;
    padding: 12px 25px;
    background: #326eb5;
    color: white;
    border-radius: 30px;
    font-size: 13px;
    font-weight: 700;
    transition: .3s;
}

.btn:hover {
    background: #1c4c86;
    transform: translateY(-3px);
}

/* SECTION COMMON */
section {
    padding: 35px 0;
}

.section-title {
    margin-bottom: 20px;
}

.section-title span {
    color: #5792d5;
    font-size: 11px;
    font-weight: 800;
    letter-spacing: 2px;
}

.section-title h2 {
    font-size: 27px;
    font-weight: 850;
    letter-spacing: -1px;
    margin-top: 3px;
}

/* PROFILE */
.profile-grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 13px;
}

.profile-card {
    background: white;
    padding: 22px 17px;
    border-radius: 15px;
    border: 1px solid #eaf0f7;
    transition: .3s;
}

.profile-card:hover {
    transform: translateY(-5px);
    box-shadow: 0 10px 25px #779ac01c;
}

.profile-card .icon {
    font-size: 25px;
    margin-bottom: 9px;
}

.profile-card h3 {
    color: #8a9ab0;
    font-size: 11px;
    margin-bottom: 5px;
}

.profile-card p {
    font-weight: 750;
    font-size: 15px;
}

/* ABOUT */
.about-box {
    background: white;
    border: 1px solid #eaf0f7;
    border-radius: 18px;
    padding: 28px;
}

.about-box p {
    color: #64748b;
    font-size: 14px;
    margin-bottom: 10px;
}

.about-box strong {
    color: #397ac1;
}

/* VISION */
.vision {
    background: linear-gradient(120deg, #244e80, #4e87c9);
    border-radius: 22px;
    padding: 35px;
    color: white;
    text-align: center;
}

.vision .small {
    font-size: 12px;
    letter-spacing: 3px;
    opacity: .8;
}

.vision h2 {
    font-size: clamp(35px, 6vw, 55px);
    font-weight: 900;
    margin: 5px 0;
    letter-spacing: 2px;
}

.vision p {
    font-size: 14px;
    color: #e1edff;
}

/* INTEREST */
.interest-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 15px;
}

.interest-card {
    background: white;
    padding: 25px 20px;
    border-radius: 16px;
    border: 1px solid #eaf0f7;
    text-align: center;
    transition: .3s;
}

.interest-card:hover {
    transform: translateY(-5px);
    background: #edf5ff;
}

.interest-card .icon {
    font-size: 37px;
    margin-bottom: 10px;
}

.interest-card h3 {
    font-size: 17px;
    margin-bottom: 5px;
}

.interest-card p {
    font-size: 12px;
    color: #8492a6;
}

/* FOOTER */
footer {
    margin-top: 40px;
    background: #172d49;
    padding: 30px 0;
    text-align: center;
    color: white;
}

footer h2 {
    font-size: 22px;
    letter-spacing: 2px;
}

footer p {
    font-size: 11px;
    color: #a9bdd5;
    margin-top: 7px;
}

/* RESPONSIVE */
@media (max-width: 700px) {
    .hero-box {
        padding: 32px 23px;
    }

    .hero-image {
        font-size: 75px;
    }

    .nav-links {
        gap: 12px;
        font-size: 11px;
    }

    .profile-grid {
        grid-template-columns: repeat(2, 1fr);
    }

    .interest-grid {
        grid-template-columns: 1fr;
    }
}

@media (max-width: 400px) {
    .hero-image {
        display: none;
    }

    .nav-links {
        gap: 9px;
    }
}
</style>
</head>

<body>

<!-- HEADER -->
<header>
    <div class="container">
        <nav>
            <a href="#" class="logo">SUNYOUNG.</a>
            <div class="nav-links">
                <a href="#profile">PROFILE</a>
                <a href="#about">ABOUT</a>
                <a href="#vision">VISION</a>
                <a href="#interest">HOBBY</a>
            </div>
        </nav>
    </div>
</header>

<!-- HERO -->
<main>
<div class="container">

    <section class="hero">
        <div class="hero-box">
            <div class="hero-text">
                <span class="tag">FUTURE DEVELOPER</span>
                <h1>안녕하세요,<br>장선영입니다.</h1>
                <h2>Dream Big. Build Beyond.</h2>
                <p>
                    세상을 바꿀 기술을 꿈꾸고<br>
                    불가능을 가능으로 만드는 개발자를 향해.
                </p>
                <a href="#about" class="btn">ABOUT ME →</a>
            </div>
            <div class="hero-image">✦</div>
        </div>
    </section>

    <!-- PROFILE -->
    <section id="profile">
        <div class="section-title">
            <span>01 / PROFILE</span>
            <h2>About My Profile</h2>
        </div>

        <div class="profile-grid">
            <div class="profile-card">
                <div class="icon">👤</div>
                <h3>NAME</h3>
                <p>장선영</p>
            </div>

            <div class="profile-card">
                <div class="icon">🎂</div>
                <h3>AGE</h3>
                <p>20세</p>
            </div>

            <div class="profile-card">
                <div class="icon">🎓</div>
                <h3>UNIVERSITY</h3>
                <p>동양미래대학교</p>
            </div>

            <div class="profile-card">
                <div class="icon">💻</div>
                <h3>MAJOR</h3>
                <p>컴퓨터소프트웨어공학과</p>
            </div>
        </div>
    </section>

    <!-- ABOUT -->
    <section id="about">
        <div class="section-title">
            <span>02 / ABOUT ME</span>
            <h2>Who I Am</h2>
        </div>

        <div class="about-box">
            <p>
                안녕하세요! 저는 <strong>장선영</strong>입니다.
                현재 동양미래대학교 컴퓨터소프트웨어공학과에서
                미래의 개발자를 꿈꾸며 성장하고 있습니다.
            </p>

            <p>
                저는 1남 2녀 중 막내로, 가족들과 함께하며
                다양한 경험을 쌓아가고 있습니다.
            </p>

            <p>
                새로운 것에 도전하는 것을 좋아하고,
                끊임없이 배우며 제 자신의 한계를 뛰어넘고 싶습니다.
            </p>
        </div>
    </section>

    <!-- VISION -->
    <section id="vision">
        <div class="section-title">
            <span>03 / MY VISION</span>
            <h2>My Big Dream</h2>
        </div>

        <div class="vision">
            <div class="small">MY GOAL IS</div>
            <h2>TOP 1%</h2>
            <p>
                단순히 코드를 작성하는 개발자를 넘어<br>
                세상을 변화시키는 최고의 기술 인재가 되겠습니다.
            </p>
            <br>
            <h2>AI ENGINE</h2>
            <p>
                누구도 만들지 못한 독보적인 AI 엔진을 개발하고<br>
                젠슨 황보다 더 유명한 개발자로 성장하겠습니다.
            </p>
        </div>
    </section>

    <!-- INTEREST -->
    <section id="interest">
        <div class="section-title">
            <span>04 / MY INTEREST</span>
            <h2>Things I Love</h2>
        </div>

        <div class="interest-grid">
            <div class="interest-card">
                <div class="icon">🏋️</div>
                <h3>운동</h3>
                <p>꾸준한 운동으로 체력과 자기관리 능력을 키우기</p>
            </div>

            <div class="interest-card">
                <div class="icon">🎤</div>
                <h3>노래</h3>
                <p>노래를 부르며 즐거움과 에너지를 얻기</p>
            </div>

            <div class="interest-card">
                <div class="icon">🤖</div>
                <h3>AI & 개발</h3>
                <p>새로운 기술을 배우고 미래의 AI 엔진 만들기</p>
            </div>
        </div>
    </section>

</div>
</main>

<!-- FOOTER -->
<footer>
    <div class="container">
        <h2>JANG SUNYOUNG.</h2>
        <p>Dream Big. Work Hard. Make History.</p>
        <p>© 2026 SUNYOUNG. ALL RIGHTS RESERVED.</p>
    </div>
</footer>

<script>
// 부드러운 등장 애니메이션
const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
        if (entry.isIntersecting) {
            entry.target.style.opacity = 1;
            entry.target.style.transform = 'translateY(0)';
            observer.unobserve(entry.target);
        }
    });
}, { threshold: 0.12 });

document.querySelectorAll(
    '.profile-card, .about-box, .vision, .interest-card'
).forEach(element => {
    element.style.opacity = 0;
    element.style.transform = 'translateY(18px)';
    element.style.transition = 'opacity .6s ease, transform .6s ease';
    observer.observe(element);
});
</script>

</body>
</html>
