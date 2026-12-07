# AI 日報

每天早上自動從約 31 個來源（英文科技媒體、AI 公司官方部落格、工程師電子報、Reddit / Hacker News / 論文、中文媒體）抓取過去 24 小時的新聞，由 OpenAI 模型以 AI 工程師的角度挑出新技術、新產品與研究重點（財經商業新聞只列快訊）並寫成繁中摘要，發布到 GitHub Pages。

## 關鍵字過濾

`sources.py` 中標記 `"filter": True` 的來源（VentureBeat、NVIDIA、iThome、INSIDE），標題或摘要需命中以下任一關鍵字才保留（不分大小寫，定義於 `main.py` 的 `AI_PATTERN`）：

- 英文縮寫 / 名稱（需為獨立單字）：`AI`、`AGI`、`LLM` / `LLMs`、`GPT`、`Claude`、`Gemini`、`Gemma`、`Llama`、`OpenAI`、`Anthropic`、`DeepMind`、`Copilot`、`chatbot` / `chatbots`、`Qwen`、`DeepSeek`、`Grok`、`xAI`、`Mistral`、`Kimi`、`Moonshot`、`GLM`、`Zhipu`、`MiniMax`、`Phi`、`Sora`、`Veo`
- 英文詞組：`artificial intelligence`、`machine learning`、`neural`、`open weights`、`open-source model`
- 中文：生成式、人工智慧、大模型、語言模型、開源模型、模型權重、機器學習、深度學習、機器人、聊天機器人

另外，Hacker News 的 feed URL 本身帶有查詢條件：`AI OR LLM OR GPT OR Claude OR OpenAI OR Gemini OR Anthropic OR Llama OR Qwen OR DeepSeek OR Grok OR Mistral OR Kimi OR Gemma`，且分數 ≥ 100。

## 本機執行

```bash
pip install -r requirements.txt
set OPENAI_API_KEY=sk-...   # PowerShell: $env:OPENAI_API_KEY="sk-..."
python main.py
```

產出的網頁在 `docs/index.html`，直接用瀏覽器開即可。

## 調整

- **新增 / 移除來源**：編輯 `sources.py`。非 AI 專屬的來源加 `"filter": True`，只保留含 AI 關鍵字的文章。
- **挑選標準、則數**：改 `main.py` 的 `SYSTEM_PROMPT`。
- **換模型**：改 `main.py` 的 `MODEL`（例如 `gpt-6.1-terra` 品質較好、成本約 10 倍）。
- **更新時間**：改 `.github/workflows/daily.yml` 的 cron（UTC 時間）。

## 注意

- 每天一次 API 呼叫，以 gpt-6-luna 計約 0.01 美元以下（依候選新聞量浮動）。
- 單一來源失敗會被略過，不影響整份日報；Actions 的 log 會列出每個來源抓到幾則。
- Anthropic / Meta / Mistral 沒有官方 RSS，使用社群維護的 feed（[Olshansk/rss-feeds](https://github.com/Olshansk/rss-feeds)），可能偶爾延遲。
- GitHub 排程可能延遲 10–60 分鐘。
