## 前提

エディタは好きなものを自由に使って良いものとする。
Vagrant の Shared Folderにソースコードを置き、ホスト側のエディタで開発するものとする。
ゲストのエディタを使って開発するような場合、特に難しいことはないのでここでは触れない。

## Docker for Windows

将来的には Vagrant を使わず、 Docker for Windows や Docker Toolbox などで構築することになるのかもしれないが、
現状はVagrantのboxをチーム内で共有して開発するようにしている。

## Shared Folder

標準の shared folder だとパフォーマンスが出ない & WindowsだとLinuxのシンボリックリンクが扱えないのでとても面倒臭いので、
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

幾つか方法がある

* MSYS 2 で `pacman -S git`
* [公式サイト](https://git-scm.com/)からインストーラダウンロードしてインストール
* [Git for Windows](https://git-for-windows.github.io/)

MSYS 2 でインストールするのが一番オススメ。

```
$ pacman -S git
```


## Git LFS

MSYS 2 の pacman だと git-lfsインストールできない?

[公式サイト](https://git-lfs.github.com/) サイトからインストーラダウンロードしてインストール

## 手順

* Virtualboxをインストール
* Vagrantをインストール
* MSYS 2 をインストール
* git をインストール
*

## Dependencies

* [Git Bash](https://git-for-windows.github.io/)
* [Git LFS](https://git-lfs.github.com/)
* rsync
* [Vagrant](https://www.vagrantup.com/)
* [Virtualbox](https://www.virtualbox.org/wiki/Downloads)
* [MSYS 2](http://msys2.github.io/)
  * [MSYS2における正しいパッケージの更新方法 | Qiita](http://qiita.com/k-takata/items/373ec7f23d5d7541f982)
  * [MSYS2で快適なターミナル生活 | Qiita](http://qiita.com/Ted-HM/items/4f2feb9fdacb6c72083c)



### rsync