https://www.skills.google/focuses/117532?catalog_rank=%7B%22rank%22%3A1%2C%22num_filters%22%3A0%2C%22has_search%22%3Atrue%7D&locale=ja&parent=catalog

# BigQuery でエンベディング・ベクトル検索・RAG を実装する

## 概要

Coffee-on-Wheels に寄せられた顧客レビューを使い、BigQuery と Gemini で検索拡張生成（RAG）を実装するハンズオンラボです。Gemini に質問する際に、関連する顧客レビューも渡すことで、実際のフィードバックに基づいた回答の生成を目指します。

1. **エンベディングを生成する** — レビューの意味を数値ベクトルで表現する。
2. **ベクトル検索を行う** — 検索語もベクトルに変換し、意味が近いレビューを取得する。
3. **回答を生成する** — 取得したレビューをプロンプトに含めて Gemini に要約させる。

## 前提条件とラボの開始

- BigQuery と SQL の基本操作に習熟していること。
- ラボは開始するとタイマーが動き、一時停止できません。
- Chrome のシークレットウィンドウを使い、ラボが発行した一時アカウントでログインします。ユーザー名とパスワードは **[ラボの設定とアクセス]** パネルで確認できます。
- 初回ログイン時は利用規約に同意して進み、復元オプション、2 要素認証、無料トライアルの設定はスキップします。

## タスク 1｜ソース接続を作成し、IAM 権限を付与する

### ソース接続を作成する

1. Google Cloud コンソールで **BigQuery → エクスプローラ → ［+ 追加］→ ［外部データソースへの接続］** を開きます。
    - **［+ 追加］** が見つからない場合は、**［+ データを追加］** から `Agent Platform` を検索し、**［Agent Platform → BigQuery フェデレーション］** を選びます。
2. 接続タイプで **［Agent Platform リモートモデル、リモート関数、Lakehouse、Spanner（クラウド リソース）］** を選びます。
3. 接続 ID に `embedding_conn` を入力し、**［接続を作成］** をクリックします。
4. **［接続に移動］** をクリックし、**サービス アカウント ID** をコピーします。

### IAM 権限を付与する

1. **［IAM と管理］→［IAM］→［アクセス権を付与］** を開きます。
2. **［新しいプリンシパル］** にコピーしたサービス アカウント ID を貼り付け、以下のロールを追加して保存します。
    - BigQuery データオーナー
    - Agent Platform ユーザー
3. **［API とサービス］→［+ API とサービスを有効にする］** から **Agent Platform API** を検索して有効にします。
4. ラボ画面で **［進行状況を確認］** をクリックします。

## タスク 2｜エンベディングを生成する

BigQuery のエクスプローラで、プロジェクト横のメニューから **［データセットを作成］** を選びます。データセット ID は `CustomerReview` とし、ほかの設定はデフォルトのまま作成します。

### エンベディングモデルに接続する

```
CREATE OR REPLACE MODEL `CustomerReview.Embeddings`
REMOTE WITH CONNECTION `us.embedding_conn`
OPTIONS (ENDPOINT = 'gemini-embedding-2');
```

### 顧客レビューの CSV を読み込む

```
LOAD DATA OVERWRITE CustomerReview.customer_reviews
(
    customer_review_id INT64,
    customer_id INT64,
    location_id INT64,
    review_datetime DATETIME,
    review_text STRING,
    social_media_source STRING,
    social_media_handle STRING
)
FROM FILES (
    format = 'CSV',
    uris = ['gs://spls/gsp1249/customer_reviews.csv']
);
```

!名称未設定.png

### レビューをベクトルに変換して保存する

`review_text` を `content` としてモデルに渡し、生成結果を `customer_reviews_embedded` テーブルに保存します。

```
CREATE OR REPLACE TABLE `CustomerReview.customer_reviews_embedded` AS
SELECT *
FROM ML.GENERATE_EMBEDDING(
    MODEL `CustomerReview.Embeddings`,
    (SELECT review_text AS content FROM `CustomerReview.customer_reviews`)
);
```

必要に応じて **［テーブルに移動］** からスキーマとプレビューを開きます。エンベディングは浮動小数点数の配列として確認できます。ラボ画面で **［進行状況を確認］** をクリックします。

!名称未設定2.png

## タスク 3｜ベクトル検索で関連するレビューを取得する

### ベクトルインデックスを作成する（任意）

ラボの説明では、今回のように 5,000 行未満のデータセットではインデックスの作成を省略できます。以下は大規模データセットを想定した作成例です。

