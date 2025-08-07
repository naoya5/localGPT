# 詳細APIリファレンス (用例付き)

このドキュメントは、LocalGPTのバックエンドAPI（ポート`8000`）について、具体的な`curl`コマンドとJSONペイロードの例を交えて解説します。APIを直接利用して独自のクライアントやインテグレーションを構築する開発者を対象としています。

---

## ワークフロー1: RAGチャット (ドキュメント検索)

ドキュメントをアップロードし、その内容についてチャットを行うための最も一般的なワークフローです。

### ステップ1: インデックスの作成

まず、ドキュメントを格納するための「インデックス」というコレクションを作成します。

*   **エンドポイント**: `POST /indexes`
*   **説明**: 新しいインデックスのメタデータレコードを作成します。この時点ではまだ空の状態です。

**`curl`コマンド例:**
```bash
curl -X POST http://localhost:8000/indexes \
-H "Content-Type: application/json" \
-d '{
  "name": "Research Papers Q3",
  "description": "Collection of AI research papers for the third quarter."
}'
```

**リクエストボディ:**
```json
{
  "name": "Research Papers Q3",
  "description": "Collection of AI research papers for the third quarter."
}
```

**成功時のレスポンス (201 Created):**
```json
{
  "index_id": "a1b2c3d4-e5f6-7890-1234-567890abcdef"
}
```

### ステップ2: ドキュメントのアップロード

作成したインデックスに、分析したいドキュメントファイルをアップロードします。

*   **エンドポイント**: `POST /indexes/{id}/upload`
*   **説明**: `multipart/form-data`形式でファイルをアップロードします。

**`curl`コマンド例:**
```bash
# {index_id}はステップ1で返されたIDに置き換えてください
curl -X POST http://localhost:8000/indexes/a1b2c3d4-e5f6-7890-1234-567890abcdef/upload \
-F "files=@/path/to/your/document1.pdf" \
-F "files=@/path/to/your/document2.pdf"
```

**成功時のレスポンス (200 OK):**
```json
{
  "message": "Uploaded 2 files",
  "uploaded_files": [
    {
      "filename": "document1.pdf",
      "stored_path": "/app/shared_uploads/..."
    },
    {
      "filename": "document2.pdf",
      "stored_path": "/app/shared_uploads/..."
    }
  ]
}
```

### ステップ3: インデックスの構築

アップロードされたドキュメントを処理し、検索可能なベクトルインデックスを構築します。これは計算負荷の高い操作です。

*   **エンドポイント**: `POST /indexes/{id}/build`
*   **説明**: バックエンドサーバーがRAG API（ポート`8001`）にインデックス構築を依頼します。

**`curl`コマンド例:**
```bash
# {index_id}はステップ1で返されたIDに置き換えてください
curl -X POST http://localhost:8000/indexes/a1b2c3d4-e5f6-7890-1234-567890abcdef/build
```

**成功時のレスポンス (200 OK):**
```json
{
  "response": {
    "message": "Indexing process completed successfully.",
    "indexed_files": [
      "/app/shared_uploads/..."
    ],
    "table_name": "text_pages_a1b2c3d4-e5f6-7890-1234-567890abcdef"
  },
  "chunk_size": 512,
  "chunk_overlap": 64,
  "retrieval_mode": "hybrid",
  "window_size": 2,
  "enable_enrich": true,
  "latechunk": false,
  "docling_chunk": false
}
```

### ステップ4: チャットセッションの作成

次に、チャットの会話履歴を管理するためのセッションを作成します。

*   **エンドポイント**: `POST /sessions`
*   **説明**: 新しいチャットセッションを作成します。

**`curl`コマンド例:**
```bash
curl -X POST http://localhost:8000/sessions \
-H "Content-Type: application/json" \
-d '{}'
```

**成功時のレスポンス (201 Created):**
```json
{
  "session": {
    "id": "fedcba98-7654-3210-fedc-ba9876543210",
    "title": "New Chat",
    "created_at": "2025-08-06T22:00:00.000Z",
    "updated_at": "2025-08-06T22:00:00.000Z",
    "model_used": "llama3.2:latest",
    "message_count": 0
  },
  "session_id": "fedcba98-7654-3210-fedc-ba9876543210"
}
```

### ステップ5: インデックスとセッションの関連付け

どのインデックスを検索対象とするかをセッションに教えるために、両者をリンクします。

*   **エンドポイント**: `POST /sessions/{session_id}/indexes/{index_id}`
*   **説明**: 特定のセッションで、特定のインデックスを検索対象として設定します。

**`curl`コマンド例:**
```bash
# {session_id}と{index_id}を適切なIDに置き換えてください
curl -X POST http://localhost:8000/sessions/fedcba98-7654-3210-fedc-ba9876543210/indexes/a1b2c3d4-e5f6-7890-1234-567890abcdef
```

**成功時のレスポンス (200 OK):**
```json
{
  "message": "Index linked to session"
}
```

### ステップ6: メッセージの送信

準備が整ったので、セッション内でメッセージを送信してドキュメントの内容について質問します。

*   **エンドポイント**: `POST /sessions/{id}/messages`
*   **説明**: メッセージを送信すると、バックエンドはスマートルーティングを実行し、この場合はRAG APIを呼び出して回答を生成します。

**`curl`コマンド例:**
```bash
# {session_id}を適切なIDに置き換えてください
curl -X POST http://localhost:8000/sessions/fedcba98-7654-3210-fedc-ba9876543210/messages \
-H "Content-Type: application/json" \
-d '{
  "message": "What are the key findings of document1.pdf regarding performance?"
}'
```

**成功時のレスポンス (200 OK):**
```json
{
  "response": "The key findings indicate a 15% improvement in performance when using the new algorithm, as detailed in section 4.2 of the document.",
  "session": {
    "id": "fedcba98-7654-3210-fedc-ba9876543210",
    "title": "Performance findings in document1.pdf",
    "created_at": "2025-08-06T22:00:00.000Z",
    "updated_at": "2025-08-06T22:01:00.000Z",
    "model_used": "llama3.2:latest",
    "message_count": 2
  },
  "source_documents": [
    {
      "chunk_id": "...",
      "text": "Section 4.2: The new algorithm demonstrates a significant performance increase, measured at 15% improvement over the baseline...",
      "score": 0.89,
      "document_id": "...",
      "metadata": { ... }
    }
  ],
  "used_rag": true
}
```

---

## ワークフロー2: ダイレクトLLMチャット

インデックスを使わず、単純にLLMと会話したい場合のワークフローです。

1.  **セッションを作成します** (ワークフロー1のステップ4と同じ)。
2.  作成したセッションIDを使って、**メッセージを送信します** (ワークフロー1のステップ6と同じ)。

この際、バックエンドのスマートルーティング機能が、セッションにインデックスがリンクされていないこと、あるいはクエリの内容が一般的であることから、RAG APIを介さずに直接Ollamaを呼び出し、高速に応答します。
