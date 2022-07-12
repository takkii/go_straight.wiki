### 始めに

※ 日本語 (正式名：まっすぐ、開発名：ゴースト)

```markdown
totolotとは違い、go_straightは自分以外の変更を受け付けません。

issuesはありません、PRは拒否します。
```

※ 英語

> Unlike totolot, go_straight does not accept changes other than its own; it rejects all PR.

_※ deopleteでRuby辞書補完の最小構成です_

```markdown
※ 日本語
すべては自分の開発スタイルのためです。

※ 英語
It's all about my development style.
```

### バージョン推移

```markdown
1x.2x.3x.4x.5x

1. 正式番号
2. 機能追加や正式手前の番号
3. Fix対応や高速化などの修正を含んだ番号 
4. 最適化や細かい修正などの番号
5. 動作確認やエラー対応番号

→ 最新は更新した日付です。
```

### 仕様

```markdown
・ Python3で機能追加できそうなことを試す
・ 特微量エンジニアリングを意識する
・ Rubyを書きやすく変更する → requireできるファイルパスを辞書に追加しました。
・ sortとitemgetterを使用することで高速化を図りました。

※ pandasとdaskで並列分散処理を取り込み → 分散数を1からコア数に変更しました。
※ ruby-dictionary3の依存をなくした。後日、手動でPATHを設定できるように変更しました。
```

#### after python install example

> C:\Python3\python.exe -m pip install --upgrade pip

#### plugin install

```toml
[[plugins]]
repo = 'takkii/go_straight'
build = 'ruby require.rb'
build = 'ruby install.rb'
repo = 'takkii/config'
```

※ install.pyは消しました。

```markdown
※ build = '...' は、初回のみの使用です。
2度目からはコメント#化してください。Vimでメッセージが流れます。
```

_already plugin installed_

#### 2度目から書き直す

```toml
[[plugins]]
repo = 'takkii/go_straight'
```

#### プラグインマネージャーに含めずホームディレクトリでもよい

```toml
repo = 'takkii/config'
```

#### vim-plug install

```VimL
Plug 'takkii/go_straight', { 'do': 'ruby ./install.rb' }
```

※ plugin installにdaskを含めました。すでにプラグインが入っていれば要りません。

#### 自動的に探す、ロードパス

```markdown
~/.vim/.cache/dein/
~/.vim
~/.cache/dein
~/.config/nvim/.cache/dein/
~/.config/nvim/
```

※ [公式](https://github.com/Shougo/dein.vim)を参考にdeinを設置してください。

#### 作業用ディレクトリ変更

```markdown
cd $HOME
git clone https://github.com/takkii/go_straight.git

.vimrc
set runtimepath^=~/go_straight
```

#### [辞書探し](https://github.com/takkii/config)、(GitHub_version: v1.3.3 ~)

※ [カスタム辞書(例:ruby-dictionary3)](https://github.com/takkii/ruby-dictionary3)へPATHをつなぐことができるようになりました。

#### 初期設定

```markdown
# デフォルトの辞書 ($HOME/config)
cd $HOME
git clone git@github.com:takkii/go_straight.git
cd go_straight
ruby install.rb
```

#### 辞書フォルダを消す

```markdown
# デフォルトの辞書 ($HOME/config)
cd $HOME
git clone git@github.com:takkii/go_straight.git
cd go_straight
ruby uninstall.rb
```

#### カスタム設定

```markdown
# 設定ファイルの場所は固定($HOME/config)
cd $HOME
curl https://raw.githubusercontent.com/takkii/go_straight/main/install.rb > install.rb
ruby install.rb
rm install.rb
```

#### カスタム設定 (ruby-dictionary3編)

```markdown
# ※カスタム辞書のPATHは任意($HOME/ruby-dictionary3)、変更($HOME/config/load.yml)
cd $HOME
git clone git@github.com:takkii/ruby-dictionary3.git
```

#### 既存configフォルダを消す、installer.rbで最初に実行される

```markdown
# アンインストーラ (installer.rb / 削除処理実行)
cd $HOME
curl https://raw.githubusercontent.com/takkii/go_straight/main/uninstall.rb > uninstall.rb
ruby uninstall.rb
rm uninstall.rb
```

#### ホームのgo_straightディレクトリ

```markdown
# インストーラ、アンインストーラ使用後消しても良い
rm -rf go_straight
```

#### Python3をwindowsで新しくしたとき

```markdown
# 依存ライブラリが入ります、処理後のメッセージを確認願います。
ruby require.rb
```

※ ($HOME/config/load.yml) コメント内、設定例を追加したので各自カスタマイズできる。

[takayuki kamiyama is listed as a Vim sponsor](https://www.vim.org/sponsor/hall_of_honour.php)

#### 動作動画 (deoplete + deoplete-tabnine + go_straight)

![テキストエディタ](https://github.com/takkii/photo/blob/main/images/gvim_win_deoplete_go_straight.gif)