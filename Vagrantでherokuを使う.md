# サインアップ
https://www.heroku.com/ からSign up for Heroku for freeからサインアップ。  

# アプリケーション生成
ダッシュボードから右上の＋クリック。  
App NameとRegion指定して、Create Add。

# toolbeltインストール
vagrantでCentOS使ってたので、とりあえずStandalone版をインストール。  
```wget -qO- https://toolbelt.heroku.com/install.sh | sh```  
  
すると
  
Add the Heroku CLI to your PATH using:
$ echo 'PATH="/usr/local/heroku/bin:$PATH"' >> ~/.profile
  
パス通せと言われるので、```echo 'PATH="/usr/local/heroku/bin:$PATH"' >> ~/.profile``` 実行。  
```source ~/.profile``` で一応再読み込み。

# 接続
とりあえずherokuに接続。  
```heroku login``` でメールアドレスとパスを聞かれるので入力。  
すると、herokuに公開鍵登録して良いか聞かれるので、[Y]で許可。  
(公開鍵作ってなかった場合、多分事前に作る必要あり)  

と、ここでエラー発生。  

Uploading SSH public key /home/vagrant/.ssh/id_rsa.pub... failed  
 !    Encoding error. Please ensure that all data in the request can be interpreted as UTF-8.  

なんかエンコーディングがダメとのこと。  
id_rsa.pub確認すると、コメント部分に日本語を発見。日本語のコメントを消して再度```heroku login```で成功。  

# Git
herokuのダッシュボードからPersonal Appsを確認すると、「アプリケーション生成」で作ったアプリケーションが追加されているので、それをクリック。  
codeのタブを確認すると、コマンドのサンプルが書かれているので、参考にしてソースをプッシュ。  
  
今回は、既に作成してあるアプリケーションをherokuに移行するのが目的だったので、対象アプリケーションのディレクトリに移動して、      ```heroku git:remote -a appname```  
  ```git push heroku master```