pytorch example
```
docker pull pytorch/pytorch
```
check gpu availability
```
docker run --gpus all pytorch/pytorch nvidia-smi
```
list installed packages
```
docker run --gpus all -it pytorch/pytorch:latest bash
```

```
docker rm  $(docker ps -q -a)
```

### run 

```
docker run [options] [image:tag]
``` 
| options | description | example |
|---------------|------------------------|-------------------------------------------------------|
| -it           | コンソールに結果を出力 | docker run -it --name "test" centos /bin/cal          |
| --name        | コンテナ名を指定       | docker run --name "test" centos                       |
| --gpus all/gpuid | アクセス可能なGPUを選ぶ | docker run --gpus all pytorch/pytorch                 |
| -v host_path:container_path | ディレクトリの共有     | docker run -v /c/Users/src:/var/www/html httpd        |
| -p host:cont  | ポートフォワーディング | docker run -d -p 8888:8888 -p 6006:6006 pytorch/pytorch  |
| --ipc host    | メモリをホストと共有する     | docker run -it --ipc host centos |
| -d            | バッググラウンド実行   | docker run -d centos                                  |
| -e            | 環境変数を設定         | docker run -it -e foo=bar centos /bin/bash            |
| --env-file    | 環境変数リストから設定 | docker run -it --env-file=env_list centos /bin/bash   |
| -w            | 作業ディレクトリを指定 | docker run -it -w=/tmp/work centos /bin/bash          |
<!--- | --add-host    | ホスト名とIPを指定     | docker run -it --add-host=test.com:192.168.1.1 centos |
| --dns         | DNSサーバを指定        | docker run --dns=192.168.1.1 httpd                    |
| --mac-address | MACアドレスを指定      | docker run -it --mac-address="92:d0..." centos        |
| --cpu-shares  | CPU配分 (全体で1024)   | docker run --cpu-shares=512 centos                    |
| --memory      | メモリの上限           | docker run --memory=512m centos                       |-->


### images

| description  | command                                       | example                    |
|----------|-----------------------------------------------|------------------------------------|
| pull     | docker pull [オプション] イメージ名[:タグ]    | docker pull centos:7               |
| 一覧     | docker images [オプション] [リポジトリ名]     | docker images -a                   |
| 削除     | docker rmi [オプション] イメージ名            | docker rmi nginx                   |
| 詳細     | docker inspect [オプション] [イメージID]      | docker inspect IID                 |
| 検索     | docker search [オプション] [キーワード]       | docker search nginx                |
| ログ     | docker logs [オプション] イメージ名           | docker logs nginx                  |
| タグ変更 | docker tag [イメージID] [リポジトリ名]:[タグ] | docker tag IID hello-world:new_tag |

### [DockerFile](http://docs.docker.jp/engine/reference/builder.html)

```
docker build -f /path/to/Dockerfile
```

| description  | command                                       | example                    |
|----------------------------------|------------|-----------------------------------------|
| 元となるイメージ                 | FROM       | FROM name/web:ver1.0                    |
| 作成者                           | MAINTAINER | MAINTAINER name                         |
| 環境変数                         | ENV        | ENV KEY=VALUE                           |
| 指定のコマンドの実行             | RUN        | RUN yum -y install httpd                |
| イメージにファイル追加           | ADD        | ADD index.html /var/www/html/index.html |
| ポート番号を指定                 | EXPOSE     | EXPOSE 3306                             |
| コンテナ起動時に実行するコマンド | CMD        | CMD ["service","httpd","start"]         |
| カレントディレクトリを指定       | WORKDIR    | WORKDIR /var/www/html                   |
| ボリューム指定                   | VOLUME     | VOLUME /var/log/httpd                   |

### reference
* https://qiita.com/wMETAw/items/34ba5c980e2a38e548db#コンテナの生成起動