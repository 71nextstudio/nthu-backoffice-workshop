# Design Foundations 基礎設計規範
版本 1.0｜教學用輕量 UI Kit，非完整企業 Design System。以下數值為建議製作預設。

## Variables
建立 `Primitives` 與 `Semantic` collection，單一 Light mode；Semantic 色彩 alias 至 Primitives。前台與後台共用基礎文字與中性色，前台品牌主色可獨立 alias。

| Semantic token | HEX | 用途 |
|---|---|---|
| bg/canvas | #F8FAFC | 後台背景 |
| bg/surface | #FFFFFF | 卡片、表單 |
| text/primary | #0F172A | 主文字 |
| text/secondary | #475569 | 次文字 |
| text/disabled | #64748B | 停用文字 |
| border/subtle | #E2E8F0 | 分隔 |
| border/control | #64748B | 輸入框必要邊界 |
| action/primary | #2563EB | 主操作 |
| action/hover | #1D4ED8 | Hover |
| action/pressed | #1E40AF | Pressed |
| action/on-primary | #FFFFFF | 主操作文字 |
| action/disabled | #E2E8F0 | 停用背景 |
| focus/ring | #2563EB | 2px 焦點框 |
| status/success-bg | #DCFCE7 | 成功背景 |
| status/success-text | #166534 | 成功文字 |
| status/warning-bg | #FEF3C7 | 警示背景 |
| status/warning-text | #92400E | 警示文字 |
| status/danger-bg | #FEE2E2 | 錯誤背景 |
| status/danger-text | #991B1B | 錯誤文字 |
| status/info-bg | #DBEAFE | 資訊背景 |
| status/info-text | #1E40AF | 資訊文字 |
| status/neutral-bg | #F1F5F9 | 中性背景 |
| status/neutral-text | #334155 | 中性文字 |
| action/danger | #B91C1C | 危險操作 |
| action/danger-hover | #991B1B | 危險 Hover |
| action/danger-pressed | #7F1D1D | 危險 Pressed |

## Typography Styles
使用 Noto Sans TC（確認環境可用），數字與英文同字體；字重 Regular 400、Medium 500、Bold 700。

| Style | Size / Line height | Weight |
|---|---|---|
| Heading/Page | 28/40 | 700 |
| Heading/Section | 20/28 | 700 |
| Heading/Card | 16/24 | 700 |
| Body/Default | 14/22 | 400 |
| Body/Medium | 14/22 | 500 |
| Label/Small | 12/18 | 500 |
| Caption | 12/18 | 400 |
| Storefront/Title | 36/48 | 700 |

## 尺寸與版型
Number variables：spacing/4、8、12、16、20、24、32、40、48、64；radius/4、6、8、12、999；border/1、2。控制項高度 S32、M40、L48；桌面 Sidebar 240、Header 64、內容 padding 24，內容可用寬 1152px。表格列最小 48px，允許文字換行增高。圖示 16/20/24px，統一線性圖示；使用授權允許的圖示並記錄來源。Modal 陰影 0/8/24 rgba(15,23,42,.16)，一般卡片使用邊框即可。

## 可讀性
正常文字目標 WCAG 2.2 AA 4.5:1，大文字 3:1；必要控制項邊界及焦點指示與相鄰色目標 3:1。製作後實測配色，不以顏色單獨表示狀態；保留文字、焦點、錯誤原因。停用狀態仍應可辨識，錯誤訊息不只紅框。Figma 靜態設計不等於無障礙合規。
