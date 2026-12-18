# 灰橋戰役｜決策分叉圖 v1.3
2026-12-18；遊戲內截至第18日13:14。Mermaid 可直接在 GitHub 渲染，也可將節點與邊轉成樹狀圖。**這是決策圖，不是所有分支都發生的平行故事。** 綠色採用、黃色部分成功或未完全達目的、灰色未採用／備案、紅色被否決／失敗、藍色尚待決定。無色為實際情境或結果節點。S-編號對應 [詳細策略日誌](STRATEGY_JOURNAL.md)，包括共同思考、原話、取捨、限制及來源；節點標簽保留核心說詞和理由，非僅是走／不走。

## 1. 全局主線（已發生與目前停點）
```mermaid
flowchart TD
  A["S-001 馬車遇襲<br/>救人、接委託或改變三方利益"] --> B["S-002 假死交差<br/>以物證與利益促成合作"]
  B --> C["S-003 進灰橋<br/>化名、確認Marek、雇Lysa"]
  C --> D["S-004 夜遇搜索隊<br/>偵查受挫，轉換身份"]
  D --> E["S-005–006 營火交際<br/>可核對的部分見聞建立信用"]
  E --> F["S-007–009 轉移商人<br/>分組、部署、休息與選法術"]
  F --> G["S-010–011 舊磨坊<br/>哥布林交差未獲付款，Lysa條件分工"]
  G --> H["S-012–013 路途巧遇<br/>自然同行並觀察三人"]
  H --> I["S-014–015 馬車現場<br/>證詞受質疑，限定搜索後無確證"]
  I --> J["S-016 邀請交差<br/>D20=12，認同價值但暫不帶去"]
  J --> K["S-017–018 接受婉拒<br/>探詢工作需求、有限展示能力"]
  K --> L["S-019 聯絡選擇<br/>金匠留話、隱瞞Edric和送禮心意"]
  L --> M["11:36 金匠尚未答應<br/>11:37道別，沿原路返回磨坊"]
  M --> N["S-020 路線D20=2<br/>12:14提前23分鐘，聯絡Lysa"]
  N --> O["S-021 外圍續查、主角與Marek待命<br/>紅手18拒付；Lysa觀察16"]
  O --> P["S-022 安慰哥布林並追問帳冊<br/>13:14回訪Edric，分組待定"]
  classDef chosen fill:#def5e5,stroke:#31824b,color:#17351f
  classDef partial fill:#fff1cf,stroke:#be8a24,color:#422f08
  classDef pending fill:#e2eeff,stroke:#557bbb,color:#163867
  class A,B,C,D,E,F,G,H chosen
  class I,J partial
  class K,L chosen
  class M chosen
  class N,O chosen
  class P pending
```

## 2. 第一幕：讓各方利益重新排列（S-001–003）
```mermaid
flowchart TD
  A["受傷商人、哥布林、未知委託<br/>主角資源有限"] --> B["無條件救人<br/>自己承受費用與未知風險"]
  A --> C["原訂刺殺或擊敗哥布林<br/>可能有短期收益，失去追問幕後機會"]
  A --> D["先穩住哥布林再查傷者<br/>以實際價值與風險重談利益"]
  D --> E["Edric 自行提出具體報酬<br/>不先替任務設定低價格；核對履行能力"]
  E --> F["哥布林：保留原尾款30gp<br/>另有條件合作費，保留撤離空間"]
  F --> G["備選假屍體／人頭<br/>曾提議，未製作"]
  F --> H["採用受損書、真實名牌與假死說詞<br/>真實帳冊另存，尚不能證明死亡"]
  H --> I["專業能力不足，自行行動或雇人？"]
  I --> J["單獨行動<br/>節省金錢，但HP2與能力有限"]
  I --> K["採用Marek＋Lysa<br/>確認技能；基本日薪提高25%<br/>特殊加給與可歸因績效分成"]
  K --> L["化名Elias Halven、旅店觀察、暗號和介紹函<br/>避免僅憑名字認識友軍"]
  classDef chosen fill:#def5e5,stroke:#31824b,color:#17351f
  classDef other fill:#eff1f3,stroke:#9ca3af,color:#333
  class B,C,G,J other
  class D,E,F,H,K,L chosen
```

