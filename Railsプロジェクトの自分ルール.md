# rails g scaffoldで一気に作らない
```
rails g controller コントローラー名
rails g model モデル名
```
で個別に作る。

# model作成後、手動でマイグレーションファイルを編集する
railsの理念的にはカラムの並びはあまり考慮する必要の無い情報かもしれないが、業務的にはGUIでDBを覗く機会も多々あるため、並びも多少は考える。  
indexは```add_index(:posts, :category_id)```で貼っていく。

# 多対多のリレーションにhas_and_belongs_to_manyは使わない
```belongs_to through```を使う。  
例：```has_many :posts, :through => :post_tags```