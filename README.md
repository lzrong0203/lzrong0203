## Steve Zhao-Rong Lai 賴昭榮

AI agent 工程師，台大資工博士。我習慣直接進到領域團隊裡（水處理、材料科學、機構行政、金融交易），把 agent 系統設計出來、在地端部署上線，並把評估機制一起做進去。

現任 AI 資深工程師，負責機構內部 AI 助理的 agent 開發與地端 agentic RAG 服務，也用 AI agent 跟研究夥伴一起做研發。之前在 IBM Consulting 擔任資料科學家，為企業客戶評估 AI agent 平台；更早創辦並經營 AI 新創麥錫森智能科技四年。

> Hands-on AI agent engineer and solutions architect · Ph.D. in Computer Science, National Taiwan University. I embed with domain teams, design agent systems, and take them to production on-premises with evaluation built in. I also teach AI agents, from beginners to practitioners.

[LinkedIn](https://www.linkedin.com/in/steve-zhao-rong-lai/) · [YouTube：不會寫程式 plusForm](https://www.youtube.com/@plusFormMathison) · [Hahow](https://hahow.in/@plusform) · [Udemy](https://www.udemy.com/user/steve-lai-2/)

### 工作上的系統（內部專案，細節不公開）

- **機構內部 AI 助理**：agent 端主要開發者，處理常見問題、全站搜尋、請假與 IT 報修。用 Hermes Agent 搭配 skills 與 MCP server，每位使用者各自隔離，寫入資料前先跟使用者確認；全面上線前完成多人同時使用的擴充。
- **地端 agentic RAG 服務**：主要開發者，針對不公開的專業技術文件做問答，已有研究單位實際在用。合併前要過 PR 檢查與 AI code review，每晚跑 A/B 測試；另外做了整批文件的搜尋模式，提高主題相關文件的召回率。
- **AI 輔助材料研究**：帶 AI agent 跟材料科學家篩選金屬有機框架（MOF），用 agent 快速重現已發表的研究，之後改用有物理意義的特徵，並用實驗量測驗證模擬結果。
- **Agent 框架評估**：對照 Hermes 與 LangChain 式的流程，查出品質差距出在答案生成、不在檢索，修正後較簡單的流程追平甚至超過 Hermes；結論都要先超過實測的 noise floor（雜訊範圍）才算數。
- **雲端與地端模型對照**：比較雲端與地端模型驅動的 agent 自己完成模型訓練任務的能力。雲端版不靠人介入就勝過人工訓練的結果，地端版在多次人工介入後仍有明顯差距。
- **開發流程**：把實驗預先註冊、noise floor 檢查、資料最小化這些做法整理成一套技能，Claude Code、Codex、Gemini CLI 都能用，已用在多個專案。
- **文獻調查**：用 agent 協助完成兩份調查，主題是會自我改進的 LLM agent 與幾何 AI。

### 個人專案

- **AI agent 跑的影片產線**：YouTube 頻道「不會寫程式 plusForm」從選題查證、腳本、AI 配音、Remotion 動畫、配樂混音到上架排程，都由 Claude Code agent 執行，我負責方向與把關，已上架上百支影片（程式未公開）。
- **期貨選擇權交易平台**：台指期搭配選擇權避險，回測與實盤共用同一套策略核心（FastAPI、Next.js、Docker），內建緊急平倉與保證金關卡；先寫規格與測試，約 300 個 PR 都經過 Claude Code＋Codex 雙 AI 審查與 CI 安全檢查才合併（程式未公開）。
- **AI 時代的 Python 零基礎課**：整門免費公開，每課附作業與自動檢查 → [plusform-course](https://github.com/lzrong0203/plusform-course)
- **多機器 agent 看板**：一個畫面看所有機器、所有帳號的 Claude Code session 與實驗紀錄 → [working-dashboard](https://github.com/lzrong0203/working-dashboard)
- **FinRAG**：AI CUP 2024 金融文件問答 RAG（OCR、CKIP 斷詞、LangChain）→ [FinRAG](https://github.com/lzrong0203/FinRAG)

### 開源貢獻

- [snurr-group/gRASPA](https://github.com/snurr-group/gRASPA)（Northwestern 大學 Snurr 研究室的 GPU 蒙地卡羅分子模擬程式）：回報重啟檔讀取器用到未初始化的座標（[#97](https://github.com/snurr-group/gRASPA/issues/97)，維護者已修正），追出從重啟檔接續模擬時能量漂移的成因（[#101](https://github.com/snurr-group/gRASPA/issues/101)），並送出跨週期邊界的防護修正，已合併（[#102](https://github.com/snurr-group/gRASPA/pull/102)）。
- [tars3017/lie-diffuser-actor](https://github.com/tars3017/lie-diffuser-actor)（ICML 2026 論文的視覺語言動作模型程式）：回報 DiffusionHead 的語言 cross-attention 會跨樣本混用指令並送出修正（[#6](https://github.com/tars3017/lie-diffuser-actor/pull/6)），另補上評估程式缺的 import（[#8](https://github.com/tars3017/lie-diffuser-actor/pull/8)）。
- [PaSympa/discord-mcp](https://github.com/PaSympa/discord-mcp)（Discord 的 MCP server）：回報論壇討論串無法編輯訊息，v1.6.0 已修正（[#17](https://github.com/PaSympa/discord-mcp/issues/17)）。

### 教學

- 機構內 AI agent 培訓（2026 起）：課綱、講義與課程網站
- 中央大學企管系兼任助理教授（2025/08–2026/01）：「地端大型語言模型的實踐與應用」，帶學生用地端模型完成 LLM 專案，涵蓋 LangChain、RAG、agent、LoRA 微調 → [教材](https://github.com/lzrong0203/ncu_bm_llm_2025F)
- 台灣金融研訓院（2019–2024）：AI 與程式系列課程，包括金融科技專業科目能力課程－人工智慧、監理人員暨種子講師金融科技專班、金融科技菁英培訓營，以及芬課師線上課程（Python、Java）
- Hahow 線上課程講師（2018–2026）：Python 與 LLM API 金融分析、Python 基礎語法與資料分析、網路爬蟲、iOS UIKit 開發，學生 965 人（至 2025/04）
- Udemy 課程講師（2024–2026）：[LangChain LLM 應用程式開發中文版](https://www.udemy.com/course/langchain-mandarin/)（與 Eden Marco 合作）
- 長庚大學資工系校外暑期實習指導（2022–2024）：金融自然語言分析、大型語言模型金融實務，指導的隊伍拿下 2022 工學院校外實習成果競賽第二名
- 資展國際（2025）：「人工智慧大型語言模型實作應用班」→ [教材](https://github.com/lzrong0203/iSpan_LLM09)
- 東吳大學推廣教育部實體課程

### 經歷與學歷

- AI 資深工程師（2025/07–2025/11、2026/04–現在）
- IBM Consulting 資料科學家（2025/12–2026/03）
- 麥錫森智能科技 創辦人兼執行長（2021/02–2025/07）
- 中央研究院資訊科技創新研究中心 研究助理（研發替代役，2014–2017）
- 台灣大學資訊工程博士（2020）、中央大學資訊工程碩士（2009）、東吳大學商用數學學士

### 常用技術

Python · PyTorch · LangChain／LangGraph · DeepAgents · Hermes Agent · vLLM · Chroma · MCP · FastAPI · Docker · GitHub Actions · Claude Code · Codex
