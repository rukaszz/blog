---
layout: post
title:  "Linuxお引越しログ2"
date:   2025-08-20T14:25:52-05:00
author: rukaszz
categories: [linux]
tags: [linux]
permalink: /posts/linux
---

# Linuxお引越しログ

## 概要

前回({{ site.baseurl }}/linux/2025-08-17-moving_to_new_PC.md)で話した通り，Grubの修正作業などを行って旧PCのデータを新PCへ導入した状態でbootさせることを目標にしています．
前回はLive USBでできる作業は一通りやっても駄目だったことを確認し，nvme用のドライバが無いからinitramfsで復旧したデータのパーティションが認識できないと推測しました．
今回はnvmeドライバをインストールするなど試行錯誤のはてに，無事bootできたこところまでやります．

## nvmeドライバの確認

再度live usbで新PCの状態を確認します．

いつもの手順でchrootへ入ります：

```Bash
sudo mount /dev/nvme0n1p5 /mnt
sudo mount /dev/nvme0n1p1 /mnt/boot/efi
sudo mount --bind /dev /mnt/dev
sudo mount --bind /proc /mnt/proc
sudo mount --bind /sys /mnt/sys
sudo chroot /mnt
```

このパーティションのドライバを確認したいので，chrootした状態で次のコマンドを実行しました：

```Bash
ls /lib/modules/$(uname -r)/kernel/drivers/nvme/
```

でカーネルのドライバーを確認。
→/lib/modules/6.11.0-17-generic/kernel/drivers/nvme/は無いといわれました

数字が大きい(=新しめなカーネル)ディレクトリのカーネルの中身を確認します：

```Bash
ls /lib/modules/5.15.0-139-generic/kernel/drivers/nvme/
```

"host target"

しか表示されませんでした．
ならばおそらくnvmeのドライバが無いと判断し，6.11.0.17-genericへドライバーをロードすることにしましたが，
E: Unable to package云々が表示されました．
6.11系は安定版ではなく、公式レポジトリからダウンロードできない可能性があるのかもと考えていますが，原因は別にあると思います......

```Bash
modprobe nvme
# → modprobe: FATAL: Module nvme not found in directory /lib/modules/6.11.0-17-generic
```

※modprobe：Linuxカーネルへドライバを動的にロード，アンロードするコマンドで．依存関係を自動的に処理してくれます

initramfsで、nvme.koを持っているカーネルのバージョンを調べます：

```Bash
find /lib/modules -type f -name 'nvme.ko'：
# → /lib/modules/5.4.0-216-generic/kernel/drivers/nvme/nvme.ko
# → /lib/modules/5.15.0-138-generic/kernel/drivers/nvme/nvme.ko
# → /lib/modules/5.15.0-139-generic/kernel/drivers/nvme/nvme.ko
```

が表示さました。最も新しいであろう最新版、5.15.0-139を使ってbootさせます．

```Bash
ls /boot | grep 5.15.0-139
```

で確認した結果、イメージがあることを確認。

initramfsを再生成：

```Bash
update-initramfs -c -k 5.15.0-139-generic
update-grub
```

それでもinitramfsへ落ちました．

## 起動時の動作を見てみる

ドライバの再確認を行います．
デバイスの確認：

```Bash
lsblk -f
blkid
ls /dev/nvme*
```

のすべてでnvmeデバイスの存在が確認できました．

ドライバのロード確認：

```Bash
modprobe nvme
modprobe nvme_core
```

この2点は出力が返ってこなかったので，やっぱりnvmeのドライバが怪しいように思います．
起動時にLinuxカーネルが出力したメッセージを確認し，nvmeドライバの読み込みがどうなっているかを見てみます：

※dmesg：Linuxカーネルが出力しているメッセージ(カーネルリングバッファ)を出力するコマンド．デーモン起動までsyslogで"/var/log/message"へログを出力できないため，退避用のリングバッファへログを退避しており，それを確認できます．

```Bash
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
```

が返ってきた。

内容を確認すると、nvmeデバイスの認識はされているように見えます．
> [149.078262] nvme nvme0: I/O tag 641 (d281) QID 4 timeout, completion polled
とあるように、I/Oで問題があるように見える......？

考えられるのは次の可能性でしょうか：

