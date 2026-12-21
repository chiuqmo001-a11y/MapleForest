《楓葉森林》V55.0 單人外部素材架構版

本版由 V54.2.7 延伸。已將 HTML 內嵌的 data:image base64 圖片抽離為 assets/inline/ 下的外部圖片，並將原引用改為相對路徑。

部署時：index.html 與 assets/inline/ 必須保持相對位置；另需將 V54.2.7 七類服裝素材包解壓成 gear/，與 index.html 同層。

重要：目前此階段只完成 HTML 內嵌圖片外部化及路徑替換，尚未把所有 JavaScript 模組拆檔，也尚未進行瀏覽器/手機實機驗收。

建議先將 index.html + assets/inline/ 放入 GitHub 專案；七類服裝素材約 1.1GB 解壓、超過 20 萬張 PNG，不建議直接全部塞入一般 GitHub Pages repository，後續需規劃素材 CDN / 物件儲存或分批載入方案。
