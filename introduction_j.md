# Limit Mob Spawnの概要
このmodはMinecraftのMob(動物やモンスターなど)のスポーンを制限するModです。
制限する条件はプリセットで用意された条件のパラメータを変更し，組み合わせることで作成できます。

vanillaではピースフルにしてしまうとモンスターがスポーンしなくなるだけではなく，他の部分も簡単になってしまいます。モンスターのスポーンのみ消したい場合に有効です。
また，トラップの建築では湧きつぶしを行い効率を上げますが，湧きつぶしは面倒ですし時間もかかります。その場合このmodでトラップ以外の部分のスポーンを阻害し湧きつぶししたのと同じ効果を得られます。

# 条件の種類
設定できる条件には以下のものがあります。
* Position(位置)
  * (minX, minY, minZ) -> (maxX, maxY, maxZ)の直方体の内部を指定する。
  * 例えば(0, 0, 0) -> (16, 256, 16)で(0, 0)地点のチャンクを指定できる。
* Dimension
  * 通常世界(`minecraft:overworld`)
  * ネザー(`minecraft:the_nether`)
  * エンド(`minecraft:the_end`)
  * その他Mobで追加されるディメンションにも対応。
* Biome
  * 平原(`minecraft:plains`)
  * ジャングル(`minecraft:jungle`)
  * など
* Light Level
  * Layerと明るさを指定
  * Layerは太陽の明るさか，光源を含む明るさかを指定
  * 実際の明るさが指定した明るさ以上であるとスポーンしなくなる。
* Entity Type(エンティティ)
  * ゾンビ(`minecraft:zombie`)
  * スケルトン(`minecraft:skeleton`)
  * コウモリ(`minecraft:bat`)
  * ウシ(`minecraft:cow`)
  * など。他modで追加されるmobにも対応。
* Entity Classification(エンティティの種類)
  * monster
  * creature
  * ambient
  * water\_creature
  * water\_ambient
  * misc
  * 以上の6種類のみ。
* Spawn Reason(スポーンの原因)
  * natural
  * chunk\_generation
  * spawner
  * structure
  * breeding
  * mob\_summoned
  * jockey
  * event
  * conversion
  * reinforcement
  * triggered
  * bucket
  * spawn_egg
  * command
  * dispenser
  * patrol

また，条件を組み合わせるためにAnd, Or, Notの条件を用意しています。
例えば，Dimension, Position, Entity Typeを組み合わせることで，あるディメンションのある地点にこの種類のmobは湧かせないといった指定ができます。

[GitHub](https://github.com/Kotori316/LimitMobSpawn/tree/master/src/test/resources/data/limitmobspawn/limitmobspawn)に設定ファイルの例を公開しているので参考にしてみてください。

# 設定の種類
Limit Mob Spawnには3つの設定があります。
* Default
* Deny
* Force

Defaultではスポーンを阻害せず，もともとの処理を継続します。
Denyではスポーンを阻害します。
Forceではスポーンを強行します。結果，普通ではわかない場所(空中や地中など)にスポーンします。明るい場所ではわかないです。

# 条件の設定
条件の設定は以下の方法で行います。
* データパック
* コマンド

それぞれについて説明します。

## データパック
データパック内に条件を記述したJsonファイルを置き，読み込ませます。
ファイルは`(データパック名)/data/(名前空間)/limitmobspawn/*.json`となるように設置します。(1.16では`(データパック名)/data/(名前空間)/limit-mob-spawn/*.json`)
データパックの一例を公開していますので，参考にしてください。

* [1.16.5](https://drive.google.com/file/d/1dKllWKcMzzbntWeRdm5vqLF0EbD-vGNg/view?usp=sharing)
* [1.17](https://drive.google.com/file/d/10_pWMPAv-ViA1Luz7esKiaAlLvDiwaii/view?usp=sharing)
細かいJsonファイルの書き方は別ページにて説明します。

## コマンド
**コマンドの実行にはチート権限が必要です**。ワールドごとにコンフィグが生成されるので，そこで変更することもできます。

`/limitmobspawn`コマンド(1.16では`/limit-mob-spawn`)から条件の追加(add)，削除(remove)，確認(query)ができます。補完を出すようにしているので，それに従って入力することでミスを減らせます。

詳細は[こちら](https://github.com/Kotori316/LimitMobSpawn/wiki/command_j)。

# カテゴリーごとのスポーン数の制限

もともとMinecraftにはエンティティの種類ごとにスポーンする数の上限が定められています。
このModではその制限値を任意に変更できる仕組みを実装しています。
(現状エンティティの種類ごとの制限のみ実装してあります)

## コマンド

`/limitmobspawn category_limit set <category> <limit>`

現状の設定を確認したい場合は
`/limitmobspawn category_limit query`
