環境別にbox作っとくと、壊して作り直してがスムーズに出来て便利。

#boxの作り方
任意の環境を作成  
box化したい環境のMACアドレス重複を回避するため、↓のコマンドを実行  

```sudo ln -s -f /dev/null /etc/udev/rules.d/70-persistent-net.rules```  
>参考：<a href="http://yyfor.blog.fc2.com/blog-entry-8.html" target="_blank">Vagrant Box化する際に必ずやっておくとこ</a>

環境をbox化  
```vagrant package```

package.boxがVagrantfileと同じディレクトリに生成される。

作ったboxは、初期のbox追加と同じように  
```vagrant box add centos65_custom package.box```  
みたいな感じで追加してやる。
