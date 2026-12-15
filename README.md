<!DOCTYPE html>
<html lang="he" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>M.R. הכל לבית</title>
    <meta name="description" content="M.R. הכל לבית – אינסטלציה, חשמל, צבע, שיפוצים, הובלות וניקיון מקרית שמונה ועד באר שבע.">
    <meta property="og:title" content="M.R. הכל לבית – שיפוצים, אינסטלציה, חשמל והובלות">
    <meta property="og:description" content="שירות מקיף, מקצועי ומהיר מקרית שמונה ועד באר שבע">
    <meta property="og:type" content="website">
    <meta name="theme-color" content="#1a73e8">
    <link rel="canonical" href="https://matan26420.github.io/M.R--/">
    <meta property="og:image" content="https://matan26420.github.io/M.R--/1793908727293.jpg">
<script type="application/ld+json">
    {
      "@context": "https://schema.org",
      "@type": "HomeAndConstructionBusiness",
      "name": "M.R. הכל לבית",
      "description": "אינסטלציה, חשמל, צבע, חידוש רהיטים, ניקיון, הריסות, שיפוצים, גבס והובלות מקריית שמונה ועד באר שבע",
      "telephone": "+972559423309",
      "areaServed": ["קריית שמונה", "באר שבע", "ישראל"],
      "openingHoursSpecification": [
        {
          "@type": "OpeningHoursSpecification",
          "dayOfWeek": ["Sunday", "Monday", "Tuesday", "Wednesday", "Thursday"],
          "opens": "08:00",
          "closes": "20:00"
        },
        {
          "@type": "OpeningHoursSpecification",
          "dayOfWeek": "Friday",
          "opens": "09:00",
          "closes": "14:00"
        }
      ]
    }
