## 前提

エディタは好きなものを自由に使って良いものとする。
Vagrant の Synced Folderにソースコードを置き、ホスト側のエディタで開発するものとする。
ゲストのエディタを使って開発するような場合、特に難しいことはないのでここでは触れない。

## Docker for Windows

将来的には Vagrant を使わず、 Docker for Windows や Docker Toolbox などで構築することになるのかもしれないが、
現状はVagrantのboxをチーム内で共有して開発するようにしている。

## Synced Folder

標準の synced folder だとパフォーマンスが出ない & WindowsだとLinuxのシンボリックリンクが扱えないのでとても面倒臭いので、
rsync を使う。
rsyncだとゲスト側での修正がホストに反映されないが、
ホストのエディタを使って開発するような人ならゲスト側で編集したいということもないだろう。

## Git for Windows

デフォルトのインストール先は `C:\Program Files\Git`

## MSYS 2

デフォルトのインストール先は `C:\msys64`

Windows上でターミナル環境をセットアップする方法として、MSYS 2 がおすすめである。
パッケージマネージャとしてpacmanが使えるようになるのがとてもよい。
sudo する必要はなさそう。

## Git

[公式サイト](https://git-lfs.github.com/) サイトからインストーラダウンロードしてインストール

## ジャンクションの作成

Windowsではシンボリックリンクは管理者権限がないと作れないので、
代わりにジャンクションを作る。その代わり、ジャンクションはファイルには使えない。

ここではDownloadsディレクトリへのジャンクションを作成する

MSYS2ではなく、コマンドプロンプトを起動して

```
$ mklink /J C:\msys64\home\{ユーザ名}\Downloads C:\Users\{ユーザ名}\Downloads
```

## 手順

* 公式のインストーラで各種インストール
  * Virtualbox
  * Vagrant
  * MSYS 2
  * Git for Windows
  * Git LFS
  * 必要ならGUIのGit Client。SourceTree辺りか？
* MSYS2 のpacman でインストール
  * rsync
  * openssh
  * vim
  * tmux
* .bash_profileを編集して vagrant へのPATHを通す
* コマンドプロンプトでジャンクションの作成
* MSYS2のターミナルを2つ起動
  * 片方で vagrant rsync-auto を実行
  * もう片方で vagrant sshしてアプリケーションを起動