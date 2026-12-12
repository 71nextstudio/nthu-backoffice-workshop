# UI Kit 元件製作規格
版本 1.0｜依 Foundations；所有尺寸 px。M 為預設。AL = Auto Layout；H/V = 水平/垂直；Hug/Fill/Fixed 為 Figma sizing。以下是製作規格，不是已建置元件。

## 共通製作範本
每個元件建立 Anatomy、Variants、Properties、Usage、Do/Don't 五區；展示預設、長文字、限制狀態。文字用 Text property，選配圖示 Boolean，圖示 Instance swap；避免為文字或圖示排列建立大量 variants。只建立實際使用的狀態組合。控制項共用焦點框、停用色及錯誤訊息；元件內的狀態只是視覺表達，業務規則由系統驗證。

## Button（必要，完整製作示例）
- Root：H AL、中心對齊、gap 8、寬 Hug（可設 Fill）、高 S32/M40/L48、左右 padding 12/16/20、radius 6。
- 子層：Leading icon 16（L20）、Label Body/Medium、Trailing icon 16。Loading 用 spinner 替代 leading icon，保留標籤及寬度。
- Variant：Appearance Primary/Secondary/Danger；Size S/M/L；State Default/Hover/Pressed/Focus/Disabled/Loading。Primary 使用 action tokens；Secondary 白底、border/control、深色字，hover 淺灰；Danger 使用 action/danger tokens；Disabled 使用 action/disabled、text/disabled；Focus 加 2px ring，不能只靠色變。
- Properties：Label (Text)、Show leading icon / Show trailing icon (Boolean)、Leading icon / Trailing icon (Instance swap)。Loading variant 固定 spinner，避免重複圖示。
- 示例：確認出貨 Primary；取消 Secondary；取消訂單 Danger。未付款出貨可停用並在旁顯示原因，不把停用當成後端驗證。

## Navigation
| 元件／優先 | Anatomy 與 AL | Variants / Properties | 使用及驗收 |
|---|---|---|---|
| Sidebar / 必要 | V Fixed 240、padding 16、gap 8；品牌、Nav Item、底部區 | Nav Item State Default/Hover/Active/Focus；Label Text、Icon Swap、Show icon Boolean | active 有文字及背景提示；學員可改項目與順序 |
| Header / 必要 | H Fill×64、padding 24、左右區 space-between；品牌/頁面區、帳號區 | Account name Text、Avatar Swap、Show avatar Boolean | 長名稱不擠壓主內容 |
| Breadcrumb / 必要 | H Hug、gap 8；Crumb、separator、current | Crumb Type Link/Current；Label Text | 當前頁不當連結；可增減層級 |
| Pagination / 必要 | H Hug、gap 4；prev、page、next、summary；按鈕32 | Page State Default/Current/Disabled/Focus；Label、Summary Text | 首尾停用對應按鈕；當前頁清楚 |
| Tabs / 延伸 | H Fill、gap 16；Tab min-height40、底線 | State Default/Active/Hover/Focus/Disabled；Label Text | 選取不只靠色彩 |

## Data Display
| 元件／優先 | Anatomy 與 AL | Variants / Properties | 使用及驗收 |
|---|---|---|---|
| Data Table / 必要 | V Fill；Header Row、Body Rows；每列 H、min-height48；Cell padding 12、gap 8；欄寬各列一致 | Cell Type Text/Number/Status/Action/Selection；Row State Default/Hover/Selected；Cell content Text 或 nested instance | 以 Row/Cell 主元件組合；外層表格用可編輯 Frame，允許增刪欄列，不要求 detach；金額靠右，長文可換行 |
| Status Badge / 必要 | H Hug、min-height24、padding 4/8、gap4、radius999 | Tone Neutral/Success/Warning/Danger/Info；Label Text、Show icon Boolean、Icon Swap | 三種狀態分欄，文字明示；已付款 Success、未付款 Warning、已出貨 Info，其他依語意 |
| Description List / 必要 | V Fill、gap12；Item H、label 120、value Fill | Item Layout Horizontal/Vertical；Label/Value Text | 訂單、付款、配送分組；長值可換行 |
| Statistic Card / 延伸 | V Fill、padding16、gap8、radius8；label/value/helper | Label/Value/Helper Text、Show helper Boolean | 僅展示通用統計，不新增營運指標需求 |

