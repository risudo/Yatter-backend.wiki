# 全体
![dbdiagram](https://user-images.githubusercontent.com/76856052/166350673-cd80cfd2-19fb-400e-817f-5e5c489bf2c3.png)



# 中間テーブル
多対多の関係を表現するために作るテーブル。上の図のrelationとstatus_contain_attachmentが該当する。

中間テーブルにはidは付けずに複合主キー制約をつけた。

### 複合主キー制約
- 主キー制約を複数のカラムに設定
- 各カラムの組み合わせが同一のレコードを追加できない
- 各カラムに自動的にNOT NULL制約が設定される

# mediaの仕様
- mediaはstatusと独立して投稿する。
- statusはmediaと関連させて投稿することができる。
- statusは複数のmediaを持つことができる。
- mediaは複数のstatusに関連させることができる。

↓

mediaとstatusは多対多の関係

# プレースホルダを使う理由
Qiita書いた

https://qiita.com/sudo00/items/eaa87db36007ee8b0bd5

# その他
トランザクションを使って実装していないので、同時にアクセスが来た場合にエラーを出したい。

↓

Accountのusernameとattachmentのurlはユニーク制約をつけた。

# 反省点・今後の課題
- トランザクションを使っていないので、例えば、同時に同じ名前でアカウントを作成しようとするとdbがエラーを吐いてinternal server errorとなる。
- attachment付きのstatusの情報を1回のクエリで持ってくることができなかった。
- フォロー/フォロワー数取得のクエリが冗長になったのでビューを作った方がよかったかも。