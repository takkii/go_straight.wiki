<div align="right">
   <p>言語を選択 / <a href="https://github.com/takkii/go_straight/wiki/Specification">英語</a> / 日本語</p>
</div>

### 始めに

- 私は、Windows11 Home環境からNeovimの使用を止めました。

- Windowsで作った開発環境を組み替えて、最小構成のRocky Linux 9を仮想環境で使っています。

```markdown
※ Python3.11.9で破壊的な変更があったためです。今後もNeovimをWindowsで使いません。
```

#### 特徴

_1度だけ、入力補完リストに表示する名前がランダムで変わります。_

※ 「名称：まっすぐ、開発コード：ゴースト」からの由来です。

- totolotとは違い、go_straightは自分以外の変更を受け付けません。

- issuesはありません、PRは拒否します。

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
- [x] skl_straight.py、機械学習実行時にdaskを利用するように変更しました。
- [x] go_straight.py: Python 3.5 以上 4.x 以下を指定しました。(3.5 < python < 4.x)
- [x] GitHub Actions: ユニットテストを追加しました。単体でPythonのバージョンをチェックします。
- [x] GitHub Actions: Python 3.5 以上 4.x 以下を指定しました。(3.5 < python < 4.x)
- [x] GitHub Actions: pakeを実行時、タイムスタンプを表示するようにしました。
- [x] Neovim/Vim: vim-plugを利用して、configフォルダを管理できるようにしました。$HOME/configも動作します。
- [x] install.rb/uninstall.rb、廃止しました。vim-plugで管理できる仕様にしたためです。
- [x] Windows環境、Python 3.11.9はdeoplete.nvimなどで十分に動作しません。Python 3.11.8 を利用してください。

※ UNIX環境に最適化してあります。WindowsでNeovimは非推奨です。私も使いません。

```markdown
Windows11 Homeではpynvimを0.5.0にアップグレードすると、

deoplete, defx, deniteがレジストリに登録されないため動作しません。

requirements.txt、pynvim == 0.4.3のバージョンを追加してください！
```

#### requirements.txt

```python
pynvim == 0.4.3
...
```

※ Windows環境Neovim、どうしてもというとき: Python 3.11.8 と pynvim 0.4.3 に指定してください!

#### Vimスポンサー

[takayuki kamiyamaがVimスポンサーとして表示しています](https://www.vim.org/sponsor/hall_of_honour.php)
