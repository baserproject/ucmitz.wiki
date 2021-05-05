# ucmitzをCakePHP4のプロジェクトで利用する

CakePHP4で開発しているあなたのアプリケーションで、ucmitz を簡単に導入することができます。

　
## composer でインストール

```
composer require baserproject/baser-core
```

　

## Application クラスの修正

`Application::bootstrap()` に次の行を追記します。

```
$this->addPlugin('BaserCore');
```

　
## データベースのマイグレーションを実行

次のコマンドを実行してデータベースを初期化します。

```
bin/cake migrations migrate --plugin BaserCore
bin/cake migrations seed --plugin BaserCore
```  
