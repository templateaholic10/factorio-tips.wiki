# 目次

- [クラフト](#クラフト)
  * [電子基板を作りたい](#電子基板を作りたい)
  * [発展基板を作りたい](#発展基板を作りたい)
  * [制御基板を作りたい](#制御基板を作りたい)
- [鉄道ネットワーク](#鉄道ネットワーク)
  * [貨物車両にアイテムを速く積み下ろしたい](#貨物車両にアイテムを速く積み下ろしたい)
  * [貨物車両へのアイテムの積み下ろし時間のロスを削減したい](#貨物車両へのアイテムの積み下ろし時間のロスを削減したい)

# クラフト

## 電子基板を作りたい

TODO

## 発展基板を作りたい

TODO

## 制御基板を作りたい

TODO

# 鉄道ネットワーク

## 貨物車両にアイテムを速く積み下ろしたい

TODO

## 貨物車両へのアイテムの積み下ろし時間のロスを削減したい

TODO

# その他

## コンソールを起動したい ![](https://img.shields.io/badge/Factorio-0.16.51-yellow.svg)

Luaコンソールの表示切替キーを押す．
キーはオプション＞キーコンフィグ＞ゲーム＞Luaコンソールの表示切替で確認できる．

![2018-08-09 0 23 15](https://user-images.githubusercontent.com/10131175/43847016-9bd31f68-9b6a-11e8-9b8e-33c1bce00abc.png)

## 敵の襲撃をなくしたい ![](https://img.shields.io/badge/Factorio-0.16.51-yellow.svg)

ニューゲーム時にマップ設定でピースフルモードをオンにすると，敵は挑発しない限り襲撃してこなくなる．

![2018-08-09 0 03 33](https://user-images.githubusercontent.com/10131175/43846584-a7328b1a-9b69-11e8-9418-aae09033592a.png)

プレイ中に[コンソールを起動](#コンソールを起動したい-)して以下のコマンドを実行してもピースフルモードをオンにできる．

```
/c game.player.surface.peaceful_mode=true
```

## 全てのテクノロジーを研究済みにしたい ![](https://img.shields.io/badge/Factorio-0.16.51-yellow.svg)

[コンソールを起動](#コンソールを起動したい-)して以下のコマンドを実行する．

```
/c game.player.force.reasearch_all_technologies()
```

## アイテムを無限に生成したい ![](https://img.shields.io/badge/Factorio-0.16.51-yellow.svg)

[コンソールを起動](#コンソールを起動したい-)して以下のコマンドを実行する．

```
/c game.player.cheat_mode=true
```