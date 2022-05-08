# 課題概要
Twitter的な仮想サービス、"Yatter"のバックエンドAPIの実装

# Yatterの用語
- status: SNSへの投稿
- timeline: statusの集まり
  - public timeline: 全アカウントのstatusが集まるtimeline
  - home timeline: followしているアカウントのstatusが集まるtimeline

# 使用言語、ツール
- Docker Compose
- Go
- MySQL
- swagger
- phpMyAdmin(これは勝手に追加して使ってる)
- [air](https://github.com/cosmtrek/air)

## コンテナ構成イメージ
![system_configuration](https://user-images.githubusercontent.com/76856052/167279288-369fc625-d8aa-45bf-b7fa-185528fe1deb.png)

# 使い方
## 起動
- フォアグラウンドで起動
```
$ docker-compose up
```

- バックグランドで起動
```
$ docker-compose up -d
```

## Swagger UIにアクセス
http://localhost:8081

## phpMyAdminにアクセス
http://localhost:8888

## テスト実行
```
$ docker-compose exec web make test
```

## 終了

```
docker-compose down
```