## Data Entry
| 元件／優先 | Anatomy 與 AL | Variants / Properties | 使用及驗收 |
|---|---|---|---|
| Input / 必要 | V Fill gap6；Label、H Control 高40 padding12、Helper；radius6 | State Default/Focus/Filled/Error/Disabled/ReadOnly；Label/Value/Helper Text、Required/Show helper Boolean | 必填與錯誤文字；ReadOnly 與 Disabled 區別 |
| Select / 必要 | 同 Input，右側 chevron16；Menu V、item40 | State Default/Focus/Filled/Error/Disabled；Open menu 獨立示例；Label/Value/Helper Text、Required Boolean | 物流公司選擇；顯示 placeholder 與選取值 |
| Checkbox / 必要 | H Hug gap8；box16、label | Checked False/True/Mixed；State Default/Focus/Disabled；Label Text | Mixed 用於全選部分項目；圖形與文字可辨識 |
| Textarea / 必要 | V Fill gap6；control min-height96、padding12；Label/Helper | State Default/Focus/Filled/Error/Disabled/ReadOnly；Label/Value/Helper Text | 原因輸入示例，文字換行 |
| Radio / 延伸 | H Hug gap8；circle16、label | Checked False/True；State Default/Focus/Disabled；Label Text | 同組互斥，展示兩個選項 |
| Date Picker / 延伸 | Input 高40＋calendar icon；Calendar V，7欄日格32 | State Default/Focus/Filled/Error/Disabled；Value Text；Calendar 獨立 Frame | 日期格式 YYYY-MM-DD；不需可運算日曆 |
| Upload / 延伸 | V Fill、padding16、gap8、虛線框；檔案列 H | State Empty/Uploading/Uploaded/Error/Disabled；File name/Helper Text | 商品圖片；不虛構上傳限制，依案例另定 |

## Action
| 元件／優先 | Anatomy 與 AL | Variants / Properties | 使用及驗收 |
|---|---|---|---|
| Icon Button / 必要 | H Fixed 40×40、icon20、radius6 | State Default/Hover/Pressed/Focus/Disabled；Icon Swap；Tooltip Text 作示例註解 | 圖示操作有可辨識名稱；重要操作優先文字按鈕 |
| Dropdown Menu / 必要 | V Hug min-width160、padding4；Menu Item H min-height36 | Item State Default/Hover/Focus/Disabled；Label Text、Icon Swap、Show icon Boolean | 危險操作明示文字；可增減項目 |
| Batch Action / 延伸 | H Fill、padding12、gap8；選取數、按鈕 | Selection count Text、Show actions Boolean | 僅通用元件，不加入批次出貨需求 |

## Feedback
| 元件／優先 | Anatomy 與 AL | Variants / Properties | 使用及驗收 |
|---|---|---|---|
| Modal / 必要 | V Fixed 480（可調）、padding24、gap16；Header、Body、Footer H；radius12 | Title Text、Show close Boolean；Body 用可編輯 Frame；Footer 用 Button instances | 內容可放兩個物流欄位；取消/確認清楚；提供 overlay 示例；不鎖死內容 |
| Toast / 必要 | H Hug max-width360、padding12、gap8；icon、text、close | Tone Success/Danger/Info/Warning；Message Text、Show close Boolean | 成功或失敗文字清楚，不只顏色 |
| Alert / 必要 | H Fill、padding12、gap8；icon、V title/message | Tone Info/Warning/Danger/Success；Title/Message Text、Show title Boolean | 未付款限制原因可持續顯示 |
| Validation / 必要 | H Fill、gap4；icon16、message Caption | Tone Error/Success/Info；Message Text、Show icon Boolean | 必填物流單號錯誤與欄位關聯 |
| Empty State / 延伸 | V Fill、center、padding32、gap12；icon/title/body/action | Title/Description Text、Show action Boolean | 查無訂單，提供清除篩選方向 |
| Loading State / 延伸 | V Fill gap12；Skeleton row 或 spinner | Type Skeleton/Spinner；Label Text | 模擬讀取，不承諾真實資料狀態 |

## Layout（輔助 Frame，不擴張課程範圍）
Page Header：H Fill，title/description V 與 action H；Card：V Fill padding16 gap16 radius8 border/subtle；Form Section：V Fill gap16，標題與欄位。使用可編輯 Frame 或可複製範本，避免把可變內容鎖在 instance 中。

## 驗收範例
用 Button、Input、Select、Modal、Alert 組成通用表單示例（非完整訂單答案）；Data Table 示範三欄通用資料，驗證新增欄位、長文字、狀態標籤、刪除列；學員版不得以完整訂單管理示例取代空白練習。所有必要元件先完成，延伸元件後做；如時間不足，記錄未完成項目。
