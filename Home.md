# Welcome to the V-IsioDev wiki!
このリポジトリは、V-Isioの開発

# History
2015-06-13 V-Isio公開のため、開発リポジトリ(V-IsioDev)を分離、インストーラをV-Isioから公開

# Ubuntuへのインスト
環境は ubuntu 15.10 64bit
なお、下記は必要に応じて su 権限で行います。

1. alien パッケージをインストール
$ apt-get install alien dpkg-dev debhelper build-essential

2. alien で rpm 形式のパッケージを deb 形式に変換
　(成功すると visio_2.3-2_amd64.deb ができます)
$ alien Visio_2_3_1.x86_64.rpm

3. deb パッケージをインストール
$ dpkg -i visio_2.3-2_amd64.deb

4. NVIDIA Cg Toolkit のインストール
$ dpkg -i Cg-3.1_April2012_x86_64.deb

5. シンボリックリンクの作成
このまま Visio を実行すると
$ ./Visio: error while loading shared libraries: libtiff.so.3: cannot
open shared object file: No such file or directory
と怒られますので、libtiff.so.* を適当に探し
シンボリックリンクを作成します。
> 
$ find . -name libtiff.so.*
$ ./usr/lib/x86_64-linux-gnu/libtiff.so.5
$ ln -s /usr/lib/x86_64-linux-gnu/libtiff.so.5
/usr/lib/x86_64-linux-gnu/libtiff.so.3
> 

6. Visio 実行
$ ./Visio