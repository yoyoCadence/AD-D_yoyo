# Muse 線存檔（與 GPT 線平行）

這裡是 Muse 遊玩介面的進度，與 repo 根目錄的 GPT 線存檔（CURRENT_STATE.md、campaign/、transcripts/、characters/）平行進行、互不覆寫，用來比較兩邊差異。根目錄與 dm-only/ 對 Muse 線唯讀，只作規則與世界基準；不要把 GPT 線後續劇情併入 Muse 線。

## 檔案
- `CURRENT_STATE.md`：Muse 線目前場景、時間、地點、待判定、玩家狀態、在場名冊。
- `campaign-save.md`：劇情概要、任務、情報分級、人物已知情報。
- `characters.json`：人物名冊（slug 註冊表）。兩邊都用同一組 slug 指同一個人；新人物先查這裡有沒有既有 slug，不要同一個人開兩個 slug。
- `characters/<slug>.webp.b64`：人物肖像，base64 文字檔，解碼即 webp 圖。`characters/portraits.json` 記錄每張的 sha256 與大小，驗證兩邊是同一張臉。
- `transcripts/session_muse_001.md`：Muse 線介面內對話紀錄。
- `characters.json` 的 sheet 欄位：每人的能力值（abilities，未知不填）、基本資料（facts）、技能/熟練（skills）、非正式評分（ratings），只寫玩家已知，NPC 精確戰鬥卡不公開。
- `inventory.json`：玩家背包/裝備（分類、數量、備註、是否裝備中）。沒有任務日誌，戰役保持自由行動。
- `scene.webp.b64`：目前場景圖（base64 文字，解碼即 webp），隨劇情換場景時由介面重畫；場景名見 CURRENT_STATE.md。
- `map.json`：Muse 線地圖知識狀態（目前位置 slug、各層地點的 visited/heard/unknown 分級）。世界地理基準是根目錄 `world/ATLAS.md` 與 `world/geography.json`（玩家版，兩線共用）；unknown 地點不寫名稱。親訪、嚮導帶路或取得地圖才解鎖，不自動全開；部落外圍只對艾瑞恩與知情 NPC 顯示，安全住處與部落核心永不標圖。

## 肖像規則（兩邊一致的關鍵）
- 肖像以 repo 為準：要畫某人之前，先看 `muse/characters/<slug>.webp.b64` 或根目錄 `characters/<slug>.webp.b64` 是否已存在；存在就直接用那張，不擅自重畫不同的臉。例外：玩家明確補定或更正永久外貌（例如 v2.12 Theren 女性精靈勘誤），才可替換現有共享肖像並同步名冊與校驗值；兩線遊戲進度與獨立情報不因此互相覆寫。
- 每次階段性存檔檢查永久外貌及暫時狀態（傷勢、衣著、身分等）；僅有暫時狀態改變，記文字即可，不必重畫。同一角色已有共享肖像時維持原路徑，避免兩張不同臉。
- 新畫的肖像必須上傳到 repo（Muse 線放 `muse/characters/`，GPT 線放 `characters/`），檔名一律 `<slug>.webp.b64`（base64 文字），並更新 portraits.json 的 sha256。
- 玩家未曾親眼見過長相的人（只聽過名字/傳聞，如紅手）不畫肖像、不建肖像檔，characters.json 中 faceKnown 為 false；親眼見到那回合才畫。
- 身分揭曉（兩筆其實是同一人）時合併成一筆：保留見過的那張臉與 slug，被併掉的名字記入 aliases，不要讓同一人以兩個條目並存。
