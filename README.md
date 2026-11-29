<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
  <title>ハデカジノ - オリジナルカジノ＆ボードゲーム</title>
  <style>
    /* ==========================================================================
       RESET & BASE STYLES (100% SELF-CONTAINED, ZERO EXTERNAL CSS DEPENDENCIES)
       ========================================================================== */
    *, *::before, *::after {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    :root {
      --bg-dark: #0b0f19;
      --bg-panel: #141928;
      --bg-card: #1e263d;
      --bg-card-hover: #273252;
      --border-subtle: #2e3b5e;
      --border-gold: #ffd166;
      --gold-main: #ffd166;
      --gold-dark: #e6a82e;
      --emerald-main: #06d6a0;
      --emerald-dark: #048a67;
      --danger-main: #ef476f;
      --danger-dark: #b82548;
      --info-main: #118ab2;
      --text-primary: #ffffff;
      --text-secondary: #cbd5e1;
      --text-muted: #94a3b8;
      --text-dark: #111827;
      --radius-sm: 8px;
      --radius-md: 12px;
      --radius-lg: 18px;
      --radius-xl: 24px;
    }

    html, body {
      width: 100%;
      min-height: 100vh;
      background-color: var(--bg-dark);
      background-image: radial-gradient(circle at 50% 0%, #1c2742 0%, #0b0f19 75%);
      color: var(--text-primary);
      font-family: -apple-system, BlinkMacSystemFont, "Hiragino Kaku Gothic ProN", "Hiragino Sans", "Yu Gothic", Meiryo, sans-serif;
      line-height: 1.5;
      overflow-x: hidden;
      -webkit-tap-highlight-color: transparent;
    }

    .hidden {
      display: none !important;
    }

    .screen {
      display: none !important;
      width: 100%;
      max-width: 1120px;
      margin: 0 auto;
      padding: 12px;
    }

    .screen.active {
      display: block !important;
    }

    .font-title {
      font-weight: 900;
      letter-spacing: 0.04em;
    }

    .text-gold { color: var(--gold-main); }
    .text-emerald { color: var(--emerald-main); }
    .text-danger { color: var(--danger-main); }
    .text-info { color: #38bdf8; }
    .text-muted { color: var(--text-muted); }

    /* ==========================================================================
       HEADER BAR
       ========================================================================== */
    .app-header {
      width: 100%;
      background-color: rgba(20, 25, 40, 0.96);
      border-bottom: 2px solid var(--border-subtle);
      position: sticky;
      top: 0;
      z-index: 50;
      padding: 10px 14px;
    }

    .header-inner {
      max-width: 1120px;
      margin: 0 auto;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      flex-wrap: wrap;
    }

    .brand-logo {
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .brand-badge {
      background: linear-gradient(135deg, #ffd166, #f59e0b);
      color: var(--text-dark);
      font-weight: 900;
      font-size: 13px;
      padding: 4px 10px;
      border-radius: 999px;
      box-shadow: 0 2px 8px rgba(255, 209, 102, 0.35);
    }

    .brand-title {
      font-size: 20px;
      font-weight: 900;
      color: var(--gold-main);
    }

    .header-actions {
      display: flex;
      align-items: center;
      gap: 8px;
      flex-wrap: wrap;
    }

    .direction-pill {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      background-color: var(--bg-card);
      border: 1px solid var(--border-gold);
      color: var(--gold-main);
      font-size: 12px;
      font-weight: 800;
      padding: 5px 12px;
      border-radius: 999px;
    }

    /* ==========================================================================
       BUTTONS & INPUTS
       ========================================================================== */
    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
      border: none;
      border-radius: var(--radius-md);
      font-weight: 800;
      font-size: 14px;
      padding: 10px 16px;
      cursor: pointer;
      transition: transform 0.1s ease, filter 0.15s ease, background-color 0.15s ease;
      text-align: center;
      min-height: 42px;
    }

    .btn:active:not(:disabled) {
      transform: scale(0.97);
    }

    .btn:disabled {
      opacity: 0.45;
      cursor: not-allowed;
    }

    .btn-sm {
      padding: 6px 12px;
      font-size: 12px;
      min-height: 34px;
      border-radius: var(--radius-sm);
    }

    .btn-lg {
      padding: 14px 22px;
      font-size: 16px;
      min-height: 52px;
      border-radius: var(--radius-lg);
      width: 100%;
    }

    .btn-gold {
      background: linear-gradient(135deg, #ffd166 0%, #f59e0b 100%);
      color: #111827;
      box-shadow: 0 4px 14px rgba(245, 158, 11, 0.35);
    }

    .btn-gold:hover:not(:disabled) {
      filter: brightness(1.06);
    }

    .btn-emerald {
      background: linear-gradient(135deg, #06d6a0 0%, #059669 100%);
      color: #06281e;
      box-shadow: 0 4px 14px rgba(6, 214, 160, 0.3);
    }

    .btn-danger {
      background: linear-gradient(135deg, #ef476f 0%, #dc2626 100%);
      color: #ffffff;
      box-shadow: 0 4px 14px rgba(239, 71, 111, 0.3);
    }

    .btn-info {
      background: linear-gradient(135deg, #38bdf8 0%, #0284c7 100%);
      color: #082f49;
    }

    .btn-slate {
      background-color: var(--bg-card);
      color: var(--text-primary);
      border: 1px solid var(--border-subtle);
    }

    .btn-slate:hover:not(:disabled) {
      background-color: var(--bg-card-hover);
    }

    .btn-outline-gold {
      background-color: rgba(255, 209, 102, 0.12);
      color: var(--gold-main);
      border: 1px solid var(--gold-main);
    }

    .input-field, .select-field {
      width: 100%;
      background-color: #0f1422;
      color: #ffffff;
      border: 2px solid var(--border-subtle);
      border-radius: var(--radius-md);
      padding: 10px 14px;
      font-size: 15px;
      font-weight: 700;
      outline: none;
    }

    .input-field:focus, .select-field:focus {
      border-color: var(--gold-main);
    }

    /* ==========================================================================
       PANELS & CARDS
       ========================================================================== */
    .panel {
      background-color: var(--bg-panel);
      border: 2px solid var(--border-subtle);
      border-radius: var(--radius-xl);
      padding: 18px;
      box-shadow: 0 12px 32px rgba(0, 0, 0, 0.45);
    }

    .sub-card {
      background-color: var(--bg-card);
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-lg);
      padding: 14px;
    }

    /* ==========================================================================
       SETUP SCREEN (PHASE 0)
       ========================================================================== */
    .setup-container {
      max-width: 760px;
      margin: 16px auto;
    }

    .setup-hero {
      text-align: center;
      margin-bottom: 20px;
    }

    .setup-tag {
      display: inline-block;
      background-color: rgba(255, 209, 102, 0.15);
      border: 1px solid rgba(255, 209, 102, 0.5);
      color: var(--gold-main);
      font-size: 12px;
      font-weight: 800;
      padding: 4px 12px;
      border-radius: 999px;
      margin-bottom: 8px;
    }

    .setup-hero h1 {
      font-size: 28px;
      color: var(--gold-main);
      margin-bottom: 6px;
    }

    .setup-hero p {
      font-size: 14px;
      color: var(--text-secondary);
    }

    .mode-tabs {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 8px;
      background-color: #0d111d;
      padding: 6px;
      border-radius: var(--radius-lg);
      border: 1px solid var(--border-subtle);
      margin-bottom: 18px;
    }

    .mode-tab {
      padding: 12px 10px;
      border-radius: var(--radius-md);
      border: none;
      font-size: 14px;
      font-weight: 800;
      cursor: pointer;
      background-color: transparent;
      color: var(--text-secondary);
      transition: all 0.15s ease;
    }

    .mode-tab.active {
      background-color: var(--gold-main);
      color: var(--text-dark);
      box-shadow: 0 2px 10px rgba(255, 209, 102, 0.3);
    }

    .grid-2 {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 12px;
    }

    @media (max-width: 640px) {
      .grid-2 {
        grid-template-columns: 1fr;
      }
    }

    .count-grid {
      display: grid;
      grid-template-columns: repeat(5, 1fr);
      gap: 6px;
      margin-top: 8px;
    }

    .count-btn {
      padding: 10px 4px;
      border-radius: var(--radius-sm);
      border: 1px solid var(--border-subtle);
      background-color: #0f1422;
      color: var(--text-secondary);
      font-weight: 800;
      font-size: 13px;
      cursor: pointer;
    }

    .count-btn.active {
      background-color: var(--gold-main);
      color: var(--text-dark);
      border-color: #ffffff;
    }

    .player-setup-list {
      display: flex;
      flex-direction: column;
      gap: 8px;
      margin: 16px 0;
    }

    .player-setup-row {
      display: flex;
      align-items: center;
      gap: 8px;
      background-color: var(--bg-card);
      border: 1px solid var(--border-subtle);
      padding: 10px;
      border-radius: var(--radius-md);
    }

    .player-num-badge {
      width: 32px;
      height: 32px;
      border-radius: 50%;
      background-color: var(--gold-main);
      color: var(--text-dark);
      font-weight: 900;
      font-size: 13px;
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
    }

    .rule-summary-box {
      background-color: rgba(11, 15, 25, 0.7);
      border: 1px solid rgba(255, 209, 102, 0.35);
      border-radius: var(--radius-md);
      padding: 12px 14px;
      font-size: 13px;
      color: var(--text-secondary);
      margin-bottom: 16px;
    }

    /* Online Lobby Styles */
    .status-strip {
      display: flex;
      align-items: center;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 8px;
      background-color: #0d111d;
      border: 1px solid var(--border-subtle);
      padding: 10px 14px;
      border-radius: var(--radius-md);
      font-size: 12px;
      margin-bottom: 14px;
    }

    .status-dot {
      display: inline-block;
      width: 10px;
      height: 10px;
      border-radius: 50%;
      background-color: #f59e0b;
      margin-right: 6px;
    }

    .status-dot.online { background-color: var(--emerald-main); }
    .status-dot.error { background-color: var(--danger-main); }

    .room-banner {
      display: flex;
      align-items: center;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 10px;
      background-color: var(--bg-card);
      border: 2px solid var(--gold-main);
      padding: 14px;
      border-radius: var(--radius-lg);
      margin-bottom: 14px;
    }

    .lobby-member-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
      gap: 8px;
      margin-top: 10px;
    }

    .lobby-member-item {
      display: flex;
      align-items: center;
      justify-content: space-between;
      background-color: #0f1422;
      border: 1px solid var(--border-subtle);
      padding: 10px 12px;
      border-radius: var(--radius-md);
      font-size: 13px;
    }

    .lobby-member-item.is-me {
      border-color: var(--gold-main);
      background-color: rgba(255, 209, 102, 0.1);
    }

    /* ==========================================================================
       PRE-GAME SCREEN: JANKEN & COIN TOSS (PHASE 1)
       ========================================================================== */
    .pregame-container {
      max-width: 720px;
      margin: 16px auto;
      text-align: center;
    }

    .janken-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(140px, 1fr));
      gap: 10px;
      margin: 18px 0;
    }

    .janken-card {
      background-color: var(--bg-card);
      border: 2px solid var(--border-gold);
      border-radius: var(--radius-lg);
      padding: 14px 10px;
    }

    .janken-card.eliminated {
      border-color: var(--border-subtle);
      opacity: 0.45;
    }

    .janken-hands-row {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 10px;
      max-width: 420px;
      margin: 12px auto 0;
    }

    .hand-btn {
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 4px;
      padding: 14px 8px;
      border-radius: var(--radius-lg);
      border: 2px solid rgba(255, 255, 255, 0.2);
      font-weight: 900;
      font-size: 14px;
      cursor: pointer;
    }

    .hand-rock { background-color: #e11d48; color: #ffffff; }
    .hand-scissors { background-color: #f59e0b; color: #111827; }
    .hand-paper { background-color: #0284c7; color: #ffffff; }

    /* Coin Toss Animation */
    .coin-stage {
      margin: 22px auto;
      perspective: 800px;
      width: 130px;
      height: 130px;
    }

    .coin-disc {
      width: 130px;
      height: 130px;
      border-radius: 50%;
      position: relative;
      transform-style: preserve-3d;
      transition: transform 1.4s cubic-bezier(0.22, 1, 0.36, 1);
      box-shadow: 0 10px 25px rgba(0, 0, 0, 0.6);
    }

    .coin-face {
      position: absolute;
      inset: 0;
      border-radius: 50%;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      backface-visibility: hidden;
      border: 6px solid #fff3b0;
      font-weight: 900;
    }

    .coin-heads {
      background: radial-gradient(circle at 30% 30%, #ffe66d, #d97706);
      color: #111827;
    }

    .coin-tails {
      background: radial-gradient(circle at 30% 30%, #7dd3fc, #0369a1);
      color: #ffffff;
      transform: rotateY(180deg);
    }

    /* ==========================================================================
       MAIN GAMEPLAY SCREEN (PHASE 2)
       ========================================================================== */
    .players-bar {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
      gap: 10px;
      margin-bottom: 14px;
    }

    .player-status-card {
      background-color: var(--bg-panel);
      border: 2px solid var(--border-subtle);
      border-radius: var(--radius-lg);
      padding: 12px;
      transition: border-color 0.2s ease, transform 0.2s ease;
    }

    .player-status-card.current-turn {
      border-color: var(--gold-main);
      background-color: #1b243b;
      box-shadow: 0 0 18px rgba(255, 209, 102, 0.28);
    }

    .currency-chips-wrap {
      display: flex;
      flex-wrap: wrap;
      gap: 4px;
      margin-top: 6px;
    }

    .currency-chip {
      display: inline-flex;
      align-items: center;
      gap: 3px;
      font-size: 11px;
      font-weight: 800;
      padding: 2px 7px;
      border-radius: 6px;
      border: 1px solid rgba(255, 255, 255, 0.25);
    }

    .chip-1000 { background-color: #fde68a; color: #451a03; }
    .chip-500  { background-color: #e9d5ff; color: #3b0764; }
    .chip-100  { background-color: #bae6fd; color: #082f49; }
    .chip-50   { background-color: #fef08a; color: #422006; }
    .chip-10   { background-color: #fed7aa; color: #431407; }
    .chip-5    { background-color: #d9f99d; color: #1a2e05; }
    .chip-1    { background-color: #a7f3d0; color: #064e3b; }
    .chip-zero { background-color: #334155; color: #e2e8f0; }
    .chip-debt-50 { background-color: #881337; color: #ffe4e6; border-color: #fb7185; }
    .chip-debt-10 { background-color: #9f1239; color: #ffe4e6; border-color: #fda4af; }
    .chip-debt-1  { background-color: #be123c; color: #ffffff; border-color: #fecdd3; }

    /* Main 2-Column Layout */
    .game-workspace {
      display: grid;
      grid-template-columns: 7fr 5fr;
      gap: 14px;
      align-items: start;
    }

    @media (max-width: 900px) {
      .game-workspace {
        grid-template-columns: 1fr;
      }
    }

    .turn-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 8px;
      padding-bottom: 12px;
      margin-bottom: 14px;
      border-bottom: 1px solid var(--border-subtle);
    }

    .spectator-notice {
      background-color: rgba(14, 116, 144, 0.25);
      border: 1px solid #38bdf8;
      color: #bae6fd;
      padding: 10px 14px;
      border-radius: var(--radius-md);
      font-size: 13px;
      font-weight: 800;
      margin-bottom: 14px;
      display: flex;
      align-items: center;
      justify-content: space-between;
    }

    /* Dice Arena */
    .dice-arena {
      background-color: #0d121f;
      border: 2px solid var(--border-subtle);
      border-radius: var(--radius-lg);
      padding: 16px;
      min-height: 126px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      margin-bottom: 14px;
    }

    .dice-row {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: center;
      gap: 10px;
    }

    .die-box {
      width: 56px;
      height: 56px;
      border-radius: 12px;
      background-color: #ffffff;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.5);
      display: flex;
      align-items: center;
      justify-content: center;
      transition: transform 0.15s ease;
    }

    .die-box.hit {
      background-color: #fef08a;
      box-shadow: 0 0 0 4px #ffd166, 0 6px 16px rgba(255, 209, 102, 0.5);
      transform: scale(1.07);
    }

    @keyframes diceShake {
      0%, 100% { transform: rotate(0deg) scale(1); }
      25% { transform: rotate(-14deg) scale(1.08); }
      75% { transform: rotate(14deg) scale(1.08); }
    }

    .die-rolling {
      animation: diceShake 0.14s infinite;
    }

    /* Bet & Selector Controls */
    .control-block {
      background-color: var(--bg-card);
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-md);
      padding: 12px;
      margin-bottom: 12px;
    }

    .control-label {
      display: flex;
      align-items: center;
      justify-content: space-between;
      font-size: 13px;
      font-weight: 800;
      color: var(--gold-main);
      margin-bottom: 8px;
    }

    .bet-input-row {
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .quick-bet-row {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 6px;
      margin-top: 8px;
    }

    .selector-6-grid {
      display: grid;
      grid-template-columns: repeat(6, 1fr);
      gap: 6px;
    }

    .sel-pill {
      padding: 10px 4px;
      border-radius: var(--radius-sm);
      border: 1px solid var(--border-subtle);
      background-color: #0f1422;
      color: var(--text-secondary);
      font-weight: 900;
      font-size: 14px;
      cursor: pointer;
    }

    .sel-pill.selected {
      background-color: var(--gold-main);
      color: var(--text-dark);
      border-color: #ffffff;
    }

    /* Special Debt Die */
    .special-die-display {
      width: 108px;
      height: 108px;
      margin: 14px auto;
      border-radius: 20px;
      background: linear-gradient(135deg, #be123c, #4c0519);
      border: 3px solid #fda4af;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 38px;
      font-weight: 900;
      color: #ffffff;
      box-shadow: 0 8px 24px rgba(190, 18, 60, 0.5);
    }

    /* Turn Result Banner */
    .result-banner {
      margin-top: 14px;
      padding: 14px;
      border-radius: var(--radius-lg);
      background-color: #0d121f;
      border: 2px solid var(--gold-main);
      text-align: center;
    }

    /* Multiplier Matrix Table */
    .mult-table {
      width: 100%;
      border-collapse: collapse;
      font-size: 12px;
      text-align: center;
    }

    .mult-table th {
      background-color: #0d121f;
      color: var(--gold-main);
      padding: 7px 4px;
      border-bottom: 1px solid var(--border-subtle);
      font-weight: 800;
    }

    .mult-table td {
      padding: 7px 4px;
      border-bottom: 1px solid rgba(46, 59, 94, 0.5);
      color: var(--text-secondary);
      font-weight: 700;
    }

    .mult-table tr.active-row {
      background-color: rgba(255, 209, 102, 0.16);
    }

    .mult-table tr.active-row td:first-child {
      color: var(--gold-main);
      font-weight: 900;
    }

    .mult-table td.hit-cell {
      background-color: var(--gold-main);
      color: var(--text-dark);
      font-weight: 900;
      border-radius: 6px;
    }

    /* Action Log */
    .log-list {
      max-height: 210px;
      overflow-y: auto;
      display: flex;
      flex-direction: column;
      gap: 6px;
      margin-top: 8px;
    }

    .log-item {
      background-color: #0d121f;
      border: 1px solid rgba(46, 59, 94, 0.6);
      padding: 7px 10px;
      border-radius: var(--radius-sm);
      font-size: 12px;
      color: var(--text-secondary);
    }

    /* ==========================================================================
       MODALS & OVERLAYS (STRICT HIDDEN CONTROL)
       ========================================================================== */
    .modal-backdrop {
      display: none !important;
      position: fixed;
      inset: 0;
      background-color: rgba(5, 8, 15, 0.85);
      z-index: 100;
      padding: 16px;
      align-items: center;
      justify-content: center;
      overflow-y: auto;
    }

    .modal-backdrop.open {
      display: flex !important;
    }

    .modal-box {
      background-color: var(--bg-panel);
      border: 2px solid var(--gold-main);
      border-radius: var(--radius-xl);
      max-width: 560px;
      width: 100%;
      padding: 20px;
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.75);
      max-height: 88vh;
      overflow-y: auto;
    }

    .tokuseirei-box {
      background: linear-gradient(145deg, #450a0a, #1e1b4b);
      border: 4px solid var(--gold-main);
      border-radius: var(--radius-xl);
      max-width: 500px;
      width: 100%;
      padding: 26px 20px;
      text-align: center;
      box-shadow: 0 0 60px rgba(255, 209, 102, 0.5);
    }
  </style>
</head>
<body>

  <!-- ======================================================================
       HEADER
       ====================================================================== -->
  <header class="app-header">
    <div class="header-inner">
      <div class="brand-logo">
        <span class="brand-badge">🎰 HADE CASINO</span>
        <span class="brand-title">ハデカジノ</span>
      </div>

      <div class="header-actions">
        <div id="headerDirectionBadge" class="direction-pill hidden">
          <span id="headerDirectionIcon">↻</span>
          <span id="headerDirectionText">時計回り</span>
        </div>
        <button type="button" class="btn btn-sm btn-outline-gold" onclick="openRulesModal()">
          📜 ルール・倍率表
        </button>
        <button type="button" class="btn btn-sm btn-slate" onclick="confirmReturnToTitle()">
          🏠 タイトルへ
        </button>
      </div>
    </div>
  </header>

  <!-- ======================================================================
       PHASE 0: TITLE & SETUP SCREEN
       ====================================================================== -->
  <main id="setupScreen" class="screen active">
    <div class="panel setup-container">
      <div class="setup-hero">
        <span class="setup-tag">オリジナルカジノ＆ボードゲーム完全再現</span>
        <h1 class="font-title">〜ハデカジノルール〜</h1>
        <p>
          最初は全員「3でけコイン」からスタート！<br>
          サイコロの個数と数字を宣言して倍率を跳ね上げろ！全員50借金超えで「徳政令」発動！？
        </p>
      </div>

      <!-- Mode Switcher -->
      <div class="mode-tabs">
        <button type="button" id="tabModeOffline" class="mode-tab active" onclick="switchSetupMode('offline')">
          📱 オフライン対戦（1台・CPU）
        </button>
        <button type="button" id="tabModeOnline" class="mode-tab" onclick="switchSetupMode('online')">
          🌐 合言葉でオンライン対戦
        </button>
      </div>

      <!-- ==================== OFFLINE SETUP PANEL ==================== -->
      <div id="offlineSetupPanel">
        <div class="grid-2">
          <div class="sub-card">
            <div style="font-size: 13px; font-weight: 800; color: var(--gold-main);">
              👥 参加人数（2〜6人）
            </div>
            <div class="count-grid" id="playerCountButtons">
              <button type="button" class="count-btn" data-count="2" onclick="setPlayerCount(2)">2人</button>
              <button type="button" class="count-btn active" data-count="3" onclick="setPlayerCount(3)">3人</button>
              <button type="button" class="count-btn" data-count="4" onclick="setPlayerCount(4)">4人</button>
              <button type="button" class="count-btn" data-count="5" onclick="setPlayerCount(5)">5人</button>
              <button type="button" class="count-btn" data-count="6" onclick="setPlayerCount(6)">6人</button>
            </div>
          </div>

          <div class="sub-card">
            <label for="goalSelect" style="display: block; font-size: 13px; font-weight: 800; color: var(--gold-main); margin-bottom: 8px;">
              🏆 優勝目標（到達で即勝利）
            </label>
            <select id="goalSelect" class="select-field">
              <option value="100">100でけ札 達成（サクッと短時間）</option>
              <option value="500" selected>500でけ札 達成（おすすめ標準）</option>
              <option value="1000">1000でけ札 達成（ハデカジノ制覇！）</option>
              <option value="0">エンドレス（手動で集計終了）</option>
            </select>
          </div>
        </div>

        <div id="playerSetupList" class="player-setup-list">
          <!-- Populated by JS -->
        </div>

        <div class="rule-summary-box">
          <div style="font-weight: 800; color: var(--gold-main); margin-bottom: 4px;">💡 開始前ルールの流れ</div>
          <div>① 参加者全員で<strong>じゃんけん</strong>を行い、勝者1人を決めます。</div>
          <div>② 勝者が<strong>裏表コイン</strong>を投げ、<strong>「表」なら時計回り</strong>、<strong>「裏」なら反時計回り</strong>で開始します。</div>
        </div>

        <button type="button" class="btn btn-lg btn-gold" onclick="startOfflinePreGame()">
          🎲 ハデカジノを開幕する！
        </button>
      </div>

      <!-- ==================== ONLINE SETUP PANEL ==================== -->
      <div id="onlineSetupPanel" class="hidden">
        <div class="status-strip">
          <div>
            <span id="onlineAuthDot" class="status-dot"></span>
            <strong id="onlineAuthStatusText">オンライン接続準備中...</strong>
          </div>
          <div style="font-family: monospace; color: var(--text-muted);">
            ID: <span id="onlineMyUserIdDisplay" class="text-gold">---</span>
          </div>
        </div>

        <!-- Join Form -->
        <div id="onlineJoinForm">
          <div class="grid-2" style="margin-bottom: 14px;">
            <div class="sub-card">
              <label for="onlinePlayerNameInput" style="display: block; font-size: 13px; font-weight: 800; color: var(--gold-main); margin-bottom: 6px;">
                あなたのプレイヤー名
              </label>
              <input type="text" id="onlinePlayerNameInput" class="input-field" maxlength="10" placeholder="例：はでけけ">
            </div>

            <div class="sub-card">
              <div style="display: flex; align-items: center; justify-content: space-between; margin-bottom: 6px;">
                <label for="onlineRoomCodeInput" style="font-size: 13px; font-weight: 800; color: var(--gold-main);">
                  合言葉（ルームID）
                </label>
                <button type="button" class="btn btn-sm btn-outline-gold" onclick="generateRandomRoomCode()">
                  🎲 自動生成
                </button>
              </div>
              <input type="text" id="onlineRoomCodeInput" class="input-field" maxlength="20" placeholder="例：7777 や ハデカジノ" style="color: var(--gold-main);">
            </div>
          </div>

          <button type="button" id="joinOnlineRoomBtn" class="btn btn-lg btn-gold" onclick="joinOnlineRoom()">
            🚪 合言葉でルームを作成／入室する
          </button>
          <p style="text-align: center; font-size: 12px; color: var(--text-muted); margin-top: 10px;">
            ※同じ「合言葉」を入力すると同じテーブル（2〜6人）にリアルタイムで集まります。
          </p>
        </div>

        <!-- Active Lobby -->
        <div id="onlineLobbyBox" class="hidden">
          <div class="room-banner">
            <div>
              <div style="font-size: 11px; color: var(--text-muted); font-weight: 800;">現在の合言葉（ルームID）</div>
              <div style="display: flex; align-items: center; gap: 8px; margin-top: 2px;">
                <span id="lobbyRoomCodeText" style="font-size: 22px; font-weight: 900; color: var(--gold-main); letter-spacing: 0.06em;">----</span>
                <button type="button" class="btn btn-sm btn-slate" onclick="copyRoomCodeToClipboard()">📋 コピー</button>
              </div>
              <div id="copyFeedbackText" class="hidden" style="font-size: 11px; color: var(--emerald-main); margin-top: 2px;">
                合言葉をクリップボードにコピーしました！
              </div>
            </div>

            <button type="button" class="btn btn-sm btn-danger" onclick="leaveOnlineRoom()">
              退室する
            </button>
          </div>

          <div class="sub-card" style="margin-bottom: 14px;">
            <div style="display: flex; align-items: center; justify-content: space-between;">
              <strong style="font-size: 14px; color: var(--gold-main);">
                👥 参加者リスト（<span id="lobbyMemberCount">1</span> / 6人）
              </strong>
              <button type="button" id="lobbyAddCpuBtn" class="btn btn-sm btn-info hidden" onclick="addCpuToOnlineLobby()">
                🤖 CPUを追加
              </button>
            </div>
            <div id="lobbyMembersList" class="lobby-member-grid">
              <!-- Populated dynamically -->
            </div>
          </div>

          <div id="lobbyHostControls" class="hidden sub-card">
            <label for="onlineGoalSelect" style="display: block; font-size: 13px; font-weight: 800; color: var(--gold-main); margin-bottom: 6px;">
              🏆 優勝目標（ホスト設定）
            </label>
            <select id="onlineGoalSelect" class="select-field" style="margin-bottom: 12px;" onchange="updateOnlineRoomGoal()">
              <option value="100">100でけ札 達成（サクッと短時間）</option>
              <option value="500" selected>500でけ札 達成（おすすめ標準）</option>
              <option value="1000">1000でけ札 達成（ハデカジノ制覇！）</option>
              <option value="0">エンドレス（手動で集計終了）</option>
            </select>
            <button type="button" id="startOnlineGameBtn" class="btn btn-lg btn-gold" onclick="hostStartOnlineGame()">
              🎲 全員でハデカジノを開始する！
            </button>
          </div>

          <div id="lobbyGuestWaiting" class="hidden sub-card" style="text-align: center;">
            <p style="font-weight: 800; color: var(--gold-main);">⏳ ホストがゲームを開始するのを待っています...</p>
            <p style="font-size: 12px; color: var(--text-muted); margin-top: 4px;">2人以上揃うとホストが開始できます（CPU追加も可）</p>
          </div>
        </div>
      </div>
    </div>
  </main>

  <!-- ======================================================================
       PHASE 1: PRE-GAME SCREEN (JANKEN & COIN TOSS)
       ====================================================================== -->
  <section id="preGameScreen" class="screen">
    <div class="panel pregame-container">
      <span class="setup-tag">〜開始前ルール〜</span>

      <!-- Step 1A: Janken -->
      <div id="jankenStage">
        <h2 class="font-title" style="font-size: 24px; color: var(--gold-main); margin-bottom: 6px;">
          参加者全員でじゃんけん！
        </h2>
        <p style="font-size: 14px; color: var(--text-secondary);">
          勝者1人が決まるまでじゃんけんを行います（勝った人が裏表コインを投げます）。
        </p>

        <div id="jankenPlayersGrid" class="janken-grid">
          <!-- Populated dynamically -->
        </div>

        <div id="jankenControls" class="sub-card" style="max-width: 440px; margin: 0 auto;">
          <p id="jankenPromptLabel" style="font-weight: 800; color: var(--gold-main); font-size: 14px;">
            プレイヤー1の手を選んでください
          </p>
          <div class="janken-hands-row">
            <button type="button" class="hand-btn hand-rock" onclick="selectJankenHand('rock')">
              <span style="font-size: 28px;">✊</span>
              <span>グー</span>
            </button>
            <button type="button" class="hand-btn hand-scissors" onclick="selectJankenHand('scissors')">
              <span style="font-size: 28px;">✌️</span>
              <span>チョキ</span>
            </button>
            <button type="button" class="hand-btn hand-paper" onclick="selectJankenHand('paper')">
              <span style="font-size: 28px;">🖐️</span>
              <span>パー</span>
            </button>
          </div>
        </div>

        <div id="jankenOnlineWaiting" class="hidden sub-card" style="max-width: 440px; margin: 0 auto;">
          <p id="jankenOnlineWaitingText" style="font-weight: 800; color: var(--gold-main);">
            他のプレイヤーが手を選ぶのを待っています...
          </p>
        </div>

        <div id="jankenResultBox" class="hidden" style="margin-top: 16px;">
          <p id="jankenResultText" style="font-size: 18px; font-weight: 900; color: var(--gold-main); margin-bottom: 12px;"></p>
          <button type="button" id="jankenNextBtn" class="btn btn-gold">次へ進む ➔</button>
          <p id="jankenHostWaitNote" class="hidden" style="font-size: 12px; color: var(--text-muted); margin-top: 8px;">
            ※ホストが次のステップへ進めるのをお待ちください
          </p>
        </div>
      </div>

      <!-- Step 1B: Coin Toss -->
      <div id="coinTossStage" class="hidden">
        <h2 class="font-title" style="font-size: 24px; color: var(--gold-main); margin-bottom: 6px;">
          裏表コイン投げ！
        </h2>
        <p id="coinTosserText" style="font-size: 14px; color: var(--text-secondary);">
          じゃんけん勝者がコインを投げます！
        </p>

        <div class="coin-stage">
          <div id="flipCoinElement" class="coin-disc">
            <div class="coin-face coin-heads">
              <span style="font-size: 32px;">☀️</span>
              <span style="font-size: 20px;">表</span>
              <span style="font-size: 11px;">時計回り</span>
            </div>
            <div class="coin-face coin-tails">
              <span style="font-size: 32px;">🌙</span>
              <span style="font-size: 20px;">裏</span>
              <span style="font-size: 11px;">反時計回り</span>
            </div>
          </div>
        </div>

        <button type="button" id="throwCoinBtn" class="btn btn-gold" onclick="executeCoinToss()">
          🪙 コインを投げる！
        </button>

        <div id="coinResultBox" class="hidden sub-card" style="max-width: 460px; margin: 14px auto 0;">
          <h3 id="coinResultTitle" style="font-size: 20px; font-weight: 900; color: var(--gold-main); margin-bottom: 4px;"></h3>
          <p id="coinResultSub" style="font-size: 13px; color: var(--text-secondary); margin-bottom: 14px;"></p>
          <button type="button" id="enterMainGameBtn" class="btn btn-lg btn-emerald" onclick="enterMainGame()">
            ゲームスタート！
          </button>
        </div>
      </div>
    </div>
  </section>

  <!-- ======================================================================
       PHASE 2: MAIN GAMEPLAY SCREEN
       ====================================================================== -->
  <section id="mainGameScreen" class="screen">

    <!-- Top Players Status Bar -->
    <div id="playersStatusBar" class="players-bar">
      <!-- Populated dynamically -->
    </div>

    <!-- Main 2-Column Workspace -->
    <div class="game-workspace">

      <!-- LEFT COLUMN: ACTION & DICE ARENA -->
      <div class="panel">
        <div class="turn-header">
          <div style="display: flex; align-items: center; gap: 8px;">
            <span class="brand-badge">TURN</span>
            <h2 id="activePlayerName" style="font-size: 20px; font-weight: 900;">プレイヤー1のターン</h2>
          </div>
          <div style="text-align: right;">
            <div style="font-size: 11px; color: var(--text-muted);">現在の資産</div>
            <div id="activePlayerBalanceTop" style="font-size: 16px; font-weight: 900; color: var(--gold-main);">3 でけ</div>
          </div>
        </div>

        <!-- Online / CPU Spectator Notice -->
        <div id="onlineSpectatorBanner" class="spectator-notice hidden">
          <span id="onlineSpectatorText">〇〇さんが操作中...</span>
          <span id="onlineSpectatorTag" style="background-color: rgba(56, 189, 248, 0.2); padding: 2px 8px; border-radius: 6px; font-size: 11px;">観戦中</span>
        </div>

        <!-- MODE A: DEBT RULE CHOICE (Balance <= 0) -->
        <div id="debtChoicePanel" class="hidden">
          <div class="sub-card" style="border-color: var(--danger-main); margin-bottom: 14px;">
            <h3 style="font-size: 17px; font-weight: 900; color: var(--danger-main); margin-bottom: 6px;">
              🍉 手持ちコインがありません（借金状態）
            </h3>
            <p style="font-size: 13px; color: var(--text-secondary);">
              ルール通り「通常ルール（さらに借金して賭ける）」か「特別ルール（-4〜+6サイコロ）」か選んでください。
            </p>
          </div>

          <div class="grid-2">
            <button type="button" class="sub-card" style="text-align: left; cursor: pointer; border: 2px solid var(--gold-main);" onclick="chooseDebtMode('normal')">
              <div style="font-size: 15px; font-weight: 900; color: var(--gold-main); margin-bottom: 4px;">
                🎲 通常ルールで勝負
              </div>
              <div style="font-size: 12px; color: var(--text-secondary);">
                借金スイカを増やして掛け金を宣言し、1〜6個のサイコロで一発逆転を狙います。
              </div>
            </button>

            <button type="button" class="sub-card" style="text-align: left; cursor: pointer; border: 2px solid var(--danger-main);" onclick="chooseDebtMode('special')">
              <div style="font-size: 15px; font-weight: 900; color: #fda4af; margin-bottom: 4px;">
                ⚡ 特別ルールで勝負
              </div>
              <div style="font-size: 12px; color: var(--text-secondary);">
                <strong>-4, -5, -6, +4, +5, +6</strong> が出る特別サイコロを1個振って増減させます！
              </div>
            </button>
          </div>
        </div>

        <!-- MODE B: SPECIAL DEBT DICE (-4, -5, -6, +4, +5, +6) -->
        <div id="specialDicePanel" class="hidden" style="text-align: center;">
          <div class="sub-card" style="margin-bottom: 12px;">
            <span class="setup-tag" style="border-color: var(--danger-main); color: #fda4af;">借金時・特別ルール</span>
            <h3 style="font-size: 18px; font-weight: 900; margin-bottom: 4px;">特別サイコロを振れ！</h3>
            <p style="font-size: 12px; color: var(--text-secondary);">
              出目：<strong>-4 / -5 / -6 / +4 / +5 / +6</strong>
            </p>
            <div id="specialDieBox" class="special-die-display">
              <span id="specialDieValue">？</span>
            </div>
            <button type="button" id="rollSpecialBtn" class="btn btn-lg btn-danger" onclick="rollSpecialDice()">
              🎲 特別サイコロを振る！
            </button>
          </div>
        </div>

        <!-- MODE C: NORMAL BETTING & DICE ROLL -->
        <div id="normalTurnPanel">
          <!-- Dice Arena -->
          <div class="dice-arena">
            <div id="diceArenaContainer" class="dice-row">
              <!-- Dice SVGs rendered here -->
            </div>
            <p id="diceStatusCaption" style="font-size: 12px; color: var(--text-muted); margin-top: 10px; text-align: center;">
              賭け金・個数・宣言数字を決めてサイコロを振ろう！
            </p>
          </div>

          <!-- 1. Bet Amount -->
          <div class="control-block">
            <div class="control-label">
              <span>① 何枚のコインをかけるか宣言</span>
              <span id="betLimitHint" style="font-size: 11px; color: var(--text-muted);">最大 3 でけまで</span>
            </div>
            <div class="bet-input-row">
              <input type="number" id="betAmountInput" class="input-field" min="1" value="1" oninput="onBetInputChange()" style="font-size: 18px; color: var(--gold-main);">
              <span id="betUnitLabel" style="font-weight: 900; color: var(--gold-main); white-space: nowrap;">でけ</span>
            </div>
            <div id="quickBetButtons" class="quick-bet-row">
              <button type="button" class="btn btn-sm btn-slate" onclick="setBetAmount(1)">1枚</button>
              <button type="button" class="btn btn-sm btn-slate" onclick="setBetAmount(3)">3枚</button>
              <button type="button" class="btn btn-sm btn-slate" onclick="setBetAmount(5)">5枚</button>
              <button type="button" class="btn btn-sm btn-outline-gold" onclick="setMaxBet()">全額(MAX)</button>
            </div>
          </div>

          <!-- 2. Dice Count (1 to 6) -->
          <div class="control-block">
            <div class="control-label">
              <span>② サイコロの個数（少ないほど高倍率）</span>
              <span id="baseMultiplierHint" style="font-size: 11px; color: var(--emerald-main);">1個当たりで 四倍</span>
            </div>
            <div id="diceCountSelector" class="selector-6-grid">
              <!-- 1..6 populated by JS -->
            </div>
          </div>

          <!-- 3. Target Number (1 to 6) -->
          <div class="control-block">
            <div class="control-label">
              <span>③ 宣言する数字（どの目が出るか）</span>
              <span style="font-size: 11px; color: var(--text-muted);">出た個数で倍率UP</span>
            </div>
            <div id="targetNumberSelector" class="selector-6-grid">
              <!-- 1..6 populated by JS -->
            </div>
          </div>

          <button type="button" id="rollNormalDiceBtn" class="btn btn-lg btn-gold" onclick="rollNormalDice()">
            🎲 宣言してサイコロを振る！
          </button>
        </div>

        <!-- TURN RESULT BANNER -->
        <div id="turnResultBanner" class="result-banner hidden">
          <div id="turnResultHeadline" style="font-size: 18px; font-weight: 900; margin-bottom: 4px;"></div>
          <div id="turnResultDetail" style="font-size: 13px; color: var(--text-secondary); margin-bottom: 12px;"></div>
          <button type="button" id="nextTurnBtn" class="btn btn-emerald" style="width: 100%;" onclick="advanceToNextTurn()">
            次の人のターンへ ➔
          </button>
        </div>
      </div>

      <!-- RIGHT COLUMN: LIVE MULTIPLIER MATRIX & GAME LOG -->
      <div style="display: flex; flex-direction: column; gap: 14px;">
        <div class="panel">
          <div style="display: flex; align-items: center; justify-content: space-between; margin-bottom: 10px;">
            <h3 style="font-size: 15px; font-weight: 900; color: var(--gold-main);">
              📊 サイコロ倍率表（通常ルール）
            </h3>
            <span style="font-size: 11px; color: var(--text-muted);">行＝個数 / 列＝当たり数</span>
          </div>

          <div style="overflow-x: auto;">
            <table class="mult-table">
              <thead>
                <tr>
                  <th style="text-align: left; padding-left: 6px;">個数</th>
                  <th>1個</th>
                  <th>2個</th>
                  <th>3個</th>
                  <th>4個</th>
                  <th>5個</th>
                  <th>6個</th>
                </tr>
              </thead>
              <tbody id="liveMultiplierTableBody">
                <!-- Populated by JS -->
              </tbody>
            </table>
          </div>
        </div>

        <div class="panel">
          <div style="display: flex; align-items: center; justify-content: space-between;">
            <h3 style="font-size: 15px; font-weight: 900; color: var(--gold-main);">📜 ゲーム進行ログ</h3>
            <button type="button" class="btn btn-sm btn-slate" onclick="endGameManually()">🏆 集計して終了</button>
          </div>
          <div id="gameLogContainer" class="log-list">
            <!-- Logs populated dynamically -->
          </div>
        </div>
      </div>

    </div>
  </section>

  <!-- ======================================================================
       PHASE 3: FINAL RESULTS SCREEN
       ====================================================================== -->
  <section id="resultScreen" class="screen">
    <div class="panel setup-container" style="text-align: center;">
      <span class="setup-tag">🎉 FINAL RESULTS</span>
      <h2 id="winnerBannerTitle" style="font-size: 28px; font-weight: 900; color: var(--gold-main); margin: 6px 0;">
        🎉 優勝：プレイヤー1！
      </h2>
      <p id="winnerBannerSub" style="font-size: 14px; color: var(--text-secondary); margin-bottom: 18px;">
        最終資産ランキング発表！
      </p>

      <div id="finalRankingList" style="display: flex; flex-direction: column; gap: 10px; text-align: left; margin-bottom: 20px;">
        <!-- Populated dynamically -->
      </div>

      <button type="button" class="btn btn-lg btn-gold" onclick="returnToTitleImmediate()">
        🏠 タイトル画面へ戻る
      </button>
    </div>
  </section>

  <!-- ======================================================================
       MODAL 1: FULL RULES REFERENCE
       ====================================================================== -->
  <div id="rulesModal" class="modal-backdrop" onclick="if(event.target===this) closeRulesModal()">
    <div class="modal-box">
      <div style="display: flex; align-items: center; justify-content: space-between; border-bottom: 1px solid var(--border-subtle); padding-bottom: 10px; margin-bottom: 14px;">
        <h3 style="font-size: 18px; font-weight: 900; color: var(--gold-main);">〜ハデカジノルール〜 完全版</h3>
        <button type="button" class="btn btn-sm btn-slate" onclick="closeRulesModal()">✕ 閉じる</button>
      </div>

      <div style="font-size: 13px; color: var(--text-secondary); display: flex; flex-direction: column; gap: 12px;">
        <div class="sub-card">
          <strong style="color: var(--gold-main);">〜開始前ルール〜</strong>
          <p style="margin-top: 4px;">参加者全員でじゃんけんをし、勝った人が裏表コインを投げる。表だったら時計回り、裏だったら反時計回りでゲームを開始する。</p>
        </div>

        <div class="sub-card">
          <strong style="color: var(--gold-main);">〜基本ルール〜</strong>
          <ul style="margin-top: 4px; padding-left: 18px; display: flex; flex-direction: column; gap: 4px;">
            <li>最初のみんなのコイン数は <strong>3でけコイン</strong></li>
            <li>コインの種類：<strong>1でけコイン、5でけコイン、10でけコイン、50でけコイン、100でけ札、500でけ札、1000でけ札、1借金スイカ、10借金スイカ、50借金スイカ</strong></li>
            <li>サイコロを振る前に何枚のコインをかけるか宣言する。</li>
            <li>サイコロは全部で6個まで振ることができ、サイコロの個数が少なくなるほど倍率が高くなる。</li>
            <li>サイコロを振る前に宣言した数が何個出るかによってコイン倍率が増える。</li>
            <li>手持ちコインがなくなったら借金をする。</li>
            <li>借金になった場合、通常ルールか特別ルールか選ぶことができる。特別ルールだった場合 <strong>-4、-5、-6、+4、+5、+6</strong> が出るサイコロを振ることができる。</li>
            <li>全員が50借金を超えた場合、<strong>徳政令</strong>が出され全員の借金がチャラになり、全員の持ち金が <strong>1でけコイン</strong> になる。</li>
          </ul>
        </div>
      </div>
    </div>
  </div>

  <!-- ======================================================================
       MODAL 2: TOKUSEIREI CUT-IN OVERLAY
       ====================================================================== -->
  <div id="tokuseireiOverlay" class="modal-backdrop">
    <div class="tokuseirei-box">
      <div style="font-size: 46px; margin-bottom: 8px;">⚡📜⚡</div>
      <div style="font-size: 13px; font-weight: 900; color: var(--gold-main); letter-spacing: 0.1em;">
        全員が50借金を超えた！
      </div>
      <h2 style="font-size: 34px; font-weight: 900; color: #ffffff; margin: 6px 0; text-shadow: 0 4px 16px rgba(0,0,0,0.8);">
        徳 政 令 発 動 ！
      </h2>
      <p style="font-size: 14px; color: #fde68a; margin-bottom: 18px;">
        全員の借金スイカがすべてチャラになり、<br>
        全員の持ち金が <strong>「1でけコイン」</strong> にリセットされました！
      </p>
      <button type="button" class="btn btn-lg btn-gold" onclick="closeTokuseireiOverlay()">
        続行する！
      </button>
    </div>
  </div>

  <!-- ======================================================================
       MODAL 3: CUSTOM CONFIRM / NOTICE DIALOG (NO alert/confirm)
       ====================================================================== -->
  <div id="customDialogModal" class="modal-backdrop">
    <div class="modal-box" style="max-width: 400px; text-align: center;">
      <p id="customDialogText" style="font-size: 15px; font-weight: 800; margin-bottom: 18px;"></p>
      <div style="display: flex; gap: 10px; justify-content: center;">
        <button type="button" id="customDialogCancelBtn" class="btn btn-slate" style="flex: 1;" onclick="closeCustomDialog()">キャンセル</button>
        <button type="button" id="customDialogConfirmBtn" class="btn btn-gold" style="flex: 1;">OK</button>
      </div>
    </div>
  </div>

  <!-- ======================================================================
       GAME ENGINE & ONLINE MULTIPLAYER SCRIPT (ROBUST CPU STATE MACHINE)
       ====================================================================== -->
  <script type="module">
    import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
    import { getAuth, signInAnonymously, signInWithCustomToken, onAuthStateChanged } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
    import { getFirestore, doc, getDoc, setDoc, updateDoc, onSnapshot } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

    const appId = typeof __app_id !== 'undefined' ? __app_id : 'hade-casino-default';
    let db = null;
    let auth = null;
    let currentUser = null;
    let roomUnsubscribe = null;

    // --- SAFE FIREBASE INITIALIZATION ---
    async function initFirebaseOnline() {
      try {
        if (typeof __firebase_config === 'undefined' || !__firebase_config) {
          updateOnlineAuthUI(false, 'オフライン専用モード');
          return;
        }
        const firebaseConfig = JSON.parse(__firebase_config);
        const app = initializeApp(firebaseConfig);
        auth = getAuth(app);
        db = getFirestore(app);

        if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
          await signInWithCustomToken(auth, __initial_auth_token);
        } else {
          await signInAnonymously(auth);
        }

        onAuthStateChanged(auth, (user) => {
          currentUser = user;
          if (user) {
            updateOnlineAuthUI(true, 'オンライン接続完了', user.uid);
          } else {
            updateOnlineAuthUI(false, '認証待機中...');
          }
        });
      } catch (err) {
        console.error('Firebase init error:', err);
        updateOnlineAuthUI(false, '接続待機（オフライン可）');
      }
    }

    function updateOnlineAuthUI(isReady, statusText, uid = '---') {
      const dot = document.getElementById('onlineAuthDot');
      const label = document.getElementById('onlineAuthStatusText');
      const uidEl = document.getElementById('onlineMyUserIdDisplay');
      if (!dot || !label || !uidEl) return;

      dot.className = isReady ? 'status-dot online' : 'status-dot error';
      label.textContent = statusText;
      uidEl.textContent = uid;
    }

    // --- WEB AUDIO SYNTHESIZER (NO EXTERNAL AUDIO FILES) ---
    const AudioFX = {
      ctx: null,
      init() {
        if (!this.ctx) {
          const AC = window.AudioContext || window.webkitAudioContext;
          if (AC) this.ctx = new AC();
        }
      },
      playTone(freq, type = 'sine', duration = 0.12, gainVal = 0.12, delay = 0) {
        try {
          this.init();
          if (!this.ctx) return;
          if (this.ctx.state === 'suspended') this.ctx.resume();
          const osc = this.ctx.createOscillator();
          const gain = this.ctx.createGain();
          osc.type = type;
          osc.frequency.setValueAtTime(freq, this.ctx.currentTime + delay);
          gain.gain.setValueAtTime(gainVal, this.ctx.currentTime + delay);
          gain.gain.exponentialRampToValueAtTime(0.001, this.ctx.currentTime + delay + duration);
          osc.connect(gain);
          gain.connect(this.ctx.destination);
          osc.start(this.ctx.currentTime + delay);
          osc.stop(this.ctx.currentTime + delay + duration);
        } catch (e) {}
      },
      click() { this.playTone(540, 'triangle', 0.06, 0.08); },
      diceTick() { this.playTone(280 + Math.random() * 180, 'square', 0.04, 0.05); },
      win() {
        this.playTone(523.25, 'triangle', 0.14, 0.15, 0);
        this.playTone(659.25, 'triangle', 0.14, 0.15, 0.1);
        this.playTone(783.99, 'triangle', 0.14, 0.15, 0.2);
        this.playTone(1046.5, 'triangle', 0.35, 0.18, 0.3);
      },
      lose() {
        this.playTone(300, 'sawtooth', 0.18, 0.1, 0);
        this.playTone(220, 'sawtooth', 0.3, 0.12, 0.15);
      },
      tokuseirei() {
        [440, 554, 659, 880, 1108].forEach((f, i) => {
          this.playTone(f, 'sawtooth', 0.25, 0.14, i * 0.08);
        });
      }
    };

    // --- GLOBAL STATE & ROBUST CPU CONTROLLER ---
    const GAME_STATE = {
      mode: 'offline', // 'offline' | 'online'
      phase: 'setup',  // 'setup' | 'janken' | 'cointoss' | 'playing' | 'result'
      subMode: 'normal', // 'debtChoice' | 'normal' | 'normalResult' | 'special' | 'specialResult'
      roomCode: '',
      hostUid: '',
      playerCount: 3,
      goalAmount: 500,
      players: [], // { id, uid, name, isCpu, balance, jankenHand, jankenActive }
      turnDirection: 1, // 1 = 時計回り, -1 = 反時計回り
      currentTurnIndex: 0,
      jankenWinnerIndex: 0,
      jankenQueue: [],
      jankenCurrentPickerPos: 0,
      selectedDiceCount: 3,
      selectedTargetNumber: 1,
      betAmount: 1,
      isDebtNormalBet: false,
      isAnimating: false,
      lastHitCount: null,
      lastProcessedEventId: null,
      // CPU Automation State & Watchdog
      cpuTurnLock: false,
      cpuLockKey: '',
      cpuLockTimestamp: 0,
      cpuTimerId: null,
      cpuWatchdogId: null,
      onlineSnapshotCache: null
    };

    const KANJI_MULTIPLIERS = ['', '一倍', '二倍', '三倍', '四倍', '五倍', '六倍'];
    const JANKEN_HANDS = ['rock', 'scissors', 'paper'];

    function randomJankenHand() {
      return JANKEN_HANDS[Math.floor(Math.random() * 3)];
    }

    // Clear any pending CPU timer and release lock cleanly
    function resetCpuAutomation() {
      if (GAME_STATE.cpuTimerId) {
        clearTimeout(GAME_STATE.cpuTimerId);
        GAME_STATE.cpuTimerId = null;
      }
      GAME_STATE.cpuTurnLock = false;
      GAME_STATE.cpuLockKey = '';
      GAME_STATE.cpuLockTimestamp = 0;
    }

    function scheduleCpuAction(lockKey, delayMs, fn) {
      if (GAME_STATE.cpuTurnLock && GAME_STATE.cpuLockKey === lockKey) {
        return; // Already scheduled for this exact state
      }
      resetCpuAutomation();
      GAME_STATE.cpuTurnLock = true;
      GAME_STATE.cpuLockKey = lockKey;
      GAME_STATE.cpuLockTimestamp = Date.now();
      GAME_STATE.cpuTimerId = setTimeout(async () => {
        GAME_STATE.cpuTimerId = null;
        try {
          await fn();
        } catch (err) {
          console.error('CPU action error:', err);
        } finally {
          // Keep lock for same key until state transitions, or release if needed
          if (GAME_STATE.cpuLockKey === lockKey) {
            GAME_STATE.cpuTurnLock = false;
          }
        }
      }, delayMs);
    }

    // Watchdog runs every 600ms to guarantee CPU NEVER gets stuck in any phase
    function startCpuWatchdog() {
      if (GAME_STATE.cpuWatchdogId) clearInterval(GAME_STATE.cpuWatchdogId);
      GAME_STATE.cpuWatchdogId = setInterval(() => {
        // Recover stale lock if something took > 7 seconds unexpectedly
        if (GAME_STATE.cpuTurnLock && Date.now() - GAME_STATE.cpuLockTimestamp > 7000) {
          resetCpuAutomation();
        }

        if (GAME_STATE.isAnimating) return;

        // 1. Janken Watchdog (Ensure all active CPUs have hands & online host evaluates)
        if (GAME_STATE.phase === 'janken') {
          if (isOnlineMode() && amIHost() && GAME_STATE.onlineSnapshotCache) {
            const data = GAME_STATE.onlineSnapshotCache;
            if (!data.jankenResolved) {
              const activeCpusWithoutHand = data.players.filter(p => p.jankenActive && p.isCpu && !p.jankenHand);
              if (activeCpusWithoutHand.length > 0) {
                scheduleCpuAction(`online_janken_fill_${data.updatedAt}`, 150, async () => {
                  const updatedPlayers = data.players.map(p =>
                    (p.jankenActive && p.isCpu && !p.jankenHand) ? { ...p, jankenHand: randomJankenHand() } : p
                  );
                  await updateDoc(getRoomDocRef(GAME_STATE.roomCode), {
                    players: updatedPlayers,
                    updatedAt: Date.now()
                  });
                });
                return;
              }
              const activePlayers = data.players.filter(p => p.jankenActive);
              if (activePlayers.length > 0 && activePlayers.every(p => p.jankenHand !== null)) {
                scheduleCpuAction(`online_janken_eval_${data.updatedAt}`, 250, async () => {
                  await hostEvaluateOnlineJanken(data);
                });
              }
            }
          }
          return;
        }

        // 2. Coin Toss Watchdog (If winner is CPU, auto-toss coin)
        if (GAME_STATE.phase === 'cointoss') {
          const winner = GAME_STATE.players[GAME_STATE.jankenWinnerIndex];
          if (winner && winner.isCpu && amIHost()) {
            const coinResultBox = document.getElementById('coinResultBox');
            const isAlreadyTossed = isOnlineMode()
              ? !!(GAME_STATE.onlineSnapshotCache && GAME_STATE.onlineSnapshotCache.coinFlipResult)
              : (coinResultBox && !coinResultBox.classList.contains('hidden'));

            if (!isAlreadyTossed) {
              scheduleCpuAction(`cointoss_${GAME_STATE.jankenWinnerIndex}`, 900, () => {
                executeCoinToss();
              });
            }
          }
          return;
        }

        // 3. Playing Phase Watchdog (If current player is CPU, drive their entire turn)
        if (GAME_STATE.phase === 'playing') {
          const currentPlayer = GAME_STATE.players[GAME_STATE.currentTurnIndex];
          if (!currentPlayer || !currentPlayer.isCpu || !amIHost()) return;

          const stateKey = `play_${GAME_STATE.currentTurnIndex}_${GAME_STATE.subMode}_${currentPlayer.balance}`;

          if (GAME_STATE.subMode === 'debtChoice') {
            scheduleCpuAction(stateKey, 850, () => {
              // CPU decides between special rule (-4..+6) and normal debt rule
              const pickSpecial = currentPlayer.balance <= -35 ? (Math.random() < 0.8) : (Math.random() < 0.6);
              chooseDebtMode(pickSpecial ? 'special' : 'normal', true);
            });
          } else if (GAME_STATE.subMode === 'normal') {
            scheduleCpuAction(stateKey, 950, () => {
              executeCpuNormalTurnSequence(currentPlayer);
            });
          } else if (GAME_STATE.subMode === 'special') {
            scheduleCpuAction(stateKey, 950, () => {
              rollSpecialDice(true);
            });
          } else if (GAME_STATE.subMode === 'normalResult' || GAME_STATE.subMode === 'specialResult') {
            // If Tokuseirei modal is open during CPU turn, auto-close it after a short pause
            const tokuseireiOpen = document.getElementById('tokuseireiOverlay').classList.contains('open');
            if (tokuseireiOpen) {
              scheduleCpuAction(`${stateKey}_tokuseirei`, 1600, () => {
                closeTokuseireiOverlay();
              });
              return;
            }

            // Check if CPU reached goal
            const reachedGoal = GAME_STATE.goalAmount > 0 && currentPlayer.balance >= GAME_STATE.goalAmount;
            scheduleCpuAction(`${stateKey}_advance`, 1450, () => {
              if (reachedGoal) {
                if (isOnlineMode()) hostFinishOnlineGame(currentPlayer.name);
                else showFinalResults(currentPlayer);
              } else {
                advanceToNextTurn(true);
              }
            });
          }
        }
      }, 500);
    }

    // --- SCREEN SWITCHER ---
    function showScreen(screenId) {
      ['setupScreen', 'preGameScreen', 'mainGameScreen', 'resultScreen'].forEach(id => {
        const el = document.getElementById(id);
        if (el) {
          if (id === screenId) el.classList.add('active');
          else el.classList.remove('active');
        }
      });
    }

    function isOnlineMode() {
      return GAME_STATE.mode === 'online';
    }

    function amIHost() {
      return !isOnlineMode() || (currentUser && GAME_STATE.hostUid === currentUser.uid);
    }

    function canIControlPlayer(player) {
      if (!player) return false;
      if (!isOnlineMode()) return !player.isCpu;
      if (!currentUser) return false;
      if (player.isCpu) return amIHost();
      return player.uid === currentUser.uid;
    }

    function canIControlCurrentTurn() {
      const p = GAME_STATE.players[GAME_STATE.currentTurnIndex];
      return canIControlPlayer(p);
    }

    function getRoomDocRef(roomCode) {
      const safeId = encodeURIComponent(roomCode.trim());
      return doc(db, 'artifacts', appId, 'public', 'data', 'hade_casino_rooms', safeId);
    }

    // --- CURRENCY & DEBT WATERMELON FORMATTER ---
    function formatCurrencyBreakdown(balance) {
      if (balance === 0) {
        return {
          headline: '0 でけ（手持ちなし・借金突入）',
          chips: [{ label: 'コイン0枚', cls: 'chip-zero', icon: '⚪' }]
        };
      }

      if (balance > 0) {
        let rem = balance;
        const denoms = [
          { val: 1000, name: '1000でけ札', icon: '💴', cls: 'chip-1000' },
          { val: 500,  name: '500でけ札',  icon: '💵', cls: 'chip-500' },
          { val: 100,  name: '100でけ札',  icon: '💶', cls: 'chip-100' },
          { val: 50,   name: '50でけコイン', icon: '🪙', cls: 'chip-50' },
          { val: 10,   name: '10でけコイン', icon: '🟠', cls: 'chip-10' },
          { val: 5,    name: '5でけコイン',  icon: '🟡', cls: 'chip-5' },
          { val: 1,    name: '1でけコイン',  icon: '🪙', cls: 'chip-1' }
        ];
        const chips = [];
        for (const d of denoms) {
          const count = Math.floor(rem / d.val);
          if (count > 0) {
            chips.push({ label: `${d.name}×${count}`, cls: d.cls, icon: d.icon });
            rem %= d.val;
          }
        }
        return {
          headline: `${balance.toLocaleString()} でけ`,
          chips
        };
      } else {
        let debt = Math.abs(balance);
        const debtDenoms = [
          { val: 50, name: '50借金スイカ', icon: '🍉👑', cls: 'chip-debt-50' },
          { val: 10, name: '10借金スイカ', icon: '🍉✨', cls: 'chip-debt-10' },
          { val: 1,  name: '1借金スイカ',  icon: '🍉',   cls: 'chip-debt-1' }
        ];
        const chips = [];
        for (const d of debtDenoms) {
          const count = Math.floor(debt / d.val);
          if (count > 0) {
            chips.push({ label: `${d.name}×${count}`, cls: d.cls, icon: d.icon });
            debt %= d.val;
          }
        }
        return {
          headline: `${Math.abs(balance).toLocaleString()} 借金`,
          chips
        };
      }
    }

    // --- MULTIPLIER FORMULA (EXACT IMAGE MATCH) ---
    function calculateMultiplier(diceCount, hitCount) {
      if (hitCount <= 0) return 0;
      return (7 - diceCount) + (hitCount - 1);
    }

    // --- INIT ON LOAD ---
    window.addEventListener('DOMContentLoaded', () => {
      setPlayerCount(3);
      buildSelectors();
      initFirebaseOnline();
      startCpuWatchdog();
    });

    // --- MODE SWITCHER (OFFLINE / ONLINE) ---
    function switchSetupMode(mode) {
      AudioFX.click();
      GAME_STATE.mode = mode;
      const tabOff = document.getElementById('tabModeOffline');
      const tabOn = document.getElementById('tabModeOnline');
      const panelOff = document.getElementById('offlineSetupPanel');
      const panelOn = document.getElementById('onlineSetupPanel');

      if (mode === 'offline') {
        tabOff.classList.add('active');
        tabOn.classList.remove('active');
        panelOff.classList.remove('hidden');
        panelOn.classList.add('hidden');
      } else {
        tabOn.classList.add('active');
        tabOff.classList.remove('active');
        panelOn.classList.remove('hidden');
        panelOff.classList.add('hidden');
      }
    }

    function generateRandomRoomCode() {
      AudioFX.click();
      const num = Math.floor(1000 + Math.random() * 9000);
      document.getElementById('onlineRoomCodeInput').value = String(num);
    }

    function copyRoomCodeToClipboard() {
      AudioFX.click();
      const code = GAME_STATE.roomCode;
      const temp = document.createElement('input');
      temp.value = code;
      document.body.appendChild(temp);
      temp.select();
      document.execCommand('copy');
      document.body.removeChild(temp);

      const fb = document.getElementById('copyFeedbackText');
      fb.classList.remove('hidden');
      setTimeout(() => fb.classList.add('hidden'), 2000);
    }

    // --- ONLINE ROOM JOIN / CREATE ---
    async function joinOnlineRoom() {
      AudioFX.click();
      if (!db || !currentUser) {
        showNoticeDialog('オンラインサーバーへ接続中です。数秒後にもう一度お試しください。');
        return;
      }

      const rawCode = document.getElementById('onlineRoomCodeInput').value.trim();
      if (!rawCode) {
        showNoticeDialog('「合言葉（ルームID）」を入力してください！');
        return;
      }
      const playerName = document.getElementById('onlinePlayerNameInput').value.trim() || 'はでけけ';

      const joinBtn = document.getElementById('joinOnlineRoomBtn');
      joinBtn.disabled = true;
      joinBtn.textContent = '入室中...';

      try {
        const roomRef = getRoomDocRef(rawCode);
        const snap = await getDoc(roomRef);

        if (!snap.exists()) {
          const initialRoomData = {
            roomCode: rawCode,
            hostUid: currentUser.uid,
            phase: 'lobby',
            goalAmount: 500,
            turnDirection: 1,
            currentTurnIndex: 0,
            jankenWinnerIndex: 0,
            jankenMessage: '参加者全員でじゃんけん！',
            jankenResolved: false,
            jankenOutcome: '',
            jankenNextLabel: '',
            coinFlipResult: null,
            players: [
              {
                id: 0,
                uid: currentUser.uid,
                name: playerName,
                isCpu: false,
                balance: 3,
                jankenHand: null,
                jankenActive: true
              }
            ],
            turnState: {
              subMode: 'normal',
              betAmount: 1,
              selectedDiceCount: 3,
              selectedTargetNumber: 1,
              isDebtNormalBet: false,
              lastDiceResults: [],
              lastHitCount: null,
              lastSpecialResult: null,
              resultHeadline: '',
              resultDetail: '',
              isWin: false,
              eventId: null,
              tokuseireiTriggered: false,
              winnerName: null
            },
            logs: [],
            updatedAt: Date.now()
          };
          await setDoc(roomRef, initialRoomData);
        } else {
          const data = snap.data();
          const existingIdx = data.players.findIndex(p => p.uid === currentUser.uid && !p.isCpu);

          if (existingIdx === -1) {
            if (data.phase !== 'lobby') {
              showNoticeDialog('この合言葉のルームはすでにゲームが進行中です！');
              joinBtn.disabled = false;
              joinBtn.textContent = '🚪 合言葉でルームを作成／入室する';
              return;
            }
            if (data.players.length >= 6) {
              showNoticeDialog('このルームは満員（最大6人）です！');
              joinBtn.disabled = false;
              joinBtn.textContent = '🚪 合言葉でルームを作成／入室する';
              return;
            }
            const updatedPlayers = [
              ...data.players,
              {
                id: data.players.length,
                uid: currentUser.uid,
                name: playerName,
                isCpu: false,
                balance: 3,
                jankenHand: null,
                jankenActive: true
              }
            ];
            await updateDoc(roomRef, {
              players: updatedPlayers,
              updatedAt: Date.now()
            });
          } else if (data.phase === 'lobby') {
            const updatedPlayers = [...data.players];
            updatedPlayers[existingIdx].name = playerName;
            await updateDoc(roomRef, {
              players: updatedPlayers,
              updatedAt: Date.now()
            });
          }
        }

        GAME_STATE.roomCode = rawCode;
        subscribeToOnlineRoom(rawCode);
      } catch (err) {
        console.error('Join room error:', err);
        showNoticeDialog('ルームへの入室に失敗しました。通信環境をご確認ください。');
      } finally {
        joinBtn.disabled = false;
        joinBtn.textContent = '🚪 合言葉でルームを作成／入室する';
      }
    }

    function subscribeToOnlineRoom(roomCode) {
      if (roomUnsubscribe) roomUnsubscribe();
      const roomRef = getRoomDocRef(roomCode);

      roomUnsubscribe = onSnapshot(
        roomRef,
        (docSnap) => {
          if (!docSnap.exists()) {
            cleanupOnlineSubscription();
            returnToTitleImmediate();
            showNoticeDialog('ルームが解散されました。');
            return;
          }
          handleOnlineRoomSnapshot(docSnap.data());
        },
        (error) => {
          console.error('Firestore onSnapshot error:', error);
        }
      );
    }

    function cleanupOnlineSubscription() {
      if (roomUnsubscribe) {
        roomUnsubscribe();
        roomUnsubscribe = null;
      }
      GAME_STATE.roomCode = '';
      GAME_STATE.onlineSnapshotCache = null;
      resetCpuAutomation();
    }

    async function leaveOnlineRoom() {
      AudioFX.click();
      if (!db || !currentUser || !GAME_STATE.roomCode) {
        cleanupOnlineSubscription();
        document.getElementById('onlineJoinForm').classList.remove('hidden');
        document.getElementById('onlineLobbyBox').classList.add('hidden');
        return;
      }

      try {
        const roomRef = getRoomDocRef(GAME_STATE.roomCode);
        const snap = await getDoc(roomRef);
        if (snap.exists()) {
          const data = snap.data();
          const remaining = data.players
            .filter(p => p.uid !== currentUser.uid)
            .map((p, idx) => ({ ...p, id: idx }));

          const humanRemaining = remaining.filter(p => !p.isCpu);
          let nextHost = data.hostUid;
          if (data.hostUid === currentUser.uid && humanRemaining.length > 0) {
            nextHost = humanRemaining[0].uid;
          }
          await updateDoc(roomRef, {
            players: remaining,
            hostUid: nextHost,
            updatedAt: Date.now()
          });
        }
      } catch (e) {
        console.error(e);
      } finally {
        cleanupOnlineSubscription();
        document.getElementById('onlineJoinForm').classList.remove('hidden');
        document.getElementById('onlineLobbyBox').classList.add('hidden');
      }
    }

    async function addCpuToOnlineLobby() {
      AudioFX.click();
      if (!isOnlineMode() || !amIHost()) return;
      const roomRef = getRoomDocRef(GAME_STATE.roomCode);
      const snap = await getDoc(roomRef);
      if (!snap.exists()) return;
      const data = snap.data();
      if (data.players.length >= 6) return;

      const cpuNum = data.players.filter(p => p.isCpu).length + 1;
      const cpuNames = ['CPUケンジ', 'CPUミカ', 'CPUゴロウ', 'CPUサクラ', 'CPUタケシ'];
      const newCpu = {
        id: data.players.length,
        uid: `cpu_${Date.now()}_${cpuNum}`,
        name: cpuNames[(cpuNum - 1) % cpuNames.length],
        isCpu: true,
        balance: 3,
        jankenHand: null,
        jankenActive: true
      };

      await updateDoc(roomRef, {
        players: [...data.players, newCpu],
        updatedAt: Date.now()
      });
    }

    async function removeLobbyMember(memberIdx) {
      AudioFX.click();
      if (!isOnlineMode() || !amIHost()) return;
      const roomRef = getRoomDocRef(GAME_STATE.roomCode);
      const snap = await getDoc(roomRef);
      if (!snap.exists()) return;
      const data = snap.data();
      const updated = data.players
        .filter((_, idx) => idx !== memberIdx)
        .map((p, idx) => ({ ...p, id: idx }));
      await updateDoc(roomRef, {
        players: updated,
        updatedAt: Date.now()
      });
    }

    async function updateOnlineRoomGoal() {
      if (!isOnlineMode() || !amIHost()) return;
      const val = parseInt(document.getElementById('onlineGoalSelect').value, 10);
      const roomRef = getRoomDocRef(GAME_STATE.roomCode);
      await updateDoc(roomRef, { goalAmount: val, updatedAt: Date.now() });
    }

    async function hostStartOnlineGame() {
      AudioFX.click();
      if (!isOnlineMode() || !amIHost()) return;
      if (GAME_STATE.players.length < 2) {
        showNoticeDialog('2人以上の参加者（またはCPU追加）が必要です！');
        return;
      }

      // Immediately assign random janken hands to all CPUs on game start
      const initializedPlayers = GAME_STATE.players.map((p, idx) => ({
        ...p,
        id: idx,
        balance: 3,
        jankenHand: p.isCpu ? randomJankenHand() : null,
        jankenActive: true
      }));

      const roomRef = getRoomDocRef(GAME_STATE.roomCode);
      await updateDoc(roomRef, {
        phase: 'janken',
        players: initializedPlayers,
        jankenMessage: '勝者1人が決まるまで全員でじゃんけん！',
        jankenResolved: false,
        coinFlipResult: null,
        logs: [{ text: '🎲 オンラインハデカジノ開演！全員「3でけコイン」所持でスタート！', color: 'var(--gold-main)' }],
        updatedAt: Date.now()
      });
    }

    // --- MASTER SNAPSHOT HANDLER ---
    function handleOnlineRoomSnapshot(data) {
      GAME_STATE.onlineSnapshotCache = data;
      GAME_STATE.hostUid = data.hostUid;
      GAME_STATE.phase = data.phase;
      GAME_STATE.goalAmount = data.goalAmount;
      GAME_STATE.players = data.players || [];
      GAME_STATE.turnDirection = data.turnDirection || 1;
      GAME_STATE.currentTurnIndex = data.currentTurnIndex || 0;
      GAME_STATE.jankenWinnerIndex = data.jankenWinnerIndex || 0;

      // 1. LOBBY
      if (data.phase === 'lobby') {
        showScreen('setupScreen');
        document.getElementById('onlineJoinForm').classList.add('hidden');
        document.getElementById('onlineLobbyBox').classList.remove('hidden');
        document.getElementById('lobbyRoomCodeText').textContent = data.roomCode;
        document.getElementById('lobbyMemberCount').textContent = GAME_STATE.players.length;

        const isHost = amIHost();
        const addCpuBtn = document.getElementById('lobbyAddCpuBtn');
        const hostControls = document.getElementById('lobbyHostControls');
        const guestWait = document.getElementById('lobbyGuestWaiting');

        if (isHost) {
          addCpuBtn.classList.toggle('hidden', GAME_STATE.players.length >= 6);
          hostControls.classList.remove('hidden');
          guestWait.classList.add('hidden');
          document.getElementById('onlineGoalSelect').value = String(data.goalAmount);
          document.getElementById('startOnlineGameBtn').disabled = GAME_STATE.players.length < 2;
        } else {
          addCpuBtn.classList.add('hidden');
          hostControls.classList.add('hidden');
          guestWait.classList.remove('hidden');
        }

        const list = document.getElementById('lobbyMembersList');
        list.innerHTML = '';
        GAME_STATE.players.forEach((p, idx) => {
          const isMe = currentUser && p.uid === currentUser.uid;
          const isRoomHost = p.uid === data.hostUid;
          const item = document.createElement('div');
          item.className = `lobby-member-item ${isMe ? 'is-me' : ''}`;
          item.innerHTML = `
            <div style="display: flex; align-items: center; gap: 6px; min-width: 0;">
              <span class="player-num-badge" style="width: 24px; height: 24px; font-size: 11px;">P${idx + 1}</span>
              <strong style="white-space: nowrap; overflow: hidden; text-overflow: ellipsis;">${p.name}</strong>
              ${isRoomHost ? '<span style="font-size: 10px; background: #f59e0b; color: #111; padding: 1px 5px; border-radius: 4px; font-weight: 900;">HOST</span>' : ''}
              ${p.isCpu ? '<span style="font-size: 10px; background: #0284c7; color: #fff; padding: 1px 5px; border-radius: 4px;">CPU</span>' : ''}
            </div>
            ${isHost && !isRoomHost ? `<button type="button" onclick="removeLobbyMember(${idx})" style="background: none; border: none; color: #fb7185; font-weight: 900; cursor: pointer;">✕</button>` : ''}
          `;
          list.appendChild(item);
        });
        return;
      }

      // 2. JANKEN
      if (data.phase === 'janken') {
        showScreen('preGameScreen');
        document.getElementById('jankenStage').classList.remove('hidden');
        document.getElementById('coinTossStage').classList.add('hidden');

        renderJankenGrid(data.jankenResolved);

        const myPlayer = GAME_STATE.players.find(p => !p.isCpu && currentUser && p.uid === currentUser.uid);
        const controls = document.getElementById('jankenControls');
        const waitBox = document.getElementById('jankenOnlineWaiting');
        const resultBox = document.getElementById('jankenResultBox');

        if (!data.jankenResolved) {
          resultBox.classList.add('hidden');
          if (myPlayer && myPlayer.jankenActive && !myPlayer.jankenHand) {
            controls.classList.remove('hidden');
            waitBox.classList.add('hidden');
            document.getElementById('jankenPromptLabel').textContent = `【${myPlayer.name}】の手を選んでください`;
          } else {
            controls.classList.add('hidden');
            waitBox.classList.remove('hidden');
            document.getElementById('jankenOnlineWaitingText').textContent =
              myPlayer && !myPlayer.jankenActive
                ? '勝ち残りメンバーのじゃんけん決着を待っています...'
                : '他のプレイヤーが手を選ぶのを待っています...';
          }
        } else {
          controls.classList.add('hidden');
          waitBox.classList.add('hidden');
          resultBox.classList.remove('hidden');
          document.getElementById('jankenResultText').textContent = data.jankenMessage || '';

          const nextBtn = document.getElementById('jankenNextBtn');
          const hostWaitNote = document.getElementById('jankenHostWaitNote');
          if (amIHost()) {
            nextBtn.classList.remove('hidden');
            hostWaitNote.classList.add('hidden');
            nextBtn.textContent = data.jankenNextLabel || '次へ進む ➔';
            nextBtn.onclick = () => hostAdvanceOnlineJanken(data);
          } else {
            nextBtn.classList.add('hidden');
            hostWaitNote.classList.remove('hidden');
          }
        }
        return;
      }

      // 3. COIN TOSS
      if (data.phase === 'cointoss') {
        showScreen('preGameScreen');
        document.getElementById('jankenStage').classList.add('hidden');
        document.getElementById('coinTossStage').classList.remove('hidden');

        const winner = GAME_STATE.players[GAME_STATE.jankenWinnerIndex] || GAME_STATE.players[0];
        document.getElementById('coinTosserText').innerHTML =
          `じゃんけん勝者の <strong class="text-gold">【${winner.name}】</strong> が裏表コインを投げます！<br>表なら【時計回り】、裏なら【反時計回り】で開始！`;

        const throwBtn = document.getElementById('throwCoinBtn');
        const resultBox = document.getElementById('coinResultBox');
        const enterBtn = document.getElementById('enterMainGameBtn');

        if (!data.coinFlipResult) {
          resultBox.classList.add('hidden');
          const canThrow = canIControlPlayer(winner);
          throwBtn.classList.remove('hidden');
          throwBtn.disabled = !canThrow;
          throwBtn.textContent = canThrow ? '🪙 コインを投げる！' : `⏳ ${winner.name}さんがコインを投げるのを待機中...`;
        } else {
          throwBtn.classList.add('hidden');
          const isHeads = data.coinFlipResult === 'heads';
          const coinEl = document.getElementById('flipCoinElement');
          coinEl.style.transform = `rotateY(${isHeads ? 1440 : 1620}deg)`;

          setTimeout(() => {
            resultBox.classList.remove('hidden');
            if (isHeads) {
              document.getElementById('coinResultTitle').textContent = '☀️「表」が出ました！';
              document.getElementById('coinResultSub').textContent =
                `【時計回り（P1→P2→...）】で、勝者「${winner.name}」からスタートします！`;
            } else {
              document.getElementById('coinResultTitle').textContent = '🌙「裏」が出ました！';
              document.getElementById('coinResultSub').textContent =
                `【反時計回り（...→P2→P1）】で、勝者「${winner.name}」からスタートします！`;
            }

            enterBtn.classList.remove('hidden');
            enterBtn.disabled = !amIHost();
            enterBtn.textContent = amIHost() ? 'ゲームスタート！' : '⏳ ホストの開始操作を待機中...';
          }, 1100);
        }
        return;
      }

      // 4. PLAYING
      if (data.phase === 'playing') {
        showScreen('mainGameScreen');
        const dirBadge = document.getElementById('headerDirectionBadge');
        dirBadge.classList.remove('hidden');
        document.getElementById('headerDirectionIcon').textContent = GAME_STATE.turnDirection === 1 ? '↻' : '↺';
        document.getElementById('headerDirectionText').textContent = GAME_STATE.turnDirection === 1 ? '時計回り' : '反時計回り';

        syncMainGameUI(data);
        return;
      }

      // 5. RESULT
      if (data.phase === 'result') {
        closeTokuseireiOverlay();
        const winnerName = data.turnState?.winnerName;
        const winnerObj = winnerName ? GAME_STATE.players.find(p => p.name === winnerName) : null;
        renderFinalResultsScreen(winnerObj);
      }
    }

    async function hostEvaluateOnlineJanken(data) {
      const activePlayers = data.players.filter(p => p.jankenActive);
      const uniqueHands = [...new Set(activePlayers.map(p => p.jankenHand))];
      const roomRef = getRoomDocRef(GAME_STATE.roomCode);

      if (uniqueHands.length === 1 || uniqueHands.length === 3) {
        await updateDoc(roomRef, {
          jankenResolved: true,
          jankenOutcome: 'draw',
          jankenMessage: 'あいこ！もう一回じゃんけん！',
          jankenNextLabel: 'あいこでポン！（再戦）',
          updatedAt: Date.now()
        });
        return;
      }

      let winningHand = '';
      if (uniqueHands.includes('rock') && uniqueHands.includes('scissors')) winningHand = 'rock';
      else if (uniqueHands.includes('scissors') && uniqueHands.includes('paper')) winningHand = 'scissors';
      else winningHand = 'paper';

      const winners = activePlayers.filter(p => p.jankenHand === winningHand);
      const updatedPlayers = data.players.map(p => {
        if (p.jankenActive && p.jankenHand !== winningHand) {
          return { ...p, jankenActive: false };
        }
        return p;
      });

      if (winners.length === 1) {
        await updateDoc(roomRef, {
          players: updatedPlayers,
          jankenResolved: true,
          jankenOutcome: 'winner',
          jankenWinnerIndex: winners[0].id,
          jankenMessage: `🎉 勝者は【${winners[0].name}】に決定！`,
          jankenNextLabel: '裏表コイン投げへ進む ➔',
          updatedAt: Date.now()
        });
      } else {
        const names = winners.map(w => w.name).join('・');
        await updateDoc(roomRef, {
          players: updatedPlayers,
          jankenResolved: true,
          jankenOutcome: 'rematch',
          jankenMessage: `勝ち残り：${names} で決戦じゃんけん！`,
          jankenNextLabel: '勝ち残りメンバーでじゃんけん ➔',
          updatedAt: Date.now()
        });
      }
    }

    async function hostAdvanceOnlineJanken(data) {
      AudioFX.click();
      resetCpuAutomation();
      const roomRef = getRoomDocRef(GAME_STATE.roomCode);
      if (data.jankenOutcome === 'winner') {
        await updateDoc(roomRef, {
          phase: 'cointoss',
          coinFlipResult: null,
          updatedAt: Date.now()
        });
      } else {
        const resetPlayers = data.players.map(p => ({
          ...p,
          jankenHand: (p.jankenActive && p.isCpu) ? randomJankenHand() : null
        }));
        await updateDoc(roomRef, {
          players: resetPlayers,
          jankenResolved: false,
          updatedAt: Date.now()
        });
      }
    }

    // --- SYNC MAIN GAME UI (ONLINE) ---
    function syncMainGameUI(data) {
      const ts = data.turnState || {};
      const player = GAME_STATE.players[GAME_STATE.currentTurnIndex] || GAME_STATE.players[0];
      const isMyTurn = canIControlPlayer(player);

      GAME_STATE.subMode = ts.subMode || 'normal';
      GAME_STATE.selectedDiceCount = ts.selectedDiceCount || 3;
      GAME_STATE.selectedTargetNumber = ts.selectedTargetNumber || 1;
      GAME_STATE.betAmount = ts.betAmount || 1;
      GAME_STATE.isDebtNormalBet = !!ts.isDebtNormalBet;
      GAME_STATE.lastHitCount = ts.lastHitCount !== undefined ? ts.lastHitCount : null;

      renderPlayersBar();
      renderLiveMultiplierTable();

      document.getElementById('activePlayerName').textContent = `${player.name} のターン`;
      document.getElementById('activePlayerBalanceTop').textContent = formatCurrencyBreakdown(player.balance).headline;

      const specBanner = document.getElementById('onlineSpectatorBanner');
      const specText = document.getElementById('onlineSpectatorText');
      const specTag = document.getElementById('onlineSpectatorTag');

      if (player.isCpu) {
        specBanner.classList.remove('hidden');
        specText.textContent = `🤖 ${player.name} が自動思考・行動中...`;
        specTag.textContent = 'CPUターン';
      } else if (!isMyTurn) {
        specBanner.classList.remove('hidden');
        specText.textContent = `${player.name} さんが操作中...`;
        specTag.textContent = '観戦中';
      } else {
        specBanner.classList.add('hidden');
      }

      const logBox = document.getElementById('gameLogContainer');
      logBox.innerHTML = '';
      (data.logs || []).forEach(entry => {
        const div = document.createElement('div');
        div.className = 'log-item';
        if (entry.color) div.style.color = entry.color;
        div.textContent = entry.text;
        logBox.appendChild(div);
      });

      const debtPanel = document.getElementById('debtChoicePanel');
      const specialPanel = document.getElementById('specialDicePanel');
      const normalPanel = document.getElementById('normalTurnPanel');
      const resultBanner = document.getElementById('turnResultBanner');

      debtPanel.classList.add('hidden');
      specialPanel.classList.add('hidden');
      normalPanel.classList.add('hidden');
      resultBanner.classList.add('hidden');

      const allowManualControls = isMyTurn && !player.isCpu;

      if (ts.subMode === 'debtChoice') {
        debtPanel.classList.remove('hidden');
        debtPanel.querySelectorAll('button').forEach(b => b.disabled = !allowManualControls);
      } else if (ts.subMode === 'special' || ts.subMode === 'specialResult') {
        specialPanel.classList.remove('hidden');
        const rollSpecBtn = document.getElementById('rollSpecialBtn');
        rollSpecBtn.disabled = !allowManualControls || ts.subMode === 'specialResult';
        if (ts.subMode === 'specialResult') {
          document.getElementById('specialDieValue').textContent = ts.lastSpecialResult > 0 ? `+${ts.lastSpecialResult}` : `${ts.lastSpecialResult}`;
        } else {
          document.getElementById('specialDieValue').textContent = '？';
        }
      } else {
        normalPanel.classList.remove('hidden');
        const input = document.getElementById('betAmountInput');
        input.value = GAME_STATE.betAmount;
        input.disabled = !allowManualControls;
        document.getElementById('betUnitLabel').textContent = GAME_STATE.isDebtNormalBet ? '借金賭け' : 'でけ';
        document.getElementById('betLimitHint').textContent = GAME_STATE.isDebtNormalBet ? '1〜20借金まで借りて勝負可能' : `最大 ${player.balance} でけまで`;

        document.querySelectorAll('#quickBetButtons button').forEach(b => b.disabled = !allowManualControls);
        for (let i = 1; i <= 6; i++) {
          document.getElementById(`diceCountBtn_${i}`).disabled = !allowManualControls;
          document.getElementById(`targetNumBtn_${i}`).disabled = !allowManualControls;
        }
        refreshSelectorStyles();

        const rollBtn = document.getElementById('rollNormalDiceBtn');
        rollBtn.disabled = !allowManualControls || ts.subMode === 'normalResult';

        if (ts.subMode === 'normalResult' && ts.lastDiceResults && ts.lastDiceResults.length > 0) {
          const container = document.getElementById('diceArenaContainer');
          container.innerHTML = ts.lastDiceResults.map(v => createDiceSvg(v, v === ts.selectedTargetNumber, false)).join('');
          document.getElementById('diceStatusCaption').textContent =
            `出目：[${ts.lastDiceResults.join(', ')}] → ${ts.lastHitCount || 0}個当たり`;
        } else {
          renderPreviewDice(GAME_STATE.selectedDiceCount);
          document.getElementById('diceStatusCaption').textContent = player.isCpu
            ? `🤖 ${player.name} が賭け金と数字を選んでいます...`
            : (isMyTurn ? '賭け金・個数・宣言数字を決めてサイコロを振ろう！' : `${player.name} さんが賭け金と数字を選んでいます...`);
        }
      }

      if (ts.subMode === 'normalResult' || ts.subMode === 'specialResult') {
        resultBanner.classList.remove('hidden');
        const headline = document.getElementById('turnResultHeadline');
        const detail = document.getElementById('turnResultDetail');
        headline.textContent = ts.resultHeadline;
        headline.style.color = ts.isWin ? 'var(--gold-main)' : 'var(--danger-main)';
        detail.textContent = ts.resultDetail;

        const nextBtn = document.getElementById('nextTurnBtn');
        if (ts.winnerName) {
          nextBtn.textContent = '🏆 目標達成！結果発表へ ➔';
          nextBtn.disabled = !amIHost() || player.isCpu;
          nextBtn.onclick = () => hostFinishOnlineGame(ts.winnerName);
        } else if (player.isCpu) {
          nextBtn.textContent = `🤖 ${player.name} が次のターンへ進めています...`;
          nextBtn.disabled = true;
        } else {
          nextBtn.textContent = isMyTurn ? '次の人のターンへ ➔' : `⏳ ${player.name}さんの確認待ち...`;
          nextBtn.disabled = !isMyTurn;
          nextBtn.onclick = () => advanceToNextTurn();
        }

        if (ts.eventId && GAME_STATE.lastProcessedEventId !== ts.eventId) {
          GAME_STATE.lastProcessedEventId = ts.eventId;
          if (ts.tokuseireiTriggered) {
            AudioFX.tokuseirei();
            document.getElementById('tokuseireiOverlay').classList.add('open');
          } else if (ts.isWin) {
            AudioFX.win();
          } else {
            AudioFX.lose();
          }
        }
      }
    }

    // --- OFFLINE SETUP ---
    function setPlayerCount(count) {
      AudioFX.click();
      GAME_STATE.playerCount = count;
      document.querySelectorAll('#playerCountButtons .count-btn').forEach(btn => {
        const c = parseInt(btn.getAttribute('data-count'), 10);
        if (c === count) btn.classList.add('active');
        else btn.classList.remove('active');
      });

      const list = document.getElementById('playerSetupList');
      list.innerHTML = '';
      const defaultNames = ['あなた', 'CPUケンジ', 'CPUミカ', 'CPUゴロウ', 'CPUサクラ', 'CPUタケシ'];
      for (let i = 0; i < count; i++) {
        const isCpuDefault = i > 0;
        const row = document.createElement('div');
        row.className = 'player-setup-row';
        row.innerHTML = `
          <span class="player-num-badge">P${i + 1}</span>
          <input type="text" id="playerNameInput_${i}" class="input-field" value="${defaultNames[i]}" maxlength="10" placeholder="プレイヤー名" style="flex: 1;">
          <select id="playerTypeSelect_${i}" class="select-field" style="width: 112px;" onchange="onPlayerTypeChange(${i})">
            <option value="human" ${!isCpuDefault ? 'selected' : ''}>👤 人間</option>
            <option value="cpu" ${isCpuDefault ? 'selected' : ''}>🤖 CPU</option>
          </select>
        `;
        list.appendChild(row);
      }
    }

    function onPlayerTypeChange(idx) {
      const type = document.getElementById(`playerTypeSelect_${idx}`).value;
      const input = document.getElementById(`playerNameInput_${idx}`);
      if (type === 'cpu' && !input.value.startsWith('CPU')) {
        input.value = `CPU${idx + 1}`;
      } else if (type === 'human' && input.value.startsWith('CPU')) {
        input.value = `プレイヤー${idx + 1}`;
      }
    }

    function startOfflinePreGame() {
      AudioFX.click();
      resetCpuAutomation();
      GAME_STATE.mode = 'offline';
      GAME_STATE.phase = 'janken';
      GAME_STATE.goalAmount = parseInt(document.getElementById('goalSelect').value, 10);
      GAME_STATE.players = [];

      for (let i = 0; i < GAME_STATE.playerCount; i++) {
        const rawName = document.getElementById(`playerNameInput_${i}`).value.trim() || `プレイヤー${i + 1}`;
        const isCpu = document.getElementById(`playerTypeSelect_${i}`).value === 'cpu';
        GAME_STATE.players.push({
          id: i,
          uid: `local_${i}`,
          name: rawName,
          isCpu,
          balance: 3,
          jankenHand: null,
          jankenActive: true
        });
      }

      showScreen('preGameScreen');
      document.getElementById('jankenStage').classList.remove('hidden');
      document.getElementById('coinTossStage').classList.add('hidden');
      document.getElementById('jankenOnlineWaiting').classList.add('hidden');
      document.getElementById('jankenHostWaitNote').classList.add('hidden');

      initJankenRound();
    }

    function initJankenRound() {
      GAME_STATE.phase = 'janken';
      document.getElementById('jankenResultBox').classList.add('hidden');
      GAME_STATE.jankenQueue = [];

      // Pre-assign random hands for all active CPUs immediately
      GAME_STATE.players.forEach((p, idx) => {
        if (p.jankenActive && p.isCpu) {
          p.jankenHand = randomJankenHand();
        } else {
          p.jankenHand = null;
          if (p.jankenActive && !p.isCpu) {
            GAME_STATE.jankenQueue.push(idx);
          }
        }
      });

      renderJankenGrid(false);

      if (GAME_STATE.jankenQueue.length > 0) {
        GAME_STATE.jankenCurrentPickerPos = 0;
        const firstPicker = GAME_STATE.players[GAME_STATE.jankenQueue[0]];
        document.getElementById('jankenControls').classList.remove('hidden');
        document.getElementById('jankenPromptLabel').textContent = `【${firstPicker.name}】の手を選んでください`;
      } else {
        // All remaining active players are CPUs -> resolve immediately
        document.getElementById('jankenControls').classList.add('hidden');
        setTimeout(() => resolveJankenRound(), 500);
      }
    }

    async function selectJankenHand(hand) {
      AudioFX.click();

      if (isOnlineMode()) {
        if (!currentUser) return;
        const roomRef = getRoomDocRef(GAME_STATE.roomCode);
        const updatedPlayers = GAME_STATE.players.map(p => {
          if (!p.isCpu && p.uid === currentUser.uid && p.jankenActive) {
            return { ...p, jankenHand: hand };
          }
          if (p.isCpu && p.jankenActive && !p.jankenHand) {
            return { ...p, jankenHand: randomJankenHand() };
          }
          return p;
        });
        document.getElementById('jankenControls').classList.add('hidden');
        document.getElementById('jankenOnlineWaiting').classList.remove('hidden');
        await updateDoc(roomRef, {
          players: updatedPlayers,
          updatedAt: Date.now()
        });
        return;
      }

      const playerIdx = GAME_STATE.jankenQueue[GAME_STATE.jankenCurrentPickerPos];
      GAME_STATE.players[playerIdx].jankenHand = hand;
      GAME_STATE.jankenCurrentPickerPos++;

      if (GAME_STATE.jankenCurrentPickerPos < GAME_STATE.jankenQueue.length) {
        const nextPicker = GAME_STATE.players[GAME_STATE.jankenQueue[GAME_STATE.jankenCurrentPickerPos]];
        document.getElementById('jankenPromptLabel').textContent = `【${nextPicker.name}】の手を選んでください`;
        renderJankenGrid(false);
      } else {
        document.getElementById('jankenControls').classList.add('hidden');
        resolveJankenRound();
      }
    }

    function resolveJankenRound() {
      GAME_STATE.players.forEach(p => {
        if (p.jankenActive && p.isCpu && !p.jankenHand) {
          p.jankenHand = randomJankenHand();
        }
      });

      renderJankenGrid(true);

      const activePlayers = GAME_STATE.players.filter(p => p.jankenActive);
      const uniqueHands = [...new Set(activePlayers.map(p => p.jankenHand))];

      const resultBox = document.getElementById('jankenResultBox');
      const resultText = document.getElementById('jankenResultText');
      const nextBtn = document.getElementById('jankenNextBtn');
      resultBox.classList.remove('hidden');
      nextBtn.classList.remove('hidden');

      if (uniqueHands.length === 1 || uniqueHands.length === 3) {
        AudioFX.lose();
        resultText.textContent = 'あいこ！もう一回じゃんけん！';
        nextBtn.textContent = 'あいこでポン！（再戦）';
        nextBtn.onclick = () => {
          AudioFX.click();
          initJankenRound();
        };
        return;
      }

      let winningHand = '';
      if (uniqueHands.includes('rock') && uniqueHands.includes('scissors')) winningHand = 'rock';
      else if (uniqueHands.includes('scissors') && uniqueHands.includes('paper')) winningHand = 'scissors';
      else winningHand = 'paper';

      const winners = activePlayers.filter(p => p.jankenHand === winningHand);
      GAME_STATE.players.forEach(p => {
        if (p.jankenActive && p.jankenHand !== winningHand) {
          p.jankenActive = false;
        }
      });

      if (winners.length === 1) {
        AudioFX.win();
        GAME_STATE.jankenWinnerIndex = winners[0].id;
        resultText.textContent = `🎉 勝者は【${winners[0].name}】に決定！`;
        nextBtn.textContent = '裏表コイン投げへ進む ➔';
        nextBtn.onclick = () => {
          AudioFX.click();
          openCoinTossStage();
        };
      } else {
        AudioFX.click();
        const names = winners.map(w => w.name).join('・');
        resultText.textContent = `勝ち残り：${names} で決戦じゃんけん！`;
        nextBtn.textContent = '勝ち残りメンバーでじゃんけん ➔';
        nextBtn.onclick = () => {
          AudioFX.click();
          initJankenRound();
        };
      }
    }

    function renderJankenGrid(revealHands) {
      const grid = document.getElementById('jankenPlayersGrid');
      const handEmoji = { rock: '✊ グー', scissors: '✌️ チョキ', paper: '🖐️ パー' };
      grid.innerHTML = '';

      GAME_STATE.players.forEach(p => {
        const card = document.createElement('div');
        if (!p.jankenActive) {
          card.className = 'janken-card eliminated';
          card.innerHTML = `
            <div style="font-weight: 800; font-size: 13px; color: var(--text-muted);">${p.name}</div>
            <div style="font-size: 20px; margin: 6px 0;">💤</div>
            <div style="font-size: 11px; color: var(--text-muted);">敗退</div>
          `;
        } else {
          let statusDisplay = '待機中...';
          if (revealHands && p.jankenHand) statusDisplay = handEmoji[p.jankenHand];
          else if (p.isCpu) statusDisplay = '🤖 準備完了';
          else if (p.jankenHand) statusDisplay = '✅ 選択完了';

          card.className = 'janken-card';
          card.innerHTML = `
            <div style="font-weight: 800; font-size: 14px; color: var(--gold-main);">${p.name}</div>
            <div style="font-size: 20px; font-weight: 900; margin: 8px 0;">${statusDisplay}</div>
            <div style="font-size: 11px; color: var(--emerald-main);">${p.isCpu ? 'CPU' : '人間'}</div>
          `;
        }
        grid.appendChild(card);
      });
    }

    function openCoinTossStage() {
      GAME_STATE.phase = 'cointoss';
      resetCpuAutomation();
      document.getElementById('jankenStage').classList.add('hidden');
      document.getElementById('coinTossStage').classList.remove('hidden');
      document.getElementById('coinResultBox').classList.add('hidden');

      const winner = GAME_STATE.players[GAME_STATE.jankenWinnerIndex];
      document.getElementById('coinTosserText').innerHTML =
        `じゃんけん勝者の <strong class="text-gold">【${winner.name}】</strong> が裏表コインを投げます！<br>表なら【時計回り】、裏なら【反時計回り】で開始！`;

      const coinEl = document.getElementById('flipCoinElement');
      coinEl.style.transform = 'rotateY(0deg)';
      const throwBtn = document.getElementById('throwCoinBtn');
      throwBtn.disabled = winner.isCpu;
      throwBtn.textContent = winner.isCpu ? `🤖 ${winner.name} がコインを投げています...` : '🪙 コインを投げる！';
      throwBtn.classList.remove('hidden');
    }

    async function executeCoinToss() {
      const throwBtn = document.getElementById('throwCoinBtn');
      throwBtn.disabled = true;
      AudioFX.diceTick();

      const isHeads = Math.random() < 0.5;
      GAME_STATE.turnDirection = isHeads ? 1 : -1;

      if (isOnlineMode()) {
        const roomRef = getRoomDocRef(GAME_STATE.roomCode);
        await updateDoc(roomRef, {
          turnDirection: GAME_STATE.turnDirection,
          coinFlipResult: isHeads ? 'heads' : 'tails',
          updatedAt: Date.now()
        });
        return;
      }

      const coinEl = document.getElementById('flipCoinElement');
      const spins = 1440 + (isHeads ? 0 : 180);
      coinEl.style.transform = `rotateY(${spins}deg)`;

      setTimeout(() => {
        if (isHeads) AudioFX.win(); else AudioFX.click();
        throwBtn.classList.add('hidden');
        const resultBox = document.getElementById('coinResultBox');
        resultBox.classList.remove('hidden');
        const enterBtn = document.getElementById('enterMainGameBtn');
        enterBtn.disabled = false;
        enterBtn.textContent = 'ゲームスタート！';

        const winner = GAME_STATE.players[GAME_STATE.jankenWinnerIndex];
        if (isHeads) {
          document.getElementById('coinResultTitle').textContent = '☀️「表」が出ました！';
          document.getElementById('coinResultSub').textContent =
            `【時計回り（P1→P2→...）】で、勝者「${winner.name}」からスタートします！`;
        } else {
          document.getElementById('coinResultTitle').textContent = '🌙「裏」が出ました！';
          document.getElementById('coinResultSub').textContent =
            `【反時計回り（...→P2→P1）】で、勝者「${winner.name}」からスタートします！`;
        }
      }, 1450);
    }

    async function enterMainGame() {
      AudioFX.click();
      resetCpuAutomation();

      if (isOnlineMode()) {
        if (!amIHost()) return;
        const startIdx = GAME_STATE.jankenWinnerIndex;
        const starter = GAME_STATE.players[startIdx];
        const roomRef = getRoomDocRef(GAME_STATE.roomCode);
        await updateDoc(roomRef, {
          phase: 'playing',
          currentTurnIndex: startIdx,
          turnState: {
            subMode: starter.balance <= 0 ? 'debtChoice' : 'normal',
            betAmount: 1,
            selectedDiceCount: 3,
            selectedTargetNumber: 1,
            isDebtNormalBet: false,
            lastDiceResults: [],
            lastHitCount: null,
            lastSpecialResult: null,
            resultHeadline: '',
            resultDetail: '',
            isWin: false,
            eventId: null,
            tokuseireiTriggered: false,
            winnerName: null
          },
          logs: [
            { text: `🧭 進行方向：${GAME_STATE.turnDirection === 1 ? '時計回り' : '反時計回り'}（開始：${starter.name}）`, color: '#38bdf8' },
            { text: `🎲 ハデカジノ開演！全員「3でけコイン」所持でスタート！`, color: '#ffd166' }
          ],
          updatedAt: Date.now()
        });
        return;
      }

      GAME_STATE.phase = 'playing';
      showScreen('mainGameScreen');
      const dirBadge = document.getElementById('headerDirectionBadge');
      dirBadge.classList.remove('hidden');
      document.getElementById('headerDirectionIcon').textContent = GAME_STATE.turnDirection === 1 ? '↻' : '↺';
      document.getElementById('headerDirectionText').textContent = GAME_STATE.turnDirection === 1 ? '時計回り' : '反時計回り';

      GAME_STATE.currentTurnIndex = GAME_STATE.jankenWinnerIndex;
      document.getElementById('gameLogContainer').innerHTML = '';
      addLog(`🎲 ハデカジノ開演！全員「3でけコイン」所持でスタート！`, '#ffd166');
      addLog(`🧭 進行方向：${GAME_STATE.turnDirection === 1 ? '時計回り' : '反時計回り'}（開始：${GAME_STATE.players[GAME_STATE.currentTurnIndex].name}）`, '#38bdf8');

      startPlayerTurn();
    }

    // --- BUILD DICE & TARGET SELECTORS ---
    function buildSelectors() {
      const diceSel = document.getElementById('diceCountSelector');
      const numSel = document.getElementById('targetNumberSelector');
      diceSel.innerHTML = '';
      numSel.innerHTML = '';

      for (let i = 1; i <= 6; i++) {
        const dBtn = document.createElement('button');
        dBtn.type = 'button';
        dBtn.id = `diceCountBtn_${i}`;
        dBtn.className = 'sel-pill';
        dBtn.textContent = `${i}個`;
        dBtn.onclick = () => selectDiceCount(i);
        diceSel.appendChild(dBtn);

        const nBtn = document.createElement('button');
        nBtn.type = 'button';
        nBtn.id = `targetNumBtn_${i}`;
        nBtn.className = 'sel-pill';
        nBtn.textContent = `${i}`;
        nBtn.onclick = () => selectTargetNumber(i);
        numSel.appendChild(nBtn);
      }
    }

    async function selectDiceCount(count, isCpuAction = false) {
      if (!isCpuAction && (GAME_STATE.isAnimating || !canIControlCurrentTurn())) return;
      AudioFX.click();
      GAME_STATE.selectedDiceCount = count;
      GAME_STATE.lastHitCount = null;
      refreshSelectorStyles();
      renderPreviewDice(count);
      renderLiveMultiplierTable();

      if (isOnlineMode() && !isCpuAction) await syncOnlineBetSelection();
    }

    async function selectTargetNumber(num, isCpuAction = false) {
      if (!isCpuAction && (GAME_STATE.isAnimating || !canIControlCurrentTurn())) return;
      AudioFX.click();
      GAME_STATE.selectedTargetNumber = num;
      refreshSelectorStyles();

      if (isOnlineMode() && !isCpuAction) await syncOnlineBetSelection();
    }

    async function syncOnlineBetSelection() {
      if (!isOnlineMode() || !canIControlCurrentTurn()) return;
      const roomRef = getRoomDocRef(GAME_STATE.roomCode);
      await updateDoc(roomRef, {
        'turnState.betAmount': GAME_STATE.betAmount,
        'turnState.selectedDiceCount': GAME_STATE.selectedDiceCount,
        'turnState.selectedTargetNumber': GAME_STATE.selectedTargetNumber,
        updatedAt: Date.now()
      });
    }

    function refreshSelectorStyles() {
      for (let i = 1; i <= 6; i++) {
        const dBtn = document.getElementById(`diceCountBtn_${i}`);
        if (i === GAME_STATE.selectedDiceCount) dBtn.classList.add('selected');
        else dBtn.classList.remove('selected');

        const nBtn = document.getElementById(`targetNumBtn_${i}`);
        if (i === GAME_STATE.selectedTargetNumber) nBtn.classList.add('selected');
        else nBtn.classList.remove('selected');
      }

      const baseMult = calculateMultiplier(GAME_STATE.selectedDiceCount, 1);
      document.getElementById('baseMultiplierHint').textContent = `1個当たりで ${KANJI_MULTIPLIERS[baseMult]}（${baseMult}倍）`;
    }

    // --- RENDER PLAYER CARDS ---
    function renderPlayersBar() {
      const bar = document.getElementById('playersStatusBar');
      bar.innerHTML = '';

      GAME_STATE.players.forEach((p, idx) => {
        const isCurrent = idx === GAME_STATE.currentTurnIndex;
        const isMe = isOnlineMode() && currentUser && !p.isCpu && p.uid === currentUser.uid;
        const breakdown = formatCurrencyBreakdown(p.balance);
        const isDebt = p.balance <= 0;

        const card = document.createElement('div');
        card.className = `player-status-card ${isCurrent ? 'current-turn' : ''}`;

        const chipsHtml = breakdown.chips.map(c =>
          `<span class="currency-chip ${c.cls}">${c.icon}${c.label}</span>`
        ).join('');

        card.innerHTML = `
          <div style="display: flex; align-items: center; justify-content: space-between; margin-bottom: 4px;">
            <div style="display: flex; align-items: center; gap: 6px; min-width: 0;">
              <span class="player-num-badge" style="width: 24px; height: 24px; font-size: 11px;">P${idx + 1}</span>
              <strong style="font-size: 14px; white-space: nowrap; overflow: hidden; text-overflow: ellipsis;">${p.name}</strong>
              ${isMe ? '<span style="font-size: 10px; background: rgba(255,209,102,0.2); color: var(--gold-main); padding: 1px 5px; border-radius: 4px;">自分</span>' : ''}
              ${p.isCpu ? '<span style="font-size: 10px; background: #0284c7; color: #fff; padding: 1px 5px; border-radius: 4px;">CPU</span>' : ''}
            </div>
            ${isCurrent ? '<span style="font-size: 11px; font-weight: 900; color: var(--gold-main);">◀ 手番</span>' : ''}
          </div>
          <div style="font-size: 17px; font-weight: 900; color: ${isDebt ? 'var(--danger-main)' : 'var(--gold-main)'};">
            ${breakdown.headline}
          </div>
          <div class="currency-chips-wrap">
            ${chipsHtml}
          </div>
        `;
        bar.appendChild(card);
      });
    }

    // --- RENDER MULTIPLIER TABLE ---
    function renderLiveMultiplierTable() {
      const tbody = document.getElementById('liveMultiplierTableBody');
      tbody.innerHTML = '';

      for (let dice = 6; dice >= 1; dice--) {
        const isSelectedRow = dice === GAME_STATE.selectedDiceCount;
        const tr = document.createElement('tr');
        if (isSelectedRow) tr.className = 'active-row';

        let rowHtml = `<td style="text-align: left; padding-left: 6px;">${dice}個</td>`;
        for (let hit = 1; hit <= 6; hit++) {
          if (hit > dice) {
            rowHtml += `<td style="color: #475569;">-</td>`;
          } else {
            const mult = calculateMultiplier(dice, hit);
            const isHitCell = isSelectedRow && GAME_STATE.lastHitCount === hit;
            rowHtml += `<td class="${isHitCell ? 'hit-cell' : ''}">${KANJI_MULTIPLIERS[mult]}</td>`;
          }
        }
        tr.innerHTML = rowHtml;
        tbody.appendChild(tr);
      }
    }

    // --- START TURN (OFFLINE) ---
    function startPlayerTurn() {
      resetCpuAutomation();
      GAME_STATE.isAnimating = false;
      GAME_STATE.lastHitCount = null;
      GAME_STATE.isDebtNormalBet = false;

      const player = GAME_STATE.players[GAME_STATE.currentTurnIndex];
      renderPlayersBar();
      renderLiveMultiplierTable();

      document.getElementById('activePlayerName').textContent = `${player.name} のターン`;
      document.getElementById('activePlayerBalanceTop').textContent = formatCurrencyBreakdown(player.balance).headline;

      const specBanner = document.getElementById('onlineSpectatorBanner');
      if (player.isCpu) {
        specBanner.classList.remove('hidden');
        document.getElementById('onlineSpectatorText').textContent = `🤖 ${player.name} が自動思考・行動中...`;
        document.getElementById('onlineSpectatorTag').textContent = 'CPUターン';
      } else {
        specBanner.classList.add('hidden');
      }

      document.getElementById('debtChoicePanel').classList.add('hidden');
      document.getElementById('specialDicePanel').classList.add('hidden');
      document.getElementById('normalTurnPanel').classList.add('hidden');
      document.getElementById('turnResultBanner').classList.add('hidden');

      if (player.balance <= 0) {
        GAME_STATE.subMode = 'debtChoice';
        document.getElementById('debtChoicePanel').classList.remove('hidden');
        document.getElementById('debtChoicePanel').querySelectorAll('button').forEach(b => b.disabled = player.isCpu);
      } else {
        GAME_STATE.subMode = 'normal';
        openNormalBetPanel(player, false);
      }
    }

    async function chooseDebtMode(mode, isCpuAction = false) {
      if (!isCpuAction && (GAME_STATE.isAnimating || !canIControlCurrentTurn())) return;
      AudioFX.click();
      const player = GAME_STATE.players[GAME_STATE.currentTurnIndex];

      if (isOnlineMode()) {
        const roomRef = getRoomDocRef(GAME_STATE.roomCode);
        if (mode === 'special') {
          await updateDoc(roomRef, {
            'turnState.subMode': 'special',
            updatedAt: Date.now()
          });
        } else {
          await updateDoc(roomRef, {
            'turnState.subMode': 'normal',
            'turnState.isDebtNormalBet': true,
            'turnState.betAmount': 3,
            updatedAt: Date.now()
          });
        }
        return;
      }

      document.getElementById('debtChoicePanel').classList.add('hidden');
      if (mode === 'special') {
        GAME_STATE.subMode = 'special';
        document.getElementById('specialDicePanel').classList.remove('hidden');
        document.getElementById('specialDieValue').textContent = '？';
        document.getElementById('rollSpecialBtn').disabled = player.isCpu;
      } else {
        GAME_STATE.subMode = 'normal';
        openNormalBetPanel(player, true);
      }
    }

    function openNormalBetPanel(player, isDebtMode) {
      GAME_STATE.isDebtNormalBet = isDebtMode;
      document.getElementById('normalTurnPanel').classList.remove('hidden');

      const input = document.getElementById('betAmountInput');
      const unitLabel = document.getElementById('betUnitLabel');
      const limitHint = document.getElementById('betLimitHint');
      const rollBtn = document.getElementById('rollNormalDiceBtn');
      const disableInputs = player.isCpu;

      input.disabled = disableInputs;
      document.querySelectorAll('#quickBetButtons button').forEach(b => b.disabled = disableInputs);
      for (let i = 1; i <= 6; i++) {
        document.getElementById(`diceCountBtn_${i}`).disabled = disableInputs;
        document.getElementById(`targetNumBtn_${i}`).disabled = disableInputs;
      }

      if (isDebtMode) {
        input.min = 1;
        input.max = 20;
        input.value = 3;
        GAME_STATE.betAmount = 3;
        unitLabel.textContent = '借金賭け';
        limitHint.textContent = '1〜20借金まで借りて勝負可能';
      } else {
        input.min = 1;
        input.max = player.balance;
        const defaultBet = Math.min(player.balance, Math.max(1, Math.floor(player.balance / 3)));
        input.value = defaultBet;
        GAME_STATE.betAmount = defaultBet;
        unitLabel.textContent = 'でけ';
        limitHint.textContent = `最大 ${player.balance} でけまで`;
      }

      rollBtn.disabled = disableInputs;
      refreshSelectorStyles();
      renderPreviewDice(GAME_STATE.selectedDiceCount);
      document.getElementById('diceStatusCaption').textContent = player.isCpu
        ? `🤖 ${player.name} が賭け金と数字を選んでいます...`
        : '賭け金・個数・宣言数字を決めてサイコロを振ろう！';
    }

    async function setBetAmount(val, isCpuAction = false) {
      if (!isCpuAction && (GAME_STATE.isAnimating || !canIControlCurrentTurn())) return;
      AudioFX.click();
      const player = GAME_STATE.players[GAME_STATE.currentTurnIndex];
      const maxAllowed = GAME_STATE.isDebtNormalBet ? 20 : player.balance;
      const clamped = Math.max(1, Math.min(maxAllowed, val));
      document.getElementById('betAmountInput').value = clamped;
      GAME_STATE.betAmount = clamped;

      if (isOnlineMode() && !isCpuAction) await syncOnlineBetSelection();
    }

    async function setMaxBet() {
      if (GAME_STATE.isAnimating || !canIControlCurrentTurn()) return;
      AudioFX.click();
      const player = GAME_STATE.players[GAME_STATE.currentTurnIndex];
      const maxAllowed = GAME_STATE.isDebtNormalBet ? 10 : player.balance;
      document.getElementById('betAmountInput').value = maxAllowed;
      GAME_STATE.betAmount = maxAllowed;

      if (isOnlineMode()) await syncOnlineBetSelection();
    }

    function onBetInputChange() {
      const player = GAME_STATE.players[GAME_STATE.currentTurnIndex];
      const maxAllowed = GAME_STATE.isDebtNormalBet ? 20 : player.balance;
      let val = parseInt(document.getElementById('betAmountInput').value, 10);
      if (isNaN(val) || val < 1) val = 1;
      if (val > maxAllowed) val = maxAllowed;
      GAME_STATE.betAmount = val;
    }

    // --- CPU TURN EXECUTION SEQUENCE (VISUAL SELECTION -> ROLL) ---
    async function executeCpuNormalTurnSequence(cpu) {
      if (GAME_STATE.currentTurnIndex !== cpu.id || GAME_STATE.subMode !== 'normal') return;

      // Smart random CPU strategy
      const diceCount = Math.floor(Math.random() * 4) + 2; // 2 to 5 dice
      const targetNum = Math.floor(Math.random() * 6) + 1;
      let bet = 1;
      if (GAME_STATE.isDebtNormalBet || cpu.balance <= 0) {
        bet = Math.floor(Math.random() * 4) + 2; // 2 to 5 debt bet
      } else {
        const ratio = 0.25 + Math.random() * 0.4;
        bet = Math.max(1, Math.min(cpu.balance, Math.ceil(cpu.balance * ratio)));
      }

      // Update local state & UI immediately so user sees what CPU chose
      GAME_STATE.selectedDiceCount = diceCount;
      GAME_STATE.selectedTargetNumber = targetNum;
      GAME_STATE.betAmount = bet;
      document.getElementById('betAmountInput').value = bet;
      refreshSelectorStyles();
      renderPreviewDice(diceCount);
      renderLiveMultiplierTable();
      document.getElementById('diceStatusCaption').textContent =
        `🤖 ${cpu.name} の宣言：【${bet}枚賭け / ${diceCount}個 / 数字「${targetNum}」】`;

      // Sync CPU choice in online mode before rolling
      if (isOnlineMode() && amIHost()) {
        await updateDoc(getRoomDocRef(GAME_STATE.roomCode), {
          'turnState.betAmount': bet,
          'turnState.selectedDiceCount': diceCount,
          'turnState.selectedTargetNumber': targetNum,
          updatedAt: Date.now()
        });
      }

      // Roll dice after 700ms so player can read CPU's declaration
      setTimeout(() => {
        if (GAME_STATE.phase === 'playing' && GAME_STATE.currentTurnIndex === cpu.id && GAME_STATE.subMode === 'normal') {
          rollNormalDice(true);
        }
      }, 700);
    }

    // --- DICE SVG ---
    function createDiceSvg(value, isHit = false, isRolling = false) {
      const pipCoords = {
        1: [[50, 50]],
        2: [[28, 28], [72, 72]],
        3: [[28, 28], [50, 50], [72, 72]],
        4: [[28, 28], [72, 28], [28, 72], [72, 72]],
        5: [[28, 28], [72, 28], [50, 50], [28, 72], [72, 72]],
        6: [[28, 25], [72, 25], [28, 50], [72, 50], [28, 75], [72, 75]]
      };

      const pips = (pipCoords[value] || []).map(([cx, cy]) => {
        const fill = value === 1 ? '#dc2626' : (isHit ? '#92400e' : '#0f172a');
        const r = value === 1 ? 11 : 8.5;
        return `<circle cx="${cx}" cy="${cy}" r="${r}" fill="${fill}" />`;
      }).join('');

      return `
        <div class="die-box ${isHit ? 'hit' : ''} ${isRolling ? 'die-rolling' : ''}">
          <svg viewBox="0 0 100 100" style="width: 100%; height: 100%;">
            ${pips}
          </svg>
        </div>
      `;
    }

    function renderPreviewDice(count) {
      const container = document.getElementById('diceArenaContainer');
      let html = '';
      for (let i = 0; i < count; i++) {
        html += createDiceSvg((i % 6) + 1, false, false);
      }
      container.innerHTML = html;
    }

    // --- ROLL NORMAL DICE ---
    function rollNormalDice(isCpuAction = false) {
      if (GAME_STATE.isAnimating) return;
      if (!isCpuAction && !canIControlCurrentTurn()) return;

      if (!isCpuAction) onBetInputChange();
      const player = GAME_STATE.players[GAME_STATE.currentTurnIndex];
      const bet = GAME_STATE.betAmount;
      const diceCount = GAME_STATE.selectedDiceCount;
      const targetNum = GAME_STATE.selectedTargetNumber;

      if (!GAME_STATE.isDebtNormalBet && !player.isCpu && (bet < 1 || bet > player.balance)) return;

      GAME_STATE.isAnimating = true;
      document.getElementById('rollNormalDiceBtn').disabled = true;
      document.getElementById('diceStatusCaption').textContent = `「${targetNum}」を狙って ${diceCount}個 振っています...！`;

      const container = document.getElementById('diceArenaContainer');
      let ticks = 0;
      const interval = setInterval(() => {
        AudioFX.diceTick();
        let tempHtml = '';
        for (let i = 0; i < diceCount; i++) {
          const rand = Math.floor(Math.random() * 6) + 1;
          tempHtml += createDiceSvg(rand, false, true);
        }
        container.innerHTML = tempHtml;
        ticks++;
        if (ticks >= 9) {
          clearInterval(interval);
          finalizeNormalDiceRoll(player, bet, diceCount, targetNum);
        }
      }, 70);
    }

    async function finalizeNormalDiceRoll(player, bet, diceCount, targetNum) {
      const results = [];
      let hitCount = 0;
      for (let i = 0; i < diceCount; i++) {
        const val = Math.floor(Math.random() * 6) + 1;
        results.push(val);
        if (val === targetNum) hitCount++;
      }

      const mult = calculateMultiplier(diceCount, hitCount);
      let isWin = false;
      let headlineText = '';
      let detailText = '';
      let logEntry = null;

      if (hitCount === 0) {
        isWin = false;
        player.balance -= bet;
        headlineText = `💥 ハズレ！宣言した「${targetNum}」は0個…`;
        detailText = `賭けた ${bet} 枚を失いました。（現在：${formatCurrencyBreakdown(player.balance).headline}）`;
        logEntry = { text: `🎲 ${player.name}：${bet}賭け / ${diceCount}個で「${targetNum}」宣言 → ハズレ(-${bet})`, color: '#fda4af' };
      } else {
        isWin = true;
        const totalPayout = bet * mult;
        const netGain = totalPayout - bet;
        player.balance += netGain;
        const kanjiMult = KANJI_MULTIPLIERS[mult];
        headlineText = `🎉 大当たり！「${targetNum}」が ${hitCount}個 出現 → 【${kanjiMult}】！`;
        detailText = netGain === 0
          ? `掛け金 ${bet} × ${kanjiMult} ＝ ${totalPayout} 払い戻し（引き分け・トントン！）`
          : `掛け金 ${bet} × ${kanjiMult} ＝ ${totalPayout} 払い戻し（純増 +${netGain} 獲得！）`;
        logEntry = { text: `✨ ${player.name}：${bet}賭け / ${diceCount}個で「${targetNum}」が${hitCount}個！${kanjiMult}で +${netGain}！`, color: '#ffd166' };
      }

      let tokuseireiTriggered = false;
      const newLogs = [logEntry];
      if (GAME_STATE.players.every(p => p.balance < -50)) {
        tokuseireiTriggered = true;
        GAME_STATE.players.forEach(p => { p.balance = 1; });
        newLogs.unshift({
          text: '⚡📜【徳政令発動】全員が50借金を超えたため借金チャラ＆全員「1でけコイン」にリセット！',
          color: '#fde68a'
        });
      }

      const winnerName = (!tokuseireiTriggered && GAME_STATE.goalAmount > 0 && player.balance >= GAME_STATE.goalAmount)
        ? player.name
        : null;

      GAME_STATE.subMode = 'normalResult';
      GAME_STATE.isAnimating = false;
      resetCpuAutomation();

      if (isOnlineMode()) {
        const roomRef = getRoomDocRef(GAME_STATE.roomCode);
        const snap = await getDoc(roomRef);
        const existingLogs = snap.exists() ? (snap.data().logs || []) : [];
        const evId = `ev_${Date.now()}_${Math.random().toString(36).slice(2, 6)}`;
        GAME_STATE.lastProcessedEventId = evId;

        if (tokuseireiTriggered) {
          AudioFX.tokuseirei();
          document.getElementById('tokuseireiOverlay').classList.add('open');
        } else if (isWin) {
          AudioFX.win();
        } else {
          AudioFX.lose();
        }

        await updateDoc(roomRef, {
          players: GAME_STATE.players,
          turnState: {
            subMode: 'normalResult',
            betAmount: bet,
            selectedDiceCount: diceCount,
            selectedTargetNumber: targetNum,
            isDebtNormalBet: GAME_STATE.isDebtNormalBet,
            lastDiceResults: results,
            lastHitCount: hitCount > 0 ? hitCount : null,
            lastSpecialResult: null,
            resultHeadline: headlineText,
            resultDetail: detailText,
            isWin,
            eventId: evId,
            tokuseireiTriggered,
            winnerName
          },
          logs: [...newLogs, ...existingLogs].slice(0, 40),
          updatedAt: Date.now()
        });
        return;
      }

      // OFFLINE UPDATE
      const container = document.getElementById('diceArenaContainer');
      container.innerHTML = results.map(v => createDiceSvg(v, v === targetNum, false)).join('');
      GAME_STATE.lastHitCount = hitCount > 0 ? hitCount : null;
      renderLiveMultiplierTable();

      const banner = document.getElementById('turnResultBanner');
      const headline = document.getElementById('turnResultHeadline');
      const detail = document.getElementById('turnResultDetail');
      banner.classList.remove('hidden');
      headline.textContent = headlineText;
      headline.style.color = isWin ? 'var(--gold-main)' : 'var(--danger-main)';
      detail.textContent = detailText;
      document.getElementById('diceStatusCaption').textContent = `出目：[${results.join(', ')}] → ${hitCount}個当たり`;

      if (isWin) AudioFX.win(); else AudioFX.lose();
      newLogs.reverse().forEach(l => addLog(l.text, l.color));

      renderPlayersBar();
      document.getElementById('activePlayerBalanceTop').textContent = formatCurrencyBreakdown(player.balance).headline;
      checkPostActionEvents(player, tokuseireiTriggered);
    }

    // --- ROLL SPECIAL DICE (-4, -5, -6, +4, +5, +6) ---
    function rollSpecialDice(isCpuAction = false) {
      if (GAME_STATE.isAnimating) return;
      if (!isCpuAction && !canIControlCurrentTurn()) return;

      GAME_STATE.isAnimating = true;
      document.getElementById('rollSpecialBtn').disabled = true;

      const faces = [-4, -5, -6, 4, 5, 6];
      const dieBox = document.getElementById('specialDieBox');
      const dieVal = document.getElementById('specialDieValue');
      dieBox.classList.add('die-rolling');

      let ticks = 0;
      const interval = setInterval(() => {
        AudioFX.diceTick();
        const sample = faces[Math.floor(Math.random() * faces.length)];
        dieVal.textContent = sample > 0 ? `+${sample}` : `${sample}`;
        ticks++;
        if (ticks >= 10) {
          clearInterval(interval);
          dieBox.classList.remove('die-rolling');
          finalizeSpecialDiceRoll(faces[Math.floor(Math.random() * faces.length)]);
        }
      }, 75);
    }

    async function finalizeSpecialDiceRoll(rolled) {
      const player = GAME_STATE.players[GAME_STATE.currentTurnIndex];
      player.balance += rolled;

      const isWin = rolled > 0;
      const headlineText = isWin
        ? `🍀 特別ダイス【+${rolled}】！借金返済！`
        : `💀 特別ダイス【${rolled}】！借金スイカ増加…`;
      const detailText = isWin
        ? `借金が ${rolled} 減りました！（現在：${formatCurrencyBreakdown(player.balance).headline}）`
        : `借金が ${Math.abs(rolled)} 増えました…（現在：${formatCurrencyBreakdown(player.balance).headline}）`;
      const logEntry = isWin
        ? { text: `🍉✨ ${player.name}（特別ルール）：+${rolled} が出た！（現在：${formatCurrencyBreakdown(player.balance).headline}）`, color: '#06d6a0' }
        : { text: `🍉💦 ${player.name}（特別ルール）：${rolled} が出た…（現在：${formatCurrencyBreakdown(player.balance).headline}）`, color: '#fda4af' };

      let tokuseireiTriggered = false;
      const newLogs = [logEntry];
      if (GAME_STATE.players.every(p => p.balance < -50)) {
        tokuseireiTriggered = true;
        GAME_STATE.players.forEach(p => { p.balance = 1; });
        newLogs.unshift({
          text: '⚡📜【徳政令発動】全員が50借金を超えたため借金チャラ＆全員「1でけコイン」にリセット！',
          color: '#fde68a'
        });
      }

      const winnerName = (!tokuseireiTriggered && GAME_STATE.goalAmount > 0 && player.balance >= GAME_STATE.goalAmount)
        ? player.name
        : null;

      GAME_STATE.subMode = 'specialResult';
      GAME_STATE.isAnimating = false;
      resetCpuAutomation();

      if (isOnlineMode()) {
        const roomRef = getRoomDocRef(GAME_STATE.roomCode);
        const snap = await getDoc(roomRef);
        const existingLogs = snap.exists() ? (snap.data().logs || []) : [];
        const evId = `ev_${Date.now()}_${Math.random().toString(36).slice(2, 6)}`;
        GAME_STATE.lastProcessedEventId = evId;

        if (tokuseireiTriggered) {
          AudioFX.tokuseirei();
          document.getElementById('tokuseireiOverlay').classList.add('open');
        } else if (isWin) {
          AudioFX.win();
        } else {
          AudioFX.lose();
        }

        await updateDoc(roomRef, {
          players: GAME_STATE.players,
          turnState: {
            subMode: 'specialResult',
            betAmount: GAME_STATE.betAmount,
            selectedDiceCount: GAME_STATE.selectedDiceCount,
            selectedTargetNumber: GAME_STATE.selectedTargetNumber,
            isDebtNormalBet: false,
            lastDiceResults: [],
            lastHitCount: null,
            lastSpecialResult: rolled,
            resultHeadline: headlineText,
            resultDetail: detailText,
            isWin,
            eventId: evId,
            tokuseireiTriggered,
            winnerName
          },
          logs: [...newLogs, ...existingLogs].slice(0, 40),
          updatedAt: Date.now()
        });
        return;
      }

      // OFFLINE UPDATE
      const dieVal = document.getElementById('specialDieValue');
      const banner = document.getElementById('turnResultBanner');
      const headline = document.getElementById('turnResultHeadline');
      const detail = document.getElementById('turnResultDetail');

      dieVal.textContent = rolled > 0 ? `+${rolled}` : `${rolled}`;
      banner.classList.remove('hidden');
      headline.textContent = headlineText;
      headline.style.color = isWin ? 'var(--emerald-main)' : 'var(--danger-main)';
      detail.textContent = detailText;

      if (isWin) AudioFX.win(); else AudioFX.lose();
      newLogs.reverse().forEach(l => addLog(l.text, l.color));

      renderPlayersBar();
      document.getElementById('activePlayerBalanceTop').textContent = formatCurrencyBreakdown(player.balance).headline;
      checkPostActionEvents(player, tokuseireiTriggered);
    }

    // --- POST ACTION CHECKS ---
    function checkPostActionEvents(activePlayer, alreadyTokuseirei = false) {
      const nextBtn = document.getElementById('nextTurnBtn');

      if (alreadyTokuseirei) {
        AudioFX.tokuseirei();
        renderPlayersBar();
        document.getElementById('activePlayerBalanceTop').textContent = '1 でけ';
        document.getElementById('tokuseireiOverlay').classList.add('open');
        nextBtn.textContent = activePlayer.isCpu ? `🤖 ${activePlayer.name} が次のターンへ進めています...` : '次の人のターンへ ➔';
        nextBtn.disabled = activePlayer.isCpu;
        nextBtn.onclick = () => advanceToNextTurn();
        return;
      }

      if (GAME_STATE.goalAmount > 0 && activePlayer.balance >= GAME_STATE.goalAmount) {
        nextBtn.textContent = '🏆 目標達成！結果発表へ ➔';
        nextBtn.disabled = false;
        nextBtn.onclick = () => showFinalResults(activePlayer);
        return;
      }

      if (activePlayer.isCpu) {
        nextBtn.textContent = `🤖 ${activePlayer.name} が次のターンへ進めています...`;
        nextBtn.disabled = true;
      } else {
        nextBtn.textContent = '次の人のターンへ ➔';
        nextBtn.disabled = false;
        nextBtn.onclick = () => advanceToNextTurn();
      }
    }

    function closeTokuseireiOverlay() {
      AudioFX.click();
      document.getElementById('tokuseireiOverlay').classList.remove('open');
    }

    async function advanceToNextTurn(isCpuAction = false) {
      if (GAME_STATE.isAnimating) return;
      if (!isCpuAction && !canIControlCurrentTurn()) return;

      AudioFX.click();
      resetCpuAutomation();
      const total = GAME_STATE.players.length;
      const nextIdx = (GAME_STATE.currentTurnIndex + GAME_STATE.turnDirection + total) % total;

      if (isOnlineMode()) {
        const nextPlayer = GAME_STATE.players[nextIdx];
        const roomRef = getRoomDocRef(GAME_STATE.roomCode);
        await updateDoc(roomRef, {
          currentTurnIndex: nextIdx,
          turnState: {
            subMode: nextPlayer.balance <= 0 ? 'debtChoice' : 'normal',
            betAmount: nextPlayer.balance > 0 ? Math.min(nextPlayer.balance, Math.max(1, Math.floor(nextPlayer.balance / 3))) : 3,
            selectedDiceCount: 3,
            selectedTargetNumber: 1,
            isDebtNormalBet: false,
            lastDiceResults: [],
            lastHitCount: null,
            lastSpecialResult: null,
            resultHeadline: '',
            resultDetail: '',
            isWin: false,
            eventId: null,
            tokuseireiTriggered: false,
            winnerName: null
          },
          updatedAt: Date.now()
        });
        return;
      }

      GAME_STATE.currentTurnIndex = nextIdx;
      startPlayerTurn();
    }

    function addLog(message, colorHex = '') {
      const logBox = document.getElementById('gameLogContainer');
      const entry = document.createElement('div');
      entry.className = 'log-item';
      if (colorHex) entry.style.color = colorHex;
      entry.textContent = message;
      logBox.prepend(entry);
    }

    // --- RESULTS & NAVIGATION ---
    function endGameManually() {
      if (isOnlineMode() && !amIHost()) {
        showNoticeDialog('オンライン対戦ではホストのみが途中終了・集計を行えます。');
        return;
      }
      showCustomDialog('現在の所持金で集計してゲームを終了しますか？', () => {
        if (isOnlineMode()) hostFinishOnlineGame(null);
        else showFinalResults(null);
      });
    }

    async function hostFinishOnlineGame(winnerName) {
      if (!isOnlineMode() || !amIHost()) return;
      const roomRef = getRoomDocRef(GAME_STATE.roomCode);
      await updateDoc(roomRef, {
        phase: 'result',
        'turnState.winnerName': winnerName || null,
        updatedAt: Date.now()
      });
    }

    function showFinalResults(winnerPlayer) {
      renderFinalResultsScreen(winnerPlayer);
    }

    function renderFinalResultsScreen(winnerPlayer) {
      GAME_STATE.phase = 'result';
      resetCpuAutomation();
      AudioFX.win();
      showScreen('resultScreen');

      const sorted = [...GAME_STATE.players].sort((a, b) => b.balance - a.balance);
      const topPlayer = winnerPlayer || sorted[0];

      document.getElementById('winnerBannerTitle').textContent = `🎉 優勝：${topPlayer.name}！`;
      document.getElementById('winnerBannerSub').textContent =
        winnerPlayer
          ? `目標の「${GAME_STATE.goalAmount}でけ」を見事達成しました！`
          : '最終資産ランキング発表！';

      const list = document.getElementById('finalRankingList');
      list.innerHTML = '';
      const medals = ['🥇', '🥈', '🥉', '4️⃣', '5️⃣', '6️⃣'];

      sorted.forEach((p, idx) => {
        const bd = formatCurrencyBreakdown(p.balance);
        const chipsHtml = bd.chips.map(c =>
          `<span class="currency-chip ${c.cls}">${c.icon}${c.label}</span>`
        ).join('');

        const row = document.createElement('div');
        row.className = 'sub-card';
        if (idx === 0) row.style.borderColor = 'var(--gold-main)';
        row.innerHTML = `
          <div style="display: flex; align-items: center; justify-content: space-between; margin-bottom: 6px;">
            <div style="display: flex; align-items: center; gap: 8px;">
              <span style="font-size: 22px;">${medals[idx] || '🏅'}</span>
              <strong style="font-size: 16px;">${p.name}</strong>
            </div>
            <strong style="font-size: 18px; color: ${p.balance <= 0 ? 'var(--danger-main)' : 'var(--gold-main)'};">
              ${bd.headline}
            </strong>
          </div>
          <div class="currency-chips-wrap">${chipsHtml}</div>
        `;
        list.appendChild(row);
      });
    }

    function openRulesModal() {
      AudioFX.click();
      document.getElementById('rulesModal').classList.add('open');
    }

    function closeRulesModal() {
      AudioFX.click();
      document.getElementById('rulesModal').classList.remove('open');
    }

    function confirmReturnToTitle() {
      if (document.getElementById('setupScreen').classList.contains('active')) return;
      showCustomDialog('現在のゲームを中断してタイトル画面に戻りますか？', () => {
        returnToTitleImmediate();
      });
    }

    function returnToTitleImmediate() {
      AudioFX.click();
      resetCpuAutomation();
      GAME_STATE.phase = 'setup';
      if (isOnlineMode()) leaveOnlineRoom();
      closeTokuseireiOverlay();
      document.getElementById('headerDirectionBadge').classList.add('hidden');
      showScreen('setupScreen');
    }

    function showCustomDialog(text, onConfirm) {
      const modal = document.getElementById('customDialogModal');
      document.getElementById('customDialogText').textContent = text;
      document.getElementById('customDialogCancelBtn').classList.remove('hidden');
      const confirmBtn = document.getElementById('customDialogConfirmBtn');
      confirmBtn.onclick = () => {
        closeCustomDialog();
        if (onConfirm) onConfirm();
      };
      modal.classList.add('open');
    }

    function showNoticeDialog(text) {
      const modal = document.getElementById('customDialogModal');
      document.getElementById('customDialogText').textContent = text;
      document.getElementById('customDialogCancelBtn').classList.add('hidden');
      const confirmBtn = document.getElementById('customDialogConfirmBtn');
      confirmBtn.onclick = () => closeCustomDialog();
      modal.classList.add('open');
    }

    function closeCustomDialog() {
      document.getElementById('customDialogModal').classList.remove('open');
    }

    // --- EXPOSE TO WINDOW ---
    Object.assign(window, {
      switchSetupMode,
      generateRandomRoomCode,
      copyRoomCodeToClipboard,
      joinOnlineRoom,
      leaveOnlineRoom,
      addCpuToOnlineLobby,
      removeLobbyMember,
      updateOnlineRoomGoal,
      hostStartOnlineGame,
      setPlayerCount,
      onPlayerTypeChange,
      startOfflinePreGame,
      selectJankenHand,
      executeCoinToss,
      enterMainGame,
      selectDiceCount,
      selectTargetNumber,
      chooseDebtMode,
      setBetAmount,
      setMaxBet,
      onBetInputChange,
      rollNormalDice,
      rollSpecialDice,
      closeTokuseireiOverlay,
      advanceToNextTurn,
      endGameManually,
      openRulesModal,
      closeRulesModal,
      confirmReturnToTitle,
      returnToTitleImmediate,
      closeCustomDialog
    });
  </script>
</body>
</html>