# 中間テーブル
多対多の関係を表現するために作るテーブル

# mediaの仕様
- mediaはstatusと独立して投稿する。
- statusはmediaと関連させて投稿することができる。
- statusは複数のmediaを持つことができる。
- mediaは複数のstatusに関連させることができる。

↓

mediaとstatusは多対多の関係

