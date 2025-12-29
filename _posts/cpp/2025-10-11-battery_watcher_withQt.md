---
layout: post
title:  "C++ で充電するように通知する常駐アプリケーションを作ろう！"
date:   2025-09-30T14:25:52-05:00
author: rukaszz
categories: [cpp]
tags: [cpp, linux]
permalink: /posts/cpp
---

# Qtを使って充電するようにユーザへ促すアプリケーションを作ろう！

プライベートでメインで使っているラップトップがUbuntu環境なんですが，ラップトップにバッテリーの充電を残量80%くらいで制限する機能が備わっていないので，バッテリーの消耗を抑えるためにも手作業で充電コードを抜き差しすることにしました．
しかし人間は失敗するもの．ついうっかり充電が1桁台なんてことがあれば，バッテリーの状態に悪影響を及ぼします．
なんか一般的にはバッテリーの容量が40%〜80%くらいに保つのが良いそうなので，40%を切ったら通知するアプリケーションを作ってヒューマンエラーを防ごう，というのが目的です．

## 0. 経緯

バッテリーの劣化は電子機器を使う上で避けられませんが，MAX充電と充電切れをなるべく防止することがバッテリー長持ちのコツだそうです．
バッテリーの最大値が減少してく速度をなるべく抑えるために，最近のノートPCはバッテリーの充電残量を70%付近でとどめておく機能があります．
サブのノートPCにはその機能(充電残量で充電の状態を制御する機能)があったので，メインのノートPCもバッテリーの消耗を抑えようと思って設定をいじっていたんですが，「設定」を調べても無いんですよね．

![threshold_nothing]({{ site.baseurl }}/assets/image/cpp/battery_threshold_nothing.png)

デバイスファイルとか触るのかなって思って調べると，「/sys/class/power_supply/」を調べてみる必要があるとのこと．
調べます：

```Bash
~$ ls /sys/class/power_supply/
ADP1  BAT1
```

なんかこんなのがありました．ここに「charge_control_start_threshold」的なファイルがあれば充電残量の制御ができるみたいですが，ありません．
なんかメーカのドライバとかインストールしたらできるかなと思って，AIに聞いてもなんか私の機種は難しいみたいでした．

というわけで，充電コードを抜き差しして40%〜80%程度でうまいことコントロールする方針にしました．

## 1. 準備

まずは環境を作ります．今回はQtでアプリケーションを作って，バッテリーの残量がやばくなったら通知するようにします．
※なんかalermという属性を使ってudevに通知を送ることができるみたいですが，今回は通知するアプリケーションを作る，という方針で進めていきます．

言語としてはC++を使って，Qtを利用したデスクトップアプリを作り，軽くGUIでしきい値を変更する程度の機能をもたせることを狙います．

インストールなど：

※ライブラリとかは適宜必要になったらインストールすればよいと判断しております．

```Bash
# aptを最新化
sudo apt update

# 基本ビルドツール
sudo apt install -y build-essential cmake git

# Qt Creator（IDE）
sudo apt install -y qtcreator

# Qt6 と Qt Creator（Ubuntuのリポジトリのやつを使う)
sudo apt install -y qt6-base-dev qt6-tools-dev qt6-declarative-dev qt6-svg-dev

# 描画関係のライブラリ(QtとX11系)
sudo apt install -y libgl1-mesa-dev libxcb-cursor0
```

オープンソース版で今回はアプリケーションは十分と判断してます．

開発のためのディレクトリも準備します：

```Bash
battery_watcher
    ├── CMakeLists.txt
    ├── assets
    └── src
        ├── main.cpp
        ├── watcher.cpp
        ├── watcher.h
        ...
```

それでは開発をしていきましょう．

### Qt Creatorでの開発

Qt CreatorというIDEで開発するのが楽だと思います．そしてQt CreatorはCMakeLists.txtを読み込むとうまくビルドできるように整えてくれるので，CMakeLists.txtを整えておくと楽です．

開発初期のCMakeLists.txtはこんな感じです：

```CMake
# CMakeの最低バージョンの指定(最近の環境なら3.16以上がデフォルト)
cmake_minimum_required(VERSION 3.16)
# プロジェクト名と使用言語の宣言
project(battery_watcher LANGUAGES CXX)

# C++の標準をC++17に設定(必須化)
set(CMAKE_CXX_STANDARD 17)
# ここで必須化して17より前の標準ではビルドしないようにする
set(CMAKE_CXX_STANDARD_REQUIRED ON)
# build場所
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_SOURCE_DIR}/build)
# Qt6のパッケージと必要なモジュールの要求
# REQUIRED：見つからなかったらエラー
# COMPONENTS：必要なモジュールを列挙する
# Widget：GUIの部品とか
# Core：オブジェクト間のやり取りとかするやつ
# Gui：ウィンドウシステムとかのやつ
find_package(Qt6 REQUIRED COMPONENTS Widgets Core Gui)

# Qt の自動処理を有効にする
set(CMAKE_AUTOMOC ON)

# 実行ファイルの定義と列挙
add_executable(battery_watcher
    src/main.cpp
    src/watcher.h src/watcher.cpp
)

# リンクするライブラリを指定(Widgetsを指定するだけでも良いらしい)
target_link_libraries(battery_watcher PRIVATE Qt6::Widgets Qt6::Core Qt6::Gui)

# Install target (optional)
# ビルドしたファイルをインストール先へ配置するための命令
install(TARGETS battery_watcher RUNTIME DESTINATION bin)
```

