# 目次

- [クラフト](#クラフト)
    - [電子基板を作りたい](#電子基板を作りたい-)
    - [発展基板を作りたい](#発展基板を作りたい-)
    - [制御基板を作りたい](#制御基板を作りたい-)
- [電力ネットワーク](#電力ネットワーク)
    - [原子力発電がしたい](#原子力発電がしたい-)
    - [効率的な原子力発電がしたい](#効率的な原子力発電がしたい-)
- [鉄道ネットワーク](#鉄道ネットワーク)
    - [鉄道のいろは](#鉄道のいろは-)
        - [手動モード](#手動モード)
        - [自動モード](#自動モード)
    - [自動モードと駅の基本](#自動モードと駅の基本-)
    - [貨物車両にアイテムを積み下ろしたい](#貨物車両にアイテムを積み下ろしたい-)
    - [貨物車両にアイテムを速く積み下ろしたい](#貨物車両にアイテムを速く積み下ろしたい-)
    - [貨物車両へのアイテムの積み下ろし時間のロスを削減したい](#貨物車両へのアイテムの積み下ろし時間のロスを削減したい-)
- [その他](#その他)
    - [コンソールを起動したい](#コンソールを起動したい-)
    - [敵の襲撃をなくしたい](#敵の襲撃をなくしたい-)
    - [全てのテクノロジーを研究済みにしたい](#全てのテクノロジーを研究済みにしたい-)
    - [アイテムを無限に生成したい](#アイテムを無限に生成したい-)
    - [アイテムをまとめて生成したい](#アイテムをまとめて生成したい-)
    - [ズームイン／ズームアウトがしたい](#ズームイン／ズームアウトがしたい-)

# クラフト

## 電子基板を作りたい ![](https://img.shields.io/badge/Factorio-0.16.51-yellow.svg)

効率的な比率は銅線2：電子基板3．
組立機を直列に並べると思考停止できる．

![default](https://user-images.githubusercontent.com/10131175/44039860-056c3746-9f55-11e8-89e4-db3a9f76c6d5.png)

## 発展基板を作りたい ![](https://img.shields.io/badge/Factorio-0.16.51-yellow.svg)

効率的な比率は銅線1：発展基板6．
発展基板だけでなく銅線も組立機2で作成することに注意する．

![default](https://user-images.githubusercontent.com/10131175/44039859-053ee02a-9f55-11e8-9e8c-14e43acd5479.png)

## 制御基板を作りたい ![](https://img.shields.io/badge/Factorio-0.16.51-yellow.svg)

TODO

# 電力ネットワーク

## 原子力発電がしたい ![](https://img.shields.io/badge/Factorio-0.16.51-yellow.svg)

原子力発電施設の構成は

【原子炉】→【ヒートパイプ】→【熱交換器】→【パイプ】→【蒸気タービン】

となる．

![2018-08-13 22 16 52](https://user-images.githubusercontent.com/10131175/44034193-7d4e0c7a-9f47-11e8-81b2-5d86aaece003.png)

発電の流れは以下の通り：

1. 原子炉で燃料棒を消費して熱を発生
2. ヒートパイプで伝搬
3. 熱交換器で水を熱して蒸気を発生
4. パイプで輸送
5. 蒸気タービンで電力を発生

原子炉からは使用済み燃料棒を取り出す必要がある．

## 効率的な原子力発電がしたい ![](https://img.shields.io/badge/Factorio-0.16.51-yellow.svg)

原子炉には，辺を接する原子炉の数に応じた隣接ボーナスが発生する．
燃料棒を節約するために隣接ボーナスを利用することが望ましい．
燃料棒の出し入れスペースの観点から4個の原子炉を2x2に配置することをおすすめする．

![2018-08-12 23 33 56](https://user-images.githubusercontent.com/10131175/44003114-863f022c-9e88-11e8-80dc-d3463ebb831a.png)

原子炉2x2につりあう熱交換器は48個，蒸気タービンはおおよそ80個．
12x4，20x4と考えると以下の配置x4が考えられる．

![2018-08-12 23 34 35](https://user-images.githubusercontent.com/10131175/44003115-866d53ca-9e88-11e8-9ec7-5379086f4b9c.png)
![2018-08-12 23 35 38](https://user-images.githubusercontent.com/10131175/44003116-8696a7e8-9e88-11e8-9f15-3c544cecdd8a.png)

このとき熱交換器1セットごとに汲み上げポンプが必要．
また水や蒸気の輸送が長距離になる場合は必要に応じてポンプを挟む．

1セットとしては蒸気タービン過剰だが人工衛星みたいでかっこいい．

![2018-08-13 2 20 43](https://user-images.githubusercontent.com/10131175/44004587-8f63c3b2-9e9f-11e8-87b3-0be46d7505da.png)

# 鉄道ネットワーク

## 鉄道のいろは ![](https://img.shields.io/badge/Factorio-0.16.51-yellow.svg)

### 手動モード

WASDで移動

駅・信号を無視して移動できる

### 自動モード

機関車は前進しかできない

駅・信号は鉄道の進行方向に対して右側に配置することで機能する

## 自動モードと駅の基本 ![](https://img.shields.io/badge/Factorio-0.16.51-yellow.svg)

線路に機関車と駅を設置する．

![default](https://user-images.githubusercontent.com/10131175/43993706-dffa22ae-9dcc-11e8-99e7-96023dbc0fa9.png)

駅ないし機関車をクリックしてA駅を目的地に設定し，➡️ボタンを押すことで自動的にA駅に向かう．

![default](https://user-images.githubusercontent.com/42291386/43992648-6b97f342-9dbc-11e8-860f-7476cb04aedd.png)

## 貨物車両にアイテムを積み下ろしたい ![](https://img.shields.io/badge/Factorio-0.16.51-yellow.svg)

基本形．

![2018-08-09 1 19 31](https://user-images.githubusercontent.com/10131175/43850244-5fe980f2-9b72-11e8-9748-6dd8ee7c186b.png)

## 貨物車両にアイテムを速く積み下ろしたい ![](https://img.shields.io/badge/Factorio-0.16.51-yellow.svg)

ベルトの両側を利用する．

![2018-08-09 1 10 11](https://user-images.githubusercontent.com/10131175/43850246-62b6c380-9b72-11e8-94fc-ea90fadb78a3.png)

分配器を用いてベルトの両側に振り分ける．上流のベルトと分配器は高速にする．

![2018-08-09 1 56 57](https://user-images.githubusercontent.com/10131175/43852182-8ccc162a-9b77-11e8-8530-dc8ce1222aed.png)

分配器を用いてベルトの両側に振り分ける（１出力）．

![2018-08-09 2 01 55](https://user-images.githubusercontent.com/10131175/43852504-5c03d5d6-9b78-11e8-8b27-966cf58f9e07.png)

貨物車両の両側から積み降ろす．

![2018-08-09 1 25 15](https://user-images.githubusercontent.com/10131175/43850524-24b6fc98-9b73-11e8-8b52-2e06f2b685cd.png)

両側から積み下ろして線路の下を通す．

![2018-08-09 1 38 48](https://user-images.githubusercontent.com/10131175/43851223-075e2e30-9b75-11e8-85a2-5126ba7ae5b6.png)

積み込み版．

![2018-08-12 21 52 36](https://user-images.githubusercontent.com/10131175/44002203-2a7af8be-9e7a-11e8-9b46-eb3f7d470152.png)

ベルトの本数を増やす．

![2018-08-09 1 47 52](https://user-images.githubusercontent.com/10131175/43851683-4e3ff5f8-9b76-11e8-8c24-4483a5eee77f.png)

## 貨物車両へのアイテムの積み下ろし時間のロスを削減したい ![](https://img.shields.io/badge/Factorio-0.16.51-yellow.svg)

チェストをバッファとして利用することで，バッファからアイテムを供給しながら列車を運行できる／短時間でアイテムを積み込める．

![2018-08-09 2 23 56](https://user-images.githubusercontent.com/10131175/43853517-58518070-9b7b-11e8-91de-ce558ecd200a.png)

バッファを利用しつつベルトの本数を増やす．

![2018-08-09 2 32 36](https://user-images.githubusercontent.com/10131175/43853977-8d94c05c-9b7c-11e8-8e22-b2950177e5fe.png)

積み込み版．

![2018-08-12 22 22 28](https://user-images.githubusercontent.com/10131175/44002485-5141666e-9e7e-11e8-960a-197e99ea979a.png)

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
/c game.player.force.research_all_technologies()
```

## アイテムを無限に生成したい ![](https://img.shields.io/badge/Factorio-0.16.51-yellow.svg)

[コンソールを起動](#コンソールを起動したい-)して以下のコマンドを実行する．

```
/c game.player.cheat_mode=true
```

## アイテムをまとめて生成したい ![](https://img.shields.io/badge/Factorio-0.16.51-yellow.svg)

[コンソールを起動](#コンソールを起動したい-)してコマンドを実行する．
以下は鉄板を100個生成する例．

```
/c game.player.insert{name="iron-plate", count=100}
```

`name`にはアイテムの内部名称を指定する．
代表的な内部名称を以下に示す．

| 通称 | 内部名称 |
|----|----|
| 鉄板 | iron-plate |
| 銅板 | copper-plate |
| 搬送ベルト | transport-belt |
| インサータ | inserter |

全ての内部名称は[Official Factorio Wiki](https://wiki.factorio.com/)の個別アイテムページ右ペインで確認できる．

## ズームイン／ズームアウトがしたい ![](https://img.shields.io/badge/Factorio-0.16.51-yellow.svg)

スクロールのほか，[コンソールを起動](#コンソールを起動したい-)して以下のコマンドを実行してもズームができる．

```
/c game.player.zoom=1
```
