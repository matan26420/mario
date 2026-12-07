<!DOCTYPE html>
<html lang="he" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>M.R. הכל לבית</title>
    <meta name="description" content="M.R. הכל לבית – אינסטלציה, חשמל, צבע, שיפוצים, הובלות וניקיון מקרית שמונה ועד באר שבע. Услуги по дому от Кирьят-Шмоны до Беэр-Шевы.">
 
    <meta property="og:title" content="M.R. הכל לבית – שיפוצים, אינסטלציה, חשמל והובלות">
    <meta property="og:description" content="שירות מקיף, מקצועי ומהיר מקרית שמונה ועד באר שבע">
    <meta property="og:type" content="website">
    <meta name="theme-color" content="#007bff">
 
    <!-- נתונים מובנים לגוגל -->
    <script type="application/ld+json">
    {
      "@context": "https://schema.org",
      "@type": "HomeAndConstructionBusiness",
      "name": "M.R. הכל לבית",
      "alternateName": "M.R. Всё для дома",
      "description": "אינסטלציה, חשמל, צבע, חידוש רהיטים, ניקיון, הריסות, שיפוצים, גבס והובלות מקרית שמונה ועד באר שבע",
      "telephone": "+972559423309",
      "areaServed": ["קריית שמונה", "באר שבע", "ישראל"],
      "openingHoursSpecification": [
        {"@type": "OpeningHoursSpecification", "dayOfWeek": ["Sunday","Monday","Tuesday","Wednesday","Thursday"], "opens": "08:00", "closes": "20:00"},
        {"@type": "OpeningHoursSpecification", "dayOfWeek": "Friday", "opens": "09:00", "closes": "14:00"}
      ],
      "hasMap": "https://www.google.com/maps?cid=16449588355030326794",
      "sameAs": ["https://www.instagram.com/m.r26420", "https://www.tiktok.com/@m.r26420", "https://www.b144.co.il/b144_sip/401D0D1A4370655D4011001240/"]
    }
    </script>
 
    <!-- חיבור מוקדם לשרתים לטעינה מהירה יותר -->
    <link rel="preconnect" href="https://www.gstatic.com" crossorigin>
    <link rel="preconnect" href="https://mr-services26-default-rtdb.firebaseio.com" crossorigin>
    <link rel="dns-prefetch" href="https://api.imgbb.com">
    <link rel="dns-prefetch" href="https://api.cloudinary.com">
 
    <style>
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: #1d2733;
            color: #333;
            margin: 0;
            padding: 20px;
            text-align: center;
            min-height: 100vh;
        }
        body::before {
            content: ''; position: fixed; inset: 0; z-index: -1;
            background: linear-gradient(rgba(0, 0, 0, 0.4), rgba(0, 0, 0, 0.4)),
                        url('21215792-729b-4a30-ac73-18f9a904b58c.jpg') center / cover no-repeat;
        }
        .container {
            max-width: 650px;
            margin: 0 auto;
            background: rgba(255, 255, 255, 0.95);
            padding: 25px;
            border-radius: 12px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.2);
            backdrop-filter: blur(5px);
        }
        .topbar { display: flex; justify-content: space-between; align-items: center; gap: 10px; margin-bottom: 15px; position: relative; }
        .lang-switch { display: flex; justify-content: center; gap: 8px; direction: ltr; }
        .auth-wrap { position: relative; }
        .auth-btn { display: inline-flex; align-items: center; gap: 8px; background: #fff; color: #222; border: 2px solid #007bff; padding: 5px 14px; border-radius: 999px; font-weight: bold; font-size: 14px; cursor: pointer; font-family: inherit; max-width: 190px; }
        .auth-btn .nm { overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
        .auth-btn:hover { background: #f1f7ff; }
        .mini-avatar { width: 24px; height: 24px; border-radius: 50%; background: linear-gradient(135deg, #007bff, #5aa9ff); color: #fff; display: inline-flex; align-items: center; justify-content: center; font-size: 13px; flex: 0 0 auto; }
        .auth-menu { display: none; position: absolute; top: calc(100% + 8px); inset-inline-start: 0; width: 270px; max-width: 80vw; background: #fff; border: 1px solid #e3e8f0; border-radius: 12px; box-shadow: 0 10px 30px rgba(0,0,0,0.2); padding: 14px; z-index: 50; text-align: right; }
        html[dir="ltr"] .auth-menu { text-align: left; }
        .auth-menu.open { display: block; }
        .auth-menu h4 { margin: 0 0 6px; font-size: 15px; color: #222; }
        .auth-menu p { margin: 0 0 10px; font-size: 12px; color: #667085; line-height: 1.5; }
        .auth-menu .sso { display: flex; align-items: center; justify-content: center; gap: 8px; width: 100%; box-sizing: border-box; border-radius: 8px; padding: 10px; margin-bottom: 8px; font-weight: bold; font-size: 14px; cursor: pointer; font-family: inherit; border: 1px solid #d0d5dd; background: #fff; color: #222; }
        .auth-menu .sso.fb { background: #1877f2; border-color: #1877f2; color: #fff; }
        .auth-menu .sso:hover { filter: brightness(0.96); }
        .auth-menu .lnk { display: block; width: 100%; background: none; border: 0; padding: 8px 4px; text-align: inherit; cursor: pointer; font-family: inherit; font-size: 14px; color: #0056b3; }
        .auth-menu .lnk.out { color: #a12727; }
        .auth-menu .warn { background: #fff6e5; border: 1px solid #ffe2ab; color: #8a5a00; border-radius: 8px; padding: 8px; font-size: 12px; margin-bottom: 8px; line-height: 1.5; }
 
        .reg-modal { display: none; position: fixed; inset: 0; background: rgba(0,0,0,0.6); z-index: 9000; align-items: center; justify-content: center; padding: 16px; overflow-y: auto; }
        .reg-modal.open { display: flex; }
        .reg-card { background: #fff; border-radius: 14px; padding: 20px; width: 100%; max-width: 420px; box-sizing: border-box; text-align: right; box-shadow: 0 10px 40px rgba(0,0,0,0.35); max-height: 95vh; overflow-y: auto; }
        html[dir="ltr"] .reg-card { text-align: left; }
        .reg-card h3 { margin: 0 0 4px; color: #007bff; }
        .reg-card .reg-sub { margin: 0 0 14px; color: #667085; font-size: 14px; }
        .reg-card input[readonly] { background: #f2f4f7; color: #555; }
        .reg-card .opt { font-weight: normal; color: #98a2b3; font-size: 12px; }
        .reg-card input[type="tel"], .reg-card input[type="email"] { direction: ltr; text-align: right; }
        html[dir="ltr"] .reg-card input[type="tel"], html[dir="ltr"] .reg-card input[type="email"] { text-align: left; }
        .reg-skip { display: block; width: 100%; margin-top: 8px; background: none; border: 0; color: #667085; cursor: pointer; font-family: inherit; font-size: 14px; padding: 8px; }
        .toast { position: fixed; bottom: 18px; left: 50%; transform: translateX(-50%) translateY(30px); background: #1f2937; color: #fff; padding: 12px 18px; border-radius: 12px; box-shadow: 0 8px 24px rgba(0,0,0,0.3); z-index: 9500; opacity: 0; pointer-events: none; transition: all 0.25s ease; max-width: 92vw; text-align: center; font-size: 14px; line-height: 1.6; }
        .toast.show { opacity: 1; transform: translateX(-50%) translateY(0); pointer-events: auto; }
        .toast a { color: #7dffa8; font-weight: bold; }
 
        .lang-switch button {
            border: 2px solid #007bff; background: #fff; color: #007bff; padding: 6px 18px;
            border-radius: 20px; font-weight: bold; cursor: pointer; font-size: 14px;
        }
        .lang-switch button.on { background: #007bff; color: #fff; }
 
        .top-brand-bar { display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 25px; margin-bottom: 30px; }
        .business-card-section {
            background: #ffffff; padding: 10px; border-radius: 12px; width: 100%; max-width: 520px;
            box-sizing: border-box; display: flex; justify-content: center; align-items: center;
            box-shadow: 0 6px 20px rgba(0,0,0,0.15);
        }
        .brand-character-img { width: 100%; height: auto; aspect-ratio: 1 / 1; object-fit: cover; border-radius: 8px; box-shadow: 0 4px 10px rgba(0,0,0,0.1); }
        .brand-logo-img { width: 260px; max-width: 100%; height: 260px; border-radius: 12px; object-fit: cover; box-shadow: 0 4px 15px rgba(0,0,0,0.2); }
 
        h1 { margin: 10px 0 5px 0; color: #222; font-size: 30px; font-weight: bold; }
        h2 { color: #007bff; margin-top: 25px; }
 
        .services-grid, .moves-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-bottom: 20px; }
        a.btn, button.btn {
            display: block; background: #007bff; color: white; padding: 12px; text-decoration: none;
            border-radius: 6px; font-weight: bold; transition: background 0.3s; font-family: inherit;
        }
        a.btn:hover, button.btn:hover { background: #0056b3; }
        button:disabled { opacity: 0.6; cursor: not-allowed; }
 
        .info-box { background: #f4f8ff; border-radius: 8px; padding: 12px 15px; line-height: 1.8; margin-bottom: 20px; }
        .info-box .row { display: flex; justify-content: space-between; border-bottom: 1px dashed #ccd; padding: 3px 0; }
        .info-box .row:last-child { border: 0; }
 
        .emergency-box { border: 2px solid #dc3545; background: #fff5f5; border-radius: 10px; padding: 16px; margin-bottom: 20px; text-align: right; line-height: 1.7; }
        html[dir="ltr"] .emergency-box { text-align: left; }
        .emergency-box h3 { margin: 0 0 8px; color: #b01e2c; font-size: 18px; }
        .emergency-tips { margin: 8px 0 14px; padding-inline-start: 20px; color: #444; }
 
        .faq details { background: #fff; border: 1px solid #e3e3e3; border-radius: 8px; padding: 10px 14px; margin-bottom: 8px; text-align: right; }
        html[dir="ltr"] .faq details { text-align: left; }
        .faq summary { font-weight: bold; cursor: pointer; color: #222; }
        .faq p, .faq ul { margin: 8px 0 0; color: #555; line-height: 1.7; }
        .faq ul { padding-inline-start: 20px; }
 
        .social-links { display: flex; flex-direction: column; align-items: center; gap: 15px; margin: 25px 0; }
        .social-btns-row { display: flex; justify-content: center; gap: 12px; flex-wrap: wrap; }
        .social-btn {
            display: inline-flex; align-items: center; gap: 8px; padding: 10px 18px; border-radius: 6px;
            color: white; text-decoration: none; font-weight: bold; font-size: 14px; box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        }
        .instagram-btn { background: linear-gradient(45deg, #f09433, #e6683c, #dc2743, #cc2366, #bc1888); }
        .tiktok-btn { background: #000000; }
        .whatsapp-btn { background: #25d366; }
        .call-btn { background: #222222; }
        .emergency-wa-btn { background: #dc3545; }
 
        .signature-container {
            display: flex; align-items: center; justify-content: center; gap: 15px; background: #f9f9f9;
            padding: 15px 30px; border-radius: 12px; border: 1px solid #e0e0e0; box-shadow: 0 2px 8px rgba(0,0,0,0.05);
            width: 100%; max-width: 450px; box-sizing: border-box;
        }
        .signature-label { font-size: 18px; color: #333; font-weight: bold; }
        .signature-inline-img { max-height: 120px; max-width: 60%; width: auto; object-fit: contain; }
 
        .gallery-section { margin-top: 30px; background: #f4f8ff; border: 2px solid #007bff; padding: 20px; border-radius: 10px; text-align: right; }
        html[dir="ltr"] .gallery-section { text-align: left; }
        .gallery-toggle-btn {
            background: #007bff; color: #fff; border: none; padding: 10px 18px; border-radius: 6px;
            font-weight: bold; font-size: 14px; cursor: pointer; margin-bottom: 15px; font-family: inherit;
        }
        .gallery-toggle-btn:hover { background: #0056b3; }
        .gallery-upload-box { display: none; background: #ffffff; border: 1px dashed #007bff; border-radius: 8px; padding: 15px; margin-bottom: 20px; }
        .gallery-upload-box.open { display: block; }
        .admin-tools { display: flex; gap: 8px; flex-wrap: wrap; margin-bottom: 12px; }
        .admin-tools button { flex: 1; min-width: 140px; border: none; cursor: pointer; font-size: 14px; }
        .stats-panel { display: none; background: #eef6ff; border: 1px solid #bcd6f5; border-radius: 8px; padding: 12px; margin-bottom: 14px; line-height: 1.9; }
        .stats-panel.open { display: block; }
        .stats-panel b { color: #0056b3; }
 
        .before-after-columns { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; margin-top: 10px; }
        @media (max-width: 520px) {
            .before-after-columns { grid-template-columns: 1fr; }
            .brand-logo-img { height: auto; aspect-ratio: 1 / 1; }
        }
        .ba-col { background: #f9fbff; border: 1px solid #e1e8f5; border-radius: 8px; padding: 8px; }
        .ba-badge { display: inline-block; padding: 3px 10px; border-radius: 12px; font-size: 12px; font-weight: bold; margin-bottom: 8px; }
        .ba-badge.before { background: #fde2e2; color: #a12727; }
        .ba-badge.after { background: #d4f5dd; color: #176b2c; }
 
        .reviews-section { margin-top: 30px; background: #fafafa; border: 2px dashed #007bff; padding: 20px; border-radius: 8px; text-align: right; }
        html[dir="ltr"] .reviews-section, html[dir="ltr"] .form-group, html[dir="ltr"] .review-card, html[dir="ltr"] .filter-container { text-align: left; }
        .form-group { margin-bottom: 15px; text-align: right; }
        html[dir="ltr"] .form-group { text-align: left; }
        .form-group label { display: block; margin-bottom: 5px; font-weight: bold; }
        .form-group input, .form-group select, .form-group textarea {
            width: 100%; padding: 10px; box-sizing: border-box; border: 1px solid #ccc; border-radius: 4px; font-size: 16px; font-family: inherit;
        }
 
        /* ===== בחירת דירוג ===== */
        .rating-picker { background: #fff; border: 1px solid #e3e8f0; border-radius: 12px; padding: 12px 14px; }
        .stars-container { display: flex; justify-content: flex-start; gap: 6px; font-size: 46px; line-height: 1; padding: 2px 0; }
        .star {
            position: relative; display: inline-block; color: #dfe4ec; cursor: pointer; user-select: none;
            -webkit-tap-highlight-color: transparent; touch-action: manipulation;
            transition: transform 0.15s ease; text-shadow: 0 1px 0 rgba(0,0,0,0.04);
        }
        .star .fill {
            position: absolute; top: 0; inset-inline-start: 0; width: 0; overflow: hidden; white-space: nowrap;
            color: #f5a623; pointer-events: none; text-shadow: 0 2px 6px rgba(245,166,35,0.45);
        }
        @media (hover: hover) { .star:hover { transform: scale(1.12); } }
        .star:active { transform: scale(1.18); }
        .star-hint { font-size: 12px; color: #8a93a3; margin-top: 4px; }
        .rating-text { margin-top: 8px; font-weight: bold; color: #b36b00; background: #fff6e5; border: 1px solid #ffe2ab; display: inline-block; padding: 4px 12px; border-radius: 999px; font-size: 14px; min-height: 18px; }
 
        /* ===== הצגת כוכבים בתגובות ===== */
        .stars-display { position: relative; display: inline-block; font-size: 17px; letter-spacing: 2px; line-height: 1; color: #dfe4ec; direction: ltr; unicode-bidi: isolate; white-space: nowrap; vertical-align: middle; }
        .stars-display .fill { position: absolute; top: 0; left: 0; overflow: hidden; white-space: nowrap; color: #f5a623; }
        .rating-pill { display: inline-flex; align-items: center; gap: 8px; background: #fff8ea; border: 1px solid #ffe2ab; padding: 4px 10px; border-radius: 999px; }
        .rating-pill b { color: #b36b00; font-size: 14px; }
 
        /* ===== סיכום דירוגים ===== */
        .rating-summary { display: none; align-items: center; gap: 18px; background: #fff; border: 1px solid #e3e8f0; border-radius: 12px; padding: 14px 16px; margin-bottom: 16px; box-shadow: 0 2px 8px rgba(0,0,0,0.04); }
        .rating-summary.show { display: flex; }
        .rs-score { text-align: center; min-width: 96px; }
        .rs-score .num { font-size: 42px; font-weight: 800; color: #222; line-height: 1; }
        .rs-score .stars-display { font-size: 18px; margin: 6px 0 4px; }
        .rs-score .cnt { font-size: 12px; color: #7b8494; }
        .rs-bars { flex: 1; display: flex; flex-direction: column; gap: 5px; direction: ltr; }
        .rs-row { display: flex; align-items: center; gap: 8px; font-size: 12px; color: #667085; }
        .rs-row .lbl { width: 26px; text-align: right; }
        .rs-track { flex: 1; height: 8px; background: #edf0f5; border-radius: 99px; overflow: hidden; }
        .rs-track i { display: block; height: 100%; background: linear-gradient(90deg, #f7b733, #f5a623); border-radius: 99px; }
        .rs-row .n { width: 24px; text-align: left; }
        @media (max-width: 420px) { .rating-summary { flex-direction: column; } .rs-bars { width: 100%; } }
 
        /* ===== כרטיס תגובה ===== */
        .review-top { display: flex; align-items: center; gap: 10px; flex-wrap: wrap; }
        .avatar { width: 40px; height: 40px; border-radius: 50%; background: linear-gradient(135deg, #007bff, #5aa9ff); color: #fff; font-weight: bold; font-size: 18px; display: flex; align-items: center; justify-content: center; flex: 0 0 auto; }
        .review-meta { flex: 1; min-width: 120px; }
        .review-name { font-weight: bold; color: #222; font-size: 15px; }
        .chip { display: inline-block; font-size: 11px; background: #eaf3ff; color: #0056b3; padding: 2px 8px; border-radius: 99px; margin-top: 3px; }
        .review-text { margin: 10px 0 4px; color: #333; word-break: break-word; line-height: 1.6; }
        .review-date { font-size: 11px; color: #8a93a3; margin-top: 10px; }
        .more-btn { display: block; margin: 8px auto 0; background: #fff; color: #007bff; border: 2px solid #007bff; border-radius: 999px; padding: 8px 22px; font-weight: bold; cursor: pointer; font-family: inherit; font-size: 14px; }
        .more-btn:hover { background: #007bff; color: #fff; }
 
        .other-reviews { background: #f4f8ff; border-radius: 8px; padding: 14px; margin-top: 20px; text-align: center; }
        .other-reviews p { margin: 0 0 10px; font-weight: bold; color: #444; }
        .other-reviews .social-btns-row { gap: 10px; }
        .google-btn { background: #4285f4; }
        .b144-btn { background: #d32f2f; }
 
        .reviews-list { margin-top: 20px; border-top: 1px solid #ddd; padding-top: 15px; }
        .review-card { background: #fff; border: 1px solid #e1e1e1; padding: 12px 15px; border-radius: 6px; margin-bottom: 12px; text-align: right; box-shadow: 0 2px 5px rgba(0,0,0,0.05); }
        html[dir="ltr"] .review-card { text-align: left; }
        .review-header { display: flex; justify-content: space-between; gap: 8px; flex-wrap: wrap; font-weight: bold; font-size: 14px; color: #444; margin-bottom: 5px; }
        .review-images-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(90px, 1fr)); gap: 8px; margin-top: 10px; }
        .review-image { width: 100%; height: 90px; object-fit: cover; border-radius: 6px; display: block; cursor: pointer; transition: transform 0.15s ease; background: #eee; }
        .review-image:hover { transform: scale(1.03); }
 
        .lightbox { display: none; position: fixed; inset: 0; background: rgba(0,0,0,0.85); z-index: 9999; align-items: center; justify-content: center; padding: 20px; }
        .lightbox.open { display: flex; }
        .lightbox img { max-width: 95%; max-height: 90vh; border-radius: 8px; box-shadow: 0 4px 25px rgba(0,0,0,0.5); }
 
        footer { margin-top: 30px; font-size: 13px; color: #777; border-top: 1px solid #eee; padding-top: 15px; }
    </style>
</head>
<body>
 
<div class="container">
 
    <div class="topbar">
        <div class="auth-wrap">
            <button type="button" class="auth-btn" id="authBtn" aria-haspopup="true"></button>
            <div class="auth-menu" id="authMenu"></div>
        </div>
        <div class="lang-switch">
            <button type="button" id="btn-he" class="on" onclick="setLang('he')">עברית</button>
            <button type="button" id="btn-ru" onclick="setLang('ru')">Русский</button>
        </div>
    </div>
 
    <div class="top-brand-bar">
        <div class="business-card-section">
            <img src="1793908727293.jpg" alt="M.R כרטיס ביקור" class="brand-character-img">
        </div>
        <img src="1793908641410.jpg" alt="M.R לוגו" class="brand-logo-img">
    </div>
 
    <h1>M.R. הכל לבית</h1>
    <p data-ru="Комплексный, профессиональный и быстрый сервис от Кирьят-Шмоны до Беэр-Шевы">שירות מקיף, מקצועי ומהיר מקרית שמונה ועד באר שבע</p>
 
    <div class="social-links">
        <div class="social-btns-row">
            <a href="https://wa.me/972559423309?text=שלום%2C%20אשמח%20לקבל%20פרטים%20נוספים" target="_blank" rel="noopener" class="social-btn whatsapp-btn">💬 WhatsApp · 055-9423309</a>
            <a href="tel:+972559423309" class="social-btn call-btn">📞 <span data-ru="Позвонить">התקשר עכשיו</span></a>
            <a href="https://www.instagram.com/m.r26420" target="_blank" rel="noopener" class="social-btn instagram-btn">📸 Instagram @m.r26420</a>
            <a href="https://www.tiktok.com/@m.r26420" target="_blank" rel="noopener" class="social-btn tiktok-btn">🎵 TikTok @m.r26420</a>
        </div>
        <div class="signature-container">
            <span class="signature-label" data-ru="Подпись компании:">חתימת העסק:</span>
            <img src="IMG_20261021_205959.jpg" alt="חתימה" class="signature-inline-img">
        </div>
    </div>
 
    <h2 data-ru="Выберите услугу">בחרו שירות</h2>
    <div class="services-grid">
        <a class="btn" data-ru="🚰 Сантехника" href="https://wa.me/972559423309?text=שלום%2C%20אני%20מעוניין%20בעבודת%20אינסטלציה.%20נא%20להביא%20לי%20בבקשה%20הצעת%20מחיר%2C%20מצורפות%20תמונות%20או%20וידאו%20או%20גם%20וגם%3A">🚰 אינסטלציה</a>
        <a class="btn" data-ru="⚡ Электрика" href="https://wa.me/972559423309?text=שלום%2C%20אני%20מעוניין%20בעבודות%20חשמל.%20נא%20להביא%20לי%20בבקשה%20הצעת%20מחיר%2C%20מצורפות%20תמונות%20או%20וידאו%20או%20גם%20וגם%3A">⚡ חשמל</a>
        <a class="btn" data-ru="🎨 Покраска" href="https://wa.me/972559423309?text=שלום%2C%20אני%20מעוניין%20בעבודת%20צבע.%20נא%20להביא%20לי%20בבקשה%20הצעת%20מחיר%2C%20מצורפות%20תמונות%20או%20וידאו%20או%20גם%20וגם%3A">🎨 צבע</a>
        <a class="btn" data-ru="🛋️ Реставрация мебели" href="https://wa.me/972559423309?text=שלום%2C%20אני%20מעוניין%20בחידוש%20רהיטים.%20נא%20להביא%20לי%20בבקשה%20הצעת%20מחיר%2C%20מצורפות%20תמונות%20או%20וידאו%20או%20גם%20וגם%3A">🛋️ חידוש רהיטים</a>
        <a class="btn" data-ru="🧹 Уборка" href="https://wa.me/972559423309?text=שלום%2C%20אני%20מעוניין%20בניקיון.%20נא%20להביא%20לי%20בבקשה%20הצעת%20מחיר%2C%20מצורפות%20תמונות%20או%20וידאו%20או%20גם%20וגם%3A">🧹 ניקיון</a>
        <a class="btn" data-ru="🧱 Демонтаж" href="https://wa.me/972559423309?text=שלום%2C%20אני%20מעוניין%20בהריסות.%20נא%20להביא%20לי%20בבקשה%20הצעת%20מחיר%2C%20מצורפות%20תמונות%20או%20וידאו%20או%20גם%20וגם%3A">🧱 הריסות</a>
        <a class="btn" data-ru="📐 Ремонт" href="https://wa.me/972559423309?text=שלום%2C%20אני%20מעוניין%20בשיפוצים.%20נא%20להביא%20לי%20בבקשה%20הצעת%20מחיר%2C%20מצורפות%20תמונות%20או%20וידאו%20או%20גם%20וגם%3A">📐 שיפוצים</a>
        <a class="btn" data-ru="🪚 Гипсокартон" href="https://wa.me/972559423309?text=שלום%2C%20אני%20מעוניין%20בעבודות%20גבס.%20נא%20להביא%20לי%20בבקשה%20הצעת%20מחיר%2C%20מצורפות%20תמונות%20או%20וידאו%20או%20גם%20וגם%3A">🪚 עבודות גבס</a>
    </div>
 
    <h2 data-ru="🚚 Перевозки">🚚 הובלות</h2>
    <div class="moves-grid">
        <a class="btn" data-ru="🚛 Большие перевозки" href="https://wa.me/972559423309?text=שלום%2C%20אני%20מעוניין%20בהובלות%20גדולות.%20נא%20להביא%20לי%20בבקשה%20הצעת%20מחיר%2C%20מצורפות%20תמונות%20או%20וידאו%20או%20גם%20וגם%3A">🚛 הובלות גדולות</a>
        <a class="btn" data-ru="📦 Малые перевозки" href="https://wa.me/972559423309?text=שלום%2C%20אני%20מעוניין%20בהובלות%20קטנות.%20נא%20להביא%20לי%20בבקשה%20הצעת%20מחיר%2C%20מצורפות%20תמונות%20או%20וידאו%20או%20גם%20וגם%3A">📦 הובלות קטנות</a>
        <a class="btn" data-ru="🛋️ Перевозка одного предмета мебели" href="https://wa.me/972559423309?text=שלום%2C%20אני%20מעוניין%20בהובלת%20רהיט%20אחד.%20נא%20להביא%20לי%20בבקשה%20הצעת%20מחיר%2C%20מצורפות%20תמונות%20או%20וידאו%20או%20גם%20וגם%3A">🛋️ הובלת רהיט אחד</a>
        <a class="btn" data-ru="🏢 Перевозки офисов" href="https://wa.me/972559423309?text=שלום%2C%20אני%20מעוניין%20בהובלות%20משרדים.%20נא%20להביא%20לי%20בבקשה%20הצעת%20מחיר%2C%20מצורפות%20תמונות%20או%20וידאו%20או%20גם%20וגם%3A">🏢 הובלות משרדים</a>
    </div>
 
    <h2 data-ru="📍 Район работы">📍 אזור פעילות</h2>
    <div class="info-box" data-ru="Работаем <b>от Кирьят-Шмоны до Беэр-Шевы</b>">אנחנו פעילים <b>מקרית שמונה ועד באר שבע</b></div>
 
    <h2 data-ru="🕒 Часы работы">🕒 שעות פעילות</h2>
    <div class="info-box">
        <div class="row"><span data-ru="Воскресенье – четверг">ראשון – חמישי</span><b>08:00 – 20:00</b></div>
        <div class="row"><span data-ru="Пятница">שישי</span><b>09:00 – 14:00</b></div>
        <div class="row"><span data-ru="Суббота">שבת</span><b style="color:#a12727" data-ru="Только экстренные случаи">מקרה חירום בלבד</b></div>
    </div>
 
    <h2 data-ru="🚨 Срочный вызов">🚨 שירות חירום</h2>
    <div class="emergency-box">
        <h3 data-ru="Что включает срочный вызов и как подготовиться заранее:">מה כולל שירות חירום ואיך נערכים מראש:</h3>
        <ul class="emergency-tips" data-ru="<li><b>Когда обращаться:</b> протечка/прорыв воды, короткое замыкание или искрение, срочный ремонт или экстренная перевозка.</li><li><b>Как мы работаем:</b> быстрая оценка ситуации и выезд по возможности, прозрачное согласование условий заранее.</li><li><b>Что отправить сразу:</b> город, этаж/доступ и фото или видео проблемы (если это безопасно).</li>">
            <li><b>מתי פונים:</b> פיצוץ מים או נזילה פעילה, קצר/תקלת חשמל, מפגע בטיחותי או הובלה דחופה.</li>
            <li><b>איך זה עובד:</b> תעדוף מהיר, בירור פרטים מראש ותיאום ברור לפני יציאה/תחילת עבודה.</li>
            <li><b>מה כדאי לשלוח מיד:</b> עיר וכתובת/קומה, ותמונה או סרטון קצר (רק אם בטוח לצלם).</li>
        </ul>
 
        <div class="form-group">
            <label for="emergencyType" data-ru="Тип экстренного случая:">סוג קריאת החירום:</label>
            <select id="emergencyType">
                <option value="נזילה / פיצוץ מים" data-ru="Прорыв воды / утечка">נזילה / פיצוץ מים</option>
                <option value="תקלת חשמל / קצר" data-ru="Проблема с электричеством / замыкание">תקלת חשמל / קצר</option>
                <option value="מפגע / תיקון דחוף" data-ru="Срочный ремонт / опасность">מפגע / תיקון דחוף</option>
                <option value="הובלה / פינוי דחוף" data-ru="Срочная перевозка">הובלה / פינוי דחוף</option>
            </select>
        </div>
 
        <div class="form-group">
            <label for="emergencyCity" data-ru="Город и район:">עיר / אזור:</label>
            <input type="text" id="emergencyCity" placeholder="למשל: כרמיאל / חיפה / צפון" data-ru-ph="Например: Кармиэль, Хайфа...">
        </div>
 
        <div class="social-btns-row">
            <a id="emergencyWaBtn" href="https://wa.me/972559423309" target="_blank" rel="noopener" class="social-btn emergency-wa-btn">
                🚨 <span data-ru="Отправить срочный запрос в WhatsApp">שלח קריאת חירום בוואטסאפ</span>
            </a>
            <a href="tel:+972559423309" class="social-btn call-btn">
                📞 <span data-ru="Срочный звонок">חיוג חירום מיידי</span>
            </a>
        </div>
    </div>
      <!-- גלריית עבודות לפני ואחרי -->
    <div class="gallery-section">
        <h2 style="margin-top: 0;" data-ru="📸 Галерея работ: До и После">📸 גלריית עבודות: לפני ואחרי</h2>
 
        <button type="button" class="gallery-toggle-btn" id="toggleGalleryUploadBtn" data-ru="➕ Добавить фото работы (До / После)">
            ➕ הוסף תמונות עבודה (לפני / אחרי)
        </button>
 
        <div class="gallery-upload-box" id="galleryUploadBox">
            <h3 style="margin-top: 0; color: #007bff;" data-ru="Панель администратора:">פאנל ניהול (לבעל העסק בלבד):</h3>
 
            <div class="form-group">
                <label for="galleryPin" data-ru="Пароль администратора:">קוד מנהל:</label>
                <input type="password" id="galleryPin" autocomplete="off" placeholder="הכנס קוד מנהל" data-ru-ph="Введите пароль">
            </div>
 
            <div class="admin-tools">
                <button type="button" class="btn" id="statsBtn" data-ru="📊 Статистика посещений">📊 סטטיסטיקת כניסות</button>
                <button type="button" class="btn" id="backupBtn" style="background:#6f42c1" data-ru="💾 Скачать резервную копию">💾 הורד גיבוי נתונים</button>
            </div>
            <div class="stats-panel" id="statsPanel"></div>
 
            <h3 style="color: #007bff;" data-ru="Загрузить новую работу в галерею:">העלאת עבודה חדשה לגלריה:</h3>
            <form id="galleryForm">
                <div class="form-group">
                    <label for="galleryCategory" data-ru="Категория работы:">קטגוריית העבודה:</label>
                    <select id="galleryCategory" required>
                        <option value="" data-ru="Выберите услугу...">בחר שירות...</option>
                        <option value="אינסטלציה" data-ru="Сантехника">אינסטלציה</option>
                        <option value="חשמל" data-ru="Электрика">חשמל</option>
                        <option value="צבע" data-ru="Покраска">צבע</option>
                        <option value="חידוש רהיטים" data-ru="Реставрация мебели">חידוש רהיטים</option>
                        <option value="ניקיון" data-ru="Уборка">ניקיון</option>
                        <option value="הריסות" data-ru="Демонтаж">הריסות</option>
                        <option value="שיפוצים" data-ru="Ремонт">שיפוצים</option>
                        <option value="עבודות גבס" data-ru="Гипсокартон">עבודות גבס</option>
                        <option value="הובלות גדולות" data-ru="Большие перевозки">הובלות גדולות</option>
                        <option value="הובלות קטנות" data-ru="Малые перевозки">הובלות קטנות</option>
                        <option value="הובלת רהיט אחד" data-ru="Перевозка одного предмета мебели">הובלת רהיט אחד</option>
                        <option value="הובלות משרדים" data-ru="Перевозки офисов">הובלות משרדים</option>
                    </select>
                </div>
 
                <div class="form-group">
                    <label for="galleryTitle" data-ru="Краткое описание работы:">תיאור קצר של העבודה:</label>
                    <input type="text" id="galleryTitle" required maxlength="120" placeholder="למשל: שיפוץ חדר אמבטיה / צביעת דירה בכרמיאל" data-ru-ph="Например: Ремонт ванной / Покраска квартиры">
                </div>
 
                <div class="form-group">
                    <label for="beforeImages" data-ru="Фото ДО работы (до 10 фото):">תמונות לפני העבודה (עד 10 תמונות):</label>
                    <input type="file" id="beforeImages" accept="image/*" multiple required>
                </div>
 
                <div class="form-group">
                    <label for="afterImages" data-ru="Фото ПОСЛЕ работы (до 10 фото):">תמונות אחרי העבודה (עד 10 תמונות):</label>
                    <input type="file" id="afterImages" accept="image/*" multiple required>
                </div>
 
                <button type="submit" class="btn" id="gallerySubmitBtn" style="background: #007bff; width: 100%; border: none; cursor: pointer; font-size: 16px;"></button>
            </form>
        </div>
 
        <div class="filter-container" style="text-align: right; margin-bottom: 15px;">
            <label for="filterGalleryCategory" style="font-weight: bold; margin-left: 10px;" data-ru="Фильтр галереи по категории:">סנן עבודות לפי קטגוריה:</label>
            <select id="filterGalleryCategory" style="width: 200px; max-width: 100%; padding: 5px;">
                <option value="all" data-ru="Показать все">הצג הכל</option>
                <option value="אינסטלציה" data-ru="Сантехника">אינסטלציה</option>
                <option value="חשמל" data-ru="Электрика">חשמל</option>
                <option value="צבע" data-ru="Покраска">צבע</option>
                <option value="חידוש רהיטים" data-ru="Реставрация мебели">חידוש רהיטים</option>
                <option value="ניקיון" data-ru="Уборка">ניקיון</option>
                <option value="הריסות" data-ru="Демонтаж">הריסות</option>
                <option value="שיפוצים" data-ru="Ремонт">שיפוצים</option>
                <option value="עבודות גבס" data-ru="Гипсокартон">עבודות גבס</option>
                <option value="הובלות גדולות" data-ru="Большие перевозки">הובלות גדולות</option>
                <option value="הובלות קטנות" data-ru="Малые перевозки">הובלות קטנות</option>
                <option value="הובלת רהיט אחד" data-ru="Перевозка одного предмета мебели">הובלת רהיט אחד</option>
                <option value="הובלות משרדים" data-ru="Перевозки офисов">הובלות משרדים</option>
            </select>
        </div>
 
        <div class="reviews-list" id="galleryList"></div>
    </div>
 
    <h2 data-ru="❓ Частые вопросы">❓ שאלות נפוצות</h2>
    <div class="faq">
        <details>
            <summary data-ru="Как получить расчёт стоимости и что отправить?">איך מקבלים הצעת מחיר ומה כדאי לשלוח?</summary>
            <div data-ru="<p>Нажмите на кнопку нужной услуги – откроется WhatsApp с готовым сообщением. Отправьте:</p><ul><li>Короткое описание работы</li><li>Фото или видео</li><li>Город и адрес</li><li>Желаемую дату и срочность</li></ul><p>Для перевозок также: адрес загрузки и выгрузки, этаж и лифт, список вещей.</p>">
                <p>לוחצים על כפתור השירות הרצוי ונפתח וואטסאפ עם הודעה מוכנה. כדאי לשלוח:</p>
                <ul>
                    <li>תיאור קצר של העבודה</li>
                    <li>תמונות או וידאו</li>
                    <li>עיר וכתובת</li>
                    <li>תאריך מבוקש והאם זה דחוף</li>
                </ul>
                <p>להובלות גם: כתובת איסוף ויעד, קומה ומעלית, ורשימת פריטים.</p>
            </div>
        </details>
        <details>
            <summary data-ru="В каких районах и в какие часы вы работаете?">באילו אזורים ובאילו שעות אתם עובדים?</summary>
            <p data-ru="От Кирьят-Шмоны до Беэр-Шевы. Вс–чт 8:00–20:00, пт 9:00–14:00.">מקרית שמונה ועד באר שבע. ראשון–חמישי 8:00–20:00, שישי 9:00–14:00.</p>
        </details>
        <details>
            <summary data-ru="Вы работаете в субботу и в срочных случаях?">האם עובדים בשבת ובמקרים דחופים?</summary>
            <p data-ru="В субботу – только экстренные случаи. Напишите в WhatsApp и укажите, что это срочно.">בשבת אנחנו עובדים במקרי חירום בלבד. שלחו הודעה בוואטסאפ וכתבו שזה דחוף.</p>
        </details>
    </div>
 
    <div class="reviews-section">
        <h2 data-ru="⭐ Отзывы клиентов и оценки">⭐ תגובות לקוחות ודירוגים</h2>
        <h3 data-ru="✍️ Оставьте отзыв и оцените нас:">✍️ השאר תגובה ודרג אותנו:</h3>
 
        <form id="reviewForm">
            <div class="form-group">
                <label for="reviewerName" data-ru="Полное имя:">שם מלא:</label>
                <input type="text" id="reviewerName" required maxlength="60" placeholder="הכנס את שמך" data-ru-ph="Введите ваше имя">
            </div>
 
            <div class="form-group">
                <label for="reviewCategory" data-ru="Выберите категорию:">בחר קטגוריה:</label>
                <select id="reviewCategory" required>
                    <option value="" data-ru="Выберите услугу...">בחר שירות...</option>
                    <option value="אינסטלציה" data-ru="Сантехника">אינסטלציה</option>
                    <option value="חשמל" data-ru="Электрика">חשמל</option>
                    <option value="צבע" data-ru="Покраска">צבע</option>
                    <option value="חידוש רהיטים" data-ru="Реставрация мебели">חידוש רהיטים</option>
                    <option value="ניקיון" data-ru="Уборка">ניקיון</option>
                    <option value="הריסות" data-ru="Демонтаж">הריסות</option>
                    <option value="שיפוצים" data-ru="Ремонт">שיפוצים</option>
                    <option value="עבודות גבס" data-ru="Гипсокартон">עבודות גבס</option>
                    <option value="הובלות גדולות" data-ru="Большие перевозки">הובלות גדולות</option>
                    <option value="הובלות קטנות" data-ru="Малые перевозки">הובלות קטנות</option>
                    <option value="הובלת רהיט אחד" data-ru="Перевозка одного предмета мебели">הובלת רהיט אחד</option>
                    <option value="הובלות משרדים" data-ru="Перевозки офисов">הובלות משרדים</option>
                </select>
            </div>
 
            <div class="form-group">
                <label data-ru="Оценка звёздами (нажмите на звезду):">דירוג כוכבים (לחץ על כוכב לבחירה):</label>
                <div class="rating-picker">
                <div class="stars-container" id="starPicker">
                    <span class="star">★<span class="fill">★</span></span>
                    <span class="star">★<span class="fill">★</span></span>
                    <span class="star">★<span class="fill">★</span></span>
                    <span class="star">★<span class="fill">★</span></span>
                    <span class="star">★<span class="fill">★</span></span>
                </div>
                <div class="star-hint" data-ru="Нажмите на левую или правую половину звезды, чтобы выбрать половинку">לחיצה על חצי כוכב בוחרת חצי דירוג</div>
                <div class="rating-text" id="ratingText"></div>
                </div>
                <input type="hidden" id="reviewRating" value="5">
            </div>
 
            <div class="form-group">
                <label for="reviewText" data-ru="Ваш отзыв:">התגובה שלך:</label>
                <textarea id="reviewText" rows="3" required maxlength="1000" placeholder="כתוב כאן את חוות דעתך..." data-ru-ph="Напишите здесь свой отзыв..."></textarea>
            </div>
 
            <div class="form-group">
                <label for="reviewImages" data-ru="Прикрепите фото работы (до 10 фото):">צרף תמונות להוכחת העבודה (עד 10 תמונות):</label>
                <input type="file" id="reviewImages" accept="image/*" multiple>
            </div>
 
            <button type="submit" class="btn" id="submitBtn" style="background: #28a745; width: 100%; border: none; cursor: pointer; font-size: 16px;"></button>
        </form>
 
        <div class="other-reviews">
            <p data-ru="Хотите оставить отзыв и в других местах?">רוצים לכתוב עלינו גם בגוגל או ב-144?</p>
            <div class="social-btns-row">
                <a class="social-btn google-btn" href="https://www.google.com/maps?cid=16449588355030326794" target="_blank" rel="noopener" data-ru="⭐ Отзыв в Google">⭐ ביקורת בגוגל</a>
                <a class="social-btn b144-btn" href="https://www.b144.co.il/b144_sip/401D0D1A4370655D4011001240/" target="_blank" rel="noopener" data-ru="📒 Отзыв в 144">📒 ביקורת ב-144</a>
            </div>
        </div>
 
        <div style="margin-top: 35px;">
            <div class="rating-summary" id="ratingSummary"></div>
            <div class="filter-container" style="text-align: right; margin-bottom: 15px;">
                <label for="filterCategory" style="font-weight: bold; margin-left: 10px;" data-ru="Фильтр отзывов по категории:">סנן תגובות לפי קטגוריה:</label>
                <select id="filterCategory" style="width: 200px; max-width: 100%; padding: 5px;">
                    <option value="all" data-ru="Показать все">הצג הכל</option>
                    <option value="אינסטלציה" data-ru="Сантехника">אינסטלציה</option>
                    <option value="חשמל" data-ru="Электрика">חשמל</option>
                    <option value="צבע" data-ru="Покраска">צבע</option>
                    <option value="חידוש רהיטים" data-ru="Реставрация мебели">חידוש רהיטים</option>
                    <option value="ניקיון" data-ru="Уборка">ניקיון</option>
                    <option value="הריסות" data-ru="Демонтаж">הריסות</option>
                    <option value="שיפוצים" data-ru="Ремонт">שיפוצים</option>
                    <option value="עבודות גבס" data-ru="Гипсокартон">עבודות גבס</option>
                    <option value="הובלות גדולות" data-ru="Большие перевозки">הובלות גדולות</option>
                    <option value="הובלות קטנות" data-ru="Малые перевозки">הובלות קטנות</option>
                    <option value="הובלת רהיט אחד" data-ru="Перевозка одного предмета мебели">הובלת רהיט אחד</option>
                    <option value="הובלות משרדים" data-ru="Перевозки офисов">הובלות משרדים</option>
                </select>
            </div>
            <div class="reviews-list" id="reviewsList"></div>
        </div>
    </div>
 
    <footer>Matan Richter © M.R. הכל לבית</footer>
</div>
 
<!-- חלון השלמת הרשמה (נפתח רק אחרי כניסה עם Google / Facebook) -->
<div class="reg-modal" id="regModal" role="dialog" aria-modal="true" aria-labelledby="regTitle">
    <div class="reg-card">
        <h3 id="regTitle"></h3>
        <p class="reg-sub" id="regSub"></p>
        <form id="regForm" novalidate>
            <div class="form-group">
                <label for="regName"><span data-ru="Имя">שם</span> <span class="opt" data-ru="(необязательно)">(לא חובה)</span></label>
                <input type="text" id="regName" autocomplete="name" maxlength="60">
            </div>
            <div class="form-group">
                <label for="regEmail" data-ru="Эл. почта (Gmail)">מייל (ג'ימייל)</label>
                <input type="email" id="regEmail" autocomplete="email" maxlength="120">
            </div>
            <div class="form-group">
                <label for="regPhone" data-ru="Телефон *">מספר טלפון *</label>
                <input type="tel" id="regPhone" autocomplete="tel" inputmode="tel" maxlength="20" placeholder="050-1234567">
            </div>
            <div class="form-group">
                <label for="regAddress" data-ru="Адрес *">כתובת / מיקום *</label>
                <input type="text" id="regAddress" autocomplete="street-address" maxlength="160" data-ru-ph="Город, улица, дом" placeholder="עיר, רחוב ומספר">
            </div>
            <button type="submit" class="btn" id="regSubmit" style="background:#28a745; width:100%; border:none; cursor:pointer; font-size:16px;"></button>
            <button type="button" class="reg-skip" id="regSkip" data-ru="Не сейчас">לא עכשיו</button>
        </form>
    </div>
</div>
 
<div class="toast" id="toast" role="status" aria-live="polite"></div>
 
<div class="lightbox" id="lightbox">
    <img id="lightboxImg" src="" alt="">
</div>
<!-- Firebase SDKs (נטענים בסוף הדף כדי שהאתר יופיע מהר) -->
<script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-database-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-analytics-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-auth-compat.js"></script>
 
<script>
    /* ================= הגדרות ================= */
    // העלאת תמונות ראשית: ImgBB
    const IMGBB_API_KEY = "7b4b0bd1f4a6019c1bb0172dd143e46d";
 
    // גיבוי תמונות: Cloudinary (העלאה ללא סוד, דרך Unsigned Upload Preset)
    // כדי להפעיל: ב-Cloudinary ← Settings ← Upload ← Upload presets ← Add preset ← Signing mode: Unsigned,
    // ואז הדבק כאן את שם ה-preset. כל עוד זה ריק, הגיבוי ל-Cloudinary כבוי והאתר ממשיך לעבוד רגיל עם ImgBB.
    const CLOUDINARY_CLOUD_NAME = "ve1iculn";
    const CLOUDINARY_UPLOAD_PRESET = "l5javtcs";
 
    const ADMIN_GALLERY_PIN = "MR26420";
    const WA_NUMBER = "972559423309";
 
    const firebaseConfig = {
        apiKey: "AIzaSyAieBn464qAvryWZNCGYqVay80uL4ZyeO4",
        authDomain: "mr-services26.firebaseapp.com",
        databaseURL: "https://mr-services26-default-rtdb.firebaseio.com",
        projectId: "mr-services26",
        storageBucket: "mr-services26.firebasestorage.app",
        messagingSenderId: "714546209261",
        appId: "1:714546209261:web:0f552aa41b3d7cf78fc7e4",
        measurementId: "G-TWH4JPSX6N"
    };
 
    let database = null, reviewsRef = null, galleryRef = null, usersRef = null, auth = null;
    try {
        if (!firebase.apps.length) firebase.initializeApp(firebaseConfig);
        database = firebase.database();
        reviewsRef = database.ref('reviews');
        galleryRef = database.ref('gallery');
        usersRef = database.ref('users');
    } catch (e) {
        console.error('Firebase init failed', e);
    }
    try { auth = firebase.auth(); } catch (e) { console.warn('Auth unavailable', e); }
    // Google Analytics (ספירת כניסות, מכשירים, מדינות וכו')
    try { firebase.analytics(); } catch (e) { console.warn('Analytics unavailable', e); }
 
    let allReviews = [];
    let allGallery = [];
    let lang = 'he';
    const PAGE = 10;
    let reviewsShown = PAGE, galleryShown = 6;
 
    const $ = id => document.getElementById(id);
    const reviewForm = $('reviewForm');
    const reviewsList = $('reviewsList');
    const filterCategory = $('filterCategory');
    const reviewRatingInput = $('reviewRating');
    const ratingText = $('ratingText');
    const stars = document.querySelectorAll('#starPicker .star');
    const submitBtn = $('submitBtn');
    const galleryForm = $('galleryForm');
    const galleryList = $('galleryList');
    const filterGalleryCategory = $('filterGalleryCategory');
    const gallerySubmitBtn = $('gallerySubmitBtn');
    const toggleGalleryUploadBtn = $('toggleGalleryUploadBtn');
    const galleryUploadBox = $('galleryUploadBox');
    const emergencyTypeEl = $('emergencyType');
    const emergencyCityEl = $('emergencyCity');
    const emergencyWaBtn = $('emergencyWaBtn');
    const statsBtn = $('statsBtn');
    const backupBtn = $('backupBtn');
    const statsPanel = $('statsPanel');
 
    const M = {
        he: {
            labels: ['', 'גרוע', 'לא טוב', 'סביר', 'טוב', 'מעולה'],
            rating: v => `${M.he.labels[Math.ceil(v)]} · ${v} מתוך 5`,
            reviewsWord: n => n === 1 ? 'חוות דעת אחת' : `${n} חוות דעת`,
            more: 'הצג עוד',
            send: 'פרסם תגובה באתר ושלח לוואטסאפ 🚀',
            sending: 'מעלה תמונות ושולח... ⏳',
            loading: 'טוען תגובות...',
            empty: 'אין עדיין תגובות להצגה בקטגוריה זו.',
            fill: 'אנא מלא את כל השדות בטופס בצורה תקינה.',
            max: 'ניתן להעלות עד 10 תמונות בלבד.',
            err: 'שגיאה בשמירת התגובה. אנא נסה שוב.',
            alt: 'תמונת עבודה',
            galSend: 'פרסם עבודה בגלריה (לפני ואחרי) 📸',
            galSending: 'מעלה תמונות לגלריה... ⏳',
            galLoading: 'טוען עבודות מהגלריה...',
            galEmpty: 'אין עדיין עבודות להצגה בקטגוריה זו.',
            galBadPin: 'קוד מנהל שגוי. רק בעל העסק יכול להשתמש בפאנל זה.',
            galNeedImgs: 'אנא בחר לפחות תמונה אחת של "לפני" ותמונה אחת של "אחרי".',
            galErr: 'שגיאה בהעלאת העבודה לגלריה. אנא נסה שוב.',
            dbErr: 'לא ניתן לטעון נתונים כרגע. נסו לרענן את הדף.',
            login: 'כניסה', logout: 'התנתקות', hello: n => `שלום, ${n}`,
            menuTitle: 'כניסה להרשמה מהירה', menuSub: 'אפשר להירשם בקליק, ואפשר גם להמשיך להשתמש באתר בלי להירשם.',
            withGoogle: 'המשך עם Google', withFacebook: 'המשך עם Facebook', editDetails: 'עריכת הפרטים שלי',
            inApp: 'אתם גולשים מתוך אפליקציה (אינסטגרם / טיקטוק / פייסבוק). כניסה עם Google לא תעבוד שם. פתחו את האתר בדפדפן הרגיל (Chrome / Safari) או היכנסו עם Facebook.',
            regTitleNew: 'עוד רגע אתם רשומים 🎉', regTitleEdit: 'עריכת הפרטים שלי',
            regSubNew: 'נשארו רק כמה פרטים כדי שנוכל לחזור אליכם:', regSubEdit: 'עדכנו את הפרטים ושמרו.',
            regSave: 'שמור והירשם ✅', regSaveEdit: 'שמור שינויים', regSaving: 'שומר... ⏳',
            phoneBad: 'מספר הטלפון לא תקין. הזינו מספר עם 9 עד 15 ספרות.', emailBad: 'כתובת המייל לא תקינה.', addrBad: 'אנא הזינו כתובת / מיקום.',
            regErr: 'שגיאה בשמירת הפרטים. נסו שוב.', authErr: 'הכניסה נכשלה. נסו שוב.', authExists: 'כבר קיים חשבון עם אותו מייל בשיטת כניסה אחרת. היכנסו באותה שיטה שבה נרשמתם קודם.',
            authUnavailable: 'שירות ההרשמה אינו זמין כרגע.',
            toastRegistered: 'נרשמתם בהצלחה! ברוכים הבאים ✅', toastSaved: 'הפרטים נשמרו ✅', toastBye: 'התנתקתם. להתראות!', toastWelcome: n => `ברוכים השבים, ${n} 👋`,
            toastSend: 'לחצו כאן לשליחת הודעת ההרשמה בוואטסאפ',
            before: 'לפני העבודה',
            after: 'אחרי העבודה',
            statsTitle: 'סטטיסטיקת כניסות',
            statTotal: 'סה״כ כניסות', statUnique: 'מבקרים ייחודיים (מכשירים)', statToday: 'כניסות היום', statWeek: 'כניסות ב-7 הימים האחרונים',
            statsErr: 'לא ניתן לקרוא סטטיסטיקה (בדוק את חוקי Firebase).',
            backupDone: 'הגיבוי ירד למכשיר.',
            backupErr: 'שגיאה ביצירת הגיבוי.'
        },
        ru: {
            labels: ['', 'Плохо', 'Не очень', 'Нормально', 'Хорошо', 'Отлично'],
            rating: v => `${M.ru.labels[Math.ceil(v)]} · ${v} из 5`,
            reviewsWord: n => `Отзывов: ${n}`,
            more: 'Показать ещё',
            send: 'Опубликовать отзыв и отправить в WhatsApp 🚀',
            sending: 'Загрузка фото и отправка... ⏳',
            loading: 'Загрузка отзывов...',
            empty: 'В этой категории пока нет отзывов.',
            fill: 'Пожалуйста, заполните все поля формы.',
            max: 'Можно загрузить не более 10 фото.',
            err: 'Ошибка сохранения отзыва. Попробуйте ещё раз.',
            alt: 'Фото работы',
            galSend: 'Опубликовать работу (До и После) 📸',
            galSending: 'Загрузка фото в галерею... ⏳',
            galLoading: 'Загрузка галереи...',
            galEmpty: 'В этой категории пока нет работ.',
            galBadPin: 'Неверный пароль администратора.',
            galNeedImgs: 'Выберите хотя бы одно фото «До» и одно фото «После».',
            galErr: 'Ошибка сохранения в галерею. Попробуйте ещё раз.',
            dbErr: 'Не удалось загрузить данные. Обновите страницу.',
            login: 'Войти', logout: 'Выйти', hello: n => `Здравствуйте, ${n}`,
            menuTitle: 'Быстрая регистрация', menuSub: 'Можно зарегистрироваться в один клик или пользоваться сайтом без регистрации.',
            withGoogle: 'Продолжить с Google', withFacebook: 'Продолжить с Facebook', editDetails: 'Изменить мои данные',
            inApp: 'Вы открыли сайт внутри приложения (Instagram / TikTok / Facebook). Вход через Google там не работает. Откройте сайт в обычном браузере (Chrome / Safari) или войдите через Facebook.',
            regTitleNew: 'Почти готово 🎉', regTitleEdit: 'Мои данные',
            regSubNew: 'Осталось указать несколько данных, чтобы мы могли с вами связаться:', regSubEdit: 'Обновите данные и сохраните.',
            regSave: 'Сохранить и зарегистрироваться ✅', regSaveEdit: 'Сохранить изменения', regSaving: 'Сохранение... ⏳',
            phoneBad: 'Неверный номер телефона. Введите от 9 до 15 цифр.', emailBad: 'Неверный адрес почты.', addrBad: 'Укажите адрес / местоположение.',
            regErr: 'Ошибка сохранения данных. Попробуйте ещё раз.', authErr: 'Не удалось войти. Попробуйте ещё раз.', authExists: 'Аккаунт с этой почтой уже существует с другим способом входа. Войдите тем способом, которым регистрировались.',
            authUnavailable: 'Регистрация сейчас недоступна.',
            toastRegistered: 'Вы успешно зарегистрированы! Добро пожаловать ✅', toastSaved: 'Данные сохранены ✅', toastBye: 'Вы вышли. До свидания!', toastWelcome: n => `С возвращением, ${n} 👋`,
            toastSend: 'Нажмите здесь, чтобы отправить сообщение о регистрации в WhatsApp',
            before: 'ДО работы',
            after: 'ПОСЛЕ работы',
            statsTitle: 'Статистика посещений',
            statTotal: 'Всего посещений', statUnique: 'Уникальные посетители (устройства)', statToday: 'Посещений сегодня', statWeek: 'Посещений за 7 дней',
            statsErr: 'Не удалось прочитать статистику (проверьте правила Firebase).',
            backupDone: 'Резервная копия скачана.',
            backupErr: 'Ошибка создания резервной копии.'
        }
    };
 
    /* ================= כלים ================= */
    function escapeHTML(str) {
        if (str === undefined || str === null) return '';
        return String(str).replace(/[&<>'"]/g,
            tag => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', "'": '&#39;', '"': '&quot;' }[tag] || tag));
    }
 
    function isSafeUrl(u) {
        return typeof u === 'string' && /^https:\/\//i.test(u);
    }
 
    function openLightbox(url) {
        $('lightboxImg').src = url;
        $('lightbox').classList.add('open');
    }
    function closeLightbox() {
        $('lightbox').classList.remove('open');
        $('lightboxImg').src = '';
    }
    $('lightbox').addEventListener('click', closeLightbox);
    document.addEventListener('keydown', e => { if (e.key === 'Escape') closeLightbox(); });
 
    toggleGalleryUploadBtn.addEventListener('click', () => galleryUploadBox.classList.toggle('open'));
 
    // יוצר תמונה עם גיבוי אוטומטי: אם הקישור הראשי נכשל, עובר לקישור הגיבוי
    function makeImg(url, backupUrl, alt) {
        const img = document.createElement('img');
        img.className = 'review-image';
        img.loading = 'lazy';
        img.decoding = 'async';
        img.alt = alt || '';
        img.src = url;
        let usedBackup = false;
        img.addEventListener('error', () => {
            if (!usedBackup && isSafeUrl(backupUrl)) {
                usedBackup = true;
                img.src = backupUrl;
            }
        });
        img.addEventListener('click', () => openLightbox(img.currentSrc || img.src));
        return img;
    }
 
    function buildImgGrid(urls, backups, alt) {
        const grid = document.createElement('div');
        grid.className = 'review-images-grid';
        (Array.isArray(urls) ? urls : []).forEach((u, i) => {
            if (!isSafeUrl(u)) return;
            const b = Array.isArray(backups) ? backups[i] : '';
            grid.appendChild(makeImg(u, b, alt));
        });
        return grid;
    }
 
    /* ================= אימוג'ים/כוכבים ================= */
    function updateEmergencyLink() {
        if (!emergencyTypeEl || !emergencyCityEl || !emergencyWaBtn) return;
        const selectedOption = emergencyTypeEl.options[emergencyTypeEl.selectedIndex];
        const typeText = (lang === 'ru' && selectedOption && selectedOption.dataset.ru)
            ? selectedOption.dataset.ru : emergencyTypeEl.value;
        const cityText = emergencyCityEl.value.trim() || (lang === 'ru' ? 'не указан' : 'לא צוין');
        const msg = lang === 'ru'
            ? `🚨 СРОЧНЫЙ ВЫЗОВ – M.R.\nТип случая: ${typeText}\nГород/район: ${cityText}\nПрикрепляю фото/видео и детали:`
            : `🚨 קריאת חירום – M.R. הכל לבית\nסוג המקרה: ${typeText}\nעיר/אזור: ${cityText}\nמצרף תמונה/וידאו ופרטים:`;
        emergencyWaBtn.href = `https://wa.me/${WA_NUMBER}?text=${encodeURIComponent(msg)}`;
    }
 
    function setLang(l) {
        lang = l;
        try { localStorage.setItem('lang', l); } catch (e) {}
        document.documentElement.lang = l;
        document.documentElement.dir = (l === 'ru') ? 'ltr' : 'rtl';
        $('btn-he').classList.toggle('on', l === 'he');
        $('btn-ru').classList.toggle('on', l === 'ru');
 
        document.querySelectorAll('[data-ru]').forEach(el => {
            if (el.dataset.he === undefined) el.dataset.he = el.innerHTML;
            el.innerHTML = (l === 'ru') ? el.dataset.ru : el.dataset.he;
        });
        document.querySelectorAll('[data-ru-ph]').forEach(el => {
            if (el.dataset.hePh === undefined) el.dataset.hePh = el.placeholder;
            el.placeholder = (l === 'ru') ? el.dataset.ruPh : el.dataset.hePh;
        });
        document.title = (l === 'ru') ? 'M.R. Всё для дома' : 'M.R. הכל לבית';
 
        ratingText.innerHTML = M[l].rating(reviewRatingInput.value);
        if (!submitBtn.disabled) submitBtn.innerHTML = M[l].send;
        if (!gallerySubmitBtn.disabled) gallerySubmitBtn.innerHTML = M[l].galSend;
        updateEmergencyLink();
        renderAuthUI();
        renderGallery();
        renderReviews();
        if (statsPanel.classList.contains('open') && lastStats) renderStats(lastStats);
    }
 
    function catLabel(cat) {
        if (lang !== 'ru') return cat;
        const opt = Array.from($('reviewCategory').options).find(o => o.value === cat);
        return opt && opt.dataset.ru ? opt.dataset.ru : cat;
    }
 
    function paintStars(val) {
        reviewRatingInput.value = val;
        ratingText.innerHTML = M[lang].rating(val);
        stars.forEach((s, i) => {
            const part = Math.max(0, Math.min(1, val - i));
            s.querySelector('.fill').style.width = (part * 100) + '%';
        });
    }
 
    stars.forEach((star, i) => {
        star.addEventListener('click', (e) => {
            const r = star.getBoundingClientRect();
            const rtl = document.documentElement.dir === 'rtl';
            const frac = rtl ? (r.right - e.clientX) / r.width : (e.clientX - r.left) / r.width;
            paintStars(i + (frac <= 0.5 ? 0.5 : 1));
        });
    });
 
    function normRating(r) {
        const n = parseFloat(r);
        return isFinite(n) ? Math.min(5, Math.max(0.5, Math.round(n * 2) / 2)) : 5;
    }
    function starsDisplay(rating) {
        const pct = (normRating(rating) / 5) * 100;
        return `<span class="stars-display" aria-hidden="true">★★★★★<span class="fill" style="width:${pct}%">★★★★★</span></span>`;
    }
    function getStarsHTML(rating) {
        const n = normRating(rating);
        return `<span class="rating-pill" title="${n}/5">${starsDisplay(n)}<b>${n}</b></span>`;
    }
    function renderSummary(list) {
        const box = $('ratingSummary');
        const rated = list.filter(r => r && r.rating !== undefined);
        if (!rated.length) { box.classList.remove('show'); box.innerHTML = ''; return; }
        const dist = [0, 0, 0, 0, 0, 0];
        let sum = 0;
        rated.forEach(r => { const n = normRating(r.rating); sum += n; dist[Math.min(5, Math.max(1, Math.round(n)))]++; });
        const avg = Math.round((sum / rated.length) * 10) / 10;
        let bars = '';
        for (let k = 5; k >= 1; k--) {
            const w = Math.round((dist[k] / rated.length) * 100);
            bars += `<div class="rs-row"><span class="lbl">${k}★</span><div class="rs-track"><i style="width:${w}%"></i></div><span class="n">${dist[k]}</span></div>`;
        }
        box.innerHTML = `<div class="rs-score"><div class="num">${avg.toFixed(1)}</div>${starsDisplay(avg)}<div class="cnt">${M[lang].reviewsWord(rated.length)}</div></div><div class="rs-bars">${bars}</div>`;
        box.classList.add('show');
    }
      /* ================= העלאת תמונות + גיבוי ================= */
    // מקטין תמונות גדולות מהמצלמה (מהיר יותר בסלולר ומונע תקיעות)
    async function compressImage(file) {
        try {
            if (!file.type.startsWith('image/') || file.type === 'image/gif') return file;
            const MAX = 1600;
            const bmp = await createImageBitmap(file);
            const scale = Math.min(1, MAX / Math.max(bmp.width, bmp.height));
            if (scale === 1 && file.size < 1.5 * 1024 * 1024) { bmp.close && bmp.close(); return file; }
            const canvas = document.createElement('canvas');
            canvas.width = Math.round(bmp.width * scale);
            canvas.height = Math.round(bmp.height * scale);
            canvas.getContext('2d').drawImage(bmp, 0, 0, canvas.width, canvas.height);
            bmp.close && bmp.close();
            const blob = await new Promise(res => canvas.toBlob(res, 'image/jpeg', 0.85));
            return blob || file;
        } catch (e) {
            return file; // אם הדפדפן לא תומך, מעלים את המקור
        }
    }
 
    async function uploadToImgBB(file) {
        const formData = new FormData();
        formData.append('image', file);
        const res = await fetch(`https://api.imgbb.com/1/upload?key=${encodeURIComponent(IMGBB_API_KEY)}`, { method: 'POST', body: formData });
        const data = await res.json();
        if (!res.ok || !data.success || !data.data || !data.data.url) throw new Error('ImgBB upload failed');
        return data.data.url;
    }
 
    async function uploadToCloudinary(file) {
        if (!CLOUDINARY_CLOUD_NAME || !CLOUDINARY_UPLOAD_PRESET) throw new Error('Cloudinary not configured');
        const formData = new FormData();
        formData.append('file', file);
        formData.append('upload_preset', CLOUDINARY_UPLOAD_PRESET);
        const res = await fetch(`https://api.cloudinary.com/v1_1/${encodeURIComponent(CLOUDINARY_CLOUD_NAME)}/image/upload`, { method: 'POST', body: formData });
        const data = await res.json();
        if (!res.ok || !data.secure_url) throw new Error('Cloudinary upload failed');
        return data.secure_url;
    }
 
    // מעלה לשני השירותים במקביל. מחזיר {url, backup}. נכשל רק אם שניהם נכשלו.
    async function uploadImage(originalFile) {
        const file = await compressImage(originalFile);
        const cloudinaryOn = !!(CLOUDINARY_CLOUD_NAME && CLOUDINARY_UPLOAD_PRESET);
        const [a, b] = await Promise.allSettled([
            uploadToImgBB(file),
            cloudinaryOn ? uploadToCloudinary(file) : Promise.reject(new Error('off'))
        ]);
        const imgbb = a.status === 'fulfilled' ? a.value : '';
        const cloud = b.status === 'fulfilled' ? b.value : '';
        if (!imgbb && !cloud) throw new Error('All uploads failed');
        return { url: imgbb || cloud, backup: imgbb ? cloud : '' };
    }
 
    async function uploadMany(files) {
        const urls = [], backups = [];
        for (const f of files) {
            const r = await uploadImage(f);
            urls.push(r.url);
            backups.push(r.backup || '');
        }
        return { urls, backups, hasBackup: backups.some(Boolean) };
    }
 
    /* ================= ספירת כניסות ================= */
    function incr(ref) {
        return ref.transaction(v => (v || 0) + 1);
    }
    function trackVisit() {
        if (!database) return;
        try {
            // פעם אחת לכל ביקור (לא נספר שוב ברענון בתוך אותו ביקור)
            if (sessionStorage.getItem('mrCounted')) return;
            sessionStorage.setItem('mrCounted', '1');
        } catch (e) { /* גלישה פרטית: ממשיכים לספור */ }
 
        const now = new Date();
        const day = now.getFullYear() + '-' + String(now.getMonth() + 1).padStart(2, '0') + '-' + String(now.getDate()).padStart(2, '0');
        incr(database.ref('stats/totalVisits')).catch(() => {});
        incr(database.ref('stats/daily/' + day)).catch(() => {});
 
        let isNewDevice = true;
        try {
            if (localStorage.getItem('mrVisitor')) isNewDevice = false;
            else localStorage.setItem('mrVisitor', String(Date.now()));
        } catch (e) {}
        if (isNewDevice) incr(database.ref('stats/uniqueVisitors')).catch(() => {});
    }
 
    let lastStats = null;
    function renderStats(s) {
        const m = M[lang];
        statsPanel.innerHTML =
            `<div><b>📊 ${m.statsTitle}</b></div>` +
            `<div>${m.statTotal}: <b>${s.total}</b></div>` +
            `<div>${m.statUnique}: <b>${s.unique}</b></div>` +
            `<div>${m.statToday}: <b>${s.today}</b></div>` +
            `<div>${m.statWeek}: <b>${s.week}</b></div>`;
    }
    function pinOk() {
        if ($('galleryPin').value.trim() !== ADMIN_GALLERY_PIN) {
            alert(M[lang].galBadPin);
            return false;
        }
        return true;
    }
    function ymd(d) {
        return d.getFullYear() + '-' + String(d.getMonth() + 1).padStart(2, '0') + '-' + String(d.getDate()).padStart(2, '0');
    }
    statsBtn.addEventListener('click', async () => {
        if (!pinOk()) return;
        try {
            const snap = await database.ref('stats').once('value');
            const v = snap.val() || {};
            const daily = v.daily || {};
            const today = ymd(new Date());
            let week = 0;
            for (let i = 0; i < 7; i++) {
                const d = new Date(); d.setDate(d.getDate() - i);
                week += daily[ymd(d)] || 0;
            }
            lastStats = { total: v.totalVisits || 0, unique: v.uniqueVisitors || 0, today: daily[today] || 0, week };
            statsPanel.classList.add('open');
            renderStats(lastStats);
        } catch (e) {
            console.error(e);
            alert(M[lang].statsErr);
        }
    });
 
    backupBtn.addEventListener('click', async () => {
        if (!pinOk()) return;
        try {
            const [r, g, s] = await Promise.all([
                database.ref('reviews').once('value'),
                database.ref('gallery').once('value'),
                database.ref('stats').once('value')
            ]);
            const backup = { createdAt: new Date().toISOString(), reviews: r.val() || {}, gallery: g.val() || {}, stats: s.val() || {} };
            const blob = new Blob([JSON.stringify(backup, null, 2)], { type: 'application/json' });
            const a = document.createElement('a');
            a.href = URL.createObjectURL(blob);
            a.download = 'mr-backup-' + ymd(new Date()) + '.json';
            document.body.appendChild(a);
            a.click();
            a.remove();
            setTimeout(() => URL.revokeObjectURL(a.href), 2000);
            alert(M[lang].backupDone);
        } catch (e) {
            console.error(e);
            alert(M[lang].backupErr);
        }
    });
      /* ================= גלריית לפני ואחרי ================= */
    function renderGallery() {
        galleryList.innerHTML = '';
        const selectedFilter = filterGalleryCategory.value;
        const filtered = selectedFilter === 'all' ? allGallery : allGallery.filter(item => item && item.category === selectedFilter);
 
        if (filtered.length === 0) {
            galleryList.innerHTML = `<p style="color: #777; text-align: center; padding: 10px;">${M[lang].galEmpty}</p>`;
            return;
        }
 
        filtered.slice(0, galleryShown).forEach(item => {
            if (!item) return;
            const card = document.createElement('div');
            card.className = 'review-card';
            card.innerHTML = `
                <div class="review-header">
                    <span>🛠️ ${escapeHTML(item.title)} <span style="color: #007bff; font-weight: normal;">(${escapeHTML(catLabel(item.category))})</span></span>
                    <span style="font-size: 11px; color: #888; font-weight: normal;">📅 ${escapeHTML(item.date || '')}</span>
                </div>
                <div class="before-after-columns">
                    <div class="ba-col"><span class="ba-badge before">${M[lang].before}</span><div data-slot="before"></div></div>
                    <div class="ba-col"><span class="ba-badge after">${M[lang].after}</span><div data-slot="after"></div></div>
                </div>`;
            card.querySelector('[data-slot="before"]').appendChild(buildImgGrid(item.beforeUrls, item.beforeBackup, M[lang].before));
            card.querySelector('[data-slot="after"]').appendChild(buildImgGrid(item.afterUrls, item.afterBackup, M[lang].after));
            galleryList.appendChild(card);
        });
        if (filtered.length > galleryShown) {
            const more = document.createElement('button');
            more.type = 'button'; more.className = 'more-btn'; more.textContent = M[lang].more;
            more.addEventListener('click', () => { galleryShown += 6; renderGallery(); });
            galleryList.appendChild(more);
        }
    }
    filterGalleryCategory.addEventListener('change', () => { galleryShown = 6; renderGallery(); });
 
    galleryList.innerHTML = `<p style="color: #777; text-align: center; padding: 10px;">${M[lang].galLoading}</p>`;
    if (galleryRef) {
        galleryRef.limitToLast(60).on('value', (snapshot) => {
            const data = snapshot.val();
            allGallery = [];
            if (data) Object.keys(data).forEach(key => { if (data[key]) allGallery.unshift(data[key]); });
            renderGallery();
        }, (err) => {
            console.error(err);
            galleryList.innerHTML = `<p style="color: #a12727; text-align: center; padding: 10px;">${M[lang].dbErr}</p>`;
        });
    }
 
    galleryForm.addEventListener('submit', async function(e) {
        e.preventDefault();
        if (!pinOk()) return;
 
        const category = $('galleryCategory').value;
        const title = $('galleryTitle').value.trim();
        const beforeFiles = Array.from($('beforeImages').files || []);
        const afterFiles = Array.from($('afterImages').files || []);
 
        if (!category || !title) { alert(M[lang].fill); return; }
        if (beforeFiles.length === 0 || afterFiles.length === 0) { alert(M[lang].galNeedImgs); return; }
        if (beforeFiles.length > 10 || afterFiles.length > 10) { alert(M[lang].max); return; }
 
        gallerySubmitBtn.disabled = true;
        gallerySubmitBtn.innerHTML = M[lang].galSending;
 
        try {
            const before = await uploadMany(beforeFiles);
            const after = await uploadMany(afterFiles);
            const entry = {
                category, title,
                beforeUrls: before.urls,
                afterUrls: after.urls,
                date: new Date().toLocaleDateString(lang === 'ru' ? 'ru-RU' : 'he-IL'),
                createdAt: Date.now()
            };
            if (before.hasBackup) entry.beforeBackup = before.backups;
            if (after.hasBackup) entry.afterBackup = after.backups;
            await galleryRef.push(entry);
 
            galleryForm.reset();
            galleryUploadBox.classList.remove('open');
        } catch (err) {
            console.error(err);
            alert(M[lang].galErr);
        } finally {
            gallerySubmitBtn.disabled = false;
            gallerySubmitBtn.innerHTML = M[lang].galSend;
        }
    });
 
    /* ================= תגובות לקוחות ================= */
    function renderReviews() {
        reviewsList.innerHTML = '';
        const selectedFilter = filterCategory.value;
        const filtered = selectedFilter === 'all' ? allReviews : allReviews.filter(r => r && r.category === selectedFilter);
        renderSummary(filtered);
 
        if (filtered.length === 0) {
            reviewsList.innerHTML = `<p style="color: #777; text-align: center; padding: 10px;">${M[lang].empty}</p>`;
            return;
        }
 
        const frag = document.createDocumentFragment();
        filtered.slice(0, reviewsShown).forEach(review => {
            if (!review) return;
            const card = document.createElement('div');
            card.className = 'review-card';
            const initial = escapeHTML((Array.from(String(review.name || '?').trim())[0] || '?').toUpperCase());
            card.innerHTML = `
                <div class="review-top">
                    <div class="avatar">${initial}</div>
                    <div class="review-meta">
                        <div class="review-name">${escapeHTML(review.name)}</div>
                        <span class="chip">${escapeHTML(catLabel(review.category))}</span>
                    </div>
                    ${getStarsHTML(review.rating)}
                </div>
                <p class="review-text">${escapeHTML(review.text)}</p>
                <div data-slot="imgs"></div>
                <div class="review-date">📅 ${escapeHTML(review.date || '')}</div>`;
            if (Array.isArray(review.imageUrls) && review.imageUrls.length > 0) {
                card.querySelector('[data-slot="imgs"]').appendChild(buildImgGrid(review.imageUrls, review.imageBackups, M[lang].alt));
            }
            frag.appendChild(card);
        });
        reviewsList.appendChild(frag);
        if (filtered.length > reviewsShown) {
            const more = document.createElement('button');
            more.type = 'button'; more.className = 'more-btn'; more.textContent = M[lang].more;
            more.addEventListener('click', () => { reviewsShown += PAGE; renderReviews(); });
            reviewsList.appendChild(more);
        }
    }
    filterCategory.addEventListener('change', () => { reviewsShown = PAGE; renderReviews(); });
 
    reviewsList.innerHTML = `<p style="color: #777; text-align: center; padding: 10px;">${M[lang].loading}</p>`;
    if (reviewsRef) {
        reviewsRef.limitToLast(100).on('value', (snapshot) => {
            const data = snapshot.val();
            allReviews = [];
            if (data) Object.keys(data).forEach(key => { if (data[key]) allReviews.unshift(data[key]); });
            renderReviews();
        }, (err) => {
            console.error(err);
            reviewsList.innerHTML = `<p style="color: #a12727; text-align: center; padding: 10px;">${M[lang].dbErr}</p>`;
        });
    }
 
    reviewForm.addEventListener('submit', async function(e) {
        e.preventDefault();
 
        const name = $('reviewerName').value.trim();
        const category = $('reviewCategory').value;
        const rating = Math.min(5, Math.max(0.5, parseFloat(reviewRatingInput.value) || 5));
        const text = $('reviewText').value.trim();
        const files = Array.from($('reviewImages').files || []);
 
        if (!name || !category || !text) { alert(M[lang].fill); return; }
        if (files.length > 10) { alert(M[lang].max); return; }
 
        submitBtn.disabled = true;
        submitBtn.innerHTML = M[lang].sending;
 
        let saved = false;
        try {
            const up = files.length ? await uploadMany(files) : { urls: [], backups: [], hasBackup: false };
            const newReview = {
                name, category, rating, text,
                imageUrls: up.urls,
                date: new Date().toLocaleDateString(lang === 'ru' ? 'ru-RU' : 'he-IL'),
                createdAt: Date.now()
            };
            if (up.hasBackup) newReview.imageBackups = up.backups;
            await reviewsRef.push(newReview);
            saved = true;
 
            reviewForm.reset();
            paintStars(5);
            prefillReviewName();
        } catch (err) {
            console.error(err);
            alert(M[lang].err);
        } finally {
            submitBtn.disabled = false;
            submitBtn.innerHTML = M[lang].send;
        }
 
        if (saved) {
            // נפתח אחרי שהכל נשמר. אם הדפדפן חוסם חלון קופץ, מנווטים באותו חלון.
            const waText = lang === 'ru'
                ? `⭐ Новый отзыв на сайте M.R.\nИмя: ${name}\nУслуга: ${category}\nОценка: ${rating}/5\nОтзыв: ${text}`
                : `⭐ תגובה חדשה באתר M.R. הכל לבית\nשם: ${name}\nשירות: ${category}\nדירוג: ${rating}/5\nתגובה: ${text}`;
            const waUrl = `https://wa.me/${WA_NUMBER}?text=${encodeURIComponent(waText)}`;
            const w = window.open(waUrl, '_blank');
            if (w) { try { w.opener = null; } catch (e) {} }
            else window.location.href = waUrl;
        }
    });
 
    emergencyTypeEl.addEventListener('change', updateEmergencyLink);
    emergencyCityEl.addEventListener('input', updateEmergencyLink);
  /* ================= הרשמה / כניסה (Google + Facebook) ================= */
    let currentUser = null, currentProfile = null;
    const authBtn = $('authBtn'), authMenu = $('authMenu'), regModal = $('regModal'), regForm = $('regForm');
    const regName = $('regName'), regEmail = $('regEmail'), regPhone = $('regPhone'), regAddress = $('regAddress');
    const regSubmit = $('regSubmit'), regSkip = $('regSkip'), toastEl = $('toast');
    let regIsEdit = false, toastTimer = null;
    const IN_APP = /Instagram|FBAN|FBAV|FB_IAB|TikTok|musical_ly|Line\/|Snapchat/i.test(navigator.userAgent || '');
 
    function toast(html, ms) {
        toastEl.innerHTML = html;
        toastEl.classList.add('show');
        clearTimeout(toastTimer);
        toastTimer = setTimeout(() => toastEl.classList.remove('show'), ms || 4000);
    }
    function displayName() {
        const raw = (currentProfile && currentProfile.name) || (currentUser && (currentUser.displayName || (currentUser.email || '').split('@')[0])) || '';
        return String(raw).trim().split(/\s+/)[0] || '';
    }
    function providerLabel(u) {
        const id = u && u.providerData && u.providerData[0] && u.providerData[0].providerId;
        return id === 'facebook.com' ? 'Facebook' : (id === 'google.com' ? 'Google' : (id || ''));
    }
    function renderAuthUI() {
        const m = M[lang];
        // כפתור + תפריט
        if (currentUser) {
            const nm = displayName() || m.login;
            authBtn.innerHTML = `<span class="mini-avatar">${escapeHTML((Array.from(nm)[0] || '?').toUpperCase())}</span><span class="nm">${escapeHTML(nm)}</span>`;
            authMenu.innerHTML = `<h4>${escapeHTML(m.hello(nm))}</h4><p>${escapeHTML(currentUser.email || '')}</p>
                <button type="button" class="lnk" id="menuEdit">✏️ ${m.editDetails}</button>
                <button type="button" class="lnk out" id="menuOut">🚪 ${m.logout}</button>`;
            $('menuEdit').addEventListener('click', () => { authMenu.classList.remove('open'); openRegModal(true); });
            $('menuOut').addEventListener('click', doSignOut);
        } else {
            authBtn.innerHTML = `<span class="mini-avatar">👤</span><span class="nm">${m.login}</span>`;
            authMenu.innerHTML = `<h4>${m.menuTitle}</h4><p>${m.menuSub}</p>
                ${IN_APP ? `<div class="warn">${m.inApp}</div>` : ''}
                <button type="button" class="sso" id="ssoGoogle">🟢 ${m.withGoogle}</button>
                <button type="button" class="sso fb" id="ssoFb">📘 ${m.withFacebook}</button>`;
            $('ssoGoogle').addEventListener('click', () => signIn('google'));
            $('ssoFb').addEventListener('click', () => signIn('facebook'));
        }
        // טקסטי החלון
        $('regTitle').textContent = regIsEdit ? m.regTitleEdit : m.regTitleNew;
        $('regSub').textContent = regIsEdit ? m.regSubEdit : m.regSubNew;
        if (!regSubmit.disabled) regSubmit.innerHTML = regIsEdit ? m.regSaveEdit : m.regSave;
    }
 
    authBtn.addEventListener('click', (e) => { e.stopPropagation(); authMenu.classList.toggle('open'); });
    authMenu.addEventListener('click', e => e.stopPropagation());
    document.addEventListener('click', () => authMenu.classList.remove('open'));
 
    async function signIn(kind) {
        authMenu.classList.remove('open');
        if (!auth) { alert(M[lang].authUnavailable); return; }
        const provider = kind === 'facebook' ? new firebase.auth.FacebookAuthProvider() : new firebase.auth.GoogleAuthProvider();
        if (kind === 'facebook') provider.addScope('email');
        try {
            await auth.signInWithPopup(provider);
        } catch (err) {
            const code = err && err.code;
            if (code === 'auth/popup-closed-by-user' || code === 'auth/cancelled-popup-request') return;
            if (code === 'auth/popup-blocked' || code === 'auth/operation-not-supported-in-this-environment') {
                try { await auth.signInWithRedirect(provider); return; } catch (e2) { console.error(e2); }
            }
            console.error(err);
            alert(code === 'auth/account-exists-with-different-credential' ? M[lang].authExists : M[lang].authErr);
        }
    }
    async function doSignOut() {
        authMenu.classList.remove('open');
        try { await auth.signOut(); toast(M[lang].toastBye, 2500); } catch (e) { console.error(e); }
    }
 
    function prefillReviewName() {
        const el = $('reviewerName');
        if (el && !el.value && currentUser) el.value = ((currentProfile && currentProfile.name) || currentUser.displayName || '').trim();
    }
 
    function normalizePhone(raw) {
        const cleaned = String(raw || '').replace(/[^\d+]/g, '');
        const digits = cleaned.replace(/\D/g, '');
        if (digits.length < 9 || digits.length > 15) return null;
        return cleaned.startsWith('+') ? '+' + digits : digits;
    }
    function phoneToWa(phone) {
        const d = phone.replace(/\D/g, '');
        if (phone.startsWith('+')) return d;
        if (d.startsWith('972')) return d;
        if (d.startsWith('0')) return '972' + d.slice(1);
        return d;
    }
 
    function openRegModal(isEdit) {
        if (!currentUser) return;
        regIsEdit = !!isEdit;
        const p = currentProfile || {};
        regName.value = p.name || currentUser.displayName || '';
        regEmail.value = p.email || currentUser.email || '';
        regEmail.readOnly = !!currentUser.email;
        regPhone.value = p.phone || '';
        regAddress.value = p.address || '';
        renderAuthUI();
        regModal.classList.add('open');
        setTimeout(() => (regPhone.value ? regAddress : regPhone).focus(), 50);
    }
    function closeRegModal() { regModal.classList.remove('open'); }
    regSkip.addEventListener('click', () => {
        try { sessionStorage.setItem('mrRegSkip', '1'); } catch (e) {}
        closeRegModal();
    });
 
    function notifyOwner(profile) {
        // ההודעה נפתחת בוואטסאפ של הנרשם, מוכנה לשליחה אליך, ומספר הטלפון שלו יופיע אצלך אוטומטית
        const msg = `🆕 הרשמה חדשה באתר M.R. הכל לבית\nשם: ${profile.name || '-'}\nטלפון: ${profile.phone}\nמייל: ${profile.email}\nכתובת: ${profile.address}\nנרשם דרך: ${profile.provider || '-'}\nוואטסאפ ללקוח: https://wa.me/${phoneToWa(profile.phone)}`;
        const url = `https://wa.me/${WA_NUMBER}?text=${encodeURIComponent(msg)}`;
        const w = window.open(url, '_blank');
        if (w) { try { w.opener = null; } catch (e) {} }
        else toast(`${M[lang].toastRegistered}<br><a href="${url}" target="_blank" rel="noopener">${M[lang].toastSend}</a>`, 15000);
    }
 
    regForm.addEventListener('submit', async (e) => {
        e.preventDefault();
        const m = M[lang];
        if (!currentUser || !usersRef) return;
        const name = regName.value.trim() || currentUser.displayName || '';
        const email = regEmail.value.trim();
        const phone = normalizePhone(regPhone.value);
        const address = regAddress.value.trim();
        if (!/^\S+@\S+\.\S+$/.test(email)) { alert(m.emailBad); return; }
        if (!phone) { alert(m.phoneBad); regPhone.focus(); return; }
        if (address.length < 3) { alert(m.addrBad); regAddress.focus(); return; }
 
        const isNew = !currentProfile;
        regSubmit.disabled = true;
        regSubmit.innerHTML = m.regSaving;
        try {
            const now = Date.now();
            const profile = {
                name, email, phone, address,
                provider: providerLabel(currentUser),
                createdAt: (currentProfile && currentProfile.createdAt) || now,
                updatedAt: now, lastLogin: now
            };
            await usersRef.child(currentUser.uid).set(profile);
            currentProfile = profile;
            closeRegModal();
            if (isNew) {
                incr(database.ref('stats/registrations')).catch(() => {});
                try { firebase.analytics().logEvent('sign_up', { method: profile.provider }); } catch (e2) {}
                toast(m.toastRegistered, 5000);
                notifyOwner(profile);
            } else {
                toast(m.toastSaved, 2500);
            }
            prefillReviewName();
        } catch (err) {
            console.error(err);
            alert(m.regErr);
        } finally {
            regSubmit.disabled = false;
            renderAuthUI();
        }
    });
 
    if (auth) {
        auth.getRedirectResult().catch(err => { console.error(err); if (err && err.code === 'auth/account-exists-with-different-credential') alert(M[lang].authExists); });
        auth.onAuthStateChanged(async (user) => {
            currentUser = user || null;
            currentProfile = null;
            if (!user) { closeRegModal(); renderAuthUI(); return; }
            let readFailed = false;
            try {
                const snap = await usersRef.child(user.uid).once('value');
                currentProfile = snap.val() || null;
            } catch (e) { readFailed = true; console.warn('profile read failed', e); }
            renderAuthUI();
            if (currentProfile) {
                usersRef.child(user.uid + '/lastLogin').set(Date.now()).catch(() => {});
                try {
                    if (!sessionStorage.getItem('mrWelcomed')) { sessionStorage.setItem('mrWelcomed', '1'); toast(M[lang].toastWelcome(displayName()), 2500); }
                } catch (e) {}
            } else if (!readFailed) {
                let skipped = false;
                try { skipped = !!sessionStorage.getItem('mrRegSkip'); } catch (e) {}
                if (!skipped) openRegModal(false);
            }
            prefillReviewName();
        });
    }
 
    /* ================= אתחול ================= */
    let savedLang = 'he';
    try {
        const stored = localStorage.getItem('lang');
        if (stored === 'he' || stored === 'ru') savedLang = stored;
    } catch (e) {}
    paintStars(5);
    setLang(savedLang);
    trackVisit();
</script>
</body>
</html>
 
