### 始めに

※ 日本語 (正式名：まっすぐ、開発名：ゴースト)

```markdown
totolotとは違い、go_straightは自分以外の変更を受け付けません。

issuesはありません、PRは拒否します。
```

※ 英語

> Unlike totolot, go_straight does not accept changes other than its own; it rejects all PR.

```markdown
※ 日本語
すべては自分の開発スタイルのためです。

※ 英語
It's all about my development style.
```

#### バージョン推移

```markdown
1x.2x.3x.4x.5x

1. 正式番号
2. 機能追加や正式手前の番号
3. Fix対応や高速化などの修正を含んだ番号 
4. 最適化や細かい修正などの番号
5. 動作確認やエラー対応番号

→ 最新は更新した日付です。
```

#### 仕様

- [x] Python3で機能追加できそうなことを試しました。
- [x] Rubyを書きやすく変更する → requireできるファイルパスを辞書に追加しました。
- [x] sortとitemgetterを使用することで高速化を図りました。
- [x] 読み込む辞書のファイルはCSV形式に限定しました。
- [x] pandasとdaskで並列分散処理を取り込み → 分散数を1からコア数に変更しました。
- [x] ruby-dictionary3の依存を解消し、辞書ファイルのPATHを固定しました。
- [x] go_straight.pyとは別にskl_straight.pyを作成しました。
- [x] skl_straight.py、機械学習を行うための試行錯誤先です。

#### Vim/Sponsor

[takayuki kamiyama is listed as a Vim sponsor](https://www.vim.org/sponsor/hall_of_honour.php)
