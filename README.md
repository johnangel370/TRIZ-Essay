# 【基於TRIZ標記專利優化資料庫之研究】

## 專案說明
- 本專案實作一個以檢索增強生成（Retrieval‑Augmented Generation, RAG）為核心的專利檢索原型，使用 Hugging Face 向量嵌入與 Chroma 向量資料庫，並結合 TRIZ 參數標註資訊以提升檢索相關性與可解釋性。
- 主程式 `main.py` 會：
  - 載入專利樣本與對應之 TRIZ 參數分數
  - 根據文本分割策略產生文件片段
  - 以向量化模型建立向量庫並檢索
  - 將查詢結果與驗證統計輸出到 `results/rag_results/`

## 專案架構說明
- `main.py`：進行 RAG 檢索主程式。
- `patent_triz_labeler.py`：標註專利文本工程參數程式。
- `data/`：存放原始資料的資料夾。
- `results/`：結果輸出資料夾。
  - `results/labeled_results/patent_score_table.json`：專利對應的 TRIZ 參數詳細分數。
  - `results/rag_results/`：RAG 查詢輸出的純文字結果（主程式會寫入此處）。
- `flowchart/`：論文使用到的流程圖，可使用 [draw.io](https://www.drawio.com) 開啟。
- `ppt/`、`thesis/`、`references/`：、簡報、論文與參考資料等輔助內容。
- `data_processing.ipynb`：專利文本資料前處理。
- `data_analysis.ipynb`：分析結果用的腳本。
- `pyproject.toml`：環境與相依套件管理（使用 uv）。

> [uv 官方網站](https://docs.astral.sh/uv/)

 ### 環境需求
 - 顯示卡：Nvidia GPU
 - 作業系：Windows
 - Python 版本：>= 3.12
 - 主要相依套件（節錄）：
   - `langchain-huggingface`、`langchain-chroma`、`langchain-community`、`langchain-text-splitters`
   - `sentence-transformers`
   - `torch`、`torchvision`（可使用 CUDA；本專案預設使用 CUDA 裝置）
   - `notebook`、`polars`、`beautifulsoup4` 等
 - CUDA（可選）：若需 GPU 加速，請依據 `pyproject.toml` 中的 PyTorch 索引（`pytorch-cu128`）配置對應的 CUDA 版本與驅動。
> 此論文使用 cuda 12.8 的版本執行

 ### 安裝步驟（建議使用 uv）
 1. 安裝 uv（建議使用 pipx，或直接下載二進位）：
    - 啟動 Windows Powershell 輸入以下指令
    - ```=powershell
      powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
    - 或參考 [uv 官方文件](https://docs.astral.sh/uv/getting-started/installation/)取得最新安裝方式
 2. 在專案目錄執行相依套件同步：
    - `uv sync`
    - uv 會依 `pyproject.toml` 與 `uv.lock` 建立虛擬環境並安裝相依。

 ### 資料準備
 - `./data/patent_samples.json`：專利樣本資料，欄位至少包含：
   - `doc_num`（專利 ID）、`title`、`abstract`、`description`、`claims` 等。
 - `./results/labeled_results/patent_score_table.json`：每筆專利對應的 TRIZ 參數分數，格式範例：
   - `[ { "patent_num": "<doc_num>", "params_score": { "<param_id>": "<score>", ... } }, ... ]`
 - `./data/keywords/triz_params.yaml`：TRIZ 參數 ID 與名稱對應，例如：
   - `1: "重量（移動物體的重量）"` 等。
 - `./data/keywords/params_keywords.yaml`：各工程參數對應的關鍵字詞表

 ### 如何執行
 1. 在 PowerShell 中，到此專案資料夾下，執行以下指令
    - ```=powershell
      uv run main.py
      ```
    - 以上指令會安裝需要的環境與套件。
 2. 依提示輸入查詢問題（英文或中文皆可）。
 3. 程式將：
    - 讀取專利樣本與 TRIZ 參數分數
    - 以 `RecursiveCharacterTextSplitter` 進行分段（預設 `chunk_size=1000`、`chunk_overlap=200`）
    - 建立 `Chroma` 向量資料庫（嵌入模型預設 `all-MiniLM-L6-v2`）
    - 以相似度檢索 Top‑K（預設 K=10），輸出到 `results/rag_results/w_unlabeled/<query>.txt`

 ### 主要流程與細節（自 `main.py`）
 - 嵌入模型：`HuggingFaceEmbeddings(model_name="all-MiniLM-L6-v2", model_kwargs={"device": "cuda"}, encode_kwargs={"normalize_embeddings": True})`
   - 若無 CUDA，可將 `model_kwargs={"device": "cpu"}`。
 - 文件分割：`RecursiveCharacterTextSplitter(chunk_size=1000, chunk_overlap=200, add_start_index=True)`。
 - TRIZ 參數篩選門檻：僅納入 `score > 0.4` 的參數；`confidence` 標示規則：
   - `> 0.7`：high；`> 0.4`：medium；否則：low。
 - 檢索設定：`search_type="similarity"`、`k=10`。
 - 輸出內容包含：
   - 查詢摘要、載入文件數、檢索計時
   - Top 10 相關文件（ID、Title、TRIZ Parameters、Abstract 節選）
   - 驗證區段：
     1) 相關度分數（`similarity_search_with_score`）
     2) 統計驗證（刪去重複的專利 ID 數量、TRIZ 參數分佈）
     3) 參數分數統計（平均、最大、最小）

 範例輸出檔案位置
 - `results/rag_results/w_unlabeled/如何降低摩擦以提升效率.txt`

 Jupyter 筆記本
 - `data_processing.ipynb`：資料清理、前處理或結構化的流程。
 - `data_analysis.ipynb`：探索式資料分析、可視化與檢索結果檢視。

 ### 常見問題（FAQ）
 1. 無法使用 CUDA / GPU？
    - 請確認安裝對應驅動與 CUDA Toolkit，或改為 CPU：將 `main.py` 內嵌入模型的 `model_kwargs={"device": "cpu"}`。
 2. 執行時找不到資料檔？
    - 請檢查路徑是否與「資料準備」段落一致，必要時建立缺少的資料夾。
 3. 記憶體或速度不足？
    - 調整 `chunk_size`、`chunk_overlap`、檢索 `k`；或更換更小的嵌入模型（例如 `thenlper/gte-small`）。
 4. 輸出檔案亂碼？
    - 本程式以 UTF‑8 寫檔，請以支援 UTF‑8 的編輯器檢視。

 參考與資料來源
 - 向量嵌入與檢索框架：LangChain、Hugging Face、Chroma。
