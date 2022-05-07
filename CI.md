# CIとは
- 継続的インテグレーション
- 開発者がコード変更を頻繁にマージし、その度に自動化されたビルドとテストを実行する。
- GitHub Actionsを利用した。

# やったこと
Goの静的解析ツール(staticcheck, go vet)とユニットテストを実行した。

## 環境変数の設定
リポジトリのSetting→Secretsで環境変数を登録できる。

```yml
env:
          ENV: ${{secrets.ENV}}
          MYSQL_DATABASE: ${{secrets.MYSQL_DATABASE}}
          MYSQL_USER: ${{secrets.MYSQL_USER}}
          MYSQL_PASSWORD: ${{secrets.MYSQL_PASSWORD}}
          MYSQL_HOST: ${{secrets.MYSQL_HOST}}
```

別にymlファイルに環境変数べた書きでもよかったかも

参考：https://btj0.com/blog/github/use-env/