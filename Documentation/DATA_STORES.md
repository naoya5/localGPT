# データストレージ解説

LocalGPTは、目的の異なる2つのデータベースを使い分けることで、効率的なデータ管理と高性能な検索を両立しています。

*   **SQLite**: セッションやインデックスのメタデータなど、関係性が重要な構造化データを管理します。
*   **LanceDB**: ドキュメントチャンクのベクトル（埋め込み）など、大量の非構造化データを格納し、高速なベクトル検索を実行します。

## 1. SQLite - メタデータと関係性の管理

`backend/chat_data.db`に格納されているSQLiteデータベースは、アプリケーションの「背骨」として機能します。軽量なサーバーレスデータベースであり、セッション、メッセージ、インデックス、そしてそれらの間の複雑な関係性を管理するのに適しています。

### 1.1 スキーマの概要

データベースの主要なテーブルとその関係は以下の通りです。

```mermaid
erDiagram
    sessions {
        TEXT id PK
        TEXT title
        TEXT created_at
        TEXT updated_at
        TEXT model_used
        INTEGER message_count
    }

    messages {
        TEXT id PK
        TEXT session_id FK
        TEXT content
        TEXT sender
        TEXT timestamp
    }

    indexes {
        TEXT id PK
        TEXT name
        TEXT description
        TEXT metadata
    }

    index_documents {
        INTEGER id PK
        TEXT index_id FK
        TEXT original_filename
        TEXT stored_path
    }

    session_indexes {
        INTEGER id PK
        TEXT session_id FK
        TEXT index_id FK
    }

    sessions ||--o{ messages : "has"
    sessions ||--|{ session_indexes : "is linked to"
    indexes ||--|{ session_indexes : "is linked by"
    indexes ||--o{ index_documents : "contains"
```

### 1.2 テーブル詳細

*   **`sessions`**:
    *   **目的**: 個々のチャットセッションを管理します。
    *   **主要カラム**:
        *   `id`: セッションの一意なID (PK)。
        *   `title`: チャットのタイトル。
        *   `model_used`: このセッションで使用されているLLM。

*   **`messages`**:
    *   **目的**: 全てのユーザーとアシスタントの発言を保存します。
    *   **主要カラム**:
        *   `session_id`: どのセッションに属するかを示す外部キー (FK)。
        *   `content`: メッセージのテキスト内容。
        *   `sender`: 送信者が`user`か`assistant`かを示します。

*   **`indexes`**:
    *   **目的**: ドキュメントの集合体である「インデックス」のマスターテーブル。
    *   **主要カラム**:
        *   `id`: インデックスの一意なID (PK)。
        *   `name`: ユーザーが付けたインデックス名。
        *   `metadata`: インデックス作成時の設定（チャンクサイズ、使用モデルなど）をJSON形式で保存する重要なフィールド。

*   **`index_documents`**:
    *   **目的**: どのインデックスにどのファイルが含まれているかを記録します。
    *   **主要カラム**:
        *   `index_id`: どのインデックスに属するかを示すFK。
        *   `original_filename`: ユーザーがアップロードした際の元のファイル名。
        *   `stored_path`: サーバー上に保存されているファイルの一意なパス。

*   **`session_indexes`**:
    *   **目的**: **セッションとインデックスを関連付ける**ための重要な中間テーブル。
    *   **役割**: このテーブルのレコードにより、特定のチャットセッションでどのドキュメントコレクション（インデックス）を検索対象とするかが決まります。

**特筆事項**: スキーマでは`ON DELETE CASCADE`が設定されており、例えば`sessions`テーブルからあるセッションが削除されると、そのセッションに紐づく`messages`や`session_indexes`のレコードも自動的に削除され、データの整合性が保たれます。

## 2. LanceDB - ベクトル検索エンジン

`./lancedb`ディレクトリに格納されているLanceDBは、高性能なベクトル検索に特化したデータベースです。その主な役割は、ドキュメントから生成された大量の高次元ベクトル（埋め込み）を効率的に保存し、クエリベクトルとの類似度が高いものを高速に見つけ出すことです。

### 2.1 動的なスキーマ

LanceDBのテーブルスキーマは、`rag_system/pipelines/indexing_pipeline.py`によって、インデックス作成時に動的に定義されます。テーブル名は通常、SQLiteの`indexes`テーブルのIDを使い、`text_pages_{index_id}`のように命名され、インデックスごとにデータが分離されます。

典型的なテーブルのカラム構成は以下の通りです。

*   **`vector`**:
    *   **目的**: チャンクテキストの数値表現である埋め込みベクトル。これがベクトル検索の対象となります。
    *   **型**: 高次元の浮動小数点数配列。
*   **`text`**:
    *   **目的**: ドキュメントチャンクの生のテキスト。回答生成時のコンテキストとして利用されます。
    *   **型**: 文字列。
*   **`chunk_id`**:
    *   **目的**: 各チャンクの一意な識別子。
    *   **型**: 文字列。
*   **`document_id`**:
    *   **目的**: チャンクがどのソースドキュメントに由来するかを示すID。
    *   **型**: 文字列。
*   **`metadata`**:
    *   **目的**: ページ番号など、チャンクに関する追加情報をJSON形式で格納します。
    *   **型**: 文字列 (JSON)。
