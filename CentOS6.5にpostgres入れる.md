# yumでインストール
```yum -y install postgresql-server```

# postgresユーザーにチェンジ
```sudo su postgres```

# 環境変数設定
```PGDATA=/var/lib/pgsql/data; export PGDATA```

# 移動してinitdb
```
cd /var/lib/pgsql/data
initdb
```  




