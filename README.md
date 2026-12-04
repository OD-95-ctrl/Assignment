# Assignment
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="theme-color" content="#101322" />
  <title>Study Quest — Student Study Planner</title>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Space+Grotesk:wght@400;500;600;700&display=swap');
    :root {
      --bg: #101322;
      --panel: #191d31;
      --panel-2: #20263d;
      --panel-3: #252c45;
      --line: rgba(255,255,255,.09);
      --text: #f4f5fb;
      --muted: #9ca4bf;
      --purple: #9c8cff;
      --purple-2: #7665e8;
      --mint: #66e0bd;
      --yellow: #ffd36e;
      --pink: #ff8fb2;
      --blue: #78b9ff;
      --danger: #ff7f89;
      --shadow: 0 18px 50px rgba(0,0,0,.22);
      --radius: 22px;
    }
    * { box-sizing: border-box; }
    html { scroll-behavior: smooth; }
    body {
      margin: 0;
      min-height: 100vh;
      color: var(--text);
      background:
        radial-gradient(circle at 13% 0%, rgba(118,101,232,.18), transparent 31rem),
        radial-gradient(circle at 98% 18%, rgba(102,224,189,.08), transparent 25rem),
        var(--bg);
      font-family: 'DM Sans', sans-serif;
    }
    button, input, select, textarea { font: inherit; }
    button { cursor: pointer; }
    .app { width: min(1380px, calc(100% - 44px)); margin: 0 auto; padding: 26px 0 48px; }
    .topbar { display: flex; align-items: center; justify-content: space-between; gap: 18px; margin-bottom: 28px; }
    .brand { display: flex; align-items: center; gap: 12px; font-family: 'Space Grotesk', sans-serif; font-weight: 700; letter-spacing: -.5px; font-size: 19px; }
    .brand-mark { width: 42px; height: 42px; display: grid; place-items: center; border-radius: 14px; background: linear-gradient(145deg, #a99cff, #7464e8); color: #17142d; font-size: 21px; box-shadow: 0 8px 24px rgba(126,105,235,.28); }
    .brand small { display: block; color: var(--muted); font: 500 10px 'DM Sans', sans-serif; letter-spacing: 1.4px; text-transform: uppercase; margin-top: 2px; }
    .top-actions { display: flex; align-items: center; gap: 10px; }
    .level-pill { display: flex; align-items: center; gap: 9px; padding: 9px 13px; background: rgba(156,140,255,.12); border: 1px solid rgba(156,140,255,.22); border-radius: 999px; color: #d5ceff; font-size: 12px; font-weight: 700; }
    .level-dot { width: 8px; height: 8px; background: var(--purple); border-radius: 50%; box-shadow: 0 0 12px var(--purple); }
    .icon-btn { border: 1px solid var(--line); background: var(--panel); color: var(--muted); width: 39px; height: 39px; border-radius: 13px; }
    .main-nav { display:flex; align-items:center; gap:7px; flex-wrap:wrap; }
    .main-nav a { color:#bfc5dc; text-decoration:none; padding:9px 11px; border:1px solid rgba(255,255,255,.07); background:rgba(25,29,49,.75); border-radius:11px; font-size:10px; font-weight:700; transition:.2s; }
    .main-nav a:hover { color:#fff; border-color:rgba(156,140,255,.45); background:rgba(156,140,255,.12); }
    .owner-demo-box { border:1px solid rgba(255,211,110,.22); background:linear-gradient(120deg,rgba(255,211,110,.08),rgba(156,140,255,.07)); border-radius:14px; padding:12px; display:flex; flex-direction:column; gap:7px; }
    .owner-demo-box strong { color:#ffe1a0; font:700 11px 'Space Grotesk',sans-serif; }
    .owner-demo-box small { color:#9ea7c2; font-size:9px; line-height:1.5; }
    .owner-demo-box code { color:#f8d990; background:rgba(0,0,0,.22); border-radius:5px; padding:2px 5px; }
    .owner-demo-btn { width:100%; background:linear-gradient(100deg,#ffdf8a,#f5ad59); color:#2b2030; }
    .dashboard-banner { display:flex; align-items:center; justify-content:space-between; gap:12px; margin:0 0 13px; }
    .dashboard-banner h2 { font:700 18px 'Space Grotesk',sans-serif; margin:0; }
    .dashboard-banner p { color:var(--muted); font-size:10px; margin:4px 0 0; }
    .demo-badge { color:#ffdf8a; background:rgba(255,211,110,.1); border:1px solid rgba(255,211,110,.2); padding:6px 9px; border-radius:99px; font-size:8px; font-weight:800; letter-spacing:.7px; white-space:nowrap; }
    .hero { display: grid; grid-template-columns: 1.55fr .8fr; gap: 20px; margin-bottom: 20px; }
    .hero-copy, .hero-character { border: 1px solid var(--line); border-radius: 27px; background: linear-gradient(135deg, rgba(37,43,68,.94), rgba(25,29,49,.94)); box-shadow: var(--shadow); overflow: hidden; }
    .hero-copy { position: relative; padding: 31px 34px; min-height: 215px; }
    .hero-copy:after { content: '✦'; position: absolute; right: 8%; top: 14px; font-size: 95px; color: rgba(156,140,255,.08); transform: rotate(12deg); }
    .eyebrow { color: var(--mint); font-size: 10px; font-weight: 700; text-transform: uppercase; letter-spacing: 1.8px; margin-bottom: 12px; }
    h1, h2, h3, p { margin-top: 0; }
    h1 { font: 700 clamp(28px, 4vw, 43px)/1.08 'Space Grotesk', sans-serif; letter-spacing: -1.7px; max-width: 620px; margin-bottom: 12px; }
    h1 span { color: var(--purple); }
    .hero-copy p { color: var(--muted); max-width: 600px; line-height: 1.6; font-size: 13px; margin-bottom: 20px; }
    .hero-progress { display: flex; align-items: center; gap: 12px; max-width: 450px; }
    .progress-track { height: 8px; background: rgba(255,255,255,.09); border-radius: 50px; flex: 1; overflow: hidden; }
    .progress-fill { height: 100%; width: 0%; background: linear-gradient(90deg, var(--purple), var(--mint)); border-radius: inherit; transition: width .35s ease; }
    .hero-progress strong { font-size: 11px; color: #d9d4ff; white-space: nowrap; }
    .hero-character { display: flex; align-items: center; justify-content: center; position: relative; padding: 20px; background: radial-gradient(circle at 50% 40%, rgba(156,140,255,.19), transparent 56%), linear-gradient(145deg, #252b45, #1a1e32); }
    .hero-character:before, .hero-character:after { content: ''; position: absolute; width: 170px; height: 170px; border: 1px solid rgba(156,140,255,.12); border-radius: 50%; }
    .hero-character:after { width: 220px; height: 220px; }
    .avatar-wrap { text-align: center; position: relative; z-index: 1; }
    .avatar { width: 110px; height: 110px; border-radius: 34px; display: grid; place-items: center; font-size: 61px; margin: 0 auto 10px; background: linear-gradient(145deg, #39345f, #272d4a); border: 1px solid rgba(255,255,255,.13); box-shadow: 0 16px 35px rgba(0,0,0,.28); transform: rotate(-4deg); }
    .avatar-name { font: 700 14px 'Space Grotesk', sans-serif; }
    .avatar-caption { font-size: 10px; color: var(--muted); margin-top: 4px; }
    .stats { display: grid; grid-template-columns: repeat(4, 1fr); gap: 13px; margin-bottom: 22px; }
    .stat { padding: 16px 17px; border: 1px solid var(--line); background: rgba(25,29,49,.82); border-radius: 18px; display: flex; align-items: center; gap: 13px; min-width: 0; }
    .stat-icon { width: 39px; height: 39px; flex: 0 0 39px; display: grid; place-items: center; border-radius: 13px; font-size: 18px; background: rgba(156,140,255,.13); }
    .stat:nth-child(2) .stat-icon { background: rgba(255,211,110,.13); }
    .stat:nth-child(3) .stat-icon { background: rgba(102,224,189,.12); }
    .stat:nth-child(4) .stat-icon { background: rgba(120,185,255,.13); }
    .stat-label { color: var(--muted); font-size: 10px; margin-bottom: 4px; }
    .stat-value { font: 700 21px 'Space Grotesk', sans-serif; letter-spacing: -.5px; }
    .stat-sub { color: #77809e; font-size: 9px; margin-top: 2px; }
    .section-head { display: flex; align-items: end; justify-content: space-between; gap: 15px; margin-bottom: 14px; }
    .section-head h2 { font: 700 19px 'Space Grotesk', sans-serif; letter-spacing: -.4px; margin: 0 0 4px; }
    .section-head p { color: var(--muted); font-size: 11px; margin: 0; }
    .muted-link { color: var(--purple); background: none; border: 0; font-size: 11px; font-weight: 700; }
    .setup-card, .panel { background: rgba(25,29,49,.88); border: 1px solid var(--line); border-radius: var(--radius); box-shadow: var(--shadow); }
    .setup-card { padding: 22px; margin-bottom: 22px; }
    .setup-grid { display: grid; grid-template-columns: 1.1fr 1fr 1fr; gap: 15px; }
    .field { display: flex; flex-direction: column; gap: 7px; min-width: 0; }
    .field label { color: #c8cce0; font-size: 10px; font-weight: 700; letter-spacing: .3px; }
    .field small { color: #78819f; font-size: 9px; line-height: 1.4; }
    input, select, textarea { width: 100%; color: var(--text); background: #111628; border: 1px solid rgba(255,255,255,.1); border-radius: 11px; padding: 11px 12px; outline: none; font-size: 11px; transition: border .2s, box-shadow .2s; }
    input:focus, select:focus, textarea:focus { border-color: rgba(156,140,255,.7); box-shadow: 0 0 0 3px rgba(156,140,255,.1); }
    input[type="date"]::-webkit-calendar-picker-indicator { filter: invert(.8); cursor: pointer; }
    input[type="time"]::-webkit-calendar-picker-indicator { filter: invert(.8); cursor: pointer; }
    select option { background: #171c30; }
    textarea { resize: vertical; min-height: 64px; line-height: 1.45; }
    .two-fields { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
    .setup-footer { display: flex; align-items: center; justify-content: space-between; gap: 12px; border-top: 1px solid var(--line); padding-top: 16px; margin-top: 17px; }
    .setup-note { color: var(--muted); font-size: 10px; line-height: 1.5; }
    .primary-btn { border: 0; padding: 12px 17px; border-radius: 12px; color: #17152c; background: linear-gradient(100deg, #b2a6ff, #8b7bf4); font-size: 11px; font-weight: 800; box-shadow: 0 8px 22px rgba(132,111,239,.2); transition: transform .2s, filter .2s; white-space: nowrap; }
    .primary-btn:hover { transform: translateY(-2px); filter: brightness(1.06); }
    .secondary-btn { padding: 10px 13px; border-radius: 11px; background: #252b43; color: #d3d5e5; border: 1px solid var(--line); font-size: 10px; font-weight: 700; }
    .workspace { display: grid; grid-template-columns: minmax(0, 1.45fr) minmax(310px, .8fr); gap: 20px; align-items: start; }
    .week-panel { padding: 21px; }
    .week-strip { display: grid; grid-template-columns: repeat(7, 1fr); gap: 7px; margin: 18px 0 17px; }
    .day-btn { padding: 10px 4px 9px; text-align: center; background: #13182a; border: 1px solid transparent; border-radius: 13px; color: var(--muted); min-width: 0; transition: .2s; }
    .day-btn:hover { border-color: rgba(156,140,255,.3); }
    .day-btn.active { background: rgba(156,140,255,.15); border-color: rgba(156,140,255,.5); color: white; }
    .day-name { font-size: 9px; font-weight: 700; display: block; }
    .day-date { display: block; font: 700 17px 'Space Grotesk', sans-serif; margin: 5px 0; }
    .day-count { font-size: 8px; color: #8992b0; }
    .day-btn.active .day-count { color: #c8beff; }
    .day-progress { width: 24px; height: 3px; margin: 7px auto 0; background: #303750; border-radius: 9px; overflow: hidden; }
    .day-progress span { display: block; height: 100%; background: var(--mint); border-radius: inherit; }
    .day-summary { display: flex; justify-content: space-between; align-items: center; padding: 12px 13px; background: #13182a; border-radius: 12px; margin-bottom: 11px; }
    .day-summary strong { font: 600 12px 'Space Grotesk', sans-serif; }
    .day-summary span { color: var(--muted); font-size: 9px; }
    .task-list { display: flex; flex-direction: column; gap: 9px; }
    .task { display: grid; grid-template-columns: 33px minmax(0,1fr) auto; align-items: center; gap: 11px; background: #20263c; border: 1px solid rgba(255,255,255,.055); border-radius: 14px; padding: 11px 12px; transition: .2s; }
    .task.done { opacity: .58; }
    .task.done .task-title { text-decoration: line-through; }
    .task-icon { width: 32px; height: 32px; display: grid; place-items: center; border-radius: 10px; background: rgba(156,140,255,.13); font-size: 14px; }
    .task:nth-child(3n) .task-icon { background: rgba(102,224,189,.12); }
    .task:nth-child(3n+2) .task-icon { background: rgba(255,211,110,.12); }
    .task-title { color: #e8e9f3; font-size: 11px; font-weight: 700; margin-bottom: 4px; }
    .task-meta { color: #858eaa; font-size: 9px; }
    .task-actions { display: flex; align-items: center; gap: 7px; }
    .task-time { font-size: 9px; color: #a9b1cb; white-space: nowrap; }
    .task-btn { width: 28px; height: 28px; border: 1px solid rgba(255,255,255,.1); border-radius: 9px; color: #d6d0ff; background: rgba(156,140,255,.12); }
    .task-btn:disabled { color: var(--mint); background: rgba(102,224,189,.1); cursor: default; }
    .empty-day { text-align: center; color: var(--muted); padding: 30px 12px; background: #13182a; border-radius: 14px; font-size: 11px; line-height: 1.6; }
    .right-column { display: flex; flex-direction: column; gap: 17px; }
    .timer-panel { padding: 21px; text-align: center; overflow: hidden; position: relative; }
    .timer-panel:before { content: ''; position: absolute; top: -110px; left: 50%; transform: translateX(-50%); width: 260px; height: 260px; border-radius: 50%; background: rgba(156,140,255,.09); filter: blur(5px); pointer-events: none; }
    .timer-top { position: relative; display: flex; justify-content: space-between; align-items: center; }
    .timer-top h3 { font: 700 15px 'Space Grotesk', sans-serif; margin: 0; }
    .phase-chip { border-radius: 99px; padding: 5px 8px; color: var(--mint); background: rgba(102,224,189,.1); font-size: 8px; font-weight: 800; letter-spacing: .8px; text-transform: uppercase; }
    .timer-subject { color: var(--muted); font-size: 10px; margin: 20px 0 9px; min-height: 14px; }
    .timer-ring { width: 190px; height: 190px; position: relative; display: grid; place-items: center; margin: 0 auto 15px; }
    .timer-ring svg { position: absolute; inset: 0; width: 100%; height: 100%; transform: rotate(-90deg); }
    .timer-ring circle { fill: none; stroke-width: 7; }
    .timer-track { stroke: rgba(255,255,255,.08); }
    .timer-progress { stroke: var(--purple); stroke-linecap: round; stroke-dasharray: 534.07; stroke-dashoffset: 0; transition: stroke-dashoffset .4s linear; filter: drop-shadow(0 0 5px rgba(156,140,255,.4)); }
    .timer-readout { position: relative; z-index: 1; }
    .timer-time { font: 700 43px 'Space Grotesk', sans-serif; letter-spacing: -2px; }
    .timer-caption { color: var(--muted); font-size: 9px; margin-top: 3px; }
    .timer-controls { display: flex; justify-content: center; gap: 8px; }
    .timer-controls .primary-btn { min-width: 105px; }
    .timer-controls .secondary-btn { min-width: 75px; }
    .timer-presets { display: flex; justify-content: center; gap: 6px; margin-top: 17px; }
    .preset { background: #13182a; border: 1px solid var(--line); color: #929bb7; border-radius: 9px; padding: 7px 10px; font-size: 9px; }
    .preset.active { background: rgba(156,140,255,.14); border-color: rgba(156,140,255,.38); color: #d8d2ff; }
    .timer-hint { color: #78819d; font-size: 9px; margin: 13px 0 0; line-height: 1.5; }
    .quest-panel { padding: 18px; background: linear-gradient(135deg, rgba(91,77,165,.28), rgba(25,29,49,.95)); }
    .quest-head { display: flex; justify-content: space-between; align-items: center; margin-bottom: 11px; }
    .quest-head h3 { font: 700 13px 'Space Grotesk', sans-serif; margin: 0; }
    .quest-tag { color: var(--yellow); font-size: 8px; font-weight: 800; letter-spacing: .7px; }
    .quest-text { color: #c4c7da; font-size: 10px; line-height: 1.55; margin-bottom: 12px; }
    .quest-progress-line { display: flex; align-items: center; gap: 9px; }
    .quest-progress-line .progress-track { height: 6px; }
    .quest-progress-line span { color: #d5d0ff; font-size: 9px; white-space: nowrap; }
    .rewards-panel { padding: 19px; }
    .rewards-head { display: flex; align-items: center; justify-content: space-between; margin-bottom: 13px; }
    .rewards-head h3 { font: 700 14px 'Space Grotesk', sans-serif; margin: 0; }
    .rewards-head span { color: var(--muted); font-size: 9px; }
    .reward-list { display: grid; grid-template-columns: repeat(3, 1fr); gap: 8px; }
    .reward { padding: 10px 5px 9px; border: 1px solid var(--line); background: #13182a; border-radius: 12px; text-align: center; min-width: 0; }
    .reward.locked { filter: grayscale(1); opacity: .48; }
    .reward-emoji { font-size: 22px; display: block; margin-bottom: 6px; }
    .reward-name { display: block; color: #d7d9e8; font-size: 8px; font-weight: 700; }
    .reward-level { display: block; color: #818aa6; font-size: 8px; margin-top: 3px; }
    .tip-panel { display: flex; gap: 11px; align-items: flex-start; padding: 14px 15px; border: 1px solid rgba(102,224,189,.14); border-radius: 15px; background: rgba(102,224,189,.055); }
    .tip-icon { font-size: 18px; }
    .tip-panel strong { display: block; color: #a5f1d9; font-size: 10px; margin-bottom: 4px; }
    .tip-panel p { color: #9ca9b7; font-size: 9px; line-height: 1.5; margin: 0; }
    .footer { display: flex; justify-content: space-between; gap: 20px; color: #68718d; font-size: 9px; margin-top: 24px; padding: 0 3px; }
    .toast { position: fixed; right: 22px; bottom: 22px; max-width: min(340px, calc(100vw - 44px)); padding: 13px 16px; background: #292f4a; color: #f5f3ff; border: 1px solid rgba(156,140,255,.35); border-radius: 13px; box-shadow: var(--shadow); font-size: 11px; z-index: 20; opacity: 0; transform: translateY(12px); pointer-events: none; transition: .25s; }
    .toast.show { opacity: 1; transform: translateY(0); }
    .hidden { display: none !important; }
    @media (max-width: 980px) {
      .hero { grid-template-columns: 1fr .65fr; }
      .workspace { grid-template-columns: 1fr; }
      .right-column { display: grid; grid-template-columns: 1fr 1fr; align-items: start; }
      .timer-panel { grid-row: span 2; }
      .setup-grid { grid-template-columns: repeat(2, 1fr); }
    }
    @media (max-width: 650px) {
      .app { width: min(100% - 26px, 560px); padding-top: 16px; }
      .topbar { margin-bottom: 18px; flex-wrap:wrap; }
      .main-nav { order:3; width:100%; overflow-x:auto; flex-wrap:nowrap; padding-bottom:3px; }
      .main-nav a { white-space:nowrap; }
      .brand { font-size: 16px; }
      .level-pill { font-size: 9px; padding: 8px 10px; }
      .hero { grid-template-columns: 1fr; gap: 12px; }
      .hero-copy { padding: 25px 22px; min-height: 0; }
      .hero-character { min-height: 165px; }
      .avatar { width: 84px; height: 84px; font-size: 46px; border-radius: 27px; }
      .stats { grid-template-columns: repeat(2, 1fr); gap: 9px; }
      .stat { padding: 12px; gap: 9px; }
      .stat-icon { width: 33px; height: 33px; flex-basis: 33px; font-size: 15px; }
      .stat-value { font-size: 18px; }
      .setup-card, .week-panel, .timer-panel, .rewards-panel { padding: 16px; }
      .setup-grid { grid-template-columns: 1fr; }
      .setup-footer { align-items: stretch; flex-direction: column; }
      .setup-footer .primary-btn { width: 100%; }
      .right-column { display: flex; }
      .week-strip { gap: 4px; }
      .day-btn { padding: 9px 2px 8px; border-radius: 10px; }
      .day-name { font-size: 8px; }
      .day-date { font-size: 15px; }
      .task { grid-template-columns: 30px minmax(0,1fr) auto; gap: 8px; padding: 10px 8px; }
      .task-time { display: none; }
      .section-head h2 { font-size: 17px; }
      .footer { flex-direction: column; gap: 7px; }
    }

    /* Character creation, daily missions, test arena and avatar evolution */
    .hero-character { --hero-accent: #9c8cff; }
    .avatar { position: relative; background: radial-gradient(circle at 50% 25%, color-mix(in srgb, var(--hero-accent) 42%, #39345f), #242943 76%); border-color: color-mix(in srgb, var(--hero-accent) 48%, transparent); box-shadow: 0 0 0 7px color-mix(in srgb, var(--hero-accent) 10%, transparent), 0 16px 35px rgba(0,0,0,.28); transform: none; animation: heroFloat 3.5s ease-in-out infinite; }
    .avatar-core { font-size: 58px; line-height: 1; filter: drop-shadow(0 7px 8px rgba(0,0,0,.25)); }
    .avatar-stage, .avatar-outfit, .avatar-skill { position: absolute; display: grid; place-items: center; width: 30px; height: 30px; border-radius: 11px; font-size: 17px; background: #171c30; border: 1px solid rgba(255,255,255,.18); box-shadow: 0 5px 13px rgba(0,0,0,.28); }
    .avatar-stage { top: -8px; right: -8px; }
    .avatar-outfit { left: -8px; bottom: -7px; }
    .avatar-skill { right: -8px; bottom: -7px; width: 25px; height: 25px; font-size: 13px; }
    .avatar-rankline { margin-top: 9px; color: #d8d1ff; font-size: 9px; font-weight: 800; letter-spacing: 1.1px; }
    .avatar-gearline { color: var(--muted); font-size: 9px; margin-top: 4px; min-height: 12px; }
    @keyframes heroFloat { 0%,100% { transform: translateY(0) rotate(-2deg); } 50% { transform: translateY(-5px) rotate(2deg); } }
    .hero-creator { border: 1px solid rgba(156,140,255,.18); background: linear-gradient(120deg, rgba(156,140,255,.08), rgba(102,224,189,.035)); border-radius: 17px; padding: 17px; margin-bottom: 17px; }
    .creator-heading { display: flex; align-items: center; gap: 9px; margin-bottom: 13px; }
    .creator-heading span { font-size: 20px; }
    .creator-heading strong { display: block; font: 700 13px 'Space Grotesk', sans-serif; }
    .creator-heading small { display: block; color: var(--muted); font-size: 9px; margin-top: 3px; }
    .creator-fields { display: grid; grid-template-columns: 1.2fr 1fr .6fr auto; gap: 10px; align-items: end; }
    .creator-fields .field label { font-size: 9px; }
    input[type="color"] { height: 37px; padding: 4px; cursor: pointer; }
    .growth-grid { display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 17px; margin-top: 21px; align-items: stretch; }
    .growth-grid .panel { padding: 19px; min-width: 0; }
    .growth-title { display: flex; justify-content: space-between; align-items: center; gap: 8px; margin-bottom: 5px; }
    .growth-title h3 { font: 700 15px 'Space Grotesk', sans-serif; margin: 0; }
    .growth-sub { color: var(--muted); font-size: 9px; line-height: 1.5; margin-bottom: 14px; }
    .mission-list { display: flex; flex-direction: column; gap: 8px; }
    .mission { display: grid; grid-template-columns: 34px minmax(0,1fr) auto; align-items: center; gap: 9px; padding: 10px; background: #13182a; border: 1px solid rgba(255,255,255,.06); border-radius: 13px; }
    .mission.completed { border-color: rgba(102,224,189,.22); background: rgba(102,224,189,.06); }
    .mission-icon { width: 32px; height: 32px; display: grid; place-items: center; background: rgba(156,140,255,.13); border-radius: 10px; font-size: 15px; }
    .mission-name { color: #e8e9f3; font-weight: 700; font-size: 10px; margin-bottom: 3px; }
    .mission-desc { color: #8790ac; font-size: 8px; line-height: 1.35; }
    .mission-action { border: 1px solid rgba(156,140,255,.25); background: rgba(156,140,255,.13); color: #d8d1ff; border-radius: 9px; padding: 7px 8px; font-size: 9px; font-weight: 800; white-space: nowrap; }
    .mission-action:disabled { color: var(--mint); background: rgba(102,224,189,.1); border-color: rgba(102,224,189,.15); cursor: default; }
    .mission-summary { display: flex; justify-content: space-between; align-items: center; margin: 12px 0 8px; color: var(--muted); font-size: 9px; }
    .mission-summary strong { color: #d8d1ff; }
    .test-form { display: grid; grid-template-columns: 1fr 1fr; gap: 9px; }
    .test-form .field:first-child, .test-form .field:nth-child(2) { grid-column: 1 / -1; }
    .test-form .field label { font-size: 9px; }
    .test-form input, .test-form select { padding: 9px 10px; }
    .test-form .primary-btn { grid-column: 1 / -1; }
    .test-average { display: flex; align-items: center; justify-content: space-between; padding: 10px 11px; background: #13182a; border-radius: 12px; margin: 13px 0 9px; }
    .test-average span { font-size: 9px; color: var(--muted); }
    .test-average strong { color: var(--mint); font: 700 17px 'Space Grotesk', sans-serif; }
    .test-history { display: flex; flex-direction: column; gap: 7px; max-height: 175px; overflow: auto; }
    .test-entry { display: flex; justify-content: space-between; align-items: center; gap: 8px; padding: 8px 9px; background: #13182a; border-radius: 10px; }
    .test-entry strong { display: block; color: #e5e6f2; font-size: 9px; }
    .test-entry small { display: block; color: #818aa6; font-size: 8px; margin-top: 3px; }
    .test-score { color: var(--mint); font: 700 11px 'Space Grotesk', sans-serif; white-space: nowrap; }
    .no-tests { color: #818aa6; font-size: 9px; line-height: 1.5; padding: 11px; text-align: center; background: #13182a; border-radius: 10px; }
    .evolution-score { display: flex; align-items: center; justify-content: space-between; gap: 10px; margin: 11px 0 7px; }
    .evolution-score strong { font: 700 26px 'Space Grotesk', sans-serif; color: #e4ddff; }
    .evolution-score span { font-size: 9px; color: var(--muted); }
    .evolution-track { height: 10px; background: #111628; border-radius: 30px; overflow: hidden; border: 1px solid rgba(255,255,255,.06); }
    .evolution-fill { height: 100%; width: 0; border-radius: inherit; background: linear-gradient(90deg, var(--purple), var(--mint), var(--yellow)); transition: width .5s ease; }
    .evolution-next { color: #a8f1d8; font-size: 9px; margin: 8px 0 14px; line-height: 1.45; }
    .evolution-metrics { display: flex; flex-direction: column; gap: 10px; }
    .metric-row { display: grid; grid-template-columns: minmax(0,1fr) auto; gap: 6px 9px; align-items: center; }
    .metric-label { color: #c9cce0; font-size: 9px; }
    .metric-value { color: #a8b0ca; font-size: 8px; }
    .metric-track { grid-column: 1 / -1; height: 5px; background: #111628; border-radius: 20px; overflow: hidden; }
    .metric-fill { height: 100%; background: linear-gradient(90deg, #8575ed, #69dcb9); border-radius: inherit; }
    .reward-list { grid-template-columns: repeat(2, 1fr); }
    .reward { padding: 9px 5px; }
    .reward.reward-button { color: inherit; width: 100%; cursor: pointer; transition: .18s; }
    .reward.reward-button:not(:disabled):hover { border-color: rgba(156,140,255,.5); transform: translateY(-2px); }
    .reward.reward-button:disabled { cursor: not-allowed; }
    .reward-status { display: block; color: #a9a1ff; font-size: 7px; font-weight: 800; margin-top: 5px; letter-spacing: .4px; }
    .reward:not(.locked) .reward-status { color: var(--mint); }
    .vault-note { color: #818aa6; font-size: 8px; line-height: 1.4; margin: 10px 0 0; }
    @media (max-width: 1050px) { .growth-grid { grid-template-columns: 1fr 1fr; } .evolution-panel { grid-column: 1 / -1; } }
    @media (max-width: 760px) { .creator-fields { grid-template-columns: 1fr 1fr; } .creator-fields .primary-btn { grid-column: 1 / -1; } .growth-grid { grid-template-columns: 1fr; } .evolution-panel { grid-column: auto; } }
    @media (prefers-reduced-motion: reduce) { .avatar { animation: none; } * { scroll-behavior: auto !important; transition-duration: .01ms !important; } }



    /* Registration slide, study analytics and weekly map */
    .welcome-screen { position: fixed; inset: 0; z-index: 100; display: grid; place-items: center; padding: 22px; overflow-y: auto; background: radial-gradient(circle at 12% 12%, rgba(156,140,255,.2), transparent 32rem), radial-gradient(circle at 90% 80%, rgba(102,224,189,.11), transparent 27rem), #0b0e1c; }
    .welcome-screen.hidden { display: none; }
    .register-stars { position: absolute; inset: 5% 0 auto; text-align: center; color: rgba(210,204,255,.25); font-size: 28px; letter-spacing: 18px; pointer-events: none; }
    .register-card { width: min(100%, 940px); display: grid; grid-template-columns: 1fr .9fr; overflow: hidden; border: 1px solid rgba(255,255,255,.12); border-radius: 28px; background: linear-gradient(135deg, rgba(34,39,65,.98), rgba(17,21,38,.98)); box-shadow: 0 28px 90px rgba(0,0,0,.48); }
    .register-story { padding: 43px 38px; background: radial-gradient(circle at 78% 18%, rgba(156,140,255,.16), transparent 20rem), linear-gradient(145deg, rgba(110,94,202,.18), rgba(16,20,37,.1)); }
    .register-brand { color: #e4dfff; font: 700 14px 'Space Grotesk', sans-serif; letter-spacing: 1.2px; }
    .register-brand span { display: inline-grid; place-items: center; width: 28px; height: 28px; border-radius: 9px; background: linear-gradient(145deg,#b2a6ff,#7665e8); color: #17142d; margin-right: 7px; }
    .register-kicker { margin-top: 54px; color: var(--mint); font-size: 9px; font-weight: 800; letter-spacing: 2px; }
    .register-story h1 { margin: 13px 0; font: 700 clamp(31px,4vw,48px)/1.07 'Space Grotesk', sans-serif; letter-spacing: -1.8px; }
    .register-story h1 span { color: var(--purple); }
    .register-story > p { color: #aab1c9; font-size: 12px; line-height: 1.7; max-width: 390px; margin-bottom: 26px; }
    .register-feature { display: flex; gap: 12px; align-items: center; margin-top: 15px; }
    .register-feature > span { display: grid; place-items: center; width: 36px; height: 36px; flex: 0 0 36px; border-radius: 12px; background: rgba(156,140,255,.12); font-size: 17px; }
    .register-feature strong { display: block; color: #e6e7f3; font-size: 11px; }
    .register-feature small { display: block; margin-top: 3px; color: #838da9; font-size: 9px; }
    .register-form { display: flex; flex-direction: column; gap: 13px; padding: 34px 32px; background: rgba(12,16,30,.45); }
    .register-form-head { margin-bottom: 1px; }
    .register-step { color: var(--mint); font-size: 8px; font-weight: 800; letter-spacing: 1.5px; }
    .register-form-head h2 { margin: 8px 0 5px; font: 700 22px 'Space Grotesk',sans-serif; }
    .register-form-head p { color: var(--muted); font-size: 9px; line-height: 1.5; margin: 0; }
    .register-avatar-preview { align-self: center; display: grid; place-items: center; width: 68px; height: 68px; margin: 2px 0; border-radius: 22px; background: radial-gradient(circle at 50% 20%, color-mix(in srgb, var(--register-accent,#9c8cff) 42%, #39345f), #242943 76%); border: 1px solid color-mix(in srgb, var(--register-accent,#9c8cff) 55%, transparent); box-shadow: 0 0 0 7px color-mix(in srgb, var(--register-accent,#9c8cff) 10%, transparent); font-size: 37px; }
    .register-form .field { gap: 6px; }
    .register-form input, .register-form select { padding: 10px 11px; }
    .color-choice { display: flex; align-items: center; gap: 10px; color: var(--muted); font-size: 9px; }
    .color-choice input { width: 50px; height: 36px; padding: 3px; }
    .register-submit { width: 100%; margin-top: 2px; padding: 14px 16px; }
    .register-privacy { color: #737d9c; font-size: 8px; line-height: 1.5; text-align: center; }
    .study-chart-panel, .weekly-map-panel { padding: 22px; margin-top: 20px; }
    .chart-period { color: #c7bdff; background: rgba(156,140,255,.1); border: 1px solid rgba(156,140,255,.17); border-radius: 99px; padding: 7px 10px; font-size: 8px; font-weight: 800; letter-spacing: .7px; white-space: nowrap; }
    .study-chart { min-height: 178px; display: grid; grid-template-columns: repeat(7,minmax(0,1fr)); gap: 12px; align-items: end; padding: 15px 10px 0; border-radius: 15px; background: repeating-linear-gradient(to top, transparent 0, transparent 42px, rgba(255,255,255,.045) 43px, transparent 44px), #13182a; }
    .chart-col { min-width: 0; height: 154px; display: flex; flex-direction: column; justify-content: end; align-items: center; gap: 7px; }
    .chart-value { color: #cbd0e3; font: 700 9px 'Space Grotesk',sans-serif; white-space: nowrap; }
    .chart-bar-track { display: flex; align-items: end; width: min(100%,43px); height: 112px; overflow: hidden; border-radius: 9px 9px 3px 3px; background: rgba(255,255,255,.035); }
    .chart-bar-fill { position: relative; width: 100%; min-height: 3px; border-radius: 8px 8px 2px 2px; background: linear-gradient(180deg,#a99aff,#7465e8 57%,#55cda9); box-shadow: 0 0 15px rgba(156,140,255,.14); transition: height .35s ease; }
    .chart-col.today .chart-bar-fill { background: linear-gradient(180deg,#ffe08e,#ff9f87 56%,#9b82ff); }
    .chart-day { color: #8f98b4; font-size: 8px; font-weight: 700; white-space: nowrap; }
    .chart-col.today .chart-day { color: #e1d9ff; }
    .chart-foot { display: flex; justify-content: space-between; align-items: center; gap: 10px; padding: 12px 2px 0; color: var(--muted); font-size: 9px; }
    .chart-foot strong { color: #d9d3ff; }
    .chart-key { display: inline-block; width: 8px; height: 8px; margin-right: 6px; border-radius: 3px; background: var(--purple); }
    .table-scroll { overflow-x: auto; border: 1px solid rgba(255,255,255,.07); border-radius: 14px; }
    .weekly-table { width: 100%; min-width: 820px; border-collapse: collapse; font-size: 9px; }
    .weekly-table th { padding: 12px 11px; color: #a9a2d9; background: #13182a; font-size: 8px; letter-spacing: .8px; text-align: left; white-space: nowrap; }
    .weekly-table td { padding: 11px; border-top: 1px solid rgba(255,255,255,.055); color: #cfd2e2; vertical-align: top; line-height: 1.45; }
    .weekly-table tr:hover td { background: rgba(156,140,255,.035); }
    .weekly-table .day-cell { color: #e9e7fb; font-weight: 800; white-space: nowrap; }
    .weekly-table .time-cell { color: #bdb4ff; white-space: nowrap; font-weight: 700; }
    .weekly-table .subject-cell { color: #e3e3ef; font-weight: 700; min-width: 110px; }
    .weekly-table .method-cell { color: #a5e9d5; min-width: 145px; }
    .weekly-table .goal-cell { min-width: 220px; color: #aab1c9; }
    .weekly-table .status-cell { white-space: nowrap; }
    .table-status { display: inline-block; padding: 5px 7px; border-radius: 8px; color: #aaa2e9; background: rgba(156,140,255,.1); font-size: 8px; font-weight: 800; }
    .table-status.done { color: var(--mint); background: rgba(102,224,189,.1); }
    .table-status.review { color: var(--yellow); background: rgba(255,211,110,.1); }
    .table-empty { text-align: center; color: var(--muted) !important; padding: 24px !important; }
    .weekly-note { margin-top: 12px; color: #8d97b3; font-size: 9px; line-height: 1.6; }
    @media (max-width: 760px) { .register-card { grid-template-columns: 1fr; max-width: 520px; } .register-story { padding: 26px 25px 19px; } .register-kicker { margin-top: 24px; } .register-story h1 { font-size: 34px; } .register-story > p { margin-bottom: 16px; } .register-feature { display: none; } .register-form { padding: 24px 25px; } .study-chart-panel, .weekly-map-panel { padding: 16px; } .study-chart { gap: 6px; padding-inline: 5px; } .chart-bar-track { width: min(100%,30px); } .chart-foot { align-items: flex-start; flex-direction: column; } }
    @media (max-width: 400px) { .welcome-screen { padding: 10px; } .register-story { padding: 22px 20px 15px; } .register-form { padding: 20px; } .chart-value { font-size: 8px; } .chart-day { font-size: 7px; } }


    /* Original collectible study-pet companions (inspired by game companion systems, not copied characters) */
    .visually-hidden-select { position:absolute !important; width:1px !important; height:1px !important; padding:0 !important; margin:-1px !important; overflow:hidden !important; clip:rect(0,0,0,0) !important; white-space:nowrap !important; border:0 !important; }
    .pet-select-grid { display:grid; grid-template-columns:repeat(3,minmax(0,1fr)); gap:7px; }
    .pet-select-card { min-width:0; min-height:142px; display:flex; flex-direction:column; align-items:center; justify-content:flex-end; gap:3px; padding:7px 5px 9px; border:1px solid rgba(255,255,255,.09); border-radius:14px; color:#eef0fb; background:radial-gradient(ellipse at 50% 38%,rgba(130,113,225,.18),transparent 64%),linear-gradient(155deg,#1b2038,#101526); transition:transform .18s,border-color .18s,background .18s,box-shadow .18s; overflow:hidden; position:relative; }
    .pet-select-card:before { content:""; position:absolute; inset:auto 15% 42px; height:25px; border-radius:50%; background:var(--pet-glow,rgba(156,140,255,.35)); filter:blur(16px); opacity:.65; }
    .pet-select-card:hover { transform:translateY(-3px); border-color:rgba(156,140,255,.55); }
    .pet-select-card.selected { border-color:var(--register-accent,#9c8cff); background:radial-gradient(ellipse at 50% 38%,rgba(156,140,255,.27),transparent 64%),linear-gradient(155deg,#292449,#111628); box-shadow:inset 0 0 0 1px rgba(156,140,255,.18),0 0 20px rgba(156,140,255,.17); }
    .pet-select-art { width:100%; height:91px; display:flex; align-items:flex-end; justify-content:center; position:relative; z-index:1; }
    .pet-select-art svg { width:92px; height:100px; overflow:visible; filter:drop-shadow(0 7px 8px rgba(0,0,0,.42)); }
    .pet-select-card strong { position:relative; z-index:1; font-size:9px; white-space:nowrap; }
    .pet-select-card small { position:relative; z-index:1; color:#aeb6d1; font-size:7px; white-space:nowrap; }
    .register-avatar-preview { position:relative; width:126px; height:122px; margin:-3px auto 9px; border-radius:30px; border:1px solid rgba(172,155,255,.25); background:radial-gradient(ellipse at 50% 55%,rgba(156,140,255,.2),transparent 68%),linear-gradient(150deg,rgba(34,39,67,.8),rgba(12,17,31,.9)); display:flex; flex-direction:column; align-items:center; justify-content:center; gap:0; overflow:visible; font-size:unset; animation:petHover 3.2s ease-in-out infinite; box-shadow:inset 0 0 22px rgba(156,140,255,.09),0 9px 25px rgba(0,0,0,.18); }
    .pet-preview-art { width:118px; height:116px; display:flex; align-items:center; justify-content:center; filter:drop-shadow(0 8px 8px rgba(0,0,0,.25)); }
    .pet-preview-art svg { width:116px; height:120px; overflow:visible; }
    .pet-preview-label { position:absolute; bottom:-10px; left:50%; transform:translateX(-50%); background:#111628; border:1px solid rgba(255,255,255,.14); border-radius:99px; padding:4px 8px; color:#d9d2ff; font-size:7px; font-weight:900; letter-spacing:.8px; white-space:nowrap; z-index:2; }
    .avatar { width:132px; height:132px; border-radius:42px; overflow:visible; display:grid; place-items:center; isolation:isolate; }
    .avatar:before { content:""; position:absolute; inset:-13px; border:1px solid color-mix(in srgb,var(--hero-accent) 38%,transparent); border-radius:47px; opacity:.35; z-index:-1; transition:all .45s ease; }
    .avatar:after { content:"✦"; position:absolute; top:-18px; left:12px; font-size:15px; color:#fff0b7; text-shadow:0 0 12px var(--hero-accent); opacity:.55; }
    .avatar-core { width:100%; height:100%; display:flex; align-items:center; justify-content:center; transition:transform .45s ease,filter .45s ease; }
    .avatar-core svg { width:134px; height:146px; overflow:visible; }
    .avatar.pet-evo-0 .avatar-core { transform:scale(.87); }
    .avatar.pet-evo-1:before { border-width:2px; border-style:dashed; opacity:.65; }
    .avatar.pet-evo-1 .avatar-core { transform:scale(.94); }
    .avatar.pet-evo-2:before { inset:-16px; border-width:2px; opacity:.8; box-shadow:0 0 20px color-mix(in srgb,var(--hero-accent) 28%,transparent); }
    .avatar.pet-evo-2 .avatar-core { transform:scale(1.02); filter:drop-shadow(0 0 9px color-mix(in srgb,var(--hero-accent) 60%,transparent)); }
    .avatar.pet-evo-3:before { inset:-18px; border-width:3px; border-style:double; opacity:.9; box-shadow:0 0 26px color-mix(in srgb,var(--hero-accent) 34%,transparent); }
    .avatar.pet-evo-3 .avatar-core { transform:scale(1.08); filter:drop-shadow(0 0 12px color-mix(in srgb,var(--hero-accent) 70%,transparent)); }
    .avatar.pet-evo-4:before,.avatar.pet-evo-5:before,.avatar.pet-evo-6:before { inset:-21px; border-width:3px; border-style:double; opacity:1; box-shadow:0 0 34px color-mix(in srgb,var(--hero-accent) 52%,transparent); animation:petOrbit 8s linear infinite; }
    .avatar.pet-evo-4 .avatar-core,.avatar.pet-evo-5 .avatar-core,.avatar.pet-evo-6 .avatar-core { transform:scale(1.12); filter:drop-shadow(0 0 15px color-mix(in srgb,var(--hero-accent) 78%,transparent)); }
    .avatar.pet-evo-5:after,.avatar.pet-evo-6:after { content:"✦  ✧"; top:-22px; left:auto; right:-18px; font-size:17px; opacity:1; }
    .avatar.pet-evo-6:before { border-color:#ffe39a; box-shadow:0 0 42px rgba(255,220,125,.42); }
    .pet-streak-line { margin-top:7px; color:#ffd98a; font-size:8px; font-weight:800; letter-spacing:.2px; }
    .pet-select-hint { color:#838da9; font-size:8px; line-height:1.4; margin-top:2px; }
    @keyframes petHover { 0%,100% { transform:translateY(0) rotate(-2deg); } 50% { transform:translateY(-5px) rotate(2deg); } }
    @keyframes petOrbit { to { transform:rotate(360deg); } }
    @media(max-width:430px) { .pet-select-grid { grid-template-columns:repeat(2,minmax(0,1fr)); } .avatar { width:112px; height:112px; } .avatar-core svg { width:116px; height:128px; } .pet-select-art svg { width:84px; height:92px; } }

  </style>
</head>
<body>
  <section class="welcome-screen" id="registrationScreen" aria-labelledby="registerTitle">
    <div class="register-stars" aria-hidden="true">✦　·　✧　　✦　·　✧　✦</div>
    <div class="register-card">
      <div class="register-story">
        <div class="register-brand"><span>✦</span> STUDY QUEST</div>
        <div class="register-kicker">YOUR STORY STARTS HERE</div>
        <h1 id="registerTitle">Study hard.<br /><span>Become legendary.</span></h1>
        <p>Adopt a battle-ready study buddy with its own outfit, gear and personality. Train it with focused sessions, daily missions and practice tests to unlock new looks and evolution forms.</p>
        <div class="register-feature"><span>⚡</span><div><strong>Earn XP</strong><small>Turn real study sessions into progress.</small></div></div>
        <div class="register-feature"><span>🧠</span><div><strong>Master your subjects</strong><small>Follow a plan built around your exam and toughest subject.</small></div></div>
        <div class="register-feature"><span>👑</span><div><strong>Evolve your pet</strong><small>Unlock pet accessories, aura effects and new evolution forms.</small></div></div>
      </div>
      <form class="register-form" id="registerForm">
        <div class="register-form-head"><span class="register-step">PLAYER REGISTRATION · 01</span><h2>Create your player</h2><p>Your profile is saved on this device. No password or online account is needed.</p></div>
        <div class="register-avatar-preview" id="registerAvatarPreview" aria-label="Selected pet preview"><span class="pet-preview-art"></span><span class="pet-preview-label">LV. 1 BUDDY</span></div>
        <div class="field"><label for="registerName">STUDENT NAME / PLAYER NAME</label><input id="registerName" maxlength="20" placeholder="What should we call you?" autocomplete="nickname" required /></div>
        <div class="field"><label for="registerCourse">CLASS / COURSE</label><select id="registerCourse"><option value="High school">High school</option><option value="Junior college">Junior college</option><option value="Undergraduate" selected>Undergraduate</option><option value="Postgraduate">Postgraduate</option><option value="Other">Other</option></select></div>
        <div class="field"><label>CHOOSE YOUR COMPANION PET</label>
          <small class="pet-select-hint">Choose your buddy — each one has a unique look and study specialty.</small>
          <div class="pet-select-grid" id="registerPetGrid" role="group" aria-label="Choose your study companion">
            <button class="pet-select-card selected" type="button" data-pet="fox" aria-pressed="true"><span class="pet-select-art" data-pet-art="fox"></span><strong>Ember Fox</strong><small>Quick recall</small></button>
            <button class="pet-select-card" type="button" data-pet="owl" aria-pressed="false"><span class="pet-select-art" data-pet-art="owl"></span><strong>Nova Owl</strong><small>Deep focus</small></button>
            <button class="pet-select-card" type="button" data-pet="dragon" aria-pressed="false"><span class="pet-select-art" data-pet-art="dragon"></span><strong>Blaze Dragon</strong><small>Practice power</small></button>
            <button class="pet-select-card" type="button" data-pet="wolf" aria-pressed="false"><span class="pet-select-art" data-pet-art="wolf"></span><strong>Frost Wolf</strong><small>Streak guardian</small></button>
            <button class="pet-select-card" type="button" data-pet="panda" aria-pressed="false"><span class="pet-select-art" data-pet-art="panda"></span><strong>Bamboo Panda</strong><small>Calm learning</small></button>
            <button class="pet-select-card" type="button" data-pet="robot" aria-pressed="false"><span class="pet-select-art" data-pet-art="robot"></span><strong>Byte Bot</strong><small>Logic boost</small></button>
          </div>
          <select id="registerClass" class="visually-hidden-select" aria-label="Selected companion pet">
            <option value="fox">Ember Fox</option><option value="owl">Nova Owl</option><option value="dragon">Blaze Dragon</option><option value="wolf">Frost Wolf</option><option value="panda">Bamboo Panda</option><option value="robot">Byte Bot</option>
          </select>
        </div>
        <div class="field"><label for="registerColor">PICK YOUR AURA COLOUR</label><div class="color-choice"><input id="registerColor" type="color" value="#9c8cff" aria-label="Choose your aura colour" /><span>Make your hero yours.</span></div></div>
        <button class="primary-btn register-submit" type="submit">CREATE MY HERO & ENTER →</button>
        <div class="owner-demo-box">
          <strong>👑 OWNER DEMO ACCOUNT</strong>
          <small>Demo ID: <code>owner@studyquest.demo</code> · Local demo access (no password needed). Loads sample XP, streaks, tests and a 7-day study graph so you can explore the dashboard.</small>
          <button class="primary-btn owner-demo-btn" type="button" id="ownerDemoButton">Launch owner demo dashboard →</button>
        </div>
        <small class="register-privacy">✦ Your name and study records stay in this browser's local storage. This demo does not create an online account or sync between devices.</small>
      </form>
    </div>
  </section>

  <div class="app">
    <header class="topbar">
      <div class="brand"><div class="brand-mark">✦</div><div>STUDY QUEST<small>level up your learning</small></div></div>
      <nav class="main-nav" aria-label="Main navigation">
        <a href="#dashboard">⌂ Dashboard</a><a href="#setup">✦ Study plan</a><a href="#studyGraph">▥ Study graph</a><a href="#testArena">⚔ Test arena</a><a href="#petProgress">♛ Pet progress</a>
      </nav>
      <div class="top-actions"><div class="level-pill"><span class="level-dot"></span><span id="topLevel">LEVEL 1 · ROOKIE</span></div><button class="icon-btn" id="loadOwnerDemoTop" title="Load owner demo account" aria-label="Load owner demo account">♛</button><button class="icon-btn" id="resetProgress" title="Reset game progress" aria-label="Reset game progress">↻</button></div>
    </header>

    <section id="dashboard" aria-label="Study Quest dashboard">
      <div class="dashboard-banner"><div><h2>🎮 Student dashboard</h2><p>Your study record, player level, daily focus and companion growth in one place.</p></div><span class="demo-badge" id="accountBadge">PERSONAL DASHBOARD</span></div>
    <section class="hero">
      <div class="hero-copy">
        <div class="eyebrow">Your next level starts today</div>
        <h1>Small study wins.<br /><span>Big pet energy.</span></h1>
        <p>Turn focused study sessions into XP. Build your streak, evolve your study pet and unlock accessories — one Pomodoro at a time.</p>
        <div class="hero-progress"><div class="progress-track"><div class="progress-fill" id="levelProgress"></div></div><strong id="xpProgressText">0 / 100 XP</strong></div>
      </div>
      <div class="hero-character">
        <div class="avatar-wrap"><div class="avatar" id="heroAvatar"><span class="avatar-core">🧙</span><span class="avatar-stage">🥚</span></div><div class="avatar-name" id="characterTitle">Your Player</div><div class="avatar-caption" id="characterSubtitle">Your study companion is ready to grow</div><div class="avatar-rankline" id="avatarRank">ROOKIE · PET POWER 0</div><div class="avatar-gearline" id="avatarGear">No pet gear equipped yet</div><div class="pet-streak-line" id="petStreakLine">🔥 0-day bond streak · Study to evolve</div></div>
      </div>
    </section>

    <section class="stats" aria-label="Your study stats">
      <div class="stat"><div class="stat-icon">⚡</div><div><div class="stat-label">TOTAL XP</div><div class="stat-value" id="xpTotal">0</div><div class="stat-sub">Keep earning</div></div></div>
      <div class="stat"><div class="stat-icon">🔥</div><div><div class="stat-label">CURRENT STREAK</div><div class="stat-value" id="streakTotal">0 days</div><div class="stat-sub">Consistency is power</div></div></div>
      <div class="stat"><div class="stat-icon">✓</div><div><div class="stat-label">SESSIONS FINISHED</div><div class="stat-value" id="sessionsTotal">0</div><div class="stat-sub">Every session counts</div></div></div>
      <div class="stat"><div class="stat-icon">🏆</div><div><div class="stat-label">NEXT REWARD</div><div class="stat-value" id="nextReward">Level 2</div><div class="stat-sub" id="nextRewardSub">100 XP to unlock</div></div></div>
    </section>

    <section class="setup-card" id="setup">
      <div class="section-head"><div><h2>Build your study plan</h2><p>Tell Study Quest what your week looks like. You can update it anytime.</p></div><button class="muted-link" id="toggleSetup">Hide setup ↑</button></div>
      <div id="setupContent">
        <div class="hero-creator">
          <div class="creator-heading"><span>🧬</span><div><strong>Adopt your personal study pet</strong><small>Choose a companion pet, name your player and give your buddy an aura colour.</small></div></div>
          <div class="creator-fields">
            <div class="field"><label for="playerName">PLAYER NAME</label><input id="playerName" maxlength="20" placeholder="e.g. Nova, Alex, Om" value="My Hero" /></div>
            <div class="field"><label for="heroClass">CHOOSE YOUR COMPANION PET</label><select id="heroClass"><option value="fox">🦊 Ember Fox · Quick recall</option><option value="owl">🦉 Nova Owl · Deep focus</option><option value="dragon">🐲 Blaze Dragon · Practice power</option><option value="wolf">🐺 Frost Wolf · Streak guardian</option><option value="panda">🐼 Bamboo Panda · Calm learning</option><option value="robot">🤖 Byte Bot · Logic boost</option></select></div>
            <div class="field"><label for="heroColor">YOUR AURA</label><input id="heroColor" type="color" value="#9c8cff" aria-label="Choose your character aura colour" /></div>
            <button class="primary-btn" id="saveHero" type="button">✨ Save my companion</button>
          </div>
        </div>
        <div class="setup-grid">
          <div class="field"><label for="subjects">YOUR SUBJECTS</label><textarea id="subjects" placeholder="Mathematics, Physics, Programming">Mathematics, Physics, Programming</textarea><small>Separate subjects with commas. Add all your exam subjects.</small></div>
          <div class="field"><label for="weakest">HARDEST / HIGHEST-WEIGHT SUBJECT</label><select id="weakest"><option value="Mathematics">Mathematics</option><option value="Physics">Physics</option><option value="Programming">Programming</option></select><small>This subject gets your earliest focus slot and extra practice sessions.</small></div>
          <div class="field"><label for="examDate">NEXT EXAM DATE</label><input type="date" id="examDate" /><small>The plan will show how close your exam is.</small></div>
          <div class="field"><label>DAILY STUDY TARGET</label><div class="two-fields"><div><input type="number" id="studyHours" min="0.5" max="8" step="0.5" value="2.5" aria-label="Daily focused study hours" /><small>Focused hours / day</small></div><div><select id="studyDays" aria-label="Study days per week"><option value="5">5 days / week</option><option value="6" selected>6 days / week</option><option value="7">7 days / week</option></select><small>Study days</small></div></div></div>
          <div class="field"><label>YOUR POMODORO LENGTH</label><div class="two-fields"><div><select id="focusLength"><option value="25" selected>25 min focus</option><option value="30">30 min focus</option><option value="40">40 min focus</option><option value="50">50 min focus</option></select><small>Focus session</small></div><div><select id="breakLength"><option value="5" selected>5 min break</option><option value="10">10 min break</option><option value="15">15 min break</option></select><small>Short break</small></div></div></div>
          <div class="field"><label for="startTime">PREFERRED STUDY START</label><input type="time" id="startTime" value="17:00" /><small>Sessions are arranged from this time.</small></div>
          <div class="field" style="grid-column: 1 / -1"><label for="activities">EXTRACURRICULARS / BUSY TIMES</label><input type="text" id="activities" placeholder="e.g. Football practice 6–7 pm, commute 8–9 am, club on Friday" /><small>Use this as a reminder of protected time. Choose a start time that does not clash with these activities.</small></div>
        </div>
        <div class="setup-footer"><div class="setup-note">✦ Your plan balances your toughest subject, revision and practice. It includes a lighter recovery day when possible.<br />Your progress is saved in this browser on this device.</div><button class="primary-btn" id="generatePlan">✦ Generate my weekly plan</button></div>
      </div>
    </section>

    <main class="workspace">
      <section class="panel week-panel">
        <div class="section-head"><div><h2>Your weekly quest</h2><p id="weekSubtitle">A balanced plan, one focused session at a time.</p></div><button class="muted-link" id="regeneratePlan">↻ Regenerate</button></div>
        <div class="week-strip" id="weekStrip"></div>
        <div class="day-summary"><strong id="selectedDayTitle">Today's missions</strong><span id="selectedDayMeta">0 sessions planned</span></div>
        <div class="task-list" id="taskList"><div class="empty-day">Build your study plan above to generate your first weekly quest.</div></div>
      </section>

      <aside class="right-column">
        <section class="panel timer-panel" id="timerPanel">
          <div class="timer-top"><h3>Focus room</h3><span class="phase-chip" id="phaseChip">FOCUS MODE</span></div>
          <div class="timer-subject" id="timerSubject">Choose a session from your weekly quest</div>
          <div class="timer-ring"><svg viewBox="0 0 190 190" aria-hidden="true"><circle class="timer-track" cx="95" cy="95" r="85"></circle><circle class="timer-progress" id="timerCircle" cx="95" cy="95" r="85"></circle></svg><div class="timer-readout"><div class="timer-time" id="timerDisplay">25:00</div><div class="timer-caption" id="timerCaption">READY WHEN YOU ARE</div></div></div>
          <div class="timer-controls"><button class="primary-btn" id="startPause">Start focus</button><button class="secondary-btn" id="resetTimer">Reset</button></div>
          <div class="timer-presets"><button class="preset active" data-focus="25" data-break="5">25 / 5</button><button class="preset" data-focus="40" data-break="10">40 / 10</button><button class="preset" data-focus="50" data-break="10">50 / 10</button></div>
          <p class="timer-hint">Put distractions away. When the focus timer ends, your completed session earns XP and your break begins.</p>
        </section>

        <section class="panel quest-panel">
          <div class="quest-head"><h3>Daily side quest</h3><span class="quest-tag">+ BONUS XP</span></div>
          <div class="quest-text" id="dailyQuestText">Complete your first focus session today to start building your streak.</div>
          <div class="quest-progress-line"><div class="progress-track"><div class="progress-fill" id="dailyQuestProgress"></div></div><span id="dailyQuestCount">0 / 2</span></div>
        </section>

        <section class="panel rewards-panel">
          <div class="rewards-head"><h3>Reward vault</h3><span>Earn by levelling up</span></div>
          <div class="reward-list" id="rewardList"></div>
        </section>

        <section class="tip-panel"><div class="tip-icon">💡</div><div><strong>Study smarter tip</strong><p id="studyTip">Start each session with one clear target. “Solve 5 questions” is easier to act on than “study maths”.</p></div></section>
      </aside>
    </main>

    <section class="panel study-chart-panel" id="studyGraph" aria-labelledby="studyChartTitle">
      <div class="section-head"><div><h2 id="studyChartTitle">📈 Your study power graph</h2><p>See how many focused minutes you bank each day. Every completed Pomodoro appears here.</p></div><span class="chart-period">LAST 7 DAYS</span></div>
      <div class="study-chart" id="studyChart" role="img" aria-label="Daily focused study minutes over the last seven days"></div>
      <div class="chart-foot"><span><i class="chart-key"></i> Focus minutes recorded</span><strong id="chartSummary">0 focus minutes · 0 sessions</strong></div>
    </section>

    <section class="panel weekly-map-panel" aria-labelledby="weeklyMapTitle">
      <div class="section-head"><div><h2 id="weeklyMapTitle">🧭 Weekly mission map</h2><p>Day-by-day slots, micro-goals and active study methods — including daily wrap-ups and a lighter Sunday review.</p></div><span class="chart-period">YOUR 7-DAY ROUTE</span></div>
      <div class="table-scroll">
        <table class="weekly-table">
          <thead><tr><th>DAY</th><th>TIME SLOT</th><th>SUBJECT</th><th>MICRO-GOAL</th><th>HOW TO STUDY</th><th>PROGRESS</th></tr></thead>
          <tbody id="weeklyTableBody"><tr><td colspan="6" class="table-empty">Generate your study plan to build your weekly mission map.</td></tr></tbody>
        </table>
      </div>
      <div class="weekly-note">⏸ Each focus slot is followed by your selected short break. Finish with a 10-minute daily wrap-up. Sunday includes a 30-minute review block; keep it light and use it to plan the next week.</div>
    </section>

    <section class="growth-grid" id="petProgress" aria-label="Character progression systems">
      <section class="panel training-panel">
        <div class="growth-title"><h3>🗺️ Daily training board</h3><span class="quest-tag">+8 XP EACH</span></div>
        <p class="growth-sub">Three small missions turn good study habits into a daily win. Your board refreshes each new day.</p>
        <div class="mission-list" id="dailyTaskList"></div>
        <div class="mission-summary"><span>Daily training progress</span><strong id="dailyTaskCount">0 / 3 complete</strong></div>
        <div class="progress-track"><div class="progress-fill" id="dailyTaskProgress"></div></div>
      </section>

      <section class="panel test-panel" id="testArena">
        <div class="growth-title"><h3>⚔️ Test arena</h3><span class="quest-tag">PROVE YOUR SKILLS</span></div>
        <p class="growth-sub">Take a real practice test on paper or in class, then record your result here. Test attempts and scores help your avatar master new ranks.</p>
        <form class="test-form" id="testForm">
          <div class="field"><label for="testTitle">TEST NAME</label><input id="testTitle" maxlength="35" placeholder="e.g. Chapter 2 mock test" required /></div>
          <div class="field"><label for="testSubject">SUBJECT</label><select id="testSubject"></select></div>
          <div class="field"><label for="testScore">YOUR SCORE</label><input id="testScore" type="number" min="0" step="any" placeholder="e.g. 18" required /></div>
          <div class="field"><label for="testMax">TOTAL MARKS</label><input id="testMax" type="number" min="1" step="any" value="20" required /></div>
          <button class="primary-btn" type="submit">🏆 Submit test result · Earn XP</button>
        </form>
        <div class="test-average"><span>Average test performance</span><strong id="testAverage">No tests yet</strong></div>
        <div class="test-history" id="testHistory"><div class="no-tests">Your test records will appear here. Your first test starts your mastery journey!</div></div>
      </section>

      <section class="panel evolution-panel">
        <div class="growth-title"><h3>🧪 Evolution lab</h3><span class="quest-tag">REAL PROGRESS</span></div>
        <p class="growth-sub">Your pet companion evolves from real study sessions, daily missions, test results and streaks.</p>
        <div class="evolution-score"><div><strong id="evolutionValue">0</strong><span> / 100 POWER</span></div><span id="evolutionRank">ROOKIE</span></div>
        <div class="evolution-track"><div class="evolution-fill" id="evolutionProgress"></div></div>
        <div class="evolution-next" id="evolutionNext">Complete study missions and take tests to begin evolving.</div>
        <div class="evolution-metrics" id="evolutionMetrics"></div>
      </section>
    </section>

    </section>
    <footer class="footer"><span>STUDY QUEST · Learn consistently, not perfectly.</span><span>Built with HTML · CSS · JavaScript</span></footer>
  </div>
  <div class="toast" id="toast" role="status" aria-live="polite"></div>

  <script>
    // ---------------------------------------------
    // STUDY QUEST — planner + Pomodoro + game system
    // ---------------------------------------------
    const STORAGE_KEY = 'studyQuestSave_v1';
    const $ = (id) => document.getElementById(id);
    const levelNames = ['Rookie', 'Apprentice', 'Scholar', 'Strategist', 'Mastermind', 'Legend'];
    const archetypes = {
      fox: { emoji: '🦊', title: 'Ember Fox', skill: 'Quick recall' },
      owl: { emoji: '🦉', title: 'Nova Owl', skill: 'Deep focus' },
      dragon: { emoji: '🐲', title: 'Blaze Dragon', skill: 'Practice power' },
      wolf: { emoji: '🐺', title: 'Frost Wolf', skill: 'Streak guardian' },
      panda: { emoji: '🐼', title: 'Bamboo Panda', skill: 'Calm learning' },
      robot: { emoji: '🤖', title: 'Byte Bot', skill: 'Logic boost' }
    };
    // Hand-crafted, original full-body companion illustrations. Each pet has its own outfit and gear.
    const petArtBodies = {
      fox: `
        <path d="M120 103 C157 88 171 119 151 143 C139 158 119 145 130 132 C139 121 132 116 118 124Z" fill="#e97835" stroke="#42263a" stroke-width="5"/>
        <path d="M143 130 Q161 122 157 139 Q149 151 134 145Z" fill="#fff0cf"/>
        <path d="M68 130 L61 163 Q70 171 82 165 L88 137 M105 137 L110 164 Q120 171 129 163 L121 128" fill="#d85f2d" stroke="#472b35" stroke-width="5" stroke-linejoin="round"/>
        <path d="M55 90 Q91 72 124 91 L128 139 Q93 156 55 138Z" fill="#202c43" stroke="#182031" stroke-width="5"/>
        <path d="M58 94 L80 101 L73 139 L55 133Z" fill="#e04f3e"/><path d="M120 94 L99 101 L108 140 L128 132Z" fill="#e04f3e"/>
        <path d="M90 99 L91 143 M80 108 L101 108" stroke="#f8c36b" stroke-width="3" stroke-linecap="round"/>
        <path d="M48 54 L34 12 L70 32 Q91 17 113 30 L147 10 L134 58 Q143 85 122 101 Q91 123 58 100 Q37 84 48 54Z" fill="#ef8b3f" stroke="#45283a" stroke-width="5" stroke-linejoin="round"/>
        <path d="M43 24 L62 40 L57 17Z M119 37 L139 21 L132 48Z" fill="#ffd7a4"/>
        <path d="M57 69 Q70 56 83 70 L81 82 Q68 89 57 79Z M103 70 Q117 56 130 68 L126 80 Q112 89 103 80Z" fill="#fff5df"/>
        <ellipse cx="72" cy="73" rx="5" ry="8" fill="#172033"/><ellipse cx="115" cy="73" rx="5" ry="8" fill="#172033"/>
        <circle cx="74" cy="70" r="2" fill="white"/><circle cx="117" cy="70" r="2" fill="white"/>
        <path d="M67 87 Q90 109 117 87 Q109 111 91 113 Q76 109 67 87Z" fill="#fff0d6" stroke="#5b3540" stroke-width="3"/>
        <path d="M85 91 Q92 85 99 91 L93 98Z" fill="#36202c"/>
        <path d="M61 31 Q91 18 121 31" stroke="#ffce6d" stroke-width="4" fill="none"/>
        <path d="M60 124 Q90 133 120 124" stroke="#60718d" stroke-width="3" fill="none"/>
        <path d="M71 157 L83 157 M111 157 L124 157" stroke="#f7c26e" stroke-width="5" stroke-linecap="round"/>
        <path d="M85 116 L97 116 L94 127 L87 127Z" fill="#ffd36e"/>
      `,
      owl: `
        <path d="M43 92 Q17 85 25 124 Q31 143 58 132 L70 108 M137 92 Q164 84 155 124 Q149 143 122 132 L111 108" fill="#51437f" stroke="#211d3e" stroke-width="5"/>
        <path d="M64 130 L60 161 Q72 169 81 161 L86 133 M105 132 L111 161 Q122 168 131 159 L119 127" fill="#e4a34d" stroke="#302747" stroke-width="5"/>
        <path d="M48 89 Q89 67 132 90 L126 143 Q90 164 54 142Z" fill="#333052" stroke="#1c1b35" stroke-width="5"/>
        <path d="M61 103 L88 113 L79 143 L54 136Z M119 103 L94 113 L103 143 L130 135Z" fill="#6656a1"/>
        <path d="M83 113 L96 113 L96 144 L83 144Z" fill="#f3c45f"/><circle cx="90" cy="125" r="5" fill="#29304d"/>
        <path d="M48 56 L39 23 L69 39 Q90 18 111 39 L141 22 L132 61 Q143 97 116 109 Q90 122 64 109 Q37 95 48 56Z" fill="#7765a8" stroke="#24203d" stroke-width="5"/>
        <path d="M47 45 Q90 7 133 45" fill="none" stroke="#c6b8ff" stroke-width="7" stroke-linecap="round"/>
        <circle cx="70" cy="74" r="21" fill="#fff1c9" stroke="#382b56" stroke-width="4"/><circle cx="111" cy="74" r="21" fill="#fff1c9" stroke="#382b56" stroke-width="4"/>
        <circle cx="72" cy="76" r="9" fill="#25253d"/><circle cx="109" cy="76" r="9" fill="#25253d"/><circle cx="75" cy="72" r="3" fill="white"/><circle cx="112" cy="72" r="3" fill="white"/>
        <path d="M84 91 L96 91 L90 105Z" fill="#f4ae43" stroke="#4d3650" stroke-width="3"/>
        <path d="M53 55 Q41 40 50 30 M128 55 Q139 39 130 30" stroke="#f6d77c" stroke-width="5" fill="none" stroke-linecap="round"/>
        <path d="M60 101 Q90 115 120 101" stroke="#e4d7ff" stroke-width="4" fill="none"/>
        <path d="M71 156 L84 156 M108 156 L122 156" stroke="#ffd46d" stroke-width="5" stroke-linecap="round"/>
      `,
      dragon: `
        <path d="M124 113 Q161 121 153 151 Q144 166 124 148 Q142 142 130 132Z" fill="#c43d42" stroke="#4a2639" stroke-width="5"/>
        <path d="M58 82 Q20 36 22 92 Q25 119 60 119Z" fill="#c73e4d" stroke="#4a2639" stroke-width="5"/><path d="M122 83 Q163 36 158 94 Q154 119 120 120Z" fill="#c73e4d" stroke="#4a2639" stroke-width="5"/>
        <path d="M31 91 L57 105 L50 80Z M151 91 L125 105 L132 80Z" fill="#ff9b61"/>
        <path d="M69 128 L63 164 Q73 170 85 163 L90 134 M105 134 L111 165 Q122 171 132 162 L120 126" fill="#a93443" stroke="#44243a" stroke-width="5"/>
        <path d="M55 91 Q91 75 125 92 L128 140 Q90 159 52 139Z" fill="#282a42" stroke="#171c31" stroke-width="5"/>
        <path d="M58 98 L82 106 L74 141 L54 134Z" fill="#b93c4c"/><path d="M122 98 L99 106 L107 141 L128 134Z" fill="#b93c4c"/>
        <path d="M85 106 L97 106 L100 137 L82 137Z" fill="#e8ac55"/><path d="M90 112 L95 120 L90 128 L85 120Z" fill="#f6d178"/>
        <path d="M48 53 L39 20 L70 37 L79 18 L98 39 L130 23 L126 58 Q139 89 116 106 Q90 122 63 104 Q41 86 48 53Z" fill="#e24d4e" stroke="#48243b" stroke-width="5"/>
        <path d="M52 42 L42 12 L73 36 M113 38 L132 12 L131 47" fill="#f4b24f" stroke="#49263c" stroke-width="4" stroke-linejoin="round"/>
        <path d="M54 77 Q69 66 82 76 L79 88 Q65 94 54 84Z" fill="#ffd36d"/><path d="M101 76 Q116 65 130 75 L126 87 Q113 94 101 84Z" fill="#ffd36d"/>
        <ellipse cx="69" cy="79" rx="5" ry="7" fill="#202239"/><ellipse cx="114" cy="79" rx="5" ry="7" fill="#202239"/>
        <path d="M75 94 Q91 101 111 92 L108 108 Q90 116 77 105Z" fill="#ffb36a" stroke="#4a2639" stroke-width="3"/>
        <path d="M84 96 L78 107 M99 96 L104 107" stroke="#fff0cc" stroke-width="3"/>
        <path d="M65 31 Q91 45 119 31" stroke="#ffca66" stroke-width="4" fill="none"/>
      `,
      wolf: `
        <path d="M124 105 Q164 92 157 126 Q151 145 132 137 L116 125Z" fill="#a9b6cb" stroke="#24293d" stroke-width="5"/>
        <path d="M69 132 L62 164 Q73 170 84 163 L89 135 M105 135 L111 164 Q121 171 132 162 L120 129" fill="#66728d" stroke="#252b40" stroke-width="5"/>
        <path d="M52 91 Q91 71 128 91 L127 143 Q91 160 53 141Z" fill="#29354d" stroke="#1b2237" stroke-width="5"/>
        <path d="M59 102 L83 109 L76 142 L55 135Z" fill="#39465f"/><path d="M120 102 L98 109 L105 142 L128 135Z" fill="#39465f"/>
        <path d="M68 92 Q89 105 113 92 L121 108 Q91 131 61 108Z" fill="#d83d4d" stroke="#56283e" stroke-width="4"/><path d="M104 106 L121 129 L109 128 L98 111Z" fill="#ff7d77"/>
        <path d="M43 58 L34 12 L74 37 Q91 23 108 37 L148 13 L136 62 Q145 88 119 105 Q90 121 61 104 Q37 88 43 58Z" fill="#8796ad" stroke="#282c42" stroke-width="5"/>
        <path d="M42 23 L63 43 L55 17Z M119 40 L140 22 L132 49Z" fill="#e4a6a8"/>
        <path d="M55 69 Q69 57 83 69 L80 82 Q66 89 55 79Z M102 69 Q117 57 131 68 L127 81 Q113 89 102 80Z" fill="#f7e6d2"/>
        <ellipse cx="70" cy="73" rx="5" ry="8" fill="#25273a"/><ellipse cx="115" cy="73" rx="5" ry="8" fill="#25273a"/><circle cx="72" cy="70" r="2" fill="white"/><circle cx="117" cy="70" r="2" fill="white"/>
        <path d="M64 88 Q90 105 119 88 Q112 114 91 114 Q72 111 64 88Z" fill="#f1e0ca" stroke="#343046" stroke-width="3"/><path d="M84 91 L97 91 L90 99Z" fill="#22263b"/>
        <path d="M69 120 Q90 128 112 120" stroke="#8da0bf" stroke-width="4" fill="none"/><path d="M73 157 L84 157 M111 157 L124 157" stroke="#d3deec" stroke-width="5" stroke-linecap="round"/>
      `,
      panda: `
        <path d="M70 128 L62 162 Q74 171 86 162 L91 133 M105 133 L111 162 Q122 171 133 161 L120 126" fill="#242b3b" stroke="#121a2b" stroke-width="5"/>
        <path d="M52 91 Q90 72 128 91 L130 143 Q91 160 50 141Z" fill="#e6e7e2" stroke="#222a3b" stroke-width="5"/>
        <path d="M53 100 Q67 92 83 104 L78 143 L55 135Z M126 100 Q111 92 97 104 L102 143 L127 135Z" fill="#344c48"/>
        <path d="M75 103 L105 103 L110 143 L70 143Z" fill="#496f56" stroke="#233a39" stroke-width="3"/><path d="M89 105 L90 142" stroke="#e6d39a" stroke-width="4"/><path d="M73 114 L107 114" stroke="#d8e7ce" stroke-width="3"/>
        <path d="M48 51 Q44 24 69 35 Q91 19 111 35 Q137 24 133 53 Q147 91 119 105 Q91 120 62 105 Q35 91 48 51Z" fill="#f2eee3" stroke="#252a3b" stroke-width="5"/>
        <circle cx="55" cy="37" r="17" fill="#202638"/><circle cx="125" cy="37" r="17" fill="#202638"/>
        <path d="M60 67 Q70 53 83 68 L83 85 Q69 95 57 82Z M99 68 Q112 53 124 67 L122 83 Q109 95 98 84Z" fill="#202638"/>
        <ellipse cx="71" cy="76" rx="4.5" ry="6" fill="white"/><ellipse cx="111" cy="76" rx="4.5" ry="6" fill="white"/><circle cx="72" cy="76" r="2.4" fill="#111827"/><circle cx="111" cy="76" r="2.4" fill="#111827"/>
        <ellipse cx="91" cy="91" rx="19" ry="14" fill="#fffaf0"/><path d="M85 88 Q91 82 97 88 L92 95Z" fill="#25283a"/><path d="M81 102 Q91 108 101 102" stroke="#4d4e55" stroke-width="2.5" fill="none"/>
        <path d="M58 119 Q90 130 122 119" stroke="#d9c17c" stroke-width="4" fill="none"/><circle cx="90" cy="123" r="7" fill="#f0c45f" stroke="#6b512c" stroke-width="2"/>
        <path d="M72 157 L85 157 M110 157 L123 157" stroke="#f2eee3" stroke-width="5" stroke-linecap="round"/>
      `,
      robot: `
        <path d="M68 128 L64 160 Q74 169 84 160 L88 130 M105 130 L110 160 Q121 168 130 159 L120 126" fill="#b7c7d8" stroke="#27344a" stroke-width="5"/>
        <path d="M49 91 Q90 75 130 91 L127 143 Q90 158 53 143Z" fill="#d7e4ee" stroke="#34465e" stroke-width="5"/>
        <path d="M55 105 L77 110 L74 138 L54 134Z M126 105 L104 110 L107 138 L128 134Z" fill="#91a9c2"/>
        <path d="M81 104 L100 104 L104 141 L77 141Z" fill="#2d4560" stroke="#203249" stroke-width="3"/><rect x="83" y="113" width="19" height="18" rx="5" fill="#55e2e6"/><path d="M87 121 L91 125 L99 117" stroke="#15334d" stroke-width="2.8" fill="none" stroke-linecap="round"/>
        <path d="M50 53 L39 26 L66 36 Q90 15 115 36 L142 25 L132 60 Q140 93 116 106 L64 106 Q39 91 50 53Z" fill="#dce8f3" stroke="#34445d" stroke-width="5"/>
        <path d="M42 32 L51 9 L73 36 M138 32 L129 9 L107 36" fill="#8da8c4" stroke="#34445d" stroke-width="4" stroke-linejoin="round"/>
        <rect x="58" y="54" width="65" height="41" rx="15" fill="#1d334d" stroke="#6f8ba9" stroke-width="3"/>
        <ellipse cx="76" cy="74" rx="7" ry="9" fill="#5ef4f2"/><ellipse cx="105" cy="74" rx="7" ry="9" fill="#5ef4f2"/><circle cx="78" cy="71" r="2.5" fill="white"/><circle cx="107" cy="71" r="2.5" fill="white"/>
        <path d="M84 86 Q91 91 99 86" stroke="#60e4e4" stroke-width="3" fill="none" stroke-linecap="round"/>
        <path d="M90 25 L90 12" stroke="#405777" stroke-width="4"/><circle cx="90" cy="10" r="6" fill="#61f0ed" stroke="#34445d" stroke-width="2"/>
        <path d="M55 118 L44 130 M126 118 L138 130" stroke="#9fc0dc" stroke-width="9" stroke-linecap="round"/><circle cx="43" cy="132" r="8" fill="#c5d6e4" stroke="#35465e" stroke-width="3"/><circle cx="139" cy="132" r="8" fill="#c5d6e4" stroke="#35465e" stroke-width="3"/>
        <path d="M73 157 L85 157 M109 157 L123 157" stroke="#5ae4e4" stroke-width="5" stroke-linecap="round"/>
      `
    };
    function petArt(type) {
      const safeType = petArtBodies[type] ? type : 'fox';
      const palettes = { fox:'#ff9854', owl:'#a994ff', dragon:'#ff686a', wolf:'#a8c5ee', panda:'#9ddd88', robot:'#5ce8ef' };
      return `<svg viewBox="0 0 180 185" role="img" aria-label="${archetypes[safeType].title}, dressed-up study companion" xmlns="http://www.w3.org/2000/svg"><defs><linearGradient id="${safeType}-ground" x1="0" x2="1"><stop stop-color="${palettes[safeType]}" stop-opacity=".1"/><stop offset=".5" stop-color="${palettes[safeType]}" stop-opacity=".75"/><stop offset="1" stop-color="${palettes[safeType]}" stop-opacity=".1"/></linearGradient><linearGradient id="${safeType}-shine" x1="0" x2="1" y1="0" y2="1"><stop stop-color="#fff" stop-opacity=".35"/><stop offset=".55" stop-color="#fff" stop-opacity="0"/><stop offset="1" stop-color="#050916" stop-opacity=".25"/></linearGradient></defs><ellipse cx="90" cy="174" rx="51" ry="8" fill="url(#${safeType}-ground)"/><ellipse cx="90" cy="173" rx="34" ry="4" fill="#050916" opacity=".5"/>${petArtBodies[safeType]}<path d="M54 51 Q58 31 77 29" fill="none" stroke="#fff" stroke-opacity=".16" stroke-width="5" stroke-linecap="round"/><path d="M52 95 Q90 81 128 95" fill="none" stroke="url(#${safeType}-shine)" stroke-width="8" opacity=".45"/></svg>`;
    }
    const legacyPetMap = { wizard: 'owl', ninja: 'wolf', astronaut: 'robot' };
    const evolutionRanks = [
      { min: 0, name: 'Rookie', icon: '🥚' },
      { min: 15, name: 'Trailblazer', icon: '🌱' },
      { min: 30, name: 'Apprentice', icon: '✨' },
      { min: 45, name: 'Scholar', icon: '📚' },
      { min: 60, name: 'Strategist', icon: '🛡️' },
      { min: 75, name: 'Champion', icon: '🔥' },
      { min: 90, name: 'Legend', icon: '👑' }
    ];
    const rewards = [
      { id: 'focus-cap', emoji: '🧢', name: 'Focus Cap', type: 'OUTFIT', condition: 'level', value: 2, description: 'Reach player level 2' },
      { id: 'deep-focus', emoji: '⚡', name: 'Deep Focus', type: 'SKILL', condition: 'level', value: 3, description: 'Reach player level 3' },
      { id: 'star-cloak', emoji: '🧥', name: 'Star Cloak', type: 'OUTFIT', condition: 'tasks', value: 10, description: 'Complete 10 daily missions' },
      { id: 'mind-palace', emoji: '🧠', name: 'Mind Palace', type: 'SKILL', condition: 'tests', value: 3, description: 'Log 3 practice tests' },
      { id: 'phoenix-aura', emoji: '🔥', name: 'Phoenix Aura', type: 'OUTFIT', condition: 'average', value: 80, description: 'Reach 80% test average' },
      { id: 'legend-crown', emoji: '👑', name: 'Legend Crown', type: 'OUTFIT', condition: 'level', value: 5, description: 'Reach player level 5' },
      { id: 'comet-trail', emoji: '☄️', name: 'Comet Trail', type: 'OUTFIT', condition: 'streak', value: 3, description: 'Keep a 3-day study streak' },
      { id: 'streak-sense', emoji: '⚡', name: 'Streak Sense', type: 'SKILL', condition: 'streak', value: 7, description: 'Reach a 7-day study streak' }
    ];
    const dailyMissions = [
      { id: 'recall', icon: '🧠', name: 'Memory crystal', desc: 'Close your notes and recall 5 key points.' },
      { id: 'practice', icon: '✍️', name: 'Practice challenge', desc: 'Solve at least 5 questions without peeking.' },
      { id: 'review', icon: '🔍', name: 'Mistake hunter', desc: 'Review one mistake and write how to fix it.' }
    ];
    const tips = [
      'Start each session with one clear target. “Solve 5 questions” is easier to act on than “study maths”.',
      'Use active recall: close your notes and explain the idea in your own words before checking.',
      'After practising a question, review the mistake and write down why it happened.',
      'Mix a little revision into each day. Short, spaced reviews help ideas stick.',
      'Keep your phone out of reach during focus time. Make the good choice the easy choice.',
      'At the end of a session, write the next tiny action so tomorrow feels easier to start.'
    ];

    function localDateKey(date = new Date()) {
      const y = date.getFullYear();
      const m = String(date.getMonth() + 1).padStart(2, '0');
      const d = String(date.getDate()).padStart(2, '0');
      return `${y}-${m}-${d}`;
    }
    function dateFromKey(key) { const [y,m,d] = key.split('-').map(Number); return new Date(y, m-1, d); }
    function addDays(date, count) { const copy = new Date(date); copy.setDate(copy.getDate() + count); return copy; }
    function dayName(date) { return date.toLocaleDateString(undefined, { weekday: 'short' }); }
    function niceDate(date) { return date.toLocaleDateString(undefined, { day: 'numeric', month: 'short' }); }
    function esc(str) { return String(str).replace(/[&<>"']/g, c => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c])); }
    function timeLabel(totalMinutes) {
      const h = Math.floor(totalMinutes / 60) % 24;
      const m = totalMinutes % 60;
      const suffix = h >= 12 ? 'PM' : 'AM';
      const hour = h % 12 || 12;
      return `${hour}:${String(m).padStart(2,'0')} ${suffix}`;
    }
    function getDefaultExamDate() { return localDateKey(addDays(new Date(), 21)); }
    function planMethodForSubject(subject, defaultMethod) {
      const value = String(subject || '').toLowerCase();
      if (/math|stat|physics|chem|account|econom/.test(value)) return defaultMethod.includes('Flashcards') ? 'Formula flashcards + recall' : defaultMethod;
      if (/program|comput|coding|computer|it|cs/.test(value)) return defaultMethod.includes('Feynman') ? 'Explain logic + code tracing' : defaultMethod;
      if (/history|politic|sociolog|biology|geography/.test(value)) return defaultMethod.includes('Worked') ? 'Practice questions + timelines' : defaultMethod;
      if (/language|english|literature/.test(value)) return defaultMethod.includes('Worked') ? 'Writing practice + feedback' : defaultMethod;
      return defaultMethod;
    }

    let saved = loadState();
    let plan = saved.plan || null;
    let game = {
      xp: 0, sessions: 0, streak: 0, bestStreak: 0, lastCompleted: null,
      completed: {}, bonusDays: {}, dailyTasks: {}, tests: [],
      profile: { name: 'My Hero', archetype: 'fox', color: '#9c8cff' },
      equipped: { outfit: null, skill: null }, studyLog: {},
      ...(saved.game || {})
    };
    game.completed = game.completed || {};
    game.bonusDays = game.bonusDays || {};
    game.dailyTasks = game.dailyTasks || {};
    game.tests = game.tests || [];
    game.studyLog = game.studyLog || {};
    game.profile = { name: 'My Hero', archetype: 'fox', color: '#9c8cff', course: '', registered: false, ...(game.profile || {}) };
    if (legacyPetMap[game.profile.archetype]) game.profile.archetype = legacyPetMap[game.profile.archetype];
    if (!archetypes[game.profile.archetype]) game.profile.archetype = 'fox';
    game.equipped = { outfit: null, skill: null, ...(game.equipped || {}) };
    game.bestStreak = Number(game.bestStreak || game.streak || 0);
    let selectedDate = localDateKey();
    let activeTaskId = null;
    let timer = { duration: 25 * 60, remaining: 25 * 60, running: false, phase: 'focus', interval: null, focus: 25, rest: 5 };
    let toastTimeout;

    function loadState() {
      try { return JSON.parse(localStorage.getItem(STORAGE_KEY)) || {}; }
      catch (error) { console.warn('Could not load saved Study Quest data.', error); return {}; }
    }
    function saveState() {
      try { localStorage.setItem(STORAGE_KEY, JSON.stringify({ plan, game })); }
      catch (error) { console.warn('Could not save Study Quest data.', error); showToast('Browser storage is unavailable. Progress may not persist.'); }
    }
    function showToast(message) {
      const toast = $('toast'); toast.textContent = message; toast.classList.add('show');
      clearTimeout(toastTimeout); toastTimeout = setTimeout(() => toast.classList.remove('show'), 2800);
    }
    function getLevel() { return Math.floor(game.xp / 100) + 1; }
    function getLevelProgress() { return game.xp % 100; }
    function countDailyTasks() {
      return Object.values(game.dailyTasks || {}).reduce((sum, day) => sum + Object.values(day || {}).filter(Boolean).length, 0);
    }
    function getTestStats() {
      const tests = game.tests || [];
      const totalScore = tests.reduce((sum, test) => sum + Number(test.score || 0), 0);
      const totalMax = tests.reduce((sum, test) => sum + Number(test.max || 0), 0);
      return { count: tests.length, average: totalMax ? totalScore / totalMax * 100 : 0 };
    }
    function getEvolutionData() {
      const taskCount = countDailyTasks();
      const testStats = getTestStats();
      const studyPoints = Math.min(30, game.sessions * 1.5);
      const taskPoints = Math.min(25, taskCount * 1.25);
      const testPoints = testStats.count ? testStats.average * .25 : 0;
      const testAttemptPoints = Math.min(10, testStats.count * 2);
      const consistencyPoints = Math.min(10, game.bestStreak * (10 / 7));
      const power = Math.min(100, Math.round(studyPoints + taskPoints + testPoints + testAttemptPoints + consistencyPoints));
      const rank = [...evolutionRanks].reverse().find(item => power >= item.min) || evolutionRanks[0];
      const next = evolutionRanks.find(item => item.min > power);
      return { power, rank, next, taskCount, testStats, studyPoints, taskPoints, testPoints, testAttemptPoints, consistencyPoints };
    }
    function rewardUnlocked(reward) {
      const data = getEvolutionData();
      if (reward.condition === 'level') return getLevel() >= reward.value;
      if (reward.condition === 'tasks') return data.taskCount >= reward.value;
      if (reward.condition === 'tests') return data.testStats.count >= reward.value;
      if (reward.condition === 'average') return data.testStats.count > 0 && data.testStats.average >= reward.value;
      if (reward.condition === 'streak') return game.bestStreak >= reward.value;
      return false;
    }
    function renderRewardVault() {
      $('rewardList').innerHTML = rewards.map(reward => {
        const unlocked = rewardUnlocked(reward);
        const slot = reward.type === 'OUTFIT' ? 'outfit' : 'skill';
        const equipped = game.equipped[slot] === reward.id;
        const status = !unlocked ? reward.description : (equipped ? 'EQUIPPED' : `TAP TO EQUIP`);
        return `<button type="button" class="reward reward-button ${unlocked ? '' : 'locked'}" data-reward="${reward.id}" ${unlocked ? '' : 'disabled'} title="${esc(reward.description)}"><span class="reward-emoji">${reward.emoji}</span><span class="reward-name">${esc(reward.name)}</span><span class="reward-level">${reward.type}</span><span class="reward-status">${status}</span></button>`;
      }).join('');
      $('rewardList').querySelectorAll('[data-reward]').forEach(button => button.addEventListener('click', () => equipReward(button.dataset.reward)));
    }
    function equipReward(id) {
      const reward = rewards.find(item => item.id === id);
      if (!reward || !rewardUnlocked(reward)) return;
      const slot = reward.type === 'OUTFIT' ? 'outfit' : 'skill';
      game.equipped[slot] = game.equipped[slot] === id ? null : id;
      saveState(); renderGame();
      showToast(game.equipped[slot] === id ? `${reward.name} equipped! Your hero looks stronger. ✨` : `${reward.name} unequipped.`);
    }
    function renderEvolution(data = getEvolutionData()) {
      $('evolutionValue').textContent = data.power;
      $('evolutionRank').textContent = data.rank.name.toUpperCase();
      $('evolutionProgress').style.width = `${data.power}%`;
      $('evolutionNext').textContent = data.next ? `${data.next.min - data.power} more power to evolve into ${data.next.name}. Keep studying, complete daily missions and record tests.` : 'MAX EVOLUTION! You have reached Legend status. Keep your knowledge sharp.';
      const metrics = [
        { label: 'Study sessions', value: data.studyPoints, max: 30, detail: `${game.sessions} sessions` },
        { label: 'Daily missions', value: data.taskPoints, max: 25, detail: `${data.taskCount} missions` },
        { label: 'Test performance', value: data.testPoints, max: 25, detail: data.testStats.count ? `${Math.round(data.testStats.average)}% average` : 'No tests logged' },
        { label: 'Test attempts', value: data.testAttemptPoints, max: 10, detail: `${data.testStats.count} tests` },
        { label: 'Consistency', value: data.consistencyPoints, max: 10, detail: `${game.bestStreak} day best streak` }
      ];
      $('evolutionMetrics').innerHTML = metrics.map(m => `<div class="metric-row"><span class="metric-label">${m.label}</span><span class="metric-value">${m.detail} · ${Math.round(m.value)}/${m.max}</span><div class="metric-track"><div class="metric-fill" style="width:${m.value / m.max * 100}%"></div></div></div>`).join('');
    }
    function recordStudySession(minutes, sessionId) {
      const today = localDateKey();
      game.studyLog = game.studyLog || {};
      game.studyLog[today] = game.studyLog[today] || { sessions: 0, minutes: 0, ids: [] };
      const record = game.studyLog[today];
      record.ids = Array.isArray(record.ids) ? record.ids : [];
      if (sessionId && record.ids.includes(sessionId)) return;
      if (sessionId) record.ids.push(sessionId);
      record.sessions += 1;
      record.minutes += Math.max(1, Number(minutes) || 25);
    }
    function getStudyRecords() {
      const dates = Array.from({ length: 7 }, (_, index) => addDays(new Date(), index - 6));
      const records = dates.map(date => ({ date: localDateKey(date), label: date.toLocaleDateString(undefined, { weekday: 'short' }), minutes: 0, sessions: 0, today: localDateKey(date) === localDateKey() }));
      const lookup = Object.fromEntries(records.map(record => [record.date, record]));
      Object.entries(game.studyLog || {}).forEach(([date, value]) => {
        if (!lookup[date]) return;
        lookup[date].minutes += Number(value.minutes || 0);
        lookup[date].sessions += Number(value.sessions || 0);
      });
      // Include completed sessions from earlier versions of the planner.
      Object.keys(game.completed || {}).forEach(id => {
        const date = String(id).slice(0, 10);
        if (!game.completed[id] || !lookup[date] || (game.studyLog || {})[date]) return;
        lookup[date].sessions += 1;
        lookup[date].minutes += 25;
      });
      return records;
    }
    function renderStudyChart() {
      const chart = $('studyChart');
      if (!chart) return;
      const records = getStudyRecords();
      const max = Math.max(25, ...records.map(record => record.minutes));
      const totalMinutes = records.reduce((sum, record) => sum + record.minutes, 0);
      const totalSessions = records.reduce((sum, record) => sum + record.sessions, 0);
      chart.innerHTML = records.map(record => {
        const height = record.minutes ? Math.max(5, record.minutes / max * 100) : 2;
        return `<div class="chart-col ${record.today ? 'today' : ''}" title="${record.label}: ${record.minutes} focused minutes across ${record.sessions} sessions"><span class="chart-value">${record.minutes}m</span><div class="chart-bar-track"><div class="chart-bar-fill" style="height:${height}%"></div></div><span class="chart-day">${record.label}</span></div>`;
      }).join('');
      $('chartSummary').textContent = `${totalMinutes} focus minutes · ${totalSessions} ${totalSessions === 1 ? 'session' : 'sessions'}`;
    }

    function activateOwnerDemo() {
      stopTimer();
      // This is a local showcase profile, not a secure online account.
      game = {
        xp: 760, sessions: 19, streak: 7, bestStreak: 12,
        lastCompleted: localDateKey(), completed: {}, bonusDays: {}, dailyTasks: {},
        tests: [], profile: { name: 'Study Quest Owner', course: 'Undergraduate · Owner Demo', archetype: 'panda', color: '#c29bff', registered: true, ownerDemo: true },
        equipped: { outfit: 'focus-cap', skill: 'deep-focus' }, studyLog: {}
      };
      const minuteSamples = [55, 80, 35, 95, 65, 120, 75];
      const sessionSamples = [2, 3, 1, 3, 2, 4, 3];
      minuteSamples.forEach((minutes, index) => {
        const date = localDateKey(addDays(new Date(), index - 6));
        game.studyLog[date] = { minutes, sessions: sessionSamples[index], ids: [] };
      });
      const today = localDateKey();
      game.dailyTasks[today] = { recall: true, practice: true, review: true };
      const testSeed = [
        ['Algebra skill check', 'Mathematics', 18, 20, 6],
        ['Mechanics practice', 'Physics', 16, 20, 5],
        ['Programming logic quiz', 'Programming', 24, 30, 3],
        ['Weekly mixed mock', 'Mathematics', 43, 50, 1]
      ];
      game.tests = testSeed.map(([title, subject, score, max, daysAgo], i) => ({
        id: `owner_demo_${i}`, title, subject, score, max,
        date: localDateKey(addDays(new Date(), -daysAgo)),
        createdAt: addDays(new Date(), -daysAgo).getTime()
      }));

      $('subjects').value = 'Mathematics, Physics, Programming';
      updateWeakestOptions(); $('weakest').value = 'Mathematics';
      $('examDate').value = localDateKey(addDays(new Date(), 24));
      $('studyHours').value = '2.5'; $('studyDays').value = '6';
      $('focusLength').value = '25'; $('breakLength').value = '5';
      $('startTime').value = '17:00';
      $('activities').value = 'College, commute and football practice';
      $('playerName').value = game.profile.name;
      $('heroClass').value = game.profile.archetype;
      $('heroColor').value = game.profile.color;
      $('registerName').value = game.profile.name;
      $('registerCourse').value = 'Undergraduate';
      $('registerClass').value = game.profile.archetype;
      $('registerColor').value = game.profile.color;
      $('registrationScreen').classList.add('hidden');
      $('accountBadge').textContent = 'OWNER DEMO MODE';
      generateWeeklyPlan();
      renderTestSubjects();
      renderGame();
      setTimerPhase('focus', true);
      renderTimer();
      saveState();
      showToast('Owner demo loaded! Explore the sample dashboard, graph, tests and pet evolution. 👑');
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    function renderGame() {
      const level = getLevel();
      const title = levelNames[Math.min(level - 1, levelNames.length - 1)] || 'Legend';
      const data = getEvolutionData();
      const profile = game.profile;
      const archetype = archetypes[profile.archetype] || archetypes.fox;
      const outfit = rewards.find(r => r.id === game.equipped.outfit);
      const skill = rewards.find(r => r.id === game.equipped.skill);
      $('topLevel').textContent = `LEVEL ${level} · ${title.toUpperCase()}`;
      if ($('accountBadge')) $('accountBadge').textContent = profile.ownerDemo ? 'OWNER DEMO MODE' : 'PERSONAL DASHBOARD';
      $('heroAvatar').innerHTML = `<span class="avatar-core" aria-label="${esc(archetype.title)} companion pet">${petArt(profile.archetype)}</span><span class="avatar-stage" title="Pet evolution stage">${data.rank.icon}</span>${outfit ? `<span class="avatar-outfit" title="Equipped accessory">${outfit.emoji}</span>` : ''}${skill ? `<span class="avatar-skill" title="Unlocked skill">${skill.emoji}</span>` : ''}`;
      $('heroAvatar').className = `avatar pet-evo-${evolutionRanks.indexOf(data.rank)}`;
      $('heroAvatar').parentElement.parentElement.style.setProperty('--hero-accent', profile.color || '#9c8cff');
      $('characterTitle').textContent = profile.name || 'Your Player';
      $('characterSubtitle').textContent = `${profile.course ? profile.course + ' · ' : ''}${archetype.title} · ${archetype.skill}`;
      $('avatarRank').textContent = `${data.rank.name.toUpperCase()} PET · POWER ${data.power}`;
      $('avatarGear').textContent = [outfit ? outfit.name : 'No accessory', skill ? skill.name : 'No skill equipped'].join(' · ');
      $('petStreakLine').textContent = `🔥 ${game.streak}-day bond streak · ${game.streak ? 'Your buddy is growing!' : 'Study today to start the bond'}`;
      $('xpTotal').textContent = game.xp;
      $('streakTotal').textContent = `${game.streak} ${game.streak === 1 ? 'day' : 'days'}`;
      $('sessionsTotal').textContent = game.sessions;
      $('levelProgress').style.width = `${getLevelProgress()}%`;
      $('xpProgressText').textContent = `${getLevelProgress()} / 100 XP`;
      const next = rewards.find(r => !rewardUnlocked(r));
      $('nextReward').textContent = next ? next.name : 'Max tier';
      $('nextRewardSub').textContent = next ? next.description : 'You unlocked every reward';
      renderRewardVault();
      renderDailyTasks();
      renderTests();
      renderEvolution(data);
      renderStudyChart();
    }

    function readSettings() {
      const subjects = $('subjects').value.split(',').map(s => s.trim()).filter(Boolean);
      const unique = [...new Set(subjects)];
      const weak = $('weakest').value;
      const examDate = $('examDate').value || getDefaultExamDate();
      const studyHours = Math.min(8, Math.max(.5, Number($('studyHours').value) || 2));
      const studyDays = Math.min(7, Math.max(5, Number($('studyDays').value) || 6));
      const focus = Number($('focusLength').value) || 25;
      const rest = Number($('breakLength').value) || 5;
      const start = $('startTime').value || '17:00';
      const activities = $('activities').value.trim();
      return { subjects: unique, weakest: unique.includes(weak) ? weak : unique[0], examDate, studyHours, studyDays, focus, rest, start, activities };
    }
    function updateWeakestOptions() {
      const subjects = [...new Set($('subjects').value.split(',').map(s => s.trim()).filter(Boolean))];
      const previous = $('weakest').value;
      $('weakest').innerHTML = subjects.map(s => `<option value="${esc(s)}">${esc(s)}</option>`).join('');
      $('weakest').value = subjects.includes(previous) ? previous : (subjects[0] || '');
    }
    function generateWeeklyPlan() {
      const settings = readSettings();
      if (!settings.subjects.length) { showToast('Add at least one subject to create your plan.'); $('subjects').focus(); return; }
      const focusCount = Math.max(1, Math.round((settings.studyHours * 60) / settings.focus));
      const startParts = settings.start.split(':').map(Number);
      const startMinutes = startParts[0] * 60 + startParts[1];
      const today = new Date();
      const startOfWeek = new Date(today.getFullYear(), today.getMonth(), today.getDate());
      const days = [];
      let subjectCursor = 0;
      for (let i = 0; i < 7; i++) {
        const date = addDays(startOfWeek, i);
        // Protect Sunday for a weekly reset; a 5-day plan also gets a midweek recovery day.
        const isSunday = date.getDay() === 0;
        const isRest = settings.studyDays === 5 ? (isSunday || date.getDay() === 3) : settings.studyDays === 6 ? isSunday : false;
        const count = isRest ? 0 : (settings.studyDays === 7 && isSunday ? Math.max(1, Math.ceil(focusCount * .6)) : focusCount);
        const sessions = [];
        const plannedCount = count;
        for (let j = 0; j < plannedCount; j++) {
          // Give the hardest subject roughly two out of every five sessions.
          let subject;
          if (j === 0 || (j % 3 === 0)) subject = settings.weakest;
          else {
            const others = settings.subjects.filter(s => s !== settings.weakest);
            if (!others.length) subject = settings.weakest;
            else { subject = others[subjectCursor % others.length]; subjectCursor++; }
          }
          const subjectIndex = settings.subjects.indexOf(subject);
          const dateKey = localDateKey(date);
          const id = `${dateKey}_${j}_${subjectIndex}`;
          const minute = startMinutes + j * (settings.focus + settings.rest);
          const focusAreas = [
            { action: 'Master one high-priority concept', method: 'Feynman technique', goal: 'Break one important topic into 3 key ideas. Explain it aloud without looking at your notes.' },
            { action: 'Solve exam-style questions', method: 'Worked examples + practice', goal: 'Solve 5 questions independently. Mark any step where you got stuck.' },
            { action: 'Recall facts, terms or formulas', method: 'Flashcards + active recall', goal: 'Recall 8 key facts or formulas from memory, then check and correct them.' },
            { action: 'Strengthen weak areas', method: 'Error log + spaced review', goal: 'Redo 3 questions you previously missed and write why the correct method works.' },
            { action: 'Timed practice challenge', method: 'Timed question set', goal: 'Attempt 5 mixed questions under a time limit and review every answer.' }
          ];
          const focus = focusAreas[(i + j) % focusAreas.length];
          const action = j === 0 ? `Priority warm-up: ${focus.action.toLowerCase()}` : focus.action;
          const method = planMethodForSubject(subject, focus.method);
          const microGoal = settings.weakest === subject && j === 0
            ? `PRIORITY: ${focus.goal}`
            : focus.goal;
          sessions.push({ id, subject, action, method, microGoal, start: timeLabel(minute), duration: settings.focus, date: dateKey, index: j });
        }
        days.push({ date: localDateKey(date), label: dayName(date), sessions, isRest, isSunday, activities: settings.activities });
      }
      plan = { settings, days, createdAt: new Date().toISOString() };
      selectedDate = localDateKey();
      timer.focus = settings.focus; timer.rest = settings.rest;
      if (!timer.running) setTimerPhase('focus', true);
      saveState(); renderPlan(); renderTimer(); renderTestSubjects();
      showToast('Your weekly quest is ready. Let’s level up! ✦');
    }
    function renderPlan() {
      if (!plan) return;
      const exam = dateFromKey(plan.settings.examDate);
      const today = new Date(); today.setHours(0,0,0,0);
      const daysLeft = Math.ceil((exam - today) / 86400000);
      $('weekSubtitle').textContent = daysLeft >= 0 ? `${daysLeft} day${daysLeft === 1 ? '' : 's'} until your exam · ${plan.settings.subjects.length} subjects in rotation` : 'Your exam date has passed — update it to plan your next one.';
      $('weekStrip').innerHTML = plan.days.map(day => {
        const date = dateFromKey(day.date);
        const finished = day.sessions.filter(s => game.completed[s.id]).length;
        const total = day.sessions.length;
        return `<button class="day-btn ${day.date === selectedDate ? 'active' : ''}" data-date="${day.date}" aria-label="Select ${day.label} ${niceDate(date)}"><span class="day-name">${day.label.toUpperCase()}</span><span class="day-date">${date.getDate()}</span><span class="day-count">${total ? `${finished}/${total} done` : 'Recovery'}</span><div class="day-progress"><span style="width:${total ? finished / total * 100 : 0}%"></span></div></button>`;
      }).join('');
      $('weekStrip').querySelectorAll('.day-btn').forEach(btn => btn.addEventListener('click', () => { selectedDate = btn.dataset.date; renderPlan(); }));
      renderSelectedDay(); renderDailyQuest(); renderWeeklyTable();
    }
    function renderSelectedDay() {
      const day = plan.days.find(d => d.date === selectedDate) || plan.days[0];
      const date = dateFromKey(day.date);
      const done = day.sessions.filter(s => game.completed[s.id]).length;
      $('selectedDayTitle').textContent = `${day.label}, ${niceDate(date)} missions`;
      $('selectedDayMeta').textContent = day.sessions.length ? `${done} / ${day.sessions.length} sessions complete` : 'Recovery day';
      if (!day.sessions.length) {
        $('taskList').innerHTML = `<div class="empty-day">🌿 Recovery day. Take a proper break, get some movement and sleep well. A sustainable plan includes rest.</div>`;
        return;
      }
      $('taskList').innerHTML = day.sessions.map((s, index) => {
        const isDone = Boolean(game.completed[s.id]);
        const icons = ['📘','🧩','✍️','🔁'];
        return `<div class="task ${isDone ? 'done' : ''}"><div class="task-icon">${icons[index % icons.length]}</div><div><div class="task-title">${esc(s.subject)} · ${esc(s.action)}</div><div class="task-meta">${isDone ? 'Completed · +25 XP earned' : `${s.duration} min focus · ${esc(s.method || 'Active learning')} · ${esc(plan.settings.weakest === s.subject ? 'Priority subject' : 'Study session')}`}</div><div class="task-meta">${esc(s.microGoal || '')}</div></div><div class="task-actions"><span class="task-time">${esc(s.start)}</span><button class="task-btn" data-task="${esc(s.id)}" ${isDone ? 'disabled' : ''} title="${isDone ? 'Completed' : 'Start this session'}">${isDone ? '✓' : '▶'}</button></div></div>`;
      }).join('');
      $('taskList').querySelectorAll('[data-task]').forEach(btn => btn.addEventListener('click', () => startTask(btn.dataset.task)));
    }
    function renderWeeklyTable() {
      if (!plan || !Array.isArray(plan.days)) return;
      const rows = [];
      plan.days.forEach(day => {
        const date = dateFromKey(day.date);
        const dayLabel = `${day.label} · ${niceDate(date)}`;
        day.sessions.forEach((session, index) => {
          const complete = Boolean(game.completed[session.id]);
          const startParts = session.start.match(/^(\d+):(\d+)\s(AM|PM)$/);
          let slot = session.start;
          if (startParts) {
            let h = Number(startParts[1]) % 12 + (startParts[3] === 'PM' ? 12 : 0);
            const end = (h * 60 + Number(startParts[2]) + session.duration) % (24 * 60);
            slot = `${session.start} – ${timeLabel(end)}`;
          }
          rows.push(`<tr><td class="day-cell">${esc(dayLabel)}${index === 0 && plan.settings.weakest === session.subject ? '<br><span style="color:#a8f1d8;font-size:8px">PEAK FOCUS</span>' : ''}</td><td class="time-cell">${esc(slot)}<br><span style="color:#7f89a7;font-size:8px">${session.duration}m focus + ${plan.settings.rest}m break</span></td><td class="subject-cell">${esc(session.subject)}</td><td class="goal-cell">${esc(session.microGoal || session.action)}</td><td class="method-cell">${esc(session.method || 'Active recall')}</td><td class="status-cell"><span class="table-status ${complete ? 'done' : ''}">${complete ? '✓ CLEARED' : '○ TO DO'}</span></td></tr>`);
        });
        if (day.isRest && !day.sessions.length) {
          rows.push(`<tr><td class="day-cell">${esc(dayLabel)}</td><td class="time-cell">Flexible</td><td class="subject-cell">Recovery day</td><td class="goal-cell">No heavy study blocks. Rest, move a little and protect your sleep.</td><td class="method-cell">Rest + reset</td><td class="status-cell"><span class="table-status review">🌿 REST</span></td></tr>`);
        }
        const lastSession = day.sessions[day.sessions.length - 1];
        const wrapTime = lastSession ? timeLabel(((() => { const m = lastSession.start.match(/^(\d+):(\d+)\s(AM|PM)$/); if (!m) return 0; return ((Number(m[1]) % 12 + (m[3] === 'PM' ? 12 : 0)) * 60 + Number(m[2]) + lastSession.duration + plan.settings.rest) % 1440; })())) : 'Flexible';
        rows.push(`<tr><td class="day-cell">${esc(dayLabel)}</td><td class="time-cell">${esc(wrapTime)}<br><span style="color:#7f89a7;font-size:8px">10 minutes</span></td><td class="subject-cell">Daily wrap-up</td><td class="goal-cell">Recall 3 things learned, note 1 doubt and choose tomorrow's first task.</td><td class="method-cell">Reflection + retrieval practice</td><td class="status-cell"><span class="table-status review">✦ REVIEW</span></td></tr>`);
        if (day.isSunday || date.getDay() === 0) {
          rows.push(`<tr><td class="day-cell">${esc(dayLabel)}</td><td class="time-cell">Flexible<br><span style="color:#7f89a7;font-size:8px">30 minutes</span></td><td class="subject-cell">Sunday reset</td><td class="goal-cell">Review the week's wins and mistakes, retry 3 difficult questions and set next week's priorities.</td><td class="method-cell">Weekly reflection + mixed quiz</td><td class="status-cell"><span class="table-status review">🌿 LIGHT REVIEW</span></td></tr>`);
        }
      });
      $('weeklyTableBody').innerHTML = rows.length ? rows.join('') : '<tr><td colspan="6" class="table-empty">Generate your study plan to build your weekly mission map.</td></tr>';
    }

    function renderDailyQuest() {
      const today = localDateKey();
      const todayDone = plan && plan.days.find(d => d.date === today) ? plan.days.find(d => d.date === today).sessions.filter(s => game.completed[s.id]).length : 0;
      const target = 2;
      const bonusDone = Boolean(game.bonusDays[today]);
      $('dailyQuestText').textContent = bonusDone ? 'Daily side quest cleared! You showed up and completed 2 focus sessions. +10 bonus XP earned.' : `Complete ${target} focus sessions today to claim a +10 XP consistency bonus.`;
      $('dailyQuestCount').textContent = `${Math.min(todayDone, target)} / ${target}`;
      $('dailyQuestProgress').style.width = `${Math.min(100, todayDone / target * 100)}%`;
    }

    function renderDailyTasks() {
      const today = localDateKey();
      const savedTasks = game.dailyTasks[today] || {};
      const done = dailyMissions.filter(m => savedTasks[m.id]).length;
      $('dailyTaskList').innerHTML = dailyMissions.map(mission => {
        const complete = Boolean(savedTasks[mission.id]);
        return `<div class="mission ${complete ? 'completed' : ''}"><div class="mission-icon">${mission.icon}</div><div><div class="mission-name">${mission.name}</div><div class="mission-desc">${mission.desc}</div></div><button type="button" class="mission-action" data-mission="${mission.id}" ${complete ? 'disabled' : ''}>${complete ? '✓ DONE' : '+8 XP'}</button></div>`;
      }).join('');
      $('dailyTaskList').querySelectorAll('[data-mission]').forEach(button => button.addEventListener('click', () => completeDailyMission(button.dataset.mission)));
      $('dailyTaskCount').textContent = `${done} / ${dailyMissions.length} complete`;
      $('dailyTaskProgress').style.width = `${done / dailyMissions.length * 100}%`;
    }
    function completeDailyMission(id) {
      const mission = dailyMissions.find(item => item.id === id);
      if (!mission) return;
      const today = localDateKey();
      game.dailyTasks[today] = game.dailyTasks[today] || {};
      if (game.dailyTasks[today][id]) return;
      game.dailyTasks[today][id] = true;
      game.xp += 8;
      const completeCount = dailyMissions.filter(item => game.dailyTasks[today][item.id]).length;
      if (completeCount === dailyMissions.length && !game.bonusDays[`missions_${today}`]) {
        game.xp += 10;
        game.bonusDays[`missions_${today}`] = true;
        showToast('DAILY BOARD CLEARED! +34 XP total. Your pet is evolving! 🌟');
      } else {
        showToast(`${mission.name} complete! +8 XP. One more win for your hero. ✦`);
      }
      saveState(); renderGame(); renderDailyQuest();
    }
    function renderTestSubjects() {
      const subjects = (plan && plan.settings && plan.settings.subjects.length)
        ? plan.settings.subjects
        : $('subjects').value.split(',').map(item => item.trim()).filter(Boolean);
      const current = $('testSubject').value;
      const list = subjects.length ? subjects : ['General'];
      $('testSubject').innerHTML = list.map(subject => `<option value="${esc(subject)}">${esc(subject)}</option>`).join('');
      if (list.includes(current)) $('testSubject').value = current;
    }
    function renderTests() {
      const stats = getTestStats();
      $('testAverage').textContent = stats.count ? `${Math.round(stats.average)}%` : 'No tests yet';
      const tests = [...(game.tests || [])].sort((a,b) => (b.createdAt || 0) - (a.createdAt || 0)).slice(0, 5);
      $('testHistory').innerHTML = tests.length ? tests.map(test => {
        const pct = Number(test.max) ? Math.round(Number(test.score) / Number(test.max) * 100) : 0;
        return `<div class="test-entry"><div><strong>${esc(test.title)}</strong><small>${esc(test.subject)} · ${esc(test.date || '')}</small></div><span class="test-score">${esc(test.score)} / ${esc(test.max)} · ${pct}%</span></div>`;
      }).join('') : '<div class="no-tests">Your test records will appear here. Your first test starts your mastery journey!</div>';
    }
    function submitTest(event) {
      event.preventDefault();
      const title = $('testTitle').value.trim();
      const subject = $('testSubject').value;
      const score = Number($('testScore').value);
      const max = Number($('testMax').value);
      if (!title || !Number.isFinite(score) || !Number.isFinite(max) || max <= 0 || score < 0 || score > max) {
        showToast('Check your test name and marks. Score must be between 0 and total marks.');
        return;
      }
      const previousLevel = getLevel();
      const percent = score / max * 100;
      game.tests.push({ id: `${Date.now()}_${Math.random().toString(36).slice(2,7)}`, title, subject, score, max, date: localDateKey(), createdAt: Date.now() });
      game.xp += 10 + (percent >= 80 ? 5 : 0);
      saveState(); renderGame(); renderPlan();
      $('testTitle').value = ''; $('testScore').value = ''; $('testMax').value = '20';
      const levelMessage = getLevel() > previousLevel ? ` LEVEL UP to ${getLevel()}!` : '';
      showToast(`Test recorded: ${Math.round(percent)}%. ${percent >= 80 ? '+15 XP earned!' : '+10 XP earned.'}${levelMessage}`);
    }

    function saveHeroProfile() {
      const name = $('playerName').value.trim().slice(0, 20) || 'My Hero';
      const archetype = $('heroClass').value;
      const color = /^#[0-9a-f]{6}$/i.test($('heroColor').value) ? $('heroColor').value : '#9c8cff';
      game.profile = { ...game.profile, name, archetype, color, registered: true, ownerDemo: false };
      saveState(); renderGame();
      showToast(`${name} adopted ${archetypes[archetype].title}! Keep studying to evolve your buddy.`);
    }

    function setTimerPhase(phase, reset = false) {
      timer.phase = phase;
      timer.duration = (phase === 'focus' ? timer.focus : timer.rest) * 60;
      if (reset) timer.remaining = timer.duration;
      $('phaseChip').textContent = phase === 'focus' ? 'FOCUS MODE' : 'BREAK TIME';
      $('phaseChip').style.color = phase === 'focus' ? 'var(--mint)' : 'var(--yellow)';
      $('phaseChip').style.background = phase === 'focus' ? 'rgba(102,224,189,.1)' : 'rgba(255,211,110,.1)';
      $('timerCaption').textContent = phase === 'focus' ? 'READY WHEN YOU ARE' : 'RESET YOUR MIND';
      renderTimer();
    }
    function renderTimer() {
      const mins = Math.floor(timer.remaining / 60);
      const secs = timer.remaining % 60;
      $('timerDisplay').textContent = `${String(mins).padStart(2,'0')}:${String(secs).padStart(2,'0')}`;
      const circumference = 2 * Math.PI * 85;
      const ratio = timer.duration ? timer.remaining / timer.duration : 1;
      $('timerCircle').style.strokeDasharray = circumference;
      $('timerCircle').style.strokeDashoffset = circumference * (1 - ratio);
      $('timerCircle').style.stroke = timer.phase === 'focus' ? 'var(--purple)' : 'var(--mint)';
      $('startPause').textContent = timer.running ? 'Pause' : (timer.remaining === timer.duration ? (timer.phase === 'focus' ? 'Start focus' : 'Start break') : 'Resume');
      $('timerSubject').textContent = activeTaskId ? `Quest: ${findTask(activeTaskId)?.subject || 'Study session'}` : (timer.phase === 'focus' ? 'Choose a session from your weekly quest' : 'A short pause helps your brain reset');
      document.querySelectorAll('.preset').forEach(p => p.classList.toggle('active', Number(p.dataset.focus) === timer.focus && Number(p.dataset.break) === timer.rest));
    }
    function findTask(id) {
      if (!plan) return null;
      for (const day of plan.days) { const found = day.sessions.find(s => s.id === id); if (found) return found; }
      return null;
    }
    function startTask(id) {
      const task = findTask(id);
      if (!task || game.completed[id]) return;
      activeTaskId = id;
      timer.focus = task.duration;
      const settingsRest = plan.settings.rest;
      timer.rest = settingsRest;
      stopTimer(); setTimerPhase('focus', true); renderTimer();
      startTimer();
      $('timerPanel')?.scrollIntoView({ behavior: 'smooth', block: 'nearest' });
      showToast(`Focus on ${task.subject}. One session at a time!`);
    }
    function startTimer() {
      if (timer.running) return;
      timer.running = true; renderTimer();
      timer.interval = setInterval(() => {
        timer.remaining = Math.max(0, timer.remaining - 1);
        renderTimer();
        if (timer.remaining <= 0) timerFinished();
      }, 1000);
    }
    function stopTimer() {
      timer.running = false;
      if (timer.interval) clearInterval(timer.interval);
      timer.interval = null;
    }
    function timerFinished() {
      stopTimer();
      if (timer.phase === 'focus') {
        if (activeTaskId && !game.completed[activeTaskId]) completeSession(activeTaskId);
        else { game.xp += 25; game.sessions += 1; updateStreak(); recordStudySession(timer.focus, `quick_${Date.now()}`); saveState(); renderGame(); }
        setTimerPhase('break', true);
        showToast('Focus session complete! +25 XP. Enjoy your break. ✦');
      } else {
        setTimerPhase('focus', true);
        showToast('Break finished. Ready for another quest?');
      }
    }
    function updateStreak() {
      const today = localDateKey();
      const yesterday = localDateKey(addDays(new Date(), -1));
      if (game.lastCompleted !== today) {
        game.streak = game.lastCompleted === yesterday ? game.streak + 1 : 1;
        game.bestStreak = Math.max(game.bestStreak || 0, game.streak);
        game.lastCompleted = today;
      }
    }
    function completeSession(id) {
      if (game.completed[id]) return;
      const previousLevel = getLevel();
      game.completed[id] = true;
      const completedTask = findTask(id);
      recordStudySession(completedTask ? completedTask.duration : timer.focus, id);
      game.xp += 25;
      game.sessions += 1;
      updateStreak();
      const today = localDateKey();
      const todaySessions = plan.days.find(d => d.date === today);
      const doneToday = todaySessions ? todaySessions.sessions.filter(s => game.completed[s.id]).length : 0;
      if (doneToday >= 2 && !game.bonusDays[today]) { game.xp += 10; game.bonusDays[today] = true; }
      saveState(); renderGame(); renderPlan();
      if (getLevel() > previousLevel) showToast(`LEVEL UP! You reached level ${getLevel()} — new rewards unlocked! 🏆`);
    }

    function renderPetPickerArt() {
      document.querySelectorAll('[data-pet-art]').forEach(node => {
        const type = node.dataset.petArt;
        node.innerHTML = petArt(type);
      });
      const glows = { fox:'rgba(255,145,76,.45)', owl:'rgba(169,148,255,.45)', dragon:'rgba(255,88,96,.48)', wolf:'rgba(133,181,239,.45)', panda:'rgba(143,219,125,.4)', robot:'rgba(77,224,233,.48)' };
      document.querySelectorAll('.pet-select-card').forEach(card => card.style.setProperty('--pet-glow', glows[card.dataset.pet] || 'rgba(156,140,255,.4)'));
    }
    function syncRegistrationPreview() {
      const type = $('registerClass').value;
      const archetype = archetypes[type] || archetypes.fox;
      $('registerAvatarPreview').innerHTML = `<span class="pet-preview-art">${petArt(type)}</span><span class="pet-preview-label">LV. 1 ${esc(archetype.title.split(' ')[0].toUpperCase())}</span>`;
      $('registerAvatarPreview').style.setProperty('--register-accent', $('registerColor').value || '#9c8cff');
      $('registerPetGrid').style.setProperty('--register-accent', $('registerColor').value || '#9c8cff');
      document.querySelectorAll('.pet-select-card').forEach(card => {
        const selected = card.dataset.pet === type;
        card.classList.toggle('selected', selected);
        card.setAttribute('aria-pressed', String(selected));
      });
    }
    function registerStudent(event) {
      event.preventDefault();
      const name = $('registerName').value.trim().slice(0, 20);
      if (!name) { $('registerName').focus(); return; }
      game.profile = {
        ...game.profile,
        name,
        course: $('registerCourse').value,
        archetype: $('registerClass').value,
        color: $('registerColor').value || '#9c8cff',
        registered: true,
        ownerDemo: false
      };
      $('playerName').value = game.profile.name;
      $('heroClass').value = game.profile.archetype;
      $('heroColor').value = game.profile.color;
      saveState();
      $('registrationScreen').classList.add('hidden');
      renderGame();
      showToast(`Welcome to Study Quest, ${name}! Your companion's journey begins now. ✦`);
      $('setup').scrollIntoView({ behavior: 'smooth', block: 'start' });
    }

    $('ownerDemoButton').addEventListener('click', activateOwnerDemo);
    $('loadOwnerDemoTop').addEventListener('click', activateOwnerDemo);
    $('registerForm').addEventListener('submit', registerStudent);
    $('registerClass').addEventListener('change', syncRegistrationPreview);
    $('registerPetGrid').addEventListener('click', (event) => {
      const card = event.target.closest('[data-pet]');
      if (!card) return;
      $('registerClass').value = card.dataset.pet;
      syncRegistrationPreview();
    });
    $('registerColor').addEventListener('input', syncRegistrationPreview);
    $('startPause').addEventListener('click', () => timer.running ? (stopTimer(), renderTimer()) : startTimer());
    $('resetTimer').addEventListener('click', () => { stopTimer(); setTimerPhase(timer.phase, true); });
    document.querySelectorAll('.preset').forEach(btn => btn.addEventListener('click', () => {
      stopTimer(); timer.focus = Number(btn.dataset.focus); timer.rest = Number(btn.dataset.break); activeTaskId = null; setTimerPhase('focus', true); renderTimer();
    }));
    $('generatePlan').addEventListener('click', generateWeeklyPlan);
    $('saveHero').addEventListener('click', saveHeroProfile);
    $('testForm').addEventListener('submit', submitTest);
    $('regeneratePlan').addEventListener('click', generateWeeklyPlan);
    $('subjects').addEventListener('input', updateWeakestOptions);
    $('toggleSetup').addEventListener('click', () => {
      $('setupContent').classList.toggle('hidden');
      $('toggleSetup').textContent = $('setupContent').classList.contains('hidden') ? 'Show setup ↓' : 'Hide setup ↑';
    });
    $('resetProgress').addEventListener('click', () => {
      const ok = confirm('Reset XP, streaks and completed sessions? Your study setup will stay.');
      if (!ok) return;
      stopTimer(); game = { xp: 0, sessions: 0, streak: 0, bestStreak: 0, lastCompleted: null, completed: {}, bonusDays: {}, dailyTasks: {}, tests: [], studyLog: {}, profile: { ...game.profile }, equipped: { outfit: null, skill: null } };
      saveState(); renderGame(); if (plan) renderPlan(); setTimerPhase('focus', true); showToast('Your game progress has been reset. Your hero profile stays! Fresh start.');
    });

    // Restore the student's personal hero and saved study settings.
    $('registrationScreen').classList.toggle('hidden', Boolean(game.profile.registered));
    $('registerName').value = game.profile.name === 'My Hero' ? '' : (game.profile.name || '');
    $('registerCourse').value = game.profile.course || 'Undergraduate';
    $('registerClass').value = game.profile.archetype || 'fox';
    $('registerColor').value = game.profile.color || '#9c8cff';
    renderPetPickerArt();
    syncRegistrationPreview();
    $('playerName').value = game.profile.name || 'My Hero';
    $('heroClass').value = game.profile.archetype || 'fox';
    $('heroColor').value = game.profile.color || '#9c8cff';
    if (plan && plan.settings) {
      $('subjects').value = plan.settings.subjects.join(', ');
      updateWeakestOptions(); $('weakest').value = plan.settings.weakest;
      $('examDate').value = plan.settings.examDate;
      $('studyHours').value = plan.settings.studyHours;
      $('studyDays').value = String(plan.settings.studyDays);
      $('focusLength').value = String(plan.settings.focus);
      $('breakLength').value = String(plan.settings.rest);
      $('startTime').value = plan.settings.start;
      $('activities').value = plan.settings.activities || '';
      timer.focus = plan.settings.focus; timer.rest = plan.settings.rest;
      const today = localDateKey();
      selectedDate = plan.days.some(d => d.date === today) ? today : plan.days[0].date;
      renderPlan(); setTimerPhase('focus', true);
    } else {
      $('examDate').value = getDefaultExamDate();
      updateWeakestOptions();
      // Show a sample week immediately so the page has something to explore.
      generateWeeklyPlan();
    }
    renderTestSubjects();
    renderGame(); renderTimer();
    $('studyTip').textContent = tips[new Date().getDay() % tips.length];
  </script>
</body>
</html>
