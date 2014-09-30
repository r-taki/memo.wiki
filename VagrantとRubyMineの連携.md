#メモ 
gem 'ruby-debug-ide'  
gem 'debase'  

ruby2.1.3だとdebaseが入らないので注意。(原因は未調査)  
2.1.2なら入る。 

一回ローカル消してvagrantからコピーしよう、とか思った時にAutomatic Uploadオンにしとくとvagrant環境の方も消えるので注意

setting > vagrant  
利用したい環境のVagrantfileがあるディレクトリを指定  

RubyMine Gem Managerが裏で色々やっちゃうのを避けるために  
Tools > Deployment > Options > Exclude items by name に
bundle*  
を追加しておくと良い(bundler派の人はbundler*)  