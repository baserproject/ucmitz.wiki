CakePHP4で開発しているあなたのアプリケーションで、ucmitz を簡単に導入することができます。

　
## composer でインストール

```
composer require baserproject/baser-core
```

　

## Application クラスの修正

`Application` クラスで、 `BcApplication` クラスを継承するように変更します。

```
class Application extends \BaserCore\BcApplication
{
}
```

　
## データベースのマイグレーションを実行

次のコマンドを実行してデータベースを初期化します。

```
bin/cake migrations migrate --plugin BaserCore
bin/cake migrations seed --plugin BaserCore
```  

　
## ブラウザで表示を確認する

ブラウザで次のURLをリクエストして表示を確認します。

```
https://your-host-name/baser/admin/users/login
```

メールアドレスとパスワードを入力し管理画面にログインします。

- ユーザー名：admin@example.com
- パスワード：password