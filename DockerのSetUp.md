## Setup
1. OSの構築
     ```
     dockerが安定するOSを利用ましょう
     ```
1. dockerのインストール
     ```
     $ curl -sSL https://get.docker.com/ | sh
     $ docker version
     ```
1. docker-composeのインストール

最新のバージョンは幾つか確認してから、VERSION_NUMを適宜変更しよう
https://github.com/docker/compose/releases/

     ```
     $ VERSION_NUM=1.14.0
     $ curl -L https://github.com/docker/compose/releases/download/＄VERSION_NUM/docker-compose-`uname -s`-`uname -m` > docker-compose
     $ sudo mv docker-compose /usr/bin/
     $ chmod +x /usr/bin/docker-compose
     $ docker-compose version
     ```