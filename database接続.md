# Open()でコネクションプールを得る

```go
func sqlx.Open(driverName string, dataSourceName string) (*sqlx.DB, error)
```

> Open は，データベースドライバ名とドライバ固有のデータソース名で指定されたデータベースを開きます。通常は少なくともデータベース名と接続情報で構成されています。
> 
> ほとんどのユーザーは， *DB を返すドライバ固有の接続ヘルパー関数を介してデータベースを開きます。 Go 標準ライブラリにはデータベースドライバは含まれていません。サードパーティドライバの一覧については， https://golang.org/s/sqldrivers を参照してください。
> 
> Open は，データベースへの接続を作成せずにその引数を検証するだけです。データソース名が有効であることを確認するには， Ping を呼び出します。
> 
> 返された DB は，複数のゴルーチンによる平行使用に対して安全であり，独自のアイドル接続プールを維持します。したがって， OpenDB 関数は一度だけ呼び出されるべきです。 DB を閉じる必要はめったにありません。

Pingでデータベースとの接続を検証できる
```go
func (db *DB) Ping() error
```
# タイムアウトや接続数の設定

| メソッド名 | 説明 |
| ---   | ----   |
| func (db *DB) SetMaxOpenConns(n int) | 接続の最大数を設定。 nに0以下の値を設定で、接続数無制限。 |
| func (db *DB) SetMaxIdleConns(n int) | コネクションプールの最大接続数を設定。 |
| func (db *DB) SetConnMaxLifetime(d time.Duration) | 接続の再利用が可能な時間を設定。dに0以下の値を設定で、ずっと再利用可能。 |

https://qiita.com/taka23kz/items/5e02501d4c766ed4530d

http://dsas.blog.klab.org/archives/2018-02/configure-sql-db.html

# DSNとは
Data Source Name

データベースの接続情報に付けられる識別用の名前

golangにおいてDSNを指定する時のフォーマット
```
[username[:password]@][protocol[(address)]]/dbname[?param1=value1&...¶mN=valueN]
```


# 実装例

コンテナ作成時にデータベース接続に必要な環境変数を設定する
```
ENV=Development
MYSQL_DATABASE=yatter
MYSQL_USER=yatter
MYSQL_PASSWORD=yatter
MYSQL_HOST=mysql:3306
MYSQL_TRACE=
MYSQL_TZ=
TEST_MYSQL_DATABASE=test-yatter
TEST_MYSQL_USER=test-yatter
TEST_MYSQL_PASSWORD=test-yatter
TEST_MYSQL_HOST=test-mysql:3306
```

環境変数から必要な情報を持ってくる。

```go
func database() string {
	v, err := getString("TEST_MYSQL_DATABASE")
	if err != nil {
		panic(err)
	}
	return v
}


func testMySQLConfig() *mysql.Config {
	cfg := mysql.NewConfig()

	cfg.ParseTime = true
	cfg.Loc = location()
	if host := host(); host != "" {
		cfg.Net = "tcp"
		cfg.Addr = host
	}
	cfg.User = user()
	cfg.Passwd = password()
	cfg.DBName = database()

	return cfg
}
```

FormatDSNが便利
```go
func initMockDB(config dao.DBConfig) (*sqlx.DB, error) {
	driverName := "mysql"
	db, err := sqlx.Open(driverName, config.FormatDSN())
	if err != nil {
		return nil, fmt.Errorf("sqlx.Open failed: %w", err)
	}

	return db, nil
}
```

# 詰まったところ
テスト用のデータベースコンテナを作成して接続しようとしたけどうまくいかなかった。

docker-compose.yml
```yml
...

  test-mysql:
    image: mysql:5.7
    command: "mysqld --character-set-server=utf8mb4 --collation-server=utf8mb4_bin --default-time-zone='+9:00'"
    ports:
      - "3307:3306"
    environment:
      MYSQL_DATABASE: test-yatter
      MYSQL_ALLOW_EMPTY_PASSWORD: "true"
      MYSQL_USER: test-yatter
      MYSQL_PASSWORD: test-yatter
    volumes:
      - "./.data/test-mysql:/var/lib/mysql"
      - "./ddl:/docker-entrypoint-initdb.d"
    restart: on-failure

```

環境変数で指定するポート番号はホスト側の`3307`だと思ってたけどコンテナ側の`3306`が正しいみたい。
```
TEST_MYSQL_HOST=test-mysql:3306
```
ホストからではなくてコンテナ間で接続するからかな。

あんまり参考にはならないけど同じ症状の人：https://forum.golangbridge.org/t/panic-dial-tcp-192-168-160-2-connect-connection-refused-needed-help/22420

# 参考
https://egawata.hatenablog.com/entry/2016/10/16/214147