# Team Radio

- `index.html`：全螢幕字卡播放器
- `studio.html`：Team Radio 製作台，分別產生 Logo、語音、字幕，再整合成懸浮面板
- `team-radio.js`：網站外掛本體，不需要其他套件
- `voice-engine/`：離線語音引擎，要和上面兩個網頁放在同一個位置
- `DESIGN.md`：面板設計規範

## 放進網站

```html
<script src="team-radio.js"></script>
<script src="welcome.teamradio.js"></script>
<team-radio data="welcome" position="bottom-left" closable></team-radio>
```

`welcome.teamradio.js` 由製作台下載。拿掉 `position`，面板會排在內文裡。加上 `align="center"`，字幕會置中。

外觀可用 CSS 變數調整：

```css
team-radio { --tr-width: 560px; --tr-bg: rgb(0 0 0 / .3); --tr-line: #fff; --tr-glow: 96 174 255; --tr-radius: 22px; }
```

## 開源元件

- Kokoro-82M 語音模型、kokoro-js、phonemizer：Apache-2.0
- ONNX Runtime Web：MIT
- phonemizer 內含 eSpeak NG：GPL-3.0，再散布或商業使用前請確認授權條件
- 字型 Barlow Condensed、Montserrat、Noto Sans：SIL OFL 1.1
