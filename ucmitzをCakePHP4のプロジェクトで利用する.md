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
https://your-host-name/baser/admin/baser-core/users/login
```

メールアドレスとパスワードを入力し管理画面にログインします。

- ユーザー名：admin@example.com
- パスワード：password

　
## ucmitzを開発に利用する

次のドキュメントを参考にしてください。

- [[ucmitzを利用して管理画面を作る]]
- [[ucmitzのプラグインを開発する]]