```
CREATE OR REPLACE VECTOR INDEX `CustomerReview.reviews_index`
ON `CustomerReview.customer_reviews_embedded`(ml_generate_embedding_result)
OPTIONS (distance_type = 'COSINE', index_type = 'IVF');
```

### `service` に関連するレビューを 5 件取得する

レビューに使ったものと同じモデルで `service` をベクトルに変換します。`VECTOR_SEARCH` で類似するレビューを検索し、結果を `vector_search_result` に保存します。

```
CREATE OR REPLACE TABLE `CustomerReview.vector_search_result` AS
SELECT
    query.query,
    base.content
FROM
    VECTOR_SEARCH(
        TABLE `CustomerReview.customer_reviews_embedded`,
        'ml_generate_embedding_result',
        (
            SELECT
                ml_generate_embedding_result,
                content AS query
            FROM
                ML.GENERATE_EMBEDDING(
                    MODEL `CustomerReview.Embeddings`,
                    (SELECT 'service' AS content)
                )
        },
        top_k => 5,
        options => '{"fraction_lists_to_search": 0.01}'
    );
```

必要に応じてテーブルをプレビューし、ラボ画面で **［進行状況を確認］** をクリックします。

## タスク 4｜検索結果を使って Gemini の回答を生成する

### Gemini モデルに接続する

```
CREATE OR REPLACE MODEL `CustomerReview.Gemini`
REMOTE WITH CONNECTION `us.embedding_conn`
OPTIONS (ENDPOINT = 'gemini-3.8-flash');
```

### 検索したレビューをプロンプトに含める

`STRING_AGG` でレビュー本文を連結し、「顧客は私たちのサービスをどう思っているか、要約してください」という指示に続けて Gemini に渡します。

```
SELECT
    ml_generate_text_llm_result AS generated
FROM
    ML.GENERATE_TEXT(
        MODEL `CustomerReview.Gemini`,
        (
            SELECT
                CONCAT(
                    'Summarize what customers think about our services',
                    STRING_AGG(FORMAT('review text: %s', base.content), ',\n')
                ) AS prompt
            FROM
                `CustomerReview.vector_search_result` AS base
        ),
        STRUCT(
            0.4 AS temperature,
            300 AS max_output_tokens,
            0.5 AS top_p,
            5 AS top_k,
            TRUE AS flatten_json_output
        )
    );
```

クエリエディタ下部の **［クエリ結果］** で、`generated` 列に表示される要約を確認します。

## 発展課題

1. **RAG の有無で回答を比較する**同じ質問と生成設定を使い、レビューを渡す場合と渡さない場合の回答をコードで比較します。元のレビューと照らし合わせ、回答の主張に根拠があるか、主要な意見が反映されているかを確認します。
2. **ベクトル検索と回答生成を 1 クエリにまとめる**`vector_search_result` テーブルへの保存を省き、`VECTOR_SEARCH` の結果を CTE などで `ML.GENERATE_TEXT` に渡せるか試します。

SQL とモデル名は提示されたラボ資料の表記を維持しました。発展課題の `RAN` は文脈に沿って `RAG` に統一しています。

## **エンベディング（Embedding）**

**文章や画像などのデータを、その意味や特徴を表現する数値のベクトルに変換すること**です。日本語では「埋め込み」と呼ばれます。

ポイントは、**意味が似ているデータほど、ベクトル空間上で近い位置に配置される**ことです。

!image.png

| 単語 | ベクトル（説明用の仮の値） |
| --- | --- |
| 犬 | `[0.91, 0.82, 0.12]` |
| 猫 | `[0.89, 0.85, 0.15]` |
| 自動車 | `[0.12, 0.23, 0.94]` |

## **なぜエンベディングが必要なのか？**

従来のキーワード検索では難しかった、**意味に基づく検索（セマンティック検索）**ができるためです。

例えば、社内FAQを検索するケースを考えます。

**検索ワード：**「パスワードを忘れた」

| 登録されているFAQ | キーワード検索※ | ベクトル検索 |
| --- | --- | --- |
| パスワードを忘れた場合 | ○ | ○ |
| ログインできない場合の対処法 | × | ○ |
| 認証情報の再設定方法 | × | ○ |
| 経費精算の方法 | × | × |

※検索語の文字列一致を前提とした単純な検索の場合。

エンベディングを使うことで、同じ単語が含まれていなくても、意味的に関連する文章を取得できるようになります。