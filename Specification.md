### 始めに

1度だけ、入力補完リストに表示する名前がランダムで変わります。

※ 「名称：まっすぐ、開発コード：ゴースト」からの由来です。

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

> :h go_straight@ja

日本語ヘルプを閲覧できます。

> :h go_straight@en

英語ヘルプを閲覧できます。

> :helptags ~/go_straight/doc

PATH(例): ヘルプPATHを貼り直し

#### 仕様

- [x] Rubyを書きやすく変更する → requireできるファイルパスを辞書に追加しました。
- [x] sortとitemgetterを使用することで高速化を図りました。
- [x] 読み込む辞書のファイルはCSV形式に限定しました。
- [x] pandasとdaskで並列分散処理を取り込み → 分散数を1からコア数に変更しました。
- [x] ruby-dictionary3の依存を解消し、辞書ファイルのPATHを固定しました。
- [x] go_straight.pyとは別にskl_straight.pyを作成しました。
- [x] skl_straight.py、機械学習を行います。学習先PATHは、コメントアウトで変更可能です。
- [x] バージョン番号を廃止しました。日付でHEADを管理します。
- [x] Python3.5以上に対応です。3.4以下では例外が発生します。(3.5≦go_straight＜4.0)
- [x] Python4がリリースされたとき、ユーザテスト後に条件分岐を更新します。
- [x] $HOME/config、ホームフォルダからconfigをロードするときのみrealと同じ動作をします。
- [x] GitHub Actions設置、ユニットテストを追加しました。単体でPythonのバージョンをチェックします。
- [x] GitHub Actions設置、Python3系統のみを対象にしました。
- [x] GitHub Actions設置、Python3でx.5以上のバージョンを指定しました。
- [x] Neovim、自前の設定で使用するのを止めたため、ホームフォルダ/configから読み込む仕様に限定しました。

※ go_straightを使うときにPythonのバージョンは、3.10.xかまたは3.11.xを初期値にしてください。

#### Vim/Sponsor

[takayuki kamiyama is listed as a Vim sponsor](https://www.vim.org/sponsor/hall_of_honour.php)
