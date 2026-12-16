# AD&D_yoyo | Greybridge campaign

本 Repo 是 AD&D 2e 長期單人戰役記憶庫，不是固定故事、遊戲程式或官方模組。

**開始新對話：**請讀 README、CURRENT_STATE.md、campaign/ADnD2e_Greybridge_Campaign_Save.md，以及由 DM 私下讀取 dm-only/ADnD2e_Greybridge_DM_Only.md，及 dm-only/world_updates.md，再從待執行行動接續。歷史只按需搜尋，不一次載入所有檔案。

## 檔案
- CURRENT_STATE.md：精簡即時狀態，優先讀。
- campaign/：完整玩家已知存檔（含世界、角色、金流、契約、主持規約）。
- dm-only/：重大劇透；鎖定世界基準，玩家不要閱讀。原始 v1.0 不覆寫，新增變動另記於 world_updates.md。
- transcripts/：可取得的對話摘錄與歷史；原始逐字稿與摘要不可混稱。
- references/：玩家提供的參考資料，區分計畫與已發生事實。

## 更新工作流
每完成一個遭遇、談判、重要場景或遊戲日，或玩家要求存檔時：
1. 更新 CURRENT_STATE 與玩家存檔：時間、角色狀態、資源、骰點、契約、NPC 行動、情報分級、下一個待判定。
2. 保存新對話原文（可取得的範圍）；用連續 session 編號或日期分段，清楚標註缺漏、摘錄、原文格式轉換。已存原文不改寫。
3. DM-only 基準保持不可變；另增時間軸及幕後變更記錄，區分新設定、NPC 行動及骰運，不事後修改真相。
4. 確認金流及因果一致，提交 Git commit，讀回驗證。更新失敗時告知玩家，不假裝已同步。
5. 下次從已保存的待判定繼續，不因存檔而前進時間，不限制玩家離開原地區。

## 初始化及完整性
2026-12-16：同步既有兩份 MD 原始位元組（Git blob SHA：玩家 c6b4a4abbf2cad323fcc2ece95f0407deeea1424；DM 8224bb1b350ed9ad65be09e24cf44494afd9543d）。DM 原始 SHA-256：176d22b21e10d1d712a44c26da6bc83cf1d5910aafbe8f93feae89bbb8bb0fe9。
目前無法從連接工具取得整個聊天最早期逐字稿；瀏覽器連接不可用，已存的早期資料是摘要與玩家提供的 PDF 可提取文字。transcripts 初始檔為可見區間的部分原文和回覆摘錄，並非全量匯出。完整原文待 ChatGPT 匯出或提供來源後補錄。PDF 原始二進位尚未同步。
Repo 初始化時為 public；dm-only 只是目錄命名，非權限隔離。建議擁有人改為 private，避免公開劇透與私人對話。

## 最新接續點（v2.6）
2026-12-16：Mok 溝通 d20=5（5–9 願引至部落外圍找 Grik），已結算。兩組準備分頭出發：Marek 攜 Edric 往安全住處；艾瑞恩、Lysa、Mok 往部落外圍。玩家組夜行 d20 待擲：1–4 順利且較快、5–12 正常抵達外圍、13–16 地形或傷勢造成延誤、17–19 途中有需處理的異常、20 嚴重意外須立即應對。不重骰溝通。Marek 行程獨立依同一時鐘結算，不由玩家旅途骰直接決定。 詳見 CURRENT_STATE.md。
