# cbz2kepub

將同一部漫畫的 CBZ 按章節順序轉成 Kobo KEPUB，保留自訂封面、作者、簡介、系列資料與章節導航，並依容量分卷。

## 安裝

目前驗證環境是 Windows、Python 3.13.7。需安裝 `uv`，以及能從 PATH 執行的 7-Zip `7z`。

本專案以 Git submodule 引入 KCC。請從專案根目錄執行：

```powershell
git submodule update --init --recursive
uv venv --python 3.13 .venv
uv pip sync --python .venv/Scripts/python.exe requirements.lock
```

已有 `.venv` 的環境可直接從 checkout 執行。

## 準備輸入

使用預設設定時，將每部作品放在 `input/<作品名稱>/compressed/`。

程式只讀取該資料夾中的 CBZ，不遞迴。檔名須以十進位章號開頭，支援小數章號。

```text
input/
└─ 範例漫畫 A/
   └─ compressed/
      ├─ 01 - 第1話.cbz
      ├─ 02 - 第2話.cbz
      ├─ cover.jpg       可選
      └─ info.json       可選
```

`cover.jpg` 可作為自訂封面。來源資料保持不變；轉檔只讀取來源並在輸出目錄建立成品。

## 最小設定

將 [config.example.toml](config.example.toml) 複製為根目錄的 `config.toml`，再把 `comics` 清單中的作品名稱改成資料夾名稱。已有個人設定則直接編輯。

以下只列出常改的區段，其他欄位保留範例內容。使用預設位置時不用改路徑；完整欄位見[設定參考](docs/configuration.md#configtoml)。

```toml
[batch]
comics = [
    { title = "範例漫畫 A", spreadshift = false, chapter_pairing = true },
]

[paths]
input_root = "./input"
output_dir = "./output"
```

設定中的相對路徑以 `config.toml` 所在目錄為基準。

`title` 必須與作品資料夾名稱相同，也會作為成品書名、系列名與檔名。

`chapter_pairing = true` 會辨識章首和正文的跨頁，改善 Kobo 的直向逐頁與橫向並排閱讀；找不到跨頁時，以 `spreadshift` 決定配對起點。詳見[章內配對規則](docs/chapter-pairing.md)。

## 執行

從主專案根目錄執行：

```powershell
.\.venv\Scripts\python.exe .\main.py
```

預設讀取根目錄的 `config.toml`。也可用 `--config <檔案>` 指定設定；該相對路徑以啟動工作目錄為基準。

## 輸出

成品位於 `output_dir`。單卷名稱如 `範例漫畫 A.kepub.epub`；多卷名稱如 `範例漫畫 A 1.kepub.epub`。每卷上限 2,000,000,000 bytes，必要時同一章可分至多卷。

預設會保留舊成品，直到新成品與所有權清單發布成功。

`publication.keep_backup = false` 會先刪除本作品的舊卷；後續失敗時無法還原。

沒有所有權清單的同名舊檔不會直接覆寫。

## 可選作品資料

如需加入作者與簡介，請在轉檔前將 UTF-8 `info.json` 放進 `input/<作品名稱>/compressed/`：

```json
{
  "author": "作者甲, 作者乙",
  "description": "作品簡介。\n第二行簡介。"
}
```

檔案和欄位都可省略；提供的欄位須為字串。其他欄位與內嵌資料的處理見 [info.json 說明](docs/configuration.md#infojson)。

## 文件

- [設定、路徑與作品資料](docs/configuration.md)
- [章內配對規則](docs/chapter-pairing.md)
- [程式架構、容量預檢與發布回復](docs/architecture.md)
- [開發、測試與 KCC 維護](docs/contributing.md)
- [驗證範圍與限制](docs/validation.md)

個人設定、漫畫來源、EPUB、虛擬環境與執行日誌不納入 Git。

KCC 使用[維護中的 fork](https://github.com/kevin823lin/kcc)，固定 commit 由 submodule 記錄。
