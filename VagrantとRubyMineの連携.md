# デバッグ用gem
Gemfileに2つのgemを追加  
gem 'ruby-debug-ide'  
gem 'debase'  

ruby2.1.3だとdebaseが入らないので注意。(原因は未調査)  
2.1.2なら入る。 

# Vangrant環境の指定
Setting > Vagrant > Instance folder に  
利用したい環境のVagrantfileがあるディレクトリを指定

# LocalとVagrant環境のソース連携
Tools > Deployment > Automatic Upload にチェックを入れると、Localのソースを変更すると、Vagrant環境に自動で反映されるようになる。    
※Automatic Uploadで行われるのはLocal→VagrantであってVagrant環境を変更してもLocalには反映されない。

## 注意点
一回ローカル消してvagrantからコピーしよう、とか思った時にAutomatic Uploadオンにしとくとvagrant環境の方も消えるので注意

# 除外ファイルの追加
RubyMine Gem Managerが裏で色々やっちゃうのを避けるために  
Tools > Deployment > Options > Exclude items by name に ```bundle*```  
を追加しておくと良い(bundler派の人はbundler*)  