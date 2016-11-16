# Vagrant入門
## vagrantとは

- 一言で言えば「仮想マシンを簡単に構築できるソフトウェア」

- Virtual BoxやVMWareなどで一から仮想マシンを作成するのは多くの手間が必要だったが，Vagrantなら数行の設定ファイルと簡単なコマンドだけでOK!

- 仮想マシンを破棄することも簡単にできるので，本番環境と同じ環境でテストしたい時にもすぐにできる

- 仮想マシン自体をデータ化して複数人で同じ環境を再現できる

## そもそも仮想マシンとは

- 仮想化技術を用いてコンピュータ内に擬似的なコンピュータシステムを構成するもの
- 一台の物理マシン上に複数の仮想マシンを構築して用途に合わせて使い分けられる
- 色々なプラットフォームを使えるので，Windows物理マシンだけでOSX, Ubuntu, CentOS, Androidなどを動かすこともできる

## 仮想マシンの特徴

### 利点

- サーバ管理を一元化できる
- 性能を変化させるのが簡単
- 新しいマシンを追加するのが簡単
- 物理マシンの性能を分散できるため，一つの仮想マシンに一つのサービスといった使い方が可能

### 欠点

- 物理マシンがボトルネック
- 構築するのが(少し)手間
- 引き継ぎが行われないと全てが謎に...

## ホスト型仮想化ソフトウェア

- ホストOS上に基盤となる仮想化ソフトウェアをインストール
- 仮想化ソフトウェアの上で仮想マシン(ゲストOS)を稼働
- 今使っているOS上に入れることができるので導入が簡単
- ソフトウェア例
  - Oracle Virtual Box
  - VMWare Player
  - QEMU など

