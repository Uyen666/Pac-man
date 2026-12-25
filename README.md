<h1 align="center">BIO-SYSTEM / BeamSeater (Industrial Retro Pac-Man)</h1>

<p align="center">
  <strong>Playable Industrial Retro CRT Endless Survival Pac-Man Built with HTML5 Canvas 2D &amp; Fixed-Timestep Physics</strong><br />
  結合復古 CRT 掃描線與工業科幻美學的無限生存吃豆人網頁遊戲（支援 PC 鍵盤與行動裝置 D-Pad）
</p>

<p align="center">
  <a href="https://uyen666.github.io/Pac-man/"><img src="https://img.shields.io/badge/Play%20Live-GitHub%20Pages-2ea043.svg?style=flat-square" alt="Play Live" /></a>
  <img src="https://img.shields.io/badge/HTML5-Canvas_2D-orange.svg?style=flat-square" alt="HTML5 Canvas 2D" />
  <img src="https://img.shields.io/badge/TailwindCSS-v3-38bdf8.svg?style=flat-square&logo=tailwindcss&logoColor=white" alt="TailwindCSS" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-brightgreen.svg?style=flat-square" alt="MIT License" /></a>
</p>

<p align="center">
  <a href="https://uyen666.github.io/Pac-man/"><strong>▶ Play Now / 線上試玩</strong></a> · <a href="#-english">English</a> · <a href="#-繁體中文">繁體中文</a>
</p>

| 🕹️ Arcade Console Title | 👾 Endless Bio-Overdrive Gameplay |
| :---: | :---: |
| <img src="assets/title.png" alt="BIO-SYSTEM title screen" width="380" /> | <img src="assets/gameplay.png" alt="BIO-SYSTEM maze gameplay" width="380" /> |

---

## 🇺🇸 English

### Overview

**BIO-SYSTEM (BeamSeater)** reimagines arcade Pac-Man as an endless industrial sci-fi CRT medical console survival game built with zero-dependency **HTML5 Canvas 2D** and a 40 FPS fixed-timestep physics accumulator (consistent across 60Hz–144Hz monitors).

