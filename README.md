# トレーダーのメンタル教本（trade-mind-book）

Md 専用の「トレードメンタルの本」。The5ers・Fintokei の動画をもとに、2週に1回 Claude が磨いていく。
公開URL：https://20qolufiofleity14-lab.github.io/trade-mind-book/
COCKPIT LOG（https://20qolufiofleity14-lab.github.io/fxfeedback/）とはボタンで行き来する。

## ファイル
- `index.html` … 見た目と表示ロジック（Md と合意済み。中身の更新では触らない）
- `data/book.json` … 本文。章・目次・今週の一言・チェックリスト
- `data/sources.json` … 出典動画の表・字幕未確認メモ・更新ログ

## data/book.json の形
- `updated` … 最終更新日（YYYY-MM-DD）。更新したら書き換える
- `ichigen` … `{date:"MM/DD", text}` 今週のメンタルの一言（毎回差し替え）
- `intro` … 「この本の使い方」の段落（文字列の配列）
- `parts[]` … 部。`{id, label:"第1部", name:"基礎", desc, chapters[]}`。順番は 基礎 → 実践 → 応用
- `chapters[]` … 章。`{id, title, goal, blocks[], question, practice}`
  - `id` … 英小文字の一意なID（URL #/c/<id> になる。既存の章のIDは変えない）
  - `goal` … 「この章で身につけること」の1文
  - `question` … 章末の「自分への問い」（必須、1つ）
  - `practice` … 章末の「今週の練習」（必須、1つ。実際にやれる小さな行動）
  - 章番号は並び順から自動で付く
- `blocks[]` の種類
  - `{type:"p", text, small?}` 段落
  - `{type:"h", text}` 小見出し
  - `{type:"note", text}` 囲み
  - `{type:"table", head:[...], rows:[[...],...]}` 表
  - `{type:"list", ordered?, items:[...]}` 箇条書き。item は文字列か `{title?, who?, text?, sub?:[文字列...]}`
- 文字列の中で使える書式：`**太字**`、`[文字](https://...)`。行末の `（11/26追加・話し手）` は自動で小さく表示される
- `checklist` … `{lead, weekend:[...], mantras:[...]}`

## data/sources.json の形
- `videos[]` … 新しい順に先頭へ足す。`{date:"MM/DD", title, url, value:"高|中|低|低〜中", times}`
- `unread` … 字幕を読んでいない動画のメモ
- `log[]` … 更新ログ。新しい順に先頭へ `{date:"MM/DD", text}`

## 書き方
日本語・平易・方言なし。先生が生徒を指導して導くような、です・ます調（「〜しましょう」「〜してください」）。1文は短く。会話形式・物語形式にはしない。
Md が自分で書いた・書き換えた行は残し、意味を変えない。
