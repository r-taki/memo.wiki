#メモ 
gem 'ruby-debug-ide'  
gem 'debase'  

ruby2.1.3だとdebaseが入らないので注意。(原因は未調査)  
2.1.2なら入る。 

一回ローカル消してvagrantからコピーしよう、とか思った時にAutomatic Uploadオンにしとくとvagrant環境の方も消えるので注意

setting > vagrant  
利用したい環境のVagrantfileがあるディレクトリを指定  