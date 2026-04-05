# AI指摘コード（数学）仕様書

> **対象ファイル:** `AI指摘コード（数学）2_10_のコピー.ipynb`  
> **実行環境:** Google Colab  
> **作成日:** 2026-04-05

---

## 目次

1. [システム概要](#1-システム概要)
2. [処理フロー全体図](#2-処理フロー全体図)
3. [クラス定義・設定](#3-クラス定義設定)
4. [データ取り込み処理](#4-データ取り込み処理)
5. [前処理](#5-前処理)
6. [AI処理](#6-ai処理)
7. [後処理・出力整合](#7-後処理出力整合)
8. [AI指摘統合・重複除去フェーズ](#8-ai指摘統合重複除去フェーズ)
9. [インタラクティブUI（最終プレビュー）](#9-インタラクティブui最終プレビュー)
10. [実行手順](#10-実行手順)
11. [ファイル一覧](#11-ファイル一覧)
12. [データ構造定義](#12-データ構造定義)

---

## 1. システム概要

本システムは、**数学の模試問題・解答解説に対して、AIが自動的に不備・誤植を指摘する**ためのパイプラインです。

Google スプレッドシートから問題テキストとプロンプト設定を読み込み、OpenAI API（GPT-4o等）を用いて各大問・小問ごとに指摘を生成。結果をJSONおよびDataFrameとして保存し、インタラクティブなHTMLビューで確認・再実行できます。

### 主な機能

| 機能 | 説明 |
|------|------|
| スプレッドシート取り込み | 構造化テキスト・プロンプト設定をGoogleスプシからCSV経由でJSON化 |
| 大問展開 | テンプレートを大問数分に増殖（MajQnum: "n" → 1〜N） |
| テキスト埋め込み | 問題テキストをプロンプトテンプレートに埋め込み |
| AI並列実行 | asyncio + Semaphoreによる最大300並列でのAPI呼び出し |
| LaTeX変換 | AI出力中のLaTeX数式を可読テキストに変換 |
| 出力統合 | AI出力を整形しDataFrameに集約 |
| インタラクティブUI | タスク別に結果を確認・プロンプト編集・再実行できるHTMLビュー |

---

## 2. 処理フロー全体図

### 全体の流れ

```
[Google スプレッドシート]
        │
        │ ① スプシ取り込み (import_main)
        ▼
[structured.json]        [prompt_system.json]
[prompt_template.json]   [prompt_task.json]
[embed_textID.json]      ※現在未使用
        │
        │ ② 大問分複製 (generate_expanded_json)
        ▼
[prompt_template_expanded.json]
        │
        │ ③ テキスト埋め込み (merge_text_into_template_as_dict)
        ▼
[final_prompts.json]  ← AI実行の入力
        │
        │ ④ AI並列実行 (PromptExecutor.execute_task)
        ▼
[AIoutput_task{n}.json]
        │
        │ ⑤ LaTeX変換 (process_ai_output_files)
        │
        │ ⑥ 出力整形 (process_ai_outputs)
        ▼
[FormattedOutput_task{n}.json]
        │
        │ ⑦ データ結合 (generate_merged_dataframe)
        ▼
[df_result (pandas DataFrame)]
        │
        │ ⑧ HTMLプレビュー/インタラクティブUI
        ▼
[ブラウザ上のUI表示]
```

---

### `prompt_template.json` の構造と変化

> 💡 **コンセプト:**  
> `prompt_template.json` は処理が進むにつれて**情報が追記されていく**構造を持つ。  
> `MajQnum` の仮置きが実値に展開され、その後 `content` に問題テキストが充填される。

```
【取り込み直後】prompt_template.json
┌────────────────────────────────────────┐
│ ID.MajQnum: "n"       (仮置き)              │
│ content:    ""        (空)                 │
└┬───────────────────────────────────────┘
 │
 │ ② generate_expanded_json(大問数N)
 ▼
【大問展開後】prompt_template_expanded.json
┌────────────────────────────────────────┐
│ ID.MajQnum: 1         (辺値に展開)          │
│ ID.MajQnum: 2         (辺値に展開; N個複製される)│
│ ...                                        │
│ content:    ""        (まだ空)              │
└┬───────────────────────────────────────┘
 │
 │ ③ merge_text_into_template_as_dict
 ▼
【テキスト埋め込み後】final_prompts.json          ← AI実行の入力
┌────────────────────────────────────────┐
│ ID.MajQnum: 1, 2, ...                      │
│ content: {                                 │
│   "minrQnum:0": "問題文テキスト...",          │
│   "minrQnum:1": "設問(1)テキスト...",        │
│   ...                                      │
│ }                                          │
└────────────────────────────────────────┘
```

#### ① 取り込み直後: `prompt_template.json`（MajQnum="n"、content 空）

```json
[
  {
    "ID": {
      "taskID": 1,
      "prompt": 1,
      "MajQnum": "n"        // ← 大問番号はまだ仳置き
    },
    "documents": {
      "target_document": {
        "embedpath": {
          "file": "問題用紙",
          "tag1": "問題文",
          "MajQnum": "n"    // ← 同じく仳置き
        },
        "content": ""       // ← 問題テキストはまだ空
      },
      "reference_documents": [
        {
          "embedpath": {
            "file": "問題用紙",
            "tag1": "設問",
            "MajQnum": "n"
          },
          "content": ""     // ← まだ空
        }
      ]
    },
    "task_instruction": {
      "task": "文章の誤植",
      "procedure": {
        "target": { "file": "問題用紙", "tag": "問題文" },
        "instruction": "`target_document`に対して、「文章の誤植」に関する指摘をしてください。"
      },
      "notes": null
    }
  },
  {
    "ID": { "taskID": 1, "prompt": 2, "MajQnum": "n" },
    // 以降、promptID・promptが異なる同構造が続く
    ...
  }
]
```

#### ② 大問分複製後: `prompt_template_expanded.json`（MajQnum=実数値、content 空のまま）

```json
[
  {
    "ID": { "taskID": 1, "prompt": 1, "MajQnum": 1 }, // ← "n" → 1
    "documents": {
      "target_document": {
        "embedpath": { "file": "問題用紙", "tag1": "問題文", "MajQnum": 1 },
        "content": ""   // ← まだ空
      },
      ...
    },
    "task_instruction": { ... } // ← 変化なし
  },
  {
    "ID": { "taskID": 1, "prompt": 1, "MajQnum": 2 }, // ← "n" → 2（複製）
    ...
  },
  // 以下、大問数N分まで複製される
  ...
]
```

> **例:** テンプレート78件 × 大問数5 = **390件**に展開

#### ③ テキスト埋め込み後: `final_prompts.json`（contentに問題テキストが入る）

スクリーンショットの実際の構造：

```json
[
  {
    "ID": { "taskID": 1, "prompt": 1, "MajQnum": 2 },
    "documents": {
      "target_document": {
        "embedpath": { "file": "問題用紙", "tag1": "問題文", "MajQnum": 2 },
        "content": {
          "minrQnum:0": "2（60点）$n$を正の整数とし、1 個のさいころを投げる試行をくり返すことを考える。$n$ 回目にさいころを投げたとき、$n$ 回の試行で出た $n$ 個の目すべての積を $X_{n}$、$n$ 個の目のうち奇数の目す..."
        }
      },
      "reference_documents": [
        {
          "embedpath": { "file": "問題用紙", "tag1": "設問", "MajQnum": 2 },
          "content": {
            "minrQnum:1": "（1）$X_{n}$ が 3 の倍数ではない確率を求めよ。",
            "minrQnum:2": "（2）$X_{n}$ が 3 の倍数ではなく $Y_{n}$ も 3 の倍数ではない確率 $p_{n}$ と、$X_{n}$ は 3 の倍数ではないが $Y_{n}$ は 3 の倍数である確率 $q_{n}$ を求めよ。",
            "minrQnum:3": "（3）$n \\geq 2$ とする。$1 \\leq i \\leq n-1$ のときは $X_{i}$ と $Y_{i}$ が同時に 3 の倍数となること はないが、$X_{n}$ と $Y_{n}$ は両方が 3 の倍数であるような確率を求めよ。"
          }
        }
      ]
    },
    "task_instruction": {
      "task": "文章の誤植",
      "procedure": {
        "target": { "file": "問題用紙", "tag": "問題文" },
        "instruction": "`target_document`に対して、「文章の誤植」に関する指摘をしてください。"
      },
      "notes": null
    }
  }
]
```

> `content` は `structured.json` から `(file, tag1, MajQnum)` をキーに検索してマッチした行を
> `{ "minrQnum:0": "...", "minrQnum:1": "..." }` の辞書形式で埋め込む。

---

#### ⚠️ `final_prompts.json` に含まれない情報：システム/タスクプロンプト

`final_prompts.json` の時点では、**AIへの実際の指示（システムプロンプト・タスクプロンプト）はまだ埋め込まれていない**。

| 情報 | ファイル | `final_prompts.json` に含まれるか |
|------|---------|----------------------------------|
| 問題テキスト（`content`） | `structured.json` | ✅ 含まれる |
| 個別作業指示（`task_instruction`） | `prompt_template.json` | ✅ 含まれる |
| 役割定義・基本ガイドライン | `prompt_system.json` | ❌ **含まれない** |
| タスク定義・チェック指示 | `prompt_task.json` | ❌ **含まれない** |

**プロンプト本体が合流するタイミング：**

```
final_prompts.json（問題テキスト + 個別作業指示）
     ＋
prompt_system.json（システムプロンプト）    ┐
     ＋                                    ├→ _format_messages() 内で
prompt_task.json（タスクプロンプト）        ┘   API呼び出し直前に合流
     ↓
  SystemMessage / HumanMessage として構築
     ↓
  OpenAI API へ送信
```

`PromptExecutor._format_messages(data)` の中で初めて3つの情報が結合され、
LangChainのメッセージリスト（SystemMessage + HumanMessage）が構築される。
詳細は [6.1節 `_format_messages`](#61-promptexecutor-クラス) を参照。

---


## 3. クラス定義・設定

### 3.1 `Config` クラス

システム全体の設定を静的クラス変数として一元管理するクラス。

```python
class Config:
```

| 属性名 | 型 | デフォルト値 | 説明 |
|--------|-----|-------------|------|
| `OPENAI_API_KEY` | str | sk-proj-... | OpenAI APIキー |
| `OPENAI_MODEL` | str | "gpt-4o" | 使用モデル |
| `OPENAI_TEMPERATURE` | float | 0.7 | 生成温度 |
| `OPENAI_N_RESPONSES` | int | 1 | レスポンス数 |
| `TIMESTAMP` | str | 現在日時 | 出力ファイル名用タイムスタンプ |
| `FINAL_PROMPT_FILE` | str | "final_prompts.json" | AI実行入力ファイル名 |
| `MAX_CONCURRENT_REQUESTS` | int | 300 | 最大並列API呼び出し数 |
| `SUBJECT` | str | "数学" | 対象科目 |
| `EXAM_TYPE` | str | "共通テスト" | 試験種 |
| `NUM_MAJOR_QUESTIONS` | int | 5 | 大問数 |
| `MAX_LENGTH` | int | 80 | テキスト最大長 |
| `PROMPT_SHEET_ID` | str | '' | プロンプトスプシID |
| `STRUCTURED_TEXT_ID` | str | '' | 構造化テキストスプシID |
| `GID_STRUCTURED` | str | '0' | 構造化テキストのシートGID |
| `GID_SYSTEM` | str | '835639545' | システムプロンプトのGID |
| `GID_TASK` | str | '0' | タスクプロンプトのGID |
| `GID_TEMPLATE` | str | '603188344' | プロンプトテンプレートのGID |
| `GID_EMBED` | str | '2107754096' | 埋め込みテキストIDのGID |
| `DATA_SOURCES` | dict | {} | update_sourcesで生成 |
| `SELECTED_TASKS` | list | [] | 実行対象タスクID一覧 |
| `OUTPUT_FILENAME` | str | 自動生成 | 出力Excelファイル名 |

#### 主要メソッド

| メソッド名 | 説明 |
|-----------|------|
| `update_sources()` | `DATA_SOURCES`を現在のID設定で再構築する |
| `get_openai_config()` | OpenAI API設定を辞書形式で返す |
| `validate()` | 設定値の妥当性をチェック（APIキー形式、必須IDなど） |

### 3.2 `ConfigurationError` 例外クラス

設定エラー時にraiseされる専用例外クラス。

### 3.3 Pydantic スキーマ（AI出力構造定義）

AI出力をLangChainの構造化出力として定義するモデル群。

#### `Problems`
```python
class Problems(BaseModel):
    description: str  # 不備箇所の原文テキスト（一字一句変えずに抽出）
```

**フィールド制約:**
- 引用符で囲わない
- 重大な不備のみ（ LaTeX・空白・改行の指摘は除外）
- 模試の成立に関わる致命的な誤りのみ

#### `Suggestion`
```python
class Suggestion(BaseModel):
    description: str  # 修正案（「〇〇」と修正する、形式）
```

**フィールド制約:**
- 修正案の文字列は「」で囲む
- 文末は「〜とする」「〜と修正する」「〜と表現を統一する」

#### `Reason`
```python
class Reason(BaseModel):
    description: str  # 指摘の根拠（文末：「〜から」）
```

#### `AIResponseSchema`
```python
class AIResponseSchema(BaseModel):
    minrQnum: int         # 指摘対象の小問番号
    problems: Problems
    suggestion: Suggestion
    reason: Reason
```

#### `AIResponseList`
```python
class AIResponseList(BaseModel):
    responses: List[AIResponseSchema]  # 指摘リスト（空リスト可）
```

### 3.4 PydanticとStructured Outputsによるフォーマット強制の仕組み

Pydanticを用いた構造定義は、単なるバリデーションだけでなく、**AIに指定した形式（型・文末表現など）を確実に守らせる**ための強力な仕組みとして機能している。

#### ① 原理：JSON Schemaへの変換と物理的制約
LangChainの `with_structured_output(AIResponseList)` を使用すると、Pydanticで定義したクラス構造がシステム的に**JSON Schema**（共有のデータ構造定義フォーマット）へ自動変換される。
OpenAIの最新モデル（gpt-4o等）はこのJSON Schemaを受け取ると「Structured Outputs（構造化出力）」という特別機能が働き、AIの内部文章生成プロセスにおいて「この設計図と完全に一致するデータ構造以外は出力できない」ようにシステムレベルで強制ロックされる。これにより、従来のプロンプト指示単体で起きていた「余計な挨拶文字列の混入」や「JSONキー名の書き間違い」を確実に防止できる。

#### ② Field() を用いたピンポイントな指示の注入
各モデルの `Field(description=...)` にプロンプト（例：「文末は『～から』で統一すること」）を記述することで、その内容はJSON Schemaの対象パラメータ（入力欄）専用の「注意事項」としてAIに直接渡される。
これにより、AIは長いシステムプロンプトの中から該当する指示を探すのではなく、「今まさに文章を生成しようとしているこの項目の直近のルール」として認識するため、想定した形式や文末表現の遵守率が飛躍的に向上する。

#### ③ プログラムとしての安全性確保（型保証）
後続のパイプライン処理（DataFrameの結合など）において、「AIの出力には確実に `problems.description` という文字列変数が存在する」という前提で安全にコードを組むことができる。万が一AIが不正なデータを生成しようとした場合でも、Pydanticが受け取り窓口でパースエラーとして即座に弾くため、不正データがシステム深部に流れ込んで処理がクラッシュするのを未然に防ぐことができる。

---

## 4. データ取り込み処理

### 4.1 設定フォーム (`create_config_form`)

Google Colab上にipywidgetsでUIを表示し、以下の設定値をインタラクティブに入力・保存できる。

| ウィジェット | 対応設定 | 種類 |
|-------------|---------|------|
| 科目 | `Config.SUBJECT` | Dropdown（数学/物理/化学/生物/地学） |
| 試験種 | `Config.EXAM_TYPE` | Dropdown + テキスト入力（「その他」選択時） |
| 大問数 | `Config.NUM_MAJOR_QUESTIONS` | Dropdown（1〜10） |
| 構造化テキストID | `Config.STRUCTURED_TEXT_ID` | テキスト入力 |
| 構造化テキストGID | `Config.GID_STRUCTURED` | テキスト入力 |
| プロンプトID | `Config.PROMPT_SHEET_ID` | テキスト入力 |
| System GID | `Config.GID_SYSTEM` | テキスト入力 |
| Task GID | `Config.GID_TASK` | テキスト入力 |
| Template GID | `Config.GID_TEMPLATE` | テキスト入力 |
| EmbedID GID | `Config.GID_EMBED` | テキスト入力 |

「設定を反映して保存」ボタン押下時に：
1. 各ウィジェット値を`Config`クラス変数に反映
2. `Config.update_sources()`を呼んで`DATA_SOURCES`を再構築
3. `Config.validate()`でバリデーション実行

### 4.2 `DataProcessor` クラス

スプレッドシートから取得したDataFrameをJSON構造に変換するクラス。

```python
class DataProcessor:
    def __init__(self, max_length):
        self.max_length = max_length
        self.MajQnum_CONST = "n"  # テンプレートではMajQnumを"n"で一旦固定
```

#### ヘルパーメソッド

| メソッド | 説明 |
|---------|------|
| `_to_int(val)` | 値を安全にintへ変換（NaN・空白 → None、"3.0" → 3） |
| `_split_file_tag(text)` | `"File/Tag"` 形式 → `{"file": ..., "tag1": ...}` |
| `_parse_yaml_column(records, target_col)` | レコードの指定列をYAML解析してオブジェクト化 |

#### 処理メソッド

| メソッド | 対象JSON出力 | 説明 |
|---------|------------|------|
| `process_structured_text(df)` | `structured.json` | DataFrameをそのままdict化 |
| `process_system_prompt(df)` | `prompt_system.json` | DataFrameをそのままdict化 |
| `process_task_prompt(df)` | `prompt_task.json` | `prompt`列をYAML解析してオブジェクト化 |
| `process_prompt_template(df)` | `prompt_template.json` | 最も複雑。下記詳細参照 |
| `process_embed_text_id(df)` | `embed_textID.json` | DataFrameをそのままdict化 ※**現在未使用** |

#### `process_prompt_template` 詳細

スプレッドシートの各行から以下の構造を生成する。

**入力カラム:** `taskID`, `promptID`, `名称`, `指摘対象`, `参考1`〜`参考6`, `notes`

**出力JSON構造（1行 → 1オブジェクト）:**

```json
{
  "ID": {
    "taskID": 1,
    "prompt": 2,
    "MajQnum": "n"
  },
  "documents": {
    "target_document": {
      "embedpath": {
        "file": "問題用紙",
        "tag1": "問題文",
        "MajQnum": "n"
      },
      "content": ""
    },
    "reference_documents": [
      {
        "embedpath": {
          "file": "解答解説",
          "tag1": "解答",
          "MajQnum": "n"
        },
        "content": ""
      }
    ]
  },
  "task_instruction": {
    "task": "数式の誤植チェック",
    "procedure": {
      "target": {"file": "問題用紙", "tag": "問題文"},
      "instruction": "`target_document`に対して、「数式の誤植チェック」に関する指摘をしてください。"
    },
    "notes": ""
  }
}
```

> **注意:** `指摘対象`・`参考1〜6`列は `"ファイル名/タグ名"` 形式で入力されており、`_split_file_tag()`でパースされる。

### 4.3 `import_main` 関数

`Config.DATA_SOURCES`を順番にループし、各データソースについて：

1. `https://docs.google.com/spreadsheets/d/{ID}/export?format=csv&gid={GID}` でCSV取得
2. `pd.read_csv(url)` でDataFrameに読み込み
3. `processing_map` から該当する処理関数を呼んでJSON変換
4. `save_json()` でローカルJSONファイルとして保存

**エラー処理:** 取得失敗時はURLとエラー詳細を表示してスキップ（他のデータソース処理は続行）。

---

## 5. 前処理

### 5.1 大問分複製 (`generate_expanded_json`)

`prompt_template.json`（テンプレート）を読み込み、`MajQnum: "n"` を `1〜num_questions` の数値に置き換えた複製を生成する。

**入力:** `prompt_template.json`  
**出力:** `prompt_template_expanded.json`

**処理手順:**
1. `prompt_template.json`を読み込む
2. 各テンプレートオブジェクトに対し `q_num = 1` 〜 `num_questions` でループ
3. `copy.deepcopy()` で独立した複製を作成
4. 以下3箇所の `MajQnum` を `q_num` (整数) に置換:
   - `ID.MajQnum`
   - `documents.target_document.embedpath.MajQnum`
   - `documents.reference_documents[*].embedpath.MajQnum`
5. `prompt_template_expanded.json` に保存

**例:** テンプレート78件 × 大問数5 = 390件に展開

### 5.2 テキスト埋め込み (`merge_text_into_template_as_dict`)

`structured.json`（問題テキスト）の内容を`prompt_template_expanded.json`の`content`フィールドに埋め込む。

**入力:**
- `template_file`: `prompt_template_expanded.json`（展開済みテンプレート）
- `text_source_file`: `structured.json`（問題テキスト）

**出力:** `final_prompts.json`

**処理手順:**

1. **インデックス化:** `structured.json`の各行を `(file, tag1, MajQnum) → [データ行リスト]` の辞書に変換（高速ルックアップのため）

2. **マッチング (`get_dict_content`):**
   - テンプレートの `embedpath` から `(file, tag1, MajQnum)` を取得
   - インデックス辞書から該当データを検索
   - 該当行を `minrQnum:0`, `minrQnum:1`, ... をキーとする辞書として返す

   **例（content辞書）:**
   ```json
   {
     "minrQnum:0": "1（60点）\na, b を定数とし...",
     "minrQnum:1": "（1）b=3 のとき...",
     "minrQnum:2": "（2）任意の実数 b に対して..."
   }
   ```

3. **埋め込み:** テンプレート全体を走査し、`target_document` と `reference_documents` の `content` フィールドを上記辞書で更新

4. **NaN除去 (`clean_nan`):** JSON保存エラー防止のため再帰的にNaN → nullに変換

5. `final_prompts.json`として保存

### 5.3 埋め込み後プレビュー

`final_prompts.json`の内容を`taskID`でグループ化してHTMLテーブル表示する。

各行に `<details>` タグを使ったトグル形式で `target_document`・`reference_documents` のパスと内容が確認できる。

### 5.4 タスク項目プレビュー（プロンプト編集UI）

`prompt_task.json`の各タスクのプロンプト内容を YAML形式で編集・保存できるインタラクティブエディタ。

- 各行にYAMLテキストエリアと「💾 保存」ボタン
- 保存ボタン押下 → `google.colab.kernel.invokeFunction('notebook.save_changes', ...)` でPython側 `save_changes()` を呼び出し
- `save_changes()` がYAMLをパースして`global_data`を更新し、`prompt_task.json`に上書き保存

---

## 6. AI処理

### 6.1 `PromptExecutor` クラス

プロンプトの構築・LangChainによるAPI呼び出し・並列実行を管理するクラス。

```python
class PromptExecutor:
    def __init__(self, main_prompts_file, system_prompt_file, task_prompts_file):
```

**初期化時:**
- 3つのJSONファイルを読み込む
- `ChatOpenAI` インスタンスを生成し、`with_structured_output(AIResponseList)` で構造化出力モードに設定

#### メソッド詳細

##### `_find_task_specific_prompt_text(task_number)`

`prompt_task.json` から指定`taskID`の`prompt`オブジェクトをJSON文字列で返す。

---

##### `find_all_prompts_by_task(task_number)`

`final_prompts.json` から指定`taskID`のデータを全件抽出して返す。

---

##### `_format_messages(data)` ← **最重要メソッド**

1件の`final_prompts.json`エントリからLangChainのメッセージリストを構築する。

---

#### プロンプト組み立て〜APIリクエストの全体フロー

```mermaid
flowchart TD
    A["main() 呼び出し"] --> B["PromptExecutor 初期化\n・final_prompts.json 読み込み\n・prompt_system.json 読み込み\n・prompt_task.json 読み込み\n・ChatOpenAI インスタンス生成"]

    B --> C["execute_task(task_num, semaphore)\n対象タスクの全エントリを取得"]

    C --> D["asyncio.gather()\n全エントリを並列実行"]

    D --> E["_process_single(data, idx, total, sem)\n※Semaphoreで最大300並列に制限"]

    E --> F["_format_messages(data)\nメッセージリストを構築"]

    subgraph MSG ["_format_messages の中身"]
        F1["① SystemMessage を組み立て\n─────────────────\n## 基本役割・ガイドライン\n  prompt_system.json の text\n\n## タスク定義\n  prompt_task.json の該当taskID\n  のpromptオブジェクト (JSON)\n\n## 個別作業指示\n  data.task_instruction (JSON)"]

        F2["② HumanMessage を組み立て\n─────────────────\n## レビュー対象ドキュメント\n  REVIEW_TARGET:\n    content: {minrQnum:0: ...,\n              minrQnum:1: ...}\n  REFERENCES:\n    items: [{content: {...}}, ...]"]
    end

    F --> MSG
    MSG --> G["ChatPromptTemplate.from_messages(msg)\n| structured_llm\nチェーンを生成"]

    G --> H["chain.ainvoke({})\n非同期でAPIリクエスト送信"]

    subgraph API ["OpenAI API リクエスト"]
        H1["POST /v1/chat/completions\nmodel: gpt-4o\ntemperature: 0.7\nmessages: [\n  {role: system, content: ...},\n  {role: user, content: ...}\n]\nresponse_format: json_schema\n  (AIResponseList のスキーマ)"]
    end

    H --> API

    API --> I["APIレスポンス受信\n(JSON Schema 強制)"]

    I --> J["with_structured_output(AIResponseList)\nPydanticでパースして\nAIResponseList に変換"]

    J --> K["responses: List[AIResponseSchema]\n各要素: minrQnum / problems /\n         suggestion / reason"]

    K --> L["🔵 プログラムがIDを付加\nout = [{'ID': pid, **r.dict()}\n       for r in parsed.responses]"]

    L --> M["AIoutput_task{n}.json\nに保存"]
```

---

#### ① SystemMessage の実際の組み立て

3つの情報源を **文字列として連結** して1つのSystemMessageにする：

```
## 基本役割・ガイドライン
persona: あなたは、日本の大学入試数学の模試を作成し、模試の内容・体裁面の品質を管理する専門家です。
primary_goal: 論理的・形式的なミスを発見し、明確かつ、可能な限り簡潔な指摘と修正案を提示すること。
guidelines:
  - 与えられた指示に正確に従ってください。
  ...
output_instructions:
  requirements:
    - 指摘と修正案は、必ず指定された構造化フォーマットに従って生成してください。
    - 同じ指摘を複数回出力することは避けてください。

## タスク定義
{
  "task": "文章の誤植",
  "checks": [
    {
      "category": "誤字・脱字・衍字",
      "instructions": ["文章を一字一句チェックする。", "誤字、脱字、衍字の順に不備がないか調べる。"]
    }
  ]
}

## 個別作業指示
{
  "task": "文章の誤植",
  "procedure": {
    "target": {"file": "問題用紙", "tag": "問題文"},
    "instruction": "`target_document`に対して、「文章の誤植」に関する指摘をしてください。"
  },
  "notes": null
}
```

#### ② HumanMessage の実際の組み立て

```
## レビュー対象ドキュメント
{
  "REVIEW_TARGET": {
    "description": "【重要】ここが指摘を行う対象（問題文）です。",
    "content": {
      "minrQnum:0": "2（60点）$n$を正の整数とし、1 個のさいころを投げる試行をくり返すことを考える...",
    }
  },
  "REFERENCES": {
    "description": "文脈理解のための参考資料（設問など）です。ここは指摘対象ではありません。",
    "items": [
      {
        "content": {
          "minrQnum:1": "（1）$X_{n}$ が 3 の倍数ではない確率を求めよ。",
          "minrQnum:2": "（2）$X_{n}$ が 3 の倍数ではなく ...",
          "minrQnum:3": "（3）$n \\geq 2$ とする。..."
        }
      }
    ]
  }
}
```

---

#### ③ OpenAI APIへ送られる実際のリクエスト構造

`with_structured_output(AIResponseList)` を使うため、LangChainが自動的に **JSON Schema** をリクエストに付加する。

```json
POST https://api.openai.com/v1/chat/completions

{
  "model": "gpt-4o",
  "temperature": 0.7,
  "messages": [
    {
      "role": "system",
      "content": "## 基本役割・ガイドライン\n...\n\n## タスク定義\n★! (prompt_task.json の該当タスクの指示内容がここにそのまま展開されます) ★\n\n## 個別作業指示\n..."
    },
    {
      "role": "user",
      "content": "## レビュー対象ドキュメント\n{\"REVIEW_TARGET\": {...}, \"REFERENCES\": {...}}"
    }
  ],
  "response_format": {
    "type": "json_schema",
    "json_schema": {
      "name": "AIResponseList",
      "schema": {
        "type": "object",
        "properties": {
          "responses": {
            "type": "array",
            "items": {
              "type": "object",
              "properties": {
                "minrQnum":    { "type": "integer" },
                "problems":   { "type": "object", "properties": { "description": { "type": "string" } } },
                "suggestion": { "type": "object", "properties": { "description": { "type": "string" } } },
                "reason":     { "type": "object", "properties": { "description": { "type": "string" } } }
              }
            }
          }
        }
      }
    }
  }
}
```

> **💡 各タスクの指示（`prompt_task.json`）はどこに渡されているのか？**
> OpenAI APIへのリクエストでは、プロンプトインジェクションの防止やAIの指示遵守率を高めるため、以下のように役割（Role）を明確に分離してデータを渡しています。
> 
> - **`"role": "system"`（システムプロンプト）:** 
>     AIに対する**「指示書・作業マニュアル」**として機能します。ユーザーが定義した各タスクごとの指示内容（**`prompt_task.json`** の該当タスクのデータ）はプログラム内で文字列化され、この中の `## タスク定義` 部分に合成・埋め込まれます。
> - **`"role": "user"`（ユーザープロンプト）:**
>     AIに処理してほしい**「対象データ（テキストそのもの）」**のみが格納されます。
> 
> つまり、「どのような観点で指摘を行うべきか」という**タスクのルール（`prompt_task.json`）はすべて `system` 側に**集約されてAIの行動を制約し、実際の「読んでほしい問題テキスト」は `user` 側に切り離して渡されるアーキテクチャになっています。

#### ④ APIレスポンスとPydanticパース

```json
// APIからのレスポンス（JSON Schema強制により必ずこの形式で返る）
{
  "choices": [{
    "message": {
      "content": "{\"responses\": [{\"minrQnum\": 1, \"problems\": {\"description\": \"...\"}, \"suggestion\": {\"description\": \"...\"}, \"reason\": {\"description\": \"...\"}}]}"
    }
  }]
}
```

→ LangChainが `AIResponseList` にパースし、プログラムがIDを付加して保存：

```python
pid = data.get("ID", {})   # final_prompts.json のID（プログラムが付加）
out = [{"ID": pid, **r.dict()} for r in parsed.responses]
#       ^^^^^^^^ プログラム追加   ^^^^^^^^^^^^ AIの出力
```

> **なぜIDはプログラムが付加するのか**  
> AIは「どのプロンプトに対する結果か」を知らされていないため、
> 入力データのIDをプログラム側が転記して記録する。  
> AIが実際に判断するのは「**指摘の内容**（minrQnum・problems・suggestion・reason）」のみ。

---

##### `_process_single(data, idx, total, sem)` （async）

セマフォを使って1件のAPI呼び出しを行う非同期メソッド。

1. `_format_messages(data)` でメッセージを構築
2. `ChatPromptTemplate.from_messages(msgs) | self.structured_llm` でチェーンを生成
3. `chain.ainvoke({})` で非同期API呼び出し
4. `res["parsed"]` から `AIResponseList` を取り出す
5. `parsed.responses` から指摘リストを抽出し、**プログラムがIDを付加**して返却

**戻り値:** `(out_list, tokens)` または `None`（エラー時）

---

##### `execute_task(task_num, sem)` （async）

指定タスクの全プロンプトを並列実行する。

1. `find_all_prompts_by_task(task_num)` で対象プロンプトを取得
2. `asyncio.gather()` で全件並列実行（`_process_single`×N件）
3. 結果を集約し `AIoutput_task{n}.json` に保存
4. トークン合計・指摘件数を返却

#### ⑤ 非同期処理（asyncio）による並列リクエスト制御

`PromptExecutor`内の通信処理は、Pythonの `asyncio` を用いて完全に非同期化されており、大量のタスクを高速に処理する設計になっています。
同時に、APIのレートリミット（送信制限エラー）を防ぐため、**Semaphore（セマフォ）** を使って最大同時実行数を制御しています。

```mermaid
sequenceDiagram
    participant Main as execute_task()
    participant Sem as Semaphore (最大300)
    participant Proc as _process_single()
    participant API as OpenAI API

    Main->>Main: 対象プロンプト(全N件)を取得
    Main->>Proc: asyncio.gather() で全件同時に呼び出し
    
    rect rgb(30, 30, 30)
    Note over Proc,API: 各タスクの非同期プロセス
    Proc->>Sem: async with sem: (枠の確保)
    alt 空き枠あり (現在実行数 < 300)
        Sem-->>Proc: 実行許可
        Proc->>API: chain.ainvoke() (非同期リクエスト送信)
        Note right of API: レスポンス待ちの間、<br>他の処理にCPUを譲る
        API-->>Proc: AI出力レスポンス (JSON)
        Proc->>Sem: 枠の返却
    else 空き枠なし (現在実行数 = 300)
        Sem-->>Proc: 待機 (他のタスクが終わるまでWait)
    end
    end
    
    Proc-->>Main: 結果を返却
    Main->>Main: 全結果を集約してJSON保存
```

**非同期処理のポイント:**
1. **`asyncio.gather(*tasks)`**: 
   全プロンプトのAPIリクエスト（N件）を一度に並列でスケジュールします。これにより、1件ずつAPIの返答を待つ直列処理と比べて、全体の処理時間が劇的に短縮されます。
2. **待機時間の有効活用 (`ainvoke`)**:
   OpenAIのAPIレスポンスを待っている間（数秒〜十数秒の間）、CPUは何もせずに待つのではなく、すぐに別のAPIリクエストの送信処理へと切り替わります（ノンブロッキング処理）。
3. **`asyncio.Semaphore(300)` による安全性確保**:
   もし1000件のプロンプトをそのまま並列で投げると、OpenAI側で「リクエスト過多（429 Too Many Requests）」と判定されエラーになります。そこで `async with sem:` により、「同時に通信中であってよいのは最大300件まで」という制限をかけ、301件目以降は枠が空くまで待機させることで、高速かつ安定した処理を実現しています。

**出力JSON形式（🔵プログラム付加 / 🔴AIが出力）:**
```json
[
  {                          // 🔵 プログラム: execute_task が付けるラッパー
    "output": {              // 🔵 プログラム: execute_task が付けるラッパー
      "ID": {                // 🔵 プログラム: final_prompts.json のIDを転記
        "taskID": 1,
        "prompt": 2,
        "MajQnum": 3
      },
      "minrQnum": 1,         // 🔴 AI: 「どの小問への指摘か」を判断して出力
      "problems": {          // 🔴 AI: Problemsモデルをそのまま出力
        "description": "不備箇所の原文テキスト"
      },
      "suggestion": {        // 🔴 AI: Suggestionモデルをそのまま出力
        "description": "「修正案」と修正する"
      },
      "reason": {            // 🔴 AI: Reasonモデルをそのまま出力
        "description": "定義域の条件が不足しているから"
      }
    }
  }
]
```


### 6.2 重複指摘の防止

AIが同じ不備を複数回出力しないようにするための制御は、**独立した後処理関数ではなく**、以下の2箇所でプログラム的・プロンプト的に防止している。

#### ① システムプロンプトによる指示（`prompt_system.json`）

```yaml
output_instructions:
  requirements:
    - 同じ指摘を複数回出力することは避けてください。
```

AIへの指示としてシステムプロンプトに明記されており、モデルはこれに従って重複する指摘を自主的に排除する。

#### ② `Problems` Pydanticスキーマの制約

```python
class Problems(BaseModel):
    description: str = Field(
        description=(
            "大量の指摘をするのではなく、本当に不備があるところのみ指摘する。"
            "模試の成立に関わる重大な誤りや、学習者に混乱を与える致命的な不備のみを記述すること。"
        )
    )
```

指摘数を絞り込むよう `Field(description=...)` で制約を与えることで、重複・軽微な指摘が排出されにくくなっている。

#### ③ `AIResponseList` による空リスト許容

```python
class AIResponseList(BaseModel):
    responses: List[AIResponseSchema] = Field(
        description="生成された『重大な指摘』のリスト。指摘がない場合は空リストでも可。"
    )
```

指摘がない場合は `responses: []` として出力され、無理に指摘を生成しない設計になっている。

---

### 6.3 実行タスク記入UI (`create_settings_ui`)

AI実行前の実行パラメータ設定UI。

| 設定項目 | 説明 |
|---------|------|
| モデル選択 | gpt-5/gpt-4o/gpt-4o-mini/gpt-4-turbo/gpt-3.5-turbo |
| タスク選択 | Task 1〜20 のチェックボックス（全選択/全解除ボタン付き） |
| 設定保存 | `Config.OPENAI_MODEL` と `Config.SELECTED_TASKS` を更新 |

タスク名は `prompt_task.json` から自動取得してラベルに表示される。

### 6.3 数式処理部分 (`convert_latex_to_simple_text`)

AI出力テキスト中のLaTeX数式を可読な簡易テキストに変換する。

**変換処理の順序:**

| ステップ | 対象 | 変換例 |
|---------|------|--------|
| 0. 前処理 | `$$`, `$`, 余分な空白 | `$$x+1$$` → `x+1` |
| 0. 環境タグ除去 | `\left`, `\right`, `\begin{...}`, `\end{...}` | `\left(` → `(` |
| 1. 分数 | `\frac{a}{b}` | → `(a)/(b)`（最大20回ループ） |
| 1. 平方根 | `\sqrt{a}` | → `√(a)` |
| 2. 装飾コマンド | `\mathbf{x}`, `\overrightarrow{AB}` | → `x`, `AB` |
| 3. ギリシャ文字 | `\alpha`, `\beta`, ... | → `α`, `β`, ... |
| 3. 演算子 | `\times`, `\leq`, `\infty` | → `×`, `≦`, `∞` |
| 3. 関数 | `\sin`, `\cos`, `\log` | → `sin `, `cos `, `log ` |
| 4. 後処理 | `{`, `}`, `\\` の除去 | 残骸を削除 |

**変換対象関数:** `process_ai_output_files(selected_tasks)`

`AIoutput_task{n}.json` を読み込み、各エントリの `problems.description`, `suggestion.description`, `reason.description` の3フィールドに変換を適用して上書き保存する。

---

## 7. 後処理・出力整合

### 7.1 出力統合処理 (`process_ai_outputs`)

`AIoutput_task{n}.json` を整形して `FormattedOutput_task{n}.json` に保存する。

**入力フィールド（各エントリのoutput）:**
- `problems.description`（不備箇所原文）
- `suggestion.description`（修正案）
- `reason.description`（根拠）
- `ID`（taskID, prompt, MajQnum）
- `minrQnum`

**出力フィールド:**
```json
{
  "ID": {"taskID": 1, "prompt": 2, "MajQnum": 3},
  "minrQnum": 1,
  "problem_description": "（不備箇所原文テキスト）",
  "combined_text": "「修正案」方が良いかと思われます。\n根拠テキストです"
}
```

**`combined_text` の生成ロジック:**
```python
combined_text = (
    f"{s_desc}方が良いかと思われます。\n"
    f"{r_desc}です"
)
```

### 7.2 参照・指摘対象テキストの埋め込み (`generate_merged_dataframe`)

`FormattedOutput_task{n}.json` と `final_prompts.json` を結合してDataFrameを生成する。
また、後続の「重複指摘除去フェーズ」で個々の指摘を一意に識別・追跡できるよう、結合後の各データ行に対して一意の通し番号（`seq_id`）を付与する。

**入力:**
- `final_prompts.json`（詳細データ: file名・タグ・テキスト内容）
- `prompt_task.json`（パート情報）
- `FormattedOutput_task{n}.json`（AI指摘結果）

**出力カラム:**

| カラム名 | 説明 |
|---------|------|
| `seq_id` | 全タスクを結合した後に付与される一意の通し番号（重複除去処理の識別キー） |
| `taskID` | タスクID |
| `prompt` | プロンプトID |
| `MajQnum` | 大問番号 |
| `minrQnum` | 小問番号 |
| `Part` | パート名（prompt_task.jsonから） |
| `Task Name` | タスク名 |
| `Target File` | 指摘対象ファイル名 |
| `Target Tag` | 指摘対象タグ名 |
| `Problem Desc` | 不備箇所原文 |
| `AI Review Result` | combined_text |
| `Target Document` | 指摘対象テキスト（埋め込み済） |
| `Reference Document` | 参考資料テキスト（結合済） |

**マッチングキー:** `(taskID, prompt, MajQnum)` で `final_prompts.json` の詳細データと結合

**IDの割り振り（`seq_id`）の仕組み:**
この処理では各タスク（Task 1〜N）のAI生成結果を1つのDataFrameに結合した直後に、すべての指摘行に対して順に `0, 1, 2, ...` と連番のID（`seq_id`）を割り振る。
この `seq_id` は後処理（第8章の重複除去フェーズ）において、どの指摘が含まれているか、またどの指摘同士が類似（重複）しているかを紐付けるための「ユニークキー」として機能し、プレビューUI（Dashboard）上で元の指摘内容を呼び出すためのインデックスとなる。

---

## 8. AI指摘統合・重複除去フェーズ

7章までで生成された `merged_data.json`（全AI指摘の一覧）を入力として、**意味的に重複する指摘をAIでグループ化・統合**するフェーズ。  
6章のAI処理とは独立した別パイプラインとして実行される。

### 8.1 フェーズ全体フロー

```mermaid
flowchart TD
    A["merged_data.json\n（全指摘の一覧）"]

    A --> B["ReviewDeduplicator.process_data()\n(Target File / MajQnum / minrQnum / Target Tag) でグループ化"]

    B --> C{"グループ内の\n指摘件数"}
    C -- "1件のみ" --> D["Single item として\nそのままグループ確定\n(AI呼び出しなし)"]
    C -- "2件以上" --> E["_process_single_group()\nAIが意味的重複を判定"]

    E --> F["DeduplicationResult\n(DuplicateGroup のリスト)"]
    F --> G["deduplicated_result.json\n保存"]

    D --> G

    G --> H["（別途）統合処理\nfinal_consolidated_reviews.json\n代表エントリ1件 + group_ids"]

    H --> I["clean_latex_in_final_reviews()\nAI Review Result の LaTeX変換"]

    I --> J["display_ai_review_dashboard()\n最終プレビューUI表示"]
```

---

### 8.2 Pydanticスキーマ（重複除去専用）

```python
class DuplicateGroup(BaseModel):
    seq_ids: List[int]  # 類似・重複している指摘のseq_idのリスト
    reason: str         # グループ化の理由（簡潔な説明）

class DeduplicationResult(BaseModel):
    groups: List[DuplicateGroup]  # 特定された類似グループのリスト
```

> **全seq_idがいずれかのグループに割り当てられる設計**  
> 重複していない独立した指摘も、単体で1つの `DuplicateGroup`（`seq_ids` が1要素のリスト）として返される。

---

### 8.3 `ReviewDeduplicator` クラス

```python
class ReviewDeduplicator:
    def __init__(self, model_name="gpt-4o", temperature=0.0,
                 api_key=None, max_concurrency=20):
```

| 属性 | 型 | 説明 |
|------|-----|------|
| `llm` | `ChatOpenAI` | OpenAIクライアント（temperature=0.0 で決定論的） |
| `structured_llm` | `with_structured_output(DeduplicationResult)` | Pydantic構造化出力モード |
| `semaphore` | `asyncio.Semaphore(20)` | 最大20並列のAPI呼び出し制御 |
| `total_in_tokens` | int | 累計入力トークン |
| `total_out_tokens` | int | 累計出力トークン |

#### `_create_prompt()` → システムプロンプト内容

```
あなたは校正・推敲支援AIです。
複数の指摘の中から意味的に重複・類似するものをグルーピングしてください。

# ルール
1. 全ての seq_id をいずれかのグループに割り当ててください。
2. 重複していない独自の指摘は、それ単体で1つのグループとしてください。
3. 判定は厳密に行わず、意図が同じであれば同じグループにしてください。
```

ユーザープロンプトには各グループの指摘を以下の形式でJSONとして渡す：

```json
[
  {
    "seq_id": 5,
    "problem": "不備箇所の原文テキスト",
    "review": "「修正案」方が良いかと思われます。\n根拠です"
  },
  {
    "seq_id": 12,
    "problem": "類似する別の指摘テキスト",
    "review": "類似する修正案"
  }
]
```

---

#### `process_data(json_file_path)` （async）

メイン処理。`merged_data.json` を読み込み、グループ化して重複判定を行う。

**処理手順:**

1. `merged_data.json` を `pd.read_json()` で読み込み、`NaN` を `"UNKNOWN"` に変換
2. `(Target File, MajQnum, minrQnum, Target Tag)` の4キーで `groupby`
3. 各グループをチェック：
   - **件数 = 1** → `{"ids": [seq_id], "reason": "Single item", "context": [...]}` として確定（AI呼び出しなし）
   - **件数 ≥ 2** → `_process_single_group()` を `asyncio.gather()` で並列実行
4. 結果を `ids[0]` でソートして `deduplicated_result.json` に保存

**出力ファイル（`deduplicated_result.json`）の構造:**

```json
[
  {
    "ids": [1, 2, 3],
    "reason": "すべての指摘が、関数のべき乗表現における括弧の使用が不適切であることを指摘しており、修正案として (f(x))^f(x) を提案している。",
    "context": ["問題用紙", "1", "0", "問題文"]
  },
  {
    "ids": [4],
    "reason": "関数の最小値を求める際に必要な法則の名称が記載されていないことを指摘している。これは他の指摘とは異なる内容。",
    "context": ["問題用紙", "1", "0", "問題文"]
  },
  {
    "ids": [5, 7],
    "reason": "どちらも関数の定義域に関する指摘であり、正の実数全体を定義域とすることに対する問題を指摘している。",
    "context": ["問題用紙", "1", "0", "設問"]
  },
  {
    "ids": [13],
    "reason": "Single item",
    "context": ["問題用紙", "2", "1", "設問"]
  }
]
```

#### フィールド定義

| フィールド | 型 | 説明 |
|-----------|-----|------|
| `ids` | `List[int]` | このグループに属する `seq_id` のリスト。2件以上ならAIが重複と判定した意味的に同一の指摘群 |
| `reason` | `str` | グループ化の理由。AIが日本語または英語で出力（言語は一定でない） |
| `context` | `List[str]` | `[Target File, MajQnum, minrQnum, Target Tag]` の4要素。すべて文字列型 |

#### グループパターンの種類

| パターン | `ids` の件数 | `reason` の内容 | 発生条件 |
|---------|------------|---------------|---------|
| **重複グループ** | 2件以上 | 重複理由の説明文 | AIが意味的に同一と判定 |
| **独立グループ** | 1件 | 他と異なる内容の説明文 | AI呼び出し時、重複なしと判定 |
| **Single item** | 1件 | `"Single item"` (固定文字列) | グループ内の件数が最初から1件のみ（AI呼び出しなし） |

> **注意: `reason` の言語**  
> AIの応答言語はシステムプロンプトで指定されていないため、  
> 入力テキストの言語に引きずられて英語で返る場合がある（例: `"This group addresses the issue of..."`）。  
> 後続処理では `reason` は参考情報として使われるため、言語の違いによる処理への影響はない。

> **注意: `context` は文字列型**  
> `MajQnum` や `minrQnum` は数値に見えるが、`"1"` `"2"` のように **文字列** として格納されている。  
> `merged_data.json` の `fillna("UNKNOWN").astype(str)` 処理によるもの。



---

#### `_process_single_group(name, group_df, chain)` （async）

1グループ（2件以上）に対してAIで重複判定を行う。

```
Semaphore で同時実行数を制限
     ↓
group_df の各行を {"seq_id", "problem", "review"} の形式にフォーマット
     ↓
chain.ainvoke({"items_text": items_json_str})
     ↓
DeduplicationResult にPydanticパース
     ↓
トークン集計 (total_in_tokens / total_out_tokens に加算)
     ↓
各 DuplicateGroup を {"ids": [...], "reason": ..., "context": [...]} に変換して返す
```

**エラー時のフォールバック:**  
API呼び出し失敗時は各 `seq_id` を単体グループとして返す（処理を止めない設計）。

---

### 8.4 LaTeXクリーニング（`clean_latex_in_final_reviews`）

重複統合後の `final_consolidated_reviews.json` を読み込み、`AI Review Result` フィールドのLaTeXを変換する。

```python
def clean_latex_in_final_reviews(filename="final_consolidated_reviews.json"):
    TARGET_FIELD = "AI Review Result"
```

- `convert_latex_to_simple_text()` を各エントリに適用（6.3節と同一関数）
- 変更があった場合のみファイルを上書き保存
- 変更なしの場合は書き込みをスキップ（冪等設計）

---

### 8.5 最終プレビューUI (`display_ai_review_dashboard`)

#### 入力DataFrame（`df_final`）の型

`load_and_initialize_data("final_consolidated_reviews.json")` から生成される。

| カラム名 | 型 | 説明 |
|---------|-----|------|
| `seq_id` | int | 代表グループID（group_ids の先頭） |
| `Part` | str | パート名（prompt_task.json由来） |
| `Task Name` | str | タスク名 |
| `Target File` | str | 指摘対象ファイル名（例: "問題用紙"） |
| `Target Tag` | str | 指摘対象タグ名（例: "問題文"） |
| `MajQnum` | str / int | 大問番号 |
| `minrQnum` | str / int | 小問番号 |
| `Problem Desc` | str | 不備箇所の原文テキスト（代表） |
| `AI Review Result` | str | 修正案＋根拠テキスト（LaTeX変換済み） |
| `Target Document` | str | 指摘対象テキスト全文 |
| `group_ids` | List[int] | このグループに統合されたすべての seq_id |
| `is_removed` | bool | UIで除去済みフラグ（初回は False） |

> `group_ids` が複数ある場合、`merged_data.json` の元データをその `seq_id` で引いて  
> UIの「📚 Sources」欄に元指摘を一覧表示する。

**内部で追加されるソート用列（表示には使わない）:**

| カラム | 型 | 用途 |
|-------|----|------|
| `MajQnum_sort` | float | `MajQnum` を数値化してソートに使用 |
| `minrQnum_sort` | float | `minrQnum` を数値化してソートに使用 |

#### UIの階層構造

```
📂 Target File
  └─ Q. 大問 N
       └─ Sub. 小問 N
            └─ 🏷️ Target Tag
                  └─ [テーブル行]
                       Action (除去/復元ボタン)
                       Metadata (seq_id / Part / Task Name)
                       Problem Desc  ← 緑背景
                       AI Review Result
                       📚 Sources (▶ 展開で元指摘を確認)
```

#### コールバック一覧

| コールバック名 | Python関数 | 処理 |
|--------------|-----------|------|
| `py_toggle_remove` | `py_toggle_remove_wrapper(seq_id)` | `is_removed` を反転してJSONに保存 |
| `py_export_excel` | `py_export_excel_wrapper()` | Valid/Removed 2シートのExcelを出力 |
| `py_reload_dashboard` | `py_reload_dashboard_wrapper(uid)` | JSONを再読み込みしてHTMLを再生成 |

通信はBase64エンコードされたJSONで行い、日本語・特殊文字のエスケープ問題を回避している。

---

## 9. インタラクティブUI（最終プレビュー）

### 9.1 バックエンドクラス

#### `RealTimeLogger`

```python
class RealTimeLogger:
    def write(self, message): ...
    def flush(self): ...
```

標準出力をJavaScript経由でリアルタイムにHTMLのデバッグログエリアに表示するロガー。`contextlib.redirect_stdout` で使用。

#### `TaskPromptManager`

```python
class TaskPromptManager:
    def __init__(self, file_path): ...
    def get_task_yaml(self, tid): ...      # YAMLとして取得
    def save_task_yaml(self, tid, content): ...  # 保存
    async def run_pipeline(self, task_id, model_name, uid): ...  # AI再実行
```

UI側のコールバックと連携してタスクプロンプトの取得・保存・AI再実行を行うクラス。

**`run_pipeline` の実行ステップ:**

| ステップ | 処理 |
|---------|------|
| Step 1 | `PromptExecutor` でAI生成（並列） |
| Step 2 | `process_ai_output_files` でLaTeX変換 |
| Step 3 | `process_ai_outputs` で出力整形 |
| Step 4 | `generate_merged_dataframe` でDataFrame更新（差分更新） |

### 9.2 コールバック登録

| コールバック名 | 対応メソッド | 説明 |
|--------------|------------|------|
| `py_get_task` | `task_manager.get_task_yaml` | タスクYAML取得 |
| `py_save_task` | `task_manager.save_task_yaml` | タスクYAML保存 |
| `py_run_task` | `task_manager.run_pipeline` | パイプライン実行 |
| `py_reload_list` | `py_reload_wrapper` | リスト再描画 |

通信はBase64エンコードされたJSONを使用（特殊文字対策）。

### 9.3 フロントエンドUI

`display_task_editor(df)` で生成される2ペインHTMLビュー。

#### 左ペイン（リストエリア）

- タスクごとに `<details>` でグループ化
- パート名バッジ・タスクID・タスク名・件数を表示
- `🛠️ 編集` ボタンでエディタにプロンプトをロード
- ファイル名でサブグループ化
- 各行に大問番号・小問番号・タグ・AI指摘結果・指摘対象テキスト・参考資料を表示

#### 右ペイン（エディタ）

- **モデル選択:** Dropdownで使用モデルを選択
- **▶ Run Task ボタン:** `run_pipeline` を非同期実行
- **YAMLエディタ:** シンタックスハイライト付きテキストエリア（One Dark風カラーテーマ）
- **💾 Save Prompt ボタン:** `save_task_yaml` でプロンプトを保存
- **デバッグログ:** `RealTimeLogger` によるリアルタイムログ表示

#### リサイザー

マウスドラッグで左右ペインの幅を自由に調整可能。

---

## 10. 実行手順

### 事前準備
- Google Colabでノートブックを開く
- ライブラリインストールセル（`uv pip install`）を実行
- セッションを再起動
- ライブラリインポートセル・認証セル（`setup_environment`）を実行

### 通常実行フロー

```
① 設定フォームセル を実行
  → UIフォームが表示される
  → スプレッドシートIDと各GIDを入力して「設定を反映して保存」を押す

② テキストの読み込みセル を実行
  → import_main() が実行される
  → structured.json など各JSONファイルが生成される

③ 「設定」の大問分複製セル を実行
  → generate_expanded_json(...) を呼び出す
  → prompt_template_expanded.json が生成される

④ 埋め込みセル を実行
  → merge_text_into_template_as_dict(...) を呼び出す
  → final_prompts.json が生成される

⑤ 「実行タスク記入UI」セルを実行
  → モデルと実行タスクを選択し「設定を保存」を押す

⑥ 「最終プレビュー」セルを実行
  → df_result を作成し、インタラクティブUIを表示

⑦ UIの「▶ Run Task」ボタンでタスクを実行
  → AI生成 → 整形 → DataFrame更新 → リスト再描画
```

---

## 11. ファイル一覧

### 中間生成ファイル

| ファイル名 | 生成タイミング | 内容 |
|-----------|-------------|------|
| `structured.json` | import_main | 構造化テキスト（file/MajQnum/minrQnum/tag1/テキスト） |
| `prompt_system.json` | import_main | システムプロンプト |
| `prompt_task.json` | import_main | タスクプロンプト（YAML解析済み） |
| `prompt_template.json` | import_main | プロンプトテンプレート（MajQnum="n"） |
| `embed_textID.json` | import_main | ~~埋め込みテキストIDリスト~~ **（現在未使用。コード上は取り込み処理が定義されているが、後続の処理で参照されていない）** |
| `prompt_template_expanded.json` | generate_expanded_json | 大問展開済みテンプレート |
| `final_prompts.json` | merge_text_into_template_as_dict | テキスト埋め込み済み最終プロンプト |
| `AIoutput_task{n}.json` | execute_task | AI生成結果（タスクごと） |
| `FormattedOutput_task{n}.json` | process_ai_outputs | 整形済みAI出力（タスクごと） |
| `merged_data.json` | generate_merged_dataframe | 全タスクのAI指摘を結合した全件一覧 |
| `deduplicated_result.json` | ReviewDeduplicator.process_data | 意味的重複グループの判定結果 |
| `final_consolidated_reviews.json` | （別途統合処理） | 代表エントリ+group_idsの統合済み一覧 |

---

## 12. データ構造定義

### 12.1 `structured.json` のレコード構造

```json
{
  "file": "問題用紙",      // ドキュメント種別（問題用紙/解答解説など）
  "MajQnum": 1,          // 大問番号（1始まりの整数）
  "minrQnum": 0,         // 小問番号（0=問題文, 1以降=各小問）
  "tag1": "問題文",       // タグ（問題文/設問/解答/解説/出題の狙いなど）
  "テキスト": "..."       // LaTeX混じりの問題テキスト
}
```

### 12.2 `final_prompts.json` のエントリ構造

```json
{
  "ID": {
    "taskID": 1,
    "prompt": 2,
    "MajQnum": 3
  },
  "documents": {
    "target_document": {
      "embedpath": {"file": "問題用紙", "tag1": "問題文", "MajQnum": 3},
      "content": {
        "minrQnum:0": "問題文テキスト...",
        "minrQnum:1": "小問1テキスト..."
      }
    },
    "reference_documents": [
      {
        "embedpath": {"file": "解答解説", "tag1": "解答", "MajQnum": 3},
        "content": {
          "minrQnum:0": "解答テキスト...",
          "minrQnum:1": "小問1解答..."
        }
      }
    ]
  },
  "task_instruction": {
    "task": "数式の誤植チェック",
    "procedure": {
      "target": {"file": "問題用紙", "tag": "問題文"},
      "instruction": "`target_document`に対して、「数式の誤植チェック」に関する指摘をしてください。"
    },
    "notes": ""
  }
}
```

### 12.3 `AIoutput_task{n}.json` のエントリ構造

```json
{
  "output": {
    "ID": {"taskID": 1, "prompt": 2, "MajQnum": 3},
    "minrQnum": 1,
    "problems": {
      "description": "不備箇所の原文テキスト"
    },
    "suggestion": {
      "description": "「修正案」と修正する"
    },
    "reason": {
      "description": "定義域の条件が不足しているから"
    }
  }
}
```

### 12.4 `FormattedOutput_task{n}.json` のエントリ構造

```json
{
  "ID": {"taskID": 1, "prompt": 2, "MajQnum": 3},
  "minrQnum": 1,
  "problem_description": "不備箇所原文テキスト",
  "combined_text": "「修正案」方が良いかと思われます。\n定義域の条件が不足しているからです"
}
```

---

*以上が AI指摘コード（数学）の処理仕様です。*