- nvmeデバイスの初期化が遅れている
- initramfsの起動タイミングが早すぎる
- I/O遅延やエラー
- カーネルとnvmeの相性

4つ目は考えないことにして，grubを編集して起動に遅延を設けて様子見をします．grubメニューでcを押下して，次の起動時オプションを追加します：

```Bash
rootdelay=20 nvme_core.default_ps_max_latency_us=0
```

nvme_core.default_ps_max_latency_us=0
は省電力モードによる不安定性に対処するコマンド......のようです．

参考：[nvme-ssdの修正](www.tekbyte.net/fixing-nvme-ssd-problem-on-linux/)

上記のrootdelay=20...でもダメでした．

rootwaitで行けたという記事を見つけたのでやってみましたが，やはり駄目：

参考：https://gihyo.jp/lifestyle/serial/01/ganshiki-soushi-2/0001

```Bash
rootwait nvme_core.default_ps_max_latency_us=0
```

これでもinitramfsに落ちます．

## initramfs中に色々してみる

initramfsでモジュールの読み込みを確実にする方法を実施してみます．

1. live USBで起動
2. chrootで入るところまでやる
3. nano /etc/initramfs-tool/modulesを実行→modulesはテキストファイルで、起動時のinitramfs、つまり初期RAMに組み込むモジュールを選択します
4. /etc/initramfs-tool/modulesにnvmeを追記してロードするように明示します：nvme-core，nvme
5. ctrl + O -> enter -> ctrl + Xで上書き保存

これで確実にnvmeのドライバが組み込まれ、デバイスが検知される......かもしれない。

ダメだったので、状況を整理するためにいくつかのコマンドをinitramfsで実行して状況を整理します：

- lsmod | grep nvme
  - lsmod：ロード済みのカーネルモジュールを一覧で表示する
  - grep nvme：lsmod結果からnvmeという単語が登場している部分のみ抽出する
  - 結果：出力されなかった→nvmeのドライバはinitramfsの時点でロードされていない
- modprobe nvme_core
  - modprobe：カーネルへドライバをロードする
  - 結果：出力無し→成功しているはず
- modprobe nvme
  - modprobe：カーネルへドライバをロードする
  - 結果：出力無し→成功しているはず
- ls /dev/nvme*
  - /dev/nvme：システムが認識しているデバイス(nvmeのもの)を確認
  - 結果：No such file or directoryとでた→ドライバをロードしたはずだが認識していない？
- cat /proc/partitions
  - /proc/partitions：カーネルが管理している仮想ファイルの情報を確認
  - 結果：パーティションが列挙された(nvme0n1p3とかも当然あった)→認識はできている？
- dmesg | grep -i nvme
  - dmesg：カーネルが出力したログ
  - grep -i nvme：大文字小文字区別しない(iオプション)
  - 結果：出力無し→起動時点ではnvmeのロードがされていない
- cat /proc/cmdline
  - /proc/cmdline：起動時のパラメータを確認する
  - 結果：BOOT_IMAGE=/boot/vmlinuz-5.15.0-139-generic root=UUID=2a92b7e7-dcc9-4cac-a9f4-b52d715f2b30 ro quiet splash rootdelay=20 nvme_core.default_ps_max_latency_us=0→設定したパラメータが渡ってそう？
- cat /etc/initramfs-tools/modules
  - /etc/initramfs-tools/modules：initramfsで起動時に読み込むモジュールの設定
  - 結果：出力結果は空
- chroot環境で次のコマンドを実行
  - lsinitramfs /boot/initramfs-*.img | grep nvme
    - lsinitramfs /boot/initramfs-*.img：initramfsにモジュールがあるか調べる
    - 結果：
      - /usr/bin/unmkinitramfs: 64: cannot open /boot/initramfs-*.img: No such file
      - /usr/bin/unmkinitramfs: 57: cannot open /boot/initramfs-*.img: No such file
      - /usr/bin/unmkinitramfs: 38: cannot open /boot/initramfs-*.img: No such file
  - cat /etc/initramfs-tools/initramfs.conf | grep -MODULES=
    - cat /etc/initramfs-tools/initramfs.conf：initramfsの設定ファイルを確認して，モジュールを含める設定になっているか確認
    - 結果：MODULES=most→多くの汎用モジュールを含める(NVMeも当然対象)