## 3. 第二幕：敵人變成交際對象、夥伴獨立行動（S-004–009）
```mermaid
flowchart TD
  A["夜間搜索隊出現 D20=19<br/>Lysa近偵察被發覺異常"] --> B["所有人靠太近<br/>Marek鎖子甲不能同時隱匿，反對"]
  A --> C["分離前後支援"]
  C --> D["Lysa模仿動物聲 D20=15<br/>未解除警戒"]
  D --> E["用幻象創造動物<br/>未學法術且法術位耗盡"]
  D --> F["主角扮旅人自然休息<br/>讓搜索者主動接觸<br/>Lysa與Marek取得行動空間"]
  F --> G["旅人偽裝10 → 營火交際2<br/>借火熱湯、說見過哥布林"]
  G --> H["直接套問雇主或透露住處<br/>暴露動機與化名串聯風險"]
  G --> I["分段透露：一隻懂Common、找水果、傷勢、燒焦書<br/>報真名，不透露住房；讓對方提問"]
  I --> J["旁敲側擊11有限資訊<br/>3gp協助提議，未收款"]
  J --> K["地理誤導2<br/>指可查證但遠離藏身處的林路<br/>不必所有情報都是真的"]
  K --> L["等搜索隊離開、查跡9<br/>採石坑會合"]
  L --> M["Marek單獨轉移Edric<br/>Lysa與主角先到部落外圍<br/>以資訊隔離保護商人"]
  M --> N["Mok同意外圍5，夜行13延誤<br/>不准入部落；Marek安置後會合"]
  N --> O["翌日部署：哥布林交差、Lysa偵察、Marek外圍接應"]
  O --> P["若能和平溝通：陌生旅人介入"]
  O --> Q["若致命危險：不令Marek暴露大局<br/>保留撤離；倫理衝突未實行"]
  O --> R["五小時睡眠＋30分鐘記憶<br/>保護法術 vs 情報價值"]
  R --> S["採用Detect Magic而非再疊防護<br/>驗受損書及名牌；尚未施法"]
  classDef chosen fill:#def5e5,stroke:#31824b,color:#17351f
  classDef partial fill:#fff1cf,stroke:#be8a24,color:#422f08
  classDef other fill:#eff1f3,stroke:#9ca3af,color:#333
  classDef failed fill:#ffe1df,stroke:#c14a43,color:#5a1e1a
  class B,E,H failed
  class D failed
  class C,F,G,I,K,L,M,O,R,S chosen
  class J,N partial
  class P,Q other
```

## 4. 第三幕：磨坊到事故現場（S-010–015）
```mermaid
flowchart TD
  A["Lysa自主偵查<br/>書損毀相容，對方質疑死亡"] --> B{"疑似領頭者是否離開？"}
  B -->|"若離開（未發生）"| C["Lysa可嘗試進磨坊調查<br/>不保證成功"]
  B -->|"留下（原存檔分支，已勘誤）"| D["原記跟蹤外出五人<br/>v2.12b：Lysa實際留守磨坊附近尋找潛入機會<br/>Marek保持遠處接應"]
  D --> E{"主角如何巧遇？"}
  E --> F["直接在現場見面<br/>玩家否決：過度巧合"]
  E --> G["利用另一小徑，預先到路途<br/>D20=11，尚有40分鐘路程"]
  G --> H["說會在灰橋待一段時間、想幫昨晚的忙<br/>不在哥布林面前說正在找他們"]
  H --> I["Silas自行邀請同行<br/>既有委託與好感，無需另骰"]
  I --> J["保持沉默，觀察三人 D20=5<br/>Silas指揮、Brann重成本、Dain易親近"]
  J --> K["事故地：Grik聲稱車落河、未見爬出<br/>Silas追問是否親見死亡"]
  K --> L["全程不介入<br/>可能讓證詞自行走向不利"]
  K --> M["先默聽，再自然提問傷處及先取書的原因<br/>讓Grik自行理解暗示"]
  M --> N["Grik獨立D20=15<br/>未領會須強調致命傷，只答腿傷<br/>仍提出火災與救書理由"]
  N --> O["主角以搜索成本提出替代查證<br/>Silas指出傷者也可能躲藏"]
  O --> P["說服15：只查30分鐘<br/>未放棄查證"]
  P --> Q["自然協助搜索並問：原來不是找水果？<br/>塑造被蒙在鼓裡的旅者"]
  Q --> R["搜索判定目的修正：身分與情報優先<br/>D20=1，率先注意模糊足跡"]
  R --> S["處理痕跡風險；Silas獨立6只見混雜痕跡<br/>11:30沒有確證，隊伍打算回報"]
  classDef chosen fill:#def5e5,stroke:#31824b,color:#17351f
  classDef partial fill:#fff1cf,stroke:#be8a24,color:#422f08
  classDef other fill:#eff1f3,stroke:#9ca3af,color:#333
  classDef failed fill:#ffe1df,stroke:#c14a43,color:#5a1e1a
  class C,L other
  class F,N failed
  class D,G,H,I,J,M,O,Q,R,S chosen
  class P partial
```

