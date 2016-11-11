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

## Dependencies

* [Git Bash](https://git-for-windows.github.io/)
* [Git LFS](https://git-lfs.github.com/)
* rsync
* [Vagrant](https://www.vagrantup.com/)
* [Virtualbox](https://www.virtualbox.org/wiki/Downloads)

### rsync

* http://msys2.github.io/
* http://qiita.com/hadakadenkyu/items/e5b4a9fbd510e12ab1ac
* http://camisoul.blogspot.jp/2015/10/msys2.html