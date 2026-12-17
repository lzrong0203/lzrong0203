[English](https://github.com/lzrong0203) · **繁體中文**

## Steve Zhao-Rong Lai 賴昭榮

我做 AI agent 系統，也在大學和線上課程教 LLM 與 agent，另外經營 YouTube 頻道「不會寫程式 plusForm」。

[LinkedIn](https://www.linkedin.com/in/steve-zhao-rong-lai/) · [YouTube：不會寫程式 plusForm](https://www.youtube.com/@plusFormMathison) · [Hahow](https://hahow.in/@plusform) · [Udemy](https://www.udemy.com/user/steve-lai-2/)

### 開源貢獻

- [snurr-group/gRASPA](https://github.com/snurr-group/gRASPA)（美國西北大學 Snurr 研究室的 GPU 蒙地卡羅分子模擬程式）：回報讀取 restart 檔時會用到未初始化的座標，維護者已修正（[#97](https://github.com/snurr-group/gRASPA/issues/97)）。接著追出從 restart 檔接續模擬後能量會漂移，原因是分子被存成跨過週期邊界（[#101](https://github.com/snurr-group/gRASPA/issues/101)）。送出的修正讓旋轉與插入分子時不再把跨邊界的分子拉變形，已合併（[#102](https://github.com/snurr-group/gRASPA/pull/102)）。
- [PaSympa/discord-mcp](https://github.com/PaSympa/discord-mcp)（Discord 的 MCP server）：回報論壇討論串無法編輯訊息，v1.6.0 已修正（[#17](https://github.com/PaSympa/discord-mcp/issues/17)）。

### 公開專案

- [plusform-course](https://github.com/lzrong0203/plusform-course)：「AI 時代的 Python 零基礎課」，整門免費公開，每課附作業與自動檢查
- [working-dashboard](https://github.com/lzrong0203/working-dashboard)：一個畫面看所有機器、所有帳號的 Claude Code session 與實驗紀錄
- [FinRAG](https://github.com/lzrong0203/FinRAG)：參加 AI CUP 2024 時做的金融文件問答 RAG（OCR、CKIP 斷詞、LangChain）

### 課程教材

- 中央大學企管系「地端大型語言模型的實踐與應用」：帶學生用地端模型完成 LLM 專案，涵蓋 LangChain、RAG、agent、LoRA 微調，教材在 [ncu_bm_llm_2025F](https://github.com/lzrong0203/ncu_bm_llm_2025F)
- 資展國際「人工智慧大型語言模型實作應用班」，教材在 [iSpan_LLM09](https://github.com/lzrong0203/iSpan_LLM09)
- Udemy：[LangChain LLM 應用程式開發中文版](https://www.udemy.com/course/langchain-mandarin/)（與 Eden Marco 合作）

### 常用技術

Python · PyTorch · LangChain／LangGraph · DeepAgents · Hermes Agent · vLLM · Chroma · MCP · FastAPI · Docker · GitHub Actions · Claude Code · Codex
