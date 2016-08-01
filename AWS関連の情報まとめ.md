# タスク

AWS CodePipelineを用いて、
ビルドしたdockerイメージをECRに登録し、ECSクラスタを構築する

(余力があれば以下を実施)

javaの簡単なアプリを書いて、
githubへpushされたことをAWS CodePipelineで検知し、
パイプラインに定義したタスクを走らせること

## 2016/08/01の作業進捗

### 調査

#### AWS CodePipeline
 - http://inokara.hateblo.jp/entry/2015/07/15/185807
 - http://dev.classmethod.jp/cloud/aws/aws-codepipeline-introduction/

#### ECRについて概要調査
 - http://qiita.com/zakky/items/be1e1a20cf7718ffae73
 - http://dev.classmethod.jp/cloud/ecr-on-ecs-eb/

##### ECRとは?
 - docker準拠のコンテナイメージを保管するためのレポジトリサービス。
 - docker buildコマンドで作成したコンテナイメージを登録することができる。
　 - コンテナイメージの転送はhttps
　 - ECRへのpushはdockerコマンドを使用可能(docker push)

##### ECRを使用する手順
 1. ECRレポジトリ作成
 1. dockerイメージ作成: docker build
 1. dockerイメージ登録: docker push
 1. dockerイメージ登録確認: aws ecr list-images

#### ECSについて
 - http://qiita.com/con_mame/items/1df441d86c703a0e6fa6
 - http://haws.haw.co.jp/tech/jenkins-job-on-ecs/

#### Jenkinsのジョブ実行環境にdockerコンテナを使う
 - http://haws.haw.co.jp/tech/jenkins-job-on-ecs/

