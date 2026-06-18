# Family QR Code Site

這是一個可直接部署到 GitHub Pages 的靜態網站。

## 檔案結構

```text
index.html
assets/
  me.jpg
  dad.jpg
  mom.jpg
```

## GitHub Pages 部署方式

1. 在 GitHub 建立一個新 repository，例如 `family-qr-site`。
2. 將本資料夾內的 `index.html` 與 `assets` 資料夾上傳到 repository 根目錄。
3. 進入 repository 的 `Settings` → `Pages`。
4. Source 選擇 `Deploy from a branch`。
5. Branch 選擇 `main`，資料夾選擇 `/root`，按下 `Save`。
6. 稍等數分鐘，GitHub 會產生公開網址。

## 分頁網址

- 我：`https://<你的GitHub帳號>.github.io/<repository名稱>/#me`
- 爸：`https://<你的GitHub帳號>.github.io/<repository名稱>/#dad`
- 媽：`https://<你的GitHub帳號>.github.io/<repository名稱>/#mom`
