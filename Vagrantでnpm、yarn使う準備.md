vagrant環境はデフォルト設定だとシンボリックリンク貼れないので許可する

`Program Files/Oracle/VirtualBox`

`vboxmanage list vms`

でシンボリックリンク貼りたい対象のvmの名前を確認

対象のVagrantfileに以下を追記

```
config.vm.provider :virtualbox do |vb|
  vb.customize ["setextradata", :id, "VBoxInternal2/SharedFoldersEnableSymlinksCreate/vmの名前", "1"]
end
```

※1が何かは確認してない

vagrant再起動