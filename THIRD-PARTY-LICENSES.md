# 第三方套件授權

DeckJSON 本身採 GPL-3.0-or-later 授權（見 [LICENSE](LICENSE)）。

`deckjson.html` 為單檔封裝成品，內嵌以下第三方函式庫（原始檔位於 `src/vendor/`）。各套件著作權歸原作者所有，授權條款如下列出，依各授權條款要求保留聲明。以下套件的授權（MIT、Apache-2.0）皆與 GPL-3.0 相容。各套件的版權聲明同時隨原始檔放在 `src/vendor/` 內該套件檔案的開頭，打包後仍留在 `deckjson.html` 裡，單獨取得成品檔也看得到。

## PptxGenJS

- 版本：3.12.0
- 授權：MIT License
- 版權：Copyright (c) 2015-present Brent Ely (gitbrent) and PptxGenJS contributors
- 專案：https://github.com/gitbrent/PptxGenJS

## JSZip

- 版本：3.10.1
- 授權：雙授權 MIT License 或 GPLv3（DeckJSON 選用其 MIT 條款）
- 版權：Copyright (c) 2009-2016 Stuart Knightley, David Duponchel, Franz Buchinger, António Afonso
- 專案：https://github.com/Stuk/jszip
- 附帶套件：JSZip 內部使用 pako（MIT License）：https://github.com/nodeca/pako

## html2canvas

- 版本：1.4.1
- 授權：MIT License
- 版權：Copyright (c) 2022 Niklas von Hertzen
- 專案：https://github.com/niklasvh/html2canvas

## KaTeX

- 版本：0.18.9（含 `fonts/` 下 20 個 woff2 字型，打包時以 data: URL 內嵌）
- 授權：MIT License
- 版權：Copyright (c) 2013-2020 Khan Academy and other contributors
- 專案：https://github.com/KaTeX/KaTeX
- 用途：畫布上排版方程式段落（`$$…$$`），匯出時產生 MathML 再轉成 PowerPoint 方程式

## OOXML Preset Shape Definitions

- 檔案：`src/vendor/preset-geom.js`（由 `tools/build-preset-geom.py` 從下列來源轉換而成）
- 來源：Apache POI 的 `presetShapeDefinitions.xml`
  （`poi/src/main/resources/org/apache/poi/sl/draw/geom/presetShapeDefinitions.xml`）
- 授權：Apache License, Version 2.0
- 版權：Copyright (c) The Apache Software Foundation
- 專案：https://github.com/apache/poi

  內容為 ECMA-376（Office Open XML）所定義的內建形狀幾何（調整值、公式、控點、輪廓路徑）。
  DeckJSON 只做格式轉換與精簡（去除連接點、壓縮鍵名），幾何資料本身未經修改。

## Apache ECharts

- 授權：Apache License, Version 2.0
- 版權：Copyright (c) Apache Software Foundation
- 專案：https://github.com/apache/echarts

## Apache NOTICE（Apache-2.0 §4(d) 要求隨附的聲明）

Apache ECharts：

```
Apache ECharts
Copyright 2017-2026 The Apache Software Foundation

This product includes software developed at
The Apache Software Foundation (https://www.apache.org/).
```

Apache POI（OOXML 形狀定義的來源，見上）。依 Apache-2.0 §4(d)，只帶與衍生作品相關部分的歸屬聲明：下列取自 POI 的 NOTICE 開頭的 Apache 軟體基金會署名段；該檔後段列的是 POI 其他部分所含的第三方內容（與 `presetShapeDefinitions.xml` 無關），不在此重複。

```
Apache POI
Copyright 2003-2026 The Apache Software Foundation

This product includes software developed at
The Apache Software Foundation (https://www.apache.org/).
```

兩份 NOTICE 也放在 `deckjson.html` 內：ECharts 的在 `src/vendor/echarts.min.js` 檔頭，POI 的在 `src/vendor/preset-geom.js` 檔頭。

---

## MIT License 全文（適用於 PptxGenJS、JSZip、html2canvas、KaTeX）

```
Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.
```

Apache License 2.0 全文請見 https://www.apache.org/licenses/LICENSE-2.0

## 開發工具（不進成品）

以下只供 `tools/` 內的開發檢查使用，不會內嵌進 `deckjson.html`。

### acorn

- 版本：8.18.0
- 授權：MIT License（全文見 `tools/vendor/acorn.LICENSE`）
- 版權：Copyright (C) 2012-2022 by various contributors
- 專案：https://github.com/acornjs/acorn
- 用途：`tools/modcheck.js` 解析主程式，檢查分檔後的載入順序
