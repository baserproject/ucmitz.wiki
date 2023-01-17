独自の Webアプリケーションを ucmitz のプラグインとして開発すると、管理画面での有効化や無効化が行え、インストーラーやアンインストーラーを実装することができます。

　
## Plugin クラス作成

`/src/Plugin.php` について、 `BcPlugin` を継承します。

```php
class Plugin extends BaserCore\BcPlugin
{
}
```

　
## config ファイルの作成
`/config.php` を作成し、プラグインの情報を記述します。

```php
return [
    'type' => 'Plugin',
    'title' => __d('baser', 'SPAサンプル'),
    'description' => __d('baser', 'SPAのサンプルプラグインです'),
    'author' => 'baserCMS User Community',
    'url' => 'https://basercms.net',
    'installMessage' => ''
];
```

`type` は配列で複数指定する事ができます。
- `Plugin`: プラグイン
- `CorePlugin`: コアプラグイン
- `Theme`: フロントエンド用テーマ
- `AdminTheme`: 管理画面用テーマ

テーマとして作成する場合は、`type` に `Theme` と記述します。
そうする事で、テーマ管理にて認識されるようになります。  

　
## プラグインを有効化

管理画面にログインし、インストールを実行します。  
composerでの有効化や `dumpautoload` は不要です。インストールが完了すると自動的に読み込まれるようになります。

　
## 表示を確認

`https://your-host-name/baser/plugin-name/controller_name/action_name` でアクセスできます。  
※ もちろん独自のルーティングを記述することにより独自のルールでアクセスさせることもできます。

　
## テーブルを利用する場合

マイグレーションファイルを設置することで、インストール時に自動的に読み込まれます。

データベースのテーブルからマイグレーションファイルを作成する場合はコマンドで実行します。下記コマンドを実行すると、`/PluginName/config/Migrations/` 内に自動生成します。
```
bin/cake bake migration_snapshot Initial --plugin MyPlugin
```

※ 作り直す場合は、出来上がったファイルを削除する必要があります。  
※ マイグレーションファイルを作る際、composer でインストールされた状態である必要があります。

　
## インストール処理

プラグインのインストール時に、マイグレーションファイルの読み込み以外に何らかの処理を行いたい場合は、Plugin クラスに記述します。

```php
class Plugin extends \BaserCore\BcPlugin
{
    public function install($options = []) : bool
    {
        // ここに必要なインストール処理を記述
        return parent::install($options);
    }
}
```

　
## アンインストール処理

プラグインの削除時に、マイグレーションファイルの読み込み以外に何らかの処理を行いたい場合は、Plugin クラスに記述します。

```php
class Plugin extends \BaserCore\BcPlugin
{
    public function uninstall($options = []) : bool
    {
        // ここに必要なアンインストール処理を記述
        return parent::uninstall($options);
    }
}
```

 　
## サービスクラスを利用する場合
### サービスクラス名
テーブルに紐づくサービスクラスの場合は、`PagesService` のように複数形の名称を推奨しています。

### サービスプロバイダ名
サービスを読み込むためのサービスプロバイダは、 `{PluginName}ServiceProvider` の名称を推奨しています。

### サービスプロバイダの追加
サービスプロバイダを準備したら、`Plugin` クラスにて忘れないようにコンテナに追加しておきます。
```php
class Plugin extends BcPlugin
{
    public function services(ContainerInterface $container): void
    {
        $container->addServiceProvider(new BcContentLinkServiceProvider());
    }
}
```