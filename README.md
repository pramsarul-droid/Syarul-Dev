<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Petualangan Dunia Matematika Kelas 6 SD - Syarul Permono</title>
    <!-- 100% INLINE CSS MANDIRI (ANTI LAYAR PUTIH & TANPA CDN EKSTERNAL) -->
    <style>
        :root {
            --sky-top: #7dd3fc;
            --sky-mid: #e0f2fe;
            --sky-bot: #f0fdf4;
            --ink-dark: #1e1b4b;
            --ink-body: #334155;
            --primary: #4f46e5;
            --primary-dark: #312e81;
            --card-bg: rgba(255, 255, 255, 0.9);
            --radius-xl: 28px;
            --radius-lg: 20px;
            --radius-md: 16px;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            -webkit-tap-highlight-color: transparent;
        }

        html {
            scroll-behavior: smooth;
        }

        html, body {
            width: 100%;
            min-height: 100vh;
            font-family: 'Segoe UI', Roboto, 'Trebuchet MS', Arial, sans-serif;
            color: var(--ink-body);
            background:
                radial-gradient(circle at 12% 18%, rgba(165, 180, 252, 0.45) 0%, transparent 42%),
                radial-gradient(circle at 88% 24%, rgba(125, 211, 252, 0.55) 0%, transparent 45%),
                radial-gradient(circle at 78% 82%, rgba(167, 243, 208, 0.5) 0%, transparent 48%),
                linear-gradient(180deg, var(--sky-top) 0%, var(--sky-mid) 36%, var(--sky-bot) 100%);
            overflow-x: hidden;
            line-height: 1.5;
        }

        /* Indikator Progres Geser (Top Scroll Progress Bar Pelangi) */
        .scroll-progress-bar {
            position: fixed;
            top: 0;
            left: 0;
            width: 0%;
            height: 5px;
            background: linear-gradient(90deg, #f43f5e, #facc15, #34d399, #38bdf8, #818cf8);
            z-index: 9999;
            border-radius: 0 999px 999px 0;
            box-shadow: 0 2px 10px rgba(79, 70, 229, 0.45);
            transition: width 0.08s ease-out;
            pointer-events: none;
        }

        /* Ornamen Langit & Gelembung Parallax Ramah Anak SD */
        .sky-decor {
            position: fixed;
            inset: 0;
            pointer-events: none;
            z-index: 0;
            overflow: hidden;
        }

        .sun-orb {
            position: absolute;
            top: 20px;
            right: 24px;
            width: 78px;
            height: 78px;
            border-radius: 50%;
            background: radial-gradient(circle, #fef9c3 25%, #facc15 78%);
            box-shadow: 0 0 42px rgba(250, 204, 21, 0.78), inset -6px -6px 14px rgba(234, 88, 12, 0.25);
            will-change: transform;
        }

        .parallax-bubble {
            position: absolute;
            border-radius: 50%;
            background: radial-gradient(circle at 30% 30%, rgba(255, 255, 255, 0.85), rgba(186, 230, 253, 0.22));
            border: 2px solid rgba(255, 255, 255, 0.65);
            box-shadow: inset 0 4px 10px rgba(255, 255, 255, 0.8);
            will-change: transform;
        }
        .bubble-a { width: 90px; height: 90px; top: 22%; left: 4%; }
        .bubble-b { width: 64px; height: 64px; top: 54%; right: 6%; }
        .bubble-c { width: 110px; height: 110px; top: 75%; left: 8%; }

        .cloud {
            position: absolute;
            background: rgba(255, 255, 255, 0.82);
            border-radius: 999px;
            box-shadow: 0 8px 18px rgba(14, 116, 144, 0.08);
        }
        .cloud-1 { width: 150px; height: 42px; top: 75px; left: -170px; animation: cloudDrift 48s linear infinite; }
        .cloud-2 { width: 190px; height: 48px; top: 185px; left: -210px; animation: cloudDrift 62s linear infinite 12s; }

        .hill-bottom {
            position: fixed;
            bottom: -35px;
            left: -10%;
            width: 120%;
            height: 95px;
            background: linear-gradient(180deg, #86efac 0%, #4ade80 100%);
            border-top: 4px solid #22c55e;
            border-radius: 50% 50% 0 0;
            z-index: 0;
            pointer-events: none;
            box-shadow: inset 0 8px 16px rgba(255, 255, 255, 0.55);
        }

        @keyframes cloudDrift {
            from { transform: translateX(0); }
            to { transform: translateX(calc(100vw + 340px)); }
        }

        /* =========================================================
           ANIMASI SAAT MENGGESER HALAMAN (SCROLL-REVEAL VARIATIONS)
           ========================================================= */
        .reveal-on-scroll {
            opacity: 0;
            will-change: transform, opacity;
            transition:
                opacity 0.62s cubic-bezier(0.22, 1, 0.36, 1),
                transform 0.7s cubic-bezier(0.34, 1.42, 0.64, 1);
        }
        .reveal-up { transform: translateY(34px) scale(0.97); }
        .reveal-left { transform: translateX(-36px) rotate(-1deg); }
        .reveal-right { transform: translateX(36px) rotate(1deg); }
        .reveal-zoom { transform: scale(0.89) translateY(16px); }

        .reveal-on-scroll.is-visible {
            opacity: 1;
            transform: translate3d(0, 0, 0) scale(1) rotate(0deg);
        }

        /* Kontainer Utama & Login Terpisah Penuh */
        .app-shell {
            position: relative;
            z-index: 1;
            max-width: 1080px;
            margin: 0 auto;
            padding: 14px 14px 75px 14px;
        }

        .login-screen-shell {
            position: relative;
            z-index: 1;
            max-width: 700px;
            margin: 0 auto;
            padding: 20px 14px 75px 14px;
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
        }

        .login-hero-banner {
            background: linear-gradient(135deg, #4f46e5 0%, #0284c7 60%, #0ea5e9 100%);
            color: #ffffff;
            border-radius: var(--radius-xl);
            border: 3px solid rgba(255, 255, 255, 0.72);
            padding: 22px;
            margin-bottom: 18px;
            text-align: center;
            box-shadow:
                0 14px 28px rgba(30, 58, 138, 0.25),
                inset 0 6px 14px rgba(255, 255, 255, 0.34),
                inset 0 -8px 16px rgba(30, 27, 75, 0.35);
        }

        /* Kartu Permainan Claymorphism + Frosted Glassmorphism */
        .game-card {
            background: var(--card-bg);
            backdrop-filter: blur(14px);
            -webkit-backdrop-filter: blur(14px);
            border-radius: var(--radius-xl);
            border: 2.5px solid rgba(255, 255, 255, 0.88);
            box-shadow:
                0 14px 30px rgba(14, 116, 144, 0.12),
                inset 0 5px 12px rgba(255, 255, 255, 0.92),
                inset 0 -6px 12px rgba(186, 230, 253, 0.45);
            padding: 20px;
            margin-bottom: 20px;
        }

        /* =========================================================
           TOMBOL GAME 3D BERWARNA CERAH (TIDAK PUTIH POLOS) + SHIMMER
           ========================================================= */
        .btn-toy {
            position: relative;
            overflow: hidden;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            font-family: inherit;
            font-weight: 900;
            border-radius: var(--radius-md);
            padding: 11px 16px;
            cursor: pointer;
            border: 2px solid rgba(255, 255, 255, 0.5);
            border-bottom-width: 5px;
            box-shadow: 0 6px 14px rgba(15, 23, 42, 0.14), inset 0 3px 6px rgba(255, 255, 255, 0.38);
            transition: transform 0.16s cubic-bezier(0.34, 1.56, 0.64, 1), filter 0.15s ease, box-shadow 0.15s ease;
            text-decoration: none;
            font-size: 0.92rem;
            user-select: none;
        }
        .btn-toy::after {
            content: '';
            position: absolute;
            top: 0;
            left: -120%;
            width: 65%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.48), transparent);
            transform: skewX(-22deg);
            transition: left 0.55s ease;
            pointer-events: none;
        }
        .btn-toy:hover::after { left: 140%; }
        .btn-toy:hover { filter: brightness(1.05); transform: translateY(-2px); }
        .btn-toy:active {
            transform: translateY(3px) scale(0.98);
            border-bottom-width: 2px;
        }

        /* Gradasi Tombol Aksi Utama Oranye-Emas Menyala (#FF6B35 -> #F59E0B) */
        .btn-fire-gold {
            background: linear-gradient(135deg, #FF6B35 0%, #F59E0B 100%);
            color: #ffffff;
            border-color: #fde68a;
            border-bottom-color: #b45309;
            text-shadow: 0 2px 4px rgba(124, 45, 18, 0.45);
            box-shadow: 0 8px 20px rgba(245, 158, 11, 0.42), inset 0 3px 8px rgba(255, 255, 255, 0.45);
        }

        .btn-indigo {
            background: linear-gradient(135deg, #6366f1 0%, #4338ca 100%);
            color: #ffffff;
            border-color: #a5b4fc;
            border-bottom-color: #312e81;
        }

        .btn-amber {
            background: linear-gradient(135deg, #fde047 0%, #f59e0b 100%);
            color: #451a03;
            border-color: #fef9c3;
            border-bottom-color: #b45309;
        }

        .btn-emerald {
            background: linear-gradient(135deg, #34d399 0%, #059669 100%);
            color: #ffffff;
            border-color: #a7f3d0;
            border-bottom-color: #065f46;
            text-shadow: 0 1px 3px rgba(6, 78, 59, 0.35);
        }

        .btn-rose {
            background: linear-gradient(135deg, #fb7185 0%, #e11d48 100%);
            color: #ffffff;
            border-color: #fecdd3;
            border-bottom-color: #9f1239;
        }

        .btn-sky {
            background: linear-gradient(135deg, #38bdf8 0%, #0284c7 100%);
            color: #ffffff;
            border-color: #bae6fd;
            border-bottom-color: #075985;
        }

        .btn-violet {
            background: linear-gradient(135deg, #c084fc 0%, #7c3aed 100%);
            color: #ffffff;
            border-color: #e9d5ff;
            border-bottom-color: #4c1d95;
        }

        /* Header Non-Sticky (Ikut tergulir ke atas saat scroll) */
        .main-header {
            background: rgba(255, 255, 255, 0.9);
            backdrop-filter: blur(16px);
            -webkit-backdrop-filter: blur(16px);
            border-radius: var(--radius-xl);
            border: 3px solid rgba(255, 255, 255, 0.95);
            box-shadow:
                0 12px 28px rgba(2, 132, 199, 0.14),
                inset 0 5px 12px rgba(255, 255, 255, 0.95),
                inset 0 -6px 12px rgba(125, 211, 252, 0.45);
            padding: 18px;
            margin-bottom: 20px;
        }

        .header-top {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: space-between;
            gap: 12px;
        }

        .brand-row {
            display: flex;
            align-items: center;
            gap: 12px;
            flex: 1;
            min-width: 240px;
        }

        /* Logo Brand Interaktif yang Bisa Diklik untuk Unggah Foto/Logo */
        .brand-logo-btn {
            position: relative;
            width: 64px;
            height: 64px;
            border-radius: 20px;
            background: linear-gradient(135deg, #38bdf8, #4f46e5);
            border: 3px solid #fef08a;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 5px 0 #312e81;
            flex-shrink: 0;
            cursor: pointer;
            overflow: hidden;
            transition: transform 0.18s ease;
        }
        .brand-logo-btn:hover { transform: scale(1.06); }
        .brand-logo-btn img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            display: block;
        }
        .logo-cam-badge {
            position: absolute;
            bottom: 2px;
            right: 2px;
            background: #facc15;
            color: #451a03;
            font-size: 0.65rem;
            font-weight: 900;
            padding: 1px 5px;
            border-radius: 999px;
            border: 1.5px solid #92400e;
        }

        .brand-title {
            font-size: 1.35rem;
            font-weight: 900;
            color: var(--ink-dark);
            line-height: 1.2;
        }

        .badge-pill {
            display: inline-block;
            background: linear-gradient(135deg, #fde047, #facc15);
            color: #451a03;
            font-weight: 900;
            font-size: 0.78rem;
            padding: 3px 12px;
            border-radius: 999px;
            border: 2px solid #eab308;
            margin: 4px 0;
        }

        .creator-meta {
            font-size: 0.82rem;
            color: #475569;
            font-weight: 700;
            margin-top: 2px;
        }
        .creator-meta strong { color: #4338ca; }

        /* Grid Info Siswa & Tanggal */
        .status-grid {
            display: grid;
            grid-template-columns: 1fr;
            gap: 10px;
            margin-top: 14px;
        }
        @media (min-width: 720px) {
            .status-grid { grid-template-columns: 1.15fr 0.85fr; }
        }

        .student-banner {
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 10px;
            background: linear-gradient(135deg, #fef9c3 0%, #fde68a 100%);
            border: 2.5px solid #f59e0b;
            border-radius: var(--radius-lg);
            padding: 10px 14px;
        }

        .student-info {
            display: flex;
            align-items: center;
            gap: 10px;
            min-width: 0;
        }

        .avatar-circle {
            width: 48px;
            height: 48px;
            border-radius: 50%;
            background: #ffffff;
            border: 2.5px solid #f59e0b;
            padding: 2px;
            flex-shrink: 0;
        }

        .date-banner {
            display: flex;
            align-items: center;
            gap: 12px;
            background: linear-gradient(135deg, #e0f2fe 0%, #bae6fd 100%);
            border: 2.5px solid #38bdf8;
            border-radius: var(--radius-lg);
            padding: 10px 14px;
        }

        .cal-icon-box {
            width: 44px;
            height: 44px;
            border-radius: 14px;
            background: linear-gradient(135deg, #0284c7, #1d4ed8);
            color: #fff;
            display: flex;
            align-items: center;
            justify-content: center;
            flex-shrink: 0;
        }

        /* Navigasi 4 Tab Utama */
        .nav-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 10px;
            margin-top: 14px;
            padding-top: 14px;
            border-top: 2px dashed #bae6fd;
        }
        @media (min-width: 768px) {
            .nav-grid { grid-template-columns: repeat(4, 1fr); }
        }

        .nav-tab {
            width: 100%;
            padding: 12px 10px;
            font-size: 0.88rem;
            text-align: center;
        }
        .nav-tab.active {
            background: linear-gradient(135deg, #FF6B35 0%, #F59E0B 100%);
            color: #ffffff;
            border-color: #fef08a;
            border-bottom-color: #b45309;
            transform: translateY(-2px);
        }

        /* Utilitas Tampilan Section */
        .hidden-panel { display: none !important; }

        /* Hero Section */
        .hero-box {
            background: linear-gradient(135deg, #4f46e5 0%, #0284c7 65%, #06b6d4 100%);
            color: #ffffff;
            border-radius: var(--radius-xl);
            border: 3px solid rgba(255, 255, 255, 0.72);
            padding: 24px;
            margin-bottom: 20px;
            box-shadow:
                0 14px 28px rgba(30, 58, 138, 0.24),
                inset 0 6px 14px rgba(255, 255, 255, 0.35),
                inset 0 -8px 18px rgba(30, 27, 75, 0.35);
        }
        .hero-box h2 {
            font-size: 1.5rem;
            font-weight: 900;
            margin-bottom: 8px;
            color: #fef08a;
        }
        .hero-actions {
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
            margin-top: 16px;
        }

        /* Grid 5 Pulau Materi */
        .island-grid {
            display: grid;
            grid-template-columns: 1fr;
            gap: 14px;
        }
        @media (min-width: 640px) {
            .island-grid { grid-template-columns: repeat(2, 1fr); }
        }
        @media (min-width: 960px) {
            .island-grid { grid-template-columns: repeat(3, 1fr); }
        }

        .island-card {
            background: rgba(255, 255, 255, 0.94);
            border-radius: var(--radius-lg);
            border: 2.5px solid rgba(255, 255, 255, 0.95);
            border-bottom: 6px solid #7dd3fc;
            box-shadow:
                0 10px 20px rgba(14, 116, 144, 0.1),
                inset 0 4px 10px rgba(255, 255, 255, 0.95),
                inset 0 -4px 8px rgba(224, 242, 254, 0.7);
            padding: 16px;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            gap: 12px;
            cursor: pointer;
            transform-style: preserve-3d;
            transition: transform 0.2s cubic-bezier(0.34, 1.56, 0.64, 1), border-color 0.2s ease, box-shadow 0.2s ease;
        }
        .island-card:hover {
            transform: translateY(-5px) scale(1.015);
            border-bottom-color: #f59e0b;
            box-shadow: 0 16px 28px rgba(79, 70, 229, 0.18), inset 0 4px 10px rgba(255, 255, 255, 0.95);
        }

        .island-icon-wrap {
            width: 56px;
            height: 56px;
            border-radius: 16px;
            background: #f0f9ff;
            border: 2px solid #bae6fd;
            padding: 6px;
            flex-shrink: 0;
        }

        /* Modul Detail & Simulasi */
        .module-pills {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
            margin-bottom: 16px;
        }

        .info-callout {
            background: #f0f9ff;
            border-left: 5px solid #0284c7;
            border-radius: 14px;
            padding: 14px;
            margin: 12px 0;
        }

        .command-box {
            background: #fefce8;
            border: 2px dashed #eab308;
            border-radius: 16px;
            padding: 14px;
            margin: 12px 0;
        }

        .command-list {
            margin-left: 18px;
            margin-top: 8px;
            font-size: 0.92rem;
        }
        .command-list li { margin-bottom: 6px; }

        .source-box {
            background: #f8fafc;
            border: 2px solid #e2e8f0;
            border-radius: 12px;
            padding: 10px 14px;
            font-size: 0.84rem;
            color: #475569;
            margin-top: 12px;
        }

        /* Area Simulasi Canvas */
        .sim-stage {
            background: #f8fafc;
            border: 3px solid #cbd5e1;
            border-radius: 18px;
            padding: 14px;
            margin-top: 12px;
        }
        .canvas-wrapper {
            width: 100%;
            height: 255px;
            background: #ffffff;
            border-radius: 14px;
            border: 2px solid #94a3b8;
            overflow: hidden;
            position: relative;
        }
        .canvas-wrapper canvas {
            width: 100%;
            height: 100%;
            display: block;
        }
 
