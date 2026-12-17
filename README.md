# AD&D_yoyo | Greybridge campaign

本 Repo 是 AD&D 2e 長期單人戰役記憶庫，不是固定故事、遊戲程式或官方模組。

**開始新對話：**請讀 README、CURRENT_STATE.md、campaign/ADnD2e_Greybridge_Campaign_Save.md，以及由 DM 私下讀取 dm-only/ADnD2e_Greybridge_DM_Only.md，及 dm-only/world_updates.md、dm-only/world_atlas_baseline.md；自由旅行與區域地圖查 world/ATLAS.md、world/geography.json，再從待執行行動接續。歷史只按需搜尋，不一次載入所有檔案。

## 檔案
- CURRENT_STATE.md：精簡即時狀態，優先讀。
- campaign/：完整玩家已知存檔（含世界、角色、金流、契約、主持規約）。
- world/：玩家版世界圖誌、國家及地區、可供計算的道路與局部地點資料。含角色已知但 NPC 未必知道的地點；不含核心劇透。
- dm-only/：重大劇透；鎖定世界基準，玩家不要閱讀。原始 v1.0 不覆寫，新增變動另記於 world_updates.md。
- transcripts/：可取得的對話摘錄與歷史；原始逐字稿與摘要不可混稱。
- references/：玩家提供的參考資料，區分計畫與已發生事實。

## 更新工作流
每完成重要遭遇、談判、轉移、關鍵情報、重大世界事件或遊戲日，累積約10–15輪，或玩家主動要求時（階段性同步，不每輪更新）：
1. 更新 CURRENT_STATE 與玩家存檔：時間、角色狀態、資源、骰點、契約、NPC 行動、情報分級、下一個待判定。
2. 保存新對話原文（可取得的範圍）；用連續 session 編號或日期分段，清楚標註缺漏、摘錄、原文格式轉換。已存原文不改寫。
3. DM-only 基準保持不可變；另增時間軸及幕後變更記錄，區分新設定、NPC 行動及骰運，不事後修改真相。
4. 確認金流及因果一致，提交 Git commit，讀回驗證。更新失敗時告知玩家，不假裝已同步。
5. 下次從已保存的待判定繼續，不因存檔而前進時間，不限制玩家離開原地區。

## 初始化及完整性
2026-12-16：同步既有兩份 MD 原始位元組（Git blob SHA：玩家 c6b4a4abbf2cad323fcc2ece95f0407deeea1424；DM 8224bb1b350ed9ad65be09e24cf44494afd9543d）。DM 原始 SHA-256：176d22b21e10d1d712a44c26da6bc83cf1d5910aafbe8f93feae89bbb8bb0fe9。
目前無法從連接工具取得整個聊天最早期逐字稿；瀏覽器連接不可用，已存的早期資料是摘要與玩家提供的 PDF 可提取文字。transcripts 初始檔為可見區間的部分原文和回覆摘錄，並非全量匯出。完整原文待 ChatGPT 匯出或提供來源後補錄。PDF 原始二進位尚未同步。
Repo 初始化時為 public；dm-only 只是目錄命名，非權限隔離。建議擁有人改為 private，避免公開劇透與私人對話。

## 最新接續點（v2.9）
2026-12-17：深秋第18日10:15，灰橋北方林間岔路。艾瑞恩提前抵達並與 Grik、Mok、Silas、Dain、Brann 自然巧遇，距事故地約40分鐘；Silas 問今天打算去哪兒。等待玩家回答，尚未加入隊伍。Lysa 自主跟蹤（疑似領頭者留磨坊），Marek 外圍接應；不重骰旅途3、路線預判11，不因圖誌或存檔推進時間。
世界圖誌初建：埃維拉／洛薩恩／瓦爾登王國／暮河邊境領。詳 world/ATLAS.md、world/geography.json；DM 局部場景、獨立事件基準見 dm-only/world_atlas_baseline.md。既有核心真相與時間不改；最新對話摘錄見 transcripts/session_004_mill_and_atlas.md。
