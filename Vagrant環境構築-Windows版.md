Vagrantfileの詳細はまた後で。

# VirtualBoxのインストール
https://www.virtualbox.org/wiki/Downloads  
OSに合わせたインストーラをダウンロードしてインストール。  
他のVMでも良いが、解説ではVirtualBoxを利用。

# vagrantのインストール
https://www.vagrantup.com/downloads.html  
OSに合わせたインストーラをダウンロードしてインストール。

インストール出来たか確認```vagrant -v```

# ホームディレクトリの変更
初期設定だと、これから行うboxの追加などに支障が出るケースがあるため、ホームディレクトリを変更する。(ユーザーディレクトリの日本語問題)  
環境変数にVAGRANT_HOMEを追加し、マルチバイト文字の使われていない任意のディレクトリを指定する。  

なお、この問題はWindows7以降などで、ユーザー名を日本語で生成してしまった場合に現れやすい。らしい。  
(Vagrantのバージョンによって問題となったりならなかったり。)

ホームディレクトリにはboxとかが追加されるので、それなりに容量が必要。

※virtualboxのデフォルト仮想マシンフォルダにマルチバイト文字が入っているパスが指定されてても同じことが起きる。
その場合は、ファイル→環境設定→一般→デフォルトの仮想マシンフォルダーを変更する。

# Box(VM)の追加
vagrantにboxを追加する。  

http://www.vagrantbox.es/ ←boxが置いてあるので、好きなのを選択

```vagrant box add 名前 boxのurl```  
Sample  
```vagrant box add centos65 http://developer.nrel.gov/downloads/vagrant-boxes/CentOS-6.5-x86_64-v20140504.box```  

結構時間がかかるので、休憩。  

# プロジェクトの準備
解りやすい場所に任意のディレクトリを作成し、その中に移動。```vagrant init box名```を実行する。(Sample通りに作ったなら、box名はcentos65)  
Vagrantfileが生成される。  

# ネットワーク設定(これやらないと通信に時間がかかる)
Vagrantfileに以下を追記(off部分をonにしてる人もいるが、上手くいかなかったので要調査)
```ruby
config.vm.provider :virtualbox do |vb|
    vb.customize ["modifyvm", :id, "--natdnsproxy1", "off"]
    vb.customize ["modifyvm", :id, "--natdnshostresolver1", "off"]
end
```
いまいちよく分かってない。

# ポートフォワーディング
```
config.vm.network "forwarded_port", guest: 3000, host: 80
```

ポート指定なしでアクセス出来るように追加しておくと楽。  
(railsアプリなどで3000番使う場合の書き方。環境に合わせて変更。)

# vagrantの利用
```vagrant up```で起動出来る状態になっているので、起動する。  
sshでログイン。Windowsの場合はPuttyかなんかのsshクライアントが必要となるのでインストールする。  

ログイン先は 127.0.0.1:2222  
IDとPASSはvagrant

ログインしたらCentOSのファイアーウォールを切る
```chkconfig iptables off```

以上で準備完了

railsアプリを作る場合は、[Railsアプリケーションの作り方](https://github.com/r-taki/memo/wiki/Vagrant%E7%92%B0%E5%A2%83%E3%81%A7%E3%81%AErails%E3%82%A2%E3%83%97%E3%83%AA%E3%82%B1%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E4%BD%9C%E3%82%8A%E6%96%B9(CentOS))参照