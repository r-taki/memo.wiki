実用的な作業環境を構築するために、rbenv,direnvなども入れてます。

# 事前インストール
## Ruby on Rails開発に必要なパッケージ をインストール(CentOSの場合)
```bash
sudo yum -y install libyaml libyaml-devel zlib zlib-devel readline readline-devel openssl openssl-devel libxml2 libxml2-devel libxslt libxslt-devel sqlite-devel git
```

## nodeをインストール
```bash
sudo rpm -ivh http://ftp.riken.jp/Linux/fedora/epel/6/x86_64/epel-release-6-8.noarch.rpm
sudo yum install nodejs npm --enablerepo=epel
```  

## direnvをインストール
### Goが必要なので先にインストール
```bash
sudo yum install golang
```
### direnvをクローンしてインストール
```bash
git clone https://github.com/zimbatm/direnv
cd direnv
sudo make install
```
.bashrcに追加
```bash
echo 'eval "$(direnv hook bash)"'>> ~/.bashrc
```

# 開発環境構築
## rbenv、ruby-buildインストール
```bash
git clone https://github.com/sstephenson/rbenv.git ~/.rbenv
git clone https://github.com/sstephenson/ruby-build.git ~/.rbenv/plugins/ruby-build
```
## .bush_profileに追加(.bashrcのが良い？)
```bash
echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bash_profile
echo 'eval "$(rbenv init -)"' >> ~/.bash_profile
source ~/.bash_profile
```
## rubyインストール
### rbenvで必要なバージョンのrubyをインストールする  
```rbenv install -l``` でインストール可能なバージョンをチェック。  
```rbenv install バージョン名``` で必要なバージョンのrubyをインストール。  
```rbenv global バージョン名``` で、グローバルのバージョンを指定可能。  
※1.8.7はインストールが大変なので、使いたい場合は頑張って。(CentOS側のopensslバグが原因らしい)

### gemアップデート
最新版をグローバルに設定して、gemをupdate。  
```bash
rbenv local バージョン名
gem update
```
overwriteはわからなければ全部[y]でOK。

## railsアプリ構築
プロジェクトのディレクトリを生成  
ディレクトリに入ってrbenv localでプロジェクトのrubyのバージョンを固定
### budleのgemを入れて初期化
```bash
gem install bundle
bundle init
```
### Gemfileにrails追加
```echo 'gem "rails"' >> Gemfile```(元々書かれてるバージョンもあるので中身見た方が良い)  
### railsをインストールしてプロジェクト生成
RSpec入れるのでtest::unitは組み込まない。
```bash
bundle install --path vendor/bundle
bundle exec rails new . -T
```
nokogiriで落ちるなら  
```bundle config build.nokogiri --use-system-libraries```

### gemfile修正(色々追加)
```ruby
group :development, :test do
  gem 'rspec-rails'
  gem 'guard-rspec'
  gem 'spring-commands-rspec'
  # gem 'factory_girl_rails'
  gem 'spring'
end
```
factory_girlは設定が必要なので後で入れる。(任意)
いらなければcoffeeとかも消して、bundle update  
```bash
bundle update
```

## RSpecとspring初期化
```bash
bundle exec rails g rspec:install
bundle exec spring binstub --all
```

## rails rspec rakeでbundle execを省略する 
```bash
echo 'export PATH=$PWD/bin:$PATH' >> .envrc
direnv allow
```  
.envrcにexport書く時、allowしろってエラー出ても、allowするので気にしない。

# Rails起動
```rails s```で起動すればブラウザでアクセス出来る。構築完了。

# 困ったとき
## gemのコマンドが通らない
```rbenv rehash```で読み直ししてみる。