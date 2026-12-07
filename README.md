[index.html.html](https://github.com/user-attachments/files/35991136/index.html.html)

<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>NORDIC PEAK | 2026 겨울 프리미엄 패딩 컬렉션</title>
    <style>
        /* 기본 스타일 설정 */
        :root {
            --primary-color: #0f172a;
            --secondary-color: #1e293b;
            --accent-color: #2563eb;
            --accent-light: #3b82f6;
            --bg-light: #f8fafc;
            --text-dark: #0f172a;
            --text-gray: #64748b;
            --border-color: #e2e8f0;
        }
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Pretendard', -apple-system, BlinkMacSystemFont, 'Malgun Gothic', sans-serif;
        }
        html { scroll-behavior: smooth; }
        body {
            color: var(--text-dark);
            line-height: 1.6;
            background-color: #ffffff;
            overflow-x: hidden;
        }
        a { text-decoration: none; color: inherit; }

        /* 상단 네비게이션 바 */
        header {
            position: fixed;
            top: 0;
            width: 100%;
            height: 68px;
            background: rgba(255, 255, 255, 0.92);
            backdrop-filter: blur(12px);
            border-bottom: 1px solid var(--border-color);
            z-index: 1000;
            padding: 0 5%;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        .logo {
            font-size: 1.45rem;
            font-weight: 900;
            letter-spacing: -0.5px;
            color: var(--primary-color);
            display: flex;
            align-items: center;
            gap: 8px;
        }
        .logo-dot {
            width: 8px;
            height: 8px;
            background: var(--accent-color);
            border-radius: 50%;
            display: inline-block;
        }
        .nav-right {
            display: flex;
            align-items: center;
            gap: 2rem;
        }
        nav ul {
            display: flex;
            list-style: none;
            gap: 2rem;
        }
        nav a {
            font-weight: 600;
            font-size: 0.95rem;
            color: var(--text-gray);
            transition: color 0.2s;
        }
        nav a:hover { color: var(--primary-color); }

        /* 장바구니 버튼 (헤더) */
        .cart-trigger {
            display: flex;
            align-items: center;
            gap: 8px;
            background: var(--primary-color);
            color: white;
            border: none;
            padding: 9px 16px;
            border-radius: 999px;
            font-size: 0.9rem;
            font-weight: 600;
            cursor: pointer;
            transition: background 0.2s, transform 0.15s;
        }
        .cart-trigger:hover { background: #1e293b; }
        .cart-trigger:active { transform: scale(0.96); }
        .cart-badge {
            background: var(--accent-light);
            color: white;
            font-size: 0.75rem;
            font-weight: 800;
            min-width: 20px;
            height: 20px;
            padding: 0 6px;
            border-radius: 999px;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            transition: transform 0.2s;
        }
        .cart-badge.bump { transform: scale(1.3); }

        /* 1. 히어로 배너 */
        .hero {
            margin-top: 68px;
            min-height: 76vh;
            background: radial-gradient(circle at 20% 20%, #1e293b 0%, #090d16 100%);
            color: white;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            padding: 4rem 20px;
            position: relative;
        }
        .hero-tag {
            background: rgba(59, 130, 246, 0.18);
            border: 1px solid rgba(147, 197, 253, 0.3);
            color: #93c5fd;
            padding: 6px 16px;
            border-radius: 999px;
            font-size: 0.82rem;
            font-weight: 700;
            letter-spacing: 1px;
            margin-bottom: 1.25rem;
        }
        .hero h1 {
            font-size: 3.2rem;
            font-weight: 800;
            margin-bottom: 1.1rem;
            line-height: 1.2;
            letter-spacing: -1px;
        }
        .hero p {
            font-size: 1.15rem;
            color: #cbd5e1;
            max-width: 600px;
            word-break: keep-all;
        }
        .btn {
            background-color: var(--accent-color);
            color: white;
            padding: 14px 30px;
            border-radius: 10px;
            font-weight: 600;
            font-size: 0.98rem;
            border: none;
            cursor: pointer;
            transition: all 0.2s;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
        }
        .btn:hover { background-color: #1d4ed8; transform: translateY(-1px); }

        /* 공통 섹션 스타일 */
        .section-wrapper {
            padding: 5.5rem 5%;
        }
        .container {
            max-width: 1200px;
            margin: 0 auto;
        }
        .section-header {
            text-align: center;
            margin-bottom: 3.5rem;
        }
        .section-eyebrow {
            display: inline-block;
            font-size: 0.8rem;
            font-weight: 800;
            letter-spacing: 1.5px;
            text-transform: uppercase;
            color: var(--accent-color);
            margin-bottom: 0.6rem;
        }
        .section-header h2 {
            font-size: 2.15rem;
            font-weight: 800;
            letter-spacing: -0.5px;
            margin-bottom: 0.6rem;
        }
        .section-header p {
            color: var(--text-gray);
            font-size: 1.02rem;
            word-break: keep-all;
        }

        /* 2. 캠페인 유튜브 영상 섹션 */
        .video-section {
            background-color: #ffffff;
            border-bottom: 1px solid var(--border-color);
        }
        .video-frame-wrap {
            max-width: 940px;
            margin: 0 auto;
            border-radius: 18px;
            overflow: hidden;
            box-shadow: 0 20px 45px -12px rgba(15, 23, 42, 0.18);
            border: 1px solid var(--border-color);
            background: #0f172a;
            position: relative;
            aspect-ratio: 16 / 9;
        }
        .video-frame-wrap iframe {
            width: 100%;
            height: 100%;
            border: 0;
            display: block;
        }
        .yt-poster-link {
            display: block;
            width: 100%;
            height: 100%;
            position: relative;
            overflow: hidden;
            cursor: pointer;
        }
        .yt-poster-link img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            display: block;
            transition: transform 0.45s ease, filter 0.3s ease;
        }
        .yt-poster-link::after {
            content: '';
            position: absolute;
            inset: 0;
            background: linear-gradient(180deg, rgba(15, 23, 42, 0.15) 0%, rgba(15, 23, 42, 0.45) 100%);
        }
        .yt-poster-link:hover img {
            transform: scale(1.03);
        }
        .yt-play-btn {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            z-index: 2;
            width: 74px;
            height: 52px;
            background: #ff0000;
            border-radius: 14px;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.35);
            transition: transform 0.2s ease, background 0.2s ease;
        }
        .yt-poster-link:hover .yt-play-btn {
            transform: translate(-50%, -50%) scale(1.08);
            background: #dc2626;
        }

        /* 3. 핵심 기술 소개 */
        .tech-section {
            background-color: var(--bg-light);
            border-bottom: 1px solid var(--border-color);
        }
        .tech-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 1.75rem;
        }
        .tech-item {
            background: #ffffff;
            border: 1px solid var(--border-color);
            border-radius: 16px;
            padding: 2.2rem 2rem;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            transition: transform 0.2s ease, box-shadow 0.2s ease;
        }
        .tech-item:hover {
            transform: translateY(-4px);
            box-shadow: 0 14px 30px rgba(15, 23, 42, 0.06);
        }
        .tech-num {
            display: inline-block;
            font-size: 0.85rem;
            font-weight: 800;
            color: var(--accent-color);
            letter-spacing: 0.5px;
            margin-bottom: 0.9rem;
        }
        .tech-item h3 {
            font-size: 1.25rem;
            font-weight: 800;
            color: var(--primary-color);
            margin-bottom: 0.75rem;
            letter-spacing: -0.3px;
        }
        .tech-item p {
            color: var(--text-gray);
            font-size: 0.95rem;
            line-height: 1.65;
            word-break: keep-all;
            margin-bottom: 1.5rem;
        }
        .tech-meta {
            padding-top: 1rem;
            border-top: 1px solid #f1f5f9;
            font-size: 0.83rem;
            font-weight: 600;
            color: #475569;
        }

        /* 4. 상품 라인업 & 장바구니 담기 */
        .products {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(310px, 1fr));
            gap: 2rem;
        }
        .product-card {
            border: 1px solid var(--border-color);
            border-radius: 16px;
            overflow: hidden;
            transition: transform 0.25s, box-shadow 0.25s;
            background: white;
            display: flex;
            flex-direction: column;
        }
        .product-card:hover {
            transform: translateY(-6px);
            box-shadow: 0 18px 35px rgba(15, 23, 42, 0.08);
        }
        .product-img-wrap {
            position: relative;
            overflow: hidden;
            background-color: #f1f5f9;
        }
        .product-img {
            width: 100%;
            height: 310px;
            object-fit: cover;
            object-position: center;
            display: block;
            transition: transform 0.4s ease;
        }
        .product-card:hover .product-img { transform: scale(1.04); }

        .product-info {
            padding: 1.6rem;
            display: flex;
            flex-direction: column;
            flex: 1;
        }
        .badge {
            display: inline-block;
            align-self: flex-start;
            background: #eff6ff;
            color: var(--accent-color);
            font-size: 0.75rem;
            font-weight: 800;
            padding: 4px 10px;
            border-radius: 6px;
            margin-bottom: 0.6rem;
        }
        .product-info h3 {
            font-size: 1.28rem;
            font-weight: 700;
            margin-bottom: 0.5rem;
        }
        .product-info p {
            color: var(--text-gray);
            font-size: 0.92rem;
            margin-bottom: 1.2rem;
            word-break: keep-all;
            flex: 1;
        }
        .price {
            font-size: 1.3rem;
            font-weight: 800;
            color: var(--primary-color);
            margin-bottom: 1rem;
        }

        /* 사이즈 선택 버튼 */
        .size-selector {
            display: flex;
            gap: 6px;
            margin-bottom: 1rem;
        }
        .size-btn {
            flex: 1;
            padding: 7px 0;
            border: 1px solid #cbd5e1;
            background: #fff;
            border-radius: 8px;
            font-size: 0.82rem;
            font-weight: 700;
            color: var(--text-gray);
            cursor: pointer;
            transition: all 0.15s;
        }
        .size-btn:hover { border-color: var(--primary-color); color: var(--primary-color); }
        .size-btn.active {
            background: var(--primary-color);
            color: white;
            border-color: var(--primary-color);
        }

        .add-cart-btn {
            width: 100%;
            padding: 13px;
            background: var(--accent-color);
            color: white;
            border: none;
            border-radius: 10px;
            font-size: 0.95rem;
            font-weight: 700;
            cursor: pointer;
            transition: background 0.2s, transform 0.1s;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
        }
        .add-cart-btn:hover { background: #1d4ed8; }
        .add-cart-btn:active { transform: scale(0.98); }

        /* 맞춤 추천 섹션 */
        .finder-box {
            background: var(--bg-light);
            border-radius: 20px;
            padding: 3.5rem 2rem;
            text-align: center;
            border: 1px solid var(--border-color);
        }
        .finder-controls {
            display: flex;
            justify-content: center;
            gap: 1rem;
            flex-wrap: wrap;
            margin: 1.8rem 0 0.5rem;
        }
        select, input {
            padding: 13px 16px;
            border-radius: 10px;
            border: 1px solid #cbd5e1;
            font-size: 0.98rem;
            min-width: 200px;
            background: white;
        }
        #result-box {
            margin-top: 1.5rem;
            padding: 1.3rem 1.5rem;
            background: white;
            border-radius: 12px;
            color: var(--text-dark);
            display: none;
            max-width: 560px;
            margin-left: auto;
            margin-right: auto;
            border: 1px solid #bfdbfe;
            box-shadow: 0 10px 25px rgba(37, 99, 235, 0.08);
        }
        .rec-add-btn {
            margin-top: 0.9rem;
            padding: 9px 18px;
            background: var(--primary-color);
            color: white;
            border: none;
            border-radius: 8px;
            font-size: 0.88rem;
            font-weight: 600;
            cursor: pointer;
        }
        .rec-add-btn:hover { background: var(--accent-color); }

        /* 푸터 */
        footer {
            background: var(--primary-color);
            color: #94a3b8;
            text-align: center;
            padding: 3.5rem 5%;
            font-size: 0.9rem;
        }

        /* 슬라이드 장바구니 드로어 (사이드바) */
        .cart-overlay {
            position: fixed;
            inset: 0;
            background: rgba(15, 23, 42, 0.55);
            backdrop-filter: blur(3px);
            z-index: 2000;
            opacity: 0;
            visibility: hidden;
            transition: opacity 0.25s ease, visibility 0.25s ease;
        }
        .cart-overlay.open {
            opacity: 1;
            visibility: visible;
        }
        .cart-drawer {
            position: fixed;
            top: 0;
            right: 0;
            width: 420px;
            max-width: 100vw;
            height: 100vh;
            background: #ffffff;
            z-index: 2001;
            box-shadow: -10px 0 35px rgba(0, 0, 0, 0.15);
            display: flex;
            flex-direction: column;
            transform: translateX(100%);
            transition: transform 0.3s cubic-bezier(0.16, 1, 0.3, 1);
        }
        .cart-drawer.open { transform: translateX(0); }

        .cart-header {
            padding: 1.4rem 1.5rem;
            border-bottom: 1px solid var(--border-color);
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        .cart-header h3 { font-size: 1.2rem; font-weight: 800; }
        .close-cart {
            background: none;
            border: none;
            font-size: 1.5rem;
            cursor: pointer;
            color: var(--text-gray);
            line-height: 1;
            padding: 4px;
        }
        .cart-items {
            flex: 1;
            overflow-y: auto;
            padding: 1.5rem;
        }
        .cart-empty {
            text-align: center;
            padding: 4rem 1rem;
            color: var(--text-gray);
        }
        .cart-item {
            display: flex;
            gap: 1rem;
            padding-bottom: 1.2rem;
            margin-bottom: 1.2rem;
            border-bottom: 1px solid #f1f5f9;
        }
        .cart-item img {
            width: 72px;
            height: 84px;
            object-fit: cover;
            border-radius: 8px;
            background: #f1f5f9;
        }
        .cart-item-info { flex: 1; }
        .cart-item-title { font-weight: 700; font-size: 0.96rem; margin-bottom: 2px; }
        .cart-item-meta { font-size: 0.82rem; color: var(--text-gray); margin-bottom: 8px; }
        .cart-item-bottom {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        .qty-controls {
            display: inline-flex;
            align-items: center;
            border: 1px solid #cbd5e1;
            border-radius: 6px;
            overflow: hidden;
        }
        .qty-btn {
            width: 28px;
            height: 26px;
            background: #f8fafc;
            border: none;
            font-weight: 700;
            cursor: pointer;
        }
        .qty-btn:hover { background: #e2e8f0; }
        .qty-val { padding: 0 10px; font-size: 0.88rem; font-weight: 600; }
        .remove-item {
            background: none;
            border: none;
            color: #ef4444;
            font-size: 0.8rem;
            cursor: pointer;
            text-decoration: underline;
        }

        .cart-footer {
            padding: 1.4rem 1.5rem;
            border-top: 1px solid var(--border-color);
            background: #f8fafc;
        }
        .shipping-note {
            font-size: 0.82rem;
            color: #059669;
            font-weight: 600;
            margin-bottom: 0.8rem;
            display: flex;
            align-items: center;
            gap: 6px;
        }
        .cart-total-row {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 1rem;
        }
        .cart-total-row span { font-weight: 600; color: var(--text-gray); }
        .cart-total-row strong { font-size: 1.4rem; font-weight: 800; color: var(--primary-color); }
        .checkout-btn {
            width: 100%;
            padding: 15px;
            background: var(--primary-color);
            color: white;
            border: none;
            border-radius: 10px;
            font-size: 1rem;
            font-weight: 700;
            cursor: pointer;
            transition: background 0.2s;
        }
        .checkout-btn:hover { background: var(--accent-color); }

        /* 알림 토스트 */
        .toast {
            position: fixed;
            bottom: 28px;
            left: 50%;
            transform: translateX(-50%) translateY(100px);
            background: #0f172a;
            color: white;
            padding: 13px 22px;
            border-radius: 999px;
            font-size: 0.9rem;
            font-weight: 600;
            box-shadow: 0 12px 30px rgba(0,0,0,0.25);
            z-index: 3000;
            opacity: 0;
            transition: all 0.3s ease;
            white-space: nowrap;
        }
        .toast.show {
            transform: translateX(-50%) translateY(0);
            opacity: 1;
        }

        /* 모바일 반응형 */
        @media (max-width: 900px) {
            .tech-grid { grid-template-columns: 1fr; }
        }
        @media (max-width: 768px) {
            .hero h1 { font-size: 2.25rem; }
            nav ul { display: none; }
            .section-wrapper { padding: 4rem 5%; }
        }
    </style>
</head>
<body>

    <!-- 상단 메뉴 & 장바구니 버튼 -->
    <header>
        <a href="#" class="logo"><span class="logo-dot"></span>NORDIC PEAK</a>
        <div class="nav-right">
            <nav>
                <ul>
                    <li><a href="#campaign">캠페인 영상</a></li>
                    <li><a href="#features">핵심 기술</a></li>
                    <li><a href="#lineup">컬렉션 라인업</a></li>
                    <li><a href="#finder">맞춤 추천</a></li>
                </ul>
            </nav>
            <button class="cart-trigger" onclick="toggleCart(true)">
                <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
                    <path d="M6 2L3 6v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2V6l-3-4z"></path>
                    <line x1="3" y1="6" x2="21" y2="6"></line>
                    <path d="M16 10a4 4 0 0 1-8 0"></path>
                </svg>
                <span>장바구니</span>
                <span class="cart-badge" id="cartBadge">0</span>
            </button>
        </div>
    </header>

    <!-- 1. 메인 히어로 배너 -->
    <div class="hero">
        <span class="hero-tag">2026 WINTER COLLECTION</span>
        <h1>영하 20도의 한파도<br>가볍고 따뜻하게.</h1>
        <p>800 필파워 프리미엄 구스다운과 초경량 방풍 원단으로 완성한 올겨울 가장 완벽한 아우터를 만나보세요.</p>
    </div>

    <!-- 2. 유튜브 캠페인 영상 섹션 -->
    <section id="campaign" class="section-wrapper video-section">
        <div class="container">
            <div class="section-header">
                <span class="section-eyebrow">BRAND CAMPAIGN FILM</span>
                <h2>우리가 입는 가장 완벽한 따뜻함</h2>
                <p>무거운 옷으로 추위를 버티던 시대를 지나, 단 한 벌로 완성하는 새로운 겨울의 기준.</p>
            </div>
            <div class="video-frame-wrap" id="videoContainer"></div>
        </div>
    </section>

    <!-- 3. 핵심 기술 소개 -->
    <section id="features" class="section-wrapper tech-section">
        <div class="container">
            <div class="section-header">
                <h2>왜 NORDIC PEAK 인가요?</h2>
                <p>보온성과 활동성, 두 가지 모두를 완벽하게 잡았습니다.</p>
            </div>

            <div class="tech-grid">
                <!-- 특징 01 -->
                <div class="tech-item">
                    <div>
                        <span class="tech-num">01 · GOOSE DOWN</span>
                        <h3>800 필파워 구스다운</h3>
                        <p>가벼운 무게 대비 복원력이 뛰어난 구스다운 충전재를 사용해 한겨울에도 부피감은 살리고 착용감은 가볍게 유지합니다.</p>
                    </div>
                    <div class="tech-meta">솜털 90% · 깃털 10% 황금 비율</div>
                </div>

                <!-- 특징 02 -->
                <div class="tech-item">
                    <div>
                        <span class="tech-num">02 · WIND & WATER SHIELD</span>
                        <h3>완벽 방풍 & 생활 방수</h3>
                        <p>촘촘하게 직조한 고밀도 마이크로 원단에 발수 가공을 더해 차가운 겨울 칼바람과 눈, 비를 효과적으로 차단합니다.</p>
                    </div>
                    <div class="tech-meta">고밀도 방풍 원단 · 특수 발수 코팅</div>
                </div>

                <!-- 특징 03 -->
                <div class="tech-item">
                    <div>
                        <span class="tech-num">03 · RDS CERTIFIED</span>
                        <h3>RDS 윤리적 다운 인증</h3>
                        <p>생산 전 과정에서 동물 복지를 준수한 RDS 인증 충전재만을 사용하여 안심하고 입을 수 있는 겨울 아우터를 만듭니다.</p>
                    </div>
                    <div class="tech-meta">국제 윤리적 다운 인증 획득</div>
                </div>
            </div>
        </div>
    </section>

    <!-- 4. 상품 라인업 & 장바구니 담기 -->
    <section id="lineup" class="section-wrapper">
        <div class="container">
            <div class="section-header">
                <span class="section-eyebrow">SIGNATURE LINEUP</span>
                <h2>2026 시그니처 컬렉션</h2>
                <p>원하는 사이즈를 선택하고 장바구니에 담아보세요.</p>
            </div>

            <div class="products">
                <!-- 상품 1 -->
                <div class="product-card" data-id="p1">
                    <div class="product-img-wrap">
                        <img src="https://cafe24.poxo.com/ec01/discernment/a5/QDBG8U7Rcz73ja2fSrnkeu8kvK2FX2FTz51cOhClCfzF5zSafE1DIY1UGT8KnlNXgPY2J8P9mhb05vaCNUg==/_/web/upload/NNEditor/20251128/739d68ecba73c40753a5f57725aba43f.jpg" alt="아크틱 숏 푸퍼 패딩" class="product-img">
                    </div>
                    <div class="product-info">
                        <span class="badge">BEST SELLER</span>
                        <h3>아크틱 숏 푸퍼 패딩</h3>
                        <p>트렌디한 크롭 기장과 풍성한 볼륨감으로 데일리 코디에 최적화된 대표 모델입니다.</p>
                        <div class="price">249,000원</div>
                        <div class="size-selector">
                            <button type="button" class="size-btn" onclick="selectSize(this)">S</button>
                            <button type="button" class="size-btn" onclick="selectSize(this)">M</button>
                            <button type="button" class="size-btn active" onclick="selectSize(this)">L</button>
                            <button type="button" class="size-btn" onclick="selectSize(this)">XL</button>
                        </div>
                        <button type="button" class="add-cart-btn" onclick="addProductFromCard('p1', this)">
                            장바구니 담기
                        </button>
                    </div>
                </div>

                <!-- 상품 2 -->
                <div class="product-card" data-id="p2">
                    <div class="product-img-wrap">
                        <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQJM7uROxk4CIDuUc5ok8V_hM19Xne9Ta0VDCVyIJq-Dw&s=10" alt="글래시어 롱 다운 코트" class="product-img">
                    </div>
                    <div class="product-info">
                        <span class="badge">극한 한파용</span>
                        <h3>글래시어 롱 다운 코트</h3>
                        <p>무릎 아래까지 내려오는 기장과 이중 방풍 플라켓으로 한겨울 추위를 완벽히 막아줍니다.</p>
                        <div class="price">329,000원</div>
                        <div class="size-selector">
                            <button type="button" class="size-btn" onclick="selectSize(this)">S</button>
                            <button type="button" class="size-btn" onclick="selectSize(this)">M</button>
                            <button type="button" class="size-btn active" onclick="selectSize(this)">L</button>
                            <button type="button" class="size-btn" onclick="selectSize(this)">XL</button>
                        </div>
                        <button type="button" class="add-cart-btn" onclick="addProductFromCard('p2', this)">
                            장바구니 담기
                        </button>
                    </div>
                </div>

                <!-- 상품 3 -->
                <div class="product-card" data-id="p3">
                    <div class="product-img-wrap">
                        <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQDSl7S3e6hg2YIJSyS0tDfVvZIEFLIHfpEvnERtoJ3AQ&s=10" alt="에어로 라이트 경량 패딩" class="product-img">
                    </div>
                    <div class="product-info">
                        <span class="badge">초경량 350g</span>
                        <h3>에어로 라이트 경량 패딩</h3>
                        <p>간절기 아우터부터 한겨울 코트 속 이너까지 활용도가 뛰어난 초경량 구스 다운입니다.</p>
                        <div class="price">159,000원</div>
                        <div class="size-selector">
                            <button type="button" class="size-btn" onclick="selectSize(this)">S</button>
                            <button type="button" class="size-btn" onclick="selectSize(this)">M</button>
                            <button type="button" class="size-btn active" onclick="selectSize(this)">L</button>
                            <button type="button" class="size-btn" onclick="selectSize(this)">XL</button>
                        </div>
                        <button type="button" class="add-cart-btn" onclick="addProductFromCard('p3', this)">
                            장바구니 담기
                        </button>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- 인터랙티브 맞춤 추천 기능 -->
    <section id="finder" class="section-wrapper" style="padding-top: 1rem;">
        <div class="container">
            <div class="finder-box">
                <span class="section-eyebrow">PERSONAL FIT FINDER</span>
                <h2 style="font-size: 1.9rem; font-weight: 800;">나에게 맞는 패딩 & 사이즈 찾기</h2>
                <p style="color: var(--text-gray); margin-top: 0.5rem;">키와 선호하는 착용 스타일을 선택하면 딱 맞는 제품과 사이즈를 추천해 드립니다.</p>
                
                <div class="finder-controls">
                    <input type="number" id="heightInput" placeholder="키 입력 (예: 175)" min="130" max="220">
                    <select id="styleSelect">
                        <option value="p1">데일리 & 활동성 중시</option>
                        <option value="p2">추위를 많이 탐 (한파 대비)</option>
                        <option value="p3">가볍게 껴입는 스타일</option>
                    </select>
                    <button class="btn" onclick="recommendPadding()">추천 결과 보기</button>
                </div>

                <div id="result-box"></div>
            </div>
        </div>
    </section>

    <!-- 하단 푸터 -->
    <footer>
        <p style="color: #fff; font-weight: 700; font-size: 1.05rem;">NORDIC PEAK</p>
        <p style="margin-top: 0.4rem;">2026 Winter Outerwear Official Showcase | 전 상품 무료배송</p>
    </footer>

    <!-- 슬라이드 장바구니 사이드바 -->
    <div class="cart-overlay" id="cartOverlay" onclick="toggleCart(false)"></div>
    <aside class="cart-drawer" id="cartDrawer">
        <div class="cart-header">
            <h3>장바구니 (<span id="drawerCount">0</span>)</h3>
            <button class="close-cart" onclick="toggleCart(false)" aria-label="닫기">&times;</button>
        </div>
        <div class="cart-items" id="cartItemsContainer"></div>
        <div class="cart-footer">
            <div class="shipping-note">✓ 전 상품 무료배송 및 무료 사이즈 교환 혜택 적용</div>
            <div class="cart-total-row">
                <span>총 결제 예정 금액</span>
                <strong id="cartTotal">0원</strong>
            </div>
            <button class="checkout-btn" onclick="checkoutCart()">주문하기</button>
        </div>
    </aside>

    <!-- 알림 토스트 -->
    <div class="toast" id="toast"></div>

    <!-- 스크립트 -->
    <script>
        // 유튜브 플레이어 초기화
        (function initCampaignVideo() {
            const container = document.getElementById('videoContainer');
            const videoId = 'pRD18NVpgEY';
            const isWebServer = window.location.protocol === 'http:' || window.location.protocol === 'https:';

            if (isWebServer) {
                container.innerHTML = `
                    <iframe 
                        src="https://www.youtube.com/embed/${videoId}?rel=0" 
                        title="NORDIC PEAK 2026 Winter Campaign"
                        allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" 
                        allowfullscreen>
                    </iframe>
                `;
            } else {
                container.innerHTML = `
                    <a href="https://www.youtube.com/watch?v=${videoId}" target="_blank" rel="noopener" class="yt-poster-link" aria-label="캠페인 영상 재생">
                        <img 
                            src="https://i.ytimg.com/vi/${videoId}/maxresdefault.jpg" 
                            onerror="this.onerror=null; this.src='https://i.ytimg.com/vi/${videoId}/hqdefault.jpg';" 
                            alt="NORDIC PEAK 캠페인 영상">
                        <div class="yt-play-btn">
                            <svg width="28" height="28" viewBox="0 0 24 24" fill="#ffffff">
                                <polygon points="8,5 19,12 8,19"></polygon>
                            </svg>
                        </div>
                    </a>
                `;
            }
        })();

        // 상품 데이터베이스
        const PRODUCTS = {
            p1: {
                id: 'p1',
                name: '아크틱 숏 푸퍼 패딩',
                price: 249000,
                image: 'https://cafe24.poxo.com/ec01/discernment/a5/QDBG8U7Rcz73ja2fSrnkeu8kvK2FX2FTz51cOhClCfzF5zSafE1DIY1UGT8KnlNXgPY2J8P9mhb05vaCNUg==/_/web/upload/NNEditor/20251128/739d68ecba73c40753a5f57725aba43f.jpg'
            },
            p2: {
                id: 'p2',
                name: '글래시어 롱 다운 코트',
                price: 329000,
                image: 'https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQJM7uROxk4CIDuUc5ok8V_hM19Xne9Ta0VDCVyIJq-Dw&s=10'
            },
            p3: {
                id: 'p3',
                name: '에어로 라이트 경량 패딩',
                price: 159000,
                image: 'https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQDSl7S3e6hg2YIJSyS0tDfVvZIEFLIHfpEvnERtoJ3AQ&s=10'
            }
        };

        let cart = [];
        try {
            const saved = localStorage.getItem('nordic_peak_cart');
            if (saved) cart = JSON.parse(saved);
        } catch (e) { cart = []; }

        function saveCart() {
            try { localStorage.setItem('nordic_peak_cart', JSON.stringify(cart)); } catch (e) {}
        }

        // 카드 내 사이즈 선택
        function selectSize(btn) {
            const parent = btn.parentElement;
            parent.querySelectorAll('.size-btn').forEach(b => b.classList.remove('active'));
            btn.classList.add('active');
        }

        // 카드에서 장바구니 담기
        function addProductFromCard(productId, btn) {
            const card = btn.closest('.product-card');
            const activeSizeBtn = card.querySelector('.size-btn.active');
            const size = activeSizeBtn ? activeSizeBtn.textContent.trim() : 'L';
            addToCart(productId, size);
        }

        // 장바구니 추가 핵심 로직
        function addToCart(productId, size) {
            const product = PRODUCTS[productId];
            if (!product) return;

            const existing = cart.find(item => item.id === productId && item.size === size);
            if (existing) {
                existing.qty += 1;
            } else {
                cart.push({
                    id: product.id,
                    name: product.name,
                    price: product.price,
                    image: product.image,
                    size: size,
                    qty: 1
                });
            }

            saveCart();
            renderCart();
            showToast(`🛍️ ${product.name} (${size}) 상품이 장바구니에 담겼습니다.`);

            const badge = document.getElementById('cartBadge');
            badge.classList.add('bump');
            setTimeout(() => badge.classList.remove('bump'), 250);
        }

        // 수량 변경
        function updateQty(index, delta) {
            cart[index].qty += delta;
            if (cart[index].qty <= 0) {
                cart.splice(index, 1);
            }
            saveCart();
            renderCart();
        }

        // 항목 삭제
        function removeItem(index) {
            cart.splice(index, 1);
            saveCart();
            renderCart();
        }

        // 장바구니 UI 렌더링
        function renderCart() {
            const container = document.getElementById('cartItemsContainer');
            const badge = document.getElementById('cartBadge');
            const drawerCount = document.getElementById('drawerCount');
            const totalEl = document.getElementById('cartTotal');

            const totalQty = cart.reduce((sum, item) => sum + item.qty, 0);
            const totalPrice = cart.reduce((sum, item) => sum + (item.price * item.qty), 0);

            badge.textContent = totalQty;
            drawerCount.textContent = totalQty;
            totalEl.textContent = totalPrice.toLocaleString('ko-KR') + '원';

            if (cart.length === 0) {
                container.innerHTML = `
                    <div class="cart-empty">
                        <p style="font-size: 2.2rem; margin-bottom: 0.6rem;">🧥</p>
                        <p style="font-weight: 700; color: #0f172a; margin-bottom: 4px;">장바구니가 비어 있습니다</p>
                        <p style="font-size: 0.88rem;">원하는 패딩과 사이즈를 선택해 담아보세요.</p>
                    </div>
                `;
                return;
            }

            container.innerHTML = cart.map((item, idx) => `
                <div class="cart-item">
                    <img src="${item.image}" alt="${item.name}">
                    <div class="cart-item-info">
                        <div class="cart-item-title">${item.name}</div>
                        <div class="cart-item-meta">옵션: <strong>${item.size}</strong> · ${(item.price).toLocaleString('ko-KR')}원</div>
                        <div class="cart-item-bottom">
                            <div class="qty-controls">
                                <button class="qty-btn" onclick="updateQty(${idx}, -1)">-</button>
                                <span class="qty-val">${item.qty}</span>
                                <button class="qty-btn" onclick="updateQty(${idx}, 1)">+</button>
                            </div>
                            <button class="remove-item" onclick="removeItem(${idx})">삭제</button>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        // 장바구니 열기/닫기
        function toggleCart(open) {
            const overlay = document.getElementById('cartOverlay');
            const drawer = document.getElementById('cartDrawer');
            if (open) {
                overlay.classList.add('open');
                drawer.classList.add('open');
            } else {
                overlay.classList.remove('open');
                drawer.classList.remove('open');
            }
        }

        // 주문하기 처리
        function checkoutCart() {
            if (cart.length === 0) {
                showToast('⚠️ 장바구니에 담긴 상품이 없습니다.');
                return;
            }
            const total = document.getElementById('cartTotal').textContent;
            const orderNum = 'NP' + Math.floor(100000 + Math.random() * 900000);
            alert(`주문이 완료되었습니다!\n\n주문번호: ${orderNum}\n총 결제금액: ${total}\n이용해 주셔서 감사합니다.`);
            cart = [];
            saveCart();
            renderCart();
            toggleCart(false);
        }

        // 토스트 알림
        let toastTimer;
        function showToast(msg) {
            const toast = document.getElementById('toast');
            toast.textContent = msg;
            toast.classList.add('show');
            clearTimeout(toastTimer);
            toastTimer = setTimeout(() => toast.classList.remove('show'), 2600);
        }

        // 맞춤 패딩 & 사이즈 추천
        function recommendPadding() {
            const height = document.getElementById('heightInput').value;
            const productId = document.getElementById('styleSelect').value;
            const resultBox = document.getElementById('result-box');

            if (!height || height < 130 || height > 220) {
                alert("정확한 키(130~220cm)를 입력해 주세요!");
                return;
            }

            let size = "L";
            let sizeLabel = "L (100)";
            if (height < 163) { size = "S"; sizeLabel = "S (90)"; }
            else if (height < 173) { size = "M"; sizeLabel = "M (95)"; }
            else if (height < 181) { size = "L"; sizeLabel = "L (100)"; }
            else { size = "XL"; sizeLabel = "XL (105)"; }

            const product = PRODUCTS[productId];
            resultBox.style.display = "block";
            resultBox.innerHTML = `
                <div style="font-size: 1.05rem; color: var(--accent-color); font-weight: 700;">
                     추천 모델: ${product.name} / 추천 사이즈: ${sizeLabel}
                </div>
                <button type="button" class="rec-add-btn" onclick="addToCart('${product.id}', '${size}'); toggleCart(true);">
                    추천 상품 바로 장바구니 담기
                </button>
            `;
        }

        // 초기 로드 시 장바구니 복원
        renderCart();
    </script>

</body>
</html>
