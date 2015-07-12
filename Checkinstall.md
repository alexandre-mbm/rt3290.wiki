Empacotamento simples para Ubuntu 15.04 _vivid_.

```console
$ sudo apt-get install git
$ sudo apt-get install checkinstall
```

```console
$ git clone -b source_rtbth-3.9.3-patched_checkinstall https://github.com/alexandre-mbm/rt3290.git
Cloning into 'rt3290'...
remote: Counting objects: 72, done.
remote: Compressing objects: 100% (52/52), done.
remote: Total 72 (delta 19), reused 64 (delta 14), pack-reused 0
Unpacking objects: 100% (72/72), done.
Checking connectivity... done.
$ cd rt3290/
$ make
...
$ ./checkinstall.sh
$ ls *.deb
rtbth_3.9.3-patched-1_amd64.deb
```

```console
$ sudo dpkg -r rtbth
$ sudo dpkg -i rtbth_3.9.3-patched-1_amd64.deb
```