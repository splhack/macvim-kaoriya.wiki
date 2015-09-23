# MacVim-KaoriYa #

もくじ

- [MacVim-KaoriYaとは](#macvim-kaoriya%E3%81%A8%E3%81%AF)
- [インストール先](#%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E5%85%88)
- [アンインストール](#%E3%82%A2%E3%83%B3%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)
- [vimrc/gvimrc](#vimrcgvimrc)
- [香り屋版の情報](#%E9%A6%99%E3%82%8A%E5%B1%8B%E7%89%88%E3%81%AE%E6%83%85%E5%A0%B1)
- [migemo検索](#migemo%E6%A4%9C%E7%B4%A2)
- [ツールバー](#%E3%83%84%E3%83%BC%E3%83%AB%E3%83%90%E3%83%BC)
- [半透明](#%E5%8D%8A%E9%80%8F%E6%98%8E)
- [言語環境](#%E8%A8%80%E8%AA%9E%E7%92%B0%E5%A2%83)
- [文字コード判別](#%E6%96%87%E5%AD%97%E3%82%B3%E3%83%BC%E3%83%89%E5%88%A4%E5%88%A5)
- [コンソールからMacVim.appを起動する](#%E3%82%B3%E3%83%B3%E3%82%BD%E3%83%BC%E3%83%AB%E3%81%8B%E3%82%89macvimapp%E3%82%92%E8%B5%B7%E5%8B%95%E3%81%99%E3%82%8B)
- [コンソールでVimを使用する](#%E3%82%B3%E3%83%B3%E3%82%BD%E3%83%BC%E3%83%AB%E3%81%A7vim%E3%82%92%E4%BD%BF%E7%94%A8%E3%81%99%E3%82%8B)
- [日本語入力(IM)自動オン/オフ](#%E6%97%A5%E6%9C%AC%E8%AA%9E%E5%85%A5%E5%8A%9Bim%E8%87%AA%E5%8B%95%E3%82%AA%E3%83%B3%E3%82%AA%E3%83%95)
- [SKK](#skk)
- [+perl / +python / +python3 / +ruby / +lua](#perl--python--python3--ruby--lua)
- [Core Textレンダラ](#core-text%E3%83%AC%E3%83%B3%E3%83%80%E3%83%A9)
- [文字間幅](#%E6%96%87%E5%AD%97%E9%96%93%E5%B9%85)
- [ウインドウ拡大](#%E3%82%A6%E3%82%A4%E3%83%B3%E3%83%89%E3%82%A6%E6%8B%A1%E5%A4%A7)
- [Lionフルスクリーン](#lion%E3%83%95%E3%83%AB%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%BC%E3%83%B3)
- [ctags](#ctags)
- [印刷](#%E5%8D%B0%E5%88%B7)
- [起動時にクラッシュする](#%E8%B5%B7%E5%8B%95%E6%99%82%E3%81%AB%E3%82%AF%E3%83%A9%E3%83%83%E3%82%B7%E3%83%A5%E3%81%99%E3%82%8B)

---

## MacVim-KaoriYaとは ##

  * [Mac OS X 用 Vimのいろいろ](Difference)
  * [MacVimとMacVim-KaoriYaの違い](DiffMacVimVsMacVimKaoriYa)

をご覧ください


---

## インストール先 ##

アプリケーションフォルダ以外の場所に置いても動作するようになっています。



---

## アンインストール ##

  * アプリケーションフォルダのMacVimアイコン
  * ホームフォルダ/ライブラリ/Preferences/org.vim.MacVim.plist
を削除します。



---

## vimrc/gvimrc ##

GUIに関係しない設定、たとえば tabstop, shiftwidth, expandtab, wrap, showmatch などの設定はホームフォルダ/.vimrc(~/.vimrc)にて設定します。

GUIに関する設定、たとえば columns, lines, guioptions, transparency, antialias, colorscheme などの設定は ホームフォルダ/.gvimrc(~/.gvimrc)にて設定します。

**MacVim.app内のファイルを変更してしまうと、MacVim.appアップデート時にすべての変更が失われます。~/.vimrcと~/.gvimrcを使用してください。**

  1. MacVim.app/Contents/Resources/vim/vimrc
  1. ホームフォルダ/.vimrc または `_`vimrc
  1. MacVim.app/Contents/Resources/vim/gvimrc
  1. ホームフォルダ/.gvimrc または `_`gvimrc

の順番で読み込まれます。読み込まれたスクリプトは

> [:scriptnames](http://www.ac.cyberhome.ne.jp/~yakahaira/vimdoc/repeat.html#:scriptnames)

にて確認できます。

MacVim(含MacVim-KaoriYa)かどうかを判別するには

```
has('gui_macvim')
```

を使用します。

MacVim-KaoriYaかどうかを判別するには、上記に加えて、

```
has('kaoriya')
```

を使用します。

```
has('gui_running')
```

で、GUI動作中(MacVim.app実行中)かどうか判別できます。



---

## 香り屋版の情報 ##

MacVim-KaoriYaは、[香り屋版パッチ](http://d.hatena.ne.jp/thinca/20090619/1245338963)が統合されています。

Scratchバッファプラグインの動作がおかしいなどの場合は、ホームフォルダ/.vimrcまたは `_`vimrcで、香り屋版のコマンド類を読み込まないように設定します([http://www.serendip.ws/archives/1687](http://www.serendip.ws/archives/1687))

```
let plugin_cmdex_disable = 1
```

香り屋版のvimrc, gvimrcを読ませないようにするにはこちら → [MacVim-Kaoriyaでデフォルトのvimrcとgvimrcを読まないようにする http://relaxedcolumn.blog8.fc2.com/blog-entry-153.html](http://relaxedcolumn.blog8.fc2.com/blog-entry-153.html)



---

## migemo検索 ##

```
g/ 順方向migemo検索
g? 逆方向migemo検索
```

(香り屋版パッチの機能です)



---

## ツールバー ##

ツールバーを非表示にしたい場合は
```
set guioptions-=T
```

ツールバーを表示したい場合は
```
set guioptions+=T
```



---

## 半透明 ##

ウインドウを半透明にしたい場合は
```
set transparency=10    (不透明 0〜100 透明)
```

**半透明にならずカーソル表示などの残像が出るような場合は、MacVimメニューの「環境設定」「詳細」の「Core Textレンダラを使用する」「インラインインプットメソッドを使用する」を両方チェックする必要があります。**


---

## 言語環境 ##

OS Xの言語設定が日本語の場合、日本語環境で起動し、それ以外の時は英語環境で起動します。


---

## 文字コード判別 ##

[gauche\_guess](http://yukihiro.nakadaira.googlepages.com/#chardet) により、自動的に文字コードの判別を行います。

fileencodings(fencs) は設定不要です。.vimrcなどでfileencodings(fencs)を設定すると文字コード判別が動作しなくなります。



---

## コンソールからMacVim.appを起動する ##

Terminal.appやiTerm.appからMacVim.app (GUI)を起動する場合は、mvimシェルスクリプトを使用します。

```
$ /Applications/MacVim.app/Contents/MacOS/mvim
```

GUIでvimdiffを起動するにはmvimdiffを使用します。

```
$ /Applications/MacVim.app/Contents/MacOS/mvimdiff file1 file2
```

/Applications/MacVim.app/Contents/MacOSにパスを通すと便利です。


---

## コンソールでVimを使用する ##

Terminal.appやiTerm.app上でGUIのMacVim.appではなくVimを使用する場合は、Vimを直接実行します。

```
$ /Applications/MacVim.app/Contents/MacOS/Vim
```

> [mvimシェルスクリプト](http://github.com/splhack/macvim/raw/master/src/MacVim/mvim)

たとえばzshのエイリアスで、

```
alias vi='env LANG=ja_JP.UTF-8 /Applications/MacVim.app/Contents/MacOS/Vim "$@"'
```

などとすると vi ファイル名 で使用できます。デフォルトのvimrcを読み込ませたくない場合は、

```
alias vi='env LANG=ja_JP.UTF-8 /Applications/MacVim.app/Contents/MacOS/Vim -u $HOME/.vimrc "$@"'
```

とすると良いでしょう。

[MacVim.app(GUI)実行時とコンソール実行時の違い](DiffMacVimVsMacVimKaoriYa)



---

## 日本語入力(IM)自動オン/オフ ##

GUIのMacVim.appで使用する場合、入力モードから抜ける時、入る時などに、自動的に日本語入力(IM)をオフにする機能が入っています(iminsertなどに反映されます)。

自動的に日本語入力(IM)をオンにする機能を有効にするには

```
set noimdisableactivate
```

を設定し、自動的に日本語入力(IM)をオン/オフにする機能すべてを禁止するには

```
set imdisable
```

を設定してください。

コンソールで使用する場合は、KeyRemap4MacBookを使うと便利でしょう。[http://d.hatena.ne.jp/r7kamura/20110217/1297910068](http://d.hatena.ne.jp/r7kamura/20110217/1297910068)


---

## SKK ##

```
inoremap <silent> <C-j> <C-^>
```

を設定すると良いでしょう。



---

## +perl / +python / +python3 / +ruby / +lua ##

デフォルトで10.8 Mountain Lionまたは10.9 Mavericksの標準パスからperl/python/rubyのdylibを動的に読み込みます。Luaは内蔵luajitのdylibを動的に読み込みます。

Homebrewなどのdylibを使用したい場合は .vimrc にて

```
let $PERL_DLL = "/usr/local/lib/perl5/5.12.0/darwin-2level/CORE/libperl.dylib"
let $PYTHON_DLL = "/usr/local/lib/libpython2.7.dylib"
let $PYTHON3_DLL="/usr/local/Cellar/python3/3.3.0/Frameworks/Python.framework/Versions/3.3/Python"
let $RUBY_DLL = "/usr/local/lib/libruby.1.8.dylib"
let $LUA_DLL="/usr/local/Cellar/lua52/5.2.1/lib/liblua.dylib"
```

のように指定します。20140501版以降perl5.12.x, python2.7, python3.4, ruby2.1.x, ruby1.8.x, lua 5.1.x, lua 5.2.x, luajit 2.0.3と互換性があります。

非互換のものは[ソースコードからビルドする](Building)ことで使用できます。



---

## Core Textレンダラ ##

メニューバーの「MacVim」「環境設定…」より「詳細」タブにて

```
Core Textレンダラを使用する
```

チェックボックスをONにすると、Core Textレンダラにより、標準状態より高速に動作します。3本指ダブルタップによる辞書ポップアップができなかったり、表示上の問題がある可能性もありますが、ほぼ問題なく使用できます。



---

## 文字間幅 ##

Terminal.appなどでdefaultsコマンドにて設定できますが、日本語環境では表示が不完全です。

```
defaults write org.vim.MacVim MMCellWidthMultiplier 0.8
```



---

## ウインドウ拡大 ##

「ウインドウ」「拡大」にて横方向も拡大したい場合に設定します。

```
defaults write org.vim.MacVim MMZoomBoth -boolean YES
```



---

## Lionフルスクリーン ##

Lionのフルスクリーン機能ではなく、従来のフルスクリーン実装を使用したい場合に設定します。

```
defaults write org.vim.MacVim MMNativeFullScreen 0
```



---

## ctags ##

[Objective-C 対応 Exuberant Ctags 日本語対応版](http://wiki.github.com/splhack/ctags-objc-ja) を同梱しています。

```
!ctags
```

などで使用できます。コマンドラインからは

```
alias ctags='/Applications/MacVim.app/Contents/MacOS/ctags "$@"'
```

などとすると良いでしょう。

[taglist.vim](http://www.vim.org/scripts/script.php?script_id=273) では以下の設定でObjective-Cに対応できます。

```
let tlist_objc_settings='objc;P:protocols;i:interfaces;I:implementations;M:instance methods;C:implementation methods;Z:protocol methods'
```


---

## 印刷 ##

デフォルトの印刷用日本語フォントは次のように設定されています。

```
set printmbfont=r:HiraMinProN-W3,b:HiraMinProN-W6
```

printmbfontには、ヒラギノフォントや小塚フォントなどのOTFを指定できます。:help printmbfontを参照。

```
set printmbfont=r:KozGoPro-Light
```

---

## 起動時にクラッシュする ##

[YouCompleteMe](https://github.com/Valloric/YouCompleteMe)をインストールしましたか? その場合.vimrcに以下の設定が必要です。

```
let g:ycm_path_to_python_interpreter = "/usr/bin/python"
```
