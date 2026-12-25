# 大貿險家｜音構工坊 · Suno v4.5/v5 × Flow Music (Lyria 4) 提示詞工具

[![GitHub Pages](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-2dd4bf?style=flat-square)](https://coolokey.github.io/suno-flow-prompt-studio/)

專為繁體中文音樂創作者與 AI MV 製片設計的**零後端、純前端單頁互動工作站**。一次產出適用於 **Suno（v4.5 / v5 與舊版 200 字精簡）** 與 **Google Flow Music（Lyria 4）** 的高精準英文音樂提示詞、負向排除詞、結構化多語歌詞，並內建 **Web Audio API 即時試聽引擎**。

👉 **線上立即使用**：<https://coolokey.github.io/suno-flow-prompt-studio/>

---

## 核心特色

### 1. 即時範例試聽引擎（Web Audio API · 免外連音檔）
在決定參數前就能直接聽見風格與編曲差異：
- **曲風 4 小節循環試聽**：依據目前選擇的曲風、BPM、調性、節奏與自選樂器即時演奏。
- **節奏律動對比**：純鼓組示範 `穩定四拍`、`微搖擺 Swing`、`疾走高速`、`半拍 Half-time`、`自由慢拍`。
- **人聲音域與唱腔示意**：共振峰合成器示範女聲／男聲音域、氣音／菸嗓質地、饒舌踩拍與對唱音域差。
- **18 種樂器單獨試音**：支援平台鋼琴、Rhodes、大鍵琴、管風琴、古琴、二胡、洞簫、薩克斯風、808、DJ 刷碟等即時單音／短樂句示範。

### 2. 雙平台高精準提示詞同步輸出（`OUTPUT BUS`）＋ 全中文翻譯對照
- **Suno v4.5 / v5**：支援 1,000 字元高精準 5 段式製作規格（亦保留 200 字精簡高相容版）、獨立 **Exclude Styles** 欄（自動剔除 `no` / `don't` 防止反向激活）、`[Chorus | ...]` 管線進階標籤。
- **Google Flow Music（Lyria 4）**：輸出符合 6 層架構的**自然英文敘事提示詞**、**時間軸動態編排**，以及 3 句生完初版可直接對話微調的後製指令。
- **🇹🇼 即時中文翻譯對照**：所有英文提示詞（Suno Style、Exclude Styles、雙人拆軌 Track A/B、Flow 敘事與時間軸、對話微調指令）下方皆附完整繁體中文翻譯，閱讀零障礙，按「複製」仍直接輸出純英文貼到平台。
- **🇹🇼 鎖定台灣人自然中文發音**：預設啟用台灣華語流行腔（`authentic Taiwanese Mandarin / native Taipei Mandopop accent`），並於 `Exclude Styles` 自動排除北方捲舌與兒化音，另擴充台灣常見異讀詞（垃圾、友誼、企業、品質、角色等）Sing/Show 雙軌校音。

### 3. ✨ AI 圖文轉提示詞（多模態文字＋圖片判定）
- **放入任何內容或圖片**：支援貼上故事、課文、MV 腳本、貼文，並支援**點擊上傳、拖曳或直接 `Ctrl + V` 貼上圖片**。
- **Gemini 多模態自動判定**：輸入個人 Gemini API Key（附 Google AI Studio 免費取得連結，僅存本機瀏覽器），由 `gemini-2.5-flash` / `gemini-2.5-pro` 自動解讀文字與畫面意境，判定最適合的曲風、心情、BPM、人聲，一次生成 **Suno＋Flow 雙平台中英提示詞**與**專屬結構化原創歌詞**，並可一鍵試聽曲風或送入破音字校音頁。
- **離線同樣 100% 可用**：不填 API Key 時，主頁仍內建離線中翻英聲學語意解析與 15 種曲風試聽引擎。

### 4. MV 與雙人對決實戰工具
- **雙人拆軌防串音模式**：自動產生同 BPM、聲線對比鮮明的 **Track A（重拍硬停）** 與 **Track B（刷碟進場漸強）** 兩套提示詞。
- **華語破音字雙軌校音（Sing vs Show）**：自動掃描常見 AI 易誤讀破音字，一鍵產生同音字替換的 **Sing 演唱版**，同時保留正確用字的 **Show 字幕版**。
- **五語系零混字歌詞與實時品管 Linter**：完整支援繁體中文、簡體中文、英文、日文、韓文獨立詞庫，並即時偵測版權藝人名、衝突形容詞與字數風險。

---

## 本機使用方式

本專案為純靜態單頁應用（單一 `index.html`），不需任何建置步驟或套件安裝：

1. 直接開啟 [線上版](https://coolokey.github.io/suno-flow-prompt-studio/)。
2. 或下載 `index.html`，以現代瀏覽器（Chrome / Edge / Safari / Firefox）雙擊開啟即可離線使用。
