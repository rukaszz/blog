---
layout: post
title:  "Linuxお引越しログ"
date:   2025-08-16T14:25:52-05:00
author: rukaszz
categories: [linux]
tags: [linux]
permalink: /posts/linux
---

# Linuxお引越しログ

## 概要

学生時代から使っていたノートPCのファンがイカれました．愛着があったので修理でもしようかと思いましたが，壊したら嫌ですしノートPCの基盤というか中身の修理はハードルが高いイメージなので，いい機会ですし買い換えることにしました．

スペックは高めなノートPCで，購入の数ヶ月前に出た新作でした．新規のPCへデータを移すわけですが，環境の再構築がめんどくさいです．私の理想としては，新PCへデータを移したら旧PCでやっていた作業を即座に再現できることが理想です．そのためにclonezillaというソフトウェアを用いて，クローンを新PCへ移植することにしました．clonezillaで旧PCのクローンを作成→クローンを新PCのへ移植→新PCを起動，というプランを立てて始めました．

結局プラン通りに行かず非常に苦労しましたので，備忘録というかログとして残しておき，過去に学ぶ賢者のために少しでも役に立つような記事にしたいと思います．

## clonezillaでクローンを作る

### clonezillaとは

オープンソースのディスククローンソフトウェアです．HDDなどのストレージデバイスをまるごとコピーしたりイメージとしてコピーして保存したりすることができます．これによってシステムのバックアップやドライブの交換が効率的にできて，端末だけでなくサーバで起動すれば複数のクライアントの処理もできますが，今回は個人の端末1台をクローニングします．

いろんなファイルシステムに対応しているのも嬉しいポイントで，ext4(Linux系)やNTFS，exFAT(Windows)に対応してます．USFドライブなどに焼くことで起動し，表示されるメニューに従ってクローンを作っていきます．

基本的には

1. clonezillaをメディアに焼く
2. bootメニューから起動するように設定を変更
3. Clonezillaを起動
4. 言語選択〜初心者モードとか選ぶ
5. ソースドライブとターゲットドライブを選んでクローンを作成
6. 終了

表示される文言に従って操作すれば問題ないかと思います．

そんなclonezillaですが，私の場合は購入したPCが最新すぎて復旧時，安定版では起動しないというトラブルがありました．その辺りはもう柔軟に対応するしか無いですね．

### clonezillaで復旧

兎にも角にもclonezillaをダウンロードします．

