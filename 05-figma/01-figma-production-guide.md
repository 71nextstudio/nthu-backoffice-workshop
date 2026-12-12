# Figma 教材製作指南
版本 1.0｜依據 course-specification-v1.2.md；不修改課程主規格。

## 交付與製作順序
先由 Branch B 確認案例資料，再建立 Foundations、UI Kit、前台六頁、商品示範、訂單參考答案、學員版，最後進行計時走查。使用 Figma Design 原生 Frame、Auto Layout、Component、Component Set、Variables、Text Styles；不要求外部付費 library。

| Page | 講師版 | 學員版 |
|---|---|---|
| 00 Course Guide | 課程與時間 | 同左 |
| 01 Business Requirements | P01–P08、O01–O09 | 同左 |
| 02 Storefront | 六頁 | 同左 |
| 03 Instructor Demo | 商品列表、表單、SKU、上架 | 同左，供示範參考 |
| 04 Exercise 01 | 空白範本 | 空白範本 |
| 05 Exercise 02 | 部分完成範本 | 同左 |
| 06 Exercise 03 | 空白後台框架 | 同左 |
| 07 Enterprise UX | CR-001 與審核示意 | 僅課末揭露提示，不放 CR 內容 |
| 08 UI Kit & Components | 主元件與使用示例 | 本地可用主元件與示例 |
| 09 Design Validation | 測試與預期結果 | 測試任務，不放答案 |
| 10 Reference Answers | 完整參考答案 | 不建立 |

## 命名與結構
Page 使用上表名稱；Section 使用 `EX01 / Requirements` 等；Frame 使用 `SF-01 / Product List`、`ADM-P01 / Product List`、`EX03-01 / Order List`；Component Set 使用 `Button` 等英文名，Variant 屬性採 `Appearance=Primary, Size=M, State=Default`；子層用 `Label`、`Leading icon`、`Content` 等語意名稱。畫面內文繁體中文，案例商品名保留英文。所有教學 Frame 標示任務 ID，規則註解放畫面外。

## 操作規範
- 桌面 Frame 1440px；內容使用 Auto Layout，文字 Hug，容器依需求 Fill，表格欄位可調寬；不以群組或絕對定位代替一般排版。
- 主元件集中於 08；使用 instances，避免 detach。可變文字使用 Text property，圖示用 Instance swap，選配圖示用 Boolean；互斥狀態用 Variant。
- 學員版須能獨立使用，不依賴講師版私人 library；複製後驗證元件來源、變數與字體，必要時重建本地引用。不能只隱藏答案圖層，必須移除答案及 CR 內容。
- 不要求完整 Prototype；若做示範互動，僅連接主要頁面、Modal 與狀態，並註明是模擬，不是後端驗證。

## 驗收
六個前台畫面與共用資料一致；商品示範涵蓋 P01–P08；學員能修改表格欄位、表單及 Modal；所有必要元件有可複製 instance；無缺字、溢出、斷開引用；學員版無答案；EX03 以 10/12/8/5 分鐘試做。CR-001 由講師課末展示。視覺數值為製作預設，可經試教調整，不改商業規則。
