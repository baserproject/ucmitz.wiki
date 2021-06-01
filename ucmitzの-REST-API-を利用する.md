ucmitz では、REST API を利用してアプリケーションを開発することができます。

　
## ログインAPI とトークン取得


次のURLに、POSTで、email と password を送信します。

```
https://localhost/baser/api/baser-core/users/login.json
```

ログインが正常に完了すると、トークンを返却しますので、次のリクエスト以降はこのトークンを使って APIにアクセスします。

```
{
"token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiJ9.eyJpc3MiOiJiYXNlciIsInN1YiI6MSwiZXhwIjoxNjIyNTQ5MTYyfQ.CCiO_8_U5h98pbSLNIsWZsc591iQDEHMq8G75jPY-5yhVnGguUXl09Ie0Xm474o12Imij9Yo_7VbXt6DrOwhsbdvUq0iLKAOk8C5UmdKL2Tvx_7-TtUN0gkBTnMHD8YOFncUsWo8xrT0zBVd2h9YwaeYQwX5unBU0sgIzpmkMJo"
}
```

　
## APIへのアクセス

APIへのアクセスは次のURL構成でアクセスします。

```
https://localhost/baser/api/baser-core/controller_name/action_name.json
```

アクセスする際には、ヘッダーに `Authorization` パラメーターとして、ログインAPIで取得したトークンを埋め込みます。

もしくは、クエリパラメーターにトークンを引き渡すことでもアクセス可能です。

```
https://localhost/baser/api/baser-core/controller_name/action_name.json?token=eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiJ9.eyJpc3MiOiJiYXNlciIsInN1YiI6MSwiZXhwIjoxNjIyNTQ5MTYyfQ.CCiO_8_U5h98pbSLNIsWZsc591iQDEHMq8G75jPY-5yhVnGguUXl09Ie0Xm474o12Imij9Yo_7VbXt6DrOwhsbdvUq0iLKAOk8C5UmdKL2Tvx_7-TtUN0gkBTnMHD8YOFncUsWo8xrT0zBVd2h9YwaeYQwX5unBU0sgIzpmkMJo
```

　
## 特定のアクションを認証対象から外す