[clonezilla](https://clonezilla.org/downloads.php#google_vignette)

CPUのアーキテクチャは適切に選びます．amd64だったりx86だったり．ファイルタイプはisoを選んで，ダウンロードしたらUSBへ焼きます．

iso形式で焼ければなんでもいいんですが，無難にRufusを使うのが丸いのではないでしょうか：[Rufus](https://rufus.ie/ja/)．

clonezillaがインストールしているlive USBを新しいPCに差し込んで起動しました．
こんな感じの画面になるかと思います(出典：[https://ja.wikipedia.org/wiki/Clonezilla](https://ja.wikipedia.org/wiki/Clonezilla))．

![clonezilla]({{ site.baseurl }}/assets/image/linux/Clonezilla_20250815.png)

基本は画面に従って操作をしていきます．250GBくらいのデータのクローンを作ったわけですが，1TBのUSBデバイスタイプのSSDへデータを移しました．
このSSDを今度は起動して，新PCへデータを移します．
その際はPCのブートメニューを起動して，clonezillaを焼いたメディアを起動の優先順の1番目，先頭にしておく必要があります．

この辺は移設のプロセスで，写真とか残していないので画像を掲載できなくて申し訳ないのですが，やってることはclonezillaというソフトウェアを使ったクローニングなので，基本的には画面の説明に従って進めれば問題ない......はず．

## クローン移植後の問題

ここからが本題となります．先程書いたように，私の理想としてはクローンを移植→新PC起動→旧PCでやってた作業再開，だったのですが，clonezillaさんが怖いメッセージを残していきました．

![cloning_finished]({{ site.baseurl }}/assets/image/linux/cloning_finished_20250815.png)

こちらは運良く使っていないPCで再現できたメッセージの文言ですが，次のように書かれています：

```Bash
【注意】リストアするOSがGNU/Linuxの場合，無事にOSが起動されるように，リストアされたOS中の/etc/fstabとGRUB設定ファイルの修正がおそらく必要です．
```

これについて調べてみましたが，clonezillaでストレージデバイスをまるごとクローンした場合，復元先の環境にリストアするわけです．その際に識別子(UUID)が設定と違うことがあって，そうなると起動時の設定と齟齬が出て起動できなくなる，ということを警告しているのだと思います．実際私もその事象に苦しめられました．

### BusyBoxに落ちる

さて復元作業も終わったので新PCを起動しようとした矢先，ブートメニューをいじって起動すると次のような画面になりました．

![cloning_finished]({{ site.baseurl }}/assets/image/linux/busybox_20250815.png)

initramfsという最小限のファイルシステムの機能を搭載したシステムの画面へ移りました．勉強中の身なのですがかいつまんで説明すると，Linux OSを起動させるための前段階で使われるミニシステムで，ルートパーティションをマウントしたり色々とチェックする最小限の機能の集合体らしいです．

起動にはブートローダーのGrubから渡されるようで，このあたりの説明は次の記事が詳しいです．日本語の解説のアーカイブサイトのURLも付記しておきます．

[initramfsについて](https://qiita.com/akachochin/items/d38b538fcabf9ff80531)

[initramfs](http://archive.linux.or.jp/JF/JFdocs/kernel-docs-2.6/filesystems/ramfs-rootfs-initramfs.txt.html)

この黒画面をBusyBoxといいます．Linux(UNIX)でインフラともいうべき基礎的なコマンドを詰め込んだプログラムで，単一のバイナリで提供されるため非常にコンパクトにまとまったお助けツールです．

添付した画像を見てわかるように，UUIDが見つかんないよといわれてinitramfsが起動しています．上述のclonezillaの注意書きの文章にもあるように，UUIDが変わってしまって見つからないと __推測できます__．ブートがうまくできるように設定を見直す必要があります．リストアしたPCにあるUbuntu OSが起動しないので，新しくUbuntu OSが焼かれているLive USBを用意して復旧させていきます．

## Live USBによる復旧作業

### 現状の確認

幸いなことにLive USBによるUbuntuの起動は問題なく行えました．まず確認するべきはマウントするメディアが認識できるかでしょう．

```Bash
lsblk -f 
```

lsblkコマンドはlsという文字がついていることからもわかるように，一覧表示を行うコマンドです．「LiSt BLocK devices」を略したコマンドで，ブロックデバイス(HDDやSSDなど)の一覧を出力するコマンドです．

よく使うオプションとしては次のものがあるでしょうか：

- -A：空のデバイスを表示しない
- -J：JSON形式で出力する
- -a：全デバイスの表示
- -f：ファイルシステムの情報を出力する
- -o：出力する列を指定する

-fオプションでUUIDを確認したり，「-o NAME,HCTL,SIZE,MODEL」などで情報を確認します．この辺りはディストリビューションによって若干差異があると思いますので，実際に実行してみるのが良いでしょう．

出力例：

```Bash
nvme0n1       259:0    0 953.9G  0 disk 
├─nvme0n1p3 259:1    0     1G  0 part /boot/efi
└─nvme0n1p4 259:2    0 952.8G  0 part /
...
```

lsblkコマンドでパーティションを確認すると，「nvme0n1」というパーティション群が確認できました．よくあるsdaはSATAインタフェースを使うデバイスにつけられるものです．私のPCではpcieインタフェースを使ったSSDを用いていることがわかります．

※pcie：PIC-Expressといい，グラフィックボードなどの接続に使われるシリアルインタフェース．

clonezillaでクローンしたデータが入っているパーティションを確認できました．Live USBでOS Ubuntuを起動しているとき，USBメディアもlsblkの結果に表示されるかと思います．この辺はサイズや「/boot/efi」などのFAT32でフォーマットされたシステムパーティションの存在で区別するしかないと思います．

クローンしたデータがあるパーティションは確認できたので，このパーティションをブートローダーが読み込んで，ルートパーティションをマウントできるように設定を見ていきます．

#### /boot/efi とは

EFIシステムパーティションです．UEFI対応のファームウェアが起動時に読み込むブートローダーやドライバ，設定ファイルなどブートに必要な諸々が入っているパーティションです．UEFIベースのマシンであればこのディレクトリが必須です．サイズとしては大きくても500MBくらいでしょうか．
ルートパーティション(/)と切り離されているので，OSが再インストールされてもブートできます．セキュアブートの証明書なども配置されています．

### Grubとは

Grubとは，Grand Unified Bootloaderの略らしいです．ブートローダーでありPCが起動したとき，OSを選びカーネルをロードし，起動させる一連のブートプロセスを行ってくれます．真価を発揮するのはマルチブート環境とかでしょうか．起動時にGrubメニューが表示されて起動させるOSを選ぶとか，そんな使用法かと思います．今回の例では，Grubの設定を見直して復旧させたルートパーティションの起動を試みます．

起動プロセスの大まかな概要：

1. 電源ON
2. BIOS/UEFIなどファームウェアの初期化
3. BIOS/UEFIがGrubを起動
4. GrubメニューからOSやカーネルを選び起動
5. カーネルのイメージをロード
6. 制御をカーネルへ移管

### Grubのをさわる

さて復旧させたルートパーティション(nvme0n1)にある，Grubの設定を見ていきます．現在はLive USB上でマシンを動作させているため，リストアしたストレージデバイスへアクセスしなければなりません．

以下を実行し，nvme0n1をマウントして中身を覗いていきます．

```Bash
sudo mount /dev/nvme0n1p5 /mnt
sudo mount /dev/nvme0n1p1 /mnt/boot/efi
sudo mount --bind /dev /mnt/dev
sudo mount --bind /proc /mnt/proc
sudo mount --bind /sys /mnt/sys
sudo chroot /mnt
```

ここで，nvme0n1p5はルートパーティションでデータが入っている今回の主役です．nvme0n1p1はEFIシステム用のパーティションです．grubを修正するためにこちらもマウントしなければなりません．
その他にいくつかのファイルシステムをマウントしてます．これはなぜ行うのでしょうか．なお，バインドマウント(--bind)とは，「参照」するマウントであり，ことなるディレクトリから同じデータへアクセスしたい場合などによく使われます．ディレクトリの構造とかを変更させずに情報共有ができて便利です．

※ちなみに，一括で設定することもできます：

```Bash
for i in /dev /proc /sys /run
> do sudo mount --bind $i /mnt$i
> done
```

#### /dev

デバイスファイルともスペシャルファイルとも言い，システムに接続されたデバイスに対応するファイルです．普通にファイルみたく扱えますが，実際にはデバイスドライバのインタフェースです．要はデバイスとマシンをつなぐための仮想的なファイルシステムもどきということです．デバイスドライバがシステムコール(open()やclose()など)に対応する統一的なインタフェースを提供するのですが，その入口が/devにある仮想的なファイル群です．/dev/nullや疑似乱数生成器といったリソースへのアクセスにも使われます．ハードウェアのアクセスがデバイスファイルとしてアクセスできるようになります．

かつては/devには大量のデバイスファイルがあったそうですが，今はudevという動的なデバイス管理をしています．Userspace /devでudevです．/devのデバイスファイルを動的に作成します．例えばUSBメモリがマシンに接続されると，カーネルは新しいデバイスの存在を検知して，イベント(uevent)を発行し，udevがueventを受け取ってデバイスファイルを作ります．

これをマウントすることで，実際のディスクやシリアルポート，仮想的なポートへもアクセスできるようになります．

#### /proc

カーネルがエクスポートするプロセスやシステムの情報を，階層的に持っている仮想的なファイルシステムです．Linuxカーネルが認識しているデバイスに関する情報の一部は，/procデバイスが持っています．その他，プロセスに関係するカーネルの情報へアクセスするために使われます．カーネル内のデータをファイルやディレクトリとして公開する擬似的なファイルシステムで，ここにあるファイルは基本的に読み書き可能です(書き込みは特権ユーザでないと無理ですが)．

プロセスに関する情報は/proc/PIDにあります．PIDはプロセスのIDなのでpsコマンドで確認するなどして調べます．

- /proc/PID/cmdline：プロセスを起動した際のコマンド行があります
- /proc/PID/root：そのプロセスにとってのルートディレクトリへのシンボリックリンク．chrootしていると変わる場合があるが，通常は「/」

#### /sys

sysfsであり，カーネル内部のオブジェクトへアクセスするための仮想的なファイルシステムで，カーネルへ触るためのインタフェースでもあります．デバイスドライバやカーネルとやり取りしたり設定するためのインタフェースであり，Windowsでいうならコントロールパネルです．

よく使うディレクトリとしては次のようなものがあります：

- /sys/devices：物理的なデバイスを木構造で管理するオブジェクト
- /sys/block：ブロックデバイス(HDDなど)の一覧があります
- /sys/kernel：カーネル全体の設定や統計情報，firmwareの情報があります
- /sys/class：ネットワークインタフェースの確認とかに使います

例えばこんな感じで，ネットワークインタフェースの状態を確認できます：

```Bash
cat /sys/class/net/lo/carrier
```

#### /run

システムが起動した初期から使える一時的なデータ領域として定義されている仮想ファイルシステム領域で，プロセスIDのファイル，ソケットなど，デーモンが実行中に共有し管理する情報が入っています．メモリ上に展開される，つまりRAM上にあるので高速で，しかも起動時に初期化されるため常にまっさらな状態で使えます．

#### /mnt

その名の通り，一時的にファイルシステムをマウントするためのディレクトリです．マウントとはストレージデバイスなどにあるファイルシステムを，システムのディレクトリの木構造へ組み込むことです．マウントすることで，そのマシンはストレージデバイスのファイルへアクセスすることができるようになります．

#### chroot

chrootはchange rootのことで，文字通りルートディレクトリを変更するコマンドです．通常のシステムは「/」を絶対パスの起点としていますが，これを変更します．つまり，

```Bash
sudo chroot /mnt
pwd
```

とすると，「/」と表示されますが，実際に確認できるのは/mnt配下にあるディレクトリのみになります．ルートディレクトリ，つまり階層構造の一番上が変更され絶対パスがすべてこの変えたルートディレクトリを起点にするため，このルートディレクトリの外へはアクセスできなくなります．これをchroot監獄とかいいます．

ちなみにftpサーバは匿名ログインを許可する場合に，chroot()を実行してプロセスのルートディレクトリを変更するそうです．
なお，通常はchroot()の前後でchdir("/")を実行して，プロセスのカレントワーキングディレクトリを変更します(chroot外のプロセスが生き続けるため)．

#### Grubの修整

chrootで入ったパーティションは復旧させたやつなので，lsコマンドでhomeディレクトリを除くと，復旧されたデータがあることがわかります．しかし今回の目的はあくまでもそのパーティションでbootできるようにすることです．そのためにGrubをいじっていきます．

chroot環境で次を実行しました．

```Bash
grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=ubuntu
```

すると．

EFI variables are not supprted on this system

というエラーがでました．このシステムはEFIをサポートしてません，ということですがブートメニューが明らかにUEFIなのでその可能性は低いです．これはefivarsというモジュールが見つからないので怒られています．

対処するために、

```Bash
exit
```

で一度chroot環境から抜けて、

```Bash
sudo mount --bind /sys/firmware/efi/efivars /mnt/sys/firmware/efi/efivars
```

を実行しました。前述のするとコマンドが通ったので、update-grubを行い変更を適用させました．
これは「/sys/firmware/efi/efivars」を「/mnt」配下へ再マウントした，ということです．
「/sys/firmware/efi/efivars」はUEFIファームウェアが持っている設定情報があるインタフェースで，ブート順序などが保持されています．
Linuxではこのインタフェースを通じて，efibootmgrなどでUEFIの設定をいじります．

```Bash
sudo chroot /mnt
grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=ubuntu --recheck
update-grub
```

「grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=ubuntu --recheck」はUEFIでGrubのブートローダーをインストールするためのもので，「--target」でアーキテクチャを，「--efi-directory」でEFIのシステムパーティション(EFIのバイナリが置かれる場所)を，「--bootloader-id」でブートエントリー名をしていします．これを実行すると，Grubの設定が適切な場所に配置されます．このコマンド実行のために，efivarsをマウントしたわけです．

#### 起動時の設定を確認

さて，これでとりあえずGrubの修整はできました．単なるGrubの修整であればこれでいいんですが，起動しなかったら困るので設定も一通り確認してみます．

```Bash
# エントリの確認
efibootmgr -v

> BootCurrent: 0002 ←これはLive USBのもの
> Timeout: 1 seconds
> BootOrder: 0001, 0002
> Boot0001* ubuntu        HD(1,MBR,0x2961deb,0x800,0x100000)/File(\EFI\ubuntu\grubx64.efi)
> Boot002* UEFI: USB DISK 3.0 PMAP, Partition 2 PciRoot(0x0)/Pci(0x14,0x0)/USB(12,0)/HD(2,GPT,b0ef6ca3-60d1-4a21-9898db-17c385a8b6f8,0xbce0b4,0x27a0)..BO
```

どうやら通常のEFIシステムであまり使っていない、MBR形式(2TBまでパーティション管理ができるタイプ)らしい．古いデータから復旧させたのでこの形式なんだと思います．個々は一旦スルーします．
MBRなのでEFIがブートしない可能性がある?のかなとか思いましたが，引き続き確認していきます．

```Bash
# パーティションの確認
sudo parted /dev/nvme0n1 print
partition table: msdos
```

やはりMBR形式ですが，ただEFIエントリとして正しく認識されているようなので現状問題なさそう．

EFIのパーティションを確認してみます：

```Bash
ls -R /mnt/boot/efi/EFI

/mnt/boot/efi/EFI:
BOOT ubuntu

/mnt/boot/efi/EFI/BOOT
BOOTX64.EFI

/mnt/boot/efi/EFI/ubuntu:
grub.cfg grubx64.efi
```

構成としては問題なさそうです．
セキュアブート関連で起動がうまく行かなかった可能性を考慮し，設定を確認しました．
セキュアブートは無効化されています．これはUEFIメニューでの設定と一致しています：

```Bash
mokutil --sb-state: 
SecureBoot diabled
```

現状を再確認してみる：

```Bash
sudo blkid: 
/dev/nvme0n1p1: UUID="EABB-E396" BLOCK_SIZE="512" TYPE="vfat" PARTUUID="02961deb-01"
/dev/nvme0n1p5: UUID="2a92b7e7-dcc9-4cac-a9f4-b52d715f2b30" BLOCK_SIZE="4096" TYPE="ext4" PARTUUID="02961deb-05"

sudo chroot /mnt
nano /etc/fstab:
... # 一部略
# / was on /dev/sda5 during installation
<file system>	<mount point>	<type>	<options>	<dump>	<pass>
UUID=2a92b7e7-dcc9-4cac-a9f4-b52d715f2b30	/		ext4	errors=remount-ro 0	1
# /boot/efi was on /dev/sda1 during installation
UUID=EABB-E396	/boot/efi	vfat	umask=0077	0	1
/swapfile		none	swap	sw	0	0
```

UUIDなどは一致しており、問題なさそうです．

→念のため、initramfsを再生成します．

```Bash
sudo chroot /mnt
update-initramfs -u
update-grub
```

```bash
cat /boot/grub/grub.cfg | grep nvme
```

を確認し、UUIDがnvme0n1p5のものであることを確認しました．

また、/bootにinitrd.imgやinitrd.img-XXXがあることを確認し、さらにvmlinuzやvmlinuz-xxxも存在していることを確認した。

これでとりあえずLive USBでできることはしました．ひとまずシャットダウンして、起動するか確認してみます．

```Bash
poweroff
```

PC起動→grubメニューが起動→ubuntuを選んでeキー押下→rootdelay=10
それでもinitramfsへ落ちてしまい絶望しました．

initramfsで何点か確認しました：

```bash
blkid
ls /dev
```

の2つを実施しても、nvme0n1やUUIDなどが表示されなかった→bootの段階でこのパーティションnvme0n1が認識されていないので，bootできずBusyBoxへ落ちたと考えられます．

となると考えられるのは，現状のカーネル(nvme0n1のもの？)がnvmeをサポートしていない可能性が高そうです．

今回はここまでとして，次回はnvmeを読み込めるようにドライバをなんとかインストールした件について，解説していきます．

再度live usbで確認していく

上記の手順でchrootへ入る

ls /lib/modules/$(uname -r)/kernel/drivers/nvme/

でカーネルのドライバーを確認。
→/lib/modules/6.11.0-17-generic/kernel/drivers/nvme/
は無いといわれた。
一番数字が大きいディレクトリで調べる
ls /lib/modules/5.15.0-139-generic/kernel/drivers/nvme/

host target

しか表示されなかった。

6.11.0.17-genericへドライバーをインストールする。
E: Unable to package云々が表示された
6.11系は安定版ではなく、公式レポジトリからダウンロードできない可能性が高い？


modprobe nvme
を実行すると、
modprobe: FATAL: Module nvme not found in directory /lib/modules/6.11.0-17-generic

と表示された。

initramfsで、nvme.koを持っているカーネルのバージョンを調べる。

find /lib/modules -type f -name 'nvme.ko'：
/lib/modules/5.4.0-216-generic/kernel/drivers/nvme/nvme.ko
/lib/modules/5.15.0-138-generic/kernel/drivers/nvme/nvme.ko
/lib/modules/5.15.0-139-generic/kernel/drivers/nvme/nvme.ko

が表示された。

最も新しいであろう最新版、5.15.0-139を使う。

ls /boot | grep 5.15.0-139
で確認した結果、イメージがあることを確認。

initramfsを再生成：
update-initramfs -c -k 5.15.0-139-generic
update-grub

それでもinitramfsへ落ちた。

ドライバの再確認を行う。
デバイスの確認：
lsblk -f
blkid
ls /dev/nvme*
のすべてでnvmeデバイスの存在が確認できた

ドライバのロード確認：
modprobe nvme
modprobe nvme_core

この2点は出力が返ってこなかった

sudo dmesg | grep nvme
[0.997106] nvme nvme0: pci function 10000:e1:00.0
[0.997147] nvme 10000:e1:00.0 PCI INT A: no GSI
[1.020683] nvme nvme0: allocated 64MiB host memory buffer.
[1.035462] nvme nvme0: 16/0/0 default/read/poll queues
[1.265959] EXT4-fs (nvme0n1p5): unmounting filesystem 2a92b7e7-dcc9-4cac-a9f4-b52d715f2b30 ro with ordered data mode. Quota mode; none.
[1.266858] EXT4-fs (nvme0n1p5): unmounting filesystem 2a92b7e7-dcc9-4cac-a9f4-b52d715f2b30
[19.889591] block nvme0n1: No UUID available providing old NGUID
[80.579242] block nvme0n1: the capability attribute has been deprecated. 
[149.078262] nvme nvme0: I/O tag 641 (d281) QID 4 timeout, completion polled
が返ってきた。

内容を確認すると、nvmeデバイスの認識はされてそうである。
[149.078262] nvme nvme0: I/O tag 641 (d281) QID 4 timeout, completion polled
にあるように、I/Oで問題があるように見える。

nvmeデバイスの初期化が遅れている、initramfsの起動タイミングが早すぎる、I/O遅延やエラー、カーネルとnvmeの相性などがある

grubを編集して起動に遅延を設ける。grubメニューでcを押下。
rootdelay=20 nvme_core.default_ps_max_latency_us=0

nvme_core.default_ps_max_latency_us=0
は省電力モードによる不安定性に対処するコマンド

上記のrootdelay=20...でもダメ

rootwaitで行けたという記事を見つけたのでやってみた：
https://gihyo.jp/lifestyle/serial/01/ganshiki-soushi-2/0001

rootwait nvme_core.default_ps_max_latency_us=0

これでもinitramfsに落ちた


initramfsでモジュールの読み込みを確実にする方法を実施してみる

1. live USBで起動
2. chrootで入るところまでやる
3. nano /etc/initramfs-tool/modulesを実行
modulesはテキストファイルで、起動時のinitramfs、つまり初期RAMに組み込むモジュールを選択する
4. /etc/initramfs-tool/modulesに追記
nvme-core
nvme
5. ctrl + O -> enter -> ctrl + Xで上書き保存

これで確実にnvmeのドライバが組み込まれ、デバイスが検知されるかもしれない。

ダメだったので、状況を整理するためにいくつかのコマンドをinitramfsで実行する：

1. lsmod | grep nvme
→lsmodが見つからなかった
2. modprobe nvme_core
→出力無し
3. modprobe nvme
→出力無し
4. ls /dev/nvme*
→No such file or directory
5. cat /proc/partitions
→major minor #blocks name
6. dmesg | grep -i nvme
→出力無し
7. cat /proc/cmdline
→BOOT_IMAGE=/boot/vmlinuz-5.15.0-139-generic root=UUID=2a92b7e7-dcc9-4cac-a9f4-b52d715f2b30 ro quiet splash rootdelay=20 nvme_core.default_ps_max_latency_us=0
8. cat /etc/initramfs-tools/modules
→initramfs-tools/modulesディレクトリが無い
9. chroot環境で次のコマンドを実行
lsinitramfs /boot/initramfs-*.img | grep nvme
→/usr/bin/unmkinitramfs: 64: cannot open /boot/initramfs-*.img: No such file
/usr/bin/unmkinitramfs: 57: cannot open /boot/initramfs-*.img: No such file
/usr/bin/unmkinitramfs: 38: cannot open /boot/initramfs-*.img: No such file
cpio: premature end of archive
10. chroot環境外で次を実行した：
ls /mnt/boot | grep initrd
initrd.img
initrd.img-5.15.0-138-generic
initrd.img-5.15.0-139-generic
initrd.img-5.4.0-216-generic
initrd.img.old
11. lsinitramfs /mnt/boot/initrd.img-5.15.0-139-generic | grep nvme
→/usr/bin/unmkinitramfs: 64: cannot open /boot/initrd.img-5.15.0-139-generic: No such file
/usr/bin/unmkinitramfs: 57: cannot open /boot/initrd.img-5.15.0-139-generic: No such file
/usr/bin/unmkinitramfs: 38: cannot open /boot/initrd.img-5.15.0-139-generic: No such file
12. chrootの環境で次のコマンドを実施：
cat /etc/initramfs-tools/modules
→# List of 
  ...
  # sd_mod
nvme_core
nvme
・cat /etc/initramfs-tools/initramfs.conf | grep -MODULES=
→MODULES=most
13. BusyBox上(initramfs上)で次を実施：
・cat /proc/modules | grep nvme
→nvme 49152 0 - Live 0xffffffffc0341000
nvme_core 135168 1 nvme, Live 0xffffffffc37c000

・find /lib/modules -type f | grep nvme
→/lib/modules/5.15.0-139-generic/kernel/drives/nvme/target/nvmet.ko
/lib/modules/5.15.0-139-generic/kernel/drives/nvme/target/nvmet-tcp.ko
/lib/modules/5.15.0-139-generic/kernel/drives/nvme/target/nvmet-rdma.ko
/lib/modules/5.15.0-139-generic/kernel/drives/nvme/target/nvmet-fc.ko
/lib/modules/5.15.0-139-generic/kernel/drives/nvme/target/nvmet-loop.ko
/lib/modules/5.15.0-139-generic/kernel/drives/nvme/target/nvme.ko
/lib/modules/5.15.0-139-generic/kernel/drives/nvme/target/nvme-tcp.ko
/lib/modules/5.15.0-139-generic/kernel/drives/nvme/target/nvme-rdma.ko
/lib/modules/5.15.0-139-generic/kernel/drives/nvme/target/nvme-fc.ko
/lib/modules/5.15.0-139-generic/kernel/drives/nvme/target/nvme-fabrics.ko
/lib/modules/5.15.0-139-generic/kernel/drives/nvme/target/nvme-core.ko

・cat /proc/partitions
→major minor #blocks name

・cat /proc/cmdline
→BOOT_IMAGE=/boot/vmlinuz-5.15.0-139-generic root=UUID=2a92b7e7-dcc9-4cac-a9f4-b52d715f2b30 ro quiet splash

14. Live USBでハードウェア確認
・sudo lspci -nnk | grep -i nvme -A3
→
0000:00:0e.0 RAID bus controller [0104]: Intel Corporation Volume Management Device NVMe RAID Controller Intel Corporation [8086:7d0b]
    DeviceName: Onboard - Other
    Subsystem: Micro-Star International Co., Ltd. [MSI] Volume Management Device NVMe RAID Controller Intel Corporation [1462:144f]
    Kernel driver in use: vmd
    Kernel modules; vmd
0000:00:14.0 USB controller [0c03]: Intel Corporation Device [8086:777d]
--
    Kernel driver in use: nvme
    Kernel modules: nvme

・lsblk -o NAME,HCTL,SIZE,MODEL
nvme0n1    953.9G Micron_2500_MTFDKBA1T0QGN
├nvme0n1p1    512M
├nvme0n1p2    1k
└nvme0n1p5    238G

・sudp apt update && sudo apt install -y nvme-cli
sudo nvme list
→
Node    Generic    SN    Model    Namespace    Usage    Format    FW Rev
----    ----    ----    ----    ----    ----    ----    ----
/dev/nvme0n1    /dev/ng0n1    24504CEB9A7A    Micron_2500_MTFDKBA1T0QGN    0x1    1.02 TB / 1.02 TB    512 B + 0 B    V8MA000

15. chrootへ
# マウント例
sudo mount /dev/nvme0n1p5 /mnt
sudo mount /dev/nvme0n1p1 /mnt/boot/efi   # EFI が別なら
# └ /boot が別パーティションなら /mnt/boot にマウント

# 必要な仮想ファイルシステムをバインド
for d in dev proc sys run; do
  sudo mount --bind /$d /mnt/$d
done

# chroot
sudo chroot /mnt

16. grubの調整
# 編集: rootdelay と NVMe パラメータを追加
sed -i \
  -e 's/^GRUB_CMDLINE_LINUX="/&rootdelay=20 nvme_core.default_ps_max_latency_us=0 /' \
  /etc/default/grub

# 反映
update-grub

・
# /etc/initramfs-tools/modules に nvme 系を追記
grep -v '^#' /etc/initramfs-tools/modules
→nvme_core
nvme

# MODULES 設定が “most” か確認
grep '^MODULES=' /etc/initramfs-tools/initramfs.conf
→MODULES=most

update-initramfs -u -k all
→update-initramfs: Generating /boot/initrd.img-5.15.0-139-generic
update-initramfs: Generating /boot/initrd.img-5.15.0-138-generic
update-initramfs: Generating /boot/initrd.img-5.4.0-216-generic

17. 16までやってもbusyboxへ落ちたので、いろいろ確認する
・cat /proc/modules | grep -i nvme
→nvme 49152 0 -Live 0xffffffffc02d6000
nvme_core 135168 1 nvme, Live 0xffffffffc277000
・grep -R "nvme" /sys/bus/pci/devices/*/class 2>/dev/null
→結果の表示なし

・grep nvme /proc/devices
→237 nvme-generic
238 nvme

18. これでmajor番号がわかった。nvmeは238という数字であり、これはブロックデバイス用のmajor番号である。
mknod <デバイスファイル> b <major> <minor>
なので、
# NVMe デバイス本体
mknod /dev/nvme0n1 b 238 0

# 1番目パーティション
mknod /dev/nvme0n1p1 b 238 1

# 5番目パーティション（ルート）
mknod /dev/nvme0n1p5 b 238 5

・ls /dev
→nvme0n1, nvme0n1p1, nvme0n1p5が確認できた

・mkdir /rootfs
→ / に /rootfsが作られた
・mount /dev/nvme0n1p5 /rootfs
→ [948.092713] /dev/nvme0n1p5: Cant't open blockdev
[948.099783] /dev/nvme0n1p5: Cant't open blockdev

・ls /rootfs
→何も表示されなかった

19. 一時的な対処
・mount -t proc proc  /proc
→mountできた
・mount -t sysfs sysfs /sys
→mount: mounting sysfs on /sys failed: Device or resource busy
・mount -t devtmpfs devtmpfs /dev
→mount: mounting sysfs on /dev failed: Device or resource busy

となった。

・ls /lib/modules/$(uname -r)/kernel/drivers/pci/
→controllerしかない

・ls /lib/modules/$(uname -r)/kernel/drivers/pci/controller
→pci-hyperv-initf.ko vmd.ko
が表示された

20. もう一度live 環境へ
・chroot環境へ
sudo mount /dev/nvme0n1p5 /mnt
sudo mount /dev/nvme0n1p1 /mnt/boot/efi
for d in dev proc sys run; do
  sudo mount --bind /$d /mnt/$d
done
sudo chroot /mnt

・uname -r
→6.11.0-17-generic

なので直接指定した。

・ls /lib/modules/5.15.0-139-generic/kernel/drivers/nvme/host
→nvme-core.ko nvme-fc.ko nvme-tcp.ko nvme-fabrics.ko nvme-rdma.ko nvme.ko

21. nvmeモジュールを早期ロードさせる
chroot環境で、次のファイルを作成する

```Bash
#!/bin/sh
set -e

PREREQ=""
prereqs() { echo "$PREREQ"; }
case "$1" in
  prereqs) prereqs; exit 0 ;;
esac

. /usr/share/initramfs-tools/hook-functions

copy_modules_dir nvme

# 必要なモジュールを全部コピー
# copy_moduleが無いので、copy_modules_dirを使う
# copy_module nvme-core
# copy_module nvme
# copy_module nvme-fabrics
# copy_module nvme-fc
# copy_module nvme-rdma
# copy_module nvme-tcp
```

・権限付与
sudo chmod +x /etc/initramfs-tools/hooks/force-nvme

・initramfsの再生成
sudo update-initramfs -u -k all
sudo update-grub

22. udevによるデバイスノードの生成を確認する
・mkdir /tmp/initrd-test && cd /tmp/initrd-test
・zcat /boot/initrd.img-5.15.0-139-generic | cpio -idmv
→gzip: /boot/initrd.img-5.15.0-139-generic: not in gzip format
cpio: premature end of archive

23．改めてdmesg | grep nvmeを実行

[0.973320] nvme nvme0: pci function 10000:e1:00.0
[0.973334] nvme 10000:e1:00.0: PCI INT A: no GSI
[0.996176] nvme 0: allocated 64 MiB host memory buffer. 
[0.996176] nvme 0: 16/0/0default/read/poll queues
[1.011196] nvme0n1: p1 p2 < p5 >
[1.241015] EXT4-fs (nvme0n1p5): mounted filesystem 2a92b7e7-dcc9-4cac-a9f4-b52d715f2b30 ro with ordered data mode. Quota mode; none.
[1.241375] EXT4-fs (nvme0n1p5): unmouting filesystem 2a92b7e7-dcc9-4cac-a9f4-b52d715f2b30
[19.575770] block nvme0n1: No UUID available providing old NGUID
[19.575770] block nvme0n1: the capability attribute has been depricated
[215.241015] EXT4-fs (nvme0n1p5): mounted filesystem 2a92b7e7-dcc9-4cac-a9f4-b52d715f2b30 r/w with ordered data mode. Quota mode; none.
[13537.651864] nvme nvme0: I/O tag 449 (51c1) QID 1 timeout, completion polled
[13540.403918] nvme nvme0: I/O tag 276 a114) QID 5 timeout, completion polled





















## 引用元

- [デバイスファイル](https://ja.wikipedia.org/wiki/%E3%83%87%E3%83%90%E3%82%A4%E3%82%B9%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB)



