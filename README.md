## Steve Lai 賴昭榮

把大型語言模型和 AI agent 做成真的能用的系統，也把它教給沒寫過程式的人。

台大資訊工程博士，現任 AI 資深工程師，同時是中央大學企業管理學系兼任助理教授、麥錫森智能科技創辦人兼執行長，曾任台灣金融研訓院講師。關注 AI agent、RAG（檢索增強生成）、地端模型部署，以及 AI 在金融領域的應用。

> Senior AI Engineer · PhD in Computer Science, National Taiwan University. I build LLM and agent systems (RAG, multi-agent pipelines, local LLM deployment) and teach them to beginners through university courses, online courses and a YouTube channel.

### 現在在做

- **AI agent 跑的影片產線**：YouTube 頻道「[不會寫程式 plusForm](https://www.youtube.com/@plusFormMathison)」從選題查證、腳本、AI 配音、Remotion 動畫、配樂混音到上架排程，都由 Claude Code agent 執行，我負責方向與把關，已上架上百支影片（產線程式未公開）。
- **AI 時代的 Python 零基礎課**：整門免費公開，每課附作業與自動檢查 → [plusform-course](https://github.com/lzrong0203/plusform-course)
- **多機器 agent 看板**：一個畫面看所有機器、所有帳號的 Claude Code session 與實驗紀錄 → [working-dashboard](https://github.com/lzrong0203/working-dashboard)

### 開源貢獻

- [snurr-group/gRASPA](https://github.com/snurr-group/gRASPA)（Northwestern 大學 Snurr 研究室的 GPU 蒙地卡羅分子模擬程式）：回報重啟檔讀取器用到未初始化的座標（[#97](https://github.com/snurr-group/gRASPA/issues/97)，維護者已修正），追出從重啟檔接續模擬時能量漂移的成因（[#101](https://github.com/snurr-group/gRASPA/issues/101)），並送出跨週期邊界的防護修正，已合併（[#102](https://github.com/snurr-group/gRASPA/pull/102)）。
- [tars3017/lie-diffuser-actor](https://github.com/tars3017/lie-diffuser-actor)（ICML 2026 論文的視覺語言動作模型程式）：回報 DiffusionHead 的語言 cross-attention 會跨樣本混用指令並送出修正（[#6](https://github.com/tars3017/lie-diffuser-actor/pull/6)），另補上評估程式缺的 import（[#8](https://github.com/tars3017/lie-diffuser-actor/pull/8)）。
- [PaSympa/discord-mcp](https://github.com/PaSympa/discord-mcp)（Discord 的 MCP server）：回報論壇討論串無法編輯訊息，v1.6.0 已修正（[#17](https://github.com/PaSympa/discord-mcp/issues/17)）。

### 教學

- 中央大學企管系「本地大型語言模型的實踐與應用」（2025 秋）→ [教材](https://github.com/lzrong0203/ncu_bm_llm_2025F)
- iSpan 資展國際「人工智慧大型語言模型實作應用班」→ [教材](https://github.com/lzrong0203/iSpan_LLM09)
- Udemy：[LangChain 實作加速器](https://www.udemy.com/user/steve-lai-2/)（與 Eden Marco 合開的中文版）
- Hahow：[撰股機器人：打造 Python 股票機器人、超快速 iOS 實用開發入門、跟著 PyPy 熊學 Python 輕鬆入門](https://hahow.in/@plusform)

### 常用技術

Python · PyTorch · LangChain · LangGraph · LlamaIndex · Ollama · FAISS／Chroma · FastAPI · CUDA · Claude Code · Remotion（TypeScript）
