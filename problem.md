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
