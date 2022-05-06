# マルチパートメッセージ
- 複数のパートを一つのメッセージで送る形式
- ファイルのアップロードによく使われる

# テスト(クライアント側)実装
```go
	file, err := os.Open(filepath)
	if err != nil {
		t.Fatal(err)
	}
	body := &bytes.Buffer{}
	mw := multipart.NewWriter(body)
	fw, err := mw.CreateFormFile("avatar", filepath)
	_, err = io.Copy(fw, file)
	if err != nil {
		t.Fatal(err)
	}
	contentType := mw.FormDataContentType()
	err = mw.Close()
        if err != nil {
		t.Fatal(err)
	}
	req, err := http.NewRequest("POST", m.AsURL("/v1/accounts/update_credentials"), body)
	if err != nil {
		t.Fatal(err)
	}
	req.Header.Set("Content-Type", contentType)
	req.Header.Set("Authentication", fmt.Sprintf("username %s", handler_test_setup.ExistingUsername1))

```

### 詰まったこと
`mw.Close()`を書き忘れており、`multipart: NextPart: EOF`というエラーが出ていた。

マルチパートメッセージにはパートの区切り文字となるバウンダリがヘッダーに指定されている。`mw.Close()`を書かないとメッセージの末尾にバウンダリが記入されず、パースエラーとなっていた。


# サーバー側実装

```go
func (r *Request) ParseMultipartForm(maxMemory int64) error
```
ParseMultipartForm はリクエストボディを multipart/form-data としてパースします。リクエストボディ全体が解析され、最大で maxMemory バイトのファイル部分がメモリに保存され、残りはディスク上の一時ファイルに保存されます。ParseMultipartForm は必要に応じて ParseForm を呼び出します。ParseForm がエラーを返した場合、ParseMultipartForm はエラーを返しますが、 リクエスト本文の解析は続行されます。ParseMultipartForm を一度呼び出すと、それ以降は何の効果もない。

# 参考
https://medium.com/eureka-engineering/multipart-file-upload-in-golang-c4a8eb15a3ee

https://www.twihike.dev/docs/golang-web/forms