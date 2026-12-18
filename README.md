# AD&D_yoyo | Greybridge campaign

本 Repo 是 AD&D 2e 長期單人戰役記憶庫，不是固定故事、遊戲程式或官方模組。

**開始新對話：**請讀 README、CURRENT_STATE.md、campaign/ADnD2e_Greybridge_Campaign_Save.md、[正式開放式成長規則](design/OPEN_WORLD_GROWTH.md)，以及由 DM 私下讀取 dm-only/ADnD2e_Greybridge_DM_Only.md，及 dm-only/world_updates.md、dm-only/world_atlas_baseline.md；自由旅行與區域地圖查 world/ATLAS.md、world/geography.json，再從待執行行動接續。歷史只按需搜尋，不一次載入所有檔案。

## 檔案
- CURRENT_STATE.md：精簡即時狀態，優先讀。
- campaign/：完整玩家已知存檔（含世界、角色、金流、契約、主持規約）。
- design/：正式自訂規則（[開放式成長與動態奇遇](design/OPEN_WORLD_GROWTH.md)）；草案不優先於正式規則。
- world/：玩家版世界圖誌、國家及地區、可供計算的道路與局部地點資料。含角色已知但 NPC 未必知道的地點；不含核心劇透。
- dm-only/：重大劇透；鎖定世界基準，玩家不要閱讀。原始 v1.0 不覆寫，新增變動另記於 world_updates.md。
- novel/：共同創作策略日誌、已選及未選方案、小說轉寫原則、Mermaid決策分叉圖（不是遊戲正史；查 [novel/README.md](novel/README.md)）。
- transcripts/：可取得的對話摘錄與歷史；原始逐字稿與摘要不可混稱。
- references/：玩家提供的參考資料，區分計畫與已發生事實。

## 更新工作流
每完成重要遭遇、談判、轉移、關鍵情報、重大世界事件或遊戲日，累積約10–15輪，或玩家主動要求時（階段性同步，不每輪更新）：
1. 更新 CURRENT_STATE 與玩家存檔：時間、角色狀態、資源、骰點、契約、NPC 行動、情報分級、下一個待判定。
2. 保存新對話原文（可取得的範圍）；用連續 session 編號或日期分段，清楚標註缺漏、摘錄、原文格式轉換。已存原文不改寫。
3. DM-only 基準保持不可變；另增時間軸及幕後變更記錄，區分新設定、NPC 行動及骰運，不事後修改真相。
4. 追加 novel/STRATEGY_JOURNAL.md 與 novel/DECISION_TREE.md：保存玩家和AI公開共創的方向、補全、反駁與具體說詞，含備選、未採用、事後復盤及決定理由；明標執行狀態與實際結果，不把未做的事寫成正史。此與階段性存檔同時進行，不逐輪打斷。
5. 同步角色設定：階段性存檔時檢查新外貌、衣著特徵、傷勢／身分及已知情報，區分永久形象、暫時狀態與對外說詞。共用 slug 及既有肖像，僅在首次見到臉或玩家明確更正外貌設定時更新（附人物名冊、原圖/校驗）；未見真容者不畫。共享視覺勘誤不覆寫 Muse 平行線劇情。
6. 確認金流及因果一致，提交 Git commit，讀回驗證。更新失敗時告知玩家，不假裝已同步。
7. 下次從已保存的待判定繼續，不因存檔而前進時間，不限制玩家離開原地區。

## 初始化及完整性
2026-12-16：同步既有兩份 MD 原始位元組（Git blob SHA：玩家 c6b4a4abbf2cad323fcc2ece95f0407deeea1424；DM 8224bb1b350ed9ad65be09e24cf44494afd9543d）。DM 原始 SHA-256：176d22b21e10d1d712a44c26da6bc83cf1d5910aafbe8f93feae89bbb8bb0fe9。
目前無法從連接工具取得整個聊天最早期逐字稿；瀏覽器連接不可用，已存的早期資料是摘要與玩家提供的 PDF 可提取文字。transcripts 初始檔為可見區間的部分原文和回覆摘錄，並非全量匯出。完整原文待 ChatGPT 匯出或提供來源後補錄。PDF 原始二進位尚未同步。
Repo 初始化時為 public；dm-only 只是目錄命名，非權限隔離。建議擁有人改為 private，避免公開劇透與私人對話。

## 最新接續點（v2.14 規則更新）
2026-12-18：深秋第18日16:16，艾瑞恩在 Harlan 金匠店，待玩家決定是否以新天賦查察已存在的古物。正式啟用鑑寶之眼、心靈洞察（2/2）、魔力感知，以及動態奇遇、修行傳承、特殊夥伴與非線性成長。詳見 CURRENT_STATE 及正式規則。13:14至16:16的完整帳本與骰點尚待依原對話核對，不能回退重演或憑空補造。本次只啟用規則及標記最新接續點，Muse存檔不變。

## 歷史完整接續點（v2.13）
2026-12-18：深秋第18日13:14，磨坊外圍較遠林間會合處，艾瑞恩、Lysa、Marek、Grik、Mok五人都在，交差告一段落。紅手拒付30 gp尾款，留置受損書籍與黃銅名牌；真實帳冊內容另存。艾瑞恩同意前往看望Edric、確認哥布林合作報酬，之後找私人金匠提領行動經費並結算傭兵薪酬。Lysa提醒不宜讓剛接觸紅手的哥布林直接知道安全落腳處，建議Marek陪兩名哥布林在安全屋之外適當會合處等候、Lysa帶艾瑞恩先見Edric、重新確認20 gp原條件及支付方式；等待玩家接受或提出其他安排。尚未出發、未見Edric、未領錢或付款，未擲下一段旅途骰；不擅定安全屋位置、路程、商人身體最新情況。
角色與部署勘誤：玩家更正：Lysa 自09:51外出隊伍離開後留在紅磨坊附近，目標是尋找潛入機會、調查線索及可能的寶物。先前存檔按條件分支記成跟蹤外出隊，這一部署以本次玩家確認為準；不改其他已完成骰點，也不擅定她已潛入、已被發現或取得物品。Marek仍遠處接應。 Theren 最新外觀約20歲、真實年齡未設定。
世界圖誌見 world/ATLAS.md、world/geography.json；小說素材見 novel/README.md、novel/STRATEGY_JOURNAL.md、novel/DECISION_TREE.md；最新對話摘錄見 transcripts/session_008_mill_handover.md。角色共享肖像與名冊見 muse/characters.json、muse/characters/portraits.json；新版Theren肖像見 muse/characters/theren.webp.b64。