上記のbattery_watcherのディレクトリのルートにCMakeLists.txtを配置した状態で，Qt Creatorで開く(Open Project)と開発できるようになります．

## 2. 常駐型のアプリ作成

通知を出すアプリですが常にウィンドウとして存在していると，作業の妨げになります．常駐してもらい，必要な場合に通知するのが理想です．
まずアイコンを出すだけ，を考えるとmain.cppの最小構成は次のようになります：

```C++
#include <QApplication>
#include <QSystemTrayIcon>
#include <QMenu>
#include <QAction>

int main(int argc, char *argv[]) {
    QApplication app(argc, argv);

    QSystemTrayIcon tray;
    tray.setToolTip("battery_watcher");
    tray.setIcon(QIcon::fromTheme("battery")); // テーマに無い場合は無表示になるかも
    tray.show();

    QMenu menu;
    QAction quit("Quit");
    QObject::connect(&quit, &QAction::triggered, &app, &QApplication::quit);
    menu.addAction(&quit);

    tray.setContextMenu(&menu);

    return app.exec();  // ここで入力などを受け付けるループに入る
}
```

こうしてビルドが通れば，Ubuntuではトレイにバッテリーのアイコンが出ます．Quitで終了できればOKです．

## 3. バッテリー残量を確認する

Linux だとバッテリー残量がファイルで読めます．
例えば私の環境では次のパスを確認すると色々と情報を確認できます：

```Bash
/sys/class/power_supply/BAT1/capacity # (残量%)
/sys/class/power_supply/BAT1/status # (Charging / Discharging など)
```

手元の環境だと BAT1 でしたが，もちろん環境で差が生じる部分なので確認が必須です．
本アプリでは自動検出して，見つけた capacity を記録して使うようにしています．
自動検出と言っても，初回起動時に「/sys/class/power_supply/*/capacity」という方針程度です．
 __見つかったパスを config.json に保存する(次回からは探さない)__ ようにしています．

## 4. watcherを作る

アプリの中心的な機能となります．
簡単に言えば，QtのQtimerを用いた定期的なバッテリーチェックを実施し，残量がしきい値を超えたら通知を出す，というシンプルな構成です．流れとしては次のようになります：

1. init()でタイマー開始
2. checkOnce()でcapacityやstatusを読み込む
3. low/highを判定する

通知は簡単に，QSystemTrayIcon::showMessage() を使います．

## 5. 設定ファイルとスキーマ

今回一番苦労しました．
最初はconfigから設定値を読み込むというシンプルな設計だったのですが，設定ファイルから設定ウィンドウを構成する，スキーマ駆動的な設計にしたのでコンセプトが混在していました．
とりあえず「動く」のですが，テストしてみると色々と破綻しているのが浮き彫りになってしまいました．

### schema_config.jsonに統一

要は設定用のウィンドウを作りたいので，まず「設計項目の一覧」を作ります．形式はschema_config.jsonで，次のようなキーを持っています：

```json
{
  "key": "lowThreshold",
  "type": "int",
  "label": "Low threshold (%)",
  "min": 0,
  "max": 100,
  "default": 35,
  "widget": "spin",
  "tooltip": "Notify when the remaining amount falls below this value"
}
```

こうすることで，ウィジェットを生成するための情報を保持するように構成しました．これによって，ウィジェットの設定用のschema_config.jsonと，設定値用のconfig.jsonで役割を分離しました．

### config.jsonがデータを保持する

config内部に変数でデータを保持せず，m_jsonで一括管理します．これによって，jsonをベースにデータのやり取りができます．

### 設定画面の自動生成

SettingDialogはスキーマ自動生成の実装なので，Config::fields()で読み取り，widgetでオブジェクトの属性を指定，などなどschema_config.jsonを基に設定画面を構成します．

保存時はmappingしてウィジェットの値をconfig.jsonへ反映します．このときにvalidateWith()を呼び出して値をチェックします(個人用なので簡単なチェックですがミス防止用です)．

## テストでの気付き

Jsonのデータを保持する変数を複数個用意していたり，setter/getterの対応関係のミスがありました．動くけどテストで一発破綻するやつです．
やはり設計の段階でテストまで見据えて，わかっている範囲でテストを書いてから実装へ移るべきだと痛感しました．

## 今後

とりあえず思い描いたアプリケーションはできたのでよかった．

Qtの練習としてはかなり良い勉強になりました．これくらいの規模でLinux常駐ツールでQtはやりすぎな気がしますが，これからも作っていきたい．スヌーズ機能やバッテリーの状態に応じたアプリケーションの調整，通知の状態の変更などは，使っていって調整していきます．

今回は以上です．

## 参考

[Qt5／Qt6入門 C++編](https://www.amazon.co.jp/Qt5%EF%BC%8FQt6%E5%85%A5%E9%96%80-C-%E7%B7%A8-%E5%9D%82%E6%9C%AC-%E8%81%A1%E5%8F%B2/dp/4295600377)
