## デプロイについて
(後で内容を下に移動する)


# 概要
本リポジトリは、production 及び master ブランチに変更を取り込むと、ビルド・マイグレーション・デプロイといったプロセスが自動で走るようになっています。  
このWikiでは、それらのプロセスを自動実行している仕組みについて説明します。  
デプロイが走らない、などの問題が発生した際は、このWikiでビルド・デプロイプロセス全体の流れを把握しておくと、解決しやすくなると思います。  

# 本題

## 全体のざっくりとした流れ
- AWS CodePipelineで本リポジトリのproduction 及び masterブランチを監視しています。
  - production -> 本番AWS
  - master -> ステージングAWS
- productionかmasterブランチに変更があった時、AWS CodePipelineがGithubからソースを取り込みます。
- 取り込んだソースを、AWS CodeBuildでビルドし、新しいDockerイメージを作成、ECRへpushします。
- DBに変更が加えられる場合は、マイグレーションが実行されます。
- AWS CodeDeployで、[ブルー/グリーンカナリアデプロイ](https://circleci.com/ja/blog/canary-vs-blue-green-downtime/) が実行されます。
- 検証用環境(8443ポート)で問題がなければ、リリースします。

<img src="https://user-images.githubusercontent.com/63987213/211466330-6b1a5d7f-9981-4afc-b3c3-7d75325ae4c2.png" width=200>

以下、各節で各プロセスについて、どのように設定されているかなどの詳細な説明を行います。

## CodePipelineによるブランチの監視設定について
ブランチの監視設定は、AWS CodePipelineによって行われています。  
AWSコンソール -> CodePipeline　-> 一番上のパイプラインを開くと、以下のような画面が表示されます。  

<img src="https://user-images.githubusercontent.com/63987213/211467991-2ae6c68a-5ae8-4b16-9b25-11ce413c49c2.png" width=800>

「編集」を押してパイプラインの中身を確認してみましょう。  

<img src="https://user-images.githubusercontent.com/63987213/211468531-132fc1e0-cd9b-4f14-ae21-1b6f691300ae.png" width=600>

「ステージを編集する」を押してアクショングループを開きます。

<img src="https://user-images.githubusercontent.com/63987213/211468681-af5a6ecc-62f1-48e1-9710-3ddd34f61267.png" width=300>

Sourceの編集ボタンをクリックします。

<img src="https://user-images.githubusercontent.com/63987213/211468962-3c96e398-9df8-4632-9e0a-4de32e326d4d.png" width=800>

これが本リポジトリの対象ブランチを監視している設定です。  
アクションプロバイダーとしてGithub(バージョン1)が選択され、Githubウェブフックによってパイプラインプロセスが開始されるようになっています。  
Githubとやり取りするための認証や対象リポジトリ・ブランチの設定は、「Githubに接続する」ボタンから行います。 　
「Githubに接続する」ボタンを押すと、Githubで認証が行われ、その後以下のような画面が表示されます。

<img src="https://user-images.githubusercontent.com/63987213/211469745-2cbf87d4-8781-4928-a892-134e79ae00ac.png" width=800>

画面がこのような状態になったら、自身のGithubアカウントがアクセスできるリポジトリと、そのブランチの一覧がセレクトボックスで表示できるようになります。  
その中から、設定したいリポジトリとブランチを指定し、右下の「完了」 -> 右上の「保存」を押すことで設定が完了します。  
  
以上が、選択したブランチに変更があったときに、パイプラインを開始する設定になります。

注意！
- あと半年くらいのうちに、Githubアクションブロバイダーはバージョン2に変えることが推奨されています。
- バージョン1は個人のGithubアカウントで認証を行いますが、バージョン2はアプリベースで認証を行います。
- 参考: https://dev.classmethod.jp/articles/aws-codepipeline-github-connection-v2/

## ソースの取り込みとビルドについて
パイプラインが開始されると、まずは最新のソースをブランチから取り込み、ビルドフェーズへ渡します。  
取り込んだソース情報は、先ほどのSourceアクション編集画面の下側にある、「出力アーティファクト」という欄で名前をつけて次のフェーズへ渡します。 　

<img src="https://user-images.githubusercontent.com/63987213/211471071-0ee29832-621d-4d9a-86d9-88d54e4a82b7.png" width=600>

(「変数の名前空間」は自動で入力されたものなので一旦無視して良い)

Sourceアクションの次の「Build」アクションの編集画面では、「入力アーティファクト」の欄にこの「SourceArtifact」という名前を入れて、Sourceアクションからの情報を受け取れるようにしています。

<img src="https://user-images.githubusercontent.com/63987213/211471423-e6ec41f4-ca5d-49a5-8b29-f360fc9a2524.png" width=400>

ビルドフェーズでは、最新のソースに対してdockerイメージを新たにビルドし、AWS ECRへpushします。  
そのビルドにはスクリプトを書いていて、次のファイルに記述されています。
- production -> [production-ph2-deploy/buildspec.yml](https://github.com/glossom-dev/yanmaga-jp/blob/master/production-ph2-deploy/buildspec.yml)
- master -> [ph2-deploy/buildspec.yml](https://github.com/glossom-dev/yanmaga-jp/blob/master/ph2-deploy/buildspec.yml)

これらのスクリプトでは、大まかに次のことをおこなっています。
- ECRにログイン
- 最新ソースに対するDockerイメージのビルド
  - タグには毎回新しく固有の文字列を使用。latestはアンチパターン。
- ビルドしたイメージをECRへpush
-  _タスク定義ファイル_ の`<APP_IMAGE>`プレースホルダを、最新タグ名を含めたイメージ名に置換
- ビルドに必要なファイルを、アーティファクトとして指定

なお、 _タスク定義ファイル_ はAWS ECSにおいて、各タスクでどのイメージをどのように動かすかや、必要な環境変数などの情報を記載するファイルです。  
これらは、各環境、サービスごとに存在します。
- production
  - [production-ph2-deploy/yanmaga-prod-jp-task-def.json](https://github.com/glossom-dev/yanmaga-jp/blob/master/production-ph2-deploy/yanmaga-prod-jp-task-def.json)
  - [production-ph2-deploy/yanmaga-prod-admin-task-def.json](https://github.com/glossom-dev/yanmaga-jp/blob/master/production-ph2-deploy/yanmaga-prod-admin-task-def.json)
  - [production-ph2-deploy/yanmaga-prod-alpha-task-def.json](https://github.com/glossom-dev/yanmaga-jp/blob/master/production-ph2-deploy/yanmaga-prod-alpha-task-def.json)
  - [production-ph2-deploy/yanmaga-production-jp-worker-task-def.json](https://github.com/glossom-dev/yanmaga-jp/blob/master/production-ph2-deploy/yanmaga-production-jp-worker-task-def.json)
- master
  - [ph2-deploy/taskdef.json](https://github.com/glossom-dev/yanmaga-jp/blob/master/ph2-deploy/taskdef.json)
  - [ph2-deploy/admin-taskdef.json](https://github.com/glossom-dev/yanmaga-jp/blob/master/ph2-deploy/admin-taskdef.json)
  - [ph2-deploy/yanmaga-ph2-app-worker-task-def.json](https://github.com/glossom-dev/yanmaga-jp/blob/master/ph2-deploy/yanmaga-ph2-app-worker-task-def.json)

ここで、workerサービスに関するデプロイは、[ブルーグリーンデプロイメント](https://www.redhat.com/ja/topics/devops/what-is-blue-green-deployment)ではなく[ローリングデプロイメント](https://garafu.blogspot.com/2018/11/release-strategy.html#rolling)を行います。  
workerは基本的に、更新に伴うエンドユーザから見える部分の変更がないため、動作確認などを行わずデプロイしてしまうためです。  
ローリングデプロイメントでは、ブルーグリーンデプロイメントで行うようなJSONによるタスク定義ファイルを通したデプロイができません。  
代わりに、タスク定義ファイルの内容をbuildspec.ymlで直接作成し、imagedefinition-worker.jsonとして出力アーティファクトに含めています。  
これにより、workerサービスは個別ローリングアップデートを実施します。  
  
worker用のタスク定義JSONファイルは、CodePipeline上では使われていませんが、ecspressoで手動更新する場合のために用意されています。  
AWSコンソールでもマシンスペックの変更などは可能ですが、コードベースで行えた方が便利です。  
詳細については、以下のWikiで説明されています。  
[[workerのタスク定義変更時のデプロイ]]

Buildアクションを最初から作成する場合は、「アクションの追加」をクリックし、必要項目を入力します。

<img src="https://user-images.githubusercontent.com/63987213/211493224-ad15480e-54fc-4c95-84e3-c7f3484007de.png" width=300>
<img src="https://user-images.githubusercontent.com/63987213/211492884-39bd0e8e-ff58-41f7-9ac4-5247ee933bd5.png" width=800>

アクションプロバイダーで「AWS CodeBuild」を選択し、アクション名、入力アーティファクトを入力します。 　
次に、CodeBuildプロジェクトを作成するため、「プロジェクトを作成する」ボタンをクリックします。  

<img src="https://user-images.githubusercontent.com/63987213/211493824-dcfe68bb-04ee-4414-9abe-de13df52463e.png" width=400>
<img src="https://user-images.githubusercontent.com/63987213/211496562-f2642afb-6b47-4db5-9a8c-3a8b465b38c5.png" width=400>
<img src="https://user-images.githubusercontent.com/63987213/211494016-4d288bd7-e5da-47e5-be32-ee8c1191ed22.png" width=600>

プロジェクト名と、環境情報を画像のように入力します。  
また、本プロジェクトでは、ステージングと本番で異なるbuildspec.ymlがあるため、明示的にパスを指定します。  
必要項目を記入したら、一番下の「CodePipelineに進む」をクリックします。  
  
CodeBuildプロジェクトが作成できたら、アクションの作成画面でプロジェクト名のところに作成したプロジェクトの名前を記入します。 　
  
最後に、ビルドが完了したらまた次のアクション(MigrateではなくDeployアクション)にアーティファクトを渡すよう、Buildアクションの編集画面で設定し、「完了」をクリックします。  

<img src="https://user-images.githubusercontent.com/63987213/211474240-20717093-5588-4e6d-b5c5-6aa1b6e88722.png" width=500>

これで、ビルド周りの設定は完了です。
  
作成したアクションの「AWS CodeBuild」というリンクをクリックすると、対応するCodeBuildのページへ飛びます。

<img src="https://user-images.githubusercontent.com/63987213/211489339-02893f7f-d39e-446f-80d1-8e77231c03f6.png" width=300>
  
<img src="https://user-images.githubusercontent.com/63987213/211492324-b1754265-39ea-4c1e-9953-d08cc841f203.png" width=500>

CodeBuildのページでは、ビルドの履歴やログを確認することができます。  
ビルドで失敗した場合は、ここで原因を調査します。  


## マイグレーションについて
Migrateアクションは、DBでスキーマ更新などの変更を行うために実施されます。  
Migrateアクションにも、CodeBuildを使い、別のCodeBuildプロジェクトを作成しています。  
Migrateアクションには、最初のソース取り込みアクションが完了したら実行されるよう、入力アーティファクトに「SourceArtifact」と記入されています。  
<img src="https://user-images.githubusercontent.com/63987213/211482792-b9b396fe-c7b5-4f1f-b256-d7081eca48c9.png" width=300>

BuildアクションのCodeBuildプロジェクトとの違いは、マイグレーション用のmigrate-buildspec.ymlを指定している点です。  
migrate-buildspec.ymlは、対応するタスク定義ファイルを使ってマイグレーション用のコンテナを走らせています。  
これらのbuildspecとタスク定義ファイルによって、最新ソースを元にしたマイグレーション用のコンテナを立ち上げて、`bundle exec rails db:migrate`を実行しています。　　
- ステージング
  - buildspec: [ph2-deploy/migrate-buildspec.yml](https://github.com/glossom-dev/yanmaga-jp/blob/master/ph2-deploy/migrate-buildspec.yml)
  - 対応するタスク定義ファイル: [ph2-deploy/migrate-taskdef.json](https://github.com/glossom-dev/yanmaga-jp/blob/master/ph2-deploy/migrate-taskdef.json)
- 本番
  - buildspec: [production-ph2-deploy/migrate-buildspec.yml](https://github.com/glossom-dev/yanmaga-jp/blob/master/production-ph2-deploy/migrate-buildspec.yml)
  - 対応するタスク定義ファイル: [production-ph2-deploy/migrate-task-def.json](https://github.com/glossom-dev/yanmaga-jp/blob/master/production-ph2-deploy/migrate-task-def.json)

<img src="https://user-images.githubusercontent.com/63987213/211498313-54b006ca-8ebb-47c5-8474-1fb7382e480e.png" width=400>

マイグレーション後に実行したいアクションは特にないので、出力アーティファクトの指定は行っていません。

## デプロイについて