</script>
<link rel="preconnect" href="https://www.gstatic.com" crossorigin>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Heebo:wght@400;500;700;800&display=swap" rel="stylesheet">
<link rel="preconnect" href="https://mr-services26-default-rtdb.firebaseio.com" crossorigin>
<link rel="dns-prefetch" href="https://api.imgbb.com">
<link rel="dns-prefetch" href="https://api.cloudinary.com">
<style>
    html {
        scroll-behavior: smooth;
    }

    body {
        font-family: 'Heebo', 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        background: #1d2733;
        color: #333;
        margin: 0;
        padding: 14px;
        text-align: center;
        min-height: 100vh;
        overflow-x: hidden;
        line-height: 1.65;
    }

    body::before {
        content: '';
        position: fixed;
        inset: 0;
        z-index: -1;
        background: linear-gradient(rgba(0, 0, 0, 0.42), rgba(0, 0, 0, 0.42)),
                    url('21215792-729b-4a30-ac73-18f9a904b58c.jpg') center / cover no-repeat;
    }
    .container {
        max-width: 680px;
        margin: 0 auto;
        background: #fff;
        padding: 26px;
        border-radius: 22px;
        box-shadow: 0 20px 60px rgba(0,0,0,.28);
    }

    h1 {
        font-size: 30px;
        font-weight: 800;
        color: #0f2a47;
        margin: 6px 0 4px;
        letter-spacing: -.3px;
    }

    .container > p {
        color: #5b6675;
        font-size: 16px;
        margin: 0 0 6px;
    }

    h2 {
        color: #0f2a47;
        font-size: 21px;
        font-weight: 800;
        text-align: start;
        margin: 34px 0 14px;
        padding-inline-start: 12px;
        border-inline-start: 5px solid #1a73e8;
    }
    .topbar {
        display: flex;
        justify-content: space-between;
        align-items: center;
        gap: 10px;
        margin-bottom: 12px;
        position: relative;
        flex-wrap: wrap;
    }

    .lang-switch {
        display: flex;
        justify-content: center;
        gap: 8px;
        direction: ltr;
    }

    .lang-switch button {
        border: 2px solid #1a73e8;
        background: #fff;
        color: #1a73e8;
        padding: 6px 18px;
        border-radius: 20px;
        font-weight: bold;
        cursor: pointer;
        font-size: 14px;
    }

    .lang-switch button.on {
        background: #1a73e8;
        color: #fff;
    }
    .top-nav-tabs {
        display: grid;
        grid-template-columns: repeat(4, 1fr);
        gap: 8px;
        margin: 12px 0 20px;
        background: #f3f7fd;
        padding: 6px;
        border-radius: 14px;
        border: 1px solid #dce8f8;
    }

    .top-nav-tabs button {
        border: 0;
        background: transparent;
        color: #0f2a47;
        padding: 10px 6px;
        border-radius: 10px;
        font-weight: 800;
        font-size: 13.5px;
        cursor: pointer;
        font-family: inherit;
        transition: background .15s, color .15s, box-shadow .15s;
    }

    .top-nav-tabs button.on {
        background: #1a73e8;
        color: #fff;
        box-shadow: 0 3px 10px rgba(26,115,232,.25);
    }

    .top-nav-tabs button.em-tab-btn {
        background: #fdecee;
        color: #b01e2c;
        border: 1px solid #f4b6bd;
    }

    .top-nav-tabs button.em-tab-btn.on {
        background: #dc2626;
        color: #fff;
        border-color: #dc2626;
        box-shadow: 0 4px 14px rgba(220,38,38,.35);
    }
    .page-view {
        display: none;
    }

    .page-view.active {
        display: block;
    }

    .auth-wrap {
        position: relative;
    }

    .auth-btn {
        display: inline-flex;
        align-items: center;
        gap: 8px;
        background: #fff;
        color: #1a73e8;
        border: 2px solid #1a73e8;
        padding: 5px 14px;
        border-radius: 999px;
        font-weight: bold;
        font-size: 14px;
        cursor: pointer;
        font-family: inherit;
        max-width: 190px;
    }

    .auth-btn .nm {
        overflow: hidden;
        text-overflow: ellipsis;
        white-space: nowrap;
    }

    .mini-avatar {
        width: 24px;
        height: 24px;
        border-radius: 50%;
        background: linear-gradient(135deg, #007bff, #5aa9ff);
        color: #fff;
        display: inline-flex;
        align-items: center;
        justify-content: center;
        font-size: 13px;
        flex: 0 0 auto;
    }
    .auth-menu {
        display: none;
        position: absolute;
        top: calc(100% + 8px);
        inset-inline-start: 0;
        width: 290px;
        max-width: 85vw;
        background: #fff;
        border: 1px solid #e3e8f0;
        border-radius: 12px;
        box-shadow: 0 10px 30px rgba(0,0,0,0.2);
        padding: 14px;
        z-index: 50;
        text-align: right;
    }

    html[dir="ltr"] .auth-menu {
        text-align: left;
    }

    .auth-menu.open {
        display: block;
    }

    .auth-menu h4 {
        margin: 0 0 6px;
        font-size: 15px;
        color: #222;
    }

    .auth-menu p {
        margin: 0 0 10px;
        font-size: 12px;
        color: #667085;
        line-height: 1.5;
    }
    .auth-menu .sso {
        display: flex;
        align-items: center;
        justify-content: center;
        gap: 8px;
        width: 100%;
        box-sizing: border-box;
        border-radius: 8px;
        padding: 10px;
        margin-bottom: 8px;
        font-weight: bold;
        font-size: 14px;
        cursor: pointer;
        font-family: inherit;
        border: 1px solid #d0d5dd;
        background: #fff;
        color: #222;
    }

    .auth-menu .lnk {
        display: block;
        width: 100%;
        background: none;
        border: 0;
        padding: 8px 4px;
        text-align: inherit;
        cursor: pointer;
        font-family: inherit;
        font-size: 14px;
        color: #0056b3;
    }

    .auth-menu .lnk.out {
        color: #a12727;
    }

    .auth-menu .warn {
        background: #fff6e5;
        border: 1px solid #ffe2ab;
        color: #8a5a00;
        border-radius: 8px;
        padding: 8px;
        font-size: 12px;
        margin-bottom: 8px;
        line-height: 1.5;
    }

    .top-stats-box {
        display: none;
        margin-top: 8px;
        background: #eef6ff;
        border: 1px solid #bcd6f5;
        border-radius: 10px;
        padding: 10px;
        font-size: 13px;
        line-height: 1.8;
        color: #0f2a47;
    }

    .top-stats-box.open {
        display: block;
    }
    .reg-modal {
        display: none;
        position: fixed;
        inset: 0;
        background: rgba(0,0,0,0.6);
        z-index: 9000;
        align-items: center;
        justify-content: center;
        padding: 16px;
        overflow-y: auto;
    }

    .reg-modal.open {
        display: flex;
    }

    .reg-card {
        background: #fff;
        border-radius: 14px;
        padding: 20px;
        width: 100%;
        max-width: 420px;
        box-sizing: border-box;
        text-align: right;
        box-shadow: 0 10px 40px rgba(0,0,0,0.35);
        max-height: 95vh;
        overflow-y: auto;
    }

    html[dir="ltr"] .reg-card {
        text-align: left;
    }

    .reg-card h3 {
        margin: 0 0 4px;
        color: #007bff;
    }

    .reg-card .reg-sub {
        margin: 0 0 14px;
        color: #667085;
        font-size: 14px;
    }

    .reg-card .opt {
        font-weight: normal;
        color: #98a2b3;
        font-size: 12px;
    }

    .reg-card input[type="tel"],
    .reg-card input[type="email"] {
        direction: ltr;
        text-align: right;
    }

    html[dir="ltr"] .reg-card input[type="tel"],
    html[dir="ltr"] .reg-card input[type="email"] {
        text-align: left;
    }
    .reg-skip {
        display: block;
        width: 100%;
        margin-top: 8px;
        background: none;
        border: 0;
        color: #667085;
        cursor: pointer;
        font-family: inherit;
        font-size: 14px;
        padding: 8px;
    }

    .admin-badge {
        display: inline-block;
        background: #fff3cd;
        color: #7a5a00;
        border: 1px solid #ffe08a;
        border-radius: 999px;
        padding: 2px 10px;
        font-size: 12px;
        font-weight: bold;
        margin-bottom: 6px;
    }

    .del-btn {
        margin-top: 10px;
        background: #fff;
        color: #a12727;
        border: 1px solid #e8b4b4;
        border-radius: 8px;
        padding: 6px 12px;
        font-size: 13px;
        cursor: pointer;
        font-family: inherit;
    }

    .u-row {
        background: #fff;
        border: 1px solid #d6e4f7;
        border-radius: 8px;
        padding: 8px 10px;
        margin-top: 8px;
        font-size: 14px;
        line-height: 1.7;
        word-break: break-word;
    }
    .toast {
        position: fixed;
        top: 16px;
        left: 50%;
        transform: translateX(-50%) translateY(-30px);
        background: linear-gradient(135deg, #1a73e8, #4aa3ff);
        color: #fff;
        padding: 12px 26px;
        border-radius: 999px;
        box-shadow: 0 10px 30px rgba(26,115,232,.45);
        z-index: 9500;
        opacity: 0;
        pointer-events: none;
        transition: opacity 0.25s ease, transform 0.25s ease;
        max-width: 92vw;
        text-align: center;
        font-size: 16px;
        font-weight: 700;
        line-height: 1.6;
    }

    .toast.show {
        opacity: 1;
        transform: translateX(-50%) translateY(0);
        pointer-events: auto;
    }

    .top-brand-bar {
        display: flex;
        flex-direction: column;
        align-items: center;
        justify-content: center;
        gap: 18px;
        margin: 18px 0 22px;
    }

    .logo-halo-wrap {
        position: relative;
        width: 158px;
        height: 158px;
        border-radius: 50%;
        display: flex;
        align-items: center;
        justify-content: center;
        border: 4px solid #22c55e;
        box-shadow: 0 0 0 6px rgba(34,197,94,.22), 0 0 24px rgba(34,197,94,.5);
    }

    .logo-halo-wrap.closed {
        border-color: #ef4444;
        box-shadow: 0 0 0 6px rgba(239,68,68,.24), 0 0 24px rgba(239,68,68,.55);
    }
    .brand-logo-img {
        width: 138px;
        height: 138px;
        border-radius: 50%;
        object-fit: cover;
        display: block;
    }

    .secondary-badge-circle {
        width: 124px;
        height: 124px;
        border-radius: 50%;
        background: linear-gradient(145deg, #0f2a47, #1a73e8);
        color: #fff;
        font-weight: 800;
        font-size: 14px;
        line-height: 1.35;
        display: flex;
        align-items: center;
        justify-content: center;
        text-align: center;
        padding: 10px;
        box-shadow: 0 8px 20px rgba(15,42,71,.22);
    }

    .business-card-section {
        background: #ffffff;
        padding: 12px;
        border-radius: 16px;
        width: 100%;
        max-width: 560px;
        box-sizing: border-box;
        display: flex;
        justify-content: center;
        align-items: center;
        box-shadow: 0 6px 20px rgba(15,42,71,.12);
        border: 1px solid #e6edf7;
    }

    .brand-character-img {
        width: 100%;
        height: auto;
        aspect-ratio: 1 / 1;
        object-fit: cover;
        border-radius: 10px;
    }
    .services-grid,
    .moves-grid {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
        gap: 10px;
        margin-bottom: 20px;
    }

    a.btn,
    button.btn {
        display: block;
        background: #1a73e8;
        color: white;
        padding: 14px 10px;
        text-decoration: none;
        border-radius: 12px;
        font-weight: 700;
        box-shadow: 0 2px 8px rgba(26,115,232,.25);
        transition: background .15s, transform .15s;
        font-family: inherit;
    }

    .social-links {
        display: flex;
        flex-direction: column;
        align-items: center;
        gap: 15px;
        margin: 20px 0;
    }

    .social-btns-row {
        display: flex;
        justify-content: center;
        gap: 12px;
        flex-wrap: wrap;
    }

    .social-btn {
        display: inline-flex;
        align-items: center;
        gap: 8px;
        padding: 12px 18px;
        border-radius: 12px;
        color: white;
        text-decoration: none;
        font-weight: 700;
        font-size: 14px;
        box-shadow: 0 2px 5px rgba(0,0,0,0.1);
    }
    .instagram-btn {
        background: linear-gradient(45deg, #f09433, #e6683c, #dc2743, #cc2366, #bc1888);
    }

    .tiktok-btn {
        background: #000000;
    }

    .whatsapp-btn {
        background: #25d366;
    }

    .call-btn {
        background: #222222;
    }

    .emergency-wa-btn {
        background: #dc3545;
    }

    .signature-container {
        display: flex;
        align-items: center;
        justify-content: center;
        gap: 15px;
        background: #f9f9f9;
        padding: 15px 30px;
        border-radius: 12px;
        border: 1px solid #edf1f7;
        width: 100%;
        max-width: 450px;
        box-sizing: border-box;
    }

    .signature-label {
        font-size: 18px;
        color: #333;
        font-weight: bold;
    }

    .signature-inline-img {
        max-height: 120px;
        max-width: 60%;
        width: auto;
        object-fit: contain;
    }
    .tl {
        list-style: none;
        margin: 0 0 16px;
        padding: 0;
        text-align: start;
    }

    .tl-item {
        display: flex;
        gap: 14px;
        position: relative;
        padding-bottom: 18px;
    }

    .tl-item:not(:last-child)::before {
        content: '';
        position: absolute;
        inset-inline-start: 19px;
        top: 42px;
        bottom: 2px;
        width: 2px;
        background: linear-gradient(#1a73e8, #cfe0f7);
    }

    .tl-n {
        flex: 0 0 40px;
        width: 40px;
        height: 40px;
        border-radius: 50%;
        background: #1a73e8;
        color: #fff;
        font-weight: 800;
        font-size: 18px;
        display: flex;
        align-items: center;
        justify-content: center;
    }

    .tl-body {
        flex: 1;
        background: #f6f9fe;
        border: 1px solid #e3ebf7;
        border-radius: 14px;
        padding: 12px 16px;
    }

    .tl-body h3 {
        margin: 0 0 4px;
        font-size: 17px;
        color: #0f2a47;
    }

    .tl-body p {
        margin: 0;
        color: #4b5565;
        font-size: 14.5px;
        line-height: 1.75;
    }
    .price-box {
        background: #fffaf0;
        border: 1px solid #ffe2ab;
        border-radius: 14px;
        padding: 14px 16px;
        text-align: start;
    }

    .price-box h4 {
        margin: 0 0 8px;
        color: #8a5a00;
        font-size: 16px;
    }

    .price-box ul {
        margin: 0;
        padding-inline-start: 18px;
        color: #444;
        font-size: 14.5px;
        line-height: 1.8;
    }

    .area-calm {
        background: linear-gradient(180deg, #f7faff, #eef5ff);
        border: 1px solid #e0ebfa;
        border-radius: 18px;
        padding: 26px 18px;
        text-align: center;
    }

    .ac-line {
        display: flex;
        align-items: center;
        justify-content: center;
        max-width: 220px;
        margin: 0 auto 16px;
    }

    .ac-line i {
        width: 12px;
        height: 12px;
        border-radius: 50%;
        background: #1a73e8;
    }

    .ac-line span {
        flex: 1;
        height: 2px;
        background: linear-gradient(90deg, #1a73e8, #9cc8fb, #1a73e8);
    }

    .ac-main {
        margin: 0;
        font-size: 22px;
        font-weight: 800;
        color: #0f2a47;
    }

    .ac-sub {
        margin: 6px 0 0;
        font-size: 15px;
        color: #667085;
    }
    .hours-card {
        background: #fff;
        border: 1px solid #e3ebf7;
        border-radius: 16px;
        padding: 8px 16px 4px;
        box-shadow: 0 2px 10px rgba(15,42,71,.06);
    }

    .hours-top {
        text-align: start;
        padding: 8px 0;
    }

    .status {
        display: inline-flex;
        align-items: center;
        gap: 8px;
        border-radius: 999px;
        padding: 6px 14px;
        font-size: 14px;
        font-weight: 700;
        margin: 0 0 6px;
        margin-inline-end: 8px;
    }

    .status::before {
        content: '';
        width: 10px;
        height: 10px;
        border-radius: 50%;
    }

    .status.on {
        background: #e6f8ec;
        color: #12803a;
    }

    .status.on::before {
        background: #22c55e;
    }

    .status.off {
        background: #fdecee;
        color: #b01e2c;
    }

    .status.off::before {
        background: #ef4444;
    }
    .hours-row {
        display: flex;
        flex-direction: column;
        gap: 6px;
        padding: 12px 10px;
        border-top: 1px solid #eef2f8;
    }

    .hours-row.today {
        background: #eef5ff;
        font-weight: 700;
    }

    .hr-main {
        display: flex;
        justify-content: space-between;
        align-items: center;
        font-size: 16px;
    }

    .hr-em {
        display: inline-flex;
        align-self: flex-start;
        background: #fdecee;
        color: #c0182b;
        border: 1px solid #f4b6bd;
        border-radius: 999px;
        padding: 3px 12px;
        font-size: 13px;
        font-weight: 800;
    }

    .hours-note {
        margin: 10px 4px 8px;
        font-size: 13px;
        color: #8a1f2b;
        background: #fff5f5;
        border-radius: 10px;
        padding: 8px 12px;
        text-align: start;
    }
    .emergency-box {
        border: 2px solid #dc2626;
        background: #fff5f5;
        border-radius: 16px;
        padding: 20px;
        text-align: start;
        line-height: 1.7;
        margin-bottom: 20px;
    }

    .em-alert-top {
        background: #dc2626;
        color: #fff;
        border-radius: 12px;
        padding: 12px 14px;
        margin-bottom: 14px;
        font-weight: 700;
    }

    .em-cols {
        display: grid;
        grid-template-columns: 1fr 1fr;
        gap: 12px;
        margin-bottom: 12px;
    }

    .em-card,
    .em-safe,
    .em-flow,
    .em-ready,
    .em-terms {
        background: #fff;
        border: 1px solid #f3cdd1;
        border-radius: 12px;
        padding: 12px 14px;
        margin-bottom: 12px;
    }

    .em-safe {
        background: #f1f8ff;
        border-color: #cfe3fa;
    }

    .em-ready {
        background: #f6fbf7;
        border-color: #cfe9d6;
    }

    .em-terms {
        background: #fffaf0;
        border-color: #ffe2ab;
        margin-bottom: 16px;
    }
    .em-card h4,
    .em-flow h4 {
        margin: 0 0 6px;
        color: #b01e2c;
        font-size: 16px;
    }

    .em-safe h4 {
        margin: 0 0 6px;
        color: #0b63ce;
        font-size: 16px;
    }

    .em-ready h4 {
        margin: 0 0 6px;
        color: #12803a;
        font-size: 16px;
    }

    .em-terms h4 {
        margin: 0 0 6px;
        color: #8a5a00;
        font-size: 16px;
    }

    .em-card ul,
    .em-safe ul,
    .em-ready ul,
    .em-terms ul,
    .em-flow ol {
        margin: 0;
        padding-inline-start: 18px;
        color: #444;
        line-height: 1.8;
        font-size: 14px;
    }
    .gallery-section,
    .reviews-section {
        margin-top: 16px;
        background: #f8fafd;
        border: 1px solid #e3ebf7;
        padding: 20px;
        border-radius: 16px;
        text-align: right;
    }

    .gallery-toggle-btn {
        background: #007bff;
        color: #fff;
        border: none;
        padding: 10px 18px;
        border-radius: 6px;
        font-weight: bold;
        font-size: 14px;
        cursor: pointer;
        margin-bottom: 15px;
        font-family: inherit;
    }

    .gallery-upload-box {
        display: none;
        background: #ffffff;
        border: 1px dashed #007bff;
        border-radius: 8px;
        padding: 15px;
        margin-bottom: 20px;
    }

    .gallery-upload-box.open {
        display: block;
    }

    .admin-head {
        font-weight: bold;
        font-size: 18px;
        color: #0b3d7a;
        margin-bottom: 10px;
    }

    .admin-tabs {
        display: flex;
        gap: 6px;
        flex-wrap: wrap;
        margin-bottom: 14px;
        border-bottom: 2px solid #e1e8f5;
        padding-bottom: 10px;
    }

    .admin-tabs button {
        flex: 1;
        min-width: 110px;
        border: 1px solid #bcd6f5;
        background: #fff;
        color: #0b3d7a;
        border-radius: 8px;
        padding: 9px 8px;
        font-weight: bold;
        font-size: 13px;
        cursor: pointer;
        font-family: inherit;
    }

    .admin-tabs button.on {
        background: #007bff;
        color: #fff;
        border-color: #007bff;
    }

    .admin-pane {
        display: none;
    }

    .admin-pane.on {
        display: block;
    }
    .stats-panel {
        display: none;
        background: #eef6ff;
        border: 1px solid #bcd6f5;
        border-radius: 8px;
        padding: 12px;
        margin-bottom: 14px;
        line-height: 1.9;
    }

    .stats-panel.open {
        display: block;
    }

    .before-after-columns {
        display: grid;
        grid-template-columns: 1fr 1fr;
        gap: 12px;
        margin-top: 10px;
    }

    .ba-col {
        background: #f9fbff;
        border: 1px solid #e1e8f5;
        border-radius: 8px;
        padding: 8px;
    }

    .ba-badge {
        display: inline-block;
        padding: 3px 10px;
        border-radius: 12px;
        font-size: 12px;
        font-weight: bold;
        margin-bottom: 8px;
    }

    .ba-badge.before {
        background: #fde2e2;
        color: #a12727;
    }

    .ba-badge.after {
        background: #d4f5dd;
        color: #176b2c;
    }
    .form-group {
        margin-bottom: 15px;
        text-align: right;
    }

    .form-group label {
        display: block;
        margin-bottom: 5px;
        font-weight: bold;
    }

    .form-group input,
    .form-group select,
    .form-group textarea {
        width: 100%;
        padding: 11px;
        box-sizing: border-box;
        border: 1px solid #d3dbe8;
        border-radius: 10px;
        font-size: 16px;
        font-family: inherit;
        background: #fff;
    }

    .rating-picker {
        background: #fff;
        border: 1px solid #e3e8f0;
        border-radius: 12px;
        padding: 12px 14px;
    }

    .stars-container {
        display: flex;
        justify-content: flex-start;
        gap: 6px;
        font-size: 46px;
        line-height: 1;
    }

    .star {
        position: relative;
        display: inline-block;
        color: #dfe4ec;
        cursor: pointer;
        user-select: none;
    }

    .star .fill {
        position: absolute;
        top: 0;
        inset-inline-start: 0;
        width: 0;
        overflow: hidden;
        white-space: nowrap;
        color: #f5a623;
        pointer-events: none;
    }

    .rating-text {
        margin-top: 8px;
        font-weight: bold;
        color: #b36b00;
        background: #fff6e5;
        border: 1px solid #ffe2ab;
        display: inline-block;
        padding: 4px 12px;
        border-radius: 999px;
        font-size: 14px;
    }
    .stars-display {
        position: relative;
        display: inline-block;
        font-size: 17px;
        letter-spacing: 2px;
        color: #dfe4ec;
        direction: ltr;
    }

    .stars-display .fill {
        position: absolute;
        top: 0;
        left: 0;
        overflow: hidden;
        white-space: nowrap;
        color: #f5a623;
    }

    .rating-pill {
        display: inline-flex;
        align-items: center;
        gap: 8px;
        background: #fff8ea;
        border: 1px solid #ffe2ab;
        padding: 4px 10px;
        border-radius: 999px;
    }

    .rating-summary {
        display: none;
        align-items: center;
        gap: 18px;
        background: #fff;
        border: 1px solid #e3e8f0;
        border-radius: 12px;
        padding: 14px 16px;
        margin-bottom: 16px;
    }

    .rating-summary.show {
        display: flex;
    }

    .rs-score {
        text-align: center;
        min-width: 96px;
    }

    .rs-score .num {
        font-size: 42px;
        font-weight: 800;
        color: #222;
        line-height: 1;
    }

    .rs-bars {
        flex: 1;
        display: flex;
        flex-direction: column;
        gap: 5px;
        direction: ltr;
    }

    .rs-row {
        display: flex;
        align-items: center;
        gap: 8px;
        font-size: 12px;
        color: #667085;
    }

    .rs-track {
        flex: 1;
        height: 8px;
        background: #edf0f5;
        border-radius: 99px;
        overflow: hidden;
    }

    .rs-track i {
        display: block;
        height: 100%;
        background: linear-gradient(90deg, #f7b733, #f5a623);
    }
    .review-top {
        display: flex;
        align-items: center;
        gap: 10px;
        flex-wrap: wrap;
    }

    .avatar {
        width: 40px;
        height: 40px;
        border-radius: 50%;
        background: linear-gradient(135deg, #007bff, #5aa9ff);
        color: #fff;
        font-weight: bold;
        font-size: 18px;
        display: flex;
        align-items: center;
        justify-content: center;
    }

    .review-meta {
        flex: 1;
        min-width: 120px;
    }

    .review-name {
        font-weight: bold;
        color: #222;
        font-size: 15px;
    }

    .chip {
        display: inline-block;
        font-size: 11px;
        background: #eaf3ff;
        color: #0056b3;
        padding: 2px 8px;
        border-radius: 99px;
        margin-top: 3px;
    }

    .review-text {
        margin: 10px 0 4px;
        color: #333;
        word-break: break-word;
        line-height: 1.6;
    }

    .review-date {
        font-size: 11px;
        color: #8a93a3;
        margin-top: 10px;
    }
    .more-btn {
        display: block;
        margin: 8px auto 0;
        background: #fff;
        color: #1a73e8;
        border: 2px solid #1a73e8;
        border-radius: 999px;
        padding: 8px 22px;
        font-weight: bold;
        cursor: pointer;
    }

    .other-reviews {
        background: #f4f8ff;
        border-radius: 8px;
        padding: 14px;
        margin-top: 20px;
        text-align: center;
    }

    .google-btn {
        background: #4285f4;
    }

    .b144-btn {
        background: #d32f2f;
    }

    .reviews-list {
        margin-top: 20px;
        border-top: 1px solid #ddd;
        padding-top: 15px;
    }

    .review-card {
        background: #fff;
        border: 1px solid #e3ebf7;
        padding: 14px 16px;
        border-radius: 14px;
        margin-bottom: 12px;
        text-align: right;
    }

    .review-header {
        display: flex;
        justify-content: space-between;
        gap: 8px;
        flex-wrap: wrap;
        font-weight: bold;
        font-size: 14px;
        color: #444;
        margin-bottom: 5px;
    }
    .review-images-grid {
        display: grid;
        grid-template-columns: repeat(auto-fill, minmax(90px, 1fr));
        gap: 8px;
        margin-top: 10px;
    }

    .review-image {
        width: 100%;
        height: 90px;
        object-fit: cover;
        border-radius: 10px;
        display: block;
        cursor: pointer;
    }

    .lightbox {
        display: none;
        position: fixed;
        inset: 0;
        background: rgba(0,0,0,0.85);
        z-index: 9999;
        align-items: center;
        justify-content: center;
        padding: 20px;
    }

    .lightbox.open {
        display: flex;
    }

    .lightbox img {
        max-width: 95%;
        max-height: 90vh;
        border-radius: 8px;
    }

    footer {
        margin-top: 34px;
        font-size: 13px;
        color: #8a93a3;
        border-top: 1px solid #eee;
        padding-top: 15px;
    }

    @media (max-width: 600px) {
        .em-cols,
        .before-after-columns,
        .rating-summary {
            grid-template-columns: 1fr;
            flex-direction: column;
        }

        .top-nav-tabs {
            grid-template-columns: 1fr 1fr;
        }
    }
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

    <nav class="top-nav-tabs" aria-label="ניווט בין עמודי האתר">
        <button type="button" id="tab-home" class="on" onclick="setView('home')" data-ru="🏠 Главная">🏠 ראשי</button>
        <button type="button" id="tab-emergency" class="em-tab-btn" onclick="setView('emergency')" data-ru="🚨 Экстренно">🚨 חירום</button>
        <button type="button" id="tab-gallery" onclick="setView('gallery')" data-ru="📸 До и После">📸 גלריה לפני ואחרי</button>
        <button type="button" id="tab-reviews" onclick="setView('reviews')" data-ru="⭐ Отзывы">⭐ חוות דעת</button>
    </nav>
    <div id="view-home" class="page-view active">
        <div class="top-brand-bar">
            <div class="logo-halo-wrap" id="logoHalo">
                <img src="1793908727293.jpg" alt="M.R לוגו" class="brand-logo-img" decoding="async">
            </div>
            <div class="secondary-badge-circle" data-ru="Надёжный сервис<br>и гарантия">שירות אמין<br>ומקצועי</div>
            <div class="business-card-section">
                <img src="1793908641410.jpg" alt="M.R כרטיס ביקור" class="brand-character-img" decoding="async" loading="lazy">
            </div>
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
                <img src="IMG_20261021_205959.jpg" alt="חתימה" class="signature-inline-img" loading="lazy" decoding="async">
            </div>
        </div>
        <h2 data-ru="📍 Район работы">📍 אזור פעילות</h2>
        <div class="area-calm">
            <div class="ac-line"><i></i><span></span><i></i></div>
            <p class="ac-main" data-ru="От Кирьят-Шмоны до Беэр-Шевы">מקרית שמונה ועד באר שבע</p>
            <p class="ac-sub" data-ru="Будем рады приехать к вам">נשמח להגיע אליכם</p>
        </div>

        <h2 data-ru="🕒 Часы работы">🕒 שעות פעילות</h2>
        <div class="hours-card">
            <div class="hours-top">
                <span class="status" id="openNow"></span>
                <span class="status" id="emNow"></span>
            </div>
            <div class="hours-row" data-d="0,4">
                <div class="hr-main"><span data-ru="Воскресенье – четверг">ראשון – חמישי</span><b>08:00 – 20:00</b></div>
                <div class="hr-em"><span data-ru="🚨 Экстренные вызовы: круглосуточно">🚨 חירום: 24 שעות</span></div>
            </div>
            <div class="hours-row" data-d="5">
                <div class="hr-main"><span data-ru="Пятница">שישי</span><b>09:00 – 14:00</b></div>
                <div class="hr-em"><span data-ru="🚨 Экстренные вызовы: круглосуточно">🚨 חירום: 24 שעות</span></div>
            </div>
            <div class="hours-row sat" data-d="6">
                <div class="hr-main"><span data-ru="Суббота">שבת</span><b data-ru="Только экстренные случаи">מקרה חירום בלבד</b></div>
                <div class="hr-em"><span data-ru="Только срочные вызовы по телефону">ללא שעות פעילות רגילות, רק קריאות חירום בתיאום טלפוני</span></div>
            </div>
            <p class="hours-note" data-ru="Стоимость экстренного вызова и работы в субботу включает надбавку за срочность — о ней сообщаем заранее по телефону.">העלות בקריאת חירום ובשבת כוללת תוספת חירום, שנמסרת מראש בטלפון.</p>
        </div>
        <h2 data-ru="✨ Как это работает">✨ איך זה עובד</h2>
        <ol class="tl">
            <li class="tl-item">
                <span class="tl-n">1</span>
                <div class="tl-body">
                    <h3 data-ru="Связываетесь и описываете проблему">יוצרים קשר ומתארים את התקלה</h3>
                    <p data-ru="Звоните или пишите нам в WhatsApp и коротко расскажите, что случилось. Лучше отправить фото или короткое видео проблемы — так мы быстро поймём, что нужно, и приедем подготовленными.">מתקשרים או כותבים לנו בוואטסאפ ומספרים בקצרה מה קרה. מומלץ לשלוח תמונה או סרטון קצר של הבעיה, כך אפשר להבין מהר מה צריך ולהגיע מוכנים.</p>
                </div>
            </li>
            <li class="tl-item">
                <span class="tl-n">2</span>
                <div class="tl-body">
                    <h3 data-ru="Первичная диагностика и предварительная цена">אבחון ראשוני והצעת מחיר ראשונית</h3>
                    <p data-ru="По описанию и фото делаем первичную диагностику, называем предварительную цену — прозрачную и с учётом ваших интересов, и согласуем удобное время приезда.">לפי התיאור והתמונות עושים אבחון ראשוני ונותנים הצעת מחיר ראשונית, שקופה ומתחשבת בכם, ומתאמים הגעה בזמן שנוח לכם.</p>
                </div>
            </li>
            <li class="tl-item">
                <span class="tl-n">3</span>
                <div class="tl-body">
                    <h3 data-ru="Работа, финальная проверка и итоговая цена">ביצוע, בדיקה סופית ומחיר סופי</h3>
                    <p data-ru="Приезжаем в назначенное время, выполняем работу профессионально и аккуратно, в конце вместе всё проверяем и даём гарантию на работу. Итоговая цена определяется по завершении работы.">מגיעים בזמן שנקבע, מבצעים עבודה מקצועית ונקייה, בודקים הכול יחד איתכם בסוף, ונותנים אחריות על העבודה. המחיר הסופי נקבע בסיום העבודה.</p>
                </div>
            </li>
        </ol>
        <div class="price-box">
            <h4 data-ru="💬 Как формируется цена — честно и прозрачно">💬 איך עובד התמחור – בשקיפות מלאה</h4>
            <ul>
                <li data-ru="<b>Первоначальное предложение</b> — это честная и прозрачная оценка, составленная с учётом ваших интересов.">הצעת המחיר הראשונית היא <b>הערכה כנה, שקופה ומתחשבת בלקוח</b>.</li>
                <li data-ru="<b>Она не окончательная и не фиксированная:</b> цена может измениться в любой работе, в любом проекте и на любом этапе — в зависимости от объёма, материалов, сложности и времени, которые выясняются на месте.">היא <b>אינה סופית או קבועה</b>: המחיר יכול להשתנות בכל עבודה, בכל פרויקט ובכל שלב, בהתאם להיקף, לחומרים, למורכבות ולזמן שמתגלים בפועל.</li>
                <li data-ru="<b>Итоговая цена определяется по завершении</b> работы или проекта, и мы стараемся сообщать вам об изменениях.">ההצעה נועדה לתת לכם כיוון מראש, <b>והמחיר הסופי נקבע בסיום העבודה או הפרויקט</b>. נשתדל לעדכן אתכם בהתאם.</li>
                <li data-ru="<b>Исключение — перевозки:</b> там чаще всего можно сразу назвать конкретную цену, и это быстрее.">בתחומים כמו <b>הובלות</b> אפשר לרוב לתת מחיר ישיר ומהיר יותר.</li>
            </ul>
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
    </div>
    <div id="view-emergency" class="page-view">
        <div class="emergency-box">
            <div class="em-alert-top" data-ru="🚨 СРОЧНЫЙ РЕЖИМ — сначала безопасность и точные данные. При угрозе жизни, газе, огне или травме звоните 102 / 101 / 100.">
                🚨 מצב חירום — קודם בטיחות ופרטים ברורים. בסכנת חיים, ריח גז, עשן/אש או פציעה פנו קודם לכוחות ההצלה: 102 (כבאות) · 101 (מד״א) · 100 (משטרה).
            </div>
            <div class="em-cols">
                <div class="em-card">
                    <h4 data-ru="🔔 Что считается экстренным случаем">🔔 מה נחשב מקרה חירום</h4>
                    <ul>
                        <li data-ru="Прорыв трубы или активная протечка">פיצוץ בצנרת או נזילה פעילה</li>
                        <li data-ru="Затопление дома или офиса">הצפה בבית או בעסק</li>
                        <li data-ru="Короткое замыкание, искры или запах гари">קצר חשמלי, ניצוצות או ריח שרוף</li>
                        <li data-ru="Заклинившая дверь или замок">דלת או מנעול תקועים</li>
                        <li data-ru="Угроза безопасности или срочная перевозка/вывоз">מפגע בטיחותי או הובלה/פינוי דחוף</li>
                    </ul>
                </div>
                <div class="em-card">
                    <h4 data-ru="📲 Что отправить сразу для ускорения">📲 מה לשלוח מיד לקיצור תהליכים</h4>
                    <ul>
                        <li data-ru="Город, полный адрес, этаж и код подъезда">עיר, כתובת מלאה, קומה, קוד כניסה וגישה/חניה</li>
                        <li data-ru="Фото или короткое видео проблемы (только если безопасно)">תמונה או סרטון קצר של התקלה (רק אם בטוח לצלם)</li>
                        <li data-ru="Что произошло, когда началось и есть ли другой ущерб">מה קרה, מתי זה התחיל ואם יש נזק נוסף</li>
                        <li data-ru="Есть ли дома дети или животные и закрыты ли краны/щиток">האם יש ילדים או בעלי חיים והאם נסגר ברז/מפסק</li>
                    </ul>
                </div>
            </div>
            <div class="em-flow">
                <h4 data-ru="🧭 Как проходит экстренный вызов">🧭 איך מתנהלת קריאת חירום</h4>
                <ol>
                    <li data-ru="<b>Вы звоните или пишете в WhatsApp</b> и отправляете адрес с фото или видео.">מתקשרים או כותבים בוואטסאפ ושולחים כתובת, ואם אפשר גם תמונה או סרטון.</li>
                    <li data-ru="<b>Короткий разговор:</b> уточняем ситуацию, даём меры безопасности и первичную оценку.">שיחה קצרה: מבררים מה קרה, נותנים הנחיות בטיחות והערכה ראשונית.</li>
                    <li data-ru="<b>Предварительная цена с надбавкой за срочность</b> согласуется до выезда.">הצעת מחיר ראשונית, כולל תוספת חירום, נמסרת ומאושרת מראש בטלפון לפני יציאה.</li>
                    <li data-ru="<b>Выезд:</b> сообщаем ориентировочное время приезда по месту и загруженности.">יציאה לדרך, ומוסרים זמן הגעה משוער לפי המיקום והעומס.</li>
                    <li data-ru="<b>На месте:</b> сначала останавливаем ущерб и обеспечиваем безопасность, затем выполняем ремонт.">במקום: קודם עוצרים את הנזק ומבטיחים בטיחות, ואז מבצעים את התיקון.</li>
                    <li data-ru="<b>В конце:</b> проверяем результат вместе с вами и определяем итоговую цену.">בסיום בודקים יחד איתכם את התוצאה, ואז נקבע המחיר הסופי.</li>
                </ol>
            </div>
            <div class="em-safe">
                <h4 data-ru="🛡️ Что делать, пока мы в пути">🛡️ מה עושים עד שמגיעים (כולל ריח גז ומקרים נוספים)</h4>
                <ul>
                    <li data-ru="<b>Запах газа:</b> не включайте/не выключайте свет и приборы, без огня и искр; если безопасно — перекройте кран газа, откройте окна, выйдите на воздух и звоните 102 и в газовую службу."><b>ריח גז או חשש לדליפת גז:</b> אין להפעיל או לכבות מתגים/מכשירי חשמל ואין להדליק אש או מצית; אם בטוח ונגיש — סוגרים ברז גז, פותחים חלונות לאוורור, יוצאים מיד לאוויר פתוח ומחייגים 102 ולחברת הגז.</li>
                    <li data-ru="<b>Протечка или затопление:</b> перекройте главный кран воды, если он доступен, и не подходите к электричеству на мокром полу."><b>נזילה או הצפת מים:</b> סוגרים את הברז הראשי של המים אם ניתן, ולא נוגעים בחשמל כשהרצפה רטובה.</li>
                    <li data-ru="<b>Короткое замыкание, искры или гарь:</b> опустите главный автомат сухими руками на сухом полу; при дыме или огне звоните 102."><b>קצר, ניצוצות, עשן או ריח שרוף:</b> מורידים מפסק ראשי בלוח החשמל בידיים יבשות ועל משטח יבש, מתרחקים, ובמקרה של עשן/אש מחייגים מיד 102.</li>
                    <li data-ru="<b>Запертая дверь или другие случаи:</b> не ломайте механизм с риском травмы и ждите в безопасном месте."><b>דלת נעולה או מקרים אחרים:</b> לא מפעילים כוח מסוכן שעלול לפצוע או להזיק, שומרים על גישה פנויה וממתינים במקום בטוח.</li>
                </ul>
            </div>

            <div class="em-ready">
                <h4 data-ru="👶🐾 Дети и животные">👶🐾 ילדים ובעלי חיים</h4>
                <ul>
                    <li data-ru="<b>Вода и потоп:</b> уведите от мокрого пола и воды, чтобы не поскользнулись и не подошли к электричеству."><b>במים והצפה:</b> להרחיק מהרצפה הרטובה ומהמים כדי למנוע החלקה והתקרבות לחשמל בסביבה רטובה.</li>
                    <li data-ru="<b>Электричество, дым или запах газа:</b> сразу выведите в безопасную комнату или на улицу от розеток, проводов и щитка."><b>בחשמל, עשן או ריח גז:</b> להוציא מיד לחדר בטוח או החוצה לאוויר פתוח, ולהרחיק משקעים, כבלים, ארונות חשמל וכל מקור סיכון.</li>
                    <li data-ru="<b>Запертая дверь:</b> говорите спокойно, чтобы не пугать ребёнка или питомца, и не делайте опасных действий у двери."><b>בדלת או מנעול תקועים:</b> אם ילד או חיית מחמד נמצאים בצד השני, לדבר אליהם ברוגע כדי להרגיע, ולא לבצע פעולות מסוכנות או מאולתרות ליד הדלת.</li>
                    <li data-ru="<b>Перевозки и работы:</b> держите в закрытой комнате или в стороне от прохода, подъёмов и тяжёлых/острых вещей."><b>בהובלות ועבודות בבית:</b> להכניס לחדר סגור או להרחיק מנתיב ההליכה, מהרמות ומציוד כבד, חד או שביר.</li>
                </ul>
            </div>
            <div class="em-ready">
                <h4 data-ru="🧰 Что стоит подготовить заранее">🧰 כדאי להכין מראש</h4>
                <ul>
                    <li data-ru="Знать, где главный кран воды, кран газа и электрощиток, и обеспечить свободный доступ.">לדעת איפה הברז הראשי של המים, ברז הגז ולוח החשמל, ולוודא שהגישה אליהם פנויה.</li>
                    <li data-ru="Сохранить наш номер: 055-942-3309, и экстренные номера 102 / 101 / 100.">לשמור את המספר שלנו: 055-942-3309 ואת מספרי החירום: 102 (כבאות), 101 (מד״א), 100 (משטרה).</li>
                    <li data-ru="Подготовить точный адрес, этаж, код входа и место парковки.">להכין מראש כתובת מדויקת, קומה, קוד כניסה ופרטי חניה.</li>
                </ul>
            </div>

            <div class="em-terms">
                <h4 data-ru="📋 Условия и прозрачность">📋 תנאים ושקיפות</h4>
                <ul>
                    <li data-ru="Срочные вызовы принимаем по телефону и в WhatsApp вс–пт; в субботу — только экстренные случаи по телефону.">קריאות חירום מטופלות בטלפון ובוואטסאפ בימים ראשון עד שישי; בשבת — למקרי חירום בלבד בתיאום טלפוני.</li>
                    <li data-ru="Ориентировочное время приезда сообщаем по телефону без гарантии точной минуты.">זמן ההגעה המשוער נמסר בטלפון לפי המיקום והעומס, ללא התחייבות לשעה מדויקת.</li>
                    <li data-ru="Стоимость экстренного вызова и работы в субботу включает надбавку за срочность, согласуемую до выезда.">העלות בקריאת חירום ובשבת כוללת תוספת חירום, שנמסרת ומאושרת מראש בטלפון לפני היציאה.</li>
                    <li data-ru="Итоговая цена определяется по завершении работы в зависимости от фактического объёма.">המחיר הסופי נקבע בסיום העבודה בהתאם להיקף ולמה שנדרש בפועל.</li>
                </ul>
            </div>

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
                <a id="emergencyWaBtn" href="https://wa.me/972559423309" target="_blank" rel="noopener" class="social-btn emergency-wa-btn">🚨 <span data-ru="Отправить срочный запрос в WhatsApp">שלח קריאת חירום בוואטסאפ</span></a>
                <a href="tel:102" class="social-btn emergency-wa-btn">🚒 102 כבאות</a>
                <a href="tel:101" class="social-btn emergency-wa-btn">🚑 101 מד״א</a>
                <a href="tel:100" class="social-btn emergency-wa-btn">👮 100 משטרה</a>
                <a href="tel:+972559423309" class="social-btn call-btn">📞 <span data-ru="Срочный звонок">חיוג חירום מיידי</span></a>
            </div>
        </div>
    </div>
    <div id="view-gallery" class="page-view">
        <div class="gallery-section">
            <h2 style="margin-top: 0;" data-ru="📸 Галерея работ: До и После">📸 גלריית עבודות: לפני ואחרי</h2>
            <button type="button" class="gallery-toggle-btn" id="toggleGalleryUploadBtn" style="display:none;" data-ru="➕ Добавить фото работы (До / После)">➕ הוסף תמונות עבודה (לפני / אחרי)</button>
            <div class="gallery-upload-box" id="galleryUploadBox">
                <div class="admin-head">👑 <span data-ru="Панель администратора">פאנל ניהול</span></div>
                <div class="admin-tabs">
                    <button type="button" class="on" data-pane="add" data-ru="➕ Добавить работу">➕ הוספת עבודה</button>
                    <button type="button" data-pane="users" data-ru="👥 Зарегистрированные">👥 נרשמים</button>
                    <button type="button" data-pane="backup" data-ru="💾 Резервная копия">💾 גיבוי</button>
                </div>
                <div class="admin-pane on" data-p="add">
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
                            <input type="text" id="galleryTitle" required maxlength="120" placeholder="למשל: שיפוץ חדר אמבטיה">
                        </div>
                        <div class="form-group">
                            <label for="beforeImages" data-ru="Фото ДО работы (до 10 фото):">תמונות לפני העבודה (עד 10 תמונות):</label>
                            <input type="file" id="beforeImages" accept="image/*" multiple required>
                        </div>
                        <div class="form-group">
                            <label for="afterImages" data-ru="Фото ПОСЛЕ работы (до 10 фото):">תמונות אחרי העבודה (עד 10 תמונות):</label>
                            <input type="file" id="afterImages" accept="image/*" multiple required>
                        </div>
                        <button type="submit" class="btn" id="gallerySubmitBtn" style="width: 100%; border: none; cursor: pointer; font-size: 16px;">פרסם עבודה בגלריה (לפני ואחרי) 📸</button>
                    </form>
                </div>
                <div class="admin-pane" data-p="users">
                    <button type="button" class="btn" id="usersBtn" style="background:#17803d" data-ru="👥 Обновить список">👥 רשימת נרשמים</button>
                    <div class="stats-panel" id="usersPanel"></div>
                </div>
                <div class="admin-pane" data-p="backup">
                    <button type="button" class="btn" id="backupBtn" style="background:#6f42c1" data-ru="💾 Скачать резервную копию">💾 הורד גיבוי נתונים</button>
                </div>
            </div>
            <div class="filter-container" style="text-align: right; margin-bottom: 15px;">
                <label for="filterGalleryCategory" style="font-weight: bold; margin-left: 10px;" data-ru="Фильтр галереи по категории:">סנן גלריה לפי קטגוריה:</label>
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
            <div id="galleryList"></div>
        </div>
    </div>
    <div id="view-reviews" class="page-view">
        <div class="reviews-section">
            <h2 style="margin-top: 0;" data-ru="⭐ Отзывы клиентов">⭐ חוות דעת ודירוגים</h2>
            <form id="reviewForm">
                <div class="form-group">
                    <label for="reviewerName" data-ru="Ваше имя:">השם שלך:</label>
                    <input type="text" id="reviewerName" required maxlength="60" placeholder="הכנס שם">
                </div>
                <div class="form-group">
                    <label for="reviewCategory" data-ru="Категория услуги:">קטגוריית השירות:</label>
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
                    <label data-ru="Ваша оценка:">הדירוג שלך:</label>
                    <div class="rating-picker">
                        <div class="stars-container" id="starPicker">
                            <span class="star">★<span class="fill">★</span></span>
                            <span class="star">★<span class="fill">★</span></span>
                            <span class="star">★<span class="fill">★</span></span>
                            <span class="star">★<span class="fill">★</span></span>
                            <span class="star">★<span class="fill">★</span></span>
                        </div>
                        <div class="rating-text" id="ratingText"></div>
                    </div>
                    <input type="hidden" id="reviewRating" value="5">
                </div>
                <div class="form-group">
                    <label for="reviewText" data-ru="Ваш отзыв:">התגובה שלך:</label>
                    <textarea id="reviewText" rows="3" required maxlength="1000" placeholder="כתוב כאן את חוות דעתך..."></textarea>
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
                    <a class="social-btn google-btn" href="https://www.google.com/maps?cid=16449588355030326794" target="_blank" rel="noopener">⭐ ביקורת בגוגל</a>
                    <a class="social-btn b144-btn" href="https://www.b144.co.il/b144_sip/401D0D1A4370655D4011001240/" target="_blank" rel="noopener">📒 ביקורת ב-144</a>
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
    </div>
    <footer>Matan Richter © M.R. הכל לבית</footer>
</div>
<div class="reg-modal" id="regModal" role="dialog" aria-modal="true">
    <div class="reg-card">
        <h3 id="regTitle"></h3>
        <p class="reg-sub" id="regSub"></p>
        <form id="regForm" novalidate>
            <div class="form-group">
                <label for="regName">שם <span class="opt">(לא חובה)</span></label>
                <input type="text" id="regName" autocomplete="name" maxlength="60">
            </div>
            <div class="form-group">
                <label for="regEmail">מייל (ג'ימייל)</label>
                <input type="email" id="regEmail" autocomplete="email" maxlength="120">
            </div>
            <div class="form-group">
                <label for="regPhone">מספר טלפון *</label>
                <input type="tel" id="regPhone" autocomplete="tel" maxlength="20" placeholder="050-1234567">
            </div>
            <div class="form-group">
                <label for="regAddress">כתובת / מיקום *</label>
                <input type="text" id="regAddress" autocomplete="street-address" maxlength="160" placeholder="עיר, רחוב ומספר">
            </div>
            <button type="submit" class="btn" id="regSubmit" style="background:#28a745; width:100%; border:none; cursor:pointer; font-size:16px;"></button>
            <button type="button" class="reg-skip" id="regSkip">לא עכשיו</button>
        </form>
    </div>
</div>
<div class="toast" id="toast" role="status" aria-live="polite"></div>
<div class="lightbox" id="lightbox"><img id="lightboxImg" src="" alt=""></div>
<script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-database-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-analytics-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-auth-compat.js"></script>
<script>
    const IMGBB_API_KEY = "7b4b0bd1f4a6019c1bb0172dd143e46d";
    const CLOUDINARY_CLOUD_NAME = "ve1iculn";
    const CLOUDINARY_UPLOAD_PRESET = "l5javtcs";
    const ADMIN_EMAILS = ["matan26420@gmail.com"];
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
    let database = null;
    let reviewsRef = null;
    let galleryRef = null;
    let usersRef = null;
    let auth = null;
    let firebaseReady = false;

    function initFirebaseApp() {
        if (firebaseReady || typeof firebase === 'undefined') return;
        firebaseReady = true;
        try {
            if (!firebase.apps.length) {
                firebase.initializeApp(firebaseConfig);
            }
            database = firebase.database();
            reviewsRef = database.ref('reviews');
            galleryRef = database.ref('gallery');
            usersRef = database.ref('users');
            try { auth = firebase.auth(); } catch (e) {}
            try { firebase.analytics(); } catch (e) {}
            attachFirebaseListeners();
            trackVisit();
        } catch (e) {
            console.error(e);
        }
    }

    let allReviews = [];
    let allGallery = [];
    let lang = 'he';
    let currentView = 'home';
    let currentUser = null;
    let currentProfile = null;
    const PAGE = 10;
    let reviewsShown = PAGE;
    let galleryShown = 6;
    let lastStats = null;
    let regIsEdit = false;
    let toastTimer = null;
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
    const backupBtn = $('backupBtn');
    const authBtn = $('authBtn');
    const authMenu = $('authMenu');
    const regModal = $('regModal');
    const regForm = $('regForm');
    const regName = $('regName');
    const regEmail = $('regEmail');
    const regPhone = $('regPhone');
    const regAddress = $('regAddress');
    const regSubmit = $('regSubmit');
    const regSkip = $('regSkip');
    const toastEl = $('toast');
    const IN_APP = /Instagram|TikTok|musical_ly|Line\/|Snapchat/i.test(navigator.userAgent || '');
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
            err: 'שגיאה בשמירת התגובה.',
            alt: 'תמונת עבודה',
            galSend: 'פרסם עבודה בגלריה (לפני ואחרי) 📸',
            galSending: 'מעלה תמונות לגלריה... ⏳',
            galLoading: 'טוען עבודות מהגלריה...',
            galEmpty: 'אין עדיין עבודות להצגה בקטגוריה זו.',
            galBadPin: 'אין הרשאת מנהל. זמין רק עבור matan26420@gmail.com.',
            galNeedImgs: 'אנא בחר לפחות תמונה אחת של "לפני" ותמונה אחת של "אחרי".',
            galErr: 'שגיאה בהעלאת העבודה לגלריה.',
            dbErr: 'לא ניתן לטעון נתונים כרגע.',
            login: 'כניסה',
            logout: 'התנתקות',
            hello: n => `שלום, ${n}`,
            menuTitle: 'כניסה להרשמה מהירה',
            menuSub: 'אפשר להירשם בקליק או להמשיך לגלוש.',
            withGoogle: 'המשך עם Google',
            editDetails: 'עריכת הפרטים שלי',
            openStatsMenu: 'סטטיסטיקת מנהל',
            inApp: 'פתחת מתוך אפליקציה. פתח בדפדפן רגיל לכניסה עם Google.',
            regTitleNew: 'עוד רגע אתם רשומים 🎉',
            regTitleEdit: 'עריכת הפרטים שלי',
            regSubNew: 'השלימו פרטים כדי שנוכל לחזור אליכם:',
            regSubEdit: 'עדכנו ושמרו.',
            regSave: 'שמור והירשם ✅',
            regSaveEdit: 'שמור שינויים',
            regSaving: 'שומר... ⏳',
            phoneBad: 'מספר טלפון לא תקין.',
            emailBad: 'מייל לא תקין.',
            addrBad: 'נא להזין כתובת / מיקום.',
            regErr: 'שגיאה בשמירת הפרטים.',
            authErr: 'הכניסה נכשלה.',
            authExists: 'קיים חשבון עם אותו מייל.',
            authUnavailable: 'שירות ההרשמה אינו זמין.',
            toastRegistered: 'נרשמתם בהצלחה ✅',
            toastSaved: 'הפרטים נשמרו ✅',
            toastBye: 'התנתקתם.',
            toastWelcome: n => `ברוכים השבים, ${n} 👋`,
            toastSend: 'לחצו כאן לשליחת ההודעה בוואטסאפ',
            adminBadge: '👑 מנהל',
            del: 'מחק',
            delConfirm: 'למחוק פריט זה?',
            delErr: 'המחיקה נכשלה.',
            usersTitle: 'נרשמים באתר',
            usersEmpty: 'אין עדיין נרשמים.',
            usersErr: 'שגיאה בקריאת נרשמים.',
            permDenied: 'אין הרשאת מנהל.',
            before: 'לפני העבודה',
            after: 'אחרי העבודה',
            statsTitle: 'סטטיסטיקת כניסות',
            statTotal: 'סה״כ כניסות',
            statUnique: 'מבקרים ייחודיים',
            statToday: 'כניסות היום',
            statWeek: 'כניסות ב-7 ימים',
            statsErr: 'שגיאה בקריאת סטטיסטיקה.',
            backupDone: 'הגיבוי ירד.',
            backupErr: 'שגיאה בגיבוי.'
        },
        ru: {
            labels: ['', 'Плохо', 'Не очень', 'Нормально', 'Хорошо', 'Отлично'],
            rating: v => `${M.ru.labels[Math.ceil(v)]} · ${v} из 5`,
            reviewsWord: n => `Отзывов: ${n}`,
            more: 'Показать ещё',
            send: 'Опубликовать и отправить в WhatsApp 🚀',
            sending: 'Загрузка... ⏳',
            loading: 'Загрузка отзывов...',
            empty: 'Нет отзывов в этой категории.',
            fill: 'Заполните все поля формы.',
            max: 'Максимум 10 фото.',
            err: 'Ошибка сохранения.',
            alt: 'Фото работы',
            galSend: 'Опубликовать (До и После) 📸',
            galSending: 'Загрузка в галерею... ⏳',
            galLoading: 'Загрузка галереи...',
            galEmpty: 'Нет работ в этой категории.',
            galBadPin: 'Нет прав администратора.',
            galNeedImgs: 'Выберите фото «До» и «После».',
            galErr: 'Ошибка загрузки в галерею.',
            dbErr: 'Ошибка загрузки данных.',
            login: 'Войти',
            logout: 'Выйти',
            hello: n => `Здравствуйте, ${n}`,
            menuTitle: 'Быстрый вход',
            menuSub: 'Войдите в один клик или продолжайте.',
            withGoogle: 'Продолжить с Google',
            editDetails: 'Мои данные',
            openStatsMenu: 'Статистика админа',
            inApp: 'Откройте в обычном браузере для входа через Google.',
            regTitleNew: 'Почти готово 🎉',
            regTitleEdit: 'Мои данные',
            regSubNew: 'Укажите данные для связи:',
            regSubEdit: 'Обновите данные.',
            regSave: 'Сохранить ✅',
            regSaveEdit: 'Сохранить',
            regSaving: 'Сохранение... ⏳',
            phoneBad: 'Неверный телефон.',
            emailBad: 'Неверная почта.',
            addrBad: 'Укажите адрес.',
            regErr: 'Ошибка сохранения.',
            authErr: 'Ошибка входа.',
            authExists: 'Аккаунт уже существует.',
            authUnavailable: 'Вход недоступен.',
            toastRegistered: 'Регистрация успешна ✅',
            toastSaved: 'Сохранено ✅',
            toastBye: 'Вы вышли.',
            toastWelcome: n => `С возвращением, ${n} 👋`,
            toastSend: 'Отправить в WhatsApp',
            adminBadge: '👑 Администратор',
            del: 'Удалить',
            delConfirm: 'Удалить элемент?',
            delErr: 'Ошибка удаления.',
            usersTitle: 'Пользователи',
            usersEmpty: 'Список пуст.',
            usersErr: 'Ошибка загрузки списка.',
            permDenied: 'Нет прав.',
            before: 'ДО работы',
            after: 'ПОСЛЕ работы',
            statsTitle: 'Статистика',
            statTotal: 'Всего посещений',
            statUnique: 'Уникальные',
            statToday: 'Сегодня',
            statWeek: 'За 7 дней',
            statsErr: 'Ошибка статистики.',
            backupDone: 'Резервная копия скачана.',
            backupErr: 'Ошибка резервного копирования.'
        }
    };
    function setView(v) {
        currentView = ['home', 'emergency', 'gallery', 'reviews'].includes(v) ? v : 'home';
        ['home', 'emergency', 'gallery', 'reviews'].forEach(key => {
            const tab = $('tab-' + key);
            const sec = $('view-' + key);
            if (tab) tab.classList.toggle('on', key === currentView);
            if (sec) sec.classList.toggle('active', key === currentView);
        });
        try { localStorage.setItem('mrView', currentView); } catch (e) {}
        window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    async function toggleTopAdminStats() {
        if (!isAdmin()) return;
        const box = $('topStatsBox');
        if (!box) return;
        if (box.classList.contains('open')) {
            box.classList.remove('open');
            return;
        }
        try {
            const snap = await database.ref('stats').once('value');
            const v = snap.val() || {};
            const daily = v.daily || {};
            const today = ymd(new Date());
            let week = 0;
            for (let i = 0; i < 7; i++) {
                const d = new Date();
                d.setDate(d.getDate() - i);
                week += daily[ymd(d)] || 0;
            }
            lastStats = {
                total: v.totalVisits || 0,
                unique: v.uniqueVisitors || 0,
                today: daily[today] || 0,
                week
            };
            renderTopStats(lastStats);
            box.classList.add('open');
        } catch (e) {
            alert(M[lang].statsErr);
        }
    }

    function renderTopStats(s) {
        const box = $('topStatsBox');
        const m = M[lang];
        if (!box) return;
        box.innerHTML = `<div><b>📊 ${m.statsTitle}</b></div><div>${m.statTotal}: <b>${s.total}</b></div><div>${m.statUnique}: <b>${s.unique}</b></div><div>${m.statToday}: <b>${s.today}</b></div><div>${m.statWeek}: <b>${s.week}</b></div>`;
    }
    function escapeHTML(str) {
        return String(str ?? '').replace(/[&<>'"]/g, tag => ({
            '&': '&amp;',
            '<': '&lt;',
            '>': '&gt;',
            "'": '&#39;',
            '"': '&quot;'
        }[tag]));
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
    document.addEventListener('keydown', e => {
        if (e.key === 'Escape') closeLightbox();
    });

    toggleGalleryUploadBtn.addEventListener('click', () => {
        if (isAdmin()) galleryUploadBox.classList.toggle('open');
    });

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
            if (isSafeUrl(u)) {
                grid.appendChild(makeImg(u, Array.isArray(backups) ? backups[i] : '', alt));
            }
        });
        return grid;
    }
    function updateOpenNow() {
        const b = $('openNow');
        const e = $('emNow');
        const halo = $('logoHalo');
        if (!b || !e) return;
        const p = new Intl.DateTimeFormat('en-US', {
            timeZone: 'Asia/Jerusalem',
            weekday: 'short',
            hour: 'numeric',
            minute: 'numeric',
            hour12: false
        }).formatToParts(new Date());
        const g = t => p.find(x => x.type === t).value;
        const n = { Sun: 0, Mon: 1, Tue: 2, Wed: 3, Thu: 4, Fri: 5, Sat: 6 }[g('weekday')];
        const m = (+g('hour') % 24) * 60 + (+g('minute'));
        const open = n <= 4 ? (m >= 480 && m < 1200) : n === 5 ? (m >= 540 && m < 840) : false;
        const ru = lang === 'ru';
        if (halo) halo.classList.toggle('closed', !open);
        document.querySelectorAll('.hours-row').forEach(r => {
            const d = r.dataset.d.split(',');
            r.classList.toggle('today', +d[0] <= n && n <= +d[d.length - 1]);
        });
        b.className = 'status ' + (open ? 'on' : 'off');
        b.textContent = open
            ? (ru ? 'Сейчас открыто' : 'פתוח עכשיו')
            : n === 6
                ? (ru ? 'Суббота — только экстренные случаи' : 'שבת – מקרה חירום בלבד')
                : (ru ? 'Сейчас закрыто' : 'סגור כעת');
        e.className = 'status on';
        e.textContent = n === 6
            ? (ru ? 'Экстренные услуги: по телефону' : 'שירותי חירום בתיאום טלפוני')
            : (ru ? 'Экстренные услуги доступны' : 'שירותי חירום זמינים');
    }

    setInterval(updateOpenNow, 60000);

    function updateEmergencyLink() {
        if (!emergencyTypeEl || !emergencyCityEl || !emergencyWaBtn) return;
        const msg = `🚨 קריאת חירום – M.R. הכל לבית\nסוג המקרה: ${emergencyTypeEl.value}\nעיר/אזור: ${emergencyCityEl.value.trim() || 'לא צוין'}\nמצרף תמונה/וידאו ופרטים:`;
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
        updateOpenNow();
        renderAuthUI();
        renderGallery();
        renderReviews();
        if (isAdmin() && $('topStatsBox') && $('topStatsBox').classList.contains('open') && lastStats) {
            renderTopStats(lastStats);
        }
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
            s.querySelector('.fill').style.width = (Math.max(0, Math.min(1, val - i)) * 100) + '%';
        });
    }

    stars.forEach((star, i) => star.addEventListener('click', (e) => {
        const r = star.getBoundingClientRect();
        const rtl = document.documentElement.dir === 'rtl';
        const frac = rtl ? (r.right - e.clientX) / r.width : (e.clientX - r.left) / r.width;
        paintStars(i + (frac <= 0.5 ? 0.5 : 1));
    }));

    function normRating(r) {
        const n = parseFloat(r);
        return isFinite(n) ? Math.min(5, Math.max(0.5, Math.round(n * 2) / 2)) : 5;
    }

    function starsDisplay(rating) {
        return `<span class="stars-display" aria-hidden="true">★★★★★<span class="fill" style="width:${(normRating(rating) / 5) * 100}%">★★★★★</span></span>`;
    }

    function getStarsHTML(rating) {
        const n = normRating(rating);
        return `<span class="rating-pill" title="${n}/5">${starsDisplay(n)}<b>${n}</b></span>`;
    }

    function renderSummary(list) {
        const box = $('ratingSummary');
        const rated = list.filter(r => r && r.rating !== undefined);
        if (!rated.length) {
            box.classList.remove('show');
            box.innerHTML = '';
            return;
        }
        const dist = [0, 0, 0, 0, 0, 0];
        let sum = 0;
        rated.forEach(r => {
            const n = normRating(r.rating);
            sum += n;
            dist[Math.min(5, Math.max(1, Math.round(n)))]++;
        });
        const avg = Math.round((sum / rated.length) * 10) / 10;
        let bars = '';
        for (let k = 5; k >= 1; k--) {
            bars += `<div class="rs-row"><span class="lbl">${k}★</span><div class="rs-track"><i style="width:${Math.round((dist[k] / rated.length) * 100)}%"></i></div><span class="n">${dist[k]}</span></div>`;
        }
        box.innerHTML = `<div class="rs-score"><div class="num">${avg.toFixed(1)}</div>${starsDisplay(avg)}<div class="cnt">${M[lang].reviewsWord(rated.length)}</div></div><div class="rs-bars">${bars}</div>`;
        box.classList.add('show');
    }

    async function compressImage(file) {
        try {
            if (!file.type.startsWith('image/') || file.type === 'image/gif') return file;
            const MAX = 1600;
            const bmp = await createImageBitmap(file);
            const scale = Math.min(1, MAX / Math.max(bmp.width, bmp.height));
            if (scale === 1 && file.size < 1.5 * 1024 * 1024) {
                bmp.close && bmp.close();
                return file;
            }
            const canvas = document.createElement('canvas');
            canvas.width = Math.round(bmp.width * scale);
            canvas.height = Math.round(bmp.height * scale);
            canvas.getContext('2d').drawImage(bmp, 0, 0, canvas.width, canvas.height);
            bmp.close && bmp.close();
            return (await new Promise(res => canvas.toBlob(res, 'image/jpeg', 0.85))) || file;
        } catch (e) {
            return file;
        }
    }

    async function uploadToImgBB(file) {
        const fd = new FormData();
        fd.append('image', file);
        const res = await fetch(`https://api.imgbb.com/1/upload?key=${encodeURIComponent(IMGBB_API_KEY)}`, {
            method: 'POST',
            body: fd
        });
        const data = await res.json();
        if (!res.ok || !data.success || !data.data || !data.data.url) throw new Error('ImgBB failed');
        return data.data.url;
    }

    async function uploadToCloudinary(file) {
        if (!CLOUDINARY_CLOUD_NAME || !CLOUDINARY_UPLOAD_PRESET) throw new Error('No Cloudinary');
        const fd = new FormData();
        fd.append('file', file);
        fd.append('upload_preset', CLOUDINARY_UPLOAD_PRESET);
        const res = await fetch(`https://api.cloudinary.com/v1_1/${encodeURIComponent(CLOUDINARY_CLOUD_NAME)}/image/upload`, {
            method: 'POST',
            body: fd
        });
        const data = await res.json();
        if (!res.ok || !data.secure_url) throw new Error('Cloudinary failed');
        return data.secure_url;
    }

    async function uploadImage(originalFile) {
        const file = await compressImage(originalFile);
        const cloudOn = !!(CLOUDINARY_CLOUD_NAME && CLOUDINARY_UPLOAD_PRESET);
        const [a, b] = await Promise.allSettled([
            uploadToImgBB(file),
            cloudOn ? uploadToCloudinary(file) : Promise.reject(new Error('off'))
        ]);
        const imgbb = a.status === 'fulfilled' ? a.value : '';
        const cloud = b.status === 'fulfilled' ? b.value : '';
        if (!imgbb && !cloud) throw new Error('Upload failed');
        return { url: imgbb || cloud, backup: imgbb ? cloud : '' };
    }

    async function uploadMany(files) {
        const urls = [];
        const backups = [];
        for (const f of files) {
            const r = await uploadImage(f);
            urls.push(r.url);
            backups.push(r.backup || '');
        }
        return { urls, backups, hasBackup: backups.some(Boolean) };
    }

    function incr(ref) {
        return ref.set(firebase.database.ServerValue.increment(1));
    }

    function trackVisit() {
        if (!database) return;
        try {
            if (sessionStorage.getItem('mrCounted')) return;
            sessionStorage.setItem('mrCounted', '1');
        } catch (e) {}
        const now = new Date();
        const day = now.getFullYear() + '-' + String(now.getMonth() + 1).padStart(2, '0') + '-' + String(now.getDate()).padStart(2, '0');
        incr(database.ref('stats/totalVisits')).catch(() => {});
        incr(database.ref('stats/daily/' + day)).catch(() => {});
        let isNew = true;
        try {
            if (localStorage.getItem('mrVisitor')) isNew = false;
            else localStorage.setItem('mrVisitor', String(Date.now()));
        } catch (e) {}
        if (isNew) incr(database.ref('stats/uniqueVisitors')).catch(() => {});
    }

    function isAdmin() {
        return !!(currentUser && currentUser.email && currentUser.emailVerified && ADMIN_EMAILS.includes(String(currentUser.email).toLowerCase()));
    }

    function adminOk() {
        if (isAdmin()) return true;
        alert(M[lang].galBadPin);
        return false;
    }

    function applyAdminUI() {
        const a = isAdmin();
        toggleGalleryUploadBtn.style.display = a ? '' : 'none';
        if (!a) {
            galleryUploadBox.classList.remove('open');
            $('usersPanel').classList.remove('open');
            $('usersPanel').innerHTML = '';
        }
        backupBtn.style.display = a ? '' : 'none';
        $('usersBtn').style.display = a ? '' : 'none';
    }

    async function deleteItem(node, key) {
        if (!adminOk() || !key || !confirm(M[lang].delConfirm)) return;
        try {
            await database.ref(node + '/' + key).remove();
        } catch (e) {
            alert(M[lang].delErr);
        }
    }

    function addDeleteBtn(card, node, key) {
        if (!isAdmin() || !key) return;
        const b = document.createElement('button');
        b.type = 'button';
        b.className = 'del-btn';
        b.textContent = '🗑️ ' + M[lang].del;
        b.addEventListener('click', () => deleteItem(node, key));
        card.appendChild(b);
    }

    function ymd(d) {
        return d.getFullYear() + '-' + String(d.getMonth() + 1).padStart(2, '0') + '-' + String(d.getDate()).padStart(2, '0');
    }

    $('usersBtn').addEventListener('click', async () => {
        if (!adminOk()) return;
        const panel = $('usersPanel');
        try {
            const snap = await database.ref('users').once('value');
            const v = snap.val() || {};
            const list = Object.keys(v).map(k => v[k]).filter(Boolean).sort((a, b) => (b.createdAt || 0) - (a.createdAt || 0));
            let html = `<div><b>👥 ${M[lang].usersTitle} (${list.length})</b></div>`;
            if (!list.length) html += `<div>${M[lang].usersEmpty}</div>`;
            list.forEach(u => {
                const ph = String(u.phone || '');
                const d = new Date(u.createdAt || 0).toLocaleDateString(lang === 'ru' ? 'ru-RU' : 'he-IL');
                html += `<div class="u-row"><b>${escapeHTML(u.name || '-')}</b><br>📞 ${escapeHTML(ph)}<br>✉️ ${escapeHTML(u.email || '')}<br>📍 ${escapeHTML(u.address || '')}<br>🗓️ ${escapeHTML(d)}</div>`;
            });
            panel.innerHTML = html;
            panel.classList.add('open');
        } catch (e) {
            alert(M[lang].usersErr);
        }
    });

    backupBtn.addEventListener('click', async () => {
        if (!adminOk()) return;
        try {
            const [r, g, s, u] = await Promise.all([
                database.ref('reviews').once('value'),
                database.ref('gallery').once('value'),
                database.ref('stats').once('value'),
                database.ref('users').once('value').catch(() => null)
            ]);
            const backup = {
                createdAt: new Date().toISOString(),
                reviews: r.val() || {},
                gallery: g.val() || {},
                stats: s.val() || {}
            };
            if (u) backup.users = u.val() || {};
            const blob = new Blob([JSON.stringify(backup, null, 2)], { type: 'application/json' });
            const a = document.createElement('a');
            a.href = URL.createObjectURL(blob);
            a.download = 'mr-backup-' + ymd(new Date()) + '.json';
            document.body.appendChild(a);
            a.click();
            a.remove();
            alert(M[lang].backupDone);
        } catch (e) {
            alert(M[lang].backupErr);
        }
    });
    function renderGallery() {
        galleryList.innerHTML = '';
        const sel = filterGalleryCategory.value;
        const list = sel === 'all' ? allGallery : allGallery.filter(item => item && item.category === sel);
        if (!list.length) {
            galleryList.innerHTML = `<p style="color:#777;text-align:center;">${M[lang].galEmpty}</p>`;
            return;
        }
        const frag = document.createDocumentFragment();
        list.slice(0, galleryShown).forEach(item => {
            const card = document.createElement('div');
            card.className = 'review-card';
            card.innerHTML = `<div class="review-header"><span>🛠️ ${escapeHTML(item.title)} (${escapeHTML(catLabel(item.category))})</span><span>📅 ${escapeHTML(item.date || '')}</span></div><div class="before-after-columns"><div class="ba-col"><span class="ba-badge before">${M[lang].before}</span><div data-slot="before"></div></div><div class="ba-col"><span class="ba-badge after">${M[lang].after}</span><div data-slot="after"></div></div></div>`;
            card.querySelector('[data-slot="before"]').appendChild(buildImgGrid(item.beforeUrls, item.beforeBackup, M[lang].before));
            card.querySelector('[data-slot="after"]').appendChild(buildImgGrid(item.afterUrls, item.afterBackup, M[lang].after));
            addDeleteBtn(card, 'gallery', item._k);
            frag.appendChild(card);
        });
        galleryList.appendChild(frag);
        if (list.length > galleryShown) {
            const more = document.createElement('button');
            more.type = 'button';
            more.className = 'more-btn';
            more.textContent = M[lang].more;
            more.addEventListener('click', () => {
                galleryShown += 6;
                renderGallery();
            });
            galleryList.appendChild(more);
        }
    }

    filterGalleryCategory.addEventListener('change', () => {
        galleryShown = 6;
        renderGallery();
    });

    galleryForm.addEventListener('submit', async function(e) {
        e.preventDefault();
        if (!adminOk()) return;
        const category = $('galleryCategory').value;
        const title = $('galleryTitle').value.trim();
        const bFiles = Array.from($('beforeImages').files || []);
        const aFiles = Array.from($('afterImages').files || []);
        if (!category || !title) return alert(M[lang].fill);
        if (!bFiles.length || !aFiles.length) return alert(M[lang].galNeedImgs);
        if (bFiles.length > 10 || aFiles.length > 10) return alert(M[lang].max);
        gallerySubmitBtn.disabled = true;
        gallerySubmitBtn.innerHTML = M[lang].galSending;
        try {
            const before = await uploadMany(bFiles);
            const after = await uploadMany(aFiles);
            const entry = {
                category,
                title,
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
            alert(M[lang].galErr);
        } finally {
            gallerySubmitBtn.disabled = false;
            gallerySubmitBtn.innerHTML = M[lang].galSend;
        }
    });

    function renderReviews() {
        reviewsList.innerHTML = '';
        const sel = filterCategory.value;
        const list = sel === 'all' ? allReviews : allReviews.filter(r => r && r.category === sel);
        renderSummary(list);
        if (!list.length) {
            reviewsList.innerHTML = `<p style="color:#777;text-align:center;">${M[lang].empty}</p>`;
            return;
        }
        const frag = document.createDocumentFragment();
        list.slice(0, reviewsShown).forEach(r => {
            const card = document.createElement('div');
            card.className = 'review-card';
            const init = escapeHTML((Array.from(String(r.name || '?').trim())[0] || '?').toUpperCase());
            card.innerHTML = `<div class="review-top"><div class="avatar">${init}</div><div class="review-meta"><div class="review-name">${escapeHTML(r.name)}</div><span class="chip">${escapeHTML(catLabel(r.category))}</span></div>${getStarsHTML(r.rating)}</div><p class="review-text">${escapeHTML(r.text)}</p><div data-slot="imgs"></div><div class="review-date">📅 ${escapeHTML(r.date || '')}</div>`;
            if (Array.isArray(r.imageUrls) && r.imageUrls.length) {
                card.querySelector('[data-slot="imgs"]').appendChild(buildImgGrid(r.imageUrls, r.imageBackups, M[lang].alt));
            }
            addDeleteBtn(card, 'reviews', r._k);
            frag.appendChild(card);
        });
        reviewsList.appendChild(frag);
        if (list.length > reviewsShown) {
            const more = document.createElement('button');
            more.type = 'button';
            more.className = 'more-btn';
            more.textContent = M[lang].more;
            more.addEventListener('click', () => {
                reviewsShown += PAGE;
                renderReviews();
            });
            reviewsList.appendChild(more);
        }
    }

    filterCategory.addEventListener('change', () => {
        reviewsShown = PAGE;
        renderReviews();
    });

    reviewForm.addEventListener('submit', async function(e) {
        e.preventDefault();
        const name = $('reviewerName').value.trim();
        const category = $('reviewCategory').value;
        const rating = Math.min(5, Math.max(0.5, parseFloat(reviewRatingInput.value) || 5));
        const text = $('reviewText').value.trim();
        const files = Array.from($('reviewImages').files || []);
        if (!name || !category || !text) return alert(M[lang].fill);
        if (files.length > 10) return alert(M[lang].max);
        submitBtn.disabled = true;
        submitBtn.innerHTML = M[lang].sending;
        let saved = false;
        try {
            const up = files.length ? await uploadMany(files) : { urls: [], backups: [], hasBackup: false };
            const item = {
                name,
                category,
                rating,
                text,
                imageUrls: up.urls,
                date: new Date().toLocaleDateString(lang === 'ru' ? 'ru-RU' : 'he-IL'),
                createdAt: Date.now()
            };
            if (up.hasBackup) item.imageBackups = up.backups;
            await reviewsRef.push(item);
            saved = true;
            reviewForm.reset();
            paintStars(5);
            prefillReviewName();
        } catch (err) {
            alert(M[lang].err);
        } finally {
            submitBtn.disabled = false;
            submitBtn.innerHTML = M[lang].send;
        }
        if (saved) {
            const waText = `⭐ תגובה חדשה באתר M.R. הכל לבית\nשם: ${name}\nשירות: ${category}\nדירוג: ${rating}/5\nתגובה: ${text}`;
            window.open(`https://wa.me/${WA_NUMBER}?text=${encodeURIComponent(waText)}`, '_blank');
        }
    });
    emergencyTypeEl.addEventListener('change', updateEmergencyLink);
    emergencyCityEl.addEventListener('input', updateEmergencyLink);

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
        return id === 'google.com' ? 'Google' : (id || '');
    }

    function renderAuthUI() {
        const m = M[lang];
        if (currentUser) {
            const nm = displayName() || m.login;
            authBtn.innerHTML = `<span class="mini-avatar">${escapeHTML((Array.from(nm)[0] || '?').toUpperCase())}</span><span class="nm">${escapeHTML(nm)}</span>`;
            authMenu.innerHTML = `${isAdmin() ? `<div class="admin-badge">${m.adminBadge}</div>` : ''}<h4>${escapeHTML(m.hello(nm))}</h4><p>${escapeHTML(currentUser.email || '')}</p>${isAdmin() ? `<button type="button" class="lnk" id="menuStats">📊 ${m.openStatsMenu}</button><div class="top-stats-box" id="topStatsBox"></div>` : ''}<button type="button" class="lnk" id="menuEdit">✏️ ${m.editDetails}</button><button type="button" class="lnk out" id="menuOut">🚪 ${m.logout}</button>`;
            if ($('menuStats')) $('menuStats').addEventListener('click', toggleTopAdminStats);
            $('menuEdit').addEventListener('click', () => {
                authMenu.classList.remove('open');
                openRegModal(true);
            });
            $('menuOut').addEventListener('click', doSignOut);
        } else {
            authBtn.innerHTML = `<span class="mini-avatar">👤</span><span class="nm">${m.login}</span>`;
            authMenu.innerHTML = `<h4>${m.menuTitle}</h4><p>${m.menuSub}</p>${IN_APP ? `<div class="warn">${m.inApp}</div>` : ''}<button type="button" class="sso" id="ssoGoogle">🟢 ${m.withGoogle}</button>`;
            $('ssoGoogle').addEventListener('click', signIn);
        }
        $('regTitle').textContent = regIsEdit ? m.regTitleEdit : m.regTitleNew;
        $('regSub').textContent = regIsEdit ? m.regSubEdit : m.regSubNew;
        if (!regSubmit.disabled) regSubmit.innerHTML = regIsEdit ? m.regSaveEdit : m.regSave;
    }

    authBtn.addEventListener('click', (e) => {
        e.stopPropagation();
        authMenu.classList.toggle('open');
    });
    authMenu.addEventListener('click', e => e.stopPropagation());
    document.addEventListener('click', () => authMenu.classList.remove('open'));

    async function signIn() {
        authMenu.classList.remove('open');
        if (!auth) return alert(M[lang].authUnavailable);
        const provider = new firebase.auth.GoogleAuthProvider();
        try {
            await auth.signInWithPopup(provider);
        } catch (err) {
            if (err && (err.code === 'auth/popup-closed-by-user' || err.code === 'auth/cancelled-popup-request')) return;
            if (err && (err.code === 'auth/popup-blocked' || err.code === 'auth/operation-not-supported-in-this-environment')) return auth.signInWithRedirect(provider);
            alert(M[lang].authErr);
        }
    }

    async function doSignOut() {
        authMenu.classList.remove('open');
        try {
            await auth.signOut();
            toast(M[lang].toastBye, 2500);
        } catch (e) {}
    }

    function prefillReviewName() {
        const el = $('reviewerName');
        if (el && !el.value && currentUser) {
            el.value = ((currentProfile && currentProfile.name) || currentUser.displayName || '').trim();
        }
    }

    function normalizePhone(raw) {
        const cleaned = String(raw || '').replace(/[^\d+]/g, '');
        const digits = cleaned.replace(/\D/g, '');
        return (digits.length < 9 || digits.length > 15) ? null : (cleaned.startsWith('+') ? '+' + digits : digits);
    }

    function phoneToWa(phone) {
        const d = phone.replace(/\D/g, '');
        return (phone.startsWith('+') || d.startsWith('972')) ? d : (d.startsWith('0') ? '972' + d.slice(1) : d);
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
    }

    function closeRegModal() {
        regModal.classList.remove('open');
    }

    regSkip.addEventListener('click', () => {
        try { sessionStorage.setItem('mrRegSkip', '1'); } catch (e) {}
        closeRegModal();
    });

    function notifyOwner(profile) {
        const msg = `🆕 לקוח נרשם באתר M.R. הכל לבית\nשם: ${profile.name || '-'}\nטלפון: ${profile.phone}\nמייל: ${profile.email}\nכתובת: ${profile.address}`;
        window.open(`https://wa.me/${WA_NUMBER}?text=${encodeURIComponent(msg)}`, '_blank');
    }

    regForm.addEventListener('submit', async (e) => {
        e.preventDefault();
        const m = M[lang];
        if (!currentUser || !usersRef) return;
        const name = regName.value.trim() || currentUser.displayName || '';
        const email = regEmail.value.trim();
        const phone = normalizePhone(regPhone.value);
        const address = regAddress.value.trim();
        if (!/^\S+@\S+\.\S+$/.test(email)) return alert(m.emailBad);
        if (!phone) return alert(m.phoneBad);
        if (address.length < 3) return alert(m.addrBad);
        const isNew = !currentProfile;
        regSubmit.disabled = true;
        regSubmit.innerHTML = m.regSaving;
        try {
            const now = Date.now();
            const profile = {
                name,
                email,
                phone,
                address,
                provider: providerLabel(currentUser),
                createdAt: (currentProfile && currentProfile.createdAt) || now,
                updatedAt: now,
                lastLogin: now
            };
            await usersRef.child(currentUser.uid).set(profile);
            currentProfile = profile;
            closeRegModal();
            if (isNew) {
                incr(database.ref('stats/registrations')).catch(() => {});
                toast(m.toastRegistered, 5000);
                notifyOwner(profile);
            } else {
                toast(m.toastSaved, 2500);
            }
            prefillReviewName();
        } catch (err) {
            alert(m.regErr);
        } finally {
            regSubmit.disabled = false;
            renderAuthUI();
        }
    });

    function attachFirebaseListeners() {
        if (galleryRef) {
            galleryRef.limitToLast(60).on('value', (snap) => {
                const d = snap.val();
                allGallery = [];
                if (d) {
                    Object.keys(d).forEach(k => {
                        if (d[k]) allGallery.unshift(Object.assign({}, d[k], { _k: k }));
                    });
                }
                renderGallery();
            });
        }
        if (reviewsRef) {
            reviewsRef.limitToLast(100).on('value', (snap) => {
                const d = snap.val();
                allReviews = [];
                if (d) {
                    Object.keys(d).forEach(k => {
                        if (d[k]) allReviews.unshift(Object.assign({}, d[k], { _k: k }));
                    });
                }
                renderReviews();
            });
        }
        if (auth) {
            auth.onAuthStateChanged(async (user) => {
                currentUser = user || null;
                currentProfile = null;
                if (!user) {
                    closeRegModal();
                    renderAuthUI();
                    applyAdminUI();
                    renderGallery();
                    renderReviews();
                    return;
                }
                try {
                    const snap = await usersRef.child(user.uid).once('value');
                    currentProfile = snap.val() || null;
                } catch (e) {}
                renderAuthUI();
                applyAdminUI();
                renderGallery();
                renderReviews();
                if (currentProfile) {
                    usersRef.child(user.uid + '/lastLogin').set(Date.now()).catch(() => {});
                } else {
                    let sk = false;
                    try { sk = !!sessionStorage.getItem('mrRegSkip'); } catch (e) {}
                    if (!sk) openRegModal(false);
                }
                prefillReviewName();
            });
        }
    }

    document.querySelectorAll('.admin-tabs button').forEach(b => b.addEventListener('click', () => {
        document.querySelectorAll('.admin-tabs button').forEach(x => x.classList.toggle('on', x === b));
        document.querySelectorAll('.admin-pane').forEach(p => p.classList.toggle('on', p.dataset.p === b.dataset.pane));
        const panel = { users: 'usersPanel' }[b.dataset.pane];
        if (panel && !$(panel).innerHTML) $('usersBtn').click();
    }));

    let savedLang = 'he';
    let savedView = 'home';
    try {
        const sl = localStorage.getItem('lang');
        if (sl === 'he' || sl === 'ru') savedLang = sl;
        const sv = localStorage.getItem('mrView');
        if (sv === 'home' || sv === 'emergency' || sv === 'gallery' || sv === 'reviews') savedView = sv;
    } catch (e) {}

    paintStars(5);
    setLang(savedLang);
    setView(savedView);
    applyAdminUI();
    if (document.readyState === 'loading') {
        document.addEventListener('DOMContentLoaded', initFirebaseApp, { once: true });
    } else {
        initFirebaseApp();
    }
    window.addEventListener('load', initFirebaseApp, { once: true });
</script>
</body>
</html>
