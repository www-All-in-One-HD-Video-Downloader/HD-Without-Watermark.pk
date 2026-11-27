html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>AllSnap Pro — 5-in-1 HDR Video Downloader (No Watermark)</title>

  <!-- SEO & Social Media Meta Tags -->
  <meta name="description" content="AllSnap Pro is a free 5-in-1 HD Video Downloader for TikTok, Facebook, Instagram, Snapchat, and YouTube. Watch and download videos in HD quality without watermark and with original audio." />
  <meta name="keywords" content="TikTok video downloader, Facebook reels downloader, Instagram reels downloader, Snapchat spotlight downloader, YouTube video downloader, no watermark HD video download, AllSnap Pro" />
  <meta name="author" content="AllSnap Pro" />
  <meta name="robots" content="index, follow" />
  <meta name="theme-color" content="#05060b" />

  <!-- PWA Meta Tags -->
  <meta name="mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <meta name="apple-mobile-web-app-title" content="AllSnap Pro" />
  <link id="pwaManifestLink" rel="manifest" />
  <link id="pwaIconLink" rel="icon" type="image/svg+xml" />
  <link id="appleIconLink" rel="apple-touch-icon" />

  <!-- Open Graph Meta Tags -->
  <meta property="og:title" content="AllSnap Pro — 5-in-1 HD Video Downloader (No Watermark)" />
  <meta property="og:description" content="Download TikTok, Facebook, Instagram, Snapchat & YouTube videos in HD quality without watermark and with full original audio." />
  <meta property="og:type" content="website" />
  <meta property="og:site_name" content="AllSnap Pro" />

  <!-- Twitter Card Meta Tags -->
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:title" content="AllSnap Pro — 5-in-1 HD Video Downloader" />
  <meta name="twitter:description" content="Fast, free & HDR 5-in-1 video downloader without watermark." />

  <!-- Font Awesome Icons CDN -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.7.2/css/all.min.css" />
  <style>
    :root {
      --bg: #05060b;
      --surface: rgba(16, 18, 30, 0.72);
      --surface-solid: #10121e;
      --surface-light: rgba(28, 32, 52, 0.85);
      --border: rgba(255, 255, 255, 0.11);
      --specular: rgba(255, 255, 255, 0.18);
      --accent-1: #00f5eb;
      --accent-2: #6d6aff;
      --accent-3: #ff256e;
      --accent-4: #ffb800;
      --success: #10f5a0;
      --text: #ffffff;
      --muted: #9ca3af;
    }

    /* True HDR Wide-Gamut P3 Colors on Supported Displays */
    @supports (color: color(display-p3 1 1 1)) {
      :root {
        --accent-1: color(display-p3 0 0.98 0.93);
        --accent-2: color(display-p3 0.44 0.43 1);
        --accent-3: color(display-p3 1 0.14 0.44);
        --accent-4: color(display-p3 1 0.75 0);
        --success: color(display-p3 0.08 0.96 0.62);
      }
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
    }

    html { scroll-behavior: smooth; }

    body {
      background-color: var(--bg);
      color: var(--text);
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      overflow-x: hidden;
      position: relative;
    }

    /* HDR Animated Aurora Background Layer */
    .hdr-backdrop {
      position: fixed;
      inset: 0;
      z-index: -2;
      pointer-events: none;
      overflow: hidden;
      background:
        radial-gradient(ellipse 70% 50% at 15% 10%, rgba(0, 245, 235, 0.14), transparent 60%),
        radial-gradient(ellipse 65% 55% at 55% 0%, rgba(109, 106, 255, 0.17), transparent 62%),
        radial-gradient(ellipse 70% 55% at 88% 88%, rgba(255, 37, 110, 0.15), transparent 60%);
    }

    .hdr-orb {
      position: absolute;
      border-radius: 50%;
      filter: blur(85px);
      opacity: 0.48;
      animation: hdrFloat 14s ease-in-out infinite alternate;
    }

    .hdr-orb.one {
      width: 420px;
      height: 420px;
      background: var(--accent-1);
      top: -120px;
      left: -100px;
    }

    .hdr-orb.two {
      width: 460px;
      height: 460px;
      background: var(--accent-3);
      bottom: -140px;
      right: -120px;
      animation-delay: -6s;
    }

    .hdr-grid {
      position: fixed;
      inset: 0;
      z-index: -1;
      pointer-events: none;
      background-image:
        linear-gradient(rgba(255, 255, 255, 0.024) 1px, transparent 1px),
        linear-gradient(90deg, rgba(255, 255, 255, 0.024) 1px, transparent 1px);
      background-size: 46px 46px;
      mask-image: radial-gradient(circle at 50% 35%, black 35%, transparent 85%);
    }

    @keyframes hdrFloat {
      from { transform: translate(0, 0) scale(1); }
      to { transform: translate(45px, 30px) scale(1.12); }
    }

    /* Glassmorphic Header */
    header {
      width: 100%;
      padding: 15px 24px;
      border-bottom: 1px solid var(--border);
      backdrop-filter: blur(22px) saturate(190%);
      -webkit-backdrop-filter: blur(22px) saturate(190%);
      background: rgba(5, 6, 11, 0.72);
      position: sticky;
      top: 0;
      z-index: 50;
    }

    .nav-container {
      max-width: 1120px;
      margin: 0 auto;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
    }

    .logo {
      display: flex;
      align-items: center;
      gap: 11px;
      font-size: 1.5rem;
      font-weight: 800;
      cursor: pointer;
      letter-spacing: -0.5px;
      text-decoration: none;
      color: var(--text);
    }

    .logo-icon {
      width: 40px;
      height: 40px;
      border-radius: 12px;
      background: linear-gradient(135deg, var(--accent-1), var(--accent-2), var(--accent-3));
      display: grid;
      place-items: center;
      font-size: 1.15rem;
      color: #fff;
      box-shadow: 0 0 26px rgba(109, 106, 255, 0.55), inset 0 1px 1px rgba(255, 255, 255, 0.4);
    }

    .logo span {
      background: linear-gradient(90deg, var(--accent-1), #fff, var(--accent-3));
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    .hdr-tag {
      font-size: 0.64rem;
      text-transform: uppercase;
      padding: 2px 7px;
      border-radius: 6px;
      background: linear-gradient(135deg, rgba(0, 245, 235, 0.2), rgba(255, 37, 110, 0.2));
      border: 1px solid rgba(0, 245, 235, 0.45);
      color: var(--accent-1);
      font-weight: 800;
      letter-spacing: 0.7px;
      -webkit-text-fill-color: var(--accent-1);
    }

    .nav-right {
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .nav-link {
      color: var(--muted);
      text-decoration: none;
      font-size: 0.9rem;
      font-weight: 600;
      transition: color 0.2s;
    }

    .nav-link:hover { color: var(--text); }

    .badge {
      font-size: 0.78rem;
      padding: 6px 13px;
      border-radius: 999px;
      background: var(--surface-light);
      border: 1px solid var(--border);
      color: var(--accent-1);
      font-weight: 600;
      display: flex;
      align-items: center;
      gap: 6px;
      box-shadow: inset 0 1px 0 var(--specular);
    }

    /* 3-Line Hamburger Menu Button (Always Visible Right Side) */
    .menu-toggle-btn {
      width: 42px;
      height: 42px;
      border-radius: 12px;
      background: var(--surface-light);
      border: 1px solid var(--border);
      color: var(--text);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 5px;
      cursor: pointer;
      transition: all 0.22s ease;
      box-shadow: inset 0 1px 0 var(--specular);
      position: relative;
    }

    .menu-toggle-btn:hover {
      border-color: var(--accent-1);
      box-shadow: 0 0 18px rgba(0, 245, 235, 0.25);
    }

    .menu-toggle-btn .bar-line {
      width: 20px;
      height: 2.2px;
      border-radius: 99px;
      background: linear-gradient(90deg, var(--accent-1), #fff);
      transition: 0.25s;
    }

    .menu-toggle-btn .bar-line:nth-child(2) {
      width: 15px;
      align-self: flex-end;
      margin-right: 10px;
      background: var(--accent-3);
    }

    /* Slide-Out Right Menu Drawer */
    .drawer-backdrop {
      display: none;
      position: fixed;
      inset: 0;
      background: rgba(3, 4, 9, 0.72);
      backdrop-filter: blur(6px);
      z-index: 120;
    }

    .drawer-backdrop.open { display: block; }

    .side-drawer {
      position: fixed;
      top: 0;
      right: -360px;
      width: 330px;
      max-width: 90vw;
      height: 100vh;
      background: rgba(12, 14, 25, 0.97);
      backdrop-filter: blur(26px) saturate(190%);
      -webkit-backdrop-filter: blur(26px) saturate(190%);
      border-left: 1px solid var(--border);
      z-index: 130;
      padding: 22px 18px;
      display: flex;
      flex-direction: column;
      gap: 16px;
      transition: right 0.3s cubic-bezier(0.16, 1, 0.3, 1);
      box-shadow: -18px 0 60px rgba(0, 0, 0, 0.7);
      overflow-y: auto;
    }

    .side-drawer.open { right: 0; }

    .drawer-head {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding-bottom: 14px;
      border-bottom: 1px solid var(--border);
    }

    .drawer-title {
      font-size: 1.08rem;
      font-weight: 800;
      display: flex;
      align-items: center;
      gap: 8px;
      color: var(--accent-1);
    }

    .drawer-close {
      width: 34px;
      height: 34px;
      border-radius: 10px;
      background: var(--surface-light);
      border: 1px solid var(--border);
      color: var(--text);
      cursor: pointer;
      display: grid;
      place-items: center;
      transition: 0.2s;
    }

    .drawer-close:hover { border-color: var(--accent-3); color: var(--accent-3); }

    .drawer-user-card {
      background: linear-gradient(135deg, rgba(0, 245, 235, 0.09), rgba(109, 106, 255, 0.12));
      border: 1px solid rgba(0, 245, 235, 0.25);
      border-radius: 14px;
      padding: 14px;
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .drawer-avatar {
      width: 42px;
      height: 42px;
      border-radius: 12px;
      background: linear-gradient(135deg, var(--accent-2), var(--accent-3));
      display: grid;
      place-items: center;
      font-size: 1.1rem;
      flex-shrink: 0;
    }

    .drawer-user-info { flex: 1; min-width: 0; }
    .drawer-user-name { font-size: 0.94rem; font-weight: 700; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
    .drawer-user-sub { font-size: 0.78rem; color: var(--muted); white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }

    .drawer-menu-list {
      display: flex;
      flex-direction: column;
      gap: 10px;
    }

    .drawer-item {
      width: 100%;
      background: rgba(255, 255, 255, 0.03);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 13px 14px;
      color: var(--text);
      cursor: pointer;
      display: flex;
      align-items: center;
      gap: 13px;
      text-align: left;
      transition: all 0.2s ease;
    }

    .drawer-item:hover {
      background: rgba(0, 245, 235, 0.09);
      border-color: var(--accent-1);
      transform: translateX(-3px);
    }

    .drawer-item-icon {
      width: 38px;
      height: 38px;
      border-radius: 10px;
      background: var(--surface-light);
      display: grid;
      place-items: center;
      font-size: 1rem;
      color: var(--accent-1);
      flex-shrink: 0;
    }

    .drawer-item:nth-child(2) .drawer-item-icon { color: var(--accent-4); }
    .drawer-item:nth-child(3) .drawer-item-icon { color: var(--accent-3); }
    .drawer-item:nth-child(4) .drawer-item-icon { color: var(--success); }

    .drawer-item-text { flex: 1; }
    .drawer-item-title { font-size: 0.93rem; font-weight: 700; display: block; }
    .drawer-item-desc { font-size: 0.76rem; color: var(--muted); display: block; margin-top: 2px; }

    .drawer-footer {
      margin-top: auto;
      padding-top: 14px;
      border-top: 1px solid var(--border);
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    /* Main Container */
    main {
      flex: 1;
      width: 100%;
      max-width: 1100px;
      margin: 0 auto;
      padding: 40px 20px 64px;
    }

    /* Pages */
    .page {
      display: none;
      animation: fadeSlideUp 0.42s cubic-bezier(0.16, 1, 0.3, 1) forwards;
    }

    .page.active { display: block; }

    @keyframes fadeSlideUp {
      from { opacity: 0; transform: translateY(18px); }
      to { opacity: 1; transform: translateY(0); }
    }

    /* LOCK BANNER ON HOME */
    .lock-notice-bar {
      display: none;
      align-items: center;
      justify-content: center;
      flex-wrap: wrap;
      gap: 10px;
      margin: 0 auto 18px;
      max-width: 720px;
      padding: 10px 16px;
      border-radius: 14px;
      background: rgba(255, 37, 110, 0.1);
      border: 1px solid rgba(255, 37, 110, 0.35);
      color: #ffd1dc;
      font-size: 0.85rem;
      font-weight: 600;
    }

    .lock-notice-bar.visible { display: flex; }

    .lock-notice-btn {
      background: linear-gradient(135deg, var(--accent-1), #00b4d8);
      color: #000;
      border: none;
      padding: 5px 12px;
      border-radius: 999px;
      font-size: 0.78rem;
      font-weight: 800;
      cursor: pointer;
      transition: transform 0.15s;
    }

    .lock-notice-btn:hover { transform: scale(1.04); }

    /* SHARED SUB-PAGE CARD STYLES (AUTH, PROMO, INVITE, PWA) */
    .subpage-wrap {
      max-width: 620px;
      margin: 0 auto;
    }

    .subpage-card {
      background: var(--surface);
      backdrop-filter: blur(22px) saturate(185%);
      -webkit-backdrop-filter: blur(22px) saturate(185%);
      border: 1px solid var(--border);
      border-radius: 22px;
      padding: 30px 26px;
      box-shadow: 0 24px 60px rgba(0, 0, 0, 0.55), inset 0 1px 0 var(--specular);
    }

    .subpage-header {
      text-align: center;
      margin-bottom: 24px;
    }

    .subpage-badge-icon {
      width: 56px;
      height: 56px;
      margin: 0 auto 14px;
      border-radius: 16px;
      background: linear-gradient(135deg, var(--accent-1), var(--accent-2), var(--accent-3));
      display: grid;
      place-items: center;
      font-size: 1.45rem;
      color: #fff;
      box-shadow: 0 0 28px rgba(109, 106, 255, 0.45);
    }

    .subpage-header h2 {
      font-size: 1.65rem;
      font-weight: 800;
      margin-bottom: 6px;
    }

    .subpage-header p {
      color: var(--muted);
      font-size: 0.92rem;
      line-height: 1.55;
    }

    .auth-tabs {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 8px;
      background: rgba(5, 6, 11, 0.8);
      padding: 6px;
      border-radius: 14px;
      border: 1px solid var(--border);
      margin-bottom: 22px;
    }

    .auth-tab-btn {
      background: transparent;
      border: none;
      color: var(--muted);
      padding: 11px;
      border-radius: 10px;
      font-size: 0.94rem;
      font-weight: 700;
      cursor: pointer;
      transition: 0.2s;
    }

    .auth-tab-btn.active {
      background: linear-gradient(135deg, var(--accent-2), var(--accent-3));
      color: #fff;
      box-shadow: 0 6px 20px rgba(255, 37, 110, 0.3);
    }

    .form-stack {
      display: flex;
      flex-direction: column;
      gap: 15px;
    }

    .field-group {
      display: flex;
      flex-direction: column;
      gap: 6px;
      text-align: left;
    }

    .field-group label {
      font-size: 0.84rem;
      font-weight: 600;
      color: #d1d5db;
      display: flex;
      align-items: center;
      justify-content: space-between;
    }

    .req-tag {
      font-size: 0.72rem;
      color: var(--accent-3);
      font-weight: 700;
    }

    .field-input-box {
      display: flex;
      align-items: center;
      gap: 10px;
      background: rgba(5, 6, 11, 0.85);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 0 14px;
      transition: border-color 0.2s, box-shadow 0.2s;
    }

    .field-input-box:focus-within {
      border-color: var(--accent-1);
      box-shadow: 0 0 0 3px rgba(0, 245, 235, 0.12);
    }

    .field-input-box i {
      color: var(--accent-1);
      font-size: 0.95rem;
    }

    .field-input-box input {
      width: 100%;
      background: transparent;
      border: none;
      outline: none;
      color: var(--text);
      font-size: 0.96rem;
      padding: 13px 0;
    }

    .field-input-box input::placeholder { color: #6b7280; }

    .eye-toggle {
      background: transparent;
      border: none;
      color: var(--muted);
      cursor: pointer;
      padding: 4px;
    }

    .eye-toggle:hover { color: #fff; }

    .form-feedback {
      font-size: 0.88rem;
      font-weight: 600;
      min-height: 20px;
      text-align: center;
    }

    .form-feedback.err { color: #ff6b81; }
    .form-feedback.ok { color: var(--success); }

    .primary-action-btn {
      width: 100%;
      padding: 14px 20px;
      border: none;
      border-radius: 12px;
      background: linear-gradient(135deg, var(--accent-1), #00b4d8);
      color: #000;
      font-size: 1rem;
      font-weight: 800;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 9px;
      transition: transform 0.15s, box-shadow 0.2s;
      box-shadow: 0 8px 26px rgba(0, 245, 235, 0.25);
    }

    .primary-action-btn:hover { transform: translateY(-2px); }

    .secondary-action-btn {
      width: 100%;
      padding: 13px 18px;
      border: none;
      border-radius: 12px;
      background: linear-gradient(135deg, var(--accent-2), var(--accent-3));
      color: #fff;
      font-size: 0.96rem;
      font-weight: 700;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 9px;
      transition: transform 0.15s;
      box-shadow: 0 8px 24px rgba(255, 37, 110, 0.28);
    }

    .secondary-action-btn:hover { transform: translateY(-2px); }

    /* Invite Code Big Display */
    .invite-code-box {
      background: rgba(5, 6, 11, 0.88);
      border: 1px dashed var(--accent-1);
      border-radius: 16px;
      padding: 20px;
      text-align: center;
      margin-bottom: 18px;
    }

    .invite-code-label {
      font-size: 0.78rem;
      text-transform: uppercase;
      letter-spacing: 1px;
      color: var(--muted);
      margin-bottom: 8px;
    }

    .invite-code-digits {
      font-size: 2.3rem;
      font-weight: 900;
      letter-spacing: 8px;
      background: linear-gradient(90deg, var(--accent-1), #fff, var(--accent-4));
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      margin-bottom: 12px;
    }

    .invite-link-row {
      display: flex;
      gap: 8px;
      background: rgba(5, 6, 11, 0.88);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 8px 10px;
      align-items: center;
      margin-bottom: 14px;
    }

    .invite-link-row input {
      flex: 1;
      background: transparent;
      border: none;
      outline: none;
      color: #e5e7eb;
      font-size: 0.86rem;
    }

    .mini-btn {
      background: var(--surface-light);
      border: 1px solid var(--border);
      color: var(--text);
      padding: 8px 14px;
      border-radius: 9px;
      font-size: 0.83rem;
      font-weight: 700;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 6px;
      white-space: nowrap;
      transition: 0.2s;
    }

    .mini-btn:hover { border-color: var(--accent-1); color: var(--accent-1); }

    .stats-row {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 12px;
      margin-top: 16px;
    }

    .stat-box {
      background: rgba(5, 6, 11, 0.75);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 14px;
      text-align: center;
    }

    .stat-val { font-size: 1.4rem; font-weight: 800; color: var(--accent-1); }
    .stat-lbl { font-size: 0.78rem; color: var(--muted); margin-top: 3px; }

    /* Promo & PWA Perks */
    .perk-list {
      display: flex;
      flex-direction: column;
      gap: 10px;
      margin-top: 18px;
    }

    .perk-item {
      background: rgba(5, 6, 11, 0.78);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 12px 14px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      font-size: 0.88rem;
    }

    .perk-badge {
      font-size: 0.74rem;
      padding: 4px 9px;
      border-radius: 999px;
      background: rgba(16, 245, 160, 0.14);
      border: 1px solid rgba(16, 245, 160, 0.35);
      color: var(--success);
      font-weight: 700;
    }

    .pwa-box {
      background: rgba(5, 6, 11, 0.78);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 20px;
      margin-bottom: 0;
    }

    .pwa-box h4 {
      font-size: 1.05rem;
      margin-bottom: 8px;
      display: flex;
      align-items: center;
      gap: 8px;
      color: var(--accent-1);
    }

    .pwa-box p {
      font-size: 0.88rem;
      color: var(--muted);
      line-height: 1.55;
      margin-bottom: 16px;
    }

    .pwa-steps {
      font-size: 0.84rem;
      color: #cbd5e1;
      line-height: 1.75;
      padding-left: 18px;
      margin-top: 16px;
    }

    /* HOME PAGE */
    .hero {
      text-align: center;
      max-width: 820px;
      margin: 0 auto;
    }

    .hero-pill {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      padding: 7px 16px;
      border-radius: 999px;
      background: linear-gradient(135deg, rgba(0, 245, 235, 0.12), rgba(109, 106, 255, 0.14));
      border: 1px solid rgba(0, 245, 235, 0.32);
      color: #c7d2fe;
      font-size: 0.82rem;
      font-weight: 600;
      margin-bottom: 18px;
      box-shadow: 0 0 24px rgba(109, 106, 255, 0.2);
    }

    .hero h1 {
      font-size: clamp(2.15rem, 5vw, 3.5rem);
      font-weight: 800;
      line-height: 1.14;
      margin-bottom: 16px;
      text-shadow: 0 4px 30px rgba(0, 0, 0, 0.6);
    }

    .hero h1 .highlight {
      background: linear-gradient(90deg, var(--accent-1), #93c5fd, var(--accent-3));
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      filter: drop-shadow(0 0 22px rgba(0, 245, 235, 0.22));
    }

    .hero p {
      color: var(--muted);
      font-size: 1.05rem;
      margin-bottom: 22px;
      line-height: 1.65;
    }

    /* Platform Pills */
    .platform-pills {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 10px;
      margin-bottom: 24px;
    }

    .p-pill {
      display: inline-flex;
      align-items: center;
      gap: 7px;
      padding: 8px 16px;
      border-radius: 999px;
      background: var(--surface);
      backdrop-filter: blur(16px) saturate(160%);
      border: 1px solid var(--border);
      color: var(--muted);
      font-size: 0.86rem;
      font-weight: 600;
      cursor: pointer;
      transition: all 0.22s ease;
      box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.08);
    }

    .p-pill:hover {
      color: #fff;
      transform: translateY(-2px);
    }

    .p-pill.active[data-platform="tiktok"] {
      color: #25f4ee;
      border-color: #25f4ee;
      background: rgba(37, 244, 238, 0.14);
      box-shadow: 0 0 24px rgba(37, 244, 238, 0.3);
    }

    .p-pill.active[data-platform="facebook"] {
      color: #60a5fa;
      border-color: #1877f2;
      background: rgba(24, 119, 242, 0.18);
      box-shadow: 0 0 24px rgba(24, 119, 242, 0.34);
    }

    .p-pill.active[data-platform="instagram"] {
      color: #ff6ba1;
      border-color: #e1306c;
      background: rgba(225, 48, 108, 0.16);
      box-shadow: 0 0 24px rgba(225, 48, 108, 0.32);
    }

    .p-pill.active[data-platform="snapchat"] {
      color: #fffc00;
      border-color: #fffc00;
      background: rgba(255, 252, 0, 0.12);
      box-shadow: 0 0 24px rgba(255, 252, 0, 0.26);
    }

    .p-pill.active[data-platform="youtube"] {
      color: #ff574f;
      border-color: #ff0033;
      background: rgba(255, 0, 51, 0.16);
      box-shadow: 0 0 24px rgba(255, 0, 51, 0.3);
    }

    /* HDR Input Box + Suggestions Dropdown */
    .search-zone {
      position: relative;
      z-index: 20;
    }

    .input-card {
      background: var(--surface);
      backdrop-filter: blur(24px) saturate(190%);
      -webkit-backdrop-filter: blur(24px) saturate(190%);
      border: 1px solid var(--border);
      padding: 10px;
      border-radius: 18px;
      display: flex;
      gap: 10px;
      box-shadow: 0 24px 60px rgba(0, 0, 0, 0.6), inset 0 1px 0 var(--specular);
      transition: border-color 0.25s, box-shadow 0.25s;
    }

    .input-card:focus-within {
      border-color: var(--accent-1);
      box-shadow: 0 24px 60px rgba(0, 245, 235, 0.14), inset 0 1px 0 var(--specular);
    }

    .input-wrapper {
      flex: 1;
      display: flex;
      align-items: center;
      gap: 10px;
      background: rgba(5, 6, 11, 0.85);
      border-radius: 12px;
      padding: 0 12px 0 14px;
      border: 1px solid rgba(255, 255, 255, 0.05);
    }

    .input-link-icon {
      color: var(--accent-1);
      font-size: 0.98rem;
    }

    .input-wrapper input {
      width: 100%;
      background: transparent;
      border: none;
      outline: none;
      color: var(--text);
      font-size: 1rem;
      padding: 15px 2px;
    }

    .input-wrapper input::placeholder { color: #6b7280; }

    .clear-btn {
      display: none;
      background: transparent;
      border: none;
      color: var(--muted);
      cursor: pointer;
      font-size: 0.95rem;
      padding: 4px 6px;
      transition: color 0.15s;
    }

    .clear-btn:hover { color: #fff; }
    .clear-btn.visible { display: inline-flex; }

    .paste-btn {
      background: var(--surface-light);
      color: var(--text);
      border: 1px solid var(--border);
      padding: 8px 14px;
      border-radius: 8px;
      font-size: 0.85rem;
      font-weight: 600;
      cursor: pointer;
      transition: 0.2s;
      white-space: nowrap;
      display: inline-flex;
      align-items: center;
      gap: 6px;
    }

    .paste-btn:hover { background: #292e49; }

    .submit-btn {
      background: linear-gradient(135deg, var(--accent-2), var(--accent-3));
      color: #fff;
      border: none;
      padding: 0 28px;
      border-radius: 12px;
      font-size: 1rem;
      font-weight: 700;
      cursor: pointer;
      transition: transform 0.15s, box-shadow 0.2s;
      white-space: nowrap;
      box-shadow: 0 8px 28px rgba(255, 37, 110, 0.35), inset 0 1px 0 rgba(255, 255, 255, 0.3);
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
    }

    .submit-btn:hover {
      transform: translateY(-1px);
      box-shadow: 0 12px 34px rgba(255, 37, 110, 0.55);
    }

    .submit-btn:active { transform: scale(0.98); }

    /* Smart Suggestions Panel */
    .suggestions-box {
      display: none;
      margin-top: 10px;
      background: rgba(14, 16, 28, 0.96);
      backdrop-filter: blur(22px) saturate(180%);
      border: 1px solid rgba(0, 245, 235, 0.28);
      border-radius: 16px;
      padding: 12px;
      text-align: left;
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.65);
    }

    .suggestions-box.open {
      display: block;
      animation: fadeSlideUp 0.22s ease forwards;
    }

    .sug-header {
      font-size: 0.78rem;
      color: var(--accent-1);
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.5px;
      margin-bottom: 8px;
      display: flex;
      align-items: center;
      justify-content: space-between;
    }

    .sug-close {
      background: transparent;
      border: none;
      color: var(--muted);
      cursor: pointer;
      font-size: 0.85rem;
    }

    .sug-list {
      display: flex;
      flex-direction: column;
      gap: 6px;
    }

    .sug-item {
      width: 100%;
      background: rgba(255, 255, 255, 0.03);
      border: 1px solid rgba(255, 255, 255, 0.05);
      border-radius: 10px;
      padding: 9px 12px;
      color: var(--text);
      font-size: 0.86rem;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      transition: 0.15s;
      text-align: left;
    }

    .sug-item:hover {
      background: rgba(0, 245, 235, 0.1);
      border-color: rgba(0, 245, 235, 0.35);
    }

    .sug-left {
      display: flex;
      align-items: center;
      gap: 10px;
      min-width: 0;
    }

    .sug-left span {
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .sug-hint {
      font-size: 0.74rem;
      color: var(--muted);
      white-space: nowrap;
    }

    /* Quick Suggestion Bar */
    .quick-suggestions {
      margin-top: 14px;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: center;
      gap: 8px;
      font-size: 0.82rem;
      color: var(--muted);
    }

    .quick-sug-chip {
      background: rgba(255, 255, 255, 0.04);
      border: 1px solid var(--border);
      color: #cbd5e1;
      padding: 4px 11px;
      border-radius: 999px;
      font-size: 0.78rem;
      cursor: pointer;
      transition: 0.2s;
    }

    .quick-sug-chip:hover {
      border-color: var(--accent-1);
      color: var(--accent-1);
    }

    .error-msg {
      margin-top: 12px;
      color: #ff6b81;
      font-size: 0.92rem;
      min-height: 22px;
      font-weight: 500;
    }

    /* Features Grid */
    .features {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 18px;
      margin-top: 36px;
    }

    .feature-box {
      background: var(--surface);
      backdrop-filter: blur(20px) saturate(180%);
      border: 1px solid var(--border);
      border-radius: 18px;
      padding: 22px;
      text-align: left;
      transition: transform 0.22s, border-color 0.22s, box-shadow 0.22s;
      box-shadow: inset 0 1px 0 var(--specular);
    }

    .feature-box:hover {
      transform: translateY(-5px);
      border-color: rgba(0, 245, 235, 0.38);
      box-shadow: 0 16px 40px rgba(0, 245, 235, 0.08), inset 0 1px 0 var(--specular);
    }

    .feature-icon {
      width: 46px;
      height: 46px;
      border-radius: 13px;
      background: var(--surface-light);
      display: grid;
      place-items: center;
      font-size: 1.25rem;
      margin-bottom: 14px;
      color: var(--accent-1);
      box-shadow: 0 0 20px rgba(0, 245, 235, 0.18);
    }

    .feature-box:nth-child(2) .feature-icon {
      color: var(--accent-3);
      box-shadow: 0 0 20px rgba(255, 37, 110, 0.18);
    }

    .feature-box:nth-child(3) .feature-icon {
      color: var(--accent-4);
      box-shadow: 0 0 20px rgba(255, 184, 0, 0.18);
    }

    .feature-box h3 { font-size: 1.05rem; margin-bottom: 6px; }
    .feature-box p { font-size: 0.88rem; color: var(--muted); line-height: 1.5; }

    /* RECENT DOWNLOADS HISTORY (48H AUTO RESET) */
    .history-section {
      display: none;
      margin-top: 48px;
      background: var(--surface);
      backdrop-filter: blur(22px) saturate(180%);
      border: 1px solid var(--border);
      border-radius: 20px;
      padding: 24px;
      box-shadow: inset 0 1px 0 var(--specular);
    }

    .history-section.visible { display: block; }

    .history-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      margin-bottom: 18px;
      gap: 10px;
    }

    .history-title-wrap {
      display: flex;
      align-items: center;
      flex-wrap: wrap;
      gap: 10px;
    }

    .history-header h3 {
      display: flex;
      align-items: center;
      gap: 9px;
      font-size: 1.15rem;
    }

    .history-header h3 i { color: var(--accent-1); }

    .ttl-badge {
      font-size: 0.76rem;
      padding: 4px 10px;
      border-radius: 999px;
      background: rgba(255, 184, 0, 0.12);
      border: 1px solid rgba(255, 184, 0, 0.35);
      color: var(--accent-4);
      font-weight: 600;
      display: inline-flex;
      align-items: center;
      gap: 5px;
    }

    .clear-history-btn {
      background: rgba(255, 37, 110, 0.12);
      color: #ff6b81;
      border: 1px solid rgba(255, 37, 110, 0.28);
      padding: 7px 13px;
      border-radius: 8px;
      font-size: 0.82rem;
      font-weight: 600;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 6px;
      transition: 0.2s;
    }

    .clear-history-btn:hover { background: rgba(255, 37, 110, 0.25); }

    .history-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
      gap: 14px;
    }

    .history-item {
      background: rgba(5, 6, 11, 0.78);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 12px;
      display: flex;
      align-items: center;
      gap: 12px;
      cursor: pointer;
      transition: transform 0.15s, border-color 0.2s;
      text-align: left;
    }

    .history-item:hover {
      transform: translateY(-2px);
      border-color: var(--accent-1);
    }

    .history-thumb {
      width: 54px;
      height: 54px;
      border-radius: 10px;
      object-fit: cover;
      background: var(--surface-light);
      flex-shrink: 0;
      display: grid;
      place-items: center;
      color: var(--accent-1);
      font-size: 1.2rem;
      overflow: hidden;
    }

    .history-thumb img { width: 100%; height: 100%; object-fit: cover; }
    .history-meta { flex: 1; min-width: 0; }
    .history-plat { font-size: 0.74rem; color: var(--accent-1); font-weight: 700; text-transform: uppercase; margin-bottom: 3px; }
    .history-title { font-size: 0.86rem; font-weight: 600; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; color: #e5e7eb; }
    .history-author { font-size: 0.76rem; color: var(--muted); margin-top: 2px; }

    /* ABOUT, FAQ & COPYRIGHT SECTION (BOTTOM) */
    .about-section {
      margin-top: 56px;
      background: var(--surface);
      backdrop-filter: blur(22px) saturate(180%);
      border: 1px solid var(--border);
      border-radius: 22px;
      padding: 34px 30px;
      box-shadow: 0 24px 60px rgba(0, 0, 0, 0.45), inset 0 1px 0 var(--specular);
    }

    .about-header {
      display: flex;
      align-items: center;
      gap: 12px;
      margin-bottom: 16px;
    }

    .about-header-icon {
      width: 42px;
      height: 42px;
      border-radius: 12px;
      background: linear-gradient(135deg, var(--accent-1), var(--accent-2));
      color: #000;
      display: grid;
      place-items: center;
      font-size: 1.15rem;
    }

    .about-header h2 { font-size: 1.45rem; font-weight: 800; }
    .about-desc { color: #d1d5db; font-size: 0.96rem; line-height: 1.7; margin-bottom: 26px; }

    .about-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
      gap: 18px;
      margin-bottom: 28px;
    }

    .about-card {
      background: rgba(5, 6, 11, 0.72);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 18px;
    }

    .about-card h4 {
      display: flex;
      align-items: center;
      gap: 8px;
      font-size: 0.98rem;
      margin-bottom: 8px;
      color: var(--accent-1);
    }

    .about-card p { color: var(--muted); font-size: 0.86rem; line-height: 1.55; }

    /* FAQ Accordion */
    .faq-title {
      font-size: 1.15rem;
      font-weight: 700;
      margin-bottom: 14px;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .faq-title i { color: var(--accent-3); }

    .faq-list { display: flex; flex-direction: column; gap: 10px; margin-bottom: 24px; }

    .faq-item {
      background: rgba(5, 6, 11, 0.72);
      border: 1px solid var(--border);
      border-radius: 12px;
      overflow: hidden;
    }

    .faq-q {
      width: 100%;
      background: transparent;
      border: none;
      color: var(--text);
      padding: 14px 16px;
      font-size: 0.93rem;
      font-weight: 600;
      text-align: left;
      cursor: pointer;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
    }

    .faq-q i { color: var(--muted); transition: transform 0.25s; }
    .faq-item.open .faq-q i { transform: rotate(180deg); color: var(--accent-1); }

    .faq-a {
      max-height: 0;
      overflow: hidden;
      transition: max-height 0.28s ease;
      padding: 0 16px;
      color: var(--muted);
      font-size: 0.86rem;
      line-height: 1.6;
    }

    .faq-item.open .faq-a { max-height: 200px; padding-bottom: 14px; }

    /* Copyright & DMCA Box */
    .copyright-box {
      background: linear-gradient(135deg, rgba(109, 106, 255, 0.1), rgba(255, 37, 110, 0.08));
      border: 1px solid rgba(109, 106, 255, 0.28);
      border-radius: 14px;
      padding: 16px 18px;
      font-size: 0.86rem;
      color: #d1d5db;
      display: flex;
      align-items: flex-start;
      gap: 12px;
      line-height: 1.6;
    }

    .copyright-box i { color: var(--accent-4); font-size: 1.15rem; margin-top: 3px; }

    /* LOADING OVERLAY */
    #loading-screen {
      display: none;
      position: fixed;
      inset: 0;
      background: rgba(5, 6, 11, 0.92);
      backdrop-filter: blur(12px);
      z-index: 100;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 18px;
      text-align: center;
      padding: 20px;
    }

    #loading-screen.active { display: flex; }

    .spinner {
      width: 60px;
      height: 60px;
      border-radius: 50%;
      border: 4px solid var(--surface-light);
      border-top-color: var(--accent-1);
      border-right-color: var(--accent-3);
      animation: spin 0.75s linear infinite;
      box-shadow: 0 0 28px rgba(0, 245, 235, 0.25);
    }

    @keyframes spin { to { transform: rotate(360deg); } }

    .loading-text { font-size: 1.15rem; font-weight: 700; }
    .loading-sub { font-size: 0.88rem; color: var(--muted); }

    /* RESULT PAGE (NEXT PAGE) */
    .result-topbar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 12px;
      margin-bottom: 24px;
    }

    .back-btn {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      background: var(--surface);
      backdrop-filter: blur(16px);
      border: 1px solid var(--border);
      color: var(--text);
      padding: 10px 18px;
      border-radius: 10px;
      font-size: 0.92rem;
      font-weight: 600;
      cursor: pointer;
      transition: 0.2s;
    }

    .back-btn:hover { background: var(--surface-light); border-color: var(--accent-1); }

    .quick-tools { display: flex; gap: 10px; flex-wrap: wrap; }

    .tool-btn {
      display: inline-flex;
      align-items: center;
      gap: 7px;
      background: var(--surface);
      border: 1px solid var(--border);
      color: var(--text);
      padding: 9px 14px;
      border-radius: 10px;
      font-size: 0.85rem;
      font-weight: 600;
      cursor: pointer;
      transition: 0.2s;
    }

    .tool-btn:hover { background: var(--surface-light); border-color: var(--accent-2); }

    .result-grid {
      background: var(--surface);
      backdrop-filter: blur(22px) saturate(180%);
      border: 1px solid var(--border);
      border-radius: 22px;
      padding: 28px;
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 32px;
      align-items: center;
      box-shadow: 0 25px 60px rgba(0, 0, 0, 0.55), inset 0 1px 0 var(--specular);
    }

    .media-box {
      width: 100%;
      background: #000;
      border-radius: 16px;
      overflow: hidden;
      border: 1px solid var(--border);
      aspect-ratio: 16 / 9;
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 12px 35px rgba(0, 0, 0, 0.5);
    }

    .media-box.vertical {
      aspect-ratio: 9 / 16;
      max-height: 500px;
      max-width: 290px;
      margin: 0 auto;
    }

    .media-box video,
    .media-box img,
    .media-box iframe {
      width: 100%;
      height: 100%;
      border: none;
      object-fit: contain;
    }

    .media-box.vertical video { object-fit: cover; }
    .media-box img, .media-box iframe { display: none; }

    .video-info { display: flex; flex-direction: column; gap: 16px; }

    .meta-top {
      display: flex;
      align-items: center;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 10px;
    }

    .detected-platform {
      display: inline-flex;
      align-items: center;
      gap: 7px;
      padding: 6px 13px;
      border-radius: 999px;
      background: var(--surface-light);
      border: 1px solid var(--border);
      font-size: 0.82rem;
      font-weight: 700;
      color: var(--accent-1);
    }

    .duration-pill {
      display: none;
      align-items: center;
      gap: 6px;
      font-size: 0.82rem;
      padding: 6px 12px;
      border-radius: 999px;
      background: var(--surface-light);
      border: 1px solid var(--border);
      color: #cbd5e1;
      font-weight: 600;
    }

    .author-row { display: flex; align-items: center; gap: 12px; }

    .author-avatar {
      width: 44px;
      height: 44px;
      border-radius: 50%;
      object-fit: cover;
      border: 2px solid var(--accent-1);
      background: var(--surface-light);
      display: none;
    }

    .author-fallback-icon {
      width: 44px;
      height: 44px;
      border-radius: 50%;
      background: linear-gradient(135deg, var(--accent-2), var(--accent-3));
      display: grid;
      place-items: center;
      font-size: 1.05rem;
    }

    .author-name { font-weight: 700; font-size: 1.06rem; }
    .author-handle { color: var(--muted); font-size: 0.86rem; }

    .clean-tag {
      display: inline-flex;
      align-items: center;
      gap: 7px;
      font-size: 0.86rem;
      color: var(--success);
      font-weight: 600;
    }

    .video-title {
      font-size: 0.98rem;
      line-height: 1.55;
      color: #e5e7eb;
      background: rgba(5, 6, 11, 0.78);
      padding: 14px 16px;
      border-radius: 12px;
      border: 1px solid var(--border);
      max-height: 120px;
      overflow-y: auto;
    }

    .download-actions { display: flex; flex-direction: column; gap: 11px; }

    .dl-btn {
      position: relative;
      overflow: hidden;
      width: 100%;
      padding: 14px 20px;
      border-radius: 12px;
      border: none;
      font-size: 0.98rem;
      font-weight: 700;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 10px;
      transition: transform 0.15s, opacity 0.2s;
      text-decoration: none;
    }

    .dl-btn:hover:not(:disabled) { transform: translateY(-2px); }
    .dl-btn:disabled { cursor: wait; }

    .dl-progress-bar {
      position: absolute;
      left: 0;
      top: 0;
      bottom: 0;
      width: 0%;
      background: rgba(255, 255, 255, 0.24);
      transition: width 0.15s linear;
      pointer-events: none;
    }

    .dl-btn-content {
      position: relative;
      z-index: 2;
      display: flex;
      align-items: center;
      gap: 9px;
    }

    .dl-primary {
      background: linear-gradient(135deg, var(--accent-1), #00b4d8);
      color: #000;
      box-shadow: 0 8px 26px rgba(0, 245, 235, 0.28);
    }

    .dl-secondary {
      background: linear-gradient(135deg, var(--accent-2), var(--accent-3));
      color: #fff;
      box-shadow: 0 8px 26px rgba(255, 37, 110, 0.28);
    }

    .dl-audio {
      background: var(--surface-light);
      color: var(--text);
      border: 1px solid var(--border);
    }

    /* Toast Notification */
    .toast-container {
      position: fixed;
      bottom: 24px;
      right: 24px;
      z-index: 200;
      display: flex;
      flex-direction: column;
      gap: 10px;
    }

    .toast {
      background: var(--surface-solid);
      border: 1px solid var(--accent-1);
      color: #fff;
      padding: 12px 18px;
      border-radius: 12px;
      font-size: 0.9rem;
      font-weight: 600;
      display: flex;
      align-items: center;
      gap: 9px;
      box-shadow: 0 12px 30px rgba(0, 0, 0, 0.6);
      animation: toastIn 0.3s ease forwards;
    }

    .toast i { color: var(--accent-1); }

    @keyframes toastIn {
      from { opacity: 0; transform: translateY(14px); }
      to { opacity: 1; transform: translateY(0); }
    }

    /* Scroll to Top */
    .scroll-top-btn {
      position: fixed;
      bottom: 24px;
      left: 24px;
      width: 42px;
      height: 42px;
      border-radius: 50%;
      background: var(--surface-light);
      border: 1px solid var(--border);
      color: var(--text);
      display: none;
      place-items: center;
      cursor: pointer;
      z-index: 90;
      box-shadow: 0 8px 20px rgba(0, 0, 0, 0.45);
      transition: 0.2s;
    }

    .scroll-top-btn.visible { display: grid; }
    .scroll-top-btn:hover { border-color: var(--accent-1); color: var(--accent-1); }

    /* Footer with Copyright */
    footer {
      text-align: center;
      padding: 26px 20px;
      color: var(--muted);
      font-size: 0.86rem;
      border-top: 1px solid var(--border);
      background: rgba(5, 6, 11, 0.85);
      backdrop-filter: blur(14px);
      line-height: 1.75;
    }

    .footer-copy { color: #e5e7eb; font-weight: 600; }

    /* Responsive */
    @media (max-width: 768px) {
      .nav-link, .badge { display: none; }
      .input-card { flex-direction: column; }
      .submit-btn { padding: 15px; }
      .result-grid { grid-template-columns: 1fr; padding: 18px; }
      .about-section { padding: 24px 18px; }
      .subpage-card { padding: 24px 18px; }
      .toast-container { right: 14px; left: 14px; bottom: 14px; }
    }
  </style>
</head>
<body>

  <!-- HDR Ambient Layers -->
  <div class="hdr-backdrop">
    <div class="hdr-orb one"></div>
    <div class="hdr-orb two"></div>
  </div>
  <div class="hdr-grid"></div>

  <!-- Header -->
  <header>
    <div class="nav-container">
      <a href="#home" class="logo" id="logoBtn">
        <div class="logo-icon">
          <i class="fa-solid fa-cloud-arrow-down"></i>
        </div>
        <span>AllSnap</span>
        <span class="hdr-tag">HDR PRO</span>
      </a>
      <div class="nav-right">
        <a href="#about-website" class="nav-link" id="aboutNavLink">About Website</a>
        <div class="badge">
          <i class="fa-solid fa-shield-halved"></i> 5-in-1 • No Watermark
        </div>
        <!-- 3-Line Menu Button (Right Side) -->
        <button type="button" class="menu-toggle-btn" id="menuToggleBtn" aria-label="Open Menu" title="Menu">
          <span class="bar-line"></span>
          <span class="bar-line"></span>
          <span class="bar-line"></span>
        </button>
      </div>
    </div>
  </header>

  <!-- Right-Side Slide-Out Menu Drawer -->
  <div class="drawer-backdrop" id="drawerBackdrop"></div>
  <aside class="side-drawer" id="sideDrawer" aria-hidden="true">
    <div class="drawer-head">
      <div class="drawer-title">
        <i class="fa-solid fa-layer-group"></i> AllSnap Menu
      </div>
      <button type="button" class="drawer-close" id="drawerCloseBtn" aria-label="Close Menu">
        <i class="fa-solid fa-xmark"></i>
      </button>
    </div>

    <div class="drawer-user-card" id="drawerUserCard">
      <div class="drawer-avatar">
        <i class="fa-solid fa-user"></i>
      </div>
      <div class="drawer-user-info">
        <div class="drawer-user-name" id="drawerUserName">Guest User</div>
        <div class="drawer-user-sub" id="drawerUserSub">Register required to download</div>
      </div>
    </div>

    <div class="drawer-menu-list">
      <!-- Tool 1: Register / Login Account -->
      <button type="button" class="drawer-item" data-nav="auth">
        <div class="drawer-item-icon"><i class="fa-solid fa-user-plus"></i></div>
        <div class="drawer-item-text">
          <span class="drawer-item-title">Register / Login Account</span>
          <span class="drawer-item-desc">Create account with invite code or sign in</span>
        </div>
        <i class="fa-solid fa-chevron-right" style="color: var(--muted); font-size: 0.8rem;"></i>
      </button>

      <!-- Tool 2: Promo Code -->
      <button type="button" class="drawer-item" data-nav="promo">
        <div class="drawer-item-icon"><i class="fa-solid fa-ticket"></i></div>
        <div class="drawer-item-text">
          <span class="drawer-item-title">Promo Code</span>
          <span class="drawer-item-desc">Redeem promo codes & unlock VIP perks</span>
        </div>
        <i class="fa-solid fa-chevron-right" style="color: var(--muted); font-size: 0.8rem;"></i>
      </button>

      <!-- Tool 3: Invite Friend Link -->
      <button type="button" class="drawer-item" data-nav="invite">
        <div class="drawer-item-icon"><i class="fa-solid fa-user-group"></i></div>
        <div class="drawer-item-text">
          <span class="drawer-item-title">Invite Friend Link</span>
          <span class="drawer-item-desc">Share invite link & 6-digit invite code</span>
        </div>
        <i class="fa-solid fa-chevron-right" style="color: var(--muted); font-size: 0.8rem;"></i>
      </button>

      <!-- Tool 4: Direct Download (Install PWA App Now) -->
      <button type="button" class="drawer-item" data-nav="pwa">
        <div class="drawer-item-icon"><i class="fa-solid fa-mobile-screen-button"></i></div>
        <div class="drawer-item-text">
          <span class="drawer-item-title">Direct Download (PWA)</span>
          <span class="drawer-item-desc">Install PWA App Now on your device</span>
        </div>
        <i class="fa-solid fa-chevron-right" style="color: var(--muted); font-size: 0.8rem;"></i>
      </button>
    </div>

    <div class="drawer-footer">
      <button type="button" class="mini-btn" id="drawerHomeBtn" style="width: 100%; justify-content: center; padding: 11px;">
        <i class="fa-solid fa-house"></i> Back to Video Downloader
      </button>
      <button type="button" class="mini-btn" id="drawerLogoutBtn" style="display: none; width: 100%; justify-content: center; padding: 11px; color: #ff6b81; border-color: rgba(255, 37, 110, 0.35);">
        <i class="fa-solid fa-right-from-bracket"></i> Logout Account
      </button>
    </div>
  </aside>

  <!-- Main Content -->
  <main>
    <!-- PAGE 1: HOME PAGE -->
    <section id="home-page" class="page active">
      <div class="hero">
        <div class="hero-pill">
          <i class="fa-solid fa-wand-magic-sparkles"></i>
          <span>HDR Visuals • Full Original Audio • Zero Watermark</span>
        </div>
        <h1>
          All-in-One HD Video Downloader <br />
          <span class="highlight">Without Watermark</span>
        </h1>
        <p>
          Paste any public link from TikTok, Facebook, Instagram, Snapchat, or YouTube to watch and download in HD quality with original audio in just a second.
        </p>

        <!-- Account Required Notice Banner (Shown when not logged in) -->
        <div class="lock-notice-bar" id="homeLockNotice">
          <i class="fa-solid fa-lock"></i>
          <span>Register an account first to unlock downloads on AllSnap Pro.</span>
          <button type="button" class="lock-notice-btn" id="homeRegisterNowBtn">Register Now</button>
        </div>

        <!-- Platform Pills -->
        <div class="platform-pills" id="platformPills">
          <button type="button" class="p-pill" data-platform="tiktok">
            <i class="fa-brands fa-tiktok"></i> TikTok
          </button>
          <button type="button" class="p-pill" data-platform="facebook">
            <i class="fa-brands fa-facebook-f"></i> Facebook
          </button>
          <button type="button" class="p-pill" data-platform="instagram">
            <i class="fa-brands fa-instagram"></i> Instagram
          </button>
          <button type="button" class="p-pill" data-platform="snapchat">
            <i class="fa-brands fa-snapchat"></i> Snapchat
          </button>
          <button type="button" class="p-pill" data-platform="youtube">
            <i class="fa-brands fa-youtube"></i> YouTube
          </button>
        </div>

        <!-- Search & Smart Suggestions Zone -->
        <div class="search-zone">
          <form id="downloadForm" class="input-card">
            <div class="input-wrapper">
              <i class="fa-solid fa-link input-link-icon"></i>
              <input
                type="text"
                id="videoUrl"
                placeholder="Paste TikTok, Facebook, Instagram, Snapchat or YouTube link..."
                required
                autocomplete="off"
              />
              <button type="button" class="clear-btn" id="clearInputBtn" title="Clear link">
                <i class="fa-solid fa-xmark"></i>
              </button>
              <button type="button" class="paste-btn" id="pasteBtn">
                <i class="fa-solid fa-paste"></i> Paste
              </button>
            </div>
            <button type="submit" class="submit-btn">
              <i class="fa-solid fa-download"></i> Download
            </button>
          </form>

          <!-- Live Smart Suggestions Dropdown -->
          <div class="suggestions-box" id="suggestionsBox">
            <div class="sug-header">
              <span><i class="fa-solid fa-lightbulb"></i> Smart Link Suggestions</span>
              <button type="button" class="sug-close" id="closeSugBtn"><i class="fa-solid fa-xmark"></i></button>
            </div>
            <div class="sug-list" id="sugList"></div>
          </div>

          <!-- Quick Format Suggestion Chips -->
          <div class="quick-suggestions">
            <span><i class="fa-solid fa-lightbulb" style="color: var(--accent-4);"></i> Suggestions:</span>
            <button type="button" class="quick-sug-chip" data-example="https://www.tiktok.com/@tiktok/video/">TikTok HD</button>
            <button type="button" class="quick-sug-chip" data-example="https://www.facebook.com/reel/">FB Reels</button>
            <button type="button" class="quick-sug-chip" data-example="https://www.instagram.com/reel/">IG Reels</button>
            <button type="button" class="quick-sug-chip" data-example="https://www.snapchat.com/spotlight/">Snap Spotlight</button>
            <button type="button" class="quick-sug-chip" data-example="https://youtube.com/shorts/">YT Shorts</button>
          </div>
        </div>

        <div id="errorMsg" class="error-msg"></div>

        <div class="features">
          <div class="feature-box">
            <div class="feature-icon">
              <i class="fa-solid fa-wand-magic-sparkles"></i>
            </div>
            <h3>No Watermark HD</h3>
            <p>Save clean HD MP4 videos without any TikTok, Reels, or Spotlight logos or watermarks.</p>
          </div>
          <div class="feature-box">
            <div class="feature-icon">
              <i class="fa-solid fa-volume-high"></i>
            </div>
            <h3>Original Audio + MP3</h3>
            <p>Every video downloads with full original sound, plus separate MP3/M4A audio extraction.</p>
          </div>
          <div class="feature-box">
            <div class="feature-icon">
              <i class="fa-solid fa-bolt"></i>
            </div>
            <h3>HDR UI &amp; Live Progress</h3>
            <p>Auto-detects your link, opens the preview page in 1 second, and tracks live download progress.</p>
          </div>
        </div>
      </div>

      <!-- RECENT DOWNLOADS HISTORY (48 HOURS AUTO-RESET) -->
      <section id="historySection" class="history-section">
        <div class="history-header">
          <div class="history-title-wrap">
            <h3><i class="fa-solid fa-clock-rotate-left"></i> Recent Downloads</h3>
            <span class="ttl-badge" id="ttlBadge">
              <i class="fa-solid fa-hourglass-half"></i> <span id="ttlText">Resets in 48h</span>
            </span>
          </div>
          <button type="button" class="clear-history-btn" id="clearHistoryBtn">
            <i class="fa-solid fa-trash-can"></i> Clear
          </button>
        </div>
        <div id="historyGrid" class="history-grid"></div>
      </section>

      <!-- ABOUT WEBSITE, FAQ & COPYRIGHT SECTION (BOTTOM) -->
      <section id="about-website" class="about-section">
        <div class="about-header">
          <div class="about-header-icon">
            <i class="fa-solid fa-circle-info"></i>
          </div>
          <h2>About AllSnap Pro — All-in-One Downloader</h2>
        </div>

        <p class="about-desc">
          <strong>AllSnap Pro</strong> is a free, ultra-fast <strong>5-in-1 Social Media Video Downloader</strong> that lets you preview and save public videos, Reels, Stories, and Shorts from <strong>TikTok, Facebook, Instagram, Snapchat, and YouTube</strong> in HD quality without watermarks and with full original audio.
        </p>

        <div class="about-grid">
          <div class="about-card">
            <h4><i class="fa-solid fa-list-check"></i> How to Use?</h4>
            <p>1. Register or login to your AllSnap Pro account. 2. Copy and paste any public video link above and click Download. 3. Preview and save HD MP4, Cover JPG, or MP3.</p>
          </div>
          <div class="about-card">
            <h4><i class="fa-solid fa-user-shield"></i> Member Access &amp; Privacy</h4>
            <p>Registration with an invite code keeps downloads protected. Your Recent Downloads list automatically resets after 48 hours for complete privacy.</p>
          </div>
          <div class="about-card">
            <h4><i class="fa-solid fa-mobile-screen"></i> Supported Formats</h4>
            <p>TikTok HD MP4, Facebook Watch &amp; Reels (With Audio), Instagram Reels &amp; Carousels, Snapchat Spotlight &amp; Stories, and YouTube Videos/Shorts + MP3.</p>
          </div>
        </div>

        <!-- FAQ Accordion -->
        <div class="faq-title">
          <i class="fa-solid fa-circle-question"></i> Frequently Asked Questions
        </div>
        <div class="faq-list">
          <div class="faq-item">
            <button type="button" class="faq-q">
              <span>Are videos downloaded in HD without watermarks?</span>
              <i class="fa-solid fa-chevron-down"></i>
            </button>
            <div class="faq-a">
              Yes! AllSnap Pro prioritizes clean HD No-Watermark MP4 streams whenever available from the source platform.
            </div>
          </div>
          <div class="faq-item">
            <button type="button" class="faq-q">
              <span>When do Recent Downloads reset automatically?</span>
              <i class="fa-solid fa-chevron-down"></i>
            </button>
            <div class="faq-a">
              Your Recent Downloads list automatically resets and clears after 48 hours (2 days) to keep your browser clean and private.
            </div>
          </div>
          <div class="faq-item">
            <button type="button" class="faq-q">
              <span>Why cannot private videos be downloaded?</span>
              <i class="fa-solid fa-chevron-down"></i>
            </button>
            <div class="faq-a">
              Only publicly accessible videos, Reels, and Spotlight links can be fetched due to platform privacy protections. Private or friends-only posts cannot be accessed.
            </div>
          </div>
        </div>

        <!-- Copyright & DMCA Notice -->
        <div class="copyright-box">
          <i class="fa-solid fa-scale-balanced"></i>
          <div>
            <strong>Copyright &amp; DMCA Notice:</strong> AllSnap Pro is strictly a technical utility that fetches publicly accessible media links and does not host or store any files on any server. All copyrights belong exclusively to their respective creators and platforms (TikTok, Meta/Facebook/Instagram, Snap Inc., YouTube). Please download responsibly for personal and fair-use purposes only.
          </div>
        </div>
      </section>
    </section>

    <!-- PAGE 2: NEXT PAGE (VIDEO & DOWNLOAD) -->
    <section id="result-page" class="page">
      <div class="result-topbar">
        <button class="back-btn" id="backBtn">
          <i class="fa-solid fa-arrow-left"></i> Download Another Video
        </button>
        <div class="quick-tools">
          <button type="button" class="tool-btn" id="copyDirectBtn">
            <i class="fa-solid fa-copy"></i> Copy Video Link
          </button>
          <button type="button" class="tool-btn" id="shareBtn">
            <i class="fa-solid fa-share-nodes"></i> Share
          </button>
        </div>
      </div>

      <div class="result-grid">
        <div class="media-box" id="mediaBox">
          <video id="videoPreview" controls playsinline preload="metadata"></video>
          <img id="imagePreview" src="" alt="Media Preview" />
          <iframe id="ytIframeFallback" allow="autoplay; encrypted-media" allowfullscreen></iframe>
          <audio id="audioSync" preload="metadata"></audio>
        </div>

        <div class="video-info">
          <div class="meta-top">
            <div class="detected-platform" id="detectedPlatformBadge">
              <i class="fa-solid fa-video"></i> <span>Platform</span>
            </div>
            <div class="duration-pill" id="durationBadge">
              <i class="fa-solid fa-clock"></i> <span id="videoDuration">0:00</span>
            </div>
          </div>

          <div class="author-row">
            <img id="authorAvatar" class="author-avatar" src="" alt="Creator" />
            <div id="authorFallbackIcon" class="author-fallback-icon">
              <i class="fa-solid fa-user"></i>
            </div>
            <div>
              <div id="authorName" class="author-name">Creator</div>
              <div id="authorHandle" class="author-handle">@creator</div>
            </div>
          </div>

          <div class="clean-tag">
            <i class="fa-solid fa-circle-check"></i> HD Quality • No Watermark • With Original Audio
          </div>

          <div id="videoTitle" class="video-title">Video title...</div>

          <div class="download-actions" id="downloadActions"></div>
        </div>
      </div>
    </section>

    <!-- PAGE 3: TOOL 1 — REGISTER & LOGIN ACCOUNT -->
    <section id="auth-page" class="page">
      <div class="result-topbar">
        <button type="button" class="back-btn" data-back-home>
          <i class="fa-solid fa-arrow-left"></i> Back to Home
        </button>
      </div>

      <div class="subpage-wrap">
        <div class="subpage-card">
          <div class="subpage-header">
            <div class="subpage-badge-icon"><i class="fa-solid fa-user-shield"></i></div>
            <h2 id="authPageHeading">Account Access</h2>
            <p id="authPageSub">Register with a 6-digit invite code or login with your email &amp; password to unlock downloads.</p>
          </div>

          <!-- Logged-In Dashboard View -->
          <div id="authProfileView" style="display: none;">
            <div class="invite-code-box">
              <div class="invite-code-label">Logged In Account</div>
              <h3 id="profileNameDisplay" style="font-size: 1.35rem; margin-bottom: 4px;">User</h3>
              <p id="profileEmailDisplay" style="color: var(--muted); font-size: 0.9rem; margin-bottom: 12px;">user@example.com</p>
              <div class="perk-badge" style="display: inline-block;">
                <i class="fa-solid fa-circle-check"></i> Verified Member • Invite Code: <span id="profileMyCode">000000</span>
              </div>
            </div>

            <div class="form-stack">
              <button type="button" class="primary-action-btn" data-back-home>
                <i class="fa-solid fa-download"></i> Go to Video Downloader
              </button>
              <button type="button" class="secondary-action-btn" data-nav="invite">
                <i class="fa-solid fa-user-group"></i> View My Invite Friend Link
              </button>
              <button type="button" class="mini-btn" id="profileLogoutBtn" style="width: 100%; justify-content: center; padding: 12px; color: #ff6b81; border-color: rgba(255, 37, 110, 0.35);">
                <i class="fa-solid fa-right-from-bracket"></i> Logout Account
              </button>
            </div>
          </div>

          <!-- Register / Login Forms View -->
          <div id="authFormsView">
            <div class="auth-tabs">
              <button type="button" class="auth-tab-btn active" id="tabRegisterBtn">
                <i class="fa-solid fa-user-plus"></i> Register
              </button>
              <button type="button" class="auth-tab-btn" id="tabLoginBtn">
                <i class="fa-solid fa-right-to-bracket"></i> Login
              </button>
            </div>

            <!-- REGISTER FORM (1. Name, 2. Email, 3. Password, 4. Confirm Password, 5. Invite Code) -->
            <form id="registerForm" class="form-stack" novalidate>
              <div class="field-group">
                <label for="regName">1. Full Name <span class="req-tag">*Required</span></label>
                <div class="field-input-box">
                  <i class="fa-solid fa-user"></i>
                  <input type="text" id="regName" placeholder="Enter your full name" required />
                </div>
              </div>

              <div class="field-group">
                <label for="regEmail">2. Email Address <span class="req-tag">*Required</span></label>
                <div class="field-input-box">
                  <i class="fa-solid fa-envelope"></i>
                  <input type="email" id="regEmail" placeholder="Enter your email address" required />
                </div>
              </div>

              <div class="field-group">
                <label for="regPassword">3. Password <span class="req-tag">*Min 6 chars</span></label>
                <div class="field-input-box">
                  <i class="fa-solid fa-lock"></i>
                  <input type="password" id="regPassword" placeholder="Create password" required />
                  <button type="button" class="eye-toggle" data-toggle-pass="regPassword"><i class="fa-solid fa-eye"></i></button>
                </div>
              </div>

              <div class="field-group">
                <label for="regConfirmPassword">4. Confirm Password <span class="req-tag">*Required</span></label>
                <div class="field-input-box">
                  <i class="fa-solid fa-shield-halved"></i>
                  <input type="password" id="regConfirmPassword" placeholder="Re-enter password" required />
                  <button type="button" class="eye-toggle" data-toggle-pass="regConfirmPassword"><i class="fa-solid fa-eye"></i></button>
                </div>
              </div>

              <div class="field-group">
                <label for="regInviteCode">5. Invite Code (6 Digits) <span class="req-tag">*Mandatory</span></label>
                <div class="field-input-box">
                  <i class="fa-solid fa-key"></i>
                  <input type="text" id="regInviteCode" maxlength="6" inputmode="numeric" placeholder="Enter 6-digit invite code (e.g. 123456)" required />
                </div>
              </div>

              <div class="form-feedback" id="regFeedback"></div>

              <button type="submit" class="primary-action-btn">
                <i class="fa-solid fa-user-check"></i> Register Account
              </button>
            </form>

            <!-- LOGIN FORM (Email & Password) -->
            <form id="loginForm" class="form-stack" style="display: none;" novalidate>
              <div class="field-group">
                <label for="loginEmail">Email Address</label>
                <div class="field-input-box">
                  <i class="fa-solid fa-envelope"></i>
                  <input type="email" id="loginEmail" placeholder="Enter your registered email" required />
                </div>
              </div>

              <div class="field-group">
                <label for="loginPassword">Password</label>
                <div class="field-input-box">
                  <i class="fa-solid fa-lock"></i>
                  <input type="password" id="loginPassword" placeholder="Enter your password" required />
                  <button type="button" class="eye-toggle" data-toggle-pass="loginPassword"><i class="fa-solid fa-eye"></i></button>
                </div>
              </div>

              <div class="form-feedback" id="loginFeedback"></div>

              <button type="submit" class="secondary-action-btn">
                <i class="fa-solid fa-right-to-bracket"></i> Login Account
              </button>
            </form>
          </div>
        </div>
      </div>
    </section>

    <!-- PAGE 4: TOOL 2 — PROMO CODE PAGE -->
    <section id="promo-page" class="page">
      <div class="result-topbar">
        <button type="button" class="back-btn" data-back-home>
          <i class="fa-solid fa-arrow-left"></i> Back to Home
        </button>
      </div>

      <div class="subpage-wrap">
        <div class="subpage-card">
          <div class="subpage-header">
            <div class="subpage-badge-icon" style="background: linear-gradient(135deg, var(--accent-4), var(--accent-3));">
              <i class="fa-solid fa-ticket"></i>
            </div>
            <h2>Promo Code Center</h2>
            <p>Enter a valid promo code below to unlock bonus HDR &amp; VIP downloader perks.</p>
          </div>

          <form id="promoForm" class="form-stack">
            <div class="field-group">
              <label for="promoCodeInput">Enter Promo Code</label>
              <div class="field-input-box">
                <i class="fa-solid fa-tag"></i>
                <input type="text" id="promoCodeInput" placeholder="e.g. ALLSNAP2026 or HDRPRO" autocomplete="off" style="text-transform: uppercase;" />
              </div>
            </div>

            <div class="form-feedback" id="promoFeedback"></div>

            <button type="submit" class="primary-action-btn">
              <i class="fa-solid fa-gift"></i> Apply Promo Code
            </button>
          </form>

          <div class="quick-suggestions" style="margin-top: 18px;">
            <span>Try Codes:</span>
            <button type="button" class="quick-sug-chip promo-chip" data-code="ALLSNAP2026">ALLSNAP2026</button>
            <button type="button" class="quick-sug-chip promo-chip" data-code="HDRPRO">HDRPRO</button>
            <button type="button" class="quick-sug-chip promo-chip" data-code="VIPFREE">VIPFREE</button>
          </div>

          <div style="margin-top: 24px;">
            <h4 style="font-size: 0.96rem; margin-bottom: 10px; color: var(--accent-1);">
              <i class="fa-solid fa-sparkles"></i> Unlocked Promo Perks
            </h4>
            <div class="perk-list" id="promoPerksList"></div>
          </div>
        </div>
      </div>
    </section>

    <!-- PAGE 5: TOOL 3 — INVITE FRIEND LINK PAGE (6-DIGIT CODE) -->
    <section id="invite-page" class="page">
      <div class="result-topbar">
        <button type="button" class="back-btn" data-back-home>
          <i class="fa-solid fa-arrow-left"></i> Back to Home
        </button>
      </div>

      <div class="subpage-wrap">
        <div class="subpage-card">
          <div class="subpage-header">
            <div class="subpage-badge-icon" style="background: linear-gradient(135deg, var(--accent-3), var(--accent-2));">
              <i class="fa-solid fa-user-group"></i>
            </div>
            <h2>Invite Friends</h2>
            <p>Share your 6-digit invite code or personal invite link. New users must enter a 6-digit invite code to register.</p>
          </div>

          <div class="invite-code-box">
            <div class="invite-code-label">Your 6-Digit Invite Code</div>
            <div class="invite-code-digits" id="myInviteCodeDisplay">482910</div>
            <button type="button" class="mini-btn" id="copyInviteCodeBtn">
              <i class="fa-solid fa-copy"></i> Copy 6-Digit Code
            </button>
          </div>

          <div class="field-group" style="margin-bottom: 8px;">
            <label>Your Invite Friend Link</label>
          </div>
          <div class="invite-link-row">
            <input type="text" id="myInviteLinkInput" readonly />
            <button type="button" class="mini-btn" id="copyInviteLinkBtn">
              <i class="fa-solid fa-link"></i> Copy Link
            </button>
          </div>

          <button type="button" class="secondary-action-btn" id="shareInviteBtn">
            <i class="fa-solid fa-share-nodes"></i> Share Invite Link With Friends
          </button>

          <div class="stats-row">
            <div class="stat-box">
              <div class="stat-val" id="inviteJoinedCount">0</div>
              <div class="stat-lbl">Friends Joined</div>
            </div>
            <div class="stat-box">
              <div class="stat-val" style="color: var(--success);">6 Digits</div>
              <div class="stat-lbl">Verified Code Format</div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- PAGE 6: TOOL 4 — DIRECT DOWNLOAD (ONLY INSTALL PWA APP NOW) -->
    <section id="pwa-page" class="page">
      <div class="result-topbar">
        <button type="button" class="back-btn" data-back-home>
          <i class="fa-solid fa-arrow-left"></i> Back to Home
        </button>
      </div>

      <div class="subpage-wrap">
        <div class="subpage-card">
          <div class="subpage-header">
            <div class="subpage-badge-icon" style="background: linear-gradient(135deg, var(--success), var(--accent-1)); color: #000;">
              <i class="fa-solid fa-mobile-screen-button"></i>
            </div>
            <h2>Direct Download (PWA)</h2>
            <p>Install AllSnap Pro directly on your phone or PC as a fast Progressive Web App (PWA).</p>
          </div>

          <!-- ONLY Install PWA App Now Section -->
          <div class="pwa-box">
            <h4><i class="fa-solid fa-rocket"></i> Install AllSnap Pro (PWA App)</h4>
            <p id="pwaStatusText">Checking PWA install readiness...</p>
            <button type="button" class="primary-action-btn" id="installPwaBtn">
              <i class="fa-solid fa-download"></i> Install PWA App Now
            </button>
            <ol class="pwa-steps" id="pwaGuideSteps">
              <li><strong>Android / Chrome:</strong> Tap browser menu (⋮) &rarr; <em>Install App</em> or <em>Add to Home screen</em>.</li>
              <li><strong>iPhone / Safari:</strong> Tap Share (<i class="fa-solid fa-arrow-up-from-bracket"></i>) &rarr; <em>Add to Home Screen</em>.</li>
              <li><strong>PC / Chrome / Edge:</strong> Click the Install icon in the address bar.</li>
            </ol>
          </div>
        </div>
      </div>
    </section>
  </main>

  <!-- Toast Container -->
  <div class="toast-container" id="toastContainer"></div>

  <!-- Scroll to Top Button -->
  <button class="scroll-top-btn" id="scrollTopBtn" title="Back to Top">
    <i class="fa-solid fa-arrow-up"></i>
  </button>

  <!-- Footer with Copyright -->
  <footer>
    <div class="footer-copy">
      <i class="fa-solid fa-copyright"></i> 2026 AllSnap Pro. All Rights Reserved.
    </div>
    <div>
      5-in-1 HDR Video Downloader (TikTok • Facebook • Instagram • Snapchat • YouTube) — Free, Fast &amp; No Watermark.
    </div>
  </footer>

  <!-- Loading Overlay -->
  <div id="loading-screen">
    <div class="spinner"></div>
    <div class="loading-text" id="loadingText">Fetching video...</div>
    <div class="loading-sub" id="loadingSub">Preparing HD No-Watermark stream...</div>
  </div>

  <script>
    // ==========================================
    // PWA DYNAMIC MANIFEST, ICON & INSTALL SETUP
    // ==========================================
    let deferredPwaPrompt = null;

    (function initPWA() {
      const svgIcon = `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 512 512"><defs><linearGradient id="g" x1="0" y1="0" x2="1" y2="1"><stop offset="0%" stop-color="#00f5eb"/><stop offset="50%" stop-color="#6d6aff"/><stop offset="100%" stop-color="#ff256e"/></linearGradient></defs><rect width="512" height="512" rx="120" fill="#05060b"/><rect x="24" y="24" width="464" height="464" rx="104" fill="url(#g)" opacity="0.22"/><path d="M256 112v188m0 0l-74-74m74 74l74-74M136 364h240" stroke="url(#g)" stroke-width="38" stroke-linecap="round" stroke-linejoin="round" fill="none"/></svg>`;
      const iconDataUrl = 'data:image/svg+xml;charset=utf-8,' + encodeURIComponent(svgIcon);

      const pwaIconLink = document.getElementById('pwaIconLink');
      const appleIconLink = document.getElementById('appleIconLink');
      const manifestLink = document.getElementById('pwaManifestLink');

      if (pwaIconLink) pwaIconLink.href = iconDataUrl;
      if (appleIconLink) appleIconLink.href = iconDataUrl;

      const manifestObj = {
        name: 'AllSnap Pro — 5-in-1 HDR Downloader',
        short_name: 'AllSnap Pro',
        description: 'Free 5-in-1 HD Video Downloader for TikTok, Facebook, Instagram, Snapchat & YouTube without watermark.',
        start_url: location.href.split('#')[0],
        display: 'standalone',
        background_color: '#05060b',
        theme_color: '#05060b',
        icons: [
          { src: iconDataUrl, sizes: '192x192', type: 'image/svg+xml', purpose: 'any maskable' },
          { src: iconDataUrl, sizes: '512x512', type: 'image/svg+xml', purpose: 'any maskable' }
        ]
      };

      if (manifestLink) {
        manifestLink.href = 'data:application/manifest+json;charset=utf-8,' + encodeURIComponent(JSON.stringify(manifestObj));
      }

      if ('serviceWorker' in navigator && (location.protocol === 'https:' || location.hostname === 'localhost' || location.hostname === '127.0.0.1')) {
        navigator.serviceWorker.register('./sw.js').catch(() => {});
      }
    })();

    // ==========================================
    // DOM REFERENCES
    // ==========================================
    const homePage = document.getElementById('home-page');
    const resultPage = document.getElementById('result-page');
    const authPage = document.getElementById('auth-page');
    const promoPage = document.getElementById('promo-page');
    const invitePage = document.getElementById('invite-page');
    const pwaPage = document.getElementById('pwa-page');

    const loadingScreen = document.getElementById('loading-screen');
    const loadingText = document.getElementById('loadingText');
    const loadingSub = document.getElementById('loadingSub');
    const downloadForm = document.getElementById('downloadForm');
    const videoUrlInput = document.getElementById('videoUrl');
    const clearInputBtn = document.getElementById('clearInputBtn');
    const pasteBtn = document.getElementById('pasteBtn');
    const errorMsg = document.getElementById('errorMsg');
    const backBtn = document.getElementById('backBtn');
    const logoBtn = document.getElementById('logoBtn');
    const aboutNavLink = document.getElementById('aboutNavLink');
    const platformPills = document.querySelectorAll('.p-pill');
    const historySection = document.getElementById('historySection');
    const historyGrid = document.getElementById('historyGrid');
    const clearHistoryBtn = document.getElementById('clearHistoryBtn');
    const ttlText = document.getElementById('ttlText');
    const scrollTopBtn = document.getElementById('scrollTopBtn');
    const toastContainer = document.getElementById('toastContainer');
    const suggestionsBox = document.getElementById('suggestionsBox');
    const sugList = document.getElementById('sugList');
    const closeSugBtn = document.getElementById('closeSugBtn');
    const quickSugChips = document.querySelectorAll('.quick-sug-chip:not(.promo-chip)');

    const homeLockNotice = document.getElementById('homeLockNotice');
    const homeRegisterNowBtn = document.getElementById('homeRegisterNowBtn');

    // Menu Drawer Elements
    const menuToggleBtn = document.getElementById('menuToggleBtn');
    const sideDrawer = document.getElementById('sideDrawer');
    const drawerBackdrop = document.getElementById('drawerBackdrop');
    const drawerCloseBtn = document.getElementById('drawerCloseBtn');
    const drawerHomeBtn = document.getElementById('drawerHomeBtn');
    const drawerLogoutBtn = document.getElementById('drawerLogoutBtn');
    const drawerUserName = document.getElementById('drawerUserName');
    const drawerUserSub = document.getElementById('drawerUserSub');

    // Result Elements
    const mediaBox = document.getElementById('mediaBox');
    const videoPreview = document.getElementById('videoPreview');
    const imagePreview = document.getElementById('imagePreview');
    const ytIframeFallback = document.getElementById('ytIframeFallback');
    const audioSync = document.getElementById('audioSync');
    const detectedPlatformBadge = document.getElementById('detectedPlatformBadge');
    const durationBadge = document.getElementById('durationBadge');
    const videoDuration = document.getElementById('videoDuration');
    const authorAvatar = document.getElementById('authorAvatar');
    const authorFallbackIcon = document.getElementById('authorFallbackIcon');
    const authorName = document.getElementById('authorName');
    const authorHandle = document.getElementById('authorHandle');
    const videoTitle = document.getElementById('videoTitle');
    const downloadActions = document.getElementById('downloadActions');
    const copyDirectBtn = document.getElementById('copyDirectBtn');
    const shareBtn = document.getElementById('shareBtn');

    let hasLoadedMedia = false;
    let needsAudioSync = false;
    let activeYouTubeId = '';
    let activeShareData = { title: 'AllSnap Video', url: '', directUrl: '' };

    // ==========================================
    // TOASTS, FAQ & SCROLL TO TOP
    // ==========================================
    function showToast(msg, icon = 'fa-solid fa-check') {
      const toast = document.createElement('div');
      toast.className = 'toast';
      toast.innerHTML = `<i class="${icon}"></i> <span>${msg}</span>`;
      toastContainer.appendChild(toast);
      setTimeout(() => {
        toast.style.opacity = '0';
        toast.style.transform = 'translateY(10px)';
        toast.style.transition = '0.25s';
        setTimeout(() => toast.remove(), 260);
      }, 2800);
    }

    document.querySelectorAll('.faq-q').forEach((btn) => {
      btn.addEventListener('click', () => {
        btn.parentElement.classList.toggle('open');
      });
    });

    window.addEventListener('scroll', () => {
      scrollTopBtn.classList.toggle('visible', window.scrollY > 360);
    });
    scrollTopBtn.addEventListener('click', () => window.scrollTo({ top: 0, behavior: 'smooth' }));

    // ==========================================
    // DRAWER MENU & MULTI-PAGE NAVIGATION
    // ==========================================
    function openDrawer() {
      sideDrawer.classList.add('open');
      drawerBackdrop.classList.add('open');
      sideDrawer.setAttribute('aria-hidden', 'false');
    }

    function closeDrawer() {
      sideDrawer.classList.remove('open');
      drawerBackdrop.classList.remove('open');
      sideDrawer.setAttribute('aria-hidden', 'true');
    }

    menuToggleBtn.addEventListener('click', openDrawer);
    drawerCloseBtn.addEventListener('click', closeDrawer);
    drawerBackdrop.addEventListener('click', closeDrawer);

    const pageMap = {
      home: homePage,
      result: resultPage,
      auth: authPage,
      promo: promoPage,
      invite: invitePage,
      pwa: pwaPage
    };

    const hashMap = {
      home: '#home',
      result: '#video',
      auth: '#account',
      promo: '#promo',
      invite: '#invite',
      pwa: '#download-app'
    };

    function openPage(pageName) {
      closeDrawer();
      if (pageName !== 'result') {
        videoPreview.pause();
        audioSync.pause();
        videoPreview.src = '';
        audioSync.src = '';
        ytIframeFallback.src = '';
        imagePreview.src = '';
      }

      Object.entries(pageMap).forEach(([key, el]) => {
        el.classList.toggle('active', key === pageName);
      });

      const targetHash = hashMap[pageName] || '#home';
      if (location.hash !== targetHash) {
        history.pushState({ page: pageName }, '', targetHash);
      }

      if (pageName === 'invite') refreshInvitePage();
      if (pageName === 'promo') renderPromoPerks();
      if (pageName === 'auth') renderAuthState();
      if (pageName === 'pwa') updatePwaStatus();

      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    document.querySelectorAll('[data-nav]').forEach((btn) => {
      btn.addEventListener('click', () => openPage(btn.dataset.nav));
    });

    document.querySelectorAll('[data-back-home]').forEach((btn) => {
      btn.addEventListener('click', () => openPage('home'));
    });

    drawerHomeBtn.addEventListener('click', () => openPage('home'));
    backBtn.addEventListener('click', () => openPage('home'));
    logoBtn.addEventListener('click', (e) => {
      e.preventDefault();
      openPage('home');
    });

    homeRegisterNowBtn.addEventListener('click', () => {
      openPage('auth');
      switchAuthTab('register');
    });

    aboutNavLink.addEventListener('click', (e) => {
      if (!homePage.classList.contains('active')) {
        e.preventDefault();
        openPage('home');
        setTimeout(() => {
          document.getElementById('about-website').scrollIntoView({ behavior: 'smooth' });
        }, 120);
      }
    });

    window.addEventListener('popstate', () => {
      const h = location.hash;
      if (h === '#video' && hasLoadedMedia) openPage('result');
      else if (h === '#account') openPage('auth');
      else if (h === '#promo') openPage('promo');
      else if (h === '#invite') openPage('invite');
      else if (h === '#download-app') openPage('pwa');
      else openPage('home');
    });

    // ==========================================
    // TOOL 1 & 3: USER ACCOUNT + 6-DIGIT INVITE CODE SYSTEM
    // ==========================================
    const USERS_KEY = 'allsnap_pro_users_v1';
    const SESSION_KEY = 'allsnap_pro_session_v1';
    const GUEST_INVITE_KEY = 'allsnap_pro_guest_invite_v1';

    function generateSixDigitCode() {
      return String(Math.floor(100000 + Math.random() * 900000));
    }

    function getUsers() {
      try { return JSON.parse(localStorage.getItem(USERS_KEY) || '[]'); } catch { return []; }
    }

    function saveUsers(list) {
      try { localStorage.setItem(USERS_KEY, JSON.stringify(list)); } catch {}
    }

    function getCurrentUser() {
      try {
        const email = localStorage.getItem(SESSION_KEY);
        if (!email) return null;
        return getUsers().find((u) => u.email.toLowerCase() === email.toLowerCase()) || null;
      } catch {
        return null;
      }
    }

    // Strict Registration Check: Blocks all downloads until registered/logged in
    function requireRegisteredUser() {
      const user = getCurrentUser();
      if (user) return true;

      showToast('Please register an account first to download!', 'fa-solid fa-lock');
      openPage('auth');
      switchAuthTab('register');
      regFeedback.className = 'form-feedback err';
      regFeedback.textContent = 'Account registration is required before downloading any video.';
      return false;
    }

    function getOrCreateGuestCode() {
      try {
        let code = localStorage.getItem(GUEST_INVITE_KEY);
        if (!code || !/^\d{6}$/.test(code)) {
          code = generateSixDigitCode();
          localStorage.setItem(GUEST_INVITE_KEY, code);
        }
        return code;
      } catch {
        return '482910';
      }
    }

    // Auth UI Elements
    const tabRegisterBtn = document.getElementById('tabRegisterBtn');
    const tabLoginBtn = document.getElementById('tabLoginBtn');
    const registerForm = document.getElementById('registerForm');
    const loginForm = document.getElementById('loginForm');
    const regFeedback = document.getElementById('regFeedback');
    const loginFeedback = document.getElementById('loginFeedback');
    const authFormsView = document.getElementById('authFormsView');
    const authProfileView = document.getElementById('authProfileView');
    const authPageHeading = document.getElementById('authPageHeading');
    const authPageSub = document.getElementById('authPageSub');
    const profileNameDisplay = document.getElementById('profileNameDisplay');
    const profileEmailDisplay = document.getElementById('profileEmailDisplay');
    const profileMyCode = document.getElementById('profileMyCode');
    const profileLogoutBtn = document.getElementById('profileLogoutBtn');

    function switchAuthTab(tab) {
      const isReg = tab === 'register';
      tabRegisterBtn.classList.toggle('active', isReg);
      tabLoginBtn.classList.toggle('active', !isReg);
      registerForm.style.display = isReg ? 'flex' : 'none';
      loginForm.style.display = isReg ? 'none' : 'flex';
      regFeedback.textContent = '';
      loginFeedback.textContent = '';
    }

    tabRegisterBtn.addEventListener('click', () => switchAuthTab('register'));
    tabLoginBtn.addEventListener('click', () => switchAuthTab('login'));

    document.querySelectorAll('[data-toggle-pass]').forEach((btn) => {
      btn.addEventListener('click', () => {
        const inp = document.getElementById(btn.dataset.togglePass);
        if (!inp) return;
        const isPass = inp.type === 'password';
        inp.type = isPass ? 'text' : 'password';
        btn.innerHTML = isPass ? '<i class="fa-solid fa-eye-slash"></i>' : '<i class="fa-solid fa-eye"></i>';
      });
    });

    // Restrict invite code input strictly to digits (6 numbers)
    const regInviteCodeInput = document.getElementById('regInviteCode');
    regInviteCodeInput.addEventListener('input', () => {
      regInviteCodeInput.value = regInviteCodeInput.value.replace(/\D/g, '').slice(0, 6);
    });

    function renderAuthState() {
      const user = getCurrentUser();
      if (user) {
        drawerUserName.textContent = user.name;
        drawerUserSub.textContent = user.email;
        drawerLogoutBtn.style.display = 'inline-flex';
        homeLockNotice.classList.remove('visible');

        authFormsView.style.display = 'none';
        authProfileView.style.display = 'block';
        authPageHeading.textContent = 'My Account';
        authPageSub.textContent = 'You are signed in to AllSnap Pro. All downloads are unlocked!';
        profileNameDisplay.textContent = user.name;
        profileEmailDisplay.textContent = user.email;
        profileMyCode.textContent = user.myInviteCode;
      } else {
        drawerUserName.textContent = 'Guest User';
        drawerUserSub.textContent = 'Register required to download';
        drawerLogoutBtn.style.display = 'none';
        homeLockNotice.classList.add('visible');

        authFormsView.style.display = 'block';
        authProfileView.style.display = 'none';
        authPageHeading.textContent = 'Account Access';
        authPageSub.textContent = 'Register with a 6-digit invite code or login with your email & password to unlock downloads.';
      }
    }

    function logoutUser() {
      try { localStorage.removeItem(SESSION_KEY); } catch {}
      renderAuthState();
      showToast('Logged out! Register or login to download.', 'fa-solid fa-right-from-bracket');
    }

    profileLogoutBtn.addEventListener('click', logoutUser);
    drawerLogoutBtn.addEventListener('click', () => {
      logoutUser();
      closeDrawer();
    });

    // Register Account Submit (Strict 6-digit Invite Code Validation)
    registerForm.addEventListener('submit', (e) => {
      e.preventDefault();
      regFeedback.className = 'form-feedback err';

      const name = document.getElementById('regName').value.trim();
      const email = document.getElementById('regEmail').value.trim().toLowerCase();
      const password = document.getElementById('regPassword').value;
      const confirmPassword = document.getElementById('regConfirmPassword').value;
      const inviteCode = regInviteCodeInput.value.trim();

      if (!name || name.length < 2) {
        regFeedback.textContent = 'Please enter your full name.';
        return;
      }
      if (!email || !/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)) {
        regFeedback.textContent = 'Please enter a valid email address.';
        return;
      }
      if (!password || password.length < 6) {
        regFeedback.textContent = 'Password must be at least 6 characters.';
        return;
      }
      if (password !== confirmPassword) {
        regFeedback.textContent = 'Password and Confirm Password do not match.';
        return;
      }
      if (!inviteCode) {
        regFeedback.textContent = 'Invite Code is required! You cannot register without an invite code.';
        return;
      }
      if (!/^\d{6}$/.test(inviteCode)) {
        regFeedback.textContent = 'Invite Code must be a valid 6-digit number.';
        return;
      }

      const users = getUsers();
      if (users.some((u) => u.email.toLowerCase() === email)) {
        regFeedback.textContent = 'This email is already registered. Please Login.';
        return;
      }

      let newCode = generateSixDigitCode();
      while (newCode === inviteCode || users.some((u) => u.myInviteCode === newCode)) {
        newCode = generateSixDigitCode();
      }

      const referrer = users.find((u) => u.myInviteCode === inviteCode);
      if (referrer) {
        referrer.invitedCount = (referrer.invitedCount || 0) + 1;
      }

      const newUser = {
        name,
        email,
        password,
        invitedBy: inviteCode,
        myInviteCode: newCode,
        invitedCount: 0,
        createdAt: Date.now()
      };

      users.push(newUser);
      saveUsers(users);
      try { localStorage.setItem(SESSION_KEY, email); } catch {}

      regFeedback.className = 'form-feedback ok';
      regFeedback.textContent = 'Account registered successfully! Downloads unlocked.';
      registerForm.reset();
      showToast(`Welcome ${name}! Downloads are now unlocked.`, 'fa-solid fa-circle-check');
      setTimeout(() => renderAuthState(), 500);
    });

    // Login Account Submit
    loginForm.addEventListener('submit', (e) => {
      e.preventDefault();
      loginFeedback.className = 'form-feedback err';

      const email = document.getElementById('loginEmail').value.trim().toLowerCase();
      const password = document.getElementById('loginPassword').value;

      if (!email || !password) {
        loginFeedback.textContent = 'Please enter both email and password.';
        return;
      }

      const users = getUsers();
      const found = users.find((u) => u.email.toLowerCase() === email && u.password === password);
      if (!found) {
        loginFeedback.textContent = 'Invalid email or password.';
        return;
      }

      try { localStorage.setItem(SESSION_KEY, found.email); } catch {}
      loginFeedback.className = 'form-feedback ok';
      loginFeedback.textContent = 'Login successful! Downloads unlocked.';
      loginForm.reset();
      showToast(`Welcome back, ${found.name}!`, 'fa-solid fa-circle-check');
      setTimeout(() => renderAuthState(), 400);
    });

    // Invite Friend Page Logic
    const myInviteCodeDisplay = document.getElementById('myInviteCodeDisplay');
    const myInviteLinkInput = document.getElementById('myInviteLinkInput');
    const copyInviteCodeBtn = document.getElementById('copyInviteCodeBtn');
    const copyInviteLinkBtn = document.getElementById('copyInviteLinkBtn');
    const shareInviteBtn = document.getElementById('shareInviteBtn');
    const inviteJoinedCount = document.getElementById('inviteJoinedCount');

    function getActiveInviteInfo() {
      const user = getCurrentUser();
      const code = user ? user.myInviteCode : getOrCreateGuestCode();
      const baseUrl = location.href.split('#')[0].split('?')[0];
      const link = `${baseUrl}?ref=${code}#account`;
      return { code, link, count: user ? (user.invitedCount || 0) : 0 };
    }

    function refreshInvitePage() {
      const info = getActiveInviteInfo();
      myInviteCodeDisplay.textContent = info.code;
      myInviteLinkInput.value = info.link;
      inviteJoinedCount.textContent = info.count;
    }

    copyInviteCodeBtn.addEventListener('click', async () => {
      const info = getActiveInviteInfo();
      try {
        await navigator.clipboard.writeText(info.code);
        showToast(`6-digit code ${info.code} copied!`, 'fa-solid fa-copy');
      } catch {
        showToast('Copy failed. Please copy manually.', 'fa-solid fa-triangle-exclamation');
      }
    });

    copyInviteLinkBtn.addEventListener('click', async () => {
      const info = getActiveInviteInfo();
      try {
        await navigator.clipboard.writeText(info.link);
        showToast('Invite Friend Link copied!', 'fa-solid fa-link');
      } catch {
        myInviteLinkInput.select();
        showToast('Link selected — press Ctrl+C to copy.', 'fa-solid fa-copy');
      }
    });

    shareInviteBtn.addEventListener('click', async () => {
      const info = getActiveInviteInfo();
      const text = `Join AllSnap Pro 5-in-1 Video Downloader using my 6-digit invite code: ${info.code}`;
      if (navigator.share) {
        try {
          await navigator.share({ title: 'AllSnap Pro Invite', text, url: info.link });
          return;
        } catch {}
      }
      copyInviteLinkBtn.click();
    });

    // Auto-fill Invite Code if opened via ?ref=XXXXXX
    (function checkUrlReferral() {
      try {
        const params = new URLSearchParams(location.search);
        const ref = (params.get('ref') || '').replace(/\D/g, '').slice(0, 6);
        if (/^\d{6}$/.test(ref)) {
          regInviteCodeInput.value = ref;
          if (location.hash === '#account') {
            openPage('auth');
            switchAuthTab('register');
          }
        }
      } catch {}
    })();

    renderAuthState();

    // ==========================================
    // TOOL 2: PROMO CODE PAGE LOGIC
    // ==========================================
    const PROMO_STORAGE_KEY = 'allsnap_pro_redeemed_promos_v1';
    const AVAILABLE_PROMOS = {
      ALLSNAP2026: 'HDR Ultra Priority Stream Unlocked',
      HDRPRO: 'Pro Visual Badge & Fast Queue Enabled',
      VIPFREE: 'VIP All-in-One Unlimited Access Active',
      PRO5IN1: '5-in-1 VIP Downloader Boost Active'
    };

    const promoForm = document.getElementById('promoForm');
    const promoCodeInput = document.getElementById('promoCodeInput');
    const promoFeedback = document.getElementById('promoFeedback');
    const promoPerksList = document.getElementById('promoPerksList');

    function getRedeemedPromos() {
      try { return JSON.parse(localStorage.getItem(PROMO_STORAGE_KEY) || '[]'); } catch { return []; }
    }

    function renderPromoPerks() {
      const list = getRedeemedPromos();
      promoPerksList.innerHTML = '';
      if (list.length === 0) {
        promoPerksList.innerHTML = '<div class="perk-item" style="color: var(--muted); justify-content: center;">No promo codes redeemed yet.</div>';
        return;
      }
      list.forEach((p) => {
        const div = document.createElement('div');
        div.className = 'perk-item';
        div.innerHTML = `
          <div>
            <strong style="color: var(--accent-4);">${p.code}</strong>
            <div style="font-size: 0.78rem; color: var(--muted); margin-top: 2px;">${p.perk}</div>
          </div>
          <span class="perk-badge"><i class="fa-solid fa-check"></i> Active</span>
        `;
        promoPerksList.appendChild(div);
      });
    }

    document.querySelectorAll('.promo-chip').forEach((chip) => {
      chip.addEventListener('click', () => {
        promoCodeInput.value = chip.dataset.code;
        promoCodeInput.focus();
      });
    });

    promoForm.addEventListener('submit', (e) => {
      e.preventDefault();
      const code = promoCodeInput.value.trim().toUpperCase();
      promoFeedback.className = 'form-feedback err';

      if (!code) {
        promoFeedback.textContent = 'Please enter a promo code.';
        return;
      }
      const perk = AVAILABLE_PROMOS[code];
      if (!perk) {
        promoFeedback.textContent = 'Invalid or expired promo code. Try ALLSNAP2026, HDRPRO, or VIPFREE.';
        return;
      }

      const list = getRedeemedPromos();
      if (list.some((x) => x.code === code)) {
        promoFeedback.textContent = 'You have already redeemed this promo code!';
        return;
      }

      list.unshift({ code, perk, redeemedAt: Date.now() });
      try { localStorage.setItem(PROMO_STORAGE_KEY, JSON.stringify(list)); } catch {}
      promoFeedback.className = 'form-feedback ok';
      promoFeedback.textContent = `Success! ${perk}`;
      promoCodeInput.value = '';
      renderPromoPerks();
      showToast(`Promo ${code} activated!`, 'fa-solid fa-ticket');
    });

    // ==========================================
    // TOOL 4: INSTALL PWA APP NOW LOGIC
    // ==========================================
    const installPwaBtn = document.getElementById('installPwaBtn');
    const pwaStatusText = document.getElementById('pwaStatusText');

    function updatePwaStatus() {
      const isStandalone = window.matchMedia('(display-mode: standalone)').matches || window.navigator.standalone === true;
      if (isStandalone) {
        pwaStatusText.innerHTML = '<span style="color: var(--success); font-weight: 700;"><i class="fa-solid fa-circle-check"></i> AllSnap Pro PWA is already installed and running!</span>';
        installPwaBtn.innerHTML = '<i class="fa-solid fa-check"></i> App Already Installed';
      } else if (deferredPwaPrompt) {
        pwaStatusText.innerHTML = '<span style="color: var(--accent-1); font-weight: 700;"><i class="fa-solid fa-bolt"></i> Ready for 1-click PWA installation on your device!</span>';
        installPwaBtn.innerHTML = '<i class="fa-solid fa-download"></i> Install PWA App Now';
      } else {
        pwaStatusText.textContent = 'Tap Install PWA App Now below or use your browser menu ("Add to Home Screen" / "Install App") to install AllSnap Pro.';
      }
    }

    window.addEventListener('beforeinstallprompt', (e) => {
      e.preventDefault();
      deferredPwaPrompt = e;
      updatePwaStatus();
    });

    window.addEventListener('appinstalled', () => {
      deferredPwaPrompt = null;
      updatePwaStatus();
      showToast('AllSnap Pro PWA installed!', 'fa-solid fa-mobile-screen-button');
    });

    installPwaBtn.addEventListener('click', async () => {
      if (deferredPwaPrompt) {
        deferredPwaPrompt.prompt();
        const choice = await deferredPwaPrompt.userChoice;
        if (choice.outcome === 'accepted') {
          showToast('Installing AllSnap Pro PWA...', 'fa-solid fa-rocket');
        }
        deferredPwaPrompt = null;
        updatePwaStatus();
      } else {
        showToast('Use browser menu -> Install App / Add to Home Screen!', 'fa-solid fa-circle-info');
        document.getElementById('pwaGuideSteps').scrollIntoView({ behavior: 'smooth', block: 'center' });
      }
    });

    // ==========================================
    // SMART SUGGESTIONS ENGINE
    // ==========================================
    const suggestionTemplates = [
      { key: 'tiktok', icon: 'fa-brands fa-tiktok', color: '#25f4ee', label: 'https://www.tiktok.com/@username/video/...', hint: 'TikTok HD Video', fill: 'https://www.tiktok.com/' },
      { key: 'facebook', icon: 'fa-brands fa-facebook-f', color: '#60a5fa', label: 'https://www.facebook.com/reel/... (or fb.watch/...)', hint: 'Facebook Watch / Reel', fill: 'https://www.facebook.com/reel/' },
      { key: 'instagram', icon: 'fa-brands fa-instagram', color: '#ff6ba1', label: 'https://www.instagram.com/reel/...', hint: 'Instagram Reel / Post', fill: 'https://www.instagram.com/reel/' },
      { key: 'snapchat', icon: 'fa-brands fa-snapchat', color: '#fffc00', label: 'https://www.snapchat.com/spotlight/...', hint: 'Snapchat Spotlight', fill: 'https://www.snapchat.com/spotlight/' },
      { key: 'youtube', icon: 'fa-brands fa-youtube', color: '#ff574f', label: 'https://youtube.com/shorts/... (or youtu.be/...)', hint: 'YouTube Video / Shorts', fill: 'https://youtube.com/shorts/' }
    ];

    function renderSuggestions() {
      const val = videoUrlInput.value.trim();
      const lower = val.toLowerCase();
      const rows = [];

      if (val && !val.startsWith('http://') && !val.startsWith('https://') && val.includes('.')) {
        rows.push({
          icon: 'fa-solid fa-wand-magic-sparkles',
          color: 'var(--accent-1)',
          text: `https://${val}`,
          hint: 'Auto-fix (Add https://)',
          action: () => {
            videoUrlInput.value = `https://${val}`;
            updateInputState();
            suggestionsBox.classList.remove('open');
          }
        });
      }

      const matched = suggestionTemplates.filter((s) => {
        if (!lower) return true;
        return s.key.includes(lower) || s.hint.toLowerCase().includes(lower) || lower.includes(s.key);
      });

      const listToUse = matched.length > 0 ? matched : suggestionTemplates;
      listToUse.forEach((s) => {
        rows.push({
          icon: s.icon,
          color: s.color,
          text: s.label,
          hint: s.hint,
          action: () => {
            videoUrlInput.value = s.fill;
            updateInputState();
            videoUrlInput.focus();
            suggestionsBox.classList.remove('open');
          }
        });
      });

      sugList.innerHTML = '';
      rows.slice(0, 5).forEach((r) => {
        const btn = document.createElement('button');
        btn.type = 'button';
        btn.className = 'sug-item';
        btn.innerHTML = `
          <div class="sug-left">
            <i class="${r.icon}" style="color: ${r.color}; width: 18px; text-align: center;"></i>
            <span>${r.text}</span>
          </div>
          <span class="sug-hint">${r.hint}</span>
        `;
        btn.addEventListener('click', r.action);
        sugList.appendChild(btn);
      });
    }

    videoUrlInput.addEventListener('focus', () => {
      renderSuggestions();
      suggestionsBox.classList.add('open');
    });

    closeSugBtn.addEventListener('click', () => suggestionsBox.classList.remove('open'));

    document.addEventListener('click', (e) => {
      if (!e.target.closest('.search-zone')) {
        suggestionsBox.classList.remove('open');
      }
    });

    quickSugChips.forEach((chip) => {
      chip.addEventListener('click', () => {
        videoUrlInput.value = chip.dataset.example;
        updateInputState();
        videoUrlInput.focus();
        showToast('Format prefix added — paste your video ID!', 'fa-solid fa-lightbulb');
      });
    });

    // ==========================================
    // RECENT DOWNLOADS HISTORY (48-HOUR AUTO-RESET)
    // ==========================================
    const HISTORY_KEY = 'allsnap_pro_history_48h_v1';
    const FORTY_EIGHT_HOURS_MS = 48 * 60 * 60 * 1000;

    function getHistory() {
      try {
        const raw = JSON.parse(localStorage.getItem(HISTORY_KEY) || '[]');
        const now = Date.now();
        const valid = raw.filter((item) => item && item.savedAt && (now - item.savedAt) < FORTY_EIGHT_HOURS_MS);
        if (valid.length !== raw.length) {
          localStorage.setItem(HISTORY_KEY, JSON.stringify(valid));
        }
        return valid;
      } catch {
        return [];
      }
    }

    function saveHistoryItem(item) {
      try {
        const list = getHistory().filter((x) => x.sourceUrl !== item.sourceUrl);
        list.unshift({ ...item, savedAt: Date.now() });
        localStorage.setItem(HISTORY_KEY, JSON.stringify(list.slice(0, 6)));
        renderHistory();
      } catch {}
    }

    function updateResetCountdown(list) {
      if (!list || list.length === 0) return;
      const oldestSaved = Math.min(...list.map((i) => i.savedAt));
      const remainingMs = Math.max(0, (oldestSaved + FORTY_EIGHT_HOURS_MS) - Date.now());
      const hrs = Math.floor(remainingMs / (1000 * 60 * 60));
      const mins = Math.floor((remainingMs % (1000 * 60 * 60)) / (1000 * 60));
      ttlText.textContent = `Resets in ${hrs}h ${mins}m`;
    }

    function renderHistory() {
      const list = getHistory();
      if (list.length === 0) {
        historySection.classList.remove('visible');
        historyGrid.innerHTML = '';
        return;
      }
      historySection.classList.add('visible');
      updateResetCountdown(list);
      historyGrid.innerHTML = '';

      list.forEach((item) => {
        const card = document.createElement('button');
        card.type = 'button';
        card.className = 'history-item';
        card.innerHTML = `
          <div class="history-thumb">
            ${item.poster ? `<img src="${item.poster}" alt="thumb" onerror="this.remove()" />` : `<i class="${item.platformIcon}"></i>`}
          </div>
          <div class="history-meta">
            <div class="history-plat"><i class="${item.platformIcon}"></i> ${item.platformLabel}</div>
            <div class="history-title">${item.title}</div>
            <div class="history-author">${item.author}</div>
          </div>
        `;
        card.addEventListener('click', () => {
          if (!requireRegisteredUser()) return;
          videoUrlInput.value = item.sourceUrl;
          updateInputState();
          downloadForm.dispatchEvent(new Event('submit'));
        });
        historyGrid.appendChild(card);
      });
    }

    clearHistoryBtn.addEventListener('click', () => {
      try { localStorage.removeItem(HISTORY_KEY); } catch {}
      renderHistory();
      showToast('Recent history cleared!', 'fa-solid fa-trash-can');
    });

    renderHistory();
    setInterval(renderHistory, 60000);

    // ==========================================
    // PLATFORM DETECTION & INPUT CONTROLS
    // ==========================================
    function detectPlatform(url) {
      const u = (url || '').toLowerCase();
      if (u.includes('tiktok.com')) return 'tiktok';
      if (u.includes('facebook.com') || u.includes('fb.watch') || u.includes('fb.me')) return 'facebook';
      if (u.includes('instagram.com') || u.includes('instagr.am')) return 'instagram';
      if (u.includes('snapchat.com') || u.includes('t.snapchat.com')) return 'snapchat';
      if (u.includes('youtube.com') || u.includes('youtu.be')) return 'youtube';
      return null;
    }

    function highlightPlatformPill(platform) {
      platformPills.forEach((pill) => {
        pill.classList.toggle('active', pill.dataset.platform === platform);
      });
    }

    function updateInputState() {
      const val = videoUrlInput.value.trim();
      clearInputBtn.classList.toggle('visible', val.length > 0);
      highlightPlatformPill(detectPlatform(val));
      if (errorMsg.innerHTML) errorMsg.innerHTML = '';
    }

    videoUrlInput.addEventListener('input', () => {
      updateInputState();
      renderSuggestions();
    });

    clearInputBtn.addEventListener('click', () => {
      videoUrlInput.value = '';
      updateInputState();
      renderSuggestions();
      videoUrlInput.focus();
    });

    const placeholders = {
      tiktok: 'Paste TikTok video link (e.g. https://www.tiktok.com/@user/video/...)',
      facebook: 'Paste Facebook video or Reel link (e.g. https://www.facebook.com/reel/...)',
      instagram: 'Paste Instagram Reel or Post link (e.g. https://www.instagram.com/reel/...)',
      snapchat: 'Paste Snapchat Spotlight or Story link (e.g. https://www.snapchat.com/spotlight/...)',
      youtube: 'Paste YouTube Video or Shorts link (e.g. https://youtu.be/...)'
    };

    platformPills.forEach((pill) => {
      pill.addEventListener('click', () => {
        const p = pill.dataset.platform;
        highlightPlatformPill(p);
        videoUrlInput.placeholder = placeholders[p] || 'Paste video link here...';
        videoUrlInput.focus();
      });
    });

    pasteBtn.addEventListener('click', async () => {
      try {
        const text = await navigator.clipboard.readText();
        videoUrlInput.value = text;
        updateInputState();
        suggestionsBox.classList.remove('open');
        showToast('Link pasted from clipboard!', 'fa-solid fa-paste');
      } catch {
        errorMsg.innerHTML = '<i class="fa-solid fa-triangle-exclamation"></i> Clipboard permission denied. Please paste manually (Ctrl+V).';
      }
    });

    // Sync hidden audio for separated Facebook DASH streams
    videoPreview.addEventListener('play', () => {
      if (needsAudioSync && audioSync.src) {
        audioSync.currentTime = videoPreview.currentTime;
        audioSync.muted = videoPreview.muted;
        audioSync.volume = videoPreview.volume;
        audioSync.play().catch(() => {});
      }
    });
    videoPreview.addEventListener('pause', () => { if (needsAudioSync) audioSync.pause(); });
    videoPreview.addEventListener('seeked', () => { if (needsAudioSync && audioSync.src) audioSync.currentTime = videoPreview.currentTime; });
    videoPreview.addEventListener('volumechange', () => {
      if (needsAudioSync) {
        audioSync.muted = videoPreview.muted;
        audioSync.volume = videoPreview.volume;
      }
    });
    videoPreview.addEventListener('ratechange', () => { if (needsAudioSync) audioSync.playbackRate = videoPreview.playbackRate; });

    videoPreview.addEventListener('error', () => {
      if (activeYouTubeId && resultPage.classList.contains('active')) {
        videoPreview.style.display = 'none';
        ytIframeFallback.style.display = 'block';
        ytIframeFallback.src = `https://www.youtube.com/embed/${activeYouTubeId}`;
      }
    });

    function formatDuration(sec) {
      if (!sec || isNaN(sec)) return '';
      const m = Math.floor(sec / 60);
      const s = Math.floor(sec % 60);
      return `${m}:${s < 10 ? '0' : ''}${s}`;
    }

    copyDirectBtn.addEventListener('click', async () => {
      if (!requireRegisteredUser()) return;
      const target = activeShareData.directUrl || activeShareData.url;
      if (!target) return;
      try {
        await navigator.clipboard.writeText(target);
        showToast('Direct video link copied!', 'fa-solid fa-copy');
      } catch {
        showToast('Could not copy automatically.', 'fa-solid fa-triangle-exclamation');
      }
    });

    shareBtn.addEventListener('click', async () => {
      if (navigator.share) {
        try {
          await navigator.share({ title: activeShareData.title, url: activeShareData.url });
          return;
        } catch {}
      }
      copyDirectBtn.click();
    });

    // ==========================================
    // SHARED HELPERS (CORS-SAFE FOR LOCAL & HOSTED)
    // ==========================================
    function cleanEscapedUrl(str) {
      return (str || '')
        .replace(/\\u0026/g, '&')
        .replace(/\\u002F/g, '/')
        .replace(/\\\//g, '/')
        .replace(/&amp;/g, '&');
    }

    async function fetchJsonSafe(url, options = {}, timeoutMs = 10000) {
      try {
        const ctrl = new AbortController();
        const t = setTimeout(() => ctrl.abort(), timeoutMs);
        const res = await fetch(url, { ...options, signal: ctrl.signal });
        clearTimeout(t);
        if (!res.ok) return null;
        return await res.json();
      } catch {
        return null;
      }
    }

    async function fetchTextViaSafeProxies(targetUrl) {
      const proxies = [
        { url: `https://api.allorigins.win/get?url=${encodeURIComponent(targetUrl)}`, jsonWrap: true },
        { url: `https://api.codetabs.com/v1/proxy?quest=${encodeURIComponent(targetUrl)}`, jsonWrap: false },
        { url: `https://thingproxy.freeboard.io/fetch/${targetUrl}`, jsonWrap: false }
      ];

      for (const p of proxies) {
        try {
          const ctrl = new AbortController();
          const t = setTimeout(() => ctrl.abort(), 11000);
          const res = await fetch(p.url, { signal: ctrl.signal });
          clearTimeout(t);
          if (!res.ok) continue;
          if (p.jsonWrap) {
            const j = await res.json();
            if (j?.contents && j.contents.length > 200) return j.contents;
          } else {
            const text = await res.text();
            if (text && text.length > 200) return text;
          }
        } catch {}
      }
      return '';
    }

    async function fetchViaMicrolink(targetUrl) {
      const json = await fetchJsonSafe(`https://api.microlink.io/?url=${encodeURIComponent(targetUrl)}&video=true`, {}, 13000);
      if (!json || json.status !== 'success' || !json.data) return null;
      const d = json.data;
      const videoUrl = d.video?.url && d.video.url.startsWith('http') ? d.video.url : '';
      const imageUrl = d.image?.url && d.image.url.startsWith('http') ? d.image.url : '';
      if (!videoUrl && !imageUrl) return null;
      return {
        videoUrl,
        imageUrl,
        title: d.description || d.title || '',
        author: d.author || ''
      };
    }

    async function fetchSaveNowJob(targetUrl, format = '720') {
      try {
        const startUrl = `https://p.savenow.to/ajax/download.php?copyright=0&allow_extended_duration=1&button=1&start=1&end=1&format=${encodeURIComponent(format)}&url=${encodeURIComponent(targetUrl)}`;
        const job = await fetchJsonSafe(startUrl, {}, 9000);
        if (!job?.id) return null;

        const progressEndpoint = job.progress_url || `https://p.oceansaver.in/ajax/progress.php?id=${encodeURIComponent(job.id)}`;
        for (let attempt = 0; attempt < 9; attempt++) {
          await new Promise((r) => setTimeout(r, 1200));
          const pData = await fetchJsonSafe(progressEndpoint, {}, 8000);
          if (pData?.download_url && (pData.progress >= 1000 || pData.success === 1 || pData.success === true)) {
            return {
              url: pData.download_url,
              title: job.info?.title || '',
              thumb: job.info?.image || ''
            };
          }
          if (pData?.success === 0 && pData?.progress >= 1000) break;
        }
      } catch {}
      return null;
    }

    function extractMediaFromJson(json) {
      const videos = [];
      const images = [];
      let title = '';
      let author = '';
      let thumb = '';

      function walk(node) {
        if (!node) return;
        if (typeof node === 'string') return;
        if (Array.isArray(node)) {
          node.forEach(walk);
          return;
        }
        if (typeof node === 'object') {
          if (!title && typeof node.title === 'string' && node.title.length > 2) title = node.title;
          if (!title && typeof node.caption === 'string' && node.caption.length > 2) title = node.caption;
          if (!author && typeof node.author === 'string') author = node.author;
          if (!author && typeof node.username === 'string') author = node.username;
          if (!thumb && typeof node.thumbnail === 'string' && node.thumbnail.startsWith('http')) thumb = node.thumbnail;
          if (!thumb && typeof node.thumb === 'string' && node.thumb.startsWith('http')) thumb = node.thumb;

          for (const [k, v] of Object.entries(node)) {
            if (typeof v === 'string' && v.startsWith('http')) {
              const kl = k.toLowerCase();
              const isThumbKey = kl.includes('thumb') || kl.includes('cover') || kl.includes('avatar') || kl.includes('poster');
              if (isThumbKey) {
                if (!thumb) thumb = v;
              } else if (kl.includes('url') || kl.includes('video') || kl.includes('hd') || kl.includes('sd') || kl.includes('dl') || kl.includes('link') || kl.includes('play') || kl.includes('media')) {
                const hint = (node.type || node.extension || node.ext || '').toLowerCase();
                if (hint.includes('image') || (/\.(jpg|jpeg|png|webp)(\?|$)/i.test(v) && !v.includes('.mp4'))) {
                  images.push(v);
                } else if (!/\.(html|js|css)(\?|$)/i.test(v)) {
                  videos.push(v);
                }
              }
            } else if (typeof v === 'object') {
              walk(v);
            }
          }
        }
      }

      walk(json);
      return {
        videos: [...new Set(videos)],
        images: [...new Set(images)],
        title,
        author,
        thumb
      };
    }

    // ==========================================
    // 1. TIKTOK EXTRACTOR
    // ==========================================
    async function fetchTikTok(url) {
      const fullTikUrl = (u) => (!u ? '' : u.startsWith('http') ? u : 'https://www.tikwm.com' + u);
      const res = await fetch(`https://www.tikwm.com/api/?url=${encodeURIComponent(url)}&hd=1`);
      const json = await res.json();
      if (json.code !== 0 || !json.data) throw new Error(json.msg || 'Could not find this TikTok video.');

      const d = json.data;
      const hdUrl = fullTikUrl(d.hdplay || d.play);
      const sdUrl = fullTikUrl(d.play || d.wmplay);
      const mp3Url = fullTikUrl(d.music);
      const coverUrl = fullTikUrl(d.cover || d.origin_cover);

      const buttons = [];
      if (hdUrl) buttons.push({ label: 'Download HD MP4 (No Watermark)', url: hdUrl, filename: `AllSnap_TikTok_HD_${Date.now()}.mp4`, style: 'dl-primary', icon: 'fa-solid fa-circle-down' });
      if (sdUrl && sdUrl !== hdUrl) buttons.push({ label: 'Download Standard MP4 (No Watermark)', url: sdUrl, filename: `AllSnap_TikTok_${Date.now()}.mp4`, style: 'dl-secondary', icon: 'fa-solid fa-video' });
      if (mp3Url) buttons.push({ label: 'Download Audio Only (MP3)', url: mp3Url, filename: `AllSnap_TikTok_Audio_${Date.now()}.mp3`, style: 'dl-audio', icon: 'fa-solid fa-music' });
      if (coverUrl) buttons.push({ label: 'Download Cover Thumbnail (JPG)', url: coverUrl, filename: `AllSnap_TikTok_Cover_${Date.now()}.jpg`, style: 'dl-audio', icon: 'fa-solid fa-image' });

      return {
        platformLabel: 'TikTok',
        platformIcon: 'fa-brands fa-tiktok',
        author: d.author?.nickname || 'TikTok Creator',
        handle: '@' + (d.author?.unique_id || 'tiktok'),
        avatar: fullTikUrl(d.author?.avatar),
        title: d.title || 'TikTok Video (No Caption)',
        duration: formatDuration(d.duration),
        poster: coverUrl,
        previewVideoUrl: hdUrl || sdUrl,
        audioSyncUrl: '',
        isVertical: true,
        buttons
      };
    }

    // ==========================================
    // 2. FACEBOOK EXTRACTOR (VOICE-FIRST)
    // ==========================================
    async function fetchFacebook(url) {
      const isDashAudio = (f) => {
        const id = (f.format_id || '').toLowerCase();
        const q = (f.quality || '').toLowerCase();
        return f.ext === 'm4a' || f.ext === 'mp3' || /\d+a$/.test(id) || q.includes('audio');
      };
      const isDashVideoOnly = (f) => {
        const id = (f.format_id || '').toLowerCase();
        const q = (f.quality || '').toLowerCase();
        return /\d+v$/.test(id) || q.includes('video only') || f.acodec === 'none';
      };
      const isCombined = (f) => (f.ext === 'mp4' || !f.ext) && !isDashAudio(f) && !isDashVideoOnly(f) && Boolean(f.url);

      const res = await fetch('https://fdown.isuru.eu.org/download', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ url, quality: 'best' })
      });
      const json = await res.json();
      if (!res.ok || json.status !== 'success') throw new Error(json.message || 'Facebook video not found. Make sure the post is public.');

      const info = json.video_info || {};
      const formats = Array.isArray(json.available_formats) ? json.available_formats : [];
      const combinedList = formats.filter(isCombined);

      const hdCombined = combinedList.find((f) => /^(hd)/i.test(f.format_id || '') || /^(hd|720p|1080p)/i.test(f.quality || ''));
      const sdCombined = combinedList.find((f) => /^(sd)/i.test(f.format_id || '') || /^(sd|360p|480p)/i.test(f.quality || '')) || combinedList.find((f) => f !== hdCombined);
      const audioOnly = formats.find(isDashAudio);

      let fallbackSdUrl = '';
      if (!hdCombined && !sdCombined) {
        try {
          const sdRes = await fetch('https://fdown.isuru.eu.org/download', {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({ url, quality: '360p' })
          });
          const sdJson = await sdRes.json();
          if (sdJson?.download_url && sdJson.download_url !== json.download_url) fallbackSdUrl = sdJson.download_url;
        } catch {}
      }

      const hdUrl = hdCombined?.url || '';
      const sdUrl = sdCombined?.url || fallbackSdUrl || (!hdCombined && !audioOnly ? json.download_url : '');
      const audioUrl = audioOnly?.url || '';
      const videoOnlyUrl = json.download_url || '';

      const previewUrl = hdUrl || sdUrl || videoOnlyUrl;
      const syncAudioUrl = (!hdUrl && !sdUrl && videoOnlyUrl && audioUrl) ? audioUrl : '';

      const buttons = [];
      if (hdUrl) buttons.push({ label: 'Download HD MP4 (No Watermark • With Audio)', url: hdUrl, filename: `AllSnap_FB_HD_${Date.now()}.mp4`, style: 'dl-primary', icon: 'fa-solid fa-circle-down' });
      if (sdUrl && sdUrl !== hdUrl) buttons.push({ label: 'Download Standard MP4 (With Audio)', url: sdUrl, filename: `AllSnap_FB_${Date.now()}.mp4`, style: hdUrl ? 'dl-secondary' : 'dl-primary', icon: 'fa-solid fa-video' });
      if (!hdUrl && !sdUrl && videoOnlyUrl) buttons.push({ label: 'Download MP4 Video', url: videoOnlyUrl, filename: `AllSnap_FB_${Date.now()}.mp4`, style: 'dl-primary', icon: 'fa-solid fa-circle-down' });
      if (audioUrl) buttons.push({ label: 'Download Audio Only (M4A)', url: audioUrl, filename: `AllSnap_FB_Audio_${Date.now()}.m4a`, style: 'dl-audio', icon: 'fa-solid fa-music' });
      if (info.thumbnail) buttons.push({ label: 'Download Thumbnail (JPG)', url: info.thumbnail, filename: `AllSnap_FB_Thumb_${Date.now()}.jpg`, style: 'dl-audio', icon: 'fa-solid fa-image' });

      return {
        platformLabel: 'Facebook',
        platformIcon: 'fa-brands fa-facebook-f',
        author: info.uploader || 'Facebook Creator',
        handle: url.includes('/reel/') ? 'Facebook Reel' : 'Facebook Video',
        avatar: '',
        title: info.title || 'Facebook Video (No Caption)',
        duration: formatDuration(info.duration),
        poster: info.thumbnail || '',
        previewVideoUrl: previewUrl,
        audioSyncUrl: syncAudioUrl,
        isVertical: url.includes('/reel/'),
        buttons
      };
    }

    // ==========================================
    // 3. INSTAGRAM EXTRACTOR
    // ==========================================
    async function fetchInstagram(url) {
      const cleanIgUrl = url.split('?')[0];
      const shortcodeMatch = cleanIgUrl.match(/instagram\.com\/(?:[^/]+\/)?(?:p|reels?|tv)\/([A-Za-z0-9_-]+)/i);
      const shortcode = shortcodeMatch ? shortcodeMatch[1] : '';

      const snRes = await fetchSaveNowJob(cleanIgUrl, '720');
      if (snRes?.url) {
        const buttons = [{ label: 'Download HD MP4 (No Watermark)', url: snRes.url, filename: `AllSnap_IG_Reel_${Date.now()}.mp4`, style: 'dl-primary', icon: 'fa-solid fa-circle-down' }];
        if (snRes.thumb) buttons.push({ label: 'Download Cover Thumbnail (JPG)', url: snRes.thumb, filename: `AllSnap_IG_Cover_${Date.now()}.jpg`, style: 'dl-audio', icon: 'fa-solid fa-image' });
        return {
          platformLabel: 'Instagram',
          platformIcon: 'fa-brands fa-instagram',
          author: 'Instagram Creator',
          handle: url.includes('/reel') ? 'Instagram Reel' : 'Instagram Video',
          avatar: '',
          title: snRes.title || 'Instagram Video Ready (No Watermark)',
          duration: '',
          poster: snRes.thumb || '',
          previewVideoUrl: snRes.url,
          audioSyncUrl: '',
          isVertical: true,
          buttons
        };
      }

      const vercelEndpoints = [
        `https://bandaheali-apis.vercel.app/api/downloader/universal?url=${encodeURIComponent(cleanIgUrl)}`,
        `https://zamzzxapi.vercel.app/api/instagram?url=${encodeURIComponent(cleanIgUrl)}`,
        `https://api.ryzumi.net/api/downloader/all-in-one?url=${encodeURIComponent(cleanIgUrl)}`,
        `https://api.vreden.my.id/api/v1/download/instagram?url=${encodeURIComponent(cleanIgUrl)}`,
        `https://api.siputzx.my.id/api/d/igdl?url=${encodeURIComponent(cleanIgUrl)}`
      ];

      for (const ep of vercelEndpoints) {
        const json = await fetchJsonSafe(ep, {}, 9000);
        if (!json) continue;
        const parsed = extractMediaFromJson(json);
        if (parsed.videos.length > 0 || parsed.images.length > 0) {
          const isVideo = parsed.videos.length > 0;
          const buttons = [];
          parsed.videos.slice(0, 3).forEach((v, idx) => {
            buttons.push({
              label: `Download HD MP4${parsed.videos.length > 1 ? ` #${idx + 1}` : ''} (No Watermark)`,
              url: v,
              filename: `AllSnap_IG_Reel_${Date.now()}_${idx + 1}.mp4`,
              style: idx === 0 ? 'dl-primary' : 'dl-secondary',
              icon: 'fa-solid fa-circle-down'
            });
          });
          if (!isVideo) {
            parsed.images.slice(0, 4).forEach((img, idx) => {
              buttons.push({
                label: `Download Photo${parsed.images.length > 1 ? ` #${idx + 1}` : ''} (HD)`,
                url: img,
                filename: `AllSnap_IG_Photo_${Date.now()}_${idx + 1}.jpg`,
                style: idx === 0 ? 'dl-primary' : 'dl-secondary',
                icon: 'fa-solid fa-image'
              });
            });
          } else if (parsed.thumb) {
            buttons.push({ label: 'Download Cover Thumbnail (JPG)', url: parsed.thumb, filename: `AllSnap_IG_Cover_${Date.now()}.jpg`, style: 'dl-audio', icon: 'fa-solid fa-image' });
          }

          return {
            platformLabel: 'Instagram',
            platformIcon: 'fa-brands fa-instagram',
            author: parsed.author ? (parsed.author.startsWith('@') ? parsed.author : '@' + parsed.author) : 'Instagram Creator',
            handle: url.includes('/reel') ? 'Instagram Reel' : 'Instagram Post',
            avatar: '',
            title: parsed.title || 'Instagram Media Ready (No Watermark)',
            duration: '',
            poster: parsed.thumb || parsed.images[0] || '',
            previewVideoUrl: parsed.videos[0] || '',
            previewImageUrl: !isVideo ? parsed.images[0] : '',
            audioSyncUrl: '',
            isVertical: true,
            buttons
          };
        }
      }

      const kkUrl = cleanIgUrl.replace(/instagram\.com/i, 'kkkinstagram.com');
      for (const target of [kkUrl, cleanIgUrl]) {
        const ml = await fetchViaMicrolink(target);
        if (ml?.videoUrl) {
          const buttons = [{ label: 'Download HD MP4 (No Watermark)', url: ml.videoUrl, filename: `AllSnap_IG_Reel_${Date.now()}.mp4`, style: 'dl-primary', icon: 'fa-solid fa-circle-down' }];
          if (ml.imageUrl) buttons.push({ label: 'Download Cover Thumbnail (JPG)', url: ml.imageUrl, filename: `AllSnap_IG_Cover_${Date.now()}.jpg`, style: 'dl-audio', icon: 'fa-solid fa-image' });
          return {
            platformLabel: 'Instagram',
            platformIcon: 'fa-brands fa-instagram',
            author: ml.author || 'Instagram Creator',
            handle: 'Instagram Reel / Video',
            avatar: '',
            title: ml.title || 'Instagram Video Ready (No Watermark)',
            duration: '',
            poster: ml.imageUrl || '',
            previewVideoUrl: ml.videoUrl,
            audioSyncUrl: '',
            isVertical: true,
            buttons
          };
        }
      }

      if (shortcode) {
        for (const target of [
          `https://www.instagram.com/reel/${shortcode}/embed/captioned/`,
          `https://www.instagram.com/p/${shortcode}/embed/captioned/`
        ]) {
          const html = await fetchTextViaSafeProxies(target);
          if (!html) continue;

          const vidMatch = html.match(/"video_url"\s*:\s*"(https:[^"]+)"/) || html.match(/video_url\\u0022:\\u0022(https:[^\\]+)/);
          const videoUrl = vidMatch ? cleanEscapedUrl(vidMatch[1]) : '';
          const doc = new DOMParser().parseFromString(html, 'text/html');
          const imgSrc = doc.querySelector('img.EmbeddedMediaImage')?.getAttribute('src') || '';
          const caption = doc.querySelector('.Caption')?.textContent?.replace(/view all comments/i, '').trim() || '';
          const username = doc.querySelector('.UsernameText')?.textContent?.trim() || '';

          if (videoUrl) {
            const buttons = [{ label: 'Download HD MP4 (No Watermark)', url: videoUrl, filename: `AllSnap_IG_Reel_${Date.now()}.mp4`, style: 'dl-primary', icon: 'fa-solid fa-circle-down' }];
            if (imgSrc) buttons.push({ label: 'Download Cover Thumbnail (JPG)', url: cleanEscapedUrl(imgSrc), filename: `AllSnap_IG_Cover_${Date.now()}.jpg`, style: 'dl-audio', icon: 'fa-solid fa-image' });
            return {
              platformLabel: 'Instagram',
              platformIcon: 'fa-brands fa-instagram',
              author: username ? (username.startsWith('@') ? username : '@' + username) : 'Instagram Creator',
              handle: 'Instagram Reel / Video',
              avatar: '',
              title: caption || 'Instagram Video Ready (No Watermark)',
              duration: '',
              poster: cleanEscapedUrl(imgSrc),
              previewVideoUrl: videoUrl,
              audioSyncUrl: '',
              isVertical: true,
              buttons
            };
          } else if (imgSrc && !imgSrc.includes('profile_pic')) {
            const cleanImg = cleanEscapedUrl(imgSrc);
            return {
              platformLabel: 'Instagram',
              platformIcon: 'fa-brands fa-instagram',
              author: username ? (username.startsWith('@') ? username : '@' + username) : 'Instagram Creator',
              handle: 'Instagram Photo',
              avatar: '',
              title: caption || 'Instagram Photo Ready',
              duration: '',
              poster: cleanImg,
              previewVideoUrl: '',
              previewImageUrl: cleanImg,
              audioSyncUrl: '',
              isVertical: true,
              buttons: [{ label: 'Download Photo (HD)', url: cleanImg, filename: `AllSnap_IG_Photo_${Date.now()}.jpg`, style: 'dl-primary', icon: 'fa-solid fa-image' }]
            };
          }
        }
      }

      throw new Error('Could not extract this Instagram post. Make sure the account and Reel/Post are public.');
    }

    // ==========================================
    // 4. SNAPCHAT EXTRACTOR
    // ==========================================
    function findSnapMedia(obj, out = { videos: [], images: [], title: '', author: '' }) {
      if (!obj || typeof obj !== 'object') return out;
      if (Array.isArray(obj)) {
        obj.forEach((x) => findSnapMedia(x, out));
        return out;
      }
      for (const [k, v] of Object.entries(obj)) {
        if (typeof v === 'string') {
          if (
            (k === 'mediaUrl' || k === 'videoUrl' || k === 'contentUrl' || k === 'url' || k === 'mediaPreviewUrl') &&
            (v.includes('sc-cdn.net') || v.includes('.mp4'))
          ) {
            if (/\.(jpg|jpeg|png|webp)/i.test(v)) out.images.push(v);
            else out.videos.push(v);
          }
          if (!out.title && (k === 'description' || k === 'title' || k === 'name') && v.length > 3 && v.length < 240 && !v.toLowerCase().includes('snapchat')) {
            out.title = v;
          }
          if (!out.author && (k === 'username' || k === 'creatorName' || k === 'displayName') && v.length > 1) {
            out.author = v;
          }
        } else if (typeof v === 'object') {
          findSnapMedia(v, out);
        }
      }
      return out;
    }

    async function fetchSnapchat(url) {
      const ml = await fetchViaMicrolink(url);
      if (ml?.videoUrl) {
        const buttons = [{ label: 'Download HD MP4 (No Watermark)', url: ml.videoUrl, filename: `AllSnap_Snap_${Date.now()}.mp4`, style: 'dl-primary', icon: 'fa-solid fa-circle-down' }];
        if (ml.imageUrl) buttons.push({ label: 'Download Cover Thumbnail (JPG)', url: ml.imageUrl, filename: `AllSnap_Snap_Thumb_${Date.now()}.jpg`, style: 'dl-audio', icon: 'fa-solid fa-image' });
        return {
          platformLabel: 'Snapchat',
          platformIcon: 'fa-brands fa-snapchat',
          author: ml.author || 'Snapchat Spotlight',
          handle: 'Snapchat',
          avatar: '',
          title: ml.title || 'Snapchat Video Ready (No Watermark)',
          duration: '',
          poster: ml.imageUrl || '',
          previewVideoUrl: ml.videoUrl,
          audioSyncUrl: '',
          isVertical: true,
          buttons
        };
      }

      const universalJson = await fetchJsonSafe(`https://bandaheali-apis.vercel.app/api/downloader/universal?url=${encodeURIComponent(url)}`, {}, 9000);
      if (universalJson) {
        const parsed = extractMediaFromJson(universalJson);
        if (parsed.videos.length > 0) {
          return {
            platformLabel: 'Snapchat',
            platformIcon: 'fa-brands fa-snapchat',
            author: parsed.author || 'Snapchat Spotlight',
            handle: 'Snapchat',
            avatar: '',
            title: parsed.title || 'Snapchat Video Ready',
            duration: '',
            poster: parsed.thumb || '',
            previewVideoUrl: parsed.videos[0],
            audioSyncUrl: '',
            isVertical: true,
            buttons: [{ label: 'Download HD MP4 (No Watermark)', url: parsed.videos[0], filename: `AllSnap_Snap_${Date.now()}.mp4`, style: 'dl-primary', icon: 'fa-solid fa-circle-down' }]
          };
        }
      }

      const fdownJson = await fetchJsonSafe('https://fdown.isuru.eu.org/download', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ url, quality: 'best' })
      }, 9000);
      if (fdownJson?.status === 'success' && fdownJson?.download_url) {
        return {
          platformLabel: 'Snapchat',
          platformIcon: 'fa-brands fa-snapchat',
          author: fdownJson.video_info?.uploader || 'Snapchat Spotlight',
          handle: 'Snapchat',
          avatar: '',
          title: fdownJson.video_info?.title || 'Snapchat Video Ready',
          duration: formatDuration(fdownJson.video_info?.duration),
          poster: fdownJson.video_info?.thumbnail || '',
          previewVideoUrl: fdownJson.download_url,
          audioSyncUrl: '',
          isVertical: true,
          buttons: [{ label: 'Download HD MP4 (No Watermark)', url: fdownJson.download_url, filename: `AllSnap_Snap_${Date.now()}.mp4`, style: 'dl-primary', icon: 'fa-solid fa-circle-down' }]
        };
      }

      const html = await fetchTextViaSafeProxies(url);
      if (html) {
        const doc = new DOMParser().parseFromString(html, 'text/html');
        const videos = [];
        const images = [];
        let title = doc.querySelector('meta[property="og:description"]')?.content || doc.querySelector('meta[property="og:title"]')?.content || '';
        let author = '';

        const ogVideo =
          doc.querySelector('meta[property="og:video"]')?.content ||
          doc.querySelector('meta[property="og:video:secure_url"]')?.content ||
          doc.querySelector('meta[name="twitter:player:stream"]')?.content ||
          doc.querySelector('video source')?.getAttribute('src') ||
          doc.querySelector('video')?.getAttribute('src');
        if (ogVideo) videos.push(ogVideo);

        const ogImg = doc.querySelector('meta[property="og:image"]')?.content;
        if (ogImg) images.push(ogImg);

        doc.querySelectorAll('script[type="application/ld+json"], #__NEXT_DATA__').forEach((sc) => {
          try {
            const found = findSnapMedia(JSON.parse(sc.textContent));
            videos.push(...found.videos);
            images.push(...found.images);
            if (!title) title = found.title;
            if (!author) author = found.author;
          } catch {}
        });

        const cdnMatches = html.match(/https:\/\/[a-zA-Z0-9.-]*sc-cdn\.net\/[^"'\s<>\\]+/g) || [];
        cdnMatches.forEach((raw) => {
          const c = cleanEscapedUrl(raw);
          if ((c.includes('/d/') || c.includes('.mp4')) && !/\.(jpg|jpeg|png|webp|css|js)/i.test(c)) {
            videos.push(c);
          }
        });

        const uniqueVids = [...new Set(videos)].filter((v) => v.startsWith('http'));
        if (uniqueVids.length > 0) {
          const buttons = uniqueVids.slice(0, 2).map((v, i) => ({
            label: i === 0 ? 'Download HD MP4 (No Watermark)' : 'Download Mirror MP4',
            url: v,
            filename: `AllSnap_Snap_${Date.now()}_${i + 1}.mp4`,
            style: i === 0 ? 'dl-primary' : 'dl-secondary',
            icon: 'fa-solid fa-circle-down'
          }));
          if (images[0]) {
            buttons.push({ label: 'Download Cover Thumbnail (JPG)', url: images[0], filename: `AllSnap_Snap_Thumb_${Date.now()}.jpg`, style: 'dl-audio', icon: 'fa-solid fa-image' });
          }
          return {
            platformLabel: 'Snapchat',
            platformIcon: 'fa-brands fa-snapchat',
            author: author || 'Snapchat Spotlight',
            handle: 'Snapchat',
            avatar: '',
            title: title || 'Snapchat Video',
            duration: '',
            poster: images[0] || '',
            previewVideoUrl: uniqueVids[0],
            audioSyncUrl: '',
            isVertical: true,
            buttons
          };
        }
      }

      throw new Error('Snapchat video could not be extracted. Ensure it is a public Spotlight or Story link.');
    }

    // ==========================================
    // 5. YOUTUBE EXTRACTOR
    // ==========================================
    function extractYouTubeId(url) {
      try {
        const u = new URL(url);
        if (u.hostname.includes('youtu.be')) return u.pathname.replace('/', '').split('/')[0];
        if (u.pathname.includes('/shorts/')) return u.pathname.split('/shorts/')[1].split('/')[0];
        if (u.pathname.includes('/embed/')) return u.pathname.split('/embed/')[1].split('/')[0];
        if (u.pathname.includes('/live/')) return u.pathname.split('/live/')[1].split('/')[0];
        return u.searchParams.get('v') || '';
      } catch {
        return '';
      }
    }

    function pickYtUrl(json) {
      const cands = [
        json?.url, json?.downloadUrl, json?.download_url, json?.dl, json?.link,
        json?.data?.url, json?.data?.dl, json?.data?.downloadUrl, json?.data?.download_url, json?.data?.link,
        json?.result?.url, json?.result?.download, json?.result?.download_url, json?.result?.link
      ];
      for (const c of cands) {
        if (typeof c === 'string' && c.startsWith('http')) return c;
      }
      const list = json?.medias || json?.data?.medias || json?.formats || json?.data?.formats;
      if (Array.isArray(list)) {
        const found = list.find((it) => typeof it?.url === 'string' && it.url.startsWith('http'));
        if (found) return found.url;
      }
      return '';
    }

    async function fetchFromYtEndpoints(endpoints) {
      for (const ep of endpoints) {
        const json = await fetchJsonSafe(ep, {}, 10000);
        if (!json) continue;
        const u = pickYtUrl(json);
        if (u) return u;
      }
      return '';
    }

    async function fetchYouTube(url) {
      const videoId = extractYouTubeId(url);
      if (!videoId) throw new Error('Invalid YouTube URL.');

      const canonicalUrl = `https://www.youtube.com/watch?v=${videoId}`;
      const isShorts = url.includes('/shorts/');

      const metaPromise = fetchJsonSafe(`https://www.youtube.com/oembed?url=${encodeURIComponent(canonicalUrl)}&format=json`, {}, 6000);

      const mp4Endpoints = [
        `https://bandaheali-apis.vercel.app/api/downloader/ytmp4?url=${encodeURIComponent(canonicalUrl)}`,
        `https://api.siputzx.my.id/api/d/ytmp4?url=${encodeURIComponent(canonicalUrl)}`,
        `https://api.ryzumi.net/api/downloader/ytmp4?url=${encodeURIComponent(canonicalUrl)}`,
        `https://api.vreden.my.id/api/v1/download/youtube/video?url=${encodeURIComponent(canonicalUrl)}`
      ];
      const mp3Endpoints = [
        `https://bandaheali-apis.vercel.app/api/downloader/ytmp3?url=${encodeURIComponent(canonicalUrl)}`,
        `https://api.siputzx.my.id/api/d/ytmp3?url=${encodeURIComponent(canonicalUrl)}`,
        `https://api.ryzumi.net/api/downloader/ytmp3?url=${encodeURIComponent(canonicalUrl)}`,
        `https://api.vreden.my.id/api/v1/download/youtube/audio?url=${encodeURIComponent(canonicalUrl)}`
      ];

      let [meta, mp4Url, mp3Url] = await Promise.all([
        metaPromise,
        fetchFromYtEndpoints(mp4Endpoints),
        fetchFromYtEndpoints(mp3Endpoints)
      ]);

      if (!mp4Url || !mp3Url) {
        const [snMp4, snMp3] = await Promise.all([
          mp4Url ? Promise.resolve(null) : fetchSaveNowJob(canonicalUrl, '720'),
          mp3Url ? Promise.resolve(null) : fetchSaveNowJob(canonicalUrl, 'mp3')
        ]);
        if (snMp4?.url) mp4Url = snMp4.url;
        if (snMp3?.url) mp3Url = snMp3.url;
      }

      if (!mp4Url && !mp3Url) {
        throw new Error('Could not fetch download links for this YouTube video right now. Please try again in a moment.');
      }

      const safeTitle = (meta?.title || 'YouTube Video').trim();
      const fileSlug = safeTitle.replace(/[^\w\s-]/g, '').trim().replace(/\s+/g, '_') || 'AllSnap_YT';
      const thumbUrl = meta?.thumbnail_url || `https://i.ytimg.com/vi/${videoId}/hqdefault.jpg`;

      const buttons = [];
      if (mp4Url) buttons.push({ label: 'Download HD MP4 (With Audio)', url: mp4Url, filename: `${fileSlug}.mp4`, style: 'dl-primary', icon: 'fa-solid fa-circle-down' });
      if (mp3Url) buttons.push({ label: 'Download Audio Only (MP3)', url: mp3Url, filename: `${fileSlug}.mp3`, style: 'dl-audio', icon: 'fa-solid fa-music' });
      if (thumbUrl) buttons.push({ label: 'Download Thumbnail (JPG)', url: thumbUrl, filename: `${fileSlug}_thumb.jpg`, style: 'dl-audio', icon: 'fa-solid fa-image' });

      return {
        platformLabel: isShorts ? 'YouTube Shorts' : 'YouTube',
        platformIcon: 'fa-brands fa-youtube',
        author: meta?.author_name || 'YouTube Creator',
        handle: isShorts ? 'YouTube Shorts' : 'YouTube Video',
        avatar: '',
        title: safeTitle,
        duration: '',
        poster: thumbUrl,
        previewVideoUrl: mp4Url,
        youtubeId: videoId,
        audioSyncUrl: '',
        isVertical: isShorts,
        buttons
      };
    }

    // ==========================================
    // STREAMING DOWNLOAD WITH REAL-TIME % & MB
    // ==========================================
    async function triggerDownload(url, filename, btn) {
      if (!requireRegisteredUser()) return;
      if (!url) return;

      const bar = btn.querySelector('.dl-progress-bar');
      const content = btn.querySelector('.dl-btn-content');
      const originalHTML = content.innerHTML;

      btn.disabled = true;
      bar.style.width = '0%';
      content.innerHTML = '<i class="fa-solid fa-spinner fa-spin"></i> Starting...';

      try {
        const res = await fetch(url);
        if (!res.ok) throw new Error('Network error');

        const contentLength = Number(res.headers.get('content-length')) || 0;
        let blob;

        if (res.body && res.body.getReader) {
          const reader = res.body.getReader();
          const chunks = [];
          let received = 0;

          while (true) {
            const { done, value } = await reader.read();
            if (done) break;
            chunks.push(value);
            received += value.length;

            const mb = (received / (1024 * 1024)).toFixed(1);
            if (contentLength > 0) {
              const pct = Math.min(100, Math.round((received / contentLength) * 100));
              bar.style.width = pct + '%';
              content.innerHTML = `<i class="fa-solid fa-spinner fa-spin"></i> Downloading ${pct}% (${mb} MB)`;
            } else {
              bar.style.width = '60%';
              content.innerHTML = `<i class="fa-solid fa-spinner fa-spin"></i> Downloading ${mb} MB...`;
            }
          }
          blob = new Blob(chunks);
        } else {
          blob = await res.blob();
        }

        bar.style.width = '100%';
        const blobUrl = URL.createObjectURL(blob);
        const a = document.createElement('a');
        a.href = blobUrl;
        a.download = filename;
        document.body.appendChild(a);
        a.click();
        a.remove();

        showToast('Download complete!', 'fa-solid fa-circle-check');
        setTimeout(() => URL.revokeObjectURL(blobUrl), 5000);
      } catch {
        window.open(url, '_blank');
        showToast('Opened direct download in new tab!', 'fa-solid fa-arrow-up-right-from-square');
      } finally {
        setTimeout(() => {
          btn.disabled = false;
          bar.style.width = '0%';
          content.innerHTML = originalHTML;
        }, 500);
      }
    }

    // ==========================================
    // FORM SUBMISSION & RENDER RESULT PAGE
    // ==========================================
    downloadForm.addEventListener('submit', async (e) => {
      e.preventDefault();
      errorMsg.innerHTML = '';
      suggestionsBox.classList.remove('open');

      // Block video fetching & downloading if user is not registered / logged in
      if (!requireRegisteredUser()) return;

      let rawUrl = videoUrlInput.value.trim();
      if (rawUrl && !rawUrl.startsWith('http://') && !rawUrl.startsWith('https://')) {
        rawUrl = 'https://' + rawUrl;
        videoUrlInput.value = rawUrl;
      }

      const platform = detectPlatform(rawUrl);

      if (!rawUrl || !platform) {
        errorMsg.innerHTML = '<i class="fa-solid fa-circle-exclamation"></i> Please paste a valid TikTok, Facebook, Instagram, Snapchat, or YouTube link!';
        return;
      }

      highlightPlatformPill(platform);
      const labelMap = {
        tiktok: 'TikTok',
        facebook: 'Facebook',
        instagram: 'Instagram',
        snapchat: 'Snapchat',
        youtube: 'YouTube'
      };

      loadingText.textContent = `Fetching ${labelMap[platform]} HD video...`;
      loadingSub.textContent = 'Extracting clean No-Watermark stream & original audio...';
      loadingScreen.classList.add('active');
      const startTime = Date.now();

      try {
        let data;
        if (platform === 'tiktok') data = await fetchTikTok(rawUrl);
        else if (platform === 'facebook') data = await fetchFacebook(rawUrl);
        else if (platform === 'instagram') data = await fetchInstagram(rawUrl);
        else if (platform === 'snapchat') data = await fetchSnapchat(rawUrl);
        else if (platform === 'youtube') data = await fetchYouTube(rawUrl);

        const elapsed = Date.now() - startTime;
        if (elapsed < 900) {
          await new Promise((r) => setTimeout(r, 900 - elapsed));
        }

        needsAudioSync = Boolean(data.audioSyncUrl);
        activeYouTubeId = data.youtubeId || '';
        mediaBox.classList.toggle('vertical', Boolean(data.isVertical));

        videoPreview.style.display = 'none';
        imagePreview.style.display = 'none';
        ytIframeFallback.style.display = 'none';
        ytIframeFallback.src = '';
        audioSync.src = '';

        videoPreview.muted = false;
        videoPreview.volume = 1;

        if (data.previewVideoUrl) {
          videoPreview.style.display = 'block';
          videoPreview.poster = data.poster || '';
          videoPreview.src = data.previewVideoUrl;
          if (data.audioSyncUrl) audioSync.src = data.audioSyncUrl;
        } else if (data.previewImageUrl) {
          imagePreview.style.display = 'block';
          imagePreview.src = data.previewImageUrl;
        } else if (data.youtubeId) {
          ytIframeFallback.style.display = 'block';
          ytIframeFallback.src = `https://www.youtube.com/embed/${data.youtubeId}`;
        }

        detectedPlatformBadge.innerHTML = `<i class="${data.platformIcon}"></i> <span>${data.platformLabel}</span>`;
        if (data.duration) {
          videoDuration.textContent = data.duration;
          durationBadge.style.display = 'inline-flex';
        } else {
          durationBadge.style.display = 'none';
        }

        if (data.avatar) {
          authorAvatar.src = data.avatar;
          authorAvatar.style.display = 'block';
          authorFallbackIcon.style.display = 'none';
        } else {
          authorAvatar.style.display = 'none';
          authorFallbackIcon.style.display = 'grid';
        }

        authorName.textContent = data.author;
        authorHandle.textContent = data.handle;
        videoTitle.textContent = data.title;

        activeShareData = {
          title: data.title,
          url: rawUrl,
          directUrl: data.previewVideoUrl || data.previewImageUrl || data.buttons[0]?.url || ''
        };

        saveHistoryItem({
          sourceUrl: rawUrl,
          platformLabel: data.platformLabel,
          platformIcon: data.platformIcon,
          title: data.title,
          author: data.author,
          poster: data.poster || data.previewImageUrl || ''
        });

        downloadActions.innerHTML = '';
        data.buttons.forEach((b) => {
          const btn = document.createElement('button');
          btn.className = `dl-btn ${b.style}`;
          btn.innerHTML = `
            <span class="dl-progress-bar"></span>
            <span class="dl-btn-content"><i class="${b.icon}"></i> ${b.label}</span>
          `;
          btn.addEventListener('click', () => triggerDownload(b.url, b.filename, btn));
          downloadActions.appendChild(btn);
        });

        hasLoadedMedia = true;
        loadingScreen.classList.remove('active');
        openPage('result');
      } catch (err) {
        loadingScreen.classList.remove('active');
        errorMsg.innerHTML = `<i class="fa-solid fa-circle-exclamation"></i> Error: ${err.message || 'Failed to fetch video. Please ensure the link is public.'}`;
      }
    });
  </script>
</body>
</html>