- chroot環境外(Live USB)で次を実行：
  - ls /mnt/boot | grep initrd
    - ls /mnt/boot | grep initrd：/mnt/boot(マウントしたパーティション内)の中にあるinitrdを見る
    - 結果：
      - initrd.img
      - initrd.img-5.15.0-138-generic
      - initrd.img-5.15.0-139-generic
      - initrd.img-5.4.0-216-generic
      - initrd.img.old
      - ※initrd：Linux起動時に用いられるrootをマウントするための仮のroot→これはあるので起動プロセスは実施されてそう
- lsinitramfs /mnt/boot/initrd.img-5.15.0-139-generic | grep nvme
  - lsinitramfs /mnt/boot/initrd.img-5.15.0-139-generic | grep nvme：マウントしたパーティションのinitrdにnvmeが含まれているか
  - 結果：/usr/bin/unmkinitramfs: 64: cannot open /boot/initrd.img-5.15.0-139-generic: No such file
- BusyBox上(initramfs上)で次を実施：
  - cat /proc/modules | grep nvme：initramfs上でモジュールが読み込まれているか確認
    - nvme 49152 0 - Live 0xffffffffc0341000→nvmeが使えている状態......のはず
    - nvme_core 135168 1 nvme, Live 0xffffffffc37c000......のはず
  - find /lib/modules -type f | grep nvme
    - find /lib/modules -type f：/lib/modules配下のファイルのみを探す
    - 結果：ドライバが読み込まれているっぽいが......
      - /lib/modules/5.15.0-139-generic/kernel/drives/nvme/target/nvmet.ko
      - /lib/modules/5.15.0-139-generic/kernel/drives/nvme/target/nvmet-tcp.ko
      - /lib/modules/5.15.0-139-generic/kernel/drives/nvme/target/nvmet-rdma.ko
      - /lib/modules/5.15.0-139-generic/kernel/drives/nvme/target/nvmet-fc.ko
      - /lib/modules/5.15.0-139-generic/kernel/drives/nvme/target/nvmet-loop.ko
      - /lib/modules/5.15.0-139-generic/kernel/drives/nvme/target/nvme.ko
      - /lib/modules/5.15.0-139-generic/kernel/drives/nvme/target/nvme-tcp.ko
      - /lib/modules/5.15.0-139-generic/kernel/drives/nvme/target/nvme-rdma.ko
      - /lib/modules/5.15.0-139-generic/kernel/drives/nvme/target/nvme-fc.ko
      - /lib/modules/5.15.0-139-generic/kernel/drives/nvme/target/nvme-fabrics.ko
      - /lib/modules/5.15.0-139-generic/kernel/drives/nvme/target/nvme-core.ko

## ハードウェアとか調べる

Live USBでハードウェア確認：

まずはPCIeデバイスからNVMEコントローラを探して，デバイスにどのカーネルドライバが割り当てられているか．

```Bash
sudo lspci -nnk | grep -i nvme -A3
##### 結果 #####
0000:00:0e.0 RAID bus controller [0104]: Intel Corporation Volume Management Device NVMe RAID Controller Intel Corporation [8086:7d0b]
    DeviceName: Onboard - Other
    Subsystem: Micro-Star International Co., Ltd. [MSI] Volume Management Device NVMe RAID Controller Intel Corporation [1462:144f]
    Kernel driver in use: vmd
    Kernel modules; vmd
0000:00:14.0 USB controller [0c03]: Intel Corporation Device [8086:777d]
--
    Kernel driver in use: nvme
    Kernel modules: nvme
##### 結果 #####
```

「Kernel driver in use: nvme」の記述もあるので，問題なさそう．

ストレージデバイスの確認もしていく．

```Bash
lsblk -o NAME,HCTL,SIZE,MODEL
nvme0n1    953.9G Micron_2500_MTFDKBA1T0QGN
├nvme0n1p1    512M
├nvme0n1p2    1k
└nvme0n1p5    238G
```

ドライバの管理ツールをインストールしてみる：

```Bash
sudp apt update && sudo apt install -y nvme-cli
sudo nvme list
##### 結果 #####
Node    Generic    SN    Model    Namespace    Usage    Format    FW Rev
----    ----    ----    ----    ----    ----    ----    ----
/dev/nvme0n1    /dev/ng0n1    24504CEB9A7A    Micron_2500_MTFDKBA1T0QGN    0x1    1.02 TB / 1.02 TB    512 B + 0 B    V8MA000
##### 結果 #####
```

