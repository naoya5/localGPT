# アーキテクチャ詳細解説 (Deep Dive)

このドキュメントでは、LocalGPTシステムのアーキテクチャをコードレベルで詳細に解説します。システムを構成する各コンポーネントが、ソースコード上のどのファイルに対応し、どのように連携して動作するのかを明らかにします。

## 1. コード中心のアーキテクチャ図

以下の図は、ユーザーのリクエストがフロントエンドからバックエンド、そしてRAGシステムのコアロジックへと流れる際の、主要なソースファイル間のインタラクションを示しています。

```mermaid
graph TD
    subgraph "User Interface (Browser)"
        A[Next.js Frontend<br><b>src/app/page.tsx</b>]
    end

    subgraph "Network Layer"
        A -- "HTTP API Calls (fetch)<br>src/lib/api.ts" --> B[Python Backend Server<br><b>backend/server.py</b>]
    end

    subgraph "Core Logic (rag_system)"
        B -- "Routes to -->" C["Agent<br><b>rag_system/agent/loop.py</b>"]
        C -- "Uses -->" D["Retrieval Pipeline<br><b>rag_system/pipelines/retrieval_pipeline.py</b>"]
        C -- "Uses -->" E["Query Decomposer<br><b>rag_system/retrieval/query_transformer.py</b>"]
        C -- "Uses -->" F["Verifier<br><b>rag_system/agent/verifier.py</b>"]

        B -- "Triggers Indexing -->" G["Indexing Pipeline<br><b>rag_system/pipelines/indexing_pipeline.py</b>"]

        D -- "Uses -->" H["Retrievers<br><b>rag_system/retrieval/retrievers.py</b>"]
        D -- "Uses -->" I["Rerankers<br><b>rag_system/rerankers/reranker.py</b>"]
    end

    subgraph "AI Models Layer"
        J[Ollama Server<br>LLM Inference]
        K[HuggingFace Models<br>Embeddings/Reranking]
        C -- "Calls for Triage/Generation -->" J
        D -- "Calls for Synthesis -->" J
        G -- "Calls for Embeddings -->" K
        H -- "Calls for Embeddings -->" K
        I -- "Calls for Reranking -->" K
    end

    subgraph "Data Storage Layer"
        L[SQLite DB<br><b>backend/chat_data.db</b>]
        M[LanceDB<br><b>./lancedb</b>]
        N[File System<br><b>./index_store</b>]

        B -- "Manages Sessions/Metadata -->" L
        G -- "Writes Embeddings -->" M
        H -- "Reads Embeddings -->" M
        G -- "Writes BM25/Overviews -->" N
        H -- "Reads BM25 Index -->" N
    end
```

## 2. リクエストのライフサイクル

### 2.1 チャットリクエスト (RAG Query)

1.  **フロントエンド (`src/app/page.tsx`)**: ユーザーがメッセージを送信すると、`src/lib/api.ts` を介してバックエンドにHTTPリクエストが送られます。
2.  **バックエンド (`backend/server.py`)**: リクエストを受け取り、CORSヘッダーを付与した後、リクエストの内容に応じて `rag_system` の適切な機能を呼び出します。チャットリクエストの場合、`Agent` のインスタンスを呼び出します。
3.  **エージェント (`rag_system/agent/loop.py`)**:
    *   **Triage (仕分け)**: まず、受け取ったクエリが「ドキュメントに関する質問（RAG Query）」か「一般的な質問（Direct Answer）」かを判断します。
    *   **Query Decomposition (クエリ分解)**: 複雑なクエリは、より単純ないくつかのサブクエリに分解されることがあります (`query_transformer.py`)。
    *   **Retrieval Pipeline 呼び出し**: RAG Queryと判断された場合、`retrieval_pipeline.py` を呼び出して、関連ドキュメントの検索と回答生成プロセスを開始します。
4.  **検索パイプライン (`rag_system/pipelines/retrieval_pipeline.py`)**:
    *   **Retrievers (`retrievers.py`)**: LanceDBからベクトル検索を行ったり、BM25インデックスからキーワード検索を行ったりして、関連するドキュメントチャンクを取得します。
    *   **Rerankers (`reranker.py`)**: 取得したチャンクを、クエリとの関連性がより高い順に並べ替えます（リランキング）。
    *   **Answer Synthesis**: 整えられたコンテキスト（ドキュメントチャンク）と元のクエリをOllamaに渡し、最終的な回答を生成します。
5.  **レスポンス**: 生成された回答は、逆の経路をたどってフロントエンドに返され、ユーザーの画面に表示されます。

### 2.2 インデックス作成リクエスト

1.  **フロントエンド**: ユーザーがファイルをアップロードし、インデックス作成を開始します。
2.  **バックエンド (`backend/server.py`)**: ファイルを受け取り、インデックス作成タスクをトリガーします。このリクエストは `indexing_pipeline.py` に渡されます。
3.  **インデックス作成パイプライン (`rag_system/pipelines/indexing_pipeline.py`)**:
    *   **Document Conversion**: アップロードされたPDFなどのファイルをテキストに変換します。
    *   **Chunking**: テキストを小さなチャンクに分割します。
    *   **Embedding**: 各チャンクをHuggingFaceのモデルを使ってベクトル化（Embedding）します。
    *   **Storage**:
        *   生成されたベクトルは **LanceDB (`./lancedb`)** に保存されます。
        *   キーワード検索のためのBM25インデックスや、ルーティングのためのドキュメント概要が **ファイルシステム (`./index_store`)** に保存されます。
        *   インデックスに関するメタデータ（名前など）は **SQLite (`backend/chat_data.db`)** に保存されます。

## 3. 主要コンポーネントの役割

*   **`backend/server.py`**: システム全体のエントリーポイントとなるAPIサーバー。セッション管理、リクエストのルーティング、DB（SQLite）との基本的なやり取りを担当します。
*   **`rag_system/agent/loop.py`**: RAGロジックの中枢。ユーザーの意図を解釈し、RAGパイプライン、ダイレクトなLLMコール、あるいは将来的なグラフ検索など、最適な処理経路に振り分ける頭脳の役割を果たします。
*   **`rag_system/pipelines/*.py`**: `indexing` と `retrieval` という、明確に分離された2つの主要なワークフローを実装します。データの流れを制御するパイプラインです。
*   **`rag_system/retrieval/*.py`**: 検索に関連するロジック（Retriever、Query Transformerなど）を格納します。
*   **`rag_system/rerankers/*.py`**: 検索結果の精度を向上させるためのリランキングロジックを格納します。
*   **データーストレージ**:
    *   **SQLite**: 軽量で高速なトランザクションが求められるセッション情報やメッセージ履歴、インデックスのメタデータを管理します。
    *   **LanceDB**: 大量のベクトルデータを効率的に保存・検索するための専用ベクトルデータベースです。
    *   **File System**: BM25インデックスなど、LanceDBには不向きな、あるいは補完的なデータを格納します。
