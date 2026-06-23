# 語韻 — 韓日語音樂學習播放器

## 📁 資料夾結構

```
lyric-player/
├── index.html          ← 主程式（不要更動）
├── songs.json          ← 歌曲目錄（每次新增歌曲要編輯這裡）
├── README.md           ← 本說明文件
├── mp3/                ← 放音樂檔案
│   └── song-name.mp3
├── covers/             ← 放封面圖片
│   └── song-name.jpg
└── lyrics/             ← 放歌詞 JSON 檔
    └── song-name.json
```

---

## 🎵 新增一首歌的完整流程

### 第一步：準備檔案

1. 把 MP3 放到 `mp3/` 資料夾，命名用英文加減號，例如 `ive-love-dive.mp3`
2. 把封面圖放到 `covers/` 資料夾，例如 `ive-love-dive.jpg`（建議正方形，500×500 以上）
3. 把我幫你翻譯好的歌詞 JSON 放到 `lyrics/` 資料夾，例如 `ive-love-dive.json`

### 第二步：在 songs.json 裡新增一筆資料

打開 `songs.json`，在陣列最後加一筆（注意逗號）：

```json
[
  ...前面的歌...,
  {
    "id": "ive-love-dive",
    "title": "LOVE DIVE",
    "titleTranslation": "愛情潛水",
    "artist": "IVE",
    "language": "ko",
    "cover": "covers/ive-love-dive.jpg",
    "lyricsFile": "lyrics/ive-love-dive.json"
  }
]
```

`language` 填 `"ko"`（韓文）或 `"ja"`（日文）

### 第三步：設定歌詞時間軸（超重要！）

歌詞 JSON 裡每一行都有 `time`（秒數），這決定什麼時候高亮哪句歌詞。

**用網頁內建工具記錄（最方便）：**
1. 打開網頁，點進那首歌
2. 點右上角 ⏱ 按鈕進入「時間軸記錄模式」
3. 歌曲開始播放，每到一句歌詞要開始的瞬間，按底部的「⏎ 標記這句歌詞」按鈕
4. 全部標記完後按「匯出」→「複製 JSON」
5. 把複製的內容貼回歌詞 JSON 的 `lines` 陣列中

---

## 📝 歌詞 JSON 格式說明

每次新增歌曲，把原文歌詞傳給我，我會幫你產生完整的 JSON：

```json
{
  "id": "歌曲ID",
  "title": "原文歌名",
  "titleRomaji": "羅馬字/讀音",
  "titleTranslation": "繁中翻譯",
  "artist": "歌手名",
  "language": "ko 或 ja",
  "cover": "../covers/檔名.jpg",
  "audio": "../mp3/檔名.mp3",

  "vocabulary": [
    {
      "word": "보고싶다",
      "reading": "bo-go-sip-da",
      "meaning": "想念你",
      "partOfSpeech": "動詞"
    }
  ],

  "lines": [
    {
      "time": 18.5,
      "original": "보고 싶다",
      "translation": "我想念你",
      "highlighted": ["보고 싶다"]
    }
  ]
}
```

`highlighted` 陣列裡放的詞，會在歌詞顯示時以亮黃色標示，並且在旁邊顯示翻譯。

---

## ☁️ 上傳到 Cloudflare Pages 教學

### 第一次設定（只需做一次）

1. 去 [github.com](https://github.com) 註冊帳號
2. 建立一個新的 Repository（倉庫），名稱例如 `lyric-player`，選 Public
3. 把整個 `lyric-player/` 資料夾的檔案上傳（可以直接拖曳到 GitHub 網頁）
4. 去 [dash.cloudflare.com](https://dash.cloudflare.com) 用 Gmail 或 Email 註冊
5. 左側選「Pages」→「Connect to Git」→ 連接你的 GitHub
6. 選擇剛剛建立的 Repository
7. 設定：
   - Build command：（留空）
   - Build output directory：（留空 或填 `/`）
8. 點「Save and Deploy」→ 等幾分鐘
9. 完成！會得到一個網址如 `https://lyric-player.pages.dev`

### 之後每次新增歌曲

1. 把新的 mp3、封面、歌詞 JSON 上傳到 GitHub 對應資料夾
2. 更新 `songs.json` 加入新歌資料
3. GitHub 會自動同步到 Cloudflare，約 1 分鐘後網頁更新

---

## 🎹 快捷鍵（電腦用）

| 按鍵 | 功能 |
|------|------|
| 空白鍵 | 播放 / 暫停 |
| ← | 倒退 5 秒 |
| → | 快進 5 秒 |
| Enter | 時間軸記錄模式中：標記當句 |

---

## 📱 手機使用

直接用手機瀏覽器打開網址即可，介面已針對手機優化：
- 橫向滑動瀏覽歌曲
- 大按鈕方便點擊
- 歌詞自動滾動同步