## 色々設定したので再度挑戦

### chrootへ

chrootへ移動して再度マウントし，Grubなどを設定し直してブートできないか検証：

```Bash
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
```

### grubの調整

```bash
# 編集: rootdelay と NVMe パラメータを追加
# sed：1行単位の文字列処理(i→ファイルを直接編集，e→複数のスクリプトを実行)
# ^GRUB_CMDLINE_LINUX="を探す→「&」を使ってヒットした部分を使って直後に「rootdelay=20 nvme_core.default_ps_max_latency_us=0」を追加
sed -i -e 's/^GRUB_CMDLINE_LINUX="/&rootdelay=20 nvme_core.default_ps_max_latency_us=0 /' /etc/default/grub

# 反映
update-grub

# /etc/initramfs-tools/modules に nvme 系を追記
# -v '^#' でコメント行は除く
grep -v '^#' /etc/initramfs-tools/modules
# →nvme_core
# →nvme

# MODULES 設定が “most” か確認しておく
grep '^MODULES=' /etc/initramfs-tools/initramfs.conf
# →MODULES=most
# -u：更新，-k all すべてのカーネルを更新(initramfs.confの結果を反映)
update-initramfs -u -k all
→update-initramfs: Generating /boot/initrd.img-5.15.0-139-generic
update-initramfs: Generating /boot/initrd.img-5.15.0-138-generic
update-initramfs: Generating /boot/initrd.img-5.4.0-216-generic
```

## やはり駄目でした

上記の再挑戦でもbusyboxへ落ちたので、いろいろ確認していきます．

```Bash
# initramfs上でモジュールが読み込まれているか確認
cat /proc/modules | grep -i nvme
# →nvme 49152 0 -Live 0xffffffffc02d6000
# →nvme_core 135168 1 nvme, Live 0xffffffffc277000

# pciデバイスのclassコードを調べて，nvmeコントローラがPCIバス上にあるか確認する
# ※lspciがinitramfs上に無いので直接読む
grep -R "nvme" /sys/bus/pci/devices/*/class 2>/dev/null
# →結果の表示なし(読み込めているならなにか出るので，PCIのサブシステムとうまく連携できていない？)

# ドライバがカーネルへ登録されているか見る
grep nvme /proc/devices
# →237 nvme-generic
# →238 nvme
```

major番号がわかった。nvmeは238という数字で管理され、デバイスファイルとドライバをカーネルがつなぐための識別子がmajor番号である。
mknodコマンドでデバイスファイルを手動で作って，読み込みたいパーティションとnvmeをつなぐ．
※コマンド例：mknod <デバイスファイル> b <major> <minor>

```Bash
# NVMe デバイス本体(なので0を指定)
mknod /dev/nvme0n1 b 238 0

# 1番目パーティション
mknod /dev/nvme0n1p1 b 238 1

# 5番目パーティション（ルート）
mknod /dev/nvme0n1p5 b 238 5

ls /dev
# →nvme0n1, nvme0n1p1, nvme0n1p5が確認できた
```

### デバイスファイルに設定したので，initramfsでマウントしてみる

initramfsでマウントできれば，bootはできるはずということで試してみる：

```Bash
# マウント用のディレクトリをrootへ作成
mkdir /rootfs
# → / に /rootfsが作られた

# データが入っているパーティションをマウントしてみる
mount /dev/nvme0n1p5 /rootfs
# → [948.092713] /dev/nvme0n1p5: Cant't open blockdev
# → [948.099783] /dev/nvme0n1p5: Cant't open blockdev

# 一応確認
ls /rootfs
# →何も表示されなかった
```

多少無理やりマウントする一時的な対処：

```Bash
# mount：-t→ファイルタイプはproc，デバイス(仮想)名proc，マウント先proc
mount -t proc proc  /proc
# →mountできた
# ちなみに下の2つの実行結果はこのようになった
mount -t sysfs sysfs /sys
# →mount: mounting sysfs on /sys failed: Device or resource busy
mount -t devtmpfs devtmpfs /dev
# →mount: mounting sysfs on /dev failed: Device or resource busy
```

となった。

現在稼働中のカーネル(uname -r)のpciドライバを見る：

