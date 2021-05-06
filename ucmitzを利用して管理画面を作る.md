独自の Webアプリケーションを ucmitz のプラグインとして開発すると、簡単にログイン認証付きのリッチな管理画面を作成することができます。

また、管理画面での有効化や無効化が行え、インストーラーやアンインストーラーを実装することができます。

　
## Plugin クラスの変更

`/src/Plugin.php` について、 `BcPlugin` を継承します。

```php
class Plugin extends BaserCore\BcPlugin
{
}
```

　
## プラグインを有効化

管理画面にログインし、インストールを実行します。  
composerでの有効化や `dumpautoload` は不要です。インストールが完了すると自動的に読み込まれるようになります。

　
## 表示を確認

`https://your-host-name/baser/plugin-name/controller_name/action_name` でアクセスできます。  
※ もちろん独自のルーティングを記述することにより独自のルールでアクセスさせることもできます。

　
## 管理画面を作成する

### Controller の配置

管理画面を実装する Controller は、`Admin` ディレクトリ内に配置します。

また、 `BcAdminAppController` を継承します。

```php
// /plugins/YourPlugin/src/Controller/Admin/YourController.php

namespace YourPlugin\Controller\Admin;
class YourController extends \BaserCore\Controller\Admin\BcAdminAppController
{
    public function index()
    {

    }
}
```

　
### Template の配置

管理画面を実装する Template は、`Admin` ディレクトリ内に配置します。

```php
/plugins/YourPlugin/templates/Admin/Your/index.php
```

　
### 表示を確認

`https://your-host-name/baser/admin/your-plugin/your/index` でアクセスできます。　

　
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
