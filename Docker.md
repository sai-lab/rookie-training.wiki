# Docker入門
手軽に使えることで人気の仮想コンテナツールDockerの入門講座です．

## Dockerとは

### Dockerがなぜ生まれたのか
- Docker社(旧DotCloud社)が開発
- dotCloudというPaaSを提供していた
- 自分が開発したアプリケーションをクラウドに
  アップロードして，クラウド上で実行できるというもの
- PaaSでは実行フレームワークや各種ライブラリを
  クラウド側で用意されている
- しかし，自分が使いたいライブラリがクラウド上に用意されていなかったりする
- そこで，利用者が独自のPaaS環境を自由に構築できるように
  dotCloudのコアコンポーネント(コア技術みたいなもの)
  を公開した

## Dockerの役割
- アプリケーションイメージの作成と実行
- アプリケーションの実行に必要なファイルを全て含んだアプリケーションイメージを作成する
- 実際にアプリケーションを実行する実行基盤
- 一般的なPaaSでは実行環境はクラウド側で用意するので，開発者はクラウド環境に合わせる必要がある
- しかしDockerならアプリケーションのコードだけでなく
  実行に必要なすべてのファイルを含んだ「アプリケーションイメージ」
  を作成できる
- これをDockerイメージという

## Dockerのすごいところ
- 実行環境とアプリケーションを管理できる
  - 手元の環境では動くのにサービス環境では動かないという問題が無くなる
  - インフラエンジニアとアプリケーション開発者のやりとりが楽に
  - チーム開発でも楽!

## Dockerのインストール

```
wget -qO- https://get.docker.com/ | sh
sudo usermod -aG docker vagrant
sudo start docker
sudo status docker
```

```
[host]
sudo docker run -i -t ubuntu:14.04 /bin/bash
[docker]
apt-get update && apt-get upgrade -y
apt-get install apache2
Ctrp-p Ctrl-q
docker stop ubuntu01
```

## コンテナのライフサイクル
- docker run でコンテナ生成コンテナ起動
- docker stop でコンテナ停止
- docker start でコンテナ起動
- docker rm でコンテナ削除

## dockerでApacheを起動してみよう

- Vagrantfileを編集

```
# config.vm.network :forwarded_port, guest: 80, host: 10100
config.vm.network :forwarded_port, guest: 8000, host: 10100
```

- dockerのイメージ保存

```
[host]
docker start ubuntu01
docker attach ubuntu01
docker commit ubuntu01 vagrant/apache2:ver1.0
docker rm ubuntu01
docker images vagrant/apache2
docker rm ubuntu01
docker run -it -p 8000:80 --name web01 vagrant/apache2:ver1.0 /bin/bash
[docker]
echo 'Hello, Docker' > /var/www/html/index.html
service apache2 start
Ctrl-p Ctrl-q でホストOSに戻る
```

- ブラウザで 133.92.147.245:10100にアクセス
- 書き込んだ内容が表示されていることを確認

- dockerのApacheのアクセスログを書く

```
[host]
vagrant diff web01
docker cp web01:/var/log/apache2 tmp
cat tmp/access.log
```

#Dockerhub

# 参考資料
  - [Docker実践入門](http://gihyo.jp/book/2015/978-4-7741-7654-3)
  - [Software Design 2014年12月号](https://www.amazon.co.jp/Software-Design-%E3%82%BD%E3%83%95%E3%83%88%E3%82%A6%E3%82%A7%E3%82%A2-%E3%83%87%E3%82%B6%E3%82%A4%E3%83%B3-2014%E5%B9%B4/dp/B00P1IQ8FC)
  - [ubuntu 14.04にDockerをインストール](http://qiita.com/koara-local/items/ee887bab8c7186d00a88)
  - [私のDocker TIPS](http://qiita.com/ZON009/items/7de6d36cad4eeb9727ef)
  - [Create a Docker group](https://docs.docker.com/engine/installation/linux/ubuntulinux/#/create-a-docker-group)
