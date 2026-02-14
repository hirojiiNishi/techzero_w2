# Tech0 Search v0.1

> Tech0 BootCamp 12期 — Step2-2 Webアプリ / 指令3

## 技術スタック

| 項目 | 内容 |
|------|------|
| 技術 | Python, Streamlit, JSON |
| 機能 | 検索ボックス + 結果表示 + 登録機能 |
| 提出 | GitHubリポジトリURL |

## フォルダ構成

```
techzero_w2/
├── app.py            # Streamlitメインアプリ
├── search.py         # 検索ロジック（部分一致 + ハイライト）
├── requirements.txt  # 依存パッケージ
├── data/
│   └── pages.json    # LPデータ（手動登録可）
└── README.md
```

## セットアップ・起動方法

```bash
# 1. 依存パッケージのインストール
pip install -r requirements.txt

# 2. アプリ起動
streamlit run app.py
```

ブラウザで `http://localhost:8501` が自動的に開きます。

## 機能

### 🔍 検索タブ
- キーワードを入力すると `title` / `description` / `keywords` で部分一致検索
- マッチ箇所を **太字** でハイライト表示

### 📝 登録タブ
- URL・タイトル・説明・キーワード・作者・カテゴリを入力してLP登録
- `data/pages.json` にリアルタイム保存

### 📋 一覧タブ
- 登録済み全LPをアコーディオン形式で表示

## CDOの言葉 → 技術要件

| CDOの発言 | 技術要件 |
|-----------|----------|
| 「キーワードを入れたら結果が出る」 | 検索ボックス + 部分一致検索 |
| 「ランディングページを検索」 | 受講生LP情報をJSONで管理 |
| 「シンプルでいい」 | 最低限のUI（Streamlit標準）|

---
*Tech0 BootCamp 12期 | 指令3: Tech0 Search v0.1*
