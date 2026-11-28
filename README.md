# AI Workflow Dashboard（本機 Ollama 面板）

> 📘 中文說明書（2026-11-28 整理）｜狀態：🟡 4 月後沒更新
> 全部 29 個 repo 的總表與封存建議：[repo 地圖](https://github.com/jay0916746661/jimframe-site/blob/main/docs/repo地圖與封存建議.md)

## 這是什麼
本機 AI 工作流面板：FastAPI 後端＋React 前端，接本機的 Ollama 模型和 LangChain Agent。

## 怎麼用／怎麼改
照下面原本 README 的「啟動方式」：一個終端機跑後端、一個跑前端。

## 要注意
需要 Mac 先裝 Ollama 並下載模型；現在的工作已改用 Gemini／Claude，這份是早期實驗。

### 怎麼修（不用 Claude 也做得到）
1. 小改字：在 GitHub 網頁打開檔案 → 右上角鉛筆 ✏️ → 改完按 Commit changes。
2. 大改：用 Antigravity（Gemini）開這個 repo，第一句貼：「先讀 README.md，照裡面的說明改，改完給我分支名＋PR 連結，不要直接改 main。」
3. 改壞了：GitHub 網頁 → Commits → 找到改壞前那一版 → 點 `<>` 看舊檔，複製回來。**不要刪 repo、不要 force push。**

## 封存建議（只是建議，沒有動任何東西）
可封存。

---

## 原本的 README（保留原文）

# AI Workflow Dashboard

本地 AI 工作流面板，整合 Ollama + LangChain Agent。

## 啟動方式

**Terminal 1 — 後端**
```bash
cd backend
pip install -r requirements.txt
cp .env.example .env
uvicorn main:app --reload --port 8000
```

**Terminal 2 — 前端**
```bash
cd frontend
npm install
npm run dev
```

開啟瀏覽器：http://localhost:5173

## 前提
- [Ollama](https://ollama.com) 已安裝並執行
- `ollama pull llama3`
- Python 3.10+、Node.js 18+
