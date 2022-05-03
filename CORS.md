****Cross-Origin Resource Sharing****

オリジン間リソース共有

### オリジン

URLのうち、URIスキーム、ホスト名、ポート番号の組み合わせのこと

# CORSとは
あるオリジンで動いているWebアプリケーションに対して別のオリジンのサーバーへのアクセスをHTTPリクエストによって許可できる仕組み。

レスポンスにリソースの共有を許可するためのヘッダーを追加する。

# 実装
```go

func NewRouter(app *app.App) http.Handler {
	r := chi.NewRouter()

	r.Use(newCORS().Handler)
...
	return r
}


func newCORS() *cors.Cors {
	return cors.New(cors.Options{
		AllowedOrigins: []string{"*"},
		AllowedHeaders: []string{"*"},
		AllowedMethods: []string{
			http.MethodGet,
			http.MethodHead,
			http.MethodPut,
			http.MethodPatch,
			http.MethodPost,
			http.MethodDelete,
			http.MethodOptions,
		},
	})
}

```

# 参考
https://qiita.com/att55/items/2154a8aad8bf1409db2b