```Bash
ls /lib/modules/$(uname -r)/kernel/drivers/pci/
# →controllerしかない≒カーネルに静的リンクされていてカーネルがpciを初期化している

# controllerの中身
ls /lib/modules/$(uname -r)/kernel/drivers/pci/controller
# →pci-hyperv-initf.ko vmd.ko
# vmdはIntel Volume Management Deviceのモジュールらしく，nvme関連のモジュールがありそう
```

が表示された．

### もう一度live 環境へ

chroot環境へ入ってnvmeのモジュールをいじってみます：

```Bash
sudo mount /dev/nvme0n1p5 /mnt
sudo mount /dev/nvme0n1p1 /mnt/boot/efi
for d in dev proc sys run; do
  sudo mount --bind /$d /mnt/$d
done
sudo chroot /mnt
```

このパーティションでのカーネルのバージョンは

```Bash
uname -r
# →6.11.0-17-generic
```

なので直接指定した。

nvme関連のモジュール：

```Bash
ls /lib/modules/6.11.0-17-generic/kernel/drivers/nvme/host
→nvme-core.ko nvme-fc.ko nvme-tcp.ko nvme-fabrics.ko nvme-rdma.ko nvme.ko
```

ありそうだしいけるか？

方針：nvmeモジュールを早期ロードさせる←nvmeドライバが読み込まれる前にinitramfsに落ちているっぽいから

chroot環境で、次のスクリプトファイルを作成します：

```Bash
#!/bin/sh

# エラーがでたら即終了
set -e

# hook実行前に実行する処理の指定(今回は空なので無し)
PREREQ=""
prereqs() { echo "$PREREQ"; }
case "$1" in
  prereqs) prereqs; exit 0 ;;
esac

# initramfs-toolsが提供している関数の組み込み
. /usr/share/initramfs-tools/hook-functions

# nvmeが所持する(.ko)モジュールをすべてinitramfsへコピーする
# /lib/modules/<kernel>/kernel/drivers/nvme/ から持ってくる
copy_modules_dir nvme

# 必要なモジュールを全部コピー
# copy_moduleが無かったので、copy_modules_dirを使う
# copy_module nvme-core
# copy_module nvme
# copy_module nvme-fabrics
# copy_module nvme-fc
# copy_module nvme-rdma
# copy_module nvme-tcp
```

作成したhookを使いましょう：

```Bash
# 権限付与
sudo chmod +x /etc/initramfs-tools/hooks/force-nvme

# initramfsの再生成
sudo update-initramfs -u -k all
sudo update-grub

# udevによるデバイスノードの生成を確認する
# initramfs展開のため作業用のディレクトリを作る
mkdir /tmp/initrd-test && cd /tmp/initrd-test
# initramfsを展開
# zcat：gzip圧縮されたinitrdを標準出力へ流す
# cpio：i(入力の展開)，d(必要なディレクトリ作成)，m(タイムスタンプ保持)，v(詳細表示)
zcat /boot/initrd.img-5.15.0-139-generic | cpio -idmv

# 改めてdmesg | grep nvmeを実行
gmesg | grep nvme
# 結果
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
```

これでも復旧したデータでbootできませんでした．終わりです．

## 最終的にどうなったか

色々試してみましたが，まったく復旧させたパーティションでbootできません．
せっかく買ったPCもうまく使えないままで，進退窮まりました．

もう一からUbuntuをインストールし直して，必要なデータを旧PCから持ってこよう，そう思ってLive USBでUbuntuを起動してインストールプロセスを進めました．
するとインストーラが復旧させたパーティションを認識したではありませんか．
するとあれよあれよと復旧させたパーティションが起動できるようにセットアップしてくれて，無事データを復旧できました．
まあ一部環境は戻りませんでしたが，そこらへんはコマンドで戻せる範囲でした．

見も蓋もないですが，どうやって実行するかを1〜10までしっかり具体的に考えてからPCは触るべきですね．
色んな意味で良い勉強になりました．

※このあとパーティションがグチャクチャだったので，GPartedを使ってパーティションをきれいにしましたが，それはまた機会があれば記述します．

以上です．


## 引用元

- [デバイスファイル](https://ja.wikipedia.org/wiki/%E3%83%87%E3%83%90%E3%82%A4%E3%82%B9%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB)
