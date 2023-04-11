CakePHP4で開発しているあなたのアプリケーションで、ucmitz を簡単に導入することができます。

アプリケーションを ucmitz のプラグインとして開発することで、すでに実装されたログイン認証付きの管理画面を簡単に作成することができます。

　
## システム要件
- **PHP8.0 以上**

　
## composer でインストール

```
composer require baserproject/baser-core

# 開発版の場合
# `composer.json` に `"minimum-stability": "dev"` を追加した上で次を実行
composer require baserproject/baser-core:^2.0-dev --with-all-dependencies
```

　

## Application にプラグインを追加する

次のコマンドを実行すると、`Application::bootstrap()` に、BaserCore プラグインを読み込むコードが追加されます。

```shell
bin/cake plugin load BaserCore
```

　
## インストーラーを起動する

ブラウザでインストーラーにアクセスします。

```
https://your-host-name/install
```  

　
## インストールを実行する

インストーラーの指示に従ってインストールを実行します。

　
## 管理画面を開く

インストーラーで登録したメールアドレスとパスワードを入力し管理画面にログインします。

```
https://your-host-name/baser/admin/baser-core/users/login
```

　
## ucmitzを開発に利用する

次のドキュメントを参考にしてください。

- [[ucmitzを利用して管理画面を作る]]
- [[ucmitzのプラグインを開発する]]