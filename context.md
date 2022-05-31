# contextとは
ゴールーチン間で処理の締め切り・キャンセル信号・リクエストスコープな値を伝達させることができる。

プログラマが意識しなくてもライブラリの仕様上、複数のゴールーチン上に処理がまたがることがある。

# 使用例
1. クエリのキャンセル

```go
ctx, cancel := context.WithCancel(context.Background())
go func() {
    // 1秒待ってからキャンセル
    time.Sleep(1 * time.Second)
    cancel()
}()

rows, err := db.QueryContext(ctx, "SELECT name FROM test where id = ?", id)
if err != nil {
    log.Fatal(err)
}
```

2. インメモリKVS

KVS：Key-Value Store

`context.WithValue`を使ってユーザ認証の結果を保持する

```go
// Auth by header
func Middleware(app *app.App) func(http.Handler) http.Handler {
	return func(next http.Handler) http.Handler {
		return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
			ctx := r.Context()

			// ヘッダーから Username を取り出すだけの超安易な認証
			a := r.Header.Get("Authentication")
			pair := strings.SplitN(a, " ", 2)
			if len(pair) < 2 {
				httperror.Error(w, http.StatusUnauthorized)
				return
			}

			authType := pair[0]
			if !strings.EqualFold(authType, "username") {
				httperror.Error(w, http.StatusUnauthorized)
				return
			}

			username := pair[1]
			if account, err := app.Dao.Account().FindByUsername(ctx, username); err != nil {
				httperror.InternalServerError(w, err)
				return
			} else if account == nil {
				httperror.Error(w, http.StatusUnauthorized)
				return
			} else {
				next.ServeHTTP(w, r.WithContext(context.WithValue(r.Context(), contextKey, account)))
			}
		})
	}
}
```

`context.Value`で簡単に取り出すことができる
```go
// Read Account data from authorized request
func AccountOf(r *http.Request) *object.Account {
	if cv := r.Context().Value(contextKey); cv == nil {
		return nil

	} else if account, ok := cv.(*object.Account); !ok {
		return nil

	} else {
		return account

	}
}
```

# 参考
https://zenn.dev/hsaki/books/golang-context/viewer/definition

https://shogo82148.github.io/blog/2017/02/16/go-sql-proxy-in-go18/

https://medium.com/@agatan/http%E3%82%B5%E3%83%BC%E3%83%90%E3%81%A8context-context-7211433d11e6