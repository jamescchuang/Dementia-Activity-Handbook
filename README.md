# 失智症居家活動帶領專長培訓指引手冊

線上閱讀：<https://jamescchuang.github.io/Dementia-Activity-Handbook/>

這個 repo 只放 GitHub Pages 網站需要的檔案：

- `index.html`：EPUB 閱讀器（單一檔案，不需建置），開啟後直接載入手冊
- `books/`：EPUB 電子書，以及書庫清單 `books.json`

## 更新電子書

1. 把新的 `.epub` 放進 `books/`
2. 修改 `books/books.json`：`{ "file": "檔名.epub", "title": "顯示名稱" }`
3. commit 並 push 到 `main`，GitHub Pages 會自動更新

## 本機預覽

```bash
uv run --no-project python -m http.server 8000
```

再開啟 <http://localhost:8000/>。
