# yumでインストール
```yum -y install postgresql-server```

# postgresユーザーにチェンジ
```sudo su postgres```

# 環境変数設定
```PGDATA=/var/lib/pgsql/data; export PGDATA```

# 移動してinitdb→再起動
```
cd /var/lib/pgsql/data
initdb
exit
sudo service postgresql restart
```  
#pgadminも入れる
以下参考にして入れる
>参考  
>http://www.tomoyan.net/dokuwiki/linux/centos_rpmfusion  
>http://ftp-srv2.kddilabs.jp/Linux/distributions/fedora/epel/6/x86_64/epel-release-6-8.noarch.rpm




