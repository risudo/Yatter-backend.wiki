こんな感じで送られてくる
```sh
curl -X 'POST' \
  'http://localhost:8080/v1/media' \
  -H 'accept: application/json' \
  -H 'Content-Type: multipart/form-data' \
  -F 'file=@Screen Shot 2022-04-29 at 13.33.42.png;type=image/png' \
  -F 'description=test'
```

# 参考
https://www.twihike.dev/docs/golang-web/forms