## 5. 第四幕：邀請被拒，當時的決策點（S-016–017）
這段保留具體策略話術，方便事後變成角色的內心分岔。此圖保留11:31當時考量，後續實際採用見第6節。

```mermaid
flowchart TD
  A["Silas：今天多謝你幫忙，接下來有什麼打算？<br/>目標：爭取引薦，但不能暴露已知磨坊"] --> B["直接要求見雇主／提磨坊<br/>未採用：超越角色對外應知的資訊"]
  A --> C["以3gp報酬或普通找工作為由<br/>備選：合理但未提供充分新價值"]
  A --> D["「如果不方便，晚點在鐵蹄旅店碰面」<br/>玩家否決：化名Elias與真名Aeryn可能串聯"]
  A --> E["公開共同採用：讓Silas自己想到邀請<br/>「我今天沒其他安排，你們要回去交差吧？」"]
  E --> F["「昨晚今天跑了很久，若又被叫回來查，太麻煩」<br/>理由：Brann重時間成本，Silas負責交差"]
  F --> G["「若雇主有疑問，我可說明昨日遇哥布林與今日搜索」<br/>第三方見聞有限，並非死亡證明"]
  G --> H["停下等待，避免立即要求同行"]
  H --> I["1–5 主動邀請及引薦<br/>6–10 邀請但待雇主同意（未擲到）"]
  H --> J["11–15 認同價值，但不安排同行<br/>實際D20=12：那邊不是我說了算"]
  H --> K["16–19 婉拒、20 產生疑慮（未擲到）"]
  J --> L["重述相同證詞<br/>無新需求／不直接重骰"]
  J --> M["直接展示讀寫、辨向或魔法<br/>玩家質疑目前無用途，魔法可能引起戒心"]
  J --> N["先接受拒絕（公開共創，後採用）<br/>「沒問題，我也不想讓你為難。」"]
  J --> O["停止追求今天進磨坊<br/>維持關係並靠Lysa續查（備案）"]
  N --> P["「說起來，你們平常也都是接這類委託嗎？」<br/>自然轉到工作狀況，不假定他缺錢缺人"]
  P --> Q["「我最近會在灰橋待一段時間，想找些事做。<br/>以後有缺人手的地方，倒是可以找我。」"]
  Q --> R{"11:31當時尚未開口，後續見第6節"}
  R --> S["若缺人：探討合作與引薦價值"]
  R --> T["若缺特殊能力：再考慮展示適切技能"]
  R --> U["若無需求／不便：不強求，保存信用"]
  classDef chosen fill:#def5e5,stroke:#31824b,color:#17351f
  classDef partial fill:#fff1cf,stroke:#be8a24,color:#422f08
  classDef other fill:#eff1f3,stroke:#9ca3af,color:#333
  classDef failed fill:#ffe1df,stroke:#c14a43,color:#5a1e1a
  classDef pending fill:#e2eeff,stroke:#557bbb,color:#163867
  class E,F,G,H chosen
  class J partial
  class B,C,I,K,L,O other
  class D,M failed
  class N,P,Q chosen
  class R,S,T,U other
```

