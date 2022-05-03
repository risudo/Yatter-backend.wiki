# 全体
![dbdiagram](https://user-images.githubusercontent.com/76856052/166350673-cd80cfd2-19fb-400e-817f-5e5c489bf2c3.png)



# 中間テーブル
多対多の関係を表現するために作るテーブル。上の図のrelationとstatus_contain_attachmentが該当する。
中間テーブルにはidはふらずに複合主キー制約をつけた。

# mediaの仕様
- mediaはstatusと独立して投稿する。
- statusはmediaと関連させて投稿することができる。
- statusは複数のmediaを持つことができる。
- mediaは複数のstatusに関連させることができる。

↓

mediaとstatusは多対多の関係

# その他
Accountのusernameとattachmentのurlはユニーク制約をつけた。
トランザクションを使って実装していないので、同時にアクセスが来た場合にエラーを出したい。

# 反省点・今後の課題
- トランザクションを使っていないので、例えば、同時に同じ名前でアカウントを作成しようとするとdbがエラーを吐いてinternal server errorとなる。
- attachment付きのstatusの情報を1回のクエリで持ってくることができなかった。解決策も分からない。