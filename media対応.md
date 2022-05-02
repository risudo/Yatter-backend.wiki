# テーブル作成


```sql
CREATE TABLE `attachment` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT,
  `type` varchar(255) NOT NULL,
  `url` varchar(255) NOT NULL UNIQUE,
  `description` text,
  PRIMARY KEY (`id`)
);

CREATE TABLE `status_contain_attachment` (
  `status_id` bigint(20) NOT NULL,
  `attachment_id` bigint(20) NOT NULL,
  PRIMARY KEY (`status_id`, `attachment_id`),
  CONSTRAINT `fk_status_id` FOREIGN KEY (`status_id`) REFERENCES `status` (`id`),
  CONSTRAINT `fk_attachment_id` FOREIGN KEY (`attachment_id`) REFERENCES `attachment` (`id`)
);

```

# パース
こんな感じで送られてくる
```sh
curl -X 'POST' \
  'http://localhost:8080/v1/media' \
  -H 'accept: application/json' \
  -H 'Content-Type: multipart/form-data' \
  -F 'file=@Screen Shot 2022-04-29 at 13.33.42.png;type=image/png' \
  -F 'description=test'
```

# SQLクエリ
1回のクエリでstatusテーブルの情報とattachmentテーブルの情報を持ってくるのは諦めて2回にした。
timelineでN+1になってる。

# 参考
https://www.twihike.dev/docs/golang-web/forms