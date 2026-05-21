# RIMAN Creative Image Automation Workflow

目標：每天自動從 RIMAN Taiwan 網站挑選不同產品，使用 ChatGPT/GPT-5.4 的創作圖像功能輸出 5 張 9:16 銷售圖。

## 固定輸入

- 網站：https://mall.riman.com/rmnsocial/home?country=TW&lang=zh-TW
- LOGO：`C:\Users\user\Downloads\331376.jpg`
- 輸出資料夾：`C:\Users\user\Documents\照片輸出`
- Google Drive 雲端資料夾：`https://drive.google.com/drive/folders/18D5cjWMbhktkBbX7o1cFMDK9acfY_JcD`
- Google Drive folder ID：`18D5cjWMbhktkBbX7o1cFMDK9acfY_JcD`
- 狀態檔：`C:\Users\user\Documents\照片輸出\riman_product_rotation_state.json`
- 固定底部文字：`版權屬躍亞國際，擅改必究`

## 每次執行流程

1. 打開 RIMAN Taiwan 首頁，讀取首頁「精選熱銷商品」或可見商品清單。
2. 取得每個商品的產品頁連結、產品名稱與產品照片。
3. 讀取狀態檔，避開 `last_product_url` 和最近已用過的產品。
4. 選擇下一個未使用產品；若清單全部用過，重置輪換記錄再從第一個開始。
5. 進入產品頁，取得：
   - 產品名稱
   - 價格
   - 內容摘要 / 功效 / 成分 / 用法
   - 主要產品照片
6. 使用創作圖像功能生成 5 張圖片，不能只用程式畫幾何版面。
7. 每張圖都要是 9:16，最後統一輸出為 1080x1920 PNG。
8. 圖片需包含：
   - 產品名稱作為主題
   - 價格
   - 內容重點
   - LOGO
   - 底部固定文字：`版權屬躍亞國際，擅改必究`
9. 將生成圖從預設生成資料夾複製到本機輸出資料夾，不刪原圖。
10. 將 5 張 1080x1920 PNG 上傳到 Google Drive 資料夾 `18D5cjWMbhktkBbX7o1cFMDK9acfY_JcD`。
11. 上傳後檢查 Drive 資料夾中能看到本次 5 張檔案。
12. 更新狀態檔，記錄本次產品 URL、名稱、日期、已用產品列表，以及 Drive 上傳結果。

## 五張固定風格

1. 包浩斯：奶油底、黑色網格、紅圓、藍矩形、黃條、強烈不對稱排版。
2. Muji：米白、自然材質、極簡生活感，必須出現亞洲小資人物。
3. 解構式：碎片拼貼、傾斜產品照、撕紙感、深綠與薰衣草色塊。
4. Pop Art：亮黃、青色、洋紅、黑描邊、半色調點，必須出現亞洲小資人物。
5. 幾何線條：白與薄荷底、金色線條、同心圓弧、技術網格、精品保養感。

## 品質要求

- 每張都要以產品照片為視覺重點。
- 五張風格必須明顯不同。
- Muji 與 Pop Art 兩張的人物要像亞洲年輕上班族、小資族，不可搶過產品主視覺。
- 若創作圖像文字有小錯，優先保留整體設計與產品主視覺；但產品名稱、價格、底部版權字樣要盡量清楚。
- 完成後回報 5 個輸出檔名與本次使用的產品名稱。
