#Gemfileにtherubyracerを追加。
```gem 'therubyracer'```

#Gemfileにbootswatchを追加
```
gem 'twitter-bootswatch-rails'
gem 'twitter-bootswatch-rails-helpers'
```

```bundle install```

#bootswatch初期化(cosmoのテンプレート使う場合)
```
bundle exec rails g bootswatch:install cosmo
bundle exec rails g bootswatch:import cosmo
bundle exec rails g bootswatch:layout cosmo
```

#設定
app/assets/stylesheets/application.cssに
```*= require cosmo```
追記

app/assets/javascripts/application.jsに
```//= require cosmo```
追記

rails4.xの場合は
config/initializers/assets.rbに
```
Rails.application.config.assets.precompile += %w( cosmo.css )
Rails.application.config.assets.precompile += %w( cosmo.js )
```
追記

