---
name: Team Radio
colors:
  primary: "#000000"
  on-panel: "#FFFFFF"
  glow: "#60AEFF"
typography:
  name:
    fontFamily: Barlow Condensed
    fontSize: 30px
    fontWeight: 700
    lineHeight: 1.1
  tag:
    fontFamily: Montserrat
    fontSize: 16px
    fontWeight: 900
    lineHeight: 1.3
  subtitle:
    fontFamily: Noto Sans
    fontSize: 26px
    fontWeight: 700
    lineHeight: 1.36
rounded:
  panel: 22px
spacing:
  panel-inset: 30px
  screen-margin: 20px
motion:
  surface-enter:
    duration: 240ms
    delay: 0ms
    timingFunction: ease-out
components:
  panel:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-panel}"
    rounded: "{rounded.panel}"
    width: 640px
    height: 226px
---

## Overview

像夜間轉播車裡亮著的通話窗：一塊無色的透明玻璃，邊緣是一圈白色燈管，兩側滲出淡淡藍光。看得到後面的畫面，但字幕永遠讀得清楚。

## Colors

- primary：面板底色，中性無色調，預設透明度 70%（不透明度 30%）。文字與圓標固定加上深色陰影，讓白字在淺色背景上也讀得到；背景很花或很亮時，把透明度調低到 45% 左右。
- on-panel：邊線、名稱、小字、字幕和圓標。邊線不透明度 94%。
- glow：只用在邊線兩側的光暈，不拿來當文字或按鈕顏色。

## Typography

名稱與小字的英文自動轉大寫，字幕保留原本大小寫。中文一律用 Noto Sans TC 粗體，不用斜體。字幕最多兩行，放不下時依序縮為 23、20、17px。

## Layout

基準尺寸 640 × 226，整塊等比例縮放，分成兩行。第一行沿用原字卡比例：左側是直徑 99 的圓形 Logo；波形圓標直徑 41，貼在 Logo 右下角外側；小字緊接在圓標右邊；名稱在上方，左緣落在圓標中心略偏左。第二行：字幕，使用整個面板寬度，預設靠左，也可置中。容器小於 480px 時改用 360 × 204 的比例，分行方式不變。

## Elevation & Depth

背景模糊 3px，保留通透感。光暈內外各兩層：5px 約 45%、20px 約 35%，內側略淡。

## Shapes

四角圓角 22px，邊線 1.6px，四邊同寬。

## Motion & Micro-interaction

停止時圓標是播放鍵，播放時變成 12 根長條的波形。使用者設定減少動態時，波形靜止，字幕照常更換。

## Do's and Don'ts

- 光暈保持若有似無，不要變成實心藍框。
- 不要自動播放又不給暫停鍵。
- 不要把長文章放進字幕，一句控制在 32 個英文字母或 16 個中文字左右。