![host](img/host_type.png "host")
[ホスト型とハイパーバイザー型の違いは何?](https://thinkit.co.jp /story/2012/10/17/3722)より引用

## ハイパーバイザ型仮想化ソフトウェア

- サーバ(物理マシン)自体に直接，仮想化ソフトウェアをインストール
- OSそのものが仮想化システムを組み込んでいる
- ホストOSが無いため，オーバーヘッドが少ない
- ソフトウェア例
  - KVM(ちょっと異色)
  - Xen
  - Hyper-V など

![hypervisor](img/hypervisor_type.png "hypervisor")
[ホスト型とハイパーバイザー型の違いは何?](https://thinkit.co.jp /story/2012/10/17/3722)より引用

## コンテナ型仮想化ソフトウェア

- ホストOS上のユーザ空間を分割してコンテナ空間を作成する
- ゲストOSを必要としないため，オーバーヘッドが少ない
- 一つのホストOS上で複数のアプリケーションを独立して運用できる
- 数秒でコンテナが起動する

## ホスト型とハイパーバイザ型の比較

### ホスト型

- 今あるマシンに入れて使えるので気軽に使える
- ホストOSも稼働しているのでオーバーヘッドが多く発生し，
  ハイパーバイザ型より処理が遅い

### ハイパーバイザ型

- ホストサーバを一から設定する必要がある
- ハードウェアを直接操作するので処理が高速

#### 個人でちょっとだけ動かすならホスト型 大規模に大量の仮想マシンを動かすならハイパーバイザ型

## 注意点 : 必ず類似物と比較する

- 研究において使用する言語, ツール, システムなどを選ぶときは必ず似ているものと比較する
- 面白そう!とか新しいから!とかって安易に飛びつかない
- 先輩から教えてもらえるからとか研究に直接関係ない理由だけで選ばない
- 研究にとって必要だからAにしてこういう理由で類似物のBは選ばなかったなど, しっかり答えられるようにしておく

## Vagrantの類似ソフトウェア

### Otto

- Vagrantの後継ツールらしい
- 2015年9月28日公開
- 設定なしでプロジェクトの種類を自動で判別したりするらしい
- Vagrant, Packer, Terraformのラッパーとしても使える
  (いずれVagrantはOttoに取り込まれる)
- プロジェクトルートディレクトリで実行することで
  そのプロジェクトに必要なものを自動でインストールする
  Vagrantの設定ファイルを作る

## Vagrantと一緒に使えるソフトウェア

### Packer(あまり類似してない)

- HashiCorp(Vagrantを開発している会社)が開発
- 仮想マシンイメージ作成共有ツール
- 様々なプラットフォームで再利用できる
- Virtual Box(VDI), Vagrant. Amazon EC2(AMI)
  など様々な種類のイメージが作れる

### Terraform(あまり類似してない)

- HashiCorpが開発
- コードでインフラを管理する
  例 : AWSでイメージAを使ってインスタンスを5個作るように書いて実行すると作成される
- 開発チームとインフラチームのやり取りを効率化

## Vagrantを使ってみよう

- 研修用サーバにログイン
- ~/vagrant ディレクトリを作成

```
mkdir ~/vagrant
cd ~/vagrant
```

## Vagrant Boxの追加

- 仮想マシンの元になるディスクイメージが [Vagrant Box](http://www.vagrantbox.es/)
  多くのOSイメージが公開されている
- 基本的にここからダウンロードする
- 今回が時間がかかるのですでにローカルにダウンロードされているものを使う

```
vagrant box add ubuntu14.04 /home/joniy/vagrant-boxes/ubuntu-14.04-amd64.box
vagrant init ubuntu14.04
```

- `vagrant init`を実行すると`Vagrantfile`が作成される

## Vagrantfileの変更

- `Vagrantfile`を作成したが，色々設定する必要があるのですでに設定しているものをコピーする

```
mv Vagrantfile Vagrantfile-orig
cp /home/joniy/study/Vagrantfile ./
```

- Vagrantfileをエディタで開く
- 5行目 `user-0`を自分のユーザ名にする
- 6行目 10100に自分の番号を足す
  例: ユーザ16の場合 10116
- 7行目 `192.168.11.100`の100に自分の番号を足す
  例: ユーザ10の場合 `192.168.11.100`

## Vagrantの起動

- tmuxを起動
- tmuxは、１つの端末で複数の擬似端末をタブのように使えるもの
- `Ctrl-b + c` で新規ウィンドウを作成する
- `vagrant up; vagrant provision; vagrant halt; vagrant up`を実行
- `vagrant up`は時間がかかるため別ウィンドウで行う
- `Ctrl-b + 0`で始めのウィンドウに移動
- エディタでVagrantfileを開く

- 下のコマンドをコピペで実行しても同じことになる
```
tmux
tmux new-window
vagrant up; vagrant provision; vagrant halt; vagrant up
tmux select-window -t 0
emacs Vagrantfile
```

## Vagrantfile
- 3行目: `vagrant.configure(2)`
  この2はvagrantのAPIバージョンを示している
  基本的に変更しない

- 4行目: `config.vm.box = "ubuntu14.04"`
  使用したboxの名前が自動で入る.基本的に変更しない.
  `vagrant init {box名}`をせずに他のVagrantfileを再利用するとそのまま同じboxを使ってくれる.

- 6行目: `config.vm.network`で`"forwarded_port"`を指定するとホストOSへのポートフォワードの設定ができる.
  `config.vm.network "forwarded_port", id: "ssh", guest: 22, host: 2300`とすると,
  `ssh {user名}@{ホストOSip} -p 2300`でゲストOSにSSHできる.
  ssh接続や，ゲストOS上のwebページ閲覧などを行いたいときに使うことが多い印象.
  ここでは,ポート80番(http)を転送しているので，ブラウザで`{ログインしているサーバip:10100}`にアクセスすると,自分の仮想マシンのWebページにアクセスできる.

- 7行目: `config.vm.network`で`"public_network"`を指定するとパブリックネットワークに接続する.[vagrantのネットワーク周りのあれこれ](http://labs.septeni.co.jp/entry/20140707/1404670069)

- 9行目: `config.vm.synced_folder`を指定するとホストOSとゲストOSの間で共有するフォルダを設定する

- 11~14行目: メモリやCPUなどゲストOSのスペックを指定

## Vagrant コマンド

- `vagrant up` : VMを起動
- `vagrant halt` : VMを停止
- `vagrant destroy` : VMを破棄
- `vagrant status` : VMの状態確認
- `vagrant ssh` : VMに接続
- `vagrant ssh-config` : VMのssh設定を確認

## Vagrant ユーザ

- Vagrantの初期ユーザはvagrant
- パスワードもvagrant
- `vagrant ssh`などで公開鍵認証に失敗するとパスワード認証になる
- VMを他の人からもアクセスできる場所に設置するときはパスワードを変更しておくべき

## Vagrant の使いどころ

- 仮想クライアントなどでたまに研究で使う
- 気軽に開発できるLinux環境を作るため  
-> RubyやGo, Apache(?)などを開発することがあるがWindows上でやるのは厳しい
- サーバ管理を学べる環境を作るため
-> ファイアウォールやsamba, サーバのメンテなど管理する方法を身に付けて欲しい  
   (この辺りの勉強会もしたい)
- Ansibleなどの構成管理ツールのデバックを行うため
