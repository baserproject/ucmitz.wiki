CakePHP4で開発しているあなたのアプリケーションで、ucmitz を簡単に導入することができます。

アプリケーションを ucmitz のプラグインとして開発することで、すでに実装されたログイン認証付きの管理画面を簡単に作成することができます。

　
## composer でインストール

```
composer require baserproject/baser-core
```

　

## Application クラスの修正

`Application::bootstrap()` で、次の行を追加します。

```php
$this->addPlugin('BaserCore');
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

　
## ucmitzのプラグインを開発する

[[ucmitzのプラグインを開発する]] を参照してください。