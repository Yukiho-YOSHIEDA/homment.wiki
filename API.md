## ユーザ登録API
ユーザを新規登録します。
### エンドポイント
[POST] /users

### RESTful?
No

### body パラメータ
* name
    * ユーザの名前です
* icon
    * ユーザのアイコンです

### 備考
* ここでユーザIDのcookieが付与される

## ルーム作成API
ルームを新規作成します。
### エンドポイント
[POST] /rooms

### RESTful?
No

### body パラメータ
* name
    * ルームの名前です

## 応援API
応援コメントを投稿します。
### エンドポイント
[POST] /rooms/${roomId}/cheer

### RESTful?
Yes

### body パラメータ
* action
    * 選択されたactionの文字列

### 備考
* 発表中の応援コメント

## コメントAPI
### エンドポイント
[POST] /rooms/${roomId}/comment

### RESTful?
No

### body パラメータ
* to
    * 誰に対するコメントか？ユーザID
* comment
    * 入力されたコメント