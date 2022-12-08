## ■ OracleのDockerイメージでの起動の仕方
- Oracleがオフィシャルにイメージ作成のツールを公開している
  - https://github.com/oracle/docker-images
- Oracle Databaseの導入バイナリはOTNのアカウントを作成することで、ダウンロードできる
  - https://www.oracle.com/database/technologies/oracle-database-software-downloads.html
- コンテナをコンパイルするためにはDockerコンテナが必要。かつては無償版のDockerはDocker-CEエディションだったが、現在はDocker-Desktopに統一されている<br>
Docker Desktopは個人ユーザーは無償で利用できる
- OracleDBに接続するためにはOracle Instant Clientが必要となる
## ■ コンテナのコンパイルから起動、アクセスまで
DockerのホストとなるPCにDocker Desktopをインストールして、起動する
  - これでdockerコマンドを使ってコンテナをbuild、実行可能になる
docker-magesリポジトリをPCにclone
OracleDatabase/SingleInstance/dockerfilesディレクトリのReadMeなどで、作成したいOracleのバージョンを確認
作成したいver.のOracleのインストールイメージを(linux版、zipファイル）downloadし、