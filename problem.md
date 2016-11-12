## MSYS 2 上の制約

### pip install できない

```
$ pacman -S mingw64/mingw-w64-x86_64-python2-pip
```

で python 2 と pip がインストールされるが

```
$ pip install --upgrade pip
```

でPermission Error

### Ansible が使えない

AnsibleはWindowsをcontrol machineとしてはサポートしていない。

### pyenv使えない(多分)

公式にはサポートしていないし、 buildに必要なものを pacmanでインストールできる気がしない。

## vim のLua拡張が使えない

```
$ pacman -S vim
```

でインストールしたvimはpython拡張は有効だったけど、lua拡張は有効じゃなかった。
これは [gvimインストール](https://www.kaoriya.net/software/vim/)すればよいか。