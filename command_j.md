# Limit Mob Spawnのコマンド

コマンドには3つのサブコマンドがあります。

* 追加(add)
* 確認(query)
* 削除(remove)

それぞれのコマンドで設定の種類(default, deny, force)を選べます。

1.16では`/limit-mob-spawn`から始まります。1.17では`/limitmobspawn`に変更されました。
以下では1.17基準でコマンドの例を示しているので，1.16を使用している方は読み替えてください。

# Add 
`/limitmobspawn add (default|deny|force) <rule>`

新たなルールを追加します。コマンドを実行したワールドのすべてのディメンションに追加されます。

`<rule>`には具体的なルールを入れます。実装されているのは以下のものです。

* All
  * どんなときもTrueとなるルールです。
* And
  * `and[<rule1>, <rule2>...]`
  * それぞれの条件をANDで結合します。ルール1かつルール2といった場合に使用します。
* Or
  * `or[<rule1>, <rule2>...]`
  * 条件をORで結合します。
* Not
  * `not[<rule>]`
  * 条件を反転します。
* Position
  * `position[minX=?, maxX=?, minY=?, maxY=?, minZ=?, maxZ=?]`
  * (minX, minY, minZ), (maxX, maxY, maxZ)で作られる直方体の内部を指定します。
  * minYを省略すると0，maxYを省略すると256として扱われます。
  * 例:
    * `position[minX=-15,maxX=26,minY=36,maxY=90,minZ=36,maxZ=48]`
* Dimension
  * `dimension[dim=?]`
  * 例:
    * `dimentsion[dim=overworld]`
    * `dimension[dim=minecraft:the_end]`
* Entity Type
  * `entity[entity=?]`
  * エンティティの種類を指定します。`entity=`まで打つと候補が表示されます。
* Entity Classification
  * `classification[classification=?]`
  * エンティティの分類(モンスター，生き物，水中の生き物など)を指定します。種類を一括で指定しているようなものです。
* Spawn Reason
  * `spawn_reason[spawn_reason=?]`
  * スポーン理由を指定します。
  * 使えそうなのはSPAWNERくらい?
* Biome
  * `biome[biome=?]`
  * バイオームを指定します
* Biome Category
  * `category[category=?]`
  * バイオームのカテゴリーを指定します。バイオームを一括で指定するようなものです。

# Query

* `/limitmobspawn query`
* `/limitmobspawn query (world|datapack)`
* `/limitmobspawn query (world|datapack) (default|deny|force)`

Queryでは現在有効になっているルールを出力します。(world|datapack)ではワールドに保存されているルールかデータパックから読み込んだデータを選択できます。(default|deny|force)ではルールの種類を選択できます。

基本的に1番目を使用すればいいです。

# Remove

`/limitmobspawn remove (default|deny|force)`

指定した条件のルールをすべて削除します。ワールドに保存されているルールが対象で，データパックのルールは影響を受けません。
