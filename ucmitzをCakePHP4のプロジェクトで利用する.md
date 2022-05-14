CakePHP4で開発しているあなたのアプリケーションで、ucmitz を簡単に導入することができます。

アプリケーションを ucmitz のプラグインとして開発することで、すでに実装されたログイン認証付きの管理画面を簡単に作成することができます。

　
## composer でインストール

```
composer require baserproject/baser-core

# 開発版の場合
# `composer.json` に `"minimum-stability": "dev"` を追加した上で次を実行
composer require baserproject/baser-core:^2.0-dev --with-all-dependencies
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

　
## プラグインのアセット用のシンボリックリンクを作成する

プラグインのアセット（CSS / Javascript / img）は、プログラム経由で呼び出すこととなり、多くのアセットを読み込む場合にいくつもプロセスが立ち上がり負荷がかかってしまいますので、次のコマンドを実行してシンボリックリンクを作成し、表示速度を向上します。

```
bin/cake plugin assets symlink
```

　
## JWT用の秘密鍵と公開鍵を作成する

REST API を利用する場合は、デフォルトで JWTを利用する仕様となっていますので、次のコマンドを実行し秘密鍵と公開鍵を作成しておきます。

```
openssl genrsa -out config/jwt.key 1024
openssl rsa -in config/jwt.key -outform PEM -pubout -out config/jwt.pem
```

　
## ブラウザで表示を確認する

ブラウザで次のURLをリクエストして表示を確認します。

```
https://your-host-name/baser/admin/baser-core/users/login
```

メールアドレスとパスワードを入力し管理画面にログインします。

- ユーザー名：admin
- パスワード：basercms

　
## ucmitzを開発に利用する

次のドキュメントを参考にしてください。

- [[ucmitzを利用して管理画面を作る]]
- [[ucmitzのプラグインを開発する]]