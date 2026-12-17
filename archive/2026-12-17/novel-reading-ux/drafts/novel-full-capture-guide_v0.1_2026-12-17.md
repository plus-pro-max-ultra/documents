# 小說全欄位抓取指引 v0.1｜提案

2026-12-17。這份指引定義將來的完整採集包，不是現站匯入規格。現站可用檔仍依 [v1.2 抓取規則](https://raw.githubusercontent.com/plus-pro-max-ultra/documents/main/novel-reading-ux/novel-scraping-rules_v1.2_2026-12-17.md) 另做。完整包不直接進正式書庫。

## 1｜來源盤點與採集邊界

1. 輸入作品入口、來源名、語言、目標版本及可取得／可儲存／可展示的範圍。先找作品資訊、完整目錄、作者／系列／標籤頁、版本頁、插圖及相關連結。站方正式 API 或匯出檔優先，網頁用來補缺；API 有作品資料不代表有全文。只使用有權存取、保存及展示的資料；不繞過登入、付費、DRM 或站方限制，不取私訊、私人資料或非必要個資。對付費／試讀內容分別記錄狀態與合法原址，不把試讀寫成全本。公開可看不等於可以轉載。
2. 先枚舉目錄頁／分卷頁，再逐章核對。以來源明示的閱讀順序為準；只在能確認倒序時反轉。頁碼、URL 片段、標題、來源 ID 都分開。只有已確認指向同一正文、同一版本的重複入口才去重；正文分頁照原順序合併，只清掉分頁造成的重疊。同一網址的不同錨點可能是不同節，不能一律刪錨點。不要把異版、譯版或來源不同的正文直接混接。
3. 根據來源類型選欄位。每個欄位寫明源自哪頁、屬於哪個實體、抓取時間、原始值、清理後值、是否可展示；不同來源有衝突時留兩個觀測值，標記待校對。採集結果狀態：`present` 已取得、`not_listed` 來源未列、`not_applicable` 不適用、`inaccessible` 未授權或無法取用、`failed` 讀取／解析失敗、`conflict` 待核對。空值不當作零、沒有或完結。日期同時留原樣及可證實的精度／時區；數字附單位與來源算法。另列實際章數、預期章數及可歸因缺口。

## 2｜逐欄位清單（有來源才收，不補猜）

| 範圍 | 要抓的值、關係與內容 |
| --- | --- |
| 作品 `work` | 原書名、別名／副題、語言、短介／完整簡介、原站類別、原標籤、內容警示、連載／完結等原狀態、首次發表／最近更新、原站章數／字數與計算口徑、作品首頁／來源作品 ID、授權或適用範圍；摘要與簡介正文分欄。 |
| 版次 `edition` | 所屬作品、網路連載／出版／修訂／譯版、語言、出版社／品牌、刊行日、ISBN、eISBN、版本或來源 ID、版本狀態、封面、目錄、試讀／取得連結。價格、販售狀態如有用途只作有時間與幣別的來源快照，不偽裝成現價。 |
| 人物／署名 `person`、`credit` | 首位與共同作者、編者、譯者、繪師等完整原署名、角色、順序、筆名與來源識別或作者頁；有明示才優先保存公開作者簡介及官方外鏈。同名不合併，只有證據連得起才把別名指向同一人物。 |
| 系列與分類 `series`、`tag` | 系列原名、來源識別、主系列／外傳／前後傳、成員次序及指定閱讀序；標籤保留原字形、來源與類型（題材／分類／警示），另留站內對照。來源標籤不能無聲換成站內分類；含警示不等於類型判定。 |
| 冊／卷／部 `volume` | 版次與父層、原標、冊號／卷號、顯示順序、來源入口、封面、卷簡介、範圍、卷層警示及日期；無分冊時留空，不製造假冊。 |
| 章與篇 `section` | 原章名／章號、全書序、冊內序、類型（楔子、序章、正文、幕間、番外、附錄、後記、作者附言或未知）、父層、來源章 ID／網址／錨點與分頁、首次／更新時間、章級原字數與警示。正文使用有順序的段落／小標／圖片／註腳等區塊；塗改、缺頁與省略要標明。章末作者附言可附回原章；獨立後記按目錄原位保存。 |
| 媒體 `asset` | 封面、插圖、原圖／來源頁、格式、尺寸、替代文字、圖說、署名、可展示權限、在正文的區塊位置；有合法副本才存雜湊。保留有意義的直排、ruby、分節和圖註資訊，不執行來源腳本、不搬廣告或追蹤內容。 |
| 延伸資訊 `external` | 原站標示的評論數、收藏數、評分及尺度、排名與榜單日期，各自附來源與採集時刻；不併成本站評分。試讀、購書、原站評論、其它合法版本可連原址。第三方評論、讀者個資及帳號活動預設不複製；原站連結已足夠時不另抓正文。 |

## 3｜識別、更新與交付

- 作品與版次分開；來源 ID 以來源及實體類型限定命名空間。能確認同一版本才合併不同 URL；找不到穩定 ID 時以來源和確認過的連結作候選，重排或改名不應生成新身分，碰到歧義先保留並列。章號是標籤不是主鍵：全書連續以作品／版次＋原章號找候選，冊內重起加入冊 ID，再用實際來源 ID／章連結／錨點確認。番外無章號也要保存。
- 檔案包 v0.1（草案）：`manifest.json` 記 schemaVersion、source、抓取時間、範圍、完整度、欄位狀態及其證據；`catalog.json` 記上述實體、各自穩定 ID 及指向的 ID；`sections/<ID>.json` 留每個節段的有序文字與圖註；`assets/` 只放獲准副本；`qa.json` 列預期／實際、缺頁、重複、衝突、各欄位未入站原因。只把獲准且按規則清理的版本放進包；原始觀測與公開顯示值分開。來源新增、刪除或重排以版本差異呈現；不因單次抓取缺頁而判定刪章。
- 最小例：`work=w1` → `edition=e1` → `volume=v1,v2`。`c1` 是 v1 的「第一章」，`c3` 是 v2 的「第一章」，各自有來源章識別與位置；`c0` 為楔子、`c5` 為後記。作者兩筆署名指向各自人物 ID，兩個同名人物不要共用 ID。若原站標籤甲已抓但目前無法入站，標記「已取得，現版略過」，不要標成「來源沒列」。
- 交付前核對：所有關聯能找到目標，沒有無來源的假欄位；比較原目錄與產檔的節數、順序、跨卷同號、楔子／後記及章末作者附言；列出缺頁、無權、圖檔限制、原名、欄位截短及搜尋落差。檢查更新時同一節 ID 的前後位置；未知不可靜默合併。現站另產 EPUB 或 TXT：要第一作者／簡介用 EPUB；標籤、多作者、原生分卷等完整欄位只在採集包。接受採集包不等於上線或已匯入。

## 4｜合成範例：資料不靠標題串接

以下是 `catalog.json` 的縮略樣本，不是完整 schema。`globalOrder` 是閱讀位置，不是原章號。`volumeId: null` 表示篇章直接屬於版本。每個真正的章節另有來源證據與內容檔，這裡只示意關聯。

```json
{
  "work": {"id":"w1", "title":"雪與潮", "seriesIds":["s1"], "tagIds":["t1"]},
  "series": [{"id":"s1", "name":"雪城紀事", "members":[{"workId":"w1", "order":1, "relation":"main"}]}],
  "tags": [{"id":"t1", "sourceLabel":"雪國冒險", "normalizedId":null}],
  "people": [{"id":"p1", "name":"青川"}, {"id":"p2", "name":"青川"}],
  "credits": [{"workId":"w1", "personId":"p1", "role":"author", "order":1}, {"workId":"w1", "personId":"p2", "role":"illustrator", "order":2}],
  "editions": [{"id":"e1", "workId":"w1"}, {"id":"e2", "workId":"w1"}],
  "volumes": [{"id":"v1", "editionId":"e2", "order":1}, {"id":"v2", "editionId":"e2", "order":2}],
  "sections": [
    {"id":"g1", "editionId":"e1", "volumeId":null, "rawNumber":"12", "globalOrder":1, "kind":"chapter"},
    {"id":"g2", "editionId":"e1", "volumeId":null, "rawNumber":"13", "globalOrder":2, "kind":"chapter"},
    {"id":"g3", "editionId":"e1", "volumeId":null, "rawNumber":"14", "globalOrder":3, "kind":"chapter"},
    {"id":"c0", "editionId":"e2", "volumeId":null, "rawNumber":null, "globalOrder":1, "kind":"prologue"},
    {"id":"c1", "editionId":"e2", "volumeId":"v1", "rawNumber":"1", "globalOrder":2, "kind":"chapter"},
    {"id":"c2", "editionId":"e2", "volumeId":"v1", "rawNumber":"2", "globalOrder":3, "kind":"chapter"},
    {"id":"c3", "editionId":"e2", "volumeId":"v2", "rawNumber":"1", "globalOrder":4, "kind":"chapter"},
    {"id":"c4", "editionId":"e2", "volumeId":"v2", "rawNumber":"2", "globalOrder":5, "kind":"chapter"},
    {"id":"c5", "editionId":"e2", "volumeId":null, "rawNumber":null, "globalOrder":6, "kind":"afterword"}
  ]
}
```

## 依據與現況

- [小説家になろう作品頁說明](https://syosetu.com/helpcenter/helppage/helppageid/97) · [官方作品資料 API](https://dev.syosetu.com/man/api)
- [カクヨム連載作品範例](https://kakuyomu.jp/works/1177354054880977701) · [讀墨書目範例](https://readmoo.com/book/210128593000101)
- [W3C EPUB 3.3](https://www.w3.org/TR/epub-33/) · [現站書目與分卷查核](https://plus-pro-max-ultra.github.io/documents/novel-reading-ux/novel-metadata-audit_v1.0_2026-12-17.pdf)
