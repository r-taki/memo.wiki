# デバッグ用gem
Gemfileに2つのgemを追加  
gem 'ruby-debug-ide'  
gem 'debase'  

ruby2.1.3だとdebaseが入らないので注意。(原因は未調査)  
2.1.2なら入る。 

# Vangrant環境の指定
Setting > Vagrant > Instance folder に  
利用したい環境のVagrantfileがあるディレクトリを指定

# 除外ファイルの追加
RubyMine Gem Managerに裏で色々やられると同期で面倒なことになるため  
Tools > Deployment > Options > Exclude items by name に ```bundle*```  
を追加しておく(bundler派の人はbundler*)  
環境によって外すディレクトリは色々増えていくのでそこは好みで

# LocalとVagrant環境のソース連携
## LocalからVagrant環境へのソースの自動適応
Tools > Deployment > Automatic Upload にチェックを入れると、Localのソースを変更すると、Vagrant環境に自動で反映されるようになる。    
※Automatic Uploadで行われるのはLocal→VagrantであってVagrant環境を変更してもLocalには反映されない。  

### 注意点
一回ローカル消してVagrantからコピーしよう、とか思った時にAutomatic UploadオンにしとくとVagrant環境の方も消えるので注意

## Local、Vagrant環境のソースの相互適応
RubyMineのRemote Hostウィンドウで、プロジェクトのディレクトリを右クリック→Sync With Local...  
LocalとVagrant環境で差異のあるソースの一覧が表示される。  

表示された一覧に対して、\*マークの付いたカラムに、矢印やイコールなどの記号で差異の状況が表示される(基本的には、新しい方から古い方に対しての矢印が表示される)  
上にある再生マークを押せば、その矢印通りにデータが適応される。  
(*マークの付いたカラム上で左クリックすれば、適応のルールを変更することができる。→を←に変更とか)

# 注意点
- Gemの追加などはVagrant環境で行う前提、RubyMine側でbundle installとかは行わない。
- ↑の理由は、RubyMineのターミナルで利用するRubyにVagrant環境のRubyが指定できない(？)から。
- rails generateとかも、Vagrant環境で実行してから、localに持ってくる形で使う。