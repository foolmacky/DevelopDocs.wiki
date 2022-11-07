## ■ CentOS Repository
- https://hub.docker.com/_/centos/tags

## ■ Commands
```
//imageのそのままの取得
docker pull centos:centos7

//imageの確認
docker images

//imageの起動（コンテナ名付き)
docker run -it -d --name centos7 centos:centos7
//docker desktopのUIからでも起動できるが、portのbind, networkの設定などの細かい設定はコマンドでしかできない

//containerにログイン
docker exec -it centos7 /bin/sh
```