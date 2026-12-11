# Open Voicebank Project

開源聲庫計畫的對外頁面：計畫說明、意願調查，以及素材上傳。

- **計畫說明**：<https://hikari-tsai.github.io/open-voicebank-feedback/>
- **意願調查表單**：<https://hikari-tsai.github.io/open-voicebank-feedback/signup/>
- **素材上傳**：<https://hikari-tsai.github.io/open-voicebank-feedback/upload/>

## 這個計畫在做什麼

年底有一段閒置的 GPU 算力，我打算用它免費幫大約 10 位創作者，用他們自己的歌聲訓練 [DiffSinger](https://github.com/openvpi/DiffSinger) 聲庫。完成的聲庫可以直接在 [OpenUtau](https://www.openutau.com/) 裡使用。

所有聲庫都會開源，給大家免費使用，並附上一份制式的使用規約來防止濫用。聲庫的所有權仍然屬於聲音提供者本人。

這個 repo 是計畫的對外頁面，用來：

- 說明計畫內容、授權範圍，以及雙方各自要提供什麼
- 介紹 OpenUtau，並和其他歌聲合成軟體做比較
- 列出素材規格（格式、長度、乾聲要求）
- 收集意願調查表單
- 收集訓練素材（音檔與立繪）

## 頁面內容

| 區塊 | 說明 |
|---|---|
| 關於這個計畫 | 發起人介紹，以及為什麼免費 |
| 聲庫裡的 AI 是什麼？ | 說明這裡的 AI 指的是神經網路驅動的機器學習，以及訓練與使用的流程 |
| OpenUtau 是什麼？ | OpenUtau、VOCALOID、Synthesizer V、VoiSona、ACE Studio 的比較表 |
| 授權 | 你需要提供／我會提供／你需要授權 |
| 隨聲庫附帶使用規約 | 規約重點：防冒用、內容限制、爭議話題、二次訓練、商業使用、違規處理 |
| 素材規格 | WAV 格式、2 小時以上、乾聲、雜談處理、檔案整理方式 |
| 意願調查 | 前往表單頁面的按鈕 |

表單在獨立的 `/signup/` 頁面，內容包含基本資料、各項同意事項（以聲音提供者的第一人稱撰寫）與素材準備狀況。

## 素材上傳頁（`/upload/`）

確定參加後，用這個頁面提交訓練素材。基本資料和同意事項沿用意願調查，「素材提交」區塊改成：

1. **素材已用小工具量測，達 2 小時**：附上[量測小工具](https://huggingface.co/spaces/aaatmy/voiced-duration)的連結。
2. **歌聲檔案已壓縮並準備好**：需符合計畫說明頁的素材規格。
3. **聲庫使用的立繪已準備好**：
   - 方形立繪：正方形，100×100 px 以上，建議 PNG（OpenUtau 軌道左側的歌手圖示）。
   - 全身立繪：高度 800 px 以上，去背 PNG（編輯音符畫面的背景）。
   - 附兩張示意圖，點縮圖會彈窗放大；另外說明全身立繪在 OpenUtau 裡的位置：靠右上角、右側留 100 px，視窗太小時會被截斷。
4. **是否有自訂個別條款**（必填單選）：選「有」才會出現條款填寫欄位；選「沒有」不會送出條款內容。

接著選擇上傳音檔與立繪的方式，兩個選項是可以展開收合的區塊：

| 方式 | 展開後要填的欄位 |
|---|---|
| 用自己的網路空間 | 下載連結（https:// 開頭） |
| 用 Hikari 的空間 | 前往上傳空間的按鈕、Playlist Name、「我已經上傳完成」勾選 |

最後有一個選填的「備註」欄位。


完整的使用規約範本在 [svs-voicebank-release](https://github.com/Hikari-Tsai/svs-voicebank-release/blob/main/TERMS_OF_USE.md)。

## 技術架構

```
signup/index.html、upload/index.html（GitHub Pages）
   │  fetch POST（URLSearchParams）
   ▼
Google Apps Script Web App（同一個網址，依 form 欄位分流）
   │  驗證欄位後寫入
   ▼
Google Sheet（只有計畫發起人看得到）
   ├─ 網頁表單回覆：意願調查
   └─ 素材上傳回覆：素材上傳
```

- **前端**：三個靜態頁面共用一份 `css/style.css`，各表單的邏輯寫在各自的 `index.html` 裡，不需要建置工具。
- **後端**：Google Apps Script Web App，不在這個 repo 裡。素材上傳頁會多送一個隱藏欄位 `form=upload`，後端靠它決定寫進哪個分頁。兩種表單都會在伺服器端再驗證一次必填欄位和同意事項，再把資料寫進 Google Sheet。
- **防垃圾訊息**：表單裡有一個隱藏的 honeypot 欄位，機器人填了就會被擋下。

## 檔案結構

```
.
├── index.html          計畫說明頁
├── signup/index.html   意願調查表單頁（含送出邏輯）
├── upload/index.html   素材上傳表單頁（含送出邏輯）
├── css/style.css       三個頁面共用的樣式
├── img/logos/          比較表用的各家產品圖示
├── img/guide/          上傳頁的立繪位置示意圖
├── README.md
└── LICENSE
```

## 本機預覽

不需要安裝任何套件，在 repo 資料夾裡開一個靜態伺服器即可：

```bash
python3 -m http.server 8765
```

然後打開 <http://localhost:8765/>，意願調查在 <http://localhost:8765/signup/>，素材上傳在 <http://localhost:8765/upload/>。

注意：本機預覽送出的表單一樣會寫進正式的 Google Sheet，測試完記得把測試資料刪掉。

## 發布

推到 `main` 分支後，GitHub Pages 會自動部署，通常一兩分鐘內生效。

三個頁面引用樣式表時都帶有版本號（`css/style.css?v=...`），避免瀏覽器用到快取的舊樣式。修改 `css/style.css` 之後，記得一起更新三個頁面裡的版本號。

## 隱私

表單收集的資料（稱呼、聯絡信箱、Discord ID、下載連結、Playlist Name 等）只會寫進發起人自己的 Google Sheet，不會出現在這個 repo 或任何公開的地方。

## 授權

程式碼以 [MIT License](LICENSE) 釋出。

`img/logos/` 裡的產品圖示是各公司或專案的商標，所有權屬於各自的權利人，只用來在比較表中標示產品，不在 MIT 授權範圍內：

| 圖示 | 權利人 |
|---|---|
| OpenUtau | OpenUtau 專案 |
| VOCALOID | Yamaha Corporation |
| Synthesizer V | Dreamtonics |
| VoiSona | Techno-Speech |
| ACE Studio | Timedomain（時域科技） |

`img/guide/` 裡的兩張示意圖是 OpenUtau 的畫面截圖，畫面中的重音テト立繪版權屬於原權利人（圖上標示 ©線），只用來說明立繪放置的位置，同樣不在 MIT 授權範圍內。
