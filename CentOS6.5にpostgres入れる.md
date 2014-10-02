# yumでインストール
```yum -y install postgresql-server```

# 環境変数設定
```PGDATA=/var/lib/pgsql/data; export PGDATA```

# postgresユーザーでdbinit
```
sudo su postgres
cd /var/lib/pgsql/data
dbinit
```  