- **Endless Bio-Overdrive Loop**: Standard pellets respawn every 5–10s, power pellets every 20s, and a new virus ghost spawns every 250 points (up to 12 ghosts).
- **Cross-Device Controls**: Arrow keys / `WASD` on desktop with turn-buffering, plus an industrial 3×3 touch D-Pad on mobile and `localStorage` high-score persistence.
- **Play Instantly**: Open the [Live Demo on GitHub Pages](https://uyen666.github.io/Pac-man/).

---

## 🇹🇼 繁體中文

**BIO-SYSTEM (BeamSeater)** 是一款結合復古 CRT 螢幕質感與工業科幻風格的無限極限生存 **Pac-Man** 網頁遊戲。支援直接於 [GitHub Pages 線上遊玩](https://uyen666.github.io/Pac-man/)。

## 🌟 專案特色 (Key Features)

- ♾️ **無限流生存機制 (Endless Bio-Overdrive Mode)**
  - **普通豆子重生**：被吃掉後會在 **5 ~ 10 秒（隨機倒數）** 自動重生，保持迷宮源源不絕有豆子可吃。
  - **超級生化電池重生**：被吃掉後在 **20 秒（固定倒數）** 自動在原角落重生，讓玩家隨時保有反擊的機會。
  - **動態病毒壓迫 (Dynamic Threat Scaling)**：場上鬼（Ghost）的數量會隨著玩家累計分數增加（**每 250 分新增 1 隻生化病毒**，最多上限 12 隻），挑戰難度隨時間直線攀升！
- 🕹️ **復古 CRT 工業風視覺設計 (Retro CRT & Industrial Aesthetics)**
  - 擬真 CRT 螢幕掃描線（Scanlines）、微閃爍（Flicker）與動態 Glitch 故障視覺效果。
  - 工業級重金屬邊框外殼、金屬螺絲細節與生化警戒配色（警示紅、鏽鐵棕與高光螢光黃）。
- 🎮 **經典吃豆人核心玩法重構 (Reengineered Pac-Man Mechanics)**
  - 20x20 經典/改版動態網格地圖，包含普通生化豆、超級生化電池（Power Pellets）、病毒巢穴閘門與無縫左右穿越地道。
  - 具備方向連動與嘴巴開合動畫的玩家主角能量球。
- 🦠 **多色動態 AI 病毒敵人 (Multi-Color Smart Virus Ghosts)**
  - 炫彩高光生化病毒群（多色動態霓虹核心），擁有獨立動態旋轉刺角與核心光暈。
  - **動態尋路與追擊 AI**：結合直線最短距離追擊、隨機走位避卡死機制與死胡同自動轉向。
  - **虛弱模式 (Frightened Mode)**：吃下超級電池後觸發 6 秒虛弱倒數，病毒轉為藍光隨機逃跑與白光閃爍警示，可被玩家反吃清除（+200分）並返回巢穴復活。
- 📱 **全平台跨裝置支援 (Cross-Device & Mobile Optimization)**
  - 支援 PC 鍵盤操作（方向鍵 / WASD）與行動裝置專用 **工業風 3x3 實體感觸控 D-Pad 懸浮控制板**。
  - 阻絕行動裝置雙擊放大與選取干擾 (`touch-action: manipulation`)，獲得流暢手遊體驗。
- ⏱️ **獨立物理時間軸鎖幀引擎 (Delta-Time Physics Engine)**
  - 採用 `requestAnimationFrame` 配合 40 FPS 固定物理步數（Physics Accumulator Loop），避免高刷新率螢幕（如 120Hz/144Hz）導致遊戲暴衝或速度異常。
- 💾 **本地得分紀錄持久化 (Local High Score Persistence)**
  - 使用 `localStorage` 自動記錄玩家的最高分（High Score）與上次遊玩成績（Last Run）。

---

## 🎨 UI 與視覺設計 (UI & Visual Design)

1. **主選單 Arcade 大廳 (`index.html`)**
   - **機台外殼**：四周包覆重型金屬邊框與斜角螺絲扣件。
   - **儀表資訊區**：即時載入並顯示歷史最高分與上次得分。
   - **互動引導**：霓虹發光標題與「INSERT COIN / PRESS START」工業風投幣按鈕。
2. **遊戲主控制台 (`secondpage.html`)**
   - **頂部 HUD 狀態欄**：顯示即時心跳脈搏分數 (`PULSE: XXX`) 與動態警戒狀態與病毒數量 (`STATUS: CRITICAL (GHOSTS: X)`)。
   - **中央 Canvas 視窗**：8px 深鏽色金屬外框，搭配四角發光警報燈號與 3-2-1 開場倒數 Overlay。
   - **底部 D-Pad 操作介面**：經典 3x3 按鍵佈局，按壓時具備金屬凹陷視覺反饋與發光 glow 效果。

---

## 🏗️ 系統架構與技術棧 (Architecture & Tech Stack)

### 核心技術 Stack
- **前端語言**：HTML5, JavaScript (ES6+ Native Vanilla)
- **渲染引擎**：HTML5 Canvas 2D Context API (零外部遊戲引擎套件依賴)
- **UI 樣式與字型**：
  - [Tailwind CSS (CDN)](https://tailwindcss.com/)
  - Google Fonts: `Space Grotesk` (標題/內文), `VT323` (復古像素字型), `Material Symbols Outlined` (系統圖示)

### 檔案結構 (Project Structure)
```
beamseater/
├── index.html         # 遊戲入口主頁 / Arcade 機台標題畫面 (High Score 顯示與投幣啟動)
├── secondpage.html    # 遊戲主控制台 (無限模式引擎、豆子重生機制、HUD 介面與 D-Pad)
└── README.md          # 專案說明文件
```

---

## 🕹️ 遊戲規則與操作說明 (Controls & Game Rules)

### 無限極限模式規則 (Endless Survival Rules)
- **普通生化豆 (Pellet)**：`+10` 分 / 顆，吃掉後 **5~10 秒隨機冷卻後重生**。
- **超級生化電池 (Super Pellet)**：`+50` 分 / 顆，吃掉後 **20 秒固定冷卻後重生**（觸發 6 秒病毒虛弱狀態）。
- **動態病毒增加**：每增加 **250 分**，場上會動態孵化 1 隻新病毒（預設 4 隻，上限 12 隻）。
- **清除虛弱病毒 (Eat Frightened Ghost)**：`+200` 分 / 隻。

### 操作方式 (Controls)
| 操作裝置 | 移動/轉向操作 | 說明 |
| :--- | :--- | :--- |
| **PC 鍵盤** | `↑` `↓` `←` `→` / `W` `A` `S` `D` | 預存下一次轉向指令，到達路口自動轉彎 |
| **行動裝置 / 滑鼠** | 螢幕下方 **D-Pad 方向按鈕** | 點擊/觸控箭頭按鈕控制移動方向 |
| **重新開始** | 遊戲結束時點擊畫面中央 | 讀取得分並返回主選單 |

---

## 🚀 如何運行本專案 (How to Run)

本專案為純前端原生（Zero-Dependency Static App），無需安裝 Node.js 或執行 Build 流程。

1. **直接雙擊開啟**：
   在檔案總管中雙擊 `index.html` 即可使用預設瀏覽器開啟遊玩。

2. **使用 Live Server 本地預覽 (推薦)**：
   若使用 VS Code，可安裝 `Live Server` 擴充功能，右鍵點擊 `index.html` 選擇 **"Open with Live Server"**。

---

## 📝 授權條款 (License)

本專案採用 [MIT License](LICENSE) 授權開放。
