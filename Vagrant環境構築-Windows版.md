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
初期設定だと、これから行うVMの追加などに支障が出るケースがあるため、ホームディレクトリを変更する。(ユーザーディレクトリの日本語問題)  
VAGRANT_HOMEを追加し、マルチバイト文字の使われていない任意のディレクトリを指定する。  

なお、この問題はWindows7以降などで、ユーザー名を日本語で生成してしまった場合に現れやすい。らしい。  
(Vagrantのバージョンによって問題となったりならなかったり。)

# VMの追加
vagrantにVMを追加する。
```vagrant box add 名前 boxのurl```  
Sample  
```vagrant box add centos65 http://developer.nrel.gov/downloads/vagrant-boxes/CentOS-6.5-x86_64-v20140504.box```  

結構時間がかかるので、休憩。  

# プロジェクトの準備
解りやすい場所に任意のディレクトリを作成し、	その中に移動。```vagrant init VM名```を実行する。(Sample通りに作ったなら、VM名はcentos65)  
Vagrantfileが生成されるので、場所を覚えておく。(後で修正する)  

# vagrantの利用
```vagrant up```で起動出来る状態になっているので、起動する。  
sshでログイン。Windowsの場合はPuttyかなんかのsshクライアントが必要となるのでインストールする。  

vagrantの起動ログを見ればわかるが、ログイン先は 127.0.0.1:2222  
IDとPASSはvagrant  


Vagrant環境でのrailsアプリケーションの作り方 に進む