## 6. 第五幕：建立後續接觸機會（S-018–019）
```mermaid
flowchart TD
  A["Silas婉拒同行，D20=12<br/>權限不在他手上"] --> B["重述證詞或要求立即引薦<br/>未採用：沒有新價值"]
  A --> C["『沒問題』，轉談平常委託<br/>『以後有缺人手，倒是可以找我』"]
  C --> D["Silas詢問能力"]
  D --> E["公開所有魔法<br/>未採用：不必要地揭露探查能力"]
  D --> F["披露辨向、繩索、紅外視覺、求生、攻擊法術<br/>保留偵測與閱讀魔法"]
  F --> G["遊歷找女性精靈朋友／導師<br/>不說Theren名字與真正追查目的"]
  G --> H["Silas未辨認導師、願留意<br/>問如何聯絡，未給具體工作"]
  H --> I["鐵蹄旅店<br/>拒絕：化名登記可能串聯身分"]
  H --> J["透露Edric授權作聯絡理由<br/>未採用：暴露額外關係"]
  H --> K["『到鎮上金匠那邊留話』<br/>『最近想請他做些飾品』"]
  K --> L["內心：禮物想送導師<br/>不說出；希望增加資訊來源"]
  K --> M["Silas：可留話，先知會金匠<br/>Dain調侃對珠寶有興趣"]
  M --> N["11:36｜金匠未答應，尚未落實<br/>隊伍尚未出發，等待玩家下一步"]
  classDef chosen fill:#def5e5,stroke:#31824b,color:#17351f
  classDef other fill:#eff1f3,stroke:#9ca3af,color:#333
  classDef pending fill:#e2eeff,stroke:#557bbb,color:#163867
  class C,D,F,G,H,K,L,M chosen
  class B,E,I,J other
  class N pending
```

## S-020–022 返磨坊、交差後偵查與安慰協作者
```mermaid
flowchart TD
  A["11:37沿熟悉小徑返回，D20=2"] --> B["12:14提前23分鐘聯絡Lysa<br/>移動61失敗、藏匿27成功，未潛入"]
  B --> C["直接撤退<br/>初步安排，後調整"]
  B --> D["繼續冒險潛入<br/>未採用：既有警衛風險"]
  B --> E["Lysa續查，視安全跟哥布林<br/>主角與Marek遠處待命"]
  E --> F["12:37紅手D20=18拒付尾款<br/>Lysa觀察16，未聽清交談"]
  F --> G["13:10五人安全會合"]
  G --> H["忽略哥布林失落，直接問情報<br/>未採用"]
  G --> I["先安慰合作報酬，再詢問帳冊與其他消息"]
  I --> J["Grik：反覆查厚帳冊、詢問遺漏文件<br/>書與名牌留置，30gp未付"]
  J --> K["直接帶兩隻哥布林見Edric<br/>待選：藏身處知情人增加"]
  J --> L["Lysa建議分組，Marek陪同外圍<br/>艾瑞恩先確認傷勢與報酬，後赴金匠"]
  L --> M["13:14等待玩家決定<br/>未出發、未付款"]
  classDef chosen fill:#def5e5,stroke:#31824b,color:#17351f
  classDef other fill:#eff1f3,stroke:#9ca3af,color:#333
  classDef pending fill:#e2eeff,stroke:#557bbb,color:#163867
  class A,B,E,F,G,I,J chosen
  class C,D,H other
  class K,L,M pending
```
角色反差（Theren外觀約20歲卻是資深導師）為正式創作設定，不是已發生的NPC對話。

## 維護方式
新局面接上上一個實際結果節點；若同一情境新增其他公開策略，從同一決策點新增分支，記具體說詞與理由，不必每個聊天回覆都建立節點。改變想法時保留舊節點、標記拒絕原因；新骰結果接在其對應的新策略下。小說編輯可選取先前未執行的推論作內心戲，但不可直接寫成實際行動；事後才想到的方案標記為復盤。
