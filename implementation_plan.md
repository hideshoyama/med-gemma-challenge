# Implementation Plan - Med-Gemma Impact Challenge (Secure AI Proto-typing)
**(実装計画書 - Med-Gemma コンペティション / セキュアAIプロトタイピング)**

# Goal Description (ゴール)
Develop a **"Fortified Risk Assessment Engine" prototype** using Med-Gemma within a Kaggle Notebook.
(Kaggle Notebook内で、MedGemmaを使用した**「要塞化されたリスク算定エンジン」のプロトタイプ**を開発します。)

This project serves as **Phase 2: Technical Mastery** in the user's "Secure AI System Architecture" roadmap.
(本プロジェクトは、ユーザー様の「セキュアAIシステム・アーキテクチャ」構想における **Phase 2: 技術習得** として位置づけられます。)

The objective is not just to win the competition, but to master the skills required to build a closed, private AI environment ("Private Container").
(コンペの勝利だけでなく、クローズドなプライベートAI環境（「プライベート・コンテナ」）を構築するための技術習得を主目的とします。)

## Alignment with Secure AI Concept (セキュアAI構想との整合性)
- **Private Container (プライベート・コンテナ)**:
    - Use Kaggle Notebook as a simulation of a "Private LLM Environment".
    - (Kaggle Notebookを「プライベートLLM環境」のシミュレーションとして利用します。)
- **Zero Training (学習除外)**:
    - Ensure input data is processed by the inference model but NOT used for training.
    - (入力データが推論モデルで処理されるだけで、学習には一切利用されないことを技術的に検証します。)
- **Knowledge Layer (知識層 - RAG)**:
    - Implement a local RAG system within the notebook using dummy "internal regulations".
    - (ダミーの「社内規定」を用いたローカルRAGシステムをNotebook内に構築します。)

## Proposed Changes (提案する変更内容)

### Step 1: "The Brain" - Model Loading (脳みそを動かす)
#### [NEW] [starter_notebook](file:///D:/med-gemma-challenge/notebook/starter_notebook.ipynb)
- Load **MedGemma 9B** on Kaggle GPU. (Kaggle GPU上でMedGemma 9Bをロード)
- Verify inference without internet access (simulate secure environment). (ネット遮断下での推論検証)

### Step 2: "The Knowledge" - Local RAG (カンニングペーパーを作る)
- Create a dummy "Regulation Database" (vector store) inside the notebook. (Notebook内にダミーの「規定データベース」を作成)
- Implement retrieval logic: `Query -> Search VectorDB -> Context to LLM -> Answer`. (検索ロジックの実装)

### Step 3: "The Shell" - Secure Concept Demo (要塞化のデモ)
- Create a simple UI (Gradio) representing the "VDI/Screen Transfer" interface. (VDI/画面転送を模したシンプルなUI作成)
- **Volatile Processing Demo**: Show explicitly that input variables are cleared after generation. (揮発性処理のデモ：生成後に入力変数が消去されることを明示)

## Verification Plan (検証計画)

### Manual Verification (手動検証)
- **Closed Environment Test**: Can the AI answer questions using ONLY the provided local documents, without hallucinating from outside knowledge?
  (AIが外部の幻覚（ハルシネーション）を起こさず、提供されたローカル文書のみを使って質問に答えられるか？)
- **Data Leakage Check**: Verify that "interview data" (inputs) does not persist in storage or logs.
  (「インタビューデータ」（入力）がストレージやログに残存しないことを確認します。)
